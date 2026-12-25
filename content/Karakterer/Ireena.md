---
title: Ireena
---

<!-- Genereret af cos-rework/dnd-whisper/scripts/publish-karakterer.mjs. Ret kilden i vaulten. -->

Alt det, siden ved om Ireena: arket fra D&D Beyond, det referaterne siger, det karakteren har sagt, og de åbne slag, med den nyeste spilaften øverst. Siden bliver opdateret efter hver spilaften.

## Brug den med en AI

Giv din AI linket til tekstfilen, eller åbn den og kopiér det hele: **[Ireena som tekstfil](https://raw.githubusercontent.com/whelan/cos-player/main/content/Karakterer/Ireena.md)**. Start for eksempel med:

> Her er min karakter Ireena fra vores Curse of Strahd-kampagne. Hold dig til det, der står i filen, og brug ingen viden om det udgivne eventyr, så du ikke afslører noget. Lav en liste over de beslutninger, Ireena har taget, med dato og hvad der skete bagefter. Skriv, når du er i tvivl.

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
 "name": "Ireena Kolyana",
 "species": "Human",
 "background": "Haunted One",
 "level": 3,
 "classes": [
  {
   "name": "Paladin",
   "level": 2,
   "hitDie": "d10",
   "hitDiceUsed": 0
  },
  {
   "name": "Warlock",
   "level": 1,
   "hitDie": "d8",
   "hitDiceUsed": 0
  }
 ],
 "proficiencyBonus": 2,
 "abilities": {
  "STR": {
   "score": 13,
   "modifier": 1
  },
  "DEX": {
   "score": 10,
   "modifier": 0
  },
  "CON": {
   "score": 15,
   "modifier": 2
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
  "current": 25,
  "max": 33,
  "temp": 6
 },
 "heroicInspiration": true,
 "speed": 30,
 "savingThrows": [
  "Charisma",
  "Wisdom"
 ],
 "proficiencies": [
  "Acrobatics",
  "Arcana",
  "Dice Set",
  "Heavy Armor",
  "Insight",
  "Intimidation",
  "Investigation",
  "Light Armor",
  "Martial Weapons",
  "Medium Armor",
  "Religion",
  "Shields",
  "Simple Weapons",
  "Survival"
 ],
 "expertise": [
  "Religion"
 ],
 "languages": [
  "Common",
  "Elvish",
  "Halfling",
  "Infernal"
 ],
 "resistances": [],
 "senses": [],
 "spellSlots": [
  {
   "class": "Paladin",
   "level": 1,
   "max": 2,
   "used": 2
  },
  {
   "class": "Warlock",
   "level": 1,
   "max": 1,
   "used": 0
  }
 ],
 "spells": [
  {
   "name": "Eldritch Blast",
   "level": 0,
   "school": "Evocation",
   "source": "Warlock",
   "prepared": true,
   "castingTime": "Action",
   "range": "120 ft.",
   "components": "V, S",
   "duration": "Instantaneous"
  },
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
   "name": "Minor Illusion",
   "level": 0,
   "school": "Illusion",
   "source": "Warlock",
   "prepared": true,
   "castingTime": "Action",
   "range": "30 ft.",
   "area": "5 ft. Cube",
   "components": "S, M (a bit of fleece)",
   "duration": "1 Minute"
  },
  {
   "name": "Toll the Dead",
   "level": 0,
   "school": "Necromancy",
   "source": "Class feature",
   "prepared": true,
   "castingTime": "Action",
   "range": "60 ft.",
   "components": "V, S",
   "duration": "Instantaneous"
  },
  {
   "name": "Armor of Agathys",
   "level": 1,
   "school": "Abjuration",
   "source": "Warlock",
   "prepared": true,
   "castingTime": "Bonus Action",
   "range": "Self",
   "components": "V, S, M (a shard of blue glass)",
   "duration": "1 Hour"
  },
  {
   "name": "Divine Smite",
   "level": 1,
   "school": "Evocation",
   "source": "Paladin",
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
   "source": "Warlock",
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
   "name": "Amber Shard",
   "quantity": 1,
   "type": "Wondrous item",
   "rarity": "Rare",
   "magic": true,
   "homebrew": true,
   "equipped": true,
   "description": "A fragment of one of the amber sarcophagi that imprison the vestiges of the Amber Temple. While you carry this shard, you gain a +1 bonus to saving throws against magical effects.\nThe shard bears a psychic link to the sarcophagus it was broken from. Detect magic discerns tinges of abjuration magic; identify reveals that it was once part of a larger framework meant to contain or imprison some entity, and that it still retains an arcane link to the original container."
  },
  {
   "name": "Leather",
   "quantity": 1,
   "type": "Light Armor",
   "equipped": true,
   "armorClass": 11
  },
  {
   "name": "Longsword",
   "quantity": 1,
   "type": "Longsword",
   "equipped": true,
   "damage": "1d8 Slashing",
   "properties": [
    "Versatile",
    "Sap"
   ]
  },
  {
   "name": "Amulet",
   "quantity": 1,
   "type": "Holy Symbol"
  },
  {
   "name": "Traveler's Clothes",
   "quantity": 1,
   "type": "Adventuring Gear"
  }
 ],
 "customItems": [
  {
   "name": "large iron key",
   "quantity": 1
  },
  {
   "name": "small dagger",
   "quantity": 1
  },
  {
   "name": "Letter kit w. red wax candle, four blank sheets, wooden seal of a windmill insignia",
   "quantity": 1
  },
  {
   "name": "Wooden Stake",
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
   "name": "Eldritch Invocations",
   "source": "Warlock"
  },
  {
   "name": "Pact Magic",
   "source": "Warlock"
  }
 ],
 "choices": [
  "Blessed Warrior",
  "Longsword (Sap)",
  "Pact of the Blade",
  "Shortbow (Vex)"
 ],
 "feats": [
  "Tough",
  "Weapon Mastery",
  "Echoing Soul"
 ],
 "limitedUses": [
  {
   "name": "Lay On Hands: Healing Pool",
   "max": 10,
   "used": 5,
   "resets": "Long Rest"
  },
  {
   "name": "Death Coil: Dice Pool",
   "max": 4,
   "used": 0,
   "resets": "Long Rest"
  }
 ],
 "sheetChanged": "2026-12-17T18:38:21.861Z"
}
```

## Session 13 (17. december 2026)

Hele referatet: [[Fælles log/2026-12-17|Session 13]]

- *Partiets status ved sessionens slutning:* **Ireena** blev bidt af edderkoppen for **6** og klarede sit Constitution-save mod giften, så hun tog **4** giftskade
- *Kampe:* **Kæmpeedderkoppen i den ødelagte sarkofag:** den kom ned fra loftet, da nogen rørte spindet. **Varis'** hjelm tog ham, og han stak **Merian**, som greb ham og holdt ham fast. Edderkoppen bed **Ireena**. **Kip** skød forbi og gemte sig. **Lea** hånede den med **Vicious Mockery**. Ireena ramte med en **smite** og gav den dødsstødet i anden runde
- *Ny viden og regler:* **Ulvehjelmen:** Ireena bad Merian stoppe hende, hvis hjelmen tager hende. Varis kan huske, hvad han gør, når hjelmen har ham
- *Åbne tråde:* Fra tidligere: Ireenas rav og Kips skår, hvem der passede Willas sår, grevens støv, den røde væske og Ireenas forbandelse, landsbyboeren tappet for blod, grevens kort, hvem der har knælet ved alteret, stemmen der takkede Lea, Morninglord i mørket, krukkerne mærket E., hvem J. S. er, Igors andre nøgler, kannibalerne i cellerne, hvem der sad i stenstolen, den åbne sarkofag, Petro og Adela, R.R., mølle-genstanden fra kaminhylden, Lungaris hemmelige rum, og hvorfor Ireena virker "bekendt"

Ireena havde noget på hjerte, før de gik videre, og vendte sig mod Merian. Merian så Ireena gå ud over gitteret og skyndte sig efter hende. Edderkoppen bed Ireena, og giften brændte. Så huggede Ireena.

### Slag i Foundry

- 17.29 · Perception Check: **6** (1d20 + 1)
- 17.29 · custom roll: **1** (1d4 + 0)
- 18.37 · Stealth Check: **13** (1d20 + 0)
- 19.04 · Ireena Kolyana rolls for Initiative!: **1** (1d20 + 0)
- 19.05 · Wisdom Saving Throw: **12** (1d20 + 3)
- 19.07 · custom roll: **33** (1d100 + 0)
- 19.18 · Constitution Saving Throw: **17** (1d20 + 2)
- 19.24 · Longsword - Attack Roll: **7** (1d20 + 5)
- 19.24 · Longsword - Attack Roll: **15** (1d20 + 5)
- 19.24 · Longsword - Damage: **8** (1d8 + 3)
- 19.24 · Divine Smite - Damage: **12** (2d8 + 0)
- 19.35 · Longsword - Attack Roll: **19** (1d20 + 5)
- 19.35 · Longsword - Damage: **10** (1d8 + 3)

## Session 12 (10. december 2026)

Hele referatet: [[Fælles log/2026-12-10|Session 12]]

- **Praktisk:** **Ireena** og **Pyrax** var med igen. Næste gang bliver sidste spilaften før jul, og derefter spilles der igen **7. januar**.
- *Partiets status ved sessionens slutning:* **Ulvehjelmene** vågnede for både **Ireena** og **Varis** i kampen. **Kip** og **Ireena** fik **Heroic Inspiration** for rollespillet
- *Kampe:* **Seks gennemsigtige skikkelser fra statuerne:** da døren blev åbnet, gled den første ud gennem tremmerne, og der kom en ny for hver runde, **6** i alt. **Kip** gav dødsstødet til de to første med sine snigskud. Den tredje greb **Kip** med et kritisk slag på **26 skade**, og han faldt. **Merian** huggede den ned gennem tremmerne. **Ireenas smite** fældede den fjerde, og hun gav også den femte dødsstødet. Den sjette ramte Ireena to gange, før **Varis** dræbte den med dolken og **Dreadful Strike**
- *Ny viden og regler:* **Ravet:** **Ireenas rav** trækkes mod **Kips ravskår** og bliver varmere, jo nærmere hun kommer ham. Kip mærker intet
- *Åbne tråde:* Hvorfor trækkes Ireenas rav mod Kips skår, og hører de sammen?
- *Åbne tråde:* Fra tidligere: vejen op gennem huset, hvem Bela er, den røde væske og Ireenas forbandelse, landsbyboeren tappet for blod, grevens kort, hvem der har knælet ved alteret, stemmen der takkede Lea, Morninglord i mørket, hvad skabningen er og om den kan reddes, krukkerne mærket E., hvem J. S. er, Igors andre nøgler, kannibalerne i cellerne, hvem der sad i stenstolen, den åbne sarkofag, Krezk og abbeden, Petro og Adela, R.R., mølle-genstanden fra kaminhylden, Lungaris hemmelige rum, og hvorfor Ireena virker "bekendt"

Ireena og Pyrax kom løbende ned ad de slidte trin med sværdene oppe, for de havde hørt kampen. Jeg er klar til at hjælpe jer, sagde Ireena. Ireena havde haft sit, siden hun blev født, og det havde beskyttet hende hele livet. Kip mærkede intet, mens Ireenas rav ved halsen trak som en magnet mod hans og blev varmere, jo nærmere hun kom. Du tager dit, og jeg tager mit, sagde Ireena. Ireena så på Merians bid. Hej, jeg hedder Ireena. Fryser du, spurgte Ireena. I hallen løftede Ireena og Kip låget på kisten. Han har ikke passet på sine ting, sagde Ireena. Ireena ville ødelægge dem, måske med deres pæle. Fra Ireenas hånd fløj en perle af mørkt rav på størrelse med en fingerspids, med noget krøllet sammen indeni som et insekt. Da Ireena huggede den fjerde, lyste ravet om hendes hals op, og klingen lyste med det. Midt i det hele rørte ulvehjelmene på sig hos Varis og Ireena. Min rav vil gerne beskytte mig, sagde Ireena, så jeg stoler på den. Den sjette ramte Ireena to gange med sin kolde hånd, og hendes skjold af tro brast.

### Det sagde Ireena

Udvalgt fra optagelsen, kortet af og rettet for hørefejl.

- Jeg kommer ned ad trappen. Hvad sker der? Jeg er klar til at hjælpe jer.
- Mit rav har beskyttet mig hele mit liv. Hvis dit har været grevens, og han er ond, så kan det jo ikke være af det gode. De ligner hinanden, men det er ikke det samme stykke rav.
- Jeg kan mærke, at mit rav bliver varmere, når det kommer tættere på dig. Vi må spørge nogle klogere præster, hvis vi møder dem. Indtil da synes jeg, vi skal lade det være.
- Jeg synes, du tager dit rav, og jeg tager mit. Det er mit kæreste eje, der minder mig om min barndom og mine forældre.
- Jeg kan ikke mærke noget giftigt eller ondt ved dine bid, men jeg vil gerne heale dig for 5 HP.
- Er der flere rum hernede? Det synes jeg, vi skal undersøge.
- Jeg går hen til hende, sætter mig på hug i øjenhøjde og siger hej, jeg hedder Ireena. Må jeg undersøge dig?
- Det er koldt hernede. Vi må finde noget varmt tøj til dig, og du skal med hen til en landsby eller et hus, hvor vi kan få dig varmet op.
- Hvor bor din mor? Kender du Igor? Hvor lang tid har du været hernede? Har han gjort noget ondt ved dig?
- Jeg lukker kisten, går over til døren og mærker, om den er låst.
- Kan vi ødelægge de der statuer?
- Jeg går hen til den, bruger min bonus action på Shield of Faith og angriber den med mit sværd. Så giver jeg den også en Divine Smite.
- Jeg stiller mig foran gruppen for at beskytte den, og så kaster jeg Eldritch Blast. I kan se det samme mørke, som den udøde er lavet af, og at det også er der, mine spells kommer fra.
- Er det en af de gange, hvor mit rav går ind og redder mig? Jeg kan mærke, at det gerne vil beskytte mig, så jeg stoler på det. Det har det gjort mange gange før i mit liv.

### Slag i Foundry

- 17.28 · Medicine Check: **16** (1d20 + 1)
- 17.28 · Sleight of Hand Check: **9** (1d20 + 0)
- 17.28 · custom roll: **4** (1d4 + 0)
- 17.33 · Medicine Check: **8** (1d20 + 1)
- 17.33 · custom roll: **1** (1d4 + 0)
- 17.46 · Perception Check: **10** (1d20 + 1)
- 17.54 · Ireena Kolyana rolls for Initiative!: **13** (1d20 + 0)
- 17.59 · Longsword - Attack Roll: **18** (1d20 + 5)
- 17.59 · Longsword - Damage: **5** (1d8 + 3)
- 18.10 · Eldritch Blast - Attack Roll: **15** (1d20 + 5)
- 18.11 · Eldritch Blast - Damage: **4** (1d10 + 0)
- 18.19 · Eldritch Blast - Attack Roll: **12** (1d20 + 5)
- 18.19 · Eldritch Blast - Damage: **10** (1d10 + 0)
- 18.30 · Longsword - Attack Roll: **18** (1d20 + 5)
- 18.30 · Longsword - Damage: **7** (1d8 + 3)
- 18.31 · Divine Smite - Damage: **5** (2d8 + 0)
- 18.32 · custom roll: **8** (1d8 + 0)
- 18.36 · Longsword - Attack Roll: **17** (1d20 + 5)
- 18.36 · Longsword - Damage: **11** (1d8 + 3)
- 18.43 · Longsword - Attack Roll: **16** (1d20 + 5)
- 18.43 · Longsword - Damage: **5** (1d8 + 3)
- 18.46 · custom roll: **11** (1d100 + 0)
- 18.46 · Wisdom Saving Throw: **8** (1d20 + 3)
- 18.50 · Wisdom Saving Throw: **15** (1d20 + 3)
- 18.51 · Constitution Saving Throw: **3** (1d20 + 2)
- 18.55 · Longsword - Attack Roll: **9** (1d20 + 5)
- 18.56 · Wisdom Saving Throw: **22** (1d20 + 3)
- 19.12 · custom roll: **1** (1d6 + 0)

## Session 11 (3. december 2026)

Hele referatet: [[Fælles log/2026-12-03|Session 11]]

- **Praktisk: Ireena** og **Pyrax** var ikke med i aften. Fire ved bordet. Næste session er næste torsdag.
- *Partiets status ved sessionens slutning:* Ingen lang hvile. **Ireena** og **Pyrax** venter oppe hos de andre
- *Åbne tråde:* Fra tidligere: hvem Bela er, den røde væske og Ireenas forbandelse, landsbyboeren tappet for blod, grevens kort, hvem der har knælet ved alteret, stemmen der takkede Lea, Morninglord i mørket, hvad skabningen er og om den kan reddes, krukkerne mærket E., hvem J. S. er, Igors andre nøgler, kannibalerne i cellerne, hvem der sad i stenstolen, den åbne sarkofag, Krezk og abbeden, Petro og Adela, R.R., mølle-genstanden fra kaminhylden, Lungaris hemmelige rum, og hvorfor Ireena virker "bekendt"

Oppe venter Ireena og Pyrax, og ingen ved endnu, om vejen op gennem huset står åben.

## Session 10 (26. november 2026)

Hele referatet: [[Fælles log/2026-11-26|Session 10]]

- **Praktisk: Varis** og **Pyrax** var ikke med i aften. Gruppen nåede **level 3** ved trappen. Ireena valgte at stige som **paladin**.
- *Partiets status ved sessionens slutning:* **Ireena** er tilbage. Skabningen er bag det låste **gitter** i torturkammeret
- *Åbne tråde:* Virker den røde væske mod Ireenas forbandelse?
- *Åbne tråde:* Fra tidligere: hvem der har knælet ved alteret, stemmen der takkede Lea, Morninglord i mørket, hvad skabningen er og om den kan reddes, den lille pigesko, krukkerne mærket E., hvem J. S. er, Igors andre nøgler, kannibalerne i cellerne, hvem der sad i stenstolen, den åbne sarkofag, Krezk og abbeden, Petro og Adela, R.R., mølle-genstanden fra kaminhylden, Lungaris hemmelige rum, og hvorfor Ireena virker "bekendt"

I torturkammeret sad Ireena alene med skabningen. Merian og Ireena havde det skidt med det, for det var husets herres kort, og de vil spørge ham, om de må beholde det. Ireena prøvede Igors nøgler i låsen, én efter én, og ingen af dem passede. Ireena så ham stikke det i lommen, og hun sagde det højt.

### Slag i Foundry

- 17.07 · custom roll: **4** (1d6 + 0)
- 17.18 · Medicine Check: **11** (1d20 + 1)
- 18.04 · Perception Check: **4** (1d20 + 1)
- 18.23 · Perception Check: **5** (1d20 + 1)
- 18.23 · Perception Check: **12** (1d20 + 1)
- 18.38 · Charisma Saving Throw: **19** (1d20 + 5)
- 18.47 · Ireena Kolyana rolls for Initiative!: **6** (1d20 + 0)

## Session 9 (19. november 2026)

Hele referatet: [[Fælles log/2026-11-19|Session 9]]

- **Praktisk: Ireena** var ikke med i aften. Hun blev hos skabningen i torturkammeret. **Pyrax** kom til i løbet af aftenen. Gruppen er stadig **level 2**.
- *Partiets status ved sessionens slutning:* **Ireena** er låst inde i **torturkammeret** sammen med skabningen. **Igors nøgler** er ude hos gruppen
- *Åbne tråde:* Hvornår kommer gruppen tilbage efter Ireena og skabningen?
- *Åbne tråde:* Fra tidligere: den lille pigesko, hvem E. er og krukkerne, hvem J. S. er, hvad skabningen er og om den kan reddes, Igors andre nøgler, kannibalerne i cellerne, Ireenas forbandelse, hvem der sad i stenstolen, Elizabeth og Bela, den åbne sarkofag, Krezk og abbeden, Petro og Adela, R.R., mølle-genstanden fra kaminhylden, Lungaris hemmelige rum, og hvorfor Ireena virker "bekendt"

Kip lånte nøglerne af Ireena og låste døren. Ireena blev derinde for at holde den rolig. Længere henne står en dør åben ned mod noget, de ikke kender, og i torturkammeret bag dem venter Ireena med skabningen.

## Session 8 (12. november 2026)

Hele referatet: [[Fælles log/2026-11-12|Session 8]]

- *Nye fund:* **Kampgraven:** Ireena fandt et **spyd** og en **håndøkse**. Spyddet står op ad væggen under stolen
- *Åbne tråde:* Fra tidligere: kannibalerne i cellerne, Ireenas forbandelse, hvem der sad i stenstolen, Elizabeth og Bela, den åbne sarkofag, Krezk og abbeden, Petro og Adela, R.R., mølle-genstanden fra kaminhylden, Lungaris hemmelige rum, og hvorfor Ireena virker "bekendt"

Ireena mærkede sin pagt fylde hende igen. Ireena rodede gennem knoglerne og fandt et spyd og en håndøkse, der stadig kunne bruges. Ireena trak sin kappe af frost om sig igen. Ireena prøvede nøglerne fra Igors knippe i en dør, en efter en. Ireena gik hen til gitteret. Ireena havde aldrig set den slags lys. I et hjørne fandt Ireena ti krukker, mærket E. med et nummer og en dato. Ireena ville vente og befri den på vejen ud, når de var færdige med labyrinten.

### Det sagde Ireena

Udvalgt fra optagelsen, kortet af og rettet for hørefejl.

- Jeg kigger over mod tronen for at finde en vej derover.
- Jeg vil finde en vej ned, så jeg følger efter.
- Jeg leder i den største bunke knogler efter våben.
- Jeg undersøger den zombie, jeg fik skudt ned, for at se, om den er helt død.
- Du kan stille dig op på mine skuldre og komme op på den måde.
- Jeg går til døren og prøver den ene nøgle efter den anden.
- Jeg undersøger tronen for at se, om den kan bevæge sig.
- Jeg ser efter et nøglehul og prøver nøglerne i mit nøgleknippe. Det må tage den tid, det tager.
- Det lykkedes mig at finde en nøgle, der siger klik. Jeg har en dør, der er klar til at blive åbnet.

### Slag i Foundry

- 17.33 · Perception Check: **20** (1d20 + 1)
- 17.38 · Perception Check: **7** (1d20 + 1)
- 17.54 · Investigation Check: **2** (1d20 + 1)
- 17.54 · Investigation Check: **10** (1d20 + 1)
- 18.13 · Perception Check: **4** (1d20 + 1)
- 18.20 · Perception Check: **5** (1d20 + 1)
- 18.30 · Wisdom Saving Throw: **21** (1d20 + 3)
- 19.01 · Investigation Check: **16** (1d20 + 1)
- 19.11 · Arcana Check: **4** (1d20 + 1)
- 19.24 · Ireena Kolyana rolls for Initiative!: **13** (1d20 + 0)

## Session 7 (5. november 2026)

Hele referatet: [[Fælles log/2026-11-05|Session 7]]

- *Partiets status ved sessionens slutning:* **Ireena** blev bidt af en kannibal, fejlede et Constitution-save og er nu **forbandet**. Bidemærket er rødt og irriteret, og Merian kan se, at det ser værre ud, end det burde
- *Kampe:* **Skikkelsen ved pælen og kannibalerne:** Ireena ramte skikkelsen ved pælen med **Eldritch Blast**. Lyden fra cellerne blev til råb, og kannibalerne kom frem. De bed og flåede i skikkelsen ved pælen og åd af den. Lea brugte **Vicious Mockery**, **Sacred Flame**, **Healing Word** og **Bardic Inspiration**, Varis **Hunter's Mark** og **Ensnaring Strike**, og Ireena **Armor of Agathys**. En kannibal klatrede op ad rebstigen, og rebet blev skåret over, så den faldt tilbage i graven. Kannibalerne bed også hinanden. Lea helede med **Cure Wounds**, og Merian slog til med **Divine Smite**. Ireena dræbte én, og Varis skød den sidste med sin **heavy crossbow**
- *Ny viden og regler:* **Kannibalforbandelsen:** Ireena er forbandet. Den forbandede, der kommer under halvdelen af sine fulde HP, skal klare et **Wisdom-save** eller bruge sin næste tur på at bide den nærmeste skabning
- *Åbne tråde:* Hvordan bliver Ireena fri af forbandelsen?
- *Åbne tråde:* Fra tidligere: Elizabeth og Bela, hvad Igors nøgler passer til, den åbne sarkofag, Krezk og abbeden, Petro og Adela, R.R., mølle-genstanden fra kaminhylden, Lungaris hemmelige rum, og hvorfor Ireena virker "bekendt"

Ireena sendte et Eldritch Blast ned imod den, og Lea kaldte hellig ild over den. Ireena trak en kappe af frost om sig, og den, der bed hende, fik kulden at mærke. Så ramte et bid Ireena, og denne gang holdt kroppen ikke. Ireena huggede én ned. Merian så på bidemærket på Ireena, rødt og irriteret, og det så værre ud, end det burde. Og i Ireena brændte nu den samme sult.

### Slag i Foundry

- 17.29 · Ireena Kolyana rolls for Initiative!: **1** (1d20 + 0)
- 17.33 · Eldritch Blast - Attack Roll: **23** (1d20 + 5)
- 17.33 · Eldritch Blast - Damage: **7** (1d10 + 0)
- 17.44 · custom roll: **86** (1d100 + 0)
- 17.50 · Eldritch Blast - Attack Roll: **7** (1d20 + 5)
- 18.06 · Longsword - Attack Roll: **9** (1d20 + 5)
- 18.07 · Longsword - Attack Roll: **25** (1d20 + 5)
- 18.07 · Longsword - Damage: **16** (2d8 + 3)
- 18.24 · Constitution Saving Throw: **17** (1d20 + 2)
- 18.25 · Longsword - Attack Roll: **7** (1d20 + 5)
- 18.25 · Longsword - Attack Roll: **6** (1d20 + 5)
- 18.43 · Eldritch Blast - Attack Roll: **11** (1d20 + 5)
- 18.51 · Constitution Saving Throw: **12** (1d20 + 2)
- 18.53 · Wisdom Saving Throw: **18** (1d20 + 3)
- 18.54 · Longsword - Attack Roll: **8** (1d20 + 5)
- 18.57 · Constitution Saving Throw: **4** (1d20 + 2)
- 19.04 · Constitution Saving Throw: **8** (1d20 + 2)
- 19.09 · Longsword - Attack Roll: **12** (1d20 + 5)
- 19.09 · Longsword - Damage: **10** (1d8 + 3)

## Session 6 (29. oktober 2026)

Hele referatet: [[Fælles log/2026-10-29|Session 6]]

- *Partiets status ved sessionens slutning:* Alle har hvilet. Ireena sov dårligt og drømte, at hun var fanget i **rav i et slot**
- *Nye fund:* Kisten indeholdt **børnetøj**. Da **Ireena** rørte ved bylten, fik hun en varm følelse, og hendes **rav blev varmt**
- *Nye fund:* Gruppen forsøgte at få Igor ud af huset. Han sagde, at **Ireena ser bekendt ud**, og at **køkkenet altid er fuldt, men at ingen laver maden**
- *Åbne tråde:* Fra tidligere: Petro og Adela, R.R., mølle-genstanden fra kaminhylden, Lungaris hemmelige rum, og hvorfor Ireena virker "bekendt"

Ireena vågnede med et ryk. I kisten lå børnetøj, og Ireena rakte ud efter bylten. Han så på Ireena og sagde, at hun lignede en, han kendte.

### Det sagde Ireena

Udvalgt fra optagelsen, kortet af og rettet for hørefejl.

- Jeg drømte om et slot, hvor jeg var indkapslet i rav. Det var meget mærkeligt.
- Jeg kan lave en illusion af, at der er en dør på den anden side af døren.
- Vi har lånt nogle ting for at kunne forsvare os selv, men vi skal ikke stjæle husejerens ejendele ellers.
- Jeg håber, at der er en abbed i Krezk. Han lyder som en god mand, man kan stole på.
- Jeg går ud på gangen og ser efter fælder.
- Jeg kan ikke se nogen fælder.

## Session 5 (22. oktober 2026)

Hele referatet: [[Fælles log/2026-10-22|Session 5]]

- *Partiets status:* Varis og Ireena bærer stadig de forbandede ulvehjelme. Begge har fejlet Wisdom-saves mod dem i denne session
- *Kampe:* **Den hængte mand (zombie):** Da Ireena angreb zombien forsøgte hjelment at få hende til ikke at gøre det og Ireena fejlede et Wisdom-save, men hendes medaljon lyste kraftigt op. og forhindrede det. Den blev hurtigt nedkæmpet.
- *Kampe:* **Margret, specteren:** Barnepigens lig rejste sig som specter, da Ireena og Pyrax sagde en bøn for hendes sjæl. Varis fejlede et Wisdom-save forårsage at hjelmen og angreb Kip, men forbandelsen ophørte for denne gang, da Margaret blev nedkæmpet.
- *Ny viden og regler:* **Ireenas medaljon** beskyttede hende mod hjelmen, fortæller hun selv. Hun har haft den siden barndommen
- *Åbne tråde:* Fra tidligere: mølle-genstanden fra kaminhylden, Petro og Adela, R.R., Lungaris hemmelige rum, og hvorfor Ireena virker "bekendt"

Ireena slog først, men noget slog tilbage i hendes sind — hjelmen, den forbandede hjelm, der ikke ville af. Ireena fortalte Varis, hvad der var sket med hende: hjelmen havde forsøgt at skade hende, men medaljonen, som hun havde båret siden hun var barn, havde holdt den tilbage. Ireena og Pyrax bøjede hovederne og bad for, at hun måtte finde hvile.

## Session 4 (24. september 2026)

Hele referatet: [[Fælles log/2026-09-24|Session 4]]

- *Åbne tråde:* Fra tidligere: Petro og Adela, R.R., mølle-genstanden fra kaminhylden, Lungaris hemmelige rum, og hvorfor Ireena virker "bekendt"

Bogen lå i Ireenas hænder, og årstallet i den fik hende til at stoppe op: 723.

## Session 3 (17. september 2026)

Hele referatet: [[Fælles log/2026-09-17|Session 3]]

- *Partiets status ved sessionens slutning:* Kip gik ned til 0 HP under kamp mod en animated armor, men blev healet tilbage til bevidsthed af Ireena (Lay on Hands, 5 HP)
- *Partiets status ved sessionens slutning:* Ireena blev også såret (5 skade fra rustningen), men fik 4 HP tilbage fra Kips Healing Hands-evne (Aasimar-arv)
- *Nye fund og detaljer:* Ireena gav Merian en bønnebog for Morninglorden. Der er også en bog om ravsten, som Ireena er interesseret i, og en bog om ondskab i Barovia, som Ireena også beholder.
- *Nye fund og detaljer:* De forbandede ulve-hjelme viste en ny effekt: Varis og Ireena (som bærer dem) hørte en hvisken under kampen, men modstod den med et Wisdom-save

Merian fik en gave af Ireena, eller var det omvendt — en bønnebog for Morninglorden byttede hånd mellem de to Paladiner, et lille tegn på det bånd, der var vokset mellem dem. Ireena selv blev tiltrukket af en bog om ravsten, som den hun bærer rundt om halsen. Manden bukkede for Ireena før parret forsvandt. Mens sværdet svang, hørte både Varis og Ireena, stadig bærende de forbandede ulvehjelme, en hvisken ingen andre kunne høre. Ireena, såret selv, nåede at lægge sine hænder på ham, og lyset fra Lay on Hands bragte ham tilbage til live med det samme. Og i taknemmelighed for at han blev givet 5 HP fra Ireena, lagde han sine egne hænder på Ireenas sår — hans himmelske arv, sjældent brugt, denne gang givet frivilligt til en anden.

### Slag i Foundry

- 17.15 · Investigation Check: **16** (1d20 + 1)
- 18.00 · Investigation Check: **12** (1d20 + 1)
- 18.23 · Investigation Check: **18** (1d20 + 1)
- 18.46 · Perception Check: **12** (1d20 + 1)
- 18.59 · Arcana Check: **21** (1d20 + 1)
- 19.12 · Ireena Kolyana rolls for Initiative!: **6** (1d20 + 0)
- 19.14 · Wisdom Saving Throw: **21** (1d20 + 3)
- 19.26 · Charisma Saving Throw: **15** (1d20 + 5)
- 19.29 · Wisdom Saving Throw: **15** (1d20 + 3)
- 19.29 · Longsword - Attack Roll: **6** (1d20 + 3)
- 19.30 · Longsword - Attack Roll: **5** (1d20 + 3)

## Session 2 (10. september 2026)

Hele referatet: [[Fælles log/2026-09-10|Session 2]]

- *Partiets status:* Merian og Ireena deler nu vagter, efter aftale mellem dem
- *Partiets status:* Merian og Ireenas relikvier reagerer begge på herregården (varmer op mod nord, varmer "dejligt" inde i huset)
- *Åbne tråde:* Hvem er "Petro" og "Adela," navnene Ireena hviskede alene?

Før de gik derhen, tog Ireena et øjeblik for sig selv. Og der, mærkede begge Paladiner det samme: deres relikvier — Merians medaljon, Ireenas eget ravsmykke — blev varmere, jo længere mod nord de gik. Herregården rejste sig af tågen præcis som forventet: statuer i haven (én mærket "Boris"), mahognidøre, som Ireena bankende på, men fik ikke noget svar. Ireena undersøgte imens køkkenet og fandt noget, der ikke gav mening: ovnen var kold. Ireena stod stille et øjeblik og sagde så det, ingen af dem for alvor kunne benægte: at stedet føltes ondt.

### Slag i Foundry

- 17.08 · Wisdom Saving Throw: **18** (1d20 + 3)
- 18.13 · Investigation Check: **6** (1d20 + 1)
- 18.14 · Investigation Check: **3** (1d20 + 1)
- 18.25 · Investigation Check: **17** (1d20 + 1)
- 18.25 · Investigation Check: **9** (1d20 + 1)

## Session 1 (3. september 2026)

Hele referatet: [[Fælles log/2026-09-01|Session 1]]

- *Partiets status ved sessionens slutning:* Ireena blev slået bevidstløs og bundet af Zintoris folk under første vagt.
- *Åbne tråde:* Zintoris bemærkning til Ireena: at hun "virker bekendt"

Ireena kaldte det udøde en hån mod guderne selv. Ireena tog første vagt den nat. Da de andre vågnede, var deres ejendele væk, og Ireena blev befriet. Ireena greb fat i Merian og trak hende med mod porten.

### Slag i Foundry

- 17.03 · Insight Check: **18** (1d20 + 3)
- 18.12 · Performance Check: **17** (1d20 + 3)
- 18.35 · Perception Check: **3** (1d20 + 1)
- 18.36 · Athletics Check: **19** (1d20 + 1)
- 18.49 · Wisdom Saving Throw: **23** (1d20 + 3)
- 18.54 · Ireena rolls for Initiative!: **6** (1d20 + 0)
- 19.16 · custom roll: **8** (1d12 + 0)
- 19.17 · custom roll: **15** (1d20 + 0)

## Session 0 (27. august 2026)

Hele referatet: [[Fælles log/2026-08-27|Session 0]]

- Merian · Human Paladin · Mødte Ireena for et par dage siden
- Ireena · Human Paladin · Mødte Merian for et par dage siden
- Ireena og Merian havde allerede fundet hinanden nogle dage forinden — to Paladins, to eder, mødt ved et tilfælde, der ikke helt føltes som et tilfælde. Lea Lightstep, kroernes entertainer, sluttede sig til med en lut på ryggen og flere historier end sange. Pyrax, den dragefødte gejstlige, gik sin egen stilfærdige vej ved deres side.
- Han præsenterede sig som Lungari. Vejrbidt, med et ærinde i Barovia — handel med Vistani-folket, sagde han, da Ireena spurgte, og fik det bekræftet: ja, de er handelsfolk. Hans heste var blevet forskrækkede undervejs, forklarede han, skræmt af noget i skovbrynet, som førte han langt ud til elvere, mente han, én ved navn Karvi iblandt dem. Han beskrev dem løst, men noget i beskrivelsen fik mere end ét blik til at falde på Varis. Lungari bad om beskyttelse for resten af vejen og tilbød at betale, om end kun lidt.

### Slag i Foundry

- 17.11 · custom roll: **13** (1d20 + 0)
- 19.20 · Insight Check: **5** (1d20 + 3)
- 19.26 · Insight Check: **11** (1d20 + 3)
- 19.33 · Charisma Ability Check: **5** (1d20 + 3)
