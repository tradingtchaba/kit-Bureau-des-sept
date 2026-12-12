# outils/

Le moteur du bureau. **Tu n'as rien à faire ici** : Claude lance ce script tout seul au début de chaque séance.

| Fichier | À quoi il sert |
|---|---|
| `marche.py` | récupère les prix et les volumes de tes marchés (Yahoo Finance, données publiques) |

Curieux ? Tu peux le lancer à la main, depuis le dossier de l'outil :

```
python outils/marche.py BTC-USD GC=F
```

(`BTC-USD` = le bitcoin, `GC=F` = l'or. Sur Mac : `python3`.) Il affiche les données brutes. Il n'utilise que Python, rien d'autre à installer, et il ne passe aucun ordre.
