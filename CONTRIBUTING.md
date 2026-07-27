# Contributing

Thanks for your interest in contributing to the GitHub Actions Runner! This document explains the minimal workflow we expect from contributors and how to run the test and formatting tools used by this repository.

Where to start
- Read the code in `src/` and the developer guidance in `.github/copilot-instructions.md`.
- Run the unit tests locally and add tests for any functional changes.

Running tests and formatting
```bash
cd src
# run all tests
./dev.sh test

# run formatting
./dev.sh format
```

Branching and PRs
- Create a feature branch from the repository default branch: `git checkout -b myfeature`.
- Keep commits focused and well-described.
- Open a Pull Request targeting the repository's default branch. Describe the problem, the change, and any testing you performed.

Code style
- This is a C#/.NET project. Follow the existing style and use the formatting script above before opening a PR.

Feature flags
- Where applicable, wrap changes behind a feature flag. Available feature flags live in `src/Runner.Common/Constants.cs`.

Security
- Do not commit secrets (tokens, passwords) or private keys. Use `.env` files locally and add them to your `.gitignore`.

Contact
- For general questions or support, see the repository's Discussions or Issues if enabled. If you cannot create an issue in this repository, follow the support links in the main README.
