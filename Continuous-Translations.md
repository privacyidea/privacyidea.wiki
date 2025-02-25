## How we currently do translations:
1. extract the strings from the sources
   * `make translate`
   * `make translate-server`
2. Commit the translation templates so [weblate](https://hosted.weblate.org/projects/privacyidea/) can pick them up
3. Translate with weblate, weblate creates a PR with the translations for UI/Backend. The Backend PR already contains the compiled `.mo` files
4. Compile WebUI translation file (`grunt nggettext_compile`)


## How we want to do translations:
