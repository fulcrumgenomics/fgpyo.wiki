### Publishing to test.pypi

1. Config the repository `$ poetry config repositories.testpypi https://test.pypi.org/legacy/`
2. build the package with `$ poetry build`
3. test run `$ poetry publish -r testpypi -u <username> -p <password> --dry-run`
4. publish with `$ poetry publish -r testpypi -u <username> -p <password>`
5. test install with `$ pip install --index-url https://test.pypi.org/simple/ --extra-index-url https://pypi.org/simple fgpyo`

### Publishing to PyPi
1. **make sure you're on the `main` branch**
2. remove the `-dev` suffix in the version in the `pyproject.toml` file, for example to bump from `0.0.4-dev` to `0.0.4`: 
```
$ poetry version 0.0.4
```
3. commit and tag the release, push to github
4. build the package with `$ poetry build`
5. test run `$ poetry publish --dry-run`
6. publish with `$ poetry publish`
7. update release notes on github
8. bump the minor version in the `pyproject.toml` file, for example to bump from `0.0.4` to `0.0.5-dev`:
```
$ poetry version 0.0.5-dev
```
9. commit and push to github