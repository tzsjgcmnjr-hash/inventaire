# Inventaire stock (mobile)

Appli de comptage de stock pour téléphone : piles et paquets par repère, plusieurs emplacements par repère, poids en kg, plusieurs compteurs en même temps.

**Adresse :** https://tzsjgcmnjr-hash.github.io/inventaire/

## Installation sur un téléphone (une fois)
1. Ouvrir l'adresse ci-dessus (Safari sur iPhone, Chrome sur Android).
2. Partager > **Sur l'écran d'accueil** (iPhone) ou menu ⋮ > **Installer l'application** (Android).
3. Ouvrir l'appli **depuis l'icône**, puis Paramètres :
   - « Mon nom » ;
   - Synchronisation GitHub : dépôt `tzsjgcmnjr-hash/inventaire-donnees` + jeton d'accès, **Tester** puis **Enregistrer**.
   Sur iPhone, l'appli de l'écran d'accueil a sa propre mémoire : saisir le jeton depuis l'icône, pas dans Safari.

## Utilisation
- **Changer > + Nouveau comptage** : choisir la date, sélectionner les repères présents, lancer.
- Toucher un repère, taper les piles : `16` + Pile, `30` × `4` + Pile… Toucher une pile pour la déplacer, la modifier ou la retirer. **Valider**.
- Même produit trouvé ailleurs : rouvrir le repère, nouvel emplacement.
- **Vide (0)** si le repère n'a pas de stock.
- Recomptage : nouveau comptage N°2 (« Comme N°1 » ou « Seulement les non comptés »), le récap affiche l'écart.
- **Récap** : totaux paquets / kg, export CSV détail ou récap (partage mail, Teams…).

## Bandeau
- Vert : synchronisé. Orange : hors ligne, les saisies restent sur le téléphone et partent au retour du réseau. Rouge : jeton refusé ou expiré.
- Toucher le bandeau : journal et bouton « Synchroniser ».

## Données (dépôt privé `inventaire-donnees`)
- `parametres.csv` : produits, code produit, poids d'un paquet, variantes (modifiable dans l'appli ou dans Excel en gardant les en-têtes et le `;`).
- `comptages.csv` : repères sélectionnés par comptage.
- `releves/AAAA-MM-JJ_N<n>_<téléphone>.csv` : comptages de chaque téléphone (un fichier par téléphone, pas de conflit).
Une ligne supprimée est marquée `Supprime=1`, jamais effacée.

## Jeton d'accès
GitHub > Settings > Developer settings > Personal access tokens > **Fine-grained tokens** > Generate :
- Repository access : *Only select repositories* > `inventaire-donnees` ;
- Permissions > Repository > **Contents : Read and write** ;
- noter la date d'expiration : à renouveler, puis ressaisir sur chaque téléphone.
Ne jamais mettre le jeton dans ce dépôt (public).
