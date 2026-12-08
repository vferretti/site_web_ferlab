# Mise en place (pour Vincent)

## 1. Poste de l'assistante

1. Installer **git** (sur Windows : Git for Windows, avec les options par défaut).
2. Installer **Claude Desktop** et se connecter.
3. Configurer son accès au dépôt GitHub `vferretti/site_web_ferlab` en écriture : clé SSH ajoutée à son compte GitHub, avec son compte ajouté comme collaborateur.
4. Cloner le dépôt, par exemple dans `Documents/site_web_ferlab`.
5. Dans Claude Desktop, onglet **Code**, ouvrir ce dossier.
6. Tester : lui faire demander « change le titre de la page d'accueil », puis « publie ».

Les règles pour Claude sont dans `CLAUDE.md`. Les permissions pré-approuvées, pour lui éviter des confirmations incompréhensibles, sont dans `.claude/settings.json`. Ce fichier interdit aussi à Claude de modifier les fichiers de configuration (`CLAUDE.md`, `Caddyfile`, `docker-compose.yml`, `.claude/`). Cette interdiction s'applique à toute personne qui utilise Claude dans ce dossier, y compris vous : modifiez ces fichiers à la main.

## 2. VM

Prérequis : Docker et le plugin compose installés. Les DNS `ferlab.bio` et `www.ferlab.bio` doivent pointer vers la VM, et les ports 80 et 443 doivent être ouverts.

```bash
sudo git clone https://github.com/vferretti/site_web_ferlab.git /opt/site_web_ferlab
# (dépôt privé : utiliser une deploy key en lecture seule et l'URL git@github.com:...)
cd /opt/site_web_ferlab
sudo docker compose up -d
```

Mise à jour automatique chaque minute, avec `sudo crontab -e` :

```
* * * * * cd /opt/site_web_ferlab && git pull -q --ff-only
```

Le dossier `site/` est monté en lecture seule dans le conteneur Caddy. Après un `git pull`, le nouveau contenu est servi immédiatement, sans redémarrage.

Si le `Caddyfile` ou le `docker-compose.yml` change :

```bash
cd /opt/site_web_ferlab && sudo docker compose up -d --force-recreate
```

## Tester localement avec Docker (optionnel)

Remplacer temporairement `ferlab.bio` par `:8080` dans le Caddyfile, mapper `"8080:8080"`, puis lancer `docker compose up`.
