# Loutik Showcase

Site vitrine Astro de Loutik, initiative proposant un hébergement gratuit et
souverain pour des projets open-source.

## Développement

Prérequis : Node.js `>=22.23.4`.

```sh
npm install
npm run dev
```

Le site est servi par défaut sur `http://localhost:4321`. Pour vérifier le
build de production :

```sh
npm run build
npm run preview
```

## Mettre à jour le contenu

### Ajouter ou modifier un projet hébergé

Chaque projet est une fiche Markdown dans `src/content/projects/`. Pour en
ajouter un, crée un fichier au nom du projet, par exemple
`src/content/projects/mon-projet.md` :

```md
---
name: Mon projet
url: https://mon-projet.example
description: Une courte présentation du projet.
logo: /hostedservices/mon-projet.svg
order: 5
links:
  - label: Dépôt Git
    url: https://github.com/organisation/mon-projet
---
```

Place le logo correspondant dans `public/hostedservices/` et indique son chemin
public dans le champ `logo`. Les champs et les URLs sont validés au build ; un
contenu invalide fait échouer le build plutôt que de produire une fiche
incomplète. Les projets sont affichés par ordre croissant de `order`.

### Modifier les liens et coordonnées communs

Les liens de navigation, réseaux sociaux, contact et documents légaux sont
centralisés dans `src/data/site.ts`. Les listes de contenu spécifiques aux
pages restent dans leurs fichiers Astro.

## Déploiement

Le contenu est versionné avec le code. Après validation locale, pousse les
changements sur la branche utilisée par le déploiement : le site statique doit
être reconstruit pour publier les nouvelles fiches.
