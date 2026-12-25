---
title: Merian
---

<!-- Genereret af cos-rework/dnd-whisper/scripts/publish-karakterer.mjs. Ret kilden i vaulten. -->

Alt det, siden ved om Merian: arket fra D&D Beyond, det referaterne siger, det karakteren har sagt, og de åbne slag, med den nyeste spilaften øverst. Siden bliver opdateret efter hver spilaften.

## Brug den med en AI

Giv din AI linket til tekstfilen, eller åbn den og kopiér det hele: **[Merian som tekstfil](https://raw.githubusercontent.com/whelan/cos-player/main/content/Karakterer/Merian.md)**. Start for eksempel med:

> Her er min karakter Merian fra vores Curse of Strahd-kampagne. Hold dig til det, der står i filen, og brug ingen viden om det udgivne eventyr, så du ikke afslører noget. Lav en liste over de beslutninger, Merian har taget, med dato og hvad der skete bagefter. Skriv, når du er i tvivl.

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
 "name": "Merian",
 "species": "Human",
 "background": "Noble",
 "level": 3,
 "classes": [
  {
   "name": "Paladin",
   "level": 3,
   "subclass": "Oath of Devotion",
   "hitDie": "d10",
   "hitDiceUsed": 1
  }
 ],
 "proficiencyBonus": 2,
 "abilities": {
  "STR": {
   "score": 18,
   "modifier": 4
  },
  "DEX": {
   "score": 10,
   "modifier": 0
  },
  "CON": {
   "score": 13,
   "modifier": 1
  },
  "INT": {
   "score": 8,
   "modifier": -1
  },
  "WIS": {
   "score": 12,
   "modifier": 1
  },
  "CHA": {
   "score": 17,
   "modifier": 3
  }
 },
 "hitPoints": {
  "current": 29,
  "max": 31,
  "temp": 0
 },
 "heroicInspiration": true,
 "speed": 30,
 "savingThrows": [
  "Charisma",
  "Wisdom"
 ],
 "proficiencies": [
  "Athletics",
  "Dice Set",
  "Heavy Armor",
  "History",
  "Insight",
  "Intimidation",
  "Light Armor",
  "Martial Weapons",
  "Medicine",
  "Medium Armor",
  "Perception",
  "Persuasion",
  "Religion",
  "Shields",
  "Simple Weapons"
 ],
 "expertise": [],
 "languages": [
  "Common",
  "Dwarvish",
  "Halfling"
 ],
 "resistances": [],
 "senses": [],
 "spellSlots": [
  {
   "class": "Paladin",
   "level": 1,
   "max": 3,
   "used": 2
  }
 ],
 "spells": [
  {
   "name": "Bless",
   "level": 1,
   "school": "Enchantment",
   "source": "Paladin",
   "prepared": true,
   "castingTime": "Action",
   "range": "30 ft.",
   "components": "V, S, M (a Holy Symbol worth 5+ GP)",
   "duration": "1 Minute",
   "concentration": true
  },
  {
   "name": "Divine Favor",
   "level": 1,
   "school": "Transmutation",
   "source": "Paladin",
   "prepared": true,
   "castingTime": "Bonus Action",
   "range": "Self",
   "components": "V, S",
   "duration": "1 Minute"
  },
  {
   "name": "Divine Smite",
   "level": 1,
   "school": "Evocation",
   "source": "Class feature",
   "prepared": true,
   "castingTime": "Bonus Action",
   "range": "Self",
   "components": "V",
   "duration": "Instantaneous",
   "withoutSlot": {
    "max": 1,
    "used": 1,
    "resets": "Long Rest"
   }
  },
  {
   "name": "Protection from Evil and Good",
   "level": 1,
   "school": "Abjuration",
   "source": "Class feature",
   "prepared": true,
   "castingTime": "Action",
   "range": "Touch",
   "components": "V, S, M (a flask of Holy Water worth 25+ GP, which the spell consumes)",
   "duration": "10 Minutes",
   "concentration": true
  },
  {
   "name": "Rune Strike",
   "level": 1,
   "school": "Evocation",
   "source": "Class feature",
   "prepared": true,
   "castingTime": "Bonus Action",
   "range": "Self",
   "components": "V",
   "duration": "Instantaneous",
   "withoutSlot": {
    "max": 1,
    "used": 0,
    "resets": "Long Rest"
   }
  },
  {
   "name": "Shield of Faith",
   "level": 1,
   "school": "Abjuration",
   "source": "Paladin",
   "prepared": true,
   "castingTime": "Bonus Action",
   "range": "60 ft.",
   "components": "V, S, M (a prayer scroll)",
   "duration": "10 Minutes",
   "concentration": true
  }
 ],
 "items": [
  {
   "name": "Amulet of Proof against Detection and Location",
   "quantity": 1,
   "type": "Wondrous item",
   "rarity": "Uncommon",
   "magic": true,
   "equipped": true,
   "attuned": true,
   "requiresAttunement": true
  },
  {
   "name": "Sunrise Medallion",
   "quantity": 1,
   "type": "Wondrous item",
   "rarity": "Unknown Rarity",
   "magic": true,
   "homebrew": true,
   "equipped": true,
   "description": "This bronze disc is engraved with a rising sun and glitters like gold in sunrise light.\nA Good-aligned creature touching the medallion feels a fleeting sense of reverence, righteousness, and peace.\nThe medallion reacts to nearby dark or holy presences by glowing and pointing toward them. Its golden light grows stronger as it approaches the Sunsword Hilt."
  },
  {
   "name": "Crossbow, Hand",
   "quantity": 1,
   "type": "Crossbow, Hand",
   "equipped": true,
   "damage": "1d6 Piercing",
   "range": "30/120 ft.",
   "properties": [
    "Ammunition",
    "Range",
    "Light",
    "Loading",
    "Vex"
   ]
  },
  {
   "name": "Longsword",
   "quantity": 1,
   "type": "Longsword",
   "damage": "1d8 Slashing",
   "properties": [
    "Versatile",
    "Sap"
   ]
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
   "name": "Greatsword",
   "quantity": 1,
   "type": "Greatsword",
   "equipped": true,
   "damage": "2d6 Slashing",
   "properties": [
    "Heavy",
    "Two-Handed",
    "Graze"
   ]
  },
  {
   "name": "Clothes, Fine",
   "quantity": 1,
   "type": "Adventuring Gear"
  },
  {
   "name": "Signet Ring",
   "quantity": 2,
   "type": "Adventuring Gear"
  },
  {
   "name": "Prayer book",
   "basedOn": "Book",
   "quantity": 1,
   "type": "Adventuring Gear"
  },
  {
   "name": "Bolts",
   "quantity": 0,
   "type": "Ammunition",
   "equipped": true
  },
  {
   "name": "Et brækket sølvvedhæng, der altid er koldt at røre ved",
   "basedOn": "Amulet",
   "quantity": 1,
   "type": "Holy Symbol"
  },
  {
   "name": "Holy Symbol",
   "quantity": 1,
   "type": "Holy Symbol"
  }
 ],
 "customItems": [
  {
   "name": "Wooden stick",
   "quantity": 1
  },
  {
   "name": "Silver Amulet",
   "quantity": 1
  }
 ],
 "coins": {},
 "features": [
  {
   "name": "Resourceful",
   "source": "Species"
  },
  {
   "name": "Skillful",
   "source": "Species"
  },
  {
   "name": "Versatile",
   "source": "Species"
  },
  {
   "name": "Oath of Devotion Spells",
   "source": "Paladin"
  },
  {
   "name": "Sacred Weapon",
   "source": "Paladin"
  },
  {
   "name": "Lay On Hands",
   "source": "Paladin"
  },
  {
   "name": "Spellcasting",
   "source": "Paladin"
  },
  {
   "name": "Weapon Mastery",
   "source": "Paladin"
  },
  {
   "name": "Fighting Style",
   "source": "Paladin"
  },
  {
   "name": "Paladin’s Smite",
   "source": "Paladin"
  },
  {
   "name": "Channel Divinity",
   "source": "Paladin"
  }
 ],
 "choices": [
  "Javelin (Slow)",
  "Longsword (Sap)"
 ],
 "feats": [
  "Dueling",
  "Skilled",
  "Tough",
  "Weapon Mastery"
 ],
 "limitedUses": [
  {
   "name": "Lay On Hands: Healing Pool",
   "max": 15,
   "used": 14,
   "resets": "Long Rest"
  },
  {
   "name": "Channel Divinity",
   "max": 2,
   "used": 1,
   "resets": "Long Rest"
  },
  {
   "name": "Death Coil: Dice Pool",
   "max": 4,
   "used": 0,
   "resets": "Long Rest"
  }
 ],
 "sheetChanged": "2026-12-17T18:39:10.207Z"
}
```

## Session 13 (17. december 2026)

Hele referatet: [[Fælles log/2026-12-17|Session 13]]

- *Partiets status ved sessionens slutning:* Gruppen har **180 guldmønter** i fælleskassen. **Kip** har **brevet til Bela** og **stofresten med sølvdragen**, som han bærer til Pyrax. **Merian** bærer det **meget lange sværd** fra krypten
- *Partiets status ved sessionens slutning:* **Merian** faldt gennem gitteret i grevens hule og tog **6 skade**. I kampen ramte Varis hende med dolken for **6**
- *Partiets status ved sessionens slutning:* **Varis**: ulvehjelmen tog ham i kampen, og han angreb Merian. Han kom til sig selv igen og klarede et Wisdom-save efter kampen
- *Kampe:* **Kæmpeedderkoppen i den ødelagte sarkofag:** den kom ned fra loftet, da nogen rørte spindet. **Varis'** hjelm tog ham, og han stak **Merian**, som greb ham og holdt ham fast. Edderkoppen bed **Ireena**. **Kip** skød forbi og gemte sig. **Lea** hånede den med **Vicious Mockery**. Ireena ramte med en **smite** og gav den dødsstødet i anden runde
- *Ny viden og regler:* **Merians Divine Sense:** den mærkede noget **himmelsk** der, hvor **Kip** står, og ingen udøde
- *Ny viden og regler:* **Ulvehjelmen:** Ireena bad Merian stoppe hende, hvis hjelmen tager hende. Varis kan huske, hvad han gør, når hjelmen har ham

Ireena havde noget på hjerte, før de gik videre, og vendte sig mod Merian. Hvis den nogensinde fik magten, stolede hun på Merians styrke. Merian så Ireena gå ud over gitteret og skyndte sig efter hende. Kip tog den med til Pyrax, og Merian tog sværdet. Han prøvede at rive den af, igen og igen, men til sidst lyste hans øjne røde, og han stak ud efter Merian med dolken. Merian greb ham og holdt fast. Varis kom til sig selv i Merians greb, og han huskede det hele.

### Slag i Foundry

- 17.18 · Investigation Check (Advantage): **10** (2d20kh1 - 1)
- 17.19 · Perception Check (Advantage): **22** (2d20kh1 + 3)
- 17.20 · Perception Check: **17** (1d20 + 3)
- 17.20 · custom roll: **4** (1d4 + 0)
- 17.21 · Perception Check: **11** (1d20 + 3)
- 17.21 · custom roll: **3** (1d4 + 0)
- 18.02 · Perception Check: **12** (1d20 + 3)
- 18.36 · Stealth Check: **20** (1d20 + 0)
- 19.04 · Merian rolls for Initiative!: **20** (1d20 + 0)
- 19.10 · Charisma Saving Throw: **18** (1d20 + 5)
- 19.14 · Unarmed Strike - Attack Roll: **6** (1d20 + 5)
- 19.14 · Unarmed Strike - Attack Roll: **16** (1d20 + 5)

## Session 12 (10. december 2026)

Hele referatet: [[Fælles log/2026-12-10|Session 12]]

- *Partiets status ved sessionens slutning:* **Kip** faldt i kampen. Lea stabiliserede ham, Merian gav ham **Lay on Hands**, og han drak **healing potionen** fra fællesinventaret. Han slap for varige skader
- *Partiets status ved sessionens slutning:* **Lea** bærer den sorte kappe, en **Cloak of Protection**, og **Merian** sølvamuletten, en **Amulet of Proof against Detection and Location**. Begge er attuned
- *Kampe:* **Seks gennemsigtige skikkelser fra statuerne:** da døren blev åbnet, gled den første ud gennem tremmerne, og der kom en ny for hver runde, **6** i alt. **Kip** gav dødsstødet til de to første med sine snigskud. Den tredje greb **Kip** med et kritisk slag på **26 skade**, og han faldt. **Merian** huggede den ned gennem tremmerne. **Ireenas smite** fældede den fjerde, og hun gav også den femte dødsstødet. Den sjette ramte Ireena to gange, før **Varis** dræbte den med dolken og **Dreadful Strike**
- *Ny viden og regler:* **Willa:** hun er bleg og kold om hænderne, og de små runde sår er helt rene, **som om nogen har passet på dem**. De ser mere varige ud end **Merians bid**. Hun kender ikke **Igor**, og greven kom, hver gang hun sov
- *Ny viden og regler:* **Kappen og amuletten:** kappen giver **+1 AC og saves**. Med amuletten forsvandt Merians følelse af at blive set

Merian kom i tanke om vejen derude, hvor noget havde drevet dem mod huset, og om grevens rav mon havde trukket i dem allerede dengang. Ireena så på Merians bid. De små runde sår i halsen var helt rene, som om nogen havde passet på dem, og de så langt mere varige ud end Merians. Først bad Merian om hjælp til sine sår, og bønnen kom stærkere fra Pyrax, end han selv havde ventet. Bag gitrene stod statuerne, og Merian havde mærket det udøde i dem. Kip gik ned på knæ og skød forbi Merian, og den første skikkelse var væk. Lea holdt ham fast i livet, og Merian så isen ligge om ham som en rustning, der kun langsomt smeltede. Merian sad med sølvamuletten i hænderne, og pludselig var følelsen af at blive set væk.

### Det sagde Merian

Udvalgt fra optagelsen, kortet af og rettet for hørefejl.

- Dengang vi var ude på vejen, blev vi tvunget mod huset. Måske var det grevens ravsmykke, der blev tiltrukket.
- Så kan vi muligvis ikke komme op igen dér.
- Der er udøde i statuerne. Jeg fornemmede det med min sans.
- Jeg vil gerne beskytte gruppen.
- Jeg går hen og giver en Lay On Hands.
- Jeg nåede derhen, og så giver jeg den et slag.

### Slag i Foundry

- 17.54 · Merian rolls for Initiative!: **6** (1d20 + 0)
- 18.27 · Greatsword - Attack Roll: **9** (1d20 + 5)
- 18.27 · Greatsword - Attack Roll: **18** (1d20 + 5)
- 18.27 · Greatsword - Damage: **9** (2d6 + 3)
- 18.40 · Greatsword - Attack Roll: **22** (1d20 + 5)
- 18.41 · Greatsword - Damage: **11** (2d6 + 3)
- 18.52 · Greatsword - Attack Roll: **21** (1d20 + 5)
- 18.53 · Greatsword - Damage: **11** (2d6 + 3)
- 19.06 · Hit Dice - Healing: **9** (1d10 + 1)

## Session 11 (3. december 2026)

Hele referatet: [[Fælles log/2026-12-03|Session 11]]

- *Partiets status ved sessionens slutning:* **Merian** er hårdt såret efter grevens bid og hug
- *Partiets status ved sessionens slutning:* **Merian** bærer **sølvamuletten**, **Kip grevens nøgler** og **Lea** den **sorte kappe**
- *Kampe:* **Greven:** han tog form af tågen, greb og bed **Merian**, som kom ned på **1 HP**. Varis angreb ham aldrig og helede. Lea helede og gav Merian en **ånd**, så hun teleporterede ud af grebet. Greven bed **Kip** to gange, og Kip faldt. Merian gav dødsstødet med **smite** og et kritisk hug på **27 skade**. Greven blev til **støv**
- *Ny viden og regler:* **Greven** vidste, at **Merian** dræbte hans kone: **øje for øje, tand for tand**

Merian lukkede øjnene og lyttede efter det, kun hun kan mærke. Så pegede han på Merian. Merians klinge ramte, og hendes medaljon blev varm og sendte sit lys over i stålet. Varis lagde hænderne på Merian, og varmen kom op gennem ham fra selve jorden, til neglenes flænger lukkede sig. Merian hang i den sidste tråd og slog alligevel igen. Lea sang et ord hjemmefra, og en ånd løftede Merian ud af hans greb. I Kips lys skinnede Merians medaljon endnu stærkere, og hendes næste hug gik dybt. Så faldt Merians klinge en sidste gang, med alt hendes lys i sig, og greven smuldrede. Kip tog nøglerne, Lea kappen og Merian sølvamuletten.

### Det sagde Merian

Udvalgt fra optagelsen, kortet af og rettet for hørefejl.

- Kan jeg høre barnegråd? Så går jeg videre.
- Vi er venner. Jeg tager i døren og finder ud af, at den er låst. Er der nogen, der kan låse den op?
- Vi er heller ikke begejstrede for at være hernede, men vi hørte jo, at et barn var hernede.
- Hvad skal vi gøre? Skal vi gå op med hende?
- Jeg tror, jeg vil angribe ham.
- Jeg er tæt på at dø uanset hvad, så jeg bruger en Divine Smite.

### Slag i Foundry

- 17.23 · Stealth Check: **15** (1d20 + 0)
- 17.50 · Medicine Check: **6** (1d20 + 3)
- 17.58 · Stealth Check: **6** (1d20 + 0)
- 18.03 · Merian rolls for Initiative!: **8** (1d20 + 0)
- 18.16 · Greatsword - Attack Roll: **24** (1d20 + 5)
- 18.16 · custom roll: **10** (3d8 + 0)
- 18.17 · Greatsword - Damage: **12** (2d6 + 3)
- 18.42 · Greatsword - Attack Roll: **12** (1d20 + 5)
- 18.43 · Greatsword - Attack Roll: **19** (1d20 + 5)
- 18.43 · Greatsword - Damage: **7** (2d6 + 3)
- 18.43 · custom roll: **7** (3d8 + 0)
- 18.58 · Greatsword - Attack Roll: **17** (1d20 + 5)
- 18.58 · Greatsword - Damage: **13** (2d6 + 3)
- 18.59 · custom roll: **15** (3d8 + 0)
- 19.13 · Greatsword - Attack Roll: **12** (1d20 + 5)
- 19.14 · custom roll: **4** (1d6 + 0)
- 19.14 · Greatsword - Damage: **15** (2d6 + 3)
- 19.20 · Greatsword - Attack Roll: **11** (1d20 + 5)
- 19.29 · Greatsword - Attack Roll: **25** (1d20 + 5)
- 19.30 · Greatsword - Damage: **27** (8d6 + 3)
- 19.31 · Greatsword - Damage: **12** (4d6 + 3)

## Session 10 (26. november 2026)

Hele referatet: [[Fælles log/2026-11-26|Session 10]]

- *Kampe:* **Elizabeth:** Merian slog først og dræbte hende med **ét hug** af sit **greatsword** og et **smite**, før hun nåede at angribe. Bagefter stak Merian en **træpæl** i hende, og den sidder der stadig. Merian modstod stanken

Merian og Ireena havde det skidt med det, for det var husets herres kort, og de vil spørge ham, om de må beholde det. Merian ventede ikke. Da hun lå på stenene, stak Merian en træpæl i hende for at være sikker, og den lod hun sidde. Stanken fra hende hang tungt i rummet, men Merian stod fast i den.

### Slag i Foundry

- 18.38 · Charisma Saving Throw: **24** (1d20 + 5)
- 18.47 · Merian rolls for Initiative!: **18** (1d20 + 0)
- 18.49 · Greatsword - Attack Roll: **24** (1d20 + 5)
- 18.49 · Greatsword - Damage: **15** (2d6 + 3)
- 18.50 · custom roll: **11** (3d8 + 0)
- 18.56 · Constitution Saving Throw: **15** (1d20 + 1)
- 19.10 · Perception Check: **13** (1d20 + 3)
- 19.14 · Medicine Check: **6** (1d20 + 3)

## Session 9 (19. november 2026)

Hele referatet: [[Fælles log/2026-11-19|Session 9]]

- *Partiets status ved sessionens slutning:* **Merian** fik et stort **blåt mærke** på armen af kæden. Hun var **blind af skræk** i **9 minutter** i mørket, og synet er kommet tilbage. Pyrax har set til hende
- *Partiets status ved sessionens slutning:* **Merians frakke** og stof fra en **kjole** blev stoppet ind i de to **dragehoveder** for at standse røgen
- *Kampe:* **Skabningen i cellen:** Varis trak Merian ud af cellen, og døren blev lukket. Lea spillede en stille vuggevise på sin **fløjte**, og skabningen faldt til ro. Gruppen gav den **pølser** og **låste døren**. Ingen flere slag
- *Ny viden og regler:* **Skabningen:** den kan hverken **tale**, forstå **tegnsprog** eller **skrive**. Den er bange for **Merians sværd**
- *Åbne tråde:* Hvorfor kunne Merian ikke mærke Morninglord i mørket?

Kæden havde lige ramt Merian, og skabningen stod med den ene arm revet fri. Skabningen holdt op med at rase, men blikket blev ved med at søge hen mod Merian og hendes sværd. Så tog Merian sin frakke og stoppede den ind i det ene gab. Snart sov Merian også. Det var i det mørke, Merian vågnede. Merian vågnede igen, stadig blind. Merian famlede sig blind frem til alteret. Merian sad med åbne øjne, og pupillerne stirrede lige frem. Efter nogle minutter løftede tågen sig langsomt fra Merians øjne. Pyrax bad over hende, og Merian takkede Morninglord.

### Slag i Foundry

- 17.36 · Merian rolls for Initiative!: **16** (1d20 + 0)
- 17.42 · Athletics Check: **16** (1d20 + 5)
- 17.42 · Constitution Saving Throw: **20** (1d20 + 1)
- 18.04 · Constitution Saving Throw: **9** (1d20 + 1)
- 18.12 · Constitution Saving Throw: **3** (1d20 + 1)
- 18.24 · Constitution Saving Throw: **12** (1d20 + 1)
- 18.36 · Charisma Saving Throw: **7** (1d20 + 5)
- 18.37 · custom roll: **56** (1d100 + 0)
- 18.41 · Athletics Check: **18** (1d20 + 5)
- 18.42 · Athletics Check: **25** (1d20 + 5)
- 18.43 · Constitution Saving Throw: **4** (1d20 + 1)
- 18.48 · Constitution Saving Throw: **16** (1d20 + 1)
- 18.55 · Constitution Saving Throw: **6** (1d20 + 1)
- 19.08 · Constitution Saving Throw: **2** (1d20 + 1)

## Session 8 (12. november 2026)

Hele referatet: [[Fælles log/2026-11-12|Session 8]]

- *Partiets status ved sessionens slutning (cliffhanger midt i kamp):* **Merian** tog **10 skade** af skabningens kæde. Blodet på hendes hænder slap hende efter ti minutter
- *Kampe:* **Skabningen i cellen:** da Merian løftede sværdet for at hugge kæden over, rev den en hånd fri og slog hende med kæden for **10 skade**. Kampen fortsætter næste gang
- *Ny viden og regler:* **Skabningen:** den kan ikke tale, er bange og falder til ro ved en mild stemme. Den nikkede, da Merian tilbød at befri den

Merian sprang ned i graven og landede blandt menneskeknogler, høtyve og knækkede redskaber. Merian kom op på afsatsen og så nærmere på den. Merian sparkede, og Lea skubbede, men den rokkede sig kun en millimeter. Merian så blod på sine hænder. Efter ti minutter slap blodet Merian. Merian løftede sværdet for at hugge kæden over.

### Det sagde Merian

Udvalgt fra optagelsen, kortet af og rettet for hørefejl.

- Jeg samler rebstigen op.
- Jeg undersøger tronen og området rundt om den.
- Jeg er lidt betænkelig ved at røre den.
- Er der noget skjult ved tronen? Har jeg nogensinde hørt om sådan en? Det er ikke en trone, man selv har lyst til at sætte sig i.
- Jeg prøver at sparke døren ind.
- Men så kan vi jo ikke komme ud igen.
- Det er et forfærdeligt sted, det her. Det er fuldt af puls og blod. Jeg er rimelig chokeret.
- Jeg taber sværdet med det samme.
- Jeg skammer mig lidt, tager sværdet op og skynder mig hen til døren.
- Det føles helt forfærdeligt. Jeg vil helst ikke snakke om det.
- Hvem er du? Vil det væsen gøre os noget ondt?
- Jeg taler mildt til skabningen, låser op og åbner døren.

### Slag i Foundry

- 17.36 · Athletics Check: **19** (1d20 + 5)
- 17.40 · Perception Check: **13** (1d20 + 3)
- 17.47 · History Check: **19** (1d20 + 1)
- 17.53 · Athletics Check: **22** (1d20 + 5)
- 17.58 · Athletics Check: **23** (1d20 + 5)
- 18.01 · Sleight of Hand Check: **7** (1d20 + 0)
- 18.30 · Wisdom Saving Throw: **7** (1d20 + 3)
- 18.31 · custom roll: **29** (1d100 + 0)
- 19.12 · Insight Check: **21** (1d20 + 3)
- 19.25 · Merian rolls for Initiative!: **10** (1d20 + 0)

## Session 7 (5. november 2026)

Hele referatet: [[Fælles log/2026-11-05|Session 7]]

- *Partiets status ved sessionens slutning:* **Ireena** blev bidt af en kannibal, fejlede et Constitution-save og er nu **forbandet**. Bidemærket er rødt og irriteret, og Merian kan se, at det ser værre ud, end det burde
- *Kampe:* **Skikkelsen ved pælen og kannibalerne:** Ireena ramte skikkelsen ved pælen med **Eldritch Blast**. Lyden fra cellerne blev til råb, og kannibalerne kom frem. De bed og flåede i skikkelsen ved pælen og åd af den. Lea brugte **Vicious Mockery**, **Sacred Flame**, **Healing Word** og **Bardic Inspiration**, Varis **Hunter's Mark** og **Ensnaring Strike**, og Ireena **Armor of Agathys**. En kannibal klatrede op ad rebstigen, og rebet blev skåret over, så den faldt tilbage i graven. Kannibalerne bed også hinanden. Lea helede med **Cure Wounds**, og Merian slog til med **Divine Smite**. Ireena dræbte én, og Varis skød den sidste med sin **heavy crossbow**

Merians klinge flammede op med hellig kraft. Merian så på bidemærket på Ireena, rødt og irriteret, og det så værre ud, end det burde.

### Slag i Foundry

- 17.29 · Merian rolls for Initiative!: **1** (1d20 + 0)
- 17.36 · Crossbow, Hand - Attack Roll: **11** (1d20 + 2)
- 17.37 · Crossbow, Hand - Damage: **2** (1d6 + 0)
- 17.51 · Crossbow, Hand - Attack Roll: **11** (1d20 + 2)
- 17.52 · Crossbow, Hand - Attack Roll: **20** (1d20 + 2)
- 17.52 · Crossbow, Hand - Damage: **1** (1d6 + 0)
- 18.08 · Greatsword - Attack Roll: **16** (1d20 + 5)
- 18.08 · Greatsword - Damage: **8** (2d6 + 3)
- 18.10 · Divine Smite - Damage: **7** (2d8 + 0)
- 18.27 · Greatsword - Attack Roll: **21** (1d20 + 5)
- 18.27 · Greatsword - Damage: **14** (2d6 + 3)
- 18.44 · Crossbow, Hand - Attack Roll: **19** (1d20 + 2)
- 18.45 · Crossbow, Hand - Damage: **6** (1d6 + 0)
- 18.55 · Crossbow, Hand - Attack Roll: **18** (1d20 + 2)
- 18.55 · Crossbow, Hand - Damage: **5** (1d6 + 0)
- 19.12 · Greatsword - Attack Roll: **6** (1d20 + 5)
- 19.22 · Medicine Check: **11** (1d20 + 3)

## Session 6 (29. oktober 2026)

Hele referatet: [[Fælles log/2026-10-29|Session 6]]

### Det sagde Merian

Udvalgt fra optagelsen, kortet af og rettet for hørefejl.

- Siger du det til mig, så går jeg bare med.
- Det er mystisk, at her ligger ti forholdsvis friske madrationer.
- Jeg prøver at lytte til døren.
- Kan jeg høre, om der kun er én, så vinker jeg de andre hen til mig.
- De andre holder sig væk, så jeg åbner døren.

## Session 5 (22. oktober 2026)

Hele referatet: [[Fælles log/2026-10-22|Session 5]]

- *Partiets status:* Merian blev genoplivet af Lea (healet 11 HP), men vampyrbidet har **halveret hendes max HP fra 13 til 6**. Sænkningen varer formentlig til næste Long Rest
- *Partiets status:* Merian har taget en frakke på fra et skab
- *Kampe:* **Boris, vampyrbarnet:** Merian fejlede sit første death save (slog 3). Boris gik efter Kip, greb ham, men Kip slap fri. Lea vækkede Merian. **Varis dræbte Boris.**
- *Ny viden og regler:* **Vampyrbid **man skal bides tre gange af *samme* vampyr for selv at blive vampyr. Merian er bidt én gang, af Boris, som nu er død

Merian lå stadig på gulvet, og livet gled endnu et skridt længere væk fra hende. Og i det øjeblik nåede Lea frem til Merian, lagde sine hænder på hende og sang hende tilbage. Merian slog øjnene op, men noget var forkert. Pyrax knælede ved Merian og studerede mærkerne på hendes hals. Den næste dør bar en stank, så tung, at Kip og Merian måtte kaste op. Merian tog en frakke fra et skab og trak den om sig.

## Session 4 (24. september 2026)

Hele referatet: [[Fælles log/2026-09-24|Session 4]]

- *Partiets status ved sessionens slutning (cliffhanger midt i kamp):* **Merian er nede på 0 HP og bevidstløs**, bidt af et udødt barn, som stadig står lige ved siden af hende
- *Partiets status ved sessionens slutning (cliffhanger midt i kamp):* Barnet er såret (ramt af Merian, Varis to gange, Sacred Flame fra Pyrax, Toll the Dead fra Lea) og under Leas Bane — men stadig i live
- *Partiets status ved sessionens slutning (cliffhanger midt i kamp):* Merian har nu også et greatsword fra den nedlagte rustning

Merian løftede det greatsword, rustningen havde efterladt, og vejede det i hånden. Merian pustede lysene i barneværelset ud et efter et og samlede dem op. Merian slog til i mørket og ramte, men barnet faldt ikke. Så ramte barnet igen — tænderne sank i, og Merian faldt om. Merian ligger livløs på gulvet, et udødt barn ved hendes side, og resten af Wild Faith omkring dem i et hus, der aldrig har ladet sine døde gå.

### Slag i Foundry

- 18.12 · Sleight of Hand Check: **14** (1d20 + 0)
- 18.56 · Merian rolls for Initiative!: **20** (1d20 + 0)
- 18.59 · Greatsword - Attack Roll: **11** (1d20 + 5)
- 18.59 · Greatsword - Attack Roll: **15** (1d20 + 5)
- 18.59 · Greatsword - Damage: **7** (2d6 + 3)
- 19.00 · Greatsword - Attack Roll: **15** (1d20 + 5)
- 19.11 · Greatsword - Attack Roll (Disadvantage): **10** (2d20kl1 + 5)

## Session 3 (17. september 2026)

Hele referatet: [[Fælles log/2026-09-17|Session 3]]

- *Nye fund og detaljer:* Ireena gav Merian en bønnebog for Morninglorden. Der er også en bog om ravsten, som Ireena er interesseret i, og en bog om ondskab i Barovia, som Ireena også beholder.

Merian fik en gave af Ireena, eller var det omvendt — en bønnebog for Morninglorden byttede hånd mellem de to Paladiner, et lille tegn på det bånd, der var vokset mellem dem.

### Slag i Foundry

- 17.36 · Perception Check (Advantage): **21** (2d20kh1 + 3)
- 17.40 · Perception Check (Advantage): **15** (2d20kh1 + 3)
- 17.51 · Perception Check (Advantage): **22** (2d20kh1 + 3)
- 18.26 · Survival Check: **9** (1d20 + 1)
- 19.12 · Merian rolls for Initiative!: **20** (1d20 + 0)
- 19.18 · Spear - Attack Roll: **14** (1d20 + 5)
- 19.19 · Spear - Attack Roll: **12** (1d20 + 5)
- 19.26 · Charisma Saving Throw: **12** (1d20 + 5)

## Session 2 (10. september 2026)

Hele referatet: [[Fælles log/2026-09-10|Session 2]]

- *Partiets status:* Merian og Ireena deler nu vagter, efter aftale mellem dem
- *Partiets status:* Merian og Ireenas relikvier reagerer begge på herregården (varmer op mod nord, varmer "dejligt" inde i huset)

Hun sagde til Merian, hvor meget det havde rystet hende at blive overrasket da hun holdt vagt,solvom hun troede, at hun passede meget på. Merian trøstede hende og indvilligede i, at de skulle holde vagt sammen fremover. Og der, mærkede begge Paladiner det samme: deres relikvier — Merians medaljon, Ireenas eget ravsmykke — blev varmere, jo længere mod nord de gik. Merian fandt et trofærum — udstoppede ulve og andet vildt, samt et glasskab med tre armbrøster.

### Slag i Foundry

- 17.07 · Wisdom Saving Throw: **19** (1d20 + 3)
- 17.11 · Perception Check: **20** (1d20 + 3)
- 18.43 · Investigation Check: **11** (1d20 - 1)

## Session 1 (3. september 2026)

Hele referatet: [[Fælles log/2026-09-01|Session 1]]

Merian var ikke i tvivl om, hvorfor de stadig fulgte ham østpå — medaljonen om hendes hals havde peget den vej i ugevis, og nu bekræftede en delt drøm den samme retning. De fleste andre spiste og drak — også Merian, til sidst. Merian gjorde det modsatte — hun gik direkte mod den nærmeste ulv, ramte den, og tog selv et bid for det. Ireena greb fat i Merian og trak hende med mod porten. Merian dashede modvilligt mod porten, som om hver skridt var et valg, hun ikke helt kunne stå inde for.

### Slag i Foundry

- 17.01 · Insight Check: **4** (1d20 + 3)
- 18.49 · Wisdom Saving Throw: **21** (1d20 + 3)
- 18.52 · Constitution Saving Throw: **17** (1d20 + 1)
- 18.54 · Merian rolls for Initiative!: **17** (1d20 + 0)
- 19.03 · Unarmed Strike - Attack Roll: **17** (1d20 + 5)
- 19.04 · Unarmed Strike - Damage: **4** (4)
- 19.09 · Strength Saving Throw: **23** (1d20 + 3)
- 19.17 · Acrobatics Check: **10** (1d20 + 0)

## Session 0 (27. august 2026)

Hele referatet: [[Fælles log/2026-08-27|Session 0]]

- Merian · Human Paladin · Mødte Ireena for et par dage siden
- Ireena · Human Paladin · Mødte Merian for et par dage siden
- Ireena og Merian havde allerede fundet hinanden nogle dage forinden — to Paladins, to eder, mødt ved et tilfælde, der ikke helt føltes som et tilfælde. Lea Lightstep, kroernes entertainer, sluttede sig til med en lut på ryggen og flere historier end sange. Pyrax, den dragefødte gejstlige, gik sin egen stilfærdige vej ved deres side.

### Slag i Foundry

- 17.10 · Insight Check: **19** (1d20 + 3)
