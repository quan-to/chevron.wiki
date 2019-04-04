Remote Signer Cluster Mode
==========================

Remote Signer supports a cluster mode when running inside kubernetes that enables secure password sharing between all nodes, in a way that even if the private key is unlocked in a specific node, it will be available for other trusted nodes.

The node trust source is a common GPG Key that is shared between the nodes. The GPG key is specified by the following environment variables:

*  `MASTER_GPG_KEY_PATH` => Path of the GPG Key File (the file should be the same for all nodes)
*  `MASTER_GPG_KEY_PASSWORD_PATH` => Path of the GPG Key Password File
*  `MASTER_GPG_KEY_BASE64_ENCODED` => If the GPG Key is base64 encoded

This GPG key should be set up in a strict secret inside the kubernetes cluster together with the password. The Remote-Signer uses Kubernetes API to discover other remote-signer nodes using the same namespace. To enable the Remote Signer to discover other nodes, a RBAC rule should be created allowing the nodes to check the namespace:

```bash
kubectl create rolebinding pod-reader --clusterrole=view --serviceaccount=PODNAME:default --namespace=POD_NAMESPACE
```

So for example if the remote-signer pod is named `server` and is inside a `remote-signer` namespace you should run:

```bash
kubectl create rolebinding pod-reader --clusterrole=view --serviceaccount=server:default --namespace=remote-signer
```

Then they should be able to discover themselves and other nodes:
```
2019-04-04T20:57:51Z| INFO| RemoteSigner | Remote Signer is now listening at 0.0.0.0:5100
2019-04-04T20:57:51Z| INFO| Kubernetes   | Starting Kubernetes Routine
2019-04-04T20:57:51Z| INFO| Kubernetes   | Kubernetes Namespace: remote-signer
2019-04-04T20:57:51Z| INFO| Kubernetes   | Pod Hostname: server-5bb7f59794-jcphc
2019-04-04T20:57:51Z| INFO| Kubernetes   | Pod ID: 4bea628e-571c-11e9-a7ec-468ba104692f
2019-04-04T20:57:51Z| INFO| Kubernetes   | To avoid concurrency on cluster starting we're waiting 1 second plus some random time
2019-04-04T20:57:51Z| INFO| Kubernetes   | The exact time is 4000 ms
2019-04-04T20:57:55Z| INFO| Kubernetes   | Checking for other remote-signer nodes... 
```