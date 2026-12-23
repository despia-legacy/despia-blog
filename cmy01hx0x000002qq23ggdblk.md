---
title: "Debug a Missing Bluetooth Picker With Claude Code and Despia MCP"
seoTitle: "Claude Code Web Bluetooth Debugging for Despia"
seoDescription: "Trace a missing BLE chooser from user click to native build. Use a read-only MCP prompt and a simple diagnostic before changing your app."
datePublished: 2026-12-23T11:18:45.065Z
cuid: cmy01hx0x000002qq23ggdblk
slug: claude-code-web-bluetooth-debugging
cover: https://cdn.hashnode.com/uploads/gql/67f0239ff4f5a0b7b4a852c4/e38ae8c3-5dc7-4ffd-9817-f5625e67448a.png
ogImage: https://cdn.hashnode.com/uploads/gql/67f0239ff4f5a0b7b4a852c4/e38ae8c3-5dc7-4ffd-9817-f5625e67448a.png
tags: javascript, ios, android, bluetooth

---

**When a Bluetooth button appears to do nothing, ask Claude Code to trace the click before changing the device protocol.** A malformed service UUID can reject the request before the picker opens. A valid filter can still hide a device that does not advertise that service. A page running in an iframe or a handler waiting on a network round trip can fail much earlier.

## Connect the documentation source

[Claude Code supports HTTP MCP servers](https://code.claude.com/docs/en/mcp). Run this command to connect the public Despia documentation.

```bash
claude mcp add --transport http despia https://setup.despia.com/mcp
```

Use the [Despia MCP reference](https://setup.despia.com/mcp-server) to compare the URL with your configuration. Ask for a visible lookup and a linked answer. If the tool is unavailable, give Claude the Bluetooth guide directly and say the connector remains unverified.

## Start with a read-only investigation

> Find the button that starts Bluetooth selection. Trace its click handler to requestDevice with file names and line numbers. List any await, timer, form navigation or render effect before the call. Check whether the handler runs inside a frame. Compare the code with the Despia Bluetooth guide and changelog. Do not edit yet.

Add a temporary diagnostic at the beginning of the actual handler. The following helper logs no device identifiers or page query strings.

```javascript
function inspectTap() {
  console.table({
    origin: location.origin,
    secure: window.isSecureContext,
    mainPage: window.top === window,
    picker: typeof navigator.bluetooth?.requestDevice,
    activeTap: navigator.userActivation?.isActive ?? 'unknown'
  })
}
```

Call `inspectTap()` synchronously, then start the real chooser in the same handler. A missing activation signal can mean the browser does not expose that property. An explicit false is a reason to inspect the event sequence.

## Give the agent the smallest failing case

| Observation | Next check |
| --- | --- |
| Picker method missing | Compare configured origin, frame, native build and Bluetooth setting |
| Method present but no chooser | Look for lost user activation, denied permission or an exception |
| Picker opens with no matches | Compare advertised fields with filter and wake the device |
| Device selected but read fails | Discover the correct service and characteristic again |

For an iOS app that fails only when opened from a link, the December 22 changelog recommends a new V3 staging build. Test a normal launch and a deep link on the same phone. Ask Claude Code for a minimal patch only once you know which row describes the failure.


## Before testing on iPhone and Android

In Despia Studio enable **Addons → Bluetooth**, explain the use on iOS and install a fresh build for each platform. Use the configured HTTPS origin in the main page, with Bluetooth on and the app in the foreground. Despia supplies the Web Bluetooth interface without an SDK import where the API is missing. Existing browser implementations retain their own behavior. This integration is for BLE central operations. Bluetooth Classic and persistent background connections are outside its scope.

[Build and test a Claude Code web project with Despia](https://despia.com/)

*Sources checked December 23, 2026 · [Despia Bluetooth guide](https://setup.despia.com/connectivity/web-bluetooth) · [Release notes](https://setup.despia.com/changelog). Examples illustrate the documented API. Verify your accessory on a physical phone.*