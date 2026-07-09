# LLM Wiki — Schema & Arbeitsanweisungen

Dieses Repository ist ein **LLM Wiki** nach dem Pattern von Andrej Karpathy
(`llm-wiki.md`). Es ist ein *kompoundierendes* Second Brain: Wissen wird einmal
synthetisiert und bleibt aktuell, statt bei jeder Frage neu aus den Rohquellen
abgeleitet zu werden.

Diese Datei ist die **Schema-Schicht**. Sie sagt dir (dem LLM), wie das Wiki
aufgebaut ist und wie du damit arbeitest. Lies sie zu Beginn jeder Sitzung.

---

## Drei Schichten

1. **`raw/`** — Rohquellen. **Unveränderlich.** Artikel, Notizen, Briefs, Daten,
   Bilder. Nichts hier wird umgeschrieben; es ist die kuratierte Faktenbasis.
2. **`wiki/`** — Vom LLM erzeugte Markdown-Seiten. Zusammenfassungen, Entitäten,
   Konzepte, Synthese. Hier passiert die Verdichtung.
3. **`CLAUDE.md`** (diese Datei) — Struktur, Konventionen, Workflows.

---

## Ordnerstruktur

```
llm-wiki/
├── raw/                 # Unveränderliche Rohquellen
├── wiki/
│   ├── index.md         # Katalog aller Wiki-Seiten mit 1-Zeilen-Zusammenfassung
│   ├── log.md           # Append-only Chronik aller Operationen
│   ├── overview.md      # High-Level-Synthese des gesamten Wissensstands
│   ├── entities/        # Personen, Organisationen, Orte, Produkte
│   ├── concepts/        # Abstrakte Ideen, Themen, Methoden
│   └── summaries/       # Eine Zusammenfassungsseite pro Rohquelle
└── CLAUDE.md            # Diese Datei
```

---

## Drei Operationen

### 1. Ingest (Quelle aufnehmen)
Wenn eine neue Datei in `raw/` landet:
1. Lies die Quelle vollständig.
2. Lege `wiki/summaries/<quellen-slug>.md` an (Kernaussagen, wörtliche Zitate mit
   Belegstelle, offene Fragen).
3. Extrahiere **Entitäten** → `wiki/entities/` und **Konzepte** → `wiki/concepts/`.
   Existiert die Seite schon, ergänze sie statt sie zu duplizieren.
4. Setze **Cross-Links** zwischen allen berührten Seiten (siehe Link-Regeln).
5. Trage die Seite in `wiki/index.md` ein.
6. Ergänze `wiki/overview.md`, wenn sich der Gesamtstand ändert.
7. Schreibe eine Zeile nach `wiki/log.md`.

### 2. Query (Frage beantworten)
1. Suche relevante Wiki-Seiten (nicht die Rohquellen zuerst).
2. Synthetisiere die Antwort, verlinke auf die genutzten Seiten.
3. Wenn die Antwort wertvoll und wiederverwendbar ist: mache sie zu einer neuen
   Wiki-Seite (meist in `concepts/`) und verlinke sie.

### 3. Lint (Gesundheitscheck)
Prüfe das Wiki auf:
- **Widersprüche** — zwei Seiten behaupten Gegenteiliges.
- **Veraltete Aussagen** — durch neuere Quellen überholt.
- **Waisenseiten** — Seiten ohne eingehende Links.
- **Fehlende Cross-Links** — Seiten, die sich erwähnen, aber nicht verlinken.
Melde Funde, ändere aber Rohquellen nie.

---

## Link-Regeln

- Verlinke mit **relativen Markdown-Links**: `[Lena Brandt](../entities/lena-brandt.md)`.
- Jede Wiki-Seite endet mit einem Abschnitt **`## Verwandte Seiten`**.
- Jede `summary`-Seite verlinkt zurück auf ihre Rohquelle in `raw/`.
- Dateinamen: klein, kebab-case, ASCII-Slug (`meridian-gmbh.md`).
- Rohquellen: Präfix mit ISO-Datum (`2026-06-12_kickoff-notizen.md`).

## Frontmatter-Konvention

Jede Datei (raw und wiki) beginnt mit YAML-Frontmatter:

```yaml
---
id: kurz-eindeutiger-slug
title: Menschlicher Titel
type: raw | summary | entity | concept | overview
date: 2026-06-12
tags: [projekt-nordlicht, meridian]
---
```

## Prinzipien

- Das Wiki ist ein **persistentes, kompoundierendes Artefakt** — nicht wegwerfen.
- Der Mensch entscheidet, *welche* Fragen zählen. Das LLM entscheidet, *wie* die
  Antwort organisiert wird.
- Lieber wenige, dichte, gut verlinkte Seiten als viele dünne.
