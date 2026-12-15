# AutoReply AyuGram / exteraGram

A Python plugin for the exteraGram plugin SDK.

## Features
- Enable/disable switch.
- Editable reply text in the plugin's own settings.
- Default text: `Привет, не сейчас, отвечу позже`.
- Sends a reply for every incoming `TL_updateNewMessage`.
- Ignores outgoing messages and service-action updates.
- Uses the account that received the update.

## Repository layout
- `extera-plugins.json` — catalog index.
- `plugins/auto_reply.plugin` — plugin source.

## Add to the in-app catalog
After pushing this repository to GitHub, open the plugin catalog in AyuGram/exteraGram,
choose **Git repository**, and enter the repository URL:
`https://github.com/YOUR_GITHUB_USERNAME/AutoReply-AyuGram`

The catalog validates the plugin file's SHA-256 and size against `extera-plugins.json`.

## Important behavior note
The plugin replies to every incoming message event, including messages in group chats
if the client delivers those events to the plugin. This can create many replies in active
groups. Keep it disabled in chats where automated replies are unwanted.

## Compatibility / testing
Target metadata: app `>=13.1.1`, SDK `>=1.4.4.3`.
The source passes Python syntax compilation, but has not yet been executed inside your
specific app build (13.1.1, build 72379). Test first in a private chat.
