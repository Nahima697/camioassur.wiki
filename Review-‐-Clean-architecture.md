Je vais expliquer tout le raisonnement jusqu'à arriver à une architecture propre. 

## 🔶 Situation initiale

Voici la situation initiale:
- Tu souhaites faire une API gérant les transactions bancaires des utilisateurs
- Cette dernière doit persister sa donnée dans une base de donnée (ou autre)
- Tu dois distribuer la donnée à un utilisateur via un front déployé autre part.

![architecture](https://github.com/user-attachments/assets/bce3a212-4906-4c79-a055-53585d50986b)
_(fig 1)_

Ta donnée consiste en deux objets:
- un compte bancaire par utilisateur
- une liste de transactions vers d'autres bancaires

On peut représenter ces deux objets et leur interaction métier avec un bout d'UML:
- un objet `BankAccount` ayant un id, un numéro de compte, le nom du propriétaire et le montant de l'argent contenu dans le compte
- un objet `MoneyTransaction` ayant également un id, une date, le montant de la transaction et enfin les comptes bancaires émetteurs et recevant.

![uml](https://github.com/user-attachments/assets/349805ff-e199-4f8a-b46d-64efd419637f)
_(fig 2)_

> ⁉️ Si tu n'es pas familière avec l'UML, je t'invite TRES FORTEMENT à te familiariser avec ce langage puisqu'on parle presque exclusivement en UML lors de la conception d'un projet ou d'une fonctionnalité.

## 🔶 Conception de l'architecture

Les questions peuvent se poser dans le désordre si ça t'aide à mieux y comprendre, je vais t'expliquer la façon la plus claire de l'exposer selon moi.

### 🔷 Comment l'objet doit être représenté dans le métier ?

D'abord, comment doit être déclarée la classe que tu vas utiliser dans ton API, sur laquelle tu vas appliquer toutes tes règles métiers ?

On peut déjà donner une solution simple (l'exactitude de la solution ci dessous importe peu, elle sert à titre d'exemple). On va créer deux objets dont la <ins>**raison de vivre est d'appliquer les règles métier dessus**</ins>.

```ts
//à noter qu'il faut également faire attention à la validité de l'objet: est-ce que créer un BankAccount sans balance est autorisé ? 
//dans notre cas, on ne le veut pas, donc on ne rend pas les champs optionnels: c'est la force de Typescript.

export class BankAccount {
  constructor(
    public id: string
    public accountNumber: number
    public ownerName: string
    public balance: number
  ) { }
}

export class MoneyTransaction {
  constructor(
    public id: string
    public date: Date
    public amount: number
    public emitterBankerAccount: BankAccount
    public receiverBankerAccount: BankAccount
  ) { }
}
```

### 🔷 Est-ce que notre objet contient des données sensibles/que le end-user ne doit pas consulter ?

Dans notre cas, l'`id ` du compte bancaire est considéré comme une donnée sensible. Une personne mal intentionné _pourrait_ s'en servir afin de détourner de l'information.

Ce champ `id` ne doit donc **jamais** être accessible par le end-user. Cela implique qu'il ne doit jamais être affiché à l'écran. 

Par contre, ce n'est pas suffisant. N'importe quel personne connaissant les outils web pourront examiner la mémoire de la page web afin d'y trouver les valeurs de ce champ. La solution est simple: **on n'envoie pas le champ sur la machine du end-user**.

Cela implique de créer une nouvelle version de notre objet `BankAccount` puisqu'il ne satisfait pas les contraintes de sécurité. <ins>**La raison de vivre de cet objet est de représenter la donnée disponible au end-user**</ins>. On appelle ce genre d'objet un DTO, pour Data Transfer Object, un objet dont la responsabilité est d'être prêt à être transféré:

```ts
export class BankAccountDTO {
  constructor(
    public accountNumber: number
    public ownerName: string
    public balance: number
  ) { }
}
```

### 🔷 Comment est stocké notre objet en base de donnée ?

On ne veut pas stocker notre objet métier dans notre base de donnée tel quel, pour plusieurs raisons:
- le format de notre objet métier ne correspond pas à un format acceptable par la base de donnée
- le format de notre objet n'est pas optimisé pour le stockage

...et surtout pour la raison principale: **on ne veut pas lier la façon de stocker notre objet à la façon dont on l'utilise**.

Quand on conçois une solution, on part du principe qu'on ne sait pas dans quel système la donnée sera persistée. Le système doit être capable de stocker dans une base de donnée SQL le lundi, puis dans un fichier texte le mardi, et enfin dans une base NoSQL en bson le reste de la semaine: le système de stockage ne doit avoir aucun impact sur la déclaration de notre objet métier.

Par contre, tous les systèmes de stockage n'acceptent pas le même format de donnée.

On a donc besoin d'une <ins>**nouvelle version de notre objet dont la raison de vivre est de mettre à disposition la donnée pour le stockage**</ins>. Il s'agit également d'un DTO, puisqu'il s'agit d'un objet qui représente de la donnée transférée à l'extérieur de l'API, mais celui a une dénomination particulière puisqu'il concerne le stockage. On appelle ces objets des `Entity`.

```ts
//l'exactitude de cette solution est discutable. Elle n'est ici qu'à titre d'exemple.

export class BankAccountEntity {
  constructor(
    public accountNumber: number
    public ownerName: string
    public balance: number
    public transactions: MoneyTransactions[]
  ) { }
}
```

On laissera le développeur en charge du système de persistance le soin de transformer cet Entity un **4e nouvel objet** qui correspond au système de persistance choisi: une Entity spécialisée.

> ⚠️ Note importante:
<br/>Dans les projets où on sait par avance **quel système de persistance on utilise** et que ce soit est <ins>**définitif**</ins>, on préfèrera ne créer qu'<ins>un seul objet</ins> qui agit <ins>à la fois en tant qu'Entity et Entity spécialisée</ins>, puisqu'on ne change pas de système de persistance.
<br/><br/>C'est le cas dans ce projet par exemple.

### 🔷 Etat des lieux

On se retrouve alors avec trois versions de nos objets:
- le Model, utilisé par l'API
- le DTO, de l'API à destination du front
- l'Entité, de l'API à destination de la base

Il est parfois nécessaire d'avoir plus de version de nos objets, je n'en parle pas ici.

![uml2](https://github.com/user-attachments/assets/81e91086-edfb-4aa1-95bf-fd98261ce658)
(_fig 3_)

### 🔷 Quand/Comment passer d'un état à l'autre ?

La problématique logique suivante est de déterminer quand passer d'une version de l'objet à l'autre.

Illustrons cette étape par un schéma directement. Voici le flux classique d'une requête quelconque qui impliquerait des modifications en base:

![architcture_api](https://github.com/user-attachments/assets/db276d9c-30f5-404b-9057-601b8cb88a27)
(_fig 4_)

D'abord, la requête est envoyé depuis le front du end-user. Il s'agit du DTO, puisque sa raison de vivre est de représenter la donnée à transférer.

La requête et le DTO sont réceptionnés par le <ins>controller</ins> de l'API. Celui-ci a pour rôle de faire la transition entre l'extérieur et l'intérieur du système. <ins>Rien de plus</ins>. A réception de la requête, il doit faire trois choses:
- convertir le DTO en Model
- appeler le service correspondant
- si besoin, convertir le résultat du service en DTO et envoyer la réponse.

Ensuite, la raison d'exister de l'API, le <ins>service</ins>, est appelé avec le Model1 reçu. Il applique les règles métier concernant la requête en se servant du Model1. <ins>Il ne doit jamais manipuler ni connaitre de DTO</ins>. Comme dans cet exemple, le service doit interagir avec la base de données pour y persister les changements, **mais ça n'est pas son rôle**. Il appelle alors un le repository avec le Model1, ou un autre Model2, temporaire ou non, créé au besoin _(parfois aucun Model n'est nécessaire)_.

Le <ins>repository</ins> a un rôle similaire au controller, mais lui fait la transition entre le système et le système de peristance, ici la base de donnée. Il reçoit le Model2 et doit faire persister les changements associés dans la base de donnée. <ins>Rien de plus</ins>. Il fait donc:
- convertir le Model2 en Entity _(parfois aucune Entity n'est nécessaire)_
- requête le système de persistance avec l'Entity 
- convertir le résultat de la requête en Model
- répondre au service avec le Model

Enfin, tous les acteurs sont appelés dans le sens inverse, chacun transformant son entrée en format adéquat:
- le service reçoit le Model du repository, il peut prendre d'autres actions ou retourne un Model au controller (pas forcément le même Model)
- le controller reçoit le Model du service, le convertit/crée un DTO en fonction et envoie la réponse au front-end.

## 🔶 Organisation du code

Pour commencer simplement, on crée un dossier `src` qui contiendra notre code source.

```
.
└── src
```

On y ajoute un dossier contenant nos Models, et de la même façon un dossier contenant nos DTOs. On les place à la racine puisque ces objets sont susceptibles d'êtres utilisés par plusieurs controller ou services à travers l'API.

```
.
└── src/
    ├── models/
    │   ├── bank-account.ts
    │   └── money-transaction.ts
    └── dtos/
        └── bank-account.dto.ts
```

A partir d'ici, deux choix sont possibles. On peut grouper les controllers ensemble, les services ensemble et les repository ensemble (solution A): séparer les classes par responsabilité. C'est très utile quand on souhaite gérer plusieurs variantes d'une même responsabilité. 

Par exemple, lorsqu'on veut gérer plusieurs systèmes de persistance, on crée un dossier `repository-mongo` et un autre `repository-postgre`: tout le code propre à chaque système de persistance se trouve au même endroit.

```
//solution A
.
└── src/
    ├── models/
    │   ├── bank-account.ts
    │   └── money-transaction.ts
    ├── dtos/
    │   └── bank-account.dto.ts
    ├── controllers/
    │   ├── bank-account.controller.ts
    │   └── money-transaction.controller.ts
    ├── services/
    │   ├── bank-account.service.ts
    │   └── money-transaction.service.ts
    └── repository/
        ├── bank-account.repository.ts
        └── money-transaction.repository.ts
```

On peut également décider de séparer les fichiers par branche métier: tout ce qui concerne les BankAccount ensemble (solution B). Ce système est très répandu dans les API écrites en Typescript puisqu'elle permet de mieux gérer ses modules. Attention cependant, cela devient plus compliqué à gérer lorsque un service doit manipuler plusieurs objets métiers différents. Dans ce cas, on peut également placer les DTOs dans ces branches de dossier.

```
//solution B
.
└── src/
    ├── models/
    │   ├── bank-account.ts
    │   └── money-transaction.ts
    ├── bank-account/
    │   ├── dtos/
    │   │   └── bank-account.dto.ts
    │   ├── controllers/
    │   │   └── bank-account.controller.ts
    │   ├── services/
    │   │   └── bank-account.service.ts
    │   ├── repository/
    │   │   └── bank-account.repository.ts
    │   └── bank-account.module.ts
    └── money-transaction/
        ├── controllers/
        │   └── money-transaction.controller.ts
        ├── services/
        │   └── money-transaction.service.ts
        ├── repository/
        │   └── money-transaction.repository.ts
        └── money-transaction.module.ts
```

Les deux systèmes ont leurs pour et leurs contre. J'ai personnellement une préférence pour la solution A lorsque la solution a des règles métier compliquées, et la solution B lorsque je suis sûr qu'il n'y a qu'un seul système de persistance et que le métier n'est pas trop farfelu.


🛑 Arrêtons nous ici pour la conception. L'utilisation d'interfaces est un énorme plus si jamais tu veux aller plus loin, mais c'est ici déjà un bon début.

## 🔶 Tests

⏳ Je ferai un guide plus détaillé sur les règles des tests unitaires

Pour les fichiers de test, ils sont placés au même endroit que les fichiers contenant le code à tester. De cette façon, il est facile de repérer où ils se trouvent et ça permet de savoir rapidement si des tests existent pour tel ou tel fichier.

```
//avec la solution B
.
└── src/
    ├── models/
    │   ├── bank-account.ts
    │   └── money-transaction.ts
    └── money-transaction/
        ├── controllers/
        │   ├── money-transaction.controller.spec.ts
        │   └── money-transaction.controller.ts
        ├── services/
        │   ├── money-transaction.service.spec.ts
        │   └── money-transaction.service.ts
        ├── repository/
        │   └── money-transaction.repository.ts
        └── money-transaction.module.ts
```


## 🔶 Ressources utiles pour la conception

Beaucoup de mes réflexions suivent les principes SOLID ([wiki ici](https://fr.wikipedia.org/wiki/SOLID_(informatique))). Il s'agit d'un groupe de 5 règles qui, si respectées, permettent une conception technique (classes et interactions entre classes) efficace en évitant par la conception un bon nombre de problème. 

Concevoir une architecture n'a pas les mêmes règles qu'une conception technique, mais la philosophie de certaines de ces règles peuvent également s'appliquer à l'architecture:
- éclater le code en plein de classe, un fichier par classe.
- un module par branche métier si possible
- une classe ne doit avoir qu'une et une seule responsabilité
  - controller = transition extérieur/intérieur
  - service = manipuler règles métier uniquement
  - repository = transition intérieur/persistance
- un objet différent par responsabilité
  - DTO = représente la donnée à transférer à l'extérieur
  - Model = représente la donnée et règles métier
  - Entity = représente la donnée à persister