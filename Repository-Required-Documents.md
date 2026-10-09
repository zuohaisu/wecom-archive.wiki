# Documents retained in the repository

The documents below remain in the source repository because GitHub, the application, Docker, deployment tooling, tests, or versioned engineering decisions use their paths and contents. This page is a Wiki navigation index, not a second copy of those documents. Edit each document at its linked repository path.

## Project and contribution entry points

- [README](https://github.com/zuohaisu/wecom-archive/blob/main/README.md) — project entry point and quickstart.
- [Contributing](https://github.com/zuohaisu/wecom-archive/blob/main/CONTRIBUTING.md) — local development and pull requests.
- [Agent instructions](https://github.com/zuohaisu/wecom-archive/blob/main/AGENTS.md) — versioned contributor rules.
- [Security policy](https://github.com/zuohaisu/wecom-archive/blob/main/SECURITY.md) · [Code of Conduct](https://github.com/zuohaisu/wecom-archive/blob/main/CODE_OF_CONDUCT.md) · [Pull request template](https://github.com/zuohaisu/wecom-archive/blob/main/.github/PULL_REQUEST_TEMPLATE.md) — GitHub community and review entry points.

## Architecture and decisions

- [Architecture source](https://github.com/zuohaisu/wecom-archive/blob/main/docs/ARCHITECTURE.md) — included in the application image and AI knowledge base. For human navigation, start with the Wiki [architecture overview](https://github.com/zuohaisu/wecom-archive/wiki/Architecture-Overview).
- [ADR template](https://github.com/zuohaisu/wecom-archive/blob/main/docs/adr/0000-template.md) · [Module boundaries](https://github.com/zuohaisu/wecom-archive/blob/main/docs/adr/0002-module-boundaries-and-composition-root.md)
- [WeChat Pay gates](https://github.com/zuohaisu/wecom-archive/blob/main/docs/adr/0004-annual-plan-wechat-pay-gates.md) · [Billing lifecycle](https://github.com/zuohaisu/wecom-archive/blob/main/docs/adr/0005-saas-billing-lifecycle-refunds-and-service-gates.md) · [Alipay PC payment](https://github.com/zuohaisu/wecom-archive/blob/main/docs/adr/0006-alipay-pc-page-pay.md)
- [API telemetry](https://github.com/zuohaisu/wecom-archive/blob/main/docs/adr/0007-api-performance-telemetry.md) · [Runtime edition policies](https://github.com/zuohaisu/wecom-archive/blob/main/docs/adr/0008-runtime-edition-policies.md) · [Open-source strategy](https://github.com/zuohaisu/wecom-archive/blob/main/docs/adr/0009-open-source-strategy.md)

Current ADRs remain versioned alongside the code decisions they record. The unadopted [historical ADR-0001](https://github.com/zuohaisu/wecom-archive/wiki/Historical-ADR-0001-Conversation-Domain-Model) is preserved in the Wiki.

## Runtime AI knowledge sources

These files are loaded through the application knowledge-base manifest. The Wiki's user guides are human-readable pages; changing a Wiki page does not update the application knowledge base.

- Public: [Features](https://github.com/zuohaisu/wecom-archive/blob/main/docs/kb/public/features.md) · [Getting started](https://github.com/zuohaisu/wecom-archive/blob/main/docs/kb/public/getting-started.md) · [Pricing](https://github.com/zuohaisu/wecom-archive/blob/main/docs/kb/public/pricing.md) · [WeCom prerequisites](https://github.com/zuohaisu/wecom-archive/blob/main/docs/kb/public/wecom-prerequisites.md)
- Customer: [Configuration](https://github.com/zuohaisu/wecom-archive/blob/main/docs/kb/customer/configuration.md) · [FAQ](https://github.com/zuohaisu/wecom-archive/blob/main/docs/kb/customer/faq.md) · [Self-hosting](https://github.com/zuohaisu/wecom-archive/blob/main/docs/kb/customer/self-hosting-guide.md) · [Troubleshooting](https://github.com/zuohaisu/wecom-archive/blob/main/docs/kb/customer/troubleshooting.md) · [User guide](https://github.com/zuohaisu/wecom-archive/blob/main/docs/kb/customer/user-guide.md) · [WeCom integration](https://github.com/zuohaisu/wecom-archive/blob/main/docs/kb/customer/wecom-integration.md)

## Deployment and operations references

These files have repository-path dependencies in scripts, manifests, checks, or tests. The Wiki [deployment guide](https://github.com/zuohaisu/wecom-archive/wiki/Deployment) and [operations guide](https://github.com/zuohaisu/wecom-archive/wiki/Operations) are the public reading paths.

- [Deployment source](https://github.com/zuohaisu/wecom-archive/blob/main/docs/DEPLOYMENT.md) · [Operations source](https://github.com/zuohaisu/wecom-archive/blob/main/docs/OPERATIONS.md)
- [Alerting](https://github.com/zuohaisu/wecom-archive/blob/main/docs/operations/alerting.md) · [Deploy sudoers](https://github.com/zuohaisu/wecom-archive/blob/main/docs/operations/deploy-sudoers.md) · [Payment and billing](https://github.com/zuohaisu/wecom-archive/blob/main/docs/operations/payment-billing-runtime.md) · [Scheduled workload manifest](https://github.com/zuohaisu/wecom-archive/blob/main/docs/operations/scheduled-workload-manifest.md)
- [Reachability automation](https://github.com/zuohaisu/wecom-archive/blob/main/docs/reachability_automation_runbook.md) · [Archive worker](https://github.com/zuohaisu/wecom-archive/blob/main/docs/wecom_archive_worker_runbook.md) · [TLS renewal tooling](https://github.com/zuohaisu/wecom-archive/blob/main/ssl-renew/README.md)

## Release record

- [v1.0.0 repository record](https://github.com/zuohaisu/wecom-archive/blob/main/docs/releases/v1.0.0.md) — retained as the historical product baseline. See the [GitHub Release](https://github.com/zuohaisu/wecom-archive/releases/tag/v1.0.0) for its published release notes.
