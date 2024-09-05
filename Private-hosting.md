It's possible to privately host Turbo Registry in the same way you would host a conventional docker registry.

This guide will cover a simple docker deployment as well as running on a Kubernetes cluster.

_Note: at the moment GCS has early support in beta but is not reccomended for use in production_

# Docker

You can pull the image by running:

```shell
sudo docker pull mysticai/turbo-registry
```

and then run it with:

```shell
sudo docker run mysticai/turbo-registry -p 8080:8080 -e REGISTRY_FILE_ROOT=/data -v ./data:/data
```

_See more on authentication in [Environment Variables](#environment-variables)_


## Docker compose

```yaml
version: 3.3
services:
  turbo-registry:
    container_name: turbo-registry
    image: mysticai/turbo-registry:latest
    ports:
      - 8080:8080
    environment:
      REGISTRY_FILE_ROOT: "/data"
    volumes:
      - ./data:/data
```

# Kubernetes

# Environment variables

- `REGISTRY_USER` (default=`user`): The authentication username.
- `REGISTRY_PASSWORD` (default=`password`): The authentication password.
- `REGISTRY_FILE_ROOT` (default=`/app/files`): The directory to store all of the images in. 
