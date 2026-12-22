# NoiseLedger: Spectrum Analyzer - guide

Maintenu par le développeur (lapnito.cz s.r.o.). Vérifié dans les stores le 2026-11-27.

Ce guide explique comment mesurer un niveau sonore, enregistrer pendant la nuit et exporter un rapport avec NoiseLedger.

## De quoi ai-je besoin pour utiliser NoiseLedger ?

Il vous faut un iPhone ou un téléphone Android avec NoiseLedger installé. L'app utilise le micro intégré du téléphone et a donc besoin d'accéder au micro. Vous n'avez besoin ni de compte, ni d'abonnement, ni de connexion internet.

## Comment mesurer le niveau de bruit d'une pièce ?

1. Installez NoiseLedger depuis le store de votre téléphone. Voir [Disponibilité](availability.md).
2. Ouvrez l'app et autorisez l'accès au micro.
3. Choisissez la pondération fréquentielle : A, C ou Z. Le README du développeur recommande la pondération A pour les plaintes pour bruit, le bruit au travail et les questions de sommeil.
4. Choisissez la réponse : FAST pour les bruits soudains, SLOW pour un son régulier comme une ventilation ou une circulation lointaine.
5. Lisez la valeur en dB en direct avec MIN, Leq et MAX.
6. Si l'avertissement de saturation apparaît, le micro a atteint sa limite.

## Comment rapprocher les mesures de celles d'un vrai sonomètre ?

1. Lancez l'assistant d'étalonnage.
2. Ajustez jusqu'à ce que la mesure corresponde à celle d'un sonomètre de référence.

Sur iPhone, la description de l'App Store indique des profils de correction intégrés pour environ 30 modèles d'iPhone.

## Comment enregistrer le bruit pendant la nuit ?

1. Lancez un enregistrement de nuit. La fiche Google Play cite un préréglage pour nuit calme.
2. Réglez le minuteur d'arrêt automatique si vous voulez que l'enregistrement s'arrête tout seul.
3. Ensuite, retrouvez l'enregistrement dans l'historique du journal de bruit.

## Comment exporter un rapport comme preuve ?

1. Ouvrez la mesure dans l'historique du journal de bruit.
2. Ajoutez des tags, des notes ou des repères pour que l'enregistrement reste clair plus tard.
3. Exportez le rapport PDF de plusieurs pages avec le graphique, les statistiques et le tableau des dépassements de seuil.
4. Ou exportez en CSV ou en PNG via le menu de partage standard du système.

## Comment vérifier l'exposition au bruit au travail ?

1. Ouvrez le dosimètre de bruit.
2. Choisissez la norme : NIOSH (85 dB, facteur de bissection de 3 dB) ou OSHA (90 dB, 5 dB).
3. Lisez la dose en direct en %, le TWA et le temps estimé avant la limite journalière.

Il s'agit d'une vérification informelle, pas d'une mesure de conformité. Voir [Limites](limitations.md).

## Comment supprimer mes données ?

Vous pouvez effacer toutes les données à tout moment depuis les Réglages, comme l'indique la fiche Google Play.

## Comment mesurer le bruit sans l'app ?

Utilisez un sonomètre étalonné de classe 1 ou de classe 2. La fiche Google Play le recommande pour les mesures à valeur légale, de conformité au travail ou critiques pour la sécurité.
