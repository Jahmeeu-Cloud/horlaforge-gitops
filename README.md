# HorlaForge GitOps – Kubernetes Continuous Delivery with Argo CD

## Project Overview

HorlaForge is a self-service Internal Developer Platform (IDP) designed to simplify how engineering teams build, deploy, and manage applications on Kubernetes.

This repository contains the GitOps configuration for HorlaForge. It uses Git as the source of truth for Kubernetes application deployments and Argo CD to continuously compare the desired configuration in Git with the actual state of the Kubernetes cluster.

The goal is to make application delivery consistent, traceable, repeatable, and easier to manage.

## Architecture

The GitOps implementation follows an App-of-Apps pattern with Argo CD.

```text
GitHub Repository
       |
       | Git source of truth
       v
Argo CD
       |
       v
horlaforge-root-dev
       |
       v
horlaforge-sample-dev
       |
       v
Kubernetes Development Namespace
       |
       +---- Deployment: sample-app
       |
       +---- Service: sample-app
```

### Repository Structure

```text
horlaforge-gitops/
├── apps/
│   └── sample-app/
│       ├── base/
│       │   ├── deployment.yaml
│       │   └── service.yaml
│       └── overlays/
│           ├── dev/
│           │   └── kustomization.yaml
│           └── prod/
│               └── kustomization.yaml
│
├── environments/
│   ├── dev/
│   │   └── kustomization.yaml
│   └── prod/
│       └── kustomization.yaml
│
├── infrastructure/
│   └── argocd/
│       ├── applications/
│       │   ├── horlaforge-root-dev.yaml
│       │   └── managed/
│       │       ├── horlaforge-monitoring.yaml
│       │       ├── horlaforge-projects.yaml
│       │       ├── horlaforge-sample-dev.yaml
│       │       ├── horlaforge-sample-prod.yaml
│       │       └── kustomization.yaml
│       ├── projects/
│       │   ├── default.yaml
│       │   ├── horlaforge-root.yaml
│       │   ├── kustomization.yaml
│       │   └── managed/
│       │       ├── horlaforge-dev.yaml
│       │       ├── horlaforge-monitoring.yaml
│       │       ├── horlaforge-prod.yaml
│       │       └── kustomization.yaml
│       ├── repositories/
│       │   └── prometheus-community.yaml
│       └── values-dev.yaml
│
└── README.md
```

## Technology Stack

| Technology | Purpose |
|---|---|
| GitHub | Version control and desired-state storage |
| Git | Change history and deployment traceability |
| Argo CD | Kubernetes GitOps continuous delivery |
| Kubernetes | Application orchestration |
| Amazon EKS | Managed Kubernetes development environment |
| Kustomize | Kubernetes configuration management |
| YAML | Declarative resource definitions |
| Helm | Argo CD installation and configuration |
| NGINX | Sample application used for deployment validation |

## GitOps Workflow

The deployment workflow is based on declarative configuration.

1. Define Kubernetes resources in YAML.
2. Store the desired configuration in GitHub.
3. Argo CD monitors the configured repository and branch.
4. Argo CD compares the Git configuration with the live Kubernetes resources.
5. Changes are reviewed and synchronized.
6. Argo CD reports application health and synchronization status.

For the current development implementation, synchronization is manual. This provides an explicit review point before changes are applied to the cluster.

## App-of-Apps Pattern

HorlaForge uses Argo CD's App-of-Apps pattern to manage application definitions through a parent Application.

### Parent Application

`horlaforge-root-dev`

The parent Application monitors:

```text
infrastructure/argocd/applications/managed/
```

It manages the child Application definitions stored in that directory.

### Child Applications

**Development: `horlaforge-sample-dev`**

Monitors:

`environments/dev/`

Deploys the sample application into the development namespace.

**Production: `horlaforge-sample-prod`**

Monitors:

`environments/prod/`

Deploys the sample application into the production namespace. Production synchronization is manual and requires explicit approval.

## Application Configuration

The sample application is based on NGINX.

Its Kubernetes configuration includes:

- A Deployment with two replicas.
- A ClusterIP Service exposing port 80.
- Resource requests and limits for container resource management.
- A dedicated development namespace.
- Kustomize overlays for environment-specific configuration.

Separate development and production overlays are maintained. Both environments have successfully received the sample application through controlled Argo CD synchronization.

## Argo CD Security and Access Controls

Security is an important part of the GitOps implementation.

The current configuration includes:

- A dedicated Argo CD project for development applications.
- A separate restricted project for the root Application.
- Repository access through a read-only GitHub deploy key.
- Internal ClusterIP access for the Argo CD server.
- Restricted project destinations and resource permissions.
- Default Argo CD RBAC policy set to read-only.
- A developer role policy scoped to the HorlaForge development applications, with no user or group assigned yet.
- Manual synchronization rather than automatic deployment.

Sensitive credentials and private keys are not stored in this repository.

## Dev Application Deployment Milestone

**Status:** Successfully deployed and verified  
**Date:** 11 December 2026

