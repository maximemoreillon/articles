---
date: '2026-11-05T23:42:08+09:00'
draft: true
title: 'Keycloak two-factor authentication with Bitwarden passkeys'
tags: ["Keycloak", "Vaultwarden", "Bitwarden", "Homelab"]
---

[Keycloak](https://www.keycloak.org/) supports WebAuthn, so passkeys can be used as a second factor on top of the password. A hardware key such as a YubiKey is the obvious choice for this, but a password manager works too: the [Bitwarden](https://bitwarden.com/) browser extension can create and store passkeys, including against a self-hosted [Vaultwarden](https://github.com/dani-garcia/vaultwarden) server. No new hardware is needed, the passkey is synced to every device, and like any passkey it is bound to its domain, so a fake login page cannot relay it the way it could an OTP code.

The same passkey mechanism can also replace the password altogether, which makes logging in a single step.

Keycloak and Vaultwarden never talk to each other here: Keycloak asks the browser for a passkey, and the Bitwarden extension answers instead of the browser.

The steps below were done on Keycloak 26.7 with the default `browser` flow of the `master` realm.

## The 2FA step is already there

The default `browser` flow already contains a _Browser - Conditional 2FA_ sub-flow, placed after the username and password form. It only runs for users who have configured a second factor, so for a user with nothing but a password it is skipped silently.

Each step of a flow has a requirement: `Required` steps must succeed, one `Alternative` step at the same level is enough, `Conditional` sub-flows run only when their condition holds, and `Disabled` steps are skipped.

Setting up an authenticator app is therefore enough to turn 2FA on. In the account console (`/realms/<realm>/account`), go to _Account security_ > _Signing in_ > _Two-factor authentication_ and set up an authenticator application. From the next login on, Keycloak asks for a code after the password.

## Recovery codes first

Before relying on a second factor, set up a way back in. Keycloak can issue single-use recovery codes, but two things need enabling in the admin console:

- _Authentication_ > _Required actions_: enable _Recovery Authentication Codes_
- _Authentication_ > _Flows_ > `browser` > _Browser - Conditional 2FA_: set _Recovery Authentication Code Form_ to `Alternative`

The second one is easy to miss. Without it, the account console lets you generate codes, but the login page never accepts them. Once both are set, the codes can be generated under _Account security_ > _Signing in_ in the account console.

## Enabling WebAuthn

In the same _Browser - Conditional 2FA_ sub-flow, set _WebAuthn Authenticator_ to `Alternative`. The OTP form, WebAuthn and recovery codes are then all alternatives, and the login page offers them under _Try another way_.

The passkey is registered from the account console, under _Security key_. With the Bitwarden extension installed and unlocked, Bitwarden offers to store the passkey instead of the browser asking for a hardware key.

## Relying Party ID with several hostnames

A passkey belongs to a Relying Party ID, a domain name. In Keycloak this is set under _Authentication_ > _Policies_ > _Webauthn Policy_ > _Relying party ID_. When left empty, Keycloak uses the hostname of the current request.

This matters as soon as Keycloak is reachable under more than one hostname, for example `keycloak.example.com` for the applications and `keycloak.home.example.com` for the admin console on the local network. A passkey registered on the first hostname is never offered on the second: the browser only hands a passkey to the site it was created for, so Bitwarden has nothing to suggest and the login fails.

Setting the Relying Party ID to the parent domain, `example.com`, solves this, since a browser accepts the parent domain from any of its subdomains. Passkeys registered before the change are tied to the old ID and have to be deleted and registered again.

## Logging in with the passkey alone

A passkey can also replace the password and the second factor entirely. Keycloak handles this with a separate policy, _Authentication_ > _Policies_ > _Webauthn Passwordless Policy_:

- _Relying party ID_: the parent domain, `example.com`, for the same reason as above
- _Require discoverable credential_ and _User verification requirement_: keep the defaults, `Yes` and `required`. User verification is what keeps this two-factor: the passkey is something you have, and unlocking it with a PIN or biometrics adds something you know or are
- _Enable Passkeys_: `ON`
- _Passkey mediation_: `conditional`, so that the passkey is offered in the autofill list of the username field

The passkey is then registered from the account console, in the _Passkey_ section rather than under _Security key_. Keycloak stores the two as different credential types, `webauthn` for the second factor and `webauthn-passwordless` for passkey login, and each step only accepts its own type. A passkey registered as a second factor cannot be used to log in without a password, even if it lives in the same password manager.

On the login page, clicking the username field now shows the passkey in Bitwarden's suggestions. Bitwarden verifies the user (master password, PIN or biometrics) and the login completes without a password or OTP code. The default flow takes care of skipping the second factor: the _Browser - Conditional 2FA_ sub-flow contains a _Condition - credential_ configured for `webauthn-passwordless`, so a login made with a passkey does not ask for a second factor again. The password form keeps working as a fallback.

## One passkey per Bitwarden item

A Bitwarden login item holds a single passkey. When registering a second passkey for a site that already has one, for example a login passkey next to an existing second-factor passkey, Bitwarden asks whether to overwrite the existing one or to save the new one as a separate item.

Overwriting silently breaks the other credential: Keycloak still lists it, but its private key no longer exists anywhere, and the corresponding login step fails with the `Error: The operation either timed out or was not allowed.` described below. Either save the new passkey as a separate item, or delete the old credential in Keycloak's account console before overwriting it in Bitwarden. With passkey login in place, the second-factor passkey is rarely needed anyway: when falling back to the password, the OTP code or a recovery code can serve as the second factor.

## Troubleshooting registration

When registration fails, Keycloak shows `Passkey registration result is invalid.` followed by the error the browser returned. The same text is in Keycloak's event log, in the `web_authn_registration_error_detail` field of the `UPDATE_CREDENTIAL_ERROR` event.

The type of the error tells who refused the request:

`NotAllowedError: The request is not allowed by the user agent or the platform in the current context, possibly because the user denied permission.`

This is a native browser error: the browser handled the request itself, usually by asking for a hardware key, and the dialog was dismissed or timed out. The Bitwarden extension did not take over. Check that passkeys are enabled in the extension settings (_Ask to save and use passkeys_) and that the domain is not in its excluded domains.

`Error: The operation either timed out or was not allowed.`

This one is a plain `Error`, not a `NotAllowedError`. It comes from the extension, which replaces `navigator.credentials.create()` in the page and gave up on the request. In my case it happened on the first attempt after loading the page, a few seconds after clicking _Register_, and the next attempt worked. Unlocking the vault before clicking _Register_ and leaving the Bitwarden window alone until it asks for confirmation avoided it.

## Adding a hardware key later

A YubiKey can be registered next to the Bitwarden passkey, under the same Relying Party ID. Keycloak accepts any of the registered keys.

Two settings of the WebAuthn policy matter for this. _Authenticator Attachment_ must stay at `not specified`, since `platform` refuses external keys. With _User Verification Requirement_ at `not specified`, a touch is enough and no PIN is needed on the key.

When registering the YubiKey, Bitwarden offers to store a passkey first. Choosing its option to use the browser or a hardware key lets the browser ask for the key instead.
