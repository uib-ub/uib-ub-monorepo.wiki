# Microk8s Kubernetes cluster API server port

Clients can use [kubectl(command line tool)](https://kubernetes.io/docs/reference/kubectl/) to talk to the secure port of the API server (16443) of the Microk8s Kubernetes cluster, and in order to do it, we need to open port 16443 on NREC [Security Groups](https://dashboard.nrec.no/dashboard/project/security_groups/).

# Set up kube config as a secret for Github actions to access Microk8s Kubernetes cluster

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