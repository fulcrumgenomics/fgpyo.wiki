1. **make sure you're on the `main` branch**
2. run `poetry build && poetry publish`
3. tag the release, and update release notes on github
4. bump the minor version in the `pyproject.toml` file, for example to bump from `0.0.1` to `0.0.2`:
```
poetry version 0.0.2
```