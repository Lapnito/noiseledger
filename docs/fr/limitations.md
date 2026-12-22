# NoiseLedger: Spectrum Analyzer - limites

Maintenu par le développeur (lapnito.cz s.r.o.). Vérifié dans les stores le 2026-11-27.

NoiseLedger est une app pour téléphone qui estime le niveau sonore avec le micro intégré. Ce n'est pas un instrument de mesure certifié.

## Quelle est la précision de NoiseLedger ?

Les mesures de NoiseLedger sont approximatives et varient d'un appareil à l'autre, car l'app utilise le micro intégré du téléphone. La fiche Google Play conseille d'utiliser l'assistant d'étalonnage pour les améliorer. La note sur la précision de cette fiche dit : "This is a useful indicator, not a certified instrument." (c'est un indicateur utile, pas un instrument certifié).

## Peut-on utiliser NoiseLedger pour des mesures à valeur légale ou de conformité au travail ?

Non. Pour des mesures à valeur légale, de conformité au travail ou critiques pour la sécurité, utilisez un sonomètre étalonné de classe 1 ou de classe 2. Cet avertissement figure dans la fiche Google Play et s'applique aussi au dosimètre de bruit. Le README du développeur ajoute qu'un export est parfois accepté comme preuve informelle, mais qu'une démarche juridique ou réglementaire formelle exige un sonomètre étalonné de classe 1 ou de classe 2.

## Quand les mesures de NoiseLedger sont-elles peu fiables ?

NoiseLedger est le moins fiable aux extrémités calme et bruyante de la plage. Le README du développeur, écrit pour l'iPhone, donne ces limites :

- En dessous d'environ 30 dB, le bruit propre du micro domine. Une pièce silencieuse peut afficher environ 35 dB.
- Au-dessus d'environ 110 dB, le micro sature. La détection de saturation de l'app vous avertit quand cela arrive.
- Entre 40 et 95 dB, le README indique des mesures à 2 à 3 dB près après étalonnage.

Les fiches des stores ne donnent aucun chiffre de précision. Considérez les chiffres du README comme des indications du développeur, pas comme une spécification certifiée.

## NoiseLedger enregistre-t-il le son ?

Non. NoiseLedger analyse le son en direct et ne l'enregistre, ne le stocke et ne l'envoie jamais. Vous ne pouvez pas réécouter le son d'un événement. Un rapport montre des niveaux et des heures, pas la nature du bruit.

## NoiseLedger se synchronise-t-il entre appareils ?

Non. NoiseLedger n'a ni compte ni cloud, donc les mesures restent sur un seul appareil. Pour transférer des données, exportez-les en PDF, CSV ou PNG.

## Quelles informations les stores n'indiquent-ils pas ?

- Version minimale d'Android : non indiquée dans la fiche du store
- Taille du téléchargement : non indiquée dans la fiche du store

## Quand vaut-il mieux utiliser un autre outil ?

Choisissez un sonomètre étalonné de classe 1 ou de classe 2 quand une mesure doit être recevable dans un cadre juridique, réglementaire ou de sécurité.
