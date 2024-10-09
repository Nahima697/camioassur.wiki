⏳ Review In Progress...
> Ces premiers retours sont faits sans avoir exécuté la solution en local.

# 🔶 Review front-end

> Les points les plus importants selon moi seront marqués d'un 🚩.

## 🔷 Readme

🚩 Readme à compléter. Voir commentaires [ici](Review-‐-Readme-&-Présentation-du-projet#-mise-en-forme-du-readme).

## 🔷 Structure du projet

#### La structure du projet est raisonnable. 
- on trouve bien un `Dockerfile` et un `.dockerignore` à la racine.
- un `.gitignore` supplémentaire à la racine
- un dossier `src` contenant le code source et un dossier `public` pour le root du projet.
- dans le dossier `src` des sous-dossiers `components`, `scene` et `services` ayant chacun leur rôle, très bien.

#### Il manque cependant quelques bouts d'architecture essentiels:
- 🚩🚩 un dossier `models` contenant la déclaration des classes que tu utilises à travers ton projet. Même si tu codes en javascript, tu restes en React. Selon moi, il est essentiel de se tenir à la déclaration de tes classes. Par exemple, tu manipules des objets 'Appointement' mais ces derniers ne sont déclarés nul-part. Il est impossible en relisant le front de savoir ce que tu affiches ni les champs qui composent tes objets.
- 🚩🚩 dans tes services (ceux qui le sont vraiment), il n'y a aucun DTO (Data Transfer Object). Actuellement, les données que tu reçois de l'API sont directement utilisées dans l'affichage. Cela veut dire que tu ne contrôles pas ce qui rentre ou sort de ton API. Tu m'avais dit que tu travaillais à en ajouter, je ne précise pas plus.
- 🚩🚩 un dossier `assets` contenant les ressources telles que les images de ton projet. J'ai remarqué dans ton composant `HeroImage` que tu référençais une image depuis une url directement. Cela signifie que l'image ne s'affichera pas si le navigateur n'a pas accès à cette url. Il est plus avisé de posséder et servir toutes les ressources.
- 🚩 un dossier `styles` ou `themes` contenant les valeurs des styles les plus utilisés du site. C'est une manière de déclarer des valeurs à un endroit unique et d'y faire référence à plusieurs autres endroits du code au lieu de copier/coller.

#### Remarques désordonnées par rapport à la structure du projet:
- 🚩 Il a une fonction de vue `CalendarApi` dans le répertoire `services`. Ce n'est pas un service. Il contient d'ailleurs un appel direct à l'API sans protection. Cet appel est également répété plusieurs fois à cause du `useEffect`.
- 🚩🚩 Tes services font référence à une variable d'environnement appelée `REACT_APP_API_URL` cependant le fichier de variables d'environnement `.env` n'est pas versionné (aka il n'est pas sur le repo). Il est même ignoré dans le `.gitignore` global.
- 🚩🚩 Le fichier `.env` n'étant pas versionné, je t'invite à ajouter un fichier `.env-example` contenant la déclaration de tes variables d'environnement sans valeur, afin que les testeurs puissent savoir quelles variables ils doivent déclarer. Dans ce cas, il faut également préciser où trouver les valeurs à renseigner dans le readme.
- je ferais un sous-dossier **par** composant dans le dossier `components`. C'est utile lorsque les composants font deux fichiers ou plus (.css et .js)
- selon moi, ton `navbar.js` n'est pas un composant, c'est à dire qu'il n'est pas réutilisé à plusieurs reprises dans ton code dans le même esprit qu'un bouton ou qu'un titre customisé. Il appartiendrait plutôt au layout de ton site, donc selon moi devrait être placé dans un dossier `layout`. Pour ne pas gérer des dizaines de fichiers, il pourrait se trouver dans `themes` cité ci-dessus.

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

#### Javascript vs Typescript

