# 19.1. Signaux électriques (0/1)

## Le langage fondamental des machines

---

## Introduction

Les **signaux électriques binaires (0/1)** sont la **base fondamentale** de toute communication machine. Ils représentent le **langage le plus simple et le plus universel** pour les systèmes électroniques.

---

## Principe binaire

### États électriques

- **0 (LOW)** : Tension basse (généralement 0V)
- **1 (HIGH)** : Tension haute (généralement 3.3V ou 5V)
- **Représentation** : Deux états distincts
- **Usage** : Communication numérique

### Avantages

- **Simplicité** : Deux états seulement
- **Fiabilité** : Résistant au bruit
- **Vitesse** : Transmission rapide
- **Universalité** : Standardisé

---

## Types de signaux

### Signaux numériques

- **Caractéristiques** : États discrets (0/1)
- **Usage** : Communication numérique
- **Avantages** : Fiabilité, précision
- **Exemples** : Données binaires, instructions

### Signaux analogiques

- **Caractéristiques** : Valeurs continues
- **Usage** : Communication analogique
- **Conversion** : ADC/DAC nécessaire
- **Exemples** : Audio, vidéo analogique

---

## Codage

### Représentation

- **Bit** : Unité de base (0 ou 1)
- **Byte** : 8 bits
- **Mot** : 16, 32, 64 bits
- **Usage** : Données, instructions

### Encodage

- **NRZ** : Non-Return-to-Zero
- **Manchester** : Encodage avec horloge
- **Differential** : Encodage différentiel
- **Usage** : Transmission fiable

---

## Transmission

### Canaux

- **Fils** : Conducteurs électriques
- **Câbles** : Coaxiaux, paires torsadées
- **Usage** : Communication filaire
- **Avantages** : Fiabilité, vitesse

### Vitesses

- **Basse vitesse** : Kbps
- **Moyenne vitesse** : Mbps
- **Haute vitesse** : Gbps
- **Très haute vitesse** : Tbps

---

## Détection et correction d'erreurs

### Détection

- **Parité** : Bit de parité
- **CRC** : Cyclic Redundancy Check
- **Checksum** : Somme de contrôle
- **Usage** : Détection d'erreurs

### Correction

- **FEC** : Forward Error Correction
- **Codes correcteurs** : Hamming, Reed-Solomon
- **Redondance** : Bits supplémentaires
- **Usage** : Correction automatique

---

## Applications

### Informatique

- **CPU** : Instructions machine
- **Mémoire** : Stockage binaire
- **Bus** : Communication interne
- **Usage** : Systèmes informatiques

### Réseaux

- **Ethernet** : Communication réseau
- **USB** : Communication périphérique
- **SATA** : Stockage
- **Usage** : Interfaces standards

### Électronique

- **Microcontrôleurs** : Contrôle
- **Capteurs** : Acquisition
- **Actionneurs** : Commande
- **Usage** : Systèmes embarqués

---

## Avantages

### Simplicité

- **Deux états** : Facile à implémenter
- **Fiabilité** : Résistant au bruit
- **Vitesse** : Transmission rapide
- **Universalité** : Standardisé

### Applications

- **Informatique** : Base de tous les systèmes
- **Réseaux** : Communication fiable
- **Électronique** : Contrôle précis
- **Innovation** : Continue

---

## Limites

### Bande passante

- **Limite physique** : Capacité du canal
- **Débit** : Limité par la fréquence
- **Distance** : Atténuation
- **Bruit** : Interférences

### Complexité

- **Codage** : Nécessaire pour données complexes
- **Protocoles** : Couches supplémentaires
- **Synchronisation** : Horloge nécessaire
- **Fiabilité** : Gestion d'erreurs

---

## Lien avec MML

Les signaux électriques démontrent :

- **Base** : Fondamentale pour machines
- **Simplicité** : Deux états
- **Fiabilité** : Résistant aux erreurs
- **Base** pour **MML unifié**

---

*Chapitre : [Langages des Machines](19_00_index.md) | Suivant : [Binaire et CPU](19_02_binaire.md)*

