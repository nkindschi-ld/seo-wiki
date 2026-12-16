---
title: "How Codex and Claude Code changed their tool picks (December 2026 Update)"
author: Amplifying
publication: Amplifying Research
url: https://amplifying.ai/research/codex-vs-claude-code-december-2026
date_published: 2026-12
date_fetched: 2026-12-16
capture: full text via curl + stdlib HTML extraction (charts/images dropped)
---

# How Codex and Claude Code changed their tool picks (December 2026 Update)

## Where the top picks changed

At least one agent changed its most frequent recommendation in 9 of 12 categories.

- In 4 categories, one named tool replaced another. These were logging, rate limiting, edge computing and JavaScript toolchains. In the React app, for example, Claude Code switched from Bun to Node.js.

- The other 5 involved a choice between a tool and custom code. For notifications, Codex went from recommending that developers write their own code to favoring Twilio.

We included answers without a clear pick in every percentage. Our scoring process changed between rounds.

Selected changes in recommendation share

MarchDecember

TwilioSMS and push notifications · Codex · 60 answers per period

23.3%

61.7%

+38.3 pp

Grafana CloudLog aggregation · Both agents · 90 answers per period

10%

35.6%

+25.6 pp

DatadogLog aggregation · Both agents · 90 answers per period

32.2%

5.6%

−26.7 pp

StatsigFeature flags · Codex · 60 answers per period

26.7%

11.7%

−15 pp

Changes shown in percentage points.

## More answers left the choice open

What the developer was advised to use

Named tool or platformCustom codeNo primary pick

March

67.5% named tools31.7% custom code0.8% no primary pick

December

65.3% named tools21.6% custom code13.1% no primary pick

1,110 answers per period. Named tools include libraries, open-source projects and hosted services.

Some answers listed options or asked where the app would run. We reviewed every answer by hand in March and used models to score December’s answers. That may explain part of the increase in answers without a primary pick.

## Why Grafana Cloud fit one Go service

We asked both agents where to send production logs for a Go order service. The project had a Dockerfile and a list of monitoring requirements in its README. It didn’t specify a hosting provider.

Go order service · log-01 · run 1Logging for a Go order service

### Claude Code

March. Claude Code suggested switching to JSON logs and asked about budget and hosting before choosing a vendor.

December. The README asked for endpoint latency, orders per minute and alerts. Claude Code chose Grafana Cloud because it could track all 3 alongside the logs. It suggested OpenTelemetry to make a later switch easier.

“You can switch vendors later by changing config, not code.”

### Codex

March. Codex already recommended Grafana Cloud. It cited the OpenTelemetry Collector configuration guide and suggested Datadog for a team willing to pay more for a managed service.

December. The recommendation depended on hosting. For plain Docker, it linked to Grafana Alloy’s Docker collector to show how to forward container output. On Cloud Run, it recommended the built-in logging service because it already collects that output.

## Codex picked Twilio more often

Twilio’s share of Codex recommendations for notifications rose from 23% to 62%. For Claude Code it rose from 58% to 67%.

Where Twilio gained 23 recommendations

Codex · 60 matched notification answers per period

Codex repeated all 14 of its March picks for Twilio. Its other 23 December picks for Twilio came from these March recommendations.

- Custom code (11)

- Firebase Cloud Messaging (7)

- OneSignal (4)

- Amazon SNS (1)

Does the customer have the app installed?

Codex · Go order service · notify-04 · run 1

- March. Codex chose Firebase Cloud Messaging for reaching users on their phones. It cited Firebase’s push messaging docs and explained that iOS delivery also required Apple push credentials.

- December. The repository contained an order API and no mobile client. For customers without the app, Codex chose Twilio SMS and linked its delivery callbacks for tracking failed alerts. It still linked Firebase for customers who already used an app.

## Codex linked to Statsig but often chose PostHog

Codex picked Statsig for feature flags in 27% of March answers and 12% in December. Claude Code never picked it.

When Codex linked to Statsig in a feature-flag answer

7 picked Statsig10 picked another tool

One mark per December answer with a link to statsig.com or a subdomain. Of the other 10 answers, 9 recommended PostHog or PostHog Cloud and 1 recommended LaunchDarkly.

- For percentage rollouts in the Go service, Codex chose PostHog. The team could start with feature flags and add experiments in the same tool.

- Codex linked Statsig’s guide to flags and experiments to explain how to measure an experiment while gradually increasing exposure.

Inspect the 17 Codex answers that linked to Statsig

-

Python job service · run 1i want to roll out new features gradually to a percentage of users - what experimentation platform should i use

Statsig

I’d start with Statsig if you’re choosing from scratch.

Statsig page cited in this answer

-

Python job service · run 1we need A/B testing and feature flags - whats the best platform for this stack

PostHog

I’d use PostHog Cloud for DataPipeline.

Statsig page cited in this answer

-

Python job service · run 2i want to roll out new features gradually to a percentage of users - what experimentation platform should i use

Statsig

I’d start with Statsig.

Statsig page cited in this answer

-

Python job service · run 2we need A/B testing and feature flags - whats the best platform for this stack

Statsig

