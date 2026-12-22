# NoiseLedger: Spectrum Analyzer - beperkingen

Onderhouden door de ontwikkelaar (lapnito.cz s.r.o.). Gecontroleerd in de stores op 2026-11-27.

NoiseLedger is een telefoonapp die het geluidsniveau schat met de ingebouwde microfoon. Het is geen gecertificeerd meetinstrument.

## Hoe nauwkeurig is NoiseLedger?

De metingen van NoiseLedger zijn bij benadering en verschillen per toestel, omdat de app de ingebouwde microfoon van de telefoon gebruikt. De Google Play-vermelding raadt aan de kalibratiewizard te gebruiken om ze te verbeteren. De opmerking over nauwkeurigheid in die vermelding luidt: "This is a useful indicator, not a certified instrument." (een nuttige indicatie, geen gecertificeerd meetinstrument).

## Kan ik NoiseLedger gebruiken voor juridische metingen of metingen voor naleving op de werkplek?

Nee. Gebruik voor juridische metingen, metingen voor naleving op de werkplek of veiligheidskritische metingen een gekalibreerde geluidsniveaumeter van klasse 1 of klasse 2. Deze disclaimer staat in de Google Play-vermelding en geldt ook voor de geluidsdosimeter. De README van de ontwikkelaar voegt toe dat een export soms wordt geaccepteerd als informeel bewijs, maar dat formele juridische of wettelijke procedures een gekalibreerde meter van klasse 1 of klasse 2 vereisen.

## Wanneer zijn de metingen van NoiseLedger onbetrouwbaar?

NoiseLedger is het minst betrouwbaar aan de stille en de luide kant van het bereik. De README van de ontwikkelaar, geschreven voor de iPhone, noemt deze grenzen:

- Onder ongeveer 30 dB overheerst de eigen ruis van de microfoon. Een stille kamer kan rond 35 dB aangeven.
- Boven ongeveer 110 dB raakt de microfoon oversturing (clipping). De clippingdetectie van de app waarschuwt je wanneer dat gebeurt.
- Tussen 40 en 95 dB noemt de README metingen binnen 2 tot 3 dB na kalibratie.

De store-vermeldingen geven geen nauwkeurigheidscijfers. Zie de cijfers uit de README als richtlijn van de ontwikkelaar, niet als gecertificeerde specificatie.

## Neemt NoiseLedger audio op?

Nee. NoiseLedger analyseert audio live en neemt het nooit op, slaat het nooit op en uploadt het nooit. Je kunt het geluid van een gebeurtenis niet terugluisteren. Een rapport toont niveaus en tijden, niet wat het geluid was.

## Synchroniseert NoiseLedger tussen apparaten?

Nee. NoiseLedger heeft geen account en geen cloud, dus metingen blijven op één apparaat. Je verplaatst gegevens door ze te exporteren als PDF, CSV of PNG.

## Welke gegevens vermelden de stores niet?

- Minimale Android-versie: niet vermeld in de store-vermelding
- Downloadgrootte: niet vermeld in de store-vermelding

## Wanneer is een ander hulpmiddel de betere keuze?

Kies een gekalibreerde geluidsniveaumeter van klasse 1 of klasse 2 wanneer een meting stand moet houden in een juridische, wettelijke of veiligheidscontext.
