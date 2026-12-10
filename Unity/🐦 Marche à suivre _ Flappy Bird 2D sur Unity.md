---
title: "\U0001F426 Marche à suivre : Flappy Bird 2D sur Unity"
tags: [Unity]

---

# 🐦 Marche à suivre : Flappy Bird 2D sur Unity

## source: https://youtu.be/hKGzSYXPQwY?si=ttcuTpFAZ0HbfV_s

---

## 1. Création du projet et assets

1. Créer un projet **2D (Universal Render Pipeline)**.
2. Télécharger la *Sprite sheet* (lien sous la vidéo) et la placer dans un dossier `Sprites`.
3. Régler l'image :
   - **Sprite Mode** : `Multiple`
   - **Filter Mode** : `Point`
   - **Compression** : `None`
4. Dans le **Sprite Editor**, découper au pixel près : le fond, les 2 tuyaux verts, les 3 oiseaux, le sol, le titre, le « Game Over » et le bouton Play.
5. Placer le fond dans la scène.
6. Dans la vue **Game**, choisir le format `9:16` (l'ajouter s'il n'existe pas).
7. Ajuster la **Size** de la caméra pour cadrer le fond.

## 2. Scène et personnage

1. Glisser les 3 sprites de l'oiseau dans la scène pour créer une animation `Flap`.
2. Dans la fenêtre **Animation**, copier la 2e image puis la 1re à la fin (ordre : 1, 2, 3, 2, 1).
3. Espacer les images pour ralentir l'animation.
4. Placer le sol, puis régler **Order in Layer** :

| Objet | Order in Layer |
|---|---|
| Fond | 0 |
| Oiseau | 1 |
| Sol | 2 |

## 3. Physique et déplacement

1. **Sol** : *Draw Mode* sur `Tiled`, ajouter un `Box Collider 2D` et cocher `Auto Tiling`.
2. **Oiseau** : ajouter un `Rigidbody 2D` et un `Capsule Collider 2D` (direction `Horizontal`).
3. Facultatif : `Edit > Project Settings > Editor > Enter Play Mode Options` pour tester plus vite.
4. Installer **Input System** via le *Package Manager*.
5. Créer le script `FlyBehaviour` et l'attacher à l'oiseau.

```csharp
using UnityEngine;
using UnityEngine.InputSystem;

public class FlyBehaviour : MonoBehaviour
{
    [SerializeField] private float _velocity = 1.5f;
    [SerializeField] private float _rotationSpeed = 10f;
    private Rigidbody2D _rb;

    private void Start()
    {
        _rb = GetComponent<Rigidbody2D>();
    }

    private void Update()
    {
        if (Mouse.current.leftButton.wasPressedThisFrame)
        {
            _rb.linearVelocity = Vector2.up * _velocity;
        }
    }

    private void FixedUpdate()
    {
        transform.rotation = Quaternion.Euler(0, 0, _rb.linearVelocity.y * _rotationSpeed);
    }

    private void OnCollisionEnter2D(Collision2D collision)
    {
        GameManager.instance.GameOver(); // GameManager : étape 6
    }
}
```

:::info
`linearVelocity` existe depuis Unity 6. Sur une version plus ancienne, utiliser `velocity`.
:::

:::warning
Le script affiche une erreur tant que `GameManager` n'existe pas (étape 6). Mettre la ligne en commentaire pour tester avant.
:::

## 4. Les tuyaux

1. Placer les 2 tuyaux dans la scène, comme enfants d'un objet vide `Pipe`.
2. Les espacer et ajouter un `Box Collider 2D` à chacun.
3. Régler leur **Order in Layer** à `1` (devant le fond, derrière le sol).
4. Ajouter le script `MovePipe` à l'objet `Pipe`.

```csharp
using UnityEngine;

public class MovePipe : MonoBehaviour
{
    [SerializeField] private float _speed = 0.65f;

    private void Update()
    {
        transform.position += Vector3.left * _speed * Time.deltaTime;
    }
}
```

5. Glisser `Pipe` dans le projet pour en faire un **Prefab**, puis le supprimer de la scène.

## 5. Apparition des tuyaux

1. Créer un objet vide `PipeSpawner`, à droite de l'écran.
2. Lui ajouter le script `PipeSpawner`.

```csharp
using UnityEngine;

public class PipeSpawner : MonoBehaviour
{
    [SerializeField] private float _maxTime = 1.5f;
    [SerializeField] private float _heightRange = 0.45f;
    [SerializeField] private GameObject _pipe;
    private float _timer;

    private void Start()
    {
        SpawnPipe();
    }

    private void Update()
    {
        if (_timer > _maxTime)
        {
            SpawnPipe();
            _timer = 0;
        }
        _timer += Time.deltaTime;
    }

    private void SpawnPipe()
    {
        Vector3 position = transform.position
            + new Vector3(0, Random.Range(-_heightRange, _heightRange));
        GameObject pipe = Instantiate(_pipe, position, Quaternion.identity);
        Destroy(pipe, 10f);
    }
}
```

3. Glisser le prefab `Pipe` dans le champ **Pipe** de l'inspecteur.

## 6. Game Over et interface

1. Créer un **Canvas** en mode `Scale With Screen Size`.
2. Ajouter 3 images : titre, « Game Over » et bouton Play.
3. Cliquer sur **Set Native Size**, ajuster l'échelle, puis **désactiver le Canvas**.
4. Créer un objet vide `GameManager` avec le script du même nom.

```csharp
using UnityEngine;
using UnityEngine.SceneManagement;

public class GameManager : MonoBehaviour
{
    public static GameManager instance;
    [SerializeField] private GameObject _gameOverCanvas;

    private void Awake()
    {
        instance = this;
        Time.timeScale = 1f;
    }

    public void GameOver()
    {
        _gameOverCanvas.SetActive(true);
        Time.timeScale = 0f;
    }

    public void RestartGame()
    {
        SceneManager.LoadScene(SceneManager.GetActiveScene().buildIndex);
    }
}
```

5. Glisser le Canvas dans le champ **Game Over Canvas**.
6. Sur l'image Play, ajouter un composant `Button` (*Transition* : `None`).
7. Dans **On Click**, glisser l'objet `GameManager` et choisir `RestartGame`.

:::info
Si le bouton ne réagit pas : sélectionner `EventSystem` et cliquer sur **Replace with InputSystemUIInputModule**.
:::

## 7. Sol en boucle

Ajouter le script `LoopGround` au sol.

```csharp
using UnityEngine;

public class LoopGround : MonoBehaviour
{
    [SerializeField] private float _speed = 0.65f;
    [SerializeField] private float _width = 6f;
    private SpriteRenderer _spriteRenderer;
    private Vector2 _startSize;

    private void Start()
    {
        _spriteRenderer = GetComponent<SpriteRenderer>();
        _startSize = _spriteRenderer.size;
    }

    private void Update()
    {
        _spriteRenderer.size += new Vector2(_speed * Time.deltaTime, 0);

        if (_spriteRenderer.size.x > _width)
        {
            _spriteRenderer.size = _startSize;
        }
    }
}
```

:::info
`Width` doit être plus grand que la largeur de départ du sol. Ajuster la valeur jusqu'à ce que la boucle soit fluide.
:::

## 8. Score et finitions

### 8.1 Interface du score

1. Créer un **nouveau Canvas** (toujours visible).
2. Importer **TextMeshPro**.
3. Télécharger la police Flappy Bird (lien en description).
4. `Window > TextMeshPro > Font Asset Creator` : choisir la police, puis **Generate Atlas** et sauvegarder.
5. Créer 4 textes : `SCORE`, `BEST`, `0` (score actuel) et `0` (meilleur score).

### 8.2 Script `Score`

Créer un objet `Score` sur ce Canvas, avec le script suivant :

```csharp
using TMPro;
using UnityEngine;

public class Score : MonoBehaviour
{
    public static Score instance;
    [SerializeField] private TextMeshProUGUI _currentScoreText;
    [SerializeField] private TextMeshProUGUI _highScoreText;
    private int _score;

    private void Awake()
    {
        instance = this;
    }

    private void Start()
    {
        _currentScoreText.text = _score.ToString();
        _highScoreText.text = PlayerPrefs.GetInt("HighScore", 0).ToString();
    }

    public void UpdateScore()
    {
        _score++;
        _currentScoreText.text = _score.ToString();

        if (_score > PlayerPrefs.GetInt("HighScore", 0))
        {
            PlayerPrefs.SetInt("HighScore", _score);
            _highScoreText.text = _score.ToString();
        }
    }
}
```

Glisser les deux textes `0` dans les champs de l'inspecteur.

:::info
`PlayerPrefs` convient pour un meilleur score, pas pour de grandes quantités de données.
:::

### 8.3 Compter les points

1. Dans le prefab `Pipe`, ajouter un `Box Collider 2D` **entre les deux tuyaux** et cocher **Is Trigger**.
2. Ajouter au prefab le script `PipeIncreaseScore`.

```csharp
using UnityEngine;

public class PipeIncreaseScore : MonoBehaviour
{
    private void OnTriggerEnter2D(Collider2D collision)
    {
        if (collision.CompareTag("Player"))
        {
            Score.instance.UpdateScore();
        }
    }
}
```

3. Sélectionner l'oiseau et régler son **Tag** sur `Player`.

---