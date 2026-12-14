---
title: 'Marche à suivre : Flappy Bird 2D sur Unity'
tags: [Unity]

---

# Marche à suivre : Flappy Bird 2D sur Unity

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
