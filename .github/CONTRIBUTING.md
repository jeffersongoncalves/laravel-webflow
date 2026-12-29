# Contributing

Contributions are welcome and will be fully credited.

## Proposals and bug reports

Issues are disabled on this repository, so proposals and fixes go through pull requests.

For a change that touches the public API, the schema or default behaviour, open a **draft pull request** before writing the full implementation. Describe:

- The problem it solves.
- The proposed API, schema or default change.
- Any upgrade impact.

For a bug, open a pull request with a failing test that reproduces it, and the fix if you have one.

Never report a security vulnerability in a pull request. Follow the [security policy](SECURITY.md) instead.

## Pull Requests

- **Follow PSR-12** - The easiest way to apply the conventions is to run `composer format`.
- **Add tests** - Your patch won't be accepted if it doesn't have tests, run `composer test`.
- **Document changes** - Update the `README.md` and `CHANGELOG.md` if relevant.
- **Create feature branches** - Don't ask us to pull from your `main` branch.
- **One pull request per feature** - If you want to do more than one thing, send multiple pull requests.

## Running Tests

```bash
composer test
composer analyse
composer format
```
