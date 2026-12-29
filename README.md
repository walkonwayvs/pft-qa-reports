# pft-qa-reports

Public QA and investigation reports for the [Post Fiat](https://postfiat.org) Task Node,
produced by operator **@walkonwayvs**.

Each report documents an issue or a plan for the Task Node
or related Post Fiat code, using only publicly accessible evidence — task Forensics event data, task IDs,
public explorer transactions, and interface observations. Every finding is independently
checkable from the identifiers cited in the report.

These are durable, no-login public versions of QA reports submitted as Task Node work,
so reviewers and other operators can inspect the findings directly.

## Reports

| Date | Report | Issue |
|---|---|---|
| 2026-08-16 | [Governance commit-reveal plan](reports/2026-08-16-governance-commit-reveal-plan.md) | Which parts of the scoring code governance rounds can reuse, and which need their own version |
| 2026-07-15 | [Reward integrity backlog audit](reports/2026-07-15-reward-integrity-backlog-audit.md) | Two near-identical audits of the same backlog, 15,000 PFT of it redundant |
| 2026-07-14 | [Task history loss root cause](reports/2026-07-14-task-history-loss-root-cause.md) | No task records found missing; the Hive Brain reporting layer was failing to load |
| 2026-07-13 | [Hive tab load timing](reports/2026-07-13-hive-concurrent-load-timing-diagnostic.md) | Slowdown comes from nonstop background requests, not slow ones |
| 2026-07-12 | [KOL task acceptance audit](reports/2026-07-12-kol-amplification-task-acceptance-audit.md) | Only one of three "unaccepted" tasks was really stuck, and it was routed to an inactive operator |
| 2026-07-10 | [PfTerminal PR #37 Telegram QA](reports/2026-07-10-pfterminal-pr37-telegram-qa.md) | Every model selection routed to the wrong provider; recommended not merging as-is |
| 2026-07-08 | [Project Leader page discoverability](reports/2026-07-08-project-leader-surface-discoverability.md) | No Project Leader page reachable from a standard logged-in account |
| 2026-07-08 | [Mixed submission file formats](reports/2026-07-08-mixed-submission-format-audit.md) | Task cards that accept files don't consistently say which formats are allowed |
| 2026-07-06 | [Prerequisite blocking](reports/2026-07-06-prerequisite-blocking.md) | Task couldn't be accepted for 3 days because of an old wallet, with no reason shown |
| 2026-07-05 | [Stale proposed tasks cleanup](reports/2026-07-05-stale-proposed-tasks.md) | Proposed tasks holding routing slots >14 days across active boards |
| 2026-07-05 | [Phantom task status changes](reports/2026-07-05-phantom-task-status.md) | Tasks showing "Refused" with no refusal event in forensics |
| 2026-07-05 | [Task routing reference mismatch](reports/2026-07-05-routing-reference-mismatch.md) | Coordination layer referenced a stale/other-owned task |
| 2026-07-04 | [Hive tab concurrent load latency](reports/2026-07-04-hive-concurrent-load.md) | Repeating unbounded `projects` fetch in the Hive live view |

## Scope and limitations

These reports verify what is checkable from public artifacts. They document
inconsistencies (e.g. a displayed status that disagrees with the event history) without
asserting fraud, missing funds, or backend causes that cannot be confirmed from the
public interface. Where a root cause is proposed, it is labelled as a hypothesis.

## License

MIT — see [LICENSE](LICENSE).
