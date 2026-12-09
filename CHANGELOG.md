# Changelog

## 0.11.1

- Raised the OTPHP minimum to 11.5.2, which fixes [GHSA-69fx-fc4h-wm83](https://github.com/Spomky-Labs/otphp/security/advisories/GHSA-69fx-fc4h-wm83).
- Made stateless session validation the default. Apps can explicitly opt in to a live session check on every authenticated request.
- Defaulted new access tokens to five minutes and refresh tokens to 30 days. Activity in the last five days rotates the refresh token and starts a new lifetime.
- Added **Remember me** to the starter and demo sign-in forms. The choice carries through TOTP verification and session renewal.
- Changed the starter's authenticator enrollment and recovery screens to show the QR code without displaying the manual key.

[Compatibility and upgrade instructions](docs/releases/v0.11.1.md)

## 0.11.0

- Raised the Composer minimums for PHP-DI Slim Bridge, Slim PSR-7, Monolog, and Firebase PHP-JWT.
- Updated the bundled frontends to SvelteKit 3.4.1, Svelte 5.59.2, Vite 8.4.0, and Tailwind CSS 4.3.5. Migrated the demo to the Tailwind Vite plugin.
- Removed an OTPHP deprecation from the TOTP test fixture by providing a PSR clock.
- Added a copyable coding-agent prompt, documented how to render the TOTP QR in an existing SPA, and clarified the README warranty terms.

[Compatibility and upgrade instructions](docs/releases/v0.11.0.md)

## 0.10.0

- Added optional TOTP sign-in, authenticator setup and recovery, and coordinated refresh-session revocation. [Release notes and TOTP migration](docs/releases/v0.10.0.md)
