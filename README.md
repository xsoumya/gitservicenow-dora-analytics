# gitservicenow-dora-analytics
# Engineering metrics platform

GitHub, Jira and ServiceNow data, collected into BigQuery and turned into DORA, throughput and quality metrics that engineering leaders can explore for themselves. Deployed end to end with Terraform and GitHub Actions on Google Cloud.

## Architecture

```mermaid
flowchart LR
  subgraph Sources
    GH[GitHub<br/>PRs, commits, Actions, deploys]
    JI[Jira<br/>issues, sprints, transitions]
    SN[ServiceNow<br/>changes, incidents]
  end
  subgraph Ingest
    WH[Webhook receiver<br/>Cloud Run service<br/>verifies signatures]
    PS[Pub/Sub<br/>topic + dead-letter]
    BC[Batch collectors<br/>Python, Cloud Run jobs, hourly<br/>paging, rate limits, watermarks]
  end
  subgraph BigQuery
    RAW[raw<br/>JSON as landed, partitioned by date]
    STG[staging<br/>typed, de-duplicated - dbt]
    MART[marts + metrics<br/>DORA, throughput, quality, OKRs]
  end
  LS[Looker Studio<br/>self-service dashboard]

  GH --> WH
  JI --> WH
  GH --> BC
  JI --> BC
  SN --> BC
  WH --> PS --> RAW
  BC --> RAW
  RAW --> STG --> MART --> LS
```

**Platform layer (applies to everything above)**

- **Terraform:** BigQuery, Pub/Sub, Cloud Run, Secret Manager, least-privilege service accounts.
- **GitHub Actions CI/CD:** Workload Identity Federation; tests and `terraform plan` on pull requests; `apply` and deploy on merge.
- **Quality and operations:** dbt tests, freshness, reconciliation and anomaly checks; Cloud Logging alerts; BigQuery usage view and quotas.

## How data moves

Two ingestion paths meet in BigQuery: webhooks for freshness, batch collectors to fill gaps and back-fill history.

1. **Collect:** Python Cloud Run jobs call the GitHub, Jira and ServiceNow APIs every hour, following pages and backing off on rate limits.
2. **Stream:** signed webhooks hit a Cloud Run receiver, which publishes to Pub/Sub. A BigQuery subscription lands each event.
3. **Model:** dbt turns raw JSON into typed, de-duplicated staging tables, then facts, dimensions and metric marts.
4. **Check:** tests, freshness and reconciliation run on every build. Failures and dead letters raise alerts.
5. **Explore:** Looker Studio reads only the marts, with filters by repo, team and date, and an OKR page.

## Metrics it produces

| Metric | What it tells you | Definition |
| --- | --- | --- |
| Deployment frequency | How often you ship | Successful production deployments per week, per repo |
| Lead time for changes | How fast a change ships | Median hours from a PR's first commit to its production deployment |
| Change failure rate | How often a deploy breaks | Deployments linked to a ServiceNow incident or rollback, divided by all deployments |
| Time to restore | How fast you recover | Median hours from incident opened to resolved in ServiceNow |

Also: PRs merged per week, Jira cycle time (In Progress to Done), work in progress, test-job pass rate and failed-pipeline rate, plus an OKR page comparing each key result with its target.

## APIs behind each metric

Which published endpoint each number comes from, and the fields it uses. Webhooks deliver the same objects in real time.

| Metric | Source | API endpoint | Fields used |
| --- | --- | --- | --- |
| Deployment frequency | GitHub | `GET /repos/{owner}/{repo}/deployments?environment=production` + `GET /deployments/{id}/statuses` | `created_at`, `sha`, `environment`, status `state = success` |
| Deployment frequency | GitHub (alt.) | `GET /repos/{owner}/{repo}/actions/runs?branch=main&status=success` | deploy workflow `name`, `head_sha`, `run_started_at`, `conclusion` |
| Lead time for changes | GitHub | `GET /repos/{owner}/{repo}/pulls?state=closed` + `GET /pulls/{number}/commits` | `merged_at`, `merge_commit_sha`, earliest commit `author.date` |
| Lead time for changes | GitHub | Deployments (above), joined on `sha` | deployment `created_at` minus first commit date |
| Change failure rate | ServiceNow | `GET /api/now/table/change_request` | `number`, `close_code`, `close_notes`, `work_end`, `correlation_id` (deployment or commit link) |
| Change failure rate | ServiceNow | `GET /api/now/table/incident?sysparm_query=caused_by!=NULL` | `caused_by` (the change that caused it), `opened_at` |
| Change failure rate | GitHub | `GET /repos/{owner}/{repo}/deployments/{id}/statuses` | `state = failure` or `error`, or a later rollback deployment |
| Time to restore | ServiceNow | `GET /api/now/table/incident` | `opened_at`, `resolved_at`, `priority`, `cmdb_ci` (service), `caused_by` |
| Throughput | GitHub | `GET /repos/{owner}/{repo}/pulls?state=closed&sort=updated` | `merged_at` (not null), `user.login`, `base.ref` |
| Throughput | Jira | `GET /rest/agile/1.0/board/{boardId}/sprint` + `GET /rest/agile/1.0/sprint/{sprintId}/issue` | sprint `startDate`, `endDate`; issue status, story points field |
| Cycle time | Jira | `GET /rest/api/3/search/jql?jql=project=X AND updated>=-1d&expand=changelog` | changelog items where `field = status`: `from`, `to`, `created` |
| Work in progress | Jira | `GET /rest/api/3/search/jql?jql=statusCategory="In Progress"` | `key`, `status`, `assignee`, `updated` |
| Test pass rate | GitHub | `GET /repos/{owner}/{repo}/actions/runs/{run_id}/jobs` | job `name` (test jobs), `conclusion`, `started_at`, `completed_at` |
| Test pass rate | GitHub | `GET /repos/{owner}/{repo}/commits/{ref}/check-runs` | `name`, `conclusion`, `output.summary` |
| Failed-pipeline rate | GitHub | `GET /repos/{owner}/{repo}/actions/runs` | `conclusion = failure` ÷ all completed runs |
| AI assistant usage (optional) | GitHub | `GET /orgs/{org}/copilot/metrics` | daily active and engaged users, suggestions and acceptances (Copilot Business or Enterprise only) |

