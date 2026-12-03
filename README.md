# Reusable GitOps Workflows

Reusable GitHub Actions workflows for validating and rendering
ApplicationSet manifests for OpenShift GitOps.

The workflows are workload-agnostic and can be shared by multiple
infrastructure workload repositories without duplicating pipeline logic.

## Architecture

The GitOps solution separates three responsibilities:

- Workload repository: defines what is deployed.
- Reusable workflows: determine deployment context, validate and render.
- ApplicationSet template: defines how registered clusters are selected.

Argo CD reconciles the desired workload configuration from Git
to the selected OpenShift clusters.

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

- [ConsoleNotification](https://github.com/WasyeaG/openshift-gox-console-notification-workload)
- [Cert Manager](https://github.com/WasyeaG/openshift-gox-cert-manager-workload)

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

## Validation

Run the following command to validate GitHub Actions workflow syntax:

    actionlint

Successful static validation does not replace GitHub Actions
runtime testing or OpenShift deployment verification.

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
