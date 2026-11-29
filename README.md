# TF2 Toolbox

**Everything is vibecoded with Claude.**

Cheat & bot detector, live match HUD, chat translator and more for Team Fortress 2.

This program shows who is in your TF2 match. It flags likely cheaters and bots, checks demos for cheats, translates the chat, and runs HoovyGPT, an AI chat bot that talks like the Heavy.

![TF2 Toolbox: the player list with the cheater score, then the Cheat check, Duels, Chat, Status and Help pages](docs/tf2-toolbox.gif)

*The real program with made-up players.*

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
<summary>Click here for more details: VAC safety, data, cheater score and code</summary>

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
| `g15_dumpplayer` | Every 3 seconds | The scoreboard: name, ping, team, health, score, deaths, alive or dead (no class: that comes from the kill feed). It exists for Logitech G15 keyboard screens and works because of `-g15`. |
| `say "..."` / `say_team "..."` | Only when a chat feature you turned on posts, or a player uses a chat command (`!who`, `!speak`, ...) | A normal chat message from you. |
| `ds_enable`, `ds_record`, `ds_stop`, `ds_mark` | Only with the cheat check | TF2's own demo recorder: start, stop, bookmark. |
| `callvote kick "<id> cheating"` | Only when you click **Votekick** | The same vote as from TF2's own scoreboard menu. |
| `retry` | Only with **Auto-reconnect when idle** on | Reconnects to the same server, like typing `retry`. |

None of these is a cheat command. None needs `sv_cheats`, and each one is something any player can type in their console by hand.

**Why it's safe even though it's an external program controlling TF2:**
- **The game does the work itself.** RCON is a door Valve built into the game. The toolbox doesn't break in: it knocks with the password, and TF2 runs ordinary console commands with its own code. Nothing in the game's memory or code changes. Only the console gets a text line, as if you typed it.
- **"External" isn't what VAC checks for.** External cheats are also caught. They aren't caught for running beside the game, but for **reading the game's memory** (`ReadProcessMemory`, used to find player positions) or **faking your input**. The toolbox does neither. All it knows about the match comes from the text answers above, which TF2 gives to anyone who types those commands.
- **Nothing hidden.** These commands only answer with data TF2 already sends every player: `status` is the player list anyone can type, and the scoreboard data is what Tab shows plus each player's health, which TF2 itself shows to Spies and spectators (see "Where the player data comes from"). No positions behind walls, no aim, nothing a wallhack or aimbot needs.

### 3. Demos: TF2's own recordings

