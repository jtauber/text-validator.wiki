In https://github.com/jtauber/enchiridion, here's what I put in `.github/workflows/text-validation.yml` to validate `enchridion.txt` against the configuration in `text-validator.toml` in the same repo.

```
name: Text validation

on: [push, pull_request]

jobs:
  build:

    runs-on: ubuntu-latest

    steps:
    - uses: actions/checkout@v1
    - name: Set up Python 3.8
      uses: actions/setup-python@v1
      with:
        python-version: 3.8
    - name: Run text
      run: |
        pip install text-validator
        validate-text text-validator.toml enchiridion.txt 
```

You should be able to copy this and just change the last line as appropriate.