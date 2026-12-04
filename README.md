# projethexagon

## Adresses à ne jamais casser

Données à Google Play et Apple (24 novembre 2026) : si le site est refait ou change d’hébergeur, ces adresses doivent continuer de répondre, avec le même contenu à jour.

- `/suppression-compte` (`suppression-compte.html`) : supprimer son compte Projet Hexagon, en français.
- `/en/delete-account` (`en/delete-account.html`) : la même page en anglais.
- `/confidentialite` (`confidentialite.html`) : la politique de confidentialité, en français (version officielle du 24 novembre 2026).
- `/en/privacy` (`en/privacy.html`) : la même en anglais.

Ces deux pages sont générées par `hexa-web/tools/pages-publiques.mjs` (l’habit du jeu : variante « A · Carnet », choisie par Julien le 24 novembre 2026) : modifier le générateur, puis relancer `node tools/pages-publiques.mjs`.

## La page d'accueil

`index.html` et le dossier `accueil/` (ses images et ses boucles vidéo) sont fabriqués par les outils du dossier 47, hors de ce dépôt : `generer-accueil-v5.mjs`, puis `publier-accueil.py --vers=<ce dépôt>`. Ne pas les modifier à la main : corriger le générateur, puis redéposer. La page est en français et en anglais (bouton de langue, ou `?lang=en`). La demande pour devenir bêta-testeur ne passe par aucun serveur : le bouton prépare un courriel à contact@projethexagon.com, que le visiteur envoie lui-même.
