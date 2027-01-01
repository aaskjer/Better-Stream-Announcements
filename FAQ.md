# ❓ Better Stream Announcements — FAQ

---

## 🛠️ Setup & Configuration

**Q: Where are the config files stored?**

Everything lives in one shared file under your Streamer.bot base directory:

```
Announcements/Discord/settings.json   ← every setting for every feature (Broadcaster, Streamer Friends, Discord, GameVox, Stoat, Role Assign, Custom Crosspost)
```

You shouldn't have to edit it by hand; the Settings GUI covers all of it. Every BsA action (Broadcaster Online/Offline, Streamer Friends, Bot Presence, Presence Role Assign, Self-Assign, Custom Crosspost) reads this one file, so a change made on any page reaches every script that cares about it.

---

**Q: Where do I see what BsA actually did?**

In the Settings window under **Status Log**: every line a BsA action wrote to Streamer.bot's log, one day at a time, plus what Streamer.bot itself reported about a BsA action, such as an error naming it or a script that would not compile. Filter it by day, level, source and text. **Home → Today** sums up today's log: announcements posted, warnings, errors, and the last problem.

---

**Q: Do I have to copy all those Discord IDs by hand?**

No. Run `/bsa setup` in your Discord server and pick channels, roles and bot admins straight from Discord's own menus. Every pick is saved to `settings.json` the moment you make it, and the Server ID is filled in automatically if it's still empty. The Settings GUI remains the place for everything else: texts, colors, platforms and API keys.

If the Settings window happens to be open while you do this, that's fine: saving the window only writes the fields you changed there, so picks made in Discord in the meantime survive.

---

**Q: The Settings GUI won't open / crashes Streamer.bot entirely. What do I do?**

