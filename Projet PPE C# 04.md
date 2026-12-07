---
title: Projet PPE C# 04

---

# Projet 4 — Application de gestion de stock avec interface graphique (C#)

**Cours :** Algorithmique orientée C#  
**Classe :** E1A  
**Environnement :** Visual Studio Code  
**Technologie :** C# / Windows Forms  
**Projet :** Gestion de stock

---

# 1. Objectif du projet

L'objectif est de développer une application de gestion de stock avec une interface graphique simple et intuitive.

L'utilisateur doit pouvoir :

- Consulter les produits dans un tableau.
- Ajouter un produit.
- Modifier un produit existant.
- Supprimer un produit.
- Rechercher un produit par son nom.
- Enregistrer les produits dans un fichier JSON.
- Charger les produits depuis ce fichier au démarrage.

Le projet est actuellement en cours de développement.

---

# 2. Environnement de développement

## Logiciels et outils utilisés

| Outil | Utilisation |
|---|---|
| Visual Studio Code | Édition du code |
| C# | Langage de programmation |
| .NET SDK 10.0.404 | Compilation et exécution |
| Windows Forms | Création de l'interface graphique |
| JSON | Sauvegarde des données |
| PowerShell | Exécution des commandes |

## Création du projet

Commande utilisée :

```powershell
dotnet new winforms -n GestionStockGUI
```

## Structure du projet

```text
Projet PPE bibliothèque/
│
├── GestionStockGUI/
│   │
│   ├── bin/
│   ├── obj/
│   │
│   ├── Form1.cs
│   ├── Form1.Designer.cs
│   ├── Produit.cs
│   ├── GestionFichier.cs
│   ├── Program.cs
│   └── GestionStockGUI.csproj
│
└── autres fichiers et projets
```

---

# 3. Configuration du projet

Fichier : `GestionStockGUI.csproj`

```xml
<Project Sdk="Microsoft.NET.Sdk">
  <PropertyGroup>
    <OutputType>WinExe</OutputType>
    <TargetFramework>net10.0-windows</TargetFramework>
    <Nullable>enable</Nullable>
    <UseWindowsForms>true</UseWindowsForms>
    <ImplicitUsings>enable</ImplicitUsings>
  </PropertyGroup>
</Project>
```

Cette configuration permet d'utiliser Windows Forms avec .NET 10.

## Fichier Program.cs

```csharp
using System;
using System.Windows.Forms;

namespace GestionStockGUI;

static class Program
{
    [STAThread]
    static void Main()
    {
        ApplicationConfiguration.Initialize();
        Application.Run(new Form1());
    }
}
```

Ce fichier démarre l'application et ouvre la fenêtre principale `Form1`.

---

# 4. Création de l'interface graphique

Fichier : `Form1.cs`

La fenêtre principale contient :

- Un titre : GESTION DE STOCK.
- Une zone de recherche.
- Un tableau de produits.
- Un bouton Ajouter.
- Un bouton Modifier.
- Un bouton Supprimer.

## Configuration de la fenêtre

```csharp
Text = "Gestion de stock";
Size = new Size(1000, 650);
StartPosition = FormStartPosition.CenterScreen;
MinimumSize = new Size(800, 500);
BackColor = Color.White;
```

## Création du tableau

```csharp
private DataGridView tableau = new DataGridView();
```

Configuration du tableau :

```csharp
tableau.Location = new Point(30, 100);
tableau.Size = new Size(920, 400);

tableau.AutoSizeColumnsMode =
    DataGridViewAutoSizeColumnsMode.Fill;

tableau.AllowUserToAddRows = false;
tableau.ReadOnly = true;

tableau.SelectionMode =
    DataGridViewSelectionMode.FullRowSelect;

tableau.MultiSelect = false;
```

Création des colonnes :

```csharp
tableau.Columns.Add("ID", "ID");
tableau.Columns.Add("Nom", "Nom du produit");
tableau.Columns.Add("Quantite", "Quantité");
tableau.Columns.Add("Prix", "Prix (CHF)");
```

---

# 5. Fonctionnalité Ajouter

Le bouton Ajouter ouvre une nouvelle fenêtre contenant trois champs :

- Nom du produit.
- Quantité.
- Prix.

L'utilisateur doit remplir les champs avant de valider.

## Vérification du nom

```csharp
string nom = txtNom.Text.Trim();

if (string.IsNullOrWhiteSpace(nom))
{
    MessageBox.Show("Veuillez saisir un nom.");
    return;
}
```

Cette vérification empêche l'ajout d'un produit sans nom.

## Vérification de la quantité

```csharp
if (!int.TryParse(txtQuantite.Text, out int quantite)
    || quantite < 0)
{
    MessageBox.Show("Quantité invalide.");
    return;
}
```

Cette vérification empêche les quantités invalides ou négatives.

## Vérification du prix

Dans la version actuelle du code d'ajout :

```csharp
if (!decimal.TryParse(txtPrix.Text, out decimal prix)
    || prix < 0)
{
    MessageBox.Show("Prix invalide.");
    return;
}
```

