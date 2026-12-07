---
title: Projet PPE C# 05

---

# Projet 5 — Mini-projet : Moteur de règles simples pour un cas métier

**Cours :** Algorithmique orientée C# — Concevoir et implémenter des applications  
**Classe :** E1A  
**Niveau :** Avancé  
**Langage :** C#  
**Environnement :** Visual Studio Code  
**Type :** Application console

---

# 1. Présentation du projet

## 1.1 Contexte

Une entreprise souhaite automatiser l'attribution des remises commerciales accordées à ses clients.

Pour cela, elle utilise un ensemble de règles métier permettant de déterminer automatiquement le pourcentage de remise applicable à une commande.

L'application analyse les informations du client et le montant de sa commande afin de calculer la meilleure remise disponible.

## 1.2 Objectifs pédagogiques

- Concevoir une structure permettant de représenter des règles métier.
- Utiliser les interfaces et les classes en C#.
- Développer un moteur d'évaluation des règles.
- Appliquer plusieurs conditions commerciales.
- Tester différentes situations.
- Ajouter de nouvelles règles sans modifier le moteur existant.

# 2. Cas métier

L'application utilise les règles commerciales suivantes :

| Règle | Condition | Remise |
|---|---|---:|
| Montant | Commande ≥ 500 CHF | 10 % |
| Gros montant | Commande ≥ 1 000 CHF | 15 % |
| Fidélité | Client fidèle depuis au moins 2 ans | 5 % |
| VIP | Client VIP | 20 % |
| Grosse commande | Commande ≥ 2 000 CHF | 25 % |
| Montant minimum | Commande < 100 CHF | Refus |

Le moteur sélectionne la meilleure remise applicable.

Les remises ne sont pas cumulables.

# 3. Architecture du projet

```text
Projet5_MoteurRegles/
│
├── Program.cs
│
├── Models/
│   └── Client.cs
│
├── Rules/
│   ├── IRegle.cs
│   ├── RegleMontant.cs
│   ├── RegleFidelite.cs
│   ├── RegleVIP.cs
│   ├── RegleMontantMinimum.cs
│   └── RegleGrosseCommande.cs
│
├── Engine/
│   └── MoteurRegles.cs
│
├── Tests/
│   └── TestsManuels.md
│
└── README.md
```

# 4. Explication des classes

## 4.1 Classe Client

**Fichier :** `Models/Client.cs`

Cette classe représente un client de l'entreprise.

Elle contient trois propriétés :

- Nom : nom du client.
- AnneesFidelite : ancienneté du client.
- EstVIP : indique si le client possède le statut VIP.

```csharp
namespace Projet5_MoteurRegles.Models;

public class Client
{
    public string Nom { get; set; }

    public int AnneesFidelite { get; set; }

    public bool EstVIP { get; set; }

    public Client(string nom, int anneesFidelite, bool estVIP)
    {
        Nom = nom;
        AnneesFidelite = anneesFidelite;
        EstVIP = estVIP;
    }
}
```

## 4.2 Interface IRegle

**Fichier :** `Rules/IRegle.cs`

Cette interface définit un contrat commun à toutes les règles commerciales.

Chaque règle doit posséder un nom et une méthode d'évaluation.

```csharp
using Projet5_MoteurRegles.Models;

namespace Projet5_MoteurRegles.Rules;

public interface IRegle
{
    string Nom { get; }

    decimal Evaluer(Client client, decimal montantCommande);
}
```

## 4.3 Règle du montant

**Fichier :** `Rules/RegleMontant.cs`

Accorde une remise en fonction du montant de la commande.

```csharp
using Projet5_MoteurRegles.Models;

namespace Projet5_MoteurRegles.Rules;

public class RegleMontant : IRegle
{
    public string Nom => "Remise selon le montant";

    public decimal Evaluer(Client client, decimal montantCommande)
    {
        if (montantCommande >= 1000)
        {
            return 15;
        }

        if (montantCommande >= 500)
        {
            return 10;
        }

        return 0;
    }
}
```

## 4.4 Règle de fidélité

**Fichier :** `Rules/RegleFidelite.cs`

Accorde une remise de 5 % aux clients fidèles depuis au moins deux ans.

