<div align="right">
  <strong>Langue :</strong> <a href="Hexagonal-Architecture">English 🇬🇧</a> | <b>Français 🇫🇷</b>
</div>

# Architecture Hexagonale & Moteur Zéro-Allocation

CassiniFlow est conçu selon les principes de l'**Architecture Hexagonale (Ports et Adaptateurs)** et du **Domain-Driven Design (DDD)** sous **.NET 10** et **C# 14**, avec des contraintes strictes de performance *zero-allocation*.

---

### Diagramme d'Architecture en Couches

```mermaid
graph TD
    subgraph Presentation["Couche Présentation (Adaptateurs Primaires)"]
        GUI["CassiniFlow.Desktop<br/>(Avalonia UI 12.1.5, MVVM)"]
        CLI["CassiniFlow.Cli<br/>(Exécutable console headless)"]
    end

    subgraph Application["Couche Application (Cas d'Usage & Pipelines)"]
        UC["Cas d'usage<br/>(RunPipelineUseCase, LiveStackingSessionUseCase, PreviewFrameUseCase)"]
        Pipe["Pattern Pipeline<br/>(FrameProcessingPipeline)"]
    end

    subgraph Domain["Couche Domaine (Cœur Métier Pur)"]
        Entities["Entités & Objets Valeurs<br/>(AstroFrame, Centroid, CropRegion, QualityScore, LiveHistogramData)"]
        Services["Services Domaine Purs<br/>(ImageProcessor, LiveStackingEngine, FieldDerotationEngine)"]
        Ports["Ports Primaires & Secondaires<br/>(ICameraDriver, IMountController, IFocuserController, IFilterWheelController)"]
    end

    subgraph Infrastructure["Couche Infrastructure (Adaptateurs Secondaires)"]
        Codecs["Codecs & Formats<br/>(SerFile, FitsFile, UniversalMediaReader)"]
        Hardware["Pilotes Caméras & Observatoire<br/>(Alpaca REST, ZWO ASI/EFW, Player One, QHY, ToupTek, SVBony)"]
        Native["Bibliothèques Natives<br/>(OpenCV / OpenCvSharp4, FFmpeg CLI)"]
        Persistence["Stockage & Sérialisation<br/>(ProfileSerializer, Helper de nommage horodaté)"]
    end

    GUI --> Application
    CLI --> Application
    Application --> Domain
    Infrastructure --> Ports
```

---

### Découpage Strict des Responsabilités

1. **`CassiniFlow.Domain`** :
   - Zéro dépendance vers l'interface graphique ou les bibliothèques d'imagerie tierces.
   - Modèles de données purs (`AstroFrame`, `QualityScore`, `Centroid`, `BoundingBox`).
   - Algorithmes mathématiques purs (calcul du CoG, détection de limbe, tri par tas).
2. **`CassiniFlow.Application`** :
   - Orchestre les cas d'usage via des étapes de pipeline composables.
   - Gère les jetons d'annulation (`CancellationToken`) et les rapports de progression.
3. **`CassiniFlow.Infrastructure`** :
   - Implémente les adaptateurs secondaires : lecture/écriture des fichiers `.ser` et `.fits`, décodage vidéo OpenCV, pont FFmpeg.
4. **`CassiniFlow.Desktop` / `CassiniFlow.Cli`** :
   - Adaptateurs primaires chargés d'interagir avec l'utilisateur et d'afficher les résultats.

---

### Traitement Zéro-Allocation Haute Vitesse

Le traitement de dizaines de gigaoctets de vidéos astronomiques peut saturer le ramasse-miettes (*Garbage Collector*) de .NET si des tableaux `byte[]` sont créés à chaque trame.

CassiniFlow applique des règles de programmation strictes :
- **`MemoryPool<byte>` et `ArrayPool<byte>.Shared`** : La mémoire des trames est louée et restituée aux pools au lieu d'allouer continuellement sur le tas.
- **`Span<T>` et `ReadOnlySpan<T>`** : Les opérations arithmétiques sur les pixels s'exécutent en mémoire directe sans copies intermédiaires.
- **Accélération matérielle SIMD** : Utilisation des instructions vectorielles CPU (AVX2 / SSE4.1) pour les convolutions de netteté et la débayérisation.
- **Tas-Min Borné (Single-Pass Bounded Top-K Min-Heap)** : Maintient l'empreinte mémoire sous les **900 Mo**, même sur des séquences astronomiques de plus de 50 000 images.

