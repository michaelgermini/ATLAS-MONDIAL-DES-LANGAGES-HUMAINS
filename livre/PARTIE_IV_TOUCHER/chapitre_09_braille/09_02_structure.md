# 9.2. Structure du Braille (grille 6 points → 64 combinaisons)

## Le système binaire tactile

---

## Introduction

Un caractère Braille est une **cellule de 6 points** organisés en **2 colonnes × 3 lignes**. Chaque point peut être présent ou absent, créant **64 combinaisons possibles** (2⁶).

---

## La cellule Braille

### Disposition

```
Points :
1 • • 4
2 • • 5
3 • • 6
```

### Caractéristiques

| Aspect | Valeur |
|--------|--------|
| **Colonnes** | 2 |
| **Lignes** | 3 |
| **Points** | 6 |
| **Combinaisons** | 64 (2⁶) |
| **Taille** | Adaptée au doigt humain |

---

## Calcul des combinaisons

### Principe binaire

- **Chaque point** : 2 états (relevé ou non)
- **6 points** : 2⁶ = **64 combinaisons**
- **Système binaire** : 150 ans avant l'informatique

### Répartition

| Usage | Nombre | Exemples |
|-------|--------|----------|
| **Lettres** | 26 | A-Z |
| **Chiffres** | 10 | 0-9 |
| **Ponctuation** | ~15 | .,;:!? |
| **Opérateurs** | ~10 | +, -, =, <, > |
| **Préfixes** | ~3 | Majuscule, nombre, etc. |

---

## Série logique

### Première série (A-J)

- **A** = point 1
- **B** = points 1-2
- **C** = points 1-4
- **D** = points 1-4-5
- **E** = points 1-5
- **F** = points 1-2-4
- **G** = points 1-2-4-5
- **H** = points 1-2-5
- **I** = points 2-4
- **J** = points 2-4-5

### Deuxième série (K-T)

- **K** = points 1-3 (A + point 3)
- **L** = points 1-2-3 (B + point 3)
- **M** = points 1-3-4 (C + point 3)
- **N** = points 1-3-4-5 (D + point 3)
- **O** = points 1-3-5 (E + point 3)
- **P** = points 1-2-3-4 (F + point 3)
- **Q** = points 1-2-3-4-5 (G + point 3)
- **R** = points 1-2-3-5 (H + point 3)
- **S** = points 2-3-4 (I + point 3)
- **T** = points 2-3-4-5 (J + point 3)

### Troisième série (U-Z)

- **U** = points 1-3-6 (A + points 3-6)
- **V** = points 1-2-3-6 (B + points 3-6)
- **W** = points 2-4-5-6 (J + point 6)
- **X** = points 1-3-4-6 (C + points 3-6)
- **Y** = points 1-3-4-5-6 (D + points 3-6)
- **Z** = points 1-3-5-6 (E + points 3-6)

---

## Préfixes et indicateurs

### Indicateur de nombre

- **Préfixe nombre** : Points 3-4-5-6
- **Transformation** : A-J deviennent 1-0
- **Exemple** : Préfixe + A = 1

### Indicateur de majuscule

- **Préfixe majuscule** : Point 6
- **Transformation** : Lettre devient majuscule
- **Exemple** : Préfixe + a = A

### Indicateur de mot entier

- **Préfixe mot** : Points 4-5-6
- **Usage** : Abréviations (Grade 2)

---

## Extensions

### Braille 8 points

- **Points supplémentaires** : 7-8 (colonne droite)
- **Combinaisons** : 256 (2⁸)
- **Usage** : Informatique, symboles étendus
- **Avantage** : Plus de symboles possibles

### Braille étendu

- **Combinaisons multiples** : Plusieurs cellules
- **Symboles complexes** : Mathématiques, sciences
- **Usage** : Nemeth, UEB Technical

---

## Avantages de la structure

### Simplicité

- **6 points** : Facile à mémoriser
- **Logique** : Série claire
- **Apprentissage** : Progressif

### Efficacité

- **64 combinaisons** : Suffisant pour alphabet
- **Préfixes** : Extension possible
- **Compression** : Grade 2 (abrégé)

### Universalité

- **Adaptable** : Toutes les langues
- **Extensible** : Nouvelles applications
- **Standardisé** : International

---

## Lien avec USC-H

La structure Braille démontre :

- **6 bits** suffisent pour un alphabet
- **Binaire tactile** : Principe fondamental
- **Standardisation** : Possible
- **Base** pour **USC-H** (haptique)

---

*Chapitre : [Le Braille](09_00_index.md) | Précédent : [Histoire](09_01_histoire.md) | Suivant : [Braille français](09_03_braille_francais.md)*

