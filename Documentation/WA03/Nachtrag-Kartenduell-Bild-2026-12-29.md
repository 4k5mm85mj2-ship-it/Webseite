# Kartenduell – aktualisierte Webseitenillustration

29. Dezember 2026. Nur Entwicklungsrepository `4k5mm85mj2-ship-it/Webseite`.

## Umsetzung

Das neu bereitgestellte Bildschirmfoto `IMG_2471.png` ersetzt die ältere Spielansicht innerhalb der bestehenden Werbeillustration. Titel „Kartenduell“, Leitsatz „Spielen für alle.“, Landschaft, Kartensymbole und Bildproportionen orientieren sich an der vorhandenen Gestaltung. Das neue Motiv zeigt beide offenen Karokarten (Zehn und Acht), den Kartenstapel darunter, die Angaben 27/25 Karten sowie die aktuellen Bedienelemente einschließlich des Menüs unten rechts. Keine neuen App-Funktionen oder Regeln ergänzt.

Lokale WebP-Datei: `assets/games/kartenduell-werbeillustration-2026-12-29.webp`, 1536 × 1024 Pixel, 75.754 Byte. Neuer Dateiname verhindert die erneute Anzeige des alten Bilds aus dem Browser-Cache. Alte Illustrationen bleiben für die Historie erhalten. Einsatzstelle: bestehende Kartenduell-Spielvorstellung auf `apps/mitgemischt/index.html`.

## Konsistenz und Bestandsschutz

Die am 26. Dezember übernommenen Bezeichnungen „Kartenduell“ und „Stechen“ waren bereits korrekt hinterlegt. Erneut geprüft: Spielnamenliste der allgemeinen Startseite, Spieltitel, Beschreibung des Gleichstands, Personenanzahl in den häufigen Fragen sowie alle weiteren Live-HTML-Dateien. Kein alter sichtbarer Spielname „Krieg“ und keine abweichende Schreibweise „Karten Duell“ in den sieben Live-Seiten. Historische Berichte und interne technische Klassennamen werden nicht umbenannt.

Quellvergleich mit Ausgangscommit `f109f8e0290078101530222d46e45bcd64a1c692`: sämtliche Texte, alle fünf Spiele, TestFlight-Link, Dokumaro-Entwicklungshinweis, Navigation, Kontakt, Impressum, Datenschutz, Logos, Styles und Skripte bleiben erhalten. Inhaltlich geändert wurde nur die Bildreferenz der Kartenduell-Vorstellung. Nach dem vorgeschriebenen Versionsskript ändern die sieben HTML-Dateien zusätzlich ihre internen Cache-Adressen. Keine neue Abhängigkeit oder zusätzliche Funktion.

## Gezielte Prüfung

- 16 Browserdarstellungen: 320/390/768/1280 CSS-Pixel × 100/200 % Schrift × hell/dunkel. In allen Fällen kein horizontaler Dokumentüberlauf; berechnete Farbmodi und 16/32-Pixel-Grundschrift bestätigt.
- Neue Illustration mit vollständigem Motiv und `object-fit:contain`, ohne Verzerrung oder Beschneidung. In der mobilen Vorschau erfolgreich mit 1536 × 1024 Pixeln geladen und visuell kontrolliert.
- Vorhandene dekorative Kennzeichnung bleibt erhalten: leerer Alternativtext, `aria-hidden` am Bildbereich, kein zusätzlicher Fokusstopp. Die Spielinformationen sind als zugänglicher Text vorhanden.
- Kartenduell-Beschreibung mit Enter geöffnet; Fokus auf Summary, sichtbare 3-Pixel-Fokusmarkierung. Browser-Zugänglichkeitsbaum verwendet „Kartenduell“ und „Stechen“.
- Kein praktischer VoiceOver-/NVDA-/JAWS-Test behauptet. Keine neue Farbe, Animation oder Bedienfunktion; keine Formular- oder App-Regression erforderlich.

## Bereitstellung

Ausschließlich bestehende GitHub-Pages-Entwicklungsbereitstellung aus `Webseite/main`. Vorschaukennzeichnung und Noindex bleiben erhalten. Seitenversion: `a1894edd4cc3`.

https://4k5mm85mj2-ship-it.github.io/Webseite/apps/mitgemischt/?v=a1894edd4cc3#spiele

Produktivstand vor Beginn: `358926b65fada1e029743adec1a48b733da3eff3`. Produktivrepository nur lesend geprüft; nach der Entwicklungsbereitstellung erneut kontrollieren. Keine Änderung an Produktivseite, Domain, iOS-Anwendung oder Supportdiensten. Keine zusätzlichen externen Kosten.
