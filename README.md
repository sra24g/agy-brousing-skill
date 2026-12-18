# Beacon Cursor 1.3.0 — Automatic multi-tab mode
Use open_ai_tabs for Gemini, Claude, DeepSeek or ChatGPT. It reuses matching tabs and opens missing official sites in the paired Default Chrome profile on Windows. It sends no prompts.

After initial device pairing, stay in standby (AUTO). Reload the unpacked extension and restart Antigravity after updating. Grant access once for allowed sites in Chrome or use the optional all-websites button in the popup. All-websites access is broad and can be revoked in Chrome settings. The authenticated agent can list non-private HTTP(S) tab titles and origins and act on permitted tabs. Only use trusted agents. Stop with Alt+Shift+X.
The popup counts ready tabs. Each ready tab has an idle listener. Debugger input attaches only for requested actions. Closed, discarded, private and restricted tabs are excluded. Use list_tabs then tab_batch for 1–6 independent jobs. Each job needs tabId, origin, method and params. Each tab runs one action per batch. See skills/beacon-browser/SKILL.md. Legacy Connect mode remains available for single-tab sessions. The original single-tab instructions below describe that mode.

# Beacon Cursor

Google Antigravity plugin + Chrome Manifest V3 extension for Windows 11. Type a task in **Bangla (বাংলা)**, **Banglish**, or **English** inside Antigravity, pair one Chrome tab, and watch a clearly visible dark arrow with a crisp white edge and soft cyan-blue glow perform validated actions inside that tab.

Your physical Windows mouse pointer stays exactly where you leave it and remains visible.

> **Shared Input Notice:** Browser focus, hover, and keyboard input are shared inside the paired Chrome tab. Interacting in that same tab while Beacon Cursor is acting can interfere. Beacon Cursor only operates inside the paired webpage viewport — it never controls Chrome's tab strip, address bar, browser permission prompts, or OS dialogs.

## Requirements

- Windows 11
- Google Antigravity (`agy` CLI 1.5.x or later)
- Google Chrome 116+
- Node.js 20.11+ LTS (tested on Node `v26.13.0` on this machine)

No separate LLM API key is needed. Antigravity handles language understanding and task planning; the local MCP server exposes 19 narrow, typed browser tools.

## Windows Installation

### 1. Build & Verify (from source)

```powershell
cd C:\Users\antua\.gemini\antigravity\scratch\beacon-cursor
npm ci
npm run typecheck
npm run build
npm run package
npm run validate
```

Artifacts produced in `dist/`:
- `dist/plugin/` — self-contained Antigravity plugin with runtime dependencies bundled (`server/index.js`)
- `dist/extension/` — unpacked Chrome MV3 extension ready for **Load unpacked**
- `dist/beacon-cursor-plugin.zip` — zipped plugin archive
- `dist/beacon-cursor-extension.zip` — zipped extension archive

### 2. Install the Chrome Extension (Unpacked)

1. Open `chrome://extensions` in Google Chrome.
2. Turn on **Developer mode** (top right).
3. Click **Load unpacked** and choose:
   ```text
   dist\extension
   ```
   (Or extract `dist\beacon-cursor-extension.zip` to a permanent folder and select that folder.)
4. Pin **Beacon Cursor** to the Chrome toolbar so you can see the live status badge (`ON`, `PAUS`, `STOP`, `OFF`, `ERR`) even when the popup closes.
5. Open the popup once and click **Copy** next to **Extension ID** (32 lowercase letters `a–p`).

### 3. Install the Plugin in Google Antigravity

Install locally without publishing:

```powershell
agy plugin install .\dist\plugin
agy plugin list
```

If you prefer manual installation, extract `dist\beacon-cursor-plugin.zip` into `%USERPROFILE%\.gemini\config\plugins\beacon-cursor\`.

### 4. Generate a One-Time Pairing Secret

```powershell
npm run pair -- --extension-id <YOUR_32_CHAR_EXTENSION_ID>
```

Optional flags:
- `--port 47823` (default `47823`, configurable via `BEACON_CURSOR_PORT`)
- `--data-dir <path>` (defaults to `%LOCALAPPDATA%\BeaconCursor`, or `${PLUGIN_DATA}` when launched by Antigravity)

The pairing ticket is stored on disk only as a salted SHA-256 hash (`pairing.json`). The raw one-time secret is printed **once** in your terminal and expires in 15 minutes (or immediately upon first connection).

> If Antigravity sets `BEACON_CURSOR_DATA_DIR` to its `${PLUGIN_DATA}` folder, pass the same `--data-dir` path shown in your Antigravity plugin data directory when generating the ticket, or set `BEACON_CURSOR_DATA_DIR` consistently.

### 5. Pair a Chrome Tab

1. Open an `http://` or `https://` tab in Chrome (for the offline demo, run a local server — see below).
2. Click the **Beacon Cursor** toolbar icon on that tab.
3. Verify the **Selected Tab** and **Loopback Port** (`47823`).
4. Paste the one-time pairing secret and click **Connect to This Tab**.
5. Chrome displays its native debugging notification bar ("Beacon Cursor started debugging this browser"). Keep it intact — clicking Cancel safely detaches and stops the session.

