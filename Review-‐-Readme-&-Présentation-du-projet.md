# 🔶 Review - Readme & Présentation du projet

La présentation du projet dans le readme et la page d'accueil du GitHub donne assez rapidement la couleur vis-à-vis de la qualité du projet et de l'investissement du contributeur principal.

> Les points les plus importants selon moi seront marqués d'un 🚩.

## 🔷 Mise en forme du readme

🚩 Il manque des sections importantes dans le readme: 
- l'**environnement technique**: ici il est caché. Explique en 1-2 phrases pourquoi tu as utilisé ces technologies.
- la **description du projet**: quelle est la raison de vivre du projet ? Même si il s'agit d'un projet d'apprentissage ou un projet port-folio, écris quelques lignes à ce sujet.
- les **crédits**: aucun nom/aucun auteur n'est cité.
- la **licence**: cf. partie suivante.

> D'un point de vue plus personnel, je trouve que la partie concernant la mise en place du Docker n'est pas nécessaire. Elle peut être citée bien sûr puisque c'est important de mentionner que la solution fonctionne dans un environnement conteneurisé. On peut également lancer ton projet directement avec les commandes `npm`: je pense que c'est ce que la majorité des reviewers feront.

## 🔷 La licence

🚩 Il **faut toujours** choisir une licence quand tu présentes un projet publiquement. Elle s'écrit dans un fichier `LICENSE.txt` à la racine du repo.

Même si il s'agit d'une des licences les plus permissives (MIT par exemple), elle doit figurer dans le readme et dans les paramètres du repo. Si tu refuses que le projet soit repris par n'importe qui sans ton consentement, par exemple tu ne souhaites pas qu'un individu de quelconque entreprise copie/colle ton code mais plutôt entre en contact avec toi pour utiliser ton projet, tu peux choisir des licences plus restrictives.

Si la licence n'est pas suffisante pour toi, tu peux également y ajouter un copyright ©️. Le copyright force quiconque utilise ton code à citer l'origine de ton code, aka ce repository.

## 🔷 Plusieurs readme !

🚩 Puisque ton projet (repository) comporte en réalité deux projets, front et backend, il est essentiel de customiser les readme se trouvant dans les répertoires respectifs du front et du back. 

Actuellement, ce sont les readme par défaut des technologies que tu as utilisé. Maintenant, il faut les mettre à jour pour enlever les parties 'tutoriel' et modifier les commandes présentées pour qu'elles collent à ton projet.

## 🔷 Le `.gitignore`

Attention au `.gitignore` qui est incohérent avec son contenu. Généralement, on ne met pas de `.gitignore` à la racine du repository lorsqu'il comprend plusieurs projets, sauf si il y a des fichiers très redondants.

Dans ton cas, ce `.gitignore` n'est pas utile pour deux raisons:
- il ignore des fichiers spécifiques aux projets (`.env` et `node_modules`): ces fichiers ignorés devraient se trouver dans le `.gitignore` des projets, pas celui du repository.
- il ignore un fichier `docker-compose.yml` alors que ce même fichier existe déjà sur le repository: c'est incohérent.

## 🔷 Les badges

Sur certains repositories, tu peux voir des badges. Ce sont de petites widget qui exposent des indicateurs du projet comme la licence, le nombre de tickets ouverts, la ou les technologies utilisées et de façon plus importante l'état de la CI/CD, l'avancement des tests, etc.

## 🔷 L'orthographe et la langue

🚩 Attention au franglais ! Je vois assez souvent de l'inconsistance dans les textes que tu écris. Dans les messages des commit par exemple, je trouve souvent un commit en français suivi d'un commit en anglais !

Attention également aux fautes d'orthographes en anglais.

## ⬜ Ressources & exemples

Voici quelques exemples sur lesquels tu peux t'appuyer pour améliorer la présentation de ton repository :
- [Exemple 1 (badges, licence, table of contents)](https://github.com/othneildrew/Best-README-Template?tab=readme-ov-file)
- [Exemple 2 (minimum)](https://gist.github.com/DomPizzie/7a5ff55ffa9081f2de27c315f5018afc)

Je te remets ici la documentation du markdown de GitHub: [documentation](https://github.com/adam-p/markdown-here/wiki/Markdown-Cheatsheet).
