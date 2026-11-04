<div align="right">
  <strong>Langue :</strong> <a href="Centering-and-Cropping">English 🇬🇧</a> | <b>Français 🇫🇷</b>
</div>

# Centrage Planétaire & Recadrage Dynamique (Crop)

En raison de l'erreur périodique des montures, de la réfraction atmosphérique et du vent, la planète dérive souvent dans le champ de la caméra. CassiniFlow recentre l'objet et découpe le cadre pour alléger les calculs d'empilement ultérieurs.

---

### Moteur de Détection et de Centrage

Le service de centrage calcule le Centre de Gravité (CoG) sub-pixel et la géométrie du limbe planétaire :

1. **Seuillage & Isolation de l'Objet** :
   - Isole le disque planétaire du fond de ciel sans être perturbé par le bruit thermique.
   - Ignore les artefacts isolés (poussières, pixels chauds).
2. **Calcul du Centre de Gravité (CoG)** :
   - Évalue le barycentre d'intensité lumineuse :
     $$\bar{x} = \frac{\sum x \cdot I(x,y)}{\sum I(x,y)}, \quad \bar{y} = \frac{\sum y \cdot I(x,y)}{\sum I(x,y)}$$
3. **Gestion des Phases et Limbe** :
   - Pour les planètes en croissant ou gibbeuses (Vénus, Mercure), le CoG simple est décalé vers la zone éclairée. CassiniFlow intègre une détection du limbe pour retrouver le centre géométrique réel du globe.
4. **Rejet Automatique des Trames Défectueuses** :
   - **Trames sans planète / passages nuageux** : Si la planète sort du champ ou est masquée par un nuage, l'image est rejetée.
   - **Trames surexposées / flashs** : Les images saturées par un sursaut de capture ou un rayon cosmique sont écartées.

---

### Stratégies de Recadrage (Crop)

Le recadrage permet de limiter l'image à la boîte entourant la planète :

| Mode | Fonctionnement | Usage Recommandé |
| :--- | :--- | :--- |
| **Taille Automatique** | Mesure le diamètre apparent via `PlanetSizeAnalyzer` et applique une marge de sécurité. | Traitement de lots de planètes de tailles différentes. |
| **Boîte Fixe (ex : 512×512)** | Impose des dimensions strictement identiques centrées sur la planète. | Idéal pour les grilles de points d'alignement et les canevas d'empilement uniformes. |
| **Décalages ($X, Y$)** | Déplace le centre de découpe d'un certain nombre de pixels. | Idéal pour inclure les satellites (Io, Europe, Ganymède, Titan) à côté du globe. |

---

### Contrôle Visuel dans l'AstroViewer

* **Réticule jaune** : Marque le centre calculé de la planète.
* **Cadre vert** : Délimite la zone de recadrage exportée.
* **Mise à jour directe** : Le déplacement sur la barre de défilement permet de valider le suivi sur l'ensemble de la séquence.

