# Import

<p align="center"><img width="281" height="103" alt="The Import button in Streamer.bot" src="https://github.com/user-attachments/assets/2c17f5a0-15f3-4396-a277-a66638017fb3"></p>

Click `Import` in [Streamer.bot](https://streamer.bot/) and drag
[BetterStreamAnnouncements.sb](https://github.com/aaskjer/Better-Stream-Announcements/releases/latest) into the window, or paste the
[import string](Import-String.md). Click `Import`, then `Yes` on the popups that follow.

An update works the same way: import the new version over the old one. Your settings live in a file of their own
and stay as they are.

You get seventeen actions in the group `[BsA] - Better Stream Announcements`, nine timers and a queue named `BsA`:

| Action | What it is for |
|---|---|
| `[BsA] - .Settings` | Opens the Settings window. |
| `[BsA] - .Settings Host` | Builds the Settings window's pages and answers it. It has no trigger; leave it enabled. |
| `Broadcaster Online` | Your own go-live announcement. Twitch, YouTube and Kick start it through Streamer.bot's own stream events. |
| `Broadcaster Offline` | Turns it into the stream-ended message when you stop. |
| `Broadcaster (Other Platforms)` | Your own stream on Picarto, Owncast, Rumble and TikTok: checks them every 2 minutes and hands what it finds to `Broadcaster Online` and `Broadcaster Offline`. |
| `Streamer Friends (Twitch)`, `(YouTube)`, `(Kick)`, `(Owncast)`, `(Rumble)`, `(Picarto)`, `(TikTok)` | One per platform: checks your friends whenever its timer fires and announces them. |
| `[BsA] - Bot Presence` | Your own Discord, GameVox and Stoat bots: their connections, their status and the slash commands. Starts with Streamer.bot; its timer `[BsA] - Bot Presence` starts the bots again within two minutes when they are not running, after an import for example. |
| `[SF] - Presence Role Assign` | ISLIVE roles from Discord's own "Streaming" activity. |
| `[SF] - Self Role Assign` | `/streamerfriends`: members link their own streaming accounts, on Discord, GameVox and Stoat. |
| `[CC] - Custom Crosspost` | `/crosspost`: members subscribe a channel on their own server to your announcements. |
| `[CC] - Crosspost Dispatch` | Hands every new announcement to those subscriptions. |

Leave everything inside the `NO TOUCHY!` sub-action groups as it is. The one exception is the Delay in
`Broadcaster Online` while you test your own announcement ([Test It Before You Go Live](#test-it-before-you-go-live)).

The Settings window is built with [UIFramework](https://github.com/aaskjer/UIFramework-Streamer.bot). The first time you open it,
BsA asks to download `UIFramework.dll` from GitHub into Streamer.bot's folder; say **Yes** and it is there for every
extension that uses it. When an update of BsA needs a newer one (v3.2.4 needs 4.0.0), it asks again: **Yes** downloads it
and opens the window, **No** leaves the window closed, while your announcements keep running. If another extension has
already opened an older one, BsA says so; restart Streamer.bot once then.

## Switch On What You Use

Every action and timer comes switched on: leave them so in Streamer.bot. What runs is decided by the switches in the
Settings window, which are saved with your settings, so an update never changes them. These start switched off, so
nothing is posted before you have set it up:

- **Your own stream.** If BsA should announce it, switch on **Send 'Online' Announcement** on
  [Broadcaster → Online](#online) and **Send an 'Offline' Announcement** on [Broadcaster → Offline](#offline) once
  Discord, GameVox or Stoat has somewhere to post ([Where Announcements Go](#where-announcements-go)).
- **Your platforms.** Every platform has a switch under [Broadcaster → Platforms](#platforms). **Announce Twitch**,
  **Announce YouTube** and **Announce Kick** start switched on. If you stream on Picarto, Owncast, Rumble or TikTok,
  switch that platform on there and fill in your channel.
- **Streamer Friends.** Switch on the platforms your friends stream on, **Check Twitch** to **Check TikTok**, under
  [Streamer Friends → Platforms](#platforms-1).

**Run The Bot**, **Answer /streamerfriends**, **Watch Discord Presence** and **Run Custom Crosspost** start switched
on; they do nothing until a bot has its token.

`[BsA] - Bot Presence` has a timer of its own: every two minutes it starts the bots if they are not running, so they
come back by themselves after an import, or within two minutes of switching on **Run The Bot**. A running bot, or one
without a token, costs it nothing.

The `[BsA\SF]` timers fire whether their platform is switched on or not; a platform that is switched off says so once
in the log and does nothing else, as does one with nobody on its list. YouTube fires every 700 seconds to stay inside
Google's API quota, the others every 400.

---

# Setup

Go to `Actions`, select `[BsA] - .Settings`, right-click the `Test` trigger and choose `Test Trigger`. That opens the
Settings window. The first time, a short [tour](#tour) shows you around.

The pages sit in a sidebar: **Home**, **Broadcaster**, **Streamer Friends**, **Discord**, **GameVox** and **Stoat** on
top, **Backup & Restore**, **Status Log** and **About** at the bottom. Every page but Home and the bottom three has its
tabs along the top. The pills in the header say where your own announcements and the Streamer Friends ones go
(**Broadcaster → Discord · Stoat**; the tooltip says whether by bot or webhook), or what keeps them from going out:
switched off (**Broadcaster: off**, **Friends: off**) or nowhere to post. A third pill shows only while a bot has a
channel but no token (**Discord bot: no token**).

`Ctrl+F` or the magnifying glass finds any setting, note or page by a word in its name or help, and takes you there.
`Ctrl+S` or **Save** saves and keeps the window open, **Save & Exit** closes it, **Cancel** drops what you changed. The
footer counts your unsaved changes, a click on the number takes you from one to the next, and a dot marks every tab that
holds some. The buttons at the bottom left switch between the light and the dark theme, reset every setting, and take
back the last unsaved change on the page in view; once none is left, that button resets the page to its defaults. Nothing
changes until you save. The pen turns on the customise mode, where you can rename, move and hide fields and export or
import your settings.

Hover over a field to read what it does. Longer explanations sit in folds under their field: click **How do I create a
Discord webhook?**, **How do I make a GameVox bot?** or a question like it to open one. A setting that does nothing at the moment, because the switch it
depends on is off, is greyed out. Bot tokens, API keys, client secrets and webhook URLs show as dots; 👁 beside one shows it.
The folds that say how to get a key link the pages you need. Every setting is stored in
`Announcements\Discord\settings.json` next to Streamer.bot.

**Run The Bot** on the Discord, GameVox and Stoat pages runs that platform's bot only: switched off, it goes offline;
switched on, it comes online within two minutes. **Answer /streamerfriends** is the same per platform.

The four tabs that shape a message, **Broadcaster** and **Streamer Friends** → **Online** and **Offline**, have
**Preview in Browser** at the top right. It opens your browser with the message as Discord would show it, with the
settings as they are in the window, unsaved ones included. Nothing is posted. To see a real post in your channel, use the
[test buttons](#test-it-before-you-go-live) on the same tabs.

Most Discord picks can also be made from Discord itself: `/bsa setup` chooses channels, ping roles, ISLIVE roles and bot
admins from Discord's own menus, so you never copy an ID by hand. It needs [your own bot](#create-a-discord-bot).

## Tour
<p align="center"><img src="Assets/setup-guide/tour.png" alt="The first stop of the tour" width="680"></p>

Twelve short stops: Home, the pages, where to start on Broadcaster and Streamer Friends, the Discord, GameVox and Stoat
pages, search, Save and the Status Log. **Next** goes on, `Esc` ends it, and the **?** at the top right
starts it again.

## Home
<p align="center"><img src="Assets/setup-guide/home.png" alt="Home page" width="680"></p>

**Right Now** says whether BsA is ready to post, who is live (by name up to three, else per platform) and what it
posted last, and where. **Today** counts the announcements (yours and your friends'), errors and warnings in today's log
and names the last of each, its times in your own. **Setup** lists where your stream and your friends are posted, whether
your bots are online, your webhooks, how many Streamer Friends you have and the extras that are switched on. Right Now and
Setup follow the window as you type. **Help And Links** leads to this guide, the FAQ and the BsA thread on the
Streamer.bot Discord.

## Where Announcements Go

BsA posts to three places, each with a page of its own, and each one works on its own:

- **Discord**, through your own bot, through a webhook, or both. Announcements go out as Components V2 cards unless you
  switch **Components V2 Layout** off (Broadcaster → Online, Streamer Friends → Online).
- **GameVox**, through a webhook or your own GameVox bot. It gets the classic embed without the role mentions, which
  exist only on Discord. A webhook posts without buttons; the bot posts under its name and picture, with a **Watch
  Stream** button.
- **Stoat**, through a webhook or your own Stoat bot. Stoat shows the embed's author line, fields and footer as lines of
  text. Only the bot can show the stream's preview picture: Stoat takes pictures only when a bot account uploads them.

Set up any one of them, or all three. A target that is not set up, or that refuses a post, never holds the others back.
Your own announcements and the Streamer Friends ones have settings of their own, so they can go to different channels:
every page has a webhook and a bot channel for each of the two, all on its **Connect** tab.

### Connect
<p align="center"><img src="Assets/setup-guide/discord-bot.png" alt="Discord Connect tab" width="680"></p>

The first tab of the Discord, GameVox and Stoat pages holds everything that connects BsA to that platform. At the top, where to post:
**Broadcaster** on the left and **Streamer Friends** on the right, each with a bot channel and a webhook. Below that your
bot, and its status and profile.

- **A webhook** needs no bot: paste its URL into **Webhook**. **How do I create a Discord webhook?** (or GameVox, or
  Stoat) under it has the steps. **Post Through The Webhook** switches it off without losing the URL.
- **A bot** needs its token on the same tab: see [Discord](#discord), [GameVox](#gamevox) and [Stoat](#stoat). A
  **Channel-ID** for Broadcaster or Streamer Friends sends those announcements through it, and **Post Through The Bot**
  switches that off without losing the channel.

**What you fill in and leave switched on, posts.** With a bot channel and a webhook set up for the same announcements,
both post, each an announcement of its own that is updated, ended and deleted by itself. That is handy for a second server.
If you want one post, switch one of the two off.

### Test It Before You Go Live

**Send Test Announcement** on **Broadcaster → Online** and **Streamer Friends → Online** posts a made-up stream through
every bot and webhook set up for that page, with your texts, colors and layout, and says for each one whether it arrived or
why it was refused. **Send Test Ended Message** on the two **Offline** tabs ends that post the way a real one ends; click
it again after changing a setting to see it anew. A test carries **🧪 Test announcement** above the post, pings nobody, is
not crossposted, ignores your filters and leaves your real announcements alone. It is removed automatically 5 minutes
after it was sent or ended; **Remove Test Posts** deletes all tests right away. The two Send buttons save the window first.

Streamer.bot's own `Test Trigger` on a Twitch, YouTube or Kick trigger of `Broadcaster Online` or `Broadcaster Offline`
does the same: it posts or ends a test, never a real announcement.

**"The action 'Broadcaster Online' didn't start"?** That action waits two minutes before it posts, so that the platform has a
preview picture by then, and the test gives up after 15 seconds. In Streamer.bot, open `Broadcaster Online`, expand its
`NO TOUCHY!` group and switch off the **Delay** sub-action for the test. Switch it on again afterwards. The tests on the
Streamer Friends page don't need this.

## Broadcaster

### Platforms
<p align="center"><img src="Assets/setup-guide/broadcaster-platforms.png" alt="Broadcaster Platforms tab" width="680"></p>

A switch for each platform you stream on, and the keys it needs. Where your announcement is posted is set on the
Discord, GameVox and Stoat pages ([Where Announcements Go](#where-announcements-go)).

- **A switch per platform.** **Announce Twitch** to **Announce TikTok** decide which of your streams BsA announces. A
  platform you switch off is left out, and what you entered for it stays, greyed out, for when you switch it back on.
  Twitch, YouTube and Kick start switched on; Picarto, Owncast, Rumble and TikTok start switched off. If you switch a
  platform off while you're live there, its announcement is still ended. **Send 'Online' Announcement** on
  [Online](#online) switches all of them at once.
- **YouTube** needs a Google API key, **Kick** a Client ID and Client Secret of its own. The folds under the fields,
  **How do I get a Google API key?** and **How do I create a Kick app?**, go through it step by step. Twitch needs nothing
  here: it comes through Streamer.bot's own Twitch connection.
- **Other Platforms:** Streamer.bot only has stream events for Twitch, YouTube and Kick. For your own stream on
  Picarto, Owncast, Rumble or TikTok, switch the platform on and fill it in:
  - **Picarto:** your channel name. Picarto answers without a key; Client ID, Client Secret and Bearer Token are only
    for the day it starts refusing again (the log says so). You would get them at
    [oauth.picarto.tv](https://oauth.picarto.tv/), as the fold below the fields describes.
  - **Owncast:** your server's address.
  - **Rumble:** your channel's Live Stream API URL from `rumble.com/account/livestream-api`, and your channel page for
    the **Watch** button. A channel or video link in the API field doesn't work: Rumble tells the live state only through
    the API URL.
  - **TikTok:** your user name. TikTok has no API, so BsA reads TikTok's public live data, which TikTok can change at
    any time. TikTok shows no picture of the stream itself, so its announcement carries your profile picture.

  `Broadcaster (Other Platforms)` then looks every 2 minutes at the platforms that are switched on and hands what it
  finds to `Broadcaster Online` and `Broadcaster Offline`, so these streams are announced like the other three: the
  same places, texts, mentions and multistream card, with a color per platform on Online and Offline. It doesn't need
  Streamer Friends.
- **SteamGridDB** (optional) adds the game's box art on YouTube, Picarto, Owncast, Rumble and TikTok. They report no
  game, so it also takes **Game From Title** on [Online](#online). Twitch and Kick bring their own box art. Streamer
  Friends has a key field of its own, so each works without the other; the same key can go into both.

### Online
<p align="center"><img src="Assets/setup-guide/broadcaster-online.png" alt="Broadcaster Online tab" width="680"></p>

The post that goes out when you go live. Two switches at the top decide about it:

- **Send 'Online' Announcement** switches the announcement on or off, for all your platforms.
- **Update the Live Announcement** keeps title, game and viewer count current while you stream on Picarto, Owncast,
  Rumble or TikTok. Twitch, YouTube and Kick only tell BsA when you go live and when you end.

Below them:

- **Filters:** post only for certain categories, or for titles that contain one of your keywords, both separated by
  commas. Empty means always.
- **Mentions:** @everyone, @here or roles.
- **Embed Content:** game, box art, viewer and follower counts, tags. YouTube, Picarto, Owncast, Rumble and TikTok
  report no game; **Game From Title** takes it from your stream title instead, from the first part in brackets that
  looks like a game: `Hardcore day 3 [Minecraft]`, and the same with `( )`, `{ }`, `|pipes without spaces|` or
  `-- --`. Tags like `[DE]`, `[18+]`, `(Day 3)` or `(!discord)` are skipped. With a SteamGridDB key the game brings
  its box art too, and Broadcaster Offline reads the title the same way. Twitch and Kick keep their own game.
  **Show Uptime** adds how long you've been live under the viewer count, as of the post's last update, so it needs
  **Update the Live Announcement**. Twitch, YouTube and Kick only tell BsA when you go live and when you end, so the line
  shows on Picarto, Owncast, Rumble and TikTok, which BsA checks itself while you're live.
- **Embed Style:** publish the post to the servers that follow your announcement channel (**Auto Crosspost**), the card
  or the classic embed (**Components V2 Layout**), one card for all platforms when you multistream (**One Card for
  Multistreams**), the **Watch** button, and where the side bar's color comes from — your profile color, a random one,
  or a fixed color per platform, with **Fallback Embed Color** for a platform whose own color is empty. The button beside each color opens a picker.
- **Custom Preview (URL or File):** a picture of your own in place of the platform's preview, on every platform: a web
  address, or a PNG, JPG, GIF or WebP file on this PC, up to 10 MB. **Use Custom Preview** switches it off without
  emptying the field. When the picture can't be used, because the file is gone for example, the platform's own preview is
  shown. A Stoat webhook can't show pictures; the Stoat bot can.
- **Messages:** a line above the embed (**Hypeline Message**), a title of your own in place of your stream title
  (**Custom Stream Title**) and the embed's own text. All three take the placeholders `{user}`, `{title}`, `{game}`,
  `{url}` and `{viewers}`; click one of the buttons under a text to put it in. On a multistream card they hold the
  details of Twitch, else Kick, else YouTube.

**When your stream drops.** Back within the **Reconnect Window** (15 minutes), your announcement turns live again; the
second time within 30 minutes it says **Connection trouble**. Back within the **Session Cooldown** (1 hour) counts as a
break: the ended message turns live again too. After that, you get a new announcement. Both are under **Debug & Testing**
at the bottom of this tab, once **Show Debug / Testing Sections** is switched on under **About**.

**Send Test Announcement** posts it for real ([Test It Before You Go Live](#test-it-before-you-go-live)), and
**Preview in Browser** shows it without posting. Tabs on the page switch between your stream and a
Streamer Friend, live and ended, and between Twitch, YouTube and Kick. The button asks those platforms for your
channels and the first friend on each list, with the logins and keys you already set up, so the names, pictures, titles
and categories are the real ones; a stream that is live right now brings its viewers and its picture too. Notes above
the message say what is an example. Click the button again after a change.

<p align="center"><img src="Assets/setup-guide/preview-in-browser.png" alt="Preview in Browser" width="680"></p>

### Offline
<p align="center"><img src="Assets/setup-guide/broadcaster-offline.png" alt="Broadcaster Offline tab" width="680"></p>

What happens to that post when you stop. Two switches at the top decide about it:

- **Send an 'Offline' Announcement** decides whether anything happens. Off, nothing is changed or posted, and the live
  post stays as if you were still live.
- **Update the Live Announcement** decides how. On (the default), the live post turns into the stream-ended one. Off, a
  separate message is posted in the same channel and the live post stays, on Discord, GameVox and Stoat alike, through
  bots and webhooks.

The ended message pings no one: the mentions went out with the live post. Content, a VOD or channel button and the texts work as on Online, and **Show Stream Length** adds how long the stream ran ("Live for
3h 12m"), from when the platform says the stream started rather than from the announcement; on a multistream card, the
length of the platform that ended last. The card or embed follows Online's **Components V2 Layout**. **Embed Style** has
a color per platform and **Random Embed Color**, as on Online; **Standard Embed Color** wins over the platform colors
while it holds one, so empty it to give each platform its own. **Use My Profile Color** takes the color Online read when
you went live. An edited post keeps the **Hypeline Message** but not the mentions, since an edit pings no one. The texts
here take `{user}`, `{title}`, `{game}` and `{url}`, filled with the stream that ended.

**Include Game Box Art** and **Include Profile Picture** each decide on their own, and off means that picture is not
in the message. With both on, a card shows your profile picture beside the title and the box art beside game and
stream length; a classic embed has one place for a picture, so the box art takes it and the profile picture sits
small beside your name. With one of them on, that one is the picture.

## Streamer Friends

### Platforms
<p align="center"><img src="Assets/setup-guide/friends-platforms.png" alt="Streamer Friends Platforms tab" width="680"></p>

The platforms BsA checks for your friends. Where they are announced is set on the Discord, GameVox and Stoat pages,
in their **Streamer Friends** sections ([Where Announcements Go](#where-announcements-go)). **Check Twitch**, **Check YouTube** and so on switch a platform on or off
(see [Switch On What You Use](#switch-on-what-you-use)). The keys they need:

- **Twitch:** a Client ID and Client Secret of your own Twitch app. Streamer.bot's login only covers your own channel, not
  other people's.
- **YouTube:** a Google API key. **Kick:** a Client ID and Client Secret.
- **Picarto, Owncast, Rumble and TikTok**, under **Other Platforms**, need nothing. Picarto's Client ID, Client Secret
  and Bearer Token are only for the day it starts refusing lookups again.
- **SteamGridDB** (optional): box art for a friend's game on YouTube, Picarto, Owncast, Rumble and TikTok, with
  **Game From Title** on [Online](#online-1). Separate from Broadcaster's key; the same key works in both.

The folds under the fields say step by step how to get each key.

The Discord Server ID lives on [Discord → Connect](#connect); the roles, `/bsa setup` and the slash commands share it.

### Promotion
<p align="center"><img src="Assets/setup-guide/friends-promotion.png" alt="Streamer Friends Promotion tab" width="680"></p>

Who gets announced. Each platform has a list of its own, comma-separated:

| Platform | What to enter |
|---|---|
| Twitch, Kick, Picarto | The name from the channel URL: `twitch.tv/aaskjer` → `aaskjer` |
| YouTube | The channel ID, the `@handle`, or a link to the channel or one of its videos; `UC…\|Name` shows a readable name in the Discord menus |
| Owncast | The server address, e.g. `stream.example.org` |
| Rumble | `ApiUrl\|WatchUrl\|DisplayName`; only the API URL is required: your friend's own Live Stream API URL (`rumble.com/account/livestream-api`), since a channel or video link alone doesn't tell whether they are live |
| TikTok | The name from the profile URL: `tiktok.com/@aaskjer` → `aaskjer` |

With self-linking switched on ([Role Assign](#role-assign)), members add themselves with `/streamerfriends link` instead.

A platform that is switched off under Platforms is greyed out here, its list and its live roles alike, with a line
saying so: nobody on it is checked until you switch it on again.

**Multistreams:** **One Card for Multistreams** does for a friend what it does for your own stream: when the same friend is live on
several platforms, they get one card with a line, a viewer count and a **Watch** button per platform, and the mentions
go out once. BsA can't tell by itself that `foo` on Twitch and `foo_tv` on Kick are the same person, so list them
under **Multistream Friends**: one friend per entry, entries separated by `;`, and that friend's platforms as
`platform:name` joined by `|`, for example `twitch:foo|kick:foo_tv|youtube:@foo; picarto:bar|tiktok:bar`. Write each
name as it stands in that platform's Friends list above, since every channel still has to be there (Owncast by its server address, Rumble by its API URL, watch URL or
name); upper and lower case, `https://`, `www.` and a leading `@` don't matter. The channels of a listed friend get
the one card instead of their separate posts, never both; a friend who isn't listed keeps one post per platform. A platform that goes live more than 15 minutes after the card was
posted gets a post of its own (**Multistream Join Window (Minutes)**, under **Debug & Testing** below; 0: it joins any
time while the card is live). GameVox and Stoat get the classic embed
with the platforms as links.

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
**Show Uptime** adds how long the friend has been live under the viewer count, updated with every check; it needs
**Update Announcements**.
**Game From Title** works as on Broadcaster → Online: for a friend on YouTube, Picarto, Owncast, Rumble or TikTok, the
game comes from a bracketed part of their stream title, with its box art when there's a SteamGridDB key under
Streamer Friends → Platforms.

A friend can have a text of their own. In that platform's Streamer Friends action, add a `Set Argument` sub-action to the
group `Custom Messages` and name the variable after the friend. For the friend `aaskjer`:

- `%aaskjerOnlineMessage%`: only while they're live
- `%aaskjerOfflineMessage%`: only on the ended message
- `%aaskjerMessage%`: both, where there is none of the two above

Upper and lower case don't matter. A YouTube `@handle` goes in without the `@`, an Owncast friend by the server's host
name (`stream.example.orgMessage`), a Rumble friend by their display name. The text replaces **Generic Description** for
this friend and takes the same placeholders.

### Offline
<p align="center"><img src="Assets/setup-guide/friends-offline.png" alt="Streamer Friends Offline tab" width="680"></p>

What a friend's announcement turns into once they end: an ended message, with how long they were live if **Show Stream
Length** is on, and whether the announcement is removed **Hour(s) till removal** later — on Discord, GameVox and Stoat
alike — so the promotion channel stays clean. Under **Messages**, **Hypeline Message** is the line above it, **Custom
Stream Title** replaces their last title and **Generic Description** is the text under it (a friend's own text from
`Custom Messages` wins), with the same placeholders as on Online. **Embed Style** works as on Broadcaster → Offline: a
color per platform, and a **Standard Embed Color** that wins over them while it holds one. **Use Streamer's Profile
Color** colors it like the live one, except on Rumble and TikTok. **Clickable Title** (Embed Content, off by default)
makes the ended message's title a link to the friend's channel; off, it is plain text. **Include Game Box Art** and
**Include Profile Picture** work as on Broadcaster → Offline: each on its own, and both together on one message.

## Discord

### Bot

The webhooks and the bot's channels are explained under [Connect](#connect). On the same tab, your own Discord bot: **Run The Bot**, its token, your **Server ID** and the bot admins (users or roles; while empty,
everyone with **Manage Server** counts as one). The channels it posts into are at the top of the tab. Below the bot, the status and activity it
shows (**Set Bot Presence**), and its name, avatar, banner and description (**Bot Profile**): with **Manage Bot Profile** off, BsA
leaves them as they are on Discord. A webhook alone needs none of this, but the bot is what runs the slash commands and
the roles, and its token is what turns a `@name` in a stream title into a mention.

**Register Slash Commands Again** pushes `/bsa`, `/streamerfriends` and `/crosspost` to Discord once more, for example
after inviting the bot again. How to make the bot: [Create A Discord Bot](#create-a-discord-bot).

### Role Assign
<p align="center"><img src="Assets/setup-guide/role-assign.png" alt="Role Assign tab" width="680"></p>

- **Answer /streamerfriends** runs Self-Assign; with **Members May Link Themselves**, members add themselves to Streamer
  Friends with `/streamerfriends link`. Limit it to roles with **Exclusive Role ID(s)** (e.g. `Members`) if not
  literally everybody should be able to. These settings are Discord's; GameVox and Stoat have their own.
- **Watch Discord Presence** gives the ISLIVE roles below to members whose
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

## GameVox
<p align="center"><img src="Assets/setup-guide/gamevox-bot.png" alt="GameVox Connect tab" width="680"></p>

The same as Discord, for your GameVox server, with or without Discord: a webhook or your own GameVox
bot on **Connect**, the bot with its token, **Server ID**, admins, channels and the status and activity it shows. The bot answers
`/bsa help`, `status` and `refresh-presence`, and `/streamerfriends`. Its name and picture are set in GameVox's
developer portal. How to make it: [Create A GameVox Bot](#create-a-gamevox-bot).

**Role Assign** holds `/streamerfriends` for GameVox: its own **Members May Link Themselves**, channels, roles and admin
roles. There are no live roles on GameVox (a member of a GameVox cloud server holds one role only, so a live role would
take their own away), and `/crosspost` stays on Discord.

## Stoat
<p align="center"><img src="Assets/setup-guide/stoat-bot.png" alt="Stoat Connect tab" width="680"></p>

The same again for your Stoat server: a webhook or your own Stoat bot on **Connect**. The bot posts with
the stream's preview picture, which a Stoat webhook can't show, and keeps its display name, avatar, background and About
Me (**Bot Profile**). Stoat has no activity like "Playing …": **Status Text** is the whole line under the bot's name.
How to make it: [Create A Stoat Bot](#create-a-stoat-bot).

Stoat has no slash commands, menus or private answers for bots, so members type the commands as messages, everything in
one line: `/streamerfriends link twitch yourname`, `/streamerfriends unlink twitch yourname`, `/bsa status`. The bot
answers in the channel. **Role Assign** holds `/streamerfriends` for Stoat, with its own switch, channels, roles and
admin roles. Live roles from presence don't exist on Stoat, since Stoat shows no "Streaming" activity.

## Status Log
<p align="center"><img src="Assets/setup-guide/status-log.png" alt="Status Log page" width="680"></p>

Everything BsA wrote to Streamer.bot's log, plus what Streamer.bot itself reported about a BsA action — an error naming
it, or a script that would not compile. Filter by day, level, source and text; select a line to read it in full. Start
here when something is not posted.

## Backup & Restore
<p align="center"><img src="Assets/setup-guide/backup-restore.png" alt="Backup & Restore page" width="680"></p>

**Back Up Now** saves the window and copies what is ticked under **What To Back Up** into a dated folder,
`BsA-Backup-<date>_<time>`: the settings of each page, your tokens, keys and webhook URLs, the crosspost subscriptions with
their key, the member links from `/streamerfriends`, and how you arranged the window. Everything is ticked at first.
Backups land in `Announcements\Discord\Backups` unless **Backup Folder** names another place; a second drive, a USB stick or
a folder your cloud storage syncs outlasts a broken disk. Tokens and webhook URLs are saved as plain text: keep a backup the
way you keep a password, and untick **Tokens, Keys & Webhook URLs** before you give one to anyone.

To restore, pick a backup under **Restore**, choose the parts under **What To Restore** and click **Restore This Backup**.
What you untick, or what the backup doesn't hold, stays as it is. BsA first backs up what is in use (`…-before-restore`), so
a restore can be undone the same way. The settings then appear in the window as unsaved changes: look them over and
**Save**. Crosspost subscriptions and member links are put back right away, the window layout shows the next time you open
the window. The crosspost key only works under the Windows account that made it: on a new PC, bring the subscriptions back
with the recovery code under [Discord → Custom Crosspost](#custom-crosspost).

---

# Create A Discord Bot

Needed for the slash commands, `/bsa setup`, the roles and a separate channel for ended messages. Webhooks work without
one.

* Go to [discord.com/developers/applications](https://discord.com/developers/applications) and click `New Application`
* Under `Bot`, go to `Privileged Gateway Intents`, enable `Presence Intent` and `Server Members Intent`, then save
  * `Message Content Intent` is not needed and can stay off: the bot runs on slash commands
* Under `Bot`, click `Reset Token` and paste the token into **Bot Token** under Discord → Connect
* Go to `OAuth2` → `OAuth2 URL Generator` and select the scopes `bot` **and** `applications.commands`
  * Without `applications.commands` the slash commands never show up in your server
* Tick `Administrator` under the `Bot Permissions` that appear
* Open the generated URL, pick your server and click `Authorize`

The bot registers `/bsa`, `/streamerfriends` and `/crosspost` by itself once it connects. If they do not appear, use
**Register Slash Commands Again** under Discord → Connect. Then run `/bsa setup` in your server.

All commands are listed in the [FAQ](FAQ.md#-discord-bot--commands).

# Create A GameVox Bot

Needed for posting through a bot on GameVox and for `/bsa` and `/streamerfriends` there. A GameVox webhook works without
one.

* Sign in at [developers.gamevox.com](https://developers.gamevox.com/) and click `New application`
* Copy the bot token from the window that opens (GameVox shows it only once) and paste it into **Bot Token** under
  GameVox → Connect
* On the application's `Installation` tab, under `Default install settings`, tick `Server` with the scopes `bot` and
  `applications.commands` and the permissions **52224** (View Channel, Send Messages, Embed Links and Attach Files)
* Open the install link and pick your server. Leave the permissions ticked on the confirm screen: GameVox gives the bot
  its rights only now, as a group of its own, and no group can be given to it by hand later
  * A bot installed without them is online but posts nothing (`Missing Permissions` in the log): uninstall the app from
    the server, set the permissions and install it again. Its ID and your settings stay
* A new command is the server owner's alone at first: under `Server Settings` → `Integrations` in GameVox, give `/bsa`
  and `/streamerfriends` to the groups that should have them
* Switch on **Run The Bot**, and put your server's ID into **Server ID** (switch on the developer options in your
  GameVox settings, then right-click the server and copy its ID)

# Create A Stoat Bot

Needed for posting through a bot on Stoat, which brings the stream's preview picture, and for `/bsa` and
`/streamerfriends` there. A Stoat webhook works without one.

* In Stoat: `User Settings` → `My Bots` → `Create a new bot`, and give it a name
* Click `Copy Token` and paste it into **Bot Token** under Stoat → Connect
* Click `Copy Invite URL`, open it and add the bot to your server. Stoat gives it no role: it can read and post in your
  channels as every member can. To let it post where members can't, give it a role with View Channel, Send Messages,
  Send Embeds and Upload Files
* For the IDs, switch on `Settings` → `Advanced` → "Show 'copy ID' in context menus", then right-click the server, a
  channel, a member or a role and copy its ID
* Switch on **Run The Bot**
