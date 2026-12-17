<p align="center"><img src="docs/banniere.png" alt="Pile" width="860"></p>

<p align="center"><a href="README.md">English</a> · <b>Français</b></p>

# Pile

**Ce que ta batterie fait vraiment, mesuré à la seconde.**

Android affiche un pourcentage et un éclair. Il ne dit ni combien de watts entrent dans la batterie, ni si le chargeur a décroché en route, ni ce que la batterie contient encore après des années. Pile mesure tout cela en continu et le montre en clair.

| | |
|---|---|
| Plateforme | Android 8 et plus, téléphone et tablette · Windows 10 et plus récent · Linux avec Python 3 (Steam Deck en mode Bureau) |
| Prix | itch.io : un seul paiement pour la version complète · Google Play (bientôt) : démo gratuite, un seul achat débloque la version complète |
| Réseau | Android : aucune autorisation Internet. Sur ordinateur : rien n'est envoyé. Rien ne sort de l'appareil |
| Langue | Français et anglais (suit la langue de l'appareil, réglable dans l'appli) |
| État | **Disponible sur [itch.io](https://blancroc.itch.io/pile)** · Google Play bientôt |

## Ce que fait Pile

- **Les watts réels.** La puissance qui entre vraiment dans la batterie, pas celle écrite sur le chargeur.
- **Les coupures de charge.** Branché ne veut pas dire chargé : un faux contact, et la batterie se vide alors que l'éclair reste affiché. Pile le voit en trente secondes et prévient.
- **Le test de chargeur.** Deux minutes de mesure, un verdict clair, et le classement de tes chargeurs et de tes câbles.
- **Chercher le bon angle.** Pour une prise qui a du jeu : les watts en très grand et une note qui monte avec la puissance pendant que tu bouges le câble.
- **La vraie capacité.** Chaque charge sert de mesure : l'énergie entrée, rapportée aux points gagnés, donne ce que la batterie contient aujourd'hui.
- **La consommation par appli.** L'énergie dépensée par chaque appli sur 24 heures, 3 jours ou 7 jours.
- **Les alertes.** Assez chargée, à rebrancher, trop chaude, charge lente, chargeur qui ne charge plus, fuite en veille.
- **L'automatisation.** Pile signale chaque événement aux applis d'automatisation. Exemple : couper une prise connectée quand la charge atteint 80 %.

<p align="center"><img src="docs/onglets.jpg" alt="Les cinq onglets de Pile" width="860"></p>

<p align="center">
<img src="docs/chargeurs.png" alt="Test et comparaison des chargeurs" width="250">
<img src="docs/angle.png" alt="Chercher le bon angle" width="250">
<img src="docs/sante.png" alt="Santé de la batterie" width="250">
</p>

## Sur ordinateur aussi

<p align="center"><img src="docs/bureau_fr.png" alt="Pile pour Windows et Linux : l'onglet Maintenant et l'onglet Charge" width="620"></p>

Un portable ou une console portable vit sur batterie, lui aussi. Pile pour Windows et Linux montre le même écran dans une petite fenêtre.

- **La mesure tourne à part.** Fermer la fenêtre n'arrête rien, et la mesure peut démarrer avec la session.
- **Couvercle fermé, console en veille.** Au réveil, Pile compte ce que la veille a coûté et prévient si la machine s'est vidée en dormant.
- **Les mêmes outils.** Watts réels, test et classement des chargeurs, vraie capacité, alertes.
- **Ce qui change.** Pas d'onglet Applis ni de signaux d'automatisation sur ordinateur. Beaucoup de portables ne donnent pas la température de leur batterie : Pile affiche alors un tiret, pas un chiffre inventé.

Windows : décompresser le dossier « Pile » et lancer Pile.exe. Linux et Steam Deck : décompresser, puis lancer `bash installer.sh` (Python 3, et un navigateur de la famille Chromium pour la fenêtre).

## Démo gratuite et version complète

Pile mesure dès l'installation. Au déblocage, l'historique est déjà là.

| Démo gratuite | La version complète ajoute |
|---|---|
| L'écran de mesure en direct, dont « chercher le bon angle » | Le test de chargeur, les noms et la comparaison des chargeurs |
| La charge en cours et sa courbe | L'historique des charges et des décharges |
| Les alertes « Assez chargée » et « À rebrancher » | La santé de la batterie et la consommation par appli |
| | Les alertes de chaleur, de charge lente, de chargeur qui décroche et de fuite en veille, avec alarme sonore en option |
| | Le recalibrage guidé de la jauge, les signaux d'automatisation |

Un seul achat, sans abonnement.

## Notice et confidentialité

- [Notice d'utilisation (PDF, 12 pages)](docs/Pile-notice.pdf)
- [Politique de confidentialité](https://blancroc.com/pile/privacy.html) : Pile ne collecte rien.

## Les limites, dites franchement

- Les chiffres valent ce que vaut le capteur de courant de l'appareil.
- Pile ne coupe pas la charge elle-même : elle prévient, ou signale l'événement à une appli d'automatisation qui peut le faire.
- La consommation par appli est une estimation : une appli qui travaille en arrière-plan est comptée sur celle qui occupe l'écran.

## À propos de ce dépôt

Ce dépôt contient la présentation de Pile et sa notice. Le code source n'est pas public.

## Blancroc

<a href="https://blancroc.com"><img src="docs/blancroc.png" alt="Blancroc" width="240"></a>

Pile est une appli Blancroc.

- Site : https://blancroc.com
- Communauté : [Discord](https://discord.gg/tFtcVfzFg)
- Contact : [Telegram](https://t.me/PalpatineRex)
- Soutenir : [offrir un café](https://buymeacoffee.com/QUH919T4xr)

© 2026 Blancroc. Tous droits réservés.
