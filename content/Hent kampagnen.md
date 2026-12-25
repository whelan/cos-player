---
title: Hent kampagnen
---

# Hent kampagnen

Alt på denne portal ligger også som almindelige tekstfiler i et offentligt GitHub-repo: **[github.com/whelan/cos-player](https://github.com/whelan/cos-player)**. Det er praktisk, hvis du vil have kampagnen på din egen computer, læse den i Obsidian eller give den til en AI, så du kan stille spørgsmål til det, gruppen har oplevet.

Det hele er til alle spillere. Du kræver ingen konto for at læse eller hente det.

---

## Hvor ligger hvad

Kun mappen `content/` er interessant. Resten af repoet er koden, der bygger hjemmesiden.

| Fil eller mappe | Hvad det er |
|---|---|
| `content/Fælles log/` | Et referat pr. spilaften, navngivet efter datoen (fx `2026-11-12.md`) |
| `content/Karakterer/` | En side pr. karakter med ark, items, spells, slag og det, referaterne siger om den |
| `content/Personer.md` | Dem I kender ved navn, og det I ved om dem |
| `content/Steder og ord.md` | Byer, steder, ord og ting I er stødt på |
| `content/handouts/` | De breve og dokumenter, I har fundet ved bordet |
| `content/House Rules.md` | Husreglerne |

---

## Tre måder at bruge det på

### 1. Læs direkte på GitHub

Åbn [mappen content](https://github.com/whelan/cos-player/tree/main/content) i browseren. GitHub viser filerne pænt formateret, også på telefonen.

### 2. Få besked, når der kommer nyt

Efter hver spilaften bliver referatet og opslagssiderne opdateret. Vil du vide det med det samme, har du to muligheder:

- **RSS:** læg `https://github.com/whelan/cos-player/commits/main.atom` ind i din RSS-læser.
- **GitHub-konto:** tryk **Watch** øverst på repoet, så får du en mail.

### 3. Hav din egen kopi

Har du git installeret, henter du det hele første gang med:

```
git clone https://github.com/whelan/cos-player
```

Før hver spilaften henter du det nyeste med:

```
cd cos-player
git pull
```

Uden git kan du bruge den grønne knap **Code → Download ZIP** på GitHub. Så henter du bare en ny ZIP, når du vil være opdateret.

**Obsidian:** åbn mappen `content/` som en vault. Links mellem siderne virker, og du kan lægge dine egne noter ved siden af.

**AI:** giv Claude, ChatGPT eller en anden AI mappen `content/` (eller linket til repoet) og spørg løs, fx *"Hvem har vi mødt i Vallaki, og hvad lovede vi dem?"*. AI'en kender kun det, der står i filerne, så det er gruppens egen viden og intet mere.

---

Det, der kun er til dig, får du direkte fra DM'en. Det ligger aldrig her.
