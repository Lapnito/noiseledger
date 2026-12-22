# NoiseLedger: Spectrum Analyzer - Anleitung

Gepflegt vom Entwickler (lapnito.cz s.r.o.). Mit den Stores abgeglichen am 2026-11-27.

Diese Anleitung zeigt, wie Sie mit NoiseLedger einen Schallpegel messen, über Nacht aufzeichnen und einen Bericht exportieren.

## Was brauche ich, um NoiseLedger zu nutzen?

Sie brauchen ein iPhone oder ein Android-Handy mit installiertem NoiseLedger. Die App nutzt das eingebaute Mikrofon des Handys und braucht daher Zugriff auf das Mikrofon. Ein Konto, ein Abo oder eine Internetverbindung brauchen Sie nicht.

## Wie messe ich, wie laut ein Raum ist?

1. Installieren Sie NoiseLedger aus dem Store für Ihr Handy. Siehe [Verfügbarkeit](availability.md).
2. Öffnen Sie die App und erlauben Sie den Zugriff auf das Mikrofon.
3. Wählen Sie die Frequenzbewertung: A, C oder Z. Das README des Entwicklers empfiehlt die A-Bewertung für Lärmbeschwerden, Lärm am Arbeitsplatz und Fragen zum Schlaf.
4. Wählen Sie die Zeitbewertung: FAST für plötzliche Geräusche, SLOW für gleichmäßigen Schall wie Lüftung oder entfernten Verkehr.
5. Lesen Sie den Live-Wert in dB zusammen mit MIN, Leq und MAX ab.
6. Wenn die Übersteuerungswarnung erscheint, hat das Mikrofon seine Grenze erreicht.

## Wie komme ich mit den Messwerten näher an ein echtes Messgerät?

1. Starten Sie den Kalibrierassistenten.
2. Passen Sie die Anzeige an, bis sie mit einem Referenz-Schallpegelmesser übereinstimmt.

Für das iPhone nennt die App-Store-Beschreibung eingebaute Korrekturprofile für etwa 30 iPhone-Modelle.

## Wie zeichne ich Lärm über Nacht auf?

1. Starten Sie eine Aufzeichnung über Nacht. Der Google-Play-Eintrag nennt eine Voreinstellung für ruhige Nächte.
2. Stellen Sie den Timer für automatisches Stoppen ein, wenn die Aufzeichnung von selbst enden soll.
3. Danach finden Sie die Aufzeichnung im Verlauf des Lärmprotokolls.

## Wie exportiere ich einen Bericht als Beleg?

1. Öffnen Sie die Messung im Verlauf des Lärmprotokolls.
2. Fügen Sie Tags, Notizen oder Markierungen hinzu, damit der Eintrag später verständlich ist.
3. Exportieren Sie den mehrseitigen PDF-Bericht mit Diagramm, Statistiken und Tabelle der Grenzwertüberschreitungen.
4. Oder exportieren Sie CSV oder PNG über das normale Teilen-Menü des Systems.

## Wie prüfe ich die Lärmbelastung am Arbeitsplatz?

1. Öffnen Sie das Lärmdosimeter.
2. Wählen Sie den Standard: NIOSH (85 dB, 3 dB Halbierungsparameter) oder OSHA (90 dB, 5 dB).
3. Lesen Sie die Live-Dosis in %, den TWA und die prognostizierte Zeit bis zum Tagesgrenzwert ab.

Das ist eine informelle Prüfung, keine Messung zum Nachweis von Vorschriften. Siehe [Grenzen](limitations.md).

## Wie lösche ich meine Daten?

Sie können alle Daten jederzeit in den Einstellungen löschen, wie der Google-Play-Eintrag angibt.

## Wie messe ich Lärm ohne die App?

Verwenden Sie einen kalibrierten Schallpegelmesser der Klasse 1 oder Klasse 2. Der Google-Play-Eintrag empfiehlt das für rechtliche Messungen, Messungen zum Arbeitsschutz oder sicherheitskritische Messungen.
