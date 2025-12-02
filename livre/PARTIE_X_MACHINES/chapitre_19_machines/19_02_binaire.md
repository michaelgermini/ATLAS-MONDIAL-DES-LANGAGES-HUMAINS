# 19.2. Binaire et instructions CPU

## Le langage des processeurs

---

## Introduction

Le **binaire** et les **instructions CPU** sont le langage natif des processeurs. Chaque instruction est codée en binaire et exécutée directement par le processeur, formant la **base de tous les logiciels**.

---

## Représentation binaire

### Système binaire

- **Base** : 2 (0 et 1)
- **Bits** : Chiffres binaires
- **Bytes** : 8 bits = 1 octet
- **Usage** : Toutes les données numériques

### Conversions

- **Décimal → Binaire** : Division par 2
- **Binaire → Décimal** : Puissances de 2
- **Hexadécimal** : Base 16 (0-9, A-F)
- **Usage** : Représentation compacte

---

## Instructions CPU

### Types d'instructions

#### Instructions arithmétiques

- **ADD** : Addition
- **SUB** : Soustraction
- **MUL** : Multiplication
- **DIV** : Division
- **Usage** : Calculs

#### Instructions logiques

- **AND** : ET logique
- **OR** : OU logique
- **XOR** : OU exclusif
- **NOT** : NON logique
- **Usage** : Opérations logiques

#### Instructions de transfert

- **MOV** : Déplacement
- **LOAD** : Chargement
- **STORE** : Stockage
- **Usage** : Gestion mémoire

#### Instructions de contrôle

- **JUMP** : Saut
- **BRANCH** : Branchement conditionnel
- **CALL** : Appel de fonction
- **RETURN** : Retour
- **Usage** : Contrôle de flux

---

## Architecture CPU

### Registres

- **Généraux** : Données temporaires
- **Spéciaux** : PC, SP, flags
- **Usage** : Stockage rapide
- **Taille** : 32, 64 bits

### Mémoire

- **RAM** : Mémoire principale
- **Cache** : Mémoire rapide
- **Usage** : Stockage données
- **Hiérarchie** : Multi-niveaux

### Pipeline

- **Fetch** : Récupération instruction
- **Decode** : Décodage
- **Execute** : Exécution
- **Write** : Écriture résultat
- **Usage** : Parallélisme

---

## Jeux d'instructions

### RISC (Reduced Instruction Set Computer)

- **Caractéristiques** : Instructions simples
- **Avantages** : Vitesse, efficacité
- **Exemples** : ARM, MIPS, RISC-V
- **Usage** : Mobile, embarqué

### CISC (Complex Instruction Set Computer)

- **Caractéristiques** : Instructions complexes
- **Avantages** : Densité code
- **Exemples** : x86, x86-64
- **Usage** : Desktop, serveurs

---

## Assembleur

### Langage assembleur

- **Fonction** : Représentation lisible des instructions
- **Usage** : Programmation bas niveau
- **Avantages** : Contrôle total
- **Exemples** : MOV, ADD, JMP

### Compilation

- **Source** : Code assembleur
- **Assembleur** : Conversion en binaire
- **Résultat** : Code machine
- **Usage** : Génération exécutable

---

## Applications

### Systèmes d'exploitation

- **Kernel** : Noyau système
- **Drivers** : Pilotes matériel
- **Usage** : Contrôle système
- **Performance** : Critique

### Logiciels

- **Compilateurs** : Génération code machine
- **Interpréteurs** : Exécution code
- **Usage** : Applications
- **Performance** : Variable

### Embarqué

- **Microcontrôleurs** : Contrôle
- **IoT** : Internet des objets
- **Usage** : Systèmes spécialisés
- **Efficacité** : Optimale

---

## Avantages

### Performance

- **Vitesse** : Exécution directe
- **Efficacité** : Optimale
- **Contrôle** : Total
- **Précision** : Maximale

### Applications

- **Systèmes** : Noyaux, drivers
- **Logiciels** : Applications critiques
- **Embarqué** : Systèmes spécialisés
- **Innovation** : Continue

---

## Limites

### Complexité

- **Programmation** : Difficile
- **Maintenance** : Complexe
- **Portabilité** : Limitée
- **Erreurs** : Difficiles à détecter

### Abstraction

- **Niveau bas** : Proche matériel
- **Productivité** : Faible
- **Langages haut niveau** : Préférés
- **Usage** : Spécialisé

---

## Lien avec MML

Le binaire et les instructions CPU démontrent :

- **Base** : Fondamentale pour machines
- **Précision** : Maximale
- **Performance** : Optimale
- **Base** pour **MML unifié**

---

*Chapitre : [Langages des Machines](19_00_index.md) | Précédent : [Signaux électriques](19_01_electriques.md) | Suivant : [Protocoles réseaux](19_03_reseaux.md)*

