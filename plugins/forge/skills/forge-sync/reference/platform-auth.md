# Platform auth: device-code logins and API keys

Every `forge platform ...` command authenticates with the profile's auth mode. Follow this before the first Platform command in a session, and again whenever you switch `--env`.

Use the profile name the user works in for `<env>`, `test-org` in the examples. The commands here were checked against forge 0.1.90.

## 1. Check the profile before any Platform command

```bash
forge auth status --platform --env test-org --json
```

Read `auth_method`:

| `auth_method` | What the next Platform command does |
|---|---|
| `api_key` with `"api_key_configured": true` | Runs with no prompt. Go ahead. |
| `api_key` with `"api_key_configured": false` | Fails. Tell the user the profile has no key and give them the fix in section 4. |
| `device_code` with `"token_valid": true` | Runs with no prompt until the token expires. Go ahead, and show the recommendation in section 3 once. |
| `device_code` with no `token_valid`, or `false` | Starts a **browser approval**: forge prints a `Visit:` URL and a code, then waits. A refresh token does not guarantee a silent login, because an expired refresh token also starts the browser flow. |

## 2. Ask the user upfront when a browser login is needed

When the profile is `device_code` and the token is not valid, ask the user **before** you run any Platform command, `forge auth login` included. Use your question tool (for example `AskUserQuestion` in Claude Code) if you have one. Otherwise ask in plain text and wait for the answer. Say:

- that profile `<env>` needs a browser login, and that forge will print a URL and a code to approve;
- that they have about 1 minute to approve once it starts;
- that switching the profile to an API key avoids this (section 3).

Offer three answers: log in now, switch this profile to an API key first, or stop.

When they choose to log in, run the login on its own with a **1-minute timeout** (in Claude Code, Bash `timeout: 60000`):

```bash
forge auth login --platform --env test-org
```

Quote the `Visit:` URL and the code from the output back to the user so they can approve it. If the command times out before they approve, say so and offer to run it again. Don't retry on your own. Confirm with `forge auth status --platform --env test-org --json` before you continue.

## 3. Recommend switching a device-code profile to an API key

Whenever a profile in use is `device_code`, show the user this once per profile per session, filled in with the profile name:

> 🔐 **Profile `test-org` uses device-code login**
>
> ⏳ Each time the token expires, forge stops and waits for you to approve a browser login.
>
> ✅ **Recommended: switch it to an API key.** Commands then run with no browser step.
>
> 🛠️ **How to switch (about 1 minute):**
> 1. Create a key while the profile is still in device-code mode (this needs a valid login and the `ApiKey:Create` permission in the workspace):
>    `forge platform api-key create --store --env test-org`
> 2. Switch the profile's auth mode:
>    `forge platform config add test-org --workspace-id <workspace-id> --api-url <api-url> --identity-url <identity-url> --auth api-key`
> 3. Check it: `forge auth status --platform --env test-org` reports the key from the keychain.
>
> 📅 The key expires; `api-key create` prints the date. Repeat steps 1-2 before then.

Take the workspace id and URLs for step 2 from `forge platform config show test-org --json`. `config add` on an existing profile updates it in place.

Run these steps for the user only when they ask you to. Then do them in that order, because a profile already switched to `api_key` with no stored key can't create a key. Step 1 can itself start a browser login, so ask upfront as in section 2. On a `403 Missing permission: ApiKey:Create`, stop: a workspace admin has to give the user a role that can create keys.

## 4. An `api_key` profile with no key

Give the user one of these:

- Store a key they already have: `forge auth set-key --platform --env test-org` reads it from a hidden prompt.
- Or set it for the shell: `export PLATFORM_API_KEY=...`.
- Or create one: set the profile back to `--auth device-code` with `forge platform config add`, then follow section 3.

Key lookup order is `PLATFORM_API_KEY` in the environment, then the keychain, then the `.env` file.
