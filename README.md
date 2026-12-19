# Docs Lint Lite

A GitHub Action that checks the Markdown files in a repository with two tools:

- **markdownlint-cli2 0.24.2** (markdownlint 0.42.2) reports Markdown problems such as
  skipped heading levels, code blocks without a language and invalid `#fragment` links
  within a page.
- **lychee 0.24.2**, in offline mode, checks links from your Markdown files to other
  files in the repository and to the `#anchors` they point at, on the same page or
  another one.

Both tools run from Docker images pinned by digest, with networking switched off and the
repository mounted read-only. The action needs no token and no write permission, and it
does not change any file.

## Usage

Add a workflow such as `.github/workflows/docs.yml`:

```yaml
name: Docs checks

on:
  pull_request:
  push:
    branches: [main]

permissions:
  contents: read

jobs:
  docs:
    runs-on: ubuntu-24.04
    timeout-minutes: 10
    steps:
      - uses: actions/checkout@3d3c42e5aac5ba805825da76410c181273ba90b1 # v7.0.1
        with:
          persist-credentials: false

      - uses: zuhairhalawa/docs-lint-lite@eedf8e0785bdc37c0b75e5d3fd9757512ae25ce7 # v1.0.0
        with:
          globs: "**/*.md"
```

**The example is pinned to the full commit SHA of v1.0.0**, so you can copy it as it is.
To check that SHA, or to find the SHA of a later release, look on the release page or
print it with the GitHub CLI:

```text
gh api repos/zuhairhalawa/docs-lint-lite/commits/v1.0.0 --jq .sha
```

A tag such as `v1.0.0` or `v1` can be moved to a different commit later; a commit SHA
cannot. Keep the `# v1.0.0` comment after the SHA so you can see which release it is.
The action itself uses no other actions, and its two images are pinned by digest.

## Inputs

| Input | Default | Description |
| --- | --- | --- |
| `globs` | `**/*.md` | Files to check, one glob per line, relative to the repository root. A line that starts with `#` or `!` excludes files, for Markdown lint only (see below). |
| `markdownlint` | `true` | Run markdownlint-cli2. `true` or `false`. |
| `check-links` | `true` | Check links between local files and their `#anchors` with lychee, offline. `true` or `false`. |
| `config` | empty | Path to a markdownlint configuration file, relative to the repository root. |

Several globs, with one folder excluded from Markdown lint:

```yaml
        with:
          globs: |
            docs/**/*.md
            README.md
            #docs/generated/**
```

The job fails when either check finds a problem. Each check prints its findings in the
job log, followed by one `::error` line that says which check failed. If both
`markdownlint` and `check-links` are `false`, the action prints a warning and passes.

## Which markdownlint configuration is used

1. The file named in the `config` input, if you set one.
2. Otherwise a markdownlint configuration file in the repository root, if there is one:
   `.markdownlint-cli2.jsonc`, `.markdownlint-cli2.yaml`, `.markdownlint-cli2.cjs`,
   `.markdownlint-cli2.mjs`, `.markdownlint.jsonc`, `.markdownlint.json`,
   `.markdownlint.yaml`, `.markdownlint.yml`, `.markdownlint.cjs` or `.markdownlint.mjs`.
3. Otherwise the bundled default,
   [`default-config/.markdownlint-cli2.jsonc`](default-config/.markdownlint-cli2.jsonc).
   It turns on every rule except line length (MD013), allows the same heading text under
   different parent headings, allows the HTML elements `br`, `details`, `summary`, `kbd`,
   `sub` and `sup`, and skips `node_modules` and `vendor` folders and files listed in
   `.gitignore`.

The log names the configuration in use, for example
`== Markdown lint: markdownlint-cli2, configuration: bundled default`.

markdownlint-cli2 also reads configuration files in the folders it lints, and such a
file can change or replace the settings above for the files in its folder. A
`.markdownlint.jsonc` file in `docs/`, for example, applies to the files in `docs/`. If
you set `config` and the repository root also has a configuration file,
markdownlint-cli2 applies the root file as well, and the action prints a warning.

## What the link check covers

- Links from the matched files to other files in the repository (`guide.md`,
  `../README.md`) and to `#anchors` in them (`guide.md#install`, `#notes`).
- External URLs are not requested. lychee counts them as excluded.
- `node_modules` and `vendor` folders, and hidden folders such as `.github`, are skipped.
- Exclusion lines in `globs` (`#...` or `!...`) apply to Markdown lint only, and
  `.gitignore` is not applied to the link check. To skip files there, list folders in
  `exclude_path` in a `lychee.toml` file in the repository root, which lychee reads:

  ```toml
  exclude_path = ['(^|/)build/']
  ```

## Requirements

- A Linux runner with Docker. GitHub's runner image documentation (read on 2026-12-17)
  lists Docker on the `ubuntu-24.04` and `ubuntu-26.04` images, x64 and arm64. The
  action stops with an error on a runner without Docker.
- Docker pulls the two images from Docker Hub when the runner does not have them yet.
- Jobs that run inside a container (`container:`) have not been tested.

## What it does not do

- It does not request external URLs, so a link to a page that has moved or gone away
  elsewhere on the web is not reported.
- It does not fix files.
- It does not add annotations to individual lines of a pull request; the findings are in
  the job log.
- It does not lint OpenAPI descriptions or workflow files, and it has no GitLab CI
  version.

