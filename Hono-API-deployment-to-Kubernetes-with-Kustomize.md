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
Overlays are helpful for managing different environments like development, staging, and production, where you might need to tweak a few configurations while sharing a common base. By using this Environment-Specific-Customizations approach, we can have different overlays for different environments that modify base configurations without duplicating code.

For example, in [microk8s-hono-api](https://github.com/uib-ub/uib-ub-monorepo/tree/main/microk8s-hono-api) folder, ...

## Apply objects using Kustomize 

TBD
