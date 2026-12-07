---
title: Projet 5 — Moteur de règles simple (C# / VS Code)

---

# Projet 5 — Moteur de règles simple (C# / Visual Studio Code)
---

## 1. Objectif

Créer une application console C# qui décide si une commande donne droit à une remise, en appliquant une **liste de règles**. Ajouter une règle ne doit **pas** obliger à modifier le moteur ni les anciennes règles.

**Livrables**
-  Code source du moteur de règles
-  Jeu de tests (plusieurs cas)
-  Documentation d'extensibilité

---

## 2. Prérequis

- [.NET SDK 8](https://dotnet.microsoft.com/download) installé
- Visual Studio Code + extension **C# Dev Kit**
- Vérifier dans un terminal :

```bash
dotnet --version
```

---

## 3. Étape 1 — Définir le cas métier avec le formateur

À valider avec le formateur avant de coder. Exemple proposé :

Une commande est **éligible à la remise** si **toutes** les règles sont respectées :

| # | Règle | Condition |
|---|-------|-----------|
| 1 | Montant minimum | Montant ≥ 100 CHF |
| 2 | Client majeur | Âge ≥ 18 ans |
| 3 | Ancienneté | Client depuis ≥ 6 mois |

---

## 4. Étape 2 — Créer le projet dans VS Code

Dans un terminal (dossier de travail de votre choix) :

```bash
mkdir MoteurRegles
cd MoteurRegles
dotnet new sln -n MoteurRegles
dotnet new console -n MoteurRegles
dotnet new xunit -n MoteurRegles.Tests
dotnet sln add MoteurRegles/MoteurRegles.csproj
dotnet sln add MoteurRegles.Tests/MoteurRegles.Tests.csproj
dotnet add MoteurRegles.Tests/MoteurRegles.Tests.csproj reference MoteurRegles/MoteurRegles.csproj
code .
```

Structure attendue :

```text
MoteurRegles/
├── MoteurRegles.sln
├── MoteurRegles/            (application console)
│   ├── Commande.cs
│   ├── IRegle.cs
│   ├── Regles/
│   │   ├── MontantMinimumRegle.cs
│   │   ├── ClientMajeurRegle.cs
│   │   └── AncienneteRegle.cs
│   ├── ResultatEvaluation.cs
│   ├── MoteurDeRegles.cs
│   └── Program.cs
└── MoteurRegles.Tests/      (tests)
    └── MoteurDeReglesTests.cs
```

Créer ensuite le dossier `Regles` dans `MoteurRegles/`.

---

## 5. Étape 3 — Concevoir la structure

Idée : **une règle = une classe** qui respecte une interface commune. Le moteur ne connaît que l'interface.

```text
IRegle  <──  MontantMinimumRegle
        <──  ClientMajeurRegle
        <──  AncienneteRegle
        <──  (futures règles...)

MoteurDeRegles  contient une liste de IRegle
```

### 5.1 Les données d'entrée — `Commande.cs`

```csharp
namespace MoteurRegles;

public class Commande
{
    public int Age { get; set; }
    public int AncienneteMois { get; set; }
    public decimal Montant { get; set; }
}
```

### 5.2 L'interface — `IRegle.cs`

```csharp
namespace MoteurRegles;

public interface IRegle
{
    string Nom { get; }
    bool Evaluer(Commande commande);
}
```

### 5.3 Les règles — dossier `Regles`

**`MontantMinimumRegle.cs`**

```csharp
namespace MoteurRegles;

public class MontantMinimumRegle : IRegle
{
    private readonly decimal _montantMin;

    public MontantMinimumRegle(decimal montantMin)
    {
        _montantMin = montantMin;
    }

    public string Nom => $"Montant minimum de {_montantMin} CHF";

    public bool Evaluer(Commande commande)
    {
        return commande.Montant >= _montantMin;
    }
}
```

**`ClientMajeurRegle.cs`**

```csharp
namespace MoteurRegles;

public class ClientMajeurRegle : IRegle
{
    public string Nom => "Client majeur (18 ans minimum)";

    public bool Evaluer(Commande commande)
    {
        return commande.Age >= 18;
    }
}
```

**`AncienneteRegle.cs`**

```csharp
namespace MoteurRegles;

public class AncienneteRegle : IRegle
{
    private readonly int _moisMin;

    public AncienneteRegle(int moisMin)
    {
        _moisMin = moisMin;
    }

    public string Nom => $"Ancienneté minimum de {_moisMin} mois";

    public bool Evaluer(Commande commande)
    {
        return commande.AncienneteMois >= _moisMin;
    }
}
```

---

## 6. Étape 4 — Implémenter le moteur

### 6.1 Le résultat — `ResultatEvaluation.cs`

```csharp
namespace MoteurRegles;

public class ResultatEvaluation
{
    public List<string> ReglesEchouees { get; } = new();

    public bool Eligible => ReglesEchouees.Count == 0;
}
```

### 6.2 Le moteur — `MoteurDeRegles.cs`

```csharp
namespace MoteurRegles;

public class MoteurDeRegles
{
    private readonly List<IRegle> _regles = new();

    public void AjouterRegle(IRegle regle)
    {
        _regles.Add(regle);
    }

    public ResultatEvaluation Evaluer(Commande commande)
    {
        var resultat = new ResultatEvaluation();

        foreach (var regle in _regles)
        {
            if (!regle.Evaluer(commande))
            {
                resultat.ReglesEchouees.Add(regle.Nom);
            }
        }

        return resultat;
    }
}
```

### 6.3 Le programme — `Program.cs`

```csharp
using MoteurRegles;

var moteur = new MoteurDeRegles();
moteur.AjouterRegle(new MontantMinimumRegle(100));
moteur.AjouterRegle(new ClientMajeurRegle());
moteur.AjouterRegle(new AncienneteRegle(6));

var commandes = new List<Commande>
{
    new Commande { Age = 30, AncienneteMois = 12, Montant = 150 },
    new Commande { Age = 16, AncienneteMois = 12, Montant = 150 },
    new Commande { Age = 30, AncienneteMois = 2,  Montant = 50 }
};

foreach (var commande in commandes)
{
    var resultat = moteur.Evaluer(commande);

    Console.WriteLine($"Commande de {commande.Montant} CHF, client de {commande.Age} ans, {commande.AncienneteMois} mois d'ancienneté");

    if (resultat.Eligible)
    {
        Console.WriteLine("  -> Remise accordée");
    }
    else
    {
        Console.WriteLine("  -> Remise refusée :");
        foreach (var nom in resultat.ReglesEchouees)
        {
            Console.WriteLine($"     - {nom}");
        }
    }
}
```

**Lancer le programme** (terminal VS Code, à la racine) :

```bash
dotnet run --project MoteurRegles
```

![Capture d'écran 2026-12-07 092649](https://hackmd.io/_uploads/rkZy01Vl7l.png)


---

## 7. Étape 5 — Tester avec plusieurs jeux de données

Remplacer le contenu de `MoteurRegles.Tests/UnitTest1.cs` (ou renommer le fichier en `MoteurDeReglesTests.cs`) :

```csharp
using MoteurRegles;
using Xunit;

namespace MoteurRegles.Tests;

public class MoteurDeReglesTests
{
    private MoteurDeRegles CreerMoteur()
    {
        var moteur = new MoteurDeRegles();
        moteur.AjouterRegle(new MontantMinimumRegle(100));
        moteur.AjouterRegle(new ClientMajeurRegle());
        moteur.AjouterRegle(new AncienneteRegle(6));
        return moteur;
    }

    [Fact]
    public void CommandeValide_EstEligible()
    {
        var commande = new Commande { Age = 30, AncienneteMois = 12, Montant = 150 };
        Assert.True(CreerMoteur().Evaluer(commande).Eligible);
    }

    [Fact]
    public void ClientMineur_EstRefuse()
    {
        var commande = new Commande { Age = 16, AncienneteMois = 12, Montant = 150 };
        Assert.False(CreerMoteur().Evaluer(commande).Eligible);
    }

    [Fact]
    public void MontantTropBas_EstRefuse()
    {
        var commande = new Commande { Age = 30, AncienneteMois = 12, Montant = 99 };
        Assert.False(CreerMoteur().Evaluer(commande).Eligible);
    }

    [Fact]
    public void AncienneteInsuffisante_EstRefuse()
    {
        var commande = new Commande { Age = 30, AncienneteMois = 2, Montant = 150 };
        Assert.False(CreerMoteur().Evaluer(commande).Eligible);
    }

    [Fact]
    public void ValeursLimites_SontAcceptees()
    {
        var commande = new Commande { Age = 18, AncienneteMois = 6, Montant = 100 };
        Assert.True(CreerMoteur().Evaluer(commande).Eligible);
    }

    [Fact]
    public void PlusieursRegles_NonRespectees_SontToutesListees()
    {
        var commande = new Commande { Age = 16, AncienneteMois = 2, Montant = 50 };
        var resultat = CreerMoteur().Evaluer(commande);
        Assert.Equal(3, resultat.ReglesEchouees.Count);
    }
}
```

**Lancer les tests** :

```bash
dotnet test
```

### Tableau des cas testés (à compléter pour le rendu)

| Cas | Âge | Ancienneté (mois) | Montant | Résultat attendu |
|-----|-----|-------------------|---------|------------------|
| Valide | 30 | 12 | 150 | ✅ Éligible |
| Mineur | 16 | 12 | 150 | ❌ Refusé |
| Montant bas | 30 | 12 | 99 | ❌ Refusé |
| Peu d'ancienneté | 30 | 2 | 150 | ❌ Refusé |
| Valeurs limites | 18 | 6 | 100 | ✅ Éligible |
| Tout échoue | 16 | 2 | 50 | ❌ 3 règles échouées |

---

## 8. Étape 6 — Documenter l'extensibilité

### Comment ajouter une nouvelle règle

**Exemple : « le client doit avoir une commande de moins de 1000 CHF »**

1. Créer un nouveau fichier dans `Regles/`, par exemple `MontantMaximumRegle.cs`
2. Implémenter l'interface `IRegle` :

```csharp
namespace MoteurRegles;

public class MontantMaximumRegle : IRegle
{
    private readonly decimal _montantMax;

    public MontantMaximumRegle(decimal montantMax)
    {
        _montantMax = montantMax;
    }

    public string Nom => $"Montant maximum de {_montantMax} CHF";

    public bool Evaluer(Commande commande)
    {
        return commande.Montant <= _montantMax;
    }
}
```

3. L'enregistrer dans `Program.cs` :

```csharp
moteur.AjouterRegle(new MontantMaximumRegle(1000));
```

4. Ajouter un test dans `MoteurDeReglesTests.cs`

![Capture d'écran 2026-12-07 093706](https://hackmd.io/_uploads/BJPBgl4lQe.png)


### Pourquoi ça ne casse rien

- Le moteur (`MoteurDeRegles`) ne connaît que `IRegle`, jamais les règles précises → **aucune modification du moteur**.
- Les anciennes règles ne sont pas touchées → **pas de régression**.
- Chaque règle est testable séparément.
- On peut changer un seuil sans modifier la classe (ex. `new AncienneteRegle(12)`).
---