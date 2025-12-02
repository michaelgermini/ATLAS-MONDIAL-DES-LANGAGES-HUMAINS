# 1.2. Le Morse International

## Le standard mondial

---

## Définition

Le Morse International (ou Continental Morse) est la version standardisée du code Morse, adoptée internationalement en 1865.

---

## L'alphabet Morse International

### Lettres

| Lettre | Code | Lettre | Code |
|--------|------|--------|------|
| A | · − | N | − · |
| B | − · · · | O | − − − |
| C | − · − · | P | · − − · |
| D | − · · | Q | − − · − |
| E | · | R | · − · |
| F | · · − · | S | · · · |
| G | − − · | T | − |
| H | · · · · | U | · · − |
| I | · · | V | · · · − |
| J | · − − − | W | · − − |
| K | − · − | X | − · · − |
| L | · − · · | Y | − · − − |
| M | − − | Z | − − · · |

### Chiffres

| Chiffre | Code |
|---------|------|
| 0 | − − − − − |
| 1 | · − − − − |
| 2 | · · − − − |
| 3 | · · · − − |
| 4 | · · · · − |
| 5 | · · · · · |
| 6 | − · · · · |
| 7 | − − · · · |
| 8 | − − − · · |
| 9 | − − − − · |

### Signaux spéciaux

| Signal | Code | Signification |
|--------|------|---------------|
| SOS | · · · − − − · · · | Détresse |
| AR | · − · − · | Fin de message |
| SK | · · · − · − | Fin de transmission |
| BT | − · · · − | Séparation |

---

## Timing

Les durées relatives sont essentielles :

- **Point** = 1 unité
- **Trait** = 3 unités
- **Espace intra-lettre** = 1 unité
- **Espace inter-lettres** = 3 unités
- **Espace inter-mots** = 7 unités

---

## Exemples

### Exemple simple

Le mot "MORSE" :
```
M     O       R     S     E
−−    −−−     ·−·   ···   ·
```

### Messages historiques célèbres

#### SOS — Signal de détresse (1912)

Le naufrage du Titanic a popularisé le signal SOS :
```
SOS SOS SOS
··· −−− −−−   ··· −−− −−−   ··· −−− −−−
```

**Message complet** :
```
CQD CQD SOS SOS DE MGY MGY MGY
Position 41.46N 50.14W. Require immediate assistance. 
We have struck an iceberg. Sinking fast.
```

#### Premier message télégraphique (1844)

Le premier message officiel envoyé par Samuel Morse :
```
WHAT HATH GOD WROUGHT
·−− ···· ·− −   ···· ·− − ····   −−· −−− −··   ·−− ···· ·−· −−− ··− −−· ···· −
```

#### Message de la Seconde Guerre mondiale

Message codé typique :
```
ENEMY SIGHTED STOP POSITION 52N 3E STOP
PROCEED WITH CAUTION STOP
```

#### Message maritime moderne

Exemple de communication navale :
```
CQ CQ DE F8ABC F8ABC K
Calling all stations, this is F8ABC, over.
```

---

*Chapitre : [Le Code Morse](01_00_index.md) | Précédent : [Histoire](01_01_histoire.md) | Suivant : [Variantes](01_03_variantes_morse.md)*