Une version avec gestion des virgules et des points sera à harmoniser avec celle utilisée dans la modification.

## Génération automatique de l'identifiant

```csharp
int nouvelId = 1;

foreach (DataGridViewRow ligne in tableau.Rows)
{
    int id = Convert.ToInt32(ligne.Cells["ID"].Value);
    nouvelId = Math.Max(nouvelId, id + 1);
}
```

L'identifiant est calculé automatiquement à partir des produits déjà présents.

## Ajout dans le tableau

```csharp
tableau.Rows.Add(
    nouvelId,
    nom,
    quantite,
    prix.ToString("F2")
);

MessageBox.Show("Produit ajouté avec succès !");
```

---

# 6. Fonctionnalité Modifier

Le bouton Modifier permet de sélectionner un produit et de modifier ses informations.

Avant l'ouverture de la fenêtre :

```csharp
if (tableau.SelectedRows.Count == 0)
{
    MessageBox.Show("Veuillez sélectionner un produit.");
    return;
}

DataGridViewRow ligne = tableau.SelectedRows[0];
```

Les champs sont préremplis avec les informations du produit sélectionné.

Exemple :

```csharp
txtNom.Text = ligne.Cells["Nom"].Value?.ToString() ?? "";

txtQuantite.Text =
    ligne.Cells["Quantite"].Value?.ToString() ?? "";

txtPrix.Text =
    ligne.Cells["Prix"].Value?.ToString() ?? "";
```

## Vérification du prix

```csharp
string prixTexte = txtPrix.Text.Trim().Replace(',', '.');

if (!decimal.TryParse(
    prixTexte,
    NumberStyles.AllowDecimalPoint |
    NumberStyles.AllowLeadingSign,
    CultureInfo.InvariantCulture,
    out decimal prix) || prix < 0)
{
    MessageBox.Show("Prix invalide.");
    return;
}
```

## Mise à jour des informations

```csharp
ligne.Cells["Nom"].Value = nom;
ligne.Cells["Quantite"].Value = quantite;
ligne.Cells["Prix"].Value = prix.ToString("F2");

MessageBox.Show("Produit modifié avec succès !");
```

---

# 7. Fonctionnalité Supprimer

Le bouton Supprimer permet de retirer un produit du tableau.

## Vérification de la sélection

```csharp
if (tableau.SelectedRows.Count == 0)
{
    MessageBox.Show("Veuillez sélectionner un produit.");
    return;
}
```

## Demande de confirmation

```csharp
DialogResult resultat = MessageBox.Show(
    "Voulez-vous vraiment supprimer ce produit ?",
    "Confirmation",
    MessageBoxButtons.YesNo,
    MessageBoxIcon.Warning
);
```

## Suppression

```csharp
if (resultat == DialogResult.Yes)
{
    tableau.Rows.Remove(tableau.SelectedRows[0]);

    MessageBox.Show("Produit supprimé avec succès !");
}
```

La suppression nécessite une confirmation pour éviter les erreurs de manipulation.

---

# 8. Fonctionnalité Recherche

Une zone de texte permet de rechercher un produit par son nom.

## Création de la zone de recherche

```csharp
TextBox txtRecherche = new TextBox();

txtRecherche.Location = new Point(30, 100);
txtRecherche.Size = new Size(300, 30);

txtRecherche.PlaceholderText =
    "Rechercher un produit...";

Controls.Add(txtRecherche);
```

## Recherche automatique

```csharp
txtRecherche.TextChanged += (sender, e) =>
{
    foreach (DataGridViewRow ligne in tableau.Rows)
    {
        if (ligne.IsNewRow) continue;

        string nom = ligne.Cells[1].Value?.ToString() ?? "";

        ligne.Visible = nom.Contains(
            txtRecherche.Text,
            StringComparison.OrdinalIgnoreCase
        );
    }
};
```

La recherche fonctionne automatiquement pendant la saisie.

`StringComparison.OrdinalIgnoreCase` permet de ne pas tenir compte des majuscules et minuscules.

---

# 9. Classe Produit

Fichier : `Produit.cs`

Cette classe représente un produit dans l'application.

```csharp
namespace GestionStockGUI;

public class Produit
{
    public int Id { get; set; }

    public string Nom { get; set; } = "";

    public int Quantite { get; set; }

    public decimal Prix { get; set; }
}
```

## Explication

| Propriété | Type | Description |
|---|---|---|
| Id | int | Identifiant du produit |
| Nom | string | Nom du produit |
| Quantite | int | Quantité disponible |
| Prix | decimal | Prix du produit |

La classe permet de représenter les produits sous forme d'objets C#.

---

# 10. Classe GestionFichier

Fichier : `GestionFichier.cs`

Cette classe permet de sauvegarder et de charger les produits au format JSON.

