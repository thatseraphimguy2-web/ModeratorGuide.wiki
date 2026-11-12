# Welcome to the AviraWynn Moderator Wiki!
This page is intended to act as a repository for the rules, guidelines, and tools used in moderating Twitch streams and a community Discord. The content is geared towards AviraWynn, but may be applicable or useful in other streams/communities too.

## Table of Contents
* [Moderation](#Moderation)
  * [Rules](#Rules)
  * [Guidelines](#Guidelines)
* [Twitch](#Twitch)
  * [Commands](#Commands)

* Discord
  
***
  
# Moderation
As a moderator, you are being trusted with a significant chunk of power. While there is little that you can do that is permanent, you can absolutely disrupt the normal flow of stream.  
  
That being said, accidents *will* happen. Banning with a misclick, pinning the wrong message, or clearing channel point redeem history without noticing someone redeemed Shiny Rock \*cough\* are all a part of the mod learning experience.  
  
As such, I've put together some rules and guidelines for everyone to follow.

## Rules
### Rule 1: Operate from a position of respect
Respect each other, respect the chatters and critters, and most of all, respect Avira. Disrespect comes in the form of insults, slurs, and bullying beyond the point of being funny. Luckily, we all seem to have a very good grasp of the line between teasing and being cruel. However, if you see something you think crosses that line, call it out.

### Rule 2: Avira has the final say
Feel free to push back and argue ideas and suggestions - you were chosen as a moderator because your voice is valued in the community - as long as you're following rule #1 while doing it. In the end, however, Avira has the final call. This is **her** space, and our main goal is to help make it work that way.

### Rule 3: Read the Twitch Community Guidelines
Ew, I know, homework, but it's good to have an idea of what is allowed on the platform versus what is not. For example, did you know jokes about unsafe driving (i.e. drinking then driving, or chatting while driving) are actually a suspendable offence?  
Click [**here**](https://safety.twitch.tv/s/article/Community-Guidelines?language=en_US) to see the guidelines.

## Guidelines

### Don't abuse redeems
As moderators, we are allowed to refund our own channel points (see [Redeems](#Redeems)). While the temptation may be there to spam redeems, please try to keep it to funny/entertaining moments.

### Trust your gut
If something doesn't feel right, act on it. Acting can mean a number of different things, but there's a general pathway for escalating actions:
  
1. Call it out in chat
2. Delete the message
3. Time out the user
4. Warn the user
5. Ban the user
  
Depending on the context, you can skip steps and go straight to a timeout or ban. Feel free to ping other mods in the Discord for a group discussion if unsure.
  
**If in doubt, time them out.**
  
***
  
# Twitch
Moderating on Twitch can be a breeze, but it can also be a huge pain in the ass. Moderating on Desktop is almost always easier than moderating on the mobile application, but the most recent mobile update has **significantly** improved both the UI and the ability to moderate.
  
## Chat Commands
There are two different kinds of commands on Twitch, slash (`/`) and exclamation mark (`!`) commands.

### Slash Commands
Slash commands come from Twitch itself, and are where the majority of moderator-based actions will come from. Most slash commands are unavailable to general chatters, and are limited to moderators only.

The most common slash commands you will use are:

**Warn:**  
* `/warn [user] [reason]` - presents the specified user with a warning that they have to accept prior to being able to chat again. Their acceptance of the warning is noted in the moderator logs.
  * `[user]` is a required field, and can either be the chatter's name (i.e. /timeout AviraWynn) or an `@` mention (/timeout @AviraWynn). I personally prefer to use the `@` to ensure I'm spelling the name correctly.
  * `[reason]` technically optional but highly recommended, as it is what is displayed to the user to accept.
  
**Timeout:**  
* `/timeout [user] [duration] [reason]` - prevents a user from chatting for [duration]. They can still view stream and the chat, but they cannot use redeems, post GIFs, or generally interact while timed out. I *believe* they can still gift subs, but I haven't been able to confirm this.
  * `[user]` is required; see example above.
  * `[duration]` is an optional field, and will default to 600 seconds (10 minutes). Can be entered as seconds, or with a modifier (i.e. 2d = 2 days, 6h = 6 hours). Maximum is 1,209,600 seconds, or 2 weeks.
  * `[reason]` is an optional field, and just adds a note to the Moderation log.
* `/untimeout` `[user]` - disables any remaining timeout duration of a timed out user
 
**Banning:**  
* `/ban [user] [reason]` - permanently bans a user from chatting, or interacting with stream at all. There is an option to prevent banned users from even viewing stream, however I do not know if this has been activated.
  * `[user]` is required; see example above.
  * `[reason]` is optional; see example above.
* `/unban` `[user]` - reverses the ban on the specified user

**Misc:**  
* `/poll` - opens the Poll menu - see [Polls](#Polls)
* `/prediction` - opens the Prediction menu - see [Predictions](#Predictions)
* `/shoutout [user]` - used to highlight a particular user's channel, providing chat a link to easily follow them. There is also a `!shoutout` command; either can be used. Often used to promote Avira's streamer friends in chat if the auto-shoutout doesn't go off
* `/announce [message]` - used to show a particularly highlighted message in chat. Often mis-used by Seraphim for nefarious purposes, it is designed to help chatters know of important information either in the current stream or upcoming streams
* `/raid [user]` - begins the raid countdown into the specified user's channel. Avira will most often be the initiator of this command, but it is good to know just in case
* `/unraid` - cancels any current raid countdown
  
### Exclamation Mark Commands
Exclamation mark commands are added by various bots within chat, and therefore have a wide variety of uses. Some of these may be limited to moderators, but many are often available to the general chat.
  
There are three primary chat bots that are used in Avira's channel:
* Sery bot
* StreamElements
* MixItUp (a.k.a ~~Avira's spawn~~ ~~crotch goblin~~ ~~little shit~~ soks_bot)

**Sery bot:**  
Full command list [here](https://docs.sery.bot/commands/all-commands-az/) - note that not all of these commands are active.
Sery is more of a fellow moderator than a chat bot, but has still accumulated a fair share of chat commands from its' development over the years. The ones most used in Avira's chat are `!dadjoke` or the various animal fact commands. These are available to all chatters.

**StreamElements:**  
Command list [here](https://streamelements.com/avirawynn/commands).
StreamElements is the bot we (as moderators) have the most control over. It is responsible for commands such as `!followage`, `!roulette`, and `!tsun`.
It has a mix of general and moderator-level commands, and new commands can be added with simple variables.
To add a new command, use `!cmd add [command name (no exclamation mark)] [command text]`
For example, when adding the `!yawn` command, I used `!cmd add yawn Awiwi has yawned {$count yawn} times... tell her to fix her sleep schedule`. The `{$count yawn}` is a variable that increased each time the `!yawn` command is used.

**MixItUp:**  
The MixItUp bot is the main one in chat, but is controlled almost entirely through the desktop application. Things like quotes, tracking the daily mushrooms, `!consume`ing mushrooms, and finding out how stinky Avira is (100% all the time) are all powered through MixItUp. As the control is done through the desktop, only Avira has the power to add, change, or remove commands.

## Chat Actions
While chat commands are useful, there are other ways to perform in-chat activities. In particular:
   
* Pinning messages
* Timing out
* Banning
* Polls
* Predictions

### Pinning
Pinning messages attaches them to the top of chat for all to see.
  
**Desktop**  
Pinning on desktop is very straightforward. Hover over a message and a small pin icon will appear. Click it, and it and you will be asked to confirm you want to pin that particular message. Once pinned, you will be asked to set a duration, with the default being 20 minutes. Even once it's been pinned, you can unpin it at any time by clicking the three vertical dots and selecting "Unpin this message"

**Mobile**  
Pinning on mobile, however, can be a godforsaken nightmare, depending on your application version. I will include screenshots of both the old and the new versions, just to cover the bases.
  
New:  
To pin a message, long-press on that message and you will be presented with three options - pin, copy, or reply. Select "pin" to pin the message. From there, the pinned message can be interacted with. Select "Unpin after" to be able to set the duration of the pin.

Old:  
~~Don't even try it's not worth it~~ To pin a message, long-press on the user's name to bring up their user card. From there, scroll down until "Pin message" is displayed. Press this to pin the message (hope you long pressed on the right message!). Please note that a) you cannot pin your own messages and b) there is no way to set the duration of the pinned message, it will expire after the default 20 minutes.

## Timing Out/Banning
In standard desktop view, you can click on a user's name to bring up their user card. From here, you can click:  
* 🚫 to ban them  
* 🕔 to time them out for 10 minutes  
* ⚠️ to warn them  
  * a secondary menu will open with the chat rules populated so you can choose which one(s) to warn about, or you can enter your own.
* 👤 to mod them (maybe don't do this one?)