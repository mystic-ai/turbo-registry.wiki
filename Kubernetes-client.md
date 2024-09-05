Turbo registry fully supports Kubernetes (k8s) in either plug and play mode where the images reference as a private repository, or with our adapter which gives substantially faster cold start times.

_Note: our adapter is in an early stage at the moment, we plan to create a full `containerd` plugin which will implement the image management instead of this current solution. Please see [Future work](#future-work) for more information._

Contents:
 - [Overview](#overview)
 - [daemonset](#daemonset)
 - [Deployments](#deployments)
 - [Future work](#future-work)

# Overview

The adapter works by using two containers:
- A daemonset - This manages the images on the machine, and overrides containerd's pulling and layer management
- An init container - This communicates with the daemonset with the deployment image information. This is currently required with every container that you deploy. _This will be removed in an upcoming release_.

# daemonset

```yaml
apiVersion: v1
kind: Namespace
metadata:
  name: mounter
---
apiVersion: apps/v1
kind: DaemonSet
metadata:
  name: mounter
  namespace: catalyst
spec:
  selector:
    matchLabels:
      job: mounter
  template:
    metadata:
      labels:
        job: mounter
    spec:
      imagePullSecrets:
      - name: mystic-registry
      restartPolicy: Always
      nodeSelector:
        turbo: "enabled"
      containers:
      - image: mysticai/mounter:tmp6
        name: mounter
        env:
        - name: NODE_IP
          valueFrom:
            fieldRef:
              fieldPath: status.hostIP
        securityContext:
            allowPrivilegeEscalation: true
            capabilities:
              add:
                - ALL
            privileged: true
        volumeMounts:
          - name: host
            mountPath: /host
      volumes:
      - name: host
        hostPath:
            path: /
```

# Deployments

Every deployment currently requires an init container to help notify the daemonset of the image information that you're trying to deploy. This is simply added in your main deployment configuration:

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  labels:
    workload.user.cattle.io/workloadselector: apps.deployment-default-ubuntu
  name: ubuntu
spec:
  replicas: 1
  selector:
    matchLabels:
      workload.user.cattle.io/workloadselector: apps.deployment-default-ubuntu
  template:
    metadata:
      labels:
        workload.user.cattle.io/workloadselector: apps.deployment-default-ubuntu
    spec:
      containers:
      - name: example-container
        image: pytorch/pytorch:2.2.2-cuda12.1-cudnn8-devel
        command:
        - "/bin/sh"
        - "-c"
        - "date; while true; do echo hello; sleep 5; done"
        imagePullPolicy: Never
      initContainers:
        - image: mysticai/dreg:latest
          imagePullPolicy: Always
          name: wgetter
          env:
          - name: IMAGE
            value: "pytorch/pytorch:2.2.2-cuda12.1-cudnn8-devel"
          - name: HOST
            value: "..."
          - name: REGISTRY_USERNAME
            value: "..."
          - name: REGISTRY_PASSWORD
            value: "..." 
          - name: NODE_IP
            valueFrom:
              fieldRef:
                fieldPath: status.hostIP
          securityContext:
            allowPrivilegeEscalation: true
            capabilities:
              add:
                - ALL
            privileged: true
          stdin: true
          stdinOnce: true
          volumeMounts:
            - mountPath: /host
              name: host
      volumes:
        - hostPath:
            path: /
            type: ''
          name: host
```

# Future work

1. Full Kubernetes plugin to manage the downloading, unpacking, and mounting.
2. Removal of Init container.
3. Full alternative COS per cloud provider with all optimisations.
