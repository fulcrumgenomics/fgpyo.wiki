1. **make sure you're on the `main` branch**
2. run `poetry build && poetry publish`
3. tag the release, and update release notes on github
4. bump the minor version in the `pyproject.toml` file, for example:
```
-version = "0.1.0"
+version = "0.1.1"
```