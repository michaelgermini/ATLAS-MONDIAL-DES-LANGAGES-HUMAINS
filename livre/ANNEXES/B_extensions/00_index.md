# Annexe B — Les 16 Extensions USC-X

## Les extensions spécialisées de l'USC

---

## Introduction

Les **16 Extensions USC-X** sont des modules spécialisés qui étendent l'USC de base pour des canaux et applications spécifiques. Chaque extension est optimisée pour un canal de communication particulier.

---

## Diagramme Mermaid des 16 extensions USC-X

```mermaid
graph TB
    USC[\"USC-X\\nCœur symbolique\"]

    subgraph \"Canaux sensoriels\"
      A[\"USC-A\\nAudio\"] 
      G[\"USC-G\\nGestuel\"] 
      L[\"USC-L\\nLumière\"] 
      H[\"USC-H\\nHaptique\"] 
      V[\"USC-V\\nVibratoire\"]
    end

    subgraph \"Supports physiques / milieux\"
      P[\"USC-P\\nPneumatique\"] 
      M[\"USC-M\\nMécanique\"] 
      B[\"USC-B\\nBio-ADN\"]
    end

    subgraph \"Cognition / représentation\"
      F[\"USC-F\\nFacial\"] 
      I[\"USC-I\\nIconique\"] 
      E[\"USC-E\\nOculaire\"]
    end

    subgraph \"Tech / futur\"
      N[\"USC-N\\nNeural\"] 
      Q[\"USC-Q\\nQuantique\"] 
      S[\"USC-S\\nSpatial\"] 
      R[\"USC-R\\nRadio\"] 
      C[\"USC-C\\nCode\"]
    end

    USC --> A --> R
    USC --> G
    USC --> L
    USC --> H --> V
    USC --> P
    USC --> M
    USC --> F --> I --> E
    USC --> N
    USC --> Q
    USC --> S
    USC --> C
    USC --> B
```

---

## Tableau des extensions

| Extension | Canal | Statut | Usage | Chapitres | Technologies | Bande passante |
|-----------|-------|--------|-------|-----------|--------------|----------------|
| **USC-A** | Audio | ✅ prêt | radio / urgence | Ch. 1, 2, 3 | Morse, sifflements, tambours | ~20 kHz |
| **USC-G** | Gestuel | 🟡 alpha | VR / tactique | Ch. 4, 5 | Langues signes, gestuels anciens | ~30 signes/s |
| **USC-L** | Lumière | 🟠 beta | drones / mer | Ch. 7, 8 | LED, Li‑Fi, VLC, lasers | 100 Mbps - 10+ Gbps |
| **USC-H** | Haptique | 🟡 alpha | tactile / aveugle | Ch. 9 | Braille, Tadoma | ~10-50 bits/s |
| **USC-V** | Vibratoire | 🔵 prototype | wearables | Ch. 10 | Vibrations, haptique avancé | ~50 bits/s |
| **USC-P** | Pneumatique | 🔬 recherche | plongée | - | Pression, air | Variable |
| **USC-M** | Mécanique | ✅ stable | archives | Ch. 12 | Quipu, nœuds, cordes | Stockage |
| **USC-F** | Facial | 🔬 expérimental | IA / sécurité | Ch. 17 | Micro-expressions, FACS | ~30 expressions/s |
| **USC-N** | Neural | 🔮 futur proche | BCI | - | Interfaces cerveau-machine | Variable |
| **USC-Q** | Quantique | 🔮 futur | comm. QKD | Ch. 21 | Cryptographie quantique | Illimité (théorique) |
| **USC-S** | Spatial | 🟠 beta | EVA / Mars | - | Espace, atmosphère réduite | Variable |
| **USC-R** | Radio | 🟡 alpha | HF/LoRa | Ch. 19 | Radio HF, LoRaWAN, Sigfox | 0.3-50 kbps |
| **USC-C** | Code | ✅ stable | informatique | Ch. 19 | ASCII, UTF-8, protocoles | Variable |
| **USC-I** | Iconique | ✅ stable | international | Ch. 14 | Pictogrammes ISO, Bliss | Variable |
| **USC-E** | Oculaire | 🔬 expérimental | médical | - | Suivi oculaire, clignements | ~10-20 bits/s |
| **USC-B** | Bio-ADN | 🔮 futur | archives ADN | - | Stockage ADN, archives | ~215 PB/g |

**Légende des statuts** :
- ✅ **stable** : Production, testé, prêt
- 🟡 **alpha** : Fonctionnel, en test
- 🟠 **beta** : Presque prêt, tests avancés
- 🔵 **prototype** : Développement actif
- 🔬 **expérimental** : Recherche
- 🔮 **futur proche** : Développement prévu
- 🔮 **futur** : Vision à long terme

