# 19.8. Formats vidéo/audio : les langages de signaux complexes

## Communication multimédia machine-machine

---

## Introduction

Les **formats vidéo/audio** sont des langages de signaux complexes qui encodent des informations multimédia. Chaque format possède sa propre **grammaire** et sa propre **syntaxe**, formant un langage spécialisé pour la communication machine-machine de données multimédia.

---

## Formats audio

### PCM (Pulse Code Modulation)

- **Type** : Non compressé, échantillonnage
- **Usage** : Audio haute qualité
- **Caractéristiques** : Fidélité maximale
- **Applications** : Production, mastering
- **Débit** : Élevé (non compressé)

### MP3 (MPEG Audio Layer 3)

- **Type** : Compressé avec perte
- **Usage** : Audio grand public
- **Caractéristiques** : Compression efficace
- **Applications** : Streaming, stockage
- **Débit** : Variable (128-320 kbps)

### Opus

- **Type** : Compressé, open source
- **Usage** : Voix et audio général
- **Caractéristiques** : Très efficace, faible latence
- **Applications** : VoIP, streaming
- **Débit** : 6-510 kbps

### AAC (Advanced Audio Coding)

- **Type** : Compressé avec perte
- **Usage** : Audio moderne
- **Caractéristiques** : Meilleure qualité que MP3
- **Applications** : Streaming, mobile
- **Débit** : Variable (64-320 kbps)

### FLAC (Free Lossless Audio Codec)

- **Type** : Compressé sans perte
- **Usage** : Audio haute qualité
- **Caractéristiques** : Compression sans perte
- **Applications** : Archivage, audiophile
- **Débit** : Variable (sans perte)

---

## Formats vidéo

### H.264 (AVC - Advanced Video Coding)

- **Type** : Compressé avec perte
- **Usage** : Vidéo standard
- **Caractéristiques** : Très répandu
- **Applications** : Streaming, stockage
- **Débit** : Variable (1-50 Mbps)

### HEVC (H.265 - High Efficiency Video Coding)

- **Type** : Compressé avec perte
- **Usage** : Vidéo haute efficacité
- **Caractéristiques** : 50% meilleur que H.264
- **Applications** : 4K, 8K, streaming
- **Débit** : Variable (optimisé)

### AV1 (Alliance for Open Media Video 1)

- **Type** : Compressé, open source
- **Usage** : Vidéo moderne
- **Caractéristiques** : Meilleure compression
- **Applications** : Streaming, web
- **Débit** : Variable (très efficace)

### VVC (Versatile Video Coding - H.266)

- **Type** : Compressé avec perte
- **Usage** : Vidéo nouvelle génération
- **Caractéristiques** : 50% meilleur que HEVC
- **Applications** : 8K, réalité virtuelle
- **Débit** : Variable (ultra efficace)

### MPEG-DASH (Dynamic Adaptive Streaming over HTTP)

- **Type** : Protocole streaming adaptatif
- **Usage** : Streaming vidéo
- **Caractéristiques** : Adaptation qualité
- **Applications** : Streaming web
- **Débit** : Adaptatif

### HDR10 / Dolby Vision

- **Type** : Métadonnées HDR
- **Usage** : Vidéo haute dynamique
- **Caractéristiques** : Gamme dynamique étendue
- **Applications** : TV moderne, streaming
- **Débit** : Compatible codecs vidéo

---

## Grammaire des formats

### Structure

Chaque format possède sa propre **grammaire** :

- **Headers** : Métadonnées, configuration
- **Frames** : Unités de données
- **Synchronisation** : Timestamps, séquences
- **Compression** : Algorithmes spécifiques

### Syntaxe

- **Audio** : Échantillons, canaux, fréquence
- **Vidéo** : Frames, résolution, fps, codec
- **Conteneurs** : MP4, MKV, WebM, AVI

---

## Communication machine-machine

### Streaming

- **Protocoles** : HTTP, RTMP, WebRTC
- **Formats** : MPEG-DASH, HLS
- **Usage** : Diffusion en temps réel
- **Performance** : Adaptatif selon bande passante

### Stockage

- **Formats** : MP4, MKV, AVI
- **Codecs** : H.264, HEVC, AV1
- **Usage** : Archivage, distribution
- **Performance** : Compression optimisée

### Transmission

- **Réseaux** : Internet, CDN
- **Protocoles** : TCP, UDP, QUIC
- **Usage** : Distribution globale
- **Performance** : Optimisée pour latence

---

## Intégration MML

### MML-Media

- **Fonction** : Communication multimédia
- **Formats** : Tous formats supportés
- **Usage** : Streaming, stockage
- **Intégration** : USC, MML-Transport

### Compression

- **MMLC** : Compression sémantique
- **Formats** : Compatible tous codecs
- **Usage** : Optimisation transmission
- **Performance** : Maximale

---

## Applications

- **Streaming** : Vidéo, audio en temps réel
- **Stockage** : Archivage multimédia
- **Transmission** : Distribution globale
- **Production** : Création contenu

---

## Avantages

### Efficacité

- **Compression** : Optimisée
- **Qualité** : Variable selon besoin
- **Débit** : Adaptatif
- **Performance** : Maximale

### Universalité

- **Formats** : Standardisés
- **Interopérabilité** : Multi-plateformes
- **Compatibilité** : Large
- **Usage** : Universel

---

## Limites

### Complexité

- **Codecs** : Nombreux, incompatibles
- **Licences** : Variables
- **Qualité** : Compromis compression/qualité
- **Performance** : Dépendante matériel

---

## Lien avec MML

Les formats vidéo/audio démontrent :

- **Grammaire** : Structure formelle
- **Compression** : Optimisée
- **Standardisation** : Formats communs
- **Base** pour **MML unifié**

---

*Chapitre : [Langages des Machines](19_00_index.md) | Précédent : [Formats numériques](19_06_formats.md) | Suivant : [Protocoles industriels](19_09_industriels.md)*

