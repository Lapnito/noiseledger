# NoiseLedger: Spectrum Analyzer - Grenzen

Gepflegt vom Entwickler (lapnito.cz s.r.o.). Mit den Stores abgeglichen am 2026-11-27.

NoiseLedger ist eine Handy-App, die den Schallpegel mit dem eingebauten Mikrofon schätzt. Sie ist kein zertifiziertes Messgerät.

## Wie genau ist NoiseLedger?

Die Messwerte von NoiseLedger sind ungefähr und unterscheiden sich von Gerät zu Gerät, weil die App das eingebaute Mikrofon des Handys nutzt. Der Google-Play-Eintrag rät, sie mit dem Kalibrierassistenten zu verbessern. Der Hinweis zur Genauigkeit in diesem Eintrag lautet: "This is a useful indicator, not a certified instrument." (ein nützlicher Anhaltspunkt, kein zertifiziertes Messgerät).

## Kann ich NoiseLedger für rechtliche Messungen oder für den Arbeitsschutz verwenden?

Nein. Für rechtliche Messungen, Messungen zum Arbeitsschutz oder sicherheitskritische Messungen verwenden Sie einen kalibrierten Schallpegelmesser der Klasse 1 oder Klasse 2. Dieser Hinweis steht im Google-Play-Eintrag und gilt auch für das Lärmdosimeter. Das README des Entwicklers ergänzt, dass ein Export manchmal als informeller Beleg akzeptiert wird, für formale rechtliche oder behördliche Verfahren aber ein kalibriertes Messgerät der Klasse 1 oder Klasse 2 nötig ist.

## Wann sind die Messwerte von NoiseLedger unzuverlässig?

NoiseLedger ist am leisen und am lauten Ende des Bereichs am wenigsten zuverlässig. Das README des Entwicklers, geschrieben für das iPhone, nennt diese Grenzen:

- Unter etwa 30 dB überwiegt das Eigenrauschen des Mikrofons. Ein stiller Raum kann etwa 35 dB anzeigen.
- Über etwa 110 dB übersteuert das Mikrofon. Die Übersteuerungserkennung der App warnt, wenn das passiert.
- Zwischen 40 und 95 dB nennt das README nach der Kalibrierung Messwerte mit einer Abweichung von 2 bis 3 dB.

Die Store-Einträge nennen keine Genauigkeitsangaben. Verstehen Sie die Zahlen aus dem README als Richtwerte des Entwicklers, nicht als zertifizierte Spezifikation.

## Nimmt NoiseLedger Audio auf?

Nein. NoiseLedger analysiert Audio live und nimmt es nie auf, speichert es nie und lädt es nie hoch. Den Klang eines Ereignisses können Sie nicht wieder abspielen. Ein Bericht zeigt Pegel und Uhrzeiten, nicht, was der Lärm war.

## Synchronisiert NoiseLedger zwischen Geräten?

Nein. NoiseLedger hat kein Konto und keine Cloud, die Messungen bleiben also auf einem Gerät. Daten übertragen Sie per Export als PDF, CSV oder PNG.

## Welche Angaben fehlen in den Stores?

- Mindestversion Android: im Store-Eintrag nicht angegeben
- Downloadgröße: im Store-Eintrag nicht angegeben

## Wann ist ein anderes Werkzeug die bessere Wahl?

Wählen Sie einen kalibrierten Schallpegelmesser der Klasse 1 oder Klasse 2, wenn eine Messung in einem rechtlichen, behördlichen oder sicherheitsrelevanten Rahmen Bestand haben muss.
