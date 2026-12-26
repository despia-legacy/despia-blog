---
title: "Fix Dark Mode and Status Bar Colors in a React Mobile App"
seoTitle: "Fix Dark Mode and Status Bar Colors in a React Mobile App"
seoDescription: "Fix dark mode in a React mobile app with Despia. Match the status bar to your page, remove double padding and check both color schemes before release."
datePublished: 2026-12-26T19:23:29.600Z
cuid: cmy4t4uru000002nv9gssdvbq
slug: react-mobile-app-dark-mode-status-bar
cover: https://cdn.hashnode.com/uploads/gql/67f0239ff4f5a0b7b4a852c4/3da304cd-93e0-4dfc-8ea4-a0ae5f7f4b0e.png
ogImage: https://cdn.hashnode.com/uploads/gql/67f0239ff4f5a0b7b4a852c4/3da304cd-93e0-4dfc-8ea4-a0ae5f7f4b0e.png
tags: css, react, mobile-development

---

Does your React app switch to dark mode while the clock and battery disappear against the new background? The clock sits outside your React component tree. If only the card in the middle of the screen changes color, the area under the status bar can keep the previous theme.

You can handle automatic appearance with CSS and the [Despia status bar settings](https://setup.despia.com/native-features/light-and-dark-mode). No additional React state or SDK call is needed for a theme that follows the phone.

## Decide who adds the top padding

For a layout that draws behind the status bar, open **App > Settings > Status Bar** in [Despia](https://despia.com/). Enable **Fullscreen Mode** and disable **Auto-Inject Safe Area** for the example below. Set light mode status bar text to black and dark mode text to white. Install a fresh build with those settings.

The CSS now owns the inset. Check your existing header for another use of `env(safe-area-inset-top)` or a hardcoded spacer before adding it.

## Put the theme in the global stylesheet

Place this in the stylesheet imported by your React entry point. Keep it outside any component-specific selector.

```text
:root {
  color-scheme: light;
  --page: #ffffff;
  --ink: #151515;
  background: var(--page);
  color: var(--ink);
}
@media (prefers-color-scheme: dark) {
  :root {
    color-scheme: dark;
    --page: #151515;
    --ink: #ffffff;
  }
}
body {
  margin: 0;
  padding-top: var(--safe-area-top, 0px);
}
```

If the first screen has a fixed header, it may need to own that padding instead of the body. Choose one place. Check the bottom controls separately with the [WebView safe area test](https://blog.despia.com/webview-safe-area-bottom-bar-cursor-codex).

## Separate a CSS failure from a native one

We emulated light and dark preferences in Chromium with a simulated 24px top inset. The root background changed from white to dark gray. The body’s top padding stayed at 24px in both modes. That test catches a disappearing inset during the theme switch.

On a phone, change the system appearance while the app is visible. Check the clock above a plain screen and again above a full-width image. If your app has its own manual theme switch, follow Despia’s guidance on updating status bar text after the visual transition finishes. The automatic CSS example assumes the system controls the theme.
