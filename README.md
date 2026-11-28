# onsimini.github.io

Blog personnel, publié avec GitHub Pages et le thème [Minimal Mistakes](https://github.com/mmistakes/minimal-mistakes) (`remote_theme`).

## Prévisualiser en local

```
bundle install
bundle exec jekyll serve --drafts
```

Le site est alors disponible sur http://localhost:4000.

## Écrire un post

1. Copier `_drafts/modele.md` vers `_posts/AAAA-MM-JJ-titre.md`.
2. Modifier l'en-tête (titre, date, catégories, tags) et écrire le contenu.
3. Committer et pousser sur `main` : GitHub Pages reconstruit le site.

Un fichier placé dans `_drafts/` n'est jamais publié.

## Licence

- Code (configuration, extraits de code, modèle) : [MIT](LICENSE).
- Textes des posts (`_posts/`) : [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/deed.fr). Réutilisation libre avec mention de l'auteur.
