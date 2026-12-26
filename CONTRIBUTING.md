# Contributing to TypeSafe Go

TypeSafe Go is Apache-2.0 licensed. Participation is governed by the [Code of Conduct](CODE_OF_CONDUCT.md); report conduct concerns to [code-of-conduct@stacklok.com](mailto:code-of-conduct@stacklok.com). Report vulnerabilities through the private process in [SECURITY.md](SECURITY.md), never a public issue.

## Issues and development

Use [GitHub Issues](https://github.com/stacklok/typesafe-go/issues) for reproducible bugs and discussed enhancements. Issues labeled `good first issue` are intended as self-contained introductions. Comment before claiming existing work so contributors can coordinate.

Use Go 1.26 or later:

```sh
go test ./...
go test -race ./...
go vet ./...
```

Add focused tests with changes. Keep the SDK's runtime dependency-free and do not make live or paid API calls in ordinary tests.

## Pull requests

1. Discuss substantial changes in an issue.
2. Keep changes focused and update tests and documentation.
3. Format with `gofmt` and run the development checks.
4. Use a clear title and explain what and why.
5. Ensure CI passes and address review.

Every commit must certify the [Developer Certificate of Origin (DCO)](#developer-certificate-of-origin-dco) with a `Signed-off-by:` trailer; `git commit -s` adds it.

## Commit messages

Follow [Chris Beams' guidance](https://chris.beams.io/posts/git-commit/):

1. Separate subject from body with a blank line.
2. Limit the subject line to 50 characters.
3. Capitalize the subject line.
4. Do not end the subject with a period.
5. Use imperative mood in the subject.
6. Explain what and why, rather than how, in the body.

## Developer Certificate of Origin (DCO)

All commits must include a `Signed-off-by` trailer certifying that you agree to
the [Developer Certificate of Origin (DCO) 1.1](https://developercertificate.org/)
and have the right to submit the code under this project's open source license.

### Signing off commits

Add the `-s` (or `--signoff`) flag when committing:

```sh
git commit -s -m "feat: add example"
```

Git appends a trailer using your configured `user.name` and `user.email`:

```text
Signed-off-by: Jane Doe <jane@example.org>
```

GitHub private `users.noreply.github.com` addresses are accepted as long as the
name and email in `Signed-off-by` match the commit author or committer. Commits
made through the GitHub web UI are signed off automatically.

### Fixing commits that failed the DCO check

If you forgot `-s` on your most recent commit:

```sh
git commit --amend --no-edit --signoff
git push --force-with-lease
```

If multiple commits on your branch are missing a sign-off (replace `N` with the
number of commits on your branch):

```sh
git rebase --signoff HEAD~N
git push --force-with-lease
```
