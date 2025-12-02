# Annexe C — Familles MML

## Multi-Modal Language : Les langages multi-modaux

---

## Introduction

Les **Familles MML** (Multi-Modal Language) sont des systèmes de communication qui intègrent **plusieurs canaux simultanément** pour une communication optimale selon le contexte.

---

## Diagramme Mermaid des familles MML

```mermaid
graph TB
    MML[\"MML — Multi-Modal Language\"]

    subgraph \"Canaux physiques\"
      MMLRadio[\"MML-Radio\\nHF/VHF/UHF, LoRa\"] 
      MMLLight[\"MML-Light\\nPhotonique\"] 
      MMLHaptique[\"MML-Haptique\\nTactile\"] 
      MMLSpace[\"MML-Space\\nSpatial\"]
    end

    subgraph \"Bio / Cognitif\"
      MMLBio[\"MML-Bio\\nBiologique\"] 
      MMLNeural[\"MML-Neural\\nBCI\"]
    end

    subgraph \"Information / Structure\"
      MMLGraph[\"MML-Graph\\nGraphique\"] 
      MMLIoT[\"MML-IoT\\nCapteurs, M2M\"] 
      MMLFinance[\"MML-Finance\"] 
      MMLGov[\"MML-Governance\"]
    end

    MML --> MMLRadio
    MML --> MMLLight
    MML --> MMLHaptique
    MML --> MMLSpace
    MML --> MMLBio
    MML --> MMLNeural
    MML --> MMLGraph
    MML --> MMLIoT
    MML --> MMLFinance
    MML --> MMLGov
```

---

## Familles principales

### Tableau comparatif des familles MML

| Famille | Description | Chapitres | Technologies | Bande passante | Statut |
|---------|-------------|-----------|---------------|----------------|--------|
| **MML-Radio** | HF, VHF, UHF, LoRa | Ch. 1, 19 | Morse, LoRaWAN, Sigfox, NB-IoT | 0.3-50 kbps | ✅ Actif |
| **MML-Light** | Photonique | Ch. 7, 8 | LED, Li‑Fi, VLC, lasers, fibre optique | 100 Mbps - 10+ Gbps | ✅ Actif |
| **MML-Haptique** | Tactile | Ch. 9, 10 | Braille, vibrations, haptique avancé | ~10-50 bits/s | 🟡 Alpha |
| **MML-Neural** | Brain-Computer Interface | - | BCI, interfaces neurales | Variable | 🔬 Recherche |
| **MML-Space** | Spatial | - | EVA, Mars, atmosphère réduite | Variable | 🟠 Beta |
| **MML-Bio** | Biologique | Ch. 13 | Communication animale, chimique | Variable | 🔬 Recherche |
| **MML-Graph** | Graphique | Ch. 14, 15 | Pictogrammes, écritures, symboles | Variable | ✅ Actif |
| **MML-IoT** | Internet of Things | Ch. 19 | Protocoles IoT, M2M, capteurs | 0.3-100 kbps | ✅ Actif |
| **MML-Finance** | Financier | - | Transactions, cryptomonnaies | Variable | ✅ Actif |
| **MML-Governance** | Gouvernance | - | Systèmes de vote, démocratie | Variable | 🔬 Recherche |

**Légende des statuts** :
- ✅ **Actif** : En usage actif
- 🟡 **Alpha** : Fonctionnel, en test
- 🟠 **Beta** : Presque prêt, tests avancés
- 🔬 **Recherche** : En développement

### Liste détaillée

1. [MML-Radio](01_mml_radio.md) (HF, VHF, UHF, LoRa) - ✅ Actif
2. [MML-Light](02_mml_light.md) (Photonique) - ✅ Actif
3. [MML-Haptique](03_mml_haptique.md) - 🟡 Alpha
4. [MML-Neural](04_mml_neural.md) - 🔬 Recherche
5. [MML-Space](05_mml_space.md) - 🟠 Beta
6. [MML-Bio](06_mml_bio.md) - 🔬 Recherche
7. [MML-Graph](07_mml_graph.md) - ✅ Actif
8. [MML-IoT](08_mml_iot.md) - ✅ Actif
9. [MML-Finance](09_mml_finance.md) - ✅ Actif
10. [MML-Governance](10_mml_governance.md) - 🔬 Recherche

---

## Caractéristiques communes

### Multi-modalité

- **Canaux** : Multiples simultanés
- **Usage** : Communication optimale
- **Avantages** : Redondance, efficacité
- **Performance** : Maximale

### Intégration

- **USC** : Compatible
- **NFMU** : Intégré
- **TULQ** : Compatible
- **Usage** : Système unifié

---

## Fiche récapitulative — Familles MML

### Tableau synthétique

| Famille | Description | Chapitres | Technologies | Bande passante | Statut |
|---------|-------------|-----------|---------------|----------------|--------|
| **MML-Radio** | HF, VHF, UHF, LoRa | Ch. 1, 19 | Morse, LoRaWAN, Sigfox, NB-IoT | 0.3-50 kbps | ✅ Actif |
| **MML-Light** | Photonique | Ch. 7, 8 | LED, Li‑Fi, VLC, lasers, fibre optique | 100 Mbps - 10+ Gbps | ✅ Actif |
| **MML-Haptique** | Tactile | Ch. 9, 10 | Braille, vibrations, haptique avancé | ~10-50 bits/s | 🟡 Alpha |
| **MML-Neural** | Brain-Computer Interface | - | BCI, interfaces neurales | Variable | 🔬 Recherche |
| **MML-Space** | Spatial | - | EVA, Mars, atmosphère réduite | Variable | 🟠 Beta |
| **MML-Bio** | Biologique | Ch. 13 | Communication animale, chimique | Variable | 🔬 Recherche |
| **MML-Graph** | Graphique | Ch. 14, 15 | Pictogrammes, écritures, symboles | Variable | ✅ Actif |
| **MML-IoT** | Internet of Things | Ch. 19 | Protocoles IoT, M2M, capteurs | 0.3-100 kbps | ✅ Actif |
| **MML-Finance** | Financier | - | Transactions, cryptomonnaies | Variable | ✅ Actif |
| **MML-Governance** | Gouvernance | - | Systèmes de vote, démocratie | Variable | 🔬 Recherche |

**Légende des statuts** :
- ✅ **Actif** : En usage actif
- 🟡 **Alpha** : Fonctionnel, en test
- 🟠 **Beta** : Presque prêt, tests avancés
- 🔬 **Recherche** : En développement

### Lien avec USC, NFMU et TULQ

- **USC / USC‑X** : fournit l'alphabet symbolique commun pour toutes les familles
- **NFMU** : chaque famille MML s'appuie sur un ensemble de blocs NFMU (Sound, Light, Touch, Machine, etc.)
- **TULQ** : utilise les familles MML comme couches de transport pour le langage trans‑universel

---

*Annexes : [Index](../00_index.md)*

