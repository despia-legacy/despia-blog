---
title: "How to Turn a Codex Web App Into an iOS and Android App"
seoTitle: "How to Turn a Codex Web App Into an iOS and Android App"
seoDescription: "Turn a Codex web app into an iOS and Android app with Despia. Verify your Git worktree, deploy the right version and test native feedback on your phone."
datePublished: 2026-12-26T18:14:27.718Z
cuid: cmy4qo2vj000102rigett0bbl
slug: codex-web-app-ios-android
cover: https://cdn.hashnode.com/uploads/gql/67f0239ff4f5a0b7b4a852c4/972cb76b-6dce-4020-8da0-a5d91f86ac4e.png
ogImage: https://cdn.hashnode.com/uploads/gql/67f0239ff4f5a0b7b4a852c4/972cb76b-6dce-4020-8da0-a5d91f86ac4e.png
tags: git, mobile-development, vercel, codex

---

If you’ve built a web app with Codex, how do you get the version you’re looking at onto an iPhone or Android phone?

Deploy your web app to a stable HTTPS address, [connect that address to Despia](https://despia.com/) and build the iOS and Android apps. You can keep your web interface and backend. The part worth checking first is whether your live address actually serves the changes Codex just made.

In our local test, two copies of a project had the same Git commit ID. One showed **Mobile A** and the other showed **Mobile B**. Here’s how to catch that difference before you send a build to testers.

## Which version did Codex edit?

If you used a [Codex worktree](https://developers.openai.com/codex/app/worktrees/), the files in that session can differ from the ones open in your usual editor. Ask Codex to check the project before making another change.

> Show me the working directory, current branch or detached HEAD, short commit ID and any changed files. Identify which folder contains the web app and which command builds it. Tell me what evidence you have that this revision is deployed. Leave the files unchanged.

Run the same checks from your own terminal in the folder you normally deploy.

```bash
git worktree list
git status --short --branch
git rev-parse --short HEAD
```

Compare the directory names first. Then check the changed files. A commit ID describes committed work. The page running in a development server can also include edits you haven’t committed.

## Why does the preview look newer than the app?

We created a local Git repository with one HTML page, opened a second worktree on a feature branch and changed a visible label. We checked both files after each step.

| Step | Main worktree | Feature worktree | Same commit ID? |
| --- | --- | --- | --- |
| Edit the label in the feature folder | Mobile A | Mobile B | Yes |
| Commit on the feature branch | Mobile A | Mobile B | No |
| Fast-forward main to that commit | Mobile B | Mobile B | Yes |

This test used Git locally. It stopped before deployment. Even the last row tells you nothing about what your production domain serves.

For a Git-connected Vercel project, review the change and use your normal pull request process. Check [which branch deploys to production](https://vercel.com/docs/deployments/environments) and whether you need to promote the deployment manually. A preview can pass every test while the production domain still points to an earlier release.

Open the production address on a phone. Look for a visible change you can identify, such as a new button label. If you see a Vercel team login, confirm you’re using the intended public deployment. Keep private previews protected.

## How do I build the mobile app in Despia?

1. Create a project and enter the production URL. Choose the route a new customer should see first.
2. Configure the app name, icons and platform identifiers. If you’re updating a published app, check the existing store identifiers before proceeding.
3. For iPhone, follow the [iOS build guide](https://setup.despia.com/deployment/apple-ios/automatic) to connect your Apple developer account and prepare a build for TestFlight.
4. For Android, follow the [Android build guide](https://setup.despia.com/deployment/google-android/automatic) and use the signed Android App Bundle for Google Play testing.

Install the builds and check the same label again. Sign in and finish a task that reads or writes real data in a test account. Seeing the right label confirms which interface you reached. Completing the task checks that the backend works from the phone.

## Can Codex add native features to my web app?

Yes. For a first native interaction, add [success feedback](https://setup.despia.com/native-features/haptic-feedback) to an existing save action. Install the SDK with NPM in the web package you identified earlier.

```bash
npm install despia-native
```

Import it in the client module that handles the save.

```javascript
import despia from 'despia-native'
```

## Wire an actual save action before testing the phone

Ask Codex to find the project’s existing save endpoint and provide a sanitized example of its success and validation responses. Suppose your profile endpoint returns this JSON after committing the new display name.

```json
{ "saved": true, "profile": { "displayName": "Ari" } }
```

Here’s a different application response for an invalid name. The HTTP status for this example is 422.

```json
{ "saved": false, "errors": { "displayName": "Choose a shorter name." } }
```

In the success case, `result.profile.displayName` is the value the server persisted. In the error case, `result.errors?.displayName` is the field-level explanation. Neither one comes from the phone. Despia only handles the tactile feedback after a successful save.

For a plain HTML screen add this form, or use the equivalent controls in your project.

```html
<form id="profile">
  <label>Display name <input name="displayName" required></label>
  <button type="submit">Save name</button>
  <p id="save-status" role="status"></p>
</form>
```

Add the handler to the bundled browser module with your SDK import. Change the endpoint and authentication details to match your existing signed-in API. Retain your project’s normal request protections.

```javascript
const form = document.querySelector('#profile')
const status = document.querySelector('#save-status')
const button = form.querySelector('button')
const field = form.elements.namedItem('displayName')
form.onsubmit = async event => {
  event.preventDefault()
  const displayName = field.value.trim()
  if (!displayName || button.disabled) return
  button.disabled = field.disabled = true
  status.textContent = 'Saving…'
  try {
    const response = await fetch('/api/profile', {
      method: 'PATCH',
      headers: { 'Content-Type': 'application/json' },
      body: JSON.stringify({ displayName })
    })
    const result = await response.json()
    if (!response.ok || result.saved !== true ||
        typeof result.profile?.displayName !== 'string') {
      status.textContent = result.errors?.displayName ?? 'Save not confirmed.'
      return
    }
    field.value = result.profile.displayName
    status.textContent = 'Saved as ' + field.value
  } catch {
    status.textContent = 'Could not confirm the save. Check your profile before retrying.'
    return
  } finally {
    button.disabled = field.disabled = false
  }
  if (/despia/i.test(navigator.userAgent)) despia('successhaptic://')
}
```

Have Codex reproduce both responses with your test framework and check that the validation message leaves the attempted name in the input. Also test a server that returns an HTML error page. Parsing will fail, the user gets a retry message and the native command won’t run. Your backend remains responsible for verifying the account and validating the name.

Keep the visible confirmation for everyone. Deploy the updated web project, then try one successful save and one failed save. Only the successful one should request feedback. On React, you can also [check for duplicate requests before testing on a phone](https://blog.despia.com/react-mobile-app-haptics-cursor-codex).

If you need to reach a screen before the main interface has opened, [connect an app icon shortcut to a global function](https://blog.despia.com/codex-mobile-app-icon-shortcuts). Ask Codex to check that the destination works after a cold start. A menu item can work in an open app and still fail if its handler lives inside a page that hasn’t loaded yet.

## When do I need a new build?

For a hosted app, a label change can reach customers through a web deployment. Adding a native capability that the installed build lacks requires a [new mobile build](https://setup.despia.com/editor/publishing-an-update). Record the web deployment and the installed build number separately. When someone reports an old screen, those two details tell you where to start looking.