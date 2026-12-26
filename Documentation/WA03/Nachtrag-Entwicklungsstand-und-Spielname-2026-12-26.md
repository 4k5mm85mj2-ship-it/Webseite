# Redaktioneller Nachtrag: Dokumaro und Kartenduell

26. Dezember 2026. Nur Entwicklungsrepository `4k5mm85mj2-ship-it/Webseite`.

## Auftrag und Umsetzung

Auf ausdrücklichen Auftrag wird der aktuelle Entwicklungsstand von Dokumaro wieder kenntlich gemacht. Diese neue Entscheidung ersetzt für den Hinweis die frühere Vorgabe, innerhalb der Produktdarstellung keine Entwicklungshinweise zu verwenden. Die übrigen Produkttexte und Funktionsvorstellungen bleiben erhalten.

In der App-Übersicht steht „Dokumaro befindet sich derzeit in Entwicklung.“ Im Einstieg der Dokumaro-Produktseite folgt der vorhandenen Funktionsverknüpfung dieser zugängliche Absatz:

> Dokumaro befindet sich derzeit in Entwicklung. Damit die App einfach und möglichst barrierefrei zu bedienen ist, braucht es im Hintergrund viele durchdachte Lösungen und sorgfältige Tests – dafür nehmen wir uns die nötige Zeit.

Bei Mitgemischt heißt das bisher als „Krieg“ bezeichnete Spiel jetzt „Kartenduell“. Gleichstand wird als „Stechen“ beschrieben. Aktualisiert sind die Spielnamenliste der Startseite, die Spielvorstellung und die Personenanzahl in den häufigen Fragen. Die bestehende Illustration trägt ebenfalls den Titel „Kartenduell“ und wird als lokale WebP-Datei `assets/games/kartenduell-werbeillustration.webp` eingebunden (1536 × 1024 Pixel, 67.742 Byte). Gestalterisch wurde nur der große Spieltitel angepasst; das Motiv bleibt im bisherigen Stil. Die alte Bilddatei bleibt für die Historie erhalten und wird von den Live-Seiten nicht mehr referenziert. Keine Änderung von Regeln oder Spielerzahlen.

## Geprüfte Mitgemischt-Projektquellen

Read-only: `mit-gemischt`, Zweig `feat/wa32-release-kandidat`, geprüfter Commit `b74ed7dc3dc327b4f6f77851609ba3604ca7c593`.

- [Fachentscheidung WA32 / Issue 36](https://github.com/4k5mm85mj2-ship-it/mit-gemischt/issues/36): bestätigter Name „Kartenduell“, bei Gleichstand „Stechen“; keine Regeländerung.
- [WA32-Status](https://github.com/4k5mm85mj2-ship-it/mit-gemischt/blob/b74ed7dc3dc327b4f6f77851609ba3604ca7c593/Documentation/WORK_ORDERS/WA32/STATUS.md): Umbenennung in sichtbaren und hörbaren App-Texten; technische Werte bleiben erhalten.
- [GameKind.swift](https://github.com/4k5mm85mj2-ship-it/mit-gemischt/blob/b74ed7dc3dc327b4f6f77851609ba3604ca7c593/Mitgemischt/GameKind.swift): Spieltitel „Kartenduell“, zwei Personen.
- [GameRules.swift](https://github.com/4k5mm85mj2-ship-it/mit-gemischt/blob/b74ed7dc3dc327b4f6f77851609ba3604ca7c593/Mitgemischt/GameRules.swift): „Stechen bei Gleichstand“.

Der geprüfte WA32-Zweig belegt die beauftragte Bezeichnung, keine bereits erfolgte öffentliche Veröffentlichung der neuen App-Version. Kein Eingriff in das App-Repository, seine Vorgänge, CI-Prozesse oder laufenden Arbeiten.

## Gezielte Prüfung

- Alle sieben Live-HTML-Dateien auf den alten sichtbaren Spielnamen geprüft: keine verbleibende Nennung. Historische Prüfberichte werden nicht umgeschrieben.
- Fünf Mitgemischt-Spiele und neun Dokumaro-Funktionsbereiche erhalten. Der öffentliche TestFlight-Link `https://testflight.apple.com/join/URaHnfM7` bleibt exakt erhalten. Die Dokumaro-Seite bekommt weder Termin noch Download- oder TestFlight-Verknüpfung.
- 48 Chromium-Darstellungen: Startseite, Dokumaro und Mitgemischt × 320/390/768/1280 CSS-Pixel × 100/200 % Schrift × hell/dunkel; ausklappbare Inhalte geöffnet. Überall `scrollWidth == clientWidth`, Farbdarstellung sowie 16/32-Pixel-Grundschrift verifiziert. Kein Überlauf der relevanten Inhalte. Bei 320 Pixeln und 200 % liegt ein bereits vorhandener, leerer und als dekorativ ausgeblendeter Soundbalken außerhalb der Seitenbreite; er erzeugt keine horizontale Dokumentnavigation und wurde nicht geändert.
- Die neue Kartenduell-Illustration wird mit `object-fit:contain` vollständig dargestellt und wurde in der mobilen Vorschau geladen und visuell kontrolliert. Der dekorative Bildbereich erzeugt keine zusätzliche Ansage oder Fokusposition.
- Kartenduell lässt sich weiterhin mit Enter öffnen. Fokus auf Summary, sichtbare 3-Pixel-Fokusmarkierung; Beschreibung verwendet „Stechen“. Der Dokumaro-Hinweis erscheint als normaler Text im Browser-Zugänglichkeitsbaum.
- Keine neuen Farbpaare: Entwicklungshinweis im Einstieg weiß auf Dunkelblau (15,16:1), Überblickshinweis in vorhandener neutraler Textfarbe auf Weiß (7,17:1). Keine CSS-Änderung.
- Kein praktischer VoiceOver-/JAWS-/NVDA-Test behauptet. Browser-Zugänglichkeitsprüfung ersetzt diesen nicht.

## Bestandsschutz und Bereitstellung

Ausgangscommit Entwicklung: `3fb8c34dbc0173af5bb80836097d3fb554c06b99`. Inhaltlich geändert: `index.html`, `apps/dokumaro/index.html`, `apps/mitgemischt/index.html`; neue Kartenduell-WebP-Datei und dieser Nachtrag. Die übrigen vier HTML-Dateien ändern nur die mit `node scripts/version-styles.mjs` aktualisierten Cache-Adressen. Styles, Skripte, Kontaktformular, Rechtstexte, Motivation, Logos und alle übrigen Illustrationen bleiben erhalten. Keine zusätzlichen Abhängigkeiten oder externen Kosten.

Produktivstand vor Beginn: `358926b65fada1e029743adec1a48b733da3eff3` (Tree `deea061eb9749dafcad96231b3c4969376315669`). Produktivrepository nur lesend geprüft; keine produktive Übertragung, Domain- oder Supportänderung. Nach erfolgreicher Entwicklungsbereitstellung erfolgt eine weitere lesende Kontrolle des Produktionsstands.

Seitenversion: `614975254127`. Bereitstellung ausschließlich über den bestehenden GitHub-Pages-Prozess für `Webseite/main`:

- https://4k5mm85mj2-ship-it.github.io/Webseite/?v=614975254127
- https://4k5mm85mj2-ship-it.github.io/Webseite/apps/dokumaro/?v=614975254127
- https://4k5mm85mj2-ship-it.github.io/Webseite/apps/mitgemischt/?v=614975254127
