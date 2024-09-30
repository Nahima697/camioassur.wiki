⏳ Review In Progress...

> Les points les plus importants selon moi seront marqués d'un 🚩.

# 🔶 Review front-end

## 🔷 Readme

🚩 Readme à compléter. Voir commentaires [ici](Review-‐-Readme-&-Présentation-du-projet#-mise-en-forme-du-readme).

## 🔷 Structure du projet

#### La structure du projet est raisonnable. 
- on trouve bien un `Dockerfile `et un `.dockerignore` à la racine.
- un `.gitignore` supplémentaire à la racine
- un dossier `src` contenant le code source et un dossier `public` pour le root du projet.
- dans le dossier `src` des sous-dossiers `components`, `scene` et `services` ayant chacun leur rôle, très bien.

#### Il manque cependant quelques bouts d'architecture essentiels:
- 🚩🚩 un dossier `models` contenant la déclaration des classes que tu utilises à travers ton projet. Même si tu codes en javascript, tu restes en React. Selon moi, il est essentiel de se tenir à la déclaration de tes classes. Par exemple, tu manipules des objets 'Appointement' mais ces derniers ne sont déclarés nul-part. Il est impossible en relisant le front de savoir ce que tu affiches, les champs qui composent tes objets.
- 🚩🚩 dans tes services (ceux qui le sont vraiment), il n'y a aucun DTO (Data Transfer Object). Actuellement, les données que tu reçois de l'API sont directement utilisées dans l'affichage. Cela veut dire que tu ne contrôles pas ce qui rentre ou sort de ton API. Tu m'avais dit que tu travaillais à en ajouter, je ne précise pas plus.

#### Remarques désordonnées par rapport à la structure du projet:
- 🚩 Il a une fonction de vue `CalendarApi` dans le répertoire `services`. Ce n'est pas un service. Il contient d'ailleurs un appel direct à l'API sans protection. Cet appel est également répété plusieurs fois à cause du `useEffect`.
- 🚩🚩 Tes services font référence à une variable d'environnement appelée `REACT_APP_API_URL` cependant le fichier de variables d'environnement `.env` n'est pas versionné (aka il n'est pas sur le repo). Il est même ignoré dans le `.gitignore` global.

## 🔷 Dépendances du projet

Attention aux dépendances, actuellement il y a pas mal de vulnérabilités dont certaines hautes. Tu peux le vérifier en utilisant la commande `npm i` (alias de `npm install`). Dans mon cas, voici ma sortie:

```bash
added 1586 packages, and audited 1587 packages in 43s

264 packages are looking for funding
  run `npm fund` for details

19 vulnerabilities (6 moderate, 13 high)

To address issues that do not require attention, run:
  npm audit fix

To address all issues (including breaking changes), run:
  npm audit fix --force

Run `npm audit` for details.
```

Dans ce genre de scénario, tu as deux possibilités:
- soit tu considères le projet **actif**, puisque tu travailles dessus par exemple, et tu fais attention de mettre à jour les dépendances pour ne pas proposer un projet avec des vulnérabilités hautes ou supérieures
- soit tu considères le projet comme **inactif** puisque tu ne comptes pas le modifier, et tu précises dans le readme global que le projet n'est plus maintenu.

## 🔷 Technique

