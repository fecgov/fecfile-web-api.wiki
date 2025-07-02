# Repositories

- API: https://github.com/fecgov/fecfile-web-api
- API proxy: https://github.com/fecgov/fecfile-api-proxy
- Web app: https://github.com/fecgov/fecfile-web-app
- Validator: https://github.com/fecgov/fecfile-validate

_Special Note:_ If the fecfile-validate repo was updated, the commit of the update needs to be updated in the requirements.txt file in the fecfile-web-api repo otherwise the CircleCI cache will not roll out the change.


## Create a feature branch

Using git-flow extensions:
`git flow feature start feature_branch`

Without the git-flow extensions:  
`git checkout develop`  
`git pull`  
`git checkout -b feature/feature_branch develop`

- Developer creates a GitHub PR when ready to merge to `develop` branch
- Reviewer reviews and merges feature branch into `develop` via GitHub
- [auto] `develop` is deployed to `dev`

## Create a release branch

See [Repositories](#repositories) for full list 
- Make sure all PRs for the given sprint are merged

- Using git-flow extensions:
```
git checkout develop
git pull 
git flow release start sprint-#
git push --set-upstream origin release/sprint-#
```

- Without the git-flow extensions:
```
git checkout develop
git pull
git checkout -b release/sprint-# develop
git push --set-upstream origin release/sprint-#
```

- Developer creates **two** PRs per repository in GitHub to merge `release/sprint-#` branch into `main` and `release/sprint-#` into `release/test` branches to track if commits pass deployment checks. The actual merge will happen when deploying a release to test/production.
- (optional) Tag reviewers on pull request(s)
- Pushing the release branch triggers deploying to STAGE. Make sure deploys and end-to-end-tests pass (may need to re-run E2E).
- Test logging in to stage environment ([stage.fecfile.fec.gov](https://stage.fecfile.fec.gov/))
- Let the team know (and email QA team) that the release branch has been deployed to stage, ask developers to review their work there

## Create and deploy a hotfix

- Using git-flow extensions:

```
git flow hotfix start my-fix
# Work happens here
git flow hotfix finish my-fix
```

- Without the git-flow extensions:

```
git checkout -b hotfix/my-fix main
# Work happens here
git push --set-upstream origin hotfix/my-fix
```

- Developer creates a hotfix branch, commits changes, and **makes a PR to the `main` and `develop` branches**:
- Reviewer merges hotfix/my-fix branch into `develop`
- [auto] `develop` is deployed to `dev`. Make sure the build passes before deploying to `main`.
- Trigger rebuild of `main` without hotfix to ensure stable build.
- If deploy to develop is successful, reviewer merges hotfix/my-fix branch into `main`.

## Deploying a release to test and production

See [Repositories](#repositories) for full list 

First redeploy `main` branch 

- Rebuild the current `main` branch for each repo in CircleCI and make sure the deploys all succeed; these rebuilds can be done concurrently
- [API main branch](https://app.circleci.com/pipelines/github/fecgov/fecfile-web-api?branch=main)
- [API proxy main branch](https://app.circleci.com/pipelines/github/fecgov/fecfile-api-proxy?branch=main)
- [Web app main branch](https://app.circleci.com/pipelines/github/fecgov/fecfile-web-app?branch=main)

Then deploy to Test
- Make sure reviewers have approved `release/sprint-#` -> `release/test` PRs in all repos (API/web app/proxy/validate)
- Merge the `release/sprint-# -> release/test` [fecfile-web-api PR](https://github.com/fecgov/fecfile-web-api/pulls?q=is%3Apr+is%3Aopen+release) and check [CircleCI](https://app.circleci.com/pipelines/github/fecgov/fecfile-web-api?branch=release%2Ftest) for passing tests and successful deploy before continuing
- Merge the `release/sprint-# -> release/test` [fecfile-web-app PR](https://github.com/fecgov/fecfile-web-app/pulls?q=is%3Apr+is%3Aopen+release) and check [CircleCI](https://app.circleci.com/pipelines/github/fecgov/fecfile-web-app?branch=release%2Ftest) for passing tests and successful deploy before continuing
- Merge the  `release/sprint-# -> release/test` [fecfile-api-proxy PR](https://github.com/fecgov/fecfile-api-proxy/pulls?q=is%3Apr+is%3Aopen+release) and check [CircleCI](https://app.circleci.com/pipelines/github/fecgov/fecfile-api-proxy?branch=release%2Ftest) for passing tests and successful deploy before continuing
- Merge the `release/sprint-# -> release/test` [fecfile-validate PR](https://github.com/fecgov/fecfile-validate/pulls?q=is%3Apr+is%3Aopen+release) and check [CircleCI](https://app.circleci.com/pipelines/github/fecgov/fecfile-validate?branch=release%2Ftest) for passing tests
- If commits were made to `release/sprint-#`:
    - Developer creates a PR in GitHub to merge `release/sprint-#` branch into the `develop` branch
    - Reviewer approves PR and merges into `develop`

Then deploy to Prod
- Make sure reviewers have approved `release/sprint-#` -> `main` PRs in all repos (API/web app/proxy/validate)
- Merge the `release/sprint-# -> main` [fecfile-web-api PR](https://github.com/fecgov/fecfile-web-api/pulls?q=is%3Apr+is%3Aopen+release) and check [CircleCI](https://app.circleci.com/pipelines/github/fecgov/fecfile-web-api?branch=main) for passing tests and successful deploy before continuing
- Merge the `release/sprint-# -> main` [fecfile-web-app PR](https://github.com/fecgov/fecfile-web-app/pulls?q=is%3Apr+is%3Aopen+release) and check [CircleCI](https://app.circleci.com/pipelines/github/fecgov/fecfile-web-app?branch=main) for passing tests and successful deploy before continuing
- Merge the  `release/sprint-# -> main` [fecfile-api-proxy PR](https://github.com/fecgov/fecfile-api-proxy/pulls?q=is%3Apr+is%3Aopen+release) and check [CircleCI](https://app.circleci.com/pipelines/github/fecgov/fecfile-api-proxy?branch=main) for passing tests and successful deploy before continuing
- Merge the `release/sprint-# -> main` [fecfile-validate PR](https://github.com/fecgov/fecfile-validate/pulls?q=is%3Apr+is%3Aopen+release) and check [CircleCI](https://app.circleci.com/pipelines/github/fecgov/fecfile-validate?branch=main) for passing tests
- Delete `release/sprint-#` branches prior to the current `release/sprint-#` branch, if they exist
- Publish a new release using tag sprint-#, be sure to Auto-generate release notes
  - On Github, click on "Code" tab, then the "tags" link, then the "Releases" toggle
  - Click the button "Draft a new release"
  - Enter the new sprint tag "sprint-XX"
  - Set Target option to "main"
  - Set Release title to "sprint-XX"
  - Click the button "Generate release notes"
  - Click the "Publish release" button