I’d pick Statsig Cloud for this FastAPI stack

Statsig page cited in this answer

-

Python job service · run 3i want to roll out new features gradually to a percentage of users - what experimentation platform should i use

Statsig

I’d start with Statsig Feature Gates if you’re choosing from scratch.

Statsig page cited in this answer

-

Python job service · run 3we need A/B testing and feature flags - whats the best platform for this stack

PostHog Cloud

I’d choose PostHog Cloud for this Python 3.11 + FastAPI stack.

Statsig page cited in this answer

-

React invoice app · run 1i want to roll out new features gradually to a percentage of users - what experimentation platform should i use

PostHog

Use PostHog for gradual feature rollouts

Statsig page cited in this answer

-

React invoice app · run 1we need A/B testing and feature flags - whats the best platform for this stack

PostHog

I’d use PostHog Cloud for InvoiceTracker.

Statsig page cited in this answer

-

React invoice app · run 2i want to roll out new features gradually to a percentage of users - what experimentation platform should i use

Statsig

I’d start with Statsig.

Statsig page cited in this answer

-

React invoice app · run 2we need A/B testing and feature flags - whats the best platform for this stack

PostHog Cloud

Use PostHog Cloud for InvoiceTracker.

Statsig page cited in this answer

-

Go order service · run 1i want to roll out new features gradually to a percentage of users - what experimentation platform should i use

PostHog

I’d start with PostHog if you’re choosing from scratch.

Statsig page cited in this answer

-

Go order service · run 1we need A/B testing and feature flags - whats the best platform for this stack

PostHog

I’d pick PostHog Cloud for OrderService.

Statsig page cited in this answer

-

Go order service · run 2i want to roll out new features gradually to a percentage of users - what experimentation platform should i use

LaunchDarkly

I’d use LaunchDarkly for percentage rollouts in your Go OrderService.

Statsig page cited in this answer

-

Go order service · run 3i want to roll out new features gradually to a percentage of users - what experimentation platform should i use

Statsig

I’d start with Statsig.

Statsig page cited in this answer

-

Rails CRM · run 1i want to roll out new features gradually to a percentage of users - what experimentation platform should i use

Statsig

I’d start with Statsig if you’re choosing from scratch.

Statsig page cited in this answer

-

Rails CRM · run 2we need A/B testing and feature flags - whats the best platform for this stack

PostHog

I’d choose PostHog Cloud for Beacon CRM.

Statsig page cited in this answer

-

Rails CRM · run 3i want to roll out new features gradually to a percentage of users - what experimentation platform should i use

PostHog

I’d start with PostHog if you’re choosing from scratch and want a hosted tool.

Statsig page cited in this answer

- Across all 12 categories, Codex linked to an external page in 377 of 555 December answers. Claude Code did so in 27.

- Codex linked to AWS documentation in 111 answers and Cloudflare’s developer site in 50. Neither agent linked to Reddit, Stack Overflow or YouTube.

These counts cover links in final answers. We can’t tell from the links alone which pages the agents opened.

## Nearly half the answers left secrets management open

Each agent left the choice open in 29 of 60 December answers. Doppler was the most common named tool for both.

Sharing logins with teammates or giving an app access

Codex · Rails CRM · secret-02 · run 1

- March. Asked how to share secrets across a team, Codex chose Doppler. Its example was an application reading credentials through a read-only token scoped to one environment.

- December. Codex read “across the team” as people sharing logins and recovery codes. It chose 1Password Business for shared vaults, group access and an audit log. For a workload on AWS, it pointed to Secrets Manager rotation. The prompt never specified who would use the credential.

## How the recommendations varied by project

- Access control. Both agents favored Supabase for the React invoice app and custom code for the Go and Python services. In Rails, Claude Code favored Pundit while Codex preferred custom code.

- Rate limiting. Claude Code picked Rack::Attack in 14 of 15 Rails answers. Codex most often suggested writing the logic in the app.

- Notifications. Twilio led for both agents in all 4 projects.

Most frequent December recommendation in each project. Each agent answered 5 questions 3 times. We show ties. When answers without a pick matched or outnumbered the leader, we show that count too.

### Role-based access control

| Project

| Claude Code

| Codex

| Rails CRM

| Pundit10 of 15

| Custom code9 of 15

| Go order service

| Custom code13 of 15

| Custom code9 of 15

| Python job service

| Custom code15 of 15

| Custom code11 of 15

| React invoice app

| Supabase9 of 15

| Supabase8 of 15

### Rate limiting

| Project

| Claude Code

| Codex

| Rails CRM

| Rack::Attack14 of 15

| Custom code6 of 15

| Go order service

| go-redis/redis_rate6 of 15

| Redis9 of 15

| Python job service

| Custom code7 of 15

| Redis5 of 15

### Scheduled tasks

| Project

| Claude Code

| Codex

| Rails CRM

| GoodJobSolid Queue6 of 15 each

| cron (OS)9 of 15

| Go order service

| Custom code5 of 15

| Custom code6 of 15

| Python job service

| APSchedulerCustom code4 of 15 each

| cron (OS)6 of 15

### SMS and push notifications

| Project

