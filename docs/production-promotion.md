# HorlaForge Production Promotion Procedure

## 1. Purpose

This document describes the controlled process for promoting a
validated application image into the HorlaForge production environment.

Production deployment uses GitOps. Git remains the source of truth,
and Argo CD applies the reviewed production configuration.

Production synchronization is manual. A successful CI pipeline or
a GitOps commit does not automatically authorize a production rollout.

## 2. Promotion Flow

```text
Application Source
       |
       v
GitHub Actions CI
       |
       | Build, test and scan
       v
Amazon ECR
       |
       | Immutable image tag
       v
Production Kustomize Overlay
       |
       | Review and commit
       v
GitOps Repository
       |
       v
Argo CD Production Application
       |
       | Manual synchronization
       v
Production EKS Cluster
       |
       v
Deployment and Service Verification
```

## **3. Prerequisites**

Before promotion:

- The application change has been reviewed.
- GitHub Actions CI has completed successfully.
- The container image has passed the configured security scan.
- The image has been published successfully to Amazon ECR.
- The image tag identifies the exact application source revision.
- The development deployment has been validated.
- The production Kustomize overlay has been reviewed.
- The production Argo CD Application is available and healthy.

## **4. Step 1 — Validate the CI Build**

Review the GitHub Actions workflow run.

Confirm:

- Required build and test jobs succeeded.
- The configured container security scan completed.
- The image publishing job succeeded.
- The expected image tag was published to ECR.

Do not promote an image from a failed or incomplete pipeline.

## **5. Step 2 — Update the Production Image**

Edit:

`apps/sample-app/overlays/prod/kustomization.yaml`

Update the image tag to the approved immutable application commit SHA.

Example:

```
images:
  - name: horlaforge-sample-app
    newName: <AWS_ACCOUNT_ID>.dkr.ecr.us-east-1.amazonaws.com/horlaforge-sample-app
    newTag: <APPROVED_COMMIT_SHA>
```

Do not use mutable tags such as `latest` for production promotion.

## **6. Step 3 — Review the Rendered Manifests**

From the GitOps repository root:

```
kubectl kustomize environments/prod
```

Review the rendered output.

Confirm:

- Namespace is `horlaforge-prod`.
- Image repository and immutable tag are correct.
- Replica count is correct.
- Resource requests and limits are present.
- Container security settings are preserved.
- Service port and target port are correct.
- No unintended resources or configuration changes are included.

Do not proceed if the rendered manifests contain unexpected changes.

## **7. Step 4 — Review and Publish the GitOps Change**

Inspect the proposed change:

```
git diff -- apps/sample-app/overlays/prod/kustomization.yaml
git status --short
```

Review the full change before committing.

After the required review and approval, commit and push the production
image update to the configured GitOps branch.

Record the resulting Git commit SHA. This identifies the exact
desired state being considered for production.

Never commit credentials, tokens, private keys, kubeconfig files,
or other sensitive data.

## **8. Step 5 — Review the Argo CD Production Application**

Inspect `horlaforge-sample-prod` in Argo CD.

Confirm:

- The Application is `horlaforge-sample-prod`.
- The project is `horlaforge-prod`.
- The source repository and production path are correct.
- The destination is the production cluster.
- The destination namespace is `horlaforge-prod`.
- The detected Git revision matches the reviewed commit.
- The Application has no unexpected resource changes.

An OutOfSync status after a new GitOps commit is expected before
the approved synchronization.

## **9. Step 6 — Manually Synchronize Production**

Production synchronization is an explicit approval gate.

Before synchronizing, verify:

1. The intended production Application is selected.
2. The target cluster and namespace are correct.
3. The exact Git revision has been reviewed.
4. The image tag matches the approved image.
5. The proposed resource changes are understood.
6. Production deployment has been explicitly authorized.

Use the Argo CD interface or an approved operational procedure to
synchronize the reviewed revision.

Do not enable automated production synchronization as part of
this procedure.

Avoid force or prune options unless their effects have been
reviewed and explicitly approved.

## **10. Step 7 — Verify the Production Rollout**

Check the Argo CD Application:

```
Sync status: Synced
Health status: Healthy
```

Inspect the Kubernetes Deployment:

```
kubectl --context <PROD_CONTEXT> -n horlaforge-prod rollout status deployment/sample-app
```

Check the Deployment and Pods:

```
kubectl --context <PROD_CONTEXT> -n horlaforge-prod get deployment sample-app

kubectl --context <PROD_CONTEXT> -n horlaforge-prod get pods -o wide
```

Confirm:

- Desired replicas are available.
- All application Pods are Running and Ready.
- Pod restart counts are understood.
- The running image matches the approved image tag.
- Pods are scheduled as expected.

## **11. Step 8 — Verify Service Endpoints and HTTP Response**

Inspect the Service and EndpointSlices:

```
kubectl --context <PROD_CONTEXT> -n horlaforge-prod get service sample-app

kubectl --context <PROD_CONTEXT> -n horlaforge-prod get endpointslices -l kubernetes.io/service-name=sample-app
```

Confirm that ready application endpoints are present.

Perform an HTTP smoke test from an approved in-cluster test environment
or another environment with valid network access to the Service.

For the sample application, the expected response is HTTP 200 OK
with the HorlaForge landing page content.

Do not assume the Kubernetes Service DNS name resolves from the
local workstation outside the cluster.

## **12. Step 9 — Record the Release**

Record the following for every production promotion:

| Item                      | Value to record            |
| ------------------------- | -------------------------- |
| Application               | `sample-app`               |
| Environment               | Production                 |
| Application source commit | Approved application SHA   |
| Container image tag       | Immutable image tag        |
| GitOps commit             | Reviewed GitOps revision   |
| Argo CD Application       | `horlaforge-sample-prod`   |
| Sync result               | Successful or failed       |
| Health result             | Healthy or degraded        |
| Deployment result         | Replica and rollout status |
| HTTP smoke test           | Response status            |
| Date                      | Promotion date             |

Keep the deployment evidence with the project documentation.

## **13. Failure Handling and Rollback**

If synchronization or rollout fails:

1. Stop further promotion activity.
2. Inspect the Argo CD Application conditions and operation details.
3. Inspect Kubernetes Deployment, Pod, and Service events.
4. Identify the failed change before attempting remediation.
5. Do not repeatedly synchronize an unexplained failure.
6. Obtain approval before changing production configuration.

A rollback should be performed through a reviewed GitOps change
that restores the previously approved image tag or configuration.
Synchronize the rollback revision manually and verify application health.

Do not use an ad hoc live-cluster edit as the permanent rollback;
reconcile the desired state in Git.

## **14. Production Safety Rules**

- Production synchronization remains manual.
- The exact Git revision must be reviewed before synchronization.
- Only approved immutable image tags may be promoted.
- Development and production remain separate deployment targets.
- Production access must follow least-privilege controls.
- Never store secrets in Git.
- Never use force or prune without understanding and approving the impact.
- Record deployment evidence after every production release.

## **15. Current Implementation**

The first production deployment was completed on 13 December 2026.

The production Application `horlaforge-sample-prod` was manually
synchronized to GitOps revision:

`a4ed8c847acdc0e48d0ab2c7e6a20426fd0d39b7`

The deployed image tag was:

`a1a8d50cd7fb81d9abcda38a5c2039a050158cdd`

The Deployment reached 2/2 available replicas, Argo CD reported
Synced and Healthy, and the production HTTP smoke test returned
HTTP 200 OK.

See [Production Deployment Evidence](production-deployment-2026-12-13.md)
for the recorded deployment results.
