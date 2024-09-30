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
- nonResourceURLs: ["/api", "/apis"]
  verbs: ["get"]

```