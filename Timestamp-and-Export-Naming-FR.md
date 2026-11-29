<div align="right">
  <strong>Langue :</strong> <a href="Timestamp-and-Export-Naming">English 🇬🇧</a> | <b>Français 🇫🇷</b>
</div>

# Préservation des Horodatages & Nommage Astronomique

La rotation rapide des planètes gazeuses limite la durée des poses : Jupiter tourne sur elle-même en 9h55 seulement, ce qui floute les fins détails atmosphériques sur des captures vidéo dépassant 2 à 3 minutes.

CassiniFlow préserve les métadonnées temporelles UTC à la milliseconde près aussi bien dans le **prétraitement hors-ligne** que dans le **Live Stacking Studio**, garantissant une traçabilité exacte pour les calculs d'éphémérides et de longitudes.

---

### Format Standard de Nommage Astronomique Horodaté

CassiniFlow génère automatiquement des noms de fichiers intégrant l'instant médian d'observation UTC :

```text
YYYY-MM-DD-HHMM_S-Cible[_Filtre]
```

* **Exemple** :
  `2026-10-15-2142_3-Jupiter-RGB.ser`
  *(Enregistré le 15 octobre 2026 à 21h 42m 18s UTC, soit 42,3 minutes)*.

Lorsque le **nommage astronomique horodaté** est activé dans CassiniFlow :
1. Les timestamps UTC de chaque image de la capture d'origine (ou de la session live) sont analysés.
2. L'**instant médian exact** des seules images retenues est calculé.
3. Le fichier `.ser`, `.fits` ou `.tiff` exporté est nommé automatiquement avec la fraction décimale de minute exacte.

---

### Préservation du Trailer SER v3 & Sidecar `.CameraSettings.txt`

À l'inverse des outils vidéo classiques qui réinitialisent la base de temps :
* CassiniFlow réécrit la table complète des horodatages **SER v3** dans la remorque (*trailer*) du fichier pour chaque trame conservée, et calcule l'instant médian exact pour les images maîtresses empilées.
* En mode **Live Stacking Studio**, chaque capture `.ser` génère également un fichier compagnon `.CameraSettings.txt` (`[Instrument]`, `Colour Space`, `Bayer`, `Exposure`, `Gain`, `Offset`, `Start`, `End` UTC) réimportable directement dans CassiniFlow.
* En cas d'arrêt imprévu, `EmergencySave()` finalise proprement l'en-tête SER, le trailer UTC et le sidecar `.CameraSettings.txt`.