```csharp
using System.Text.Json;

namespace GestionStockGUI;

public class GestionFichier
{
    private static string chemin = "stock.json";

    // Enregistrer les produits
    public static void Sauvegarder(List<Produit> produits)
    {
        string json = JsonSerializer.Serialize(
            produits,
            new JsonSerializerOptions { WriteIndented = true }
        );

        File.WriteAllText(chemin, json);
    }

    // Charger les produits
    public static List<Produit> Charger()
    {
        if (!File.Exists(chemin))
        {
            return new List<Produit>();
        }

        string json = File.ReadAllText(chemin);

        return JsonSerializer.Deserialize<List<Produit>>(json)
               ?? new List<Produit>();
    }
}
```

## Explication des méthodes

### Sauvegarder()

- Convertit la liste de produits en JSON.
- Écrit les données dans le fichier `stock.json`.
- Utilise `WriteIndented = true` pour rendre le fichier lisible.

### Charger()

- Vérifie si le fichier existe.
- Lit son contenu.
- Convertit les données JSON en liste de produits.
- Retourne une liste vide si le fichier n'existe pas.

**Attention :** les méthodes de sauvegarde et de chargement sont créées, mais leur intégration complète avec les opérations Ajouter, Modifier et Supprimer reste à réaliser.

---

# 11. Chargement des produits au démarrage

La prochaine étape consiste à remplacer les trois produits de démonstration par un chargement depuis le fichier JSON.

Les anciennes lignes :

```csharp
tableau.Rows.Add("1", "Clavier", "15", "49.90");
tableau.Rows.Add("2", "Souris", "20", "24.90");
tableau.Rows.Add("3", "Écran", "8", "199.90");
```

Doivent être remplacées par :

```csharp
ChargerProduits();
```

Méthode à ajouter dans `Form1.cs` :

```csharp
private void ChargerProduits()
{
    List<Produit> produits = GestionFichier.Charger();

    if (produits.Count == 0)
    {
        produits = new List<Produit>
        {
            new Produit
            {
                Id = 1,
                Nom = "Clavier",
                Quantite = 15,
                Prix = 49.90m
            },

            new Produit
            {
                Id = 2,
                Nom = "Souris",
                Quantite = 20,
                Prix = 24.90m
            },

            new Produit
            {
                Id = 3,
                Nom = "Écran",
                Quantite = 8,
                Prix = 199.90m
            }
        };

        GestionFichier.Sauvegarder(produits);
    }

    foreach (Produit produit in produits)
    {
        tableau.Rows.Add(
            produit.Id,
            produit.Nom,
            produit.Quantite,
            produit.Prix.ToString(
                "F2",
                CultureInfo.InvariantCulture
            )
        );
    }
}
```

Cette étape est proposée, mais son fonctionnement reste à vérifier.

---

# 12. Compilation et lancement

Comme le projet contient plusieurs dossiers, il faut préciser le chemin du fichier `.csproj`.

## Compiler

```powershell
dotnet build .\GestionStockGUI\GestionStockGUI.csproj
```

## Lancer

```powershell
dotnet run --project .\GestionStockGUI\GestionStockGUI.csproj
```

Une compilation réussie doit afficher :

```text
Build succeeded.
0 Error(s)
```

## Actualiser VS Code

Si VS Code affiche des erreurs alors que la compilation réussit :

1. Appuyer sur `Ctrl + Maj + P`.
2. Rechercher `Developer: Reload Window`.
3. Appuyer sur Entrée.
4. Attendre le rechargement.

Cette opération a permis de faire disparaître les 75 erreurs d'analyse affichées dans VS Code.

---

# 13. Tests déjà effectués

| Test | Résultat |
|---|---|
| Ouverture de la fenêtre | Réussi |
| Affichage du tableau | Réussi |
| Ajout d'un produit | Réussi |
| Modification d'un produit | Réussi |
| Suppression d'un produit | Réussi |
| Confirmation avant suppression | Réussi |
| Recherche par nom | Réussi |
| Compilation du projet | Réussi |
| Affichage de 0 erreur dans VS Code | Réussi |
| Sauvegarde JSON complète | À tester |
| Chargement JSON au démarrage | À tester |

---

# 14. Travail restant

Les prochaines étapes du projet sont :

- [ ] Vérifier le chargement des produits depuis `stock.json`.
- [ ] Sauvegarder automatiquement après un ajout.
- [ ] Sauvegarder automatiquement après une modification.
- [ ] Sauvegarder automatiquement après une suppression.
- [ ] Vérifier que les produits restent présents après fermeture et réouverture.
- [ ] Vérifier la gestion des erreurs de lecture du fichier JSON.
- [ ] Corriger le chevauchement éventuel entre la recherche et le tableau.
- [ ] Effectuer les tests finaux.
- [ ] Réaliser des captures d'écran de l'application.
- [ ] Préparer la documentation finale et la présentation du projet.

---

# 15. État actuel du projet

**Fonctionnalités réalisées :**

- Interface graphique Windows Forms.
- Tableau de gestion des produits.
- Ajout de produits.
- Modification de produits.
- Suppression avec confirmation.
- Recherche automatique.
- Classe `Produit`.
- Classe `GestionFichier`.
- Première préparation de la sauvegarde JSON.

**Le projet n'est pas encore terminé.** La priorité est maintenant de connecter correctement le tableau au fichier JSON afin que les données soient conservées entre les lancements de l'application.
