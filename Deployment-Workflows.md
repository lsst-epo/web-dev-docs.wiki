## Branches

### Production

If a branch branches off `main` and is tagged `prod` or `release <WHATEVER>`  it will automatically deploy to the Production Environment on GCP.

### Integration

The `main` branch will automatically deploy to the Integration Environment on GCP whenever a new PR from the `develop` branch is successfully rebased & merged to `main`.  There are no direct pushes to `main` allowed.

### Development

The `develop` branch will automatically deploy to the Development Environment in GCP whenever a new PR from a feature branch is successfully rebased & merged to `develop`.  There are no direct pushes to `develop` allowed.

### Features

If a branch has a PR for `develop` a new cloud instance is spun up on the GCP.  This demo instance is torn down after the PR is successfully rebased & merged into `develop`.

## Secrets

There are two types of secrets that we make use of: **build-time** **secrets** and **runtime secrets**. 

**Runtime secrets** are managed by Google Cloud's Secret Manager. 

**Build-time secrets** are managed in Github Secrets.  Because they are required for a successful deploy to Google Cloud, and because of the nature of project folder/hierarchy separation within Google Cloud, and distinct service accounts for each project, it is prudent that when Github Secrets are created their naming reflects the project, environment, and the context of the secret.

**Example:**

Consider a scenario where you need to create a Github Secret to deploy to App Engine for the Skyviewer application. This deployment requires a service account. Reasonable naming of the secret might follow this naming pattern:

*SKYVIEWER_DEV_SERVICE_ACCOUNT*

...or...

*SV_DEV_SERVICE_ACCT*

**Always** limit the visibility of a secret to only the repositories that require it. Never make a secret visible to all repositories.

# 
