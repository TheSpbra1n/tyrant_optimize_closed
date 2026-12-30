# TU Deck Grabber

Run these commands from the repository root in Bash or Zsh with Docker running.
The grabber talks to the game server directly. Battle commands play one fight
unless you select `arena next <count>` or `brawl all`.

## Set up once

Build a Python image with the two dependencies inside Docker.

```sh
docker build -t tu-deck-grabber - <<'DOCKERFILE'
FROM python:3.12-slim
RUN pip install --no-cache-dir urllib3 certifi
ENTRYPOINT ["python", "/tools/tu-deck-grabber.py"]
DOCKERFILE
```

Copy the [sample configuration](.tu-deck-grabber.ini) outside the checkout.
Skip the copy if you already have a config.

```sh
cp -n tools/.tu-deck-grabber.ini ~/.tu-deck-grabber.ini
chmod 600 ~/.tu-deck-grabber.ini
```

Edit `~/.tu-deck-grabber.ini`. Set `default_login` in `[CORE]` to the name of
your account section, for example `my_first_account`. Fill in `user_id`,
`password`, `syncode`, `kong_id`, `kong_token` and `kong_name` using the form
values from your own game's `api.php?message=init` request in the browser's
Network panel. Keep the file private. Preserve form encoding, including
`%2B` for a literal plus sign.

## Run

Define this shortcut in your terminal from the repository root. The Docker
volume keeps the opponent database and command history across runs.

```sh
tu_grabber() {
  docker run --rm -it \
    -v "$PWD/tools:/tools:ro" \
    -v "$HOME/.tu-deck-grabber.ini:/config.ini:ro" \
    -v tu-grabber-state:/root \
    tu-deck-grabber -c /config.ini "$@"
}

tu_grabber --help
tu_grabber hunt
```

Run `tu_grabber` by itself for the interactive prompt. Type `help` for usage
or `exit` to quit. For a single command, use one of the examples below.

| Command | Action |
| --- | --- |
| `tu_grabber init` | Refresh account data and show status. |
| `tu_grabber status` | Show player resources, daily quests, active event names and event energy. |
| `tu_grabber claim all` | Try to collect rewards from all four event types. |
| `tu_grabber claim brawl` | Collect Brawl rewards. |
| `tu_grabber claim war` | Collect Guild War rewards. |
| `tu_grabber claim raid` | Look up raid IDs and request each unclaimed raid reward. |
| `tu_grabber claim conquest` | Collect Conquest rewards. |
| `tu_grabber upgrade deck preview` | Estimate upgrades and remaining SP without spending anything. |
| `tu_grabber upgrade deck` | Spend available SP on eligible cards in the active attack deck. |
| `tu_grabber fuse deck preview` | List ready fusions in the active attack deck without changing anything. |
| `tu_grabber fuse deck` | Fuse eligible copies and put each result back into the active deck. |
| `tu_grabber hunt` | List arena opponents and their IDs. |
| `tu_grabber grab` | Show the last opponent's deck and save it if the PvP battle is complete. |
| `tu_grabber decks 12345` | Show up to five saved decks for a player ID, newest first. Reads the local database only. |
| `tu_grabber user 12345` | Show a saved player profile and decks by ID. |
| `tu_grabber user "^Red Fox"` | Find all saved players whose nicknames start with "Red Fox". |
| `tu_grabber snapshot` | Print each player's latest saved deck as `name: cards`, newest first. |
| `tu_grabber snapshot comp` | Show each player's latest fully revealed deck. `completed` is an alias for `comp`. |
| `tu_grabber snapshot guild "^Red Fox" 7 days` | Limit the snapshot to guilds starting with "Red Fox" and decks seen in the last seven days. |
| `tu_grabber sleep 1.25` | Pause for 1.25 seconds. In the interactive prompt this also sets the delay for `arena next`. |
| `tu_grabber arena` | Fight the first available arena opponent. |
| `tu_grabber arena next 3` | Play three arena fights with a one-second pause between fights by default. |
| `tu_grabber arena refresh` | Spend **50 gold** once to refresh and list arena opponents without fighting. |
| `tu_grabber arena 12345` | Fight a specific opponent. Replace 12345 with an ID from `hunt`. |
| `tu_grabber brawl` | Play one Brawl fight. |
| `tu_grabber brawl rank` | Show your rank, points and up to three ranks on each side without spending energy. |
| `tu_grabber brawl all` | Play consecutive Brawl fights until the available energy runs out. |
| `tu_grabber war` | Attack the core (slot 1) in the current guild war. |
| `tu_grabber war 3` | Attack slot 3 instead. |
| `tu_grabber -u my_second_account grab` | Read the last battle for a different configured account. |

