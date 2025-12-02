# Annexe D — Architecture NFMU

## Nodal Field Modular Units : Blocs fondamentaux

---

## Sommaire

1. [Nodal Field Modular Units](01_nodal_field.md)
2. [Blocs fondamentaux de communication universelle](02_blocs_fondamentaux.md)

---

## Introduction

**NFMU** (Nodal Field Modular Units) sont les **blocs fondamentaux de communication universelle** qui forment la base modulaire de l'architecture.

---

## Diagramme Mermaid de l'architecture NFMU

```mermaid
graph TB
    NFMU[\"NFMU — Nodal Field Modular Units\"]

    subgraph \"Blocs par modalité\"
      NF_Sound[\"NFMU-Sound\\nBlocs sonores\"] 
      NF_Gesture[\"NFMU-Gesture\\nBlocs gestuels\"] 
      NF_Touch[\"NFMU-Touch\\nBlocs tactiles\"] 
      NF_Light[\"NFMU-Light\\nBlocs lumineux\"] 
      NF_Symbol[\"NFMU-Symbol\\nBlocs symboliques\"] 
      NF_Machine[\"NFMU-Machine\\nBlocs machines\"] 
      NF_Social[\"NFMU-Social\\nBlocs sociaux\"]
    end

    NFMU --> NF_Sound
    NFMU --> NF_Gesture
    NFMU --> NF_Touch
    NFMU --> NF_Light
    NFMU --> NF_Symbol
    NFMU --> NF_Machine
    NFMU --> NF_Social

    subgraph \"Intégration\"
      USC[\"USC-X\"] 
      MML[\"MML-Layers\"] 
      TULQ[\"TULQ\"]
    end

    USC --> NFMU --> MML --> TULQ
```

---

## Concept

### Unités modulaires

- **Blocs** : Unités de base
- **Composition** : Modulaire
- **Usage** : Construction systèmes
- **Caractéristiques** : Réutilisables

### Champs nodaux

- **Nœuds** : Points de connexion
- **Champs** : Réseaux de nœuds
- **Usage** : Communication distribuée
- **Caractéristiques** : Scalable

---

## Architecture

### Blocs fondamentaux

- **NFMU-Sound** : Blocs sonores
- **NFMU-Gesture** : Blocs gestuels
- **NFMU-Touch** : Blocs tactiles
- **NFMU-Light** : Blocs lumineux
- **NFMU-Symbol** : Blocs symboliques
- **NFMU-Machine** : Blocs machines
- **NFMU-Social** : Blocs sociaux

### Composition

- **Assemblage** : Blocs combinables
- **Usage** : Systèmes complexes
- **Avantages** : Modularité, flexibilité
- **Performance** : Optimale

---

## Intégration

### USC

- **Compatible** : Tous USC
- **Usage** : Normalisation
- **Avantages** : Standardisation
- **Performance** : Optimale

### MML

- **Compatible** : Tous MML
- **Usage** : Transport
- **Avantages** : Multi-modal
- **Performance** : Optimale

### TULQ

- **Compatible** : TULQ
- **Usage** : Communication universelle
- **Avantages** : Universalité
- **Performance** : Optimale

---

## Fiche récapitulative — Blocs NFMU

### Tableau synthétique

| Bloc | Modalité | Description | Usage |
|------|----------|-------------|-------|
| **NFMU-Sound** | Sonore | Blocs sonores — unités modulaires pour communication sonore | Morse, sifflements, tambours, radios |
| **NFMU-Gesture** | Gestuel | Blocs gestuels — unités modulaires pour communication gestuelle | Langues des signes, gestes tactiques |
| **NFMU-Touch** | Tactile | Blocs tactiles — unités modulaires pour communication tactile | Braille, interfaces haptique/vibratoire |
| **NFMU-Light** | Lumineux | Blocs lumineux — unités modulaires pour communication lumineuse | Signaux visuels, VLC, Li‑Fi |
| **NFMU-Symbol** | Symbolique | Blocs symboliques — unités modulaires pour communication symbolique | Pictogrammes, écritures, codes |
| **NFMU-Machine** | Machine | Blocs machines — unités modulaires pour communication machine | Protocoles, formats, IoT, réseaux |
| **NFMU-Social** | Social | Blocs sociaux — unités modulaires pour communication sociale | Micro‑expressions, rituels, statuts |

### Caractéristiques générales

- **Modularité** : Blocs composables et réutilisables — construction flexible de systèmes
- **Intégration** : Compatible avec USC‑X, familles MML et TULQ — architecture unifiée
- **Usage** : Construction de systèmes de communication complexes — scalables et extensibles
- **Composition** : Assemblage de blocs pour adapter la communication à chaque contexte

---

## Applications

- **Construction** : Systèmes de communication
- **Extension** : Nouvelles fonctionnalités
- **Intégration** : Systèmes existants
- **Innovation** : Nouvelles applications

---

*Annexes : [Index](../00_index.md)*

