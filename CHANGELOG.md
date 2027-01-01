# Changelog

All notable changes to Better Stream Announcements are documented here.

## v3.2.4 — Ended Messages the Same Everywhere, Clearer Help Texts

### Upgrade notes
- **Import the new version over the old one.** Twelve of the sixteen scripts carry new code. Your settings and your switches stay as they are.
- **The Settings window needs UIFramework 4.0.0.** The first time you open it, BsA asks to download it: answer **Yes**, and the window opens with it. Streamer.bot only has to be restarted if another extension has an older version open already; BsA tells you. With **No** the window stays closed, and your announcements keep running.
- **Switched off Update the Live Announcement on Broadcaster → Offline?** Then GameVox and Stoat now get the ended message as a second post as well. To keep one post per stream, switch it on.
- **Rearranged the Platforms tabs yourself?** Your own order stays. To get the new one, reset the layout in the window's customise mode (the pencil at the bottom left).

### Changed
- **Update the Live Announcement** on **Broadcaster → Offline** counts for Discord, GameVox and Stoat alike. Until now GameVox and Stoat changed the live announcement however it was set. Switched off, the live announcement stays there too and the ended message is a new post, which pings nobody. On, nothing changes. **Send Test Ended Message** follows the switch as well.
- **Names and commands stand out in the help texts.** Fields, switches, buttons, file names and commands such as `/streamerfriends link` have a look of their own in every tooltip, note and guide.
- **The guides for the keys are new.** How to get a Google API key, a Kick app, a Twitch application and a SteamGridDB key is described step by step as those sites have it today, checked against their own documentation and forms, and each guide links the pages you need.
- **The Platforms tabs are tidier.** Streamer Friends has Picarto, Owncast, Rumble and TikTok together under **Other Platforms**, as Broadcaster does, and on Broadcaster the platforms moved closer together.
- **Take back a change, find a change.** The arrow at the bottom left takes back the last unsaved change on a page, one per click, and resets the page once none is left. A click on "3 unsaved changes" takes you from one to the next. Both come with UIFramework 4.0.0.

### Fixed
- **A Picarto application of your own did nothing.** Picarto moved the address that hands out its tokens, so Client ID and Client Secret had no effect, for your own stream, your friends' and for self-linking. BsA uses the new address, and the guide says where Picarto keeps its applications. You still don't need one: Picarto answers without.
- **The help texts said Kick needs a SteamGridDB key for box art.** It doesn't: Kick brings its own.

### Documentation
- **Setup Guide and FAQ:** the ended message on GameVox and Stoat, SteamGridDB, UIFramework 4.0.0, and new pictures of seven pages.

## v3.2.3 — Clearer Switches for Your Own Stream

### Upgrade notes
- **Nothing to redo.** Import the new version over the old one: three of the sixteen scripts carry new code (the Settings window, Broadcaster Online and Offline). Only names and places changed; every switch stays as you set it.
- **Rearranged these tabs yourself?** Your own order stays. To get the new one, reset the layout in the window's customise mode (the pencil at the bottom left).

### Changed
- **The two switches that belong together stand side by side** at the top of **Broadcaster → Online** and **Broadcaster → Offline**, with names that say what they do:

| Tab | Before | Now |
|---|---|---|
| Online | Announce My Stream | **Send 'Online' Announcement** |
| Online | Update Announcements (Embed Style) | **Update the Live Announcement** |
| Offline | Edit Or Post When I End | **Send an 'Offline' Announcement** |
| Offline | Edit Live Announcement Instead (Embed Style) | **Update the Live Announcement** |

- **Their help texts say what on and off do.** On Offline, the first switch decides whether an ended message goes out at all, the second whether the live announcement turns into it or a new message is posted. GameVox and Stoat always change the live announcement.

### Documentation
- **Setup Guide and FAQ:** the new names, and new pictures of both tabs.

## v3.2.2 — Tests Stay Tests, and Clean Up After Themselves

### Upgrade notes
- **Nothing to redo.** Import the new version over the old one: eleven of the sixteen scripts carry new code (Broadcaster Online, Offline and Other Platforms, all seven Streamer Friends actions and the Settings window). Your settings and your switches stay as they are.
- **Used `Test Trigger` on `Broadcaster Online` to announce a stream by hand?** That is a test now: it pings nobody and is removed after 5 minutes. A stream of yours is announced by the platform's own event.

### Added
- **Test posts are removed automatically,** 5 minutes after they were sent or ended, on Discord, GameVox and Stoat, through bots and webhooks. **Remove Test Posts** still removes them right away. If Streamer.bot is closed in the meantime, they go after the next start: a friend's with the next check of that platform, your own with the next run of `Broadcaster (Other Platforms)`.

### Changed
- **A trigger fired by hand is a test.** Right-click → `Test Trigger` on a Twitch, YouTube or Kick trigger of `Broadcaster Online` or `Broadcaster Offline` used to count as a real go-live or a real end. Now it posts, or ends, a test announcement, as the buttons in the Settings window do: no ping, no crosspost, and your real announcements stay untouched.
- **Remove Test Posts for your own stream** no longer waits for the two-minute **Delay** in `Broadcaster Online`.

### Fixed
- **Your next stream wasn't announced, but its ended message came.** After a `Test Trigger` on `Broadcaster Online`, or when the end of a stream was missed, BsA took you for still live and left out the next go-live. It now sees by the stream itself that it is a new one: on Twitch and Kick by the start time that comes with the go-live, on YouTube by the video. That works without API keys. A short break still brings your old announcement back, as set under **Reconnect Window** and **Session Cooldown**.

### Documentation
- **Setup Guide and FAQ:** when test posts disappear, and what `Test Trigger` does.

## v3.2.1 — A Tidier Connect Tab, Help When a Test Doesn't Start

### Upgrade notes
- **Nothing to redo.** Import the new version over the old one: only `[BsA] - .Settings Host` carries new code. Your settings and your switches stay as they are.
- **Rearranged the Connect tab yourself?** Your own order stays. To get the new one, reset the layout in the window's customise mode (the pencil at the bottom left).

### Changed
- **The Connect tab of Discord, GameVox and Stoat starts with where to post.** **Broadcaster** and **Streamer Friends** stand side by side at the top, each with its bot channel and its webhook together. The bot follows below at full width, then its status and profile. The separate **Broadcaster Webhook** and **Streamer Friends Webhook** sections are gone; their settings are the same.
- **"The action 'Broadcaster Online' didn't start"** after **Send Test Announcement** now names the most likely reason: the action's two-minute **Delay**, hidden in its `NO TOUCHY!` group. Switch it off for the test and on again afterwards.

### Documentation
- **Setup Guide and FAQ:** what to do when a test of your own announcement doesn't start, and new pictures of the three Connect tabs.

## v3.2.0 — Test Announcements, Your Own Preview Picture, Streams That End Unseen

### Upgrade notes
- **Import the new version over the old one.** Fifteen of the sixteen scripts carry new code (all but `[BsA] - .Settings`). Your settings and your switches stay as they are.
- **Bot and webhook both set up? Now both post.** **Webhook With The Bot** is gone, and with it its default, under which the webhook stayed quiet while the bot posted. Whatever is filled in and switched on posts. If you want one announcement only, switch off **Post Through The Webhook** or **Post Through The Bot** on the **Connect** tab of the Discord, GameVox or Stoat page, for Broadcaster and Streamer Friends each.
- **The Settings window needs UIFramework 3.8.5** and offers to download it the first time you open it.
- **Some settings moved:**
  - The **Webhooks** and **Bot** tabs of Discord, GameVox and Stoat are one tab, **Connect**.
  - **One Card for Multistreams** and **Multistream Friends** for Streamer Friends are on **Promotion** instead of Online.
  - Both **Multistream Join Window (Minutes)** settings are under **Debug & Testing**.
  - **Show Debug / Testing Sections** is on the **About** page.
- **Custom Preview now counts for every platform** and comes before the platform's own picture. Before, YouTube never used it, and Picarto, Owncast, Rumble and TikTok only without a picture of their own. If your field is filled in and you don't want that, switch off **Use Custom Preview**.
- **Left the crosspost subscriptions out of your backups?** That switch is gone; they are ticked again under **What To Back Up**.

### Added
- **Test announcements.** **Send Test Announcement** on Broadcaster → Online and Streamer Friends → Online posts a made-up stream through every bot and webhook set up there, and lists for each whether it arrived or why it was refused. **Send Test Ended Message** on both Offline tabs ends it the way your real announcements end, and **Remove Test Posts** deletes the tests again. A test pings nobody, isn't crossposted and leaves your real announcements alone.
- **A preview picture from your PC.** **Custom Preview (URL or File)** on Broadcaster → Online takes a PNG, JPG, GIF or WebP file up to 10 MB as well as a web address. **Use Custom Preview** switches it off without emptying the field.
- **Choose what a backup holds.** **What To Back Up** and **What To Restore** list the pages, tokens and keys, crosspost subscriptions, member links and the window layout. What you leave out of a restore stays as it is. Member links and the window layout are new in a backup.
- **Reconnect Window and Session Cooldown for your own stream,** as Streamer Friends has them (Broadcaster → Online → Debug & Testing). Back within 15 minutes counts as a lost connection, back within an hour as a break; both turn your old announcement live again. Before, it was a fixed 20 minutes.
- **A text of its own for live and for ended.** Beside `%NameMessage%`, one friend can have `%NameOnlineMessage%` and `%NameOfflineMessage%`.
- **Buttons for the placeholders** under every message text: a click puts `{user}`, `{title}` and so on in.

### Changed
- **Bot and webhook are independent of each other.** Each posts, updates, ends and deletes its own announcement.
- **Home** shows errors and warnings apart, whose announcements were posted, whether your bots are really online, and your webhooks. A few warnings no longer turn it orange.
- **The help texts** in the Settings window are shorter, with examples, and the longer explanations are folds.

### Fixed
- **A stream that ended while Streamer.bot was closed** kept the next one from being announced. BsA now sees that it is another stream, ends the old announcement and posts a new one, for you and for your friends.
- **You stayed "live" after your stream ended.** A go-live that was still waiting when the stream ended brought the announcement back afterwards. The end now drops every go-live before it.
- **A dropped connection cost you the announcement.** BsA tries again right away, and your own announcement up to five more times about 2 minutes apart while you're still live. A bot's post on Discord can't appear twice that way.
- **A friend you took off the list, or whose platform you switched off, while they were live** kept a live announcement forever. It is ended now.
- **A friend who went live again while their old post waited to be deleted** wasn't announced.
- **A damaged or empty `settings.json` stopped every action.** They now read the copy of the save before it, and the log says so.

