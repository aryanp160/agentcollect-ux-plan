# AgentCollect UX Bug Detection Plan

## Goal
Detect unexpected UX friction from PostHog session/event data before users report it.

## Expected Behaviour
First establish what "correct" behaviour looks like for each workflow.

Questions: expected flows? available events? success states? source of truth?

## Signals
Repeated actions | dead/rage clicks | abandonment | navigation loops | missing transitions

repeated action + missing expected transition + abandonment = stronger candidate

## Generalization
Detect behavioural patterns, not hardcoded buttons or known bugs.

## Context
Debtor flows and client-dashboard flows should be evaluated separately.

## Output
Severity | confidence | signals | event window | explanation

## Privacy
Mask/minimize PII. Prefer structured events. Never send raw debtor replays to external LLMs.

## Pipeline
Events → Sessions → Signals → Expected Behaviour → Anomaly → Explainable Alert