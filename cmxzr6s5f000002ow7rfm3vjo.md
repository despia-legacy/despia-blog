---
title: "How to Connect Despia MCP to Lovable and Add Native Mobile Features"
seoTitle: "How to Connect Despia MCP to Lovable"
seoDescription: "Connect Despia MCP to Lovable so it can look up native iOS and Android features, install the right NPM package and use the exact SDK calls in your app."
datePublished: 2026-12-23T06:30:00.000Z
cuid: cmxzr6s5f000002ow7rfm3vjo
slug: despia-mcp-in-lovable
cover: https://cdn.hashnode.com/uploads/gql/67f0239ff4f5a0b7b4a852c4/a73eca35-6726-47b5-80e8-10f6a77197bc.png
ogImage: https://cdn.hashnode.com/uploads/gql/67f0239ff4f5a0b7b4a852c4/a73eca35-6726-47b5-80e8-10f6a77197bc.png
tags: javascript, ios, android, lovable, mcp

---

If you’ve ever asked Lovable to add a native feature to your mobile app and then had to paste the documentation into the chat, there’s a much easier way to do it. You can connect Lovable directly to Despia’s documentation using MCP. That gives Lovable a way to look up the exact command for the feature you’re adding before it writes any code.

Once Lovable can find the documentation, [connect your live Lovable site to Despia and publish both mobile apps](https://blog.despia.com/turn-a-lovable-web-app-into-a-mobile-app).

## What does the Despia MCP server do?

Let’s say you want a light haptic response when someone taps a button. Lovable needs to know which package to install, what to import and which command triggers the vibration. With the connector enabled, it can look up all three in the Despia documentation.

The connector runs while you’re building the app. The Despia SDK runs inside the app you ship. Connecting the documentation doesn’t install the SDK or change the app on anyone’s phone.

## Add the Despia connector to Lovable

1. Open [Connectors in Lovable](https://lovable.dev/dashboard?connectors) in the workspace that owns your project.
2. Choose **Add custom → MCP server** and name it **Despia**.
3. If Lovable shows a connection option, keep **Direct connection**.
4. Paste the server URL below and choose **No authentication**.

```text
https://setup.despia.com/mcp
```

Choose who can use the connector and click **Add server**. This is a public documentation server. You don’t need a Despia API token or store credentials. If you share the setup, each teammate connects individually.

## How do I know Lovable is actually using it?

Go back to your project and paste the following into the chat.

```plaintext
Use the Despia MCP server to look up Haptic Feedback.
Check https://setup.despia.com/native-features/haptic-feedback for the command.
Show me the NPM package, the exact call for a light haptic
and the documentation link. Do not change the project yet.
```

Check the tool activity in Lovable. You want to see a lookup and a link to the [Haptic Feedback guide](https://setup.despia.com/native-features/haptic-feedback). Getting the command right from memory doesn’t confirm the connection.

## Add your first native feature

Ask Lovable to install `despia-native` from NPM. If you’re working in the repository yourself, run `npm install despia-native`. Import it once in the file containing your button.

```javascript
import despia from 'despia-native'
```

These are the two lines Lovable needs in the button’s existing click handler.

```javascript
const isDespia = navigator.userAgent.toLowerCase().includes('despia')
if (isDespia) despia('lighthaptic://')
```

Publish your Lovable project and open it inside an installed Despia app on a compatible phone. You can test the button in the browser, but the Despia call only runs inside the mobile app.

## What should I ask Lovable when I add the next feature?

```plaintext
Read https://setup.despia.com/mcp-server for the connection details.
Use Despia MCP to check the current guide for the feature
I’m asking for. Tell me what I need to enable in Despia
Studio, whether it requires a new build and the shortest
documented call. Keep my existing interface and use the
official API directly.
```

Some features work differently. [Bluetooth](https://setup.despia.com/connectivity/web-bluetooth), for example, uses `navigator.bluetooth` directly after you enable it in the native build. Looking up the feature first prevents Lovable from inventing a URL command for an API that doesn’t use one.

## How do I check whether Lovable used the right reference?

Ask it to cite the setup page and list the steps that happen outside your web project. For example, the [Lovable NFC integration](https://blog.despia.com/lovable-nfc-mobile-app) needs a compatible native build as well as JavaScript. If the answer describes only a button and an import, ask which capability must be present on the phone before accepting the change.

## Give Lovable an acceptance test it can actually run

A documentation lookup can tell you the right command. It cannot tell you whether the button fires twice, or whether a generated effect runs when the page opens. Give Lovable a screen with a visible outcome you can check before testing on a phone.

```text
Read https://setup.despia.com/native-features/haptic-feedback. Add a light tap to the
existing view selector only when the selection changes. Keep the
selected label visible in the browser. Do not send feedback on
initial load, on a repeated selection or in a render effect.
Show me the changed component and identify the exact SDK call.
```

Here is a small fixture. Save `views.json` beside `ViewSelector.jsx`. These are application options you supply. The light haptic command does not return a list or a confirmation object for this UI.

```json
[
  { "id": "grid", "name": "Grid" },
  { "id": "list", "name": "List" }
]
```

Compare the generated code with this complete JavaScript example.

```jsx
import { useState } from 'react'
import views from './views.json'
import despia from 'despia-native'

export default function ViewSelector() {
  const [active, setActive] = useState(views[0].id)
  const selected = views.find(view => view.id === active)
  return <section>
    <div role="group" aria-label="View">
      {views.map(view => (
        <button type="button" key={view.id}
          aria-pressed={active === view.id}
          onClick={() => {
            if (active === view.id) return
            setActive(view.id)
            if (/despia/i.test(navigator.userAgent)) despia('lighthaptic://')
          }}>
          {view.name}
        </button>
      ))}
    </div>
    <p role="status">Selected: {selected.name}</p>
  </section>
}
```

`views[0].id` initializes the selection to `grid`. Clicking List sets `active` to `list`, so `selected.name` becomes “List”. Try this sequence in both environments.

| Action | Visible selection | Expected native calls for that action |
| --- | --- | --- |
| Open the screen | Grid | 0 |
| Tap List | List | 1 |
| Tap List again | List | 0 |
| Tap Grid | Grid | 1 |

The call column applies to the installed Despia app. In an ordinary browser all four rows should produce zero native calls. On a phone, check physical feedback separately because a JavaScript call alone cannot prove that the device produced a vibration.

## Connect your Lovable project

[Follow the Despia MCP setup](https://setup.despia.com/lovable/connect-mcp) or [turn your Lovable web app into an iOS and Android app](https://despia.com/).

## What if the MCP tool is unavailable in Lovable?

Open the feature page yourself and paste the relevant section into the same project chat. Give Lovable one action to inspect.

> Read <https://setup.despia.com/native-features/haptic-feedback>. Find the existing interaction in my Lovable project. Show me where the SDK is loaded and exactly which event runs the command. Keep the browser behavior and avoid firing a second request when the component renders again.

Check the proposed change against that page. If the agent invented a method, correct the command before using a build to test it.