### Documentation
- **Setup Guide:** the Connect tab, test announcements, the new Backup & Restore, all moved settings, and new pictures of the window. The import brings seventeen actions, not sixteen.
- **FAQ:** double posts, test announcements, your own preview picture and what happens when your stream drops. Corrected: how the ended message of a friend works, how many stops the tour has, and that nothing has to be switched on in Streamer.bot on a new PC.
- **Links to UIFramework** lead to its repository again.

## v3.1.3 — Box Art and Profile Picture on Ended Messages, Picarto Pictures on Stoat

### Upgrade notes
- **Nothing to redo.** Import the new version over the old one: twelve of the sixteen scripts carry new code (Broadcaster Online, Offline and Other Platforms, all seven Streamer Friends actions, Self Role Assign and the Settings window). Your settings and your switches stay as they are.
- **Installed v3.1.3 on its first day? Import it once more.** The download was replaced on 2026-12-25, a few hours after the release: it now also brings a switch for each of your own platforms (see Added). The version number is the same, so an install that already says v3.1.3 shows no update notice.
- **Check My Other Platforms is now four switches.** **Announce Picarto**, **Announce Owncast**, **Announce Rumble** and **Announce TikTok** on Broadcaster → Platforms each take over what **Check My Other Platforms** was set to, so nothing stops or starts with the update. Switch off the ones you don't stream on. **Announce Twitch**, **Announce YouTube** and **Announce Kick** are new and start switched on.
- **Want the profile picture on ended messages? Switch it on.** The small profile picture beside the name used to be on every ended message, whatever **Include Profile Picture** said. Now the switch decides, and it starts switched off: without it, an ended message carries no profile picture. It is on Broadcaster → Offline and on Streamer Friends → Offline.

### Added
- **A switch for each of your own platforms.** Broadcaster → Platforms has **Announce Twitch**, **Announce YouTube**, **Announce Kick**, **Announce Picarto**, **Announce Owncast**, **Announce Rumble** and **Announce TikTok**, as Streamer Friends has its Check switches. A platform you switch off is left out, and what you entered for it stays: the key, the channel, the API URL. Before, the only way to leave a platform out was to empty its fields.
  - **Check My Other Platforms is gone.** It switched Picarto, Owncast, Rumble and TikTok together; each has its own switch now.
  - **Twitch, YouTube and Kick start switched on,** as they were always announced. **Picarto, Owncast, Rumble and TikTok start switched off** on a new install and take over the old switch on an update.
  - **Switched off while you're live there:** the announcement that is up is still ended, not left live.
  - **Announce My Stream** (Online tab) still switches all of your announcements at once. With every platform switched off, the pill at the top says **Broadcaster: off**.

### Changed
- **Box art and profile picture, both on one ended message.** **Include Game Box Art** and **Include Profile Picture** on Broadcaster → Offline and Streamer Friends → Offline shared one place for a picture: with both switched on, a friend's ended message showed the profile picture and no box art, your own the box art alone. Now each switch decides on its own:
  - **Both on:** a card (Components V2) shows the profile picture beside the title and the box art beside game and stream length. A classic embed has one place for a picture: the box art takes it and the profile picture sits small beside the name. GameVox and Stoat get the same.
  - **One on:** that one is the picture.
  - **Off means not in the message.** Before, a switched-off profile picture still sat beside the name, and your own ended message put it in place of a box art that wasn't found. Now a game without box art leaves the place empty unless **Include Profile Picture** is on.
- **Preview in Browser** draws the ended message the same way.

### Fixed
- **A Picarto announcement on Stoat had no preview picture.** Stoat shows a picture only when the bot uploads it, so BsA fetches it first. That fetch named no program it came from, and Picarto's picture server answers such a request with a check page instead of the picture. BsA now names itself on every fetch of this kind: preview pictures and logos for Stoat, Owncast servers, Rumble's API.

### Documentation
- **README:** the animated preview shows real announcements now, from six platforms, as Discord, GameVox and Stoat show them.
- **Setup Guide:** the two picture switches on Broadcaster → Offline and Streamer Friends → Offline; the platform switches on Broadcaster → Platforms, with a new screenshot.
- **FAQ:** why an ended message has no profile picture any more, and how to get it back; how to leave out a platform without deleting what you entered.

## v3.1.2 — Uptime on Live Announcements, Stricter With What Others Send

### Upgrade notes
- **Nothing to redo.** Import the new version over the old one: thirteen of the sixteen scripts carry new code (Broadcaster Online and Offline, all seven Streamer Friends actions, Custom Crosspost, Bot Presence, Self Role Assign and the Settings window). Your settings and your switches stay as they are.
- **Is your bot in more than one server? Save the Server ID.** `/bsa` and `/streamerfriends` now answer only on BsA's own server: the one saved as **Server ID** on the Discord, GameVox or Stoat page or, while none is saved, the only server the bot is in. In several servers without a saved ID, the bot answers that the ID is missing.
- **Look at Admin User/Role (IDs).** An entry there that is no ID used to count as no entry, which left `/bsa` to everyone with Manage Server. Now it closes `/bsa` to everyone until it is corrected, and the log says so.

### Added
- **Uptime on the live announcement.** **Show Uptime**, beside **Include Viewer Count** on Broadcaster → Online and on Streamer Friends → Online, adds how long the stream has been running: "⏱️ Uptime **3h 12m**" under the viewer count on a card, an **Uptime** field on a classic embed, and the same line on a multistream card. GameVox and Stoat get it as text. The ended message keeps its "Live for 3h 12m".
  - **It is the time as of the announcement's last update,** like the viewer count beside it. So it needs **Update Announcements**, is greyed out without it, and is left out in a stream's first minute.
  - **Streamer Friends:** updated with every check of the platform.
  - **Your own stream:** on Picarto, Owncast, Rumble and TikTok, which BsA checks itself while you're live. Twitch, YouTube and Kick tell BsA when your stream starts and when it ends, so that announcement isn't edited in between and shows no uptime; a multistream card gets it when another platform joins.

### Fixed
- **A member's link could make BsA call addresses on your PC or in your home network.** An Owncast server a member links with `/streamerfriends link`, the logo that server names, a Rumble API URL and a picture uploaded to Stoat were fetched wherever they pointed, redirects included. Now they are fetched from the public internet only, every redirect is checked, and an answer over the size limit is not read. A Rumble entry is asked at rumble.com only. An Owncast server you typed into the friends list yourself may still be one at home.
- **A linked account could become another member's.** The friends lists are comma lists with `:` or `|` between an account and its member, and an account name that carried one of them turned into a second entry or changed someone else's. `/streamerfriends link` now takes only what an account can be: letters, digits, `_`, `.` and `-`; for Owncast a server address and nothing after it; for Rumble a rumble.com link.
- **A stream title could ping your server.** A friend's name, title and game are text somebody else wrote. `@everyone`, `@here` and role, member or channel mentions in it now show as typed and ping no one, `](` can no longer turn a name into a link, and a title is one line of a sane length. A role that is listed but not mentioned (**Mention @Role(s)** off) can no longer be pinged by a text that names it.
- **`/bsa` worked from any server the bot is in.** Manage Server on another server was taken for permission on yours, so `/bsa setup` from there could name its own bot admins. The upgrade notes say what counts as BsA's own server now. On GameVox and Stoat the same holds, and the server owner who may use it is the owner of BsA's own server.
- **A GameVox or Stoat member's link was lost.** On platforms that put a `:` between account and member, the member's mark was read as part of the account name: the member's own link was never found again, and anyone could link the account anew.
- **`/streamerfriends unlink` took friends off the list that you had entered yourself.** An account that was on your list before a member linked it stays there; unlinking takes back the link only.
- **One wrong name in the Twitch friends list cost every friend the check.** Twitch refuses a whole request when one login in it is no login (a link, a name with a space). Such an entry is now left out and named in the log.
- **A post too long for Discord was refused on every try.** Every announcement is cut to Discord's limits before it goes out, the longest text first: 4000 characters on a card, each part's own limit on a classic embed.

### Documentation
- **Setup Guide:** Show Uptime on Broadcaster → Online and Streamer Friends → Online, with new pictures of both tabs.
- **FAQ:** the uptime, and why your own Twitch, YouTube or Kick announcement shows none; what `/bsa` wants when the bot is in several servers.

## v3.1.1 — Imports Keep Your Switches, Bots Come Back, A Tidier Home

### Upgrade notes
- **Switch on once what you use.** The switches in the Settings window are saved with your settings now, instead of switching the actions in Streamer.bot. After this update they start from their defaults: **Announce My Stream**, **Edit Or Post When I End**, **Check My Other Platforms** and every Streamer Friends platform, **Check Twitch** to **Check TikTok**, are off; **Run The Bot**, **Answer /streamerfriends**, **Watch Discord Presence** and **Run Custom Crosspost** are on. Open the Settings window, switch on what you use and save. From then on an import never changes them.
- **Every BsA action and timer comes switched on, and stays on.** Leave them so in Streamer.bot: BsA decides by your switches what runs, and an action switched off there does nothing. `[BsA] - Bot Presence` gets a timer of its own, `[BsA] - Bot Presence`. Your other settings stay as they are.
- **The Settings window needs UIFramework 3.6.0**, for the new About page. `[BsA] - .Settings` offers the update when the window opens.

### Changed
- **A tidier Home page.** **Right Now** has three lines: whether BsA is ready, who is live (by name up to three, else per platform) and what it posted last, and where, without message IDs. **Today** counts announcements, warnings and errors and names the last problem, its UTC times in your own. A new box, **Setup**, lists where announcements go, which bots have a token, how many Streamer Friends you have and the extras that are switched on. A layout of your own still wins: **Reset layout** in the edit mode (the pencil at the bottom left) brings the new one.
- **The bot comes first on the Bot tabs.** On Discord, GameVox and Stoat, the bot itself (Run The Bot, token, Server ID, admins) now stands above the Broadcaster and Streamer Friends channels. Under GameVox → Bot Presence, **Set Bot Presence** and **Activity Type** share a line.
- **Switches that are settings.** **Announce My Stream**, **Check Twitch** to **Check TikTok**, **Run The Bot** and the other switches are saved in `settings.json` and read by the scripts, so they are part of Save and Cancel like everything else. **Run The Bot** and **Answer /streamerfriends** now work per platform: switched off on the GameVox page, only the GameVox bot goes offline or stops answering. **/streamerfriends** and **/crosspost** switched off say so instead of not answering, and **Run Custom Crosspost** off holds every announcement back from the subscriptions. **Enable Check For Discord Presence** is now **Watch Discord Presence**, one switch where there were two. Home → **Setup** names a bot or a platform that is switched off.
- **Header pills that say something.** The pills for your own stream and your friends name where the announcements go (**Broadcaster → Discord · Stoat**, by bot or webhook in the tooltip), or what keeps them from going out: switched off (**Broadcaster: off**, **Friends: off**) or nowhere to post. A third pill shows only while a bot has a channel but no token (**Discord bot: no token**).
- **The Settings window opens smaller**, at 750 × 700 instead of 940 × 700. It still widens by itself when the header needs more room.
- **A new About page.** Under the version, a line on what BsA does; the credits (Responsible, Built for, Thanks) with links to Streamer.bot, nate1280 and Sorylokan; and the links in two columns, **Help** (Setup Guide, FAQ, BsA on the Streamer.bot Discord) and **Project** (GitHub, Releases, reporting a problem, UIFramework, Streamer.bot).
- **"Twitch isn't missing"** on Broadcaster → Platforms moved from Kick to YouTube.

