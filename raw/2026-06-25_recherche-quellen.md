---
id: recherche-quellen
title: Recherche-Quellen — LLM-Wiki-Pattern
type: raw
date: 2026-06-25
tags: [projekt-nordlicht, methode, recherche]
---

# Recherche-Quellen — LLM-Wiki-Pattern

**Zusammengestellt von:** Tobias Kern · **Für:** Projekt Nordlicht

## Kernidee (Karpathy, LLM Wiki)
Statt bei jeder Frage per RAG neu aus Rohquellen abzuleiten, pflegt ein LLM ein
**lebendes Wiki**. Synthese passiert einmal und bleibt aktuell → Wissen
*kompoundiert*.

## Drei Schichten
1. **Raw Sources** — unveränderliche, kuratierte Dokumente.
2. **Wiki** — LLM-generierte Markdown-Seiten (Summaries, Entitäten, Konzepte).
3. **Schema** — Konfig-Dokument (z. B. `CLAUDE.md`) mit Struktur & Konventionen.

## Drei Operationen
- **Ingest** — Quelle aufnehmen, extrahieren, verlinken, indexieren.
- **Query** — aus dem Wiki synthetisieren; gute Antworten werden neue Seiten.
- **Lint** — Widersprüche, veraltete Aussagen, Waisenseiten aufspüren.

## Relevanz für uns
Deckt sich exakt mit Beschluss 1 aus dem Kickoff. Empfehlung: **Ingest-Pipeline**
als erster Meilenstein (bestätigt im Brief).

## Referenz
- Andrej Karpathy, „LLM Wiki" (Gist, 04.04.2026):
  https://gist.github.com/442a6bf555914893e9891c11519de94f

---

## Verwandte Quellen
- [Kickoff-Notizen — Projekt Nordlicht](2026-06-12_kickoff-notizen.md) — Beschluss 1 (LLM-Wiki statt RAG)
- [Projekt-Brief — Projekt Nordlicht](2026-06-18_projekt-brief.md) — übernimmt diese Methode als Grundlage
