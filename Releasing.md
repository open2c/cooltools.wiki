# Release checklist

0. Check `.github/workflows`, `.travis.yml`, `requirements.txt` and `setup.py` and see if anything needs updating.

1. Run the full test suite one final time!

```
pytest
```
2. Build the docs locally and inspect the output.

```
cd docs && make html
```

2. Complete the release notes in `CHANGELOG.md`

3. Bump the version number in `_version.py`

4. Commit and push to master. Wait for CI to give it the all-clear.

```
git commit -m 'Release v0.x.y'
git push origin master
```

5. Draft and issue a new release on Github. Copy the new release notes if you like. Name the release as you would label the tag `v0.x.y`. Releasing will tag the latest commit and will trigger the stable docs build and the PyPI publishing action.

6. Make sure PyPI publishing worked. Be careful, you can't take it back!

7. Fetch the tag you just made.

```
git fetch --tags
```

Note on version numbering:

We follow a rough approximation of semantic versioning. Only major releases (0.X.0) include breaking changes. Minor releases (0.X.Y) are for bug fixes and backwards compatible new features, but if a sufficient number of new features have arrived we will issue a major release even if there are no compatibility breaks.