### Fixed
- **The bots come back by themselves after an import.** An import, or a save of the `[BsA] - Bot Presence` script, unloads the code that runs the Discord, GameVox and Stoat bots, and only the next start of Streamer.bot ran it again, so the bots stayed offline until then. The timer `[BsA] - Bot Presence` now looks every two minutes and starts them when they are not running; a running bot costs it nothing and it says nothing then. A bot that was stopped, or whose token was refused, is left as it is, and a missing token is said once instead of every two minutes.
- **An import no longer switches anything on or off.** Streamer.bot sets every action and timer as the import has them, so each update switched Owncast, Rumble, Picarto, TikTok and your own announcements off again, and a platform you had switched off, such as Kick, back on. The import now brings everything switched on, and your switches in `settings.json` decide.
- **Stable releases only** on the About page now holds for BsA too: `[BsA] - .Settings` offers a UIFramework update only once it is a stable release, and its question says whether an update is a pre-release. The settings action is UIFramework's settings action 1.1.0 (it was 1.0.1).
- **Run The Bot switched on starts the bot, and switched off stops it,** within two minutes and without a restart of Streamer.bot. Before, it only switched the action, so a bot waited for Streamer.bot's next start, and one switched off stayed online until then.

## v3.1.0 — GameVox and Stoat Bots

### Upgrade notes
- **Nothing to redo.** Import the new version over the old one: all sixteen scripts carry new code, `[BsA] - Discord Bot Presence` is renamed `[BsA] - Bot Presence` by its ID (so its triggers stay), and your settings stay as they are. Until you import, the other actions still find it under its old name.
- **The Settings window needs UIFramework 3.3.0**, for the sections side by side. `[BsA] - .Settings` offers the update when the window opens.
- **Owncast, Rumble, Picarto and TikTok come switched off**, and an import over an existing install switches them off again. If you announce friends there, switch them on again with **Check Owncast** and so on under **Streamer Friends → Platforms**. **Check that `Broadcaster Online`, `Broadcaster Offline` and `Broadcaster (Other Platforms)` are enabled afterwards** if BsA announces your own stream: they come switched off in the import as well.
- **Post To Discord/GameVox/Stoat switched off no longer stops the bot**: it is the webhook's switch now, **Post Through The Webhook**. If you switched one off to keep that platform quiet altogether, also switch off **Post Through The Bot** on its Bot tab.
- **Streamer Friends' ended messages lose their title link** until **Clickable Title** is switched on.
- **GameVox bot:** install it with the permissions 52224 (View Channel, Send Messages, Embed Links, Attach Files). GameVox gives an app its rights only at install, as a group of its own that can't be given by hand later; a bot installed without them is online but posts nothing ('Missing Permissions'). Uninstall it from the server and install it again with the permissions set.
- **GameVox bot:** a new command is the server owner's alone at first. Under Server Settings → Integrations in GameVox, give `/bsa` and `/streamerfriends` to the groups that should have them.
- `SE_ChannelId`, `SE_MentionEveryone`, `SE_MentionHere`, `SE_MentionRoles` and `SE_RoleIds` are no longer read.

### Added
- **GameVox bot** (new **GameVox** page). Your own bot on GameVox, beside the Discord bot or without one:
  - it shows the status and activity from its **Bot** tab;
  - it answers `/bsa help`, `status` and `refresh-presence`, and all of `/streamerfriends`, on your GameVox server;
  - `/streamerfriends` has its own switch, channels, roles and admin roles on the **Role Assign** tab;
  - with a **Channel-ID** for Broadcaster or Streamer Friends on its **Bot** tab, announcements go to GameVox through the bot: under its name and picture, with a **Watch Stream** button while live. Messages the webhook posted earlier keep going through the webhook.

  Live roles and `/crosspost` stay on Discord; the bot's name and picture are set in GameVox's developer portal.
- **Stoat bot** (new **Stoat** page). Your own bot on Stoat, beside the other bots or without them:
  - it shows the status and status text from its **Bot** tab, and keeps its display name, avatar, background and About Me (**Bot Profile**);
  - it answers `/bsa help`, `status`, `refresh-presence` and `reload-profile`, and `/streamerfriends`, typed as messages in your Stoat server: Stoat has no slash commands, buttons or private answers, so the bot replies in the channel, and `/streamerfriends link twitch yourname` takes everything in one line;
  - `/streamerfriends` has its own switch, channels, roles and admin roles on the **Role Assign** tab;
  - with a **Channel-ID** for Broadcaster or Streamer Friends on its **Bot** tab, announcements go to Stoat through the bot: under its name and picture, and **with the stream's preview picture**, which a Stoat webhook can't show. Messages the webhook posted earlier keep going through the webhook.

  Live roles from presence and `/crosspost` stay on Discord.
- **Webhook With The Bot** (Webhooks tab of the Discord, GameVox and Stoat pages, for Broadcaster and Streamer Friends each). What a webhook does while the bot posts as well:
  - **Off** (default): nothing, the bot posts alone, as before;
  - **Fallback**: the webhook posts whenever the bot can't (offline, no access, refused);
  - **Also**: the webhook posts an announcement of its own beside the bot's, for example into another server, and updates, ends and deletes it like the bot's.

  A bot post that got no answer in time may still have gone through, so the webhook never posts it a second time.
- **A switch of its own for each bot and each webhook.** **Post Through The Bot** and the bot's **Channel-ID** sit on the **Bot** tab of the Discord, GameVox and Stoat pages; **Post Through The Webhook** (formerly Post To Discord/GameVox/Stoat) on the **Webhooks** tab now switches only the webhook.
- **Clickable Title on the ended message** (Streamer Friends → Offline → Embed Content, off by default). Off, the title of a friend's ended message is plain text; on, it links to their channel as before. Card, classic embed, GameVox, Stoat and the multistream ended card alike.

### Changed
- **'[BsA] - Discord Bot Presence' is now '[BsA] - Bot Presence'**: one action runs the Discord, GameVox and Stoat bots. Its log lines say `[BsA/Bot Presence]`.
- **Where the announcements go moved to the Discord, GameVox and Stoat pages.** The webhooks moved from Broadcaster → Platforms and Streamer Friends → Platforms to the new **Webhooks** tab of each page, the bot's channel IDs to its **Bot** tab (formerly Bot Presence), each with a section for Broadcaster and one for Streamer Friends. The Platforms tabs keep the platforms' keys. Nothing needs to be entered again.
- **The Discord Bot page is now called Discord**, as it holds the webhooks as well as the bot.
- **One "How do I create a webhook?" per page**, and the Stoat page explains where to find the Server ID, as Discord and GameVox do.
- **The ended message honours Edit Live Announcement Instead with a webhook too.** Through a webhook, the live announcement was always edited into the ended message; switched off, a new message is posted now, as with the bot.
- **Fallback Embed Color on the Offline tabs is now called Standard Embed Color**, since while it holds a color it is used for every ended message.
- **A tidier settings window.** On the Bot tabs of the Discord, GameVox and Stoat pages the bot's Broadcaster and Streamer Friends channels come first; Mentions come before Filters on the Online tabs; on Streamer Friends → Platforms SteamGrid DB follows Picarto, and on Broadcaster → Platforms Owncast follows Rumble. Paired fields share a line (the Self-Assign channels and roles, Custom Crosspost's limits and roles, the webhook key's recovery code), and the section with the Announce/Edit switch on Broadcaster's Online and Offline tabs is called Broadcaster. Sections stand side by side: Broadcaster and Streamer Friends on the Discord, GameVox and Stoat pages, Bot Presence and Bot Profile, the platforms on both Platforms tabs, Mentions and Filters, the ISLIVE roles of Twitch, YouTube and Kick, Right Now and Today, Backups and Restore. A layout of your own from the customise mode still wins.
- **`/streamerfriends` settings per platform.** Discord keeps its settings on Discord → Role Assign; GameVox and Stoat each have their own on their page. `/streamerfriends service on|off` opens or closes the platform it is used on.
- **Picarto needs no keys.** Picarto answers the channel lookups without a token and no longer offers applications to ordinary accounts, so Client ID, Client Secret and Bearer Token are optional, for Broadcaster and Streamer Friends alike.
- Every script now opens and closes with a block naming its version, its slash commands and the project's links.

