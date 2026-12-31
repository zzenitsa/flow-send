<p align="right"><strong>English</strong> &nbsp; / &nbsp; <a href="README.ru.md">Русский</a></p>

![Flow Send for Dot. A video and an After Effects project in a Telegram DM, and a FlowFrames channel album with Mikey from Tokyo Revengers.](docs/flowframes-channel.webp)

<p align="center">
  Ask <strong>Dot</strong> to send files to your Telegram inbox, share an episode with a friend or publish FlowFrames albums.
</p>

<p align="center">
  <a href="https://github.com/zzenitsa/flow-send/releases/download/v3.6/Install-FlowSend-v3.6.exe"><img src="docs/download.svg" alt="Download Flow Send for Windows x64" width="216" height="44"></a>&nbsp;
  <a href="https://github.com/zzenitsa/flow-send/releases/download/v3.6/Flow-Send-v3.6-Windows-x64.zip"><img src="docs/zip.svg" alt="Download the ZIP with guides and FFmpeg source" width="84" height="44"></a>
</p>

<p align="center">
  <a href="docs/setup.en.md">Setup guide</a> &nbsp; · &nbsp; <a href="docs/large-files.en.md">Files up to 2 GB</a> &nbsp; · &nbsp; <a href="https://github.com/zzenitsa/flow-send/releases/latest">Release notes</a>
</p>

## Start with a private chat

1. **Run the installer** on Windows 10 or 11 x64 and connect your own bot. Click your username to check your Telegram profile. Confirm the numeric ID before pairing.
2. **Choose folders.** New installs include all local drives. Exclude private folders or switch off all drives and add only the folders you need.
3. **Pick a destination.** Select **DMs only** or add channels you own. Review your settings and save.

Open a new Dot chat and ask **“Check Flow Send without sending anything.”** Give commands to Dot on your PC. The Telegram bot only delivers files.

<p align="center">
  <a href="docs/ui/account-en.png"><img alt="Confirm your Telegram account and numeric ID" src="docs/ui/account-en.png" width="46%"></a>&nbsp;
  <a href="docs/ui/channels-en.png"><img alt="Choose DMs only or connect a channel" src="docs/ui/channels-en.png" width="46%"></a>
</p>

## Trusted recipients

**“Send Alex episode 5.”** Dot finds the file and shows Alex’s saved Telegram ID and the selection. Approve once, or say **“Send Alex episode 5 now without asking again”** for this transfer only.

Open **Trusted recipients** on the review screen. Share a private invite, wait for **Start**, then verify the ID with your friend. Friends can receive files. Only you can request them in Dot.

<p align="center"><img src="docs/ui/trusted-en.png" width="600" alt="Trusted recipients with example names and Telegram IDs"></p>

## Try it in Dot

| Ask Dot | What you get |
| --- | --- |
| Send Alex all my FlowFrames clips of Lucy | Dot checks folders by frame, including folders with unrelated names, then prepares one selection. |
| DM me Final.mp4 and my After Effects project | A playable video and the original project in your private chat. |
| Send this photo as a file | The original image as a document. |
| Preview my last four SVFI folders and suggest tags | A draft grouped by character. Nothing gets posted. |
| Send those clips to my DMs first | Private albums. Tags only if you ask for them. |

**50 MB per file** in DMs and channels without an API ID or hash. FFmpeg is included. [Enable uploads up to 2 GB](docs/large-files.en.md).

## From clips to a FlowFrames post

Two folders with 20 different clips of Mikey each become **four albums of ten**. Dot sends one line of hashtags after the last album.

> #TokyoRevengers #Manjiro #Sano #ManjiroSano #Mikey

Dot checks finished clips at 60 FPS or higher and skips clips already posted through Flow Send to that channel. Regular file transfers have no FPS requirement. Dot samples frames, so it can miss an unrelated clip. Group scenes stay if the character appears.

To skip confirmation once, say **“Post my last two SVFI folders to My Edits now without asking again.”** Dot still asks if the clips, character or channel are unclear.

## Updates

Starting with 3.4, Dot can tell you when a new release is available. Ask **“Check for Flow Send updates”** or reply **“Yes, update it”** after a suggestion. [How updates work](docs/setup.en.md#updates-in-dot).

[Latest release](https://github.com/zzenitsa/flow-send/releases/latest) · [FFmpeg](docs/ffmpeg.md) · [Terms](NOTICE.txt)
