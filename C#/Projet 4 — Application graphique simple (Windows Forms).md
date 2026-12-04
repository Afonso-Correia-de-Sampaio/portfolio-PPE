---
title: Projet 4 — Application graphique simple (Windows Forms)

---

# Projet 4 — Application avec interface graphique simple (Windows Forms)
---
 
## 1. Objectif
 
Créer une **fenêtre** pour que quelqu'un qui ne connaît pas l'informatique puisse utiliser l'application de gestion du projet précédent (ici : la **gestion de stock**) **sans passer par la console**.
 
:::info
Si ton application précédente n'est pas la gestion de stock (bibliothèque, par exemple), le principe reste le même : tu remplaces simplement les noms de classes et de méthodes par les tiens.
:::
---
 
## 2. Prérequis
 
| Élément | Où le trouver |
|---|---|
| **Windows** (obligatoire pour Windows Forms) | — |
| **.NET SDK 8** | https://dotnet.microsoft.com/download |
| **Visual Studio Code** | https://code.visualstudio.com |
| Extension **C# Dev Kit** | Dans VS Code → onglet Extensions (`Ctrl+Shift+X`) |
 
Vérifier l'installation dans un terminal :
 
```bash
dotnet --version
```
 
Si un numéro de version s'affiche (ex. `8.0.x`), c'est bon.
 
---
 
## 3. Étape 1 — Choisir Windows Forms ou WPF
 
| | Windows Forms | WPF |
|---|---|---|
| Difficulté | Simple | Plus complexe (XAML) |
| Idéal pour | Petite application, 1 semaine | Interfaces plus élaborées |
 
✅ **Choix pour ce projet : Windows Forms** — plus rapide à prendre en main.
 
