# poc-graphql

Index of a family of small proofs of concept around **GraphQL**: the same simple blog API (posts, comments, users) written
for three server stacks, and two browser clients that talk to it. This repository holds no code; it only explains how the
other repositories fit together.

The slides that introduced the PoCs: [Intro presentation about GraphQL](https://docs.google.com/presentation/d/1QXcc3abxuM65rvecSF2tpDcXDdsYByacg1U6vqJxduY/edit?usp=sharing).

## The family

| Repo | Role | Stack | Default port |
| ---- | ---- | ----- | ------------ |
| [poc-graphql-simple-blog](https://github.com/pcmnac/poc-graphql-simple-blog) | Server | Node.js, Express, DataLoader | 8080 |
| [poc-graphql-simple-blog-java-undertow](https://github.com/pcmnac/poc-graphql-simple-blog-java-undertow) | Server | Java, graphql-java, Undertow, DataLoader | 8080 |
| [poc-graphql-simple-blog-java-springboot](https://github.com/pcmnac/poc-graphql-simple-blog-java-springboot) | Server | Java, Spring Boot, Spring for GraphQL | 9001 |
| [poc-graphql-simple-blog-client-react-apollo](https://github.com/pcmnac/poc-graphql-simple-blog-client-react-apollo) | Client | React, Apollo Client | 3000 |
| [poc-graphql-simple-blog-client-angular-apollo](https://github.com/pcmnac/poc-graphql-simple-blog-client-angular-apollo) | Client | Angular, Apollo Angular | 4200 |

## How they fit

- The three servers expose the same schema (`hello`, `posts`, `post(id)`, `users`, with `Post.author`, `Post.comments`,
  `Comment.post` and `User.posts` as nested fields) at `POST /graphql`, and read the same fake REST data store,
  [JSONPlaceholder](https://jsonplaceholder.typicode.com). The point of the family is to compare how each stack writes
  resolvers and batches the nested lookups.
- The clients call `http://localhost:8080/graphql`, so the Node and Undertow servers work with them as they are. The Spring Boot
  server listens on 9001; point a client at it, or start it with `PORT=8080`.
- A server answers browser requests only from the origins in its `CORS_ORIGINS` setting, which defaults to the two client dev
  ports (3000 and 4200).
- Run one server at a time (the Node and Undertow servers share port 8080), then a client. Each repository's own README has the exact commands.

Note: the READMEs above describe the modernized versions of the repositories (current toolchains, hardening, tests). Some of that
work may still be in an open pull request on a branch named `chore/reference-standard`, not yet on the default branch.

## License

[MIT](LICENSE). See also [SECURITY.md](SECURITY.md).
