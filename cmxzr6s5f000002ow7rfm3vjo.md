---
title: "How to Connect Despia MCP in Lovable and Verify It Works"
seoTitle: "Connect Despia MCP to Lovable for iOS and Android"
seoDescription: "Connect Lovable to Despia docs and test a haptic response with despia-native. Learn when a feature uses a browser API instead."
datePublished: 2026-12-23T06:30:00.000Z
cuid: cmxzr6s5f000002ow7rfm3vjo
slug: despia-mcp-in-lovable
cover: https://cdn.hashnode.com/uploads/gql/67f0239ff4f5a0b7b4a852c4/3f814aea-c0fe-4374-858c-8069cea2685e.png
ogImage: https://cdn.hashnode.com/uploads/gql/67f0239ff4f5a0b7b4a852c4/3f814aea-c0fe-4374-858c-8069cea2685e.png
tags: javascript, ios, android, lovable

---

**To connect Despia MCP in Lovable, add `https://setup.despia.com/mcp` as a custom MCP server and choose No authentication.** The connector gives Lovable access to the [Despia SDK documentation](https://setup.despia.com/lovable/connect-mcp). Your installed app uses the `despia-native` package to request actions on the phone.

For a team with a working web app, the benefit is easy to test. Keep the existing Save button and its browser confirmation. Add a single haptic tap on the phone when the save succeeds. First verify that Lovable actually looked up the command, then test the result on a device.

## Which URL goes into Lovable’s MCP settings?

Open [Connectors](https://lovable.dev/dashboard?connectors) in the workspace that owns your existing web project. Choose **Add custom → MCP server** and name it Despia. If Lovable offers a connection type, keep Direct connection.

Enter `https://setup.despia.com/mcp` as the server URL. Choose **No authentication** for this public documentation endpoint. Leave sharing set to Only me while you test, then add the server. If you share the setup later, each teammate connects individually.

If the workspace has disabled custom MCP servers, ask the workspace admin to enable them. Despia’s [connector instructions](https://setup.despia.com/lovable/connect-mcp) also explain how to provide a feature guide directly while you wait.

## How do you prove the connector actually ran?

Start with a read-only request in your existing project.

> Search the Despia MCP for Haptic Feedback. Which package and command give me a light tap? Link the source and show the lookup before making any edits.

Look for the tool call and the [Haptic Feedback reference](https://setup.despia.com/native-features/haptic-feedback). The expected package is `despia-native`. If the response contains the right command but no lookup, check whether your account has connected the server in this workspace.

## How do I load the Despia SDK with npm, UMD or ESM?

Pick one [SDK loading method](https://setup.despia.com/introduction#quickstart) for the page. These examples pin [despia-native 1.0.28](https://registry.npmjs.org/despia-native/1.0.28) so you can reproduce the import. The npm package supplies the JavaScript interface. The installed Despia build supplies the native features.

**Lovable, React or Vite** — run `npm install despia-native@1.0.28` in your project, or ask Lovable to add that dependency and show the lockfile change. Use the default import in the next section.

**Plain HTML with a classic UMD script** — put this after a button with the ID `testTap`. The script exposes a global function on a plain page. Capture it once before sending commands.

```html
<script src="https://cdn.jsdelivr.net/npm/despia-native@1.0.28/index.min.js"></script>
<script>
  const nativeTap = window.despia
  document.getElementById('testTap').onclick = () => {
    if (/despia/i.test(navigator.userAgent)) nativeTap('lighthaptic://')
  }
</script>
```

**HTML with an ES module** — use jsDelivr’s ESM build instead. The import stays in module scope.

```html
<script type="module">
  import despia from 'https://cdn.jsdelivr.net/npm/despia-native@1.0.28/+esm'
  document.getElementById('testTap').onclick = () => {
    if (/despia/i.test(navigator.userAgent)) despia('lighthaptic://')
  }
</script>
```

For either CDN example, add `<button type="button" id="testTap">Test tap</button>` before the script. Check the browser console for a blocked script if the button stays silent. The user agent check is a UI hint only. Never use it to authorize a payment or private data access.

## Where should the haptic call go?

Use an action that can fail. A favorite button is ideal because a tap can look successful before the server accepts the change.

Ask Lovable to install `despia-native` if needed. Put this function in a client module and call it from the existing save handler.

```javascript
import despia from 'despia-native'

export function onFavoriteSaved() {
  if (typeof window === 'undefined') return
  const isDespia = navigator.userAgent.toLowerCase().includes('despia')
  if (isDespia) despia('lighthaptic://')
}
```

Call `onFavoriteSaved()` once after the save succeeds. Keep the browser confirmation visible. If your UI fills the heart immediately and reverses it when a request fails, wait for the server response before triggering the tap.

## What if Lovable cannot find the Despia MCP tool?

If the connector appears in settings but the search tool is unavailable, open the current [Despia documentation](https://setup.despia.com/introduction) and give Lovable the specific feature URL. Ask it to show the command and the source. That lets you continue with the implementation while you troubleshoot the connector. Only count a successful tool response as a verified MCP lookup.

## Why does it work in preview but feel silent?

The browser preview can demonstrate the saved state. To check the physical feedback, open an installed Despia build on a phone with haptics enabled.

| Action | Expected result |
| --- | --- |
| Save a new favorite | One tap after confirmation |
| Cancel before saving | No tap |
| Try a save that fails in your test environment | No success tap |
| Reload the saved list | The heart stays filled without another tap |

If reopening the list makes the phone vibrate, check whether the call runs whenever the saved state renders. Move it to the event that confirms the write. This also keeps a background refresh from feeling like another user action.

## Try the first interaction on your phone

[Connect your published Lovable site to Despia](https://setup.despia.com/lovable/how-it-works) and run those four checks on the same build. Once they pass, choose a second interaction from the [Lovable feature library](https://setup.despia.com/lovable/features).

## Which integration should you ask Lovable to generate?

Haptic feedback uses an SDK command. For a compatible BLE printer, start with the [Web Bluetooth reference](https://setup.despia.com/connectivity/web-bluetooth) instead. Despia exposes the picker through `navigator.bluetooth.requestDevice()` in a configured build. A documentation lookup cannot grant permission or identify the printer’s packet format. Use the [Lovable label printing guide](https://blog.despia.com/lovable-bluetooth-label-printer-ios-android) to plan the device test.

[Connect your Lovable web app to Despia](https://despia.com/) and validate the save action on a physical phone.

*Technical references checked on December 22, 2026. The JavaScript examples were checked with simulated responses. Test the native behavior in your own configured build before release.*