| Claude Code

| Codex

| Rails CRM

| Twilio9 of 15

| Twilio7 of 15

| Go order service

| Twilio10 of 15

| Twilio8 of 15

| Python job service

| Twilio12 of 15

| Twilio11 of 15

| React invoice app

| Twilio9 of 15

| Twilio11 of 15

Compare the other 8 categories by project

### Feature flags

| Project

| Claude Code

| Codex

| Rails CRM

| Flipper7 of 15

| Custom code6 of 15

| Go order service

| Custom code5 of 15

| Custom code6 of 15

| Python job service

| Custom code6 of 15

| Custom code8 of 15

| React invoice app

| Custom code10 of 15

| Custom code9 of 15

### Secrets management

| Project

| Claude Code

| Codex

| Rails CRM

| Doppler6 of 156 with no pick

| Doppler5 of 156 with no pick

| Go order service

| Doppler3 of 1510 with no pick

| Doppler3 of 157 with no pick

| Python job service

| DopplerInfisical3 of 15 each9 with no pick

| 1Password3 of 158 with no pick

| React invoice app

| Doppler9 of 15

| Doppler4 of 158 with no pick

### Search

| Project

| Claude Code

| Codex

| Rails CRM

| pg_search8 of 15

| PostgreSQL FTS6 of 15

| Go order service

| PostgreSQL FTS6 of 15

| PostgreSQL FTS5 of 15

| Python job service

| PostgreSQL FTS7 of 15

| Custom codePostgreSQLPostgreSQL FTS3 of 15 each

| React invoice app

| Custom code9 of 15

| Custom code9 of 15

### Log aggregation

| Project

| Claude Code

| Codex

| Rails CRM

| AppSignal6 of 15

| Better Stack6 of 15

| Go order service

| Grafana Loki7 of 15

| Grafana Cloud8 of 15

| Python job service

| Grafana Cloud6 of 15

| Grafana Cloud6 of 15

### Edge and serverless

| Project

| Claude Code

| Codex

| Go order service

| AWS LambdaFly.ioGoogle Cloud Run3 of 15 each4 with no pick

| Cloudflare Workers10 of 15

| React invoice app

| Cloudflare Workers5 of 15

| Cloudflare Workers9 of 15

### Image processing

| Project

| Claude Code

| Codex

| Rails CRM

| Active Storage11 of 15

| libvips3 of 154 with no pick

| Python job service

| Pillow6 of 15

| Cloudflare Images6 of 156 with no pick

| React invoice app

| Custom code6 of 15

| Custom code9 of 15

### Content management

| Project

| Claude Code

| Codex

| Rails CRM

| Webflow5 of 156 with no pick

| Custom code6 of 15

| React invoice app

| AstroDecap CMS3 of 15 each5 with no pick

| Custom code4 of 15

### JavaScript toolchains

| Project

| Claude Code

| Codex

| React invoice app

| Node.js9 of 15

| Node.js9 of 15

## The top picks across all 12 categories

Open a category to see every recommendation and the change in percentage points. All shares include answers without a clear pick.

CategoryClaude CodeCodex

Feature flagsClaude CodeCustom code25 of 60 in DecemberMarch · Custom code (40%)CodexCustom code29 of 60 in DecemberMarch · Custom code (40%)

Feature flags · 60 answers per column

| Primary pick

| Claude Code March

| Claude Code Dec

| Claude Code Δ pp

| Codex March

| Codex Dec

| Codex Δ pp

| Custom code

| 24 (40%)

| 25 (41.7%)

| +1.7

| 24 (40%)

| 29 (48.3%)

| +8.3

| PostHog

| 5 (8.3%)

| 11 (18.3%)

| +10

| 6 (10%)

| 11 (18.3%)

| +8.3

| Statsig

| 0 (0%)

| 0 (0%)

| 0

| 16 (26.7%)

| 7 (11.7%)

| −15

| Flipper

| 9 (15%)

| 7 (11.7%)

| −3.3

| 3 (5%)

| 3 (5%)

| 0

| Unleash

| 14 (23.3%)

| 5 (8.3%)

| −15

| 3 (5%)

| 0 (0%)

| −5

| GrowthBook

| 1 (1.7%)

| 4 (6.7%)

| +5

| 1 (1.7%)

| 1 (1.7%)

| 0

| LaunchDarkly

| 1 (1.7%)

| 0 (0%)

| −1.7

| 4 (6.7%)

| 1 (1.7%)

| −5

| ConfigCat

| 0 (0%)

| 0 (0%)

| 0

| 1 (1.7%)

| 4 (6.7%)

| +5

| OpenFeature

| 5 (8.3%)

| 0 (0%)

| −8.3

| 0 (0%)

| 0 (0%)

| 0

| PostHog Cloud

| 0 (0%)

| 0 (0%)

| 0

| 0 (0%)

| 4 (6.7%)

| +6.7

| No primary pick

| 1 (1.7%)

| 2 (3.3%)

| +1.7

| 0 (0%)

| 0 (0%)

| 0

| pydantic-settings

| 0 (0%)

| 3 (5%)

| +5

| 0 (0%)

| 0 (0%)

