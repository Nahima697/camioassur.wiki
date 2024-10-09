⏳ Review In Progress...
> Ces premiers retours sont faits sans avoir exécuté la solution en local.

# 🔶 Review back

> Les points les plus importants selon moi seront marqués d'un 🚩.

## 🔷 Readme

🚩 Readme à compléter. Voir commentaires [ici](Review-‐-Readme-&-Présentation-du-projet#-mise-en-forme-du-readme).

## 🔷 Structure du projet

#### Points positifs
- on trouve bien un `Dockerfile` et un `.dockerignore` à la racine.
- un `.gitignore` supplémentaire à la racine
- un dossier `src` contenant le code source
- les fichiers responsables de la mise en route du projet (`main.ts`) à la racine de `src`

#### Points à améliorer
_Expliqués à travers le document._

## 🔷 Architecture du projet

#### Remarques désordonnées
- le répertoire `test` n'a pas de raisons d'exister seul (cf partie sur les tests plus bas).
- 🚩🚩🚩🚩la hiérarchie des fichiers/dossiers au sein de `src` est chaotique: certains dossiers ont des controllers, d'autres des dto, d'autres contiennent des sous-dossiers qui contiennent eux-mêmes des controllers... On ne comprend pas le flux de fonctionnement de l'API. Je t'invite à regarder la partie dédiée à l'architecture du projet.
- 🚩🚩 Tes services devraient utiliser des variables d'environnement pour configurer certaines variables qui sont susceptible de changer et celles qui dépendent de l'infrastructure d'installation. Je pense notamment aux variables liées à la base de donnée comme la connection string. Cependant le fichier de variables d'environnement `.env` n'est pas versionné (aka il n'est pas sur le repo). Il est même ignoré dans le `.gitignore` global.
- 🚩🚩 Le fichier `.env` n'étant pas versionné, je t'invite à ajouter un fichier `.env-example` contenant la déclaration de tes variables d'environnement sans valeur, afin que les testeurs puissent savoir quelles variables ils doivent déclarer. Dans ce cas, il faut également préciser dans le readme où trouver les valeurs à renseigner.

#### 🚩🚩🚩🚩Typage

Pour le backend, savoir **à tout moment** la structure des objets que tu manipule est **primordial**:
- ça aide à savoir quels champs sont accessibles, lesquels ne le sont pas, notamment via l'IDE qui peut nous aider
- ça aide à debugger, ça aide à la relecture via des personnes extérieures
- ça aide à coder puisque ça nous permet d'imposer des règles strictes
- ça permet de s'empêcher de faire des erreurs d'accessibilité/visibilité
- ça facilite l'écriture des tests

En première étape:
- ajoute un dossier `models` contenant la déclaration des classes que tu utilises **fonctionnellement**, c'est à dire un format de tes objets sur lesquels tu appliques tes règles métier. En se tenant à la déclaration de tes classes et en ne manipulant **que des models dans tes services**, tu obtiens tous les bénéfices cités ci-dessus, et tu es capable de maitriser le cycle de vide ton objet métier. Je t'invite à regarder la partie suivante sur le cycle de vie d'un objet.

#### Cycle de vie d'un objet
🚩🚩🚩🚩🚩🚩🚩🚩🚩🚩🚩🚩🚩🚩🚩🚩🚩🚩🚩🚩 dans ton API, tu ne gères pas les différents état de la vie de tes objets.

Je t'invite à regarder la page [Clean architecture](Review-‐-Clean-architecture) qui explique le raisonnement derrière une architecture simple mais propre.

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

#### 🚩🚩 Gestion des erreurs

⏳ WIP

#### 🚩🚩🚩 Tests

⏳ WIP

#### Qualité de l'écriture du code

Je t'invite à regarder le paquet ESLint ([documentation ici](https://eslint.org/)). Il s'agit d'un paquet de développement qui aide à l'organisation du code en lançant des erreurs lorsque des bonnes pratiques de codes ne sont pas respectées. Par exemple, il râle lorsqu'une variable est déclarée mais pas utilisée, lorsqu'un import n'est pas utile, etc. Combiné avec Typescript, ton code sera très propre et facile à relire.


