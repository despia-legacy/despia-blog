---
title: "Turn a React Web App Into an iOS and Android App"
seoTitle: "Turn a React Web App Into an iOS and Android App"
seoDescription: "Use your existing React DOM components in a Despia mobile app. Install the SDK, call a native action on tap and test the interface after a render."
datePublished: 2026-07-23T10:34:34.590Z
cuid: cmrxdjruw00000akq0ss03xd2
slug: turn-a-react-web-app-into-a-mobile-app
cover: https://cdn.hashnode.com/uploads/covers/67f0239ff4f5a0b7b4a852c4/8695d9f3-2fc1-4485-8188-34fd1d5141ee.png
tags: react-js, reactjs, webview, webapp, pwa

---

If you’ve already built your product with React DOM, can you put it on the App Store and Google Play without replacing your components? Despia can load your published React app in a mobile build.

## Which package do I install?

Use the NPM command `npm install despia-native` in the frontend workspace. Import the SDK at the top of the file that owns the interaction. In a server-rendered framework, keep the device action in client code.

```javascript
import despia from 'despia-native'
```

Publish the updated page and use that URL in Despia. Generate the native builds. Check the same account on your deployed website and on a phone with the signed app installed.

## Which React URL should I deploy?

Use the published customer-facing app. Open a protected route in a new session and refresh it after signing in. If the home page works but a direct visit to a nested route returns a hosting error, check the host’s routing setup first. For a client-rendered React app the host needs to serve the app at the routes your router handles. Keep API routes separate.

If you use Next.js, preserve the server routes your site depends on. If you work in an NPM monorepo, check that the [web workspace declares the SDK](https://blog.despia.com/claude-code-mobile-app-npm-workspaces) before you test the deployment.

## Can you tap the last control on a phone?

Open your longest screen in the installed build. Scroll to the last control and try its lower edge. If a fixed navigation bar blocks it, use the [WebView safe area test for Cursor or Codex](https://blog.despia.com/webview-safe-area-bottom-bar-cursor-codex) to compare the rendered bar height with the space your React layout leaves below the content.

Try changing the system appearance while that screen stays open. If a header loses contrast, [check the status bar colors and theme CSS](https://blog.despia.com/react-mobile-app-dark-mode-status-bar). Then put the app in the background and return. If the layout looks right but its data is stale, [connect the foreground callback to your React refresh logic](https://blog.despia.com/react-mobile-app-refresh-foreground).

## Test the native connection

Put these lines inside the existing React `onClick` handler. Avoid triggering the action from render or an effect.

```javascript
const isDespia = navigator.userAgent.toLowerCase().includes('despia')
if (isDespia) despia('lighthaptic://')
```

Test once before and once after a state update. A state change by itself should never trigger the haptic. For an example that needs an active connection across renders, see [Bluetooth in a React mobile app](https://blog.despia.com/react-web-bluetooth-gatt-reconnect).

If a physical tap seems to trigger two responses, count the commands before changing the SDK. Our [Playwright test for React mobile apps](https://blog.despia.com/react-mobile-app-haptics-cursor-codex) counts success feedback on Save. To test this selection example, change the command filter and expected result to `lighthaptic://` and use your selection button’s accessible labels.

If rendering the React component sends a second tap, move the [haptic request](https://setup.despia.com/native-features/haptic-feedback) to the event that accepted the selection. For the App Router, [check the first server render](https://blog.despia.com/nextjs-mobile-app-server-rendering). [Build the React app with Despia](https://despia.com/).