```csharp
using Projet5_MoteurRegles.Models;

namespace Projet5_MoteurRegles.Rules;

public class RegleFidelite : IRegle
{
    public string Nom => "Remise fidélité";

    public decimal Evaluer(Client client, decimal montantCommande)
    {
        if (client.AnneesFidelite >= 2)
        {
            return 5;
        }

        return 0;
    }
}
```

## 4.5 Règle VIP

**Fichier :** `Rules/RegleVIP.cs`

Accorde une remise de 20 % aux clients VIP.

```csharp
using Projet5_MoteurRegles.Models;

namespace Projet5_MoteurRegles.Rules;

public class RegleVIP : IRegle
{
    public string Nom => "Remise VIP";

    public decimal Evaluer(Client client, decimal montantCommande)
    {
        if (client.EstVIP)
        {
            return 20;
        }

        return 0;
    }
}
```

## 4.6 Règle du montant minimum

**Fichier :** `Rules/RegleMontantMinimum.cs`

Empêche l'application d'accorder une remise lorsque la commande est inférieure à 100 CHF.

```csharp
using Projet5_MoteurRegles.Models;

namespace Projet5_MoteurRegles.Rules;

public class RegleMontantMinimum : IRegle
{
    public string Nom => "Montant minimum";

    public decimal Evaluer(Client client, decimal montantCommande)
    {
        if (montantCommande < 100)
        {
            return -1;
        }

        return 0;
    }
}
```

## 4.7 Règle des grosses commandes

**Fichier :** `Rules/RegleGrosseCommande.cs`

Accorde une remise spéciale de 25 % lorsque la commande atteint au moins 2 000 CHF.

```csharp
using Projet5_MoteurRegles.Models;

namespace Projet5_MoteurRegles.Rules;

public class RegleGrosseCommande : IRegle
{
    public string Nom => "Remise grosse commande";

    public decimal Evaluer(Client client, decimal montantCommande)
    {
        if (montantCommande >= 2000)
        {
            return 25;
        }

        return 0;
    }
}
```

# 5. Développement du moteur de règles

**Fichier :** `Engine/MoteurRegles.cs`

Le moteur est la partie centrale de l'application.

Il permet :

1. De parcourir les règles commerciales.
2. De vérifier les conditions bloquantes.
3. De calculer les différentes remises.
4. De sélectionner la meilleure remise disponible.

```csharp
using Projet5_MoteurRegles.Models;
using Projet5_MoteurRegles.Rules;

namespace Projet5_MoteurRegles.Engine;

public class MoteurRegles
{
    private readonly List<IRegle> _regles;

    public MoteurRegles(List<IRegle> regles)
    {
        _regles = regles;
    }

    public decimal CalculerRemise(Client client, decimal montantCommande)
    {
        foreach (IRegle regle in _regles)
        {
            decimal resultat = regle.Evaluer(client, montantCommande);

            if (resultat < 0)
            {
                Console.WriteLine($"Commande refusée : {regle.Nom}");
                return 0;
            }
        }

        decimal meilleureRemise = 0;

        foreach (IRegle regle in _regles)
        {
            decimal remise = regle.Evaluer(client, montantCommande);

            if (remise > meilleureRemise)
            {
                meilleureRemise = remise;
            }
        }

        return meilleureRemise;
    }
}
```

# 6. Programme principal

**Fichier :** `Program.cs`

Le programme principal permet à l'utilisateur de saisir les informations du client et de sa commande.

Il affiche ensuite le résultat du calcul.

