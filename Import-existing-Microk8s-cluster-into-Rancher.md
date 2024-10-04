# Ensure that Rancher has the necessary permissions

Applying the manifests to the Rancher-hosting MicroK8s cluster, so that Rancher had the necessary permissions to administer the existing Microk8s clusters added for management. (Only run once, if `ClusterRoleBinding` `cattle-admin-binding` and `ClusterRole` `cattle-admin` are not existing on the Rancher-hosting MicroK8s cluster, which can be checked by using Rancher UI)

```
---
apiVersion: rbac.authorization.k8s.io/v1
kind: ClusterRoleBinding
metadata:
  name: cattle-admin-binding
  namespace: cattle-system
subjects:
- kind: ServiceAccount
  name: cattle
  namespace: cattle-system
roleRef:
  kind: ClusterRole
  name: cattle-admin
  apiGroup: rbac.authorization.k8s.io

---
apiVersion: rbac.authorization.k8s.io/v1
kind: ClusterRole
metadata:
  name: cattle-admin
rules:
- apiGroups: [""]
  resources:
    - nodes
    - nodes/status
    - nodes/proxy
    - namespaces
    - pods
    - services
    - configmaps
    - secrets
    - events
    - persistentvolumes
    - persistentvolumeclaims
    - users
    - groups
    - serviceaccounts
  verbs: ["get", "list", "watch", "create", "update", "patch", "delete", "impersonate"]
- apiGroups: ["apps"]
  resources:
    - deployments
    - daemonsets
    - statefulsets
    - replicasets
  verbs: ["get", "list", "watch", "create", "update", "patch", "delete"]
- apiGroups: ["batch"]
  resources:
    - jobs
    - cronjobs
  verbs: ["get", "list", "watch", "create", "update", "patch", "delete"]
- apiGroups: ["networking.k8s.io"]
  resources:
    - ingresses
    - networkpolicies
  verbs: ["get", "list", "watch", "create", "update", "patch", "delete"]
- apiGroups: ["rbac.authorization.k8s.io"]
  resources:
    - roles
    - rolebindings
    - clusterroles
    - clusterrolebindings
  verbs: ["get", "list", "watch", "create", "update", "patch", "delete"]
- apiGroups: ["monitoring.coreos.com"]
  resources:
    - prometheuses
    - alertmanagers
    - servicemonitors
  verbs: ["get", "list", "watch", "create", "update", "patch", "delete"]
- apiGroups: ["storage.k8s.io"]
  resources:
    - storageclasses
    - volumeattachments
    - csidrivers
    - csinodes
    - csistoragecapacities
  verbs: ["get", "list", "watch", "create", "update", "patch", "delete"]
- apiGroups: ["authentication.k8s.io"]
  resources:
    - userextras/principalid
    - userextras/username
    - userextras/groups
    - userextras/authprovider
    - userextras/authentication.kubernetes.io/last-applied-configuration
    - userextras/kubernetes.io
    - userextras/activedirectory_provider
  verbs: ["impersonate"]
- apiGroups: ["apiregistration.k8s.io"]
  resources:
    - apiservices
  verbs: ["get", "list", "watch", "create", "update", "patch", "delete"]
# Permissions for the "management.cattle.io" API group
- apiGroups: ["management.cattle.io"]
  resources:
    - clusters
    - clusterroletemplates
    - projects
    - users
    - authconfigs
    - globalrolebindings
    - settings
    - catalogs
    - operations
    - apps
    - pipelines
    - features
    - groupmembers
    - groups
    - tokens
    - userattributes
    - apiservices
    - preferences
    - clusterregistrationtokens
  verbs: ["get", "list", "watch", "create", "update", "patch", "delete"]
# Permissions for the "project.cattle.io" API group
- apiGroups: ["project.cattle.io"]
  resources:
    - apps
    - secrets
    - workloads
    - serviceaccounts
  verbs: ["get", "list", "watch", "create", "update", "patch", "delete"]
# Permissions for the "catalog.cattle.io" API group
- apiGroups: ["catalog.cattle.io"]
  resources:
    - clusterrepos
    - operations
    - apps
  verbs: ["get", "list", "watch", "create", "update", "patch", "delete"]
# Permissions for the "fleet.cattle.io" API group
- apiGroups: ["fleet.cattle.io"]
  resources:
    - bundles
    - clusters
    - gitrepos
    - clusterscopes
    - clustergroups
  verbs: ["get", "list", "watch", "create", "update", "patch", "delete"]
- apiGroups: ["apiextensions.k8s.io"]
  resources:
    - customresourcedefinitions
  verbs: ["get", "list", "watch", "create", "update", "patch", "delete"]
- apiGroups: ["coordination.k8s.io"]
  resources:
    - leases
  verbs: ["get", "list", "watch", "create", "update", "patch", "delete"]
- apiGroups: ["admissionregistration.k8s.io"]
  resources:
    - mutatingwebhookconfigurations
    - validatingwebhookconfigurations
  verbs: ["get", "list", "watch", "create", "update", "patch", "delete"]
- nonResourceURLs: ["/api", "/apis"]
  verbs: ["get"]
```

# Import existing Microk8s Clusters by Rancher UI

Go to `Cluster Management`, click the `Import Existing` button, and choose `Generic`. 
Then, give the name of the cluster to import and click `Create` button. 
After that, run the `kubectl apply -f` command provided by Rancher UI on one of the MicroK8s cluster nodes where we want to import.
Note that this command given by Rancher has an URL link (such as `https://rancher-prod.testdu.uib.no/v3/import/fg6zd6k5nzj6wswbbjhbf9zjpc6whxxbpg8jfxtzw9bjmftgblnnvz_c-m-77xmlm4h.yaml`)for the configurations including:

```
---
apiVersion: rbac.authorization.k8s.io/v1
kind: ClusterRoleBinding
metadata:
  name: cattle-admin-binding
  namespace: cattle-system
  labels:
    cattle.io/creator: "norman"
subjects:
- kind: ServiceAccount
  name: cattle
  namespace: cattle-system
roleRef:
  kind: ClusterRole
  name: cattle-admin
  apiGroup: rbac.authorization.k8s.io

---
apiVersion: rbac.authorization.k8s.io/v1
kind: ClusterRole
metadata:
  name: cattle-admin
  labels:
    cattle.io/creator: "norman"
rules:
- apiGroups:
  - '*'
  resources:
  - '*'
  verbs:
  - '*'
- nonResourceURLs:
  - '*'
  verbs:
  - '*'

```