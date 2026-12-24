---
title: "How to Connect Despia MCP to Lovable and Add Native Mobile Features"
seoTitle: "How to Connect Despia MCP to Lovable"
seoDescription: "Connect Despia MCP to Lovable so it can look up native iOS and Android features, install the right NPM package and use the exact SDK calls in your app."
datePublished: 2026-12-23T06:30:00.000Z
cuid: cmxzr6s5f000002ow7rfm3vjo
slug: despia-mcp-in-lovable
cover: https://cdn.hashnode.com/uploads/gql/67f0239ff4f5a0b7b4a852c4/3f814aea-c0fe-4374-858c-8069cea2685e.png
ogImage: https://cdn.hashnode.com/uploads/gql/67f0239ff4f5a0b7b4a852c4/3f814aea-c0fe-4374-858c-8069cea2685e.png
tags: javascript, ios, android, lovable, mcp

---

If you’ve ever asked Lovable to add a native feature to your mobile app and then had to paste the documentation into the chat, there’s a much easier way to do it. You can connect Lovable directly to Despia’s documentation using MCP. That gives Lovable a way to look up the exact command for the feature you’re adding before it writes any code.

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
Use Despia MCP to check the current guide for the feature
I’m asking for. Tell me what I need to enable in Despia
Studio, whether it requires a new build and the shortest
documented call. Keep my existing interface and use the
official API directly.
```

Some features work differently. [Bluetooth](https://setup.despia.com/connectivity/web-bluetooth), for example, uses `navigator.bluetooth` directly after you enable it in the native build. Looking up the feature first prevents Lovable from inventing a URL command for an API that doesn’t use one.

## How do I check whether Lovable used the right reference?

Ask it to cite the setup page and list the steps that happen outside your web project. For example, the [Lovable NFC integration](https://blog.despia.com/lovable-nfc-mobile-app) needs a compatible native build as well as JavaScript. If the answer describes only a button and an import, ask which capability must be present on the phone before accepting the change.

## Connect your Lovable project

[Follow the Despia MCP setup](https://setup.despia.com/lovable/connect-mcp) or [turn your Lovable web app into an iOS and Android app](https://despia.com/).
