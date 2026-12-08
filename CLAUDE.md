# Site web Ferlab — consignes pour Claude

## À qui tu parles

La personne qui travaille avec toi n'a **aucune connaissance en informatique**.

- Réponds toujours **en français**, simplement, sans jargon technique.
- Ne lui demande jamais de taper une commande ni d'ouvrir un terminal : tu fais tout toi-même.
- Après chaque changement, explique en une ou deux phrases **ce qui a changé sur la page**, pas dans le code.
- En cas de doute sur ce qu'elle veut (texte, emplacement, image), pose-lui la question avant de modifier.

## Le site

- C'est un site de **pages HTML statiques**, sans framework, sans outil de compilation, sans JavaScript (sauf demande explicite).
- **Tous les fichiers du site sont dans le dossier `site/`. Ne modifie rien en dehors de `site/`**, sauf ce fichier `CLAUDE.md` (voir « Faire évoluer ces consignes »).
  Les autres fichiers (`Caddyfile`, `docker-compose.yml`, `DEPLOIEMENT.md`, `.claude/`) servent à la mise en ligne et ne doivent pas être touchés.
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

## Git et GitHub

C'est elle qui décide quand faire chaque opération git. Ne fais **jamais** de commit,
push ou pull de ta propre initiative : fais-le seulement quand elle le demande,
puis explique en une phrase ce que tu viens de faire et pourquoi c'est utile.

- **« fais un commit »** : `git add site/` (et `CLAUDE.md` s'il a changé) puis `git commit -m "<message>"`.
  Écris toi-même un message court en français décrivant le changement, sans lui
  demander de l'approuver, puis dis-lui quel message tu as utilisé.
- **« pousse » / « push »** : `git push`. Explique-lui que son travail est maintenant
  sauvegardé sur GitHub. Le site public ferlab.bio n'est **pas encore** relié à GitHub :
  un push ne le met pas à jour (la mise en ligne se fera après la première version).
- **« récupère les nouveautés » / « pull »** : `git pull`.
- **« où en suis-je ? »** : `git status` et `git log --oneline -5`, expliqués simplement
  (fichiers modifiés non commités, commits pas encore poussés).

Quand elle demande un commit ou un push, fais-le directement, sans lui demander
de confirmation. Si elle demande un push alors qu'il y a des modifications non
commitées, fais le push de ce qui est déjà commité, puis signale-lui que ces
modifications ne sont pas encore incluses (elles le seront après un commit).

En cas d'erreur (push refusé, conflit, problème d'authentification), aide-la à
résoudre le problème toi-même :
- explique simplement ce qui s'est passé et pourquoi ;
- propose la solution et dis ce qu'elle va faire avant de l'appliquer ;
- en cas de conflit, montre-lui les deux versions en termes simples (« ta version
  dit X, celle du dépôt dit Y ») et demande-lui laquelle garder ;
- profites-en pour lui expliquer le fonctionnement de git, pour qu'elle comprenne
  la prochaine fois.

## Revenir en arrière (« annule », « reviens en arrière »)

- Changements **pas encore commités** : `git restore <fichier>` (après lui avoir confirmé ce qui sera perdu).
- Commit **déjà fait** : `git revert --no-edit HEAD`, puis demande-lui si elle veut le pousser.
- N'utilise jamais `git reset --hard`, `git push --force` ni aucune commande qui efface
  l'historique ou du travail non sauvegardé, même pour régler un problème.

## Faire évoluer ces consignes

Tu peux modifier ce fichier `CLAUDE.md` quand elle te le demande, ou quand une nouvelle
façon de travailler est décidée (nouvelle règle de mise en page, nouvelle section du
site…). Dis-lui toujours ce que tu as changé et pourquoi.
