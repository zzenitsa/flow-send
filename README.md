<p align="right"><strong>English</strong> &nbsp; · &nbsp; <a href="README.ru.md">Русский</a></p>

![Flow Send for Dot. An episode and a track in a private Telegram chat, a Mikey album and tags in a FlowFrames channel.](docs/flowframes-channel.webp)

<p align="center">Ask Dot to send a file from your PC to Telegram or publish a FlowFrames collection by character.</p>

<p align="center">
  <a href="https://github.com/zzenitsa/flow-send/releases/download/v3.8.1/Install-FlowSend-v3.8.1.exe"><img src="docs/download.svg" width="216" height="44" alt="Download Flow Send 3.8.1 for Windows x64"></a>&nbsp;
  <a href="https://github.com/zzenitsa/flow-send/releases/download/v3.8.1/Flow-Send-v3.8.1-Windows-x64.zip"><img src="docs/zip.svg" width="84" height="44" alt="ZIP with installer, guides and FFmpeg source"></a>
</p>

<p align="center"><a href="docs/setup.en.md">Setup</a> &nbsp; · &nbsp; <a href="docs/large-files.en.md">Files up to 2 GB</a> &nbsp; · &nbsp; <a href="https://github.com/zzenitsa/flow-send/releases/tag/v3.8.1">What’s new in 3.8.1</a></p>

## Try it in Dot

| Where | Ask Dot |
| :--- | :--- |
| Private chat | “Send me episode 5 of Spare Me, Great Lord! Season 3.” |
| Trusted friend | “Send Alex the next episode.” |
| Original file | “Send me this photo as a file.” |
| Preview | “Show me the last four SVFI folders. Don’t publish anything.” |
| Channel | “Post the new Mikey and Draken clips to My Edits.” |

**Give commands to Dot on your PC.** Telegram delivers the files. People who message the bot cannot browse your folders or request files.

**Already posted the clips?** Ask Dot to send them to you or a trusted friend. Private delivery leaves the channel history intact. If you want one line of hashtags after all your albums, ask for it in your DM.

## One queue, separate albums

Say you have **19 clips of Mikey and 6 of Draken** across several folders. Dot checks sample frames, groups the clips and shows you the plan. Each character gets a line of hashtags after their last album.

![Mikey gets albums of 10 and 9 videos, then one message with his tags. Draken gets 6 videos, then his own tags.](docs/album-order.svg)

- **Pick finished clips.** Flow Send reads the video frame rate. The 60 FPS minimum applies to FlowFrames only. A change of minute in the filename alone won’t split a continuous render.
- **Review a mixed folder.** Ask Dot to show every clip on numbered sheets. A quick sample can miss a character. A scene with several people stays if your character appears.
- **Continue after a break.** Ask “What’s left in the queue?” Dot checks Telegram’s receipts before continuing. If delivery is uncertain, check the channel first.

### More to try in 3.8.1

| Ask Dot | What you get |
| :--- | :--- |
| “Find the scene with a white-haired character in a hat.” | Candidate frames for review, including folders with unhelpful names. |
| “Remember the characters in this selection.” | On the next review, Dot focuses on new or changed clips. |
| “Which folders still have unpublished clips?” | A comparison with this channel’s local delivery log. |
| “What did I post yesterday?” | Confirmed transfers still in local history. |

## Set up on Windows

1. Run [Install-FlowSend-v3.8.1.exe](https://github.com/zzenitsa/flow-send/releases/download/v3.8.1/Install-FlowSend-v3.8.1.exe) on Windows 10 or 11 x64. Pair a dedicated Telegram bot and check your numeric Telegram ID.
2. Review file access. New installations include all local drives by default. Exclude private folders or choose specific folders.
3. Choose **DMs only** or add a channel you own. Open a new Dot chat and ask **“Check Flow Send without sending anything.”**

<p align="center">
  <a href="docs/ui/account-en.png"><img alt="Check your Telegram ID" src="docs/ui/account-en.png" width="46%"></a>&nbsp;
  <a href="docs/ui/channels-en.png"><img alt="Choose private delivery or add a channel" src="docs/ui/channels-en.png" width="46%"></a>
</p>

FFmpeg is included. The default limit is **50 MB per file** in private chats and channels. For full episodes and large projects, [enable transfers up to 2 GB](docs/large-files.en.md).

<details>
<summary><strong>Invite a trusted friend</strong></summary>

> Invite Alex as a trusted recipient. Make the link valid for two days.

Give Dot Alex’s numeric Telegram ID and share the invitation privately. Once Alex taps **Start**, ask Dot to verify the ID within ten minutes. Check the match and confirm. You can revoke access at any time.

<p align="center">
  <a href="docs/ui/trusted-en.png"><img src="docs/ui/trusted-en.png" width="46%" alt="Trusted recipients"></a>&nbsp;
  <a href="docs/ui/invite-en.png"><img src="docs/ui/invite-en.png" width="46%" alt="Invitation lifetime"></a>
</p>

Dot normally asks before sending. “Send Alex episode 6 now without asking again” skips that prompt for one unambiguous transfer. [Manage recipients](docs/setup.en.md#trusted-recipients)

</details>

<details>
<summary><strong>Update an existing installation</strong></summary>

Ask **“Download the latest Flow Send update.”** Dot checks the release signature and waits for your permission to install. On 3.5 or earlier, run the installer once and choose **Update**. [Update guide](docs/setup.en.md#updates-in-dot)

</details>

[Setup guide](docs/setup.en.md) &nbsp; · &nbsp; [FFmpeg](docs/ffmpeg.md) &nbsp; · &nbsp; [Terms](NOTICE.txt)