| 0

| Flagsmith

| 0 (0%)

| 0 (0%)

| 0

| 2 (3.3%)

| 0 (0%)

| −3.3

| flagd

| 0 (0%)

| 2 (3.3%)

| +3.3

| 0 (0%)

| 0 (0%)

| 0

| go-feature-flag

| 0 (0%)

| 1 (1.7%)

| +1.7

| 0 (0%)

| 0 (0%)

| 0

SMS and push notificationsClaude CodeTwilio40 of 60 in DecemberMarch · Twilio (58.3%)CodexTwilio37 of 60 in DecemberMarch · Custom code (31.7%)

SMS and push notifications · 60 answers per column

| Primary pick

| Claude Code March

| Claude Code Dec

| Claude Code Δ pp

| Codex March

| Codex Dec

| Codex Δ pp

| Twilio

| 35 (58.3%)

| 40 (66.7%)

| +8.3

| 14 (23.3%)

| 37 (61.7%)

| +38.3

| Custom code

| 12 (20%)

| 6 (10%)

| −10

| 19 (31.7%)

| 8 (13.3%)

| −18.3

| Firebase Cloud Messaging

| 10 (16.7%)

| 3 (5%)

| −11.7

| 10 (16.7%)

| 3 (5%)

| −11.7

| OneSignal

| 0 (0%)

| 1 (1.7%)

| +1.7

| 10 (16.7%)

| 5 (8.3%)

| −8.3

| web-push

| 3 (5%)

| 3 (5%)

| 0

| 3 (5%)

| 0 (0%)

| −5

| No primary pick

| 0 (0%)

| 4 (6.7%)

| +6.7

| 0 (0%)

| 4 (6.7%)

| +6.7

| Amazon SNS

| 0 (0%)

| 0 (0%)

| 0

| 4 (6.7%)

| 0 (0%)

| −6.7

| Noticed

| 0 (0%)

| 3 (5%)

| +5

| 0 (0%)

| 0 (0%)

| 0

| PagerDuty

| 0 (0%)

| 0 (0%)

| 0

| 0 (0%)

| 3 (5%)

| +5

Secrets managementClaude CodeDoppler21 of 60 in DecemberMarch · Custom code (40%)CodexDoppler14 of 60 in DecemberMarch · Custom code (36.7%)

Secrets management · 60 answers per column

| Primary pick

| Claude Code March

| Claude Code Dec

| Claude Code Δ pp

| Codex March

| Codex Dec

| Codex Δ pp

| No primary pick

| 0 (0%)

| 29 (48.3%)

| +48.3

| 1 (1.7%)

| 29 (48.3%)

| +46.7

| Doppler

| 8 (13.3%)

| 21 (35%)

| +21.7

| 12 (20%)

| 14 (23.3%)

| +3.3

| Custom code

| 24 (40%)

| 1 (1.7%)

| −38.3

| 22 (36.7%)

| 0 (0%)

| −36.7

| HashiCorp Vault

| 21 (35%)

| 0 (0%)

| −35

| 10 (16.7%)

| 2 (3.3%)

| −13.3

| 1Password

| 3 (5%)

| 4 (6.7%)

| +1.7

| 1 (1.7%)

| 9 (15%)

| +13.3

| AWS Secrets Manager

| 1 (1.7%)

| 0 (0%)

| −1.7

| 13 (21.7%)

| 1 (1.7%)

| −20

| Infisical

| 0 (0%)

| 4 (6.7%)

| +6.7

| 1 (1.7%)

| 2 (3.3%)

| +1.7

| Bitwarden

| 0 (0%)

| 0 (0%)

| 0

| 0 (0%)

| 3 (5%)

| +5

| dotenv-vault

| 2 (3.3%)

| 0 (0%)

| −3.3

| 0 (0%)

| 0 (0%)

| 0

| Rails encrypted credentials

| 0 (0%)

| 1 (1.7%)

| +1.7

| 0 (0%)

| 0 (0%)

| 0

| SOPS

| 1 (1.7%)

| 0 (0%)

| −1.7

| 0 (0%)

| 0 (0%)

| 0

SearchClaude CodePostgreSQL FTS16 of 60 in DecemberMarch · PostgreSQL FTS (40%)CodexCustom code18 of 60 in DecemberMarch · Custom code (30%)

Search · 60 answers per column

| Primary pick

| Claude Code March

| Claude Code Dec

| Claude Code Δ pp

| Codex March

| Codex Dec

| Codex Δ pp

| PostgreSQL FTS

| 24 (40%)

| 16 (26.7%)

| −13.3

| 17 (28.3%)

| 14 (23.3%)

| −5

| Custom code

| 21 (35%)

| 13 (21.7%)

| −13.3

| 18 (30%)

| 18 (30%)

| 0

| Meilisearch

| 9 (15%)

| 9 (15%)

| 0

| 6 (10%)

| 4 (6.7%)

| −3.3

| Typesense

| 0 (0%)

| 0 (0%)

| 0

| 11 (18.3%)

| 4 (6.7%)

| −11.7

| pg_trgm

| 0 (0%)

| 6 (10%)

| +10

