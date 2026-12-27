# Discord Bot

Discord bot that sends scheduled messages with random images.

## Features
- Fetches images from a designated channel
- Sends scheduled messages on weekdays at 8:45 AM JST
- Updates image list daily at 8:00 AM JST
- `/記録` extracts decisions from the channel's recent conversation and appends them to a Notion page (`時間` option: how many hours back, default 24)

## Environment Variables
- `DISCORD_TOKEN`: Discord bot token
- `CHANNEL_ID`: Main channel ID for sending messages
- `IMAGE_CHANNEL_ID`: Channel ID for fetching images

For `/記録` (disabled unless all three are set):
- `ANTHROPIC_API_KEY`: Claude API key
- `NOTION_TOKEN`: Notion internal integration token
- `NOTION_PAGE_ID`: ID of the page to append to (the page must be shared with the integration)

`/記録` needs `index.js` to stay running; it does not work with `daily-task.js` run as a cron job.
The Message Content intent must be enabled in the Discord Developer Portal.

## Usage
```bash
npm install
node index.js
```
