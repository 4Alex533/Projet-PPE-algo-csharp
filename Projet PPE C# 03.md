---
title: Projet PPE C# 03

---

# Projet 3 — Application de gestion de stock en C\#

## 1. Présentation du projet

**Environnement :**

- Langage : C#
- Éditeur : Visual Studio Code
- Type d'application : Console
- Sauvegarde des données : fichier JSON

**Objectif :**

Développer une petite application permettant de gérer les produits d'un stock commercial.

L'application permet de :

- Ajouter un produit.
- Afficher les produits.
- Rechercher un produit.
- Modifier un produit.
- Supprimer un produit.
- Retirer une quantité du stock.
- Sauvegarder les données dans un fichier JSON.
- Charger automatiquement les données au démarrage.

---

## 2. Création du projet

Dans le terminal de Visual Studio Code, nous avons utilisé les commandes suivantes :

```bash
dotnet new console -n GestionStock
cd GestionStock
code .
```

Ces commandes permettent de :

1. Créer un projet console C#.
2. Entrer dans le dossier du projet.
3. Ouvrir le projet dans Visual Studio Code.

## 3. Organisation des fichiers

Le projet contient les fichiers suivants :

```text
GestionStock/
│
├── Program.cs
├── Produit.cs
├── Stock.cs
├── stock.json
└── GestionStock.csproj
```

| Fichier             | Rôle                                                               |
| ------------------- | ------------------------------------------------------------------ |
| Program.cs          | Contient le menu principal et les interactions avec l'utilisateur. |
| Produit.cs          | Définit les caractéristiques d'un produit.                         |
| Stock.cs            | Contient les opérations de gestion du stock.                       |
| stock.json          | Enregistre les produits et leurs informations.                     |
| GestionStock.csproj | Contient la configuration du projet C#.                            |

---

## 4. Création de la classe Produit

Dans `Produit.cs`, nous avons créé la classe qui représente un produit.

```csharp
public class Produit
{
    public int Id { get; set; }
    public string Nom { get; set; }
    public double Prix { get; set; }
    public int Quantite { get; set; }

    public Produit(int id, string nom, double prix, int quantite)
    {
        Id = id;
        Nom = nom;
        Prix = prix;
        Quantite = quantite;
    }
}
```

### Explication

Chaque produit possède quatre propriétés :

- `Id` : identifiant unique du produit.
- `Nom` : nom du produit.
- `Prix` : prix du produit.
- `Quantite` : quantité disponible en stock.

Le constructeur permet de créer un produit en renseignant directement ses informations.

---

## 5. Création de la classe Stock

Dans `Stock.cs`, nous avons créé la classe qui gère les produits.

### 5.1 Imports et liste des produits

```csharp
using System;
using System.Collections.Generic;
using System.IO;
using System.Text.Json;

public class Stock
{
    private List<Produit> produits = new List<Produit>();
```

La liste `produits` permet de conserver les produits en mémoire pendant l'exécution de l'application.

### 5.2 Ajouter un produit

```csharp
public void AjouterProduit(Produit produit)
{
    produits.Add(produit);
    Sauvegarder();
    Console.WriteLine("Produit ajouté avec succès !");
}
```

Cette méthode ajoute un produit à la liste puis sauvegarde automatiquement le stock.

### 5.3 Afficher les produits

```csharp
public void AfficherProduits()
{
    if (produits.Count == 0)
    {
        Console.WriteLine("Le stock est vide.");
        return;
    }

    foreach (Produit produit in produits)
    {
        Console.WriteLine(
            $"ID : {produit.Id} | " +
            $"Nom : {produit.Nom} | " +
            $"Prix : {produit.Prix} CHF | " +
            $"Quantité : {produit.Quantite}"
        );
    }
}
```

Cette méthode affiche tous les produits enregistrés.

Si la liste est vide, un message indique que le stock est vide.

### 5.4 Rechercher un produit

```csharp
public Produit? RechercherProduit(int id)
{
    return produits.Find(p => p.Id == id);
}
```

