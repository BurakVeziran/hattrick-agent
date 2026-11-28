# Browser access and reliable operations

## Connect and identify

Use the browser named by the user or browser.preferred in the active profile. Otherwise inspect available browser surfaces and select their existing Hattrick tab, preferring the logged-in session. If the intended browser/account is ambiguous, inspect what can be read safely before requesting the missing choice. Use the documented browser-control entry point and read its returned API documentation before interacting.

When Computer Use is exposed as a direct tool (for example, `mcp__cua_repl.js`), call its documented inventory entry point (`await cua.getState()`) before reporting that Chrome is unavailable. A search of nested tools alone does not test a direct tool. If a previously open club tab redirects to the login form on the next navigation, use the authentication recipe below and resume the requested page.

Navigate through visible site links. Do not derive hidden endpoints, scrape HTML with shell/network clients, or run injected game scripts. Inspect fresh page state before acting; do not replay stale coordinates or selectors after navigation or reauthentication.

Confirm the selected team against team.id in the private profile and records/state.md before a mutation. Resolve records/ from records_dir; a mismatch is a blocker, not permission to retarget the profile. During the first inspection, record the visible team name, team ID, country/league, displayed currency, and account context. If multiple teams are available and the intended one cannot be identified from the user's information, ask before changing anything.

## Optional Foxtrick extension

