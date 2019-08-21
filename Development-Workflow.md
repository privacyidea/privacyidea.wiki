This document describes our development workflow: How do we handle issues, how do we develop privacyIDEA, how do we perform code reviews?

## Terminology

In the following, *"we"* and *"team"* refers to the [privacyIDEA development team](https://github.com/orgs/privacyidea/people). *"External contributors"* refers to contributing developers from the community.

## Issues

##### Issue Templates

We encourage external contributors to use one of the predefined issue templates for bugs and feature requests. In case of bug reports, external contributors as well as team members should describe their top-level intent, the expected behavior of the system, its actual behavior, and the steps taken to produce it.

##### Assigning Issues

The team member assigned to an issue is responsible for working on it, creating a pull request and getting the pull request reviewed and merged.

##### Milestones

For each planned release, we create a github milestone. We add issues to milestones in order to keep track of features that should be implemented or bugs that should be fixed for the respective release. This also helps with creating the release changelog later.

## Branches

##### ``master`` branch

Our ``master`` branch represents the current development state. Features are usually added there.

##### Stable branches

For each minor version ``X.Y`` (e.g. 2.23, 3.0, ...), we create a *stable branch* called ``branch-X.Y``, e.g. [``branch-3.0``](https://github.com/privacyidea/privacyidea/tree/branch-3.0). Hotfixes for stable versions are usually added to the stable branches. Stable branches are then merged back into the master branch.

##### Local Branches and Pull Requests

We do not directly work on the ``master`` branch or the stable branches. Instead, we locally create new branches, diverging either from ``master`` or a stable branch. These branches are called ``123/some-shortname``, where "123" refers to an issue number, and "some-shortname" is a short description of the changes. If we are done developing a bugfix, a feature, or a reasonable part of a feature, we open a pull request (see below).

## Pull Requests and Code Reviews

##### PR descriptions

We use github's *pull requests*. The pull request description mentions the issue that is being worked on (e.g. "Working on #xyz" or "Closes #xyz", see [keywords](https://help.github.com/en/articles/closing-issues-using-keywords)). The respective issue should be added to a milestone. This makes it easier to put together changelogs for new releases.

##### Code Reviews

We perform code reviews. Each pull request is reviewed by one or more team members before it is merged.

##### Choosing a Reviewer

In the following, we call the requester of a pull request the *developer* and differentiate between *external contributors* and *team members*:

* An external contributor can simply open a pull request. The team then decides on a reviewer and accordingly requests a review.
* A team member explicitly requests a review from one or more other team members. In order to find a suitable reviewer, a developer may refer to the [development team list](Development-Team).

Even after having created a pull request, the **developer** is still responsible for getting the pull request merged. In particular, the developer is responsible for choosing a suitable reviewer. As the reviewer may not notice an incoming review request due to the high notification load, the developer is responsible for reminding the reviewer of pending review requests. If the reviewer is too busy to deal with the pull request, the developer chooses a different reviewer. 

We *do not* request reviews from the whole team, because this makes it hard to delegate responsibility.

##### Reviewing Pull Requests

The reviewer uses the github [code review features](https://github.com/features/code-review/) to add comments and request changes. The developer addresses the remarks in the following commits and replies to the comments. If the reviewer is satisfied with the changes, the reviewer resolves the respective conversation.

##### Merging a Pull Request

If the reviewer approves a pull request, and if no other reviews have been requested (see below), the reviewer should merge (or rebase or squash and merge) the pull request. When the pull request is merged, the reviewer deletes the feature branch.

##### Multiple Reviewers

The developer may also request reviews from multiple team members. This makes sense if the PR spans across multiple architectural layers (e.g. backend *and* frontend), or if the developer wants both a functional (does the PR fix the bug?) and technical review (is the code review?). If a developer requests multiple reviews, the PR description should explicitly state if *all* reviews should be positive, or if *one* positive review is sufficient.