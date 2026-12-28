---
title: Kip
---

<!-- Genereret af cos-rework/dnd-whisper/scripts/publish-karakterer.mjs. Ret kilden i vaulten. -->

Alt det, siden ved om Kip: arket fra D&D Beyond, det referaterne siger, det karakteren har sagt, og de åbne slag, med den nyeste spilaften øverst. Siden bliver opdateret efter hver spilaften.

## Brug den med en AI

Giv din AI linket til tekstfilen, eller åbn den og kopiér det hele: **[Kip som tekstfil](https://raw.githubusercontent.com/whelan/cos-player/main/content/Karakterer/Kip.md)**. Start for eksempel med:

> Her er min karakter Kip fra vores Curse of Strahd-kampagne. Hold dig til det, der står i filen, og brug ingen viden om det udgivne eventyr, så du ikke afslører noget. Lav en liste over de beslutninger, Kip har taget, med dato og hvad der skete bagefter. Skriv, når du er i tvivl.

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
 "name": "Kip",
 "species": "Aasimar",
 "background": "Wayfarer",
 "level": 3,
 "classes": [
  {
   "name": "Rogue",
   "level": 3,
   "subclass": "Thief",
   "hitDie": "d8",
   "hitDiceUsed": 2
  }
 ],
 "proficiencyBonus": 2,
 "abilities": {
  "STR": {
   "score": 8,
   "modifier": -1
  },
  "DEX": {
   "score": 17,
   "modifier": 3
  },
  "CON": {
   "score": 12,
   "modifier": 1
  },
  "INT": {
   "score": 10,
   "modifier": 0
  },
  "WIS": {
   "score": 14,
   "modifier": 2
  },
  "CHA": {
   "score": 14,
   "modifier": 2
  }
 },
 "hitPoints": {
  "current": 21,
  "max": 21,
  "temp": 10
 },
 "heroicInspiration": true,
 "speed": 30,
 "savingThrows": [
  "Dexterity",
  "Intelligence"
 ],
 "proficiencies": [
  "Acrobatics",
  "Bola",
  "Crossbow, Hand",
  "Deception",
  "Disguise Kit",
  "Insight",
  "Investigation",
  "Light Armor",
  "Rapier",
  "Scimitar",
  "Shortsword",
  "Simple Weapons",
  "Sleight of Hand",
  "Stealth",
  "Thieves' Tools",
  "Weighted Chain",
  "Whip"
 ],
 "expertise": [
  "Acrobatics",
  "Deception"
 ],
 "languages": [
  "Celestial",
  "Common",
  "Dwarvish",
  "Halfling",
  "Thieves’ Cant"
 ],
 "resistances": [
  "Necrotic",
  "Radiant"
 ],
 "immunities": [],
 "senses": [
  "Darkvision 60 ft."
 ],
 "spellSlots": [],
 "spells": [
  {
   "name": "Light",
   "level": 0,
   "school": "Evocation",
   "source": "Species",
   "prepared": true,
   "castingTime": "Action",
   "range": "Touch",
   "components": "V, M (a firefly or phosphorescent moss)",
   "duration": "1 Hour"
  }
 ],
 "items": [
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
   "name": "Tattered Banner",
   "quantity": 1,
   "type": "Wondrous item",
   "rarity": "Unknown Rarity",
   "magic": true,
   "homebrew": true,
   "equipped": true,
   "description": "This ragged red banner bears a raven before a keep-topped shield.\nNear a dark presence, war-drums fill the holder's ears and the banner pulls toward the source on an unseen wind.\nA lawful holder sometimes sees crimson light glimmer from the keep and hears distant marching."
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
   "name": "Rapier",
   "quantity": 1,
   "type": "Rapier",
   "equipped": true,
   "damage": "1d8 Piercing",
   "properties": [
    "Finesse",
    "Vex"
   ]
  },
  {
   "name": "Rations",
   "quantity": 1,
   "type": "Adventuring Gear"
  },
  {
   "name": "Book",
   "quantity": 1,
   "type": "Adventuring Gear"
  },
  {
   "name": "Thieves' Tools",
   "quantity": 1,
   "type": "Tool"
  },
  {
   "name": "Bolts",
   "quantity": 3,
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
   "name": "Brev",
   "quantity": 1
  },
  {
   "name": "cloak black",
   "quantity": 1
  },
  {
   "name": "key",
   "quantity": 1
  },
  {
   "name": "key mystery",
   "quantity": 0
  },
  {
   "name": "Count Lugosi's Keys",
   "quantity": 1
  },
  {
   "name": "Det er et stykke stof med en sølv drager på",
   "quantity": 1
  }
 ],
 "coins": {
  "sp": 3
 },
 "features": [
  {
   "name": "Celestial Resistance",
   "source": "Species"
  },
  {
   "name": "Darkvision",
   "source": "Species"
  },
  {
   "name": "Healing Hands",
   "source": "Species"
  },
  {
   "name": "Light Bearer",
   "source": "Species"
  },
  {
   "name": "Celestial Revelation",
   "source": "Species"
  },
  {
   "name": "Fast Hands",
   "source": "Rogue"
  },
  {
   "name": "Second-Story Work",
   "source": "Rogue"
  },
  {
   "name": "Expertise",
   "source": "Rogue"
  },
  {
   "name": "Sneak Attack",
   "source": "Rogue"
  },
  {
   "name": "Thieves’ Cant",
   "source": "Rogue"
  },
  {
   "name": "Weapon Mastery",
   "source": "Rogue"
  },
  {
   "name": "Cunning Action",
   "source": "Rogue"
  },
  {
   "name": "Steady Aim",
   "source": "Rogue"
  }
 ],
 "choices": [
  "Dagger (Nick)",
  "Rapier (Vex)"
 ],
 "feats": [
  "Lucky",
  "Weapon Mastery"
 ],
 "limitedUses": [
  {
   "name": "Healing Hands",
   "max": 1,
   "used": 1,
   "resets": "Long Rest"
  },
  {
   "name": "Celestial Revelation",
   "max": 1,
   "used": 1,
   "resets": "Long Rest"
  },
  {
   "name": "Luck Points",
   "max": 2,
   "used": 2,
   "resets": "Long Rest"
  }
 ],
 "sheetChanged": "2026-12-17T18:38:24.62Z"
}
```

## Session 13 (17. december 2026)

Hele referatet: [[Fælles log/2026-12-17|Session 13]]

- *Partiets status ved sessionens slutning:* Gruppen har **180 guldmønter** i fælleskassen. **Kip** har **brevet til Bela** og **stofresten med sølvdragen**, som han bærer til Pyrax. **Merian** bærer det **meget lange sværd** fra krypten
- *Kampe:* **Kæmpeedderkoppen i den ødelagte sarkofag:** den kom ned fra loftet, da nogen rørte spindet. **Varis'** hjelm tog ham, og han stak **Merian**, som greb ham og holdt ham fast. Edderkoppen bed **Ireena**. **Kip** skød forbi og gemte sig. **Lea** hånede den med **Vicious Mockery**. Ireena ramte med en **smite** og gav den dødsstødet i anden runde
- *Nye fund:* **Sir Lugosis grav:** **Sir Lugosi. Faldt ved slaget ved Berez. Ridder af Sølvdragens Orden.** **Kip** fandt en skjult lem med et **meget langt sværd**. I kisten knogler og en **stofrest med en sølvdrage**
- *Ny viden og regler:* **Merians Divine Sense:** den mærkede noget **himmelsk** der, hvor **Kip** står, og ingen udøde
- *Åbne tråde:* Hvad er det himmelske ved Kip?
- *Åbne tråde:* Fra tidligere: Ireenas rav og Kips skår, hvem der passede Willas sår, grevens støv, den røde væske og Ireenas forbandelse, landsbyboeren tappet for blod, grevens kort, hvem der har knælet ved alteret, stemmen der takkede Lea, Morninglord i mørket, krukkerne mærket E., hvem J. S. er, Igors andre nøgler, kannibalerne i cellerne, hvem der sad i stenstolen, den åbne sarkofag, Petro og Adela, R.R., mølle-genstanden fra kaminhylden, Lungaris hemmelige rum, og hvorfor Ireena virker "bekendt"

Kip løftede hånden mod Leas snørebånd og sagde glimt, og så lyste det med et klart, blåt lys. Ved indgangen holdt stenflagermus vagt, og Kip stod længe og stirrede på dem. Under kisten sad en skuffe med et nøglehul, og blandt grevens nøgler fandt Kip en lille én, der passede. Kip så på stingene og sårene. Kip ville ikke have, at det skulle dø, for det havde ikke gjort dem noget. Kip kravlede rundt på alle fire og fandt en skjult lem. Kip tog den med til Pyrax, og Merian tog sværdet. Kip var så rystet over at se Varis gå amok, at hans bolte ramte muren i stedet for, og han gemte sig i skyggerne.

### Slag i Foundry

- 17.50 · Investigation Check: **13** (1d20 + 2)
- 17.50 · Investigation Check: **12** (1d20 + 2)
- 18.10 · Medicine Check: **4** (1d20 + 2)
- 18.10 · Medicine Check: **11** (1d20 + 2)
- 18.18 · Investigation Check: **6** (1d20 + 2)
- 18.36 · Stealth Check: **24** (1d20 + 5)
- 18.48 · Investigation Check: **20** (1d20 + 2)
- 18.48 · custom roll: **2** (1d4 + 0)
- 19.04 · Kip rolls for Initiative!: **10** (1d20 + 3)
- 19.11 · Charisma Saving Throw: **13** (1d20 + 2)
- 19.21 · Crossbow, Hand - Attack Roll: **11** (1d20 + 5)
- 19.21 · Crossbow, Hand - Attack Roll: **10** (1d20 + 5)
- 19.22 · Stealth Check: **21** (1d20 + 5)
- 19.32 · Crossbow, Hand - Attack Roll: **9** (1d20 + 5)

## Session 12 (10. december 2026)

Hele referatet: [[Fælles log/2026-12-10|Session 12]]

- *Partiets status ved sessionens slutning:* **Kip** faldt i kampen. Lea stabiliserede ham, Merian gav ham **Lay on Hands**, og han drak **healing potionen** fra fællesinventaret. Han slap for varige skader
- *Partiets status ved sessionens slutning:* **Ulvehjelmene** vågnede for både **Ireena** og **Varis** i kampen. **Kip** og **Ireena** fik **Heroic Inspiration** for rollespillet
- *Kampe:* **Seks gennemsigtige skikkelser fra statuerne:** da døren blev åbnet, gled den første ud gennem tremmerne, og der kom en ny for hver runde, **6** i alt. **Kip** gav dødsstødet til de to første med sine snigskud. Den tredje greb **Kip** med et kritisk slag på **26 skade**, og han faldt. **Merian** huggede den ned gennem tremmerne. **Ireenas smite** fældede den fjerde, og hun gav også den femte dødsstødet. Den sjette ramte Ireena to gange, før **Varis** dræbte den med dolken og **Dreadful Strike**
- *Ny viden og regler:* **Ravet:** **Ireenas rav** trækkes mod **Kips ravskår** og bliver varmere, jo nærmere hun kommer ham. Kip mærker intet
- *Åbne tråde:* Hvorfor trækkes Ireenas rav mod Kips skår, og hører de sammen?

Kip rystede kulden af sig ved foden af trappen. Kip tog sit ravskår frem. Kip holdt sit skår ud for at se, om det trak mod hende. Kip mærkede intet, mens Ireenas rav ved halsen trak som en magnet mod hans og blev varmere, jo nærmere hun kom. Der er godt rav, og der er ondt rav, sagde Kip og lagde skåret tilbage i brystlommen. I hallen løftede Ireena og Kip låget på kisten. Kip ville noget andet. Kip gik ned på knæ og skød forbi Merian, og den første skikkelse var væk. Kip sendte sin sidste bolt af sted, og den anden skikkelse forsvandt. Kips vandrestok blev til en klinge i hans hånd, og han stak efter den tredje, uden at ramme. Kip faldt. Så huggede hun skikkelsen ned gennem tremmerne og lagde en hånd på Kip. Kip gled ind i skyggen ved en stolpe og blev der. Kip drak healing potionen fra fællesposen, og de tog et kort hvil ved den åbne dør.

### Det sagde Kip

Udvalgt fra optagelsen, kortet af og rettet for hørefejl.

- Jeg rystede kulden af mig. Jeg blev hurtigt forpustet, men jeg kom også hurtigt til mig selv igen.
- Måske har din familie arkiveret ravet fra greven, ligesom jeg arkiverer det her.
- Jeg prøver at holde mit rav ud og se, om det trækker hen imod Ireena.
- Hold jer lidt fra dørene, eller husk på, at der stadig er udøde bag dem.
- Kunne vi finde en anden måde at befri dem på end at slå dem ihjel? Så længe de er derinde, er de harmløse. Jeg synes, vi skulle vente med at opsøge flere problemer. Begynder vi at angribe dem nu, befrier de sig selv og angriber os.
- Lad os prøve at undersøge døren.
- Jeg trækker min armbrøst. Kan jeg skyde den herfra?
- Jeg går ned på knæ, og så skyder jeg.
- Jeg pakker min armbrøst væk. Jeg kan ikke bruge den mere.
- Jeg bruger min Heroic Inspiration.
- Jeg har rejst mig op, går 10 fod hen til stolpen, læner mig op ad den og går i defensiven.
- Jeg fortsætter med at gemme mig og dukke mig.

### Slag i Foundry

- 17.12 · Constitution Saving Throw: **17** (1d20 + 1)
- 17.12 · Constitution Saving Throw: **20** (1d20 + 1)
- 17.46 · Perception Check: **16** (1d20 + 2)
- 17.52 · Perception Check: **10** (1d20 + 2)
- 17.54 · Kip rolls for Initiative!: **12** (1d20 + 3)
- 18.01 · Crossbow, Hand - Attack Roll: **25** (1d20 + 5)
- 18.01 · Crossbow, Hand - Damage: **10** (2d6 + 3)
- 18.01 · Sneak Attack - Damage: **18** (4d6 + 0)
- 18.12 · Crossbow, Hand - Attack Roll (Advantage): **16** (2d20kh1 + 5)
- 18.12 · Crossbow, Hand - Damage: **7** (1d6 + 3)
- 18.12 · Sneak Attack - Damage: **9** (2d6 + 0)
- 18.21 · Rapier - Attack Roll: **9** (1d20 + 5)
- 18.21 · Rapier - Attack Roll: **6** (1d20 + 5)
- 18.22 · Wisdom Saving Throw: **6** (1d20 + 2)
- 18.23 · Wisdom Saving Throw: **10** (1d20 + 2)
- 18.23 · Constitution Saving Throw: **20** (1d20 + 1)
- 18.44 · Stealth Check: **16** (1d20 + 5)
- 18.55 · Stealth Check: **24** (1d20 + 5)
- 18.58 · Slag: **9** (2d4 + 4)
- 19.07 · Hit Dice - Healing: **12** (2d8 + 2)

## Session 11 (3. december 2026)

Hele referatet: [[Fælles log/2026-12-03|Session 11]]

- *Partiets status ved sessionens slutning:* **Kip** faldt **to gange** i kampen. Han fejlede ét **death save** og klarede ét, og Varis gav ham et **goodberry**. Efter kampen helede Lea ham, så han er vågen igen
- *Partiets status ved sessionens slutning:* **Merian** bærer **sølvamuletten**, **Kip grevens nøgler** og **Lea** den **sorte kappe**
- *Kampe:* **Greven:** han tog form af tågen, greb og bed **Merian**, som kom ned på **1 HP**. Varis angreb ham aldrig og helede. Lea helede og gav Merian en **ånd**, så hun teleporterede ud af grebet. Greven bed **Kip** to gange, og Kip faldt. Merian gav dødsstødet med **smite** og et kritisk hug på **27 skade**. Greven blev til **støv**
- *Nye fund:* **Fangekælderen: jernlågen** smækkede bag dem, og Kip dirkede den op. **Celler** med et **skelet** og **blod** med slæbespor
- *Nye fund:* **Cellen med pigen: Willa**, med én **rød sko**. Kip gav hende den anden
- *Ny viden og regler:* **Ravskåret:** greven lugtede noget af sit eget på **Kip**
- *Åbne tråde:* Hvorfor kunne greven lugte ravskåret på Kip?

Kip vejede en løs sten i hånden og lod den gå ned ad trappen. Kip satte sig på hug og rørte ved trinene. Kip ville have faklen med. Kip tog sit værktøj frem og fik låsen til at give sig. Kip så på den og vidste, hvor den anden var. Kip fik cellen op, og lågen gav sig i hængslerne med et klang. Kip rakte hende den røde sko, og hun lagde sine små arme om ham. De satte hende i midten, Kip forrest og de andre i en ring om hende, og gik mod trappen. Greven vendte sig mod Kip, som havde skudt efter ham. Kip var så lille, at han smuttede to gange, før greven fik fat. Så flammede Kip op som en lille sol. I Kips lys skinnede Merians medaljon endnu stærkere, og hendes næste hug gik dybt. Greven trak Kip helt ind til sig og snusede. Kip vidste godt, hvad han mente. Kip blev hvid i ansigtet og lagde sig ned, og hans lys døde. Varis pressede et bær ind mellem Kips læber, mens han hang i grevens greb. Kip tog nøglerne, Lea kappen og Merian sølvamuletten.

### Det sagde Kip

Udvalgt fra optagelsen, kortet af og rettet for hørefejl.

- Trappen ser utrolig stejl ud. Jeg går et trin ned, sætter mig på knæ og rører ved den for at se, om der er noget glat på den.
- Vi kan godt gå ned ad trappen, forsigtigt og en ad gangen. Jeg går først. De andre er nogle tøsedrenge.
- Jeg tager faklen med mig. Den sidder fast.
- Jeg lister langs muren.
- Der er en fange bag denne dør. Husk, hvordan det plejer at gå med de fanger, vi har prøvet at befri før.
- Jeg undersøger døren. Nu lader jeg den være låst op og rører den ikke mere.
- Jeg kan mærke en undead derinde.
- Jeg vil gerne rose din selvkontrol, at du ikke bare går ind og slår alting ihjel.
- Jeg tager imod. Det er sjældent, jeg får et kram.
- Hun har været væk fra sin familie i flere dage. Jeg tror, den største fare er herinde i huset.
- Har vi ikke undersøgt alt hernede endnu?
- Tænker du, at vi skal undersøge ruinen, mens vi har en pige på slæb?
- Jeg vil finde de mest sikre veje op.
- I fremtiden skal vi huske at undersøge, om en dør lukker bag os, før vi går gennem den.
- Jeg ryster for meget. Han er større end noget, jeg nogensinde har set.

### Slag i Foundry

- 17.05 · Dexterity Check: **8** (1d20 + 3)
- 17.10 · Investigation Check: **13** (1d20 + 2)
- 17.15 · Strength Check: **3** (1d20 - 1)
- 17.23 · Stealth Check: **24** (1d20 + 5)
- 17.30 · Sleight of Hand Check: **23** (1d20 + 5)
- 17.30 · Thieves' Tools Check (Advantage): **21** (2d20kh1 + 5)
- 17.31 · Deception Check: **25** (1d20 + 6)
- 17.45 · Thieves' Tools Check (Advantage): **21** (2d20kh1 + 5)
- 17.45 · custom roll: **2** (1d4 + 0)
- 17.59 · Stealth Check: **16** (1d20 + 5)
- 18.02 · Kip rolls for Initiative!: **16** (1d20 + 3)
- 18.12 · Crossbow, Hand - Attack Roll (Advantage): **7** (2d20kh1 + 5)
- 18.37 · Crossbow, Hand - Attack Roll (Advantage): **7** (2d20kh1 + 5)
- 18.52 · Acrobatics Check: **9** (1d20 + 7)
- 19.11 · Death Saving Throw: **6** (1d20)
- 19.11 · custom roll: **5** (1d6 + 0)
- 19.19 · Death Saving Throw: **13** (1d20)

## Session 10 (26. november 2026)

Hele referatet: [[Fælles log/2026-11-26|Session 10]]

- *Partiets status ved sessionens slutning:* **Kip** bærer **ravskåret** fra kisten. Han fejlede et **Charisma-save**, da han rørte det
- *Nye fund:* **Skatkammeret:** bag en **hemmelig dør**. En **kiste** med en giftnål, som Kip afværgede, en **stol** vendt mod lænkerne og et **vaskefad** med vand og blod
- *Åbne tråde:* Hvad gør ravskåret ved Kip?

Kip så ind i det og så kun sig selv. Kip var lidt beskidt, og med fingrene tegnede han en smiley midt på det rene glas. Lea og Kip fandt en hemmelig dør i studereværelset. I en skjult del af rummet stod en kiste, og Kip fandt giftnålen i låsen, før den fandt nogen af dem. Kip rørte ravet først. Det rystede Lea og Kip. Kip hørte sin egen stemme blive blød og alt for pæn, og han ville ikke løfte hånden mod hende.

### Slag i Foundry

- 17.49 · Investigation Check: **14** (1d20 + 2)
- 18.03 · Perception Check: **4** (1d20 + 2)
- 18.14 · Investigation Check: **9** (1d20 + 2)
- 18.16 · Investigation Check: **22** (1d20 + 2)
- 18.22 · Charisma Saving Throw: **8** (1d20 + 2)
- 18.23 · Sleight of Hand Check: **7** (1d20 + 5)
- 18.24 · Deception Check: **8** (1d20 + 6)
- 18.38 · Charisma Saving Throw: **11** (1d20 + 2)
- 18.39 · custom roll: **75** (1d100 + 0)
- 18.48 · Kip rolls for Initiative! (Disadvantage): **10** (2d20kl1 + 3)
- 19.01 · Sleight of Hand Check (Advantage): **22** (2d20kh1 + 5)

## Session 9 (19. november 2026)

Hele referatet: [[Fælles log/2026-11-19|Session 9]]

- *Ny viden og regler:* **Forkerte forsøg:** statuens hoved drejer sig, og ilden i fyrfadene dør. Til sidst nåede **Kips lys på Leas spyd** kun en **armslængde**

Kip foreslog, at de gik og kom tilbage, når den var faldet til ro. Kip lånte nøglerne af Ireena og låste døren. Kip gik ind langsomt og opmærksomt og lagde hænderne på det ene dragehoved. Kip opdagede, at fliserne kunne drejes, og gik hen mod dem. Kun det blå skær fra Kips lys på Leas spyd var tilbage, og det nåede ikke længere end en armslængde, før røgen åd det. Lea fandt nøglerne hos Kip, men døren havde intet nøglehul. Hun og Kip gik ordene i bogen igennem, ét efter ét, og blev enige om, at svaret måtte være stjernerne.

### Det sagde Kip

Udvalgt fra optagelsen, kortet af og rettet for hørefejl.

- Man kan da heller ikke lade jer være alene et øjeblik. Så snart man undersøger noget andet, laver I ballade.
- Jeg vil undersøge øjnene på dragerne. Der må være en knap.
- Skal vi komme videre? Det er et sted, der ikke er godt for os. Okay, så bliver vi her og tager en Long Rest.

### Slag i Foundry

- 17.28 · Investigation Check: **7** (1d20 + 2)
- 17.34 · Investigation Check: **8** (1d20 + 2)
- 17.36 · Kip rolls for Initiative!: **20** (1d20 + 3)
- 17.37 · Constitution Saving Throw: **13** (1d20 + 1)
- 17.45 · Investigation Check: **10** (1d20 + 2)
- 17.46 · Constitution Saving Throw: **7** (1d20 + 1)
- 18.07 · Constitution Saving Throw: **14** (1d20 + 1)
- 18.17 · Constitution Check: **20** (1d20 + 1)
- 18.30 · Constitution Check: **11** (1d20 + 1)
- 18.44 · Constitution Check: **7** (1d20 + 1)
- 18.51 · Constitution Check: **8** (1d20 + 1)
- 18.57 · Constitution Check: **4** (1d20 + 1)
- 19.02 · Constitution Check: **13** (1d20 + 1)
- 19.10 · Constitution Check: **9** (1d20 + 1)
- 19.22 · Healing Hands - Damage: **7** (2d4 + 0)

## Session 8 (12. november 2026)

Hele referatet: [[Fælles log/2026-11-12|Session 8]]

- *Partiets status ved sessionens slutning (cliffhanger midt i kamp):* **Varis** bærer **rebstigen** og en lille **pose med fine instrumenter** til Pyrax. **Kip** har en **dolk** og en **lille pigesko** fra faldgruben
- *Nye fund:* **Faldgruben i gangen:** Kip faldt i og fandt **knogler af en dværg**, en **dolk** og en **lille pigesko** med en flettet uldsnor. Skoen har ikke ligget der længe

Wild Faith hvilede en time på afsatsen, mens Kip holdt vagt. Kip trykkede på dem. Kulden kom ind under døren og fra siderne, og med sit mørkesyn kunne Kip se, at vejen gik nedad på den anden side. Kip gjorde ikke. Kip blev stille og sagde en bøn. Kip rakte hende sværdet igen, og hun tabte det med det samme. Kip lagde lys på Leas spyd, og et lyseblåt skær fyldte rummet. Kip så på det friske blod. Da Kip vinkede til den, løftede den den ene frie hånd og prøvede at vinke tilbage.

### Det sagde Kip

Udvalgt fra optagelsen, kortet af og rettet for hørefejl.

- Jeg holder vagt. Jeg synes, du skal sove.
- Jeg tager hunden med ned.
- Jeg kigger bebrejdende på døren og tager en kniv frem. Døren er lavet af træ, så jeg pakker kniven væk igen.
- Jeg vil ned og finde noget solidt, en høtyv eller sådan noget. Spyddet er ikke solidt nok til det, jeg har tænkt mig.
- Jeg kommer op med høtyven og siger, at nu skal jeg nok få brækket den dør op.
- Ireena, kan du flytte dig lidt, så jeg kan se alle tegnene? Jeg skal lige tænke. Jeg trykker på stjerne og fuldmåne.
- Den dør skal vi ikke ind ad. Lad os gå videre. Der er koldt på den anden side, så det er sikkert ikke sundt for os.
- Som professionel eventyrer giver jeg mig til at undersøge knoglerne.
- Jeg bliver lidt trist og beder en bøn for ham her.
- Der er kun en enkelt sko og skeletter hernede, så det må kun være skoen, der faldt ned. Jeg tager den lille pigesko med op. Den er garanteret vigtig.
- Det var totalt min vilje at falde herned.
- Jeg kaster lidt lys til dig. Så rækker jeg ned efter sværdet og giver Merian det igen. Det passer bedre i din hånd end nede på gulvet.
- Jeg tror ikke, at den, der mistede blodet, lever mere. Jeg prøver at vinke til skabningen.
- Jeg tror faktisk, det er farligt.

### Slag i Foundry

- 17.26 · Stealth Check: **24** (1d20 + 5)
- 17.27 · Investigation Check: **19** (1d20 + 2)
- 17.44 · Acrobatics Check: **11** (1d20 + 7)
- 17.51 · Investigation Check: **3** (1d20 + 2)
- 18.11 · Investigation Check: **7** (1d20 + 2)
- 18.14 · Investigation Check: **17** (1d20 + 2)
- 18.20 · Investigation Check: **21** (1d20 + 2)
- 18.26 · Deception Check: **17** (1d20 + 6)
- 18.30 · Wisdom Saving Throw: **15** (1d20 + 2)
- 19.05 · Medicine Check: **5** (1d20 + 2)
- 19.05 · Medicine Check: **21** (1d20 + 2)
- 19.24 · Kip rolls for Initiative!: **9** (1d20 + 3)

## Session 7 (5. november 2026)

Hele referatet: [[Fælles log/2026-11-05|Session 7]]

- *Partiets status ved sessionens slutning:* **Kips dolk** ligger for enden af muren ved graven, hvor den landede, da han kastede den
- *Nye fund:* **Nordcellen:** Kip kastede **Light** og fandt en **løs sten** i gulvet. Under den lå **3 SP** og en **halvsløv dolk**. En time i de andre celler gav ikke mere

Kip kastede lys i nordcellen og fandt en løs sten i gulvet.

### Slag i Foundry

- 17.28 · Kip rolls for Initiative!: **21** (1d20 + 3)
- 17.37 · Investigation Check: **22** (1d20 + 2)
- 17.55 · Sleight of Hand Check: **12** (1d20 + 5)
- 18.12 · Crossbow, Hand - Attack Roll: **16** (1d20 + 5)
- 18.12 · Crossbow, Hand - Damage: **8** (1d6 + 3)
- 18.30 · Rapier - Attack Roll: **21** (1d20 + 5)
- 18.30 · Rapier - Damage: **7** (1d8 + 4)
- 18.31 · Dagger - Attack Roll: **12** (1d20 + 5)
- 18.32 · Dagger - Damage: **5** (1d4 + 3)
- 18.46 · Crossbow, Hand - Attack Roll: **13** (1d20 + 5)
- 18.46 · Crossbow, Hand - Attack Roll: **24** (1d20 + 5)
- 18.46 · Crossbow, Hand - Damage: **4** (1d6 + 3)
- 18.46 · Sneak Attack - Damage: **6** (1d6 + 0)
- 18.58 · Crossbow, Hand - Attack Roll: **24** (1d20 + 5)
- 18.58 · Crossbow, Hand - Damage: **6** (1d6 + 3)
- 18.58 · Sneak Attack - Damage: **6** (1d6 + 0)
- 18.59 · Dagger - Attack Roll: **17** (1d20 + 5)
- 18.59 · Dagger - Damage: **7** (1d4 + 3)
- 19.13 · Crossbow, Hand - Attack Roll: **16** (1d20 + 5)
- 19.13 · Crossbow, Hand - Damage: **8** (1d6 + 3)
- 19.29 · Deception Check: **26** (1d20 + 6)

## Session 6 (29. oktober 2026)

Hele referatet: [[Fælles log/2026-10-29|Session 6]]

### Det sagde Kip

Udvalgt fra optagelsen, kortet af og rettet for hørefejl.

- Jeg foreslår, at vi går en tur gennem skoven og forlader stien.
- Jeg undersøger, om døren er låst, og om der er fælder på den.
- Det kan være, at skatten er derinde. Guld og andre spændende ting.
- Lad os gøre det demokratisk. Hvem stemmer for, at døren skal forblive låst?
- Stop lige. Jeg vil godt kigge på de trapper. De ser meget ældre ud end det, vi står i.
- Mit hår er i forvejen rimelig hvidt, så ingen kan se, at jeg har fået noget ekstra gråt.
- Jeg går ind i rummet og kaster Light, og så lyser mit ansigt også op.
- Må jeg godt tage hovedpuden med? Jeg har nok ikke plads til den, så jeg lader den ligge.
- Jeg foreslår, at jeg går ned til sidst. Jeg fik nogle ret ubehagelige følelser, da jeg gik ud på trappen.
- Jeg går stille og roligt og kigger mere op på loftet end ned på gulvet.
- Pælene må være noget religiøst. Måske vil nogen beskytte sig mod ondskab med dem.
- Jeg er nervøs, så jeg spiser en af rationerne. Nu er der kun 9.
- Jeg drikker lidt af vinen, mens jeg går ned mod døren.

## Session 5 (22. oktober 2026)

Hele referatet: [[Fælles log/2026-10-22|Session 5]]

- *Kampe:* **Boris, vampyrbarnet:** Merian fejlede sit første death save (slog 3). Boris gik efter Kip, greb ham, men Kip slap fri. Lea vækkede Merian. **Varis dræbte Boris.**
- *Kampe:* **Margret, specteren:** Barnepigens lig rejste sig som specter, da Ireena og Pyrax sagde en bøn for hendes sjæl. Varis fejlede et Wisdom-save forårsage at hjelmen og angreb Kip, men forbandelsen ophørte for denne gang, da Margaret blev nedkæmpet.

Det nye legetøj var mere interessant, og han kastede sig over Kip, greb fat i ham med små kolde hænder. Kip vred sig fri. Den næste dør bar en stank, så tung, at Kip og Merian måtte kaste op. Varis og Kip gjorde resten. Hjelmen havde fundet sin vej ind, og han gik mod Kip i stedet for mod specteren.

## Session 4 (24. september 2026)

Hele referatet: [[Fælles log/2026-09-24|Session 4]]

Varis ville videre op, men Kip holdt igen: etage for etage. Kip så sig om og sagde det, de alle tænkte: støvet lå tykt overalt, men maden nedenunder var frisk. Kip trådte tilbage og lukkede døren. Kip dirkede den op.

### Slag i Foundry

- 18.06 · Perception Check: **3** (1d20 + 2)
- 18.15 · Acrobatics Check: **17** (1d20 + 7)
- 18.22 · Perception Check: **22** (1d20 + 2)
- 18.22 · Charisma Saving Throw: **11** (1d20 + 2)
- 18.23 · Charisma Saving Throw: **15** (1d20 + 2)
- 18.39 · Investigation Check: **10** (1d20 + 2)
- 18.56 · Kip rolls for Initiative!: **17** (1d20 + 3)
- 19.03 · Crossbow, Hand - Attack Roll: **12** (1d20 + 5)
- 19.16 · Crossbow, Hand - Attack Roll: **11** (1d20 + 5)

## Session 3 (17. september 2026)

Hele referatet: [[Fælles log/2026-09-17|Session 3]]

- *Partiets status ved sessionens slutning:* Kip gik ned til 0 HP under kamp mod en animated armor, men blev healet tilbage til bevidsthed af Ireena (Lay on Hands, 5 HP)
- *Partiets status ved sessionens slutning:* Ireena blev også såret (5 skade fra rustningen), men fik 4 HP tilbage fra Kips Healing Hands-evne (Aasimar-arv)

Kip nærmede sig — og den rejste sig. Men rustningen slog igen: Kip faldt, bevidstløs. Det var Kip, der endte kampen — et sidste slag fik rustningen til at synke sammen til intet, og et greatsword lå tilbage, hvor den havde stået.

### Slag i Foundry

- 17.12 · Investigation Check: **9** (1d20 + 2)
- 17.16 · Investigation Check: **8** (1d20 + 2)
- 17.32 · Investigation Check (Advantage): **6** (2d20kh1 + 2)
- 18.16 · Investigation Check: **14** (1d20 + 2)
- 18.19 · Investigation Check: **10** (1d20 + 2)
- 18.42 · Investigation Check: **6** (1d20 + 2)
- 18.45 · Stealth Check: **18** (1d20 + 5)
- 18.54 · Investigation Check: **10** (1d20 + 2)
- 19.02 · Intelligence Check: **1** (1d20 + 0)
- 19.04 · Investigation Check: **7** (1d20 + 2)
- 19.12 · Kip rolls for Initiative!: **6** (1d20 + 3)
- 19.27 · Constitution Saving Throw: **14** (1d20 + 1)
- 19.33 · Rapier - Attack Roll: **12** (1d20 + 5)
- 19.33 · Rapier - Attack Roll: **22** (1d20 + 5)
- 19.35 · Rapier - Damage: **8** (1d8 + 3)
- 19.35 · Sneak Attack - Damage: **4** (1d6 + 0)
- 19.35 · Dagger - Attack Roll: **19** (1d20 + 5)
- 19.35 · Dagger - Damage: **7** (1d4 + 3)
- 19.38 · custom roll: **4** (2d4 + 0)
- 19.41 · Wisdom Saving Throw: **16** (1d20 + 2)

## Session 2 (10. september 2026)

Hele referatet: [[Fælles log/2026-09-10|Session 2]]

- *Bekræftede fund i herregården:* I en garderobe var der en stok, hvis håndtag var formet som et ravnekranium, og havde en skjult knap som indeholdt en kårde graveret "R.R" — taget af Kip

Kip, som altid nysgerrig efter det, andre ikke lagde mærke til, fandt en garderobe med et håndtag formet som et ravnekranium — endnu et ekko af den samme fugl, der havde iagttaget dem på vejen dage forinden. Kip spiste også. Og et sted i det hele lagde Kip mærke til noget, der fik ham til at stoppe: øjnene i portrætterne fulgte ham, uanset hvor han bevægede sig.

### Slag i Foundry

- 17.07 · Wisdom Saving Throw: **12** (1d20 + 2)
- 17.11 · Perception Check: **6** (1d20 + 2)
- 18.22 · Investigation Check: **13** (1d20 + 2)
- 18.31 · Investigation Check (Advantage): **18** (2d20kh1 + 2)
- 18.59 · Deception Check: **24** (1d20 + 6)

## Session 1 (3. september 2026)

Hele referatet: [[Fælles log/2026-09-01|Session 1]]

Tilbage ved kroen havde Kip gennemsøgt Lungaris vogn af ren rutine og fundet velbrugt rejseudstyr — beviset på en mand, der havde kørt denne vej mange gange før. Varis og Kip løb først.

### Slag i Foundry

- 16.58 · Deception Check: **18** (1d20 + 6)
- 17.04 · Investigation Check: **20** (1d20 + 2)
- 17.40 · Sleight of Hand Check: **9** (1d20 + 5)
- 18.49 · Wisdom Saving Throw: **21** (1d20 + 2)
- 18.51 · Slag: **13** (1d20)
- 18.52 · Constitution Saving Throw: **5** (1d20 + 1)
- 18.54 · Kip rolls for Initiative!: **17** (1d20 + 3)
- 19.21 · Stealth Check: **10** (1d20 + 5)
- 19.21 · Stealth Check: **8** (1d20 + 5)

## Session 0 (27. august 2026)

Hele referatet: [[Fælles log/2026-08-27|Session 0]]

- Kip · Aasimar Rogue · Venlig, kåbeklædt, meget beskidt, ligner en professionel tigger. Kan ikke lide rotter eller natflyvende ting. Tager gerne nattevagter. Læser ofte i en bog. Guldfarvede øjne
- Og så var der Kip — beskidt, kåbeklædt, med øjne der glimtede guld i det forkerte lys til at være helt halfling. En tigger, ville man tro, indtil man så, hvor sjældent noget slap forbi ham ubemærket. Han tog nattevagterne uden at blive bedt om det og læste, når ingen andre var vågne til at spørge hvorfor.
- Sådan, seks fremmede der endnu ikke var venner, nåede de frem til en kro. Værten, York, mødte dem i døren med en bemærkning om, hvor trætte de så ud — ikke uvenligt, blot sandt. Kip lod sit guld glimte tidligt; fem sølv for natten, to for mad og drikke, ingen forhandling nødvendig.

### Slag i Foundry

- 17.00 · Acrobatics Check: **21** (1d20 + 7)
- 17.10 · Acrobatics Check: **20** (1d20 + 7)
- 18.58 · Insight Check: **13** (1d20 + 4)
- 19.26 · Insight Check: **16** (1d20 + 4)
