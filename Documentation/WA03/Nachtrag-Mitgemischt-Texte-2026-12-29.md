# Mitgemischt – Status- und Busfahrer-Texte

Stand: 29. Dezember 2026. Nur Entwicklungsrepository `4k5mm85mj2-ship-it/Webseite`. Ausgangsstand: `a87a3d3a3aca804d91e086075baa5d6ebc0ee0cb`.

## Änderungen

- `apps/mitgemischt/index.html`: Entwicklungsvermerk bei Busfahrer entfernt. Spielbeschreibung, Personenzahl, Illustration und Bedienung entsprechen weiterhin dem bestehenden Gestaltungsmuster. Der allgemeine Status lautet jetzt: „Mitgemischt steht kurz vor der Veröffentlichung. Wir setzen noch die letzten Feinheiten um und optimieren Bedienung und Spielerlebnis.“ Der öffentliche Testzugang wird ausdrücklich als weiterhin verfügbar beschrieben; derselbe TestFlight-Link bleibt bestehen.
- `index.html`: denselben Veröffentlichungsstand in der Mitgemischt-App-Vorstellung ergänzt, einschließlich Hinweis auf den weiterhin verfügbaren öffentlichen Testzugang.
- `apps/dokumaro/index.html`, `support.html`, `motivation.html`, `impressum.html`, `datenschutz.html`: ausschließlich interne Navigationsversionen durch `node scripts/version-styles.mjs` aktualisiert.
- Dieser Bericht.

Neue Inhaltsversion: `0c6641cdf977`. Keine Änderungen an Stylesheets, JavaScript, Grafiken, Formularen, App-Repositories, Supportskripten oder Hostingkonfiguration.

## Gezielte Prüfung

Quellvergleich mit dem Ausgangsstand: genau vier redaktionelle Änderungen (Busfahrer-Vermerk, Mitgemischt-Status, Testzugang-Hinweis und App-Übersicht), zusätzlich automatische Navigationsversionen. Die übrigen Inhalte einschließlich Dokumaro, Motivation, Rechtstexten und Kontaktformular bleiben erhalten. Alle fünf Spiele und fünf Spielillustrationen sind weiterhin vorhanden. TestFlight ist genau einmal und unverändert unter `https://testflight.apple.com/join/URaHnfM7` auf der Mitgemischt-Seite verlinkt. Vorschaukennzeichnung und Suchmaschinen-Ausschluss bleiben bestehen.

Sechs Browserfälle für Startseite und Mitgemischt: je 320 Pixel bei 200 Prozent Schrift im hellen und dunklen Erscheinungsbild sowie 1280 Pixel bei normaler Schrift. Alle bestanden: neue Texte vollständig im verfügbaren Bereich, kein horizontaler Seitenüberlauf. Busfahrer lässt sich weiterhin per Eingabetaste öffnen, Fokusmarkierung 3 Pixel. Der Browser-Zugänglichkeitsbaum enthält die neuen Texte und keinen Entwicklungsvermerk mehr bei Busfahrer. Keine neuen interaktiven Elemente oder Farben.

Ein praktischer VoiceOver-/NVDA-Gerätetest wurde in dieser Umgebung nicht durchgeführt. Der bestehende Aufbau für Screenreader bleibt unverändert.

## Trennung von Produktion und Vorschau

Das Produktivrepository wird nicht beschrieben. Referenz vor der Änderung: `358926b65fada1e029743adec1a48b733da3eff3`, Baum `deea061eb9749dafcad96231b3c4969376315669`. Dieser Stand wird nach der Testbereitstellung erneut verglichen. Keine produktive Synchronisierung oder Domainänderung.

GitHub-Pages-Testseite nach erfolgreicher Bereitstellung:

https://4k5mm85mj2-ship-it.github.io/Webseite/apps/mitgemischt/?v=0c6641cdf977

App-Übersicht:

https://4k5mm85mj2-ship-it.github.io/Webseite/?v=0c6641cdf977#apps
