While the registry itself offers out-of-the-box performance increases due to being written in Rust, we have also developed a system to replace the client side process that containerd uses to pull images.

The system currently works through a combination of a Kubernetes daemon set and init container on your deployment.

# Azure integration

In the below configs, please read through commented sections to make adjustments as needed.

Assuming you have access to Turbohub and have a valid subscription, you can create the daemonset on your Azure cluster with the following deployment:
```yaml
apiVersion: apps/v1
kind: DaemonSet
metadata:
  name: turbo-daemon
  # namespace: my-namespace
spec:
  selector:
    matchLabels:
      job: turbo-daemon
  template:
    metadata:
      labels:
        job: turbo-daemon
    spec:
      hostNetwork: true
      hostIPC: true
      hostPID: true
      # imagePullSecrets:
      # - name: image-pull-secrets
      restartPolicy: Always
    # Uncomment for below tolerations or custom ones
      # tolerations:
      # Uncomment for GPU machines
      # - key: "nvidia.com/gpu"
      #   operator: "Equal"
      #   value: "present"
      #   effect: "NoSchedule"
      # Uncomment for Azure spot instances
      # - key: "kubernetes.azure.com/scalesetpriority"
      #   operator: "Equal"
      #   value: "spot"
      #   effect: "NoSchedule"
    # Uncomment to add node selectors
      # nodeSelector:
      #   my-label: value
      containers:
      - image: turbohub.dev/mystic/turbo-daemon:latest
        name: installer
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

And finally, deploy an image with the following:
```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: example
spec:
  replicas: 1
  spec:
    # Uncomment for below tolerations or custom ones
      # tolerations:
      # Uncomment for GPU machines
      # - key: "nvidia.com/gpu"
      #   operator: "Equal"
      #   value: "present"
      #   effect: "NoSchedule"
      # Uncomment for Azure spot instances
      # - key: "kubernetes.azure.com/scalesetpriority"
      #   operator: "Equal"
      #   value: "spot"
      #   effect: "NoSchedule"
    # Uncomment to add node selectors
      # nodeSelector:
      #   my-label: value
      containers:
      - name: example-container
        image: 1.2.3.4:8080/my-image:latest
        imagePullPolicy: IfNotPresent
      initContainers:
        - image: turbohub.dev/mystic/turbo-puller:latest
          imagePullPolicy: Always
          name: turbo-puller
          env:
          # These values must match those in the image above
          - name: IMAGE
            value: "my-image:latest"
          - name: HOST
            value: "1.2.3.4:8080"
          - name: REGISTRY_USERNAME
            value: "user"
          - name: REGISTRY_PASSWORD
            value: "password" 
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