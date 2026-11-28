# Contributing

Thank you for adding a template. Please follow our [Code of Conduct](CODE_OF_CONDUCT.md).

## What belongs here

1. The project is open source, with a license file, and had a commit in the last 12 months.
2. It builds to a folder of static files (with `index.html` at its root) or to a single function.
3. An AI assistant can build and deploy it in one request, without a server that runs all the time.

Templates that need a long-running server (a database inside the app, websockets) go in a later "Servers" section once AI assistants can deploy them in one request on common hosts.

## How to add an entry

- One line per entry, in this format:

  ```markdown
  - [Name](https://github.com/owner/repo) - Short description. Build with `command`, deploy `folder` (License).
  ```

- The description starts with a capital letter and ends with a period.
- Keep entries in alphabetical order inside their section.
- Link to the repository itself. No referral links, no tracking parameters.
- One entry per pull request. The list follows [awesome-lint](https://github.com/sindresorhus/awesome-lint): run `npx awesome-lint` before you open the pull request.

By contributing, you agree to dedicate your contribution to the public domain under [CC0 1.0](LICENSE).
