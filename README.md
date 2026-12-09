# OCM Argo CD Conflict Test

Integration testing of Change-first using upstream Open Cluster
Management and Argo CD.

## Objective

Detect overlapping resource management between an existing
Argo CD Application and a proposed OCM ConfigurationPolicy
before merging a pull request.

## Environment

- Upstream OCM
- Kubernetes kind clusters
- Argo CD
- Change-first deterministic analysis

## Test Scenario

Argo CD manages the monitoring-config ConfigMap with
retention set to 15d.

A proposed OCM Policy targets the same ConfigMap with
retention set to 90d.

The expected Change-first finding is SHARED_TARGET.

No Red Hat ACM, OpenShift or LLM integration is required.
