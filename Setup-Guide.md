# Import

<p align="center"><img width="281" height="103" alt="The Import button in Streamer.bot" src="https://github.com/user-attachments/assets/2c17f5a0-15f3-4396-a277-a66638017fb3"></p>

Click `Import` in [Streamer.bot](https://streamer.bot/) and drag
[BetterStreamAnnouncements.sb](https://github.com/aaskjer/Better-Stream-Announcements/releases/latest) into the window, or paste the
[import string](Import-String.md). Click `Import`, then `Yes` on the popups that follow.

An update works the same way: import the new version over the old one. Your settings live in a file of their own
and stay as they are.

You get fifteen actions in the group `[BsA] - Better Stream Announcements`, seven timers and a queue named `BsA`:

| Action | What it is for |
|---|---|
| `[BsA] - .Settings` | Opens the Settings window. |
| `Broadcaster Online` | Your own go-live announcement, for Twitch, YouTube and Kick. |
| `Broadcaster Offline` | Turns it into the stream-ended message when you stop. |
| `Streamer Friends (Twitch)`, `(YouTube)`, `(Kick)`, `(Owncast)`, `(Rumble)`, `(Picarto)`, `(TikTok)` | One per platform: checks your friends whenever its timer fires and announces them. |
| `[BsA] - Discord Bot Presence` | Your own Discord bot: the connection, its status and the slash commands. Starts with Streamer.bot. |
| `[SF] - Presence Role Assign` | ISLIVE roles from Discord's own "Streaming" activity. |
| `[SF] - Self Role Assign` | `/streamerfriends`: members link their own streaming accounts. |
| `[CC] - Custom Crosspost` | `/crosspost`: members subscribe a channel on their own server to your announcements. |
| `[CC] - Crosspost Dispatch` | Hands every new announcement to those subscriptions. |

Leave everything inside the `NO TOUCHY!` sub-action groups as it is.

## Switch On What You Use

Two things come switched off, so nothing is posted before you have set it up:

- **The timers.** Go to `Timers`. There is one `[BsA\SF]` timer per platform: Twitch, YouTube, Kick, Owncast,
  Rumble, Picarto and TikTok. Right-click each one you use and tick `Enable`.
  **A platform whose timer is off is never checked and never announces anyone.** YouTube fires every 700 seconds to
  stay inside Google's API quota, the others every 400.
- **`Broadcaster Online` and `Broadcaster Offline`.** If BsA should announce your own stream, enable both under
  `Actions` once [Broadcaster → Platforms](#platforms) has somewhere to post. Check them again after an update, since
  the import can bring them back switched off.

The [welcome questions](#welcome-questions) switch on both actions for you once they give your announcements somewhere
to go, and the Twitch timer once they add Twitch friends.

---

# Setup

Go to `Actions`, select `[BsA] - .Settings`, right-click the `Test` trigger and choose `Test Trigger`. That opens the
Settings window; on a new install, the [welcome questions](#welcome-questions) come first.

The pages sit in a sidebar, in four groups — **Broadcaster**, **Streamer Friends**, **Discord Bot** and **Help** — with
**Home** on top. `Ctrl+F` searches every setting, card and page by its name, and every setting by its key: the list
under the search box says where each one is, and `Enter` or a click goes there. `Ctrl+S` saves and keeps the window
open, `Save & Exit` closes it. The footer counts what you have changed: hover it to see which settings, click it to go
to each in turn; an orange dot in the sidebar marks the pages they are on. Closing with unsaved changes asks whether to
save them first. The ☰ menu switches between the light and dark theme, asks the welcome questions again, opens
[Backup & Restore](#backup--restore), resets the page in view, or resets everything after keeping a copy of your
settings.

The four pages that shape a message, **Broadcaster** and **Streamer Friends** → **Online** and **Offline**, have
**👁 Preview in Browser** at the top right. It opens your browser with the message as Discord would show it, with the
settings as they are in the window, unsaved ones included. Nothing is posted.

Bot tokens, API keys, client secrets and webhook URLs show as dots. 👁 beside one shows it until you click elsewhere;
to replace one, paste the new value straight into the dots with `Ctrl+V`.

Hover over any field to read what it does; longer explanations sit in a **How does this work?** fold in their card. A
setting that does nothing at the moment, because the switch in its card's heading or the tick it depends on is off, is
greyed out. 🔗 next to a field opens the page where you get that key, ❓ explains where to
find a Discord ID. Every setting is stored in `Announcements\Discord\settings.json` next to Streamer.bot.

Most Discord picks can also be made from Discord itself: `/bsa setup` chooses channels, ping roles, ISLIVE roles and bot
admins from Discord's own menus, so you never copy an ID by hand. It needs [your own bot](#create-a-discord-bot).

## Welcome Questions
<p align="center"><img src="Assets/setup-guide/welcome.png" alt="The first welcome question" width="480"></p>

The first time the Settings window opens on an install with nowhere to post yet, five questions come before it, one
page each:

1. **Where should your announcements go?** A Discord webhook or your own bot, and GameVox and Stoat if you use them.
2. **Where do you stream?** Twitch, YouTube and Kick, with the keys YouTube and Kick need, and whether a multistream
   gets one card.
3. **Who should be pinged?** Everyone, whoever is online, one or more roles — as many as you like — or nobody.
4. **How should the announcement look?** A card or the classic embed, kept up to date while you stream or not, with
   or without the viewer count, and the line above it.
5. **Do you want to announce other streamers too?** Streamer Friends on Twitch, with the app they need. Below that,
   **what else should your bot do?** [Bot Presence](#bot-presence), [Role Assign](#role-assign) with its ISLIVE role,
   and [Custom Crosspost](#custom-crosspost); these need your own bot.

**Done** also switches on in Streamer.bot what the answers set up for the first time: `Broadcaster Online` and
`Broadcaster Offline` once your announcements have somewhere to go, the Twitch timer once there are Twitch friends.
Anything set up before stays as it is, so an action you switched off on purpose stays off.

Each page starts on what is saved, and an answer left as shown changes nothing. **Done** saves the answers and opens the
window, **Skip** opens it without them. ☰ → **Welcome Questions…** asks them again at any time; everything they set is
also on its own page.

## Home
<p align="center"><img src="Assets/setup-guide/home.png" alt="Home page" width="680"></p>

**Right Now** shows who is live, where announcements go and how many Streamer Friends each platform has; while nothing
is set up to post, it points to Broadcaster → Platforms and the welcome questions. **Today** counts the announcements,
warnings and errors in today's log and names the last problem.

## Where Announcements Go

BsA posts to three places, and each one works on its own:

- **Discord**, either through your own bot (a Channel-ID) or through a webhook. Only the bot gets a separate channel for
  stream-ended messages; everything else, the buttons included, works with both. Announcements go out as Components V2
  cards unless you switch **Components V2 Layout** off (Broadcaster → Online, Streamer Friends → Online).
- **GameVox**, through a webhook. It gets the same post as a classic embed, minus the buttons and the role mentions.
- **Stoat**, through a webhook. It gets the text and the embed without a preview picture, since Stoat only takes pictures
  uploaded by a bot account.

Set up any one of them, or all three. A target that is not set up, or that refuses a post, never holds the others back.
Each one has a switch in its card's heading on the Platforms pages: switched off, BsA leaves that target out as if it
were not set up, and keeps what you entered for when you switch it back on.
Your own announcements and the Streamer Friends ones have settings of their own, so they can go to different channels.

## Broadcaster

### Platforms
<p align="center"><img src="Assets/setup-guide/broadcaster-platforms.png" alt="Broadcaster Platforms page" width="680"></p>

Where your own announcement is posted, and the keys your platforms need:

- **Discord:** a Channel-ID (needs the bot token under [Bot Presence](#bot-presence)) **or** a webhook URL. With both set,
  the channel and the bot win.
- **GameVox** and **Stoat:** a webhook URL each, both optional.
- **Discord**, **GameVox** and **Stoat** each have an **On** switch in their heading, for a place you don't use. Discord's
  covers the ended message's own channel on Offline too.
- **YouTube** needs a Google API key, **Kick** a Client ID and Client Secret of its own. Twitch needs nothing here: it
  comes through Streamer.bot's own Twitch connection.
- **SteamGridDB** (optional) adds the game's box art on Kick. Twitch brings its own, and YouTube reports no game.

### Online
<p align="center"><img src="Assets/setup-guide/broadcaster-online.png" alt="Broadcaster Online page" width="680"></p>

The post that goes out when you go live:

- **Filters:** post only for certain categories, or for titles that contain a keyword. Empty means always.
- **Mentions:** @everyone, @here or roles.
- **Embed Content:** game, box art, viewer and follower counts, tags.
- **Embed Behavior:** keep the post up to date while you stream (**Update Announcements**), publish it to the servers that
  follow your announcement channel (**Auto Crosspost**), the card or the classic embed (**Components V2 Layout**), one
  card for all platforms when you multistream (**One Card for Multistreams**) and the **Watch** button.
- **Embed Colors:** where the side bar's color comes from — your profile color, a random one, or a fixed color per
  platform, with **Fallback Embed Color** for a platform whose own color is empty. The swatch beside each color opens a
  picker.
- **Messages:** a line above the embed (**Hypeline Message**), a title of your own in place of your stream title
  (**Custom Stream Title**) and the embed's own text. All three take placeholders such as `{title}` and `{game}`; the chips
  under each box put one in. On a multistream card they hold the details of Twitch, else Kick, else YouTube.

**👁 Preview in Browser** shows the result before you go live. Tabs on the page switch between your stream and a
Streamer Friend, live and ended, and between Twitch, YouTube and Kick. The button asks those platforms for your
channels and the first friend on each list, with the logins and keys you already set up, so the names, pictures, titles
and categories are the real ones; a stream that is live right now brings its viewers and its picture too. Notes above
the message say what is an example. Click the button again after a change.

<p align="center"><img src="Assets/setup-guide/preview-in-browser.png" alt="Preview in Browser" width="680"></p>

### Offline
<p align="center"><img src="Assets/setup-guide/broadcaster-offline.png" alt="Broadcaster Offline page" width="680"></p>

What happens to that post when you stop. With **Edit Live Announcement Instead** on (the default), the live post turns into
the stream-ended one; with it off, a separate message is posted, and a **Channel-ID** here sends that message to another
channel (bot only). Mentions, content, a VOD or channel button and the texts work as on Online, and
**Show Stream Length** adds how long the stream ran ("Live for 3h 12m"), from when the platform says the stream started
rather than from the announcement; on a multistream card, the length of the platform that ended last. The card or embed
follows Online's **Components V2 Layout**. **Embed Colors** has a color per platform and **Random Embed Color**, as on
Online; **Fallback Embed Color**, the one color this page used to have, wins over the platform colors while it holds one,
so empty it to give each platform its own. **Use My Profile Color** takes the color Online read when you went live. An
edited post keeps the **Hypeline Message** but not the mentions, since an edit pings no one. The texts here take
`{user}`, `{title}`, `{game}` and `{url}` too, filled with the stream that ended.

## Streamer Friends

### Platforms
<p align="center"><img src="Assets/setup-guide/friends-platforms.png" alt="Streamer Friends Platforms page" width="680"></p>

Where your friends are announced — Discord, GameVox and Stoat, as for your own announcement but set up separately — and
the keys their platforms need:

- **Twitch:** a Client ID and Client Secret of your own Twitch app. Streamer.bot's login only covers your own channel, not
  other people's.
- **YouTube:** a Google API key. **Kick:** a Client ID and Client Secret.
- **Picarto:** a Client ID and Client Secret (the token renews itself), or a bearer token.
- **Owncast, Rumble and TikTok** need nothing.

Discord, GameVox and Stoat each have an **On** switch in their heading here too, separate from your own announcement's.

The Discord Server ID lives under [Bot Presence](#bot-presence); the roles, `/bsa setup` and the slash commands share it.

### Promotion
<p align="center"><img src="Assets/setup-guide/friends-promotion.png" alt="Streamer Friends Promotion page" width="680"></p>

Who gets announced. Each platform has a list of its own, comma-separated:

| Platform | What to enter |
|---|---|
| Twitch, Kick, Picarto | The name from the channel URL: `twitch.tv/aaskjer` → `aaskjer` |
| YouTube | The channel ID or `@handle`; `UC…\|Name` shows a readable name in the Discord menus |
| Owncast | The server address, e.g. `stream.example.org` |
| Rumble | `ApiUrl\|WatchUrl\|DisplayName`; only the livestream API URL is required |
| TikTok | The name from the profile URL: `tiktok.com/@aaskjer` → `aaskjer` |

With self-linking switched on ([Role Assign](#role-assign)), members add themselves with `/streamerfriends link` instead.

A platform whose `Streamer Friends (…)` action is disabled in Streamer.bot is greyed out here, its list and its live roles
alike, with a line saying so: nobody on it is checked until you enable the action again.

**Discord ISLIVE Role Assign** gives a friend a Discord role while they are live. Link their platform name to their
Discord user ID under **Assign Role To** (`aaskjer:123456789012345678`; Owncast and Rumble use `|` instead of `:`, since a
URL already holds one). **All Platforms** is the role for everyone; a platform's own **ISLIVE Role ID(s)** replace it for
that platform.

### Online
<p align="center"><img src="Assets/setup-guide/friends-online.png" alt="Streamer Friends Online page" width="680"></p>

How a friend's live announcement looks: the same filters, mentions and content as your own, **Update Announcements**,
**Components V2 Layout** (a card with a **Watch Stream** button, or the classic embed), **Embed Colors** (each friend's
profile color, a random one or a color per platform), and a **Hypeline Message**, **Custom Stream Title** and **Generic Description** for everyone, with
placeholders such as `{user}` and `{game}` filled in for each friend.

A friend can have a text of their own. In that platform's Streamer Friends action, add a `Set Argument` sub-action to the
group `Custom Messages` and name the variable after the friend as they stand in your list: `%aaskjerMessage%` for the
friend `aaskjer` (case-sensitive). A YouTube `@handle` goes in without the `@`, an Owncast friend by the server's host name
(`stream.example.orgMessage`), a Rumble friend by their display name.

### Offline
<p align="center"><img src="Assets/setup-guide/friends-offline.png" alt="Streamer Friends Offline page" width="680"></p>

What a friend's announcement turns into once they end: an ended message, with how long they were live if **Show Stream
Length** is on, and whether the announcement is removed **Hour(s) till removal** later — on Discord, GameVox and Stoat
alike — so the promotion channel stays clean. Under **Messages**, **Hypeline Message** is the line above it, **Custom
Stream Title** replaces their last title and **Generic Description** is the text under it, with the same placeholders as on
Online. **Embed Colors** works as on Broadcaster → Offline: a color per platform, and a **Fallback Embed Color** that wins
over them while it holds one. **Use Streamer's Profile Color** colors it like the live one, except on Rumble and TikTok.

## Discord Bot

### Bot Presence
<p align="center"><img src="Assets/setup-guide/bot-presence.png" alt="Bot Presence page" width="680"></p>

Your own Discord bot: its token, your **Server ID** and the bot admins (users or roles; while empty, everyone with
**Manage Server** counts as one). Below that, the status and activity it shows, and its name, avatar, banner and
description. **Bot Presence** and **Bot Profile** each have a switch in their heading: with Bot Profile off, BsA leaves
the bot's name, avatar, banner and description as they are on Discord. A webhook alone needs none of this, but the bot is
what runs the slash commands, the roles and the Watch button.

**Slash Commands → Register Again** pushes `/bsa`, `/streamerfriends` and `/crosspost` to Discord once more, for example
after inviting the bot again.

### Role Assign
<p align="center"><img src="Assets/setup-guide/role-assign.png" alt="Role Assign page" width="680"></p>

- **Self-Assign** lets members add themselves to Streamer Friends with `/streamerfriends link`. Limit it to roles with
  **Exclusive Role ID(s)** (e.g. `Members`) if not literally everybody should be able to.
- **Auto Detect Streamers By Discord Presence** gives the ISLIVE roles below to members whose Discord shows them as
  streaming. It runs apart from the Streamer Friends checks; a role is only ever taken back by the side that gave it.

### Custom Crosspost
<p align="center"><img src="Assets/setup-guide/custom-crosspost.png" alt="Custom Crosspost page" width="680"></p>

Members send chosen announcements to a channel on their own server through their own webhook, set up with
`/crosspost setup`, while the switch in the card's heading is on; subscriptions that exist keep running while it is off. Each subscription picks a layout there, with a preview: **Normal**, the full announcement, or
**Compact**, one small card per stream with a **Watch** button on the side. Their webhook URLs are stored encrypted
with a key tied to this Windows account: use **Recovery Code → Show** and keep the code somewhere safe, it is the
only way to take the subscriptions to another PC.

## Help

### Status Log
<p align="center"><img src="Assets/setup-guide/status-log.png" alt="Status Log page" width="680"></p>

Everything BsA wrote to Streamer.bot's log, one day at a time, plus what Streamer.bot itself reported about a BsA action
— an error naming it, or a script that would not compile. Filter by day, action, level and text; select a line to read it
in full. Start here when something is not posted.

### Backup & Restore
<p align="center"><img src="Assets/setup-guide/backup-restore.png" alt="Backup & Restore page" width="680"></p>

**Back Up Now** saves the window and copies `settings.json` into a dated folder, `BsA-Backup-<date>_<time>`. With
**Custom Crosspost Subscriptions** ticked, `BsA_Crosspost.json` and its key go along. Backups land in
`Announcements\Discord\Backups` unless **Backup Folder** names another place; a second drive, a USB stick or a folder
your cloud storage syncs outlasts a broken disk. 📁 opens the folder. A backup holds your bot token, webhooks and keys,
so keep it the way you keep a password.

**Restore From A Backup…** asks for `settings.json` in a backup folder, says what the backup holds and asks before it
replaces anything. It backs up what is in use first (`…-before-restore`), so a restore can be undone the same way, and
then opens the window again with the restored settings. The crosspost key only works under the Windows account that
made it: on a new PC, bring the subscriptions back with the recovery code under
[Discord Bot → Custom Crosspost](#custom-crosspost).

---

# Create A Discord Bot

Needed for the slash commands, `/bsa setup`, the roles and the Watch button. Webhooks work without one.

* Go to [discord.com/developers/applications](https://discord.com/developers/applications) and click `New Application`
* Under `Bot`, go to `Privileged Gateway Intents`, enable `Presence Intent` and `Server Members Intent`, then save
  * `Message Content Intent` is not needed and can stay off: the bot runs on slash commands
* Under `Bot`, click `Reset Token` and paste the token into **Bot Token** under Discord Bot → Bot Presence
* Go to `OAuth2` → `OAuth2 URL Generator` and select the scopes `bot` **and** `applications.commands`
  * Without `applications.commands` the slash commands never show up in your server
* Tick `Administrator` under the `Bot Permissions` that appear
* Open the generated URL, pick your server and click `Authorize`

The bot registers `/bsa`, `/streamerfriends` and `/crosspost` by itself once it connects. If they do not appear, use
**Slash Commands → Register Again** under Discord Bot → Bot Presence. Then run `/bsa setup` in your server.

All commands are listed in the [FAQ](FAQ.md#-discord-bot--commands).
