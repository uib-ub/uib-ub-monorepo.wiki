# Microk8s Kubernetes cluster API server port

Clients can use [kubectl(command line tool)](https://kubernetes.io/docs/reference/kubectl/) to talk to the secure port of the API server (16443) of the Microk8s Kubernetes cluster, and in order to do it, we need to open port 16443 on NREC [Security Groups](https://dashboard.nrec.no/dashboard/project/security_groups/).

# Secrets

## Set up kube config as a secret for Github actions to access Microk8s Kubernetes cluster

For configuration, kubectl looks for a file named config in the $HOME/.kube directory. 

After we set up the Microk8s Kubernetes cluster, we get this configuration file: `~/.kube/config` on each instance.

Then, on one of Microk8s Kubernetes cluster nodes, we can get this config file base64 encoded and store it as a GitHub Repository Secret `MICROK8S_CONFIG`:

```
cat ~/.kube/config | base64
```

After this, we can use this `MICROK8S_CONFIG` secret in Github actions to remote access Microk8s Kubernetes cluster on NREC through its API server, eg.:

```
...
...
    steps:
      - name: Kubectl tool installer
        uses: Azure/setup-kubectl@v3

      - name: Setup kubectl
        env: 
          MICROK8S_CONFIG: ${{ secrets.MICROK8S_CONFIG }}
        run: |
          mkdir -p $HOME/.kube
          echo "${MICROK8S_CONFIG}" | base64 --decode > $HOME/.kube/config

      - name: Check kubectl get node
        run: kubectl get nodes -o wide
...
...
```

Note: in this way, the GitHub actions only access one of the cluster nodes where we get config file base64 encoded, eg.:

```
server: https://158.37.65.7:16443
```

For future work, we can set up a domain for the Microk8s Kubernetes cluster, and configure all cluster nodes' config files to use the cluster domain, such as `server: https://microk8s-cluster-domain:16443`, then GitHub actions can access cluster nodes in a round-robin way.


## Secret for pulling private images from GitHub container registry (Packages) by Kubernetes

To let the Microk8s Kubernetes cluster pull private images from the GitHub container registry (Packages), Kubernetes needs the credentials to authenticate with the container registry. These credentials have to be stored as a secret which can be referred to by the pod template via the [imagePullSecrets](https://kubernetes.io/docs/concepts/configuration/secret/#using-imagepullsecrets) field. 

To achieve it using automation with Github actions, it involves several steps:

1. generate a personal access token (classic), such as a name `ghcr_pat`, with scopes: `read:packages` and `read:org`. This token is linked to the personal account with the scope to read organization packages. 

2. store the token as a repository secret in the organization repo's [settings](https://github.com/uib-ub/uib-ub-monorepo/settings/secrets/actions), such as `GHCR_PAT`

3. in organizations [settings](https://github.com/organizations/uib-ub/settings/personal-access-tokens), we also enable: `Allow access via personal access tokens (classic)`

4. then, in GitHub actions jobs, we run the following command to create a secret named `regcred`, replacing <namespace> with the namespace of the Deployment object:

```
manage_kube_secret "regcred" ".dockerconfigjson" "${{ secrets.GHCR_PAT }}" "docker-registry"
```

5. after the successful creation of the secret, you can refer to it in the `deployment.yaml` file for the deployment to Kubernetes, eg.:

```
spec:
  template:
    spec:
      containers:
        - name: hono-api
          image: ghcr.io/uib-ub/uib-ub/uib-ub-monorepo-api:latest
      imagePullSecrets:
        - name: regcred
```

## Secret for Elasticsearch API key

To deploy the hono API to the Mircok8s Kubernetes cluster, we need to set up a secret for the Elasticsearch API key, and this secret is configured as an environment variable so that the hono API can use it. This involves the following steps:

1. store Elasticsearch API key as a repository secret in the organization repo's [settings](https://github.com/uib-ub/uib-ub-monorepo/settings/secrets/actions), such as `ES_APIKEY`

2. then, in GitHub actions jobs, we run the following command to create a secret named `esapikeycred`, replacing <namespace> with the namespace of the Deployment object:

```
kubectl -n <namespace> create secret generic esapikeycred --from-literal=esApiKey=${{ secrets.ES_APIKEY }}
```

```
manage_kube_secret "esapikeycred" "esApiKey" "${{ secrets.ES_APIKEY }}"
```

, where `esapikeycred` and `esApiKey` (defined by users) are the "name" and "key" of 'secretKeyRef" for the secret `ES_APIKEY` in `deployment.yaml` file of the Kubernetes resources.


3. after the successful creation of the secret, you can refer to it in the `deployment.yaml` file for the deployment to Kubernetes, eg.:

```
spec:
  template:
    spec:
      containers:
        - name: hono-api
          image: ghcr.io/uib-ub/uib-ub/uib-ub-monorepo-api:latest
          env:
            - name: ES_APIKEY
              valueFrom:
                secretKeyRef:
                  name: esapikeycred
                  key: esApiKey
      imagePullSecrets:
        - name: regcred
```

# Apply the resources using Kustomize

To deploy resources to the kubernetes cluster, we run the command below task in Github actions, for example for `hono-api-dev` environment:

```
 - name: deploy hono-api-dev env if develoyment configuration changes
        if: needs.check-changes.outputs.deployment_changes =='true'
        run: |
          # Deloy/update application
          DEPLOYMENT_NAME="hono-api"
          NAMESPACE="hono-api-dev"
          echo "Applying deployment $DEPLOYMENT_NAME for namespace $NAMESPACE ..."
          kubectl apply -k k8s-hono-api/$NAMESPACE -n "$NAMESPACE"
```

See the example of deployment to `hono-api-dev` environment of Hono API: [.github/workflows/cicd-deploy-hono-api-dev.yaml](https://github.com/uib-ub/uib-ub-monorepo/blob/main/.github/workflows/cicd-deploy-hono-api-dev.yaml)

After deploying the resources, we can access Hono API by [https://api-dev.testdu.uib.no](https://api-dev.testdu.uib.no).
 

# Troubleshooting

If you got an error related to "Unable to connect to the server: x509", such as:
```
E0525 13:02:53.849665   84144 memcache.go:265] couldn't get current server API group list: Get "https://158.37.65.7:16443/api?timeout=32s": tls: failed to verify certificate: x509: certificate signed by unknown authority (possibly because of "crypto/rsa: verification error" while trying to verify candidate authority certificate "10.152.183.1")
E0525 13:02:53.863387   84144 memcache.go:265] couldn't get current server API group list: Get "https://158.37.65.7:16443/api?timeout=32s": tls: failed to verify certificate: x509: certificate signed by unknown authority (possibly because of "crypto/rsa: verification error" while trying to verify candidate authority certificate "10.152.183.1")
E0525 13:02:53.878696   84144 memcache.go:265] couldn't get current server API group list: Get "https://158.37.65.7:16443/api?timeout=32s": tls: failed to verify certificate: x509: certificate signed by unknown authority (possibly because of "crypto/rsa: verification error" while trying to verify candidate authority certificate "10.152.183.1")
E0525 13:02:53.891417   84144 memcache.go:265] couldn't get current server API group list: Get "https://158.37.65.7:16443/api?timeout=32s": tls: failed to verify certificate: x509: certificate signed by unknown authority (possibly because of "crypto/rsa: verification error" while trying to verify candidate authority certificate "10.152.183.1")
E0525 13:02:53.904479   84144 memcache.go:265] couldn't get current server API group list: Get "https://158.37.65.7:16443/api?timeout=32s": tls: failed to verify certificate: x509: certificate signed by unknown authority (possibly because of "crypto/rsa: verification error" while trying to verify candidate authority certificate "10.152.183.1")
Unable to connect to the server: tls: failed to verify the certificate: x509: certificate signed by unknown authority (possibly because of "crypto/rsa: verification error" while trying to verify candidate authority certificate "10.152.183.1")
```

it indicates that the certificates are not being regenerated correctly to reflect network changes. 

A workaround is to temporarily rename the file found at: `/var/snap/microk8s/current/var/lock/no-cert-reissue`, to `/var/snap/microk8s/current/var/lock/no-cert-reissue.backup` on the NREC instance `158.37.65.7`.

The certificates should then be automatically regenerated. The above file can be returned to its original name "no-cert-reissue".

Then you run:

```
> microk8s config > ~/.kube/config
> cat ~/.kube/config | base64
```

and update the GitHub Repository Secret `MICROK8S_CONFIG`.


