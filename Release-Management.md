This page describes the Release Management of our Metadata Management Aplication. We need the Release Management to deliver only new and tested features to a release of this product.

> **Note:** The image below shows the original, older process with a sprint-based release branch. It no longer matches the CI setup. The branches and stages described below are the current ones. See also section 2.1 of [[Entwickler:innen-Doku]].

![Release Management](images/release_management.jpg)

We are using feature branches and some other permanent branches. Every push to `development`, `test` or `master` is built by GitHub Actions and deployed automatically to the matching stage (see [[CI Pipeline|CI-Pipeline]]):

| Branch | Stage |
|---|---|
| `development` | dev (https://dev.metadata.fdz.dzhw.eu) |
| `test` | test (https://test.metadata.fdz.dzhw.eu), used for user acceptance tests |
| `master` | prod |

The commit flow for new features is `feature-branch` -> `development` -> `test` -> `release` -> `master`.

**Master** This branch is only for the production server. It is protected, so commits can only reach it through pull requests.

**Release** Collects the tested changes from `test` before they are merged into `master`. The release branch itself is **not** deployed to any stage.

**Test** Features that are ready for acceptance testing are merged from `development` into `test`. They are then deployed to the test stage.

**Hotfix** These branches are only for hotfixes, if a critical bug was found at the production server. The fixes have to be merged into the Master and Development branch.

**Development** The development branch is primary used as a basic branch for further feature branches. Smaller updates or changes will be commited into this branch directly. Every push is deployed to the **dev** stage.

**Feature Branches** We are using feature branches for developing bigger features/issues. The review happens in the feature branch. This branch will be merged into the development branch after a successfull review. Pushes to feature branches are only built and tested, not deployed.

**Tags** Recent deployments are tagged as `YYYYMMDD-<branch>`, for example `20260610-master`. Older releases used `vYYYY.N.N`, for example `v2024.2.1`.

For further and more detailed information, take a look into this blog post: https://t3n.de/news/git-workflows-zusammenarbeit-1095433

Please Notice: There might be small differences between our Release Management and the blog post.
