# Site vitrine

Site Hugo (FR/EN) publié sur https://xavierbeheydt.github.io/XavierBeheydt/.

- Aperçu local : `cd site && hugo server`
- Contenu : `content/fr/` et `content/en/` (une page par fichier, reliées par `translationKey`)
- Accueil et projets phares : front matter de `content/*/_index.md`
- CV en PDF : déposer `static/cv-xavier-beheydt.pdf`
- Déploiement : `.github/workflows/pages.yml`, à chaque push sur `main` qui touche `site/`

Le thème est adapté de [AIperture-Labs/blog](https://github.com/AIperture-Labs/blog).
