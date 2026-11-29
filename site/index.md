# Pyroshape

Pyroshape is TuxWeb's MIT-licensed PHP backend for single-page applications. It can serve a compiled frontend and a JSON API from the same origin. Slim handles routing and PHP-DI wires services together using standard PHP interfaces. Core also provides logging, JSON error handling, and PDO access. Use it for customer portals, internal tools, or dashboards.

## Start a project

- In a PHP 8.5+ app, run `composer require tuxweb-it/pyroshape` to install the latest stable release compatible with your project. Extend the Core `App` class and register JSON endpoints in `setupAppRoutes()`. [Latest release and upgrade notes](https://github.com/TuxWeb/pyroshape/releases/latest)
- For a new app, follow the [starter guide](https://github.com/TuxWeb/pyroshape/tree/main/apps/skeleton). The starter includes SvelteKit, TypeScript, shadcn-svelte, and PostgreSQL setup. MariaDB is also supported. You can use a different frontend with the same API.
- Give your coding agent your app idea. Ask it to start from `apps/skeleton`, reuse the included sign-in, and get the first useful feature working locally. Follow the [Pyroshape app guide](https://github.com/TuxWeb/pyroshape/blob/main/skills/pyroshape-app/references/application.md#start-from-the-skeleton).

## Authentication and sessions

Core exposes JSON endpoints for registration, email verification, sign-in, session status, password changes, and logout. The encrypted session cookie holds a short-lived access JWT and a refresh JWT. Ordinary requests can validate the access token without a session database lookup. Renewal checks the server-side session and rotates the refresh token. Forced logout blocks renewal for the affected session. An already-issued access token can remain valid until it expires. For sensitive operations, check current session status, permissions, and ownership in the application. See the [Core session contract](https://github.com/TuxWeb/pyroshape/blob/main/skills/pyroshape-app/references/core-contracts.md#stateless-sessions-and-forced-logout).

## Project links

- [Bilingual showcase](https://pyroshape.tuxweb.it/)
- [Italian showcase](https://pyroshape.tuxweb.it/?lang=it)
- [Source, documentation, and issues](https://github.com/TuxWeb/pyroshape)
- [TuxWeb](https://www.tuxweb.it/)
