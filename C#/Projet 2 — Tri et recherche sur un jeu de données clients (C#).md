---
title: Projet 2 — Tri et recherche sur un jeu de données clients (C#)
tags: [C#]

---

# Projet 2 — Tri et recherche sur un jeu de données clients (C#)
---

## 1. Objectif

Trier et rechercher dans une liste de plusieurs centaines de clients, puis comparer **mes algorithmes** avec les **méthodes natives C#**.

---

## 2. Préparer l'environnement

1. Installer le **.NET SDK** : https://dotnet.microsoft.com/download
2. Ouvrir **Visual Studio Code**
3. Installer l'extension **C# Dev Kit** (onglet Extensions `Ctrl+Shift+X`)
4. Vérifier dans un terminal :

```bash
dotnet --version
```

---

## 3. Créer le projet

Dans le terminal de VS Code (`Ctrl+ù` ou `Terminal > Nouveau terminal`) :

```bash
dotnet new console -n TriRechercheClients
cd TriRechercheClients
code .
```

Structure finale :

```
TriRechercheClients/
├── Client.cs
├── GenerateurClients.cs
├── Tri.cs
├── Recherche.cs
└── Program.cs
```

Pour créer un fichier : clic droit dans l'explorateur > **Nouveau fichier**.

---

## 4. Étape 1 — Le jeu de données clients

**Client.cs**

```csharp
public class Client
{
    public int Id { get; set; }
    public string Nom { get; set; } = "";
    public string Ville { get; set; } = "";
}
```

**GenerateurClients.cs**

```csharp
public static class GenerateurClients
{
    private static string[] noms = { "Martin", "Dupont", "Silva", "Rossi", "Muller",
                                     "Favre", "Bernard", "Costa", "Petit", "Moreau" };
    private static string[] villes = { "Genève", "Lausanne", "Thônex", "Carouge", "Nyon" };

    public static Client[] Generer(int nombre)
    {
        Random random = new Random(42); // même graine = mêmes données à chaque test
        Client[] clients = new Client[nombre];

        for (int i = 0; i < nombre; i++)
        {
            clients[i] = new Client
            {
                Id = i + 1,
                Nom = noms[random.Next(noms.Length)] + random.Next(10000).ToString("D4"),
                Ville = villes[random.Next(villes.Length)]
            };
        }
        return clients;
    }
}
```

---

## 5. Étape 2 — Tri manuel (tri par insertion)

**Tri.cs**

```csharp
public static class Tri
{
    // Trie le tableau par Nom, sans utiliser Array.Sort
    public static void TriInsertion(Client[] tableau)
    {
        for (int i = 1; i < tableau.Length; i++)
        {
            Client cle = tableau[i];
            int j = i - 1;

            while (j >= 0 && string.CompareOrdinal(tableau[j].Nom, cle.Nom) > 0)
            {
                tableau[j + 1] = tableau[j];
                j--;
            }
            tableau[j + 1] = cle;
        }
    }
}
```

---

## 6. Étape 3 — Recherches manuelles

**Recherche.cs**

```csharp
public static class Recherche
{
    // Recherche linéaire : fonctionne sur un tableau non trié
    public static int Lineaire(Client[] tableau, string nom)
    {
        for (int i = 0; i < tableau.Length; i++)
        {
            if (tableau[i].Nom == nom) return i;
        }
        return -1;
    }

    // Recherche dichotomique : le tableau DOIT être trié par Nom
    public static int Dichotomique(Client[] tableau, string nom)
    {
        int gauche = 0;
        int droite = tableau.Length - 1;

        while (gauche <= droite)
        {
            int milieu = (gauche + droite) / 2;
            int comparaison = string.CompareOrdinal(tableau[milieu].Nom, nom);

            if (comparaison == 0) return milieu;
            if (comparaison < 0) gauche = milieu + 1;
            else droite = milieu - 1;
        }
        return -1;
    }
}
```

---

## 7. Étape 4 — Comparer les temps d'exécution

**Program.cs** (remplacer tout le contenu)

```csharp
using System.Diagnostics;

double Mesurer(Action action)
{
    Stopwatch chrono = Stopwatch.StartNew();
    action();
    chrono.Stop();
    return chrono.Elapsed.TotalMilliseconds;
}

int[] tailles = { 500, 5000 };

Console.WriteLine("Taille | Tri manuel | Array.Sort | Lin. x1000 | Dicho x1000 | List.Find x1000");

foreach (int n in tailles)
{
    Client[] original = GenerateurClients.Generer(n);
    Client[] copieManuel = (Client[])original.Clone();
    Client[] copieNatif = (Client[])original.Clone();
    List<Client> liste = original.ToList();
    string cible = original[n - 1].Nom;

    // --- Tris ---
    double triManuel = Mesurer(() => Tri.TriInsertion(copieManuel));
    double triNatif = Mesurer(() =>
        Array.Sort(copieNatif, (a, b) => string.CompareOrdinal(a.Nom, b.Nom)));

    // --- Recherches (répétées 1000 fois car une seule est trop rapide à mesurer) ---
    double lineaire = Mesurer(() =>
    {
        for (int k = 0; k < 1000; k++) Recherche.Lineaire(original, cible);
    });
    double dicho = Mesurer(() =>
    {
        for (int k = 0; k < 1000; k++) Recherche.Dichotomique(copieManuel, cible);
    });
    double find = Mesurer(() =>
    {
        for (int k = 0; k < 1000; k++) liste.Find(c => c.Nom == cible);
    });

    Console.WriteLine($"{n,6} | {triManuel,10:F3} | {triNatif,10:F3} | {lineaire,10:F3} | {dicho,11:F3} | {find,15:F3}");
}
```

Lancer le programme :

```bash
dotnet run
```
---

## 8. Étape 5 — Documenter les résultats

### Tableau comparatif

| Taille | Tri manuel (ms) | Array.Sort (ms) | Recherche linéaire ×1000 (ms) | Recherche dichotomique ×1000 (ms) | List.Find ×1000 (ms) |
|-------:|----------------:|----------------:|------------------------------:|----------------------------------:|---------------------:|
| 500|0,439| 0,193| 1,985| 0,095|3,229|
| 5000|32,931|0,781|33,657|0,049|40,227|

![Capture d'écran 2026-12-02 092053](https://hackmd.io/_uploads/Hy5QrLa1me.png)

### Note explicative sur les complexités

| Algorithme | Complexité théorique |
|---|---|
| Tri par insertion | O(n²) (pire cas), O(n) si déjà trié |
| Array.Sort (natif) | O(n log n) |
| Recherche linéaire / List.Find | O(n) |
| Recherche dichotomique | O(log n) |

---

## 9. Problèmes fréquents

| Problème | Solution |
|---|---|
| `dotnet` n'est pas reconnu | Réinstaller le .NET SDK, puis redémarrer VS Code |
| Dichotomie renvoie `-1` | Le tableau n'est pas trié (ou mauvaise comparaison) |
| Temps à `0,000` | Augmenter le nombre de clients ou le nombre de répétitions |
| Erreur `ToList` | Vérifier `using System.Linq;` en haut de `Program.cs` |