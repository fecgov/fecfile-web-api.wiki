At times it will be necessary to deploy a change to environment variables outside of the normally scheduled sprint deploys.  An example is updating the FECFormat version when EFO releases a new version.

- Create a branch off of the one responsible for deploying the environment you intend to update: 
```
develop -> dev
release/sprint-x -> stage
release/test -> test
main -> prod
```
- Update the environment variables in the manifest files.
- Create a PR for that branch into the target branch.  If the deploy needs to happen on a certain date, specify that in the PR title. example: `[MERGE on 05/27]...`
- If the change is for Production, before merging, re-deploy production in Circle from the last deploy to identify potential platform/dependency issues.
- After approval, the creator of the branch can merge the PR, initiating the deploy.
- Create a backfill PR to develop and merge after approval.
