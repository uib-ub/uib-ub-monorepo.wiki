# Ensure that Rancher has the necessary permissions

Applying the manifests to the Rancher-hosting MicroK8s cluster, so that Rancher had the necessary permissions to administer the existing Microk8s clusters added for management. (Only run once, if `ClusterRoleBinding` `rancher-admin-binding` and `ClusterRole` `rancher-admin` are not existing on the Rancher-hosting MicroK8s cluster, which can be checked by using Rancher UI)

```
---
apiVersion: rbac.authorization.k8s.io/v1
kind: ClusterRoleBinding
metadata:
  name: rancher-admin-binding
  namespace: cattle-system
subjects:
- kind: ServiceAccount
  name: rancher
  namespace: cattle-system
roleRef:
  kind: ClusterRole
  name: rancher-admin
  apiGroup: rbac.authorization.k8s.io

---
apiVersion: rbac.authorization.k8s.io/v1
kind: ClusterRole
metadata:
  name: rancher-admin
rules:
- apiGroups: ["*"]
  resources: ["*"]
  verbs: ["*"]
- nonResourceURLs: ["*"]
  verbs: ["*"]
```

* troubleshooting

if applying the manifests has issues, the try applying following manifests instead:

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
- apiGroups: ["*"]
  resources: ["*"]
  verbs: ["*"]
- nonResourceURLs: ["*"]
  verbs: ["*"]
```

# Import existing Microk8s Clusters by Rancher UI

Go to `Cluster Management`, click the `Import Existing` button, and choose `Generic`. 
Then, give the name of the cluster to import and click `Create` button. 
After that, run the `kubectl apply -f` command provided by Rancher UI on one of the MicroK8s cluster nodes where we want to import.