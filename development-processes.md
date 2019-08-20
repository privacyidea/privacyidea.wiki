We need to get a better structure in our development.
We look at two areas: issues and pull requests.

## Issues

Dimensions:
* Priority (high/medium/low)
* Topic(s) (RADIUS/Resolver/...)
* Type (Bug report/Feature request/Enhancement...)
* Progress (not assigned/assigned/wip/waiting for review)

## Labels

Todos:

* Check the issue label stylegyde
* redefine the labels
* use the description for the labels, so that everbody has the same understanding of this label

more thoughts:

* we might have label like "work in progress", so that we know that an assigned developer started working on it.

## Templates

Check if we can redefine the templates. 
Do we need to add better labels to the issue templates?
The templates should **help** the issue opener to write the issue and not make it more complicated for him.

# Pull Requests

* We should have no PR without an issue
* each issue, that is part of the PR should be assigned to a milestone
* => the changelog for a milestone can be created by collecting the closed issues in the milestone
* assign the review to only *one* reviewer
* the issue opener should be assign as (additional) reviewer.
* The assigned reviewer is responsible for the review. If he can not review he needs to pass this PR to another one.
* If two reviewers are assigned (the technical reviewer and the issue opener) both have to approve the PR
