# Zeta Language Action

A GitHub Action that detects and sets up [Zeta language](https://github.com/zeta-lang) files in your repository. Automatically configures `.gitattributes` for language detection and provides optional syntax validation and compilation.

## Features

- ✨ **Automatic `.gitattributes` setup** — Mark `.z` and `.zeta` files as Zeta language in GitHub's Linguist
- 📁 **File discovery** — Lists all Zeta files found in your repository
- 🔧 **Syntax validation** *(coming soon)* — Validate Zeta source files
- 🚀 **Compilation support** *(coming soon)* — Compile Zeta with the `zeta` compiler

## Usage

Add this to your workflow:

```yaml
name: Zeta Language Setup
on: [push, pull_request]
jobs:
  zetafy:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: murphsicles/zeta-action@v1
        with:
          setup-gitattributes: 'true'
```

### With syntax validation

```yaml
- uses: murphsicles/zeta-action@v1
  with:
    setup-gitattributes: 'true'
    check-syntax: 'true'
```

## Inputs

| Input               | Description                                     | Required | Default  |
|---------------------|-------------------------------------------------|----------|----------|
| `setup-gitattributes` | Add/replace `.gitattributes` for Zeta language | No       | `true`   |
| `check-syntax`       | Run basic syntax validation on Zeta files       | No       | `false`  |
| `zeta-version`       | Version of Zeta compiler to use                 | No       | `latest` |

## Outputs

*(none currently — file listing is logged)*

## Badge

Add this badge to your README to show your repo uses Zeta:

```markdown
[![Zeta Powered](https://img.shields.io/badge/Zeta-Powered-%23FFD700)](https://github.com/murphsicles/zeta-action)
```

Or use the SVG directly:

```markdown
![Zeta Powered](badges/zeta-powered.svg)
```

## License

MIT — see [LICENSE](LICENSE).
