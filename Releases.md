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
3. Push the tag to GitHub: `git push --tags <version>`