## Running the Offline Demo

Serve `tests/fixtures/demo.html` on loopback (do not open it as `file://`, which Chrome restricts by default):

```powershell
node -e "const http=require('http'),fs=require('fs');http.createServer((q,r)=>{r.writeHead(200,{'Content-Type':'text/html;charset=utf-8'});r.end(fs.readFileSync('tests/fixtures/demo.html'))}).listen(4173,'127.0.0.1',()=>console.log('http://127.0.0.1:4173/demo.html'))"
```

Pair that tab and try any prompt in Antigravity:

- **Banglish:** `Search box e Dhaka likho, category theke City select koro, tarpor Search e click kore result bolo.`
- **Bangla:** `সার্চ বক্সে ঢাকা শহর লিখে Category থেকে City নির্বাচন করে Search বাটনে ক্লিক করো, তারপর ফলাফল জানাও।`
- **English:** `Type Dhaka into the search box, choose City from Category, click Search, and tell me the result.`

Expected visible result: `Dhaka - City` (or `ঢাকা শহর - City`).

## বাংলা কুইক-স্টার্ট (Bangla Quick-Start)

১. Chrome-এ `chrome://extensions` খুলে **Developer mode** চালু করুন এবং `dist\extension` ফোল্ডারটি **Load unpacked** করুন।
২. পপআপ থেকে আপনার **Extension ID** কপি করুন।
৩. PowerShell-এ চালান: `npm run pair -- --extension-id <আপনার_ID>` এবং পাওয়া এককালীন গোপন কোডটি কপি করুন।
৪. যে `http://` বা `https://` ট্যাবে কাজ করতে চান, সেখানে Beacon Cursor আইকনে ক্লিক করে কোডটি পেস্ট করুন এবং **Connect to This Tab** চাপুন।
৫. এখন Antigravity-তে বাংলা, Banglish বা English-এ আপনার কাজ লিখুন। যেকোনো সময় **STOP** বাটন, `Alt+Shift+X`, অথবা `Esc` চেপে সাথে সাথে থামাতে পারবেন।

## Controls & Shortcuts

- **Popup STOP button / `Alt+Shift+X` / `Esc`:** Out-of-band stop, cancels pending actions, releases inputs, hides the overlay, detaches debugger.
- **Pause / Resume (`Alt+Shift+P`):** Temporarily hold actions for manual inspection or takeover.
- **Preferences:** Pointer size (`0.75×`–`1.75×`), soft cyan glow toggle, reduced motion toggle, and opt-in screenshot toggle (disabled by default).

## Troubleshooting

- **`BRIDGE_PORT_IN_USE`:** Another process uses `127.0.0.1:47823`. Stop that process or change `BEACON_CURSOR_PORT` in `mcp_config.json`, `--port` during `npm run pair`, and the popup port box.
- **`AUTH_FAILED` / `AUTH_EXPIRED`:** One-time tickets expire after 15 minutes or one connection. Re-run `npm run pair -- --extension-id <id>`.
- **`ORIGIN_MISMATCH` / `TAB_SWITCHED` / `DEBUGGER_DETACHED`:** Beacon Cursor intentionally fails closed when the tab switches, navigates cross-origin, or loses debugger control. Re-pair explicitly to resume.
- **`file://` blocked:** Serve local HTML files over `http://127.0.0.1` instead.
- **Branded Chrome flags:** When manually loading via `chrome://extensions` -> **Load unpacked**, Chrome supports MV3 extensions normally. Automated `--load-extension` CLI tests may require Chrome for Testing / Chromium depending on Chrome version policy.

## Uninstall

1. In Antigravity, disable or uninstall the plugin (`agy plugin uninstall beacon-cursor`).
2. In Chrome, open `chrome://extensions` and click **Remove** on **Beacon Cursor**.
3. Remove local pairing state if present:
   ```powershell
   Remove-Item -Recurse -Force "$env:LOCALAPPDATA\BeaconCursor" -ErrorAction SilentlyContinue
   ```