The HorlaForge sample application has been successfully deployed to the
development EKS cluster through the GitHub Actions and Argo CD GitOps
delivery workflow.

### Verified delivery path

1. The sample application was built into a hardened NGINX container image.
2. GitHub Actions built and scanned the image with Trivy.
3. The verified image was published to the private Amazon ECR repository
   using GitHub Actions OIDC authentication.
4. The development Kustomize overlay was updated with the immutable
   image tag.
5. The GitOps change was committed as `a1a8d50`.
6. The Argo CD application `horlaforge-sample-dev` was manually synced
   to the reviewed Git revision.
7. The application was verified through its Kubernetes Service.

### Deployment verification

| Check | Result |
|---|---|
| Argo CD root application | Synced / Healthy |
| Argo CD sample application | Synced / Healthy |
| Kubernetes Deployment | 2/2 replicas available |
| Application pods | 2 Running |
| Pod restarts | 0 |
| Container image | Immutable SHA-tagged ECR image |
| HTTP smoke test | 200 OK |
| Application content | HorlaForge landing page served |
| Production deployment | Completed separately on 13 December 2026 |

The HTTP test was performed using a temporary local port-forward to
the `sample-app` Kubernetes Service. The response confirmed NGINX
1.31.11 served the expected HorlaForge application HTML.

### Operational notes

- The child Argo CD application uses manual synchronization.
- The development overlay references the immutable ECR image tag.
- The base Kustomize manifest remains environment-neutral.

This milestone demonstrates a working application delivery path from
source code through automated image build and security scanning,
private container registry publication, GitOps reconciliation, and
a healthy Kubernetes workload.

## Validation and Testing

The following checks have been completed successfully.

| Validation | Result |
|---|---|
| Kustomize manifest rendering | Passed |
| Kubernetes server-side dry-run | Passed |
| Argo CD repository connection | Successful |
| Argo CD parent Application | Healthy / Synced |
| Argo CD child Application | Healthy / Synced |
| App-of-Apps resource adoption | Successful |
| Sample Deployment rollout | Successful |
| Deployment replicas | 2/2 available |
| Sample application Pods | 2/2 Running |
| Sample Service | Available |
| HTTP application test | HTTP 200 OK |

The existing child Application was adopted by the parent without replacing it. Its Kubernetes UID remained unchanged, and the sample workload continued running successfully.

## Key Engineering Decisions

### Git as the Source of Truth

Application configuration is version-controlled. This improves traceability and makes changes easier to review and reproduce.

### Environment Separation

Development and production configurations use separate Kustomize overlays and environment entry points.

Development and production use separate EKS clusters, Argo CD Applications, namespaces, and Kustomize overlays. Production synchronization requires an explicit manual approval step.

### Manual Synchronization

Automatic synchronization is disabled for the current implementation. This ensures that changes are reviewed before they are applied.

### Restricted Argo CD Projects

Separate projects are used to limit which repositories, destinations, and resource types each Application can manage.

## Current Project Status

**Completed**

- GitOps repository structure.
- Sample application base manifests.
- Development and production Kustomize overlays.
- Argo CD installation and configuration.
- GitHub repository authentication.
- Restricted Argo CD projects.
- Declarative child Application definition.
- App-of-Apps parent Application.
- Successful parent-to-child Application adoption.
- Successful sample application deployment and HTTP validation.
- GitHub Actions CI build and container security scanning.
- Amazon ECR image publishing.
- Immutable image versioning.
- Successful development and production GitOps deployments.
- Manual production image promotion and synchronization.
- Production rollout and HTTP smoke-test verification.
- Production deployment evidence and promotion documentation.


**Planned**

- Deployment rollback workflow and validation.
- Monitoring, metrics, dashboards, and alerting.
- Additional policy and security controls.
- Production readiness review and final demonstration.

## Production Deployment Documentation

The first production deployment was completed and verified on
13 December 2026.

- [Production Deployment Evidence](docs/production-deployment-2026-12-13.md)
- [Production Promotion Procedure](docs/production-promotion.md)

The promotion procedure documents the controlled workflow from
successful CI and image publication through reviewed GitOps changes,
manual Argo CD synchronization, and production verification.

## What This Project Demonstrates

This implementation demonstrates practical experience with:

- Kubernetes application deployment.
- GitOps principles and declarative infrastructure.
- Argo CD application management.
- App-of-Apps architecture.
- Kustomize overlays.
- Git-based deployment workflows.
- Kubernetes services and deployments.
- Access control and least-privilege project design.
- Application health monitoring and deployment validation.

## Conclusion

HorlaForge GitOps establishes a controlled, Git-driven application delivery foundation for the HorlaForge Internal Developer Platform.

By combining GitHub, Argo CD, Kubernetes, and Kustomize, the project provides a repeatable approach to managing application deployments while keeping configuration, change history, and deployment state connected.

This is an ongoing engineering project, with CI integration, image promotion, and production delivery planned as subsequent milestones.

**Project:** HorlaForge  
**Platform:** CloudWithHorla  
**GitHub:** https://github.com/Jahmeeu-Cloud/horlaforge-gitops
