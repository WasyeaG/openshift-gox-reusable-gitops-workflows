# Reusable GitOps Workflows

## Overview

Reusable GitHub Actions workflows for validating and rendering
ApplicationSet manifests for OpenShift GitOps.

The workflows are workload-agnostic and can be shared by multiple
infrastructure workload repositories without duplicating pipeline logic.

The implementation is covered by LI9INFRA-224 and forms
the centralized automation component of the Chapter 3
GitOps learning path.

## Objectives

- Centralize GitOps pipeline logic.
- Eliminate duplicated workload-specific automation.
- Resolve environments and Git revisions from Git events.
- Standardize Helm validation and ApplicationSet rendering.
- Separate validation from authorized deployment.
- Support multiple infrastructure workloads.

## Architecture

The GitOps solution separates three responsibilities:

- Workload repository: defines what is deployed.
- Reusable workflows: determine deployment context, validate and render.
- ApplicationSet template: defines how registered clusters are selected.

Argo CD reconciles the desired workload configuration from Git
to the selected OpenShift clusters.

## Shared Workflow Architecture

```mermaid
flowchart TD
    A["ConsoleNotification Workload"]
    B["Cert Manager Workload"]
    C["Pull Request Workflow"]
    D["Push Workflow"]
    E["Resolve Environment and Revision"]
    F["Shared Rendering Workflow"]
    G["Validate Repository and Helm Chart"]
    H["Reusable ApplicationSet Template"]
    I["Rendered ApplicationSet Artifact"]
    J["Separate Authorized Deployment"]
    K["Argo CD"]

    A --> C
    A --> D
    B --> C
    B --> D
    C --> E
    D --> E
    E --> F
    F --> G
    G --> H
    H --> I
    I -.-> J
    J --> K
```

Both workload repositories consume the same reusable workflows.

The pull request and push workflows resolve the deployment
context and invoke the shared rendering workflow.

The rendered ApplicationSet is published as an artifact.
Deployment remains a separate authorized operation.

## Workflow Structure

| Workflow | Responsibility |
|---|---|
| pr-gitops-workflow.yaml | Resolve pull request context |
| push-gitops-workflow.yaml | Resolve branch and revision |
| render-workload-applicationset.yaml | Validate, render and publish artifacts |
| deploy-applicationset.yaml | Apply a rendered ApplicationSet to OpenShift |

The PR and push workflows both consume the same reusable rendering
workflow.

PR and push execution is render-only. Deployment is a separate
operation and is not automatically triggered by these workflows.

## Branch-Based Environment Mapping

### Push Events

