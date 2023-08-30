# Release

To create a new release of this CLI, make a new git tag, and just push.

It will run the `release.yaml` Github workflow, which creates a new draft Release in the repository, and a new PR to the [homebrew-deploifai](https://github.com/deploifai/homebrew-deploifai) tap.

Create a new git tag

```shell
git tag -a <version>

# example:
git tag -a v0.5.0
```

Push the git tag

```shell
git push --tags
```

This triggers a [release](https://github.com/deploifai/cli-go/actions) Github Action to run. Wait for it to finish, it will create a draft release.

Publish the [Draft Release](https://github.com/deploifai/cli-go/releases) that comes with the tag used.

This triggers a [dispatch release](https://github.com/deploifai/cli-go/actions) Github Action to run. Wait for it to finish, it will create Pull Requests in [homebrew-deploifai](https://github.com/deploifai/homebrew-deploifai/pulls), and [scoop-deploifai](https://github.com/deploifai/scoop-deploifai/pulls).

Approve those pull requests.