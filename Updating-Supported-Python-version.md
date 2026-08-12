Audience: rope developers

Area: maintenance

Rope's supported Python version should remain aligned with CPython's end of life. This page documents the tasks needed to update the test suite and packaging metadata to support the newer version.
 
1. Update the python versions test suite in Github Action: .github/workflows/main.yml
2. Update [branch protection ruleset](https://github.com/python-rope/rope/settings/branch_protection_rules/26355996). All current CPython versions must be required to pass.
3. Update classifier in pyproject.toml
4. Update python-requires in pyproject.toml
5. Check [CPython release note](https://docs.python.org/3/whatsnew/index.html) for any new syntax. Either implement support for them or create tickets to implement their support.