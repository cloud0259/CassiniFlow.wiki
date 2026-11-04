<div align="right">
  <strong>Langue :</strong> <a href="WinJUPOS-Integration">English 🇬🇧</a> | <b>Français 🇫🇷</b>
</div>

# Intégration WinJUPOS & Dé-rotation Planétaire

La rotation rapide des planètes gazeuses limite la durée des poses : Jupiter tourne sur elle-même en 9h55 seulement, ce qui floute les fins détails atmosphériques sur des captures vidéo dépassant 2 à 3 minutes.

Pour lever cette barrière physique, les astrophotographes utilisent la dé-rotation sous **WinJUPOS**. CassiniFlow prépare vos fichiers pour s'intégrer directement dans cette chaîne logicielle.

---

### Norme de Nommage de Fichier WinJUPOS

WinJUPOS exige que l'instant moyen d'observation (UTC) apparaisse directement dans le nom de fichier :

```text
YYYY-MM-DD-HHMM_S-Système[_Cible]
```

* **Exemple** :
  `2026-10-15-2142_3-Jupiter-RGB.ser`
  *(Enregistré le 15 octobre 2026 à 21h 42m 18s UTC, soit 42.3 minutes)*.

Lorsque l'option **Nommage WinJUPOS** est cochée dans CassiniFlow :
1. Les timestamps UTC de chaque image de la capture d'origine sont analysés.
2. L'**instant médian exact** des seules images retenues par le tri de qualité est calculé.
3. Le fichier SER ou FITS exporté est nommé automatiquement avec la fraction décimale de minute exacte.

---

### Préservation des Timestamps dans le Fichier SER

À l'inverse des logiciels de montage vidéo classiques qui réinitialisent la base de temps :
* CassiniFlow réécrit la table complète des horodatages Lucam SER dans la remorque (*trailer*) du fichier, et calcule l'instant médian exact pour les images maîtresses empilées.
* **WinJUPOS** récupère ces données temporelles d'origine, assurant la parfaite exactitude des calculs d'éphémérides et des longitudes planétaires (Système I, Système II, Système III).

