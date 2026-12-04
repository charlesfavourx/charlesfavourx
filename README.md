# Charles Favour

**Python developer · Developer tools · Reliable local systems**

I build practical tools that make software behavior easier to understand: what an API change breaks, who owns a background job, why a feature is enabled, and where a workflow loses time.

[Browse projects](https://github.com/charlesfavourx?tab=repositories) · [Open-source contribution](https://github.com/Nudgen-Marketing/mermail-skills/pull/525)

## Selected work

| Project | Problem it tackles | Engineering focus |
| --- | --- | --- |
| [Lantern](https://github.com/charlesfavourx/lantern) | Background workers crash or finish too late | Operations dashboard, worker supervision, fenced leases, crash recovery |
| [Stillwater](https://github.com/charlesfavourx/stillwater) | Event histories need replay and integrity checks | Hash-linked journal, optimistic concurrency, projection checkpoints |
| [Wayfinder](https://github.com/charlesfavourx/wayfinder) | Dependencies and shared resources delay delivery | Critical-path analysis, deterministic scheduling, Gantt reports |
| [Switchyard](https://github.com/charlesfavourx/switchyard) | Feature decisions are hard to explain | Sticky cohorts, prerequisite flags, atomic snapshots, decision traces |
| [Contract Sentinel](https://github.com/charlesfavourx/contract-sentinel) | API changes break callers unexpectedly | Directional OpenAPI compatibility analysis and CI reports |

## Explore the details

### Reliability under failure

**Lantern** is a background-job platform with a live dashboard, JSON API, supervised workers, dead-letter replay, and Docker deployment files. Its tests include competing database connections, killed-worker recovery, and lease renewal. A reproducible benchmark records the environment and limits behind its throughput measurement.

**Stillwater** separates event history from rebuildable projections. Verification catches changed payloads and broken links; externally pinned heads can also detect truncation. The documentation explains why hash chains alone are not proof against a full rewrite.

### Explainable decisions

**Wayfinder** reports dependency-only timing alongside a resource-constrained schedule, making its heuristic and lower-bound assumptions explicit.

**Switchyard** returns the selected variant, rule outcomes, rollout bucket, and configuration revision. Its local dashboard lets you inspect how attributes and prerequisite flags change a decision.

## Try a project

```sh
git clone https://github.com/charlesfavourx/lantern.git
cd lantern
python -m lantern demo
python -m unittest discover -s tests -v
```

The four local-systems projects use Python's standard library at runtime and include runnable examples, regression tests, design notes, packaging, and GitHub Actions workflows. They are early-stage implementations with documented limits, not claims of production adoption.

## Current interests

API tooling, background work, event-driven design, deterministic systems, and useful open-source contributions. I also explore Web3 and agent tooling.

Feedback and focused contributions are welcome through each repository's issues.