Cette méthode recherche un produit à partir de son identifiant.

Si aucun produit ne correspond, elle retourne `null`.

### 5.5 Supprimer un produit

```csharp
public void SupprimerProduit(int id)
{
    Produit? produit = RechercherProduit(id);

    if (produit == null)
    {
        Console.WriteLine("Produit introuvable.");
        return;
    }

    produits.Remove(produit);
    Sauvegarder();

    Console.WriteLine("Produit supprimé avec succès !");
}
```

Cette méthode recherche le produit, le supprime s'il existe et sauvegarde les modifications.

### 5.6 Modifier un produit

```csharp
public void ModifierProduit(int id, string nom, double prix, int quantite)
{
    Produit? produit = RechercherProduit(id);

    if (produit == null)
    {
        Console.WriteLine("Produit introuvable.");
        return;
    }

    produit.Nom = nom;
    produit.Prix = prix;
    produit.Quantite = quantite;

    Sauvegarder();

    Console.WriteLine("Produit modifié avec succès !");
}
```

Cette méthode permet de modifier le nom, le prix et la quantité d'un produit existant.

### 5.7 Retirer une quantité du stock

```csharp
public void RetirerStock(int id, int quantite)
{
    Produit? produit = RechercherProduit(id);

    if (produit == null)
    {
        Console.WriteLine("Produit introuvable.");
        return;
    }

    if (quantite <= 0 || quantite > produit.Quantite)
    {
        Console.WriteLine("Quantité invalide ou stock insuffisant.");
        return;
    }

    produit.Quantite -= quantite;

    Sauvegarder();

    Console.WriteLine("Retrait effectué avec succès !");
}
```

Cette méthode permet de diminuer la quantité disponible.

Elle vérifie que :

- Le produit existe.
- La quantité demandée est supérieure à zéro.
- La quantité demandée ne dépasse pas le stock disponible.

### 5.8 Sauvegarder les données en JSON

```csharp
public void Sauvegarder()
{
    string json = JsonSerializer.Serialize(
        produits,
        new JsonSerializerOptions { WriteIndented = true }
    );

    File.WriteAllText("stock.json", json);

    Console.WriteLine("Stock sauvegardé avec succès !");
}
```

Cette méthode transforme la liste des produits en texte JSON et l'enregistre dans `stock.json`.

L'option `WriteIndented = true` permet d'obtenir un fichier plus lisible.

### 5.9 Charger les données au démarrage

```csharp
public void Charger()
{
    if (File.Exists("stock.json"))
    {
        string json = File.ReadAllText("stock.json");

        produits = JsonSerializer.Deserialize<List<Produit>>(json)
                   ?? new List<Produit>();

        Console.WriteLine("Stock chargé avec succès !");
    }
    else
    {
        Console.WriteLine("Aucun fichier de stock trouvé.");
    }
}
```

Cette méthode vérifie si le fichier JSON existe.

S'il existe, les produits sont chargés dans la liste. Sinon, l'application indique qu'aucun fichier n'a été trouvé.

---

## 6. Gestion du menu principal

Dans `Program.cs`, nous avons créé un menu permettant à l'utilisateur de choisir les opérations.

Le programme commence par charger le stock :

```csharp
Stock stock = new Stock();
stock.Charger();
```

### Gestion des prix décimaux

Nous avons rencontré un problème lors de la saisie d'un prix comme `49.90`.

Pour accepter les virgules et les points, nous avons ajouté :

```csharp
using System.Globalization;
```

Puis utilisé cette conversion :

```csharp
double prix = double.Parse(
    Console.ReadLine()!.Replace(',', '.'),
    CultureInfo.InvariantCulture
);
```

Pour modifier un prix, nous utilisons la même méthode :

```csharp
double nouveauPrix = double.Parse(
    Console.ReadLine()!.Replace(',', '.'),
    CultureInfo.InvariantCulture
);
```