:::warning
⚠️ VS Code n'a **pas d'éditeur visuel** (glisser-déposer) pour Windows Forms. On crée donc les éléments de la fenêtre **directement en code** (c'est simple, voir étape 4).
:::
 
---
 
## 4. Étape 2 — Créer le projet
 
1. Ouvre un terminal et place-toi dans ton dossier de travail :
 
```bash
cd C:\Projets
```
 
2. Crée le projet Windows Forms :
 
```bash
dotnet new winforms -n StockGUI
cd StockGUI
```
 
3. Ouvre-le dans VS Code :
 
```bash
code .
```
 
4. Teste que tout fonctionne (une fenêtre vide doit s'ouvrir) :
 
```bash
dotnet run
```
 
### Structure attendue
 
```text
StockGUI/
├── Metier/              ← ta logique métier (à créer)
│   ├── Article.cs
│   └── GestionStock.cs
├── Form1.cs             ← la fenêtre (ton interface)
├── Form1.Designer.cs    ← généré, on n'y touche pas
├── Program.cs           ← point d'entrée
└── StockGUI.csproj
```
 
---
 
## 5. Étape 3 — Récupérer la logique métier
 
1. Crée un dossier **`Metier`** dans le projet.
2. **Copie** dedans les classes de ton projet 3 (par exemple `Article.cs` et `GestionStock.cs`).
3. Change le namespace en haut de chaque fichier :
 
```csharp
namespace StockGUI.Metier;
```
 
:::info
**Règle d'or** : la logique métier ne doit **pas** contenir de `Console.WriteLine` ni de `Console.ReadLine`. Si c'est le cas, enlève-les : l'interface graphique s'occupe de l'affichage.
:::
 
<details>
<summary>📦 Je n'ai plus mes classes ? Version minimale à utiliser</summary>
 
**`Metier/Article.cs`**
 
```csharp
namespace StockGUI.Metier;
 
public class Article
{
    public string Nom { get; set; } = "";
    public int Quantite { get; set; }
    public decimal Prix { get; set; }
}
```
 
**`Metier/GestionStock.cs`**
 
```csharp
namespace StockGUI.Metier;
 
public class GestionStock
{
    private readonly List<Article> _articles = new();
 
    public IReadOnlyList<Article> Articles => _articles;
 
    public void Ajouter(Article article)
    {
        if (_articles.Any(a => a.Nom.Equals(article.Nom, StringComparison.OrdinalIgnoreCase)))
            throw new InvalidOperationException("Cet article existe déjà.");
 
        _articles.Add(article);
    }
 
    public void Supprimer(Article article)
    {
        _articles.Remove(article);
    }
}
```
 
</details>
 
---
 
## 6. Étape 4 — Concevoir les écrans
 
Une seule fenêtre avec **3 zones** suffit :
 
```text
┌──────────────────────────────────────────────┐
│  LISTE                                       │
│  ┌────────────────────────────────────────┐  │
│  │ Nom        | Quantité | Prix           │  │
│  │ Stylo      |    50    | 1.50           │  │
│  │ Cahier     |    20    | 3.00           │  │
│  └────────────────────────────────────────┘  │
│  DÉTAIL : Article sélectionné ...            │
│  [ Supprimer ]                               │
│                                              │
│  AJOUT                                       │
│  Nom [________] Qté [____] Prix [____]       │
│  [ Ajouter ]                                 │
│  Message : ...                               │
└──────────────────────────────────────────────┘
```
 
| Zone | Élément Windows Forms |
|---|---|
| Liste | `DataGridView` |
| Détail | `Label` (mis à jour quand on clique sur une ligne) |
| Ajout | 3 `TextBox` + 1 `Button` |
| Messages | `Label` (erreurs en rouge, succès en vert) |
 
:::success
💡 Fais un **croquis sur papier** avant de coder et prends-le en photo : tu pourras l'ajouter au rapport.
:::
 
---
 
## 7. Étape 5 — Écrire l'interface et relier la logique métier
 
Ouvre **`Form1.cs`** et remplace tout son contenu par :
 
```csharp
using System.Globalization;
using StockGUI.Metier;
 
namespace StockGUI;
 
public partial class Form1 : Form
{
    // --- Logique métier ---
    private readonly GestionStock _stock = new();
 
    // --- Éléments de l'interface ---
    private readonly DataGridView _grille = new();
    private readonly Label _lblDetail = new();
    private readonly Button _btnSupprimer = new();
    private readonly TextBox _txtNom = new();
    private readonly TextBox _txtQuantite = new();
    private readonly TextBox _txtPrix = new();
    private readonly Button _btnAjouter = new();
    private readonly Label _lblMessage = new();
 
    public Form1()
    {
        InitializeComponent();
        ConstruireInterface();
        RafraichirListe();
    }
 
    // =========================================================
    // 1. Construction de la fenêtre
    // =========================================================
    private void ConstruireInterface()
    {
        Text = "Gestion de stock";
        ClientSize = new Size(640, 440);
        StartPosition = FormStartPosition.CenterScreen;
 
        // Liste
        _grille.Location = new Point(20, 20);
        _grille.Size = new Size(600, 200);
        _grille.ReadOnly = true;
        _grille.AllowUserToAddRows = false;
        _grille.SelectionMode = DataGridViewSelectionMode.FullRowSelect;
        _grille.MultiSelect = false;
        _grille.AutoSizeColumnsMode = DataGridViewAutoSizeColumnsMode.Fill;
        _grille.SelectionChanged += Grille_SelectionChanged;
 
        // Détail + suppression
        _lblDetail.Location = new Point(20, 230);
        _lblDetail.Size = new Size(450, 25);
        _lblDetail.Text = "Sélectionne un article pour voir le détail.";
 
        _btnSupprimer.Text = "Supprimer";
        _btnSupprimer.Location = new Point(520, 228);
        _btnSupprimer.Size = new Size(100, 28);
        _btnSupprimer.Click += BtnSupprimer_Click;
 
        // Zone d'ajout
        var lblNom = new Label { Text = "Nom", Location = new Point(20, 290), AutoSize = true };
        _txtNom.Location = new Point(20, 310);
        _txtNom.Size = new Size(200, 25);
 
        var lblQte = new Label { Text = "Quantité", Location = new Point(240, 290), AutoSize = true };
        _txtQuantite.Location = new Point(240, 310);
        _txtQuantite.Size = new Size(100, 25);
 
        var lblPrix = new Label { Text = "Prix", Location = new Point(360, 290), AutoSize = true };
        _txtPrix.Location = new Point(360, 310);
        _txtPrix.Size = new Size(100, 25);
 
        _btnAjouter.Text = "Ajouter";
        _btnAjouter.Location = new Point(490, 308);
        _btnAjouter.Size = new Size(130, 28);
        _btnAjouter.Click += BtnAjouter_Click;
 
        // Message
        _lblMessage.Location = new Point(20, 360);
        _lblMessage.Size = new Size(600, 50);
 
        Controls.AddRange(new Control[]
        {
            _grille, _lblDetail, _btnSupprimer,
            lblNom, _txtNom, lblQte, _txtQuantite, lblPrix, _txtPrix,
            _btnAjouter, _lblMessage
        });
    }
 
    // =========================================================
    // 2. Affichage de la liste
    // =========================================================
    private void RafraichirListe()
    {
        _grille.DataSource = null;
        _grille.DataSource = _stock.Articles.ToList();
    }
 
    private void AfficherMessage(string texte, bool erreur)
    {
        _lblMessage.ForeColor = erreur ? Color.Red : Color.Green;
        _lblMessage.Text = texte;
    }
 
    // =========================================================
    // 3. Détail d'un article (clic sur une ligne)
    // =========================================================
    private void Grille_SelectionChanged(object? sender, EventArgs e)
    {
        if (_grille.CurrentRow?.DataBoundItem is Article a)
            _lblDetail.Text = $"{a.Nom} — {a.Quantite} en stock — {a.Prix:0.00} CHF";
        else
            _lblDetail.Text = "Sélectionne un article pour voir le détail.";
    }
 
    // =========================================================
    // 4. Ajout avec validation des saisies
    // =========================================================
    private void BtnAjouter_Click(object? sender, EventArgs e)
    {
        // a) Champs vides
        if (string.IsNullOrWhiteSpace(_txtNom.Text) ||
            string.IsNullOrWhiteSpace(_txtQuantite.Text) ||
            string.IsNullOrWhiteSpace(_txtPrix.Text))
        {
            AfficherMessage("Merci de remplir tous les champs.", true);
            return;
        }
 
        // b) Quantité : nombre entier positif
        if (!int.TryParse(_txtQuantite.Text, out int quantite) || quantite < 0)
        {
            AfficherMessage("La quantité doit être un nombre entier (0 ou plus).", true);
            return;
        }
 
        // c) Prix : nombre décimal positif (virgule ou point acceptés)
        string prixTexte = _txtPrix.Text.Replace(',', '.');
        if (!decimal.TryParse(prixTexte, NumberStyles.Number,
                CultureInfo.InvariantCulture, out decimal prix) || prix < 0)
        {
            AfficherMessage("Le prix doit être un nombre (ex. 2.50).", true);
            return;
        }
 
        // d) Appel de la logique métier
        try
        {
            _stock.Ajouter(new Article
            {
                Nom = _txtNom.Text.Trim(),
                Quantite = quantite,
                Prix = prix
            });
 
            RafraichirListe();
            _txtNom.Clear();
            _txtQuantite.Clear();
            _txtPrix.Clear();
            AfficherMessage("Article ajouté avec succès.", false);
        }
        catch (Exception ex)
        {
            AfficherMessage(ex.Message, true);
        }
    }
 
    // =========================================================
    // 5. Suppression
    // =========================================================
    private void BtnSupprimer_Click(object? sender, EventArgs e)
    {
        if (_grille.CurrentRow?.DataBoundItem is not Article a)
        {
            AfficherMessage("Sélectionne d'abord un article.", true);
            return;
        }
 
        var reponse = MessageBox.Show($"Supprimer « {a.Nom} » ?", "Confirmation",
            MessageBoxButtons.YesNo, MessageBoxIcon.Question);
 
        if (reponse == DialogResult.Yes)
        {
            _stock.Supprimer(a);
            RafraichirListe();
            AfficherMessage("Article supprimé.", false);
        }
    }
}
```
 
Lance l'application :
 
```bash
dotnet run
```
 
:::info
**Comment ça marche ?**
Chaque bouton a une méthode (`BtnAjouter_Click`, …) appelée quand on clique dessus. Cette méthode : **1.** vérifie la saisie, **2.** appelle la logique métier (`_stock.Ajouter(...)`), **3.** met à jour l'écran.
:::
---
 
## 8. Étape 6 — Tester l'application
 
### Tableau de tests
 
| N° | Action | Résultat attendu | Résultat obtenu | Captures |
|---|---|---|---|---|
| 1 | Lancer l'application | La fenêtre s'ouvre | La fenêtre s'ouvre | ![Capture d'écran 2026-12-04 092454](https://hackmd.io/_uploads/HyxYJFgegml.png) |
| 2 | Ajouter « Stylo / 50 / 1.50 » | L'article apparaît dans la liste | L'article apparaît dans la liste | ![Capture d'écran 2026-12-04 093106](https://hackmd.io/_uploads/BJHDqgllQl.png) |
| 3 | Ajouter avec champs vides | Message d'erreur | Message d'erreur | ![Capture d'écran 2026-12-04 092625](https://hackmd.io/_uploads/S1KBtllxmx.png) |
| 4 | Quantité = `abc` | Message d'erreur | Message d'erreur | ![Capture d'écran 2026-12-04 093212](https://hackmd.io/_uploads/ByRcqxggXe.png) |
| 5 | Ajouter le même nom 2 fois | Message d'erreur | Message d'erreur | ![Capture d'écran 2026-12-04 093252](https://hackmd.io/_uploads/Bkwa5elgmx.png) |
| 6 | Supprimer un article | Confirmation puis disparition |  Confirmation puis disparition | ![Capture d'écran 2026-12-04 092716](https://hackmd.io/_uploads/r1v_FxglXx.png) |

---
 
## 9. Étape 7 — Captures d'écran
 
Utilise `Win + Shift + S` et enregistre les images dans un dossier **`captures/`**.
 
Captures minimum :
 
1. Fenêtre au démarrage (liste vide ou avec données)
![Capture d'écran 2026-12-04 092454](https://hackmd.io/_uploads/HyxYJFgegml.png)

2. Après l'ajout d'un article
![Capture d'écran 2026-12-04 092536](https://hackmd.io/_uploads/HJfzFeel7e.png)

3. Un message d'erreur de validation (champ vide ou format invalide)
![Capture d'écran 2026-12-04 092625](https://hackmd.io/_uploads/S1KBtllxmx.png)

4. La confirmation de suppression
![Capture d'écran 2026-12-04 092716](https://hackmd.io/_uploads/r1v_FxglXx.png)

 
---
 
## 10. Problèmes fréquents
 
| Problème | Solution |
|---|---|
| `dotnet : commande introuvable` | Réinstaller le .NET SDK, puis redémarrer VS Code |
| `The type or namespace 'Article' could not be found` | Vérifier `using StockGUI.Metier;` et le namespace dans `Metier/*.cs` |
| La grille reste vide | Les données de la classe doivent être des **propriétés** (`{ get; set; }`) |
| Projet ne se lance pas sur Mac/Linux | Windows Forms fonctionne **uniquement sous Windows** |
| Erreur de build sur `Form1.Designer.cs` | Ne pas le modifier ; revenir au code d'origine si besoin |
| `?` / avertissements « nullable » | Pas bloquants ; ce sont des avertissements, pas des erreurs |
 
---