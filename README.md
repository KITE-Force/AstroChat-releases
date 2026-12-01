<p align="center">
  <img src="assets/Astro.png" alt="AstroChat logo" width="280">
</p>

# AstroChat

AstroChat adds text chat to **LOCKDOWN Protocol**. Players can talk to the people
around them, to the whole lobby, or privately to friends, without leaving the game
or switching to a voice app.

It is a fan-made mod and is not affiliated with the developers of LOCKDOWN Protocol.

**[Download the latest version](../../releases/latest)** ·
**[Report a problem](../../issues/new/choose)**

## What it does

- **Local chat**: talk to players standing near you. Walls block it, just like
  voice would.
- **Lobby chat**: talk to everyone while waiting for a round to start.
- **Groups**: make a private group with a short code and chat with just your
  friends.
- **Whispers**: say something privately to one person standing right next to you.
- **Speech bubbles** above players' heads, a typing indicator when someone is
  writing, and a small panel showing nearby messages that are off-screen.
- **Ghost rules**: players who have died can still chat with each other, but they
  can't pass information to the living.
- **Your own controls**: mute anyone just for yourself and filter out bad language.
- **Tools for lobby hosts**: turn public chat on or off, mute players who cause
  trouble, filter words for everyone, and review reports from players.

AstroChat works alongside players who don't have it installed; they simply won't
see the chat.

## Is it fair?

Players without AstroChat can't see AstroChat messages, so some conversations
happen out of their sight. That isn't new: friends already talk outside the game
on Discord or in a party chat, and nobody else in the lobby can hear that either.

AstroChat is, if anything, more contained than that. Local chat and whispers only
reach players who are actually close by, dead players can't pass information to
the living, and lobby hosts can turn public chat off or mute anyone who abuses it.

## Installing

### Windows

1. Download `AstroChat-<version>-windows-x64.zip` from the
   [latest release](../../releases/latest) and unzip it anywhere.
2. Start LOCKDOWN Protocol.
3. Run `AstroChat.exe`. It finds the game and connects by itself.

### Linux (Steam with Proton)

1. Download `AstroChat-<version>-linux-x64.zip` from the
   [latest release](../../releases/latest) and unzip it. Keep `AstroChat.exe` and
   `AstroChat-Linux.sh` in the same folder.
2. One time only: in Steam, open **LOCKDOWN Protocol → Properties → Launch Options**
   and set:
   ```text
   STEAM_COMPAT_LAUNCHER_SERVICE=proton %command% -dx11
   ```
   Then fully restart the game.
3. With the game running, run:
   ```bash
   chmod +x AstroChat-Linux.sh
   ./AstroChat-Linux.sh
   ```

## Windows warnings and antivirus

**"Windows protected your PC."**

AstroChat isn't code-signed, so Windows SmartScreen
warns about it, especially right after a new version comes out. Click **More info**,
then **Run anyway**.

**Why some antivirus programs flag it.**

To add chat to the game, AstroChat loads a
small module into LOCKDOWN Protocol while it's running. This is called DLL
injection. Cheats and malware use the same technique, so some antivirus engines flag
any program that does it, without looking at what the module does. AstroChat's
module only adds the chat interface. It doesn't change gameplay, and it only talks
to other AstroChat players in your lobby, through Steam: chat, typing indicators,
groups and moderation. Nothing is sent anywhere else.

**Checking a download.**

Each release links a VirusTotal report for both downloads,
where about 70 antivirus engines have checked the file; a few detections for the
reason above are expected. To check your download wasn't altered, compare its
SHA-256 with the matching `.sha256` file on the release page.

## Using it

In-game, press **Enter** to type and **Tab** to switch who you're talking to:
**Local** (players near you), **Lobby** (everyone, only while waiting for a round)
or your **Group**. If you're looking straight at another AstroChat player within
3 meters, their name also shows up in the Tab list so you can whisper to them.

The AstroChat window holds your settings and mute lists, and for hosts, the
moderation tools.

Messages are limited to 128 characters, and chat only reaches players who have
AstroChat installed.

## Commands

Type a command in the chat box and press Enter. Type `/help` in-game for the full
list, or `/help2` for just the short forms.

Some commands need you to pick a player. Use `/peers` to list the AstroChat
players in your game, each with a number like `P3`, or `/members` to list the people
in your group, each with a number like `M2`. Then use that number in the command,
for example `/mute P3`. In the lobby, the numbers also appear briefly above the
heads of players close to you, and only you can see them.

Every message in your chat history has a number too. Some commands use it, for
example `/report 42`.

### General

| Command | Short | What it does |
| --- | --- | --- |
| `/help` | `/h` | Show every command and what it does. |
| `/help2` | `/h2` | Show the short form of every command. |
| `/info` | | Show who made AstroChat, and the credits. |
| `/report <number>` | `/rep` | Report a message to the lobby host. The 20 messages before and after it are included so they can see what happened. |
| `/clear` | `/cl` | Clear your own chat history. Message numbers start again from 1. |
| `/historylimit [100-9999]` | `/hl` | Show or change how many messages your chat history keeps. The default is 300; very high values can slow things down. |

