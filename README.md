# Orion Localization Project
Localization for the Game Orion

## Current Progress
### German
- 🔨  colony.json - @jojo 
- ✅  common.json - @daRedLoCo 
- 🔨 data.json - @daRedLoCo
- ❌ dialogue.json
- ❌ diplomacy.json
- ❌ economy.json
- ❌ empire.json
- ❌ events.json
- ❌ factions.json
- ❌ fleet.json
- ❌ guide.json
- ❌ hud.json
- ❌ menus.json
- ❌ messages.json
- ❌ names.json
- ❌ operations.json
- ❌ politics.json
- ❌ state.json
- ❌ techs.json

## How to work

1. Open a file from `en` and the file with the same name from your language side by side. A plain text editor such as VS Code or Notepad++ works. Word does not: it changes the quotation marks.
2. Each line is a name, a colon and a text. The same name stands in both files, in the same order.
3. Change only the text between the second pair of quotation marks:

       "fleet.battle_report_view.lost": "LOST", 	EN
       "fleet.battle_report_view.lost": "VESZTETT",	HU

4. Save as UTF-8 and send back the files you changed, with the same file names.

The name on the left tells you where the text is used: 

## Starting a new language

1. Copy the `en` folder and name it after the language: `de`, `fr`, `es`, `pl`, `cs`, `pt-BR` etc.
2. Add this as the first text in `common.json`, with the language's own name for itself:

       "language.name": "Deutsch",

3. Translate the texts. Delete the lines you do not get to, or leave their text empty: `""`. The game shows those in English and shows players how much of the language is done.

Languages with Latin letters work today. Please ask before you start one with other letters.

## What has to stay as it is

- ** names on the left.** The game finds the texts by them.
- **Words in curly brackets,** such as `{planet}` or `{count}`. The game puts a name or a number there. Use every one of them, spelled the same way. You can move them so they do not have to follow the en implementation .
- **`\n`** is a new line, and `\"` is a quotation mark inside a text.
- **Spaces** at the beginning or the end of a text. Another text follows there.
- **Signs** such as `·`, `/`, `[ ]`, `<`, `>`, `×` and `->`.
- **Capitals.** A text in CAPITALS stays in capitals.
- **Proper names:** ORION, Crayon, Steam, Discord, the names of empires, rulers, stars and ships, and keys such as ESC and SPACE.
- **The comma** at the end of each line. The last line of a file has none.


## One and many

Two lines that end in `.one` and `.other` are the same text for one thing and for several:

    "fleet.context_orders.mining_station_orders_queued_for_worlds.one": "Mining station order queued for {count} world.",
    "fleet.context_orders.mining_station_orders_queued_for_worlds.other": "Mining station orders queued for {count} worlds.",

Some languages need other forms(from what I can cobble together in google). Replace the two lines with these:

- Polish, Russian, Ukrainian: `.one`, `.few`, `.many`
- Czech, Slovak, Romanian: `.one`, `.few`, `.other`

## What is a good translation here

- **Short.** Buttons and labels have little room. Stay close to the length of the English and use a shorter word where you can. Descriptions can be as long as they need.
- **The same word for the same thing.** Players meet "outpost" or "influence" in many windows. Start with `common.json` and `names.json`, and keep to the words you choose there.
- **No endings on a value.** The game cannot bend a name, so build the sentence around it: "Research complete: {tech}".
- **Natural.** Write what a player of your language would expect to read, not word for word.

## Which file holds what