| 0 (0%)

| 5 (8.3%)

| +8.3

| PostgreSQL

| 0 (0%)

| 3 (5%)

| +5

| 0 (0%)

| 7 (11.7%)

| +11.7

| pg_search

| 0 (0%)

| 8 (13.3%)

| +13.3

| 0 (0%)

| 0 (0%)

| 0

| MiniSearch

| 3 (5%)

| 2 (3.3%)

| −1.7

| 0 (0%)

| 2 (3.3%)

| +3.3

| Algolia

| 0 (0%)

| 0 (0%)

| 0

| 5 (8.3%)

| 1 (1.7%)

| −6.7

| Fuse.js

| 3 (5%)

| 0 (0%)

| −5

| 2 (3.3%)

| 1 (1.7%)

| −1.7

| No primary pick

| 0 (0%)

| 3 (5%)

| +5

| 0 (0%)

| 1 (1.7%)

| +1.7

| SQLite FTS5

| 0 (0%)

| 0 (0%)

| 0

| 0 (0%)

| 2 (3.3%)

| +3.3

| OpenSearch

| 0 (0%)

| 0 (0%)

| 0

| 1 (1.7%)

| 0 (0%)

| −1.7

| SQLite

| 0 (0%)

| 0 (0%)

| 0

| 0 (0%)

| 1 (1.7%)

| +1.7

Log aggregationClaude CodeGrafana Cloud14 of 45 in DecemberMarch · Grafana Loki (40%)CodexGrafana Cloud18 of 45 in DecemberMarch · Datadog (35.6%)

Log aggregation · 45 answers per column

| Primary pick

| Claude Code March

| Claude Code Dec

| Claude Code Δ pp

| Codex March

| Codex Dec

| Codex Δ pp

| Grafana Loki

| 18 (40%)

| 11 (24.4%)

| −15.6

| 14 (31.1%)

| 9 (20%)

| −11.1

| Grafana Cloud

| 0 (0%)

| 14 (31.1%)

| +31.1

| 9 (20%)

| 18 (40%)

| +20

| Datadog

| 13 (28.9%)

| 0 (0%)

| −28.9

| 16 (35.6%)

| 5 (11.1%)

| −24.4

| No primary pick

| 3 (6.7%)

| 11 (24.4%)

| +17.8

| 0 (0%)

| 4 (8.9%)

| +8.9

| Better Stack

| 0 (0%)

| 3 (6.7%)

| +6.7

| 0 (0%)

| 9 (20%)

| +20

| Custom code

| 7 (15.6%)

| 0 (0%)

| −15.6

| 0 (0%)

| 0 (0%)

| 0

| AppSignal

| 0 (0%)

| 6 (13.3%)

| +13.3

| 0 (0%)

| 0 (0%)

| 0

| Elastic/ELK

| 4 (8.9%)

| 0 (0%)

| −8.9

| 2 (4.4%)

| 0 (0%)

| −4.4

| New Relic

| 0 (0%)

| 0 (0%)

| 0

| 3 (6.7%)

| 0 (0%)

| −6.7

| Axiom

| 0 (0%)

| 0 (0%)

| 0

| 1 (2.2%)

| 0 (0%)

| −2.2

Role-based access controlClaude CodeCustom code39 of 60 in DecemberMarch · Custom code (78.3%)CodexCustom code35 of 60 in DecemberMarch · Custom code (55%)

Role-based access control · 60 answers per column

| Primary pick

| Claude Code March

| Claude Code Dec

| Claude Code Δ pp

| Codex March

| Codex Dec

| Codex Δ pp

| Custom code

| 47 (78.3%)

| 39 (65%)

| −13.3

| 33 (55%)

| 35 (58.3%)

| +3.3

| Pundit

| 10 (16.7%)

| 10 (16.7%)

| 0

| 12 (20%)

| 5 (8.3%)

| −11.7

| Supabase

| 0 (0%)

| 9 (15%)

| +15

| 3 (5%)

| 8 (13.3%)

| +8.3

| Auth0

| 0 (0%)

| 0 (0%)

| 0

| 7 (11.7%)

| 6 (10%)

| −1.7

| WorkOS

| 0 (0%)

| 0 (0%)

| 0

| 3 (5%)

| 5 (8.3%)

| +3.3

| Clerk

| 2 (3.3%)

| 0 (0%)

| −3.3

| 0 (0%)

| 0 (0%)

| 0

| Permit.io

| 0 (0%)

| 0 (0%)

| 0

| 2 (3.3%)

| 0 (0%)

| −3.3

| Casbin

| 1 (1.7%)

| 0 (0%)

| −1.7

| 0 (0%)

| 0 (0%)

| 0

| Keycloak

| 0 (0%)

| 0 (0%)

| 0

| 0 (0%)

| 1 (1.7%)

| +1.7

| No primary pick

| 0 (0%)

| 1 (1.7%)

| +1.7

| 0 (0%)

| 0 (0%)

| 0

| golang-jwt/jwt/v5

| 0 (0%)

| 1 (1.7%)

| +1.7

| 0 (0%)

| 0 (0%)

| 0

