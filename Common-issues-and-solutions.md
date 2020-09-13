Here's some of the common issues and resolutions that have been encountered in the environment.

# Kubernetes

## Connect to a Kubernetes Node

The following daemonset is often deployed already based on the platform Terraform.

https://gist.github.com/zachomedia/2a3a799a1468915de7414f2bcacda984

In order to connect to the node first you need to exec into one of the sh-* containers.

```bash
kubectl exec -it -n kube-system sh-4zfdd sh   
```

Now you can execute the following chroot command which will give you the node context.

```bash
chroot /mnt /bin/bash
```

You will then be greeted by the following entry:

```bash
root@aks-nodepool1-XXXXXXXX-vmss00006Q:/#  
```

## Slow API calls or command failures (context deadline, etc.)

If gatekeeper has crashed, it will begin to block commands that require further validation. Unfortunately, due to a bug, gatekeeper will not restart on its own and requires manual intervention.

It may be seen when running commands such as `kubectl logs`, but can present in other ways. One common error message is:

```
Error from server (InternalError): Internal error occurred: Authorization error (user=$USER, verb=get, resource=nodes, subresource=proxy)
```

Update the failure pocliy:

```bash
kubectl patch validatingwebhookconfigurations.admissionregistration.k8s.io gatekeeper-validating-webhook-configuration --type=json -p='[{"op":"replace","path":"/webhooks/0/failurePolicy","value":"Ignore"}]'
```

Once gatekeeper is running (1/1), run the following to restore the failure policy:

```bash
kubectl patch validatingwebhookconfigurations.admissionregistration.k8s.io gatekeeper-validating-webhook-configuration --type=json -p='[{"op":"replace","path":"/webhooks/0/failurePolicy","value":"Fail"}]'
```

In the event that gatekeeper is `1/1` and you are still having issues:

1. `kubectl -n gatekeeper-system rollout restart deployment gatekeeper-controller-manager`
2. `kubectl -n gatekeeper-system scale rs gatekeeper-controller-manager-$OLDRSID --replicas=0`

This should allow the new pod to successfully start.

## Slow API calls or command failures with OPA GateKeeper ruled out.

There can be extremely rare times where there are intermittent communication issues between the Kubernetes API server.

You simply have to just restart the Tunnelfront pod after confirming the logs that there have been disconnects.

# Kubeflow

## Connection errors through the browser (Upstream connect)

Try restarting the following components:

```bash
kubectl -n kubeflow rollout restart deploy centraldashboard
kubectl -n Istio-system rollout restart statefulset authservice
```

## Properly deleting a User

The following deletes the profile and the namespace as well.

```bash
kubectl get profile
kubectl delete profile <username>
```

In case namespace is still not deleted, despite the profile being deleted.

```bash
kubectl delete ns <username>
```