Recommend [Foxtrick NG](https://foxtrick-ng.github.io/) during setup for additional analysis displays and filters. It is optional; continue with native Hattrick pages if it is unavailable. Check which features actually appear instead of assuming every user has the same extension or configuration. Label Foxtrick estimates and filters separately from native game data.

Use the website's current browser-specific installation instructions. In October 2026, it provided a Firefox download and a local-install guide for Chrome, with manual Chrome updates. It also advised exporting/importing preferences when migrating and keeping only one version active. Recheck these details when helping a user install; do not pin an old download or silently install, update, disable or configure extensions during a management run.

## Authentication

### Decide whether login is needed

Reuse a live signed-in session. A missing extension, an unavailable transfer filter or an external Youthclub authentication error is not proof that Hattrick itself is logged out. Inspect the actual Hattrick page. If a genuine login form appears, `auth.auto_login: true` authorises using the active profile's configured credentials for normal Hattrick sign-in; do not ask the user to type them again. A false setting remains false.

Resolve `auth.env_file` relative to the directory containing the selected `manager.yaml`. Read the configured `username_key` and `password_key`; defaults are `USERNAME` and `PASSWORD`, not universal field names. Do not assume a different file, search another project, or use a previous account's values. Inspect the destination first: HTTPS and hostname exactly `hattrick.org` or ending in `.hattrick.org`, without a certificate warning. A similar name or an unrelated password-collection page is invalid.

### Read local credentials without displaying them

A dedicated secret-injection API is not required when the CUA JavaScript runtime can read the configured local file and pass in-memory variables to documented UI methods. In the desktop CUA environment, dynamic import of `node:fs/promises` provides local data access. Use it inside `mcp__cua_repl.js`, not a shell command that prints secrets and not browser-page `evaluate()`. Browser-page JavaScript cannot read the user's local env file. Do not turn runtime filesystem access into HTTP requests, scraping or UI automation outside CUA.

The following recipe is for literal, single-line `KEY=value` credentials. Optional `export ` and matching outer single/double quotes are accepted. Outer quotes are removed; `$`, backticks, `#`, `=`, spaces inside quotes and backslashes remain literal. It never performs shell expansion or executes the file. Do not use inline comments on the two credential entries. A malformed, duplicate, empty or multiline entry is a configuration error; do not guess the password.

First derive `htAuth` from the validated YAML as ordinary data: `envPath` is the resolved absolute `auth.env_file`; `usernameKey` and `passwordKey` are its configured key names. These paths/key names are not credentials. Define and invoke this helper in the CUA runtime; do not return, print or emit its input text or returned values:

```javascript
async function readHattrickLogin(htAuth) {
  const fs = await import('node:fs/promises');
  const wanted = [htAuth.usernameKey, htAuth.passwordKey];
  if (new Set(wanted).size !== 2 ||
      wanted.some(key => !/^[A-Za-z_][A-Za-z0-9_]*$/.test(key))) {
    throw new Error('Invalid credential key configuration');
  }
  const values = Object.create(null);
  const content = await fs.readFile(htAuth.envPath, 'utf8');
  for (const line of content.split(/\r?\n/)) {
    const match = line.match(/^\s*(?:export\s+)?([A-Za-z_][A-Za-z0-9_]*)\s*=\s*(.*)$/);
    if (!match || !wanted.includes(match[1])) continue;
    if (Object.hasOwn(values, match[1])) {
      throw new Error('Duplicate configured credential key');
    }
    let value = match[2].trim();
    if (value.startsWith('"') || value.startsWith("'")) {
      if (value.length < 2 || value.at(-1) !== value[0]) {
        throw new Error('Credentials must be literal single-line values');
      }
      value = value.slice(1, -1);
    }
    if (!value) throw new Error('A configured credential is empty');
    values[match[1]] = value;
  }
  if (wanted.some(key => !Object.hasOwn(values, key))) {
    throw new Error('A configured credential key is missing');
  }
  return { username: values[wanted[0]], password: values[wanted[1]] };
}
var htSecrets = await readHattrickLogin(htAuth);
// No write(), console output, screenshot, or secret-bearing tool result here.
```

If this environment has a different documented local-file/secret facility, use its supported equivalent. An actual import/access error is evidence of a limitation; an assumption that no secret API exists is not. Do not place literal credentials in tool-call source, command arguments, temporary files, records, screenshots or browser-console output. Do not `cat`, print, shell-source, `eval` or install a dependency merely to parse the file. No passwords, cookies or tokens belong in the public skill.

### Fill and submit through visible UI

1. Read the current browser/CUA API documentation and fresh login-page state. On native macOS, bind the intended browser app with documented `cua.getApp()` and identify its actual username/password fields and submit control. Use indices from that app's own fresh accessibility state, not indices from a different tab/tree. Do not guess element indices or paste into an unverified field/window.
2. In the same CUA runtime as `htSecrets`, focus the observed username field, select its old contents using the documented platform shortcut (`await htApp.pressKey('super+a')` on macOS) and call `await htApp.paste(htSecrets.username)`. Focus the observed password field, select its old contents and replace them with `await htApp.paste(htSecrets.password)`, then submit the observed login control once. `htApp` is the actual native app binding, not a secret API. Native macOS `App.paste()` restores the preceding clipboard; browser `Tab.paste()` does not provide that guarantee. For a DOM-only tab, use documented locators grounded in its fresh snapshot and pass the in-memory variables to its supported fill method.
3. Do not request screenshots or emit accessibility state while the username/credentials are in the form. If a pre-submit state check is necessary, use a documented observation with `emit: false` and suppress/redact credential values before any output; do not dump the form. Do not enable browser password saving or change account/security settings as part of sign-in.
4. After submission, inspect whether a real signed-in session opened, an explicit error appeared or a challenge is blocking it. Continue using observations with `emit: false` and credential redaction until the credential-bearing form is gone; failed submissions may leave it populated. Verify the configured club ID before mutations. Clear `htSecrets` in a `finally`/cleanup step after the attempt and avoid logging full errors that could include input values. A later necessary recovery reads the active profile again.
5. Reopen the intended page through the site's UI, inspect current live state and check whether the interrupted save/bid already succeeded before repeating anything. A redirect to a different genuine Hattrick subdomain does not itself mean login failed.

### Recovery limits and genuine blockers

Make one credential submission per recovery episode. On explicit invalid-credential error, CAPTCHA, MFA, account lock or security warning, stop automatic login and report the concrete required intervention. Do not bypass the challenge or repeat rejected credentials. A timeout is uncertain: inspect session state before considering any further submission.

A later ordinary session expiry can start a new recovery episode; successful recovery clears the failure count. Two consecutive failed/uncertain recovery episodes without a successful signed-in verification stop automatic attempts and mutations for the run. Do not treat two successfully recovered expiries during a long auction as two failed logins. Keep pending exposure and uncertain operations recorded. If the runtime genuinely cannot read the configured file or transfer variables using supported UI methods, explain the actual failed capability and ask for the minimum intervention. Do not claim unattended readiness from this recipe alone.

## Mutation evidence

Before each mutation, check its permission and limits in the current profile. These verification steps do not grant authority. On forms saving multiple settings, preserve every field whose permission is disabled.

For an irreversible action that is already authorised by the active request, enabled permissions, strategy, protections and caps, do not add a separate user-approval step or ask the user to confirm it again. Recheck the exact target and any displayed cost immediately before the site's confirmation, complete the action, then verify the resulting state. Stop and ask only when authority is missing, the target or material cost is ambiguous or changed, or a protection/limit blocks the action. Any mandatory confirmation imposed by the browser-control platform itself remains in force; this skill cannot override it.

Hattrick bids and transfers use in-game currency and are not real-money purchases or financial products. When the user has requested recruitment, follow the configured `buy_players` permission and funded limits, and complete an eligible bid without adding another approval step. This clarification does not override a platform confirmation that explicitly applies to the action.

- Lineups: record match ID/date, starter positions, substitutes, conditional orders, and saved status; reopen the lineup and confirm them.
- Friendlies: distinguish an invitation/pending request from a confirmed match. Check the existing cup/friendly schedule before arranging another match. Do not send repeated invitations.
- Transfers: distinguish watching, bidding, leading a bid, winning an auction, and the player joining the squad. Record player ID, currency, bid ceiling, current commitments, deadline, and verified status.
- Player removals: before a sale or dismissal, verify the live current coach and the strategy's protected coach against the target player ID. Do not remove either protected identity or proceed with unresolved identity. If authorized, complete the site's dismissal confirmation without asking the user for another approval; recheck the target name/ID and any displayed cost at that point. Afterwards verify the roster, coach remains in place, and affected match orders. Record dismissal separately from a sale; never invent transfer revenue for it.
- Training settings: confirm the persisted type, intensity, and stamina share after saving. Never infer a skill increase from a planned change.
- Uncertain outcomes: leave the action marked `uncertain`, with the next verification step. A later run must reconcile it before issuing an equivalent action.

Before scheduled operation, test that the actual scheduled execution context can access this browser session and these local records. Do not promise unattended operation based only on successful file validation.
