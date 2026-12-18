# Beacon Cursor MCP Tool Reference

Use open_ai_tabs for named AI services. Use list_tabs and tab_batch for automatic multi-tab control. Legacy single-tab tools are optional. Every action response returns a structured JSON object with:

- `requestId`: Unique command identifier.
- `ok`: Boolean outcome flag.
- `action`: Tool name executed.
- `message`: Concise human-readable status summary.
- `evidence`: Optional concise verification detail (for example selected value or clicked label).
- `errorCode`: Optional recoverable error code when `ok` is `false`.
- `recoverable`: Boolean indicating whether retrying or re-pairing can resolve the error.
- `cursorPoint`: Optional `{ x, y }` CSS viewport coordinate reached.
- `observation`: Optional refreshed page snapshot.
- `session`: Current bridge session state including `sharedInputNotice` and `browserChromeLimitation`.

## Tools

### `session_status`
Inspect bridge state, paired origin, tab ID, debugger attachment, last action, and limitations.
- Input: `{}`
- Example: `{}`

### `observe`
Read compact visible text and interactive controls (`ref`, `role`, `tag`, `name`, `value`, `checked`, `selected`, `disabled`, `sensitive`, `consequential`, `context`, `frameId`, `bounds`, `options`).
- Input:
  - `maxElements?`: integer `1..200` (default `80`)
  - `maxTextChars?`: integer `100..16000` (default `3500`)
  - `includeScreenshot?`: boolean (default `false`; requires popup opt-in toggle)
  - `privacyAcknowledged?`: boolean (required `true` when `includeScreenshot: true`)
- Error codes: `NOT_CONNECTED`, `ORIGIN_MISMATCH`, `SCREENSHOT_DISABLED`, `RESTRICTED_URL`

### `move_to`
Scroll target into view and smoothly glide Beacon Cursor to its clickable point without clicking.
- Input: `{ target: TargetSpec, description?: string }`
- `TargetSpec`: `{ ref?: string, role?: string, name?: string, context?: string, frameId?: number, x?: number, y?: number }`

### `hover`
Move Beacon Cursor onto a target and dispatch trusted `mouseMoved` to reveal menus/tooltips.
- Input: `{ target: TargetSpec, durationMs?: 0..5000, description?: string }`

### `click`
Animate Beacon Cursor to target, revalidate document/origin/obstruction/motion at arrival, pulse click ring, and dispatch trusted click.
- Input: `{ target: TargetSpec, button?: "left" | "right" | "middle", modifiers?: ("Alt"|"Control"|"Meta"|"Shift")[], confirmedConsequential?: boolean, description?: string }`
- Refuses potentially destructive/payment/send actions unless `confirmedConsequential: true` after direct user approval.

### `double_click`
Same revalidation and visual arrival as `click`, with `clickCount = 2`.
- Input: `{ target: TargetSpec, description?: string }`

### `type_text`
Focus a non-sensitive input (never password/OTP/payment), optionally clear it, and insert Unicode text including Bangla (বাংলা) via CDP `Input.insertText`.
- Input: `{ target?: TargetSpec, text: string, clearFirst?: boolean, pressEnter?: boolean, description?: string }`
- Example: `{ "target": { "ref": "el_1" }, "text": "ঢাকা শহর", "clearFirst": true, "description": "Typing Bangla search query" }`

### `press_key`
Press an allowlisted key with optional modifiers.
- Input: `{ key: string, modifiers?: ("Alt"|"Control"|"Meta"|"Shift")[], description?: string }`
- Allowed keys include `Enter`, `Tab`, `Escape`, `Backspace`, `Delete`, `Space`, arrows, `Home`, `End`, `PageUp`, `PageDown`, and single printable ASCII keys.

### `scroll`
Scroll the viewport or a target nested scrollable container using CDP `mouseWheel`.
- Input: `{ target?: TargetSpec, deltaX?: -4000..4000, deltaY?: -4000..4000, description?: string }`

### `select_option`
Animate to a `<select>` element, revalidate it, and select an option by exact `value` or visible `label`.
- Input: `{ target: TargetSpec, value?: string, label?: string, description?: string }`
- Example: `{ "target": { "ref": "el_2" }, "label": "City", "description": "Selecting City category" }`

### `drag`
Animate from `source` to `destination` and dispatch trusted drag/pointer events (plus HTML5 drag fallback sequence).
- Input: `{ source: TargetSpec, destination: TargetSpec, description?: string }`

### `wait_for`
Poll the paired tab until visible `text` and/or control `(role, name)` matches (or disappears when `absent: true`).
- Input: `{ text?: string, role?: string, name?: string, absent?: boolean, timeoutMs?: 100..20000, description?: string }`

### `go_back`
Navigate back in the paired tab history. Fails closed if the previous entry is cross-origin.
- Input: `{ description?: string }`

### `navigate`
Navigate strictly within the currently paired origin (`http://` or `https://`). Blocks cross-origin and restricted schemes.
- Input: `{ url: string, description?: string }`

### `pause`
Pause or resume execution so the user can inspect or take over manually.
- Input: `{ action?: "pause" | "resume", reason?: string }`

### `stop`
Out-of-band emergency stop executed outside the normal action queue. Cancels pending and in-flight actions immediately, releases held inputs, hides the overlay, and detaches the debugger.
- Input: `{ reason?: string }`

## Common Error Codes

| Code | Meaning | Recovery |
| --- | --- | --- |
| `NOT_CONNECTED` | No paired Chrome session | Check session_status and wait for automatic device resume |
| `BRIDGE_PORT_IN_USE` | Loopback port occupied | Stop conflicting process or set `BEACON_CURSOR_PORT` |
| `AUTH_FAILED` / `AUTH_EXPIRED` | Invalid, used, or expired ticket | Generate a fresh one-time pairing ticket |
| `UNAUTHORIZED_ORIGIN` | Origin did not match approved extension ID | Re-run pairing setup with exact Chrome extension ID |
| `REPLAY_REJECTED` | Replayed `seq` or `requestId` | Reconnect cleanly |
| `ORIGIN_MISMATCH` / `CROSS_ORIGIN_BLOCKED` | Tab moved or tried to move to another origin | Check the requested origin and refresh list_tabs |
| `TAB_SWITCHED` | User switched away from paired tab | Refresh list_tabs after checking status |
| `DEBUGGER_DETACHED` | Chrome debugging bar cancelled or detached | Refresh list_tabs after checking status |
| `STALE_TARGET` | Document changed since last `observe` | Call `observe` again |
| `AMBIGUOUS_TARGET` | Multiple matching controls | Pick exact `ref` or add `context` |
| `TARGET_OBSTRUCTED` | Another element covers the tip coordinate | Ask user or dismiss overlay first |
| `TARGET_MOVING` | Control shifted during stabilization/travel | Pause animation or retry once stable |
| `TARGET_DISABLED` | Target control is disabled | Report blocked state |
| `SENSITIVE_FIELD_BLOCKED` | Password, OTP, or payment field | Ask user to type manually |
| `UNSUPPORTED_FRAME` | Cross-origin or inaccessible iframe | Report limitation honestly |
| `SCREENSHOT_DISABLED` | Opt-in toggle or privacy flag missing | Use text observation or ask user to opt in |
| `STOPPED` / `PAUSED` | User or agent paused/stopped session | Wait for user resume/reconnect |
