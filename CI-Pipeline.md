# Continuous Integration (CI) Pipeline
Currently we use the following services for [Continous Integration](https://en.wikipedia.org/wiki/Continuous_integration):
* [Github](https://github.com/dzhw/metadatamanagement)
* [Github Actions](https://github.com/dzhw/metadatamanagement/actions)
* [Codecov](https://codecov.io/gh/dzhw/metadatamanagement): code coverage, uploaded from the JaCoCo report
* [Snyk](https://snyk.io/org/rreitmann/projects)

## GitHub Actions workflows

| Workflow | Trigger | What it does |
|---|---|---|
| `build.yml` (Build) | Push to any branch except `development`, `test`, `master` | Runs `deploy/build.sh`: Maven build with profile `dev`, including PMD, the JUnit tests and the JaCoCo report. Coverage is **not** uploaded to Codecov. |
| `build-and-deploy.yml` (Build and Deploy) | Push to `development`, `test`, `master` | Runs `deploy/build-and-deploy.sh`, which builds with Maven profile `dev`, `test` or `prod` (`development` uses `dev`). It then pushes the Docker image to Amazon ECR and restarts the ECS tasks of that stage. It also uploads coverage to Codecov, deploys the JavaDoc to GitHub Pages and reports the result to Slack. |
| `check-elsst-version.yml` | Monthly, manually, or on PRs touching the ELSST integration | Checks whether MDM uses the current ELSST version. If the scheduled check fails, it opens an issue. |
| `nightly-e2e-tests.yml` | Manual only (the nightly schedule is commented out) | Robot Framework E2E tests on Sauce Labs. Not maintained: it still uses the retired `ubuntu-18.04` runner and will most likely fail. See [[Robot Framework|Robot-Framework]]. |

The backend unit and integration tests use [Testcontainers](https://testcontainers.com/), which start MongoDB and Elasticsearch in Docker during the build. The CI runners provide Docker; locally you need a running Docker daemon to run the tests.

Static code analysis during the build is done with PMD only. Checkstyle and SpotBugs are disabled in the `pom.xml`. There are no frontend unit tests (Jasmine/Karma) in the build.

Our development system currently runs on AWS ECS in a Fargate cluster and can be found here:
[[https://dev.metadata.fdz.dzhw.eu]]
