# Ciranda AGPL standard

One standard for every Ciranda repository under the AGPL-3.0-only. This repository holds the source of each shared file. A product repository gets a copy, so GitHub shows it in the repository itself.

Not covered: repositories under another license (Apache-2.0, MIT, ISC). They keep their own.

## The set

| File | In a product repository | Source |
| --- | --- | --- |
| `LICENSE` | The full AGPL-3.0 text, byte-identical everywhere (`cmp` against the one in capy-watch). | capy-watch `LICENSE` |
| `README.md`, section `## License` | The wording below. | this file |
| `CLA.md` | Byte-identical to the one here. | `CLA.md` |
| `CONTRIBUTING.md` | The default here. A repository that has a development guide keeps it as a "Development" section. | `CONTRIBUTING.md` |
| `SECURITY.md` | The default here, unless the repository has a more specific one: then it keeps its own and starts it with the same "Reporting a vulnerability" section. | `SECURITY.md` |
| `TRADEMARKS.md` | Byte-identical to the one here. | `TRADEMARKS.md` |
| `.github/workflows/cla.yml` | Calls the reusable workflow here. | `.github/workflows/cla.yml` |
| `package.json` | `"license": "AGPL-3.0-only"` where the file exists (also in `package.json` of sub-packages the repository publishes or ships). `go.mod` has no license field. | none |
| SPDX lines | Only in a repository that already uses them: every source file carries `SPDX-License-Identifier: AGPL-3.0-only` in the way the repository does it. Do not add SPDX lines to a repository that does not use them. | none |

`CODE_OF_CONDUCT.md` (Contributor Covenant 2.1, reports to hello@ciranda.dev) lives only here: GitHub applies it to every repository of the organization that has none. A repository may keep its own copy.

## README "## License" wording

The same in every repository. Only the third-party sentence changes, and it stays as the repository already has it.

```markdown
## License

[AGPL-3.0-only](LICENSE). <third-party sentence of the repository>. The Capy and Myna names and logos are Ciranda's ([TRADEMARKS.md](TRADEMARKS.md)): a fork must use its own. Contributions are accepted under the [CLA](CLA.md).
```

The Capy repositories (capy, capy-worker, capy-mobile, capy-watch) add one more line:

```markdown
Capy Enterprise is available under a commercial license from Ciranda: https://capy.ciranda.dev/enterprise
```

## How the CLA check works

1. `.github/workflows/cla.yml` here is a reusable workflow (`on: workflow_call`). It runs `contributor-assistant/github-action`, pinned by commit (v2.6.1), with the document at `CLA.md` in this repository.
2. A product repository has a small `.github/workflows/cla.yml` that runs on `pull_request_target` and `issue_comment` and calls `ciranda-dev/.github/.github/workflows/cla.yml@main`. It gives the permissions `actions: write`, `contents: write`, `pull-requests: write` and `statuses: write`. No secret is passed: the workflow uses the repository's own `GITHUB_TOKEN`.
3. The contributor signs with the comment `I have read the CLA Document and I hereby sign the CLA`. The signature is stored in the product repository, on the orphan branch `cla-signatures`, in `signatures/cla.json`.
4. Allowlisted: `DanielNeris`, `dependabot[bot]`, `github-actions[bot]`.

One-time setup for each product repository, done by the owner (not part of the files):

- Create the orphan branch with an empty `signatures/cla.json` (`{"signedContributors": []}`) and push it as `cla-signatures`. The action needs the branch to exist.
- If `main` is protected, keep `cla-signatures` unprotected, so the action can write to it.
- In Settings, Actions, General, allow the repository to use workflows of `ciranda-dev/.github` (the organization's default is enough when all are in the same organization), and let the workflow token have write permissions.
- Add the `CLA` check to the required checks of `main` once it has run once.

## Notes

- Report channel: GitHub private security advisories (Security tab, "Report a vulnerability"), or hello@ciranda.dev.
- `CLA.md` is final. Ciranda is defined once, so the company's full legal name in that definition is the one edit once it exists.
