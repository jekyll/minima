# Site personnel (Quarto + GitHub Pages)

Site personnel : présentation, articles (maths financières, gestion de portefeuille,
économie), vidéos et CV. Généré avec [Quarto](https://quarto.org) et publié
automatiquement sur GitHub Pages.

## Structure

| Fichier / dossier | Rôle |
|---|---|
| `_quarto.yml` | Configuration : titre, menu, liens, thème |
| `index.qmd` | Page d'accueil / présentation |
| `projects.qmd`, `projects.yml` | Page Projets : une fiche par projet dans `projects.yml` (titre, description, lien, image dans `images/projects/`) |
| `blog.qmd` | Liste des articles (générée automatiquement) |
| `posts/AAAA-MM-JJ-titre/index.qmd` | Un article par dossier |
| `videos.qmd` | Vidéos (intégrées depuis YouTube / Vimeo) |
| `cv.qmd` | CV en ligne |
| `images/profile.png` | Photo de profil |
| `styles.scss` | Personnalisation du style |
| `_freeze/` | Résultats du code Python déjà exécuté (**à committer**) |
| `.github/workflows/publish.yml` | Publication automatique à chaque push sur `master` |

## Publication

Chaque push sur la branche `master` reconstruit et publie le site sur
**https://noedebrois.github.io** (suivi dans l'onglet **Actions**).

Réglage à faire une seule fois sur GitHub : **Settings → Pages → Build and deployment →
Source : GitHub Actions**.

## Travailler en local

Installer [Quarto](https://quarto.org/docs/get-started/) puis, pour les articles avec
du code Python :

```bash
python -m venv .venv && source .venv/bin/activate
pip install -r requirements.txt
```

Prévisualiser le site (rechargement automatique à chaque modification) :

```bash
quarto preview
```

## Écrire un article

Créer `posts/2027-01-15-mon-sujet/index.qmd` :

```markdown
---
title: "Mon titre"
description: "Résumé en une ligne"
date: 2027-01-15
categories: [economics]
---

Du texte, et des formules : $\sigma\sqrt{T}$ ou en bloc $$ \mathbb{E}[X] = \mu $$
```

- **Formules** : syntaxe LaTeX entre `$...$` (en ligne) ou `$$...$$` (bloc).
- **Code Python** exécuté (graphiques, simulations) : ajouter `jupyter: python3` dans
  l'en-tête et des blocs ```` ```{python} ````. Lancer `quarto render` en local, puis
  committer le dossier `_freeze/` : le serveur GitHub réutilise ces résultats sans
  exécuter Python.
- **Notebooks** : un fichier `.ipynb` placé dans `posts/` est publié comme un article.
- **Brouillon** : ajouter `draft: true` dans l'en-tête.

## Vidéos

Héberger les vidéos sur YouTube (éventuellement « non répertoriées ») ou Vimeo, puis :

```markdown
{{< video https://www.youtube.com/watch?v=XXXX >}}
```

GitHub Pages n'est pas fait pour stocker des vidéos (100 Mo par fichier, ~1 Go par dépôt).
