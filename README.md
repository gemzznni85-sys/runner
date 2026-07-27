<p align="center">
  <!-- Large repository graph image archived: see docs/archive/ARCHIVE.md for details -->
  <strong>Repository visuals archived</strong> — see <a href="docs/archive/ARCHIVE.md">docs/archive/ARCHIVE.md</a> for archived assets.
</p>

# GitHub Actions Runner

[![Actions Status](https://github.com/actions/runner/workflows/Runner%20CI/badge.svg)](https://github.com/actions/runner/actions)

The runner is the application that runs a job from a GitHub Actions workflow. It is used by GitHub Actions in the [hosted virtual environments](https://github.com/actions/virtual-environments), or self-hosted by users who want to run jobs on their own machines.

## Quickstart

This quickstart shows the minimal steps to build and run parts of the runner locally.

Requirements
- .NET SDK (match the version used by the solution in `src/` — e.g. .NET 6/7). Check the solution/projects for exact TargetFramework.

Commands

```bash
# build
cd src
dotnet build ActionsRunner.sln

# run tests
./dev.sh test

# format files
./dev.sh format
```

### Notes
- The runner reads an optional `.env` file at the repository root when launched (see Program.cs). Do NOT commit secrets into the repo. Use `.env.example` as a template.

## Contributing

We welcome community contributions. See `CONTRIBUTING.md` for how to run the test suite, format code, and open a pull request.

---

Runner releases:

![win](docs/res/win_sm.png) [Pre-reqs](docs/start/envwin.md) | [Download](https://github.com/actions/runner/releases)  

![macOS](docs/res/apple_sm.png)  [Pre-reqs](docs/start/envosx.md) | [Download](https://github.com/actions/runner/releases)  

![linux](docs/res/linux_sm.png)  [Pre-reqs](docs/start/envlinux.md) | [Download](https://github.com/actions/runner/releases)
