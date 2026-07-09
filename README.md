# 🧠 LLM Wiki — Second Brain

Ein frisches, kompoundierendes Wissens-Repository nach dem **LLM-Wiki-Pattern von
Andrej Karpathy** ([Gist](https://gist.github.com/442a6bf555914893e9891c11519de94f)).

Statt Wissen bei jeder Frage neu aus Rohquellen abzuleiten (klassisches RAG),
pflegt ein LLM hier ein **lebendes Wiki**: Synthese passiert einmal und bleibt
aktuell. Wissen *kompoundiert*.

## Idee in einem Satz

> Du kuratierst Quellen und stellst Fragen. Das LLM baut und pflegt das Wiki.

## Drei Schichten

| Schicht | Ordner | Rolle |
|---|---|---|
| **Raw Sources** | [`raw/`](raw/) | Unveränderliche Rohquellen (Notizen, Briefs, Daten) |
| **Wiki** | [`wiki/`](wiki/) | Vom LLM erzeugte Synthese (Summaries, Entitäten, Konzepte) |
| **Schema** | [`CLAUDE.md`](CLAUDE.md) | Struktur, Konventionen, Workflows |

## Drei Operationen

- **Ingest** — Neue Quelle in `raw/` → LLM liest, extrahiert, verlinkt, indexiert.
- **Query** — Frage → LLM synthetisiert aus dem Wiki; gute Antworten werden neue Seiten.
- **Lint** — Gesundheitscheck: Widersprüche, veraltete Aussagen, Waisenseiten.

## Loslegen

1. Öffne dieses Repo mit einem Coding-Agenten (z. B. Claude Code), der `CLAUDE.md` liest.
2. Wirf Quellen in [`raw/`](raw/) — hier liegen schon **drei verknüpfte Dummy-Quellen**
   zum Ausprobieren.
3. Sag dem Agenten: *„Ingest die Dateien in raw/"* und beobachte, wie sich `wiki/` füllt.
4. Danach: *„Was weißt du über Projekt Nordlicht?"* → Query.

## Struktur

```
llm-wiki/
├── raw/     ← 3 Dummy-Quellen, die sich gegenseitig referenzieren
├── wiki/    ← noch frisch: Gerüst wartet auf den ersten Ingest
└── CLAUDE.md
```

> Das Wiki ist bewusst **leer** — es soll sich beim ersten Ingest aus den
> Rohquellen füllen. Das ist der Punkt.
