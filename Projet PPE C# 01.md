---
title: Projet PPE C# 01

---

# Projet 1 - Application de gestion d'une bibliothèque (console)

**1. Modéliser les classes nécessaires.**
![2026-11-30_10h00_09](https://hackmd.io/_uploads/Sy4Qj2cyml.png)

**2. Implémenter l'ajout et la liste des livres.**

- J'ai ajouter cette ligne de code tout en haut de Program.cs

List<Livre> livres = new List<Livre>();

![2026-11-30_10h07_21](https://hackmd.io/_uploads/r1EAn39y7e.png)
    
- J'ai ajouter ce code dans la liste livre

bool continuer = true;

while (continuer)
{
    Console.WriteLine("\n=== BIBLIOTHEQUE ===");
    Console.WriteLine("1. Ajouter un livre");
    Console.WriteLine("2. Afficher les livres");
    Console.WriteLine("0. Quitter");
    Console.Write("Votre choix : ");

    string choix = Console.ReadLine();

    switch (choix)
    {
        case "1":
            AjouterLivre();
            break;

        case "2":
            AfficherLivres();
            break;

        case "0":
            continuer = false;
            break;

        default:
            Console.WriteLine("Choix invalide.");
            break;
    }
}
    
- J'ai ajouter ce code pour implémenter l'ajout d'un livre
    
void AjouterLivre()
{
    Console.Write("ID du livre : ");
    int id = int.Parse(Console.ReadLine());

    Console.Write("Titre du livre : ");
    string titre = Console.ReadLine();

    Console.Write("Auteur du livre : ");
    string auteur = Console.ReadLine();

    Livre nouveauLivre = new Livre(id, titre, auteur);

    livres.Add(nouveauLivre);

    Console.WriteLine("Livre ajoute avec succes !");
}
    
- J'ai ajouter ce code pour implémenter l'affichage des livres
    
void AfficherLivres()
{
    Console.WriteLine("\n=== LISTE DES LIVRES ===");

    if (livres.Count == 0)
    {
        Console.WriteLine("Aucun livre dans la bibliotheque.");
    }
    else
    {
        foreach (Livre livre in livres)
        {
            Console.WriteLine("----------------------");
            Console.WriteLine("ID : " + livre.Id);
            Console.WriteLine("Titre : " + livre.Titre);
            Console.WriteLine("Auteur : " + livre.Auteur);
            Console.WriteLine("Disponible : " + livre.Disponible);
        }
    }
}

**3. Implémenter l'emprunt et le retour d'un livre**

- J'ai ajouter ce code à côté de la liste "livres"
![2026-11-30_10h13_28](https://hackmd.io/_uploads/BkVS0hck7x.png)

- J'ai ajouter ces deux lignes dans le while, où il faut afficher le menu
Console.WriteLine("3. Emprunter un livre");
Console.WriteLine("4. Retourner un livre");
    
![2026-11-30_11h29_33](https://hackmd.io/_uploads/ry07gC9kQg.png)

- J'ai ajouter ces codes dans le switch (choix)
    
![2026-11-30_11h31_38](https://hackmd.io/_uploads/r1MogAcJme.png)

- J'ai ajouter cette ligne de code pour savoir qui emprunte le livre
    
![2026-11-30_11h34_10](https://hackmd.io/_uploads/BJbtb0cJXg.png)
    
- J'ai ajouter ces lignes de codes pour créer la méthode EmprunterLivre
    
![2026-11-30_11h37_43](https://hackmd.io/_uploads/S1i5GR5JXg.png)
![2026-11-30_11h37_58](https://hackmd.io/_uploads/H1ejMRckme.png)

- J'ai ajouter ces lignes de codes pour créer la méthode RetournerLivre
    
![2026-11-30_11h42_07](https://hackmd.io/_uploads/rk8Gm0qyml.png)

**4. Gérer les cas d'erreur (livre déjà emprunté)**
    
- J'ai ajouter ce code pour savoir si le livre est disponible ou non
    
![2026-11-30_11h48_04](https://hackmd.io/_uploads/HkeuuVR5J7e.png)

**5. Tester le programme avec plusieurs scénarios**

1. Ajouter deux livres:
    
![2026-12-02_10h49_42](https://hackmd.io/_uploads/S1NRKwTkQx.png)

2. Empêcher les doublons:
    
![2026-12-02_10h50_52](https://hackmd.io/_uploads/rJ5-qv6y7g.png)

3. Emprunter un livre:
    
![2026-12-02_10h52_11](https://hackmd.io/_uploads/BknIcPTkme.png)

4. Emprunter un livre déjà emprunté:
    
![2026-12-02_10h53_05](https://hackmd.io/_uploads/Sk6tqD6y7g.png)
