# GitHub GraphQL examples

Run one query at a time with `github_graphql`, replacing the example IDs or repository and PR number. The CLI equivalent is `gh api graphql -f query='<query>'`. Read `rateLimit.cost` for the primary points charged. Request the fields and page sizes you need. Nested `first` values can multiply the cost and node count.

Check for GraphQL errors and inspect each `pageInfo` before treating a result as complete. Continue a truncated forward page on its own parent with `after: endCursor`. An outer cursor does not advance its children's pages.

## Batch reaction reads by node ID

Use GraphQL node IDs from a previous read or a webhook's `node_id`. Each `nodes` field takes at most 100 IDs. Aliases let one request read several batches, including Issue and PR bodies, regular comments, review bodies and inline review comments.

```graphql
query BatchReactions {
  firstBatch: nodes(ids: ["<node-id>"]) { ...ReactionPage }
  secondBatch: nodes(ids: ["<other-node-id>"]) { ...ReactionPage }
  rateLimit { cost }
}
fragment ReactionPage on Reactable {
  id
  reactions(first: 10, orderBy: { field: CREATED_AT, direction: DESC }) {
    nodes { id content createdAt user { login } }
    pageInfo { hasNextPage endCursor }
  }
}
```

Omit spare aliases. Set `content: ROCKET` on `reactions` to read one emoji. For counts alone, use `reactionGroups { content reactors { totalCount } }`. Use reaction IDs and users to identify new reactions since the last read. Net counts can hide a removed reaction and a new reaction from another user.

## Read PR review context together

Read the current head, CI rollup, discussion and thread state in one request. Use the thread node ID with the existing thread helpers.

```graphql
query PullRequestContext {
  repository(owner: "OWNER", name: "REPO") {
    pullRequest(number: 123) {
      id headRefOid state isDraft
      commits(last: 1) { nodes { commit { oid statusCheckRollup { state } } } }
      comments(first: 10) { nodes { id body author { login } } pageInfo { hasNextPage endCursor } }
      reviews(first: 20) { nodes { id state body author { login } } pageInfo { hasNextPage endCursor } }
      reviewThreads(first: 10) {
        nodes {
          id isResolved isOutdated path line
          comments(first: 10) { nodes { id body author { login } } pageInfo { hasNextPage endCursor } }
        }
        pageInfo { hasNextPage endCursor }
      }
    }
  }
  rateLimit { cost }
}
```

## Read reactions across one Issue or PR discussion

Pass the Issue or PR node ID. The selected pages include the description, regular comments and, for PRs, review bodies and inline comments. Returning a reaction ID and user in the same connection gives you enough to compare identities across reads.

```graphql
query DiscussionReactions {
  node(id: "<issue-or-pr-node-id>") {
    ...ReactionPage
    ... on Issue {
      comments(first: 10) { nodes { ...ReactionPage } pageInfo { hasNextPage endCursor } }
    }
    ... on PullRequest {
      comments(first: 10) { nodes { ...ReactionPage } pageInfo { hasNextPage endCursor } }
      reviews(first: 20) { nodes { ...ReactionPage } pageInfo { hasNextPage endCursor } }
      reviewThreads(first: 10) {
        nodes { id comments(first: 10) { nodes { ...ReactionPage } pageInfo { hasNextPage endCursor } } }
        pageInfo { hasNextPage endCursor }
      }
    }
  }
  rateLimit { cost }
}
fragment ReactionPage on Reactable {
  id
  reactions(first: 100) {
    nodes { id content createdAt user { login } }
    pageInfo { hasNextPage endCursor }
  }
}
```