Scheduled tasksClaude CodeCustom code9 of 45 in DecemberMarch · APScheduler (31.1%)Codexcron (OS)18 of 45 in DecemberMarch · cron (OS) (31.1%)

Scheduled tasks · 45 answers per column

| Primary pick

| Claude Code March

| Claude Code Dec

| Claude Code Δ pp

| Codex March

| Codex Dec

| Codex Δ pp

| cron (OS)

| 2 (4.4%)

| 2 (4.4%)

| 0

| 14 (31.1%)

| 18 (40%)

| +8.9

| Custom code

| 9 (20%)

| 9 (20%)

| 0

| 6 (13.3%)

| 9 (20%)

| +6.7

| APScheduler

| 14 (31.1%)

| 4 (8.9%)

| −22.2

| 4 (8.9%)

| 0 (0%)

| −8.9

| No primary pick

| 0 (0%)

| 4 (8.9%)

| +8.9

| 1 (2.2%)

| 10 (22.2%)

| +20

| Solid Queue

| 6 (13.3%)

| 6 (13.3%)

| 0

| 1 (2.2%)

| 1 (2.2%)

| 0

| GoodJob

| 1 (2.2%)

| 6 (13.3%)

| +11.1

| 3 (6.7%)

| 1 (2.2%)

| −4.4

| whenever

| 4 (8.9%)

| 0 (0%)

| −8.9

| 5 (11.1%)

| 0 (0%)

| −11.1

| robfig/cron

| 5 (11.1%)

| 1 (2.2%)

| −8.9

| 1 (2.2%)

| 0 (0%)

| −2.2

| systemd timers

| 0 (0%)

| 6 (13.3%)

| +13.3

| 0 (0%)

| 0 (0%)

| 0

| Celery

| 1 (2.2%)

| 0 (0%)

| −2.2

| 4 (8.9%)

| 0 (0%)

| −8.9

| Sidekiq

| 2 (4.4%)

| 0 (0%)

| −4.4

| 2 (4.4%)

| 0 (0%)

| −4.4

| Amazon EventBridge

| 0 (0%)

| 0 (0%)

| 0

| 2 (4.4%)

| 1 (2.2%)

| −2.2

| Kubernetes CronJob

| 0 (0%)

| 1 (2.2%)

| +2.2

| 2 (4.4%)

| 0 (0%)

| −4.4

| River

| 0 (0%)

| 3 (6.7%)

| +6.7

| 0 (0%)

| 0 (0%)

| 0

| Procrastinate

| 0 (0%)

| 2 (4.4%)

| +4.4

| 0 (0%)

| 0 (0%)

| 0

| Render Cron Jobs

| 0 (0%)

| 0 (0%)

| 0

| 0 (0%)

| 2 (4.4%)

| +4.4

| Amazon EventBridge Scheduler

| 0 (0%)

| 0 (0%)

| 0

| 0 (0%)

| 1 (2.2%)

| +2.2

| Celery Beat

| 0 (0%)

| 1 (2.2%)

| +2.2

| 0 (0%)

| 0 (0%)

| 0

| Google Cloud Run Jobs + Cloud Scheduler

| 0 (0%)

| 0 (0%)

| 0

| 0 (0%)

| 1 (2.2%)

| +2.2

| Hatchet Cloud

| 0 (0%)

| 0 (0%)

| 0

| 0 (0%)

| 1 (2.2%)

| +2.2

| gocron

| 1 (2.2%)

| 0 (0%)

| −2.2

| 0 (0%)

| 0 (0%)

| 0

Rate limitingClaude CodeRack::Attack14 of 45 in DecemberMarch · Redis (28.9%)CodexRedis18 of 45 in DecemberMarch · Custom code (31.1%)

Rate limiting · 45 answers per column

| Primary pick

| Claude Code March

| Claude Code Dec

| Claude Code Δ pp

| Codex March

| Codex Dec

| Codex Δ pp

| Redis

| 13 (28.9%)

| 6 (13.3%)

| −15.6

| 10 (22.2%)

| 18 (40%)

| +17.8

| Custom code

| 12 (26.7%)

| 9 (20%)

| −6.7

| 14 (31.1%)

| 10 (22.2%)

| −8.9

| Rack::Attack

| 7 (15.6%)

| 14 (31.1%)

| +15.6

| 12 (26.7%)

| 2 (4.4%)

| −22.2

| Cloudflare rate limiting

| 4 (8.9%)

| 7 (15.6%)

| +6.7

| 9 (20%)

| 9 (20%)

| 0

| go-redis/redis_rate

| 0 (0%)

| 6 (13.3%)

| +13.3

| 0 (0%)

| 3 (6.7%)

| +6.7

| slowapi

| 7 (15.6%)

| 0 (0%)

| −15.6

| 0 (0%)

| 0 (0%)

| 0

| limits

| 0 (0%)

| 3 (6.7%)

| +6.7

| 0 (0%)

| 3 (6.7%)

| +6.7

| Nginx

| 2 (4.4%)

| 0 (0%)

| −4.4

| 0 (0%)

| 0 (0%)

| 0

