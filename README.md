# 🤖 Robot et trésor : MDP

TP 1 d'apprentissage par renforcement : un robot sur une grille 4×4 doit trouver le trésor 💰 en évitant les pièges 💀.

## 🎮 Démo

![Démo du jeu Robot et trésor](demo/demo.svg)

On déplace le robot avec les boutons ← ↑ ↓ → dans Google Colab. À chaque pas, le jeu affiche la somme des récompenses et le retour **G**.

## 📋 Les règles

| Case | Récompense |
|---|---|
| 💰 Trésor (3,3) | **+10**, fin de l'épisode |
| 💀 Piège (1,1) ou (2,2) | **−10**, fin de l'épisode |
| Autre pas | **−1** |

- Départ en (0,0), 4 actions : haut, bas, gauche, droite.
- Un mur : le robot reste sur place.
- 50 pas maximum par épisode.

## 🧠 Ce que contient le notebook

- **Q5 à Q8** : l'environnement (`transition`, `recompense`, `est_terminal`, `step`).
- **Q9** : jouer un épisode avec l'agent aléatoire.
- **Q12** : le retour G = r1 + γ·r2 + γ²·r3 + …
- **Q13** : l'agent malin (droite puis bas), G ≈ 1,81 avec γ = 0,9.
- **Le jeu** : on joue soi-même avec des boutons.

## ▶️ Lancer le jeu

1. Ouvre `TP_Robot_Tresor_Simple_Jeu.ipynb` dans [Google Colab](https://colab.research.google.com/github/basmayara/robot-tresor-mdp/blob/main/TP_Robot_Tresor_Simple_Jeu.ipynb).
2. Fais **Exécution → Tout exécuter**.
3. Joue avec les flèches dans la dernière cellule.

## 🛠️ Outils

Python · Google Colab · ipywidgets
