---
title: "Lovable to Claude Code: A CLAUDE.md for Mobile Apps"
seoTitle: "Lovable to Claude Code: A CLAUDE.md for Mobile Apps"
seoDescription: "Move your Lovable mobile app instructions into CLAUDE.md. Keep Despia calls, browser behavior and release checks consistent when you switch to Claude Code."
datePublished: 2025-11-13T08:40:34.666Z
cuid: cmhx6ii5m000002ky6ulw2blg
slug: the-secret-to-building-app-store-ready-mobile-apps-with-lovable-despia
cover: https://cdn.hashnode.com/uploads/gql/67f0239ff4f5a0b7b4a852c4/bbc217dc-7bd0-4cbc-8a53-63d5bf19093a.png
ogImage: https://cdn.hashnode.com/uploads/gql/67f0239ff4f5a0b7b4a852c4/bbc217dc-7bd0-4cbc-8a53-63d5bf19093a.png
tags: ios, android, lovable, lovable-ai, lovabledev

---

If you’re moving a Lovable mobile app to Claude Code, the code is only part of what you need. Your team may also know that the checkout button has a different job on an iPhone, or that changing a return URL breaks sign-in for customers with an older build. Where will the next developer find those decisions?

Keep the published URL in [Despia](https://despia.com/?utm_source=despia_blog&utm_medium=referral&utm_campaign=the-secret-to-building-app-store-ready-mobile-apps-with-lovable-despia&utm_content=home_1) stable while you move development to Claude Code. Start by proving which branch deploys to that URL. A working local preview alone cannot tell you what an existing customer will open.

Put the verified ones in the project. Start with a short `CLAUDE.md` that points to the code and tells Claude Code how to check a change. Keep account credentials and signing material out of it.

Choose the release instructions for the project you’re handing over, either a [Lovable deployment](https://blog.despia.com/turn-a-lovable-web-app-into-a-mobile-app) or a [web app you deploy with Claude Code](https://blog.despia.com/publish-claude-code-web-app-ios-android).

## What should I take out of my old Lovable prompt?

Open the published web app and the version installed on a phone. Pick one action that behaves differently between them. Find its implementation in the repository before writing instructions about it.

| What you remember | What to verify in the project |
| --- | --- |
| “We use native login.” | Which button starts it, which URL receives the return and where the signed-in session is restored. |
| “We already added Despia.” | Which package or script loads the SDK and which client file calls it. |
| “This feature works on mobile.” | Which iOS and Android builds you tested and what the web page does when the feature is unavailable. |

If your source is still in Lovable, use [Lovable’s GitHub sync](https://docs.lovable.dev/integrations/github) and follow the [repository and hosting walkthrough](https://blog.despia.com/move-off-lovable). This guide covers the instructions to keep alongside that code.

## A CLAUDE.md you can copy into a Despia project

Use this example for a hosted web app packaged with Despia. A separate Expo project needs its own instructions. If the repository already has project rules, merge the relevant lines after checking for conflicts. Replace the bracketed values with verified paths and commands.

```text
# Mobile release checks

Read https://setup.despia.com/platform-support/claude-code before proposing release changes.
This web project serves browsers and installed Despia apps.
Start with [client entry file] and [the screen being edited].
The existing Despia SDK integration lives in [file path].

Before editing
- Trace the user action from tap to saved result.
- Identify the browser behavior and the installed app behavior.
- Flag any change to login callbacks, billing or the production host.

During the change
- Reuse the existing SDK import and documented Despia command.
- Keep the browser path usable when a native command is absent.
- Keep optional device feedback separate from the saved result.

Before handing back
- Run [project test command] and [production build command].
- Report which tests ran and which still require a phone.
- List any native build settings the change depends on.
```

In an NPM project that already imports `despia-native`, point to that import. If the project loads the SDK through a script, document that instead. The instructions themselves don’t install a dependency or enable a native feature.

## How do I check whether Claude Code read the file?

Start Claude Code in the project and run `/memory` to inspect the loaded instructions. Check [Anthropic’s project memory documentation](https://code.claude.com/docs/en/memory) if the file is missing. If you also use Codex, check the existing `AGENTS.md` before copying shared rules. Confirm which files your tools load so two versions of a billing rule don’t drift apart.

Ask for a read-only review before handing over the first edit.

> Read https://setup.despia.com/platform-support/claude-code first. Separate facts you can verify in the repository from the mobile release settings that I need to supply. Find the existing Save button. Show the source file, the condition that means a save succeeded, and what a browser user sees. Identify any Despia call on that path. Tell me how you would test an older installed build. Don’t change any files.

Compare the response with the source. If the assistant points to a button click but can’t find the successful save, fix the instructions before asking it to add feedback. A failed request should never feel like a successful save.

Do you also open the exported project in Cursor or Codex? Keep the shared mobile requirements in one place. If your project already has a CLAUDE.md, check which instructions Claude Code loads before moving anything. This [cross-tool setup and Git check](https://blog.despia.com/agents-md-mobile-app-claude-code-cursor-codex) catches an easy mistake where the import reaches your teammate but the file it points to stays on your laptop.

## What belongs in the release checklist?

Have someone open the same test account in a browser and on a phone. Save a change, then reload the record on the other device. Repeat with a failed save. Verify both the stored value and what each screen told the customer.

Use the [mixed-version release test](https://blog.despia.com/lovable-to-ios-and-android-app-ship-it-native) for the exact SDK check. When the web change is ready, follow [Despia’s Claude Code setup](https://setup.despia.com/platform-support/claude-code) and [test the installed mobile app with Despia](https://despia.com/?utm_source=despia_blog&utm_medium=referral&utm_campaign=the-secret-to-building-app-store-ready-mobile-apps-with-lovable-despia&utm_content=home_2).

If the move also involves rewriting the mobile interface, [compare keeping the Lovable WebView with a React Native rebuild](https://blog.despia.com/convert-lovable-to-a-native-app-wrapper-or-rebuild) before you estimate the work.