## Run it locally

Install Docker and run these commands from the root of your repository. If your
repository has no markdownlint configuration file, first copy
[`default-config/.markdownlint-cli2.jsonc`](default-config/.markdownlint-cli2.jsonc)
from this repository into its root. Without one, markdownlint uses its own defaults,
which include an 80-character line limit, so it reports more than the action does.

Markdown lint (exit code 1 means it found problems):

```bash
docker run --rm --network none -v "$PWD":/workdir:ro -w /workdir \
  davidanson/markdownlint-cli2:v0.24.2@sha256:c768e94d8bb161c449bde28f60656929ca1f02c3010a405f65c9cac71563a889 \
  "**/*.md"
```

Link check (exit code 2 means it found broken links):

```bash
docker run --rm --network none -v "$PWD":/input:ro -w /input \
  lycheeverse/lychee:0.24.2@sha256:e2d19e57cf6ab037026f20b8e449a1f30d9d7f81eef4194763aab2eab20bd28d \
  --offline --include-fragments=anchor-only --no-progress \
  --exclude-path '(^|/)node_modules/' --exclude-path '(^|/)vendor/' \
  "**/*.md"
```

## Troubleshooting

**`Docker was not found on this runner`.** The job runs on a runner without Docker. Use
`runs-on: ubuntu-24.04`.

**Markdown lint reports rules you did not expect.** Check which configuration the log
names. A configuration file in the repository root replaces the bundled default
completely. To start from the default, copy it into the root and edit it there.

**`File not found`.** A relative link is resolved from the folder of the file that
contains it. `[Guide](guide.md)` in `docs/index.md` points at `docs/guide.md`.

**`Cannot find fragment`.** The `#anchor` does not match a heading in the target page.
Anchors are the heading text in lower case, with spaces turned into hyphens and
punctuation such as commas removed: `## Install the CLI, step by step` becomes
`#install-the-cli-step-by-step`. A second heading with the same text gets `-1` at the
end (`#usage-1`).

**`Cannot resolve root-relative link`.** A link that starts with `/`, such as
`/docs/setup.md`, needs a root folder. Add this line to a `lychee.toml` file in the
repository root (the action mounts the repository at `/input`):

```toml
root_dir = "/input"
```

**`Linting: 0 files` or `No files found for this input source`.** The globs matched no
files, and the action passed without checking anything. Check the paths in `globs`;
they are relative to the repository root.

**The link check reports files in a build output folder.** Add the folder to
`exclude_path` in `lychee.toml`, as shown above, or narrow `globs`.

**`429 Too Many Requests` while pulling an image.** Docker Hub limited the number of
image pulls. Re-run the job later, or sign in to Docker Hub with `docker login` in an
earlier step so that pulls count against your account.

## How it was tested

Version 1.0.0 was tested on 2026-12-17 by running the action's step with bash in clean
containers (Ubuntu 24.04 with the Docker CLI, on linux/arm64 and linux/amd64), against
the fixtures in [`test/fixtures/good`](test/fixtures/good/README.md) and
[`test/fixtures/bad`](test/fixtures/bad/README.md): every input, both
checks on and off, a repository configuration file, a `lychee.toml`, and a runner
without Docker. The self-test workflow and the usage example above were checked with
actionlint 1.7.12, and the step's script with ShellCheck 0.11.0. It had not been run on
GitHub-hosted runners at release;
[`.github/workflows/self-test.yml`](.github/workflows/self-test.yml) runs the action on
the fixtures there on pull requests and on pushes to `main`.

## Third-party tools

The action references these tools; it does not include their code.

| Tool | Version | Licence | Used as |
| --- | --- | --- | --- |
| [markdownlint-cli2](https://github.com/DavidAnson/markdownlint-cli2) | 0.24.2 | MIT | Docker image `davidanson/markdownlint-cli2` |
| [lychee](https://github.com/lycheeverse/lychee) | 0.24.2 | Apache-2.0 or MIT | Docker image `lycheeverse/lychee` |
| [actions/checkout](https://github.com/actions/checkout) | v7.0.1 | MIT | In the example and self-test workflows |

## Licence

MIT. Copyright 2026 Zuhair Halawa. See [LICENSE](LICENSE). Changes are listed in
[CHANGELOG.md](CHANGELOG.md).

## Want more?

The paid [Docs CI Kit](https://ko-fi.com/s/7df0997877?utm_source=free-action&utm_medium=github&utm_campaign=kits-launch)
is a set of copy-in workflows built on the same pinned versions of markdownlint-cli2 and
lychee. Compared with this action, it adds:

- Markdown lint through markdownlint-cli2-action v25.1.0, which reports each problem
  as an `::error` annotation.
- OpenAPI lint with Redocly CLI 2.95.1, with a configuration that turns 10 rules that
  Redocly's "recommended" set only warns about into errors.
- Workflow lint with actionlint 1.7.12 and ShellCheck.
- A weekly check of external links, next to the offline check on pull requests.
- GitLab CI versions of the jobs, with the same images and digests.
- A Dependabot configuration for the pinned actions.
- Commented starter configurations for markdownlint-cli2, lychee and Redocly CLI.
- Guides for each job, for adopting the checks on a repository with many existing
  problems, for keeping pins up to date and for troubleshooting, plus an example
  repository with deliberate defects and a patch that fixes them.
