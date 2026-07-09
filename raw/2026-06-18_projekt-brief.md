---
id: projekt-brief
title: Projekt-Brief — Projekt Nordlicht
type: raw
date: 2026-06-18
tags: [projekt-nordlicht, meridian, brief]
---

# Projekt-Brief — Projekt Nordlicht

**Auftraggeber:** Meridian GmbH · **Verantwortlich intern:** Lena Brandt
**Status:** freigegeben am 18.06.2026

## Ziel
Ein kompoundierendes **LLM-Wiki** aufbauen, das das interne Wissen der
**Meridian GmbH** synthetisiert und aktuell hält. Grundlage ist das
LLM-Wiki-Pattern (siehe Recherche-Quellen).

## Scope (Phase 1)
- **Ingest-Pipeline** für Markdown-, PDF- und Notiz-Quellen (Umsetzung: Tobias Kern).
- Drei-Schichten-Struktur: `raw/` (unveränderlich) → `wiki/` (Synthese) → Schema.
- Erste 20 Rohquellen kuratiert durch Lena Brandt.

## Nicht im Scope
- Feingranulare Zugriffsrechte (Phase 2).
- Bild-Embeddings (offene Frage aus dem Kickoff, noch ungeklärt).

## Erfolgskriterium
Eine Testfrage („Was weiß Meridian über Thema X?") wird korrekt und mit
Quellen-Links aus dem Wiki beantwortet — ohne die Rohquellen erneut komplett
durchzulesen.

---

## Verwandte Quellen
- [Kickoff-Notizen — Projekt Nordlicht](2026-06-12_kickoff-notizen.md) — Ursprung dieses Briefs
- [Recherche-Quellen — LLM-Wiki-Pattern](2026-06-25_recherche-quellen.md) — methodische Grundlage
