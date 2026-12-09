# Le patron Adapter

**INF461 · Principes et processus du génie logiciel**

Rapport d'étude et d'implémentation : Exemples du cours et variante géométrique — adaptation d'un Triangle.

**Étudiant :** BITJONG Theodore Wilfried  
**Matricule :** 23U2331  
**Date :** 8 décembre 2026

**Dépôt GitHub :** https://github.com/inf461-bitjong-structural-patterns/adapter

**Organisation GitHub :** https://github.com/inf461-bitjong-structural-patterns

## 1. Présentation du patron

Le patron **Adapter** (Adaptateur) est un patron de structuration qui permet de convertir l'interface d'une classe existante en une autre interface attendue par un programme client. Il rend possible la collaboration entre des classes dont les signatures de méthodes sont incompatibles, sans modifier le code client ni les classes existantes réutilisées.

### Participants et structure générique

| Participant | Responsabilité |
|---|---|
| Interface cible (Target) | Définit les opérations attendues manipulées par le programme client, par exemple `Document` ou `Icarre`. |
| Adapté (Adaptee) | Classe ou composant existant dont l'interface est incompatible avec l'interface cible, par exemple `OutilPdf`, `Rectangle`, `Trapeze` ou `Triangle`. |
| Adaptateur (Adapter) | Implémente l'interface cible et encapsule une instance de l'adapté pour traduire les appels du client. |
| Client | Interagit exclusivement avec les objets conformes à l'interface cible et ignore les détails d'adaptation. |

> Le patron Adapter s'impose lorsqu'un système doit intégrer de nouvelles entités ou bibliothèques tierces derrière une interface unifiée déjà établie. Il garantit un couplage faible et le respect du principe ouvert/fermé.

### Organisation des réalisations

- **Exemples vus en cours :** adaptation d'un composant PDF externe avec `DocumentPdf`, puis adaptation des formes géométriques `Rectangle` et `Trapeze` vers `Icarre`.
- **Variante modifiée (`adapter.variante`) :** extension du système géométrique par l'ajout du `Triangle` et de son adaptateur `AdaptTriangle`, sans modifier le contrat `Icarre`.

## 2. Exemples vus en cours

Le cours illustre l'adaptateur par composition d'objets à travers trois cas progressifs :

- **Exemple 1 — Documents Web :** Un `ServeurWeb` manipule l'abstraction `Document` (`setContenu()`, `dessine()`, `imprime()`). Pour intégrer le composant PDF tiers `OutilPdf`, l'adaptateur `DocumentPdf` traduit les appels vers `pdfFixeContenu()`, `pdfPrepareAffichage()`, `pdfRafraichir()`, `pdfTermineAffichage()` et `pdfEnvoieImprimante()`.
- **Exemples 2 et 3 — Figures géométriques :** Un programme client exploite uniquement `Icarre`, avec `Aire()` et `perimetre()`. Les classes `Rectangle` et `Trapeze` sont rendues compatibles grâce à `AdaptRectangle` et `AdaptTrapeze`.

### Modélisation UML

Le fichier PlantUML principal se trouve dans [`docs/exemple3-adapter.puml`](docs/exemple3-adapter.puml).

```mermaid
classDiagram
    Icarre <|.. Carre
    Icarre <|.. AdaptRectangle
    Icarre <|.. AdaptTrapeze

    AdaptRectangle --> Rectangle : rect
    AdaptTrapeze --> Trapeze : trapeze

    class Icarre {
        <<interface>>
        +Aire() float
        +perimetre() float
    }

    class Carre {
        +cote float
        +Aire() float
        +perimetre() float
    }

    class Rectangle {
        +longueur float
        +largeur float
        +Aire() float
        +perimetre() float
    }

    class AdaptRectangle {
        -rect Rectangle
        +Aire() float
        +perimetre() float
    }

    class Trapeze {
        +Aire() float
        +perimetre() float
    }

    class AdaptTrapeze {
        -trapeze Trapeze
        +Aire() float
        +perimetre() float
    }
```

L'adaptation par composition permet au client d'appliquer un traitement polymorphique uniforme sur un tableau d'objets `Icarre`, tout en préservant l'encapsulation des classes métier existantes.

## 3. Variante : ajout du Triangle

Dans le package `adapter.variante`, le système géométrique est enrichi pour prendre en charge les triangles sans modifier l'interface `Icarre` ni le programme client de l'exemple 3.

- `Triangle` contient les attributs `base`, `hauteur`, `coteA`, `coteB` et `coteC` ainsi que les méthodes de calcul.
- `AdaptTriangle` implémente `Icarre` et délègue les calculs de l'aire et du périmètre à `Triangle`.
- `Programme` constitue le point d'entrée de démonstration de la variante.

### Modélisation UML de la variante

```mermaid
classDiagram
    Icarre <|.. Triangle
    Icarre <|.. AdaptTriangle
    AdaptTriangle --> Triangle : triangle

    class Icarre {
        <<interface>>
        +Aire() float
        +perimetre() float
    }

    class AdaptTriangle {
        -triangle Triangle
        +Aire() float
        +perimetre() float
    }

    class Triangle {
        -base float
        -hauteur float
        -coteA float
        -coteB float
        -coteC float
        +Aire() float
        +perimetre() float
    }
```

Cette extension démontre la souplesse architecturale du patron Adapter : l'ajout du `Triangle` aux côtés de `Carre`, `Rectangle` et `Trapeze` ne requiert aucune modification des adaptateurs existants ni de l'interface cible.

## Conclusion

Le patron Adapter permet d'intégrer des classes existantes dans un contrat attendu par le client sans modifier ces classes. Dans ce projet, la composition et la délégation rendent possibles l'adaptation du PDF, du rectangle, du trapèze et du triangle derrière des interfaces communes.

---

**Rapport de devoir n° 1 · Patrons de Structuration · INF461**
