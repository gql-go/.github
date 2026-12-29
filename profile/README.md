# gql-go

Community-maintained GraphQL for Go, continuing
[`graphql-go/graphql`](https://github.com/graphql-go/graphql) and
[`graphql-go/handler`](https://github.com/graphql-go/handler).

- [`graphql`](https://github.com/gql-go/graphql): the GraphQL implementation.
- [`handler`](https://github.com/gql-go/handler): an `http.Handler` for it.
- [`otelgql`](https://github.com/gql-go/otelgql): OpenTelemetry traces and metrics
  for it. Not released yet.

Code written for `graphql-go/graphql` `v0.8.1` keeps compiling: the API only
grows. Inherited bugs are fixed in the default behaviour, changes to valid
behaviour are opt-in, and every behaviour change is listed by release, with how
to adjust, in
[Upgrading between releases](https://gql-go.github.io/graphql/docs/upgrading/). The
[roadmap](https://github.com/gql-go/graphql#roadmap) is open for discussion,
and every kind of help is welcome; see
[how decisions are made](https://github.com/gql-go/.github/blob/master/GOVERNANCE.md).
