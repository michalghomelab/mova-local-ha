# Homelab image recipe

This fork exists to build a Docker image of [JustAnotherPU/mova-local-ha](https://github.com/JustAnotherPU/mova-local-ha) for a plain Docker host, and to send changes upstream as pull requests.

`.github/workflows/build-image.yml` checks upstream `main` every 3 hours. When upstream has a commit that has not been built yet, it:

1. checks out upstream `main` (not this fork's copy of the code),
2. applies every `patches/*.patch` here in name order,
3. runs upstream's tests if any patch was applied,
4. builds the root `Dockerfile` for `linux/amd64`,
5. pushes `ghcr.io/michalghomelab/mova-local-ha:<version>-<upstream sha7>[-p<patch hash>]` and `:latest`.

A patch whose reverse applies is already upstream (its pull request was merged) and is skipped. A patch that does not apply fails the build, and the previous image stays.

## Patches

Each patch is the diff of a pull request sent upstream, made with `git format-patch` against upstream `main`. Delete it once the pull request is merged.

## Deploying

Pin a full tag in `compose.yaml`, not `latest`. Images are built automatically; read the upstream changes before moving the tag.
