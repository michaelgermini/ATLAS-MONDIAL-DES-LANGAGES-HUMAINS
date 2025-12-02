# Chapitre 8 — LANGAGES LUMINEUX MODERNES

## LED • Laser • IR • UV • VLC • Li-Fi

---

## Sommaire du chapitre

1. [La lumière devient protocole](08_01_lumiere_protocole.md)
2. [LED haute fréquence](08_02_led.md)
3. [Lasers codés](08_03_lasers.md)
4. [Transmissions optiques point-à-point](08_04_optique_p2p.md)
5. [IR tactique (infrarouge)](08_05_infrarouge.md)
6. [UV (ultraviolet)](08_06_ultraviolet.md)
7. [Écrans micro-flash](08_07_ecrans_micro_flash.md)
8. [VLC (Visible Light Communication)](08_08_vlc.md)
9. [Li-Fi](08_09_lifi.md)
10. [Modulation numérique optique](08_10_modulation.md)
11. [MML-Photonics : le futur standard](08_11_mml_photonics.md)
12. [Technologies émergentes (OLED, Micro-LED, Quantum Dots)](08_12_emergentes.md)

---

## Introduction

Le XXIe siècle transforme les langages lumineux historiques en **protocoles de communication avancés**. De la simple LED aux communications quantiques, la lumière devient un canal de transmission majeur.

---

## Technologies couvertes

| Technologie | Bande passante | Portée | Longueur d'onde | Usage | Standard |
|-------------|----------------|--------|----------------|-------|----------|
| **LED simple** | 1-10 kbps | 1-100 m | 400-700 nm | Signalisation | - |
| **VLC** | 10-100 Mbps | 1-50 m | 400-700 nm | Communication indoor | IEEE 802.15.7, ITU-T G.9991 |
| **Li-Fi** | 100 Mbps - 10+ Gbps | 1-10 m | 400-700 nm | Alternative Wi-Fi | Li-Fi Alliance |
| **Laser P2P** | 1-100+ Gbps | 1-50 km | 850-1550 nm | Liaisons longue distance | - |
| **IR tactique** | 1-10 kbps | 10-1000 m | 850-1550 nm | Militaire, discret | - |
| **UV** | Variable | 1-100 m | 200-400 nm | Communication spécialisée | - |
| **Fibre optique** | 1-100+ Tbps | 10-1000+ km | 1310-1550 nm | Réseaux longue distance | ITU-T G.652-G.657 |
| **Optique quantique** | Variable | Variable | Variable | Crypto, futur | - |
| **OLED/Micro-LED** | 100 Mbps - 1 Gbps | 1-5 m | 400-700 nm | Écrans communicants | Émergent |
| **Quantum Dots** | 1-10 Gbps | 1-10 m | Variable | Écrans haute performance | Émergent |

**Notes techniques** :
- **Bande passante** : Dépend de la modulation et de la technologie
- **Portée** : Ligne de vue requise (sauf fibre)
- **Longueur d'onde** : Détermine la propagation et l'absorption
- **Standards** : Normes officielles ou de facto

---

## Tableau des paramètres optiques

| Paramètre | LED | VLC | Li-Fi | Laser | Fibre |
|-----------|-----|-----|-------|-------|-------|
| **Puissance typique** | 1-5 W | 1-10 W | 1-20 W | 1-100 mW | 1-10 mW (récepteur) |
| **Efficacité lumineuse** | 50-200 lm/W | 50-200 lm/W | 50-200 lm/W | N/A | N/A |
| **Angle d'émission** | 15-120° | 30-120° | 30-120° | 0.1-5° | N/A |
| **Sensibilité récepteur** | -20 à -40 dBm | -20 à -40 dBm | -20 à -40 dBm | -30 à -50 dBm | -30 à -50 dBm |
| **Atténuation atmosphérique** | Variable | Variable | Variable | 0.1-1 dB/km | N/A (guidé) |
| **Interférences** | Lumière ambiante | Lumière ambiante | Lumière ambiante | Faible | Aucune |

---

## Vers MML-Photonics

Ce chapitre prépare l'intégration dans le système **MML** :
- USC-L comme couche symbolique
- MML-Light comme protocole
- Compatibilité multi-canal

---

*Partie : [PARTIE III — Langages de la Lumière](../)*

