# HorlaForge Production Deployment Evidence

**Date:** 13 December 2026
**Environment:** Production
**Status:** Successfully deployed and verified

## 1. Deployment Overview

The HorlaForge sample application was successfully deployed to the
production Amazon EKS cluster through the GitOps workflow.

The deployment was managed by the existing Argo CD instance running
in the development cluster. Argo CD used a dedicated production
Application and restricted production project to manage the workload
in the production cluster.

Production synchronization was manual. No automated production
sync policy was configured.

## 2. Deployment Revision

| Item | Verified value |
|---|---|
| GitOps repository | `horlaforge-gitops` |
| GitOps branch | `main` |
| GitOps revision | `a4ed8c847acdc0e48d0ab2c7e6a20426fd0d39b7` |
| Argo CD Application | `horlaforge-sample-prod` |
| Argo CD project | `horlaforge-prod` |
| Source path | `environments/prod` |
| Kubernetes namespace | `horlaforge-prod` |
| Image repository | `horlaforge-sample-app` |
| Image tag | `a1a8d50cd7fb81d9abcda38a5c2039a050158cdd` |

The image tag is the application source commit SHA, providing an
immutable reference to the image version used for this deployment.

## 3. Argo CD Verification

The production Application was manually synchronized to the reviewed
GitOps revision.

| Check | Result |
|---|---|
| Sync operation | Succeeded |
| Sync message | Successfully synced (all tasks run) |
| Final sync status | Synced |
| Final health status | Healthy |
| Production Application | `horlaforge-sample-prod` |

## 4. Kubernetes Deployment Verification

The production Deployment and its Pods were inspected after
synchronization.

| Check | Result |
|---|---|
| Deployment | `sample-app` |
| Desired replicas | 2 |
| Updated replicas | 2 |
| Available replicas | 2 |
| Ready Pods | 2 |
| Pod status | Running |
| Container readiness | 1/1 per Pod |
| Restarts | 0 |
| Worker placement | Two different worker nodes |

The live Deployment image matched the expected ECR image and
immutable application commit tag.

## 5. Service Verification

The production Service was available as a ClusterIP Service.

| Check | Result |
|---|---|
| Service | `sample-app` |
| Service type | ClusterIP |
| Service port | 80/TCP |
| Target container port | 8080 |
| EndpointSlice | Present |
| Ready application endpoints | 2 |

The EndpointSlice contained both application Pod endpoints on
port 8080.

## 6. HTTP Smoke Test

A temporary test Pod was used to send an HTTP request to the
production Service:


The test returned HTTP/1.1 200 OK from NGINX 1.31.11.

The returned HTML contained:
- Page title: HorlaForge | Sample Application
- Heading: Welcome to HorlaForge
- Platform description: A self-service platform for modern engineering teams.
- Status text: Application running

The temporary HTTP test Pod was deleted after the test.

A nonfatal kubectl attach warning occurred; kubectl fell back to
streaming logs and the HTTP response was successfully returned.

## 7. Production Deployment Outcome

The production deployment milestone was successfully completed.

The verified delivery path was:

1. GitHub Actions built and scanned the application image.
2. The image was published to Amazon ECR.
3. The production Kustomize overlay referenced the immutable image tag.
4. Argo CD detected the desired production resources.
5. The reviewed GitOps revision was manually synchronized.
6. Kubernetes rolled out two application replicas.
7. Argo CD reported the production Application as Synced and Healthy.
8. The production Service returned HTTP 200 OK.

## 8. Operational Safeguards

- Production synchronization remains manual.
- The production Argo CD project restricts the source repository,
  destination cluster, namespace, and permitted resource types.
- The production workload uses a dedicated namespace.
- The deployment references an immutable image tag.
- No credentials, private keys, tokens, or kubeconfig data are
  stored in this evidence document.

## 9. Evidence Scope

This record documents the deployment results observed on
13 December 2026. It is a point-in-time deployment record, not a
claim that the production environment remains unchanged indefinitely.

Monitoring, alerting, automated rollback, and ongoing operational
observability are separate work items.
