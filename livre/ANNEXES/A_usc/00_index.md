# Annexe A — USC : Universal Symbolic Core

## Les cœurs symboliques universels

---

## Sommaire

1. [USC-96 (Core compact)](01_usc_96.md)
2. [USC-128 (Core recommandé)](02_usc_128.md)
3. [USC-256 (Core étendu)](03_usc_256.md)

---

## Introduction

L'**USC (Universal Symbolic Core)** est le système de symboles fondamental qui sert de base à toute l'architecture universelle. Trois variantes sont définies selon les besoins : compact (96), recommandé (128), et étendu (256).

---

## Diagramme Mermaid des variantes USC

```mermaid
graph TB
    USC[\"USC — Universal Symbolic Core\"]

    USC96[\"USC-96\\nCore compact\\n96 symboles\"]
    USC128[\"USC-128\\nCore recommandé\\n128 symboles\"]
    USC256[\"USC-256\\nCore étendu\\n256 symboles\"]

    USC --> USC96
    USC --> USC128
    USC --> USC256

    subgraph \"Usages\"
      U1[\"Dispositifs contraints\\n(urgence, embarqué)\"]
      U2[\"Usage général\\n(humain + machine)\"]
      U3[\"Recherche / futur\\n(conlangs, IA, archives)\"]
    end

    USC96 --> U1
    USC128 --> U2
    USC256 --> U3
```

---

## Variantes

| Variante | Symboles | Usage | Caractéristiques |
|----------|----------|-------|------------------|
| **USC-96** | 96 | Compact, minimal | Optimisé taille |
| **USC-128** | 128 | Recommandé | Équilibre taille/fonctionnalité |
| **USC-256** | 256 | Étendu | Maximum fonctionnalité |

---

## Fiche récapitulative — USC dans l'architecture

### Cores de base

- **USC-96** : Core compact (96 symboles) — Usage minimal — Dispositifs contraints (urgence, embarqué)
- **USC-128** : Core recommandé (128 symboles) — Usage standard — Usage général (humain + machine)
- **USC-256** : Core étendu (256 symboles) — Usage avancé — Recherche / futur (conlangs, IA, archives)

### Lien avec les extensions USC-X (Annexe B)

Les cœurs USC-96/128/256 servent de base aux **16 extensions USC-X** :
- Canaux sensoriels : USC-A (Audio), USC-G (Gestuel), USC-L (Lumière), USC-H (Haptique), USC-V (Vibratoire)
- Supports / milieux : USC-P (Pneumatique), USC-M (Mécanique), USC-B (Bio-ADN)
- Cognition / représentation : USC-F (Facial), USC-I (Iconique), USC-E (Oculaire)
- Tech / futur : USC-N (Neural), USC-Q (Quantique), USC-S (Spatial), USC-R (Radio), USC-C (Code)

Ces variantes sont ensuite intégrées dans :
- **MML** (Annexe C) : couches multi-modales
- **NFMU** (Annexe D) : blocs modulaires
- **TULQ** (Ch. 21) : couche trans-universelle

---

*Annexes : [Index](../00_index.md)*

