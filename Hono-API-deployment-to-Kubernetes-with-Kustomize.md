# Resources and Configurations

To deploy Hono API to the Kubernetes cluster, resources and configurations have been implemented in [microk8s-hono-api](https://github.com/uib-ub/uib-ub-monorepo/tree/main/microk8s-hono-api) folder, including:

`deployment.yaml`: a [Deployment](https://kubernetes.io/docs/concepts/workloads/controllers/deployment/) can create a ReplicaSet to bring up Pods in the cluster.

`config.yaml`: a [ConfigMap](https://kubernetes.io/docs/concepts/configuration/configmap/) is used to store non-confidential data in key-value pairs, and then Pods can consume ConfigMaps as environment variables.

`service.yaml`: a [Service](https://kubernetes.io/docs/concepts/services-networking/service/) is a method for exposing a network application that is running as one or more Pods in the cluster.

`ingress.yaml`: an [Ingress](https://kubernetes.io/docs/concepts/services-networking/ingress/) manages external access to the services in a cluster, typically HTTP. It exposes HTTP and HTTPS routes from outside the cluster to services within the cluster. Traffic routing is controlled by rules defined on the Ingress resource.

`namespace.yaml`: a [Namespace](https://kubernetes.io/docs/concepts/overview/working-with-objects/namespaces/) provides a mechanism for isolating groups of resources within a single cluster.

# Kustomize tool

[Kustomize](https://kubernetes.io/docs/tasks/manage-kubernetes-objects/kustomization/) is a tool for customizing Kubernetes configurations. Since 1.14, Kubectl also supports the management of Kubernetes objects.

## Base and overlays structure

Kustomize has the concepts of bases and overlays. A base is a directory with a kustomization.yaml, which contains a set of resources and associated customization. An overlay is a directory with a kustomization.yaml that refers to other kustomization directories as its bases.
Overlays are helpful for managing different environments like development, staging, and production, where you might need to tweak a few configurations while sharing a common base. Using this Environment-Specific-Customizations approach, we can have different overlays for different environments that modify base configurations without duplicating code.

For example, in [microk8s-hono-api](https://github.com/uib-ub/uib-ub-monorepo/tree/main/microk8s-hono-api) folder, we have a `base` directory having a set of resources with a `kustomization.yaml` file, and a `dev` directory, which is an overlay directory having modified configurations defined in `base` resources so that they are specifically used for the `dev` environment:

```
microk8s-hono-api/
├── base
│   ├── config.yaml
│   ├── deployment.yaml
│   ├── ingress.yaml
│   ├── kustomization.yaml
│   └── service.yaml
└── dev
    ├── config.yaml
    ├── deployment.yaml
    ├── ingress.yaml
    ├── kustomization.yaml
    └── namespace.yaml
```
The `microk8s-hono-api/base/kustomization.yaml` file includes all its resources implemented in `base` directory:

```
resources:
  - config.yaml
  - deployment.yaml
  - ingress.yaml
  - service.yaml
```

The `microk8s-hono-api/dev/kustomization.yaml` file specifies 

1. resources from a base directory
2. modifications or patches to the base resources

For example:

```
resources:
  - ../base

patchesStrategicMerge:
  - config.yaml
  - deployment.yaml
  - ingress.yaml
```

This `microk8s-hono-api/dev/kustomization.yaml` file loads the resources from the ../base directory and applies the patches.

In this way, we can further easily manage different environments and developments to, for example, development, testing, and production.

## Apply the resources using Kustomize 

With **base and overlays** structure in place, we can deploy the resources with the overlay by running, for example, for `dev` environment:

```
kubectl apply -k microk8s-hono-api/dev -n hono-api-dev
```

Note: `-n hono-api-dev` specifies the namespace in which to apply the resources in the Kubernetes cluster.

We can run this command in GitHub actions to deploy Hono API to Microk8s Kubernetes cluster on NREC, see [WIKI:Remote deployment to Microk8s kubernetes cluster on NREC by Github Actions](https://github.com/uib-ub/uib-ub-monorepo/wiki/Remote-deployment-to-Microk8s-kubernetes-cluster-on-NREC-by-Github-Actions)
