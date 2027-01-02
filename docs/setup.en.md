# Set up Flow Send

[English home](../README.md) · [Русский](setup.md) · [Enable 2 GB transfers](large-files.en.md)

## Install or update

1. On Windows 10 or 11 x64 with .NET Framework 4.8, connect Dot to the PC where you want to use Flow Send. Give Dot local computer access in ChatGPT for Windows.
2. Run Install-FlowSend-v3.8.1.exe directly or from the extracted ZIP in your usual Windows account. The EXE has no Windows Authenticode signature. Dot checks a separate release signature during updates. Keep Windows security protections enabled.
3. The installer opens in Russian on Russian Windows and English otherwise. Switch languages at the top. On first use, select **Install**. If the skill is already installed, **Update** keeps your pairing, folders, exclusions, channels and posting history. **Update and configure** also opens settings. To change only the language, reopen the installer, select the language and click Update.
4. If the installer reports unknown changes, keep the current files. Check which local edits are involved before trying again. Do not delete the skill or reset the bot to fix an update.

## 1 · Pair a dedicated bot

1. Click **Open BotFather** to open the verified [@BotFather](https://t.me/BotFather) in Telegram and use `/newbot`. Keep this bot separate from other services. Do not enable a webhook or inline mode.
2. Enter its token in the local window only. Check the box and select **Check bot**. Never send tokens, app keys or sign-in codes to Dot, the bot or anyone else.
3. Check that the username matches the bot you created. Click **Open with draft**. Check the recipient, tap Start if needed and send the generated phrase from your account within ten minutes. If the draft is missing, use **Copy phrase** and paste it. The bot stays silent.
4. Select **Verify ID** on the PC. Review your name, username if set, and numeric ID. You can copy these identifiers. Click your username to view your profile or the bot username to open its chat. Copy buttons work independently. Only the numeric ID is used for access. Confirm only if it is yours. Pairing reads recent bot updates once and sends no files. The bot has no ongoing command listener.

## 2 · Folders & DMs

**All local drives** is on for new users. It applies to ordinary files and FlowFrames after you save. Updates keep existing permissions.

- Use **Exclude** for each private folder. Exclusions apply to the entire subtree for search, previews and delivery. Update paths if you move folders. Copies outside are separate files.
- To allow only a few folders, turn **All local drives** off and choose **Add folder**. Delete a line to remove a rule.
- Set a default FlowFrames folder for “my latest FlowFrames”. This adds it to the allowed folders. Otherwise include a path in your request.
- System locations, other user profiles, credential stores, links, removable media and network drives remain restricted.

## 3 · Channels

Choose **Choose channels**. Select **DMs only** to keep everything private. You can add channels later with **Update and configure**.

To publish, choose **Connect channels**. You must be the channel creator and grant the bot posting rights. Fill in the three fields with your own details.

| Field | Example |
| --- | --- |
| Alias in Dot | My best edits |
| Channel ID | -1001234567890 |
| Public username, if any | @mychannel |

Use a unique 1–64 character alias starting with a letter. English and Russian letters, digits, spaces, underscores and hyphens are allowed. Select **Add channel** for each of up to 12 channels. Use the full alias when talking to Dot. Click the public username in the list or on the review screen to open the channel.

## 4 · Review

Select **Review**. A completed final entry is included automatically. Check the recipient IDs, folders and exclusions. Choose **Back** to edit. This review is local. Ask Dot separately to check posting rights without sending.

FFmpeg is included. To use your own trusted copy, choose **Use Topaz FFmpeg**, **Found FFmpeg** or **Browse**. Select it again if the file changes.

Choose **Save settings**. To keep 50 MB per file in DMs and channels, choose **No** at the optional 2 GB prompt. You can enable large uploads later. DM collections include tags only if requested. Channel posts put tags after the last album.

## Check without sending

Start a new chat and ask “Check Flow Send on this PC in my usual Windows account. Show my version and setup without sending anything.” Check that the version matches your installer. For this release, expect 3.8.1. If Dot cannot verify the profile, check the selected PC and Windows account before entering any credentials again.

Ask “Show my four most recent FlowFrames folders and suggest tags for My best edits. Do not post.” Dot samples up to ten different clips per folder and may inspect more frames from an uncertain clip. The model sees these thumbnails in your session. Check the selection and tags before approving a channel post.

For one request, say “Post the last two SVFI folders to My best edits now without asking again.” Dot still checks the clips, characters and channel. If anything is unclear, it asks first. This does not change confirmation for future requests.

Each channel has its own local record of confirmed posts. It does not import posts from before setup. DMs are separate. If delivery is uncertain, check Telegram before retrying.

## Local data

The skill lives in `%USERPROFILE%\.codex\skills\flow-send`. Pairing, settings, app keys and character cards use Windows DPAPI for your current account. The folder `%LOCALAPPDATA%\FlowSender.Local` may also contain previews, a database and history. Never share that directory. Protect access to your Windows account.

To stop delivery, revoke the token through BotFather. Removing the skill folder leaves local data intact. Removing local data loses the pairing, character cards and posting history.

FlowFrames thumbnails are encrypted for this Windows user. Cached frames can be reused for seven days. Preview cleanup trims the cache to 256 MiB. Ask Dot to clear the FlowFrames cache to remove them without touching character cards or posting history.

## Updates in Dot

From 3.5 or earlier, run Install-FlowSend-v3.8.1.exe once and select Update. From 3.6 onwards, Dot recognizes versioned installers.

- “Check for Flow Send updates” looks up the latest stable GitHub release.
- “Yes, update it” after a suggestion authorizes that exact version. Finish any active transfers first. Dot checks the installed version afterwards.
- “Turn off Flow Send update notifications” disables automatic checks. Ask Dot to turn them on again at any time.

A short separate process checks GitHub after an ordinary command, at most once per day. The request contains no file names, Telegram IDs or credentials. Dot can show the result on your next request. There is no resident service.

Dot verifies the release URL, version, file size, SHA-256 and detached signature in Install-FlowSend-v3.8.1.exe.sig. Manual installation only requires the EXE. The update signature is separate from Windows code signing. If verification fails, leave that copy unopened and review the release page.

## Faster private delivery

Ask “Send any 10 finished FlowFrames clips to my DMs” or “Send four tracks from Music”. For other videos and photos, tell Dot which folder to use. Photos stay original. If you ask for a character or hashtags, Dot checks the selection first. A channel post keeps each character's albums together and puts the tags in a single message after that character's last clip.

## Download in the background

Ask Dot to “Enable automatic Flow Send downloads”. The next scheduled check runs after a command, at most once a day. It downloads the newer stable Windows installer from GitHub after checking the publisher's signature. Ask “Download the latest Flow Send update” for an immediate check, or “Disable automatic Flow Send downloads” to stop background downloads. Installation requires your permission. Dot checks the signature, version and SHA-256 again before launch.

## Trusted recipients

1. Tell Dot “Invite Alex as a trusted recipient.” Give Dot a unique name, a private numeric Telegram ID and a link lifetime. Choose 10 or 15 minutes, one to three days, or another duration between one minute and 72 hours.
2. Share the link privately. When your friend taps **Start**, ask Dot to check it promptly. Dot accepts a fresh Start from the exact account in the last ten minutes. If the event is unavailable, have your friend tap Start again using the same valid link. You can ask Dot to wait while your friend taps.
3. Check the name and ID with your friend before you confirm. Only your approval enables delivery. The invitation expires, trust stays until you remove it. Ask Dot to list or cancel pending invitations. For manual setup, ask Dot to open the window. Without an ID, keep the setup window open for the ten-minute check.
4. Ask Dot to send a PDF, song, episode or clip folder to that name. Dot shows the private recipient and exact selection. Confirm within 15 minutes. A request to send immediately skips the second question for that transfer only. Unclear choices still require your input.

For “all clips of Lucy”, Dot samples folders before sending, including unnamed ones. A small sample may miss a scene. The 60 FPS rule applies only to FlowFrames. If Telegram cannot play a format such as MKV, ask to send it as a file.

Ask Dot to rename or remove a recipient. Removal blocks further requests, including subsequent albums. It cannot recall data already submitted to Telegram. Windows protects recipients separately from the owner pairing. The bot checks the one-time Start only during pairing. It does not answer file requests.


## History and idle preparation

Ask “What did I send Alex yesterday?” or “How many clips arrived?” Windows protects local history, starting with 3.7. If Telegram rejected a transfer, ask “Continue the last transfer.” Check the recipient and remaining files before approving. If a receipt is missing, check the chat first.

For a large folder, ask “Index file names in this folder.” Try “Show my character catalog” or “Check clip quality in this folder.” Visual matches are suggestions that Dot needs to check.

Idle preparation is off by default. Ask “Prepare new clips while my PC is idle” to allow sessions of up to 15 minutes after FlowFrames requests. Flow Send checks one recent clip at a time and pauses for activity, games or rendering. Ask “Turn off idle preparation” to stop.

## FlowFrames queue

Ask “Show my last two SVFI folders grouped by character.” Check the names, channel, clip counts and hashtags. If the selection looks mixed, ask “Show every clip with its number.” Say “Remember these characters” to reuse the grouping next time.

If a transfer stops, ask “What’s left in the queue?” Confirm the channel and remaining clips before asking Dot to continue. When Telegram hasn’t confirmed a delivery, check the channel first. History only includes retained local records. Private tests never count as channel posts.
