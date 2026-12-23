# abcdesign 1.9.3 (22/12/2026), installé sur abcterroirs.com

Demande de Davy : sur les places de dégustation, les clients ne comprenaient pas « Livraison par Colissimo ou retrait en magasin ».

- Sur les 8 fiches de places (372, 373, 374, 582, 583, 584, 585, 586), le bloc Réassurance « Politique de livraison » affiche désormais **« Carte cadeau envoyée par mail »**. Les autres produits gardent le texte habituel.
- Le module Réassurance n'a pas été modifié (son texte est commun à toutes les fiches) : le remplacement est fait par `views/js/abc-v193.js` (fonction `livraisonPlaces`, liste `PLACES_DEGUSTATION`).
- Fichiers renommés abc-v192 → abc-v193 pour forcer le rechargement dans les navigateurs. Aucun autre changement par rapport à la 1.9.2 (branche claude/etre-ici-changement-jqo6dw).
- Installé par Modules → Gestionnaire de modules → Installer un module (`abcdesign-1.9.3.zip`). Vérifié sur les 8 fiches + 2 fiches normales, sans erreur de script.
- Pour ajouter une nouvelle séance : ajouter son n° de fiche à `PLACES_DEGUSTATION`, refaire le zip et le réinstaller.
- Retour arrière : réinstaller la 1.9.2 depuis la branche claude/etre-ici-changement-jqo6dw.

# abcdesign 1.9.4 (22/12/2026), installé sur abcterroirs.com

Dégustations mises en avant (beaucoup de places achetées en ligne) :

- **Accueil** : encart « Offrez une dégustation » juste sous « Un coffret pour chaque budget », au-dessus du bon cadeau, avec 4 boutons Whisky / Rhum / Gin (39,50 €) et Bières (29,50 €) vers les places, et un lien vers toutes les séances (dont les « Expert »). Fonction `blocOffrirDegustation`.
- **Fiches whisky, rhum, gin et bière** : sous le bouton panier, encadré « Envie de comparer plusieurs whiskies ? Séance dégustation whisky avec nos cavistes, 39,50 € la place, envoyée par mail » + bouton « Découvrir ». Le type est déduit du fil d'Ariane (Whiskies, Rhums, Gins, Bières), ou du nom si la fiche est rangée seulement dans « Accueil ». Pas d'encadré sur les coffrets, calendriers, chocolats, sauces, etc. Fonction `rappelDegustationFiche`, liste `SEANCES` (prix et liens à mettre à jour si les tarifs changent).
- Fichiers renommés abc-v193 → abc-v194. Retour arrière : réinstaller `abcdesign-1.9.3.zip` (historique Git).

# abcdesign 1.9.5 (22/12/2026), installé sur abcterroirs.com

- Les 8 places étaient déjà dans la catégorie « Idées cadeaux Noël » (172), mais le rayon est trié par prix croissant : elles tombaient pages 2 à 5 sur 7.
- L'encart « Offrez une dégustation » (même bloc que sur l'accueil) est maintenant aussi en tête du rayon Noël, au-dessus du bon cadeau (fonction `bonsDansNoel`).
- Fichiers renommés abc-v194 → abc-v195.

# abcdesign 1.9.6 (23/12/2026), installé sur abcterroirs.com

- Demande de Spi & Bi : sur les fiches de places de dégustation, « Comment réserver ? » passe à 3 étapes : 1. Achetez vos places en ligne. 2. **Recevez votre ou vos bons par mail.** 3. Choisissez votre date (téléphone, e-mail ou message).
- Fichiers renommés abc-v195 → abc-v196. Installé par Modules → Installer un module (`abcdesign-1.9.6.zip`), vérifié sur les fiches 372 et 585.
