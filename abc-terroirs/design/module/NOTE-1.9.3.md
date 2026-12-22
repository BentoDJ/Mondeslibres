# abcdesign 1.9.3 (22/12/2026), installé sur abcterroirs.com

Demande de Davy : sur les places de dégustation, les clients ne comprenaient pas « Livraison par Colissimo ou retrait en magasin ».

- Sur les 8 fiches de places (372, 373, 374, 582, 583, 584, 585, 586), le bloc Réassurance « Politique de livraison » affiche désormais **« Carte cadeau envoyée par mail »**. Les autres produits gardent le texte habituel.
- Le module Réassurance n'a pas été modifié (son texte est commun à toutes les fiches) : le remplacement est fait par `views/js/abc-v193.js` (fonction `livraisonPlaces`, liste `PLACES_DEGUSTATION`).
- Fichiers renommés abc-v192 → abc-v193 pour forcer le rechargement dans les navigateurs. Aucun autre changement par rapport à la 1.9.2 (branche claude/etre-ici-changement-jqo6dw).
- Installé par Modules → Gestionnaire de modules → Installer un module (`abcdesign-1.9.3.zip`). Vérifié sur les 8 fiches + 2 fiches normales, sans erreur de script.
- Pour ajouter une nouvelle séance : ajouter son n° de fiche à `PLACES_DEGUSTATION`, refaire le zip et le réinstaller.
- Retour arrière : réinstaller la 1.9.2 depuis la branche claude/etre-ici-changement-jqo6dw.
