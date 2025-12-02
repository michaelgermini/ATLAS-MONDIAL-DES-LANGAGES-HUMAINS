# Annexe A — USC : Universal Symbolic Core

## Spécification des alphabets universels

---

## Vue d'ensemble

USC (Universal Symbolic Core) est l'alphabet fondamental du système MML/TULQ. Il existe en trois versions :

| Version | Symboles | Usage |
|---------|----------|-------|
| USC-96 | 96 | Core compact, minimal |
| USC-128 | 128 | Core recommandé |
| USC-256 | 256 | Core étendu |

---

## USC-96 — Core Compact

### Composition

| Plage | Contenu | Quantité |
|-------|---------|----------|
| 0-25 | Lettres A-Z | 26 |
| 26-35 | Chiffres 0-9 | 10 |
| 36-51 | Ponctuation de base | 16 |
| 52-67 | Opérateurs logiques | 16 |
| 68-83 | Concepts fondamentaux | 16 |
| 84-95 | Contrôle/Structure | 12 |

### Avantages
- Encodable sur 7 bits
- Compatible ASCII
- Minimal et robuste

---

## USC-128 — Core Recommandé

### Extensions par rapport à USC-96

| Plage | Contenu | Quantité |
|-------|---------|----------|
| 96-111 | Diacritiques internationaux | 16 |
| 112-127 | Symboles mathématiques | 16 |

### Avantages
- 7 bits exactement
- Bon compromis richesse/simplicité
- Multi-langue européen

---

## USC-256 — Core Étendu

### Extensions supplémentaires

| Plage | Contenu | Quantité |
|-------|---------|----------|
| 128-159 | Alphabets étendus | 32 |
| 160-191 | Symboles scientifiques | 32 |
| 192-223 | Pictogrammes | 32 |
| 224-255 | Réservé/Extension | 32 |

### Avantages
- 8 bits (1 octet)
- Très expressif
- Compatible Unicode partiel

---

## Encodage

### Binaire

```
USC-96  : 7 bits minimum
USC-128 : 7 bits exactement
USC-256 : 8 bits (1 octet)
```

### Multi-canal

Chaque symbole USC peut être encodé sur :
- **Audio** (USC-A) : Séquences tonales
- **Lumière** (USC-L) : Flashs/couleurs
- **Tactile** (USC-H) : Patterns haptiques
- **Gestuel** (USC-G) : Configurations de main
- **Graphique** (USC-I) : Pictogrammes

---

## Exemples

### "HELLO" en différents USC

**USC-A (Audio)** :
```
H: ····  E: ·  L: ·-··  L: ·-··  O: ---
```

**USC-H (Haptique)** :
```
H: [1,2,3,4]  E: [1]  L: [1,2,3,5]  ...
```

**USC-G (Gestuel)** :
```
5 configurations de main successives
```

---

## Interopérabilité

USC est conçu pour être la **couche 0** de MML :

```
Application
    ↓
MML (protocole)
    ↓
USC (symboles)
    ↓
Canal physique (audio, lumière, tactile...)
```

---

*[Retour aux Annexes](./)*

