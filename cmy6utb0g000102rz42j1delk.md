---
title: "Add Native Age Checks With Claude Code and Despia MCP"
seoTitle: "Add Native Age Checks With Claude Code and Despia MCP"
seoDescription: "Use Claude Code with Despia MCP to add Apple and Google age signals to your web app, render the result and test a delayed response on a real phone."
datePublished: 2026-12-28T05:46:02.362Z
cuid: cmy6utb0g000102rz42j1delk
slug: claude-code-despia-mcp-age-assurance
cover: https://cdn.hashnode.com/uploads/gql/67f0239ff4f5a0b7b4a852c4/dbf22672-1bd0-4af5-bd99-c7d3d622f2a8.png
ogImage: https://cdn.hashnode.com/uploads/gql/67f0239ff4f5a0b7b4a852c4/dbf22672-1bd0-4af5-bd99-c7d3d622f2a8.png
tags: javascript, ios, android

---

If you built a web app with Claude Code, you can add an age check to the account screen without writing a Swift or Kotlin bridge. [Despia](https://despia.com/) supplies the native provider in the installed build. Claude Code can use Despia’s documentation through MCP to implement the JavaScript side in your project.

When Claude Code has wired up the request, [build the hosted web app for the App Store and Google Play](https://blog.despia.com/convert-your-web-app-to-ios-and-android-apps) with Despia.

## Set up the app Claude Code will work on

Publish your web project and open the account URL on a phone. In Despia enter the stable HTTPS launch address under **Dynamic App Store Source**, then enable **App → Addons → Age Assurance**. For Apple, enable Declared Age Range and regenerate the signing profile. For Google, configure the age boundaries in Play Console. Create a new native build after the [provider setup](https://setup.despia.com/native-features/age-assurance).

Next, give Claude Code access to the [Despia documentation](https://setup.despia.com/mcp-server). The connector can find the right commands. Your phone runs them.

## Connect the documentation in Claude Code

From your project directory, use [Claude Code’s HTTP MCP commands](https://code.claude.com/docs/en/mcp).

```bash
claude mcp add --transport http despia-docs https://setup.despia.com/mcp
claude mcp get despia-docs
```

If the name already exists, inspect its URL before adding another entry. Start Claude Code and check the connection with `/mcp`. The connector provides documentation. It has no role in signing the app or showing a consent sheet.

Ask Claude Code to identify the right files, then give it the working example below.

> Read https://setup.despia.com/native-features/age-assurance first. If the MCP connection is unavailable, use the public reference directly and say which provider fields you verified. Look up Age Assurance using despia-docs. Cite the page and quote only the command names. Find each age-related SDK call in this project. For each one, tell me if it prompts, where the result arrives and what happens if no one responds for 45 seconds. Flag undocumented methods. Do not read account records or change files.

## Add the age button to your existing page

In a test project run `npm install despia-native`. Put `<button id="ask" disabled>Run timing test</button><output id="timer">Unavailable</output>` on the top-level page. Load the following as a client module after the markup.

```js
import despia from 'despia-native'

const timer = document.querySelector('#timer')
const ask = document.querySelector('#ask')
let started = 0
let id = null

window.onAgeAssuranceResult = v => {
  if (!id || v?.requestId !== id) return
  const seconds = Math.round((performance.now() - started) / 1000)
  const gate = v.ok === true && v.status === 'shared'
    ? v.gates?.['18'] : null
  const label = gate === true ? 'Meets 18' :
    gate === false ? 'Below 18' :
    v.status === 'declined' ? 'Sharing declined' : 'Unknown'
  timer.textContent = label + ' after ' + seconds + 's'
  id = null
  ask.disabled = false
}

if (despia.ageAssuranceAvailable === true) {
  ask.disabled = false
  timer.textContent = 'Ready'
  ask.onclick = () => {
    id = crypto.randomUUID()
    started = performance.now()
    ask.disabled = true
    timer.textContent = 'Waiting for the system'
    despia('ageassurance://check?id=' + id + '&gates=18')
  }
}
```

Use a test account that still gets a prompt. If the provider answers immediately, you haven’t exercised the delay.

Leave the sheet open for roughly 45 seconds before answering. An illustrative display is **Sharing declined after 46s**. That confirms delivery even though no range was shared. A timing label is enough for this audit. Keep real verdicts and personal information out of the Claude Code session.

## Compare the proposed calls with the reference

| Task | Documented command | What to review |
| --- | --- | --- |
| Ask for a range | `ageassurance://check` | Register `window.onAgeAssuranceResult` first. |
| Read the retained result | `ageassurance://last` | Check session ownership before using a cached answer. |
| Offer Play verification | `ageassurance://resolve` | Require feature support and an appropriate pending status. |
| Clear on logout | `ageassurance://forget` | Clear the screen and retire any pending request too. |

The [SDK reference](https://setup.despia.com/native-features/age-assurance) documents a 30-second limit on its watched-value helper. A prompt can stay open longer. Use a callback for the interactive request.

## Verify the screen before sending it to reviewers

Use a separate test account and open the published page on your installed app. If a shared response has `{"ok":true,"status":"shared","gates":{"18":false}}`, the label should start with **Below 18**. With a declined reply it should start with **Sharing declined**. These abbreviated examples omit the request ID you receive at runtime.

Ask Claude Code to remove the timing suffix before release and keep the result handling. Ship the frontend from your repository, then use [Despia](https://despia.com/) to distribute the configured builds through TestFlight and Google Play internal testing. Confirm each store build reaches the same screen before submitting it.
