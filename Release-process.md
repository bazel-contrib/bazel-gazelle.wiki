# Release process

Gazelle releases are built and published automatically when a version tag is pushed. Do not create the release archive, GitHub release, or Bazel Central Registry submission manually.

## Prepare a minor release

### 1. Update rules_go

Update rules_go to the latest available version. This may also be done after any rules_go release; Gazelle serves as a useful integration test.

* Update the `io_bazel_rules_go` repository in `WORKSPACE`.
* Update the rules_go version in `MODULE.bazel`.
* Update the installation example and compatibility table in `README.md`.
* Update the minimum version in `language/go/config.go` if Gazelle will generate targets that require a new rules_go feature. This is a soft requirement; Gazelle may still work with older versions.

### 2. Update Go

Most official Go projects support the two most recent minor releases. Gazelle may use the latest minor release as long as a previous Gazelle branch remains available for users on the prior Go version.

* Update the Go version used for testing in `WORKSPACE`.
* Update the installation example in `README.md`.
* Avoid new language and standard-library features unless the minimum supported Go version is intentionally being raised.

### 3. Run the releaser tool

```shell
bazel run //tools/releaser
```

When updating the Go minor version, pass it to the releaser:

```shell
bazel run //tools/releaser -- -go_version 1.26
```

The tool tidies and vendors Go dependencies, regenerates `deps.bzl` and the Gazelle repository directives in `WORKSPACE`, runs Gazelle, and regenerates the Go standard-package and proto import tables. Review all generated changes before sending them for review.

### 4. Merge the preparation PR

Open a PR containing the preparation changes, wait for CI to pass, and get a maintainer's approval. Merge it before creating the release tag.

## Cut the release

From an up-to-date checkout, tag the commit to release and push the tag:

```shell
git fetch origin
git tag vX.Y.Z origin/master
git push origin vX.Y.Z
```

Pushing the tag starts the [Release workflow](https://github.com/bazel-contrib/bazel-gazelle/actions/workflows/release.yaml). It:

1. Runs `bazel test //...` against the tagged revision.
2. Builds `bazel-gazelle-vX.Y.Z.tar.gz`, generates installation snippets and release notes, and creates build-provenance attestations.
3. Creates the GitHub release as a draft.
4. Submits the release to the Bazel Central Registry and attaches the remaining attestations.
5. Publishes the GitHub release after the registry-publishing workflow succeeds.

Keeping the release as a draft until all assets are attached makes the process compatible with immutable GitHub releases.

Monitor the Release workflow until it succeeds, then verify the [GitHub release](https://github.com/bazel-contrib/bazel-gazelle/releases) and the generated Bazel Central Registry PR. If the workflow fails, fix the underlying issue and rerun the failed jobs; a failure after the draft is created leaves the release unpublished.

After the release is published, update the version and integrity hash in the `README.md` installation example in a follow-up PR. The archive upload, release notes, attestations, and registry submission are automated; a Bazel mirror request is no longer needed.
