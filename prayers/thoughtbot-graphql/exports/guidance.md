## thoughtbot graphql

- These thoughtbot guidelines apply when the project follows thoughtbot style;
- Do not rewrite existing code only to match this guide;
- Do not violate a guideline without a reason a teammate can accept;
- Official GraphQL Learning Site;
- How To GraphQL Online tutorial for both server and client GraphQL in multiple programming languages;
- Learning GraphQL A clear introduction to GraphQL technology and a walk through of building a GraphQL server;
- GraphQL: A Query Language for your API Presentation introducing GraphQL to thoughtbot;
- GitHub GraphQL API Explorer;
- Star Wars GraphQL;
- GraphiQL. An Electron-based "web IDE" for interacting with GraphQL APIs. GraphiQL can also be served as a page in an application;
- GraphQL Playground An Electron-based "web IDE" for interacting with GraphQL APIs. Intends to expand upon GraphiQL;
- Insomnia An HTTP client with solid GraphQL support;
- Apollo Client Dev Tools Chrome Extension offering developer tools for Apollo projects;
- Follow the latest version of the GraphQL specification;
- When serving over HTTP, respond with a 200 OK status code to all GraphQL queries;
- If a client or server error occurs, use the `errors` key in the GraphQL response;
- If a user-facing error occurs (such as invalid user input), use the `data` key in the GraphQL response;
- If a mutation can fail because of a user error, use a union type to describe the possible outcomes;
- If there is an authenticated user, provide the user in the context for the resolver;
- Provide the updated object as a field in mutations;
- Provide the ID of the deleted object as a field in mutations that delete objects;
- Use JSON as a default transport format;
- Avoid returning null from operations;

Related: procedures, examples, and source rationale live in the `thoughtbot-graphql` skill.
