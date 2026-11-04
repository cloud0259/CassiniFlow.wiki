<div align="right">
  <strong>Langue :</strong> <a href="Quality-Grading">English 🇬🇧</a> | <b>Français 🇫🇷</b>
</div>

# Évaluation du Seeing & Tri par Qualité

La turbulence atmosphérique (*seeing*) est le principal ennemi de l'astrophotographie planétaire à haute résolution. Sur une capture de 10 000 images, seules quelques centaines ou milliers bénéficient de trous de turbulence où les détails sont nets.

CassiniFlow quantifie objectivement la netteté de chaque image et ne conserve que les meilleures.

---

### Algorithmes d'Évaluation de la Qualité

| Algorithme | Méthode Mathématique | Caractéristiques & Usages |
| :--- | :--- | :--- |
| **Gradient Sharpness** *(Défaut)* | Gradients spatiaux 2D (Sobel / Scharr) | Mesure l'énergie contenue dans les transitions fines. Idéal pour les festons de Jupiter, les anneaux de Saturne et les cratères lunaires. |
| **Variance Laplacienne** | Opérateur Laplacien 2D | Mesure la variance des contours. Très résistant aux variations globales d'exposition ou de brume. |
| **Peak Histogram** | Étendue du contraste dynamique | Évalue la dynamique lumineuse. Très efficace sur les limbes lunaires et les taches solaires contrastées. |
| **Original Ninox** | Métrique historique Ninox / Castrator | Maintenue pour la compatibilité avec les anciens scripts et profils. |

---

### Architecture de Tri par Tas Borné (*Bounded Top-K Min-Heap*)

Dans les logiciels traditionnels, trier 10 000 images nécessite de charger l'intégralité du fichier en RAM ou de saturer le disque dur avec des fichiers temporaires massifs.

CassiniFlow implémente un algorithme de streaming par **tas-min borné (Bounded Min-Heap)** :

```mermaid
flowchart TD
    Frame["Image Brute (Flux continu)"] --> Metric["Calcul du score de netteté Q"]
    Metric --> HeapCheck{"Tas plein & Q < Min(Tas) ?"}
    HeapCheck -- "Oui" --> Discard["Trame rejetée immédiatement (0 Mo RAM gaspillée)"]
    HeapCheck -- "Non" --> PushHeap["Insertion dans le Tas-Min (taille K)<br/>Éjection du pire élément"]
```

* **Consommation Mémoire** : Inférieure à **900 Mo** quelle que soit la durée de la vidéo ou le nombre de gigaoctets.
* **Efficacité I/O** : Les disques SSD/HDD lisent en flux séquentiel sans surchauffe ni fragmentation.
* **Critères au choix** : Conservation par pourcentage (ex : les 25% meilleures) ou par nombre fixe (ex : les 1 500 meilleures images).

