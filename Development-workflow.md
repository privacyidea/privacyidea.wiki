# Development Workflow

Here we describe our development workflow for branches and releases

## Releases

### Requirements
Proposal:

In order to keep the requirements up to date, we need a defined process for the update.
1. Directly after tagging the new (major) release, we update all required python packages to their respective current version in the ``requirements.txt``-file (Unless there is an obvious show-stopper/failure in a package).
2. This *environment* will be used for development and testing of the next release.
3. The *environment* of a released version stays fixed unless there is a security issue or a bug directly affecting the privacyIDEA-workflow.

The ``setup.py`` should only contain direct dependencies and no upper version limit.

We should implement a nightly/weekly run of the test suite using CircleCI/Travis with a ``setup.py``-based installation to catch *rogue* packages.

Links:
- https://nvie.com/posts/pin-your-packages/
- https://nvie.com/posts/better-package-management/
- https://hynek.me/articles/python-app-deps-2018/

Done:
- [x] Setup testing with up-to-date dependencies (Done with CircleCI).