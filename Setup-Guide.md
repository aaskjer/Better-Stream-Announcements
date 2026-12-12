# Import

<p align="center"><img width="281" height="103" alt="The Import button in Streamer.bot" src="https://github.com/user-attachments/assets/2c17f5a0-15f3-4396-a277-a66638017fb3"></p>

Click `Import` in [Streamer.bot](https://streamer.bot/) and drag
[BetterStreamAnnouncements.sb](https://github.com/aaskjer/Better-Stream-Announcements/releases/latest) into the window, or paste the
[import string](Import-String.md). Click `Import`, then `Yes` on the popups that follow.

An update works the same way: import the new version over the old one. Your settings live in a file of their own
and stay as they are.

You get sixteen actions in the group `[BsA] - Better Stream Announcements`, seven timers and a queue named `BsA`:

| Action | What it is for |
|---|---|
| `[BsA] - .Settings` | Opens the Settings window. |
| `[BsA] - .Settings Host` | Builds the Settings window's pages and answers it. It has no trigger; leave it enabled. |
| `Broadcaster Online` | Your own go-live announcement. Twitch, YouTube and Kick start it through Streamer.bot's own stream events. |
| `Broadcaster Offline` | Turns it into the stream-ended message when you stop. |
| `Broadcaster (Other Platforms)` | Your own stream on Picarto, Owncast, Rumble and TikTok: checks them every 2 minutes and hands what it finds to `Broadcaster Online` and `Broadcaster Offline`. |
| `Streamer Friends (Twitch)`, `(YouTube)`, `(Kick)`, `(Owncast)`, `(Rumble)`, `(Picarto)`, `(TikTok)` | One per platform: checks your friends whenever its timer fires and announces them. |
| `[BsA] - Discord Bot Presence` | Your own Discord bot: the connection, its status and the slash commands. Starts with Streamer.bot. |
| `[SF] - Presence Role Assign` | ISLIVE roles from Discord's own "Streaming" activity. |
| `[SF] - Self Role Assign` | `/streamerfriends`: members link their own streaming accounts. |
| `[CC] - Custom Crosspost` | `/crosspost`: members subscribe a channel on their own server to your announcements. |
| `[CC] - Crosspost Dispatch` | Hands every new announcement to those subscriptions. |

Leave everything inside the `NO TOUCHY!` sub-action groups as it is.

The Settings window is built with [UIFramework](https://github.com/aaskjer/UIFramework). The first time you open it,
BsA asks to download `UIFramework.dll` from GitHub into Streamer.bot's folder; say **Yes** once and it is there for
good, for every extension that uses it.

## Switch On What You Use

Some things come switched off, so nothing is posted before you have set it up:

- **`Broadcaster Online` and `Broadcaster Offline`.** If BsA should announce your own stream, switch on
  **Announce My Stream** on [Broadcaster → Online](#online) and **Edit Or Post When I End** on
  [Broadcaster → Offline](#offline) once [Broadcaster → Platforms](#platforms) has somewhere to post. Check them again
  after an update, since the import can bring them back switched off.
- **`Broadcaster (Other Platforms)`.** If you stream on Picarto, Owncast, Rumble or TikTok, fill in your channel under
  [Broadcaster → Platforms](#platforms) and switch on **Check My Other Platforms** there. That switches on the action
  and its timer `[BsA\BA] - Other Platforms` together.
- **Owncast, Rumble, Picarto and TikTok.** Twitch, YouTube and Kick come switched on, the other four Streamer Friends
  platforms off. Switch on the ones you use under [Streamer Friends → Platforms](#platforms-1). An import over an
  existing install switches those four off again, so check them after an update too.

A platform's timer follows its action: whenever the Settings window opens Home or saves, the `[BsA\SF]` timer of a
platform that is switched on starts, and the one of a platform that is switched off stops. YouTube fires every 700
seconds to stay inside Google's API quota, the others every 400. A platform with nobody on its list says so once in the
log and does nothing else.

---

# Setup

Go to `Actions`, select `[BsA] - .Settings`, right-click the `Test` trigger and choose `Test Trigger`. That opens the
Settings window. The first time, a short [tour](#tour) shows you around.

The pages sit in a sidebar: **Home**, **Broadcaster**, **Streamer Friends** and **Discord Bot** on top, **Backup &
Restore**, **Status Log** and **About** at the bottom. Broadcaster, Streamer Friends and Discord Bot have their tabs
along the top. The two pills in the header say at a glance whether your own announcements and the Streamer Friends ones
have somewhere to post.

`Ctrl+F` or the magnifying glass finds any setting, note or page by a word in its name or help, and takes you there.
`Ctrl+S` or **Save** saves and keeps the window open, **Save & Exit** closes it, **Cancel** drops what you changed. The
footer counts your unsaved changes, and a dot marks every tab that holds some. The buttons at the bottom left switch
between the light and the dark theme, reset every setting or only the page in view to its default (nothing changes
until you save), and the pen turns on the customise mode, where you can rename, move and hide fields and export or
import your settings.

Hover over a field to read what it does. Longer explanations sit in folds under their field: click **How do I create a
Discord webhook?** or a question like it to open one. A setting that does nothing at the moment, because the switch it
depends on is off, is greyed out. Bot tokens, API keys, client secrets and webhook URLs show as dots; 👁 beside one shows it. A link
under a field opens the page where you get that key. Every setting is stored in `Announcements\Discord\settings.json`
next to Streamer.bot.

**Switches that turn a BsA action on or off** (Announce My Stream, Check Twitch, Run The Bot and the like) act in
Streamer.bot right away and are not part of Save.

The four tabs that shape a message, **Broadcaster** and **Streamer Friends** → **Online** and **Offline**, have
**Preview in Browser** at the top right. It opens your browser with the message as Discord would show it, with the
settings as they are in the window, unsaved ones included. Nothing is posted.

Most Discord picks can also be made from Discord itself: `/bsa setup` chooses channels, ping roles, ISLIVE roles and bot
admins from Discord's own menus, so you never copy an ID by hand. It needs [your own bot](#create-a-discord-bot).

## Tour
<p align="center"><img src="Assets/setup-guide/tour.png" alt="The first stop of the tour" width="680"></p>

Ten short stops: Home, the pages, where to start on Broadcaster, Streamer Friends, the bot, search, Save and the Status Log. **Next** goes on, `Esc` ends it, and the **?** at the top right
starts it again.

## Home
<p align="center"><img src="Assets/setup-guide/home.png" alt="Home page" width="680"></p>

**Right Now** says whether BsA has somewhere to post, who is live, where announcements go, how many Streamer Friends
each platform has and what your bot does; while nothing is set up to post, it points to Broadcaster → Platforms. It
follows the window as you type. **Today** counts the announcements, warnings and errors in today's log and names the
last problem. **Help And Links** leads to this guide, the FAQ and the BsA thread on the Streamer.bot Discord.

## Where Announcements Go

BsA posts to three places, and each one works on its own:

- **Discord**, either through your own bot (a Channel-ID) or through a webhook. Only the bot gets a separate channel for
  stream-ended messages; everything else, the buttons included, works with both. Announcements go out as Components V2
  cards unless you switch **Components V2 Layout** off (Broadcaster → Online, Streamer Friends → Online).
- **GameVox**, through a webhook. It gets the same post as a classic embed, minus the buttons and the role mentions.
- **Stoat**, through a webhook. It gets the text and the embed without a preview picture, since Stoat only takes pictures
  uploaded by a bot account.

Set up any one of them, or all three. A target that is not set up, or that refuses a post, never holds the others back.
Each one has a **Post To …** switch on the Platforms tabs: switched off, BsA leaves that target out as if it were not set
up, and keeps what you entered for when you switch it back on.
Your own announcements and the Streamer Friends ones have settings of their own, so they can go to different channels.

## Broadcaster

### Platforms
<p align="center"><img src="Assets/setup-guide/broadcaster-platforms.png" alt="Broadcaster Platforms tab" width="680"></p>

Where your own announcement is posted, and the keys your platforms need:

- **Discord:** a Channel-ID (needs the bot token under [Bot Presence](#bot-presence)) **or** a webhook URL. With both set,
  the channel and the bot win.
- **GameVox** and **Stoat:** a webhook URL each, both optional.
- **Post To Discord**, **Post To GameVox** and **Post To Stoat** switch a place off that you don't use. Discord's covers
  the ended message's own channel on Offline too.
- **YouTube** needs a Google API key, **Kick** a Client ID and Client Secret of its own. Twitch needs nothing here: it
  comes through Streamer.bot's own Twitch connection.
- **Other Platforms:** Streamer.bot only has stream events for Twitch, YouTube and Kick. For your own stream on
  Picarto, Owncast, Rumble or TikTok, fill in the platforms you use and switch on **Check My Other Platforms**:
  - **Picarto:** your channel name, plus a Client ID and Client Secret of a Picarto application (the token renews itself)
    or a bearer token you supply yourself.
  - **Owncast:** your server's address.
  - **Rumble:** your channel's Live Stream API URL, and your channel page for the **Watch** button.
  - **TikTok:** your user name. TikTok has no API, so BsA reads your live page, which TikTok can change at any time.

  `Broadcaster (Other Platforms)` then looks every 2 minutes and hands what it finds to `Broadcaster Online` and
  `Broadcaster Offline`, so these streams are announced like the other three: the same places, texts, mentions and
  multistream card, with a color per platform on Online and Offline. It doesn't need Streamer Friends.
- **SteamGridDB** (optional) adds the game's box art on Kick. Twitch brings its own. YouTube, Picarto, Owncast, Rumble
  and TikTok report no game, so they only get box art with **Game From Title** on [Online](#online). Streamer Friends
  has a key field of its own, so each works without the other; the same key can go into both.

### Online
<p align="center"><img src="Assets/setup-guide/broadcaster-online.png" alt="Broadcaster Online tab" width="680"></p>

The post that goes out when you go live. **Announce My Stream** at the top switches `Broadcaster Online` on or off.

- **Filters:** post only for certain categories, or for titles that contain a keyword. Empty means always.
- **Mentions:** @everyone, @here or roles.
- **Embed Content:** game, box art, viewer and follower counts, tags. YouTube, Picarto, Owncast, Rumble and TikTok
  report no game; **Game From Title** takes it from your stream title instead, from the first part in brackets that
  looks like a game: `Hardcore day 3 [Minecraft]`, and the same with `( )`, `{ }`, `|pipes without spaces|` or
  `-- --`. Tags like `[DE]`, `[18+]`, `(Day 3)` or `(!discord)` are skipped. With a SteamGridDB key the game brings
  its box art too, and Broadcaster Offline reads the title the same way. Twitch and Kick keep their own game.
- **Embed Style:** keep the post up to date while you stream (**Update Announcements**), publish it to the servers that
  follow your announcement channel (**Auto Crosspost**), the card or the classic embed (**Components V2 Layout**), one
  card for all platforms when you multistream (**One Card for Multistreams**), the **Watch** button, and where the side
  bar's color comes from — your profile color, a random one, or a fixed color per platform, with **Fallback Embed Color**
  for a platform whose own color is empty. The button beside each color opens a picker.
- **Messages:** a line above the embed (**Hypeline Message**), a title of your own in place of your stream title
  (**Custom Stream Title**) and the embed's own text. All three take the placeholders `{user}`, `{title}`, `{game}`,
  `{url}` and `{viewers}`. On a multistream card they hold the details of Twitch, else Kick, else YouTube.

**Preview in Browser** shows the result before you go live. Tabs on the page switch between your stream and a
Streamer Friend, live and ended, and between Twitch, YouTube and Kick. The button asks those platforms for your
channels and the first friend on each list, with the logins and keys you already set up, so the names, pictures, titles
and categories are the real ones; a stream that is live right now brings its viewers and its picture too. Notes above
the message say what is an example. Click the button again after a change.

<p align="center"><img src="Assets/setup-guide/preview-in-browser.png" alt="Preview in Browser" width="680"></p>

### Offline
<p align="center"><img src="Assets/setup-guide/broadcaster-offline.png" alt="Broadcaster Offline tab" width="680"></p>

What happens to that post when you stop; **Edit Or Post When I End** switches `Broadcaster Offline` on or off. With **Edit
Live Announcement Instead** on (the default), the live post turns into the stream-ended one; with it off, a separate
message is posted, and a **Channel-ID** here sends that message to another channel (bot only). Mentions, content, a VOD
or channel button and the texts work as on Online, and **Show Stream Length** adds how long the stream ran ("Live for
3h 12m"), from when the platform says the stream started rather than from the announcement; on a multistream card, the
length of the platform that ended last. The card or embed follows Online's **Components V2 Layout**. **Embed Style** has
a color per platform and **Random Embed Color**, as on Online; **Fallback Embed Color** wins over the platform colors
while it holds one, so empty it to give each platform its own. **Use My Profile Color** takes the color Online read when
you went live. An edited post keeps the **Hypeline Message** but not the mentions, since an edit pings no one. The texts
here take `{user}`, `{title}`, `{game}` and `{url}`, filled with the stream that ended.

## Streamer Friends

### Platforms
<p align="center"><img src="Assets/setup-guide/friends-platforms.png" alt="Streamer Friends Platforms tab" width="680"></p>

Where your friends are announced — Discord, GameVox and Stoat, as for your own announcement but set up separately — and
the platforms BsA checks. **Check Twitch**, **Check YouTube** and so on switch a platform's action on or off, and its
timer follows (see [Switch On What You Use](#switch-on-what-you-use)). The keys they need:

- **Twitch:** a Client ID and Client Secret of your own Twitch app. Streamer.bot's login only covers your own channel, not
  other people's.
- **YouTube:** a Google API key. **Kick:** a Client ID and Client Secret.
- **Picarto:** a Client ID and Client Secret (the token renews itself), or a bearer token.
- **Owncast, Rumble and TikTok** need nothing.
- **SteamGridDB** (optional): box art for a friend's game on YouTube, Picarto, Owncast, Rumble and TikTok, with
  **Game From Title** on [Online](#online-1). Separate from Broadcaster's key; the same key works in both.

The Discord Server ID lives under [Bot Presence](#bot-presence); the roles, `/bsa setup` and the slash commands share it.

### Promotion
<p align="center"><img src="Assets/setup-guide/friends-promotion.png" alt="Streamer Friends Promotion tab" width="680"></p>

Who gets announced. Each platform has a list of its own, comma-separated:

| Platform | What to enter |
|---|---|
| Twitch, Kick, Picarto | The name from the channel URL: `twitch.tv/aaskjer` → `aaskjer` |
| YouTube | The channel ID or `@handle`; `UC…\|Name` shows a readable name in the Discord menus |
| Owncast | The server address, e.g. `stream.example.org` |
| Rumble | `ApiUrl\|WatchUrl\|DisplayName`; only the livestream API URL is required |
| TikTok | The name from the profile URL: `tiktok.com/@aaskjer` → `aaskjer` |

With self-linking switched on ([Role Assign](#role-assign)), members add themselves with `/streamerfriends link` instead.

A platform that is switched off under Platforms is greyed out here, its list and its live roles alike, with a line
saying so: nobody on it is checked until you switch it on again.

**Discord ISLIVE Role Assign** gives a friend a Discord role while they are live. Link their platform name to their
Discord user ID under **Assign Role To** (`aaskjer:123456789012345678`; Owncast and Rumble use `|` instead of `:`, since a
URL already holds one). **All Platforms** is the role for everyone; a platform's own **ISLIVE Role ID(s)** replace it for
that platform.

### Online
<p align="center"><img src="Assets/setup-guide/friends-online.png" alt="Streamer Friends Online tab" width="680"></p>

How a friend's live announcement looks: the same filters, mentions and content as your own, **Update Announcements**,
**Components V2 Layout** (a card with a **Watch Stream** button, or the classic embed), the side bar's color (each friend's
profile color, a random one or a color per platform), and a **Hypeline Message**, **Custom Stream Title** and **Generic
Description** for everyone, with `{user}`, `{title}`, `{game}`, `{url}` and `{viewers}` filled in for each friend.
**Game From Title** works as on Broadcaster → Online: for a friend on YouTube, Picarto, Owncast, Rumble or TikTok, the
game comes from a bracketed part of their stream title, with its box art when there's a SteamGridDB key under
Streamer Friends → Platforms.

**One Card for Multistreams** does for a friend what it does for your own stream: when the same friend is live on
several platforms, they get one card with a line, a viewer count and a **Watch** button per platform, and the mentions
go out once. BsA can't tell by itself that `foo` on Twitch and `foo_tv` on Kick are the same person, so list them
under **Multistream Friends**: one friend per entry, entries separated by `;`, and that friend's platforms as
`platform:name` joined by `|`, for example `twitch:foo|kick:foo_tv|youtube:@foo; picarto:bar|tiktok:bar`. Write each
name as it stands in that platform's Friends list on the Promotion tab, since every channel still has to be there (Owncast by its server address, Rumble by its API URL, watch URL or
name); upper and lower case, `https://`, `www.` and a leading `@` don't matter. The channels of a listed friend get
the one card instead of their separate posts, never both; a friend who isn't listed keeps one post per platform. A platform that goes live more than **Multistream Join Window (Minutes)** after the card was
posted gets a post of its own (0: it joins any time while the card is live). GameVox and Stoat get the classic embed
with the platforms as links.

A friend can have a text of their own. In that platform's Streamer Friends action, add a `Set Argument` sub-action to the
group `Custom Messages` and name the variable after the friend plus `Message`: `%aaskjerMessage%` for the friend
`aaskjer`. Upper and lower case don't matter. A YouTube `@handle` goes in without the `@`, an Owncast friend by the
server's host name (`stream.example.orgMessage`), a Rumble friend by their display name. That text replaces **Generic
Description** for this friend, on the live message and on the ended one, and takes the same placeholders.

### Offline
<p align="center"><img src="Assets/setup-guide/friends-offline.png" alt="Streamer Friends Offline tab" width="680"></p>

What a friend's announcement turns into once they end: an ended message, with how long they were live if **Show Stream
Length** is on, and whether the announcement is removed **Hour(s) till removal** later — on Discord, GameVox and Stoat
alike — so the promotion channel stays clean. Under **Messages**, **Hypeline Message** is the line above it, **Custom
Stream Title** replaces their last title and **Generic Description** is the text under it (a friend's own text from
`Custom Messages` wins), with the same placeholders as on Online. **Embed Style** works as on Broadcaster → Offline: a
color per platform, and a **Fallback Embed Color** that wins over them while it holds one. **Use Streamer's Profile
Color** colors it like the live one, except on Rumble and TikTok.

## Discord Bot

### Bot Presence
<p align="center"><img src="Assets/setup-guide/bot-presence.png" alt="Bot Presence tab" width="680"></p>

Your own Discord bot: **Run The Bot** switches it on or off in Streamer.bot, then its token, your **Server ID** and the
bot admins (users or roles; while empty, everyone with **Manage Server** counts as one). Below that, the status and
activity it shows (**Set Bot Presence**), and its name, avatar, banner and description (**Bot Profile**): with Bot
Profile off, BsA leaves them as they are on Discord. A webhook alone needs none of this, but the bot is what runs the
slash commands and the roles.

**Register Slash Commands Again** pushes `/bsa`, `/streamerfriends` and `/crosspost` to Discord once more, for example
after inviting the bot again.

### Role Assign
<p align="center"><img src="Assets/setup-guide/role-assign.png" alt="Role Assign tab" width="680"></p>

- **Answer /streamerfriends** runs Self-Assign; with **Members May Link Themselves**, members add themselves to Streamer
  Friends with `/streamerfriends link`. Limit it to roles with **Exclusive Role ID(s)** (e.g. `Members`) if not
  literally everybody should be able to.
- **Watch Discord Presence** with **Enable Check For Discord Presence** gives the ISLIVE roles below to members whose
  Discord shows them as streaming. It runs apart from the Streamer Friends checks; a role is only ever taken back by the
  side that gave it.

### Custom Crosspost
<p align="center"><img src="Assets/setup-guide/custom-crosspost.png" alt="Custom Crosspost tab" width="680"></p>

Members send chosen announcements to a channel on their own server through their own webhook, set up with
`/crosspost setup`. **Run Custom Crosspost** switches it on or off; **Open For New Subscriptions** decides whether new
ones are taken, while the ones that exist keep running. Each subscription picks a layout there, with a preview:
**Normal**, the full announcement, or **Compact**, one small card per stream with a **Watch** button on the side.

Their webhook URLs are stored encrypted with a key tied to this Windows account. **Webhook Key** shows its state; use
**Show Recovery Code** and keep the code somewhere safe, it is the only way to take the subscriptions to another PC.
There, paste it into **Recovery Code To Restore** and click **Restore From Code**.

## Status Log
<p align="center"><img src="Assets/setup-guide/status-log.png" alt="Status Log page" width="680"></p>

Everything BsA wrote to Streamer.bot's log, plus what Streamer.bot itself reported about a BsA action — an error naming
it, or a script that would not compile. Filter by day, level, source and text; select a line to read it in full. Start
here when something is not posted.

## Backup & Restore
<p align="center"><img src="Assets/setup-guide/backup-restore.png" alt="Backup & Restore page" width="680"></p>

**Back Up Now** saves the window and copies `settings.json` into a dated folder, `BsA-Backup-<date>_<time>`. With
**Include Custom Crosspost Subscriptions** on, `BsA_Crosspost.json` and its key go along. Backups land in
`Announcements\Discord\Backups` unless **Backup Folder** names another place; a second drive, a USB stick or a folder
your cloud storage syncs outlasts a broken disk. A backup holds your bot token, webhooks and keys, so keep it the way you
keep a password.

To restore, pick a backup under **Restore** and click **Restore This Backup**. BsA first backs up what is in use
(`…-before-restore`), so a restore can be undone the same way. The backup's settings then appear in the window as unsaved
changes: look them over and **Save**. Crosspost subscriptions in the backup are put back right away. The crosspost key
only works under the Windows account that made it: on a new PC, bring the subscriptions back with the recovery code
under [Discord Bot → Custom Crosspost](#custom-crosspost).

---

# Create A Discord Bot

Needed for the slash commands, `/bsa setup`, the roles and a separate channel for ended messages. Webhooks work without
one.

* Go to [discord.com/developers/applications](https://discord.com/developers/applications) and click `New Application`
* Under `Bot`, go to `Privileged Gateway Intents`, enable `Presence Intent` and `Server Members Intent`, then save
  * `Message Content Intent` is not needed and can stay off: the bot runs on slash commands
* Under `Bot`, click `Reset Token` and paste the token into **Bot Token** under Discord Bot → Bot Presence
* Go to `OAuth2` → `OAuth2 URL Generator` and select the scopes `bot` **and** `applications.commands`
  * Without `applications.commands` the slash commands never show up in your server
* Tick `Administrator` under the `Bot Permissions` that appear
* Open the generated URL, pick your server and click `Authorize`

The bot registers `/bsa`, `/streamerfriends` and `/crosspost` by itself once it connects. If they do not appear, use
**Register Slash Commands Again** under Discord Bot → Bot Presence. Then run `/bsa setup` in your server.

All commands are listed in the [FAQ](FAQ.md#-discord-bot--commands).
