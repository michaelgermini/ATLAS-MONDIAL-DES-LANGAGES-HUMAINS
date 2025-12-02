# Annexe C — Familles MML

## Minimal Meta Language — Protocoles par domaine

---

## Architecture MML

```
                    MML-Core
                       |
    +------------------+------------------+
    |         |        |        |         |
MML-Radio  MML-Light  MML-Haptique  MML-Neural
    |         |        |        |
MML-Space MML-Bio  MML-IoT  MML-Finance
```

---

## MML-Core

### Fonction
Grammaire de base, commune à toutes les variantes.

### Composants
- Syntaxe DNF (Disjunctive Normal Form)
- Headers standardisés
- Checksums
- FEC (Forward Error Correction)
- Compression sémantique

---

## MML-Radio

### Spécification
- Optimisé HF/VHF/UHF
- Compatible LoRa, APRS
- QRP-friendly

### Structure de trame
```
[SYNC][HEADER][LENGTH][PAYLOAD][CRC]
```

---

## MML-Light (Photonique)

### Spécification
- LED, Laser, IR
- VLC, Li-Fi ready
- Multi-couleur

### Applications
- Drones
- Maritime
- Tactique

---

## MML-Haptique

### Spécification
- Braille-8 compatible
- Patterns vibratoires
- Textiles intelligents

### Applications
- Accessibilité
- Réalité augmentée tactile
- Communication silencieuse

---

## MML-Neural

### Spécification (futur)
- EEG/EMG
- Interface cerveau-machine
- Réduction artefacts

---

## MML-Space

### Spécification
- Tolérant latence
- Résistant radiation
- Longue durée

### Applications
- EVA astronautes
- Robots Mars/Lune
- Communications deep space

---

## MML-Bio

### Spécification
- Encodage ADN
- Stockage millénaire
- Redondance biologique

---

## MML-IoT

### Spécification
- Ultra basse consommation
- Messages courts
- Mesh compatible

---

## MML-Finance

### Spécification
- Transactions sécurisées
- Audit trail
- Smart contracts

---

## MML-Governance

### Spécification
- Votes
- Décisions
- Traçabilité

---

## Interopérabilité

Toutes les variantes MML partagent :
1. Le même USC-Core
2. La même grammaire DNF
3. Les mêmes headers
4. La même sémantique

→ **Traduction automatique** entre variantes.

---

*[Retour aux Annexes](./)*

