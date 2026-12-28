---
title: Varis
---

<!-- Genereret af cos-rework/dnd-whisper/scripts/publish-karakterer.mjs. Ret kilden i vaulten. -->

Alt det, siden ved om Varis: arket fra D&D Beyond, det referaterne siger, det karakteren har sagt, og de åbne slag, med den nyeste spilaften øverst. Siden bliver opdateret efter hver spilaften.

## Brug den med en AI

Giv din AI linket til tekstfilen, eller åbn den og kopiér det hele: **[Varis som tekstfil](https://raw.githubusercontent.com/whelan/cos-player/main/content/Karakterer/Varis.md)**. Start for eksempel med:

> Her er min karakter Varis fra vores Curse of Strahd-kampagne. Hold dig til det, der står i filen, og brug ingen viden om det udgivne eventyr, så du ikke afslører noget. Lav en liste over de beslutninger, Varis har taget, med dato og hvad der skete bagefter. Skriv, når du er i tvivl.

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
 "name": "Varis",
 "species": "Dusk Elf",
 "background": "Guide",
 "level": 3,
 "classes": [
  {
   "name": "Ranger",
   "level": 3,
   "subclass": "Gloom Stalker",
   "hitDie": "d10",
   "hitDiceUsed": 0
  }
 ],
 "proficiencyBonus": 2,
 "abilities": {
  "STR": {
   "score": 10,
   "modifier": 0
  },
  "DEX": {
   "score": 17,
   "modifier": 3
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
   "score": 8,
   "modifier": -1
  }
 },
 "hitPoints": {
  "current": 28,
  "max": 28,
  "temp": 10
 },
 "heroicInspiration": true,
 "speed": 35,
 "savingThrows": [
  "Dexterity",
  "Strength"
 ],
 "proficiencies": [
  "Acrobatics",
  "Cartographer's Tools",
  "Crossbow, Hand",
  "Crossbow, Light",
  "Insight",
  "Light Armor",
  "Longbow",
  "Martial Weapons",
  "Medium Armor",
  "Nature",
  "Perception",
  "Shields",
  "Shortbow",
  "Simple Weapons",
  "Stealth",
  "Survival"
 ],
 "expertise": [
  "Survival"
 ],
 "languages": [
  "Draconic",
  "Halfling"
 ],
 "resistances": [],
 "immunities": [
  "Magical Sleep"
 ],
 "senses": [
  "Darkvision 240 ft."
 ],
 "spellSlots": [
  {
   "class": "Ranger",
   "level": 1,
   "max": 3,
   "used": 1
  }
 ],
 "spells": [
  {
   "name": "Druidcraft",
   "level": 0,
   "school": "Transmutation",
   "source": "Feat",
   "prepared": true,
   "castingTime": "Action",
   "range": "30 ft.",
   "components": "V, S",
   "duration": "Instantaneous"
  },
  {
   "name": "Guidance",
   "level": 0,
   "school": "Divination",
   "source": "Feat",
   "prepared": true,
   "castingTime": "Action",
   "range": "Touch",
   "components": "V, S",
   "duration": "1 Minute",
   "concentration": true
  },
  {
   "name": "Alarm",
   "level": 1,
   "school": "Abjuration",
   "source": "Ranger",
   "prepared": true,
   "castingTime": "1 Minute",
   "range": "30 ft.",
   "area": "20 ft. Cube",
   "components": "V, S, M (a bell and silver wire)",
   "duration": "8 Hours",
   "ritual": true
  },
  {
   "name": "Cure Wounds",
   "level": 1,
   "school": "Abjuration",
   "source": "Ranger",
   "prepared": true,
   "castingTime": "Action",
   "range": "Touch",
   "components": "V, S",
   "duration": "Instantaneous"
  },
  {
   "name": "Disguise Self",
   "level": 1,
   "school": "Illusion",
   "source": "Class feature",
   "prepared": true,
   "castingTime": "Action",
   "range": "Self",
   "components": "V, S",
   "duration": "1 Hour"
  },
  {
   "name": "Entangle",
   "level": 1,
   "school": "Conjuration",
   "source": "Ranger",
   "prepared": true,
   "castingTime": "Action",
   "range": "90 ft.",
   "area": "20 ft. Square",
   "components": "V, S",
   "duration": "1 Minute",
   "concentration": true
  },
  {
   "name": "Goodberry",
   "level": 1,
   "school": "Conjuration",
   "source": "Feat",
   "prepared": true,
   "castingTime": "Action",
   "range": "Self",
   "components": "V, S, M (a sprig of mistletoe)",
   "duration": "24 Hours",
   "withoutSlot": {
    "max": 1,
    "used": 1,
    "resets": "Long Rest"
   }
  },
  {
   "name": "Hail of Thorns",
   "level": 1,
   "school": "Conjuration",
   "source": "Ranger",
   "prepared": true,
   "castingTime": "Bonus Action",
   "range": "Self",
   "components": "V",
   "duration": "Instantaneous"
  },
  {
   "name": "Hunter's Mark",
   "level": 1,
   "school": "Divination",
   "source": "Class feature",
   "prepared": true,
   "castingTime": "Bonus Action",
   "range": "90 ft.",
   "components": "V",
   "duration": "1 Hour",
   "concentration": true
  }
 ],
 "items": [
  {
   "name": "Wolf Helm",
   "quantity": 1,
   "type": "Wondrous item",
   "rarity": "Very Rare",
   "magic": true,
   "homebrew": true,
   "equipped": true,
   "description": "Armor Class. While wearing this helm, you gain a +1 bonus to AC.\nDarkvision. You have darkvision out to a range of 120 feet.\nPack Sense. Wolves and dire wolves will not attack you before they attack anyone else.\nCurse: It Won't Come Off. The helm fuses to you when you put it on. No check, save, help or force removes it. Only a remove curse spell frees you.\nCurse: When the Bloodlust Takes You. Always in your first fight wearing the helm. After that, roll as each fight begins: 25% chance, rising to 50%, 75% and then certain for each fight it spares you, and back to 25% each time it takes you. If you drop below half your hit points, it takes you at once, no roll.\nCurse: While It Has You. At the start of each of your turns, make a DC 15 Wisdom saving throw. On a failure, you move toward and attack the nearest creature that isn't a wolf or werewolf. At the end of each round you can repeat the save; on a success, the bloodlust ends for the rest of the fight. It never drives you against an unconscious creature.\nCurse: Turning on Your Own. If you attacked a fellow party member while the bloodlust had you, you make one Despair check when the fight ends.\nThis crafted helm bears the features of a wolf, its visor a snarl of steel teeth. Every fight it is denied leaves it hungrier than the last, and it never goes long unfed.\nThe pack knows its own. Those who see the helm on your head are rarely so generous."
  },
  {
   "name": "Broken Arrow",
   "quantity": 1,
   "type": "Wondrous item",
   "rarity": "Unknown Rarity",
   "magic": true,
   "homebrew": true,
   "equipped": true,
   "description": "This broken elven arrow is a snapped, blackened shaft tipped with a shard of translucent crystal. The crystal head is etched with the sigil of a lion rampant that seems to roar when the light of dusk touches it.\nIt is an heirloom of a people driven from their homeland and persecuted, passed down as their last relic and their vow that justice will one day find the traitor who destroyed them.\nThe arrow grants no fixed numeric bonus. It hums and trembles near old evil, the crystal head turning the shaft like a compass needle toward things bound to its history."
  },
  {
   "name": "Dagger",
   "quantity": 1,
   "type": "Dagger",
   "equipped": true,
   "damage": "1d4 Piercing",
   "range": "20/60 ft.",
   "properties": [
    "Finesse",
    "Light",
    "Thrown",
    "Nick"
   ]
  },
  {
   "name": "Spear",
   "quantity": 1,
   "type": "Spear",
   "damage": "1d6 Piercing",
   "range": "20/60 ft.",
   "properties": [
    "Thrown",
    "Versatile",
    "Sap"
   ]
  },
  {
   "name": "Crossbow, Heavy",
   "quantity": 1,
   "type": "Crossbow, Heavy",
   "equipped": true,
   "damage": "1d10 Piercing",
   "range": "100/400 ft.",
   "properties": [
    "Ammunition",
    "Heavy",
    "Loading",
    "Range",
    "Two-Handed",
    "Push"
   ]
  },
  {
   "name": "Rations",
   "quantity": 1,
   "type": "Adventuring Gear"
  },
  {
   "name": "Bolts",
   "quantity": 5,
   "type": "Ammunition",
   "equipped": true
  },
  {
   "name": "Traveler's Clothes",
   "quantity": 1,
   "type": "Adventuring Gear"
  }
 ],
 "customItems": [
  {
   "name": "Wooden Stake",
   "quantity": 2
  },
  {
   "name": "Robe ladder",
   "quantity": 1
  },
  {
   "name": "Bag without medical equipment",
   "quantity": 1
  },
  {
   "name": "Unarmed Strike",
   "quantity": 1
  }
 ],
 "coins": {},
 "features": [
  {
   "name": "Darkvision",
   "source": "Species"
  },
  {
   "name": "Fey Ancestry",
   "source": "Species"
  },
  {
   "name": "Keen Senses",
   "source": "Species"
  },
  {
   "name": "Trance",
   "source": "Species"
  },
  {
   "name": "Dusk Elf Weapon Training",
   "source": "Species"
  },
  {
   "name": "Fleet of Foot",
   "source": "Species"
  },
  {
   "name": "Shadow Masking",
   "source": "Species"
  },
  {
   "name": "Dread Ambusher",
   "source": "Ranger"
  },
  {
   "name": "Gloom Stalker Spells",
   "source": "Ranger"
  },
  {
   "name": "Umbral Sight",
   "source": "Ranger"
  },
  {
   "name": "Spellcasting",
   "source": "Ranger"
  },
  {
   "name": "Favored Enemy",
   "source": "Ranger"
  },
  {
   "name": "Weapon Mastery",
   "source": "Ranger"
  },
  {
   "name": "Deft Explorer",
   "source": "Ranger"
  },
  {
   "name": "Fighting Style",
   "source": "Ranger"
  }
 ],
 "choices": [
  "Dagger (Nick)",
  "Heavy Crossbow (Push)",
  "Wisdom"
 ],
 "feats": [
  "Archery",
  "Magic Initiate (Druid)",
  "Weapon Mastery"
 ],
 "limitedUses": [
  {
   "name": "Hunter’s Mark",
   "max": 2,
   "used": 2,
   "resets": "Long Rest"
  },
  {
   "name": "Dreadful Strike",
   "max": 2,
   "used": 1,
   "resets": "Long Rest"
  }
 ],
 "sheetChanged": "2026-12-17T18:38:23.76Z"
}
```

## Session 13 (17. december 2026)

Hele referatet: [[Fælles log/2026-12-17|Session 13]]

- *Partiets status ved sessionens slutning:* **Merian** faldt gennem gitteret i grevens hule og tog **6 skade**. I kampen ramte Varis hende med dolken for **6**
- *Partiets status ved sessionens slutning:* **Varis**: ulvehjelmen tog ham i kampen, og han angreb Merian. Han kom til sig selv igen og klarede et Wisdom-save efter kampen
- *Kampe:* **Kæmpeedderkoppen i den ødelagte sarkofag:** den kom ned fra loftet, da nogen rørte spindet. **Varis'** hjelm tog ham, og han stak **Merian**, som greb ham og holdt ham fast. Edderkoppen bed **Ireena**. **Kip** skød forbi og gemte sig. **Lea** hånede den med **Vicious Mockery**. Ireena ramte med en **smite** og gav den dødsstødet i anden runde
- *Ny viden og regler:* **Ulvehjelmen:** Ireena bad Merian stoppe hende, hvis hjelmen tager hende. Varis kan huske, hvad han gør, når hjelmen har ham

Varis skubbede til en væg bag en dør og stod pludselig bag tremmer, i cellen hvor nogen havde slæbt så mange igennem. I samme øjeblik tog hjelmen Varis. Kip var så rystet over at se Varis gå amok, at hans bolte ramte muren i stedet for, og han gemte sig i skyggerne. Varis kom til sig selv i Merians greb, og han huskede det hele.

### Slag i Foundry

- 17.31 · Investigation Check: **21** (1d20 + 1)
- 17.31 · Perception Check: **24** (1d20 + 4)
- 18.36 · Stealth Check: **12** (1d20 + 5)
- 18.37 · custom roll: **2** (1d4 + 0)
- 19.04 · Varis rolls for Initiative!: **21** (1d20 + 5)
- 19.06 · Wisdom Saving Throw: **20** (1d20 + 2)
- 19.07 · custom roll: **12** (1d100 + 0)
- 19.07 · Constitution Saving Throw: **12** (1d20 + 2)
- 19.08 · Wisdom Saving Throw: **13** (1d20 + 2)
- 19.08 · Wisdom Saving Throw: **7** (1d20 + 2)
- 19.09 · custom roll: **2** (1d6 + 0)
- 19.09 · Dagger - Attack Roll: **13** (1d20 + 5)
- 19.09 · Dagger - Damage: **6** (1d4 + 3)
- 19.16 · Strength Saving Throw: **9** (1d20 + 2)
- 19.26 · Strength Saving Throw: **12** (1d20 + 2)
- 19.28 · Wisdom Saving Throw: **19** (1d20 + 2)
- 19.28 · Dexterity Saving Throw: **8** (1d20 + 5)
- 19.29 · Wisdom Saving Throw: **15** (1d20 + 2)
- 19.36 · Wisdom Saving Throw: **19** (1d20 + 2)

## Session 12 (10. december 2026)

Hele referatet: [[Fælles log/2026-12-10|Session 12]]

- *Partiets status ved sessionens slutning:* **Ulvehjelmene** vågnede for både **Ireena** og **Varis** i kampen. **Kip** og **Ireena** fik **Heroic Inspiration** for rollespillet
- *Kampe:* **Seks gennemsigtige skikkelser fra statuerne:** da døren blev åbnet, gled den første ud gennem tremmerne, og der kom en ny for hver runde, **6** i alt. **Kip** gav dødsstødet til de to første med sine snigskud. Den tredje greb **Kip** med et kritisk slag på **26 skade**, og han faldt. **Merian** huggede den ned gennem tremmerne. **Ireenas smite** fældede den fjerde, og hun gav også den femte dødsstødet. Den sjette ramte Ireena to gange, før **Varis** dræbte den med dolken og **Dreadful Strike**

Varis skød først. Midt i det hele rørte ulvehjelmene på sig hos Varis og Ireena. Varis havde lært at vride armen ind mellem tremmerne, og med dolken gjorde han det af med den sidste.

### Det sagde Varis

Udvalgt fra optagelsen, kortet af og rettet for hørefejl.

- Jeg fortæller Pyrax og Ireena, at vi også fandt en lille pige nede i en af fangekældrene. Vi har prøvet at undersøge hende, men måske er I bedre til det.
- Jeg prøver at skyde. Kan man ramme med noget fysisk mod en, der kan gå igennem tremmerne?
- Jeg bruger min bonus action på at flytte Hunter's Mark.
- Jeg forsøger at skyde med min sidste pil.
- Jeg går hen på den anden side og forsøger at ramme med min dolk. Nu har jeg fundet teknikken.
- Jeg bruger Dreadful Strike. Rammer jeg med et våben, giver den 2d6 ekstra skade.

### Slag i Foundry

- 17.54 · Varis rolls for Initiative!: **25** (1d20 + 5)
- 17.57 · Crossbow, Heavy - Attack Roll: **15** (1d20 + 7)
- 17.57 · Crossbow, Heavy - Damage: **12** (1d10 + 3)
- 17.57 · Hunter’s Mark - Damage: **4** (1d6 + 0)
- 18.07 · Crossbow, Heavy - Attack Roll: **11** (1d20 + 7)
- 18.07 · Crossbow, Heavy - Attack Roll: **15** (1d20 + 7)
- 18.07 · Crossbow, Heavy - Damage: **7** (1d10 + 3)
- 18.07 · Hunter’s Mark - Damage: **1** (1d6 + 0)
- 18.17 · Crossbow, Heavy - Attack Roll: **26** (1d20 + 7)
- 18.17 · Crossbow, Heavy - Damage: **7** (1d10 + 3)
- 18.17 · Hunter’s Mark - Damage: **1** (1d6 + 0)
- 18.29 · Crossbow, Heavy - Attack Roll: **20** (1d20 + 7)
- 18.29 · Crossbow, Heavy - Damage: **7** (1d10 + 3)
- 18.29 · Hunter’s Mark - Damage: **6** (1d6 + 0)
- 18.35 · Crossbow, Heavy - Attack Roll: **9** (1d20 + 7)
- 18.42 · Dagger - Attack Roll: **11** (1d20 + 5)
- 18.46 · custom roll: **46** (1d100 + 0)
- 18.46 · Wisdom Saving Throw: **15** (1d20 + 2)
- 18.54 · Dagger - Attack Roll: **20** (1d20 + 5)
- 18.54 · Dagger - Damage: **7** (1d4 + 3)
- 18.54 · Dreadful Strike - Damage: **6** (2d6 + 0)
- 19.06 · Charisma Check: **10** (1d20 - 1)

## Session 11 (3. december 2026)

Hele referatet: [[Fælles log/2026-12-03|Session 11]]

- *Partiets status ved sessionens slutning:* **Kip** faldt **to gange** i kampen. Han fejlede ét **death save** og klarede ét, og Varis gav ham et **goodberry**. Efter kampen helede Lea ham, så han er vågen igen
- *Kampe:* **Greven:** han tog form af tågen, greb og bed **Merian**, som kom ned på **1 HP**. Varis angreb ham aldrig og helede. Lea helede og gav Merian en **ånd**, så hun teleporterede ud af grebet. Greven bed **Kip** to gange, og Kip faldt. Merian gav dødsstødet med **smite** og et kritisk hug på **27 skade**. Greven blev til **støv**

Varis skubbede lågen til side, så den næsten ikke sagde en lyd. Varis havde ingen pølser tilbage, så han lavede bær og delte ud, og Willa så bedre ud bagefter. Varis holdt hovedet klart, bøjede knæ og takkede for at måtte komme i hans hus. Det var værre med dem, Varis gik med. Varis lagde hænderne på Merian, og varmen kom op gennem ham fra selve jorden, til neglenes flænger lukkede sig. Varis pressede et bær ind mellem Kips læber, mens han hang i grevens greb.

### Det sagde Varis

Udvalgt fra optagelsen, kortet af og rettet for hørefejl.

- Jeg er stadig under hans indflydelse og vil ikke angribe ham. Men jeg synes, han har vist sin pointe, at han er sur, så jeg kaster en healing på Merian.
- Greven, tror du ikke, vi har klaret os af det nu? Vi behøver ikke at være sure på hinanden. Vi kan jo alle sammen være venner.

### Slag i Foundry

- 17.23 · Stealth Check: **23** (1d20 + 5)
- 17.27 · Sleight of Hand Check: **18** (1d20 + 3)
- 17.59 · Stealth Check: **19** (1d20 + 5)
- 18.02 · Wisdom Saving Throw: **21** (1d20 + 2)
- 18.03 · custom roll: **77** (1d100 + 0)
- 18.03 · Varis rolls for Initiative!: **24** (1d20 + 5)
- 18.33 · Cure Wounds - Healing: **17** (2d8 + 2)
- 18.50 · Cure Wounds - Healing: **18** (2d8 + 2)
- 19.24 · Intelligence Check: **7** (1d20 + 1)

## Session 10 (26. november 2026)

Hele referatet: [[Fælles log/2026-11-26|Session 10]]

- **Praktisk: Varis** og **Pyrax** var ikke med i aften. Gruppen nåede **level 3** ved trappen. Ireena valgte at stige som **paladin**.

## Session 9 (19. november 2026)

Hele referatet: [[Fælles log/2026-11-19|Session 9]]

- *Kampe:* **Skabningen i cellen:** Varis trak Merian ud af cellen, og døren blev lukket. Lea spillede en stille vuggevise på sin **fløjte**, og skabningen faldt til ro. Gruppen gav den **pølser** og **låste døren**. Ingen flere slag
- *Ny viden og regler:* **Søvnen:** den, der sover af gassen, kan vågne igen for hver runde. **Varis** falder ikke i søvn af den

Varis tog fat i hende og trak, og hun fulgte med, ti fod væk fra cellen. Han skar stof af en kjole og gav det videre, og Varis prøvede at presse det ind i dragens mund, men gassen pressede for hårdt. Varis stoppede stoffet ind i dragens mund igen, og denne gang sad det. Varis gik rummet rundt i mørket. Så knælede Varis og så op. Varis fandt posen med de fine instrumenter frem, og den passede perfekt ned i Pyrax' lægetaske.

### Det sagde Varis

Udvalgt fra optagelsen, kortet af og rettet for hørefejl.

- Jeg kan ikke huske rækkefølgen, men jeg har sat op til stjerne, måne, sol og mørke. Røgen går jeg ud fra er kemisk og ikke magisk.

### Slag i Foundry

- 17.13 · Athletics Check: **18** (1d20 + 0)
- 17.35 · Varis rolls for Initiative!: **17** (1d20 + 3)
- 17.40 · Athletics Check: **10** (1d20 + 0)
- 17.41 · Constitution Saving Throw: **13** (1d20 + 2)
- 17.58 · Constitution Saving Throw: **13** (1d20 + 2)
- 18.12 · Constitution Saving Throw: **14** (1d20 + 2)
- 18.21 · Perception Check: **11** (1d20 + 4)
- 18.22 · Constitution Saving Throw: **16** (1d20 + 2)
- 18.47 · Athletics Check: **10** (1d20 + 0)
- 18.53 · Athletics Check: **16** (1d20 + 0)
- 19.00 · Perception Check: **7** (1d20 + 4)

## Session 8 (12. november 2026)

Hele referatet: [[Fælles log/2026-11-12|Session 8]]

- *Partiets status ved sessionens slutning (cliffhanger midt i kamp):* **Varis** fejlede et Wisdom-save og er i **90 timer** overbevist om, at han er **inviteret gæst** i huset. Han vil ikke angribe greven, medmindre greven angriber først
- *Partiets status ved sessionens slutning (cliffhanger midt i kamp):* **Varis** bærer **rebstigen** og en lille **pose med fine instrumenter** til Pyrax. **Kip** har en **dolk** og en **lille pigesko** fra faldgruben

Varis prøvede at rulle af i faldet og blev standset af en bunke knogler. Varis så pludselig den tomme trone for sig, og han blev sikker på, at han var inviteret til dette hus. Varis fandt fine instrumenter på et af bordene og samlede dem i en lille pose til Pyrax, der forstod sig på den slags.

### Det sagde Varis

Udvalgt fra optagelsen, kortet af og rettet for hørefejl.

- Det, Merian har om halsen, ligner en sol. Måske passer det ned i fordybningen i døren.
- Jeg vil hente rebstigen den vej, vi kom. Der er fælder, så jeg passer lidt på.
- Jeg går ind i rummet og kigger på tingene på væggen. Det virker meget forfærdeligt. Kan jeg genkende, hvilke væsener der er blevet undersøgt herinde?

### Slag i Foundry

- 17.32 · Acrobatics Check: **9** (1d20 + 5)
- 17.35 · Medicine Check: **3** (1d20 + 2)
- 17.57 · Investigation Check: **6** (1d20 + 1)
- 18.30 · Wisdom Saving Throw: **5** (1d20 + 2)
- 18.30 · Wisdom Saving Throw: **11** (1d20 + 2)
- 18.31 · custom roll: **100** (1d100 + 0)
- 18.47 · Investigation Check: **3** (1d20 + 1)
- 18.58 · Investigation Check: **14** (1d20 + 1)
- 19.24 · Varis rolls for Initiative!: **20** (1d20 + 3)

## Session 7 (5. november 2026)

Hele referatet: [[Fælles log/2026-11-05|Session 7]]

- *Kampe:* **Skikkelsen ved pælen og kannibalerne:** Ireena ramte skikkelsen ved pælen med **Eldritch Blast**. Lyden fra cellerne blev til råb, og kannibalerne kom frem. De bed og flåede i skikkelsen ved pælen og åd af den. Lea brugte **Vicious Mockery**, **Sacred Flame**, **Healing Word** og **Bardic Inspiration**, Varis **Hunter's Mark** og **Ensnaring Strike**, og Ireena **Armor of Agathys**. En kannibal klatrede op ad rebstigen, og rebet blev skåret over, så den faldt tilbage i graven. Kannibalerne bed også hinanden. Lea helede med **Cure Wounds**, og Merian slog til med **Divine Smite**. Ireena dræbte én, og Varis skød den sidste med sin **heavy crossbow**

Varis satte sit mærke på en af dem og lod tornede ranker snære den fast, hvor den stod. Varis var blevet bidt to gange, og hans krop havde holdt stand. Den sidste faldt for Varis, der lænede sig ind mod væggen for at få frit skud forbi de to foran sig.

### Slag i Foundry

- 17.29 · Varis rolls for Initiative!: **7** (1d20 + 3)
- 17.41 · Crossbow, Heavy - Attack Roll: **24** (1d20 + 7)
- 17.41 · Crossbow, Heavy - Damage: **6** (1d10 + 3)
- 17.44 · Constitution Saving Throw: **14** (1d20 + 2)
- 17.45 · Slag: **100** (100)
- 17.45 · custom roll: **75** (1d100 + 0)
- 17.58 · Crossbow, Heavy - Attack Roll: **9** (1d20 + 7)
- 17.58 · Crossbow, Heavy - Attack Roll: **8** (1d20 + 7)
- 18.02 · Constitution Saving Throw: **13** (1d20 + 2)
- 18.15 · Crossbow, Heavy - Attack Roll: **8** (1d20 + 7)
- 18.15 · Crossbow, Heavy - Attack Roll: **22** (1d20 + 7)
- 18.16 · Crossbow, Heavy - Damage: **9** (1d10 + 3)
- 18.35 · Crossbow, Heavy - Attack Roll: **24** (1d20 + 7)
- 18.35 · Crossbow, Heavy - Damage: **6** (1d10 + 3)
- 18.37 · Crossbow, Heavy - Attack Roll: **15** (1d20 + 7)
- 18.39 · Constitution Saving Throw: **17** (1d20 + 2)
- 18.42 · Constitution Saving Throw: **11** (1d20 + 2)
- 18.42 · custom roll: **2** (1d6 + 0)
- 19.02 · Crossbow, Heavy - Attack Roll: **15** (1d20 + 7)
- 19.02 · Crossbow, Heavy - Damage: **8** (1d10 + 3)
- 19.03 · Hunter’s Mark - Damage: **1** (1d6 + 0)
- 19.16 · Crossbow, Heavy - Attack Roll: **24** (1d20 + 7)
- 19.16 · Crossbow, Heavy - Damage: **7** (1d10 + 3)
- 19.16 · Hunter’s Mark - Damage: **4** (1d6 + 0)

## Session 5 (22. oktober 2026)

Hele referatet: [[Fælles log/2026-10-22|Session 5]]

- *Partiets status:* Varis og Ireena bærer stadig de forbandede ulvehjelme. Begge har fejlet Wisdom-saves mod dem i denne session
- *Kampe:* **Boris, vampyrbarnet:** Merian fejlede sit første death save (slog 3). Boris gik efter Kip, greb ham, men Kip slap fri. Lea vækkede Merian. **Varis dræbte Boris.**
- *Kampe:* **Margret, specteren:** Barnepigens lig rejste sig som specter, da Ireena og Pyrax sagde en bøn for hendes sjæl. Varis fejlede et Wisdom-save forårsage at hjelmen og angreb Kip, men forbandelsen ophørte for denne gang, da Margaret blev nedkæmpet.

Det blev Varis, der endte det. Varis og Kip gjorde resten. Ireena fortalte Varis, hvad der var sket med hende: hjelmen havde forsøgt at skade hende, men medaljonen, som hun havde båret siden hun var barn, havde holdt den tilbage. Og midt i kampen vendte Varis sig.

## Session 4 (24. september 2026)

Hele referatet: [[Fælles log/2026-09-24|Session 4]]

- *Partiets status ved sessionens slutning (cliffhanger midt i kamp):* Barnet er såret (ramt af Merian, Varis to gange, Sacred Flame fra Pyrax, Toll the Dead fra Lea) og under Leas Bane — men stadig i live
- *Nye fund:* **Barneværelset:** varmt og med tændte lys, i modsætning til resten af huset. Et spøgelse af en barnepige står bøjet over en krybbe, hvor et barn har ligget dødt i lang tid. Varis så også en spøgelseskvinde med en baby, som langsomt forsvandt

Varis ville videre op, men Kip holdt igen: etage for etage. Varis åbnede et skab med fint tøj til greve og grevinde. Bag ham så Varis i et spejl en kvinde med en baby i armene, der blev svagere og svagere, indtil hun var væk. Lea kastede Bane, Pyrax kaldte Sacred Flame ned over det, og Varis' armbrøstbolt fandt sit mål. Varis skød igen og sårede det, men ikke nok.

### Slag i Foundry

- 18.27 · Charisma Saving Throw: **19** (1d20 - 1)
- 18.32 · Wisdom Saving Throw: **7** (1d20 + 2)
- 18.56 · Varis rolls for Initiative!: **6** (1d20 + 3)
- 19.10 · Crossbow, Heavy - Attack Roll: **18** (1d20 + 5)
- 19.10 · Crossbow, Heavy - Damage: **8** (1d10 + 3)
- 19.10 · Hunter’s Mark - Damage: **2** (1d6 + 0)
- 19.22 · Crossbow, Heavy - Attack Roll: **12** (1d20 + 5)
- 19.22 · Crossbow, Heavy - Attack Roll: **20** (1d20 + 5)
- 19.22 · Crossbow, Heavy - Damage: **7** (1d10 + 3)
- 19.22 · Hunter's Mark - Damage: **1** (1d6 + 0)

## Session 3 (17. september 2026)

Hele referatet: [[Fælles log/2026-09-17|Session 3]]

- *Nye fund og detaljer:* De forbandede ulve-hjelme viste en ny effekt: Varis og Ireena (som bærer dem) hørte en hvisken under kampen, men modstod den med et Wisdom-save

Varis lokkede den frem med en pølse og fandt et navn på dens halsbånd: Stoker. Mens sværdet svang, hørte både Varis og Ireena, stadig bærende de forbandede ulvehjelme, en hvisken ingen andre kunne høre. Varis' første slag ramte hårdt — 14 skade.

### Slag i Foundry

- 17.10 · Perception Check: **13** (1d20 + 4)
- 17.45 · Investigation Check: **11** (1d20 + 1)
- 18.16 · Investigation Check: **13** (1d20 + 1)
- 18.42 · Investigation Check: **12** (1d20 + 1)
- 18.47 · Animal Handling Check: **12** (1d20 + 2)
- 19.12 · Varis rolls for Initiative!: **16** (1d20 + 3)
- 19.14 · Wisdom Saving Throw: **22** (1d20 + 2)
- 19.20 · Hunter's Mark - Damage: **3** (1d6 + 0)
- 19.21 · Crossbow, Heavy - Attack Roll: **20** (1d20 + 5)
- 19.21 · Crossbow, Heavy - Damage: **11** (1d10 + 3)
- 19.21 · Hunter’s Mark - Damage: **5** (1d6 + 0)
- 19.26 · Charisma Saving Throw: **13** (1d20 - 1)

## Session 2 (10. september 2026)

Hele referatet: [[Fælles log/2026-09-10|Session 2]]

Varis fandt et vindue ind til en spisestue, hvor bordet allerede stod dækket.

### Slag i Foundry

- 17.07 · Wisdom Saving Throw: **11** (1d20 + 2)
- 17.13 · Survival Check: **20** (1d20 + 4)

## Session 1 (3. september 2026)

Hele referatet: [[Fælles log/2026-09-01|Session 1]]

Han spurgte Varis, om han havde set andre af sit folk — han havde selv set nogen, der lignede ham, langt væk, sagde han. Varis og Kip løb først.

### Slag i Foundry

- 17.02 · Insight Check: **14** (1d20 + 4)
- 18.49 · Wisdom Saving Throw: **8** (1d20 + 2)
- 18.52 · Constitution Saving Throw: **17** (1d20 + 2)
- 18.54 · Varis rolls for Initiative!: **18** (1d20 + 3)

## Session 0 (27. august 2026)

Hele referatet: [[Fælles log/2026-08-27|Session 0]]

- Varis · Dusk Elf Ranger · Har holdt øje med gruppen på vejen, før han sluttede sig til dem. Bærer både fysiske og mentale ar. En krystal om halsen er tydeligvis meget vigtig for ham
- Det var på vejen selv, de mærkede først, at de blev fulgt. En skikkelse, der holdt afstand mellem træerne i dagevis, indtil afstanden en dag blot ophørte med at være der — Varis, en Dusk Elf med ar, der ikke alle sad udenpå, trådte frem og sluttede sig til dem uden mange ord. Om halsen bar han en krystal, han rørte ved oftere, end han talte om den.
- Han præsenterede sig som Lungari. Vejrbidt, med et ærinde i Barovia — handel med Vistani-folket, sagde han, da Ireena spurgte, og fik det bekræftet: ja, de er handelsfolk. Hans heste var blevet forskrækkede undervejs, forklarede han, skræmt af noget i skovbrynet, som førte han langt ud til elvere, mente han, én ved navn Karvi iblandt dem. Han beskrev dem løst, men noget i beskrivelsen fik mere end ét blik til at falde på Varis. Lungari bad om beskyttelse for resten af vejen og tilbød at betale, om end kun lidt.

### Slag i Foundry

- 17.00 · Longbow - Attack Roll: **17** (1d20 + 5)
- 17.10 · Longbow - Attack Roll: **18** (1d20 + 5)
