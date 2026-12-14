# step-ca

Unofficial step-ca image rebuilt weekly from the latest
[smallstep/certificates release](https://github.com/smallstep/certificates/releases/latest)
using upstream's `docker/Dockerfile`. No fork or sync workflow is needed.
Docker Hub receives `latest` and the upstream release tag (including its `v`
prefix), both supporting `linux/amd64` and `linux/arm64`.

## Publishing

1. In this repository's GitHub Actions settings, set the `DOCKERHUB_USERNAME`
   variable and the `DOCKERHUB_TOKEN` secret. The token must have push access to
   `<username>/step-ca` on Docker Hub.
2. Before the new workflow publishes to the same image, disable the old
   `Docker Build & Push` workflow in the `certificates` fork and let any
   in-progress runs finish.
3. Run **Weekly Docker Build & Push** manually from the Actions tab. The
   workflow is also scheduled for Saturdays at 21:37 UTC.

After the run, replace `<username>` and `<release-tag>` below and inspect both
tags. They should show the same top-level `Digest` and list both Linux platforms.

```sh
docker buildx imagetools inspect '<username>/step-ca:latest'
docker buildx imagetools inspect '<username>/step-ca:<release-tag>'
```