Ton code est entièrement en JS. Je ne te cache pas que je déteste ce langage puisque faussement trop permissif. C'est pour moi un langage où tu peux te permettre de faire n'importe quoi avec tes objets sous couvert qu'ils ne sont pas fortement typés. C'est un point 'fort' du langage qui selon moi participe au fait de ne pas avoir un code propre. 

En prenant un exemple, tu manipules les résultats de tes services sans avoir explicitement quels champs possèdent tes objets. Il est donc extrêmement compliqué de savoir quelle donnée tu es censée manipuler dans quel écran.

Je t'invite à regarder le Typescript. Il s'agit d'une 'surcouche' javascript qui permet de manipuler des objets typés, et donc être cohérent dans son code. Cela participe grandement à avoir un code maintenable et de qualité, surtout quand tu espères que quelqu'un d'autre relise ton code.

En lisant en diagonal cet article, je trouve qu'il résume bien les avantages de Typescript: [article](https://hackernoon.com/how-to-migrate-a-react-project-from-javascript-to-typescript).

> De mon côté, je refuse systématiquement de travailler sur des projets en pure javascript pour les mêmes raisons. Il m'est arrivé de reprendre une fois un très petit projet javascript. La première étape de la reprise était de convertir le projet en Typescript 😆. 

#### 🚩 Gestion des erreurs

La gestion des erreurs est problématique. Aujourd'hui, tout se fait via des messages d'erreur dans la console du navigateur web. Il y a beaucoup de `console.log()`. Dans un projet idéal, on écrit des message dans la console uniquement avec des `console.error()` lors d'erreur importante non managée (par exemple une requête au backend a échoué à cause d'un problème inconnu). Dans le cas contraire, on affiche explicitement un message d'erreur à l'utilisateur, via une snackbar par exemple, et on affiche à la place du composant censé recevoir les données qu'il y a eu une erreur.

#### 🚩🚩 Cycle de vie React / Custom Hooks

En lisant ton code, je me rends compte que tu n'as pas compris tout l'enjeux des `useEffect `et comment ils fonctionnent. As-tu remarqué que dans ta console il y avait plusieurs fois les même messages à la suite alors que tu n'as pas cliqué sur quoique ce soit ?

Dans un projet idéal, on segmente les opérations qui vont ensemble dans des hook séparés, et on n'appelle le code que lorsqu'on en a besoin. En regardant ton projet, tu mets souvent tout le code dans un `useEffect`. Or, cette fonction est appelée très souvent et dans un grand nombre de situations, mais dans ton cas pas aux meilleurs moments.

Dans ton `AppointmentForm` par exemple, tu appelles la fonction `getAvailableSlotsByBridge` dans le `useEffect` si et seulement si ton `event` et ton `bridgeId` existent. Est-ce que cette fonction ne mériterait pas son propre hook ayant pour dépendance l'objet `event` ?

Je t'invite à lire en détail la page de [documentation associée](https://react.dev/reference/react/useEffect). Tu pourrais également [créer tes propres hooks](https://react.dev/reference/react/useEffect#wrapping-effects-in-custom-hooks) pour corriger les problèmes de cycle de vie.

#### Organisation du code

Tes fichiers possèdent beaucoup de lignes de code chacun. C'est la plupart du temps signe d'une mauvaise organisation. C'est également très désagréable de chercher une information précise dans un fichier long, d'autant plus lorsqu'une fonction fait plus d'une centaine de ligne (`appointmentForm.js` par exemple). 

Je t'invite à regarder le paquet ESLint ([documentation ici](https://eslint.org/)). Il s'agit d'un paquet de développement qui aide à l'organisation du code en lançant des erreurs lorsque des bonnes pratiques de codes ne sont pas respectées. Par exemple, il râle lorsqu'une variable est déclarée mais pas utilisée, lorsqu'un import n'est pas utile, etc. Combiné avec Typescript, ton code sera très propre et facile à relire.

#### Tests ?

De mon point de vue, il n'est pas utile de tester le frontend lorsqu'il fait **purement de l'affichage**. C'est à dire qu'il ne recalcule pas les informations reçues du backend pour les afficher à l'utilisateur. C'est ton cas ici. 
