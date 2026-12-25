---
title: Pyrax
---

<!-- Genereret af cos-rework/dnd-whisper/scripts/publish-karakterer.mjs. Ret kilden i vaulten. -->

Alt det, siden ved om Pyrax: arket fra D&D Beyond, det referaterne siger, det karakteren har sagt, og de åbne slag, med den nyeste spilaften øverst. Siden bliver opdateret efter hver spilaften.

## Brug den med en AI

Giv din AI linket til tekstfilen, eller åbn den og kopiér det hele: **[Pyrax som tekstfil](https://raw.githubusercontent.com/whelan/cos-player/main/content/Karakterer/Pyrax.md)**. Start for eksempel med:

> Her er min karakter Pyrax fra vores Curse of Strahd-kampagne. Hold dig til det, der står i filen, og brug ingen viden om det udgivne eventyr, så du ikke afslører noget. Lav en liste over de beslutninger, Pyrax har taget, med dato og hvad der skete bagefter. Skriv, når du er i tvivl.

## Karakterark

Arket er fra 10. december 2026. Feltet `readme` forklarer din AI, hvordan det skal læses.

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
 "name": "Pyrax",
 "species": "Dragonborn",
 "background": "Genie Touched",
 "level": 2,
 "classes": [
  {
   "name": "Cleric",
   "level": 2,
   "hitDie": "d8",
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
   "score": 14,
   "modifier": 2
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
   "score": 17,
   "modifier": 3
  },
  "CHA": {
   "score": 8,
   "modifier": -1
  }
 },
 "hitPoints": {
  "current": 17,
  "max": 17,
  "temp": 0
 },
 "heroicInspiration": false,
 "speed": 30,
 "savingThrows": [
  "Charisma",
  "Wisdom"
 ],
 "proficiencies": [
  "Glassblower's Tools",
  "Light Armor",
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
  "Elvish",
  "Goblin"
 ],
 "resistances": [
  "Cold"
 ],
 "senses": [
  "Darkvision"
 ],
 "spellSlots": [
  {
   "class": "Cleric",
   "level": 1,
   "max": 3,
   "used": 1
  }
 ],
 "spells": [
  {
   "name": "Dancing Lights",
   "level": 0,
   "school": "Illusion",
   "source": "Feat",
   "prepared": true,
   "castingTime": "Action",
   "range": "120 ft.",
   "components": "V, S, M (a bit of phosphorus)",
   "duration": "1 Minute",
   "concentration": true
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
   "name": "Light",
   "level": 0,
   "school": "Evocation",
   "source": "Cleric",
   "prepared": true,
   "castingTime": "Action",
   "range": "Touch",
   "components": "V, M (a firefly or phosphorescent moss)",
   "duration": "1 Hour"
  },
  {
   "name": "Mage Hand",
   "level": 0,
   "school": "Conjuration",
   "source": "Feat",
   "prepared": true,
   "castingTime": "Action",
   "range": "30 ft.",
   "components": "V, S",
   "duration": "1 Minute"
  },
  {
   "name": "Mending",
   "level": 0,
   "school": "Transmutation",
   "source": "Cleric",
   "prepared": true,
   "castingTime": "1 Minute",
   "range": "Touch",
   "components": "V, S, M (two lodestones)",
   "duration": "Instantaneous"
  },
  {
   "name": "Sacred Flame",
   "level": 0,
   "school": "Evocation",
   "source": "Cleric",
   "prepared": true,
   "castingTime": "Action",
   "range": "60 ft.",
   "components": "V, S",
   "duration": "Instantaneous"
  },
  {
   "name": "Bless",
   "level": 1,
   "school": "Enchantment",
   "source": "Cleric",
   "prepared": true,
   "castingTime": "Action",
   "range": "30 ft.",
   "components": "V, S, M (a Holy Symbol worth 5+ GP)",
   "duration": "1 Minute",
   "concentration": true
  },
  {
   "name": "Cure Wounds",
   "level": 1,
   "school": "Abjuration",
   "source": "Cleric",
   "prepared": true,
   "castingTime": "Action",
   "range": "Touch",
   "components": "V, S",
   "duration": "Instantaneous"
  },
  {
   "name": "Detect Magic",
   "level": 1,
   "school": "Divination",
   "source": "Cleric",
   "prepared": true,
   "castingTime": "Action",
   "range": "Self",
   "area": "30 ft. Sphere",
   "components": "V, S",
   "duration": "10 Minutes",
   "concentration": true,
   "ritual": true
  },
  {
   "name": "Guiding Bolt",
   "level": 1,
   "school": "Evocation",
   "source": "Cleric",
   "prepared": true,
   "castingTime": "Action",
   "range": "120 ft.",
   "components": "V, S",
   "duration": "1 Round"
  },
  {
   "name": "Healing Word",
   "level": 1,
   "school": "Abjuration",
   "source": "Cleric",
   "prepared": true,
   "castingTime": "Bonus Action",
   "range": "60 ft.",
   "components": "V",
   "duration": "Instantaneous"
  },
  {
   "name": "Shield",
   "level": 1,
   "school": "Abjuration",
   "source": "Feat",
   "prepared": true,
   "castingTime": "Reaction",
   "range": "Self",
   "components": "V, S",
   "duration": "1 Round",
   "withoutSlot": {
    "max": 1,
    "used": 0,
    "resets": "Long Rest"
   }
  }
 ],
 "items": [
  {
   "name": "Dragon's Scale",
   "quantity": 1,
   "type": "Wondrous item",
   "rarity": "Common",
   "magic": true,
   "homebrew": true,
   "equipped": true,
   "description": "This large silver dragon scale is always cold to the touch. A good-aligned creature holding it feels a sense of safety and comfort.\nNear a dark presence, the scale burns icy cold and one end glows silver, pointing toward the source. While it glows, a good-aligned creature touching it feels longing, loss, and hope."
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
   "name": "Lægetaske",
   "basedOn": "Backpack",
   "quantity": 1,
   "type": "Adventuring Gear",
   "equipped": true
  },
  {
   "name": "Holy Symbol",
   "quantity": 1,
   "type": "Holy Symbol"
  },
  {
   "name": "Fine Clothes",
   "quantity": 1,
   "type": "Adventuring Gear"
  },
  {
   "name": "Seward's Physician's Kit",
   "quantity": 1,
   "type": "Wondrous item",
   "rarity": "Common",
   "magic": true,
   "homebrew": true,
   "charges": {
    "max": 10,
    "used": 0
   },
   "description": "Healer's Kit. This kit has 10 uses. As a Utilize action, you can expend one of its uses to stabilize an Unconscious creature that has 0 Hit Points without needing to make a Wisdom (Medicine) check.\nFine Instruments. While you use this kit, you have Advantage on Wisdom (Medicine) checks. This benefit remains when the kit has no uses left.\nRestocking. Expended uses are restored only from a physician's supplies, such as those of the master whose mark is on the bag.\nA physician's leather bag with a brass plate stamped with a master's mark, a mortar and pestle under a small sun, the name beneath it worn too thin to read. It is fitted with lancets, a bone saw, cupping glasses and a set of fine instruments in a case monogrammed J. S."
  },
  {
   "name": "prayer book",
   "basedOn": "Book",
   "quantity": 1,
   "type": "Adventuring Gear"
  }
 ],
 "customItems": [
  {
   "name": "bar of soap",
   "quantity": 1
  },
  {
   "name": "bensav",
   "quantity": 1
  },
  {
   "name": "pouch med en ration",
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
   "name": "Draconic Ancestry",
   "source": "Species"
  },
  {
   "name": "Breath Weapon",
   "source": "Species"
  },
  {
   "name": "Damage Resistance",
   "source": "Species"
  },
  {
   "name": "Darkvision",
   "source": "Species"
  },
  {
   "name": "Draconic Flight",
   "source": "Species"
  },
  {
   "name": "Spellcasting",
   "source": "Cleric"
  },
  {
   "name": "Divine Order",
   "source": "Cleric"
  },
  {
   "name": "Channel Divinity",
   "source": "Cleric"
  }
 ],
 "choices": [
  "Breath Weapon (Cold)",
  "Draconic Resistance (Cold)",
  "Silver Dragon",
  "Thaumaturge",
  "Wisdom"
 ],
 "feats": [
  "Magic Initiate (Wizard)"
 ],
 "limitedUses": [
  {
   "name": "Breath Weapon (Cold)",
   "max": 2,
   "used": 0,
   "resets": "Long Rest"
  },
  {
   "name": "Channel Divinity",
   "max": 2,
   "used": 0,
   "resets": "Long Rest"
  }
 ],
 "sheetChanged": "2026-12-10T16:43:14.31Z"
}
```

## Session 13 (17. december 2026)

Hele referatet: [[Fælles log/2026-12-17|Session 13]]

- **Praktisk:** **Pyrax** blev oppe i huset hos **Willa** hele aftenen. Sidste spilaften før jul; næste gang er **7. januar**. Lars gav **Heroic Inspiration** til alle, der ikke havde den i forvejen, for aftenens spil.
- *Partiets status ved sessionens slutning:* Gruppen har **180 guldmønter** i fælleskassen. **Kip** har **brevet til Bela** og **stofresten med sølvdragen**, som han bærer til Pyrax. **Merian** bærer det **meget lange sværd** fra krypten

Kip tog den med til Pyrax, og Merian tog sværdet. Willa og Pyrax venter oppe i huset, og hjelmen har vist, hvad den vil.

## Session 12 (10. december 2026)

Hele referatet: [[Fælles log/2026-12-10|Session 12]]

- **Praktisk:** **Ireena** og **Pyrax** var med igen. Næste gang bliver sidste spilaften før jul, og derefter spilles der igen **7. januar**.
- *Partiets status ved sessionens slutning:* **Kort hvil** i hallen. Ingen lang hvile endnu. **Willa** er gået op i huset med **Pyrax**, som passer på hende

Ireena og Pyrax kom løbende ned ad de slidte trin med sværdene oppe, for de havde hørt kampen. Pyrax tilbød at gå op med hende og passe på hende, og Lea lagde en kappe om hendes skuldre. Først bad Merian om hjælp til sine sår, og bønnen kom stærkere fra Pyrax, end han selv havde ventet. Willa og Pyrax venter oppe i huset, og bag den åbne dør fører trappen ned i et mørke, som ingen af dem har set endnu.

### Slag i Foundry

- 17.43 · Slag: **14** (4d8 + 3)

## Session 11 (3. december 2026)

Hele referatet: [[Fælles log/2026-12-03|Session 11]]

- **Praktisk: Ireena** og **Pyrax** var ikke med i aften. Fire ved bordet. Næste session er næste torsdag.
- *Partiets status ved sessionens slutning:* Ingen lang hvile. **Ireena** og **Pyrax** venter oppe hos de andre

Oppe venter Ireena og Pyrax, og ingen ved endnu, om vejen op gennem huset står åben.

## Session 10 (26. november 2026)

Hele referatet: [[Fælles log/2026-11-26|Session 10]]

- **Praktisk: Varis** og **Pyrax** var ikke med i aften. Gruppen nåede **level 3** ved trappen. Ireena valgte at stige som **paladin**.

## Session 9 (19. november 2026)

Hele referatet: [[Fælles log/2026-11-19|Session 9]]

- **Praktisk: Ireena** var ikke med i aften. Hun blev hos skabningen i torturkammeret. **Pyrax** kom til i løbet af aftenen. Gruppen er stadig **level 2**.
- *Partiets status ved sessionens slutning:* **Merian** fik et stort **blåt mærke** på armen af kæden. Hun var **blind af skræk** i **9 minutter** i mørket, og synet er kommet tilbage. Pyrax har set til hende
- *Partiets status ved sessionens slutning:* **Pyrax** er tilbage hos gruppen. Posen med de fine instrumenter mærket **J. S.** ligger nu i hans **lægetaske**

Udenfor var Pyrax kommet ned. Pyrax bankede på udefra. Uden for døren hørte Pyrax nogen råbe om stjerner, sol, måne og nat, og han bankede hårdt på. Pyrax så døren gå op foran sig, og samtidig hørte han en anden dør gå op længere henne bag ham. Pyrax undersøgte hende, og da lyset fra spyddet gled forbi, trak pupillerne sig sammen. Varis fandt posen med de fine instrumenter frem, og den passede perfekt ned i Pyrax' lægetaske. Pyrax bad over hende, og Merian takkede Morninglord.

### Slag i Foundry

- 17.49 · Pyrax rolls for Initiative!: **15** (1d20 + 2)
- 19.14 · Medicine Check: **19** (1d20 + 5)

## Session 8 (12. november 2026)

Hele referatet: [[Fælles log/2026-11-12|Session 8]]

- **Praktisk: Pyrax** var ikke med i aften. Han fulgte med ned og blev i det store rum over graven sammen med hunden **Stoker**. Gruppen er stadig **level 2**.
- *Partiets status ved sessionens slutning (cliffhanger midt i kamp):* **Nordporten** er faldet i igen, efter at pælen blev trukket ud. Pyrax og Stoker er på den anden side
- *Partiets status ved sessionens slutning (cliffhanger midt i kamp):* **Varis** bærer **rebstigen** og en lille **pose med fine instrumenter** til Pyrax. **Kip** har en **dolk** og en **lille pigesko** fra faldgruben

Pyrax var kommet ned efter dem. Varis fandt fine instrumenter på et af bordene og samlede dem i en lille pose til Pyrax, der forstod sig på den slags.

## Session 7 (5. november 2026)

Hele referatet: [[Fælles log/2026-11-05|Session 7]]

- **Praktisk: Pyrax** var ikke med i aften. Han blev tilbage uden for krypten. Gruppen er stadig **level 2**.

Pyrax blev tilbage uden for krypten.

## Session 6 (29. oktober 2026)

Hele referatet: [[Fælles log/2026-10-29|Session 6]]

Pyrax gik ind i et rum, hvor sarkofager stod i en række.

### Det sagde Pyrax

Udvalgt fra optagelsen, kortet af og rettet for hørefejl.

- Jeg prikker Kip på skulderen. Er det nu en god idé at åbne den dør? Det er en stor, solid jerndør.
- Guld og alt sådan noget er ikke noget, man skal bruge i den gode sags tjeneste.
- Hvis du absolut vil låse døren op, må du gøre det, du må gøre. Jeg bestemmer jo ikke over det.
- Jeg tager pungen op helt åbenlyst og hænger den i mit bælte. Så åbner jeg brevet og læser det.
- De 100 guld skulle gå til et formål hos abbeden. Jeg gør opmærksom på, at pungen hænger i mit bælte.
- I ser en drage, der er fuldstændig hvid i hovedet. Hænderne ryster, og øjnene kører rundt.
- Merian, du har ikke Darkvision, vel? Har du en sten, jeg kan kaste Light på, så du kan bruge den?
- Skal vi bekæmpe ondskab? Nu er jeg bange.
- Jeg har engang hørt en historie om, at man skal slå en pæl gennem hjertet på en vampyr, hvis den skal dø. Hvad en vampyr præcis er, er jeg ikke sikker på.

## Session 5 (22. oktober 2026)

Hele referatet: [[Fælles log/2026-10-22|Session 5]]

- *Kampe:* **Margret, specteren:** Barnepigens lig rejste sig som specter, da Ireena og Pyrax sagde en bøn for hendes sjæl. Varis fejlede et Wisdom-save forårsage at hjelmen og angreb Kip, men forbandelsen ophørte for denne gang, da Margaret blev nedkæmpet.

Pyrax knælede ved Merian og studerede mærkerne på hendes hals. Ireena og Pyrax bøjede hovederne og bad for, at hun måtte finde hvile. Pyrax kaldte hellig ild ned over Margret.

## Session 4 (24. september 2026)

Hele referatet: [[Fælles log/2026-09-24|Session 4]]

- **Praktisk:** Pyrax' spiller var med igen i dag. Næste session er om 4 uger.
- *Partiets status ved sessionens slutning (cliffhanger midt i kamp):* Barnet er såret (ramt af Merian, Varis to gange, Sacred Flame fra Pyrax, Toll the Dead fra Lea) og under Leas Bane — men stadig i live

Lea kastede Bane, Pyrax kaldte Sacred Flame ned over det, og Varis' armbrøstbolt fandt sit mål.

### Slag i Foundry

- 18.37 · Investigation Check: **3** (1d20 + 1)
- 18.40 · Investigation Check (Disadvantage): **12** (2d20kl1 + 1)
- 18.56 · Pyrax rolls for Initiative!: **9** (1d20 + 2)
- 19.07 · Sacred Flame - Damage: **7** (1d8 + 0)
- 19.20 · Sacred Flame - Damage: **8** (1d8 + 0)

## Session 3 (17. september 2026)

Hele referatet: [[Fælles log/2026-09-17|Session 3]]

- **Praktisk:** Pyrax' spiller var ikke med i dagens session, så Cleric-healingen var ude af spil hele vejen igennem.

## Session 1 (3. september 2026)

Hele referatet: [[Fælles log/2026-09-01|Session 1]]

Pyrax afslog vinen af religiøse grunde. Pyrax åndede kulde mod flokken, men skadede kun lidt.

### Slag i Foundry

- 17.09 · custom roll: **6** (1d6 + 0)
- 18.49 · Wisdom Saving Throw: **19** (1d20 + 5)
- 18.51 · Wisdom Saving Throw: **23** (1d20 + 5)
- 18.52 · Constitution Saving Throw: **14** (1d20 + 2)
- 19.11 · Slag: **1** (1d10)
- 19.12 · Healing Word - Healing: **9** (2d4 + 3)

## Session 0 (27. august 2026)

Hele referatet: [[Fælles log/2026-08-27|Session 0]]

- Pyrax · Dragonborn Cleric · 
- Ireena og Merian havde allerede fundet hinanden nogle dage forinden — to Paladins, to eder, mødt ved et tilfælde, der ikke helt føltes som et tilfælde. Lea Lightstep, kroernes entertainer, sluttede sig til med en lut på ryggen og flere historier end sange. Pyrax, den dragefødte gejstlige, gik sin egen stilfærdige vej ved deres side.
