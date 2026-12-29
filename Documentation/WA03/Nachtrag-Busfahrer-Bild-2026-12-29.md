# Busfahrer – Werbeillustration vom 29. Dezember 2026

## Umfang

Nur das Entwicklungsrepository `4k5mm85mj2-ship-it/Webseite`. Ausgangsstand: `9b9acd5c6bbc973007d586252635319b9f3345b4`.

Die bisherige Inline-SVG-Pyramide im vorhandenen Busfahrer-Eintrag wurde durch eine Werbeillustration im Stil der übrigen vier Spielbilder ersetzt. Grundlage sind die beiden vom Auftraggeber bereitgestellten aktuellen App-Ansichten: Vorhersage mit Höher/Tiefer und Kartenpyramide. Beide werden in vollständigen iPhone-Darstellungen nebeneinander aufgegriffen. Titel: Busfahrer. Leitsatz: Spielen für alle. Keine Bus-, Verkehrs- oder Alkoholmotive.

Die Illustration ist eine mit KI gestaltete Produktgrafik auf Grundlage der bereitgestellten Ansichten; sie ist keine unveränderte Bildschirmaufnahme. Der vorhandene allgemeine KI-Hinweis bleibt erhalten.

## Geänderte Dateien

- `assets/games/busfahrer-werbeillustration-2026-12-29.webp`: neues Motiv, 1536 × 1024 Pixel, Seitenverhältnis 3:2, 119.222 Bytes.
- `apps/mitgemischt/index.html`: nur die Grafik des vorhandenen Busfahrer-Eintrags ersetzt; vorhandene Bildklassen wiederverwendet.
- `index.html`, `apps/dokumaro/index.html`, `support.html`, `motivation.html`, `impressum.html`, `datenschutz.html`: ausschließlich interne Navigationsversionen durch `node scripts/version-styles.mjs` aktualisiert.
- Dieser Prüfbericht.

Neue Inhaltsversion: `162f37e40f2c`. CSS und JavaScript bleiben unverändert. Keine zusätzlichen Abhängigkeiten oder Dienste.

## Gezielte Prüfung

- Visuelle Kontrolle der erzeugten Illustration: beide Spielphasen erkennbar, vier Vorhersagekarten, Pyramide aus zehn Karten in vier Reihen (1–2–3–4), vier Handkarten, beide Geräte und Titel vollständig im Motiv.
- 16 Browserfälle: Ansichtsbreiten 320, 390, 768 und 1280 Pixel, jeweils 100 und 200 Prozent Schrift sowie erzwungenes helles und dunkles Erscheinungsbild in temporären lokalen Prüfseiten. Alle bestanden: Bild geladen (1536 × 1024), `object-fit: contain`, Bild innerhalb der verfügbaren Breite, kein horizontaler Seitenüberlauf, aufklappbare Beschreibung per Eingabetaste erreichbar.
- Fokus in beiden Erscheinungsbildern sichtbar: 3 Pixel, dunkelblau beziehungsweise weiß.
- Bild wie bei den übrigen Spielvorstellungen dekorativ eingebunden: `alt=""`, umgebendes `aria-hidden="true"`, keine zusätzlichen Fokusstopps. Name, Personenzahl, Spielziel und Phasen bleiben im zugänglichen HTML-Text verfügbar. Der Browser-Zugänglichkeitsbaum zeigt Busfahrer als aufklappbares Bedienelement und die geöffnete Beschreibung.
- Keine neuen Text- oder Bedienelementfarben; bestehende Kontraste bleiben unverändert. Die Illustration vermittelt keine Information, die ausschließlich im Bild verfügbar ist.
- Kein praktischer VoiceOver-, NVDA- oder JAWS-Gerätetest in dieser Umgebung; die Prüfung des Zugänglichkeitsbaums ersetzt diesen nicht.

## Bestandsschutz und Bereitstellung

Quellvergleich mit dem Ausgangsstand: alle bestehenden Texte, fünf Spiele, übrigen vier Spielillustrationen, TestFlight-Link (`https://testflight.apple.com/join/URaHnfM7`), Dokumaro, Motivation, Kontaktformular, Rechtstexte, Logos, CSS und JavaScript unverändert. Außer dem Bildtausch nur automatisch aktualisierte Navigationsversionen. Vorschaukennzeichnung und `noindex,nofollow` auf allen sieben Seiten erhalten.

Das Produktivrepository wird nicht beschrieben. Referenz vor der Änderung: `358926b65fada1e029743adec1a48b733da3eff3`, Baum `deea061eb9749dafcad96231b3c4969376315669`. Dieser Stand wird nach der Testbereitstellung erneut verglichen. Keine Änderungen an Domain, DNS, HTTPS, Supportskripten oder iOS-Anwendungen.

Testadresse nach erfolgreicher GitHub-Pages-Bereitstellung:

https://4k5mm85mj2-ship-it.github.io/Webseite/apps/mitgemischt/?v=162f37e40f2c#busfahrer

Die endgültige fachliche und praktische Abnahme erfolgt durch den Auftraggeber.
