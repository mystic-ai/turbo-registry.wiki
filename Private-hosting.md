It's possible to privately host Turbo Registry in the same way you would host a conventional docker registry.

This guide will cover a simple docker deployment as well as running on a Kubernetes cluster.

_Note: at the moment GCS has early support in beta but is not reccomended for use in production_

__You need to register an account at [turbohub.dev](https://www.turbohub.dev/?ref=github_wiki) to get access to all images__

# Docker

You can pull the image by running:

```shell
sudo docker pull turbohub.dev/mystic/registry
```

and then run it with:

```shell
sudo docker run turbohub.dev/mystic/registry -p 8080:8080 -e REGISTRY_FILE_ROOT=/data -v ./data:/data
```

_See more on authentication in [Environment Variables](#environment-variables)_


## Docker compose

```yaml
version: 3.3
services:
  turbo-registry:
    container_name: turbo-registry
    image: turbohub.dev/mystic/registry:latest
    ports:
      - 8080:8080
    environment:
      REGISTRY_FILE_ROOT: "/data"
    volumes:
      - ./data:/data
```

# Kubernetes

Deploying with Kubernetes is very straight forward. The below example deploys the registry with a local volume mount for low latency SSD access.

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: registry
  namespace: registry
spec:
  replicas: 1
  selector:
    matchLabels:
      app: registry
  template:
    metadata:
      labels:
        app: registry
    spec:
      containers:
        - image: turbohub.dev/mystic/registry
          imagePullPolicy: Never
          name: registry
          ports:
            - containerPort: 8080
              name: http
              protocol: TCP
          volumeMounts:
            - mountPath: /data
              name: registry-data
          env:
            - name: REGISTRY_USER
              value: user
            - name: REGISTRY_PASSWORD
              value: password
            - name: REGISTRY_FILE_ROOT
              value: /data
      volumes:
        - name: registry
          hostPath:
            path: /data
            type: Directory
```

# Environment variables

- `REGISTRY_USER` (default=`user`): The authentication username.
- `REGISTRY_PASSWORD` (default=`password`): The authentication password.
- `REGISTRY_FILE_ROOT` (default=`/app/files`): The directory to store all of the images in. 
