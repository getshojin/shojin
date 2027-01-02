# Shōjin

Shōjin (精進) is a free match analysis app for Street Fighter 6 on PC. It reads your matches while you play and tells you, after each set, where your HP went.

**[Download the latest version for Windows](https://github.com/getshojin/shojin/releases/latest)** · [Français](README.fr.md)

Shōjin is a beta. Its numbers may contain errors, and I want to know when one looks wrong.

![The card of a finished set: the score, what cost the most HP, and where the HP went](img/set.webp)

## What it does

- It reads Street Fighter 6's memory from a separate program, read-only, while you play ranked, casual or in the Battle Hub.
- After each set, it tells you where your HP went, cause by cause, compared with your usual on the same character.
- After a session, it says what cost you the most, then what was out of the ordinary for you. If nothing was, it says so.
- It shows, cause by cause, the HP you lose and the HP you deal, your wake-ups and your punishes, with examples you can find again in the match.
- It keeps your notes per matchup and shows them to you during the set.

![A session at a glance: the biggest loss of HP, sets, matches, MR and rounds](img/session.webp)

## What it does not do

- It writes nothing into the game, injects no code and sends no input. It has no effect on your opponent.
- It shows nothing of a set in progress, apart from the score and your note: nothing that could look like help during a match.
- It does not suggest combos for now: it would rather say nothing than say something it cannot prove.
- It only works on PC, with the Steam version.

## The risk to your account

Shōjin is a third-party program that reads the game's memory. Capcom's terms forbid analysing or reverse-engineering the game, and Capcom has said that it treats every mod as a cheat. No ban for read-only memory reading has been documented to date, but the risk is not zero, and it is yours: your Capcom account could be sanctioned.

The installer shows this warning in full, and Shōjin asks you to accept it again the first time it opens.

## Installing

1. Download `Shojin-Setup-<version>.exe` from the [latest release](https://github.com/getshojin/shojin/releases/latest).
2. Your browser may say the file is not commonly downloaded: keep it. Windows then shows "Windows protected your PC": click "More info", then "Run anyway". The installer is not signed yet, which is why Windows asks. If Windows 11 says that Smart App Control blocked it, there is no "Run anyway": it refuses unsigned apps it does not know yet, and has no exception for a single one. It can only be turned off for the whole PC (Windows Security, App & browser control), and Shōjin does not ask you to.
3. Read the warning about the risk to your account, then accept it. Shōjin asks again the first time it opens, and you type YES.
4. Type your CFN name exactly as it is in the game. You can change it later in Settings, the gear at the top right.
5. Open Shōjin before you play. It never starts with Windows. Then play as usual.

After that, Shōjin updates itself when you open it.

## Good to know

- Only online matches are kept: ranked, casual, Battle Hub and custom rooms. Training, arcade and fights against the CPU are not.
- A set in progress only shows its score. The rest appears a few seconds after the last match of a ranked set. In casual, in the Battle Hub or in a custom room, where nothing says a set is over, it appears about a minute after you leave the fight.
- There is no verdict at first. Shōjin learns your usual with a character over your first 40 matches, and until then it shows what cost you the most without judging it.
- After a game update, do ten seconds of training before your first match and Shōjin finds its bearings on its own. Punishes stay hidden for the matches played on the new version until Shōjin itself is updated.
- Matches take about 5 MB each on your disk. They are kept so that old matches can be read again when Shōjin improves. Uninstalling asks whether to delete them.
- If an analysis looks wrong, click "That's not what happened" under it. If something does not work, "Download the diagnostic file" in Settings (the gear at the top right) writes a file with no player name in it, which you can post on the [Shōjin Discord](https://discord.gg/dGdggW74YZ).

## What leaves your PC

Your matches and everything Shōjin records about them stay on your PC. Shōjin goes online for two things only: downloading its own updates and, only if you turn them on, sending usage statistics. They hold the versions of Shōjin, of Windows and of the game, the country and language of your settings, whether the capture worked, how many matches you have as a range, which pages you open and a few clicks, the character and league you play, and errors in Shōjin. Never your CFN name, never anything about your opponents, never your scores, your MR or your notes. The app shows the exact list before you turn them on, and a copy of every line it has sent.

## Who makes Shōjin

I'm Babs ([@BabsNamek](https://x.com/BabsNamek) on X). I have been playing SF6 for 2 years, and it is my first fighting game. I mostly play Sagat, in low Master at the moment.

I played other games that all had plenty of sites and apps to help you and track how you play, and I did not find that for SF6.

I have been making Shōjin on my own with Claude Code since May 2026. I am an engineer and I work in finance at the moment.

What I hope to get from you is feedback on using Shōjin: what you found handy, and what is unclear or gets in your way. I can also add or remove features. My goal is to make the best tool I can to give SF6 players more visibility into their own gameplay.

You can reach me on the [Shōjin Discord](https://discord.gg/dGdggW74YZ), or on X, [@BabsNamek](https://x.com/BabsNamek).

## Why isn't the code open?

Shōjin started from curiosity: I wanted to see whether I could read the game's data. The code stays closed, mostly because it reads SF6's memory and could be used to build cheating tools. Shōjin is free, and I have no plan to sell it for now.

---

Shōjin is not affiliated with or endorsed by Capcom. Street Fighter is a trademark of Capcom.
