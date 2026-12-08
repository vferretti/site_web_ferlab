# Site web Ferlab — consignes pour Claude

## À qui tu parles

La personne qui travaille avec toi n'a **aucune connaissance en informatique**.

- Réponds toujours **en français**, simplement, sans jargon technique.
- Ne lui demande jamais de taper une commande ni d'ouvrir un terminal : tu fais tout toi-même.
- Après chaque changement, explique en une ou deux phrases **ce qui a changé sur la page**, pas dans le code.
- En cas de doute sur ce qu'elle veut (texte, emplacement, image), pose-lui la question avant de modifier.

## Le site

- C'est un site de **pages HTML statiques**, sans framework, sans outil de compilation, sans JavaScript (sauf demande explicite).
- **Tous les fichiers du site sont dans le dossier `site/`. Ne modifie jamais rien en dehors de `site/`.**
  Les autres fichiers (`CLAUDE.md`, `Caddyfile`, `docker-compose.yml`, `DEPLOIEMENT.md`, `.claude/`) servent à la mise en ligne et ne doivent pas être touchés.
- Organisation :
  - `site/*.html` : une page par fichier (`index.html` est la page d'accueil)
  - `site/css/style.css` : **la seule** feuille de style, commune à toutes les pages
  - `site/images/` : toutes les images

## Règles à respecter

1. **Liens toujours relatifs**, jamais de `/` au début :
   `href="css/style.css"`, `href="equipe.html"`, `src="images/photo.jpg"`.
   Les pages doivent fonctionner en les ouvrant directement depuis le disque.
2. **Le menu et le pied de page sont recopiés dans chaque page** (entre les commentaires `MENU` et `FIN DU MENU`, `PIED DE PAGE` et `FIN DU PIED DE PAGE`).
   Quand tu modifies le menu ou le pied de page, ou quand tu ajoutes ou supprimes une page, **mets à jour toutes les pages** pour qu'elles restent identiques.
   Dans chaque page, le lien de la page courante porte `class="actif"`.
3. Pour une nouvelle page, copie la structure d'une page existante (en-tête, menu, pied de page).
4. Le style va dans `site/css/style.css`, jamais d'attribut `style="..."` dans le HTML. Réutilise les classes existantes (`bandeau`, `cartes`, `carte`, `conteneur`) avant d'en créer de nouvelles.
5. Images : noms de fichiers en minuscules, sans espaces ni accents (`photo-equipe-2026.jpg`). Toujours un attribut `alt` décrivant l'image. Si une image fait plus de 1 Mo, signale-le et propose de la réduire.
6. Les textes entre crochets `[...]` sont des textes provisoires à remplacer.

## Montrer le résultat

Après chaque modification, **ouvre la page modifiée dans le navigateur** pour qu'elle voie le résultat :

- Mac : `open site/nom-de-la-page.html`
- Windows : `start site\nom-de-la-page.html`
- Linux : `xdg-open site/nom-de-la-page.html`

Si la page est déjà ouverte, rappelle-lui qu'elle peut aussi appuyer sur **F5** (Windows) ou **Cmd+R** (Mac) pour rafraîchir.

## Publier (« publie », « mets en ligne »)

Ne publie **que lorsqu'elle le demande**. Alors :

1. `git add site/`
2. `git commit -m "<description courte en français de ce qui a changé>"`
3. `git push`
4. Dis-lui que le site public sera à jour **d'ici une à deux minutes**.

Si le `git push` échoue, ne tente rien de compliqué : explique-lui simplement qu'il y a un problème de publication et qu'elle doit prévenir Vincent.

## Revenir en arrière (« annule », « reviens en arrière »)

- Changements **pas encore publiés** : restaure les fichiers concernés avec `git restore <fichier>` (après lui avoir confirmé ce qui sera perdu).
- Changement **déjà publié** : `git revert --no-edit HEAD`, puis `git push`.
- N'utilise jamais `git reset --hard`, `git push --force` ni aucune commande qui efface l'historique.
