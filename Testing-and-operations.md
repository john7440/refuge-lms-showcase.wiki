# Testing and operations

[Français](Tests-et-exploitation) · **English**

**Watch in French** · [Explore the checks before a release](https://john7440.github.io/refuge-lms-showcase/#episode-18) · [All episodes](https://github.com/john7440/refuge-lms-showcase/wiki/Code-trails)

| Layer | What it checks |
| --- | --- |
| Django tests | Business rules, access control and API integration |
| Vitest | Frontend component and service behaviour |
| Playwright | End-to-end flows, navigation, interaction and different screen sizes |
| Contracts and static analysis | OpenAPI, code quality and targeted regressions |

Focused tests give fast feedback. Integrated checks cover milestone-level flows such as a visibility change between a private screen and a public view.

## Operations

The reference environment separates web traffic from recurring jobs. Migrations are explicit. Backups cover the database and durable files, and restoration is verified. Monitoring distinguishes a live process from a completed job.

## What was verified in isolation

- A deliberately failed migration stopped deployment before the new application version was brought online. Recovery required an explicit action
- A separate rollback exercise returned to the previous application version after a schema-compatible deployment. This does not imply arbitrary migration reversal
- A backup was restored to a fresh target and checked with application reads

These exercises establish isolated recovery behaviour, not production uptime. Screenshots use fictional data and do not establish adoption, production availability or regulatory compliance.