In the interactive prompt, `status` uses the latest data received in this
session. It runs `init` if the cache is empty, including on a standalone
`tu_grabber status` call. Use `init` to refresh after energy regenerates.
Status covers Brawl, Guild War, Conquest and Raid. Energy is shown as
current/maximum when available. `?` means the server omitted the balance.

### Pasting commands and repeating arena fights

Start `tu_grabber` and paste one command per line. For example, this batch
lists opponents, waits 1.25 seconds, then plays three fights with a
1.25-second pause between them. It shows status immediately after the last fight.

```text
hunt
sleep 1.25
arena next 3
status
```

`sleep <seconds>` pauses immediately and sets the delay for subsequent
`arena next` commands in the same session. Use `sleep 0` to skip the delay.
Each new session and standalone invocation starts with a one-second delay.

`arena next <count>` takes a positive integer. Each fight uses the first
available opponent from a fresh list, just like `arena`. The series stops
if there is no stamina, no opponent, an API error or an uncertain result.
It never buys stamina or a rival refresh.

### Daily quests

`status` and `init` list current daily arena objectives with their progress
and rewards. A standalone `arena` can request `init` before the fight to
check starting progress. After the fight, each newly completed quest gets
its own line, including when several finish together. For example,

```text
Daily quest complete: Frequent Attacker - 2 WB
Daily quest complete: Imperial Killer - 20 Dominion shards
```

