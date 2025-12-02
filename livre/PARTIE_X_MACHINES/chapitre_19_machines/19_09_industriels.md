# 19.9. Protocoles industriels (Modbus, Profibus, OPC-UA)

## Communication machine-machine dans l'industrie

---

## Introduction

Les **protocoles industriels** sont des langages ultra-structurés, stricts et déterministes conçus pour la communication entre machines dans les environnements industriels. Ils garantissent **fiabilité**, **prévisibilité** et **sécurité** pour les systèmes critiques.

---

## Caractéristiques communes

### Déterministe

- **Prévisibilité** : Comportement prévisible
- **Temps réel** : Latence garantie
- **Fiabilité** : Communication fiable
- **Usage** : Systèmes critiques

### Structuré

- **Syntaxe** : Formelle, stricte
- **Sémantique** : Définie exactement
- **Validation** : Stricte
- **Usage** : Communication précise

---

## Modbus

### Caractéristiques

- **Type** : Protocole série
- **Usage** : Automatisation industrielle
- **Architecture** : Maître-esclave
- **Fiabilité** : Élevée

### Variantes

#### Modbus RTU

- **Médium** : Série (RS-485)
- **Usage** : Communication locale
- **Caractéristiques** : Binaire, compact
- **Applications** : Automatisation

#### Modbus TCP/IP

- **Médium** : Ethernet
- **Usage** : Communication réseau
- **Caractéristiques** : Modbus sur TCP/IP
- **Applications** : Réseaux industriels

#### Modbus ASCII

- **Médium** : Série
- **Usage** : Communication texte
- **Caractéristiques** : ASCII, lisible
- **Applications** : Debug, développement

### Structure

- **Fonctions** : Lecture, écriture registres
- **Adresses** : Registres, coils
- **Données** : 16 bits, 32 bits
- **Usage** : Contrôle équipements

---

## Profibus

### Caractéristiques

- **Type** : Bus de terrain
- **Usage** : Automatisation industrielle
- **Architecture** : Maître-esclave, décentralisée
- **Fiabilité** : Très élevée

### Variantes

#### Profibus DP (Decentralized Periphery)

- **Usage** : Communication rapide
- **Caractéristiques** : Temps réel
- **Applications** : Automatisation
- **Performance** : Haute vitesse

#### Profibus PA (Process Automation)

- **Usage** : Processus industriels
- **Caractéristiques** : Sécurité intrinsèque
- **Applications** : Zones dangereuses
- **Sécurité** : Maximale

#### Profinet

- **Usage** : Ethernet industriel
- **Caractéristiques** : Temps réel Ethernet
- **Applications** : Réseaux industriels
- **Performance** : Très élevée

### Structure

- **Frames** : Trames structurées
- **Cycles** : Communication cyclique
- **Synchronisation** : Précise
- **Usage** : Contrôle temps réel

---

## OPC-UA (OPC Unified Architecture)

### Caractéristiques

- **Type** : Architecture unifiée
- **Usage** : Interopérabilité industrielle
- **Architecture** : Client-serveur
- **Sécurité** : Intégrée

### Fonctionnalités

#### Modèle d'information

- **Structure** : Hiérarchique
- **Métadonnées** : Complètes
- **Sémantique** : Riche
- **Usage** : Représentation données

#### Sécurité

- **Chiffrement** : Intégré
- **Authentification** : Certificats
- **Autorisation** : Granulaire
- **Usage** : Communication sécurisée

#### Transport

- **TCP** : Communication fiable
- **HTTP** : Web services
- **WebSocket** : Temps réel
- **Usage** : Multi-protocole

### Applications

- **SCADA** : Supervision
- **MES** : Manufacturing Execution System
- **ERP** : Enterprise Resource Planning
- **Usage** : Intégration systèmes

---

## Comparaison

| Aspect | Modbus | Profibus | OPC-UA |
|--------|--------|----------|--------|
| **Type** | Série/Ethernet | Bus/Ethernet | Architecture |
| **Usage** | Automatisation | Automatisation | Interopérabilité |
| **Temps réel** | Oui | Oui | Variable |
| **Sécurité** | Basique | Moyenne | Élevée |
| **Complexité** | Simple | Moyenne | Élevée |

---

## Intégration MML

### MML-Industrial

- **Fonction** : Communication industrielle
- **Protocoles** : Modbus, Profibus, OPC-UA
- **Usage** : Automatisation, contrôle
- **Intégration** : USC-C, MML-Transport

### Standardisation

- **Formats** : Standardisés
- **Interopérabilité** : Facilitée
- **Conversion** : Automatique
- **Performance** : Optimale

---

## Applications

- **Automatisation** : Contrôle processus
- **SCADA** : Supervision
- **MES** : Production
- **IoT industriel** : Industrie 4.0

---

## Avantages

### Fiabilité

- **Déterministe** : Comportement prévisible
- **Temps réel** : Latence garantie
- **Robustesse** : Résistant aux erreurs
- **Performance** : Optimale

### Standardisation

- **Protocoles** : Standardisés
- **Interopérabilité** : Facilitée
- **Compatibilité** : Large
- **Usage** : Universel industrie

---

## Limites

### Complexité

- **Protocoles** : Nombreux, incompatibles
- **Spécialisation** : Par domaine
- **Maintenance** : Complexe
- **Migration** : Difficile

---

## Lien avec MML

Les protocoles industriels démontrent :

- **Structure** : Ultra-structurée
- **Déterministe** : Prévisible
- **Fiabilité** : Critique
- **Base** pour **MML unifié**

---

*Chapitre : [Langages des Machines](19_00_index.md) | Précédent : [Formats vidéo/audio](19_08_media.md) | Suivant : [Cognition machine](19_10_cognition.md)*

