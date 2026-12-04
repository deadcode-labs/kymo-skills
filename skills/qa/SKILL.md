---
name: qa
description: Explore a web app with Kymo like a user would, find bugs, UX and content problems, and write a report where every issue has repro steps, a screenshot and a replayable flow. Use when asked to "dogfood", "QA", "exploratory test", "bug hunt" or "find issues" in a web app, local or deployed.
---

# QA

How to drive Kymo in general — profiles, reading, acting by ref, waiting, flows — is the `kymo` skill; this one is the QA job on top of it.

Explore a web app through Kymo's MCP tools, find what is wrong, and write a report a developer can act on without asking: each issue with its steps, a screenshot of the broken state, and a flow that replays it.

## Setup

Only the target URL is required. Start right away with the defaults unless the user overrides them; ask only when a login is needed and its credentials are missing.

| Parameter | Default |
|-----------|---------|
| Target URL | required, e.g. `http://localhost:3000` |
| Output directory | `./qa-output/`, used as an absolute path |
| Scope | the whole app |
| Login | none |

For a local app, the person can launch Kymo with `--allowed-domains localhost` (in the `args` of its MCP entry, or `kymo --allowed-domains …`) to keep the session on the app: links, popups and requests to other domains are stopped. An app that loads its sign-in, fonts or API from another domain needs that domain listed too. It is a launch option, not a tool: suggest it, don't wait for it.

## Workflow

1. **Start.** Create `{OUT}/flows/` and `{OUT}/screenshots/`. Copy `report-template.md` (beside this file) to `{OUT}/report.md` and fill its header.
2. **Log in**, if the app needs it. `list_profiles`; `use_profile` one that has the app's login, or create one. Type secrets as `${PASSWORD}` or `${NAME.password}` in `fill`, never as plain text. For a one-time code, ask the user with `handoff`, and they enter it in the page. Confirm you landed with `wait_for` `url` or `text`.
3. **Orient.** `navigate` to the target. Its result lists the controls and the start of the text; take a `screenshot` to see the layout. Map the main sections to visit.
4. **Explore and document in one pass.** When you find an issue, document it before moving on (below).
5. **Wrap up.** Aim for 5 to 10 well-documented issues. Make the summary counts match the `### ISSUE-` blocks, then tell the user: total, count by severity, and the worst ones.

## Exploring

Work from the main navigation into each section; spend most of the time on the core workflows (create, edit, delete, search, checkout), less on peripheral pages. When one area has several problems, dig there.

On each page:

- Look at it: `screenshot`. Read the content with `snapshot`, or reach one control or figure with `find`, which costs far less.
- Use it: `click`, `fill`, `select`, `check`, `uncheck`, `press`, `hover`. Submit forms empty, with invalid input and with realistic data. Open menus, dialogs, dropdowns. A `confirm` is accepted by itself; call `dialog` `dismiss` before the click to see what cancelling does.
- Read what each action returns. It says what changed on the page, and mentions console errors and failed requests when there are any. When it mentions them, or when an action changed nothing, call `console` and `network` (`failed: true`) to see why, and `request` with a failed request's id (`#3` in `network`) to read what was sent and the server's answer, such as its error message. A click that does nothing visible and a 500 behind it is one issue, not two.
- Check that you got where you expected with `wait_for` `url` or `text`. Use `back`, `reload` and deep links to test state that should survive them.

Rules:

- **Test as a user.** Never read the app's source code; every finding comes from what the browser shows. Use `evaluate` only to read what the page shows (e.g. a value, a measurement), not to drive it: a user cannot run scripts.
- **Reproduce before you report.** An issue must happen again on a second try.
- **Write as you go.** Append each issue to the report as you document it. Never delete the report, screenshots or flows.

## Checks beyond clicking

Run each on the core pages once the plain pass is done. `set_device`, `set_color_scheme`, `set_offline` and `route` stay on until undone: document the check's issues while they are on, then undo them. Called while recording, each is a flow step, so an issue's flow carries what it needs (see below).

