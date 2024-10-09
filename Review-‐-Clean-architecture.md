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
- un objet `BankAccount` ayant un id, le nom du propriétaire et le montant de l'argent contenu dans le compte
- un objet `MoneyTransaction` ayant également un id, une date, le montant de la transaction et enfin les comptes bancaires émetteurs et recevant.

![uml](https://github.com/user-attachments/assets/54b7d368-c148-4998-bb2c-4760545edc0e)
_(fig 2)_

> ⁉️ Si tu n'es pas familière avec l'UML, je t'invite TRES FORTEMENT à te familiariser avec ce langage puisqu'on parle presque exclusivement en UML lors de la conception d'un projet ou d'une fonctionnalité.

## 🔶 Conception de l'architecture

Les questions peuvent se poser dans le désordre si ça t'aide à mieux y comprendre, je vais t'expliquer la façon la plus claire de l'exposer selon moi.

### 🔷 Comment l'objet doit être représenté dans le métier ?

D'abord, comment doit être déclarée la classe que tu vas utiliser dans ton API, sur laquelle tu vas appliquer toutes tes règles métiers ?

On peut déjà donner une solution simple (l'exactitude de la solution ci dessous importe peu, elle sert à titre d'exemple) :

```ts
//à noter qu'il faut également faire attention à la validité de l'objet: est-ce que créer un BankAccount sans balance est autorisé ? 
//dans notre cas, on ne le veut pas, donc on ne rend pas les champs optionnels: c'est la force de Typescript.

export class BankAccount {
  constructor(
    public id: string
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
