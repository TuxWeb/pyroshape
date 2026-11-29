# Changelog

## 0.11.0

- Raised the Composer minimums for PHP-DI Slim Bridge, Slim PSR-7, Monolog, and Firebase PHP-JWT.
- Updated the bundled frontends to SvelteKit 3.4.1, Svelte 5.59.2, Vite 8.4.0, and Tailwind CSS 4.3.5. Migrated the demo to the Tailwind Vite plugin.
- Removed an OTPHP deprecation from the TOTP test fixture by providing a PSR clock.
- Added a copyable coding-agent prompt, documented how to render the TOTP QR in an existing SPA, and clarified the README warranty terms.

[Compatibility and upgrade instructions](docs/releases/v0.11.0.md)

## 0.10.0

- Added optional TOTP sign-in, authenticator setup and recovery, and coordinated refresh-session revocation. [Release notes and TOTP migration](docs/releases/v0.10.0.md)