- **Mobile**: `set_device` `iPhone`, revisit the core pages and workflows, then `set_device` `none`. Look for horizontal scrolling, clipped or overlapping text, menus that cannot open.
- **Dark mode**: `set_color_scheme` `dark`, take a `screenshot` of each core page, then `system`. Look for unreadable text and hard-coded light backgrounds.
- **Accessibility**: `a11y` on each core page, with `tags: ["wcag2a", "wcag2aa"]`, once under `set_color_scheme` `light` and once under `dark`: contrast is measured in the colors on screen, and `system` is whichever the machine uses. Each rule of serious or critical impact is an issue; reach its element with `find` for the screenshot. Frames are not audited.
- **API errors**: from `network`, take the request behind a core action and `route` it with `status: 500`, then with `abort: true`, and repeat the action. The page should say something went wrong, not hang, claim success or lose what was typed. `unroute` when done.
- **Offline**: on a core workflow, `set_offline` `true` halfway through and repeat the last action. The page should say it is offline, not hang or lose what was typed; `set_offline` `false` and check it recovers.
- **Uploads**: on each file input, `upload` a small valid file, then a wrong type and an empty file (write them under `{OUT}/files/`). Check what the page shows and what `network` sent.

## Documenting an issue

Each issue gets a screenshot of the broken state at `{OUT}/screenshots/issue-NNN.png` and a repro flow at `{OUT}/flows/issue-NNN.json`. The flow ends with a step that states what *should* happen, so it fails today, at the bug, and passes once the bug is fixed.

1. `record_start` with the name `issue-NNN`. If the issue needs a device, a viewport, a color scheme, no network or a route, call `set_device`, `set_viewport`, `set_color_scheme`, `set_offline` or `route` now, even if it is already on: the flow records it as a step and replays the same way anywhere. Then reproduce from a clean start: `navigate` to the page, then the actions, as a user would. A failing `wait_for` is not recorded, so don't try to state the expected result here.
2. With the broken state on screen, `screenshot` with `path: {OUT}/screenshots/issue-NNN.png`, and the `ref` of the element when one element shows the bug; `full: true` when the problem is below the fold.
3. `record_stop`. Write the JSON it returns to `{OUT}/flows/issue-NNN.json`, and append the step that states the expected result:

   | The bug | Last step |
   |---------|-----------|
   | Wrong or missing text, or the wrong page shows | `{"action": "waitForText", "value": "Saved"}` or `{"action": "waitForURL", "value": "/orders/"}` |
   | An element that should be there, or should be gone | `{"action": "waitForSelector", "value": ".toast-success"}`, `{"action": "waitForText", "value": "Loading", "absent": true}` |
   | A request that fails | `{"action": "waitForRequest", "value": "POST /api/items", "status": "2xx"}` |
   | Console errors | `{"action": "waitForNoConsoleErrors"}` |

   A purely visual issue (misaligned, clipped, overlapping) has no step that states it: keep the flow as the way to reach it, and let the screenshot show the bug. Its replay passes.

4. `run_flow` with the edited JSON as `flow`. The last step failing means the issue reproduces; every step passing means it does not (unless it is visual): drop it or find the missing step. Any other failing step means the flow is wrong; fix it and run again. A replay leaves the viewport, color scheme and routes as the flow's steps left them: undo them before going on.
5. Append the issue to the report from the template: numbered steps matching the flow's steps, the screenshot, the flow's path, and what you saw in `console`, `network` and `request`.

## What to look for

Severity:

- **critical**: blocks a core workflow, loses data, or breaks the app.
- **high**: a main feature is broken and there is no workaround.
- **medium**: it works, with noticeable problems or a workaround.
- **low**: cosmetic or polish.

Categories:

- **functional**: broken links, controls that do nothing, validation that rejects valid input or accepts invalid input, wrong redirects, silent failures, state lost on reload or navigation, double submits, broken search, filters or pagination, failed uploads or downloads.
- **ux**: no feedback after an action, missing loading or empty states, unclear errors, no confirmation before destroying something, dead ends, inconsistent patterns, focus not moved to what opened.
- **content**: typos, placeholder or lorem ipsum text, truncated text, wrong or missing labels, inconsistent terms.
- **visual**: broken layout, overlapping or clipped text, missing images or icons, elements hidden behind others.
- **console**: uncaught exceptions, rejected promises, 4xx and 5xx requests, CORS errors (they show as network errors in `network`).
- **performance**: slow loads or actions (the `network` durations), many repeated requests.
- **accessibility**: what `a11y` reports, controls with no name in the snapshot (a button listed as `button ""`), what `press` `Tab` cannot reach.