### GitHub REST API

- **Auth:** fine-grained token or GitHub App; header `Authorization: Bearer …`
- **Paging:** `per_page=100`, follow the `Link` header
- **Rate limits:** `x-ratelimit-remaining`, `x-ratelimit-reset`; retry 403/429 after reset
- **Webhooks:** `pull_request`, `push`, `workflow_run`, `deployment_status`; verify `X-Hub-Signature-256`

### Jira Cloud REST API

- **Auth:** email + API token (basic) or OAuth 2.0
- **Search:** `/rest/api/3/search/jql`, page with `nextPageToken`
- **Sprints and boards:** Jira Software Agile API `/rest/agile/1.0/…`
- **Webhooks:** `jira:issue_created`, `jira:issue_updated` (status changes in `changelog`)

### ServiceNow REST API

- **Table API:** `/api/now/table/{table}` for `incident`, `change_request`, `problem`
- **Filter:** `sysparm_query=sys_updated_on>…`; choose columns with `sysparm_fields`
- **Paging:** `sysparm_limit` + `sysparm_offset`
- **Real-time:** Business Rule with an Outbound REST Message to the webhook receiver

> Endpoints are from the public GitHub REST, Jira Cloud REST and ServiceNow REST API references. Check each one against the current docs when you build, since APIs change. For example, Jira's older `/rest/api/3/search` has been replaced by `/search/jql`.

## Build plan: about 9 working days

Each step makes one line of the CV project section true. Send the CV once the steps it claims are working.

| Step | Work | Days |
| --- | --- | --- |
| Step 0 | Accounts and setup | 0.5 |
| Step 1 | Terraform foundation | 1 |
| Step 2 | Python collectors | 2.5 |
| Step 3 | Webhooks and Pub/Sub | 1 |
| Step 4 | BigQuery and dbt metrics | 2 |
| Step 5 | Tests and usage monitoring | 1 |
| Step 6 | GitHub Actions CI/CD | 1 |
| Step 7 | Dashboard and OKRs | 1 |

## Repository layout

```
eng-metrics-platform/
├── infra/              # Terraform
├── collectors/
│   ├── common/         # paging, retry, BigQuery load
│   ├── github.py
│   ├── jira.py
│   └── servicenow.py
├── webhook_receiver/   # Cloud Run service
├── dbt/
│   ├── models/staging/
│   ├── models/marts/
│   └── tests/
├── dashboards/         # OKR targets, metric notes
├── .github/workflows/  # ci.yml, deploy.yml
└── README.md           # architecture + definitions
```

## Which CV line each step proves

| Step | CV line |
| --- | --- |
| Step 2 | Python collectors for GitHub, Jira and ServiceNow with paging, backoff and incremental loads |
| Step 3 | Signed webhooks to Cloud Run, Pub/Sub and a BigQuery subscription with dead-letter |
| Step 4 | BigQuery raw, staging and marts in dbt; the four DORA metrics plus throughput and quality |
| Step 5 | dbt tests, reconciliation, anomaly checks; usage monitoring and query quotas |
| Step 6 | Terraform deployed by GitHub Actions with Workload Identity Federation |
| Step 7 | Self-service Looker Studio dashboard with OKR tracking |

**Reference to study first:** Google's archived Four Keys project ([dora-team/fourkeys](https://github.com/dora-team/fourkeys)) uses the same webhook, Pub/Sub and BigQuery pattern.
