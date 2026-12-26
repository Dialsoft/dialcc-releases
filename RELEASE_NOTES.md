# DIALCC release notes

> Chit Chatters: global chat channels for The Major BBS v10
>
> By Marc (Dialsoft) and Claude (Anthropic AI).

Newest first. Each `## vX.Y.Z` section becomes a GitHub release (zip + Setup.exe)
and is shipped inside the package as DIALCC\DIALCC.RLN.

## v4.0.3 (2026-12-26) Settings screen opens

> The settings screen no longer locks up the sysop who opens it

Fixed
- **S** (settings) locked up the channel: the screen never came and no key
  was taken any more. The BBS locks the keyboard until such a screen has
  been sent, and Chit Chatters forgot to send it. 4.0.2
  has this fault.

Nothing else has changed. Your settings and data stay as they are.

## v4.0.2 (2026-12-25) Chit Chatters returns

> The 1999 global chat module, rewritten for The Major BBS v10

Chit Chatters 3.00 was the last version, for Worldgroup in 1999. This one is
written anew for The Major BBS v10, with the same commands and the same
channel file.

New
- **No activation code and no trial period.**
- **Channels are edited on the BBS.** The sysop adds, changes and deletes them
  on the Chit Chatters page. Changes work at once, for everyone online.
- **Settings screen** for the keys, command names, notices and limits, also
  live.
- A page for callers: how it works, their channels, advanced options.
- **Flood guard**: at most 8 lines in 10 seconds, or what you set.
- Directed messages find names with spaces, and part of a name is enough.
- CHITCHAT DEF and ]]=DEF go back to the default frequencies.
- Long chat lines are wrapped between words.
- Installer, uninstaller, and a manual that explains every setting.

Changed
- Only callers who are fully logged on can chat or see chat. With DIAL2FA,
  someone still at the code prompt gets nothing.
- Callers' frequencies are filed by channel sign, so adding or removing a
  channel no longer mixes up everyone's frequencies.
- CHITCFG GO refuses a channel file with mistakes and says which lines to
  correct. The channels in use stay.
- A frequency too large to be one is refused. 3.00 turned it into another
  number.
- The data files are in the DIALCC folder. An old DIALCC.CFG is taken over at
  the first start. Old options and callers' old frequencies are not.
- The text variables CHIT_CMD and CHIT_FREQ are gone.

Fixed
- Overlong lines, long lists and many channels could overwrite memory and stop
  the BBS.
- Reloading the channels checked the wrong value and could leave none.
- CHITLOF showed the logon setting in place of the logoff setting.
- Dice were restarted from the clock for every die, so they often repeated.
- Percent signs in chat lines are plain text.

4.0.1 was an internal build of the same version and was never published.
