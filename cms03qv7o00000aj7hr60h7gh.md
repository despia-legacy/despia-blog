---
title: "Despia MCP Setup for Codex, Claude Code and Grok Build"
seoTitle: "Despia MCP Setup for Codex, Claude Code and Grok Build"
seoDescription: "Connect Despia MCP to Codex, Claude Code, Grok Build or VS Code. Copy the right configuration and verify a documentation lookup before editing your app."
datePublished: 2026-07-25T08:23:27.895Z
cuid: cms03qv7o00000aj7hr60h7gh
slug: despia-mcp-server-stop-burning-credits-on-bad-code
cover: https://cdn.hashnode.com/uploads/gql/67f0239ff4f5a0b7b4a852c4/ef5c66f7-880c-40a3-a957-b6a016e0c8fc.png
ogImage: https://cdn.hashnode.com/uploads/gql/67f0239ff4f5a0b7b4a852c4/ef5c66f7-880c-40a3-a957-b6a016e0c8fc.png
tags: reactjs, vue, cursor, mcp, claude-code

---

If you’ve asked Claude Code, Codex or Grok Build to add a native feature to your web app, how do you check that the code it suggests will work in Despia?

Connect the [Despia MCP server](https://setup.despia.com/mcp-server) and ask the assistant to look up the feature before editing your project. You can check the setup with one question about offline support before you spend time building an iOS or Android app.

The documentation server is available at this address.

```text
https://setup.despia.com/mcp
```

The assistant can use it to look up an SDK command, a callback or a required setting. You still need to configure your project in [Despia](https://despia.com/?utm_source=despia_blog&utm_medium=referral&utm_campaign=despia-mcp-server-stop-burning-credits-on-bad-code&utm_content=home_1) and install a build that supports the feature.

Once the agent can read the docs, follow the [Claude Code](https://blog.despia.com/publish-claude-code-web-app-ios-android) or [Codex](https://blog.despia.com/codex-web-app-ios-android) walkthrough to take the hosted app through both store submissions.

## How do I connect Despia to my coding assistant?

Choose the section for the tool where you write code. If you have other MCP servers configured, merge the Despia entry into the existing configuration. Keep your other entries intact.

### Codex

For [Codex MCP configuration](https://developers.openai.com/codex/mcp/), add this table to your user config.toml in the Codex home directory. If there’s already a table for Despia, update that entry.

```text
[mcp_servers.despia]
url = "https://setup.despia.com/mcp"
```

Start a new session and check that Despia appears in the MCP list. If you switch repositories frequently, keep the [mobile app instructions for each project](https://blog.despia.com/agents-md-mobile-app-claude-code-cursor-codex) with its code.

### Claude Code

From your project directory, use the [Claude Code MCP command](https://code.claude.com/docs/en/mcp) for a remote HTTP server.

```bash
claude mcp add --transport http despia https://setup.despia.com/mcp
claude mcp get despia
```

Check the server name and URL in the result. If you already see an entry with that name, inspect it before adding another.

### Grok Build and Cursor projects

For the [Grok Build Agents Window](https://docs.grok.com/build/agents-window/mcp), use `.cursor/mcp.json` in your project. This example connects directly over HTTP.

```json
{
  "mcpServers": {
    "despia": {
      "url": "https://setup.despia.com/mcp"
    }
  }
}
```

If the lookup works in your editor and fails in a hosted cloud agent, check the servers configured for that cloud environment. The hosted agent doesn’t read the global configuration from your laptop.

A successful lookup confirms that the agent can read documentation. Access to your hosted product is configured separately. If a tester reaches a workspace login before your own welcome screen, [check which Grok Build URL to use in Despia](https://blog.despia.com/grok-build-mobile-app-ios-android) before changing the MCP connection.

### VS Code

In [VS Code](https://code.visualstudio.com/docs/copilot/customization/mcp-servers), the workspace file is `.vscode/mcp.json`. Notice the top-level key is `servers`. If you copied the preceding configuration into VS Code, start here.

```json
{
  "servers": {
    "despia": {
      "type": "http",
      "url": "https://setup.despia.com/mcp"
    }
  }
}
```

### Claude Desktop and Windsurf

The Despia setup guide also documents a local adapter for clients configured to start a command. This option requires Node.js and NPM. Review the package before allowing it to run.

```json
{
  "mcpServers": {
    "despia": {
      "command": "npx",
      "args": ["-y", "mcp-remote", "https://setup.despia.com/mcp"]
    }
  }
}
```

Use the Claude Desktop configuration file or Windsurf’s MCP server settings. Reopen the client after saving.

### Lovable, Base44 and Bolt

In Lovable, open Connectors, choose **Add custom** and select **MCP server**. Paste the Despia URL and choose **No authentication**. Follow the [Lovable lookup walkthrough](https://setup.despia.com/lovable/connect-mcp) to verify the response.

In [Base44 integrations](https://docs.base44.com/Integrations/Using-integrations), look for custom MCP servers. In Bolt, check the connectors available to your project. Where you can add a remote MCP server, enter the same URL, enable the connection for your project and run the test below. You don’t need to send private app credentials to search the public documentation.

If the builder doesn’t offer a custom connection, give the assistant the specific feature page from [Despia’s documentation](https://setup.despia.com/) and ask it to explain the prerequisites first.

## How can I tell whether the agent used the documentation?

We requested the tool list directly from Despia’s public endpoint. It returned `search_despia_documentation`. We called that tool with the query `PWA service worker offline support rebuild`. The first result linked to the [offline support settings](https://setup.despia.com/native-features/service-workers#enable-offline-support-in-the-despia-editor).

Try this in your coding assistant before making any changes.

> Use the Despia MCP documentation search. Check <https://setup.despia.com/native-features/service-workers> and <https://setup.despia.com/editor/publishing-an-update>. Find the editor setting for a website that already registers a service worker. Return the source link, the setting and the steps needed to test it in an installed app. Leave the code unchanged.

Look for a search call in the tool history. Compare the answer with the source. It should direct you to **App > Settings > Offline Support**, select **PWA**, increase the version code and install a fresh build. Your website still supplies the worker.

Our check verified the public endpoint and its response. Each client needs its own connection check. A plausible answer alone doesn’t prove a lookup happened.

## What should I check in the generated code?

Say you want a success vibration after a customer saves a record. Install the SDK with `npm install despia-native` and import it in your client module.

```javascript
import despia from 'despia-native'
```

In the existing save handler, after the server confirms the save, the [haptic feedback example](https://blog.despia.com/react-mobile-app-haptics-cursor-codex) uses a direct call like this on supported builds.

```javascript
const isDespia = navigator.userAgent.toLowerCase().includes('despia')
if (isDespia) despia('successhaptic://')
```

Keep the visible success message for browser users. If the suggested code introduces a second native framework just to vibrate the phone, ask the assistant which documented requirement led to that change. Check that a failed save never reaches the success command.

A lookup can add context to a request. To judge whether it saves your team credits, compare the total prompts, corrections and test builds required to get a working feature. The final check is still a successful save and a failed save on the installed app.

Try the same workflow on the Save action. Ask the agent to link the exact [haptic feedback command](https://setup.despia.com/native-features/haptic-feedback) to the successful response from your server. Tap Save with an invalid field first. Only a corrected, accepted submission should reach the native call. If the agent put it on the button’s initial click, move it into the success branch.