The client also reports SP rewards. If the server omits reward details,
the client uses the known amounts for daily quest IDs from
[`achievements.xml`](https://mobile.tyrantonline.com/assets/achievements.xml).
The messages do not trigger a claim or verify a change in your balance.

### Event and arena commands

You can also use `brawl claim`, `war claim`, `raid claim` or `conquest claim`.
`claim all` reports each event separately. An event may still be running or
its rewards may already have been collected. No claim starts a battle.

`arena refresh` never retries the purchase automatically. If it times out,
use `hunt` to see the current opponents for free and `init` to check your gold.

`brawl rank` marks your row with `>`. During a guild Brawl, it shows the
guild standings and your personal points separately. Only ranks returned
by the server are available.

`brawl all` checks event energy before each fight. It stops on an API error,
an uncertain outcome, or a balance that fails to decrease. It never buys
refills or waits for energy to recharge.

If a battle times out or the outcome is unclear, check `tu_grabber grab`
before starting another fight.

## Saved players and opponent deck history

`user 12345` looks up an exact player ID. Use `user "fox"` to search anywhere
in a nickname or `user "^Red Fox$"` for a full name. Searches use
case-insensitive Python regular expressions. The `card` command's slash
notation also works, for example `user "/^Fox\d+$/"`.

Each match shows the player's name, ID, level, Elo, guild and saved decks.
Both `user` and `decks` read only the local database. Use `hunt` to update
profiles for the current arena opponents. Players seen only in battle may
have a level and Elo of zero and no known guild.

`arena`, `arena next`, `brawl`, `brawl all`, `war` and `grab` save opponent decks after
completed PvP battles in the user database (`-b`, default `~/.tu-deck-grabber.udb`).
PvE opponents and event fortresses are excluded. Existing databases
can be used as they are. Refreshing opponents with `hunt` keeps the history.

Use `decks 12345` with a player ID from `hunt` or a battle result to see the five most
recent decks. Each row shows the last battle time and the number of known
cards. For example, `8/10` means two cards are still hidden. The count
excludes the commander and dominions. A `?` means the total was unavailable.

The newest compatible deck is updated first. The commander and dominions
must match, and the highest observed count of each card must fit in the
reported deck size. Seeing fewer cards later keeps previously revealed
copies. Different decks can look identical while cards are hidden.

### Deck snapshots

`snapshot` reads the local user database without contacting the game or
changing the saved history. It selects **one deck per player** based on the
most recent battle time and prints the results newest first. Updating a
profile with `hunt` does not change the battle time. Players without saved
decks are skipped.

```sh
tu_grabber snapshot
tu_grabber snapshot comp
tu_grabber snapshot guild "Fox" 7 days completed
tu_grabber snapshot guild "^(Red Fox|Blue Wolf)$"
tu_grabber snapshot 7 days
tu_grabber snapshot 12 hours
tu_grabber snapshot from-date 2026-12-01
tu_grabber snapshot guild "Fox" from-date 2026-12-01T18:00:00+03:00
tu_grabber snapshot "Fox" 3 days > decks.txt
```

In the interactive prompt, omit `tu_grabber`. The guild filter searches the
latest saved guild name using a case-insensitive regular expression. The
`guild` keyword is optional for patterns that cannot be mistaken for dates
or flags. Use `snapshot guild "comp"` to search for a guild containing "comp".
Without a guild filter, players with unknown guilds are included too.

Use `comp` or `completed` to select the most recent fully revealed deck for
each player. If the newest deck has 8/10 cards and the previous one has
10/10, the previous deck is shown if it meets the date filter. Each copy
counts separately. Commanders and dominions are excluded from the count.
Decks of unknown size are skipped.

Relative periods count back from now in hours or 24-hour days. The
`from-date` boundary is inclusive. An ISO date starts at midnight. Dates
and times without an offset use the grabber's local time zone (usually UTC
in Docker). Use `Z` or an explicit offset to specify the time zone.

Each line uses the `name: cards` format and the same display settings
as `grab`. Older records omit unavailable battle details such as game type
and outcome. A standalone snapshot skips startup messages so you can redirect
it to a file. No matches produce an empty file.

## Deck upgrades and fusion

Both commands require `cards_section_*.xml` and `fusion_recipes_cj2.xml` in
`data/`. Upgrades also use `levels.xml` for the SP cost of each level.
Add the following line to the Docker shortcut before the image name.

```sh
    -v "$PWD/data:/root/3pp/tyrant_optimize/data" \
```

### Upgrade cards

Run `tu_grabber upgrade deck preview` to see the plan. Then run
`tu_grabber upgrade deck` to **spend salvage points (SP)**. Each copy is
upgraded one level at a time in the order returned by the server. If the
next level costs too much, the command tries the next copy. It skips
commanders, dominions, base sets 1, 1000 and 2500, their derivatives and
cards of unknown origin. It never fuses cards or buys SP.

The command checks the remaining SP after every upgrade and stops on an
unconfirmed response. Completed upgrades remain in effect.

### Fuse cards

Run `tu_grabber fuse deck preview` first. Both commands read the current deck
and inventory from the server. The preview lists the ingredients and result
for each slot. Running `tu_grabber fuse deck` **consumes cards permanently**.

Only direct recipes using identical, ready copies are eligible. The command
skips ambiguous recipes, commanders, dominions, and base sets 1, 1000 and
2500 including their derivatives. It reserves copies required by other deck
slots and saved decks. It does not spend SP to level cards.

When a recipe needs the equipped copy, the command temporarily removes it,
then saves the result in that slot. If a request fails, check the deck and
inventory in game before retrying. Earlier fusions remain in effect.

## Card names

By default, cards appear as numeric IDs. For names, add
`-v "$PWD/data:/root/3pp/tyrant_optimize/data"` to the Docker options in
the shortcut. The grabber reads `cards_section_*.xml` there and writes
`.pck` caches alongside them.
