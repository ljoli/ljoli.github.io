# Site personnel de ljoli

Site personnel statique construit avec [Jekyll](https://jekyllrb.com/) et
compatible avec GitHub Pages. La page d'accueil présente un profil d'administrateur systèmes. Le blog est
également généré par Jekyll depuis `_posts/` et publié à l'adresse
[`/blog/`](blog/).

## État du site

- **Accueil** : présentation, compétences et pratiques d'exploitation.
- **Publication** : GitHub Pages via GitHub Actions, sur chaque push vers `master`.
- **Dépendances côté navigateur** : aucune bibliothèque JavaScript ni service externe.
- **Blog** : les articles sont des fichiers Markdown dans `_posts/`, avec flux
  RSS généré automatiquement par Jekyll Feed.

## Installation locale

Prérequis : Ruby, Bundler et les outils de compilation Ruby usuels.

```bash
bundle install
bundle exec jekyll serve --livereload
```

Le site est ensuite disponible à l'adresse
[`http://localhost:4000`](http://localhost:4000).

Pour générer le site sans serveur :

```bash
bundle exec jekyll build
```

La configuration principale se trouve dans `_config.yml`, la structure HTML
dans `_layouts/default.html` et les styles dans `assets/css/style.css`.

Les exécutables historiques `busybox` et `yavta` sont conservés à la racine
pour compatibilité avec l'historique du dépôt ; ils ne sont pas utilisés par
Jekyll.

## GitHub CLI

GitHub CLI (`gh`) permet d'interagir avec le dépôt depuis le terminal. Après
l'installation, se connecter avec :

```bash
gh auth login
gh repo view ljoli/ljoli.github.io
```

Si la commande n'est pas déjà disponible dans le `PATH`, ajouter son répertoire
au `PATH` :

```bash
export PATH="$HOME/.local/bin:$PATH"
```

## Publication

Le workflow [`.github/workflows/pages.yml`](.github/workflows/pages.yml) construit
et publie automatiquement le site sur GitHub Pages à chaque modification de la
branche `master`. Dans les réglages du dépôt, choisir **Settings > Pages >
Build and deployment > GitHub Actions** comme source de publication.

Pour contrôler le dernier déploiement depuis le terminal :

```bash
gh run list --workflow pages.yml
gh run watch
```
