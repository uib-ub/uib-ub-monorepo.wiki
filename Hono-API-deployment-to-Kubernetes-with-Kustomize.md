# Resources and Configurations

To deploy Hono API to the Kubernetes cluster, resources and configurations have been implemented in [microk8s-hono-api](https://github.com/uib-ub/uib-ub-monorepo/tree/main/microk8s-hono-api) folder, including:

##  `config.yaml`: a [ConfigMap](https://kubernetes.io/docs/concepts/configuration/configmap/) is used to store non-confidential data in key-value pairs, and then Pods can consume ConfigMaps as environment variables.

For example, assume that we define `ConfigMap` having the name `hono-api-config` with the following non-confidential data as environment variables:

```
apiVersion: v1
kind: ConfigMap
metadata:
  name: hono-api-config
data:
  namespace: "default"
  node_env: "production"
  es_host: "https://search.ub.uib.no"
```

## `deployment.yaml`: a [Deployment](https://kubernetes.io/docs/concepts/workloads/controllers/deployment/) can create a ReplicaSet to bring up Pods in the cluster.

For example, assume that we create a `deployment.yaml` for hono-api that uses the three environment variables defined in `config.yaml`:

```
apiVersion: apps/v1
kind: Deployment
metadata:
  name: hono-api
  labels:
    app: hono-api
spec:
  selector:
    matchLabels:
      app: hono-api
  template:
    spec:
      containers:
        - name: hono-api
          image: ghcr.io/uib-ub/uib-ub/uib-ub-monorepo-api:latest
          imagePullPolicy: Always
          env:
            - name: NAMESPACE
              valueFrom:
                configMapKeyRef:
                  name: hono-api-config
                  key: namespace
            - name: NODE_ENV
              valueFrom:
                configMapKeyRef:
                  name: hono-api-config
                  key: node_env
            - name: ES_HOST
              valueFrom:
                configMapKeyRef:
                  name: hono-api-config
                  key: es_host
          ports:
            - containerPort: 3009
      imagePullSecrets:
        - name: regcred
```

Here, we pull the image `ghcr.io/uib-ub/uib-ub/uib-ub-monorepo-api:latest` from private Github container registry with `imagePullSecrets` `regcred` (Kubernetes secret `regcred` is created in Github actions jobs). We also use the name `hono-api` for names of the deployment, labels, selector, and container name.


## `service.yaml`: a [Service](https://kubernetes.io/docs/concepts/services-networking/service/) is a method for exposing a network application that is running as one or more Pods in the cluster.

For example, we define a service having the name `hono-api`, using `type: ClusterIP` with http TCP protocol to expose port 80 of the application `hono-api` running in the Kubernetes cluster to a target port 3009 of the machine where Kubernetes is running. The service is linked by `selector` defined in the deployment.yaml

```
apiVersion: v1
kind: Service
metadata:
  name: hono-api
spec:
  type: ClusterIP
  ports:
    - name: http
      port: 80
      protocol: TCP
      targetPort: 3009
  selector:
    app: hono-api
```

## `ingress.yaml`: an [Ingress](https://kubernetes.io/docs/concepts/services-networking/ingress/) manages external access to the services in a cluster, typically HTTP. It exposes HTTP and HTTPS routes from outside the cluster to services within the cluster. Traffic routing is controlled by rules defined on the Ingress resource.

For example, the defined `Ingress` below having a name `hono-api-ingress`, and use `lets-encrypt` for certificate authority. The domain is `api.ub.uib.no`. This `Ingress` connects to the service `hono-api` defined in `service.yaml`.

```
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: hono-api-ingress
  annotations:
    cert-manager.io/cluster-issuer: lets-encrypt
spec:
  tls:
    - hosts:
        - api.ub.uib.no
      secretName: hono-api-ingress-tls
  rules:
    - host: api.ub.uib.no
      http:
        paths:
          - path: /
            pathType: Prefix
            backend:
              service:
                name: hono-api
                port:
                  number: 80
```

## `namespace.yaml`: a [Namespace](https://kubernetes.io/docs/concepts/overview/working-with-objects/namespaces/) provides a mechanism for isolating groups of resources within a single cluster.

For example, we create a namespace `hono-api-prod`:

```
apiVersion: v1
kind: Namespace
metadata:
  name: hono-api-prod
```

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

## A simple example for modifying `base` configurations by `dev` overlay

Here is an example of `ingress.yaml` in `base` and `ingress.yaml` in `dev`:

in `base`, the `ingress.yaml` has the host using domain api.ub.uib.no: 

```
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: hono-api-ingress
  annotations:
    cert-manager.io/cluster-issuer: lets-encrypt
  # nginx.ingress.kubernetes.io/rewrite-target: /
spec:
  tls:
    - hosts:
        - api.ub.uib.no
      secretName: hono-api-ingress-tls
  rules:
    - host: api.ub.uib.no
      http:
        paths:
          - path: /
            pathType: Prefix
            backend:
              service:
                name: hono-api
                port:
                  number: 80
```

while, in `dev`, the `ingress.yaml` has the modified host using domain `api-dev.testdu.uib.no`, which can be considered as a patch to the host defined in `base`´s `ingress.yaml`.

```
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: hono-api-ingress
  annotations:
    cert-manager.io/cluster-issuer: lets-encrypt
spec:
  tls:
    - hosts:
        - api-dev.testdu.uib.no
      secretName: hono-api-ingress-tls
  rules:
    - host: api-dev.testdu.uib.no
      http:
        paths:
          - path: /
            pathType: Prefix
            backend:
              service:
                name: hono-api
                port:
                  number: 80
```

## Apply the resources using Kustomize 

With **base and overlays** structure in place, we can deploy the resources with the overlay by running, for example, for `dev` environment:

```
kubectl apply -k microk8s-hono-api/dev -n hono-api-dev
```

Note: `-n hono-api-dev` specifies the namespace in which to apply the resources in the Kubernetes cluster.

We can run this command in GitHub actions to deploy Hono API to Microk8s Kubernetes cluster on NREC, see [WIKI:Remote deployment to Microk8s kubernetes cluster on NREC by Github Actions](https://github.com/uib-ub/uib-ub-monorepo/wiki/Remote-deployment-to-Microk8s-kubernetes-cluster-on-NREC-by-Github-Actions)
