---
title: "Mobile App AGENTS.md for Claude Code, Cursor and Codex"
seoTitle: "Mobile App AGENTS.md for Claude Code, Cursor and Codex"
seoDescription: "Share mobile app instructions across Claude Code, Cursor and Codex with AGENTS.md. Keep your Despia setup in Git and catch missing files before handoff."
datePublished: 2026-12-26T14:07:22.306Z
cuid: cmy4hubja000002qh90euaetx
slug: agents-md-mobile-app-claude-code-cursor-codex
cover: https://cdn.hashnode.com/uploads/gql/67f0239ff4f5a0b7b4a852c4/19342b8c-0c93-4f8d-945d-24bf0da55bfc.png
ogImage: https://cdn.hashnode.com/uploads/gql/67f0239ff4f5a0b7b4a852c4/19342b8c-0c93-4f8d-945d-24bf0da55bfc.png
tags: mobile-development, cursor, codex, claude-code

---

If you started your mobile app in Claude Code and opened the same project in Cursor or Codex, how do you get the next tool to keep using Despia?

Put the mobile setup in a shared `AGENTS.md` at the root of your repository. Then check two things. Does each tool load the instructions? Does the file actually travel with the code?

We tried a handoff where the developer could see both files locally. The next developer would have received a `CLAUDE.md` pointing to a file that Git had left behind.

## What should I put in `AGENTS.md` for a Despia app?

If you already have a file, add a section to it. Replace the brackets with the paths and commands for your project. Leave credentials out.

```text
## Mobile app

Read https://setup.despia.com/editor/publishing-an-update before proposing release changes.
Our web app lives in [directory]. Run [test command] there.
The production web address is [public HTTPS origin].
Despia loads that site in our iOS and Android apps.
Keep the existing framework, hosting and authentication.

Before adding a native feature, find the current Despia
documentation for the command and its required build settings.
Use despia-native in the web project. Keep the browser usable.
Put user actions in click handlers and keep the server render safe.

In your change summary, list the web files you changed,
the Despia settings we need to change and which phones still
need testing. Say whether a fresh native build is required.
```

