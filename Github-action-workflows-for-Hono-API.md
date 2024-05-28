# Build and publish container image for Hono API to Github container registry (Packages)

## Workflow

A workflow [cicd-publish-api-image.yaml](https://github.com/uib-ub/uib-ub-monorepo/blob/main/.github/workflows/cicd-publish-api-image.yaml) has been implemented to build a docker image based on a given Dockerfile: `Dockerfile.api`, and push to container registry [Packages](https://github.com/uib-ub/uib-ub-monorepo/pkgs/container/uib-ub%2Fuib-ub-monorepo-api) with the tag `latest`.

## Manually running the workflow

For now, we manually run the workflow [cicd-publish-api-image.yaml](https://github.com/uib-ub/uib-ub-monorepo/blob/main/.github/workflows/cicd-publish-api-image.yaml) by clicking the button `Run workflow` on the main branch shown below:

<img width="1127" alt="Screenshot 2024-05-28 at 10 47 43" src="https://github.com/uib-ub/uib-ub-monorepo/assets/18484305/bc794033-3eb2-48e8-a38f-19fe8636b76d">


# Deploy Hono API to Microk8s Kubernetes cluster on NREC

Currently, we can deploy Hono API to Microk8s Kubernetes cluster on NREC based on namespaces: `hono-api-dev`, `hono-api-test`, and `hono-api-prod`. See the final development on Rancher:

<img width="1646" alt="Screenshot 2024-05-28 at 14 51 57" src="https://github.com/uib-ub/uib-ub-monorepo/assets/18484305/7aec81ad-b7d3-4119-96a1-3a78ddf7999a">

## Workflow

There are three Github action workflows for three environments/namespaces: 

[cicd-deploy-hono-api-dev.yaml](https://github.com/uib-ub/uib-ub-monorepo/blob/main/.github/workflows/cicd-deploy-hono-api-dev.yaml) is used to deploy to `hono-api-dev` environment/namespace

[cicd-deploy-hono-api-test.yaml](https://github.com/uib-ub/uib-ub-monorepo/blob/main/.github/workflows/cicd-deploy-hono-api-test.yaml) is used to deploy to `hono-api-test` environment/namespace

[cicd-deploy-hono-api-prod.yaml](https://github.com/uib-ub/uib-ub-monorepo/blob/main/.github/workflows/cicd-deploy-hono-api-prod.yaml) is used to deploy to `hono-api-prod` environment/namespace

## Manually running the workflow

We can run these three workflows manually by clicking the button `Run workflow` on any branch. here is an example of the deployment to `hono-api-dev`:

<img width="1608" alt="Screenshot 2024-05-28 at 15 34 29" src="https://github.com/uib-ub/uib-ub-monorepo/assets/18484305/bb36e9ec-c099-4d45-8cce-71e7a4bb2027">

