# Security policy

## Reporting a vulnerability

Please do not open a public issue for a security problem. Report it privately
through GitHub instead:

- [`gql-go/graphql`](https://github.com/gql-go/graphql/security/advisories/new)
- [`gql-go/handler`](https://github.com/gql-go/handler/security/advisories/new)
- [`gql-go/otelgql`](https://github.com/gql-go/otelgql/security/advisories/new)

Include the affected version, a description of the problem and, if possible, a
minimal reproduction. A maintainer will acknowledge the report within seven
days, agree on a fix and a disclosure date with you, and credit you in the
advisory unless you prefer otherwise.

## Supported versions

Security fixes are released for the latest minor version of each module.
Upgrading within `v0` is meant to be safe: the API only grows, changes to valid
behaviour are opt-in, and bug fixes that change behaviour are listed by release
in [Upgrading between releases](https://gql-go.github.io/graphql/docs/upgrading/).
A security fix that cannot be made safe as an option may change the default
behaviour, even in a patch release, and its advisory and release notes say what
changed and what to do.

The last lines that build with Go 1.21 also receive security fixes until Go 1.27
reaches end of support, expected in August 2027, for users who cannot upgrade Go
yet:

| Module | Line | Minimum Go | Security fixes until | Branch |
| --- | --- | --- | --- | --- |
| `github.com/gql-go/graphql` | `v0.9.x` | 1.21 | Go 1.27 end of support | `release-0.9` |
| `github.com/gql-go/handler` | `v0.3.x` | 1.21 | Go 1.27 end of support | `release-0.3` |
