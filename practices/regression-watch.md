# Regression Watch: Measure Before You Build

Fast agent-assisted delivery produces many merges. A high merge rate does not mean the product is getting better. This practice keeps one repeatable measurement in front of every decision, so progress is a trend you can read, not a feeling.

## The rule

A product that is past its prototype stage keeps one **fixed regression battery**. It runs on a schedule and before every release. Work that cannot be shown to move the battery, or to keep it green, waits.

## The battery

- **Fixed corpus.** Use the same tasks every run, pinned by version. Include ordinary tasks, tasks that must be refused or contained, and at least one known failure case.
- **Fixed targets and environment.** Pin the target repositories and their revisions. Pick one stable reference environment over disposable ones that change under you. Record the installed product revision with every run.
- **Deterministic scoring.** Every outcome lands in a defined bucket (delivered, refused, contained, stopped with a named reason, inconclusive), and the buckets add up to the total. Judge outcomes with tooling, not with a model's opinion.
- **Durable results.** Store each run's report where the trend can be computed later, such as a results file or an evidence pull request.

## What to measure

- Success on the first attempt, and within a small attempt budget (for example two). Report each as a proportion with a confidence interval (Wilson), never as a bare percentage from a handful of runs.
- Time from task start to merge, and to production when delivery is in scope.
- Stop reasons, counted by bucket.
- Cost signals: model calls, tokens, and retries forced by the provider.

## What counts as a regression

- A success rate that falls below the previous run's confidence interval.
- A stop reason that never appeared before.
- A rise in time or cost beyond an agreed tolerance.

A regression opens an issue straight away, and it outranks new features. A regression with no explanation blocks the release.

## Using it to steer

- **Scope freeze until it holds.** Add no new integrations, demos, or surfaces until the battery stays above the agreed bar for an agreed period (for example two weekly runs).
- **Release exit criteria.** Write the criteria down before cutting a release: the battery result, no open critical defects, and a clean install on every supported mode.
- **Report against the trend.** A status update says what moved the battery, not only what merged.
- **Every failed run becomes an improvement.** It becomes an issue, a fix, or a sharper diagnostic before the run is retried.
- **Backlog discipline.** Close more than you open in each working window, and limit work in progress. A backlog that stays flat while merges are high is a warning sign, not progress.

## Warning signs that call for this practice

- Weeks of merges with no measured success trend.
- Most new defects come from environments or integrations rather than the core flow, and every new environment reveals another batch.
- The same files churn week after week (installers, migration bookkeeping, configuration surfaces).
- Review rounds per change keep climbing.

## Relation to other practices

This practice extends the [quality cycle](quality-cycle.md) from a single iteration to the product over time. It also applies the [engineering baseline](engineering-baseline.md) rule of evidence over claims at release scale.
