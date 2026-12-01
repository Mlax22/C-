# TP 1 · Réponses

Binôme :

## Partie A · Factory Method

1. Diagramme de classes et participants :

```mermaid
classDiagram
  class Conseiller {
    <<abstract>>
    +Proposer(client, montantTtc) Proposition
    #CreerFinancement()* IFinancement
  }
  class ConseillerParticulier {
    #CreerFinancement() IFinancement
  }
  class ConseillerSociete {
    -parametres : IParametresVente
    #CreerFinancement() IFinancement
  }
  class ConseillerLoa {
    #CreerFinancement() IFinancement
  }
  class IFinancement {
    <<interface>>
    +Nom string
    +DureeMois int
    +Mensualite(montantTtc) decimal
    +CoutTotal(montantTtc) decimal
  }
  class PaiementComptant
  class CreditClassique
  class LocationAvecOptionAchat

  Conseiller <|-- ConseillerParticulier
  Conseiller <|-- ConseillerSociete
  Conseiller <|-- ConseillerLoa
  IFinancement <|.. PaiementComptant
  IFinancement <|.. CreditClassique
  IFinancement <|.. LocationAvecOptionAchat
  Conseiller ..> IFinancement : utilise
  ConseillerParticulier ..> PaiementComptant : crée
  ConseillerSociete ..> CreditClassique : crée
  ConseillerLoa ..> LocationAvecOptionAchat : crée
```

| Participant | Classe(s) |
|---|---|
| Creator | `Conseiller` (déclare `CreerFinancement()` et l'utilise dans `Proposer`) |
| ConcreteCreator | `ConseillerParticulier`, `ConseillerSociete`, `ConseillerLoa` |
| Product | `IFinancement` |
| ConcreteProduct | `PaiementComptant`, `CreditClassique`, `LocationAvecOptionAchat` |

2. Pour ajouter la LOA, on n'a fait qu'**ajouter** du code : la classe `LocationAvecOptionAchat` (dans `Financements.cs`) et la classe `ConseillerLoa` (dans `Conseillers.cs`). Ni `Conseiller.Proposer`, ni les autres conseillers ou financements n'ont été modifiés. C'est le principe **ouvert/fermé** (O de SOLID) : le code est ouvert à l'extension (un nouveau couple créateur/produit) mais fermé à la modification (l'algorithme de `Proposer` ne change pas, il n'y a pas de `switch` sur le type de financement à compléter).

3. La méthode de fabrique est un **détail d'implémentation** de l'algorithme `Proposer` : c'est un point d'extension destiné aux sous-classes, pas un service offert aux clients. En `protected`, le code client ne peut passer que par `Proposer`, ce qui garantit que la proposition est toujours calculée de la même façon (le client ne peut pas récupérer un financement et faire son propre calcul). Cela réduit aussi la surface publique de `Conseiller` (encapsulation) : on pourrait changer la manière dont le financement est créé sans casser les appelants.

## Partie B · Builder

4.

| Participant | Classe(s) |
|---|---|
| Builder | |
| ConcreteBuilder | |
| Director | |
| Product | |

5.

6.

## Partie C · Singleton

Version naïve : nombre d'instances créées, et explication :

7.

8.

## Bonus · Abstract Factory

9.
