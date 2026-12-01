# gql-api

**English** · [Türkçe](README.tr.md)

A GraphQL API on PostgreSQL (2020): Apollo Server, parameterised SQL, per-request DataLoaders and JWT authentication.

> **Status:** Archived. Experiment from 2020, kept for reference; no longer maintained.

I wrote this in March 2020, a few days after [graphql-dataloader](https://github.com/furkancelik/graphql-dataloader), to build the same users / posts API on PostgreSQL. It also introduced the layout I kept afterwards: one folder per type holding its schema, queries, mutations and field resolvers, all merged automatically at start-up. The first commit began from an in-memory books / authors sample; the second replaced it with users and posts.

## Features
- `register` and `login`: passwords are hashed inside PostgreSQL with `pgcrypto` (`crypt` + `gen_salt('bf')`); both return a JWT valid for 24 hours.
- The token is verified in the Apollo context; `updateProfile` and `createPost` require it.
- Queries `users`, `user(id)`, `posts`, `post(id)`.
- `User.posts` and `Post.user` are batched by DataLoaders created per request (`= ANY(...)` queries, results returned in key order).
- All SQL is built with `sql-template-strings`, so values are sent as query parameters.
- Apollo tracing is turned on.

## Tech stack
- Node.js (CommonJS), Express 4, apollo-server-express 2.11, graphql 14
- @graphql-toolkit/file-loading and schema-merging 0.9
- pg 7.18, sql-template-strings 2.2, dataloader 2.0, jsonwebtoken 8.5

## Project structure
```text
server.js       # Express + Apollo Server; loads every *.graphql and *.js under graphql/
lib/
  db.js         # PostgreSQL client
  Token.js      # JWT sign / verify
dataLoaders/    # per-request users and posts loaders
graphql/
  User/         # type.graphql, query.js, mutation.js, user.js (field resolvers)
  Post/         # type.graphql, query.js, mutation.js, post.js
```

## Running locally
The repository has no SQL schema. From the queries, the database needs the `pgcrypto` extension and two tables:
- `users`: `id`, `full_name`, `username`, `email`, `password`
- `posts`: `id`, `title`, `description`, `user` (the author's `users.id`)

Connection settings are in `lib/db.js`; `PORT` and `SECRET_KEY` (the JWT secret) come from `.env`.
```bash
yarn install
yarn dev   # nodemon server.js
```
GraphQL Playground: `http://localhost:4000/graphql`.

> Written for Apollo Server 2 and pg 7 in 2020; it will likely need updates to run on current versions. It was never hardened for production; for example, the JWT payload is the whole user row, password hash included.

## Architecture family

From 2018 to 2020 I built websites on a GraphQL API + React admin panel architecture and kept reworking it. These repositories are the versions that ended up on GitHub:

| Year | Repository | Role | Key technology |
| --- | --- | --- | --- |
| 2018 | [cms](https://github.com/furkancelik/cms) | Admin panel (CMS start) | React 16, MobX 4, AdminLTE 2 |
| 2019 | [graphql-boilerplate](https://github.com/furkancelik/graphql-boilerplate) | API boilerplate | Apollo Server (Express), Mongoose, bcrypt, JWT |
| 2019 | [react-admin-v0.1](https://github.com/furkancelik/react-admin-v0.1) | Admin panel | AdminLTE 3, Apollo Client hooks, JWT login |
| 2020 | [graphql-dataloader](https://github.com/furkancelik/graphql-dataloader) | Experiment | MongoDB driver, DataLoader, N+1 query logging |
| 2020 | [gql-api](https://github.com/furkancelik/gql-api) | API | PostgreSQL, DataLoader, JWT, schema merging |
| 2020 | [graphql-api-mongodb](https://github.com/furkancelik/graphql-api-mongodb) | API | Mongoose, DataLoader, JWT, file uploads |
| 2020 | [react-admin](https://github.com/furkancelik/react-admin) | Admin panel | Apollo Client, React Bootstrap, file manager |

`gql-api` is the PostgreSQL predecessor of `graphql-api-mongodb`: two weeks later I copied its server, folder layout and DataLoader setup and replaced `pg` with Mongoose. It is also the first API in the family where DataLoader is set up correctly.
