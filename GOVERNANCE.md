# Governance

The gql-go repositories are maintained by volunteers. This document describes
the roles, how decisions are made and how people join or step back.

## Roles

**Contributors** open issues, review pull requests, answer questions and send
changes. Everyone is welcome to contribute; see the `CONTRIBUTING.md` of each
repository.

**Maintainers** review and merge pull requests, triage issues and cut releases.
They are members of the
[`@gql-go/maintainers`](https://github.com/orgs/gql-go/teams/maintainers) team.

**The lead maintainer** is a maintainer who makes the final call when
maintainers cannot agree, and who administers the organization.

## Current maintainers

| Maintainer | Role |
| --- | --- |
| [@seriallink](https://github.com/seriallink) | Lead maintainer |
| [@jabesr](https://github.com/jabesr) | Maintainer |

## Decisions

- Everyday changes are decided in pull request review. A pull request is merged
  with green CI and the approval of a maintainer other than its author.
- Larger changes (new public API, new dependencies, changes to the commitments
  in the `graphql` README) are discussed in an issue first, labelled
  `needs-design`, so that every maintainer can weigh in.
- When maintainers disagree, the discussion continues in the issue until there
  is agreement. If there is none, the lead maintainer decides and records the
  reasoning in the issue.
- The compatibility and specification commitments in the `graphql` README and
  `AGENTS.md` bind every decision, including the lead maintainer's.

## Announcements

Maintainers post in
[Announcements](https://github.com/orgs/gql-go/discussions/categories/announcements)
for every minor release, for decisions that affect users (such as raising the
minimum Go version) and for new maintainers. The maintainer who cuts a minor
release posts its announcement, starting from the prefilled link in the
`Release` workflow summary. Patch releases need no announcement.

## Becoming a maintainer

A contributor with a sustained record of useful pull requests and reviews can
be nominated by any maintainer in a private message to the other maintainers.
The nomination is accepted if no maintainer objects within seven days. The new
maintainer is added to the team and to the table above in a pull request.

## Stepping back

Maintainers can step back at any time. A maintainer with no activity (reviews,
merges, issue triage) for twelve months is moved to emeritus status: access is
removed and the name moves to the list below, with thanks. Returning is a
nomination like any other.

The lead maintainer can hand the role to another maintainer at any time. If the
lead maintainer is inactive for six months, the maintainers choose a new lead
by simple majority.

## Emergency changes

Repository administrators can bypass branch protection only to restore a
broken `master` or to ship a security fix that cannot wait for review. Every
bypass is explained in the related pull request or issue and reviewed
afterwards.

## Emeritus maintainers

None yet.
