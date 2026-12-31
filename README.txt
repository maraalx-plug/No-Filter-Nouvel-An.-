# NO FILTER — édition Réveillon

Cette version est une application web statique avec salon multijoueur synchronisé via Supabase Realtime Broadcast.

## Important
- Le créateur de la partie doit garder son onglet ouvert : son navigateur coordonne la partie.
- Le code de salon est à 6 caractères. Ne le partagez qu'aux joueurs.
- Cette version est un prototype de soirée : testez une manche à blanc avant de commencer.
- Les données du salon sont temporaires et ne sont pas stockées dans une base persistante.
- Le jeu utilise une clé publique Supabase (anon/publishable), jamais une clé `service_role`.

## 1) Créer le projet Supabase (gratuit)
1. Crée un compte sur https://supabase.com/ puis un nouveau projet.
2. Dans le tableau de bord, ouvre Project Settings > API.
3. Copie Project URL et la clé publique (anon / publishable).
4. Dans l'application, colle ces deux valeurs puis clique « Enregistrer la connexion ».

Le jeu utilise Realtime Broadcast sur un canal public. Aucune table SQL n'est nécessaire pour cette version.

## 2) Publier gratuitement avec GitHub Pages
1. Crée un compte sur https://github.com/.
2. Crée un nouveau dépôt public, par exemple `no-filter-reveillon`.
3. Ajoute le fichier `index.html` à la racine du dépôt.
4. Dans Settings > Pages, choisis Deploy from a branch, branche `main`, dossier `/root`, puis Save.
5. GitHub affichera l'adresse publique du jeu. Envoie ce lien aux quatre joueurs.

## 3) Démarrer
1. Ouvre le lien sur ton téléphone.
2. Configure Supabase une seule fois sur ce navigateur.
3. Mara crée la partie et partage le code à Alissia, Eyann et Melina.
4. Les trois autres ouvrent le lien, collent les mêmes identifiants Supabase, puis rejoignent avec le code.
5. Garde ton onglet ouvert en tant qu'hôte pendant toute la partie.

## Limites de cette première version
- Un hôte coordonne les manches : s'il ferme son onglet ou perd sa connexion, il faut recréer le salon.
- Les références personnelles sont ajoutées par l'hôte pendant le salon.
- Les votes et réponses sont synchronisés en direct.
- Le jeu est prévu pour 4 joueurs, mais accepte 2 à 4 joueurs.
- Aucun paiement n'est requis pour un usage léger dans les quotas gratuits de Supabase et GitHub Pages.
