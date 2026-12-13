---
name: Task (agent-friendly)
about: A single, well-specified change that a human or an automation agent can pick up without guessing
title: "<type>(<scope>): <one-line summary>"
labels: []
---

<!--
One concern per issue. Epics and audits get declined by automation.
Add the `agent-ready` label only once every section below is filled in, and never together with `Needs triage`.
This repo's constraints are listed below; an agent will follow them, so please read them too.
-->

**Where:** File path(s) or module, e.g. `src/...`

**Problem / goal:**
What is wrong, missing or wanted, and why. Quote the current text, error or behaviour.

**Change wanted:**
The specific outcome. If there are two reasonable interpretations, say which one you mean.

**Source of truth:**
Duffel's public API documentation / Postman collection that the SDK is based on.
<!-- Required for anything about product behaviour, pricing, availability, legal terms or API contracts. Link the spec, schema, doc or file. -->

**Done when:**
- [ ] <specific, checkable outcome>
- [ ] No unrelated files changed

**Stack:** Java, Maven; reactive SDK generated with openapi-generator-maven-plugin and Spring's WebClient. Tracks Duffel's `beta` API version.

**Verify with:**
- Maven build and tests (`mvn clean verify`)

**Constraints for this repository:**
- Sources are generated from Duffel's published API collection. Fix problems in the upstream spec, then regenerate; do not hand-edit generated sources.
- Do not run release scripts, tag, publish or deploy. Releases are cut by a human.
- This is an unofficial SDK: do not claim Duffel endorsement in docs or code comments.

**Out of scope:** hosting, deploy, CI and release configuration, and anything the constraints above rule out.
