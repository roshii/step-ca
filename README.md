# step-ca (weekly rebuild)

Unofficial Docker image of [Smallstep `step-ca`](https://github.com/smallstep/certificates)
for `linux/amd64` and `linux/arm64`. It rebuilds the latest upstream release
every week using upstream's unmodified `docker/Dockerfile`, so base images and
system packages can pick up updates between `step-ca` releases.

## Tags

- `latest`: the most recent upstream release built by this project.
- `vX.Y.Z`: an image built from that upstream release.

Each rebuild republishes `latest` and the tag for the release being built.
A version tag can therefore point to a different image even when the `step-ca`
version hasn't changed. Pin by image digest if you need an exact build.

## Usage

Follow the [official step-ca Docker documentation](https://smallstep.com/docs/step-ca/installation/#docker)
and substitute this image for the official one.

## Disclaimer

This project is not affiliated with or endorsed by Smallstep. Report
`step-ca` issues to the [upstream project](https://github.com/smallstep/certificates/issues).