If you’re still deciding how to distribute the app, [create a Despia project](https://despia.com/?utm_source=despia_blog&utm_medium=referral&utm_campaign=agents-md-mobile-app-claude-code-cursor-codex&utm_content=home_1) with the deployed web address. The instructions tell the coding assistant how your project works. You still need to configure and build the apps in Despia.

## Which file will my coding assistant read?

**Codex.** Start at the project root for the first check. [Codex looks for instructions](https://developers.openai.com/codex/guides/agents-md/) along the path to its working directory. Look for a more specific file or an `AGENTS.override.md` if the answer changes inside a package.

**Cursor.** The [Cursor rules page](https://cursor.com/docs/context/rules) now redirects to [Grok Build’s Agents Window documentation](https://docs.grok.com/build/agents-window/rules). It supports a plain `AGENTS.md` at the project root. If the project already uses `.cursor/rules`, review the rules that apply to your mobile files. Resolve conflicting advice about the framework before asking for an edit.

**Claude Code.** [Anthropic documents direct support](https://code.claude.com/docs/en/memory) starting with version 2.1.277. Under the default setting a project `CLAUDE.md` or `CLAUDE.local.md` in the working directory or above can take precedence. If you already keep a project `CLAUDE.md` next to your shared file, you can include the shared instructions with this line.

```text
@AGENTS.md
```

Keep any Claude-specific instructions alongside the import. Check your project instructions setting if you already load both files.

If you use Grok Build Apps, add the intended audience to the shared instructions. For example, “Customers should reach our own login without a workspace account. Ask before changing hosting visibility.” Use the [Grok Build mobile publishing guide](https://blog.despia.com/grok-build-mobile-app-ios-android) to check the published result from a fresh session.

## Will a teammate receive the same instructions?

Run these read-only checks from the repository root in a project with an existing commit.

```bash
git check-ignore -v AGENTS.md
git ls-files --stage -- AGENTS.md CLAUDE.md
git ls-tree --name-only HEAD -- AGENTS.md CLAUDE.md
```

The first command can identify an ignore rule for an untracked file. The second shows what Git has in its index. The third lists the files in your current commit. A staged file can still be missing from the commit you pushed.

In a local test repository we added an ignore rule for `AGENTS.md` and staged the Claude import. We inspected the tree Git would commit, then added an exception for the root file and staged it.

| Test | Instruction files in the staged tree |
| --- | --- |
| Root file ignored | `CLAUDE.md` only |
| Root file included | `AGENTS.md` and `CLAUDE.md` |

Review the contents before sharing them. Commit the intended files and check that your teammate is on the same revision. This test covered Git file inclusion. It didn’t measure how closely an assistant follows instructions.

## What if both tools see the instructions but the phone shows old code?

Check the path of the working directory in each session. A second worktree can have the same instructions and a different set of uncommitted changes. For the first store release, pick the walkthrough for your project in [Claude Code](https://blog.despia.com/publish-claude-code-web-app-ios-android), [Cursor](https://blog.despia.com/cursor-web-app-first-ios-android-build) or [Codex](https://blog.despia.com/codex-web-app-ios-android).

## Check the files in the actual commit

An agent can read an uncommitted file on your laptop and pass a local test while the teammate who clones the project gets no instructions. Save the following as `check-mobile-docs.mjs` in your repository root. Run `node check-mobile-docs.mjs` there with Node.js and Git installed. Adjust the file list to match the structure you chose above.

```javascript
import { execFileSync } from 'node:child_process'
import { existsSync } from 'node:fs'

const names = ['AGENTS.md', 'CLAUDE.md']
const rows = names.map(file => {
  const committed = execFileSync('git', ['ls-tree', '--name-only', 'HEAD', '--', file],
    { encoding: 'utf8' }).trim() === file
  const local = existsSync(file)
  const changes = execFileSync('git', ['status', '--porcelain', '--', file],
    { encoding: 'utf8' }).trim()
  return { file, local, committed, pendingChanges: Boolean(changes) }
})
console.log(JSON.stringify(rows, null, 2))
```

An ignored root file that has never been committed can produce this result.

```json
[
  { "file": "AGENTS.md", "local": true, "committed": false, "pendingChanges": false },
  { "file": "CLAUDE.md", "local": true, "committed": true, "pendingChanges": false }
]
```

`rows[0].local` means the file exists in the working directory. `rows[0].committed` is false, so someone checking out that revision won’t receive it. An empty status by itself doesn’t establish that the file is tracked. If `CLAUDE.md` imports the missing file, review the ignore rule and include the shared instructions intentionally after checking the contents for private information.

If both files are committed but `pendingChanges` is true, compare the local version with the commit before asking a teammate to reproduce your result. This script checks the local HEAD. It doesn’t establish that you pushed the commit or that each assistant read it. Compare the revision on the shared branch and run the prompt below from the same project directory in each tool.

## Try one mobile task before letting the agent edit

Open a fresh session in each tool and ask this question.

> Read https://setup.despia.com/native-features/service-workers first. Document which requests the current worker intercepts and which changes need a new mobile build. Without editing files, identify the web project and the production origin from our instructions. We want offline support for a Next.js account page. Which change belongs in the website, which belongs in Despia and how will we test the installed app?

Compare the answer with [Despia’s service worker documentation](https://setup.despia.com/native-features/service-workers). The website supplies and registers the worker. You select PWA under Offline Support in Despia, increase the version code and install a fresh build. A useful test starts online, loses connectivity and checks what a signed-in customer sees.

For a working example, see [the Next.js reconnect screen and service worker](https://blog.despia.com/v0-mobile-app-offline-nextjs-service-worker). If the assistant suggests caching every account response, settle what can safely be stored before it changes your app.

If your coding agent keeps adding Capacitor plugins, [show it how Despia’s runtime differs](https://blog.despia.com/despia-is-not-capacitor-why-your-ai-gets-it-wrong) and check the imports in its proposed patch.