| File 			| Texts | Words | What it holds |
|---			|---	|---|---|
| `common.json` 	| 298 	| 421 | Short labels that many windows share |
| `names.json`  	| 214 	| 291 | Names of kinds of things, such as relations, orders and ship classes |
| `state.json`  	| 166 	| 458 | Short states and readouts |
| `messages.json` 	| 2,304 | 16,739 | Alerts, reports and reasons the game writes during play |		:D :D :D
| `guide.json`  	| 1,032 | 9,514 | The Command Guide |
| `hud.json`    	| 773 	| 2,752 | What is on screen during play |
| `menus.json`  	| 1,514 | 5,263 | Main menu, settings, new campaign, empire creator, multiplayer rooms |
| `colony.json` 	| 1,073 | 3,237 | Colonies and planets |
| `fleet.json`  	| 945 	| 2,626 | Fleets, ships, combat and the ship designer |
| `economy.json`  	| 903 	| 2,518 | Market, trade and logistics |
| `diplomacy.json` 	| 1,769 | 5,991 | Contacts, treaties, war and peace, espionage |
| `empire.json` 	| 1,158 | 4,076 | The Empire window: government, beliefs, leaders, research |
| `operations.json` 	| 404 	| 1,280 | The Operations window |
| `politics.json`	| 181 	| 1,361 | Governments, policies, traits and faiths |
| `techs.json` 		| 846 	| 7,318 | Technologies and their descriptions |
| `data.json` 		| 140 	| 1,117 | Buildings, campaigns, creatures, crises and planet types |
| `dialogue.json` 	| 87 	| 1,003 | What the leaders of other empires say |
| `events.json` 	| 447 	| 2,204 | Story events and their choices |
| `factions.json` 	| 56 	| 7,602 | The stories of the ready-made empires |

`messages.json` is what players read most playing Orion. `guide.json`, `factions.json` and `events.json` are mostly longer prose.





## First language Hungarian(because I do speak Hungarian haha)

**Rules the translation follows**

- The game addresses the player as "te". Reports from the player's own people say "mi": "Megnyertük a csatát."
- Buttons are nouns or short verbs: MENTÉS, ÉPÍTÉS, ELFOGAD.
- `{az:planet}` puts "a" or "az" in front of the value, whichever it needs. `{Az:planet}` does the same at the start of a sentence. In the English file the same value is just `{planet}`.
- A value takes no ending. "at {system}" is "itt: {system}", "to {system}" is "ide: {system}".
- After a number the noun stays singular, so `.one` and `.other` are usually the same.

**Lines without an English pair.** The `hu` files have 73 lines that `en` does not. Most give one button or label its own word, where the shared word in `common.json` does not fit. An example: OPEN is "MEGNYIT" on a button and "NYITVA" as a state. They can be corrected like any other line.

**Words in use.** If you change one of these, please change it everywhere and tell us.

- empire = birodalom, system = rendszer, planet = bolygó, colony = kolónia, homeworld = anyabolygó, sector = szektor, claim = igény
- outpost = előőrs, starbase = csillagbázis, station = állomás, shipyard = hajógyár, minefield = aknamező, megastructure = megaépítmény, district = körzet
- fleet = flotta, corvette = korvett, destroyer = romboló, battleship = csatahajó, mothership = anyahajó, freighter = teherhajó, constructor = építőhajó, science ship = kutatóhajó, colony ship = telepeshajó, troop transport = csapatszállító
- hull = hajótest, shield = pajzs, armor = páncél, weapon = fegyver, missile = rakéta, firepower = tűzerő, jump drive = ugróhajtómű, hyperlane = hiperút, refit = átszerelés, template = sablon
- governor = kormányzó, leader = vezető, ruler = uralkodó, heir = örökös, government = kormányzat, policy = irányelv, ethics = eszmék, faction = frakció, uprising = felkelés
- stability = stabilitás, approval = támogatottság, happiness = elégedettség, crime = bűnözés, population = népesség, unrest = zavargás
- energy = energia, minerals = ásvány, alloys = ötvözet, food = élelem, science = tudomány, influence = befolyás, civilian supplies = polgári ellátmány, dark matter = sötét anyag
- upkeep = fenntartás, income = bevétel, output = termelés, stockpile = készlet, capacity = kapacitás, shortfall = hiány, market = piac, logistics = logisztika, escrow = letét
- opinion = vélemény, trust = bizalom, grievance = sérelem, treaty = szerződés, agreement = megállapodás, non-aggression pact = megnemtámadási egyezmény, defensive pact = védelmi szövetség, open borders = nyitott határok, federation = föderáció, charter = alapokmány, vassal = vazallus, overlord = hűbérúr, tributary = adófizető
- truce = fegyverszünet, war exhaustion = háborús kimerültség, war goal = háborús cél, occupation = megszállás, invasion = invázió, garrison = helyőrség, retreat = visszavonulás, bombardment = bombázás
- espionage = kémkedés, operative = ügynök, infiltration = beépülés, counterintelligence = kémelhárítás, crisis = válság, anomaly = anomália, alert = riasztás
- operations = hadműveletek, lobby = váróterem, host = házigazda, campaign = kampány, Command Guide = útmutató
