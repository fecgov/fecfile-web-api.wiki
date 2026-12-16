# Repositories

- API: https://github.com/fecgov/fecfile-web-api
- API proxy: https://github.com/fecgov/fecfile-api-proxy
- Web app: https://github.com/fecgov/fecfile-web-app
- Validator: https://github.com/fecgov/fecfile-validate

_Special Note:_ If the fecfile-validate repo was updated, the commit of the update needs to be updated in the `requirements.txt` file in the fecfile-web-api repo and the `packages.json` file in the fecfile-web-app repo, otherwise the CircleCI cache will not roll out the change.

# Automatic deployment of branches
CircleCI will automatically deploy to environments based on changes to branches.

| Environment | Branch |
|---|---|
|DEV|develop|
|STAGE|release/sprint-_xx_|
|TEST|release/test|
|PROD|main|


# Create a feature branch

Using git-flow extensions:
`git flow feature start feature_branch`

Without the git-flow extensions:  
```
git checkout develop
git pull
git checkout -b feature/feature_branch develop
```

- Developer creates a GitHub PR when ready to merge to `develop` branch
- Reviewer reviews and merges feature branch into `develop` via GitHub
- [auto] `develop` is deployed to DEV

# Cut the release 

See [Repositories](#repositories) for full list 
- Make sure all PRs for the given sprint are merged
- Check to make sure `develop` isn't missing any changes from `main` in all repos (example: https://github.com/fecgov/fecfile-web-api/compare/develop...main)
- For any of the repositories that have changes in the current sprint, follow the next steps (No need to make a release branch if there are not changes in a repository for this sprint)
- Start with proxy, then validate, then api, then app
- Create a release branch:
  - NOTE:  Pushing to the repo will initiate the deploy to stage environment.  You can monitor the tests and deploy process from [circleci](https://app.circleci.com/pipelines/github/fecgov).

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
- Developer creates **two** PRs per repository in GitHub to merge `release/sprint-#` branch into `main` and `release/sprint-#` into `release/test` branches. The actual merge will happen when deploying a release to TEST/PROD.
- Tag reviewers on pull request(s) 
- Make sure deploys and end-to-end-tests pass (may need to re-run E2E).
  - Check things like migrations working correctly on api deploy
- Test logging in to STAGE environment ([stage.fecfile.fec.gov](https://stage.fecfile.fec.gov/))
- Update the CircleCI `nightly-latest-sprint` schedule trigger target branch to this new one `release/sprint-#` 
  - navigate to [CircleCI Project Setup](https://app.circleci.com/settings/project/github/fecgov/fecfile-web-app/setup) page, expand accordion, and click the edit button
  - update the target branch to the *new* `release/sprint-#` 
  - scroll down and click save
- Let the team know (and tag QA team) that the release branch has been deployed to STAGE, ask developers to review their work there

# Create and deploy a patch to STAGE

```
git checkout release/sprint-#
git pull
git checkout -b patch/my-fix release/sprint-#
# Work happens here
git push --set-upstream origin patch/my-fix
```

- Developer checks out / pulls most recent version of release branch
- Developer creates a patch branch, commits changes, and **makes a PR to the `release/sprint-#` branch**:
- Reviewer approves
- Developer or Reviewer merges patch/my-fix branch into `release/sprint-#`
- [auto] `release/sprint-#` is deployed to STAGE.
- If deploy to STAGE is successful, Developer creates a backfill pr to merge `release/sprint-#` into `develop`
  - Note: Please avoid merging the patch branch directly into develop to backfill.  This has a nasty side effect of showing false positive diffs between `release/sprint-#` and `develop`, making the prod deployer's job harder.
- Reviewer approves
- Developer or Reviewer merges backfill PR
- [auto] `develop` is deployed to DEV

# Create and deploy a hotfix to PROD and TEST

- Using git-flow extensions:

```
git flow hotfix start my-fix
# Work happens here
git flow hotfix finish my-fix
```

- Without the git-flow extensions:

```
git checkout main
git pull
git checkout -b hotfix/my-fix main
# Work happens here
git push --set-upstream origin hotfix/my-fix
```

- Developer creates a hotfix branch *off main*, commits changes, and **makes a PR to the `main`, `release/test` and `develop` branches**:
- Reviewer merges hotfix/my-fix branch into `develop`
- [auto] `develop` is deployed to DEV. Make sure the build passes before deploying to `main`.
- Trigger rebuild of `main` without hotfix to ensure stable build.
- If deploy to DEV is successful, reviewer merges hotfix/my-fix branch into `main` and `test`
- Make sure E2E tests pass in `main` and `test`

# Deploying a release to TEST and PROD

See [Repositories](#repositories) for full list.

First deploy to TEST:
- Make sure reviewers have approved `release/sprint-#` -> `release/test` PRs in all repos (API/web app/proxy/validate)
- Rebuild latest deploy to test via `release/test` branch in CircleCI
- Merge the `release/sprint-# -> release/test` [fecfile-web-api PR](https://github.com/fecgov/fecfile-web-api/pulls?q=is%3Apr+is%3Aopen+release) and check [CircleCI](https://app.circleci.com/pipelines/github/fecgov/fecfile-web-api?branch=release%2Ftest) for passing tests and successful deploy before continuing
- Merge the `release/sprint-# -> release/test` [fecfile-web-app PR](https://github.com/fecgov/fecfile-web-app/pulls?q=is%3Apr+is%3Aopen+release) and check [CircleCI](https://app.circleci.com/pipelines/github/fecgov/fecfile-web-app?branch=release%2Ftest) for passing tests and successful deploy before continuing
- Merge the  `release/sprint-# -> release/test` [fecfile-api-proxy PR](https://github.com/fecgov/fecfile-api-proxy/pulls?q=is%3Apr+is%3Aopen+release) and check [CircleCI](https://app.circleci.com/pipelines/github/fecgov/fecfile-api-proxy?branch=release%2Ftest) for passing tests and successful deploy before continuing
- Merge the `release/sprint-# -> release/test` [fecfile-validate PR](https://github.com/fecgov/fecfile-validate/pulls?q=is%3Apr+is%3Aopen+release) and check [CircleCI](https://app.circleci.com/pipelines/github/fecgov/fecfile-validate?branch=release%2Ftest) for passing tests
- Test logging in to TEST environment ([test.fecfile.fec.gov](https://test.fecfile.fec.gov/))

Backfill to develop:
- If commits were made to `release/sprint-#`:
    - Developer creates a PR in GitHub to merge `release/sprint-#` branch into the `develop` branch
    - Reviewer approves PR and merges into `develop`

Then deploy to PROD:
- Make sure reviewers have approved `release/sprint-#` -> `main` PRs in all repos (API/web app/proxy/validate)
- Rebuild latest deploy to prod via `main` branch in CircleCI
- Merge the `release/sprint-# -> main` [fecfile-web-api PR](https://github.com/fecgov/fecfile-web-api/pulls?q=is%3Apr+is%3Aopen+release) and check [CircleCI](https://app.circleci.com/pipelines/github/fecgov/fecfile-web-api?branch=main) for passing tests and successful deploy before continuing
- Merge the `release/sprint-# -> main` [fecfile-web-app PR](https://github.com/fecgov/fecfile-web-app/pulls?q=is%3Apr+is%3Aopen+release) and check [CircleCI](https://app.circleci.com/pipelines/github/fecgov/fecfile-web-app?branch=main) for passing tests and successful deploy before continuing
- Merge the  `release/sprint-# -> main` [fecfile-api-proxy PR](https://github.com/fecgov/fecfile-api-proxy/pulls?q=is%3Apr+is%3Aopen+release) and check [CircleCI](https://app.circleci.com/pipelines/github/fecgov/fecfile-api-proxy?branch=main) for passing tests and successful deploy before continuing
- Merge the `release/sprint-# -> main` [fecfile-validate PR](https://github.com/fecgov/fecfile-validate/pulls?q=is%3Apr+is%3Aopen+release) and check [CircleCI](https://app.circleci.com/pipelines/github/fecgov/fecfile-validate?branch=main) for passing tests
- Test logging in to PROD environment ([fecfile.fec.gov](https://fecfile.fec.gov/))

Finally:
- Delete `release/sprint-#` branches prior to the previous `release/sprint-#` branch, if they exist
- Publish a new release using tag sprint-#, be sure to Auto-generate release notes
  - On Github, click on "Code" tab, then the "tags" link, then the "Releases" toggle
  - Click the button "Draft a new release"
  - Enter the new sprint tag "sprint-XX"
  - Set Target option to "main"
  - Set Release title to "sprint-XX"
  - Click the button "Generate release notes"
  - Click the "Publish release" button

# Manually deploying out of band
(e.g. deploying test branches to DEV)

Communicate with the entire team that you will be utilizing the environment for a test release.  Ensure that no one else is using that environment for a more critical purpose.

Be careful not to deploy changes ahead of their release - when targeting develop, branch off develop. When targeting release, branch off latest release branch.  Make sure to get a fresh pull of whichever branch you fork.

In order to deploy a non-standard branch to an enviroment you must alter the deployment logic within your branch.  Where to find and alter that deployment logic varies between apps:
- fecfile-web-api and fecfile-web-app
  - update `tasks.py` DEPLOY_RULES to change intended environment to use the desired branch
  - update `.circleci/config.yml` deploy-job filters > branches > only to include the desired branch
- fecfile-api-proxy
  - `bin/cf_deploy.sh` change branch logic
