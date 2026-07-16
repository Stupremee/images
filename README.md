# Custom container images

This repository builds and publishes custom container images to the GitHub
Container Registry (GHCR).

## Images

| Image | Description |
| --- | --- |
| `gotenberg` | [Gotenberg 8](https://gotenberg.dev/) with the Open Sans font family installed. |

Images are published to `ghcr.io/<owner>/<image>`. Every push produces a
commit-specific `sha-<commit>` tag. Branch and Git tag pushes also produce the
corresponding branch or release tag, and the default branch updates `latest`.

## Build locally

```sh
docker build --tag custom-gotenberg images/gotenberg
```

The resulting image keeps Gotenberg's upstream entrypoint, command, port, and
non-root `gotenberg` user.
