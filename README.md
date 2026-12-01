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

In-game, press **Enter** to type and **Tab** to switch who you're talking to. The
AstroChat window holds your settings and mute lists, and for hosts, the
moderation tools.

## Reporting a problem

Open an [issue](../../issues/new/choose) and pick **Bug report**. It helps a lot to
attach logs: in the AstroChat window, use **Package Logs** in the Diagnostics
section and attach the zip it creates. Logs never contain chat messages.

## Credits

Logo and icon by **Shun**. Check out her socials on
[Twitch](https://www.twitch.tv/shun_723/about).
