<div align="right">
  <strong>Langue :</strong> <a href="CLI-Reference">English 🇬🇧</a> | <b>Français 🇫🇷</b>
</div>

# Référence de la Ligne de Commande (CLI)

`CassiniFlow.Cli` est un exécutable autonome, léger et multiplateforme conçu pour les scripts d'automatisation de nuit, les traitements en masse par lot et l'intégration avec les logiciels de capture (FireCapture, SharpCap, N.I.N.A.).

---

### Syntaxe Générale

```bash
CassiniFlow.Cli [options] [profil.pof] [fichier(s)_d'entrée]
```

---

### Drapeaux et Paramètres Disponibles

| Paramètre | Raccourci | Description | Valeur par défaut |
| :--- | :--- | :--- | :--- |
| `-check` | `-chk` | Active la détection de l'objet/planète sur chaque trame. | Désactivé |
| `-centre` | `-ctr` | Recentre la planète au milieu de l'image. | Désactivé |
| `-crop=N` | `-c=N` | Découpe une boîte carrée de $N \times N$ pixels. | Désactivé |
| `-cropx=W` | `-cx=W` | Largeur du recadrage en pixels. | Désactivé |
| `-cropy=H` | `-cy=H` | Hauteur du recadrage en pixels. | Désactivé |
| `-offsetx=X` | `-ox=X` | Décalage horizontal du centre en pixels. | `0` |
| `-offsety=Y` | `-oy=Y` | Décalage vertical du centre en pixels. | `0` |
| `-minsize=N` | `-ms=N` | Rejette les trames si l'objet fait moins de $N$ pixels. | `25` |
| `-overexposed=N` | `-oe=N` | Rejette les trames contenant plus de $N$ pixels saturés. | Désactivé (`60`) |
| `-debayer=0..3` | `-db=X` | Débayérise (`0` : GBRG, `1` : BGGR, `2` : RGGB, `3` : GRBG). | Désactivé |
| `-pb` | | Protège la matrice de Bayer (pas pairs de 2×2 pixels). | Désactivé |
| `-quality` | `-q` | Active l'évaluation de la qualité de seeing. | Désactivé |
| `-quality=N` | `-q=N` | Ne conserve que les $N$ meilleures images. | Désactivé |
| `-qpcnt=X` | | Ne conserve que les $X\%$ meilleures images (ex : `-qpcnt=25`). | Désactivé |
| `-qweight` | `-qw` | Applique une pondération par la qualité. | Désactivé |
| `-qold` | | Utilise l'algorithme historique Ninox. | Désactivé |
| `-qhisto` | | Utilise l'algorithme Peak Histogram. | Désactivé |
| `-join` | `-j` | **Mode Fusion** : Fusionne plusieurs fichiers en un seul SER final. | Mode Lot |
| `-ser` | | Sélectionne le format SER en sortie. | Par défaut |
| `-fits` | | Sélectionne le format FITS en sortie. | Désactivé |
| `-avi` | | Sélectionne le format AVI en sortie. | Désactivé |
| `-outdir=PATH` | `-od=PATH` | Définit le répertoire de destination. | `./cassiniflow_output` |
| `-cpu=PCT` | | Limite le taux d'utilisation processeur maximal (ex : `-cpu=75`). | Auto (`70%`) |

---

### Profils de Traitement (`.pof`)

La CLI peut directement charger un fichier de profil enregistré depuis l'interface graphique :

```bash
# Appliquer le profil Saturne à toutes les captures SER d'un répertoire
CassiniFlow.Cli Saturne_HauteResolution.pof "D:\Captures\*.ser"
```

---

### Exemples Pratiques de Scripts

#### 1. Traitement par lot sous PowerShell (Windows)
```powershell
Get-ChildItem -Path "D:\AstroCaptures\*.ser" | ForEach-Object {
    Write-Host "Traitement de $($_.Name)..."
    .\CassiniFlow.Cli.exe -check -centre -crop=600 -debayer=2 -qpcnt=30 -ser -outdir="D:\Traite" $_.FullName
}
```

#### 2. Script Bash de surveillance nocturne sous Linux
```bash
for file in /mnt/astro/captures/*.ser; do
    echo "Traitement de $file..."
    ./CassiniFlow.Cli -chk -ctr -crop=512 -debayer=2 -qpcnt=25 -ser -outdir="/mnt/astro/prets" "$file"
done
```

