---
name: kymo
description: How to drive a website with the Kymo browser's MCP tools (mcp__kymo__*) — log in with a profile's saved credentials, read the page cheaply, act by ref, wait in the browser, reuse and record flows, and report what the page showed. Use before the first Kymo call of a session, and whenever asked to open, log into or operate a web app or site, run an end-to-end check on one, or prepare data through a web admin for another test. For exploratory QA with a bug report, use the `qa` skill, which builds on this one.
---

# Driving a site with Kymo

Kymo is a browser made for agents: one session per agent, which starts on the profile last chosen, in a window of its own the person can watch and take over. Each tool's arguments are in its description; this is how to put them together.

## 1. Start

- **`list_flows` first.** A saved flow for what you were asked (a login, creating a record) does it in one `run_flow` call, without a model, and is what earlier sessions left for this site. Run it by `name`; it takes a `profile`. Every session is saved on its own as `auto-<host>-<time>`: the latest one for your site usually already logs in and reaches the screen you need, so run it (with `from` to skip what you don't need) before driving the page by hand.
- **Pick the profile** with `list_profiles` and `use_profile` before navigating: switching profiles leaves the page blank. The person named one? Use exactly that one.
- **`navigate`.** Its result already lists the page's controls and the start of its text, and says `HTTP 404` or `HTTP 500` when the server answered with an error page that may look like the one you asked for.

## 2. Log in with the profile, never with values

- Type secrets as variables in `fill`: `${EMAIL}`, `${PASSWORD}`, or a saved login's `${NAME.user}`, `${NAME.password}` and `${NAME.otp}` (the current 2FA code, generated from its key). Never type a credential in the clear, and never ask the person for a password the profile could hold.
- A variable is typed only on its own site, subdomains included, and a site without a port is https. When `fill` says *"The variable ${EMAIL} belongs to coto.com and this window is on www.coto.com.ar"*, the profile is set up for the wrong site: tell the person which site the variable needs and stop; don't work around it.
- A one-time code by email or SMS, a captcha, or a "Sign in with Google" or similar window: ask with `handoff` (§8) and let the person do it in the page. Don't ask them to send you the code. With a saved profile a sign-in lasts across runs.
- Confirm you got in with `wait_for` `url` or `text`, not by assuming the submit worked.

## 3. Read little

Every call rereads the whole conversation so far, so the number of calls costs more than the size of each result: a verification of 100 calls on a 150k context reads 15M tokens.

- **`find`** is the cheap read (a few hundred characters): text, a CSS `selector`, a `test_id`, or part of a `label`, `placeholder`, `alt` or `title`, with `nth` for one match. Use it to get the ref of the one control you need.
- **`snapshot`** is the whole page (2 KB typically, 18 KB seen): take it when you need the full picture, and again after a ref went stale.
- **`markdown`** reads the page's content (articles, tables, lists) whole. Use it instead of `evaluate` with a regex over `innerText`.
- **`inspect`** gives one element's state: visible, enabled, checked, focused, its box and the styles you ask for.
- **`screenshot`** is for what only pixels show: layout, color, overlap. `annotate: true` draws the refs over it when you can't tell which control is which.
- **A screenshot as evidence** goes to a file with `path`, and you don't open it with Read: a picture in the context is reread by every later call. Decide with `find`, `snapshot` or `inspect`, and take the picture once, at the end.
- **Every action returns only what changed.** Don't follow each one with a `snapshot`.

## 4. Act

- Act **by ref**, from the latest `find` or `snapshot`. *"No element with ref e5 on this page; take a new snapshot"* means exactly that: `snapshot` or `find` again, never resend the same ref.
- **The element is covered**: the error names what covers it and lists its controls (a dialog, a cookie banner, a crop modal). Close or finish that first, with the controls it lists.
- **"has no visible area"**: the real control is hidden behind a styled one. For a checkbox, radio or switch use `check` / `uncheck`, which click only when needed and confirm the state; otherwise `find` the visible element (its `label`) and click that.
- **`fill` "did not take the focus"**: `click` or `focus` the field first, then `fill`.
- A `<select>` takes `select`; a menu shown only under the pointer, `hover` and then `click`; a `confirm` or `prompt`, `dialog` *before* the action that opens it (by default they are accepted); a file input, `upload`.
- **A known sequence** of several commands (fill a form, submit): `batch` runs them in order and stops at the first that fails. Prefer it to one call per click whenever you already know the refs.

## 5. Wait in the browser, not in your turns

`wait_for` with `text`, `selector`, `url`, `request` (`POST /api/items`, with `status`), `function` (a JS expression that must become true) or `absent: true` (a spinner or modal gone), and a `timeout_seconds` that fits. A blind `evaluate` with `setTimeout` is slower and can't tell you what it was waiting for.

## 6. When nothing happened

The action's result mentions console errors and failed requests when there are any. Then `console`, `network` (`failed: true`) and `request` with the id `network` gives (`#3`) show what was sent and what the server answered. Only the last 100 requests are kept: read them soon after the action.

## 7. `evaluate`

- **To read** a value the page shows: fine.
- **To prepare data** through the app's own API (the person asked you to create records so another test can use them): acceptable, but say so in the report — it isn't the UI being tested. Learn the endpoint from `network` and `request` first instead of guessing.
  - Functions you put on `window` die with the next navigation or reload. Send the whole script in each call, or register it with `add_init_script` so every page gets it.
  - `evaluate` gives up after one minute; a socket or a long poll that may not answer needs its own timeout inside the script.
- **Never to drive the UI** (clicking through `querySelector`, setting `checked` by hand): use the action tools above, which wait, confirm and are recorded in flows.

## 8. Ask the person with `handoff`

- For what only they can do: a code, a captcha, a payment to approve. `message` says what you need in one sentence, in their language. Kymo shows it over the page with "Done" and "I can't", and the call waits for their answer.
- **"The person has not answered yet"**: call `handoff` again with no message to go on waiting. Every other tool is refused meanwhile, so as not to get in their way; `cancel: true` withdraws the request.
- The answer says what they did, never what they typed, and gives the page as it is now: go on from there. What happens in a frame, as in most captchas, is not seen, so check the page for the result.
- **"I can't"** is an answer: don't ask for the same again. Without a window (`--headless`) there is nobody to ask, and it fails.

## 9. Flows: record what will be repeated

- **`record_start` records a flow, not a video.** Call it, drive the page, add the `wait_for` steps that state what must be true, and `record_stop`, which saves it under its name. Do it for anything you or the person will run again: a login, the setup of a test record.
- **Name what will be reused.** Automatic flows hold a whole session, dead ends included. When `list_flows` has no named flow for this site, record the login (`<site>-login`) and the way to a screen you will check again (`<site>-<screen>`) with `record_start`, so the next session or verifier finds them by name.
- Settings such as `set_viewport`, `set_device`, `set_color_scheme`, `set_offline` and `route` stay on until undone, and are flow steps when called while recording. Undo them when you are done.
- **`run_flow` fails at a step** that no longer finds its element: it shows the page at the failure. `repair_flow` that step with the new element's `role` and `element_name`, then `run_flow` with `from` at that step.
- **A video** is `video_start` / `video_stop`. **Evidence of a run** (every call, request, console message and a picture after each action) is `trace_start` / `trace_stop`.

## 10. Limits

- **"The person watching the browser has paused the agent"**: they pressed the stop switch. Stop and ask them; don't retry.
- **Real accounts:** an agent can switch to any saved profile. Use only the one the person named, and don't buy, send, delete or publish anything on a real site without their go-ahead.
- `--tools core` is a launch option that offers only some tools. If one named here is missing, do without it or tell the person.
- `--allowed-domains` is a launch option; if `navigate` says `domain_not_allowed`, tell the person, don't look for another way in.
- Files a page offers are saved under the system's temporary folder (`kymo-downloads-<id>`); `navigate` says where.

## 11. Report

Say what you checked and what the page showed, quoting its texts; what you did through `evaluate` or the API rather than the UI; which flows you ran, recorded or repaired; and what you couldn't do and why (a `handoff` the person could not do or did not answer).
