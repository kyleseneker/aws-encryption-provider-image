# aws-encryption-provider image

Container images of [kubernetes-sigs/aws-encryption-provider](https://github.com/kubernetes-sigs/aws-encryption-provider), the KMS plugin that lets the Kubernetes API server encrypt Secrets with an AWS KMS key. Upstream publishes no images, so this repository builds them from a pinned upstream commit with upstream's own Dockerfile.

## Images

`ghcr.io/kyleseneker/aws-encryption-provider`, for `linux/amd64` only.

| Tag | Contents |
|-----|----------|
| the upstream commit | That commit's build. A tag is never rebuilt or overwritten |
| `master` | The newest build. Pin it by digest |

## Updates

`UPSTREAM_COMMIT` holds the upstream commit to build. Renovate proposes the new commit when upstream `master` moves, and merging that pull request builds and publishes the image.

## License

Apache-2.0, the same as upstream.
