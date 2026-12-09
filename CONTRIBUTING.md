# Contributing to Terraform Controller

Thanks for your interest in Terraform Controller, part of the KubeVela project.
Contributions of every kind are welcome. This page covers what you need before
your first pull request, and links to the
[KubeVela contributor guide](https://kubevela.io/docs/contributor/overview)
for everything else.

## Code of Conduct

By participating, you agree to uphold the [Code of Conduct](./CODE_OF_CONDUCT.md).

## Finding something to work on

Pick up a [good first issue](https://github.com/kubevela/terraform-controller/labels/good%20first%20issue)
or a [help wanted](https://github.com/kubevela/terraform-controller/labels/help%20wanted) issue, or
[open a new issue](https://github.com/kubevela/terraform-controller/issues/new) if none exists.
A pull request needs an issue assigned to you first, or it may be closed.
Comment on the issue to ask for it before you start.
[Issues before pull requests](https://github.com/kubevela/community/blob/main/GOVERNANCE.md#issues-before-pull-requests)
lists the exemptions.

## Quick start

You need Go (the version in `go.mod`), `make` and, for end-to-end tests, Docker and kind.
The unit tests also need the Kubebuilder test binaries in `/usr/local/kubebuilder`; the
"Install Kubebuilder" step in [unit-test.yml](./.github/workflows/unit-test.yml) shows how CI gets them.

```bash
make test        # unit tests (CI runs this)
make lint        # golangci-lint (CI runs this)
make reviewable  # generate, format, vet, lint and tidy; commit what it changes (CI runs this)
```

To run the controller against a cluster and provision a real cloud resource, see the [development guide](./docs/development.md).

## Pull request titles and commit messages

Use `<Type>[optional scope]: <subject>`, with the type capitalized, for example
`Fix: handle an empty input` or `Docs(readme): fix the install example`. The
accepted types are listed in [Commit message format](https://kubevela.io/docs/contributor/code-contribute#commit-message-format).

## Sign your commits (DCO)

Every commit must carry a `Signed-off-by` line certifying that you wrote the
code and can contribute it under the project license. Add it with `-s`:

```bash
git commit -s -m "Fix: your change"
```

The DCO check blocks the pull request without it. See
[Sign Your Commits (DCO)](https://kubevela.io/docs/contributor/code-contribute#sign-your-commits-dco)
for how to fix commits you already pushed.

## More

- **Governance**: [GOVERNANCE.md](./GOVERNANCE.md)
- **Security**: do not open a public issue for a vulnerability. Follow [SECURITY.md](./SECURITY.md).
- **Community**: Slack, meetings and how to get involved are in [COMMUNITY.md](./COMMUNITY.md).
