# Chapitre 19 — LANGAGES DES MACHINES ET PROTOCOLES MODERNES

## Quand les machines communiquent

---

## Sommaire du chapitre

1. [Signaux électriques (0/1)](19_01_electriques.md)
2. [Binaire et instructions CPU](19_02_binaire.md)
3. [Protocoles réseaux (TCP/IP, TLS, DNS)](19_03_reseaux.md)
4. [Radio (AM/FM, PSK, LoRa, APRS, FT8)](19_04_radio.md)
5. [Fibre et photonique (QAM, DWDM)](19_05_fibre.md)
6. [Formats numériques (JSON, Protobuf, CBOR, Avro)](19_06_formats.md)
7. [Formats vidéo/audio (PCM, MP3, H.264, HEVC)](19_08_media.md)
8. [Protocoles industriels (Modbus, Profibus, OPC-UA)](19_09_industriels.md)
9. [Cognition machine (patterns, bitstreams, entropies)](19_10_cognition.md)
10. [Limites des langages machine](19_11_limites.md)
11. [USC-TECH et MML-Tech (futur)](19_12_usc_tech.md)
12. [Vers MML unifié](19_07_mml_unifie.md)

---

## Introduction

Les machines ont leurs propres langages — binaires, structurés, sans ambiguïté. De l'instruction CPU au protocole réseau, ces langages forment l'infrastructure invisible de notre monde numérique.

---

## Hiérarchie des langages machine

```
Couche application (JSON, XML, HTTP)
        ↓
Couche transport (TCP, UDP)
        ↓
Couche réseau (IP)
        ↓
Couche liaison (Ethernet, Wi-Fi)
        ↓
Couche physique (signaux électriques/optiques)
```

---

## Caractéristiques

| Aspect | Description |
|--------|-------------|
| **Canal** | Électrique, optique, radio |
| **Structure** | Formelle, déterministe |
| **Ambiguïté** | Zéro (idéalement) |
| **Vitesse** | Gbps à Tbps |
| **Erreurs** | Détection/correction intégrées |

---

## Tableau comparatif des protocoles et formats

| Protocole/Format | Type | Bande passante | Latence | Portée | Usage principal |
|------------------|------|----------------|---------|--------|-----------------|
| **HTTP/1.1** | Application | Variable | 50-500 ms | Internet | Web |
| **HTTP/2** | Application | Variable | 30-200 ms | Internet | Web moderne |
| **HTTP/3 (QUIC)** | Application | Variable | 20-100 ms | Internet | Web ultra-rapide |
| **TCP/IP** | Transport/Réseau | Variable | 10-100 ms | Internet | Base Internet |
| **UDP** | Transport | Variable | 1-10 ms | Internet | Temps réel |
| **TLS 1.3** | Sécurité | Variable | +5-20 ms | Internet | Chiffrement |
| **DNS** | Résolution | Variable | 1-50 ms | Internet | Noms de domaine |
| **MQTT** | IoT | 0.3-50 kbps | 100-1000 ms | Variable | IoT, capteurs |
| **LoRaWAN** | Radio LPWAN | 0.3-50 kbps | 1-10 s | 2-15 km | IoT longue portée |
| **Sigfox** | Radio LPWAN | 100-600 bps | 1-10 s | 3-50 km | IoT ultra-LP |
| **NB-IoT** | Radio cellulaire | 20-250 kbps | 1.5-10 s | Variable | IoT cellulaire |
| **LTE-M** | Radio cellulaire | 200 kbps - 1 Mbps | 100-500 ms | Variable | IoT mobile |
| **Modbus RTU** | Industriel | 1.2-115.2 kbps | 10-100 ms | 1.2 km | Automatisation |
| **Modbus TCP** | Industriel | 10-1000 Mbps | 1-10 ms | Réseau | Automatisation IP |
| **Profibus** | Industriel | 9.6 kbps - 12 Mbps | 1-10 ms | 100 m - 1.2 km | Industrie |
| **OPC-UA** | Industriel | Variable | 1-100 ms | Réseau | Industrie 4.0 |
| **JSON** | Format | Variable | N/A | Stockage | Données structurées |
| **Protobuf** | Format | Variable | N/A | Stockage | Données binaires |
| **CBOR** | Format | Variable | N/A | Stockage | Données compactes |
| **Avro** | Format | Variable | N/A | Stockage | Big Data |

**Notes** :
- **Bande passante** : Dépend de la couche physique sous-jacente
- **Latence** : Temps de réponse typique (varie selon distance et charge)
- **Portée** : Distance physique ou logique maximale

---

## Vers MML

**MML** vise à unifier :
- Langages humains contraints
- Protocoles machine
- Communication inter-espèces
- Transmission interplanétaire

---

*Partie : [PARTIE X — Langages Machines](../)*

