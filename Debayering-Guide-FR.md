<div align="right">
  <strong>Langue :</strong> <a href="Debayering-Guide">English 🇬🇧</a> | <b>Français 🇫🇷</b>
</div>

# Guide de Débayérisation (Démosaïçage RAW)

Les caméras astronomiques couleur (OSC - *One Shot Color*) équipées de capteurs CMOS (ZWO ASI, QHYCCD, Player One, Svbony) enregistrent leurs données brutes sous une matrice de filtres de Bayer (CFA). Pour obtenir une image couleur RVB, les canaux manquants de chaque pixel doivent être interpolés.

---

### Matrices de Bayer Supportées

CassiniFlow prend en charge les 4 dispositions standard de blocs 2×2 :
- **RGGB** (La plus courante sur les capteurs Sony Starvis / IMX : IMX585, IMX662, IMX678, IMX462, IMX178)
- **BGGR** (Courante sur certains capteurs Aptina / anciens capteurs Sony)
- **GBRG**
- **GRBG**

> [!TIP]
> Si votre planète présente une forte dominante verte ou violacée, la matrice sélectionnée ne correspond pas à celle de votre capteur. Basculez entre `RGGB` et `BGGR` pour retrouver les couleurs naturelles.

---

### Comparatif des Algorithmes de Débayérisation

| Algorithme | Temps de calcul | Netteté des bords | Artefacts de couleur (fermetures éclair) | Recommandé pour |
| :--- | :--- | :--- | :--- | :--- |
| **Bilinéaire** | Très rapide ($\approx 1\times$) | Moyenne | Légers artefacts sur les limbes très contrastés | Prévisualisation rapide, contrôle en direct, tri rapide. |
| **HQ Linear** | Moyen ($\approx 1.8\times$) | Élevée | Artefacts réduits | Excellent compromis pour la plupart des sessions planétaires. |
| **Malvar-He-Cutler** | Plus lourd ($\approx 2.4\times$) | Maximale (corrigée par gradient) | Pratiquement aucun artefact de frange | **Détails fins** : tourbillons de la Grande Tache Rouge, division de Cassini, failles lunaires. |

---

### Protection de la Matrice de Bayer (`ProtectBayerPattern`)

Certains astrophotographes préfèrent conserver le flux en RAW Bayer pour effectuer l'empilement directement sous AutoStakkert! ou Siril sans interpolation préalable.

CassiniFlow intègre une option **Protéger la matrice de Bayer** :
* Verrouille les décalages de centrage et de recadrage sur des **multiples pairs de 2×2 pixels**.
* Garantit que l'alignement des sous-pixels rouges, verts et bleus n'est jamais faussé ni décalé par le rognage.