| Branch | Environment | Source Revision |
|---|---|---|
| feat/* or feature/* | sbx | Branch name |
| sbx | sbx | Branch name |
| stg | stg | Commit SHA |
| main | prd | Commit SHA |

Feature branches target Sandbox for development and testing.

Staging and Production use commit SHAs to identify an exact
version of the workload.

### Pull Request Events

| Target Branch | Validation Environment |
|---|---|
| sbx | sbx |
| stg | stg |
| main | prd |

The PR source branch is used as the ApplicationSet source revision.
PR artifacts are intended for validation, not direct deployment.

## Workload Repository Contract

Each workload repository follows this structure:

    .github/workflows/
      pr-cd.yaml
      push-cd.yaml
    applicationset/
      values-common.yaml
      values-sbx.yaml
      values-stg.yaml
      values-prd.yaml
    charts/
      workload-chart/
        Chart.yaml
        values.yaml
        templates/

Each repository contains exactly one workload Helm chart.

Common ApplicationSet configuration is stored in values-common.yaml.
Environment-specific configuration is stored in the corresponding
environment values file.

## Shared Rendering Process

1. Resolve the environment and source revision.
2. Check out the workload repository.
3. Check out the reusable ApplicationSet template repository.
4. Validate the workload repository structure.
5. Run Helm lint.
6. Render the ApplicationSet using common and environment values.
7. Upload the rendered manifest as a GitHub Actions artifact.

Artifacts are retained for seven days.

## Cluster Selection

The ApplicationSet uses the following cluster label:

    gox.li9.com/environment

For example, a Sandbox ApplicationSet selects registered Argo CD
clusters with:

    gox.li9.com/environment=sbx

The workload repository supplies the selector configuration.
The reusable ApplicationSet template translates it into an
Argo CD cluster generator.

## Consuming Repositories

| Jira | Workload | Purpose |
|---|---|---|
| LI9INFRA-226 | [ConsoleNotification](https://github.com/WasyeaG/openshift-gox-console-notification-workload/tree/sbx) | Environment-specific OpenShift configuration |
| LI9INFRA-227 | [Cert Manager](https://github.com/WasyeaG/openshift-gox-cert-manager-workload/tree/sbx) | Declarative operator installation |

Each workload supplies its own Helm chart, ApplicationSet
configuration and lightweight workflow callers.

Environment resolution, validation and rendering remain
centralized in this repository.

Both workloads use the same reusable workflows and
ApplicationSet template.

## Reusable ApplicationSet Template

https://github.com/WasyeaG/openshift-gox-applicationset-template

The template remains independent of workload-specific repository
URLs, chart paths and namespaces.

## Deployment

The reusable deployment workflow downloads a rendered ApplicationSet
artifact, authenticates to OpenShift, applies the manifest and lists
ApplicationSet resources.

Deployment requires:

- OpenShift API connectivity.
- Valid OpenShift credentials.
- The oc CLI on the execution runner.
- Appropriate permissions in the target namespace.

ApplicationSet and generated Application health must be verified
separately in Argo CD.

The current branch-driven workload callers do not invoke
the reusable deployment workflow automatically.

The deployment workflow remains available for separate
authorized orchestration. Successful rendering alone does
not demonstrate successful workload deployment.

## Validation

Run the following command to validate GitHub Actions workflow syntax:

    actionlint

Successful static validation does not replace GitHub Actions
runtime testing or OpenShift deployment verification.

## Implementation Validation

| Validation | Result |
|---|---|
| GitHub Actions workflow syntax | Passed |
| ConsoleNotification PR and push workflows | Passed |
| Cert Manager PR and push workflows | Passed |
| ApplicationSet rendering - sbx, stg, prd | Passed |
| ConsoleNotification on GOX-SBX | Synced and Healthy |
| Cert Manager on GOX-SBX | Synced and Healthy |

The two workloads demonstrate reuse of the same centralized
automation and ApplicationSet template.

Live workload validation was performed on GOX-SBX after
a separate ApplicationSet deployment step.

Promotion of the current implementation to Staging and
Production and live validation remain pending.

Multi-workload validation is covered by LI9INFRA-228.


### Historical Multi-Workload Validation

The following screenshot was captured on August 24, 2026,
under LI9INFRA-228 during an earlier iteration of the
reusable GitOps pipeline.

Both ConsoleNotification and Cert Manager successfully
completed validation and ApplicationSet rendering using
the same reusable pipeline.

![Multi-Workload Pipeline Validation](docs/images/01-multi-workload-pipeline-validation.png)

Two rendered ApplicationSet artifacts were generated.
Deployment was intentionally disabled during this workflow
validation and was verified separately through Argo CD
on GOX-SBX.

The current implementation extends this approach with
branch-driven pull request and push workflows.

## Legacy Compatibility

The following workflows are temporarily retained for existing callers:

- gitops-applicationset-pipeline.yaml
- validate-applicationset.yaml
- render-applicationset.yaml

These workflows can be retired after all consuming repositories
have migrated to the branch-driven workflow structure.

## Design Principles

- Separation of responsibilities.
- One workload Helm chart per repository.
- Centralized and reusable automation.
- Branch-based environment selection.
- Workload-independent ApplicationSet templates.
- Render-only validation before deployment.

## Next Stage - Reusable ApplicationSet Template

The shared workflows determine the environment and source
revision, validate the workload and render its ApplicationSet.

The reusable ApplicationSet template defines how workload
configuration becomes a generic Argo CD ApplicationSet,
including parameterized cluster selection and destination.

- Jira: LI9INFRA-225
- [Reusable ApplicationSet Template](https://github.com/WasyeaG/openshift-gox-applicationset-template)

## GitOps Learning Path

- [GitOps Foundations - NGINX Demo](https://gitlab.com/wasyea.gul/wasyea-nginx-gitops-demo)
- [ConsoleNotification Workload](https://github.com/WasyeaG/openshift-gox-console-notification-workload/tree/sbx)
- [Reusable ApplicationSet Template](https://github.com/WasyeaG/openshift-gox-applicationset-template)
- [Cert Manager Workload](https://github.com/WasyeaG/openshift-gox-cert-manager-workload/tree/sbx)
