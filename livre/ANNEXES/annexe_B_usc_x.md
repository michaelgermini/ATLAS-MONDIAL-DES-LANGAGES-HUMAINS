# Annexe B — Les 16 Extensions USC-X

## Couches multi-canaux

---

## Table des extensions

| Code | Nom | Canal | Statut | Usage principal |
|------|-----|-------|--------|-----------------|
| USC-A | Audio | Son/Impulsions | Prêt | Radio, urgence |
| USC-G | Gestuel | Mains/Corps | Alpha | VR, tactique |
| USC-L | Light | Photonique | Beta | Drones, maritime |
| USC-H | Haptique | Tactile | Alpha | Aveugles, textiles |
| USC-V | Vibratoire | Vibration | Prototype | Wearables |
| USC-P | Pneumatique | Souffle | Recherche | Plongée |
| USC-M | Mécanique | Physique | Stable | Archives |
| USC-F | Facial | Visage | Expérimental | IA, sécurité |
| USC-N | Neural | Cerveau | Futur proche | BCI |
| USC-Q | Quantique | Qubits | Futur | Comm. QKD |
| USC-S | Spatial | Extra-atm. | Beta | EVA, Mars |
| USC-R | Radio | HF/VHF/UHF | Alpha | Amateur, LoRa |
| USC-C | Code | Informatique | Stable | Programmation |
| USC-I | Iconique | Pictogrammes | Stable | International |
| USC-E | Oculaire | Regard | Expérimental | Médical |
| USC-B | Bio-ADN | Génétique | Futur | Archives ADN |

---

## USC-A — Audio Layer

### Spécification
- **Base** : 4 états (vs 2 pour Morse)
- **Symboles** : 96 mappés
- **Applications** : Radio HF, urgence, IoT audio

### Structure
```
État 0 : Silence
État 1 : Impulsion courte basse
État 2 : Impulsion courte haute
État 3 : Impulsion longue
```

---

## USC-G — Gestuel Layer

### Spécification
- **Dimensions** : 4 (forme, orientation, emplacement, mouvement)
- **Symboles** : 96 gestes-iconèmes
- **Compatible** : LSF, ASL, BSL partiellement

### Structure
- 16 formes de main
- 8 orientations
- 12 emplacements
- 8 mouvements

---

## USC-L — Light Layer

### Spécification
- **Canaux** : Flash, Couleur, Direction
- **Symboles** : 96 combinaisons

### Structure
- 12 états de flash
- 8 couleurs (RGB + IR + UV)
- 8 directions

---

## USC-H — Haptique Layer

### Spécification
- **Base** : 8 points (Braille étendu)
- **Symboles** : 256 combinaisons

### Structure
- Compatible Braille-8
- Patterns vibratoires
- Multi-fréquence

---

## USC-V — Vibration Layer

### Spécification
- **Canaux** : Impulsion, Pattern, Intensité
- **Applications** : Montres, gants, vêtements

---

## USC-N — Neural Layer

### Spécification (futur)
- **Base** : 8 motifs EEG/EMG universels
- **Mapping** : → USC-96
- **Applications** : BCI, médical

---

## USC-Q — Quantum Layer

### Spécification (futur)
- Codage sur qubits
- Superpositions
- Intrication pour relations

---

## USC-S — Spatial Layer

### Spécification
- Optimisé vide spatial
- Signaux directionnels
- Robuste radiation

---

## Interopérabilité

Toutes les extensions USC sont **mutuellement convertibles** :

```
USC-A ↔ USC-G ↔ USC-L ↔ USC-H
     \    |    /
      \   |   /
       USC-Core
```

Le même message peut être transmis sur n'importe quel canal.

---

*[Retour aux Annexes](./)*

