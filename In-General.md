### Quicklinks

[Introduction](#introduction)

[The Big Picture](#the-big-picture)

[Starting from Scratch](#starting-from-scratch)

[Project Dependencies](#project-dependencies)


***


## Introduction
This section describes some high-order web development considerations, critical system-wide dependencies useful for most any project, and project-level tools used in much of our work. We'll try to explore both the what and the why.

## The Big Picture

## Starting from Scratch
Currently, the EPO team exclusively uses Macs. Therefore all of the tools and processes described are going to be Mac specific, but almost everything is applicable to developing on a Windows or Linux machine, and alternative commands, software, etc. should be readily available (we're not discussing anything too crazy here).

### Homebrew
[Homebrew](https://brew.sh/) is one of those where have you been all my life products. In their own words, it's "The missing package manager for macOS." If you've done much web development without Homebrew you have probably run into many moments where packages or shared dependencies collide, or you hunt all over your file system to delete one version of something just to confidently upgrade to another, or some things are in one user's directory, or some other's bin, or etc, or you're always `sudo` installing everything, and on and on.  Well, for the most part Homebrew gets you around all that by being your one source of truth for everything non-stock on your Mac. 

They have some pretty fantastic [documentation](https://docs.brew.sh/) and there are lots of [installation tutorials](https://www.howtogeek.com/211541/homebrew-for-os-x-easily-installs-desktop-apps-and-terminal-utilities/) out there, so we'll breeze through how to install Homebrew, callout a few commands, and then move on to some packages you should use Homebrew to install.

**Install:** `/usr/bin/ruby -e "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/master/install)"`

**Update:** `brew update`

**Get a Package:** `brew install PACKAGE-NAME`

**Update a Package:** `brew upgrade PACKAGE-NAME`

**List Packages Installed with Homebrew:** `brew list`

**What's wrong with Homebrew:** `brew doctor`

### Git
[Git](https://git-scm.com/) makes the world go 'round.  No really.  If you are building software (for the web or otherwise) you are going to use Git.  Even if you're not committing your work to Github, you're still going to use Git. So get used to it. It's so ubiquitous, we're not going to spend anytime here going through the basics, instead we'll callout a couple best practices we like on the EPO team.

**Install:** `brew install git`

**Git Config:** `git config` You can find the Git Config at `~/.gitconfig` and you can [configure a lot of things](https://git-scm.com/docs/git-config)
* [Configure a git message template](https://thoughtbot.com/blog/better-commit-messages-with-a-gitmessage-template).  Checkout our [commit message template](Commit-Message-Template). Along with the template you'll find a description of how it aims to help you write stronger commit messages. You can also create pull request templates (we do not currently have a pull request template. Maybe you have a suggestion?)
* Pick your editor of choice (used for messages, rebases, etc.). If your editor is already aliased: `git config --global core.editor "EDITOR-ALIAS"`.  Otherwise enter the absolute path to the editor: `git config --global core.editor "PATH/TO/EDITOR"`

**Git Branches:** Include the JIRA ticket key (like `EPO-1111`) in your branch name to associate your pull request with that JIRA ticket. If you know multiple people are going to be committing work to a single JIRA ticket, but on separate branches, differentiate your branch from theirs (like `YOUR-NAME/EPO-1111`)

**Git Commits:** `git commit` Short, sweet, and to the point. [Learn more about message format, and JIRA & Github integrations]((Commit-Message-Template)). 
* Many commits may refer to the same JIRA ticket; no commit should refer to more than one JIRA ticket. Each commit should deliver a feature, chore, or bug fix
* It's the end of the day and you're not ready to push a full on commit? Commit and push your work to a branch anyway, but use a placeholder message `git commit -m "[WIP]"`. Later, when you finish your work, ammend your work and change the message `git commit --amend`.  Note: because you already have a message you won't see your commit message template. Observing this practice ensures that even if your computer explodes during the night, at least the next morning you won't have to readdress that pesky problem from the day before.  RIP computer.

**Git Rebasing:** `git rebase` Rebasing is such a powerful tool
* Merge messages in the log are for squares.  To avoid them, always rebase your work on top of master before submitting or merging a pull request: while on your working branch `git rebase origin/master`
* If your project has multiple contributors, rebase your work onto master after every commit to avoid any merge conflicts down the line.
* Do a set of commits in your pull request feel too granular? Do they all add up to a single feature, chore, or bug fix?  Do your commit messages in your pull request feel all wrong? Start an [interactive rebase](https://thoughtbot.com/blog/git-interactive-rebase-squash-amend-rewriting-history): `git rebase -i HEAD~NUMBER-OF-COMMITS-BACK`. Once in an interactive rebase you can combine, rewrite, or skip commits.

**Git Pull Requests:** You can [submit and merge pull requests from the command line](https://git-scm.com/docs/git-request-pull). We generally work in the Github repo to do this.
* Pull request messages, like commit messages, should include a short summary log line as well as a more detailed explanation
* Include the JIRA ticket key (like `EPO-1111`) in your branch name to associate your pull request with that JIRA ticket.  Each JIRA ticket should be satisfied by a pull request

### nodenv
[nodenv](https://github.com/nodenv/nodenv) is a [Node](https://nodejs.org/en/about/) version manager.  While EPO is in a position to dictate the Node version space across all of our products, using a version manager is still a meaningful pattern because it maintains flexibility, and it provides a record of the Node version at a project level.

**Install:** `brew install nodenv`

**Global Node:** `nodenv global VERSION-NUMBER` (writes version to `~/.nodenv/version`)

**Local Node:** `nodenv local VERSION-NUMBER` (creates `.node-version` file in root of your project)

The one up nodenv has on [other another similar Node version manager](https://github.com/nvm-sh/nvm) is that in addition to setting the Node version from the command line, you can also dictate the version by creating your own `.node-version` file in root of your project. And, of course, you can check in your `.node-version` file into git. If you do, then nodenv will automatically find (and if it needs to install) the version of Node stipulated in the `.node-version` file, and you're off to the races. And if whoever develops on your project next also has nodenv, then they're good to go too. If they don't have nodenv, well at least you've left them a self-descriptive file (`.node-version`) in an obvious place (the root of the project) and they won't have to guess too hard what version of Node they should use.

### yarn
[yarn](https://yarnpkg.com/en/) is a node package (module) manager.  It acts as a replacement for [npm](https://github.com/npm/cli). 

**Install:** `brew install yarn`

**Install all dependencies in `package.json`**: `yarn`

**Add a new dependency and add it to `package.json`: `yarn add PACKAGE-NAME`

**Add a new dev dependency and add it to `package.json`: `yarn add -D PACKAGE-NAME`

**Run a node script: `yarn SCRIPT`

Why replace npm with yarn?
* uses all the same registries as npm
* cuter name
* smart about cli so you tend to not have to write as many keywords to execute a command
* mascot is a kitten
* even after a number of v6 improvements to npm, yarn is still smarter and faster about loading dependencies and, in particular, managing nested dependencies (the dependencies of your dependencies dependencies, etc.)
* cuter name