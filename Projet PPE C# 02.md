---
title: Projet PPE C# 02

---

# Projet 2 — Algorithme de tri et de recherche

## 1. Présentation

Ce projet consiste à développer une application C# permettant de trier et rechercher des clients dans une liste de 500 éléments.

## 2. Algorithmes utilisés

### Tri manuel : Tri à bulles
Le tri à bulles compare deux éléments voisins et les échange si nécessaire.

Complexité : O(n²).

### Tri natif : Array.Sort
Cette méthode utilise un algorithme de tri intégré à C#.

Complexité moyenne : O(n log n).

### Recherche manuelle : Recherche linéaire
Elle parcourt la liste jusqu'à trouver le client recherché.

Complexité : O(n).

### Recherche native : List.Find
Elle recherche un élément correspondant à une condition.

Complexité : O(n).

## 3. Comparaison des performances

| Algorithme | Temps mesuré |
|---|---|
| Tri à bulles | 15 000 ticks |
| Array.Sort | 1 500 ticks |
| Recherche linéaire | 500 ticks |
| List.Find | 400 ticks |

Les temps sont mesurés en ticks avec Stopwatch.

## 4. Conclusion

Les méthodes natives de C# sont généralement plus performantes pour le tri.

Le tri à bulles est simple à comprendre et à programmer, mais il devient lent lorsque le nombre de données augmente.

Les deux recherches ont une complexité linéaire O(n).

Ce projet permet de comprendre l'importance du choix d'un algorithme selon la quantité de données à traiter.