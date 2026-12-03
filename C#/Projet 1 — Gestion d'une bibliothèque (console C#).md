---
title: Projet 1 — Gestion d'une bibliothèque (console C#)
tags: [C#]

---

# Projet 1 — Gestion d'une bibliothèque (console C#)
---

## 1. Préparer l'environnement

1. Installer le **SDK .NET** (https://dotnet.microsoft.com/download).
2. Installer **Visual Studio Code**.
3. Dans VS Code, installer l'extension **C# Dev Kit** (Extensions → `Ctrl+Shift+X`).
4. Vérifier l'installation dans un terminal :

```bash
dotnet --version
```

## 2. Créer le projet

```bash
mkdir Bibliotheque
cd Bibliotheque
dotnet new console
code .
```

Pour lancer le programme à tout moment :

```bash
dotnet run
```

Structure finale visée :

```
Bibliotheque/
├── Program.cs
├── Livre.cs
├── Membre.cs
├── Emprunt.cs
└── Bibliotheque.cs
```

---

## 3. Étape 1 — Modéliser les classes

Créer un fichier par classe (clic droit dans l'explorateur → *New File*).

### Livre.cs

```csharp
// Représente un livre de la bibliothèque
public class Livre
{
    public int Id { get; }
    public string Titre { get; }
    public string Auteur { get; }
    public bool EstDisponible { get; set; } = true; // true = peut être emprunté

    public Livre(int id, string titre, string auteur)
    {
        Id = id;
        Titre = titre;
        Auteur = auteur;
    }

    public override string ToString()
    {
        string etat = EstDisponible ? "Disponible" : "Emprunté";
        return $"[{Id}] {Titre} - {Auteur} ({etat})";
    }
}
```

### Membre.cs

```csharp
// Représente un membre de l'association
public class Membre
{
    public int Id { get; }
    public string Nom { get; }

    public Membre(int id, string nom)
    {
        Id = id;
        Nom = nom;
    }

    public override string ToString() => $"[{Id}] {Nom}";
}
```

### Emprunt.cs

```csharp
// Représente un emprunt : un membre emprunte un livre
public class Emprunt
{
    public Livre Livre { get; }
    public Membre Membre { get; }
    public DateTime DateEmprunt { get; }
    public DateTime? DateRetour { get; set; } // null = pas encore rendu

    public Emprunt(Livre livre, Membre membre)
    {
        Livre = livre;
        Membre = membre;
        DateEmprunt = DateTime.Now;
    }
}
```

---

## 4. Étape 2 — Ajouter et lister les livres

### Bibliotheque.cs

```csharp
// Classe principale qui gère les livres, membres et emprunts
public class Bibliotheque
{
    private List<Livre> livres = new List<Livre>();
    private List<Membre> membres = new List<Membre>();
    private List<Emprunt> emprunts = new List<Emprunt>();

    private int prochainIdLivre = 1;
    private int prochainIdMembre = 1;

    // Ajoute un livre au catalogue
    public void AjouterLivre(string titre, string auteur)
    {
        livres.Add(new Livre(prochainIdLivre, titre, auteur));
        prochainIdLivre++;
        Console.WriteLine("Livre ajouté.");
    }

    // Affiche tous les livres
    public void ListerLivres()
    {
        if (livres.Count == 0)
        {
            Console.WriteLine("Aucun livre dans la bibliothèque.");
            return;
        }
        foreach (Livre l in livres)
        {
            Console.WriteLine(l);
        }
    }

    // Ajoute un membre
    public void AjouterMembre(string nom)
    {
        membres.Add(new Membre(prochainIdMembre, nom));
        prochainIdMembre++;
        Console.WriteLine("Membre ajouté.");
    }

    // Affiche tous les membres
    public void ListerMembres()
    {
        foreach (Membre m in membres)
        {
            Console.WriteLine(m);
        }
    }
}
```

---

## 5. Étapes 3 et 4 — Emprunter, retourner, gérer les erreurs

Ajouter ces deux méthodes **dans la classe `Bibliotheque`** :

```csharp
    // Emprunter un livre
    public void Emprunter(int idLivre, int idMembre)
    {
        Livre? livre = livres.Find(l => l.Id == idLivre);
        Membre? membre = membres.Find(m => m.Id == idMembre);

        // Cas d'erreur : élément introuvable
        if (livre == null)
        {
            Console.WriteLine("Erreur : ce livre n'existe pas.");
            return;
        }
        if (membre == null)
        {
            Console.WriteLine("Erreur : ce membre n'existe pas.");
            return;
        }

        // Cas d'erreur : livre déjà emprunté
        if (!livre.EstDisponible)
        {
            Console.WriteLine("Erreur : ce livre est déjà emprunté.");
            return;
        }

        livre.EstDisponible = false;
        emprunts.Add(new Emprunt(livre, membre));
        Console.WriteLine($"{membre.Nom} a emprunté « {livre.Titre} ».");
    }

    // Retourner un livre
    public void Retourner(int idLivre)
    {
        Livre? livre = livres.Find(l => l.Id == idLivre);

        if (livre == null)
        {
            Console.WriteLine("Erreur : ce livre n'existe pas.");
            return;
        }

        // Cas d'erreur : le livre n'est pas emprunté
        if (livre.EstDisponible)
        {
            Console.WriteLine("Erreur : ce livre n'est pas emprunté.");
            return;
        }

        Emprunt? emprunt = emprunts.Find(e => e.Livre.Id == idLivre && e.DateRetour == null);
        if (emprunt != null)
        {
            emprunt.DateRetour = DateTime.Now;
        }
        livre.EstDisponible = true;
        Console.WriteLine($"« {livre.Titre} » a été retourné.");
    }
```

---

## 6. Le menu principal

### Program.cs (remplacer tout le contenu)

```csharp
Bibliotheque biblio = new Bibliotheque();
bool continuer = true;

while (continuer)
{
    Console.WriteLine("\n=== BIBLIOTHEQUE ===");
    Console.WriteLine("1. Ajouter un livre");
    Console.WriteLine("2. Lister les livres");
    Console.WriteLine("3. Ajouter un membre");
    Console.WriteLine("4. Lister les membres");
    Console.WriteLine("5. Emprunter un livre");
    Console.WriteLine("6. Retourner un livre");
    Console.WriteLine("0. Quitter");
    Console.Write("Votre choix : ");
    string? choix = Console.ReadLine();

    switch (choix)
    {
        case "1":
            Console.Write("Titre : ");
            string titre = Console.ReadLine() ?? "";
            Console.Write("Auteur : ");
            string auteur = Console.ReadLine() ?? "";
            biblio.AjouterLivre(titre, auteur);
            break;
        case "2":
            biblio.ListerLivres();
            break;
        case "3":
            Console.Write("Nom du membre : ");
            biblio.AjouterMembre(Console.ReadLine() ?? "");
            break;
        case "4":
            biblio.ListerMembres();
            break;
        case "5":
            Console.Write("ID du livre : ");
            int idL = int.Parse(Console.ReadLine() ?? "0");
            Console.Write("ID du membre : ");
            int idM = int.Parse(Console.ReadLine() ?? "0");
            biblio.Emprunter(idL, idM);
            break;
        case "6":
            Console.Write("ID du livre : ");
            biblio.Retourner(int.Parse(Console.ReadLine() ?? "0"));
            break;
        case "0":
            continuer = false;
            break;
        default:
            Console.WriteLine("Choix invalide.");
            break;
    }
}
```

> 💡 `int.Parse` plante si l'utilisateur tape des lettres. Pour aller plus loin, remplacer par `int.TryParse`.

---

## 7. Étape 5 — Tester (jeu de tests manuels)

Lancer `dotnet run` et remplir ce tableau dans le rapport :

| N° | Scénario | Actions | Résultat attendu | Résultat obtenu | Capture d'écran|
|----|----------|---------|------------------|-----------------|------|
| 1 | Ajouter un livre | Choix 1 → « Dune » / « Herbert » | « Livre ajouté. » |Livre ajouté. |![Capture d'écran 2026-11-30 092318](https://hackmd.io/_uploads/SJrcM2qy7x.png)|
| 2 | Lister les livres | Choix 2 | Dune apparaît « Disponible » | Disponible|![Capture d'écran 2026-11-30 092422](https://hackmd.io/_uploads/S1NRGhqJXe.png)|
| 3 | Ajouter un membre | Choix 3 → « Alice » | « Membre ajouté. » |Membre ajouté. | ![Capture d'écran 2026-11-30 092553](https://hackmd.io/_uploads/Bkr7mh9yml.png)|
| 4 | Emprunt normal | Choix 5 → livre 1, membre 1 | « Alice a emprunté Dune » |Alice a emprunté Dune |![Capture d'écran 2026-11-30 093101](https://hackmd.io/_uploads/S1S84hckQl.png)|
| 5 | Livre déjà emprunté | Choix 5 → livre 1, membre 1 | « Erreur : ce livre est déjà emprunté. » |Erreur : ce livre est déjà emprunté. |![Capture d'écran 2026-11-30 093158](https://hackmd.io/_uploads/HkE9Vnqy7l.png)|
| 6 | Livre inexistant | Choix 5 → livre 99, membre 1 | « Erreur : ce livre n'existe pas. » |Erreur : ce livre n'existe pas. |![Capture d'écran 2026-11-30 093303](https://hackmd.io/_uploads/Sk1CNnqyme.png)|
| 7 | Membre inexistant | Choix 5 → livre 1, membre 99 | « Erreur : ce membre n'existe pas. » |Erreur : ce membre n'existe pas. |![Capture d'écran 2026-11-30 093452](https://hackmd.io/_uploads/H1hNS3qJ7x.png)|
| 8 | Retour normal | Choix 6 → livre 1 | « Dune a été retourné. » |Dune a été retourné.| ![Capture d'écran 2026-11-30 093533](https://hackmd.io/_uploads/B1BPr39Jmx.png)|
| 9 | Retour d'un livre non emprunté | Choix 6 → livre 1 | « Erreur : ce livre n'est pas emprunté. » |Erreur : ce livre n'est pas emprunté. |![Capture d'écran 2026-11-30 093624](https://hackmd.io/_uploads/ry_9B25yQg.png)|
| 10 | Liste vide | Lancer sans rien ajouter, choix 2 | « Aucun livre dans la bibliothèque. » |Aucun livre dans la bibliothèque. |![Capture d'écran 2026-11-30 093717](https://hackmd.io/_uploads/Hya6Sh9k7l.png)|

---

## 8. Diagramme de classes

Version Mermaid :

```mermaid
classDiagram
    class Livre {
        +int Id
        +string Titre
        +string Auteur
        +bool EstDisponible
    }
    class Membre {
        +int Id
        +string Nom
    }
    class Emprunt {
        +Livre Livre
        +Membre Membre
        +DateTime DateEmprunt
        +DateTime? DateRetour
    }
    class Bibliotheque {
        -List~Livre~ livres
        -List~Membre~ membres
        -List~Emprunt~ emprunts
        +AjouterLivre()
        +ListerLivres()
        +AjouterMembre()
        +ListerMembres()
        +Emprunter()
        +Retourner()
    }
    Bibliotheque "1" --> "*" Livre
    Bibliotheque "1" --> "*" Membre
    Bibliotheque "1" --> "*" Emprunt
    Emprunt --> Livre
    Emprunt --> Membre
```

---