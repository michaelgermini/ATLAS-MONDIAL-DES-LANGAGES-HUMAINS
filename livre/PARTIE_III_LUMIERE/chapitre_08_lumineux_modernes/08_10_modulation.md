# 8.10. Modulation numérique optique (OOK, PPM, FSK)

## Techniques de codage de l'information lumineuse

---

## Introduction

La **modulation numérique optique** transforme l'information numérique en signaux lumineux. Plusieurs techniques existent : **OOK, PPM, FSK** et leurs variantes.

---

## OOK (On-Off Keying)

### Principe

- **Allumé** = 1 (bit)
- **Éteint** = 0 (bit)
- **Simple** : Deux états
- **Efficace** : Facile à implémenter

### Caractéristiques

| Aspect | Valeur |
|--------|--------|
| **États** | 2 (allumé/éteint) |
| **Complexité** | Faible |
| **Bande passante** | kbps-Mbps |
| **Efficacité** | Moyenne |

### Avantages

- **Simplicité** : Facile à implémenter
- **Robustesse** : Résistant aux erreurs
- **Efficacité** : Bonne pour applications basiques
- **Coût** : Faible

### Applications

- **Morse optique** : Codage basique
- **Signaux** simples
- **IoT** : Communication basique
- **Urgence** : Codes d'alerte

---

## PPM (Pulse Position Modulation)

### Principe

- **Position** du pulse = Information
- **Temps** : Variable selon position
- **Précision** : Temporelle critique
- **Efficacité** : Énergétique améliorée

### Caractéristiques

| Aspect | Valeur |
|--------|--------|
| **États** | Multiple (positions) |
| **Complexité** | Moyenne |
| **Bande passante** | Mbps |
| **Efficacité** | Élevée (énergétique) |

### Avantages

- **Efficacité énergétique** : Améliorée
- **Précision** : Temporelle
- **Bande passante** : Moyenne-élevée
- **Applications** : Avancées

### Applications

- **LED** : Communication avancée
- **VLC** : Visible Light Communication
- **IoT** : Réseaux de capteurs
- **Applications** : Modernes

---

## FSK (Frequency Shift Keying)

### Principe

- **Fréquence** = Information
- **Modulation** : Fréquentielle
- **Robustesse** : Aux erreurs
- **Efficacité** : Spectrale

### Caractéristiques

| Aspect | Valeur |
|--------|--------|
| **États** | Multiple (fréquences) |
| **Complexité** | Élevée |
| **Bande passante** | Mbps-Gbps |
| **Efficacité** | Élevée (spectrale) |

### Avantages

- **Robustesse** : Aux erreurs
- **Efficacité spectrale** : Élevée
- **Bande passante** : Élevée
- **Applications** : Avancées

### Applications

- **Li-Fi** : Light Fidelity
- **Optique P2P** : Point-à-point
- **Backbone** : Infrastructure
- **Applications** : Haut débit

---

## Comparaison des techniques

| Aspect | OOK | PPM | FSK |
|--------|-----|-----|-----|
| **Complexité** | Faible | Moyenne | Élevée |
| **Bande passante** | kbps-Mbps | Mbps | Mbps-Gbps |
| **Efficacité énergétique** | Moyenne | Élevée | Moyenne |
| **Efficacité spectrale** | Faible | Moyenne | Élevée |
| **Robustesse** | Moyenne | Moyenne | Élevée |
| **Applications** | Basiques | Avancées | Haut débit |

---

## Techniques avancées

### OFDM (Orthogonal Frequency Division Multiplexing)

- **Multi-porteuses** : Fréquences multiples
- **Efficacité** : Spectrale maximale
- **Bande passante** : Gbps
- **Applications** : Li-Fi, optique avancée

### QAM (Quadrature Amplitude Modulation)

- **Amplitude + Phase** : Deux dimensions
- **Efficacité** : Spectrale élevée
- **Bande passante** : Gbps-Tbps
- **Applications** : Optique avancée

---

## Choix de technique

### Critères

| Critère | Technique recommandée |
|--------|---------------------|
| **Simplicité** | OOK |
| **Efficacité énergétique** | PPM |
| **Bande passante** | FSK, OFDM |
| **Robustesse** | FSK |
| **Coût** | OOK |

---

## Lien avec MML-Photonics

Les techniques de modulation démontrent :

- **Diversité** des approches
- **Optimisation** selon besoins
- **Évolutivité** future
- **Standardisation** possible

Ces techniques sont intégrées dans **MML-Photonics**.

---

*Chapitre : [Langages Lumineux Modernes](08_00_index.md) | Précédent : [Li-Fi](08_09_lifi.md) | Suivant : [MML-Photonics](08_11_mml_photonics.md)*

