## Github Teams

**Core** is for EPO team members

**Team** is for EPO developers

There are other contractor-specific groups that will come and go as needed.

## CI/CD Workflow

For most of our application stack repos we follow the same deployment pattern:

`[feature branch]` --> `[develop branch]` --> `[main branch]`

That is to say when you create your feature branch base it off of `develop`, which usually contains the most up-to-date code including code staged for release.

The `develop` branch corresponds to what's in the `development` environment, and the `main` branch corresponds to what's in the `integration` development, and tagged releases deploy to `production`.

That is to say that merging a PR to the following branches triggers a deployment:

`[feature branch]` --> `[develop branch]` == deploy to `development` environment

`[develop branch]` --> `[main branch]` == deploy to `integration` environment

You can monitor how the Github Actions (what powers deployment CI/CD) in the `Actions` tab of the repository. If the action finishes successfully (green icon) it's safe to assume your deployment was successful.

## Pull Requests

### Rebase rather than merge
Github repos are configured to only allow PRS to "Rebase and merge" - whenever possible please rebase rather than merge your commits. This is not a hard rule, however. If you are in "rebase hell" then stashing your changes and resetting the branch is an option, or just doing a merge. 

Don't force-push to the `develop` or `main` branch unless you know what you are doing and even then ask yourself if it is really necessary. Force pushes are a good way to delete git commit history unintentionally. The exception to force-pushing is `git push --force-with-lease` branch clean-up from `develop` -> `main` PRs.

### Commit hygiene - always be squashing
Don't merge multiple commits from a feature branch into `develop` if possible, and it should be possible most of the time. While the PR is  being review, it is always easier for the reviewer if your commits are separated in the following order:

1. One commit the encompasses the feature update or fix
2. Any unrelated/adjacent fixes, minor updates, tech debt clean-up

After review approval, squash all commits and then rebase-and-merge. Ideally, squashing is done on the command line:

```
git reset --soft HEAD~<number of commits>
```

For example, if your PR had 10 commits, before you merge run:

```
git reset --soft HEAD~10
```

Then:

```
git push --force-with-lease
```

At that point, feel free to rebase-and-merge within Github.

### Link PR to Issue
In your PR, link your Issue(s) by referencing the Issue number in a comment, such as:

```
Resolves #123, 124, 125
```

This ties artifacts together and makes it easier for us to find related information when we use Github search.

## Feature Branch Management

Follow the following workflow:

1. There _must_ be a Github Projects ticket for every feature branch, it's easiest to create the Issue and create a branch from the Issue view
2. Prefix your branch with your first and last name initials followed by a `-`, then a short but human-readable (minimal abbreviations and acronyms) name with words separated by snake-case:
```
er-add_funny_photo_to_homepage
```
3. Ensure your commit messages are accurately worded, here is a handy `.gitmessage` that you can drop in your home directory to aid with this:

```
##################################################
# A human-readable, descriptive, brief message ###
##################### 50 character message limit ↓

##################################################
# Reminders
# 1. Don't merge commit messages with short, non-
#    descriptive messages like "fix", "update",
#    or "fixed the thing"
# 2. ALWAYS SQUASH COMMITS BEFORE REBASE-AND-
#    MERGING
##################################################
```

Use `git commit` to trigger Vim to open to add your commit message rather than `git commit -m "..."`

## Open Source Repositories

We are experiencing more and more traffic post-first look and as such we are evaluating the benefits of keeping our repositories `public`. The current drawback are limitations with how we can use organization-level secrets with private repos and Github Actions with a free organization plan. Likely we will move onto a paid plan soon and convert our repos to `private`.

## Other Special Repositories

Certain repositories act as either template repos or base Docker images. It is crucial that these are not removed unless the idea is to altogether remove the template or Docker base image. The repos will have "template" or "base-image" in the name. The base images in particular should not be altered unless you are knowledgeable of all the Dockerfiles that make use of the base image as there may be unintended bugs that arise if so.
