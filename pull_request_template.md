## Summary

<!-- What does this change and why? Link the issue it closes: "Closes #123". -->

## Compatibility

<!-- Code written for graphql-go v0.8.1 (handler v0.2.4) must keep compiling.
Describe any change in behaviour: a fix of a bug changes the default; a change
to valid behaviour is opt-in, through the option you name here. See rule 1 of
the repository's AGENTS.md. -->

## Behaviour change

<!-- If working code can observe this change, a fix included, link the entry
you added to the Upgrading guide in gql-go/graphql: the "Next release" page
(docs/content/docs/upgrading/next.md) for graphql, or "Next release" in the
handler page (docs/content/docs/upgrading/handler.md). It says who is
affected, what changed and how to adjust the code. Otherwise write "None". -->

## Checklist

- [ ] The title follows Conventional Commits (`feat:`, `fix:`, `docs:`, ...); it becomes the commit message.
- [ ] New or changed behaviour has tests; existing cases and assertions in inherited tests are unchanged.
- [ ] `go vet ./...` and `go test ./...` pass locally.
- [ ] A fix changes the default only for a bug; a change to valid behaviour is opt-in.
- [ ] Every behaviour change that working code can observe has an entry in the Upgrading guide.
- [ ] An AI tool wrote a substantial part of this change, and I have reviewed and tested all of it.
