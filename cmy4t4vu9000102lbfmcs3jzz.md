---
title: "Add App Icon Shortcuts to a Mobile App Built With Codex"
seoTitle: "Add App Icon Shortcuts to a Mobile App Built With Codex"
seoDescription: "Add app icon shortcuts to a mobile app built with Codex. Configure Despia Quick Actions, connect a global callback and test a cold start on a phone."
datePublished: 2026-12-26T19:23:30.987Z
cuid: cmy4t4vu9000102lbfmcs3jzz
slug: codex-mobile-app-icon-shortcuts
cover: https://cdn.hashnode.com/uploads/gql/67f0239ff4f5a0b7b4a852c4/6b6fa912-9564-4886-bf8a-ba83c9af104c.png
ogImage: https://cdn.hashnode.com/uploads/gql/67f0239ff4f5a0b7b4a852c4/6b6fa912-9564-4886-bf8a-ba83c9af104c.png
tags: javascript, mobile-development, codex

---

How do you let someone long-press your app icon and jump straight to a useful screen? If you built your web app with Codex, ask it to connect the existing destination to a global JavaScript function. Configure the icon menu in [Despia Quick Actions](https://setup.despia.com/native-features/quick-actions).

The shortcut lives in the installed app. The JavaScript decides what happens when someone chooses it. That distinction explains why deploying a new button to your website won’t add an item to the phone’s home screen menu.

Set up the shortcut before you [build your Codex app for TestFlight and Google Play](https://blog.despia.com/codex-web-app-ios-android) with Despia.

## Give the shortcut a destination

Start with a route that already works when opened directly. The example below uses `/search` on a site served from the domain root. Replace it with your own route.

```javascript
window.openSearch = () => {
  window.location.assign('/search')
}
```

Put this in the browser entry point that loads across the app. A function declared inside the Search page won’t be available when someone starts from Home. The callback itself doesn’t require an NPM package.

Try this prompt in Codex before accepting a change.

> Read https://setup.despia.com/native-features/quick-actions first. Compare the handler registration point to the documented launch sequence. Explain where a pending destination waits for a session. Find the earliest shared browser entry point. Expose openSearch on window there. Reuse our existing search destination and its authorization checks. Show me what happens on a direct request to that route before changing any routing configuration.

If direct requests fail, check [why a mobile route returns 404](https://blog.despia.com/nextjs-mobile-app-static-export-404) before connecting the shortcut.

## Add the icon menu item

Open **Add-ons > Hard Coded > Quick Actions** in [Despia](https://despia.com/?utm_source=despia_blog&utm_medium=referral&utm_campaign=codex-mobile-app-icon-shortcuts&utm_content=home_1). Choose **Add New**, give it a label and icon, and leave Quick Link empty for this JavaScript action. Put the following in the editor’s JavaScript field.

```javascript
window.openSearch()
```

Save and rebuild. Publish the web handler before distributing the build that calls it.

## Add a second shortcut without duplicating the routing code

Suppose your icon should offer **Search products** and **Track orders**. The first goes to a public page. The second opens the signed-in order history. Keep those destinations in your web project so you can update a route without renaming the actions your installed builds already call.

In a Vite project, create `shortcuts.json` beside the browser entry module.

```json
{
  "search": { "label": "Search products", "path": "/search" },
  "orders": { "label": "Track orders", "path": "/account/orders" }
}
```

Use this in the shared entry point instead of the one-route version. Preserve `openSearch` if a released build already depends on it.

```javascript
import routes from './shortcuts.json'

window.openShortcut = key => {
  if (!Object.hasOwn(routes, key)) return
  const destination = routes[key].path
  if (window.location.pathname !== destination) {
    window.location.assign(destination)
  }
}
window.openSearch = () => window.openShortcut('search')
```

`routes.orders.path` reads the order page directly. `routes[key].path` chooses the configured path for the supplied action. Passing a whole URL as the key won’t select a destination outside this map. Orders still need the normal server-side account check. No order ID or customer information belongs in a compiled icon shortcut.

In the editor, give each shortcut its own expression. Use `window.openShortcut('search')` for Search products and `window.openShortcut('orders')` for Track orders. These are separate menu items. Rebuild to include the new configuration.

## Give Codex a browser test that exercises the same commands

Add `<ul id="shortcut-test"></ul>` on an internal test page. Run this block in the same module after the test page has mounted. Keep the global registration above independent of whether the panel exists.

```javascript
const panel = document.querySelector('#shortcut-test')
if (panel) {
  for (const [key, route] of Object.entries(routes)) {
    const row = document.createElement('li')
    const button = document.createElement('button')
    button.type = 'button'
    button.textContent = route.label + ' → ' + route.path
    button.onclick = () => window.openShortcut(key)
    row.append(button)
    panel.append(row)
  }
}
```

Each button invokes the same function as the icon menu. Test Orders signed out, then sign in and verify the intended destination. Run `window.openShortcut('missing')` on the test page. The address should stay unchanged. Ask Codex to keep these cases in your route tests. A working browser test proves the JavaScript is reachable. The installed-app test below checks that Despia invokes it at the right time.

## Test two different starts

In our local browser check, a module-only declaration left `window.openSearch` undefined. Assigning it to the window made the same invocation navigate to `/search`. That verifies the connection between the two snippets.

On the installed app, try the shortcut after closing the app and again with another screen already open. If only the first attempt fails, inspect when the shared script loads. If both fail, check the function name and capitalization against the editor entry. Repeat signed out to confirm the shortcut respects the normal login path.
