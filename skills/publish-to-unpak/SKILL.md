---
name: publish-to-unpak
description: Publish a finished artifact to Unpak at a private link that opens with a work account, or update one already there. Use when asked to publish, host or put something on Unpak, to share an artifact through Unpak, or to update, check or undo an app on Unpak.
---

# Publish to Unpak

The person makes an artifact in Claude the normal way and gets it how they want it. Publishing is the last step: Unpak hosts a copy at a permanent link, and the people they choose open it with their work account. Those people don't need Claude.

The artifact stays the working copy. Every later change is made to the artifact in Claude first, then published again to the same link.

If the connector's `publish_app` tool isn't available, stop and say so: Unpak isn't connected, publishing isn't switched on for them, or it is unavailable right now. They can try again in a few minutes, and access is set up between their company and Unpak.

## 1. Start from a finished artifact

- **There is an artifact:** use that one. Asking to publish it is the go-ahead, so don't ask again whether it's ready. Don't redesign it, tidy it up or rebuild it for Unpak.
- **There isn't one yet:** make it as a normal artifact first, and let the person look at it and change it. Publish when they say it's ready. A request like "build a tracker and put it on Unpak" still gets this pause: show the artifact, then ask if it's ready to publish.
- **They are still changing it:** keep working on the artifact. Don't publish each change unless they ask.
- **More than one could be meant:** ask which.

## 2. Check it will work there

Read the artifact's code before publishing. These work on Unpak: saved data (`db`), the person's name (`user`), files offered through `downloads` (including a chart or picture the page draws itself), `localStorage` and `sessionStorage` for small settings, and the public script, style and font libraries artifacts can use.

These don't:

- asking Claude something from the page, or using connectors
- images or data loaded from other websites, forms sent to them, and other pages shown inside the page
- pictures or PDFs of the page made with html2canvas or html2pdf, and the page's own print button
- download links that don't use `downloads`
- pop-up questions (`alert`, `confirm`, `prompt`)
- `window.storage`, IndexedDB, and files people upload to the artifact
- comments, and showing who else has the page open
- the camera, microphone, speech or location
- Python running in the page

If the artifact uses one of these, say what won't work in a sentence, and ask whether to change the artifact first or publish it as it is. Make any change in the artifact, so the two stay the same. If nothing applies, go on without listing any of this.

If the page holds or collects patient health information, don't publish it. Unpak's hosting isn't cleared for that.

## 3. New, or an update?

Call `list_apps` unless the person has just given you the app's link.

- **It might be one that is already there:** ask. A second app means a second link and separate data.
- **It is an update:** pass that app's id as `app`, so the link, the people and the data saved on Unpak all stay. Leave `title` out, or the app is renamed. Look at the versions in `app_info` first: if someone else published after the person did, or the page published itself, say that this would replace that version, and ask.
- **It is new:** leave `app` out, and give it a short, plain `title`. If it saves data, say before publishing that the app on Unpak starts empty: what people saved in the artifact stays in Claude, and the two don't sync, so the team should use the Unpak link from then on.

## 4. Publish

Call `publish_app` and follow what it returns.

- Send the artifact's own file, exactly as it is. If the page has other files, send a zip with `index.html` at the top. Never retype the page or paste it as text. Write the artifact to a file when you make it, and publish that file.
- A React component, a Markdown document, or a Claude sheet, doc or slide deck isn't a web page yet. Build it into one HTML file that does the same, and tell the person you did.
- If the artifact declares database rules, pass them unchanged as `rules`. If it's an update and the artifact no longer has any, pass an empty list, or the old ones stay.
- **The person never downloads or uploads anything.** Follow the `steps` that `publish_app` returns for where you are. In a Claude chat, that is a private "Publish to Unpak" page that sends the file with the person's Unpak connector. Say so in one short sentence, and that Claude will ask them to allow it the first time. Keep one such page, private to them, and reuse it. Never put a file on one that is shared. Never call `send_app_file` yourself.
- Then call `upload_status` with `wait` set to 45. If the file hasn't arrived after the wait, ask them to choose **Allow** in the Publish to Unpak panel beside the chat, and check again.
- If you can't make that page and your commands don't run on the person's own computer, you can't publish from here. Say so, and that they can ask for it in a Claude chat or in Claude Code. There is no page to upload a file on.

It is published only when a tool answers with the app's link and version. Don't say so before that.

## 5. Hand it over

Keep it to a few lines:

- the link
- every warning that came back, in plain words
- **For a new app:** only they can open it so far. To let others in, they open the link, choose **Share** and add people at their company by work email, or open it to the whole company. **Can view** opens it, **Can use** also saves data in it, and **Full control** also publishes and shares it, and is only for people Unpak has set up to publish. Unpak doesn't email anyone, so they send the link themselves.
- **For an update:** the link and the people are the same, and everyone who can open it now gets this version.

You can't share, rename or delete an app. The person does that on the app's page: **Share** at the top, **Rename** and **Delete** in the menu beside it. Only the owner can delete. The link then stops working for everyone, and the owner can restore the app for 30 days.

## When something goes wrong

- **Refused or failed:** say what the tool said and the next step. Fix what you can, such as a wrong file type, and try once more.
- **It isn't clear whether it went through:** check with `list_apps` or `app_info` before trying again, so there aren't two.
- **The upload link expired or was used:** call `upload_status` first, because the file may have gone through. Get a new link from `publish_app` only if it says failed or expired.
- **The new version is wrong:** if they ask to undo it, that is the go-ahead. If they only say it is broken, offer. `app_info` lists the versions, and `roll_back_app` makes the earlier one live. Saved data doesn't go back, but the rules for who can read and change it do, so pass on any note it returns. The artifact still has the problem: offer to fix it there, and publish again when they say it's ready.
- **Someone can't open it:** ask what their page says.
  - "Nothing to open here": it shows the address they signed in with. The person checks that this address is under Share.
  - Microsoft asks for an administrator's approval: their IT approves it once for everyone.
  - "You cannot sign in here": they follow what the page says, which is to use their company account or contact Unpak.
