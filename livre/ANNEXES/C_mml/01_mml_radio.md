# MML-Radio (HF, VHF, UHF, LoRa)

## Communication radio multi-modale

---

## Introduction

**MML-Radio** intègre les communications radio sur **plusieurs bandes de fréquences** (HF, VHF, UHF, LoRa) pour une communication optimale selon les conditions.

---

## Bandes de fréquences

### HF (High Frequency)

- **Fréquence** : 3-30 MHz
- **Usage** : Communication longue distance
- **Propagation** : Ionosphère
- **Applications** : Radioamateurs, maritime

### VHF (Very High Frequency)

- **Fréquence** : 30-300 MHz
- **Usage** : Communication locale
- **Propagation** : Ligne de vue
- **Applications** : Radio FM, aviation

### UHF (Ultra High Frequency)

- **Fréquence** : 300 MHz - 3 GHz
- **Usage** : Communication courte distance
- **Propagation** : Ligne de vue
- **Applications** : Télévision, mobile

### LoRa (Long Range)

- **Fréquence** : 868/915 MHz
- **Usage** : IoT, longue portée
- **Propagation** : Ligne de vue
- **Applications** : Capteurs, IoT

---

## Caractéristiques

### Multi-bande

- **Sélection** : Automatique selon conditions
- **Usage** : Communication optimale
- **Avantages** : Fiabilité, portée
- **Performance** : Adaptative

### Intégration

- **USC-R** : Compatible
- **Protocoles** : Standardisés
- **Usage** : Communication radio
- **Performance** : Optimale

---

## Architecture technique

### MML-Radio-Base

- **HF-Compatible** : Optimisé pour propagation ionosphérique
- **QRP-Friendly** : Faible puissance (QRP = Low Power)
- **DNF** : Disjunctive Normal Form pour séquençage minimal
- **Checksums USC** : Vérification d'intégrité

### USC-A (Audio Minimal)

- **Codage 4-units** : 4 unités au lieu de 2 (· – •• ––)
- **Système base-4** : 16 symboles → pont avec USC-96
- **Mappage direct** : USC-A → USC-96
- **Résilience bruit HF** : Correction d'erreurs robuste
- **FEC MML-Core** : Forward Error Correction intégré

### USC-R (Radio Minimal Layer)

- **Optimisé LoRa/APRS** : Compatible protocoles existants
- **Paquets minimalistes** : Headers optimisés
- **Header TULC-ready** : Préparé pour TULQ

### Adaptations par bande

#### MML-Radio-HF
- **Fréquence** : 3-30 MHz
- **Propagation** : Ionosphère
- **Usage** : Longue distance, radioamateurs
- **Encapsulation** : Progressive selon conditions

#### MML-Radio-VHF
- **Fréquence** : 30-300 MHz
- **Propagation** : Ligne de vue
- **Usage** : Communication locale
- **Encapsulation** : Standard

#### MML-Radio-UHF
- **Fréquence** : 300 MHz - 3 GHz
- **Propagation** : Ligne de vue
- **Usage** : Communication courte distance
- **Encapsulation** : Optimisée

#### MML-Radio-LoRa
- **Fréquence** : 868/915 MHz
- **Propagation** : Ligne de vue
- **Usage** : IoT, longue portée
- **Encapsulation** : Ultra-compacte

## Structure de trame

```
[SYNC][HEADER][LENGTH][PAYLOAD][CRC]
```

- **SYNC** : Synchronisation
- **HEADER** : Métadonnées (bande, mode, etc.)
- **LENGTH** : Longueur payload
- **PAYLOAD** : Données USC encodées
- **CRC** : Vérification d'intégrité

## Applications

- **Radioamateurs** : Communication hobby, HF d'urgence
- **Maritime** : Navigation, sécurité, interop mairie–armée–civils
- **Aviation** : Contrôle aérien
- **IoT** : Capteurs, monitoring, LoRaWAN
- **Urgence** : Communications d'urgence, interopérabilité

## Intégration

### Avec USC
- **USC-A** : Audio minimal intégré
- **USC-R** : Radio minimal intégré
- **USC-96/128/256** : Compatible tous cores

### Avec MML-Core
- **DNF** : Séquençage minimal
- **FEC** : Correction d'erreurs
- **Compression** : Sémantique

### Avec TULQ
- **Headers** : TULC-ready
- **Préparation** : Communication trans-universelle

---

*Annexe C : [MML](00_index.md) | Suivant : [MML-Light](02_mml_light.md)*

