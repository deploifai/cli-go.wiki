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

The draft Release, and the PR then need to be manually published, and accepted for the release to be public.
