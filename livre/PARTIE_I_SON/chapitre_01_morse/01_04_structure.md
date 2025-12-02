# 1.4. La structure du Morse

## Point, trait, pauses — L'architecture du code

---

## Les unités fondamentales

Le Morse est un langage **binaire temporel** basé sur :

### 1. Le Point (dit)
- Symbole : `·`
- Durée : 1 unité de temps
- Son : court ("di" ou "dit")

### 2. Le Trait (dah)
- Symbole : `−`
- Durée : 3 unités de temps
- Son : long ("dah")

---

## Le rôle crucial du silence

Le Morse n'est pas seulement fait de sons — **les silences sont tout aussi importants**.

### Types de pauses

| Type de pause | Durée | Usage |
|---------------|-------|-------|
| Intra-élément | 1 unité | Entre point et trait d'une même lettre |
| Inter-lettres | 3 unités | Entre deux lettres |
| Inter-mots | 7 unités | Entre deux mots |

---

## Structure hiérarchique

```
MESSAGE
    └── Mots (séparés par 7 unités)
        └── Lettres (séparées par 3 unités)
            └── Éléments (séparés par 1 unité)
                └── Points (1 unité)
                └── Traits (3 unités)
```

---

## Exemple détaillé : "SOS"

```
S       O       S
···     −−−     ···

Timing détaillé :
· (1) pause (1) · (1) pause (1) · (1) pause (3) − (3) pause (1) − (3) pause (1) − (3) pause (3) · (1) pause (1) · (1) pause (1) · (1)

Total : 1+1+1+1+1 + 3 + 3+1+3+1+3 + 3 + 1+1+1+1+1 = 26 unités
```

---

## Vitesse de transmission

La vitesse se mesure en **WPM** (Words Per Minute) :
- Le mot standard est "PARIS" (50 unités)
- 1 WPM = 50 unités par minute

### Vitesses typiques

| Niveau | WPM | Usage |
|--------|-----|-------|
| Débutant | 5-10 | Apprentissage |
| Amateur | 15-25 | Radio amateur |
| Professionnel | 25-40 | Opérateurs qualifiés |
| Expert | 40+ | Concours, records |

---

## Propriétés mathématiques

### Efficacité du code
- E (le plus fréquent) = 1 élément
- T = 1 élément
- Les lettres rares ont plus d'éléments

### Entropie
Le Morse est optimisé pour la fréquence des lettres en anglais, réduisant la longueur moyenne des messages.

---

## Analogie avec MML

Le Morse préfigure les principes de **MML** :
- Unités minimales
- Structure hiérarchique
- Optimisation pour la transmission
- Robustesse au bruit

---

*Chapitre : [Le Code Morse](01_00_index.md) | Précédent : [Variantes](01_03_variantes_morse.md) | Suivant : [Naval](01_05_morse_naval.md)*

