## Pull Requests and Code Reviews

##### PR descriptions

We use github's *pull requests*. In general, a pull request description should mention the issue that is being worked on (e.g. "Working on #xyz" or "Closes #xyz", see [keywords](https://help.github.com/en/articles/closing-issues-using-keywords)). The issue should be part of a milestone. This makes it easier to generate the changelog of a new release.

##### Code Reviews

We perform code reviews. Each pull request should be reviewed by one or more team members before it is merged.

##### Choosing a Reviewer

In the following, we call the requester of a pull request the *developer* and differentiate between *external contributors* and *team members*:

* External contributors are contributors from the community. An external developer can simply open a pull request. The team then decides on a reviewer and request a review accordingly.
* A team member explicitly requests a review from one or more other team members. In order to find a suitable reviewer, a developer may refer to the [development team list](Development-Team).

We *do not* request reviews from the whole team, because this makes it hard to delegate responsibility.

If the reviewer is currently too busy to deal with the PR, or thinks someone else would be better-suited to review the PR, the reviewer can dismiss the request and request a review from someone else.

The developer is responsible for reminding the reviewer of the pull request. It may also be helpful to sit down together in person to discuss the PR.

##### Multiple Reviewers

The developer may also request reviews from multiple team members. This may make sense if the PR spans across multiple layers of the architecture (e.g. backend *and* frontend), or if the developer wants both a functional (does the PR fix the bug?) and technical review (is the code review?). If a developer requests multiple reviews, the PR description should explicitly state if *all* reviews should be positive, or if *one* positive review is sufficient.