# Portfolio — Antoine Becquet

Site portfolio personnel hébergé sur GitHub Pages : **[about.antoinebecquet.fr](https://about.antoinebecquet.fr/)**

## Aperçu technique

- **Générateur statique** : [Hugo](https://gohugo.io/) (`hugo.yaml`)
- **Thème** : [`hugo-profile`](https://github.com/gurusabarish/hugo-profile) (sous-module Git dans `themes/hugo-profile`)
- **Langues** : français (`content/fr`) et anglais (`content/en`)
- **Contenu** : présentation, parcours/formation, expériences, blog et CV (`static/Antoine_BECQUET_CV_2026.pdf`)
- **Déploiement** : GitHub Actions (`.github/workflows/hugo.yaml`) vers GitHub Pages
- **Sécurité / dépendances** : CodeQL et Dependabot (`github-actions`)

## Développement local

```bash
git clone --recurse-submodules https://github.com/Antoine-Becquet/portfolio-website.git
cd portfolio-website
hugo server -D
```

## Licence

Ce dépôt est sous licence [Apache 2.0](LICENSE).
