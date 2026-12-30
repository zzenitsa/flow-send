# Optional uploads up to 2,000 MB

[English home](../README.md) · [Русский](large-files.md) · [Setup](setup.en.md)

DMs and channel posts, including FlowFrames, support up to 50 MB per file without application keys. Follow this guide only to raise the limit. Use a dedicated bot. Flow Send runs on your PC without a VPS or an incoming network port.

## Get your application keys

1. Open [my.telegram.org/apps](https://my.telegram.org/apps). Enter your number with the country code and click **Next**. Find the sign-in code in the service message from Telegram. Enter it only at my.telegram.org and select **Sign In**.
2. Open **API development tools** if a menu appears. If you already see **App api_id** and **App api_hash**, skip the creation form.
3. Under **Create new application**, use these example values.

| Field | Example |
| --- | --- |
| App title | My Desktop Sender |
| Short name | sendsample4829 |
| URL | Leave blank if optional |
| Platform | Desktop |
| Description | Personal desktop file sender |

Change the digits in the short name. Use 5–32 Latin letters or digits without spaces, underscores or hyphens. Click **Create application**. Try another short name if it is taken. If Telegram limits attempts, wait before retrying.

## Save both keys on your PC

Copy just the numeric **App api_id** and the 32-character hexadecimal **App api_hash** from App configuration. Do not use the bot token, phone code, Telegram account ID or channel ID. Keep screenshots private.

In **Files up to 2,000 MB**, paste both values and choose **Save on this PC**. If the window is closed, ask Dot to open the Flow Send API key window. Enter the keys yourself in that window. Clear clipboard history if enabled.

## Switch the bot to local mode

Confirm the switch in the installer. Returning to the cloud Bot API may take time. If you saved the keys outside the wizard, ask Dot “Switch my dedicated Flow Send bot to the local Bot API. Check the 2 GB setting without sending any files.”

In a new Dot chat, ask for a status check in your usual Windows profile. Look for `local_bot_api=true` and `limit_bytes=2000000000`. A limit of `50000000` means the cloud mode is still active. Saving the keys alone does not switch modes.

[Telegram application credentials](https://core.telegram.org/api/obtaining_api_id) · [Local Bot API](https://core.telegram.org/bots/api#using-a-local-bot-api-server)
