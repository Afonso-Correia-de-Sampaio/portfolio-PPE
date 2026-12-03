---
title: Projet 3 — Gestion de stock avec fichier (C#)
tags: [C#]

---

# Projet 3 — Gestion de stock avec fichier (C#)
---

## 1. Objectif

Créer une application console C# qui permet de :

- **consulter** le stock
- **ajouter** un produit
- **retirer** une quantité (ou supprimer un produit)
- **sauvegarder** les données dans un fichier `stock.csv`
- **recharger** automatiquement ce fichier au démarrage

---

## 2. Prérequis

-  [.NET SDK](https://dotnet.microsoft.com/download) installé
-  Visual Studio Code installé
-  Extension **C# Dev Kit** installée dans VS Code

Vérifier l'installation dans un terminal :

```bash
dotnet --version
```

---

## 3. Créer le projet

```bash
dotnet new console -n GestionStock
cd GestionStock
code .
```

Dans VS Code, créer deux nouveaux fichiers à côté de `Program.cs` :

```
GestionStock/
├── Produit.cs
├── Stock.cs
├── Program.cs
└── stock.csv      (créé automatiquement au 1er lancement)
```

---

## 4. Format du fichier de persistance (à documenter)

Fichier : `stock.csv` — une ligne par produit, séparateur `;`

| Colonne    | Type    | Description              |
|------------|---------|--------------------------|
| `Id`       | entier  | Identifiant unique       |
| `Nom`      | texte   | Nom du produit           |
| `Quantite` | entier  | Quantité en stock        |
| `Prix`     | décimal | Prix unitaire (point `.`)|

Exemple :

```csv
Id;Nom;Quantite;Prix
1;Stylo bleu;50;1.20
2;Cahier A4;30;3.50
3;Classeur;12;4.90
```

> La première ligne est l'en-tête, elle est ignorée au chargement.

---

## 5. Classe `Produit`

Fichier **Produit.cs**

```csharp
using System.Globalization;

namespace GestionStock;

public class Produit
{
    public int Id { get; set; }
    public string Nom { get; set; }
    public int Quantite { get; set; }
    public decimal Prix { get; set; }

    public Produit(int id, string nom, int quantite, decimal prix)
    {
        Id = id;
        Nom = nom;
        Quantite = quantite;
        Prix = prix;
    }

    // Produit -> ligne de texte pour le fichier
    public string VersLigneCsv()
    {
        return $"{Id};{Nom};{Quantite};{Prix.ToString(CultureInfo.InvariantCulture)}";
    }

    // Ligne de texte du fichier -> Produit
    public static Produit DepuisLigneCsv(string ligne)
    {
        string[] parties = ligne.Split(';');
        return new Produit(
            int.Parse(parties[0]),
            parties[1],
            int.Parse(parties[2]),
            decimal.Parse(parties[3], CultureInfo.InvariantCulture)
        );
    }

    public override string ToString()
    {
        return $"[{Id}] {Nom} | Qté : {Quantite} | Prix : {Prix:F2} CHF";
    }
}
```

---

## 6. Classe `Stock`

Fichier **Stock.cs**

```csharp
namespace GestionStock;

public class Stock
{
    private List<Produit> _produits = new List<Produit>();
    private string _cheminFichier;

    public Stock(string cheminFichier)
    {
        _cheminFichier = cheminFichier;
    }

    // ---------- CRUD ----------

    public void Ajouter(string nom, int quantite, decimal prix)
    {
        int nouvelId = _produits.Count == 0 ? 1 : _produits.Max(p => p.Id) + 1;
        _produits.Add(new Produit(nouvelId, nom, quantite, prix));
    }

    public void Consulter()
    {
        if (_produits.Count == 0)
        {
            Console.WriteLine("Le stock est vide.");
            return;
        }

        foreach (Produit p in _produits)
        {
            Console.WriteLine(p);
        }
    }

    public bool Retirer(int id, int quantite)
    {
        Produit? produit = _produits.FirstOrDefault(p => p.Id == id);

        if (produit == null)
        {
            Console.WriteLine("Produit introuvable.");
            return false;
        }
        if (quantite > produit.Quantite)
        {
            Console.WriteLine("Stock insuffisant.");
            return false;
        }

        produit.Quantite -= quantite;
        return true;
    }

    public bool Supprimer(int id)
    {
        Produit? produit = _produits.FirstOrDefault(p => p.Id == id);

        if (produit == null)
        {
            Console.WriteLine("Produit introuvable.");
            return false;
        }

        _produits.Remove(produit);
        return true;
    }

    // ---------- Persistance ----------

    public void Sauvegarder()
    {
        List<string> lignes = new List<string> { "Id;Nom;Quantite;Prix" };

        foreach (Produit p in _produits)
        {
            lignes.Add(p.VersLigneCsv());
        }

        File.WriteAllLines(_cheminFichier, lignes);
    }

    public void Charger()
    {
        if (!File.Exists(_cheminFichier))
        {
            Console.WriteLine("Aucun fichier trouvé : démarrage avec un stock vide.");
            return;
        }

        string[] lignes = File.ReadAllLines(_cheminFichier);

        // On commence à 1 pour ignorer l'en-tête
        for (int i = 1; i < lignes.Length; i++)
        {
            if (string.IsNullOrWhiteSpace(lignes[i])) continue;

            try
            {
                _produits.Add(Produit.DepuisLigneCsv(lignes[i]));
            }
            catch (Exception)
            {
                Console.WriteLine($"Ligne {i + 1} invalide, ignorée.");
            }
        }

        Console.WriteLine($"{_produits.Count} produit(s) chargé(s).");
    }
}
```

---

## 7. Programme principal (menu)

Fichier **Program.cs** (remplacer tout le contenu)

```csharp
using System.Globalization;
using GestionStock;

Stock stock = new Stock("stock.csv");
stock.Charger();   // chargement au démarrage

bool continuer = true;

while (continuer)
{
    Console.WriteLine();
    Console.WriteLine("=== GESTION DE STOCK ===");
    Console.WriteLine("1. Consulter le stock");
    Console.WriteLine("2. Ajouter un produit");
    Console.WriteLine("3. Retirer une quantité");
    Console.WriteLine("4. Supprimer un produit");
    Console.WriteLine("0. Quitter");
    Console.Write("Votre choix : ");

    string? choix = Console.ReadLine();

    switch (choix)
    {
        case "1":
            stock.Consulter();
            break;

        case "2":
            Console.Write("Nom : ");
            string nom = Console.ReadLine() ?? "";
            int qte = LireEntier("Quantité : ");
            decimal prix = LireDecimal("Prix : ");
            stock.Ajouter(nom, qte, prix);
            stock.Sauvegarder();
            Console.WriteLine("Produit ajouté.");
            break;

        case "3":
            int idRetrait = LireEntier("Id du produit : ");
            int qteRetrait = LireEntier("Quantité à retirer : ");
            if (stock.Retirer(idRetrait, qteRetrait))
            {
                stock.Sauvegarder();
                Console.WriteLine("Quantité retirée.");
            }
            break;

        case "4":
            int idSuppr = LireEntier("Id du produit à supprimer : ");
            if (stock.Supprimer(idSuppr))
            {
                stock.Sauvegarder();
                Console.WriteLine("Produit supprimé.");
            }
            break;

        case "0":
            stock.Sauvegarder();
            continuer = false;
            Console.WriteLine("Au revoir !");
            break;

        default:
            Console.WriteLine("Choix invalide.");
            break;
    }
}

// ---------- Fonctions de saisie sécurisée ----------

static int LireEntier(string message)
{
    int valeur;
    Console.Write(message);
    while (!int.TryParse(Console.ReadLine(), out valeur) || valeur < 0)
    {
        Console.Write("Valeur invalide, recommencez : ");
    }
    return valeur;
}

static decimal LireDecimal(string message)
{
    decimal valeur;
    Console.Write(message);
    while (!decimal.TryParse(
        (Console.ReadLine() ?? "").Replace(',', '.'),
        NumberStyles.Number,
        CultureInfo.InvariantCulture,
        out valeur) || valeur < 0)
    {
        Console.Write("Valeur invalide, recommencez : ");
    }
    return valeur;
}
```

---

## 8. Lancer l'application

Dans le terminal de VS Code (`Ctrl + ù` ou `Ctrl + J`) :

```bash
dotnet run
```

Le fichier `stock.csv` apparaît dans le dossier du projet après le premier ajout.

---

## 9. Tester la persistance

| # | Action | Résultat attendu |
|---|--------|------------------|
| 1 | Lancer le programme, choisir **1** | « Aucun fichier trouvé » / stock vide |
| 2 | Ajouter 3 produits (choix **2**) | Messages « Produit ajouté » |
| 3 | Choisir **1** | Les 3 produits s'affichent |
| 4 | Retirer une quantité (choix **3**) | Quantité mise à jour |
| 5 | Ouvrir `stock.csv` dans VS Code | Le contenu correspond au stock |
| 6 | Quitter (choix **0**) | « Au revoir ! » |
| 7 | **Relancer** `dotnet run` | « 3 produit(s) chargé(s) » |
| 8 | Choisir **1** | Les mêmes données qu'avant la fermeture |

1.![Capture d'écran 2026-12-03 090440](https://hackmd.io/_uploads/SygdsGiCk7g.png)

2.![Capture d'écran 2026-12-03 090108](https://hackmd.io/_uploads/r1GC-sRkXg.png)

3.![Capture d'écran 2026-12-03 085746](https://hackmd.io/_uploads/Bkc-Zs0JXe.png)

4.![Capture d'écran 2026-12-03 090015](https://hackmd.io/_uploads/r1l1jbiCkQg.png)

5.![Capture d'écran 2026-12-03 085902](https://hackmd.io/_uploads/Hy8dbiRJXe.png)

6.![Capture d'écran 2026-12-03 090148](https://hackmd.io/_uploads/r1qeGiAJ7l.png)

7.![Capture d'écran 2026-12-03 090217](https://hackmd.io/_uploads/rk9ffjRJXg.png)

8.![Capture d'écran 2026-12-03 090251](https://hackmd.io/_uploads/HJK4ziR1mx.png)

---

## 10. Problèmes fréquents

| Problème | Solution |
|----------|----------|
| `dotnet` n'est pas reconnu | Réinstaller le SDK .NET puis rouvrir VS Code |
| Le fichier `stock.csv` est introuvable | Il est créé dans le dossier du projet, lancer `dotnet run` depuis ce dossier |
| Erreur au chargement d'une ligne | Vérifier que chaque ligne a 4 colonnes séparées par `;` |
| Prix mal lu (virgule/point) | Dans le fichier, toujours utiliser le point `.` |