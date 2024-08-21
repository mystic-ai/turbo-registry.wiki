# Welcome
Welcome to the Turbo Registry (turbo-reg) wiki!

Turbo-reg is a Docker registry optimised for the fast pulling and pushing of docker images.

# Benchmarks

| Image size | Normal registry | Turbo Registry (normal docker pull) | Turbo Registry + dreg |
| ---------- | --------------- | -------------- | ----------------------- |
| 5GB | 82.21 |  | 10.23 |
| 10GB | 147.00 |  | 14.75 |
| 20GB | 270.47 |  | 23.72 |

Benchmarks were carried out under the following conditions (unless otherwise stated):
- Every machine used was a `c3-standard-8`, in `us-central1-a` on GCP.
- Each machine had 250GB of the default storage type, and ran Ubuntu 22.04 LTS.


# FAQ

## Does it work with larger images?
The larger the image the faster the performance increase you will see when using turbo-reg.

## Can I replace my regular docker registry with turbo-reg?
Yes, it uses the same file layout for storing images.

## Whats the largest or smallest image supported?
There's no upper or lower limit.

## How does it work?
Traditional pushing/pulling involves several steps of compression, verification, file copying, and file scanning between layers. We've identified the key slow processes that can be removed to drastically increase the push and pull speeds. There are two stages when pulling, downloading and extraction. The extraction phase takes normally around the same amount of time as the downloading, we have completely removed this stage when using our client side puller.
In turbo-reg we introduce a v3 set of endpoints building on top of the normal v2 endpoints defined in the Distribution (normal registry) standard. These endpoints support partial uploads and downloads, as well as tools for server side image flattening.
Turbo-reg uses a client side utility called `dreg` which overrides how images are pulled to a machine, and does not use containerd.

Docker is primarily built around the Go programming language. We have built everything in Rust which immediately in the project showed speed based performance increases over Go.