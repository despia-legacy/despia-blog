---
title: "How to Connect Meta Muse Code to the Despia MCP Server"
seoTitle: "How to Connect Meta Muse Code to the Despia MCP Server"
seoDescription: "Connect Muse Code to Despia’s documentation MCP server, verify the tool inventory and test whether the agent can find the correct mobile SDK setup."
datePublished: 2026-12-28T13:00:00.000Z
cuid: cmy7ac7zt000002rgfyte7u9s
slug: meta-muse-code-despia-mcp-settings
cover: https://cdn.hashnode.com/uploads/gql/67f0239ff4f5a0b7b4a852c4/33ed2a0e-e5d6-4aea-85f2-1bd034fcfad2.png
ogImage: https://cdn.hashnode.com/uploads/gql/67f0239ff4f5a0b7b4a852c4/33ed2a0e-e5d6-4aea-85f2-1bd034fcfad2.png
tags: javascript, meta, mcp

---

If you ask Meta Muse Code to make your mobile app work offline, how do you know it found the right Despia setting? Give it access to [Despia’s documentation server](https://setup.despia.com/mcp-server) and ask for a lookup before it changes a file.

We use offline support as a test because an answer can sound convincing and still leave the app unable to open without a connection.

Once Muse can find the right SDK calls, [take your Muse Code web app to the App Store and Google Play](https://blog.despia.com/meta-muse-code-web-app-to-ios-android) with Despia.

## Where do I put the MCP URL?

Open the [Muse Code settings file](https://dev.meta.ai/docs/muse-code/configuration). On a default Unix setup it’s `~/.config/muse/settings.json`. If you use XDG configuration, check `$XDG_CONFIG_HOME/muse/settings.json`.

For an empty file use this JSON. If you already have servers, add only the `despia` entry inside the existing `mcp_servers` object.

```json
{
  "mcp_servers": {
    "despia": {
      "transport": "streamable_http",
      "url": "https://setup.despia.com/mcp",
      "enabled": true,
      "mode": "optional"
    }
  }
}
```

## Check the nesting before opening Muse Code

There are three easy mistakes here. Placing `despia` beside `mcp_servers` leaves it outside the server map. Writing `"true"` gives you a string instead of a boolean. And using a second `mcp_servers` key risks losing access to the first set of entries when your settings are parsed.

The setting you want to inspect is `settings.mcp_servers.despia.url`. If you already have several servers and your editor lets you select one by name, use `settings.mcp_servers[name].url` where `name` is the string `'despia'`. Writing `settings.mcp_servers.name` would look for a server literally called `name`.

If you have Node.js installed on macOS or Linux, save the following as `check-muse.mjs` in a working directory. It only reads the settings. It prints the results of five comparisons without displaying your other server configurations.

```javascript
import { readFileSync } from 'node:fs'
import { homedir } from 'node:os'
import { join } from 'node:path'

const root = process.env.XDG_CONFIG_HOME || join(homedir(), '.config')
const file = join(root, 'muse', 'settings.json')
let settings
try {
  settings = JSON.parse(readFileSync(file, 'utf8'))
} catch (error) {
  console.error(error instanceof SyntaxError
    ? 'Invalid JSON. Check quotes, braces and commas.'
    : 'Could not read the Muse settings file.')
  process.exit(1)
}
const server = settings?.mcp_servers?.despia
const checks = {
  present: Boolean(server),
  transport: server?.transport === 'streamable_http',
  address: server?.url === 'https://setup.despia.com/mcp',
  enabled: server?.enabled === true,
  mode: ['optional', 'required'].includes(server?.mode)
}
console.log(JSON.stringify(checks, null, 2))
if (Object.values(checks).includes(false)) process.exitCode = 1
```

Run `node check-muse.mjs` from the folder where you saved it. Suppose you copied the documentation page address ending in `/mcp-server` into the URL field. The local report would look like this.

```json
{
  "present": true,
  "transport": true,
  "address": false,
  "enabled": true,
  "mode": true
}
```

Only `address` failed. Change the URL to the endpoint ending in `/mcp`. Leave the other four settings alone. If every check fails, start with the file location and nesting. This script checks the explicit configuration shown above. It doesn't validate every possible Muse configuration or contact the server.

## Confirm the tool is available in Muse Code

Start a new `muse` session. Enter `/mcp` at the interactive prompt. Look for **despia** and its search tool. If the local report passes but the tool is missing, read the connection message in the session before changing application code. The endpoint may be unreachable even when the address is correct.

## Check the answer against a real lookup

Paste this into the session.

```text
Read https://setup.despia.com/native-features/service-workers first.
Use the Despia documentation MCP to search for
PWA service worker offline support rebuild.
Give me the source URL, what ships in the native build
and what my website must provide. If the tool is
unavailable, stop. Leave my repository unchanged.
```

Compare the agent’s answer with [Service Workers](https://setup.despia.com/native-features/service-workers). Enabling offline support requires a new native build. Your website still has to register a working service worker and decide what to cache. A proposal that just turns on a switch misses half the job.

## Turn the answer into a test on the phone

Ask Muse Code to identify the registration code and the worker file in your project. If the project already has a worker, avoid adding a second registration just to run this check. Put the following on a test page under the same path scope as the screen you want to open offline.

```html
<button type="button" id="worker-check">Check offline setup</button>
<output id="worker-result" aria-live="polite"></output>
<script type="module">
  const output = document.querySelector('#worker-result')
  document.querySelector('#worker-check').onclick = () => {
    if (!('serviceWorker' in navigator)) {
      output.textContent = 'Service worker API unavailable here'
      return
    }
    const worker = navigator.serviceWorker.controller
    output.textContent = worker
      ? 'Page controlled by ' + new URL(worker.scriptURL).pathname
      : 'No worker controls this page yet'
  }
</script>
```

Load the installed app online. Open the test page, check the result, then navigate away and return after installation of the worker. A first visit can lack a controller. If the page is controlled, switch the phone offline and reopen the specific route you want to support. Check that the page loads and that any unavailable live information is clearly labeled. A controlled page can still fail if the worker never cached the resources it needs.

The settings file, tool lookup and installed-app test answer different questions. Save the result of each so a failed offline test doesn’t send you back to editing the MCP URL.

## Why does Muse still run when the server fails?

[Meta’s MCP settings](https://dev.meta.ai/docs/muse-code/extending) let an optional server fail with a warning. If every run requires the docs, switch `mode` to `required`. A startup failure then stops the run. You should still check that the agent actually called the tool.

Once the lookup works, [open Despia](https://despia.com/?utm_source=despia_blog&utm_medium=referral&utm_campaign=meta-muse-code-despia-mcp-settings&utm_content=home_1) and compare the proposed settings with your project before rebuilding.

A useful first lookup is the [Muse Code age-check integration](https://blog.despia.com/meta-muse-code-mobile-app-age-checks). Compare the agent’s proposed callback with the guide before you connect it to a real account.