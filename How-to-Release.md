# How to Release

We use the convention `${UPSTREAM_VERSION}-d2iq.${DOWNSTREAM_VERSION}`. For example, if latest tagged upstream version is `v1.4.1`, our first release with that version is `v1.4.1-d2iq.0`, our second release is `v1.4.1-d2iq.1`, and so on.

We should keep up to date with upstream. If there is a new upstream version, we should pull in the changes.

## Prepare Environment

```
# Fetch all tags from upstream
git fetch upstream 'refs/tags/*:refs/tags/*'

# Use the upstream tag,e.g. v1.4.1
export UPSTREAM_VERSION=

# Start with 0, and increment for subsequent releases that use the same upstream patch version.
export DOWNSTREAM_RELEASE_VERSION=

export VERSION=${UPSTREAM_VERSION}-d2iq.${DOWNSTREAM_RELEASE_VERSION}
export RELEASE_TAG=${VERSION}

# Override upstream CAPI controller manager container image defaults
export REGISTRY=docker.io/mesosphere
export PROD_REGISTRY=$REGISTRY
export TAG=$VERSION

# Override upstream CAPD controller manager container image defaults
export STAGING_REGISTRY=$REGISTRY
```

## Tag and push


```
# NOTE origin is assumed to be the remote that points to https://github.com/mesosphere/cluster-api

# checkout the branch
git checkout -b d2iq/release-${UPSTREAM_VERSION#v} ${UPSTREAM_VERSION}

# cherry-pick d2iq changes
git cherry-pick 0f8b6fa47aa1f4a9a8a7c32c86f49ba9e8494e9a 24817b79523b8e6aa633b96286d0f02f80902405 e495f3aca8f029e7c905d704a72962d254b4f09f f16dfab1a031947e9ab12aa8e0548bc2079c83f0 17e6b50cc5ea1ee56a005b5e42e6fe5e596df0aa f7629b705427d8ee909fbf412a70d1940d4e7633 ba23b2e3f65d02433f536195aba4f469272f0a77

# push release branch
git push origin d2iq/release-${UPSTREAM_VERSION#v}

# tag and push the new release
git tag --sign ${VERSION} -m "${VERSION}"
git push origin ${VERSION}

# tag and push the new test release (for CAPD)
git tag --sign test/${VERSION} -m "${VERSION}"
git push origin test/${VERSION}
```

## Build and push container images (for manual release only)

```
# NOTE Each arch requires its own registry. So far, we only have registries for amd64 and arm64.
# Build the CAPI and CAPD images for every arch
make ALL_ARCH="amd64 arm64" docker-build-all docker-capd-build-all

# Push the CAPI and CAPD images for every arch
make ALL_ARCH="amd64 arm64" docker-push-all docker-capd-push-all
```

## Create the GitHub Release (for manual release only)

```
# Build the CAPI and CAPD release artifacts
make release

# Create the GitHub release and push the artifacts
export GITHUB_TOKEN=<>
gh release create --repo mesosphere/cluster-api --title ${VERSION} --notes "${VERSION}" ${VERSION}
gh release upload --repo mesosphere/cluster-api ${VERSION} out/*
```
