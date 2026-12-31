<p align="right"><strong>English</strong> &nbsp; · &nbsp; <a href="README.ru.md">Русский</a></p>

![Flow Send. Spare Me, Great Lord! season 3, episode 5 and the track FUNK BATALLA (SLOWED) in a private chat. A FlowFrames channel album featuring Mikey from Tokyo Revengers.](docs/flowframes-channel.webp)

<p align="center">Ask Dot to send an episode from your PC to your phone, share a project with a friend or post a FlowFrames album.</p>

<p align="center">
  <a href="https://github.com/zzenitsa/flow-send/releases/download/v3.7/Install-FlowSend-v3.7.exe"><img src="docs/download.svg" alt="Download Flow Send for Windows x64" width="216" height="44"></a>&nbsp;
  <a href="https://github.com/zzenitsa/flow-send/releases/download/v3.7/Flow-Send-v3.7-Windows-x64.zip"><img src="docs/zip.svg" alt="Download the ZIP with guides and FFmpeg source" width="84" height="44"></a>
</p>

<p align="center">
  <a href="docs/setup.en.md">Setup guide</a> &nbsp; · &nbsp; <a href="docs/large-files.en.md">Files up to 2 GB</a> &nbsp; · &nbsp; <a href="https://github.com/zzenitsa/flow-send/releases/latest">Release notes</a>
</p>

## Try these in Dot

| Ask Dot | What happens in Telegram |
| --- | --- |
| “Send me episode 5 of Spare Me, Great Lord! Season 3.” | A playable MP4 appears in your private chat. |
| “Send Alex the next episode.” | Dot checks the previous transfer and shows you the file and Alex’s ID before sending. |
| “Send this photo as a file.” | You get the original image as a document. |
| “Show me my last four SVFI folders.” | Nothing goes live. Dot groups the clips by character and suggests hashtags. |

## Connect your bot

Run **Install-FlowSend-v3.7.exe** on Windows 10 or 11 x64. Pair your bot, check your Telegram ID and choose **DMs only** or add a channel you own. New installs include all local drives by default. Exclude private folders or select specific folders before saving.

In a new Dot chat, ask **“Check Flow Send without sending anything.”** Only Dot on your PC accepts file requests. Messaging the bot in Telegram gives nobody access to your files.

<p align="center">
  <a href="docs/ui/account-en.png"><img alt="Confirm your Telegram account and numeric ID" src="docs/ui/account-en.png" width="46%"></a>&nbsp;
  <a href="docs/ui/channels-en.png"><img alt="Choose DMs only or connect a channel" src="docs/ui/channels-en.png" width="46%"></a>
</p>

**Up to 50 MB per file** in private chats and channels with just your bot. FFmpeg is included. For full episodes and large projects, [enable uploads up to 2 GB](docs/large-files.en.md).

## Invite a friend

> Invite Alex as a trusted recipient. Make the link valid for two days.

Give Dot Alex’s numeric Telegram ID. Share the link privately. When Alex taps **Start**, ask Dot to verify the ID within ten minutes. Check the match and confirm once. You can revoke access at any time.

Dot asks before sending files to Alex. Say **“Send Alex episode 6 now without asking again”** to skip that prompt for one transfer. [Manage trusted recipients](docs/setup.en.md#trusted-recipients)

<p align="center">
  <a href="docs/ui/trusted-en.png"><img src="docs/ui/trusted-en.png" width="46%" alt="Trusted recipients"></a>&nbsp;
  <a href="docs/ui/invite-en.png"><img src="docs/ui/invite-en.png" width="46%" alt="Choose an invitation lifetime"></a>
</p>

## How FlowFrames albums work

> Post my last two SVFI folders to My Edits.

If both folders feature Mikey and contain 20 unique clips each, Dot posts **four albums of ten**, then one message with the tags.

> #TokyoRevengers #Manjiro #Sano #ManjiroSano #Mikey

Dot checks finished clips at 60 FPS or higher and skips clips it has already posted to that channel. It samples frames, so it can miss an outlier. Scenes with other characters stay if Mikey appears. Regular videos have no FPS requirement.

Ask for a private preview first or say **“Post now without asking again”** for a single post. Dot still asks when the channel, character or selection is unclear.

## After a transfer

- **“How many clips arrived?”** See confirmed deliveries and the estimated time left.
- **“Continue the last transfer.”** Review the remaining files. If a receipt is missing, check the chat before retrying.
- **“Find this character from a screenshot.”** Dot compares the image with sample frames and saved character cards.

## Update Flow Send

Ask **“Download the latest Flow Send update.”** Dot checks the signature and downloads the latest stable version directly. You choose when to install. On 3.5 or earlier, run the installer once and choose **Update**.

[Update guide](docs/setup.en.md#updates-in-dot) · [FFmpeg](docs/ffmpeg.md) · [Terms](NOTICE.txt)