---

## Statuts

- **stable** : Production, testé
- **alpha** : Fonctionnel, en test
- **beta** : Presque prêt, tests avancés
- **prototype** : Développement actif
- **expérimental** : Recherche
- **futur proche** : Développement prévu
- **futur** : Vision à long terme

---

## Sommaire détaillé

1. [USC-A (Audio)](01_usc_a.md) - prêt | radio / urgence
2. [USC-G (Gestuel)](02_usc_g.md) - alpha | VR / tactique
3. [USC-L (Lumière)](03_usc_l.md) - beta | drones / mer
4. [USC-H (Haptique)](04_usc_h.md) - alpha | tactile / aveugle
5. [USC-V (Vibratoire)](05_usc_v.md) - prototype | wearables
6. [USC-P (Pneumatique)](06_usc_p.md) - recherche | plongée
7. [USC-M (Mécanique)](07_usc_m.md) - stable | archives
8. [USC-F (Facial)](08_usc_f.md) - expérimental | IA / sécurité
9. [USC-N (Neural)](09_usc_n.md) - futur proche | BCI
10. [USC-Q (Quantique)](10_usc_q.md) - futur | comm. QKD
11. [USC-S (Spatial)](11_usc_s.md) - beta | EVA / Mars
12. [USC-R (Radio)](12_usc_r.md) - alpha | HF/LoRa
13. [USC-C (Code)](13_usc_c.md) - stable | informatique
14. [USC-I (Iconique)](14_usc_i.md) - stable | international
15. [USC-E (Oculaire)](15_usc_e.md) - expérimental | médical
16. [USC-B (Bio-ADN)](16_usc_b.md) - futur | archives ADN

---

## Fiche récapitulative — Extensions USC-X

### Tableau synthétique

| Extension | Canal | Statut | Usage principal | Chapitres clés |
|-----------|-------|--------|-----------------|----------------|
| **USC-A** | Audio | ✅ prêt | Radio, urgence (Morse, sifflements, tambours) | Ch. 1, 2, 3 |
| **USC-G** | Gestuel | 🟡 alpha | Langues des signes, gestuels anciens, VR | Ch. 4, 5 |
| **USC-L** | Lumière | 🟠 beta | LED, Li‑Fi, VLC, lasers | Ch. 7, 8 |
| **USC-H** | Haptique | 🟡 alpha | Braille, Tadoma, interfaces tactiles | Ch. 9 |
| **USC-V** | Vibratoire | 🔵 prototype | Wearables, haptique avancé | Ch. 10 |
| **USC-P** | Pneumatique | 🔬 recherche | Pression, air (plongée) | (à définir) |
| **USC-M** | Mécanique | ✅ stable | Quipu, nœuds, cordes, archives physiques | Ch. 12 |
| **USC-F** | Facial | 🔬 expérimental | Micro-expressions, FACS | Ch. 17 |
| **USC-N** | Neural | 🔮 futur proche | Interfaces cerveau‑machine (BCI) | (futur) |
| **USC-Q** | Quantique | 🔮 futur | Cryptographie quantique, QKD | Ch. 21 |
| **USC-S** | Spatial | 🟠 beta | EVA, Mars, milieux sans atmosphère | (futur) |
| **USC-R** | Radio | 🟡 alpha | HF, LoRa, réseaux bas débit | Ch. 19 |
| **USC-C** | Code | ✅ stable | ASCII, UTF‑8, protocoles machine | Ch. 19 |
| **USC-I** | Iconique | ✅ stable | Pictogrammes, systèmes graphiques | Ch. 14 |
| **USC-E** | Oculaire | 🔬 expérimental | Clignements, suivi oculaire | (médical) |
| **USC-B** | Bio‑ADN | 🔮 futur | Stockage ADN, archives civilisationnelles | (archives) |

**Légende des statuts** :
- ✅ **stable/prêt** : Production, testé, prêt
- 🟡 **alpha** : Fonctionnel, en test
- 🟠 **beta** : Presque prêt, tests avancés
- 🔵 **prototype** : Développement actif
- 🔬 **expérimental/recherche** : Recherche en cours
- 🔮 **futur proche/futur** : Développement prévu / Vision à long terme

### Intégration

- **Cœur symbolique** : basé sur USC‑96/128/256 (Annexe A)
- **Couches MML** : alphabet commun pour les familles MML (Annexe C)
- **Blocs NFMU** : mappé sur NFMU‑Sound, Gesture, Touch, Light, Symbol, Machine, Social (Annexe D)
- **TULQ** : base symbolique du langage trans‑universel (Ch. 21)

---

*Annexes : [Index](../00_index.md)*

