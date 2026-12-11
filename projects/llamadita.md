# Llamadita · [llamadita.com.ar](https://llamadita.com.ar)
*Built together with a partner.*

**The problem.** Apps for talking while gaming come in two kinds. Some are light and fast, but have little chat and almost no video. Others have everything, but use a lot of memory and charge for quality: on the free plan, screen sharing comes at lower quality. We wanted an app with everything people use every day, that doesn't eat the computer's resources and doesn't charge for quality.

**What we built.** A desktop app for Windows and a web version, for groups of friends and communities.

## What it does

**Calls and voice**
- Servers with voice channels for up to 10 people, and direct calls between two friends.
- Per-person volume, mute and deafen.
- Microphone calibration: a meter shows the background noise and you choose from where it counts as voice.
- A floating window that stays on top with the call when the app is minimized.

**Screen sharing and camera**
- Full screen or a single window, up to two monitors at once, with the computer's sound.
- Viewers choose the quality they prefer.
- **Our own screen engine**: a separate program that captures the screen and compresses it on the graphics card. In our measurements it went from 45 to 60 frames per second at full screen and cut processor use from 8% to 1.4%.

**Chat**
- Text channels and private chats, with emojis, reactions, mentions, GIFs, files and link previews.
- Pinned messages, drafts, editing and chat history backup.

**Community**
- Accounts without passwords: you sign in with a code sent by email.
- Friends with online status, servers you join with an invite code.
- Ranks and badges with colors, created and assigned by each admin.
- A music bot that plays the same song at the same time on every computer in the call.

**Admin and security**
- Admin panel to see users and channels, block accounts and monitor usage.
- Updates install automatically, and only if they are digitally signed by us.
- Test bots that join real rooms to test with full rooms.

## Result

- More than 100 updates in a month and a half, delivered automatically to every user, each one recorded with what changed, why and how it's verified.
- About 70,000 lines of code across the app, the servers, the screen engine and the website.
- Used by a real group of about ten people (last measured in September 2026).