```csharp
using Projet5_MoteurRegles.Models;
using Projet5_MoteurRegles.Rules;
using Projet5_MoteurRegles.Engine;

List<IRegle> regles = new List<IRegle>
{
    new RegleMontant(),
    new RegleFidelite(),
    new RegleVIP(),
    new RegleMontantMinimum(),
    new RegleGrosseCommande()
};

MoteurRegles moteur = new MoteurRegles(regles);

bool continuer = true;

while (continuer)
{
    Console.WriteLine("\n===== MOTEUR DE REGLES COMMERCIALES =====");
    Console.WriteLine("1. Calculer une remise");
    Console.WriteLine("2. Quitter");
    Console.Write("Votre choix : ");

    string? choix = Console.ReadLine();

    switch (choix)
    {
        case "1":

            Console.Write("\nNom du client : ");
            string nom = Console.ReadLine() ?? "";

            Console.Write("Anciennete du client (annees) : ");

            if (!int.TryParse(Console.ReadLine(), out int anciennete)
                || anciennete < 0)
            {
                Console.WriteLine("Anciennete invalide.");
                break;
            }

            Console.Write("Le client est-il VIP ? (oui/non) : ");
            bool estVIP = (Console.ReadLine() ?? "")
                .Trim()
                .Equals("oui", StringComparison.OrdinalIgnoreCase);

            Console.Write("Montant de la commande (CHF) : ");

            if (!decimal.TryParse(Console.ReadLine(), out decimal montant)
                || montant < 0)
            {
                Console.WriteLine("Montant invalide.");
                break;
            }

            Client client = new Client(nom, anciennete, estVIP);

            decimal remise = moteur.CalculerRemise(client, montant);

            if (montant < 100)
            {
                break;
            }

            decimal montantRemise = montant * remise / 100;
            decimal montantFinal = montant - montantRemise;

            Console.WriteLine("\n===== RESULTAT =====");
            Console.WriteLine($"Client : {client.Nom}");
            Console.WriteLine($"Remise accordee : {remise}%");
            Console.WriteLine($"Montant de la remise : {montantRemise:F2} CHF");
            Console.WriteLine($"Montant final : {montantFinal:F2} CHF");

            break;

        case "2":
            continuer = false;
            Console.WriteLine("Fermeture de l'application.");
            break;

        default:
            Console.WriteLine("Choix invalide.");
            break;
    }
}
```

# 7. Tests manuels

**Fichier :** `Tests/TestsManuels.md`

Les tests permettent de vérifier le bon fonctionnement de toutes les règles.

| Test | Ancienneté | VIP | Commande | Résultat attendu |
|---|---:|---|---:|---|
| 1 | 0 an | Non | 80 CHF | Refusée |
| 2 | 0 an | Non | 200 CHF | 0 % |
| 3 | 0 an | Non | 600 CHF | 10 % |
| 4 | 3 ans | Non | 200 CHF | 5 % |
| 5 | 0 an | Oui | 200 CHF | 20 % |
| 6 | 3 ans | Oui | 1 200 CHF | 20 % |
| 7 | 0 an | Non | 1 000 CHF | 15 % |
| 8 | 0 an | Non | 2 000 CHF | 25 % |

## 7.1 Résultats des tests

Les sept premiers tests ont été exécutés avec succès.

Le huitième test vérifie également la nouvelle règle des grosses commandes.

# 8. Extensibilité du moteur

L'extensibilité permet d'ajouter de nouvelles règles commerciales sans devoir modifier le fonctionnement interne du moteur.

## 8.1 Principe

Toutes les règles implémentent l'interface `IRegle`.

Le moteur utilise cette interface pour évaluer chaque règle.

Cela permet de séparer les règles métier du fonctionnement du moteur.

## 8.2 Ajouter une nouvelle règle

Pour ajouter une nouvelle règle, il suffit de :

1. Créer une nouvelle classe dans le dossier `Rules`.
2. Implémenter l'interface `IRegle`.
3. Définir les conditions commerciales.
4. Ajouter la nouvelle règle dans la liste du programme principal.

## 8.3 Exemple

La règle `RegleGrosseCommande` accorde une remise de 25 % pour une commande d'au moins 2 000 CHF.

Elle a été ajoutée sans modifier le fichier `MoteurRegles.cs`.

C'est une démonstration de l'extensibilité du système.

# 9. Technologies utilisées

| Technologie | Utilisation |
|---|---|
| C# | Langage de programmation |
| .NET | Environnement d'exécution |
| Visual Studio Code | Éditeur de code |
| Interfaces | Structure commune des règles |
| Classes | Organisation du programme |
| List | Stockage des règles |
| Conditions if | Évaluation des règles |
| Boucles foreach | Parcours des règles |
| decimal | Calcul des montants et remises |

# 10. Conclusion

Ce projet a permis de développer un moteur de règles métier en C# capable d'automatiser l'attribution de remises commerciales.

Le programme utilise plusieurs classes et une interface commune afin de rendre le système modulaire et extensible.

Les différents tests réalisés ont permis de vérifier le fonctionnement des règles commerciales, la sélection de la meilleure remise et le refus des commandes inférieures au montant minimum.

L'ajout de la règle des grosses commandes a démontré qu'il est possible de faire évoluer le système sans modifier le moteur existant.

Le projet répond ainsi aux principaux objectifs pédagogiques : conception orientée objet, évaluation de règles métier, tests et extensibilité.