- TF2 records a demo, a `.dem` file in `tf\demos`, when told to with `ds_record`. That's the built-in demo recorder.
- After the match, a separate program ([demo-analysis](https://github.com/Nocrex/demo-analysis)) reads that **finished file from disk**, the same way a video player opens a video. It doesn't touch TF2.
- When nothing was found in a demo, the toolbox deletes it (only its own recordings), so your disk doesn't fill up.

### 4. Everything else

| What | How |
|---|---|
| Steam's `localconfig.vdf` | Only the setup, only while Steam is closed: it adds the launch options listed under "What the setup does" to TF2's launch options. A backup is saved next to it first. You can see the result in Steam > TF2 > Properties. |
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

## Where the player data comes from

The Players page and the mini HUD show things like enemy health, class, kills and who is dead.
That can look like a cheat, so here is exactly where each value comes from. Everything is text
that TF2 prints itself: the toolbox never reads the game's memory.

| What you see | Where it comes from | How often | What the output looks like (made-up names) |
|---|---|---|---|
| Name, Steam ID, ping, time on the server | `status`, the player list any player can type in the console | every 10 s | `#  471 "SandvichLover"  [U:1:12345678]  12:27  91  0 active` |
| Team in a matchmaking lobby | `tf_lobby_debug` | every 10 s | `Member[0] [U:1:12345678]  team = TF_GC_TEAM_DEFENDERS  type = MATCH_PLAYER` |
| Health, team, kills, deaths, alive or dead | `g15_dumpplayer`, TF2's scoreboard data | every 3 s | `m_iHealth[2] integer (67)`<br>`m_iTeam[2] integer (2)`<br>`m_iScore[2] integer (1)`<br>`m_bAlive[2] bool (true)` |
| Class | the kill feed: the weapon of the player's latest kill (a rocket = Soldier) | each kill | `HatCollector killed SandvichLover with tf_projectile_rocket.` |
| Medic down, enemy Spies | class from the kill feed, plus alive or dead from `g15_dumpplayer` | as above | `UberWaiter killed W+M1 with ubersaw.`<br>`m_bAlive[5] bool (false)` |
| Killstreaks, headshots, crits, weapons | the kill feed in `console.log` | each kill | `xX_Sniper_Xx killed PootisPow with sniperrifle. (crit)`<br>(a Sniper rifle kill marked crit is a headshot) |
| Country, account age, hours, bans | Steam's public profile data and steamhistory.net, over the internet | once per player | not from the console: Steam's website answers in JSON, e.g.<br>`"loccountrycode": "DE"`<br>`"NumberOfVACBans": 0` |

### What the console output looks like

Real output from a casual match, with made-up names and Steam IDs. You get the same by typing the
command in your own console.

`status`:
```
hostname: Valve Matchmaking Server (Frankfurt srcds4020-fra2 #255)
map     : pl_frontier_final at: 0 x, 0 y, 0 z
players : 22 humans, 0 bots (32 max)
# userid name                uniqueid            connected ping loss state
#    471 "SandvichLover"     [U:1:12345678]      12:27       91    0 active
#    437 "PootisPow"     [U:1:23456789]      47:21       76    0 active
```
`[U:1:12345678]` is the player's Steam ID; the toolbox turns it into the long form
(7656119...) for Steam's website.

`tf_lobby_debug` (DEFENDERS is RED, INVADERS is BLU):
```
CTFLobbyShared: ID:0001234abcd56789  22 member(s), 0 pending
  Member[0] [U:1:12345678]  team = TF_GC_TEAM_DEFENDERS  type = MATCH_PLAYER
  Member[1] [U:1:23456789]  team = TF_GC_TEAM_INVADERS  type = MATCH_PLAYER
```

The kill feed, which TF2 writes to `console.log` for every kill:
```
HatCollector killed SandvichLover with tf_projectile_rocket.
SpyCrab99 killed PootisPow with kunai. (crit)
```
`tf_projectile_rocket` is a Soldier weapon, so the toolbox shows that player as a Soldier.

`g15_dumpplayer`: see below.

### How `g15_dumpplayer` works

- It's a console command Valve built into TF2 for the screens on Logitech G15 keyboards. The
  launch option `-g15` turns it on.
- Type it in your own console and TF2 prints about 1,500 lines of plain text in four parts:
  `(localplayer)` and `(localplayerweapon)` are **your own** character and weapon, `(localteam)`
  is your team's score, and `(playerresource)` is the scoreboard: one value per line, for every
  slot on the server. An excerpt of that last part (made-up names and values):
  ```
  m_szName[2] string (SandvichLover)
  m_iPing[2] integer (29)
  m_iScore[2] integer (1)
  m_iDeaths[2] integer (8)
  m_bConnected[2] bool (true)
  m_iTeam[2] integer (2)
  m_bAlive[2] bool (false)
  m_iHealth[2] integer (1)
  m_iAccountID[2] integer (12345678)
  m_iUserID[2] integer (471)
  ```
- The scoreboard part has no positions, no aim and no class for anyone. The only positions in the
  whole output are your own, in the `(localplayer)` part.

### Which line belongs to which player

Every line has the same shape: `field[slot] type (value)`.

- **`field`** says what the value is (see the table below).
- **`[slot]`** says which player. Every player has a slot on the server, and every line with
  `[2]` is about the same player. The output lists one field for all slots, then the next field
  for all slots, so the toolbox collects the lines per slot.
- **`type`** is integer, bool (true/false) or string (text). **`(value)`** is the value.

| Line in the example | What it means for the player in slot 2 |
|---|---|
| `m_szName[2] string (SandvichLover)` | name: SandvichLover |
| `m_iPing[2] integer (29)` | ping: 29 ms |
| `m_iScore[2] integer (1)` | kills: 1 (TF2 calls it score here) |
| `m_iDeaths[2] integer (8)` | deaths: 8 |
| `m_bConnected[2] bool (true)` | someone is in this slot (empty slots say false and are skipped) |
| `m_iTeam[2] integer (2)` | team: 2 is RED, 3 is BLU |
| `m_bAlive[2] bool (false)` | dead right now |
| `m_iHealth[2] integer (1)` | health: 1 (not used here, because the player is dead) |
| `m_iAccountID[2] integer (12345678)` | Steam account 12345678, which is Steam ID `[U:1:12345678]` |
| `m_iUserID[2] integer (471)` | the number in the `userid` column of `status` |

**How the toolbox knows slot 2 is SandvichLover:** `m_iAccountID[2]` is 12345678, so slot 2 is
Steam ID `[U:1:12345678]`. In the `status` output above, `[U:1:12345678]` is the line of
"SandvichLover" (and its userid, 471, matches `m_iUserID[2]` too). So slot 2's health, team,
kills and deaths go to SandvichLover's row. The toolbox matches by Steam ID, not by name, because
names can be changed or copied (bots copy other players' names).

**What health looks like** for the same player (a Scout, full health 125) at different moments:

| Lines | What the toolbox shows |
|---|---|
| `m_bAlive[2] bool (true)`<br>`m_iHealth[2] integer (125)` | alive, full health: 125 |
| `m_bAlive[2] bool (true)`<br>`m_iHealth[2] integer (67)` | alive, hurt: 67 of 125 |
| `m_bAlive[2] bool (true)`<br>`m_iHealth[2] integer (185)` | alive, overhealed by a Medic: 185 |
| `m_bAlive[2] bool (false)`<br>`m_iHealth[2] integer (1)` | dead (💀): the health number is ignored |

`m_iHealth` is the health at the moment of the dump, so it changes every 3 seconds as the player
takes damage or gets healed.

**Then the numbers are turned into what you see:** health is shown against the class's full
health once the class is known (125 for a Scout, 300 for a Heavy), and a dead player gets a 💀
instead of a number.

### Why `g15_dumpplayer` isn't a cheat

- **It's Valve's own command, in the game's own code.** In Valve's public Source SDK it is
  defined in [`hud_lcd.cpp`](https://github.com/alliedmodders/hl2sdk/blob/sdk2013/game/client/hud_lcd.cpp)
  as `CON_COMMAND( g15_dumpplayer, "Spew player data." )`. The only check is for the `-g15`
  launch option; without it TF2 answers "Must run with -g15 to enable support for the LCD
  Keyboard".
- **It isn't a cheat command.** Commands that are only allowed with `sv_cheats 1` are marked as
  such in the code; this one isn't, so it works on every server, the same as `status`.
- **It only prints what your game already has.** The same file shows what it does: it prints
  your own player (`(localplayer)`), your team (`(localteam)`), the game's copy of the scoreboard
  (`(playerresource)`) and your own weapon (`(localplayerweapon)`). It doesn't ask the server for
  anything. The scoreboard part is what the server sends every player for the scoreboard.
- **Why your game knows the enemy's health at all:** the server keeps a scoreboard object with
  every player's health and sends it to every player, all the time (`player_resource.cpp` in the
  SDK: `m_iHealth` for every slot, and `FL_EDICT_ALWAYS`, "always send"). TF2 itself uses it to
  show enemy health: a **Spy** sees an enemy's health when aiming at them, and spectators see
  everyone's ([`tf_hud_target_id.cpp`](https://github.com/ValveSoftware/source-sdk-2013/blob/master/src/game/client/tf/tf_hud_target_id.cpp)
  in Valve's TF2 source). Enemy health is not secret in TF2; the normal HUD just doesn't show it
  to the other classes.
- **It only reads.** It prints text and changes nothing in the game.
- **Other community tools use it too:** [MegaAntiCheat](https://github.com/MegaAntiCheat/client-backend)
  (`src/io/g15.rs`) and [bd](https://github.com/leighmacdonald/bd) (`g15.go`) read the same
  command to get the scoreboard.

### What the toolbox never sees or does

- **Nothing hidden.** No positions, no line of sight, no aim, nothing about where anyone is.
  The data that wallhacks and aimbots need isn't in any of these answers.
- **Not live.** Health is a snapshot every 3 seconds, not a health bar that follows a fight.
- **No memory reading, no injected code, no fake input.** Those are what VAC and other
  anti-cheats look for, and the toolbox does none of them (see "Why it doesn't trigger VAC").
- **Class comes from the kill feed**, which everyone sees at the top right of the screen. Until
  a player gets a kill, the toolbox doesn't know their class.
- The community tool [TF2 Bot Detector](https://github.com/PazerOP/tf2_bot_detector) reads the
  same console output and uses RCON the same way.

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
3. **Rates need a real sample.** Headshot and crit rates are compared with a statistical test
   (a beta-binomial Bayes factor) and only from 10 kills on. 3/3 headshots never moves the score.
4. **What the percentage means:** under 10% is Clean, from 10% Watch, from 35% Suspicious, from
   70% Likely. **Proven** doesn't come from the percentage: it needs hard proof, like aiming past
   the game's 89° limit, or a server ban for cheating.

Example: start 1 : 49 (2%). On one cheater list (×30): 38%, Suspicious. Plus a 90-day-old
account (×5.3): 76%, Likely.

The score only advises. Nothing acts on it automatically: no votekick, no report.

### Where the multipliers come from

The research behind these numbers was done by Claude (Anthropic's AI) in November 2026. It read
the studies and statistics listed under Sources, and measured three things itself: Sniper
headshots in 1,800 public logs.tf logs, the account ages of listed cheaters against logs.tf
players, and how much the cheater lists copy each other. "Estimate" in the table means no data
was found for that clue, so the number is a judgement and kept low.

Every player starts at **2%**, chosen from what is known about TF2 servers: 93 of 10,354 players
(0.9%) on a VAC-secured TF2 server in 2011 had a VAC ban from another game [1], and casual bots
dropped sharply after the 2024 ban wave [7].

| Clue | Multiplier | Based on |
|---|---|---|
| On cheater lists | ×30 / ×100 / ×200 (1 / 2 / 3+ independent lists) | measured on the 7 lists the toolbox downloads [6] |
| VAC or game ban | ×8 when new → ×1.5 after 6+ years | estimate, from ban statistics [1][2][3] |
| Steam community ban | ×1.3 | ban lift rates [2] |
| SteamRep "suspicious" | ×1.3 | measured: all its entries are trade-scam bans |
| Account age | ×6 brand new → ×0.25 at 10 years | measured: listed cheaters vs logs.tf players [8], plus 2 million banned accounts [2] |
| TF2 hours | ×3.5 at 0 h → ×0.54 at 3,000 h | estimate [3] |
| Private profile | ×1.1 | Blackburn 2011, Table 1 [1] |
| Profile never set up / level 0 / limited | ×1.8 / ×1.5 / ×2 (×2.5 at most together) | estimate |
| Flagged friends | ×1.8 / ×3 / ×6 by share of friends | Blackburn 2011, section 5.1 [1] |
| Called a cheater (profile comments, chat) | ×1.3 to ×2.5 | report outcomes [2][4] |
| Sniper headshots | ×1 to ×30, from 10 kills | measured: 16,237 logs.tf rifle kills [8] |
| Random crits | ×1 to ×20, from 10 kills | TF2 crit chances [5]; the honest crit share is an estimate |
| Kill rate far above the lobby | up to ×5 | estimate |
| Bot copying a name | ×30 | estimate |
| Demo: aim snaps, flicks, backtrack | ×1.5 per sign, up to ×6; a quarter of that at high ping | estimate [4] |
| Marked as cheater by you | ×150 | your own judgement |
| Demo: aim past the 89° limit | **Proven** | the game can't send it |
| Server ban for cheating | **Proven** | a choice: the admin's ban reason names cheating |

<details>
<summary><b>The evidence behind each number</b></summary>

- **Cheater lists (measured):** the 7 lists hold 5,369 different cheater accounts. The official
  TF2 Bot Detector list and its fork (SisterHailey/tf2bd2) are the same list; roto's "trusted"
  list holds 986 of the official list's 1,061 cheaters (93%); milenko's is a cumulative copy. So
  "on 2 lists" is often one judgement, and copies count once. The median "last seen" date is July
  2021, so old entries count less (the extra halves every 3 years). The official list is
  maintainer-only "to avoid false positives" [6]; no list publishes a false-positive rate.
- **SteamRep (measured):** all 52,080 of its entries are marked "suspicious" (SteamRep bans are for
  trade scams), none as cheaters.
- **VAC / game bans (estimate):** a ban seen in a casual match is from another game, since VAC
  bans for TF2 keep players off Valve's servers. Honest players: 0.9% had one in 2011 [1], more
  now that 2.4 million VAC-banned accounts are tracked [2], so about 2–4%. Cheaters: 7.9% of
  3,993 banned accounts are repeat offenders [3] and cheaters cluster together [1], so about
  15–30%. That gives ×8 for a new ban, fading over the years.
- **Community bans:** 20% are lifted, on average 32 days later [2]: rule breaking, often not
  cheating.
- **Account age (measured):** age when seen (estimated from the Steam ID) for 3,926 listed
  cheaters, against 3,255 players in logs.tf logs of the same years [8]: 53% of listed cheaters
  were under 90 days old, against 0.2% of logs.tf players. Those lists are mostly bots and logs.tf
  players are veterans, so this was mixed with the age at ban of 2,025,027 banned Steam accounts
  [2] (33% banned within their first year, 2.7 years old on average) and an estimated age spread
  for casual players. A straight-line fit on log age [9] gave (days / 730) ^ -0.8; it is kept
  between ×0.25 and ×6, because old accounts get bought or stolen for cheating.
- **Hours (estimate):** no TF2 data. 70% of 3,993 banned accounts show no playtime, and VAC-banned
  accounts with playtime averaged 1,752 hours across their games [3], so cheaters are not only
  low-hour players. Kept weak; hidden hours count as nothing.
- **Profile:** in 10.2 million Steam profiles, 12.8% of flagged cheaters had a private or
  friends-only profile, against 11.3% of everyone else [1]. Nothing was found on "never set up",
  level 0 or limited accounts, so those are estimates.
- **Friends:** nearly 70% of non-cheaters have no cheater friends; about 70% of cheaters have at
  least 10% cheater friends; about 15% of cheaters have more than half [1].
- **Accusations:** of 837 clean accounts reported for cheating on CheaterCheck, 51 (6.1%) were
  banned later [2]. Before VACnet, 15–30% of Overwatch cases reviewed by players ended in a
  conviction (from press coverage of Valve's GDC 2018 talk) [4]. One accusation says little.
- **Headshots (measured):** 1,800 recent public logs.tf logs, players who were Sniper for 95%+ of
  the game, rifle kills only (no SMG, melee, bow or Sydney Sleeper): 684 games with 10+ rifle
  kills, 11,687 of 16,237 kills were headshots (72%). 5% of those games reach 90% or more. The
  cheater rate (93%) is an estimate. The test is set wider than measured, so good honest Snipers
  aren't flagged: 24/26 gives ×5, 15/15 ×24.
- **Crits:** random crits are 2% of ranged shots, 8% at most, and 15–60% for melee; rapid-fire
  weapons crit in 2-second bursts [5]. So melee and rapid-fire weapons are left out. logs.tf
  doesn't record crits, so the honest share (about 10% of kills) is an estimate.
- **Demo checks:** no public calibration exists. Even Valve's VACnet, trained on Overwatch
  verdicts, convicted in 80–95% of the cases it sent, with a human deciding [4]; a hand-made aim
  check deserves far less, so these stay small.

</details>

### Limits

- **False positives happen**, since no clue is proof on its own except the ones marked Proven.
  A high score means "watch this player", not "guilty".

### Sources

1. Blackburn et al., "Cheaters in the Steam Community Gaming Social Network" (2011): Table 1
   (profiles and privacy), section 3.2 (the TF2 server), section 5.1 (friends).
   https://arxiv.org/abs/1112.4915
2. CheaterCheck, Steam ban statistics: age at ban, ban lifts, reported accounts, ban totals.
   https://cheatercheck.io/stats
3. SteamBans data project: 3,993 banned accounts, repeat offenders, playtime.
   https://gavinschmidt47.github.io/SteamBans.html
4. PC Gamer on Valve's VACnet talk at GDC 2018: Overwatch and VACnet conviction rates.
   https://www.pcgamer.com/vacnet-csgo
5. TF2 wiki, Critical hits: random crit chances. https://wiki.teamfortress.com/wiki/Critical_hits
6. TF2 Bot Detector wiki: how the official list is kept. https://github.com/PazerOP/tf2_bot_detector/wiki
7. PC Gamer on the 2024 TF2 ban wave.
   https://pcgamer.com/games/fps/team-fortress-2s-player-count-doubles-after-fan-pressure-sees-valve-step-in-with-a-bot-demolishing-banwave-and-a-firm-line-on-appeals-no
8. logs.tf public API: the headshot and account age measurements. https://logs.tf/api/v1/log
9. Gu & Pepe, "Estimating the diagnostic likelihood ratio of a continuous marker" (2011): the
   method for turning age and hours into smooth multipliers. https://pubmed.ncbi.nlm.nih.gov/20639522/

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

## The folder

After you extract the ZIP, the folder has only these files:

| File | When |
|---|---|
| **`1 - Install.bat`** | One time: installs everything. Open it again to add or change a key. |
| **`2 - Start TF2 Toolbox.bat`** | Each time you play. |
| `README.md`, `docs` | This page. |
| `app` | The program itself. You do not need to open it. |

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