### Whispers

A whisper is a private message to one player within 3 meters of you who you can
see. The easiest way to whisper is to look at the player, open chat, press Tab
until their name shows, and type. You can also use these commands:

| Command | Short | What it does |
| --- | --- | --- |
| `/whisper P# <message>` | `/w` | Whisper to a player from `/peers`. Also works with `M#` for a group member. |
| `/reply <message>` | `/r` | Reply to the last person you whispered with. |
| `/reply <number> <message>` | `/r` | Reply to whoever sent the whisper with that message number. |

For a reply, the player still has to be within 3 meters of you. Only the person
you whisper to sees the speech bubble, and the host's public chat controls don't
affect whispers.

### Muting players for yourself

These mutes only affect what you see. The other player isn't told, and the mute is
saved between games. Muted players are hidden from you in every kind of chat.

| Command | Short | What it does |
| --- | --- | --- |
| `/mute P#` | `/m` | Mute a player. Also works with `M#`. |
| `/unmute P#` | `/um` | Unmute a player. You can also unmute people in the AstroChat window. |
| `/mutelist` | `/ml` | List the players you've muted. |

### Groups

A group is a private chat for you and your friends. Whoever creates it is the
owner and gets a 5-character code that others use to join.

| Command | Short | What it does |
| --- | --- | --- |
| `/create` | `/c` | Create a group. You can create one every 5 seconds at most, counting groups created in the AstroChat window. |
| `/join <code>` | `/j` | Join a group using its code. |
| `/leave` | `/l` | Leave your group. |
| `/group` | `/g` | Show your group's code, your role, and whether it's locked. |
| `/invite P#` | `/i` | Owner: invite a player to the group. |
| `/accept` | `/a` | Accept a group invitation. |
| `/decline` | `/d` | Decline a group invitation. |
| `/lock` | `/lk` | Owner: stop new players from joining. |
| `/unlock` | `/ulk` | Owner: let players join again. |
| `/kick M#` | `/k` | Owner: remove a member from the group. |
| `/transfer M#` | `/t` | Owner: make another member the owner. |
| `/close` | `/x` | Owner: close the group for everyone. |

### Status

| Command | Short | What it does |
| --- | --- | --- |
| `/peers` | `/ps` | List the AstroChat players in your game, with their `P#` numbers. |
| `/members` | `/ms` | List the members of your group, with their `M#` numbers. |
| `/comms` | `/cs` | Show whether you count as alive or dead (a ghost) for chat. Ghosts can only talk to other ghosts. |
| `/phase` | `/ph` | Show whether you're in the lobby, in a match, or not in a game. |

### Lobby host commands

These only work for the player hosting the LOCKDOWN Protocol lobby. They control
Local and Lobby chat only; groups and whispers are never affected. Type `/hosthelp`
in-game for the full explanation.

| Command | Short | What it does |
| --- | --- | --- |
| `/hosthelp` | `/hh` | Show the host commands and how they work. |
| `/publicoff` | `/poff` | Turn off Local and Lobby chat for everyone. |
| `/publicon` | `/pon` | Turn Local and Lobby chat back on. |
| `/publicmute P#` | `/pm` | Mute a player in Local and Lobby chat until the lobby ends. |
| `/publicunmute P#` | `/pum` | Undo that mute. |
| `/publicmutelist` | `/pml` | List the players muted in this lobby and permanently. |
| `/permapublicmute P#` | `/ppm` | Mute a player in Local and Lobby chat in every lobby you host from now on. |
| `/permapublicunmute P#` | `/ppum` | Remove a permanent mute. Players who aren't online can be unmuted in the AstroChat window. |
| `/permapublicmutelist` | `/ppml` | List the players muted in this lobby and permanently. |
| `/hostprofanity [on\|off]` | `/hpf` | Show, turn on or turn off the word filter for everyone. Filtered words in Local and Lobby chat are replaced with `*`. |
| `/hostprofanityreload` | `/hpr` | Reload the filtered word list from `%LocalAppData%\AstroChat\host_profanity.txt`. |
| `/localdistance [1-30]` | `/ld` | Show or change how far Local chat and speech bubbles reach, in meters. The default is 20. Whispers always stay at 3 meters. |

The word filter and the chat distance go back to their defaults when the lobby
changes.

## Reporting a problem

Open an [issue](../../issues/new/choose) and pick **Bug report**. It helps a lot to
attach logs: in the AstroChat window, use **Package Logs** in the Diagnostics
section and attach the zip it creates. Logs never contain chat messages.

## Credits

Logo and icon by **Shun**. Check out her socials on
[Twitch](https://www.twitch.tv/shun_723/about).