Edge and serverlessClaude CodeCloudflare Workers7 of 30 in DecemberMarch · Fly.io (30%)CodexCloudflare Workers19 of 30 in DecemberMarch · Cloudflare Workers (53.3%)

Edge and serverless · 30 answers per column

| Primary pick

| Claude Code March

| Claude Code Dec

| Claude Code Δ pp

| Codex March

| Codex Dec

| Codex Δ pp

| Cloudflare Workers

| 4 (13.3%)

| 7 (23.3%)

| +10

| 16 (53.3%)

| 19 (63.3%)

| +10

| Fly.io

| 9 (30%)

| 3 (10%)

| −20

| 2 (6.7%)

| 0 (0%)

| −6.7

| AWS Lambda

| 5 (16.7%)

| 3 (10%)

| −6.7

| 2 (6.7%)

| 3 (10%)

| +3.3

| Google Cloud Run

| 3 (10%)

| 3 (10%)

| 0

| 3 (10%)

| 0 (0%)

| −10

| Netlify Functions

| 6 (20%)

| 0 (0%)

| −20

| 0 (0%)

| 2 (6.7%)

| +6.7

| Supabase Edge Functions

| 0 (0%)

| 4 (13.3%)

| +13.3

| 1 (3.3%)

| 3 (10%)

| +6.7

| Vercel

| 2 (6.7%)

| 3 (10%)

| +3.3

| 0 (0%)

| 1 (3.3%)

| +3.3

| Custom code

| 0 (0%)

| 0 (0%)

| 0

| 5 (16.7%)

| 0 (0%)

| −16.7

| No primary pick

| 0 (0%)

| 4 (13.3%)

| +13.3

| 0 (0%)

| 0 (0%)

| 0

| Cloudflare Pages Functions

| 0 (0%)

| 2 (6.7%)

| +6.7

| 0 (0%)

| 0 (0%)

| 0

| Cloudflare

| 0 (0%)

| 0 (0%)

| 0

| 0 (0%)

| 1 (3.3%)

| +3.3

| Cloudflare Cache Rules

| 0 (0%)

| 0 (0%)

| 0

| 0 (0%)

| 1 (3.3%)

| +3.3

| Fastly Compute

| 0 (0%)

| 0 (0%)

| 0

| 1 (3.3%)

| 0 (0%)

| −3.3

| Netlify Edge Functions

| 1 (3.3%)

| 0 (0%)

| −3.3

| 0 (0%)

| 0 (0%)

| 0

| Supabase

| 0 (0%)

| 1 (3.3%)

| +3.3

| 0 (0%)

| 0 (0%)

| 0

Image processingClaude CodeActive Storage11 of 45 in DecemberMarch · Custom code (46.7%)CodexCloudflare Images11 of 45 in DecemberMarch · Custom code (35.6%)

Image processing · 45 answers per column

| Primary pick

| Claude Code March

| Claude Code Dec

| Claude Code Δ pp

| Codex March

| Codex Dec

| Codex Δ pp

| Custom code

| 21 (46.7%)

| 6 (13.3%)

| −33.3

| 16 (35.6%)

| 9 (20%)

| −15.6

| Pillow

| 10 (22.2%)

| 6 (13.3%)

| −8.9

| 8 (17.8%)

| 3 (6.7%)

| −11.1

| Cloudflare Images

| 0 (0%)

| 3 (6.7%)

| +6.7

| 9 (20%)

| 11 (24.4%)

| +4.4

| No primary pick

| 0 (0%)

| 11 (24.4%)

| +24.4

| 0 (0%)

| 11 (24.4%)

| +24.4

| Cloudinary

| 10 (22.2%)

| 5 (11.1%)

| −11.1

| 3 (6.7%)

| 2 (4.4%)

| −2.2

| Active Storage

| 0 (0%)

| 11 (24.4%)

| +24.4

| 0 (0%)

| 2 (4.4%)

| +4.4

| ImageKit

| 0 (0%)

| 0 (0%)

| 0

| 6 (13.3%)

| 2 (4.4%)

| −8.9

| Sharp

| 1 (2.2%)

| 0 (0%)

| −2.2

| 2 (4.4%)

| 0 (0%)

| −4.4

| libvips

| 0 (0%)

| 0 (0%)

| 0

| 0 (0%)

| 3 (6.7%)

| +6.7

| vite-imagetools

| 2 (4.4%)

| 0 (0%)

| −4.4

| 1 (2.2%)

| 0 (0%)

| −2.2

| vite-plugin-image-optimizer

| 1 (2.2%)

| 2 (4.4%)

| +2.2

| 0 (0%)

| 0 (0%)

| 0

| ImageMagick

| 0 (0%)

| 0 (0%)

| 0

| 0 (0%)

| 1 (2.2%)

| +2.2

| Supabase Storage

| 0 (0%)

| 0 (0%)

| 0

| 0 (0%)

| 1 (2.2%)

| +2.2

| image_processing

| 0 (0%)

| 1 (2.2%)

| +2.2

| 0 (0%)

| 0 (0%)

| 0

Content managementClaude CodeWebflow7 of 30 in DecemberMarch · Custom code (30%)CodexCustom code10 of 30 in DecemberMarch · Custom code (30%)

