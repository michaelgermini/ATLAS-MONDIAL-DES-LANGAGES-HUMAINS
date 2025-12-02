# Annexe D — Architecture NFMU

## Nodal Field Modular Units

---

## Définition

**NFMU** (Nodal Field Modular Units) est l'architecture nodale qui organise les communications USC/MML en unités modulaires interconnectées.

---

## Concept

```
     [NFMU-1]----[NFMU-2]
         \        /
          \      /
         [NFMU-Hub]
          /      \
         /        \
     [NFMU-3]----[NFMU-4]
```

Chaque NFMU est un **nœud autonome** capable de :
- Recevoir des messages MML
- Les traiter localement
- Les retransmettre
- Les traduire entre canaux

---

## Structure d'un NFMU

```
+---------------------------+
|         NFMU              |
|  +---------------------+  |
|  |   USC-Core          |  |
|  +---------------------+  |
|  |   MML-Engine        |  |
|  +---------------------+  |
|  |   Interfaces        |  |
|  |   - Radio           |  |
|  |   - Light           |  |
|  |   - Haptique        |  |
|  |   - ...             |  |
|  +---------------------+  |
|  |   Storage           |  |
|  +---------------------+  |
|  |   Routing           |  |
|  +---------------------+  |
+---------------------------+
```

---

## Types de NFMU

### NFMU-Terminal
- Interface utilisateur final
- Humain ou machine
- Entrée/sortie

### NFMU-Relay
- Retransmission pure
- Amplification
- Changement de canal

### NFMU-Hub
- Agrégation
- Routage intelligent
- Stockage

### NFMU-Bridge
- Passerelle entre réseaux
- Traduction de protocoles
- Interopérabilité

---

## Propriétés

| Propriété | Description |
|-----------|-------------|
| **Modularité** | Composants remplaçables |
| **Résilience** | Panne partielle tolérée |
| **Scalabilité** | Ajout de nœuds transparent |
| **Autonomie** | Fonctionnement local possible |
| **Interopérabilité** | Multi-canal natif |

---

## Applications

1. **Réseau d'urgence** — NFMUs déployables rapidement
2. **IoT** — Capteurs NFMU-Terminal
3. **Spatial** — NFMUs sur Mars/Lune
4. **Archivage** — NFMUs de stockage longue durée

---

## Évolution vers TULQ

NFMU est la couche **physique/logique** qui supporte TULQ :

```
TULQ (méta-langage)
       ↓
    NFMU (architecture)
       ↓
    MML (protocole)
       ↓
    USC (symboles)
       ↓
    Canal physique
```

---

*[Retour aux Annexes](./)*

