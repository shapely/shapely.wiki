Releasing:

* Check or update the copyright year on Line 15 in `shapely/docs/conf.py`
* Update `version` and `release-date` fields in `CITATION.txt`
* Make an empty release commit: ``git commit --allow-empty -m 'RLS: 2.0.0'``
* Tag the commit using an annotated tag. ``git tag -a 2.0.0 -m "Version 2.0.0"``
* Push the RLS commit ``git push upstream main``
* Also push the tag! ``git push upstream --tags ``
* Then the github worflow will create sdist/wheel, upload to PyPI, create a GitHub release, and attach the sdist
* Manually update the GitHub release body text (with content from changelog)

Packaging:

* update on conda-forge should be done automatically once the github release is made
* PyPI is already done by workflow from GitHub actions
* Manually download the aarch64 wheels from CircleCI and upload those to PyPI using twine:

  ```
  mkdir wheelhouse
  cd wheelhouse
  export CIRCLE_TOKEN=':your_token'
  curl -H "Circle-Token: $CIRCLE_TOKEN" https://circleci.com/api/v1.1/project/github/shapely/shapely/latest/artifacts \
     | grep -o 'https://[^"]*' \
     | wget --verbose --header "Circle-Token: $CIRCLE_TOKEN" --input-file -

  twine upload *
  ```
