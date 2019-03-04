These variables are used for specific usages, like Spotify command, web auth and so on. See the `.env` example [here](https://github.com/SwitchbladeBot/switchblade/blob/dev/.env.example).

| Variable | Required | Description |
|:---:|:---:|:---:|
| `BOT_GUILD` | No | The bot's guild ID |
| `DEVELOPER_ROLE` | No | Developer role ID inside of the bot's guild. Used for [developer commands](https://github.com/SwitchbladeBot/switchblade/tree/master/src/commands/developer) |
| `LOGGING_CHANNEL_ID` | No | Channel ID for logging bot joins and leaves |
| `DISCORD_TOKEN` | Yes | [Your Discord BOT TOKEN](https://discordapp.com/developers/applications/me)|
| `EMBED_COLOR` | No | Default color in hex for embeds |
| `LAVALINK_NODES` | No | Array of Lavalink node, see example [here](https://github.com/SwitchbladeBot/switchblade/blob/dev/.env.example#L6) |
| `MONGODB_URI` | No | Used to establish a connection with your MongoDB database. (We recommend [mLab](https://mlab.com/) for development databases) |
| `PREFIX` | Yes | The bot's default prefix |
| `SPOTIFY_CLIENT_ID` | No | [Spotify Web API Client ID](https://beta.developer.spotify.com/documentation/web-api/) |
| `SPOTIFY_CLIENT_SECRET` | No | [Spotify Web API Secret Key](https://beta.developer.spotify.com/documentation/web-api/) |
| `TWITCH_CLIENT_ID` | No | [Twitch Client ID](https://glass.twitch.tv/console/apps) |
| `YOUTUBE_API_KEY` | No | [YouTube Data API v3 key](https://console.cloud.google.com/apis/credentials) |
| `CROWDIN_API_KEY` | No | Crowdin API key |
| `CROWDIN_PROJECT_ID` | No | ID of the Crowdin Project |
| `GENIUS_API` | No | [Genius API key](https://genius.com/developers) |
| `GITHUB_CLIENT_ID` | No | [Github Client ID](https://github.com/settings/applications/new) |
| `GITHUB_CLIENT_SECRET` | No | [Github Client ID](https://github.com/settings/applications/new) |
| `GMAPS_KEY` | No | [Google Maps API key](https://developers.google.com/maps/documentation/javascript/get-api-key#step-1-get-an-api-key) |
| `DARKSKY_KEY` | No | [DarkSky API key](https://darksky.net/dev) |
| `STEAM_API_KEY` | No | [Steam API key](https://steamcommunity.com/dev/apikey) |
| `STEAM_LADDER_API_KEY` | No | [SteamLadder API key](https://steamladder.com/user/settings/api) |
| `TUMBLR_API_KEY` | No | [Tumblr API key](https://www.tumblr.com/oauth/apps) |
| `DBL_WEBHOOK_SECRET` | No | [DiscordBotList Webhook Secret](https://discordbots.org/api/docs#mybots) |
| `LASTFM_KEY` | No | [Last.fm API key](https://www.last.fm/api/account/create) |
| `KSOFT_KEY` | No | [KSOFT API key](https://api.ksoft.si/) | 
| `PORT` | No | Your bot REST API port |
| `JWT_SECRET` | No | Your JWT secret for the WEB AUTH |
| `CLIENT_ID` | No | Your [Discord OAUTH client ID](https://discordapp.com/developers/applications/me) |
| `CLIENT_SECRET` | No | Your [Discord OAUTH secret token](https://discordapp.com/developers/applications/me) |
| `REDIRECT_URI` | No | Your [Discord OAUTH redirect URI](https://discordapp.com/developers/applications/me) |