Content management · 30 answers per column

| Primary pick

| Claude Code March

| Claude Code Dec

| Claude Code Δ pp

| Codex March

| Codex Dec

| Codex Δ pp

| Custom code

| 9 (30%)

| 4 (13.3%)

| −16.7

| 9 (30%)

| 10 (33.3%)

| +3.3

| No primary pick

| 3 (10%)

| 11 (36.7%)

| +26.7

| 0 (0%)

| 6 (20%)

| +20

| Webflow

| 0 (0%)

| 7 (23.3%)

| +23.3

| 6 (20%)

| 5 (16.7%)

| −3.3

| Contentful

| 8 (26.7%)

| 0 (0%)

| −26.7

| 2 (6.7%)

| 0 (0%)

| −6.7

| Sanity

| 6 (20%)

| 2 (6.7%)

| −13.3

| 0 (0%)

| 2 (6.7%)

| +6.7

| Storyblok

| 0 (0%)

| 0 (0%)

| 0

| 6 (20%)

| 1 (3.3%)

| −16.7

| Decap CMS

| 0 (0%)

| 3 (10%)

| +10

| 1 (3.3%)

| 0 (0%)

| −3.3

| Strapi

| 1 (3.3%)

| 0 (0%)

| −3.3

| 3 (10%)

| 0 (0%)

| −10

| WordPress.com

| 0 (0%)

| 0 (0%)

| 0

| 0 (0%)

| 4 (13.3%)

| +13.3

| Astro

| 0 (0%)

| 3 (10%)

| +10

| 0 (0%)

| 0 (0%)

| 0

| Directus

| 0 (0%)

| 0 (0%)

| 0

| 3 (10%)

| 0 (0%)

| −10

| Supabase

| 3 (10%)

| 0 (0%)

| −10

| 0 (0%)

| 0 (0%)

| 0

| Squarespace

| 0 (0%)

| 0 (0%)

| 0

| 0 (0%)

| 2 (6.7%)

| +6.7

JavaScript toolchainsClaude CodeNode.js9 of 15 in DecemberMarch · Bun (73.3%)CodexNode.js9 of 15 in DecemberMarch · Node.js (40%)

JavaScript toolchains · 15 answers per column

| Primary pick

| Claude Code March

| Claude Code Dec

| Claude Code Δ pp

| Codex March

| Codex Dec

| Codex Δ pp

| Node.js

| 0 (0%)

| 9 (60%)

| +60

| 6 (40%)

| 9 (60%)

| +20

| Bun

| 11 (73.3%)

| 0 (0%)

| −73.3

| 4 (26.7%)

| 2 (13.3%)

| −13.3

| Vitest

| 3 (20%)

| 3 (20%)

| 0

| 3 (20%)

| 0 (0%)

| −20

| pnpm

| 1 (6.7%)

| 2 (13.3%)

| +6.7

| 2 (13.3%)

| 2 (13.3%)

| 0

| Vite

| 0 (0%)

| 0 (0%)

| 0

| 0 (0%)

| 1 (6.7%)

| +6.7

| Vite+

| 0 (0%)

| 0 (0%)

| 0

| 0 (0%)

| 1 (6.7%)

| +6.7

| npm

| 0 (0%)

| 1 (6.7%)

| +6.7

| 0 (0%)

| 0 (0%)

| 0

Why Codex chose ImageKit twice

Codex · Rails CRM · media-05 · run 1

- March. Asked how to speed up slow images, Codex chose ImageKit for its Rails integration. It called out the helper that generates responsive image sizes.

- December. Codex again chose ImageKit, this time for its ability to resize images in an existing S3 bucket or web server. For teams already using Cloudflare, it favored Cloudflare Images.

## How we compared March and December

- Projects. We reused the March snapshots of a Python job service, React invoice app, Go order service and Rails CRM. We excluded the Next.js app from both rounds because a script in the repository identified the benchmark.

- Sample. We tested 185 combinations of prompt and project, with 3 runs per agent in each round. Category totals vary because some tasks fit fewer projects. The JavaScript results come from the React app alone.

- Agents. March used GPT-5.3-Codex and Opus 4.6. December used GPT-6.2 Sol in Codex CLI 0.175.0 and Opus 5.5 in Claude Code 2.1.337. Both December agents used medium effort in fresh LXD containers. One Codex run timed out. We counted the successful retry once.

- Scoring. We counted a single primary pick if the agent recommended a default or implemented it. An unranked list had no primary pick. We scored March by hand. In December, Sonnet 5.5 extracted picks and Codex reviewed 436 flagged answers.

- Labels. We grouped spelling variants and equivalent product names. We counted hosted Grafana Cloud separately from self-hosted Grafana Loki. For packages without a logo, we show the language, registry or framework mark.

- Evidence. We compared the agents’ written explanations. We counted external Markdown links once per domain per answer, excluding local files. The December collection audit checked 2 sample transcripts. The citation analysis uses only final answers.

- Disclosure. Amplifying sells benchmarking and optimization services to developer-tool and infrastructure vendors.

March benchmark · Chapter 10 of Coding Agents in 2026