### Fixed
- **`<3`, `<-`, `>>>` and other special characters stay in the title link.** A `<` leaves the link only where it opens one of Discord's codes (`<t:…>`, `<@…>`, `<:emoji:id>`); symbols such as ★ ♪ ° → ✓ ♥ ❤ stay linked. Only real emoji (❤️ ✨ ⚡ ©, `:fire:`) sit between the links, because Discord doesn't allow them in a bot's link.
- **A classic embed's title no longer turns into markdown.** `||so||` in a title made a spoiler and `**` bold text when **Components V2 Layout** was off; the title now reads exactly as on the stream. (The card already did this; GameVox and Stoat always showed the title as plain text.)
- **`{title}` in your own texts no longer turns into markdown on Discord.** A stream title put into the line above the post or the description with `{title}` is escaped there, so its `||so||`, `**` or `@everyone` read as written; your own markdown around it (`**{title}**`) still works. GameVox and Stoat get the text as before.
- **Closing Streamer.bot no longer waits on an open settings dialog.** The settings action is UIFramework's 1.0.1 stub (UIFramework 3.0.4): a message box nobody answered closes with Streamer.bot.
- **The Discord bot goes offline cleanly when Streamer.bot closes.** Its gateway connection is closed on exit instead of being dropped, so the bot no longer shows online for a while afterwards.
- **Failed requests say why in the log.** Streamer Friends and Broadcaster (Other Platforms) logged a network error as "One or more errors occurred" and a timeout as "A task was canceled" (in Streamer.bot's language). They now log the cause itself, and a timeout as `no answer in time (timed out)`.
- **Kick friends' announcements show the stream preview again.** Kick now hands out its preview as `web.kick.com/api/v1/channels/<id>/thumbnail.jpeg?height=720`, which answers the `t=` BsA added to refresh the picture with 400 Bad Request, so Discord showed "image not found" and Stoat got no picture. A URL that already has parameters is now left as it is; Kick lets it be cached for 60 seconds only, so it still refreshes.
- **Broadcaster Online sends the YouTube API key in the `X-Goog-Api-Key` header** instead of the URL.
- **TikTok friends and your own TikTok are seen again.** TikTok now answers the live page with a verification page from some addresses. The live state comes from the room call TikTok's own web app uses instead, with the page as the way back. A name with no TikTok account behind it now says so in the log.
- **YouTube friends with a long-running stream are announced.** Only a channel's 5 latest uploads were checked, so a stream running for days behind newer uploads or Shorts was never seen. Now the 50 latest count, at no extra quota: an upload or finished stream is asked about only once.
- **YouTube Friends takes links too**: a channel link, an @handle link or a link to one of the channel's videos.
- **Picarto works again, with its viewer counts and preview pictures.** A token Picarto refuses is dropped instead of stopping the check. Your own Picarto channel was turned away by Picarto's edge for sending no User-Agent; it sends one now. Viewer counts show again (Picarto calls them `viewers`), and so does the stream preview: Picarto serves it from the server the stream runs on now, and the old address answers with an error.
- **GameVox shows descriptions without stray markdown.** GameVox shows `*so*` with its asterisks, so the GameVox copy drops the markdown in the description and in field values; a link keeps its address in brackets.
- **A Rumble video or channel link in Rumble Friends, or in your own Live Stream API URL on the Broadcaster page,** is skipped with one clear log line instead of failing every cycle: Rumble tells a live state only through the channel's own Live Stream API URL.
- **`/streamerfriends link` takes Picarto, TikTok and YouTube accounts again.** A Picarto account was refused without a Picarto token, which Picarto no longer hands out, and Picarto's edge turned the lookup away for sending no User-Agent; it needs neither now. A TikTok account is checked through TikTok's public live data first, with the profile page as the way back. A YouTube video or live link is looked up as the channel that published it, instead of as an @handle named "watch". A Rumble page link gets an answer that names the URL Rumble needs.
- **The note that Twitch needs credentials of its own sits under Twitch** on Streamer Friends → Platforms; it showed under TikTok.

### Removed
- **The ended message's own channel** (Broadcaster → Offline: Channel-ID and its mentions). The ended message goes where the live announcement is, and pings no one: the mentions went out with the live announcement.
- **Native unfurl** for your own announcements, which nobody used.

## v3.0.1 — Mentions in Stream Titles

### Upgrade notes
- **Nothing to redo.** Import the new version over the old one: twelve of the sixteen scripts carry new code (Broadcaster Online and Offline, all seven Streamer Friends actions, Custom Crosspost and the two Settings actions), and your settings stay as they are.
- **The Settings window offers UIFramework 3.0.1 the next time you open it.** Every extension that uses UIFramework shares it.
- **Owncast, Rumble, Picarto and TikTok come switched off**, and an import over an existing install switches them off again. If you announce friends there, switch them on again with **Check Owncast** and so on under **Streamer Friends → Platforms**. Their timers follow.
- **Check that `Broadcaster Online` and `Broadcaster Offline` are enabled afterwards** if BsA announces your own stream. Both come switched off in the import, and an import over an existing install can switch them off again.

### Added
- **A `@name` in a stream title mentions that member of your server.** On a Discord card, with **Bot Token** set and the bot on the server the announcement goes to, a `@name` in your own or a friend's stream title becomes a mention of the member whose username, display name or server nickname is exactly that name, and the card pings them when it is posted (an update pings nobody). A name that fits nobody, or more than one member, stays text, and so it does on GameVox, Stoat and the classic embed, whose titles can't hold a mention.

### Changed
- **`[BsA] - .Settings` is UIFramework's settings action 1.0.0**, and `[BsA] - .Settings Host` carries the host block of UIFramework 3.0.1. Nothing in your settings changes.
- **The window's layout file has moved.** `uiframework.layout.json`, which keeps the theme and your layout of the window, lies in `Announcements\Discord\UIFramework` now. The window moves it there by itself.
- **An update straight from v2 starts the window dark.** `DarkMode` in the old settings file is no longer taken over; the button at the bottom left picks the theme.

### Fixed
- **A `@name` no longer cuts the title link.** A plain `@name` stays part of the link to the stream; only `@everyone`, `@here` and real mentions sit between the links.

## v3.0.0 — A New Settings Window and Components V2 Cards

### Upgrade notes
- **Nothing to redo.** Import the new version over the old one: the scripts carry new code, two actions join them, and your settings stay as they are. `[BsA] - .Settings Host` builds the Settings window; leave it enabled. `Broadcaster (Other Platforms)` and its timer `[BsA\BA] - Other Platforms` announce your own stream on Picarto, Owncast, Rumble and TikTok; both come switched off.
- **The Settings window needs UIFramework.** The first time you open it, `[BsA] - .Settings` asks to download `UIFramework.dll` (2.13.0 or newer) from GitHub into Streamer.bot's folder. Answer **Yes** once; every extension that uses UIFramework shares it.
- **Owncast, Rumble, Picarto and TikTok come switched off.** Twitch, YouTube and Kick stay on. An import over an existing install switches those four off as well, so if you announce friends there, switch them on again with **Check Owncast** and so on under **Streamer Friends → Platforms**. Their timers follow.
- **Your announcements switch to the new look by themselves.** **Components V2 Layout** comes switched on, for your own announcements and for Streamer Friends alike. To keep the classic embed, switch it off on **Broadcaster → Online** and **Streamer Friends → Online**.
- **An announcement that is live while you import becomes a card on its next update.** Discord can't turn a card back into an embed, so a message that is a card stays one, even after you switch back to the classic embed. The next stream starts with whatever the setting says.
- **Ended messages keep the color they had.** Broadcaster → Offline and Streamer Friends → Offline now have a color per platform. The one color they had becomes **Fallback Embed Color**, which wins over the platform colors while it holds one, so ended messages look as before until you empty it.
- **Check that `Broadcaster Online` and `Broadcaster Offline` are enabled afterwards** if BsA announces your own stream. Both come switched off in the import, and an import over an existing install can switch them off again.

### Added
- **A new Settings window.** Built with [UIFramework](https://github.com/aaskjer/UIFramework-Streamer.bot), smaller and quicker to find your way in:
  - **Pages with tabs.** Home, Broadcaster (Platforms, Online, Offline), Streamer Friends (Platforms, Promotion, Online, Offline) and Discord Bot (Bot Presence, Role Assign, Custom Crosspost), with Backup & Restore, Status Log and About at the bottom. Two pills in the header say whether your own announcements and the Streamer Friends ones have somewhere to post.
  - **Switches that act in Streamer.bot.** **Announce My Stream**, **Edit Or Post When I End**, **Check My Other Platforms**, **Check Twitch** … **Check TikTok**, **Run The Bot**, **Answer /streamerfriends**, **Watch Discord Presence** and **Run Custom Crosspost** turn their action on or off right away, without Save. A Streamer Friends platform's timer follows its action, and Custom Crosspost's dispatch follows it too.
  - **Search** (`Ctrl+F`) finds any setting, note or page by a word in its name or help. The footer counts unsaved changes and a dot marks every tab that holds some; **Save** (`Ctrl+S`), **Save & Exit** and **Cancel** sit beside it.
  - **Reset every setting, or only the page in view,** from the buttons at the bottom left; nothing is written until you save. The same corner switches the theme and opens the customise mode, where you can rename, move and hide fields and export or import your settings.
  - **Tokens, keys, client secrets and webhook URLs show as dots** until you click the 👁 beside them.
  - **Long explanations fold.** How to make a Discord, GameVox or Stoat webhook, how to get the YouTube, Kick, Twitch, Picarto and SteamGridDB keys, how to make a bot, how the multistream card works and the like sit under a question you click to open, so the tooltips stay short.
  - **Status Log** shows what BsA and Streamer.bot wrote about BsA's actions, one day at a time, filtered by level, source and text.
- **Announcements as Components V2 cards.** Discord's newer message layout draws every Discord announcement as one card: the streamer's picture beside "… is now live", the stream title as a heading that links to the stream, the description, a divider, the stats (🎮 game, 👥 viewers, ❤️ followers, tags) with the box art beside them, the preview image, the buttons inside the card, and the footer with the time the stream went live, shown in each reader's own time zone. Your mentions and the line above the post stay above the card and ping as before.
  - **Your own announcements:** Broadcaster → Online → **Components V2 Layout**. Broadcaster Offline's ended message follows the same switch.
  - **Streamer Friends:** Streamer Friends → Online → **Components V2 Layout**. Their card also gets a **Watch Stream** button.
  - Through the bot and through a webhook alike. **Update Announcements**, the connection-trouble notice, the revive window, **Remove Old Message** and the frozen Twitch preview all work on cards.
  - **GameVox and Stoat keep the classic embed.** Neither knows Components V2, so they get exactly what they got before.
  - **Titles with emoji stay clickable.** Discord shows a bot's link as raw text when the link text holds an emoji, so the words of the title link to the stream and the emoji sit between them. Characters like `|` show as they are, without a backslash.
- **One card for multistreams.** Going live on Twitch, YouTube and Kick at once can now make one announcement instead of one per platform: Broadcaster → Online → **One Card for Multistreams**, off by default. A platform that goes live within **Multistream Join Window** (15 minutes by default) of the first one joins its card, with a line, a viewer count and a **Watch** button of its own. The mentions go out once. A platform that ends stays on the card as ended, and the card turns into the ended message once the last one has ended. GameVox and Stoat get the platforms as links in a **Platforms** field; Custom Crosspost gets the first platform's announcement only.
  - **Platform logos.** When the bot posts the card, each platform's line starts with its logo. BsA gives your bot's Discord application three emojis of its own for that (`bsa_twitch`, `bsa_youtube`, `bsa_kick`) the first time it draws a card, so your server needs nothing. A card posted through a webhook, and GameVox and Stoat, show colored dots instead.
- **Your own stream on Picarto, Owncast, Rumble and TikTok.** Streamer.bot has stream events for Twitch, YouTube and Kick only. A new action, `Broadcaster (Other Platforms)`, checks the other four every 2 minutes and hands what it finds to Broadcaster Online and Offline, so they're announced like the first three: the same places, texts, mentions and multistream card, with a color per platform on Online and Offline. Fill in your channel under Broadcaster → Platforms → **Picarto**, **Owncast**, **Rumble** or **TikTok** and switch on **Check My Other Platforms**. It doesn't need Streamer Friends.
- **Game From Title.** YouTube, Picarto, Owncast, Rumble and TikTok report no game. With Broadcaster → Online → **Game From Title** on (off by default), BsA takes it from your stream title, from the first part in `[ ]`, `( )`, `{ }`, `|pipes|` or `-- --` that looks like a game (`Hardcore day 3 [Minecraft]`), skipping tags like `[DE]`, `[18+]` or `(Day 3)`. With a SteamGridDB key it brings the game's box art too, on Online and Offline. Twitch and Kick keep their own game. Streamer Friends → Online has the same switch for your friends, with a SteamGridDB key of its own under Streamer Friends → Platforms, so each side works without the other.
- **One card for a friend's multistream.** Streamer Friends → Online → **One Card for Multistreams**, off by default, does the same for a friend who is live on several platforms. **Multistream Friends** says which names belong to one friend, for example `twitch:foo|kick:foo_tv; picarto:bar|tiktok:bar`; a friend who isn't listed keeps one post per platform. **Multistream Join Window (Minutes)** works as on Broadcaster, GameVox and Stoat get the platforms as links, and Custom Crosspost gets the card's first platform once.
- **Switch Discord, GameVox or Stoat off.** On Broadcaster → Platforms and Streamer Friends → Platforms, each of the three has a **Post To …** switch. Switched off, the announcements leave that target out as if it weren't set up, and what you entered stays saved for when you switch it back on. Broadcaster's Discord switch covers the ended message's own channel on Broadcaster → Offline too. All six start on.
- **A color per platform on the ended message.** Broadcaster → Offline and Streamer Friends → Offline (all seven platforms each) color the ended embed per platform, as Online does, starting with each platform's brand color. **Fallback Embed Color**, the one color these pages had before, wins over them while it holds a color; only **Use My Profile Color** / **Use Streamer's Profile Color** and **Random Embed Color** go over it. A new install starts with it empty. Broadcaster → Offline gets **Random Embed Color** as well.
- **Promotion shows which platforms are off.** A platform whose `Streamer Friends (…)` action is disabled in Streamer.bot is greyed out on Streamer Friends → Promotion, its list and its live roles alike, with a line saying nobody on it is checked until the action is enabled again.
- **Stream length on the ended message.** The ended message says how long the stream ran — "⏱️ Live for **3h 12m**" on a card, a **Live for** field on a classic embed. When it ended stays where it was, in the footer. **Show Stream Length** on Broadcaster → Offline and Streamer Friends → Offline, on by default.
  - **The platform's own times, not the announcements'.** The length counts from when Twitch, YouTube or Kick says the stream started, not from when BsA announced it, and on YouTube up to when YouTube says it ended, since Streamer.bot only notices a YouTube stream's end at its next check. A friend's stream counts from the platform's start time as well (Picarto has none, so there it's when BsA first saw the stream) and ends at the last check that saw it live, or on YouTube and Owncast at the end the platform reports.
  - **On a multistream card** the ended message shows the length of the platform that ended last.
- **A description for a friend's ended message.** Streamer Friends → Offline → Messages → **Generic Description** is the text under the title once a friend's stream has ended, with the same `{user}`, `{title}`, `{game}`, `{url}` and `{viewers}` as on Online. It starts as "*Catch them next time!* 👋"; empty means no text. Until now YouTube, Kick, Owncast, Picarto, Rumble and TikTok repeated the live description there, and Twitch showed none.
- **The same messages on Online and Offline.** All four pages now have a **Hypeline Message**, a **Custom Stream Title** and a description. All new ones start empty, so nothing changes until you fill them in.
  - **Broadcaster → Online → Custom Stream Title** replaces your stream title in the announcement and on the multistream card.
  - **Broadcaster → Offline → Hypeline Message** is the line above the ended message. A new message gets the mentions in front of it; an edited announcement gets the line alone, since an edit pings no one.
  - **Streamer Friends → Online → Custom Stream Title** replaces a friend's stream title, with `{user}`, `{title}`, `{game}`, `{url}` and `{viewers}`.
  - **Streamer Friends → Offline → Hypeline Message** is the line above a friend's ended message, with the same placeholders. Until now that line was cleared. **Custom Stream Title** there takes the placeholders now too.
- **Profile color on the ended message.** **Use My Profile Color** on Broadcaster → Offline and **Use Streamer's Profile Color** on Streamer Friends → Offline color the ended embed the way their Online switches color the live one. Broadcaster Offline uses the color Broadcaster Online read when you went live. For friends it works on Twitch, YouTube, Kick, Owncast and Picarto; Rumble and TikTok have no profile color. Where no color is found, the page's own colors take over. Both start off.
- **Placeholders in your own announcements.** **Hypeline Message**, **Custom Stream Title** and **Stream Description** on Broadcaster → Online take `{user}`, `{title}`, `{game}`, `{url}` and `{viewers}`; the same three on Broadcaster → Offline take `{user}`, `{title}`, `{game}` and `{url}` (your channel), filled with the stream that ended. On a multistream card they hold the details of Twitch, else Kick, else YouTube, and `{viewers}` counts all platforms together. Until now these texts went out exactly as typed.
- **Custom Crosspost layouts.** `/crosspost setup` has a new step before the webhook: **Normal**, the full announcement, or **Compact**, one small card per stream with the game, the viewers, when it started and a **Watch** button on the side. The step shows a preview of the layout you pick. `/crosspost list` marks compact subscriptions; the ones from before stay **Normal**. Normal arrives the way your own server gets it (card or classic embed), Compact is always a card.
- **A tour of the window.** The first time the Settings window opens, ten short stops show you around: Home, the pages, where to start on Broadcaster, Streamer Friends, your own bot, search, Save and the Status Log. The **?** at the top right starts it again.
- **Backup & Restore.** **Back Up Now** copies `settings.json` into a dated folder, with the Custom Crosspost subscriptions and their key if you like, in `Announcements\Discord\Backups` or a folder of your choice. **Restore This Backup** puts one back after backing up what is in use, so a restore can be undone too: its settings come into the window as unsaved changes for you to look over and save.
- **See an announcement before it goes out.** **Preview in Browser**, at the top right of Broadcaster → Online and Offline and Streamer Friends → Online and Offline, opens your browser with the four messages (your stream live and ended, a friend's live and ended) drawn the way Discord shows them. It uses the settings as they are in the window, unsaved changes included, and posts nothing.
  - Twitch, YouTube and Kick have a tab each, and the page switches between the light and dark theme and between desktop and phone width.
  - **Your real channels.** The page asks Twitch, YouTube and Kick for your channel and the first Streamer Friend on each list, with the accounts and keys BsA already has: Streamer.bot's own logins, the Streamer Friends apps and the Google API key. Name, picture, title and category are the real ones, and a stream that is live right now brings its viewers and its own picture. What a platform can't tell, or doesn't answer, stays as BsA last saw it or is an example, and the notes above the message say which is which. A second click within two minutes doesn't ask again.
  - Discord draws the real thing: small differences in spacing are the page's. GameVox and Stoat get the classic embed as before.

### Changed
- **Buttons through webhooks.** A webhook made in a channel's settings used to drop the **Watch** button and the **VOD/Channel** button, so only the bot showed them. BsA now asks Discord to keep them, so both work with a webhook too, on cards and on classic embeds. Custom Crosspost deliveries get theirs the same way.
- **`/crosspost` replies are cards** as well. The layout preview needs it, and Discord can't switch a message back once it is one, so the whole setup is drawn that way.
- **`/crosspost setup` says where the streamer list comes from.** Picking one Streamer Friend now explains that the broadcaster sets the list: it holds the streamers they promote.
- **Your YouTube API key stays out of the log.** Broadcaster Online sends it to YouTube in a request header instead of the address, so a failed request can no longer write it into Streamer.bot's log.
- **Owncast, Rumble, Picarto and TikTok are off on a new install**, and an import switches them off. Most people announce friends on Twitch, YouTube and Kick; the other four now only run once you switch them on.
- **A platform with nobody to check stays quiet.** A Streamer Friends platform with an empty list used to write a warning to the log on every timer run. It now says so once, as information, and again only after the list held someone in between. Twitch and Kick no longer report missing app credentials while their list is empty.
- **The welcome questions are gone.** The tour and Home's **Right Now** show where to start instead, and every setting the questions set is on its own page.

### Fixed
- **Viewer count on your own Twitch announcement.** Broadcaster Online never read Twitch's live-stream data, so the viewer count of your own Twitch stream always said 0, and the title, category and tags came from the channel info instead of the running stream. It now reads the stream itself. Twitch can take a moment to report a new stream, so the first post may still show 0 viewers; **Update Announcements** fills the count in on its next edits.
- **Two platforms going live at the same moment.** When one platform's announcement was still being posted, a second platform's go-live was skipped. It now waits its turn (up to 90 seconds).
- **A friend's own text wins again.** A `%NameMessage%` argument in a Streamer Friends action's `Custom Messages` group is that friend's text in place of **Generic Description**. The name had to match the friend's login letter for letter, so `%MauriceWeberMessage%` never found `mauriceweber`; upper and lower case no longer matter. The ended message now uses the friend's text too, instead of **Generic Description** on Streamer Friends → Offline.

### Documentation
- **Setup Guide:** rewritten for the new Settings window, with new screenshots of every page and tab; the tour in place of the welcome questions; which actions and platforms come switched off and how their switches and timers work; the crosspost layout step; the messages and their placeholders on Online and Offline, the profile color and the stream length of the ended message; a friend's own text; a friend's multistream card; the folds under long explanations.
- **FAQ:** the tour, downloading UIFramework, resetting and restoring in the new window, what the Components V2 layout is and how to keep the classic embed, the Custom Crosspost layouts, one card for a multistream and where its platform logos come from, which placeholders the messages take, which Streamer Friends platforms come switched on, one card for a friend's multistream, how to give one friend a text of their own, announcing your own Picarto, Owncast, Rumble or TikTok stream, and the game from your stream title.
- **README:** the highlights name the new Settings window and its tour, Stoat and GameVox, the stream length, your own texts with placeholders, the preview in your browser and backups.

## v2.1.1 — GameVox and Stoat Without Discord

### Upgrade notes
- **Nothing to redo.** Import the new version over the old one: ten of the fourteen scripts carry new code (Broadcaster Online and Offline, the Settings window and all seven Streamer Friends actions), and your settings stay as they are.
- **Check that `Broadcaster Online` and `Broadcaster Offline` are enabled afterwards** if BsA announces your own stream. Both have come switched off in the import since v2.0.0, so nothing is posted before it's set up, and an import over an existing install can switch them off again.

### Changed
- **Discord, GameVox and Stoat are three delivery targets of their own.** In v2.1.0 the GameVox and Stoat messages were copies that followed the Discord post: they were only posted together with a new Discord announcement, and a Discord post or edit that failed held them back. Now each one is posted when a stream starts, updated while it runs, switched to its ended form when it ends, brought back with a stream that returns inside the revive window, and — for a Streamer Friend — deleted once **Remove Old Message** takes it down, whatever the other two are doing. A Discord post or edit that fails never holds GameVox or Stoat back, and neither holds the other back.
- **Discord is no longer required.** A GameVox or Stoat webhook on its own is enough to announce with, for your own stream and for Streamer Friends alike. The Home page counts a channel as ready once any one of the three is set up, and its **Posting To** row shows GameVox and Stoat as targets of their own instead of as copies.
- The GameVox and Stoat hints on Broadcaster → Platforms and Streamer Friends → Platforms describe the new behavior.

### Fixed
- **Endless Stoat retries after the Stoat webhook was replaced.** Stoat lets a webhook edit and delete only the messages it posted itself and answers any other with `403 CannotEditMessage` / `CannotDeleteMessage`. A message posted through the previous webhook was therefore asked about again on every cycle, forever — around a thousand `Stoat delete failed` warnings a day. Such a message is now let go after one warning: it stays in the Stoat channel as it is, and nothing waits on it any more. Broadcaster Online and Offline and all seven Streamer Friends actions.

### Documentation
- **The Setup Guide is rewritten** for the sidebar Settings window, with a screenshot of every page, a table of the imported actions, and the two things that come switched off: the timers and Broadcaster Online/Offline.
- **FAQ:** GameVox and Stoat, the Status Log, TikTok in `/streamerfriends link`, the ☰ menu's Reset to Defaults, and how the update check really behaves.

## v2.1.0 — Stoat & GameVox Copies, a New Settings Window and a Color Picker

### Upgrade notes
- **Nothing to redo.** The four new webhook fields (GameVox and Stoat, for the broadcaster and for Streamer Friends) start empty, and while they are empty everything is posted exactly as before. Import the new version over the old one: ten of the fourteen actions carry new code, and actions, triggers and settings stay as they are.

### Added
- **A copy of every announcement on GameVox and Stoat.** Broadcaster → Platforms and Streamer Friends → Platforms each take an optional GameVox webhook and an optional Stoat webhook. With one set, every announcement also goes to that channel, and the copy follows the Discord message: it is updated with it and switched to its ended form when the stream ends. Your own announcement's copy also comes back with it when the stream returns within the revive window, and a Streamer Friend's copy is deleted together with the Discord message once **Remove Old Message** takes it down. The copy is only ever posted together with a new Discord announcement, so a webhook added while someone is live starts with their next stream. Every call is best effort: a rate limit or a server error is retried once, a failure is logged, and the Discord side carries on either way.
  - **GameVox** speaks Discord's webhook API, so its copy is the Discord post minus what GameVox cannot use: the buttons, the role mentions (those roles only exist on Discord) and the embed timestamp, whose time moves into the footer instead (“LIVE since • 2026-10-25 20:15”). It posts under the webhook's own name and picture.
  - **Stoat** (formerly Revolt) has embeds without an author line, fields or footer, so its copy carries the author line in bold above the embed and the fields and the footer as lines of the description. It has no preview picture: Stoat only takes pictures uploaded through a bot account. Stoat counts the embed text against the message's 2000 characters, so a long description is shortened to fit.
- **Home page** in the Settings window. **Right Now** shows who is live, where announcements go (Discord by bot or webhook, the GameVox and Stoat copies) and how many Streamer Friends each platform has; **Start Here** walks through the setup in five steps, each with a link to its page, and can be hidden (the switch to bring it back is on the About page); **Today** counts the warnings and errors in today's log and names the last problem; **Help And Links** points to the guides.
- **Status Log page** (Help → Status Log): everything BsA wrote to Streamer.bot's log, one day at a time — every line a BsA action logged, plus what Streamer.bot itself reports about a BsA action, such as an error naming it or a sub-action that would not compile. Filter by day, by action, by level and by text (Esc clears the text); **Refresh** reads today's file again while Streamer.bot keeps writing it, and 📁 opens Streamer.bot's log folder.
- **Color picker on every embed color.** Each embed color in the Settings window (Broadcaster Online and Offline, Streamer Friends live and ended) has a swatch beside its hex box that shows the color, and a click on it opens a picker right under the field: a field for saturation and brightness and a hue bar, both to click or drag, sliders for red, green and blue (the mouse wheel nudges them by one), and a row of the colors Discord uses most. Every change goes straight into the hex box, and typing a hex code moves the picker along. Done or a click elsewhere closes it.

### Changed
- **The Settings window is rebuilt around a sidebar.** The nested tabs are gone: a sidebar lists the pages in four groups — Broadcaster, Streamer Friends, Discord Bot and Help — and every page keeps the name it had as a tab, so a hint like “Broadcaster → Platforms” still leads to the same place. The pages open under a colored title band, Home and About under the BsA logo.
  - **Search** over every setting (Ctrl+F): it finds a page by its labels, its checkbox texts and the setting keys.
  - **Unsaved changes** are counted in the footer. **Save** (Ctrl+S) keeps the window open, **Save & Exit** closes it, and closing with unsaved changes asks first.
  - Theme and reset moved into the ☰ menu.

### Fixed
- **Placeholders in Owncast, Picarto, Rumble and TikTok announcements.** The Settings window documents `{user}`, `{title}`, `{game}`, `{url}` and `{viewers}` for Streamer Friends, but these four actions only took `%user%` and the like, so the documented form came out as literal text. Both forms work now. Owncast, Picarto and TikTok report no category, so `{game}` stays empty there.
- **`{game}` on YouTube** comes out empty instead of as literal text, since YouTube gives no category.

### Removed
- The 🎨 button next to **Random Embed Color**. It only opened colorspicker.net in the browser; the picker beside each color replaces it.

## v2.0.1 — Connection-Trouble Notices for Your Own Announcements

### Added
- **Connection-trouble notice for your own announcements.** Broadcaster Online and Offline now count dropouts the way Streamer Friends does: every offline event is a drop, and once a second one lands within 30 minutes the stream is having connection trouble rather than ending. Both embeds say so — the ended one reads **BetterStreamAnnouncements • ⚠️ Connection trouble** instead of **• OFFLINE since**, and so does the announcement that comes back up when the stream returns within the 20-minute revive window, instead of **• LIVE since**. The notice clears itself once the stream has held 15 minutes without dropping again, and a comeback after the revive window posts a fresh announcement with a clean footer. A single dropout never trips it, and two unrelated dropouts hours apart do not add up.
- **“LIVE since” and “OFFLINE since” in the broadcaster footers.** Your own announcements carried a bare **BetterStreamAnnouncements** footer while the Streamer Friends embeds said what their timestamp meant. They now read **• LIVE since** and **• OFFLINE since** like the others. The live one keeps the moment the stream went live even when the announcement is edited later, so an update no longer moves the time to “now”, and the ended one holds the moment the stream dropped even if the first delivery attempt fails and a later one posts instead.

### Changed
- **Every footer separator is • now.** Discord joins a footer and its timestamp with • of its own, so the · the footers used read as a second, smaller separator in the same line (“BetterStreamAnnouncements · LIVE since • 21:34”). All footers use • — both Streamer Friends embeds on all seven platforms, Broadcaster Online and Offline, and the `/bsa setup` page counter.

## v2.0.0 — Slash Commands, `/bsa setup` & Seven Platforms for Members

### Upgrade notes
- **The `?` prefix commands are gone; the bot runs on slash commands now.** `/bsa`, `/streamerfriends` and `/crosspost` replace `?bsahelp`, `?sfadd`, `?cc` and the rest (full list in the FAQ). The bot registers them by itself when it connects. If they don't show up in your server, invite the bot again with the **bot** and **applications.commands** scopes, then use **Slash Commands → Register Again** in Discord Bot → Bot Presence.
- **Message Content Intent is no longer needed** and can be switched off in the Developer Portal. Presence Intent and Server Members Intent stay on; Presence Role Assign needs them.
- **Your trigger bindings keep working.** All custom trigger event ids are unchanged; only their display names now follow the slash commands. The arguments changed a little: Custom Crosspost no longer passes `discordMessageId` / `discordIsDm`, and Self-Assign no longer passes `discord.Message`, `discord.CommandPrefix` or `discord.Arg1…`, since slash commands have no message text. `discord.Command` now holds the subcommand (`link`, `unlink`, …).
- **Removed settings:** `BOT_CommandPrefix`, `SF_WizardTimeout` and `CC_WizardTimeout`. Nothing reads them anymore; they drop out of `settings.json` the next time the Settings window saves. An activity text that's still the old default `?bsaHelp | BsA by aaskjer` becomes `/bsa help | BsA by aaskjer` automatically.
- **"Every Streamer Friend on one platform" crosspost subscriptions no longer receive the broadcaster's own announcement on that platform.** Until now nothing else ever reached them (see *Fixed*), so in practice these subscriptions only ever got broadcaster posts. The broadcaster has its own subscription scope.
- **`/bsa` admin commands with an empty `BOT_AdminUserIds`** used to be open to every member. They now need Discord's **Manage Server** permission, because `/bsa setup` can change the configuration.

### Added
- **Optional display name on YouTube Streamer Friends.** A YouTube channel id reads like `UCnOML5aYvwMOYEGa8ienFEA`, which is what the `/crosspost setup` and `/streamerfriends` pickers had to show members. An entry may now carry a name behind a pipe — `UCnOML5aYvwMOYEGa8ienFEA|Sorylokan` — and the pickers show that instead. Only the part in front of the pipe is the key: it is what gets resolved against YouTube, what the Discord map and the sessions are keyed by, and what crosspost subscriptions match on, so adding a name to an existing entry breaks nothing. The name is display-only, never reaches the embed, and may not contain a comma (that separates entries). `@handles` take a name the same way.
- **Connection-trouble notice in Streamer Friends announcements.** A stream that drops out and comes back twice within 30 minutes is having connection trouble rather than ending, and the live embed’s footer says so: the usual **· LIVE since** is replaced by **· ⚠️ Connection trouble**, so the footer reads **BetterStreamAnnouncements · ⚠️ Connection trouble** while the trouble lasts. The notice goes up during the grace window, so it is there while the stream is actually down, and it clears itself once the stream has held for 15 minutes without dropping again. A single dropout never trips it, and two unrelated dropouts hours apart do not add up. The announcement is otherwise still left untouched for the whole grace window: this notice costs one edit per dropout, not one per poll cycle. All seven platforms.
- **Slash commands** with readable names: `/bsa help | setup | status | refresh-presence | reload-profile`, `/streamerfriends link | unlink | accounts | list | help | service` and `/crosspost setup | list | remove | help | service`. Every answer is private to the member who asked.
- **`/bsa setup`**: picks channels, ping roles, all ISLIVE roles, the presence-check roles, bot admins and the Self-Assign and Crosspost restrictions with Discord's own channel, role and user menus, so nobody needs Developer Mode or copied IDs. Each pick is saved immediately; the Server ID fills itself in when empty. A new trigger, **`/bsa setup (Admin, after each change)`** (`bsaSetupChanged`), fires with the setting and its new value.
- **TikTok as the seventh Streamer Friends platform.** A new action, **[BsA] - Streamer Friends TikTok**, announces a friend's TikTok live, keeps the embed up to date, switches it to its ended form and hands out the ISLIVE role, exactly like the other six. Friends are bare user names (the name from `tiktok.com/@name`), the Discord map separates name and user ID with `:`, and **TikTok Friends**, **Assign Role To**, **ISLIVE Role ID(s)** and **TikTok Embed Color** sit next to Picarto's in the settings window. Members can link their TikTok account with `/streamerfriends link` and subscribe to TikTok friends in Custom Crosspost.

  **TikTok is the one platform here without a public API**, and that is worth knowing before you rely on it. The other six ask a documented endpoint; TikTok has none that answers "is user X live" without a signed request, so this action reads the JSON that the public live page `tiktok.com/@name/live` ships inside its HTML. That is undocumented and can change without warning. Every field is read defensively: an unexpected shape makes that one friend count as not live and never damages the cycle or the stored sessions. Two consequences of the data source are worth knowing: TikTok answers the same way for a name that does not exist as for an account with no live room, so a typo in the list shows up as a friend who is simply never live (the account itself is checked when a member links it through `/streamerfriends link`, which uses the profile page); and the preview image's URL is signed and times out after a few hours, so a long-running announcement can lose its picture. TikTok rooms carry no category, so the game filter and the Category field don't apply to them.
- **Owncast, Rumble and Picarto in Self-Assign and Custom Crosspost.** Members can link accounts on all seven Streamer Friends platforms, and subscribe to them. Every account is checked against the platform before it's saved: Owncast through the server's public `/api/config`, Picarto through its API (same token setup as the Picarto action), Rumble by fetching the livestream API URL.
- **Streamer Friends announcements now reach Custom Crosspost subscribers.** Before, only Broadcaster Online handed its announcements to `[CC] - Crosspost Dispatch`; none of the Streamer Friends actions did, so subscriptions to a platform or to one Streamer Friend never received anything. All seven actions now pass every new live announcement on, without the role mentions, which only mean something on your own server.
- **Slash Commands → Register Again** button (Discord Bot → Bot Presence) for when the commands go missing, for example after inviting the bot again. It needs the **Name** field of the Execute C# Code sub-action inside **[BsA] - Discord Bot Presence** filled in with exactly that text — Streamer.bot's `ExecuteMethod` looks the target up by that Name, not by the action's name, and an empty one can never be found.
- **The Custom Crosspost key is tied to your Windows account.** `BsA_Crosspost.key` used to sit next to the encrypted webhooks in plain base64, so a copy of the `Announcements` folder, from a cloud backup or a support upload, could decrypt every member's webhook. The key is now protected with Windows DPAPI for the account Streamer.bot runs under, and is useless on any other PC or account. Existing key files are converted automatically the first time they're read. DPAPI is called directly from Windows, so no extra assembly reference is needed.
- **Recovery code** (Discord Bot → Custom Crosspost → Webhook Key): **Show** displays the key as a `BSA1-…` code with a checksum, for a password manager; **Restore From Code** puts it back on a new PC or after reinstalling Windows, checking first whether it opens the stored subscriptions. The section also shows whether the key is in order.
- New trigger **`/crosspost setup (subscription saved)`** (`bsa_cc_saved`) with the subscription's id, platform and streamer.
- `/streamerfriends unlink` without options lists your linked accounts on every platform to pick from; `/crosspost list` comes with a menu to remove one.

### Changed
- **Embed footers read “BetterStreamAnnouncements”** instead of “BsA by aaskjer”, everywhere an embed carries one: both Streamer Friends embeds on all seven platforms, Broadcaster Online and Offline, Custom Crosspost and the Discord Bot embeds. Owncast, Rumble, Picarto and TikTok also switch their footer separator from “|” to “·”, so every platform looks the same. The bot’s activity text is a setting rather than a footer and is left alone.
- **Server ID moved from Streamer Friends to Discord Bot → Bot Presence**, under the bot token. It stopped being Streamer Friends configuration some time ago: the role lookups, `/bsa setup` and the scope its slash commands are registered to all read it. The Streamer Friends tab points to its new place. Nothing changes in `settings.json`.
- **Both wizards run on buttons, menus and pop-up forms** instead of emoji reactions, typed replies and DMs. The crosspost webhook URL goes into a private form, so members don't need DMs from the bot open. The wizards keep their state in the components themselves: nothing times out, and there are no leftover messages to clean up.
- **The bot asks Discord for fewer events.** Slash commands need no intent, so the bot no longer receives every message and reaction on the server; it only listens for interactions, members and presences.
- Role checks for Self-Assign and Crosspost use the roles Discord sends with each command, instead of a member cache built from gateway events plus an API call per unknown member.
- Every Discord gateway event used to load `settings.json` in Self-Assign and Crosspost, presence updates included. Both now ignore everything except their own interactions before touching the disk.
- Reworked the English texts in Discord replies, the Settings window and the FAQ for clarity and a more natural tone. The repeated Developer Mode hint is a shared line now, and points to `/bsa setup` where the field can be picked there.

### Fixed
- **A Twitch announcement lost its preview image a few minutes after the stream ended**, turning into Twitch's grey "no preview" placeholder while the embed still said LIVE — through the whole reconnect window, until the announcement was switched to its ended form or deleted. The action never touched the embed during that window, and that was exactly the problem: Twitch drops the preview the moment a stream ends (the URL redirects to `ttv-static/404_preview`), Discord's image proxy re-resolves the hotlinked URL on its own schedule because Twitch serves previews with `max-age=300`, and from then on it serves the placeholder. Not editing cannot prevent that. The last good frame is now pulled back out of Discord's proxy as soon as the stream goes offline and re-uploaded as an attachment on the announcement, which Discord hosts itself and never re-resolves, so it stays exactly as it was until the ended embed replaces it or the message is deleted. The embed is reused verbatim — only the image source changes — and the frame is checked against the real placeholder first, so a preview that was already gone is never frozen in its place. A rate-limited edit (code `30046`) keeps the frame and retries on the next cycle.
- **A stream could hang as "live" forever — never marked as ended, never deleted.** When a Streamer Friend went offline, the action first rewrote the announcement into its "ended" form and only closed the session once that edit had gone through. An edit that could never succeed therefore pinned the session in the reconnect window for good: the ISLIVE role stayed on, the embed kept showing the stream as running, and **Delete Ended Announcements After**, whose timer only starts once the session is closed, never began counting. Two things set this off:
  - **Changing the bot token** while announcements were still up. Discord does not let a bot edit a message another bot posted (`403`, code `50005`), so every announcement from the previous token was stuck for good.
  - **Discord's rate limit on editing messages older than an hour** (code `30046`). With **Update Announcements** on, the viewer-count refreshes of everyone still live share that quota with the end-of-stream edits, and on a longer friends list they used it up before the cycle reached the friends who had just gone offline — every cycle, indefinitely.

  Each friend now gets a limited time to land that edit: 10 minutes after a hard rejection, 45 minutes while rate limited. After that the session is closed anyway, so the role comes off and the announcement is deleted on schedule. Friends who are offline are also handled before the ones still live, so the end-of-stream edits get the quota first instead of last. An announcement posted under an older bot token still can't be edited, but it can be deleted, as long as the current bot has **Manage Messages** in the channel.
- **Owncast and Rumble role maps could not be saved correctly from the Settings window.** Their actions read `url|DiscordId` (a URL already contains `:`), but the window only accepted `name:DiscordId`, so every working entry was rejected and every accepted one didn't work. The check now uses `|` for those two, and the tooltips show the right format.
- **Saving the Settings window undid changes made from Discord in the meantime**, such as accounts linked with `/streamerfriends`, `service on/off` or `/bsa setup` picks. Saving now writes only the fields edited in the window on top of the current file.
- **Any member allowed to link themselves could link accounts to other members** with the old admin syntax (`?sfadd <discordId> …`). Acting for someone else is now limited to the Self-Assign admin roles, as the settings always described it.
- **A crosspost subscription removed while a delivery was running could come back.** The delivery saved its whole copy of the subscription list afterwards. It now applies only its failure counters to a freshly loaded list.
- **Triggering the Bot Presence action while it was running reconnected the bot.** `StartPresence` tore the live session down before checking whether one was already running, so a trigger bound to the action itself (like the help or bot-info event) dropped and rebuilt the gateway connection every time. A running session is now left alone.
- **Owncast, Rumble and Picarto never revived an announcement.** **Session Cooldown (Hours)** is the window in which a friend who goes live again gets their "ended" announcement turned back into a live one. Twitch, YouTube and Kick skip that window only when it's set to `0`; the three newer actions had the test inverted, so with the default of 1 hour every ended stream was reset at once and a quick return always posted a fresh announcement. The tooltip and FAQ also described the setting as a safety net for stuck sessions; both now say what it does.
- **Picarto preferred the manual bearer token over Client ID + Secret.** The settings describe the bearer token as the fallback, used only while Client ID or Client Secret is empty, and that's how the Picarto action and Self-Assign pick the token now. With both set, the self-renewing token is used, so a forgotten manual token no longer stops announcements once it expires.
- **A role ID in "Admin User (IDs)" locked everyone out of the `/bsa` admin commands.** The field only compared user IDs, while every other admin setting in BsA takes roles. It's now **Admin User/Role (IDs)** and accepts both, mixed: a member counts as bot admin when their own ID or one of their roles is listed. The `/bsa setup` picker for it takes members and roles as well.
- **A missing or unreadable crosspost key wiped the stored webhooks.** When decrypting failed, the next save of the subscription list (any new subscription, removal or failure counter) overwrote the stored ciphertext with an empty value. If the key file was missing altogether, the action also quietly created a new one. Locked subscriptions now keep their ciphertext, are skipped during delivery instead of being counted as failed (so their owners don't get a false "your webhook keeps failing" DM), and new subscriptions are refused until the key is restored.
- **`/bsa status` reported a heartbeat latency up to a whole interval too high.** When Discord asks for an immediate heartbeat (opcode 1) instead of waiting for the next scheduled one, BsA sent it but didn't record when - so the acknowledgement was timed against the *previous* heartbeat, and a missing acknowledgement for it never tripped the zombie-connection check either. Both are now handled the same way as a scheduled heartbeat.
- **`/bsa status` showed `n/a` as the heartbeat latency for the first minute after a connect**, which reads like something is broken. The first heartbeat is deliberately delayed by a random 0 to 41 seconds, as Discord asks, so there is genuinely nothing measured yet; it now says *measuring…* until the first answer arrives and keeps `n/a` for when one is actually overdue.
- **The "Slash Commands" row label was unreadable in dark mode.** Every label added next to a button kept WPF's near-black default instead of the window's theme color.
- The `sf_help` and `sf_toggle` triggers were registered but never fired. They fire now.
- Several tooltips said things the code doesn't do: Crosspost admins can't *add* subscriptions for others (only remove), and the Twitch Client Secret steps ended with "copy Client ID".

### Removed
- The prefix command parser, the emoji-reaction wizards with their session tracking, timeouts and message cleanup, and the DM fallbacks. Custom Crosspost dropped from 1862 to about 1540 lines, Self-Assign from 1924 to about 1450.
- Unused code: the OAuth paste dialog, `AddMultilineWithInfoLink` and `FindCheckBoxByTag` in the Settings window, and `ToUnixSeconds` in the Twitch, YouTube and Kick actions.

## v1.6.1 — Bot Presence Reliability & Profile Colors

### Upgrade notes
- **Two new assembly references are required:** `PresentationCore` and `WindowsBase`, on the **Streamer Friends (Twitch/YouTube/Kick)** and **Broadcaster Online** sub-actions. They decode profile pictures for the new color options below — without them those actions won't compile. References are declared per sub-action in Streamer.bot, so each one has to be ticked individually.

### Fixed
- **The bot could go offline and never come back.** Several paths in Discord Bot Presence ended in a session that stayed dead until Streamer.bot itself was restarted — in the worst cases without a single error line to explain it:
  - **Rejected privileged intents (close code `4014`) were treated as fatal.** BsA always asked for Presence, Server Members and Message Content, and Discord refuses the connection outright if the application isn't approved for one of them — which happens when the intents get switched off in the Developer Portal, or automatically once an unverified bot passes 100 servers. The session was marked fatal, and the watchdog is explicitly not allowed to restart a fatal session, so the bot simply stayed offline. It now reconnects without the privileged intents so the bot comes online and the presence works, and says loudly — in the log and in `?botinfo` — that Presence Role Assign and the Discord chat commands are degraded until the intents come back.
  - **A dying session could kill the one replacing it.** Shutdown gives the old connection loop three seconds to notice it was cancelled, so it can still be unwinding while a new session starts. If it recorded a fatal error on the way out, that error landed on the *new* session, which then quit on its first iteration and was never restarted. Fatal errors are now stamped with the session that hit them and ignored by any other.
  - **A dead settings watcher was never noticed.** Live settings updates ride on a `FileSystemWatcher`, which Windows stops permanently — without an error anyone could see — when its buffer overflows or the watched folder is replaced. From that point the presence never changed again no matter what was saved. The watcher now has an error handler, is rebuilt on every reconnect, and the settings are re-read directly on every connect so a missed file event can't outlive the reconnect.
  - **Every reconnect burned a wasted round trip.** When resuming had already been ruled out, the session id was left in place, so the reconnect still sent a `RESUME` that Discord could only answer with "invalid session". Conversely, a reconnect that *could* have resumed closed the socket with code `1000`, which tells Discord to throw the session away. Both are now consistent with what the reconnect is actually doing.
- **"Streaming" activity with no usable Stream URL showed no activity at all.** Discord silently drops a Streaming activity unless it carries a `twitch.tv` or `youtube.com` link, leaving the bot online with a blank activity line — which reads exactly like the presence being broken. It now falls back to *Playing* and logs why, matching what the setting's tooltip already promised.

### Added
- **Set Bot Presence** (`BOT_PresenceEnabled`, Discord Bot → Bot Presence) — controls whether BsA sets the bot's status and activity at all. With it off the bot still connects and every command and feature keeps working; it just shows as plain *Online* with no activity, and the rest of the Bot Presence section is ignored. Turning it off on a running bot clears the activity right away instead of leaving the last one stuck. Useful when something else already drives the bot's presence, or to rule the presence out while troubleshooting.
- **Use Streamer's Profile Color** (`SF_UseStreamerColor`) and **Use My Profile Color** (`BA_UseStreamerColor`) — matches the live embed's side bar to the streamer's own channel color instead of a fixed per-platform hex.
  - On **Twitch**, this uses the broadcaster's chat name color, read from Helix `chat/color`. It's the only real per-user color any of the three platforms exposes through an API, and it needs no extra scope — the existing app token covers it.
  - On **YouTube** and **Kick** — and for Twitch users who never picked a chat color — the color is derived from the dominant hue of the profile picture. Pixels are weighted by saturation, so a small vivid logo beats a large muted background; greyscale avatars produce a matching grey instead of an arbitrary hue.
  - Falls back to **Random Embed Color** (if enabled) and then to the configured per-platform hex whenever no color can be determined, so existing setups are unaffected while the option is off.
  - Resolved colors are cached in memory per streamer and per avatar URL, so a friend costs one lookup rather than one per poll cycle.
  - **Kick caveat:** Kick serves avatars as WebP, which Windows can only decode when the optional *WebP Image Extensions* component is installed. Without it, Kick friends fall back to the configured color and the log notes `avatar format not supported by Windows imaging`.

### Changed
- **`?botinfo` now reports what actually matters when something is wrong.** Alongside connection, uptime, last READY and latency, it shows whether the presence is switched on, whether live settings reloading is still working, whether the privileged intents were rejected, and any error that stopped the session. Previously it could show a healthy-looking embed for a bot that was going nowhere.
- `?refreshpresence` now says so plainly when the presence is switched off, instead of reporting a successful refresh that did nothing.

## v1.5.0 — ISLIVE Role Conflict Fix & Settings GUI Reliability Pass

### Fixed
- **Failed to compile on Streamer.bot 1.0.4 stable** (`CS0012: The type 'IDynamicMetaObjectProvider' is defined in an assembly that is not referenced`) in `bsa-discord-bot-presence.cs`, `bsa-custom-crosspost.cs`, and `bsa-self-role-assign.cs`. All three built Discord embed field arrays using `new JArray { ... }` (C#'s collection-initializer syntax), which requires the compiler to verify `JArray` implements `IEnumerable` — pulling in `System.Core` for `IDynamicMetaObjectProvider`, a reference Streamer.bot 1.0.4's compiler doesn't provide by default. Switched every occurrence to the equivalent constructor-call form, `new JArray(...)`, which sidesteps that check entirely.
- **The Settings window could crash Streamer.bot entirely.** Closing and reopening Settings, then toggling "Show Debug Sections," could throw a cross-thread WPF exception and take the whole process down, requiring a restart. The debug-section list is now reset on every window build instead of accumulating stale references from previous sessions. `Show Debug Sections` also now resets to off when the window is actually closed (matching the existing rainbow-mode behavior), while still surviving a theme-switch reopen.
- **Presence Role Assign was fighting Streamer Friends over the ISLIVE role.** If a role was configured in both the Discord-presence-based checker and Streamer Friends' Twitch/YouTube/Kick API checker, the presence checker could strip a role the API check had just (correctly) granted — most visibly when a member doesn't use Discord's own "Streaming" activity, or Discord is slow to report it. Presence Role Assign now only reacts on an actual live→offline transition it observed itself, and only ever removes roles it granted in the first place — roles from other sources are never touched, no matter how long presence stays "not live."
- Added a short grace period before Presence Role Assign revokes a role after detecting an offline transition, to absorb brief gaps/jitter in Discord's presence data.
- The Streamer Friends "Offline" tab's **Random Embed Color** checkbox was bound to the Broadcaster's setting instead of its own (`SF_RndEmbedColorEnded`) — toggling it changed the wrong feature, and the setting that actually controls the ended-embed color could never be turned on from the GUI.
- **Add VOD/Channel Button** (Broadcaster → Offline) incorrectly rendered a color-picker button next to it, left over from a copy-pasted control.
- Removed a stray, unrelated line of text in the Custom Crosspost panel that also caused a layout row collision with another info line.
- **Toggle Broadcaster Online Cooldown** (debug section) was bound to a settings field the Broadcaster Online script never actually read, so it silently did nothing. Now correctly wired to the field the script uses.
- `Profile Banner Url` and `Profile Description` in Discord Bot → Bot Presence were saved but never applied to the bot's Discord profile. They now actually update the bot's banner and "About Me" text (on startup, via the `!bsaReloadProfile` command, and automatically when settings.json changes).
- Corrected several settings tooltips that referenced chat commands that don't exist (e.g. `sfashelp`, `ccashelp`) with the real ones (`sfadd`/`sfremove`/`sfmy`/`sflist`/`sfhelp`, `cc`/`cchelp`).

### Added
- **Skip Offline/Invisible Discord Users** option for both Presence Role Assign (`PS_SkipOfflineUsers`) and Streamer Friends (`SF_SkipOfflineUsers`), for servers that don't want to flag a friend as live if they're intentionally set to Offline/Invisible on Discord.
- Presence Role Assign now publishes each tracked member's Discord status so the Streamer Friends scripts can honor the option above (requires Presence Role Assign to be enabled).
- **Update Announcements** (`BA_UpdateAnnouncements`) for Broadcaster Online — edits the live announcement in place as your title, category, or viewer count changes, instead of it staying frozen at whatever it looked like when you first went live. Works in both bot mode and webhook mode.
- **Webhook message editing** for Broadcaster Online and Offline — both can now edit their own messages when posting via a webhook, not just with a bot token. Broadcaster Offline's "mark the announcement as ended" works the same way over a webhook as it already did with a bot.
- **Revive window** for Broadcaster Online — if your stream comes back online shortly after being marked ended, the existing announcement is edited back to live instead of a new one being posted.
- **Native Kick box art** for Broadcaster Online and Offline — category artwork is now pulled directly from Kick's own API, the same source Streamer Friends' Kick integration already used, instead of depending on a SteamGridDB API key. SteamGridDB remains available as a fallback for platforms with no native art (YouTube).

### Changed
- Renamed the unlabeled "BOT_PresenceUrl" field to "Stream URL" in the settings GUI.
- Reviewed and rewrote settings tooltips across every panel — clarified additive vs. override behavior between "All Platforms" and per-platform ISLIVE roles, documented `{user}/{title}/{game}/{url}/{viewers}` placeholder support for Streamer Friends messages, added missing dependency notes (e.g. options that only apply while another checkbox is enabled), and fixed assorted typos/grammar.
