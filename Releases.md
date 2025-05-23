Steps to prepare releases
=========================
- Check translations ([[Continuous translations]])
  - Update templates
  - translate (maybe call out in the forum)
  - merge translations
  - generate WebUI translation file

- Check Database migrations

Do the release:
===============
1. Create a PR with the necessary changes:
  * Change `VERSION` in `setup.py` and `version` in `doc/conf.py` (TODO: get the latest tag from GIT)
  * Update Changelog
  * Update `AUTHORS.md`

2. When the PR is merged, tag the merge commit in the master branch with `git tag <version>`
3. Push the tag to GitHub: `git push origin --tags <version>`. An automated build will be triggered by the `python-dist.yml` workflow.
  * In case of a `dev` tag, a `pre-release` release will be published on the Release page
  * In case of a regular release, a draft release will be added to the Release page. Add the Changelog to the Release text an publish it.

After the Release:
==================
1. (major/minor update) Create a new branch for the release where all the bug-fixes will be based from
2. (path update) Merge changes from release branch into master
3. In the master branch:
  * Check if we need to add/remove supported Python versions (in `setup.py` and `python.yaml` workflow. See also [[Python Version Matrix]])
  * Update all requirements to the latest versions (Note `ldap3`, `PyOpenSSL`, `SQLAlchemy` and `cryptography`)

    To update the requirements files run:
    * `pip-compile -U --allow-unsafe --generate-hashes --output-file=requirements.txt`
    * `pip-compile -U --allow-unsafe --extra=test --generate-hashes --output-file=tests/requirements.txt`
    * `pip-compile -U --allow-unsafe --extra=doc --generate-hashes --output-file=doc/requirements.txt`

  * Update WebUI components (currently stuck with AngularJS but working on it. We probably need to compile TypeScript stuff for the new WebUI)

Patch Releases:
---------------
1. TODO