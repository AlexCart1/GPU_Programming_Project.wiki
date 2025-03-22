# Implémentation de K-Means & Portage CUDA

## Fonctionnement de l’algorithme K-Means de base

L’algorithme K-Means est un algorithme de clustering non supervisé qui regroupe les données selon leur proximité dans l’espace.

### Étapes principales

1. Initialisation de `k` centroïdes aléatoires
2. Affectation : chaque point est associé au centroïde le plus proche
3. Mise à jour : recalcul des centroïdes comme la moyenne des points affectés
4. Répéter les étapes 2–3 jusqu’à convergence (les centroïdes ne bougent plus)

---

## manuel_kmeanscars.py : K-Means manuel (CPU)

Cette version a été développée en Python sans utiliser de package comme `scikit-learn`.

### Étapes mises en œuvre

- Normalisation des données (centrer-réduire)
- Initialisation aléatoire des centroïdes
- Boucle principale :
  - Calcul de la distance euclidienne entre chaque point et les centroïdes
  - Affectation du cluster correspondant
  - Mise à jour des centroïdes
  - Test de convergence via `np.allclose()`

### Distance utilisée

```python
dist = sqrt((x1 - c1)**2 + (x2 - c2)**2 + ...)
