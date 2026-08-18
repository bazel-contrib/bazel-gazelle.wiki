# Release process

Gazelle releases are built and published automatically when a version tag is pushed. Do not create the release archive, GitHub release, or Bazel Central Registry submission manually.

## Cut the release tag

From an up-to-date checkout, tag the commit to release and push the tag:

```shell
git fetch origin
git tag vX.Y.Z origin/master
git push origin vX.Y.Z
```

Thats it! Monitor for the [Release workflow](https://github.com/bazel-contrib/bazel-gazelle/actions/workflows/release.yaml) to ensure it properly:

1. Builds `bazel-gazelle-vX.Y.Z.tar.gz`, generates installation snippets and release notes, and creates build-provenance attestations.
2. Creates the GitHub release as a draft.
3. Submits the release to the Bazel Central Registry and attaches the remaining attestations.
4. Publishes the GitHub release after the registry-publishing workflow succeeds.

Keeping the release as a draft until all assets are attached makes the process compatible with immutable GitHub releases.

Monitor the Release workflow until it succeeds, then verify the [GitHub release](https://github.com/bazel-contrib/bazel-gazelle/releases) and the generated Bazel Central Registry PR. If the workflow fails, fix the underlying issue and rerun the failed jobs; a failure after the draft is created leaves the release unpublished.

After the release is published, update the version and integrity hash in the `README.md` installation example in a follow-up PR. The archive upload, release notes, attestations, and registry submission are automated; a Bazel mirror request is no longer needed.
