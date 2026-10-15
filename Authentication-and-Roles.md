# Authentication and Roles

## Authentication Providers

Two sign-in providers exist:

- Clerk: Clerk is a external sign in provider that is managed by Clerk, it supports username, password, and supports SSO applications.
- Built-in (Better Auth): Better Auth is self hosted on the server when used and simplifies your application stack. We do not recommend using this option as it adds more to the administration load. 

When setting up an instance, the setup wizard allows the user to select which provider they would like to use on their instance. 

## Identity and roles

- Roles are tracked in the instance's database. A role change applies on the next request.
- While most roles can have their permissions edited, the admin role will always have *all* permissions
- When a user signs up for the first time, an administrator must approve their account before they are allowed to use the service, any requests from unapproved users are rejected until their account is approved.

## Built-in sign-in details

- Email and password only (10 to 128 characters). Its own sign-up endpoint is off; accounts are made only through our `createAccount()`: open sign-up (if the admin chose it), one-time invite links, an administrator creating a login (such as the station computer's), or the wizard.
- Invite links store a SHA-256 hash, are single use and expiring, and are audited without the token. Administrator reset links are one-time and the administrator never sees the password.
- Email verification, self-service reset and two-factor (TOTP) exist only when mail settings are configured.

## Clerk details

The webhook mirrors profile, banned flag and deletion only. Banning goes to Clerk first (`onStatusChange`). The router integration (`routerPush`/`routerReplace`) and the non-constant-foldable key read in `web/src/lib/auth/clerk.tsx` are deliberate; they are explained in `docs/auth-touchpoints.md`.

## Tests

`server/auth-suite.test.ts` runs one suite against both providers (the Clerk harness mocks only `verifyToken`; the built-in provider is real). `better-auth.test.ts` has the built-in-only tests; `auth-provider.test.ts` drives the app with a made-up third provider, proving the boundary holds.