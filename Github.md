## Github Teams

**Core** is for EPO team members

**Team** is for EPO developers

There are other contractor-specific groups that will come and go as needed.

## CI/CD Workflow

...

## Pull Requests

Github repos are configured to only allow PRS to "Rebase and merge" - whenever possible please rebase rather than merge your commits. This is not a hard rule, however. If you are in "rebase hell" then stashing your changes and resetting the branch is an option, or just doing a merge. Don't force-push to the `develop` or `main` branch unless you know what you are doing and even then ask yourself it is really necessary. Force pushes are a good way to delete git commit history unintentionally.

## Feature Branch Management

The same rebase policy from above applies here. Make every attempt to use rebase instead of merge, but don't spin your tires for too long if a merge can get you out of "rebase hell". 

## Open Source Repositories

Open Source repositories should have both Issues and Discussion enabled.

## Other Special Repositories

Certain repositories act as either template repos or base Docker images. It is crucial that these are not removed unless the idea is to altogether remove the template or Docker base image. The repos will have "template" or "base-image" in the name. The base images in particular should not be altered unless you are knowledgeable of all the Dockerfiles that make use of the base image as there may be unintended bugs that arise if so.