Cela permet de saisir un prix comme `49.90` ou `49,90`.

### Structure du menu

Le menu comporte les choix suivants :

| Choix | Fonctionnalité                |
| ----- | ----------------------------- |
| 1     | Ajouter un produit            |
| 2     | Afficher les produits         |
| 3     | Rechercher un produit         |
| 4     | Modifier un produit           |
| 5     | Supprimer un produit          |
| 6     | Retirer une quantité du stock |
| 0     | Quitter l'application         |

Les choix sont traités avec une structure `switch` dans une boucle `do...while`.

---

## 7. Fonctionnement de la sauvegarde JSON

Le fichier `stock.json` conserve les données des produits.

Exemple de contenu :

```json
[
  {
    "Id": 1,
    "Nom": "Clavier",
    "Prix": 49.9,
    "Quantite": 10
  },
  {
    "Id": 2,
    "Nom": "Souris",
    "Prix": 29.9,
    "Quantite": 15
  }
]
```

Les valeurs ci-dessus sont un exemple de format.

### Fonctionnement

1. L'utilisateur ajoute ou modifie un produit.
2. La méthode `Sauvegarder()` est appelée.
3. Les données sont écrites dans `stock.json`.
4. Lorsque l'application redémarre, `Charger()` lit le fichier.
5. Les produits précédemment enregistrés réapparaissent.

**Résultat obtenu :** nous avons vérifié que les produits restaient présents après avoir fermé puis relancé l'application.

---

## 8. Problèmes rencontrés et corrections

| Problème                                   | Correction                                             |
| ------------------------------------------ | ------------------------------------------------------ |
| Avertissements jaunes dans le code         | Correction de certaines déclarations avec `?` et `!`.  |
| Produit potentiellement introuvable        | Utilisation de `Produit?` pour gérer le retour `null`. |
| Erreur lors de la saisie d'un prix décimal | Utilisation de `CultureInfo.InvariantCulture`.         |
| Fichier JSON absent au début               | Création automatique lors de la première sauvegarde.   |
| Données perdues après fermeture            | Ajout de la sauvegarde et du chargement automatique.   |

Après les corrections, la compilation a été vérifiée avec :

```bash
dotnet build
```

Le résultat obtenu était :

```text
0 Warning(s)
0 Error(s)
```

---

## 9. Tests à réaliser

Voici le tableau des tests manuels à compléter avec les résultats obtenus.

| N° | Test                                     | Résultat attendu                            |
| -- | ---------------------------------------- | ------------------------------------------- |
| 1  | Ajouter un produit                       | Le produit est ajouté.                      |
| 2  | Afficher les produits                    | Les produits sont affichés.                 |
| 3  | Rechercher un ID existant                | Le produit est retrouvé.                    |
| 4  | Rechercher un ID inexistant              | Message « Produit introuvable ».            |
| 5  | Modifier un produit                      | Les informations sont modifiées.            |
| 6  | Supprimer un produit                     | Le produit est supprimé.                    |
| 7  | Retirer une quantité valide              | La quantité diminue.                        |
| 8  | Retirer une quantité supérieure au stock | Message d'erreur.                           |
| 9  | Fermer et relancer l'application         | Les données sont conservées.                |
| 10 | Consulter stock.json                     | Les données sont présentes dans le fichier. |

*Les résultats des tests autres que la sauvegarde après redémarrage restent à confirmer.*

---


## 10. Conclusion

Ce projet m'a permis de mettre en pratique plusieurs notions de programmation orientée objet en C#.

J'ai appris à :

- Créer et utiliser des classes.
- Déclarer des propriétés et des constructeurs.
- Manipuler une liste d'objets.
- Utiliser des méthodes pour gérer des données.
- Effectuer des recherches et des modifications.
- Gérer certaines erreurs.
- Lire et écrire des fichiers.
- Utiliser le format JSON pour conserver les données.

**Le résultat est une application console permettant de gérer un stock de produits et de conserver les données entre plusieurs exécutions.**