- Since v3.0.0 the window is built by [UIFramework](https://github.com/aaskjer/UIFramework-Streamer.bot). The first time, `[BsA] - .Settings` asks to download `UIFramework.dll` into Streamer.bot's folder; answer **Yes**. It asks again when an update needs a newer one: v3.2.4 needs UIFramework 4.0.0, and with **No** the window stays closed. If it says an older version is running already, another extension opened it first: restart Streamer.bot, then open the settings again. If GitHub can't be reached, **No** shows the folder to put the file in by hand. Keep `[BsA] - .Settings Host` enabled: it builds the pages.
- Look at the Streamer.bot log for the error and please report it on [GitHub Issues](https://github.com/aaskjer/Better-Stream-Announcements/issues).
- A damaged or empty `settings.json` no longer stops BsA: since v3.2.0 the actions read the copy of the save before it (`settings.json.bak`), as the window does, and the log says so. Open the window, look your settings over and **Save** to write a good file again.
- If closing and reopening the Settings window and then toggling **Show Debug / Testing Sections** ever took the whole process down: that was a real bug (stale cross-thread UI elements) and it's fixed in the latest version. Update if you're still on an older release.

---

**Q: What is the tour?**

Twelve short stops that show you around the Settings window the first time it opens: Home, the pages, where to start on Broadcaster and Streamer Friends, the Discord, GameVox and Stoat pages, search, Save and the Status Log. **Next** goes on, `Esc` ends it, and the **?** at the top right of the window starts it again. Since v3.0.0 it takes the place of the welcome questions.

---

**Q: How do I back up my settings, or take them to a new PC?**

In the Settings window under **Backup & Restore**. **Back Up Now** saves the window and writes a dated folder with what is ticked under **What To Back Up**: the settings page by page, tokens, keys and webhook URLs, crosspost subscriptions, member links and the window layout. Backups go to `Announcements\Discord\Backups` next to Streamer.bot unless **Backup Folder** names another place, such as a second drive, a USB stick or a folder your cloud storage syncs. Tokens and webhook URLs are saved as plain text, so keep a backup the way you keep a password, and untick **Tokens, Keys & Webhook URLs** before you give one to anyone.

To restore, pick a backup under **Restore**, choose the parts and click **Restore This Backup**. It first backs up what is in use, so a restore can be undone the same way. The settings then appear in the window as unsaved changes: look them over and **Save**. Crosspost subscriptions and member links go back right away. On a new PC: import BsA, restore your backup and save. The switches for what BsA runs come back with your settings; the actions and timers in Streamer.bot stay switched on as they were imported. The Custom Crosspost subscriptions also need their **recovery code** there, since the key only works under the Windows account that made it (see the moving-PC question under Custom Crosspost).

---

**Q: How do I reset settings to defaults?**

With the two buttons at the bottom left of the Settings window: the round arrow puts every setting back to its default. The arrow beside it takes back the last unsaved change on the page in view, one per click; once none is left, it puts that page back to its defaults. Nothing is written until you save, so **Cancel** undoes either one. To keep a copy of your settings first, use **Backup & Restore**. **Show Debug / Testing Sections** is a separate switch under **About**; it only reveals the debug settings mentioned elsewhere in this FAQ and doesn't reset anything.

---

**Q: I saved settings but nothing changed. Why?**

Most scripts (Streamer Friends, Broadcaster) read `settings.json` again at the start of their next `Execute()`, so the next trigger already uses your change, no restart needed. **Bot Presence** and **Presence Role Assign** go further: they watch the file and apply relevant changes (presence text, bot profile, role lists) live, usually within a second.

---

**Q: It won't compile in Streamer.bot — `CS0012: The type 'IDynamicMetaObjectProvider' is defined in an assembly that is not referenced`.**

A real bug in older releases. A few embed-building calls used `new JArray { item1, item2 }` (C#'s collection-initializer syntax), which makes the compiler check that `JArray` implements `IEnumerable`. That check pulls in `System.Core` for `IDynamicMetaObjectProvider`, and Streamer.bot's compiler doesn't reference it by default. The equivalent constructor form, `new JArray(item1, item2)`, avoids it. Update the affected script(s) to the latest version.

---

## 📢 Broadcaster Announcements

**Q: What's the difference between the Channel-ID and Webhook options?**

- **Channel-ID** (on the **Connect** tab of the Discord, GameVox or Stoat page, with that bot's token set): the bot posts as itself.
- **Webhook** (on the same tab): no bot needed. On Discord it gets the **Watch** and **VOD/Channel** buttons as well. Editing and deleting work here too, so Broadcaster Offline can turn the live announcement into the "ended" one, just like with the bot.

You only need one of the two. With both set up and switched on, both post, each an announcement of its own: useful for a second server, but in the same channel you see it twice. Switch one off with **Post Through The Bot** or **Post Through The Webhook**; what you entered stays saved.

**Q: Since v3.2.0 my announcement is posted twice.**

A bot and a webhook are both set up for it. Until v3.1.3, **Webhook With The Bot** decided what the webhook did beside the bot, and its default was nothing. That setting is gone: whatever is filled in and switched on posts. Open **Connect** on the Discord, GameVox or Stoat page and switch off **Post Through The Webhook** (or **Post Through The Bot**), for Broadcaster and Streamer Friends each.

**Q: What is the Components V2 layout, and can I keep the old embeds?**

Components V2 is Discord's newer message layout. With **Components V2 Layout** on (the default since v3.0.0), an announcement is one card: the streamer's picture beside the title, the stats with the box art beside them, the preview image, the buttons inside the card, and a footer with the time in each reader's own time zone. The mentions stay a line above the card and ping as before.

Switch off **Components V2 Layout** on **Broadcaster → Online** (your own announcements and their ended message) or **Streamer Friends → Online** to go back to the classic embed. One thing Discord doesn't allow: a message that went out as a card can't become an embed again, so a card that is already posted stays a card until its stream is over. The next stream starts with the embed. It works the other way round too: an announcement that is live while you switch the layout on becomes a card on its next update.

GameVox and Stoat always get the classic embed — neither knows Components V2.

**Q: Can I see what my announcement will look like before I go live?**

Yes, since v3.0.0: click **Preview in Browser** at the top right of **Broadcaster → Online**. Your browser opens with the announcement drawn the way Discord shows it, with the settings as they are in the Settings window, unsaved changes included, so you can try a setting and look again without saving. Tabs on the page switch to the ended message, to a Streamer Friend's announcement, and between Twitch, YouTube and Kick; the light theme and the phone width are one click away. The same button sits on Broadcaster → Offline and on both Streamer Friends pages.

Nothing is posted. The button asks Twitch, YouTube and Kick for your channels and for the first Streamer Friend on each list, with the logins and keys BsA already has, so names, pictures, titles and categories are real, and a stream that is live right now brings its viewers and picture along. Whatever a platform can't tell (a viewer count while you're offline) or won't answer (no Kick app set up, no Google API key) is filled in with an example, and the notes above the message say so. The page draws its own copy of Discord, so spacing can differ a little from the real message.

**Q: Can I send a test announcement?**

Yes, since v3.2.0: **Send Test Announcement** on **Broadcaster → Online** and **Streamer Friends → Online**, and **Send Test Ended Message** on both **Offline** tabs. BsA posts a made-up stream through every bot and webhook set up there and lists for each one whether it arrived or why it was refused. A test pings nobody, isn't crossposted, ignores filters and the switches for announcing, and leaves your real announcements alone. Since v3.2.2 a test post is removed automatically 5 minutes after it was sent or ended; **Remove Test Posts** deletes all of them right away. Posts of a webhook or bot you've replaced since then have to be deleted by hand.

**Q: Can I use Streamer.bot's "Test Trigger" on Broadcaster Online or Offline?**

Yes. Since v3.2.2 that is a test like the ones from the Settings window: `Test Trigger` on a Twitch, YouTube or Kick trigger of `Broadcaster Online` posts a test announcement, and on `Broadcaster Offline` it ends that test. It pings nobody, isn't crossposted, leaves your real announcements alone and is removed after 5 minutes. The platform has to be switched on under **Broadcaster → Platforms**, and **Send 'Online' Announcement** (for `Broadcaster Offline`: **Send an 'Offline' Announcement**) has to be on.

Until v3.2.1 it counted as a real go-live. BsA then took you for live, and your next stream could go without an announcement while its ended message still came. If that happened to you, update; there is nothing to reset.

**Q: The test says "The action 'Broadcaster Online' didn't start". Why?**

Most likely because of its Delay. `Broadcaster Online` waits two minutes before it posts, so that the platform has a preview picture by then, but the test gives up after 15 seconds. A second click while the test still waits can say that `[BsA] - .Settings Host` did not answer within five seconds; that has the same cause.

In Streamer.bot, open `Broadcaster Online`, expand its `NO TOUCHY!` group, switch off the **Delay** sub-action and test again. **Switch it on again afterwards**, or your real announcements can go out without a preview picture. If it still doesn't start, check that the action is enabled and that its queue isn't held up.

**Q: Can I use my own preview picture?**

Yes: **Custom Preview (URL or File)** on **Broadcaster → Online → Embed Style** takes a web address or, since v3.2.0, a PNG, JPG, GIF or WebP file on your PC, up to 10 MB. It replaces the platform's preview on every platform. **Use Custom Preview** switches it off and keeps the entry. A Stoat webhook can't show pictures; the Stoat bot can.

**Q: Which placeholders can I use in the messages?**

`{user}` (the channel name), `{title}` (the stream title), `{game}` (the category), `{url}` (the link to the stream) and `{viewers}` (the viewer count). They work in **Hypeline Message**, **Custom Stream Title** and the description on **Broadcaster** and **Streamer Friends** → **Online** and **Offline**; on Broadcaster since v3.0.0. The buttons under each text box are the ones it knows; a click puts one in.

- **Broadcaster → Offline** fills them with the stream that just ended, and `{url}` is your channel; `{viewers}` is not among them.
- **One Card for Multistreams** fills them with the details of Twitch, else Kick, else YouTube, and `{viewers}` counts all platforms together.
- **Streamer Friends** fill them with each friend's own details.

**Preview in Browser** shows them filled in.

**Q: I stream on Picarto, Owncast, Rumble or TikTok. Can BsA announce my own stream there?**

Yes, since v3.0.0. Streamer.bot has stream events for Twitch, YouTube and Kick only, so for the other four a new action, `Broadcaster (Other Platforms)`, checks every 2 minutes whether you're live and hands what it finds to `Broadcaster Online` and `Broadcaster Offline`. Switch the platform on under **Broadcaster → Platforms** (**Announce Picarto**, **Announce Owncast**, **Announce Rumble** or **Announce TikTok**) and fill in your channel (Picarto: your channel name; Owncast: your server's address; Rumble: your Live Stream API URL from `rumble.com/account/livestream-api` and your channel page; TikTok: your user name). The announcement then goes to the same places with the same texts, mentions and colors as on Twitch, and joins the multistream card. Because it checks on a timer, the post can come up to a few minutes after you went live. It works without Streamer Friends.

**Q: I don't stream on one of the platforms (any more). Do I have to delete its key or channel?**

No. Since v3.1.3 every platform has its own switch under **Broadcaster → Platforms**: **Announce Twitch**, **Announce YouTube**, **Announce Kick**, **Announce Picarto**, **Announce Owncast**, **Announce Rumble** and **Announce TikTok**. Switch off the one you don't need: BsA leaves that platform out and keeps what you entered, so switching it back on is all it takes. Twitch, YouTube and Kick start switched on, the other four switched off. If you switch a platform off while you're live there, its announcement is still ended. **Check My Other Platforms**, which switched Picarto, Owncast, Rumble and TikTok together, is gone: an update hands its setting to the four new switches. **Send 'Online' Announcement** on the Online tab still switches all of your announcements at once.

**Q: My announcement on YouTube (or Picarto, Owncast, Rumble, TikTok) shows no game. Can it?**

Those platforms don't report one, but since v3.0.0 BsA can read it from your stream title: switch on **Game From Title** on **Broadcaster → Online → Embed Content** and put the game in brackets, e.g. `Hardcore day 3 [Minecraft]`. `( )`, `{ }`, `|pipes without spaces|` and `-- --` work too; the first part that looks like a game counts, and tags like `[DE]`, `[18+]`, `(Day 3)` or `(!discord)` are skipped. With a SteamGridDB key under **Broadcaster → Platforms**, the game brings its box art as well. Twitch and Kick keep the game they report. For your friends, the same switch is on **Streamer Friends → Online → Embed Content**, with a SteamGridDB key of its own under **Streamer Friends → Platforms** (the same key can go into both).

**Q: I stream to Twitch, YouTube and Kick at the same time. Can that be one announcement?**

Yes, since v3.0.0: switch on **One Card for Multistreams** on **Broadcaster → Online**. The first platform to go live posts the announcement as usual. Every platform that follows within 15 minutes (**Multistream Join Window (Minutes)** under **Debug & Testing** on the same tab, visible once **Show Debug / Testing Sections** is on under **About**; 0 means any time while the card is live) is added to that card instead of getting a post of its own: one line, viewer count and **Watch** button per platform. The mentions go out once. When a platform ends it stays on the card as ended, and the card becomes the ended message once every platform has ended. A platform that starts after the window gets its own announcement, as before.

GameVox and Stoat list the platforms as links in a **Platforms** field of the classic embed. Custom Crosspost delivers the first platform's announcement only, since it can't edit what it already posted.

**Q: A friend streams on several platforms at once. Can they get one announcement?**

Yes, since v3.0.0: switch on **One Card for Multistreams** on **Streamer Friends → Promotion** and say under **Multistream Friends** which names belong to one friend. One friend per entry, entries separated by `;`, their platforms as `platform:name` joined by `|`: `twitch:foo|kick:foo_tv|youtube:@foo; picarto:bar|tiktok:bar`. Each name as it stands in that platform's Friends list on the same tab, where every channel still has to be (Owncast by its server address, Rumble by its API URL, watch URL or name); case, `https://`, `www.` and a leading `@` don't matter. The card then works as your own: one line, viewer count and **Watch** button per platform, the mentions once, ended platforms marked, the ended message once the last one has ended, **Multistream Join Window (Minutes)** for late starters. A friend who isn't listed keeps one post per platform.

**Q: Where do the platform logos on the multistream card come from?**

From your bot. When the bot posts the card, BsA gives the bot's Discord application three emojis of its own, `bsa_twitch`, `bsa_youtube` and `bsa_kick`, the first time it draws a card, and each platform's line starts with its logo. An application's emojis work in every server its bot posts in, so there is nothing to add to your server and no emoji slot is used there. You'll find them in the [Discord Developer Portal](https://discord.com/developers/applications) under your application → **Emojis**. Delete them and BsA puts them back within a day.

A card posted through a webhook shows a colored dot per platform instead, since a webhook can't count on the bot's emojis; so do GameVox and Stoat. If Discord won't take the emojis, the bot's card uses the dots too, and the Streamer.bot log says why.

**Q: Can BsA announce on GameVox or Stoat instead of, or as well as, Discord?**

Yes. The **GameVox** and **Stoat** pages each take a webhook and, since v3.1.0, a bot of your own, both on their **Connect** tab, for your own announcements and for Streamer Friends alike. Discord, GameVox and Stoat are three delivery targets of their own: each one is posted when a stream starts, updated while it runs, switched to its ended form when it ends and, for a Streamer Friend, deleted once **Remove Old Message** takes it down. A target that isn't set up, or that refuses a post, never holds the other two back, so GameVox or Stoat on its own is enough to announce with. **Post Through The Webhook** and **Post Through The Bot** switch a webhook or a bot off; what you entered stays saved.

What each one leaves out:
- **GameVox** speaks Discord's webhook API, so it gets the Discord post as a classic embed, minus the role mentions (those roles only exist on Discord). The time moves from the embed timestamp into the footer. A webhook posts under its own name and picture, without buttons; the GameVox bot posts under its name and picture, with a **Watch Stream** button.
- **Stoat** has no author line, fields or footer in its embeds, so they become lines of text. Message and embed share Stoat's 2000 characters, so a long description is shortened. A Stoat webhook shows no preview picture, since Stoat only takes pictures uploaded through a bot account: the Stoat bot posts the stream's preview picture with the announcement.

Both bots answer `/bsa` and `/streamerfriends` on their server; on Stoat, which has no slash commands, they're typed as messages. Live roles and `/crosspost` stay on Discord. How to make the bots: [Create A GameVox Bot](Setup-Guide.md#create-a-gamevox-bot) and [Create A Stoat Bot](Setup-Guide.md#create-a-stoat-bot).

A message is only posted for a stream that is starting, so a webhook added while someone is live starts with their next stream.

**Q: My GameVox bot is online but posts nothing, and the log says 'Missing Permissions'.**

GameVox gives an app its rights only when it's installed, as a group of its own that can't be given to it by hand later. Uninstall the app from your server (**Uninstall application**), tick the permissions **52224** (View Channel, Send Messages, Embed Links and Attach Files) on the application's **Installation** tab at [developers.gamevox.com](https://developers.gamevox.com/), and install it again, leaving the permissions ticked on the confirm screen. Its ID and your settings stay.

If `/bsa` and `/streamerfriends` work for you but not for your members: a new command is the server owner's alone at first. Give them to the groups that should have them under **Server Settings → Integrations** in GameVox.

**Q: Why didn't my announcement post when I went live?**

Check, in this order:
1. **Status Log** in the Settings window. It usually says why in one line.
2. **Send 'Online' Announcement is on** (Broadcaster → Online; **Announce My Stream** until v3.2.2), and **Send an 'Offline' Announcement** (Broadcaster → Offline; **Edit Or Post When I End** until v3.2.2) for the end of the stream. Both start switched off, so nothing goes out before you've set things up. Their actions, `Broadcaster Online` and `Broadcaster Offline`, stay enabled in Streamer.bot.
3. **Filter by Category / Filter by Title** (Broadcaster → Online → Filters). If either is set, nothing gets posted unless the category matches one of your entries exactly or the title contains your keyword. Empty means no filtering.
4. You were live a moment ago. Within the **Session Cooldown** (1 hour by default) after your stream ended, BsA turns the old announcement live again instead of posting a new one (next question).
5. Nowhere to post: no bot channel (with that bot's token) and no webhook on the **Connect** tab of the Discord, GameVox or Stoat page, or the ones you set up are switched off there (**Post Through The Bot**, **Post Through The Webhook**). **Home → Right Now** says so in its first line.
6. Discord or your connection was down at that moment. BsA tries again by itself, up to five more times about 2 minutes apart, as long as you're still live.
7. Only the ended message came? Up to v3.2.1, `Test Trigger` on `Broadcaster Online` or a missed end of your last stream could make BsA think you were still live. Update to v3.2.2 or newer.

**Send Test Announcement** on the same tab shows right away whether your bots and webhooks work.

**Q: My stream dropped and came back. Do I get a second announcement?**

Not within the hour. Since v3.2.0 there are two windows, both counted from the moment your stream went offline:
- **Reconnect Window** (15 minutes): a lost connection. Your announcement turns live again; the second time within 30 minutes, it says **Connection trouble**.
- **Session Cooldown** (1 hour): a break. The ended message turns back into the live one.

After that, the next go-live is a new stream with a new announcement. Both settings are on **Broadcaster → Online** under **Debug & Testing**, visible once **Show Debug / Testing Sections** is on under **About**. Before v3.2.0 it was a fixed 20 minutes.

**Q: Random Embed Color is on — do the per-platform hex colors still matter?**

Not while it's on. **Random Embed Color** replaces the fixed per-platform colors completely; they're only used with it off. The one thing that beats it is **Use My Profile Color** / **Use Streamer's Profile Color**, whenever that finds a color.

**Q: Since v3.1.3 my ended messages have no profile picture.**

**Include Profile Picture** decides that now, and it starts switched off. Before, the small picture beside the name was on every ended message, whatever the switch said. Switch it on under **Embed Content** on **Broadcaster → Offline** for your own stream and on **Streamer Friends → Offline** for your friends.

**Q: Can an ended message show the game's box art and the profile picture?**

Yes, since v3.1.3: switch on **Include Game Box Art** and **Include Profile Picture** on the Offline tab. A card (Components V2) shows the profile picture beside the title and the box art beside game and stream length. A classic embed has one place for a picture, so the box art takes it and the profile picture sits small beside the name; GameVox and Stoat get the same. With one of the two on, that one is the picture.

**Q: Every ended message has the same orange. How do I get a color per platform?**

Broadcaster → Offline and Streamer Friends → Offline have a color per platform under **Embed Style**, like Online. The one color those pages had before is now **Standard Embed Color** (called Fallback Embed Color in v3.0), and while it holds a color it wins over the platform colors, so an install that had `#f15f09` there keeps it. Empty **Standard Embed Color** and each platform gets its own. **Use My Profile Color** / **Use Streamer's Profile Color** and **Random Embed Color** still go over both.

**Q: How does "Use Streamer's Profile Color" pick a color?**

Per streamer, in this order:
1. **Twitch only:** their chat name color, read from Twitch's API. It's the one real "profile color" Twitch, YouTube and Kick expose.
2. **Everyone else:** the dominant color of their profile picture. Pixels count by how saturated they are, so a small vivid logo beats a large muted background, and a fully greyscale avatar gives a matching grey instead of a random hue.
3. If neither works: **Random Embed Color** (if it's on), then your fixed per-platform hex.

Results are cached in memory, so each friend's color is looked up once, not on every poll. The ended message has a
switch of its own on Streamer Friends → Offline, which picks the color the same way. For your own stream, **Use My
Profile Color** on Broadcaster → Offline reuses the color Broadcaster Online found when you went live.

**Q: "Use Streamer's Profile Color" isn't working for my Kick friends.**

Kick serves profile pictures as **WebP**, and Windows only decodes WebP with the *WebP Image Extensions* component installed. Most Windows 11 installs have it, not all. Without it the color can't be read and the embed uses your configured Kick color; the Streamer.bot log then shows `avatar format not supported by Windows imaging`. Installing "WebP Image Extensions" from the Microsoft Store fixes it.

This only affects the avatar path. Twitch friends are fine, because their color comes from the API, not from an image.

**Q: A Twitch friend's embed isn't using their chat color.**

Twitch only returns a color for users who actually picked one. Everyone else gets a random preset from the Twitch client on page load; it isn't stored anywhere and can't be read back. Those friends fall through to their avatar color.

**Q: What does "Auto Crosspost" do, and is it the same as "Custom Crosspost"?**

Two different features with a similar name:
- **Auto Crosspost** (`BA_AutoCrosspost` / `SF_AutoCrosspost`) presses Discord's own **Publish** button on your announcement, so servers that *follow* your announcement channel get it too. Your channel has to be an Announcement channel.
- **Custom Crosspost** (its own section below) is an opt-in system where members register their *own* webhook and receive copies of the announcements in their own server. Nobody has to follow anything.

**Q: How does BsA know how long the stream ran?**

It asks the platform. **Show Stream Length** on Broadcaster → Offline counts from when Twitch, YouTube or Kick says your stream started, which Broadcaster Online notes when it announces the stream, so a late announcement doesn't make the stream look shorter. On YouTube it also asks when the broadcast ended, because Streamer.bot only notices that at its next check; Twitch and Kick tell Streamer.bot right away, so the offline event marks the end. When a platform doesn't answer (no Google API key, no Kick app), BsA counts from its own announcement as before. A multistream card shows the length of the platform that ended last.

For a Streamer Friend, the start is the platform's too (Picarto doesn't say, so there it's when BsA first saw the stream). The end is the last check that saw the stream live, or, on YouTube and Owncast, the end the platform reports.

**Q: Can the live announcement show how long the stream has been running?**

Yes, since v3.1.2: switch on **Show Uptime** on **Broadcaster → Online** or **Streamer Friends → Online**. It adds "Uptime 3h 12m" under the viewer count. BsA writes it whenever it updates the announcement, so it is as fresh as the viewer count beside it and needs **Update the Live Announcement** (for your friends: **Update Announcements**); in a stream's first minute it is left out. The ended message says "Live for 3h 12m" instead (**Show Stream Length**).

**Q: Show Uptime is on, but my own Twitch, YouTube or Kick announcement shows none.**

Those three tell BsA when your stream starts and when it ends, and nothing in between, so BsA doesn't edit that announcement while you're live. The uptime shows on your Picarto, Owncast, Rumble and TikTok announcements, which BsA checks itself while you're live, and on every Streamer Friend's.

---

## 👥 Streamer Friends

**Q: Which platforms can Streamer Friends announce?**

Twitch, YouTube, Kick, Owncast, Rumble, Picarto and TikTok. Each platform is its own action with its own friends list, Discord map and ISLIVE role. TikTok is the one without a public API: its liveness comes from TikTok's public live data, which TikTok can change at any time.

All seven start switched off: switch on the ones you use with **Check Twitch** and so on under **Streamer Friends → Platforms**. The switches are saved with your settings, so an import never changes them. A platform that is switched off, or has nobody on its list, says so once in the log and stays quiet after that.

**Q: How do I give one friend a text of their own?**

In that platform's `Streamer Friends (…)` action, add a `Set Argument` sub-action to the group `Custom Messages`, name the variable after the friend and put the text in its value. For the friend `aaskjer`: `%aaskjerOnlineMessage%` only while they're live, `%aaskjerOfflineMessage%` only on the ended message (both since v3.2.0), `%aaskjerMessage%` for both. The more exact one wins. Upper and lower case don't matter, so `%MauriceWeberMessage%` finds the Twitch login `mauriceweber`. A YouTube `@handle` goes in without the `@`, an Owncast friend by the server's host name, a Rumble friend by their display name. The text replaces **Generic Description** for that friend and takes the same placeholders.

**Q: My friend's ISLIVE role never gets assigned — why?**

This role comes from the platform's API, not from Discord presence. Check:
1. Their login, handle, slug or URL is in that platform's **Friends** list.
2. They're linked to a Discord account under **Assign Role To** for that platform. Owncast and Rumble pairs use `|` instead of `:` (`https://stream.example.org|123…`), because the URL already contains a colon.
3. A role is set up: either the platform's own **ISLIVE Role ID(s)**, which *replaces* "All Platforms" for that platform instead of adding to it, or the shared **All Platforms** role.
4. With **Skip Offline/Invisible Discord Users** on, the friend's Discord status mustn't be Offline or Invisible. That check needs **Presence Role Assign** (Discord → Role Assign) switched on, since that's the only script that reports Discord status.

**Q: A friend reconnects quickly after a stream drop — does that spam a new announcement?**

No. **Reconnect Window** (15 minutes) treats a quick reconnect as the *same* stream, so nothing gets posted twice. **Session Cooldown** (1 hour) covers the longer gap: if a friend goes live again within that many hours after their stream ended, their "ended" announcement turns back into a live one instead of a new post appearing. After that, the next stream gets a fresh announcement; `0` means always a fresh one. Both are on **Streamer Friends → Promotion** under **Debug & Testing**, visible once **Show Debug / Testing Sections** is on under **About**.

**Q: "Register Slash Commands Again" says it didn't work and the log shows nothing at all.**

Then Streamer.bot never found the method. `ExecuteMethod` resolves its target by the **Name** of the *Execute C# Code sub-action*, not by the action's name, and it fails silently when nothing matches. Open **[BsA] - Bot Presence**, select its C# sub-action, and set its **Name** field to exactly `[BsA] - Bot Presence` (up to v3.0.1: `[BsA] - Discord Bot Presence`). The same Name is what lets Presence Role Assign reach the shared gateway, so it's worth setting even if you never press the button.

If the log *does* have a line, it says what Discord refused — usually the bot token, or a missing `applications.commands` scope on the invite.

**Q: Other bots list their commands in their Discord profile. Why doesn't BsA?**

That section is filled from an application's **global** commands, and BsA registers its commands to the server in **Server ID** instead. That's on purpose: the bot token is usually one you also use for other things, and global registration would offer `/bsa`, `/crosspost` and `/streamerfriends` in every server that bot has joined, not just yours. Server-scoped commands also appear the moment they're registered, while global ones can take Discord up to an hour.

The commands themselves work exactly the same either way — they just aren't advertised on the profile card. With **Server ID** left empty there is nothing to scope to, so BsA falls back to registering globally.

**Q: A friend's stream is still showing as live hours after they went offline, and it never gets deleted.**

Check the log for `ended-embed edit` warnings. BsA rewrites the announcement into its "ended" form before it closes the session, and the delete timer only starts afterwards, so an edit Discord keeps refusing holds everything up. Two causes are worth ruling out:

- **You changed the bot token.** A bot can't edit a message a different bot posted. Announcements still up from the old token can only be deleted — give the bot **Manage Messages** in the announcement channel and BsA will clear them once the session closes.
- **Rate limit `30046`.** Discord limits edits to messages older than an hour. With **Update Announcements** on and a long friends list, the viewer-count refreshes can eat that budget. Turning **Update Announcements** off, or shortening the friends list, takes the pressure off.

Either way BsA gives up on the edit after a while (10 minutes after an outright rejection, 45 minutes while rate limited) and closes the session anyway, so the role comes off and the announcement is deleted on schedule.

**Q: How do I stop a brand-new "ended" message from being posted every time?**

For friends, there is no separate one: **Send 'Ended' Message** (Streamer Friends → Offline) edits the live announcement into its ended form, whether **Update Announcements** is on or not. For your own stream, keep **Update the Live Announcement** on (Broadcaster → Offline, the default; **Edit Live Announcement Instead** until v3.2.2). Switched off, BsA posts a new message and leaves the live post as it is, on Discord and, since v3.2.4, on GameVox and Stoat as well. If you want nothing at all when you end, switch off **Send an 'Offline' Announcement**.

**Q: Can members add themselves instead of me typing everyone into the lists?**

Yes, with self-linking (Discord → Role Assign → **Members May Link Themselves**; GameVox and Stoat have their own on their Role Assign tabs). A member runs `/streamerfriends link`, picks the platform and enters their account; the bot checks that the account exists and adds it to the friends list and the Discord map in one go. Details are in the Self-Assign section below.

---

## 🎭 ISLIVE Role Assignment — Presence vs. API

**Two independent systems** can grant the same "ISLIVE" role, and they deliberately don't coordinate who owns it. That trips people up, so it gets its own section.

**Q: What's the difference between "Presence Role Assign" and Streamer Friends' role assignment?**

| | Presence Role Assign | Streamer Friends |
|---|---|---|
| Source of truth | Discord's own "Streaming" activity (gateway presence) | Polling the platforms (Twitch, YouTube, Kick, Owncast, Rumble, Picarto through their APIs; TikTok off its public live data) |
| Role combination | **Additive**: "All Platforms" role + the matching per-platform role | **Override**: the per-platform role replaces "All Platforms" instead of stacking |
| Reacts to | A live→offline *transition* it saw itself | Whatever the latest poll reports |
| Removes a role it didn't grant? | Never | N/A (it's the authority for its own roles) |

**Q: Why did my role get stripped right after being granted?**

A real bug in older versions. With the same role ID set up in both systems, Presence Role Assign could see "not streaming, according to Discord" and remove a role Streamer Friends had just granted correctly via the platform API. That happened mostly when a member doesn't use Discord's stream detection at all, or when it was slow to catch up. Fixed: Presence Role Assign now reacts only to a live→offline transition it saw itself, and only removes roles it granted itself. Roles from anywhere else stay untouched, however long Discord presence says "not live".

**Q: My member intentionally sets themselves Offline/Invisible on Discord — will they still get roles?**

By default, yes. Streamer Friends ignores Discord status entirely, and Presence Role Assign usually can't see a "Streaming" activity for an Invisible member anyway, because Discord hides it. If you want Offline/Invisible members skipped, turn on **Skip Offline/Invisible Discord Users** on the matching page.

---

## 🤖 Discord Bot & Commands

**Q: What are the Discord commands?**

The bot uses slash commands. Type `/` in your server and Discord lists them with a short description; only the person who runs one sees the answer.

| Command | Who | What it does |
|---|---|---|
| `/bsa help` | Everyone | Overview of all commands |
| `/bsa setup` | Bot admins | Pick channels, roles and bot admins from menus, no IDs needed |
| `/bsa status` | Bot admins | Connection, uptime, latency and presence status |
| `/bsa refresh-presence` | Bot admins | Sends the bot's status and activity to Discord again |
| `/bsa reload-profile` | Bot admins | Pushes name, avatar, banner and About Me to Discord again |
| `/streamerfriends link` | Everyone (unless role-restricted) | Link one of your streaming accounts; leave the options empty to be guided |
| `/streamerfriends unlink` | Everyone (unless role-restricted) | Unlink one again, picked from your list |
| `/streamerfriends accounts` | Everyone | Show your linked accounts |
| `/streamerfriends list` | Self-Assign admins | Everyone linked on one platform |
| `/streamerfriends service on\|off` | Self-Assign admins | Open or close self-linking |
| `/streamerfriends help` | Everyone | How Streamer Friends works |
| `/crosspost setup` | Everyone (unless role-restricted) | Subscribe a channel on your own server to announcements |
| `/crosspost list` | Everyone | Show your subscriptions and remove one |
| `/crosspost remove` | Everyone | Remove a subscription by ID |
| `/crosspost service on\|off` | Crosspost admins | Open or close new subscriptions |
| `/crosspost help` | Everyone | How crossposting works |

**Bot admins** are the members, and everyone holding a role, listed under **Admin User/Role (IDs)** (Discord → Connect). User and role IDs can be mixed. While that list is empty, anyone with Discord's **Manage Server** permission counts as one. Self-Assign and Crosspost admins come from their own **Admin Role ID(s)** fields.

**Q: Where did `?bsahelp`, `?cc`, `?sfadd` and the other `?` commands go?**

They're replaced by the slash commands above. Discord increasingly expects bots to use slash commands, and the old prefix commands needed the *Message Content Intent*, which the bot no longer asks for. The **Discord Prefix** setting is gone with them. If your bot's activity text still says `?bsaHelp`, it's switched to `/bsa help` automatically, as long as it's still the old default.

**Q: The slash commands don't show up in my server.**

- The bot registers them by itself when it connects. With a **Server ID** set they appear right away; without one they're registered globally, which can take Discord up to an hour.
- The bot needs the **applications.commands** scope. If it was invited with only "bot", invite it again with both scopes (see **How do I make a bot?** under Discord → Connect).
- **Register Slash Commands Again** (Discord → Connect) pushes them once more, for example after a re-invite.

**Q: Setting the bot's Avatar/Banner/Description in the GUI didn't do anything.**

Historically, two causes:
- `Profile Update On Start` only pushes changes when Streamer.bot starts. You don't need it for live edits.
- **Manage Bot Profile** (Discord → Connect) is off. While it is, BsA leaves the profile alone; switching it on pushes the fields.
- `Profile Banner Url` and `Profile Description` used to be settings that weren't connected to Discord at all. They work now: the banner goes through Discord's user-profile endpoint together with the avatar, and the description is Discord's application-level "About Me", updated separately. Edits to `settings.json`, including the GUI's Save button, apply on their own within about a second; no restart or admin command needed.

**Q: Why does `/bsa reload-profile` sometimes say it's rate-limited?**

Discord rate-limits profile updates. After a successful update, BsA waits a short cooldown (about 30 seconds, longer if Discord asks for it with a 429) before allowing the next one. That applies no matter where the update came from: the command, the GUI's Save or the file watcher.

**Q: `/bsa` answers "BsA is set up for a different server" or "BsA has no server saved yet".**

Since v3.1.2 `/bsa` and `/streamerfriends` work on BsA's own server only: the one saved as **Server ID** on the Discord page (GameVox and Stoat have their own), or, while none is saved, the only server the bot is in. A bot that is in several servers needs the ID saved; then it answers there and nowhere else. If **Admin User/Role (IDs)** holds something that is no ID, `/bsa` is closed to everyone until that is corrected.

**Q: What Discord permissions/intents does the bot need?**

Under **Privileged Gateway Intents** in the Discord Developer Portal, turn on **Presence Intent** and **Server Members Intent**. Without the Presence Intent, Presence Role Assign has nothing to work with. **Message Content Intent** isn't needed anymore: commands arrive as slash commands. When inviting the bot, tick the scopes **bot** and **applications.commands**.

**Q: My bot is stuck offline and the presence never updates, no matter what I change.**

Start with `/bsa status`. It shows the connection, whether the presence is switched on, whether the settings watcher is still alive, and any error that stopped the session. Then go down this list:

- **An import, or saving the bot's script, took it offline (before v3.1.1).** Either unloads the code that runs the bots, and up to v3.1.0 only the next start of Streamer.bot ran it again. Since v3.1.1 the timer `[BsA] - Bot Presence` starts the bots again within two minutes; check that it is there and switched on under **Settings → Timed Actions** in Streamer.bot.
- **Run The Bot is off** on that platform's Connect tab. The bot goes offline within two minutes of switching it off and comes back as soon after switching it on.
- **Privileged intents got switched off.** The usual reason a bot that worked yesterday is offline today. Discord refuses the connection outright (close code `4014`) when the bot asks for an intent the application isn't approved for, and it revokes them by itself once an unverified bot passes 100 servers. BsA then reconnects without them, so the bot still comes online and the slash commands keep working; the log and `/bsa status` say so. Presence Role Assign stays without data until you turn the intents back on in the Developer Portal and restart the action.
- **Status is set to "Offline".** Under **Bot Presence** (Discord → Connect) that means Discord's *invisible*, which looks exactly like a dead bot. Pick **Online** for the green dot.
- **Activity Type is "Streaming" without a usable Stream URL.** Discord quietly drops a Streaming activity unless it carries a `twitch.tv` or `youtube.com` link, leaving the bot with no activity line at all. BsA falls back to *Playing* and logs why.
- **The settings watcher died.** Live updates rely on a file watcher, and Windows silently kills it when its buffer overflows or the folder gets replaced. `/bsa status` shows whether it's still watching; it's rebuilt on every reconnect anyway, and the settings are read again on every connect.
- **Something else drives this bot's presence.** Switch **Set Bot Presence** off (next question) and let the other thing own it.

**Q: Can I stop BsA from touching the bot's presence at all?**

Yes: **Discord → Connect → Set Bot Presence**. With it off, BsA never sends a status or activity. The bot still connects and every command and feature keeps working; it just shows as plain *Online* without an activity line, and the rest of that section is ignored. Switching it off on a running bot clears the activity immediately instead of leaving the last one stuck. It's also the quickest way to rule the presence out while you troubleshoot something else.

---

## 🙋 Self-Assign

**Q: How does a member link an account?**

`/streamerfriends link`, then pick the platform and enter the account. Members who know the drill can pass everything at once: `/streamerfriends link platform:Twitch account:yourname`. On Stoat, which has no menus or forms for bots, everything goes in one line: `/streamerfriends link twitch yourname`. What to enter per platform:

- **Twitch, Kick, Picarto:** the channel name (a pasted channel link works too)
- **YouTube:** the @handle, the channel ID, or a link to the channel or one of its videos
- **Owncast:** the server address, e.g. `stream.example.org`
- **Rumble:** their Live Stream API URL from `rumble.com/account/livestream-api` (a channel or video link alone can't tell whether they're live), plus the channel link (optional) for the name shown in announcements
- **TikTok:** the user name, as in `tiktok.com/@yourname`

The bot looks the account up before saving it, so typos and wrong platforms are caught right away. For Twitch, YouTube and Kick this needs the credentials under Streamer Friends → Platforms; Picarto, Owncast and TikTok need none.

**Q: How do "Exclusive Role ID(s)" work for Self-Assign?**

Despite the label, it takes several roles, comma-separated. A member needs *any one* of them to link or unlink their own accounts. Leave it empty to allow everyone.

**Q: Can an admin link or unlink an account for someone else?**

Yes, with the `member` option: `/streamerfriends link member:@someone`. That's reserved for the **Admin Role ID(s)** under Self-Assign; everyone else can only manage their own accounts.

**Q: I set an Admin Role but `/streamerfriends service` says I don't have permission.**

Admin commands need **both** a non-empty `SF_SelfAssignAdminRoleIds` list **and** the member holding one of those roles. While the admin role list is empty, the commands are blocked for everyone, the broadcaster included.

---

## 🔀 Custom Crosspost

**Q: What does a subscriber actually get?**

Whatever they picked in `/crosspost setup`: every Streamer Friends announcement on one platform, one specific Streamer Friend, or the Broadcaster's own announcements. It's delivered to their own Discord webhook, in their own server. Stream-ended messages and edits aren't crossposted.

**Q: Can subscribers choose how the announcements look?**

Yes, since v3.0.0. `/crosspost setup` asks for a layout before the webhook, with a preview of each:
- **Normal:** the full announcement, the way your own server gets it (a Components V2 card or the classic embed, whatever **Components V2 Layout** says).
- **Compact:** one small card per stream: who is live, the title, the game, the viewers and when it started, with a **Watch** button on the side.

Subscriptions from before v3.0.0 are **Normal**. To change a layout, remove the subscription and set it up again.

**Q: Do members need to allow DMs from the bot?**

Not for the setup. It all happens in replies only they can see, including pasting the webhook URL. The bot only sends a DM when a subscription gets paused (next question).

**Q: What happens when a subscriber's webhook stops working?**

After 5 failed deliveries in a row the subscription pauses, and the owner gets a DM. A paused subscription stays paused; the owner removes it with `/crosspost remove` and sets it up again with a working webhook.

**Q: Where do webhook URLs go for Custom Crosspost subscribers — are they stored safely?**

Yes. Every subscriber webhook URL is AES-encrypted before it's written to disk, and only decrypted in memory when an announcement is actually sent.

The key for that encryption (`BsA_Crosspost.key`) is itself protected by Windows (DPAPI) for the account Streamer.bot runs under. Someone who gets a copy of the `Announcements` folder, from a cloud backup, a support upload or a USB stick, can't decrypt anything on another PC or under another Windows account.

**Q: I'm moving to a new PC / reinstalling Windows. What happens to the crosspost subscriptions?**

Because the key only works for your current Windows account, you need the **recovery code**. Get it beforehand with **Show Recovery Code** under **Discord → Custom Crosspost** and keep it somewhere safe, a password manager for example. On the new PC, copy over `BsA_Crosspost.json` as usual (a backup with **Crosspost Subscriptions** ticked carries it), paste the code into **Recovery Code To Restore** and click **Restore From Code**. Before replacing anything, BsA checks whether the code actually opens the stored subscriptions.

Treat the code like a password: together with `BsA_Crosspost.json` it reveals every member's webhook URL.

Without the code, the subscriptions stay locked. Nothing gets deleted: they're simply skipped when announcements go out, and new subscriptions are refused until the key is back, so the old entries can't end up mixed with a new key.

Older installs kept the key unprotected. It's wrapped automatically the first time the Custom Crosspost action or the Settings window reads it.

**Q: Is there a limit on how many webhooks one person can register?**

Yes, **Max. Per User** (default 5). Keep it fairly low: every subscription means another HTTP call per announcement, so lots of heavy users can slow your announcements down or run into rate limits.

**Q: Can I restrict who's allowed to set up crosspost subscriptions?**

Yes. **User Role ID(s)** limits who can run `/crosspost setup` at all (empty = everyone). **Admin Role ID(s)** lets specific roles remove *other* members' subscriptions too, and open or close new ones.

---

## 🌐 Multi-Platform

**Q: Which platforms are supported?**

- **Broadcaster:** Twitch, YouTube and Kick through Streamer.bot's own stream events; Picarto, Owncast, Rumble and TikTok through `Broadcaster (Other Platforms)`, which checks them every 2 minutes.
- **Streamer Friends:** Twitch, YouTube, Kick, Owncast, Rumble, Picarto and TikTok.

YouTube needs a Google API key and Kick its own Client ID/Secret, in both features. Twitch is the odd one out: **Broadcaster** needs no separate credentials (it reads your own channel through Streamer.bot's Twitch connection), while **Streamer Friends** needs its own Twitch app Client ID/Secret, because it looks up *other* people's channels, which your own login can't. Picarto, Owncast and TikTok need nothing: Picarto answers without a key (its Client ID/Secret and bearer token are only for the day it starts refusing lookups again), and TikTok is read off its public live data. Each Rumble friend brings their own Live Stream API URL. For your own stream on those four, **Broadcaster → Platforms** has fields of its own: your Picarto channel, your Owncast server, your Rumble Live Stream API URL and your TikTok user name. Every platform has its own switch there, so one you don't stream on is switched off without emptying its fields.

**Q: Does going live on multiple platforms at once cause duplicate announcements or role conflicts?**

No. Each platform is tracked separately per streamer or friend, with its own session state, its own cooldowns and its own role list. **One Card for Multistreams** can also put all platforms into one announcement, for your own stream and for friends listed under **Multistream Friends** (see above). The per-platform "ISLIVE Role ID(s)" fields exist precisely so multi-platform streamers get the right role for the right platform.

---

## 🔔 Update Notifications

**Q: How do I know when a new version is available?**

Opening the Settings window checks GitHub for the latest release. When it is newer than the version you have installed, a notice at the top of the window names it, with **Release Notes** to open the releases page, and the window's title says **🔔 Update available**. ✕ on the notice hides it until the next release comes out; the title keeps the note. Home and About show the version you run.

**Q: Can I check for updates without opening the full Settings window?**

Not yet. The check runs when Settings opens.

---

# Is Better Stream Announcements an AI Slop?

Partially, yes. The project was developed with input from the Streamer.bot community and with the help of AI.
But I've put a lot of time, heart and soul into it, and my goal was a robust, reliable set of Discord integrations for streamers that's still easy to set up.
I understand that some people, especially IT-savvy ones, will dislike the project because of the AI involved, and I fully understand and respect that point of view.
I had a lot of fun making it, as with all my other projects. It was my way to "learn" coding while using AI for something worthwhile.

AI can introduce bugs, and I'm not a developer in the classic sense. But I spend a fair amount of time fixing every bug that turns up while testing.
If you still find bugs or have something to say, I'd love to hear it :)
