---
title: Lea
---

<!-- Genereret af cos-rework/dnd-whisper/scripts/publish-karakterer.mjs. Ret kilden i vaulten. -->

Alt det, siden ved om Lea: arket fra D&D Beyond, det referaterne siger, det karakteren har sagt, og de åbne slag, med den nyeste spilaften øverst. Siden bliver opdateret efter hver spilaften.

## Brug den med en AI

Giv din AI linket til tekstfilen, eller åbn den og kopiér det hele: **[Lea som tekstfil](https://raw.githubusercontent.com/whelan/cos-player/main/content/Karakterer/Lea.md)**. Start for eksempel med:

> Her er min karakter Lea fra vores Curse of Strahd-kampagne. Hold dig til det, der står i filen, og brug ingen viden om det udgivne eventyr, så du ikke afslører noget. Lav en liste over de beslutninger, Lea har taget, med dato og hvad der skete bagefter. Skriv, når du er i tvivl.

## Karakterark

Arket er fra 17. december 2026. Feltet `readme` forklarer din AI, hvordan det skal læses.

```json
{
 "readme": [
  "Dungeons & Dragons 2024 character, exported from D&D Beyond. It is a snapshot from the time in sheetChanged. Answer the player in Danish and keep game terms in English.",
  "Only facts in this file are certain. If something is missing, say so and ask the player. Do not use knowledge of the published Curse of Strahd adventure.",
  "A field that is absent means no, none or unknown. \"used\" counts what is spent: remaining = max - used.",
  "hitPoints.current does not include temp. Hit Dice left = level - hitDiceUsed for each class.",
  "spells: level 0 is a cantrip. source says where the spell comes from. prepared true means it can be cast now. withoutSlot is a number of free castings, on top of spell slots.",
  "spellSlots are listed per class. Warlock slots are Pact Magic and come back on a Short Rest.",
  "Armor Class is not calculated. Work it out from abilities, equipped items and features, and show the sum.",
  "items: basedOn is the standard item behind a name the player chose. customItems are things the player typed in, with no rules attached. quantity 0 means used up.",
  "choices are options picked inside features and feats, for example weapon masteries.",
  "Official rules text is left out. Spells, features, feats and standard items are given by name: use the 2024 rules for them, and say so if you are unsure of a rule."
 ],
 "name": "Lea Lightstep",
 "species": "Halfling",
 "background": "Acolyte",
 "level": 3,
 "classes": [
  {
   "name": "Bard",
   "level": 3,
   "subclass": "College of Spirits",
   "hitDie": "d8",
   "hitDiceUsed": 1
  }
 ],
 "proficiencyBonus": 2,
 "abilities": {
  "STR": {
   "score": 8,
   "modifier": -1
  },
  "DEX": {
   "score": 10,
   "modifier": 0
  },
  "CON": {
   "score": 14,
   "modifier": 2
  },
  "INT": {
   "score": 12,
   "modifier": 1
  },
  "WIS": {
   "score": 14,
   "modifier": 2
  },
  "CHA": {
   "score": 17,
   "modifier": 3
  }
 },
 "hitPoints": {
  "current": 24,
  "max": 24,
  "temp": 10
 },
 "heroicInspiration": true,
 "speed": 30,
 "savingThrows": [
  "Charisma",
  "Dexterity"
 ],
 "proficiencies": [
  "Calligrapher's Supplies",
  "Clarinet",
  "Flute",
  "History",
  "Insight",
  "Light Armor",
  "Lute",
  "Perception",
  "Performance",
  "Playing Card Set",
  "Religion",
  "Simple Weapons"
 ],
 "expertise": [
  "Perception",
  "Performance"
 ],
 "languages": [
  "Common",
  "Common Sign Language",
  "Halfling"
 ],
 "resistances": [],
 "immunities": [],
 "senses": [],
 "spellSlots": [
  {
   "class": "Bard",
   "level": 1,
   "max": 4,
   "used": 3
  },
  {
   "class": "Bard",
   "level": 2,
   "max": 2,
   "used": 2
  }
 ],
 "spells": [
  {
   "name": "Guidance",
   "level": 0,
   "school": "Divination",
   "source": "Class feature",
   "prepared": true,
   "castingTime": "Action",
   "range": "Touch",
   "components": "V, S",
   "duration": "1 Minute",
   "concentration": true
  },
  {
   "name": "Sacred Flame",
   "level": 0,
   "school": "Evocation",
   "source": "Feat",
   "prepared": true,
   "castingTime": "Action",
   "range": "60 ft.",
   "components": "V, S",
   "duration": "Instantaneous"
  },
  {
   "name": "Spare the Dying",
   "level": 0,
   "school": "Necromancy",
   "source": "Feat",
   "prepared": true,
   "castingTime": "Action",
   "range": "15 ft.",
   "components": "V, S",
   "duration": "Instantaneous"
  },
  {
   "name": "True Strike",
   "level": 0,
   "school": "Divination",
   "source": "Bard",
   "prepared": true,
   "castingTime": "Action",
   "range": "Self",
   "components": "S, M (a weapon with which you have proficiency and that is worth 1+ CP)",
   "duration": "Instantaneous"
  },
  {
   "name": "Vicious Mockery",
   "level": 0,
   "school": "Enchantment",
   "source": "Bard",
   "prepared": true,
   "castingTime": "Action",
   "range": "60 ft.",
   "components": "V",
   "duration": "Instantaneous"
  },
  {
   "name": "Bane",
   "level": 1,
   "school": "Enchantment",
   "source": "Bard",
   "prepared": true,
   "castingTime": "Action",
   "range": "30 ft.",
   "components": "V, S, M (a drop of blood)",
   "duration": "1 Minute",
   "concentration": true
  },
  {
   "name": "Command",
   "level": 1,
   "school": "Enchantment",
   "source": "Bard",
   "prepared": true,
   "castingTime": "Action",
   "range": "60 ft.",
   "components": "V",
   "duration": "Instantaneous"
  },
  {
   "name": "Cure Wounds",
   "level": 1,
   "school": "Abjuration",
   "source": "Bard",
   "prepared": true,
   "castingTime": "Action",
   "range": "Touch",
   "components": "V, S",
   "duration": "Instantaneous"
  },
  {
   "name": "Faerie Fire",
   "level": 1,
   "school": "Evocation",
   "source": "Bard",
   "prepared": true,
   "castingTime": "Action",
   "range": "60 ft.",
   "area": "20 ft. Cube",
   "components": "V",
   "duration": "1 Minute",
   "concentration": true
  },
  {
   "name": "Healing Word",
   "level": 1,
   "school": "Abjuration",
   "source": "Bard",
   "prepared": true,
   "castingTime": "Bonus Action",
   "range": "60 ft.",
   "components": "V",
   "duration": "Instantaneous"
  },
  {
   "name": "Shield of Faith",
   "level": 1,
   "school": "Abjuration",
   "source": "Feat",
   "prepared": true,
   "castingTime": "Bonus Action",
   "range": "60 ft.",
   "components": "V, S, M (a prayer scroll)",
   "duration": "10 Minutes",
   "concentration": true,
   "withoutSlot": {
    "max": 1,
    "used": 1,
    "resets": "Long Rest"
   }
  }
 ],
 "items": [
  {
   "name": "Cloak of Protection",
   "quantity": 1,
   "type": "Wondrous item",
   "rarity": "Uncommon",
   "magic": true,
   "equipped": true,
   "attuned": true,
   "requiresAttunement": true
  },
  {
   "name": "Spear",
   "quantity": 1,
   "type": "Spear",
   "equipped": true,
   "damage": "1d6 Piercing",
   "range": "20/60 ft.",
   "properties": [
    "Thrown",
    "Versatile",
    "Sap"
   ]
  },
  {
   "name": "Pouch",
   "quantity": 1,
   "type": "Adventuring Gear",
   "equipped": true
  },
  {
   "name": "Rations",
   "quantity": 1,
   "type": "Adventuring Gear"
  },
  {
   "name": "Flute",
   "quantity": 1,
   "type": "Tool"
  },
  {
   "name": "Component Pouch",
   "quantity": 1,
   "type": "Adventuring Gear",
   "equipped": true
  },
  {
   "name": "Traveler's Clothes",
   "quantity": 1,
   "type": "Adventuring Gear"
  },
  {
   "name": "Stone Crest",
   "quantity": 1,
   "type": "Wondrous item",
   "rarity": "Unknown Rarity",
   "magic": true,
   "homebrew": true,
   "equipped": true,
   "description": "Near a dark presence, the crest hums softly and smells of pine and earthy soil. Both effects grow stronger as the bearer approaches the source."
  },
  {
   "name": "Candle",
   "quantity": 2,
   "type": "Adventuring Gear"
  }
 ],
 "customItems": [
  {
   "name": "Topas halskæde",
   "quantity": 1
  },
  {
   "name": "Kjole-lysebrun m/sorte striber",
   "quantity": 1
  },
  {
   "name": "Wooden steak (for wampire´s)",
   "quantity": 1
  },
  {
   "name": "Veil (Rød væske)",
   "quantity": 1
  },
  {
   "name": "Necklace(100 gp)",
   "quantity": 1
  },
  {
   "name": "Candle = Arcane Focus",
   "quantity": 1
  }
 ],
 "coins": {},
 "features": [
  {
   "name": "Brave",
   "source": "Species"
  },
  {
   "name": "Halfling Nimbleness",
   "source": "Species"
  },
  {
   "name": "Luck",
   "source": "Species"
  },
  {
   "name": "Naturally Stealthy",
   "source": "Species"
  },
  {
   "name": "Channeler",
   "source": "Bard"
  },
  {
   "name": "Spirits from Beyond",
   "source": "Bard"
  },
  {
   "name": "Bardic Inspiration",
   "source": "Bard"
  },
  {
   "name": "Spellcasting",
   "source": "Bard"
  },
  {
   "name": "Expertise",
   "source": "Bard"
  },
  {
   "name": "Jack of All Trades",
   "source": "Bard"
  }
 ],
 "choices": [
  "Charisma"
 ],
 "feats": [
  "Magic Initiate (Cleric)"
 ],
 "limitedUses": [
  {
   "name": "Bardic Inspiration",
   "max": 3,
   "used": 3,
   "resets": "Long Rest"
  }
 ],
 "sheetChanged": "2026-12-17T16:34:52.855Z"
}
```

## Session 13 (17. december 2026)

Hele referatet: [[Fælles log/2026-12-17|Session 13]]

- *Kampe:* **Kæmpeedderkoppen i den ødelagte sarkofag:** den kom ned fra loftet, da nogen rørte spindet. **Varis'** hjelm tog ham, og han stak **Merian**, som greb ham og holdt ham fast. Edderkoppen bed **Ireena**. **Kip** skød forbi og gemte sig. **Lea** hånede den med **Vicious Mockery**. Ireena ramte med en **smite** og gav den dødsstødet i anden runde
- *Åbne tråde:* Fra tidligere: Ireenas rav og Kips skår, hvem der passede Willas sår, grevens støv, den røde væske og Ireenas forbandelse, landsbyboeren tappet for blod, grevens kort, hvem der har knælet ved alteret, stemmen der takkede Lea, Morninglord i mørket, krukkerne mærket E., hvem J. S. er, Igors andre nøgler, kannibalerne i cellerne, hvem der sad i stenstolen, den åbne sarkofag, Petro og Adela, R.R., mølle-genstanden fra kaminhylden, Lungaris hemmelige rum, og hvorfor Ireena virker "bekendt"

Kip løftede hånden mod Leas snørebånd og sagde glimt, og så lyste det med et klart, blåt lys. Lea mente, at folk ville flygte i rædsel og jage det ihjel, hvis det kom ud. Den løb logrende hen til Lea. Lea skældte edderkoppen ud for dens grimme mor, og den blev så forstyrret, at den bed forbi.

### Slag i Foundry

- 18.36 · Stealth Check: **17** (1d20 + 1)
- 18.36 · custom roll: **1** (1d4 + 0)
- 19.04 · Lea Lightstep rolls for Initiative!: **2** (1d20 + 0)
- 19.06 · Wisdom Saving Throw (Advantage): **11** (2d20kh1 + 4)
- 19.10 · Charisma Saving Throw: **19** (1d20 + 7)
- 19.23 · Vicious Mockery - Damage: **5** (1d6 + 0)

## Session 12 (10. december 2026)

Hele referatet: [[Fælles log/2026-12-10|Session 12]]

- *Partiets status ved sessionens slutning:* **Kip** faldt i kampen. Lea stabiliserede ham, Merian gav ham **Lay on Hands**, og han drak **healing potionen** fra fællesinventaret. Han slap for varige skader
- *Partiets status ved sessionens slutning:* **Lea** bærer den sorte kappe, en **Cloak of Protection**, og **Merian** sølvamuletten, en **Amulet of Proof against Detection and Location**. Begge er attuned
- *Åbne tråde:* Fra tidligere: vejen op gennem huset, hvem Bela er, den røde væske og Ireenas forbandelse, landsbyboeren tappet for blod, grevens kort, hvem der har knælet ved alteret, stemmen der takkede Lea, Morninglord i mørket, hvad skabningen er og om den kan reddes, krukkerne mærket E., hvem J. S. er, Igors andre nøgler, kannibalerne i cellerne, hvem der sad i stenstolen, den åbne sarkofag, Krezk og abbeden, Petro og Adela, R.R., mølle-genstanden fra kaminhylden, Lungaris hemmelige rum, og hvorfor Ireena virker "bekendt"

Pyrax tilbød at gå op med hende og passe på hende, og Lea lagde en kappe om hendes skuldre. Lea holdt ham fast i livet, og Merian så isen ligge om ham som en rustning, der kun langsomt smeltede. Leas hån bed ikke på den, så hun kaldte lyset ned over den. Lea svøbte sig i den sorte kappe, for der var køligt hernede.

### Det sagde Lea

Udvalgt fra optagelsen, kortet af og rettet for hørefejl.

- På billedet så jeg bunken af støv med en medaljon. Er det dér, ravet er?
- Jeg rykkede det nederste af den lysebrune kjole af og proppede det i.
- Jeg gør klar til en Vicious Mockery, hvis Merian bliver angrebet.
- Jeg siger til Kip: Kom ned og stå bag mig.
- Jeg laver en Vicious Mockery: Hold kæft, du ser tyndslidt ud. Den skal lave et Wisdom Save, DC 13.
- Vicious Mockery duer ikke rigtig, så vi prøver Sacred Flame. Den fik 4 radiant damage. Nu har jeg fundet noget, der virker.

### Slag i Foundry

- 17.54 · Lea Lightstep rolls for Initiative!: **7** (1d20 + 0)
- 18.52 · Sacred Flame - Damage: **4** (1d8 + 0)

## Session 11 (3. december 2026)

Hele referatet: [[Fælles log/2026-12-03|Session 11]]

- *Partiets status ved sessionens slutning:* **Kip** faldt **to gange** i kampen. Han fejlede ét **death save** og klarede ét, og Varis gav ham et **goodberry**. Efter kampen helede Lea ham, så han er vågen igen
- *Partiets status ved sessionens slutning:* **Merian** bærer **sølvamuletten**, **Kip grevens nøgler** og **Lea** den **sorte kappe**
- *Kampe:* **Greven:** han tog form af tågen, greb og bed **Merian**, som kom ned på **1 HP**. Varis angreb ham aldrig og helede. Lea helede og gav Merian en **ånd**, så hun teleporterede ud af grebet. Greven bed **Kip** to gange, og Kip faldt. Merian gav dødsstødet med **smite** og et kritisk hug på **27 skade**. Greven blev til **støv**
- *Ny viden og regler:* **Regel (Lars): Leas Bardic Inspiration** giver en tilfældig **ånd** med
- *Åbne tråde:* Fra tidligere: hvem Bela er, den røde væske og Ireenas forbandelse, landsbyboeren tappet for blod, grevens kort, hvem der har knælet ved alteret, stemmen der takkede Lea, Morninglord i mørket, hvad skabningen er og om den kan reddes, krukkerne mærket E., hvem J. S. er, Igors andre nøgler, kannibalerne i cellerne, hvem der sad i stenstolen, den åbne sarkofag, Krezk og abbeden, Petro og Adela, R.R., mølle-genstanden fra kaminhylden, Lungaris hemmelige rum, og hvorfor Ireena virker "bekendt"

Lea nynnede en vuggevise, og såret lukkede sig. Lea sang et ord hjemmefra, og en ånd løftede Merian ud af hans greb. Kip tog nøglerne, Lea kappen og Merian sølvamuletten.

### Det sagde Lea

Udvalgt fra optagelsen, kortet af og rettet for hørefejl.

- Jeg synger stille.
- Jeg forsøger lige så stille at liste døren op.
- Hun har bidmærker i halsen.
- Har du nogen idé om, hvor lang tid du har været hernede? Og hvad gør han så?
- Ham inde i cellen, der var syet sammen, fik en pølse, og hun fik også en pølse.
- Da vi kom ned ad den runde vindeltrappe, gik vi til venstre.
- Jeg går ved siden af Merian.
- Vi laver en ring om hende for at beskytte hende.
- Jeg rører ved Merian og kaster Cure Wounds. Du får 9 HP. Så laver jeg en Vicious Mockery, DC 13.
- Jeg har seks forskellige spirits, og du har en Bardic Inspiration.

### Slag i Foundry

- 17.23 · Stealth Check: **20** (1d20 + 1)
- 17.39 · History Check: **10** (1d20 + 3)
- 17.44 · Insight Check: **5** (1d20 + 4)
- 17.59 · Stealth Check: **16** (1d20 + 1)
- 18.03 · Lea Lightstep rolls for Initiative!: **1** (1d20 + 0)
- 18.20 · Cure Wounds - Healing: **9** (2d8 + 3)
- 18.21 · Channel Spirit - Damage: **4** (1d6 + 0)
- 18.44 · Healing Word - Healing: **16** (4d4 + 3)
- 19.04 · Channel Spirit - Damage: **1** (1d6 + 0)
- 19.35 · Cure Wounds - Healing: **16** (4d8 + 3)

## Session 10 (26. november 2026)

Hele referatet: [[Fælles log/2026-11-26|Session 10]]

- *Partiets status ved sessionens slutning:* **Lea** bærer **halskæden** fra kisten og **flasken med rød væske** fra skrivebordet
- *Åbne tråde:* Fra tidligere: hvem der har knælet ved alteret, stemmen der takkede Lea, Morninglord i mørket, hvad skabningen er og om den kan reddes, den lille pigesko, krukkerne mærket E., hvem J. S. er, Igors andre nøgler, kannibalerne i cellerne, hvem der sad i stenstolen, den åbne sarkofag, Krezk og abbeden, Petro og Adela, R.R., mølle-genstanden fra kaminhylden, Lungaris hemmelige rum, og hvorfor Ireena virker "bekendt"

Lea gik hylderne igennem. Lea og Kip fandt en hemmelig dør i studereværelset. Det rystede Lea og Kip. Lea begyndte at tælle, kæderne på gulvet og spindelvævet i hjørnerne, igen og igen, og kunne ikke lade være.

### Slag i Foundry

- 17.39 · Perception Check: **7** (1d20 + 6)
- 17.39 · Perception Check: **26** (1d20 + 6)
- 17.42 · Investigation Check: **22** (1d20 + 2)
- 18.05 · Perception Check: **25** (1d20 + 6)
- 18.27 · Intelligence Check: **14** (1d20 + 1)
- 18.31 · Perception Check: **22** (1d20 + 6)
- 18.38 · Charisma Saving Throw: **13** (1d20 + 5)
- 18.40 · custom roll: **40** (1d100 + 0)
- 18.47 · Lea Lightstep rolls for Initiative!: **15** (1d20 + 0)

## Session 9 (19. november 2026)

Hele referatet: [[Fælles log/2026-11-19|Session 9]]

- *Kampe:* **Skabningen i cellen:** Varis trak Merian ud af cellen, og døren blev lukket. Lea spillede en stille vuggevise på sin **fløjte**, og skabningen faldt til ro. Gruppen gav den **pølser** og **låste døren**. Ingen flere slag
- *Ny viden og regler:* **Ritualet:** den rigtige orden er **stjerne, sol, måne, mørke**. Da **Lea** trykkede fliserne i den orden, gik **dørene op**, og en stemme sagde **"Tak. Jeg kender dig nu."**
- *Ny viden og regler:* **Forkerte forsøg:** statuens hoved drejer sig, og ilden i fyrfadene dør. Til sidst nåede **Kips lys på Leas spyd** kun en **armslængde**
- *Åbne tråde:* Hvad var stemmen, der hviskede **"Mørket vil tage jer"**, og hvorfor takkede den Lea?

Lea tog sin fløjte frem og spillede en stille børnesang, sov sødt lille barn. Lea prøvede at tale til den med hænderne og lod som om hun skrev i sin hånd. Lea læste gåden igen og prøvede en ny orden. Kun det blå skær fra Kips lys på Leas spyd var tilbage, og det nåede ikke længere end en armslængde, før røgen åd det. Lea fandt nøglerne hos Kip, men døren havde intet nøglehul. Lea knælede i dem. Lea drejede fliserne i den orden og trykkede den sidste ned.

### Det sagde Lea

Udvalgt fra optagelsen, kortet af og rettet for hørefejl.

- Vi kommer med gode formål og har ikke ondt i sinde.
- Jeg kigger på skabningen og smiler sødt til den.
- Jeg gør tegn med hånden, som om jeg skriver. Kan du skrive?

### Slag i Foundry

- 17.17 · Performance Check: **15** (1d20 + 7)
- 17.19 · Intelligence Check: **21** (1d20 + 1)
- 17.36 · Lea Lightstep rolls for Initiative!: **18** (1d20 + 0)
- 17.40 · Constitution Saving Throw: **10** (1d20 + 2)
- 17.56 · Constitution Saving Throw: **12** (1d20 + 2)
- 18.10 · Constitution Saving Throw: **18** (1d20 + 2)
- 18.20 · Constitution Saving Throw: **11** (1d20 + 2)
- 18.32 · Constitution Saving Throw: **21** (1d20 + 2)
- 18.46 · Constitution Saving Throw: **16** (1d20 + 2)
- 18.53 · Constitution Saving Throw: **8** (1d20 + 2)
- 18.53 · Constitution Saving Throw: **14** (1d20 + 2)
- 18.59 · Constitution Saving Throw: **19** (1d20 + 2)
- 19.05 · Constitution Saving Throw: **14** (1d20 + 2)

## Session 8 (12. november 2026)

Hele referatet: [[Fælles log/2026-11-12|Session 8]]

- *Ny viden og regler:* **Kort hvil i krypten:** her kommer almindelige spell slots ikke tilbage, kun **pact slots**. Lea fik sin **Bardic Inspiration** igen
- *Ny viden og regler:* **Leas sten:** lugten er så stærk hernede, at hun ikke længere kan mærke, hvilken retning den kommer fra

Merian sparkede, og Lea skubbede, men den rokkede sig kun en millimeter. Så så Lea på armlænet nedefra og fandt en lille metalstang. Lea trykkede på dem. Kip lagde lys på Leas spyd, og et lyseblåt skær fyldte rummet. I tønderne fandt Lea lemmer.

### Det sagde Lea

Udvalgt fra optagelsen, kortet af og rettet for hørefejl.

- Det rum har jeg undersøgt, og der var ikke noget. Det er også en fængselscelle.
- I kan kaste rebstigen op til mig, så holder jeg den fast igen.
- Jeg sætter begge hænder på døren og prøver at skubbe den først mod venstre og så mod højre. Den sidder for fast.
- Jeg undersøger, om der er en mekanisme, som døren kan åbnes med.
- Jeg hiver i metalstangen, og så smiler jeg stort.
- Jeg prøver, om man kan skubbe til månen, og trykker på den i midten.
- Siden vi kom ned i kælderen, er det blevet rigtig slemt med lugten.

### Slag i Foundry

- 18.02 · Investigation Check: **14** (1d20 + 2)
- 18.30 · Wisdom Saving Throw: **5** (1d20 + 2)
- 18.30 · Wisdom Saving Throw: **19** (1d20 + 2)
- 18.57 · Investigation Check: **3** (1d20 + 2)
- 19.24 · Lea Lightstep rolls for Initiative!: **12** (1d20 + 0)

## Session 7 (5. november 2026)

Hele referatet: [[Fælles log/2026-11-05|Session 7]]

- *Kampe:* **Skikkelsen ved pælen og kannibalerne:** Ireena ramte skikkelsen ved pælen med **Eldritch Blast**. Lyden fra cellerne blev til råb, og kannibalerne kom frem. De bed og flåede i skikkelsen ved pælen og åd af den. Lea brugte **Vicious Mockery**, **Sacred Flame**, **Healing Word** og **Bardic Inspiration**, Varis **Hunter's Mark** og **Ensnaring Strike**, og Ireena **Armor of Agathys**. En kannibal klatrede op ad rebstigen, og rebet blev skåret over, så den faldt tilbage i graven. Kannibalerne bed også hinanden. Lea helede med **Cure Wounds**, og Merian slog til med **Divine Smite**. Ireena dræbte én, og Varis skød den sidste med sin **heavy crossbow**
- *Ny viden og regler:* **Leas sten:** duften af gran og jord blev stærkere inde i huset og stærkere igen nede i krypten

Leas sten duftede af gran og jord, stærkere her end oppe i huset, som om den vidste, hvor de var på vej hen. Ireena sendte et Eldritch Blast ned imod den, og Lea kaldte hellig ild over den. Lea hånede den nærmeste, at den lugtede af hyldebær og roser, og ordene skar i den. Lea lagde hånden på en af de hårdest ramte og helede ham.

### Slag i Foundry

- 17.29 · Lea Lightstep rolls for Initiative!: **20** (1d20 + 0)
- 17.39 · Sacred Flame - Damage: **6** (1d8 + 0)
- 17.56 · Vicious Mockery - Damage: **4** (1d6 + 0)
- 18.13 · Healing Word - Healing: **7** (2d4 + 3)
- 18.13 · Vicious Mockery - Damage: **1** (1d6 + 0)
- 18.34 · Healing Word - Healing: **10** (2d4 + 3)
- 18.47 · Cure Wounds - Healing: **12** (2d8 + 3)
- 19.01 · Sacred Flame - Damage: **2** (1d8 + 0)
- 19.28 · Investigation Check: **22** (1d20 + 2)

## Session 6 (29. oktober 2026)

Hele referatet: [[Fælles log/2026-10-29|Session 6]]

- *Nye fund:* **Krypten:** trapperne ned er fyldt med stanken af rådnende kød. En gang fører mod **nord og syd**. Lea siger, at lugten er stærkere end ovenpå, og at den er **stærkest mod syd**

Lea fandt en brun kjole og tog den på. Lea trak vejret ind og sagde, at lugten var stærkere nu end ovenpå.

### Det sagde Lea

Udvalgt fra optagelsen, kortet af og rettet for hørefejl.

- Der stod noget om en dør i et brev, som han advarede kraftigt mod at gå ind ad.
- Når der ikke er lys, kan jeg ikke se noget som helst. Jeg famler mig frem.
- Jeg går ned til et spejl og holder kjolen op foran mig for at se, om jeg kan passe den.
- Jeg leder efter en taske herinde.
- Jeg tager i hvert fald én pæl.
- Jeg har taget tre lys og puttet dem ned i min pung.
- Vi tager vel alle sammen én ration?
- Det rumsterer ved døren hernede. Kan I høre, hvad det er for en lyd?
- Jeg bliver stående her, så jeg kan holde lidt øje med det hele.
- Jeg vil spørge Igor, hvordan han har holdt sig i live så længe.
- Lugten er stærkere hernede. Den blev stærkere og stærkere, jo længere vi gik ned ad trappen.
- Der har været noget i huset hele tiden, også ovenpå. Fra vi kom ned i kælderen og til nu, har det ikke forandret sig.

## Session 5 (22. oktober 2026)

Hele referatet: [[Fælles log/2026-10-22|Session 5]]

- *Partiets status:* Merian blev genoplivet af Lea (healet 11 HP), men vampyrbidet har **halveret hendes max HP fra 13 til 6**. Sænkningen varer formentlig til næste Long Rest
- *Kampe:* **Boris, vampyrbarnet:** Merian fejlede sit første death save (slog 3). Boris gik efter Kip, greb ham, men Kip slap fri. Lea vækkede Merian. **Varis dræbte Boris.**
- *Ny viden og regler:* **Leas relikvie** brummer og dufter af fyr og jord i nærheden af en dark presence, kraftigere jo tættere på kilden. Lea har mærket en dark presence i huset, siden vi kom ind

Og i det øjeblik nåede Lea frem til Merian, lagde sine hænder på hende og sang hende tilbage. Lea hånede liget med ord, der skar som knive. Lea sagde det, hun havde mærket hele vejen: der var noget mørkt i huset.

## Session 4 (24. september 2026)

Hele referatet: [[Fælles log/2026-09-24|Session 4]]

- *Partiets status ved sessionens slutning (cliffhanger midt i kamp):* Barnet er såret (ramt af Merian, Varis to gange, Sacred Flame fra Pyrax, Toll the Dead fra Lea) og under Leas Bane — men stadig i live
- *Åbne tråde:* Hvorfor lød Leas dødsklokke "meget anderledes"?

Lea kastede Bane, Pyrax kaldte Sacred Flame ned over det, og Varis' armbrøstbolt fandt sit mål. Lea ringede dødsklokken, men lyden var forkert, anderledes end den plejede at være.

### Slag i Foundry

- 18.15 · Performance Check: **7** (1d20 + 5)
- 18.25 · Charisma Saving Throw: **23** (1d20 + 5)
- 18.56 · Lea Lightstep rolls for Initiative!: **10** (1d20 + 0)
- 19.17 · custom roll: **3** (1d12 + 0)

## Session 3 (17. september 2026)

Hele referatet: [[Fælles log/2026-09-17|Session 3]]

Så, uden at nogen bad om det, fløjtede Lea sin egen melodi. Det varede, til Lea så hunden igen; frygten greb hende, melodien stoppede, og med den stoppede spøgelserne.

### Slag i Foundry

- 17.25 · Investigation Check: **2** (1d20 + 1)
- 17.25 · Investigation Check: **13** (1d20 + 1)
- 17.30 · History Check: **17** (1d20 + 3)
- 18.18 · Investigation Check: **13** (1d20 + 1)
- 19.13 · Lea Lightstep rolls for Initiative!: **4** (1d20 + 0)
- 19.26 · Charisma Saving Throw: **18** (1d20 + 5)

## Session 2 (10. september 2026)

Hele referatet: [[Fælles log/2026-09-10|Session 2]]

- *Partiets status:* Lea er mærkbart utilpas — både af huset generelt (ulve-motiver overalt) og specifikt af de to nu ulve-hjelmede gruppemedlemmer, givet hendes frygt for hunde/ulve

Lea begyndte at spise af dådyrsteg og sovs — hendes livret, dækket på et bord, ingen havde budt hende til. For Lea, hvis frygt for hunde og ulve allerede var kendt af gruppen, var det et sted, hun tydeligvis ikke havde lyst til at være. Og for Lea blev huset i samme øjeblik endnu sværere at være i — to af hendes egne allierede bar nu netop det, hun frygtede mest, uden mulighed for at lægge det fra sig.

### Slag i Foundry

- 17.08 · Wisdom Saving Throw: **14** (1d20 + 2)
- 17.47 · History Check: **20** (1d20 + 3)
- 18.08 · Wisdom Check: **3** (1d20 + 2)
- 18.24 · Investigation Check: **11** (1d20 + 1)

## Session 1 (3. september 2026)

Hele referatet: [[Fælles log/2026-09-01|Session 1]]

Lea spillede en sang om rejsen. Lea søgte ly bag hende midt i flugten, uden at tænke over hvorfor.

### Slag i Foundry

- 17.01 · Insight Check: **20** (1d20 + 4)
- 18.20 · Performance Check: **13** (1d20 + 5)
- 18.49 · Wisdom Saving Throw: **8** (1d20 + 2)
- 18.51 · Wisdom Saving Throw: **4** (1d20 + 2)
- 18.52 · Constitution Saving Throw: **1** (1d20 + 0)
- 18.54 · Lea rolls for Initiative!: **11** (1d20 + 2)
- 19.28 · Stealth Check: **4** (1d20 + 2)

## Session 0 (27. august 2026)

Hele referatet: [[Fælles log/2026-08-27|Session 0]]

- Lea Lightstep · Halfling Bard · Entertainer — har optrådt i flere kroer
- Ireena og Merian havde allerede fundet hinanden nogle dage forinden — to Paladins, to eder, mødt ved et tilfælde, der ikke helt føltes som et tilfælde. Lea Lightstep, kroernes entertainer, sluttede sig til med en lut på ryggen og flere historier end sange. Pyrax, den dragefødte gejstlige, gik sin egen stilfærdige vej ved deres side.

### Slag i Foundry

- 17.10 · Shortsword - Attack Roll: **7** (1d20 + 5)
- 17.11 · Shortsword - Attack Roll: **16** (1d20 + 5)
- 19.23 · Performance Check: **15** (1d20 + 5)
