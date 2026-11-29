# TF2 Toolbox

Cheat & bot detector, live match HUD, chat translator and more for Team Fortress 2.

This program shows who is in your TF2 match. It flags likely cheaters and bots, checks demos for cheats, translates the chat, and runs HoovyGPT, an AI chat bot that talks like the Heavy.

![TF2 Toolbox: the player list with the cheater score, then the Cheat check, Duels, Chat, Status and Help pages](docs/tf2-toolbox.gif)

*The real program with made-up players.*

## The folder

After you extract the ZIP, the folder has only these files:

| File | When |
|---|---|
| **`1 - Install.bat`** | One time: installs everything. Open it again to add or change a key. |
| **`2 - Start TF2 Toolbox.bat`** | Each time you play. |
| `README.md`, `docs` | This page. |
| `app` | The program itself. You do not need to open it. |

## Procedure: Install (one click)

1. On this page, click the green **Code** button. Click **Download ZIP**.
2. Right-click the ZIP file. Click **Extract All**.
3. Open the file **`1 - Install.bat`**.
4. Do what the black window tells you. For each question, push **Enter** to accept the answer in capitals. To skip a key, push **Enter** without a key.

If Windows shows "Windows protected your PC", click **More info**, then **Run anyway**.

The setup does all of this for you:

| Step | What the setup does | What you do |
|---|---|---|
| Python | Installs Python if it is not installed (free, from python.org). Installs the two Python packages the scanner needs. | Nothing. |
| Cheat check | Downloads demo-analysis (free, open source, [github.com/Nocrex/demo-analysis](https://github.com/Nocrex/demo-analysis)) and checks that the file is correct. | Push **Enter**. |
| Steam | Closes Steam and sets the TF2 launch options. Keeps your own launch options. | Push **Enter**. |
| Steam API key (optional) | Opens [steamcommunity.com/dev/apikey](https://steamcommunity.com/dev/apikey) and tells you what to click. | Type `localhost`, click **Register**, copy the key, paste it in the black window. |
| steamhistory.net key (optional) | Opens [steamhistory.net/account#developer](https://steamhistory.net/account#developer). | Log in with Steam, make a key, paste it. |
| HoovyGPT (optional) | Opens [aistudio.google.com/api-keys](https://aistudio.google.com/api-keys) (Gemini, the main AI), then [console.groq.com/keys](https://console.groq.com/keys) (Groq, the backup AI). Saves the keys and lets HoovyGPT talk. | Make each key, paste it. |
| Translation backup (optional) | Opens [deepl.com/pro-api](https://www.deepl.com/pro-api) (DeepL API Free, 500,000 characters a month). Chat is translated in this order: 1. Google Translate (no key), 2. DeepL (when you made a key), 3. MyMemory. Each one is asked only when the one before it fails, for example "too many requests" in a busy lobby. | Make the key, paste it. DeepL asks for a card to check you're a person; the free plan costs nothing. |
| Start | Starts TF2 and the scanner. | Push **Enter**. |

All keys are free. To add a key later, open `1 - Install.bat` again. A scanner that is already running picks up a new key by itself within a few seconds.

The setup saves the keys in `C:\Users\<you>\.secrets\tf2translator\.env`, not in the scanner folder. Keep your keys secret.

## Procedure: Use the scanner

1. Start TF2. Set TF2 to **Windowed** or **Fullscreen Windowed** (TF2: **Options > Video**).
2. Open the file **`2 - Start TF2 Toolbox.bat`**. No black window stays open. This is normal. (The install can also start it for you.)
3. In the game, push **F9** to show or hide the scanner window.
4. To stop the scanner, push **F9**. Click the **X** at the top right.

| Key | Function |
|---|---|
| **F9** | Shows or hides the scanner window. |
| **F8** | Unlocks the translations, so you can move them. Push it again to lock them. |

To use HoovyGPT, open the **Duels** page and click **HoovyGPT + Duels**. It starts off each time, so it never talks by surprise. When it is on, it answers chat lines from other players from your account. Every other answer starts with `HoovyGPT:`, so players know that it is the bot. Players can type `!badbot` to mute it and `!goodbot` to unmute it.

## What the scanner shows

| Where | What |
|---|---|
| Mini HUD (top of the screen, always on) | The enemy line-up, their Medics (**MEDIC DOWN - PUSH** when one dies), and their Spies. |
| Alerts | A short message at the top of the screen when the scanner finds something. |
| **Players** page | Both teams with class, HP, kills/deaths and flags. Filters (flagged, cheaters, new accounts) and search. Click a player for the reasons, Votekick, Mark cheater, SteamHistory and chat buttons. |
| **Cheat check** page | What demo-analysis found in the demo of your match, with the tick to jump to. **Export evidence** makes a folder next to the demos for the selected player: a copy of the demo, the saved detections and `report.txt` (SteamID64, profile link, each check with its ticks and the `demo_gototick` command). **Record only with a flagged player** (on by default): TF2 records a demo only while someone flagged is in your match, so clean matches never fill your disk. The page shows if a recording is running. |
| **Duels** page | HoovyGPT on or off, running duels and their scores, the AI model and the free answers left today. |
| **Chat** page | Announcer, "ez" after your kills, post translations in chat, country kill score, auto-reconnect when idle, and the chat commands (each on or off). |
| **Status** page | The connections, whether each function works, and the keys. |
| **Help** page | Every key and every chat command, with what it does. |

## How the cheater score works

The toolbox does not say "cheater" or "not cheater". It gives every player a **probability**,
and shows every clue behind it with its multiplier, so you can see why.

### The method

1. **Start from the base rate.** About 2% of players in a casual lobby are assumed to cheat
   (odds 1 : 49).
2. **Every clue multiplies the odds.** A clue's multiplier (likelihood ratio) is how much more
   often cheaters show it than honest players: ×10 means ten times more common among cheaters,
   ×0.5 means twice as common among honest players. This is Bayes' rule:
   `odds = start odds × clue 1 × clue 2 × ...`
3. **Overlapping clues count once.** Lists that copy each other are one list. Account age, hours
   and profile all say "how established is this account", so they are one group (the strongest
   in full, the next at half strength, and so on).
4. **Rates need a real sample.** Headshot and crit rates are compared with a statistical test
   (a beta-binomial Bayes factor) and only from 10 kills on. 3/3 headshots never moves the score.
5. **Bands:** under 10% Clean, 10% Watch, 35% Suspicious, 70% Likely. **Proven** needs proof:
   something an unmodified game can't do, like aiming past the 89° pitch limit.

Example: start 1 : 49 (2%). On one cheater list (×30): 38%, Suspicious. Plus a 90-day-old
account (×5.3): 76%, Likely.

The score only advises. Nothing acts on it automatically: no votekick, no report.

### Where the multipliers come from

Each number comes from **measured** data (from logs.tf and the cheater lists) or **published
studies**.

| Clue | Evidence | Multiplier |
|---|---|---|
| Start (2%) | No measured TF2 figure. PUBG banned 0.3% of its players in one month [2]; 0.9% of players on a 2011 TF2 server had a VAC ban [1]; casual bots dropped after the 2024 ban wave [9]. | 2% (adjustable, 1–4% is defensible). Low confidence. |
| Cheater lists | Measured on 7 lists: the official TF2 Bot Detector list and its fork are the same list; roto holds 93% of the official list; most entries were last seen in 2021. No list publishes a false-positive rate [8]. | ×30 for 1 independent list, ×100 for 2, ×200 for 3+. Old entries count less (half the extra every 3 years). |
| SteamRep "suspicious" | All of its entries are trade-scam bans, not cheating. | ×1.3 |
| VAC / game ban | An estimated 15–30% of cheaters have an earlier ban against 2–4% of honest players [3][4]; 7.9% of banned accounts are repeat offenders [4]. A ban seen in casual is from another game. | ×8 when new, ×5.2 after 1 year, ×2.6 after 3, never under ×1.5; ×1.25 per extra ban, max ×12 |
| Community ban | 20% are lifted within about a month: rule breaking, often not cheating [3]. | ×1.3 |
| Account age | Measured: 3,926 listed cheaters against 3,255 logs.tf players, plus the age at ban of 2 million banned Steam accounts [3]. Fitted as a straight line on log age. | (days / 730) ^ -0.8, between ×0.25 and ×6. 90 days ×5.3, 1 year ×1.7, 2 years ×1, 10 years ×0.25 |
| TF2 hours | No TF2 data. Bots idle hours; banned accounts with playtime averaged 1,752 hours [4]. Hidden hours count as nothing. | Weak: 0 h ×3.5, 100 h ×1.7, 500 h ×1, 3,000 h ×0.54 |
| Profile | Non-public profiles: 12.8% of cheaters vs 11.3% of honest players [1]. | Private ×1.1, never set up ×1.8, level 0 ×1.5, limited ×2 (max ×2.5) |
| Flagged friends | 70% of honest players have no cheater friends; 70% of cheaters have 10%+ cheater friends; ~15% of cheaters have mostly cheater friends [1]. | Any ×1.8, 10%+ of friends ×3, half or more ×6 |
| Profile comments / chat accusations | Only 15–30% of player reports led to a conviction [6]; 6.1% of reported-but-clean accounts were banned later [3]. One accusation says little. | Comments ×1.3 to ×2; called a cheater in chat by 2 players ×1.5, 3+ ×2.5 |
| Sniper headshots | Measured: 16,237 Sniper rifle kills in public logs.tf logs, 72% headshots. Set wider than measured so good honest Snipers aren't flagged. | Compared with an aimbot rate (~93%), between ×1 and ×30. 24/26 ×5, 15/15 ×24 |
| Random crits | Random crits are 2–8% of ranged shots, up to 60% for melee [7]. Melee and rapid-fire weapons are left out. | Honest ~10% of kills; between ×1 and ×20 |
| Kill rate | Cheaters' kill ratio 0.77 vs 0.40 for others in PUBG, overlapping heavily [2]. Only a rate far outside the rest of the lobby counts. | Up to ×5 |
| Bot copied a name | No data: bots copy names by design, humans rarely share an exact name. | ×30 |
| Demo check, weak signs | Aim snaps, flicks, double taps, backtrack: cheats make these, but so can lag. No public calibration [6]. | Low caps; high ping shrinks them to a quarter |
| Demo check, proof | Aim past the 89° pitch limit: an unmodified game can't send it. | ×1000, Proven |
| Server ban for cheating | A SourceBans ban whose reason names cheating. Treated as proof by choice; the reason is typed by an admin and can be wrong. | ×1000, Proven |

### Limits

- **False positives happen**, mostly from stolen accounts that were used for cheating and later
  returned [5], and from players who are simply very good. A high score means "watch this player",
  not "guilty".

### Sources

1. Blackburn et al., "Cheaters in the Steam Community Gaming Social Network" (2011): https://arxiv.org/abs/1112.4915
2. Kim & Tsvetkova, "Cheating in online gaming spreads through observation and victimization": https://arxiv.org/abs/2003.11139
3. CheaterCheck, Steam ban statistics: https://cheatercheck.io/stats
4. SteamBans data project (3,993 banned accounts): https://gavinschmidt47.github.io/SteamBans.html
5. PUBG dev letter on where cheating accounts come from: https://pubg.com/en/news/6471
6. VACnet and Overwatch conviction rates (GDC 2018): https://www.pcgamer.com/vacnet-csgo
7. TF2 wiki, Critical hits: https://wiki.teamfortress.com/wiki/Critical_hits
8. TF2 Bot Detector wiki: https://github.com/PazerOP/tf2_bot_detector/wiki
9. TF2 2024 ban wave: https://pcgamer.com/games/fps/team-fortress-2s-player-count-doubles-after-fan-pressure-sees-valve-step-in-with-a-bot-demolishing-banwave-and-a-firm-line-on-appeals-no
10. Gu & Pepe 2011, likelihood ratios of a continuous marker (method): https://pubmed.ncbi.nlm.nih.gov/20639522/
11. logs.tf public API (own measurements): https://logs.tf/api/v1/log

## Chat commands

Other players (and you) can type these commands in chat. The **Help** page in the scanner shows all of them. You can switch each one off on the **Chat** page.

| Command | Function |
|---|---|
| `!who <name>` | Information about a player. |
| `!check <name>` | A player's class and health. `!check all` shows the classes of the other team. |
| `!stats` | This match: the map, kills per team, the MVP, who died most, headshots, backstabs and crits. |
| `!mystats [name]` | Lifetime TF2 stats from Steam (hours, kills, main class) and best single-life records. Anyone can type it and the toolbox answers from your account: alone it shows whoever typed it, with a name it shows that player. Uses your Steam API key; players with private game details can't be read. |
| `!roast <name>` | A joke built from that player's real match: kills, deaths, nemesis, class, hours, account age. `!roast me` roasts you. |
| `!hours <name>`, `!cheaters`, `!ip <name>`, `!help` | More information commands. |
| `!speak <language> <message>` | Translates a message and says it in chat. |
| `!duel <name>` | Starts a duel score with a player. |

A part of a name is sufficient. Example: `!who iva` finds Ivan.

## What the setup does

You can read all of the code: `1 - Install.bat` and `app/tf2_setup.py`. The setup asks before each change.

1. If Python is not installed, it installs Python 3.13 from python.org with winget (the Windows package installer). If winget is not available, it opens python.org for you.
2. It installs the Python packages in `app/requirements.txt` (Pillow for pictures, tzdata for time zones).
3. If you want the cheat check, it downloads `cli.exe` from the official [demo-analysis v3 release](https://github.com/Nocrex/demo-analysis/releases/tag/v3), checks the SHA-256 checksum that GitHub publishes, and saves it as `app\tools\demo-analysis.exe`. If the checksum is wrong, it does not save the file.
4. It closes Steam (Steam deletes changes to its settings when it closes) and makes a backup copy of the Steam settings file (`localconfig.vdf`).
5. It adds these TF2 launch options. It keeps your other launch options. It does not change TF2 files.
6. It saves the keys that you paste in `C:\Users\<you>\.secrets\tf2translator\.env`.

| Option | Function |
|---|---|
| `-condebug` | TF2 writes its console (chat, kill feed, player list) into `console.log`. The scanner reads this file. |
| `-conclearlog` | TF2 starts `console.log` empty at each start, so the file does not become too large. |
| `-g15` | TF2 answers `g15_dumpplayer`: the scoreboard data (health, team, kills). |
| `-usercon`, `+rcon_password <random>` | The scanner sends commands to TF2 (RCON), for example `status` and chat lines. Only a program with the random password can do this. |
| `+ip 0.0.0.0`, `+hostport 27069`, `+net_start` | These start the network function of TF2 that RCON uses. |
| `+ds_enable 0` or `+ds_enable 2` | Only with the cheat check. `0` (the default, **Record only with a flagged player** on): TF2 records only when the scanner types `ds_record`, which it does while a player with a serious flag (or your mark) is in your match; it types `ds_stop` 1 minute after the last one leaves. `2` (that switch off): TF2 records a demo of each match. The scanner deletes demos where nothing was found. The switch also tells a running TF2 at once (`ds_enable` over RCON). |

NOTE: The scanner does not read or change the memory of the game. It only reads `console.log`, the demo files, and the answers to console commands.

## Why it doesn't trigger VAC

### What VAC looks for

VAC (Valve Anti-Cheat) runs alongside TF2 and looks for **cheats: programs that change the game process.** For example:
- code injected into the game (a DLL loaded into TF2, hooks on its functions);
- another program that reads or writes the game's memory (wallhacks read where players are, aimbots write where you aim);
- changed game files;
- fake mouse and keyboard input (aimbots, triggerbots).

TF2 Toolbox does **none** of these. It is a separate program, like Discord or OBS running beside the game. It never opens the TF2 process. It only uses three things TF2 gives every player on purpose: the **console log**, the **remote console (RCON)** and **demo recording**. The community tools [TF2 Bot Detector](https://github.com/PazerOP/tf2_bot_detector) and [MegaAntiCheat](https://github.com/MegaAntiCheat/client-backend) work the same way: they also read `console.log` and talk to TF2 over RCON.

### 1. The console log: a text file TF2 writes itself

- With the launch option `-condebug`, TF2 itself copies everything its console shows into a plain text file: `Team Fortress 2\tf\console.log`. This includes chat lines, kill messages and the answers to commands.
- The toolbox opens that file **for reading only**, the way Notepad would, and reads the new lines as they are added. It never writes to it.
- Example line: `xX_aim_god_Xx :  gg ez`. The toolbox sees "a player said something" and translates it if it's in another language.
- `-conclearlog` makes TF2 start a fresh, empty log each time it launches, so the file doesn't grow forever.

Reading a text file that the game writes on its own doesn't touch the game in any way. VAC has no reason to look at it.

### 2. RCON: TF2's own remote console

**What it is.** RCON (Remote CONsole) is a feature Valve built into every Source game. It lets a program send a line to the game's console, the same console you open with `~`, and get the console's answer back. Server admins use it every day. TF2 only accepts RCON because of these launch options:

| Launch option | What it does |
|---|---|
| `-usercon` | Turns RCON on in your game (normally only servers have it). |
| `+ip 0.0.0.0`, `+hostport 27069`, `+net_start` | Starts TF2's network listener on port 27069, where RCON connects. |
| `+rcon_password <random>` | The password. The setup makes a random one; without it TF2 refuses the connection. |

**How the toolbox uses it, step by step:**
1. It opens a normal network connection (TCP) to `127.0.0.1:27069`. That is your own computer, so nothing leaves your PC.
2. It logs in by sending the password in an RCON "auth" packet. TF2 answers "OK" or "wrong password".
3. For each command, it sends an RCON "exec" packet containing the command as text, for example `status`. TF2 runs it **exactly as if you had typed it in the console** and sends the printed answer back as text.
4. The toolbox reads that text, for example the player list from `status`.

**Every command it sends:**

| Command | When | What TF2 answers / does |
|---|---|---|
| `status` | Every 10 seconds | The players on the server: name, Steam ID, time played, ping. Any player can type it. |
| `tf_lobby_debug` | Every 10 seconds | Which team each player is on in a matchmaking lobby. |
| `g15_dumpplayer` | Every 3 seconds | The scoreboard: team, class, health, score, deaths, alive or dead. It exists for Logitech G15 keyboard screens and works because of `-g15`. |
| `say "..."` / `say_team "..."` | Only when a chat feature you turned on posts, or a player uses a chat command (`!who`, `!speak`, ...) | A normal chat message from you. |
| `ds_enable`, `ds_record`, `ds_stop`, `ds_mark` | Only with the cheat check | TF2's own demo recorder: start, stop, bookmark. |
| `callvote kick "<id> cheating"` | Only when you click **Votekick** | The same vote as from TF2's own scoreboard menu. |
| `retry` | Only with **Auto-reconnect when idle** on | Reconnects to the same server, like typing `retry`. |

None of these is a cheat command. None needs `sv_cheats`, and each one is something any player can type in their console by hand.

**Why it's safe even though it's an external program controlling TF2:**
- **The game does the work itself.** RCON is a door Valve built into the game. The toolbox doesn't break in: it knocks with the password, and TF2 runs ordinary console commands with its own code. Nothing in the game's memory or code changes. Only the console gets a text line, as if you typed it.
- **"External" isn't what VAC checks for.** External cheats are also caught. They aren't caught for running beside the game, but for **reading the game's memory** (`ReadProcessMemory`, used to find player positions) or **faking your input**. The toolbox does neither. All it knows about the match comes from the text answers above, which TF2 gives to anyone who types those commands.
- **No unfair information.** `status` and the scoreboard show what you could see yourself with `~` and Tab. Nothing hidden, like positions behind walls, is ever available through these commands.

### 3. Demos: TF2's own recordings

- TF2 records a demo, a `.dem` file in `tf\demos`, when told to with `ds_record`. That's the built-in demo recorder.
- After the match, a separate program ([demo-analysis](https://github.com/Nocrex/demo-analysis)) reads that **finished file from disk**, the same way a video player opens a video. It doesn't touch TF2.
- When nothing was found in a demo, the toolbox deletes it (only its own recordings), so your disk doesn't fill up.

### 4. Everything else

| What | How |
|---|---|
| Steam's `localconfig.vdf` | Only the setup, only while Steam is closed: it adds the launch options above to TF2's launch options. A backup is saved next to it first. You can see the result in Steam > TF2 > Properties. |
| Windows on top of the game | The player list, the mini HUD and the translations are ordinary Windows windows that float above TF2, like a Discord overlay window. Nothing is drawn **inside** the game. |
| F8 / F9 | Windows' `RegisterHotKey`: Windows tells the toolbox when these 2 keys are pressed. It doesn't see any other key, and it never presses keys or moves the mouse. |
| Internet | Steam Web API, steamhistory.net, cheater lists, Google / DeepL / MyMemory (translation), Gemini / Groq (HoovyGPT). These are requests from the toolbox, never through TF2 and never to the game server. |

### What it never touches

- **TF2's memory or process:** never opened, read or written.
- **TF2's code:** no DLL injection, no hooks, nothing drawn inside the game.
- **TF2's files:** `.vpk`, `.dll`, the `cfg` folder, `autoexec.cfg` and the `custom` folder stay as they are.
- **Your mouse and keyboard in the game:** never moved or pressed, no aiming, no shooting.
- **The game server:** it only talks to your own TF2. The server sees only what any player can do: chat, a vote, `retry`.
- **Other players' computers:** the "fake IP" is a made-up number it says in chat. It never looks up real IPs.

### Good to know

- VAC is about cheats. The chat features can still get you **reported or muted by players or community servers** if you use them to spam. The auto-chat switches (announcer, "ez", translations in chat) are off until you turn them on. The chat commands (`!who`, `!speak` and so on) answer other players, and each one can be switched off on the Chat page.
- The RCON port is protected by the random password that only the toolbox knows. Your router and Windows Firewall normally keep it closed to the internet.
- Valve doesn't publish how VAC works, so nobody can give a written guarantee. What's above is why tools that only read the console log and use RCON are not seen as cheats.

## Troubleshooting

| Problem | Action |
|---|---|
| The message "Steam is running" shows. | Right-click the Steam icon near the clock. Click **Exit**. Do the setup again. |
| The player list stays empty. | Stop TF2. Start TF2 again. Make sure that you did the setup. |
| The cheat check says demo-analysis is missing. | Open `1 - Install.bat` again and answer yes to the cheat check. |
| Nothing happens when you push F9. | Set TF2 to **Windowed** or **Fullscreen Windowed**. |
| HoovyGPT does not answer. | Open `1 - Install.bat` again and add the keys. Then switch it on on the **Duels** page. |
| Other problems | Look at the **Status** page and the file `app\scanner.log`. |

If you are still stuck, ask [Claude](https://claude.ai).

<details>
<summary>For developers</summary>

## Where everything is

All the code is in `app/`.

| File | What's in it |
|---|---|
| `tf2_lobby_scanner.py` | The start of the program: `main()` and `App`, which reads TF2's output and keeps the player list |
| `game_log.py` | How to read what TF2 prints: player list, kill feed, scoreboard, weapons |
| `player_flags.py` | Who looks suspicious, why, and how sure that is |
| `lookups.py` | Background threads: the RCON connection to TF2, Steam, cheater lists, profiles |
| `chat.py` | Everything said in chat: the spam limit, the queues, and most of the lines |
| `duels.py` | The `!duel` commands and scores |
| `demo_check.py` | The live cheat check: runs `tools/demo-analysis.exe` on the demo TF2 records, and keeps only demos where it found something |
| `ai.py` | HoovyGPT: asking the models and counting free answers and tokens |
| `hoovygpt_prompt.txt` | HoovyGPT's personality, in plain text |
| `screens.py` | What the window's pages share: the player list's order and filters, the page texts, and the alerts over the game |
| `settings.py` | File locations, every setting with its default, and colours |
| `tf2_translator.py` | The chat translator and its overlay (its settings are the `translator_...` ones in `scanner_config.json`) |
| `tf2_setup.py`, `tf2_icons.py` | First-time setup, and TF2's class icons copied from your TF2 install |

## How it fits together

Background threads never touch the screen. They put what they find in a queue, and `App.run`
picks it up every 150 ms: `handle_line` for TF2's output and `handle_event` for results from the
threads. `App` is one object built from parts in different files (`ChatMixin`, `DuelsMixin`,
`AIMixin`, `ScreensMixin`), so `self.` reaches all of them.

## Tests

```bash
cd app
python -m unittest discover -s tests
```

These use no free AI answers. `tests/chat_test.py` does: it sends fixed chat situations to a
real model so you can read the replies after changing the prompt.

```bash
python tests/chat_test.py  # from app/ ctf_2fort gemini-3.5-flash-lite
```

## Kept out of git

Your settings (`scanner_config.json`), your "Mark cheater" marks (`marks.json`), logs and caches.
Players are only remembered during a match (their fake IPs, for one): nothing about them is kept
once the match ends or you join another server.

Your API keys and the RCON password are not in this folder at all. They're in
`~/.secrets/tf2translator/.env`, as `KEY=value` lines (`STEAM_API_KEY`, `STEAMHISTORY_API_KEY`,
`RCON_PASSWORD`, `GEMINI_API_KEY`, `GROQ_API_KEY`, `DEEPL_API_KEY`). Keys found in an older `scanner_config.json`
are moved there the next time the scanner starts.
See `.gitignore`.

</details>
