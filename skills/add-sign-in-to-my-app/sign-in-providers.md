# Sign in with Google, Apple, GitHub and others

Every provider works the same way: the person creates an "app" on the provider's site,
gives it Supabase's callback address, and gets two values (a client id and a secret).
Sovra cannot do this for them (the provider's site needs their own account and the
secret must never pass through chat), so walk them through it one provider at a time,
with the exact values to paste.

The callback address while building on this computer is:

```text
http://127.0.0.1:54321/auth/v1/callback
```

When the app runs on their own server behind a web address with a padlock, it becomes
`https://<their address>/auth/v1/callback`. Google and Apple only accept `https`
addresses and `localhost`, so the server needs the padlock first (see the **Run
Supabase on my own server** skill).

The two values go into the project, not into chat: the client id in
`supabase/config.toml`:

```toml
[auth.external.google]
enabled = true
client_id = "<the client id>"
secret = "env(SUPABASE_AUTH_EXTERNAL_GOOGLE_SECRET)"
redirect_uri = "http://127.0.0.1:54321/auth/v1/callback"
```

and the secret, typed by the person themselves, as one line in the project's `.env`
(`SUPABASE_AUTH_EXTERNAL_GOOGLE_SECRET=…`), a file that stays on this computer and is
listed in `.gitignore`. Then `supabase stop` and `supabase start`. On their own server
the same two values go in that server's `.env`. Before giving steps, fetch the current
guide (`https://supabase.com/docs/guides/auth/social-login/auth-<provider>.md`) in case a
provider's site has changed.

## Google

1. Open <https://console.cloud.google.com/auth/clients> (sign in with the Google account
   that should own the app; create a project if asked).
2. If the console asks for **Branding** or **Audience**, fill in the app's name and
   choose **External**. Scopes: the default email and profile scopes; add `openid`.
3. **Create client → Web application**. Under **Authorized JavaScript origins** add the
   app's address (`http://localhost:3000` while building). Under **Authorized redirect
   URIs** add the callback address above. **Create**.
4. The **Client ID** goes in `config.toml` as above; the **Client secret** is theirs to
   put in `.env`. Restart Supabase.

In the app, a Google button calls
`supabase.auth.signInWithOAuth({ provider: 'google', options: { redirectTo: '<app address>/auth/callback' } })`.
Google does not hand back a refresh token unless `queryParams: { access_type:
'offline', prompt: 'consent' }` is passed; only mention it if the app needs to call
Google's own services later.

## Apple

Apple needs a paid Apple Developer account. Steps are on the Apple side at
<https://developer.apple.com/account/resources/identifiers/list>:

1. An **App ID** with *Sign in with Apple* enabled.
2. A **Services ID** (this is the client id), with *Sign in with Apple* configured: the
   domain `<ref>.supabase.co` and the callback address as the return URL.
3. A **Key** with *Sign in with Apple* enabled; download the `.p8` file once.
4. Supabase wants the Services ID as client id and a **secret key** that is generated
   from the `.p8` file, the Team ID and the Key ID; the guide (`auth-apple.md`) explains
   how to make it, and it expires every six months, so say that they will have to
   repeat that part. The generated key goes in `.env`, the Services ID in
   `config.toml`.

Apple sends the person's name only the first time; save it to the profile then.

## GitHub

1. <https://github.com/settings/developers> → **OAuth Apps** → **New OAuth App**.
2. Homepage: the app's address. **Authorization callback URL**: the callback address.
3. **Register**, then **Generate a new client secret**. Client id into `config.toml`
   under `[auth.external.github]`, secret into `.env` as
   `SUPABASE_AUTH_EXTERNAL_GITHUB_SECRET`.

## Others

Supabase also supports Azure (Microsoft), Bitbucket, Discord, Facebook, Figma, GitLab,
Kakao, Keycloak, LinkedIn, Notion, Slack, Spotify, Twitch, Twitter (X), WorkOS, Zoom,
and any other OpenID Connect or OAuth 2 provider. Each has a guide at
`https://supabase.com/docs/guides/auth/social-login/auth-<name>.md`; fetch it and give
the same kind of numbered steps.

## Text-message codes and two-step verification

- **Phone sign-in** needs a messaging account (Twilio, MessageBird or Vonage) and costs
  per message. Set it up only when asked; it is `[auth.sms.twilio]` (or the other
  provider) in `config.toml`, with the keys in `.env`, never in chat. While building,
  `[auth.sms] test_otp` lets a made-up number sign in with a fixed code.
- **Two-step verification** (an authenticator app) needs no provider: `auth.mfa.enroll`
  and `auth.mfa.challenge` in the app. `search_docs` "mfa totp" for the current flow.

## When the button fails

- "redirect_uri_mismatch" or similar: the callback address on the provider's site is
  not exactly the one above.
- Back in the app but not signed in: the app's own callback route
  (`/auth/callback`) is missing, or the app's address is not in
  `additional_redirect_urls` in `config.toml`.
- Works on the computer, not on the phone: the app's real address is missing from the
  provider's allowed origins or from **Redirect URLs**.
