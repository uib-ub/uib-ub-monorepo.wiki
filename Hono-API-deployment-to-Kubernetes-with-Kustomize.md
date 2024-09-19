# [Kustomize - Kubernetes native configuration management](https://kustomize.io/)

Suppose we want to deploy an application to Kubernetes and we want to have multiple environments i.e. dev, test, prod etc. 
In each environment, we might have different configurations for the deployments. Then, we need to customize the deployments for the
requirements of the respective environment. 

To achieve this, [Kustomize](https://kustomize.io) can be used to handle deployment processes across different environments. It is an open-source configuration management tool for Kubernetes, and it allows us to define and manage Kubernetes objects such as deployments, services, configMaps, etc for multiple environments without modifying the original YAML files.

Kustomize has two key concepts: 

- Base
- Overlays

With Kustomize, we can reuse the base files (YAMLs) across all environments, and then overlay (patches) specifications can be used for each of those environments. Overlaying is the process of creating a customized version of the manifest file. See an example in the figure below:

<img width="917" alt="kustomize" src="https://github.com/user-attachments/assets/510eae6f-dd91-4349-a758-3cbd4df763ee">

Here, a base is a directory with a kustomization.yaml, which contains a set of Kubernetes manifests. An overlay is a directory with a kustomization.yaml that refers to other kustomization manifests as its bases.
Overlays help manage different environments like development, test, and production, where we might need to tweak a few configurations while sharing a common base. Using this Environment-Specific-Customizations approach, we can have different overlays for different environments that modify base configurations without duplicating code.

## Kubernetes manifests

To deploy Hono API to the Kubernetes cluster, Kubernetes manifests have been implemented in [k8s-hono-api](https://github.com/uib-ub/uib-ub-monorepo/tree/main/k8s-hono-api) folder. We have a `hono-api-base` directory having a set of Kubernetes manifests with a `kustomization.yaml` file, and a `hono-api-dev` directory, which is an overlay directory having modified configurations defined in `hono-api-base` resources so that they are specifically used for the `hono-api-base` environment. Also, overlays `hono-api-test` and `hono-api-prod` are for the test and production environments, respectively

```
├── hono-api-base
│   ├── config.yaml
│   ├── deployment.yaml
│   ├── ingress.yaml
│   ├── kustomization.yaml
│   └── service.yaml
├── hono-api-dev
│   ├── config.yaml
│   ├── deployment.yaml
│   ├── ingress.yaml
│   ├── kustomization.yaml
│   └── namespace.yaml
├── hono-api-prod
│   ├── config.yaml
│   ├── deployment.yaml
│   ├── ingress.yaml
│   ├── kustomization.yaml
│   └── namespace.yaml
└── hono-api-test
    ├── config.yaml
    ├── deployment.yaml
    ├── ingress.yaml
    ├── kustomization.yaml
    └── namespace.yaml

```

The `k8s-hono-api/hono-api-base/kustomization.yaml` file includes all its resources implemented in `hono-api-base` directory:

```
resources:
  - config.yaml
  - deployment.yaml
  - ingress.yaml
  - service.yaml
```

Now, take `hono-api-dev` as an example, the `k8s-hono-api/hono-api-dev/kustomization.yaml` file specifies:

1. resources from a base directory
2. modifications or patches to the base resources

that is,

```
resources:
  - ../hono-api-base
  - namespace.yaml

apiVersion: kustomize.config.k8s.io/v1beta1
kind: Kustomization
patches:
  - path: config.yaml
  - path: deployment.yaml
  - path: ingress.yaml
```

This `k8s-hono-api/hono-api-dev/kustomization.yaml` file loads the resources from the `hono-api-base` directory and applies the patches.
In this way, we can further easily manage different environments and developments to, for example, test development, test, and production.

## A simple example for modifying `hono-api-base` kubernetes manifests by the `hono-api-dev` overlay
Here is an example of `ingress.yaml` in `hono-api-base` and `ingress.yaml` in `hono-api-dev`.

In `hono-api-base`, the `ingress.yaml` has the host using domain `api.ub.uib.no`:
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

while, in `hono-api-dev`, the `ingress.yaml` has the modified host using domain `api-dev.testdu.uib.no`, which can be considered as a patch to the host defined in `hono-api-base`´s `ingress.yaml`.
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

With **base and overlays** structure in place, we can deploy the resources with the overlay by running, for example, for `hono-api-dev` environment:

```
kubectl apply -k k8s-hono-api/hono-api-dev -n hono-api-dev
```

Note: `-n hono-api-dev` specifies the namespace to apply the resources in the Kubernetes cluster.

We can run this command in GitHub actions to deploy Hono API to Microk8s Kubernetes cluster on NREC, see [WIKI:Remote deployment to Microk8s kubernetes cluster on NREC by Github Actions](https://github.com/uib-ub/uib-ub-monorepo/wiki/Remote-deployment-to-Microk8s-kubernetes-cluster-on-NREC-by-Github-Actions)

## kubernetes manifests explanation 


- `config.yaml`: a [ConfigMap](https://kubernetes.io/docs/concepts/configuration/configmap/) is used to store non-confidential data in key-value pairs, and then Pods can consume ConfigMaps as environment variables.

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
  observe_es_host: "https://observe.ub.uib.no"
  port: "3009"
  prod_url: "https://api.ub.uib.no"
  api_url: "http://localhost"
```

- `deployment.yaml`: a [Deployment](https://kubernetes.io/docs/concepts/workloads/controllers/deployment/) can create a ReplicaSet to bring up Pods in the cluster.

For example, assume that we create a `deployment.yaml` for hono-api that uses the environment variables defined in `config.yaml`:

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

