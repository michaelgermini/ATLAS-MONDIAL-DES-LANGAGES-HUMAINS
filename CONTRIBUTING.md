# 🤝 Guide de contribution

Merci de votre intérêt pour contribuer à l'**Atlas Mondial des Langages Humains** !

Ce document fournit les guidelines pour contribuer au projet.

---

## 📋 Table des matières

1. [Code de conduite](#code-de-conduite)
2. [Comment contribuer](#comment-contribuer)
3. [Standards de qualité](#standards-de-qualité)
4. [Structure des fichiers](#structure-des-fichiers)
5. [Format Markdown](#format-markdown)
6. [Processus de contribution](#processus-de-contribution)

---

## 📜 Code de conduite

- **Respect** : Soyez respectueux envers tous les contributeurs
- **Ouverture** : Acceptez les critiques constructives
- **Collaboration** : Travaillez ensemble pour améliorer le projet
- **Inclusivité** : Respectez toutes les langues et cultures documentées

---

## 🚀 Comment contribuer

### Types de contributions

1. **Corrections** :
   - Erreurs d'orthographe et de grammaire
   - Corrections factuelles
   - Amélioration de la clarté

2. **Enrichissements** :
   - Ajout d'exemples concrets
   - Développement de sections existantes
   - Ajout de références bibliographiques

3. **Nouveaux contenus** :
   - Nouveaux langages/systèmes
   - Nouvelles variantes
   - Nouvelles annexes

4. **Améliorations techniques** :
   - Diagrammes Mermaid
   - Tableaux comparatifs
   - Liens et navigation

5. **Traductions** :
   - Traduction vers d'autres langues
   - Amélioration de traductions existantes

---

## ✨ Standards de qualité

### Contenu

- ✅ **Exactitude** : Vérifiez les faits avant de contribuer
- ✅ **Sources** : Citez vos sources dans la bibliographie
- ✅ **Clarté** : Écrivez de manière claire et accessible
- ✅ **Exemples** : Ajoutez des exemples concrets quand c'est possible

### Format

- ✅ **Markdown** : Utilisez le format Markdown standard
- ✅ **Cohérence** : Respectez la structure existante
- ✅ **Liens** : Vérifiez que les liens relatifs fonctionnent
- ✅ **Tableaux** : Utilisez des tableaux Markdown pour les données structurées

### Technique

- ✅ **Diagrammes** : Utilisez Mermaid pour les diagrammes
- ✅ **Encodage** : UTF-8
- ✅ **Fin de ligne** : LF (Unix) ou CRLF (Windows) - Git gère automatiquement

---

## 📁 Structure des fichiers

### Nommage

- **Index de chapitre** : `XX_00_index.md` (où XX est le numéro du chapitre)
- **Sous-chapitres** : `XX_YY_nom.md` (où YY est le numéro du sous-chapitre)
- **Annexes** : `A_usc/`, `B_extensions/`, etc.

### Organisation

Chaque chapitre suit cette structure :

```markdown
# Titre du chapitre

## Introduction
[Contenu]

## Sections principales
[Contenu]

## Conclusion / Vers...
[Contenu]

---

## Navigation
- [← Précédent](lien)
- [Index](lien)
- [Suivant →](lien)
```

---

## 📝 Format Markdown

### Titres

```markdown
# Titre principal (H1)
## Section (H2)
### Sous-section (H3)
```

### Tableaux

```markdown
| Colonne 1 | Colonne 2 | Colonne 3 |
|-----------|-----------|-----------|
| Donnée 1  | Donnée 2  | Donnée 3  |
```

### Liens

```markdown
[Texte du lien](chemin/relatif/vers/fichier.md)
[Lien externe](https://example.com)
```

### Diagrammes Mermaid

```markdown
```mermaid
graph TD
    A[Start] --> B[End]
```
```

### Code

```markdown
`code inline`

```langage
bloc de code
```
```

---

## 🔄 Processus de contribution

### 1. Fork et Clone

```bash
# Fork le repository sur GitHub
# Puis clonez votre fork
git clone https://github.com/VOTRE-USERNAME/ATLAS-MONDIAL-DES-LANGAGES-HUMAINS.git
cd ATLAS-MONDIAL-DES-LANGAGES-HUMAINS
```

### 2. Créer une branche

```bash
git checkout -b nom-de-votre-branche
```

Exemples de noms de branches :
- `fix/typo-chapitre-01`
- `feat/ajout-exemples-morse`
- `docs/amelioration-intro`

### 3. Faire vos modifications

- Éditez les fichiers Markdown
- Ajoutez vos contributions
- Vérifiez la cohérence avec le reste du projet

### 4. Vérifier les liens

Assurez-vous que :
- Les liens relatifs fonctionnent
- Les chemins sont corrects
- La navigation (Précédent/Suivant) est cohérente

### 5. Commit

```bash
git add .
git commit -m "Description claire de vos modifications"
```

Exemples de messages :
- `fix: Correction typo dans chapitre 01`
- `feat: Ajout exemples concrets Morse`
- `docs: Amélioration introduction`

### 6. Push et Pull Request

```bash
git push origin nom-de-votre-branche
```

Puis créez une Pull Request sur GitHub avec :
- **Titre clair** : Description courte
- **Description** : Détails de vos modifications
- **Type** : fix / feat / docs / etc.

---

## ✅ Checklist avant de soumettre

- [ ] J'ai vérifié l'orthographe et la grammaire
- [ ] J'ai vérifié les faits et cité mes sources
- [ ] J'ai testé tous les liens relatifs
- [ ] J'ai respecté la structure existante
- [ ] J'ai ajouté des exemples concrets si pertinent
- [ ] J'ai mis à jour la navigation (Précédent/Suivant) si nécessaire
- [ ] Mon message de commit est clair et descriptif

---

## 🎯 Zones prioritaires

Si vous cherchez où contribuer, voici quelques suggestions :

1. **Exemples concrets** : Ajouter plus d'exemples dans les chapitres existants
2. **Diagrammes** : Créer des diagrammes Mermaid pour visualiser les concepts
3. **Tableaux comparatifs** : Enrichir les tableaux existants
4. **Bibliographie** : Ajouter des références académiques
5. **Traductions** : Traduire vers d'autres langues
6. **Corrections** : Corriger les erreurs existantes

---

## 📧 Contact

Pour toute question :
- **Email** : michael@germini.info
- **GitHub Issues** : [Créer une issue](https://github.com/michaelgermini/ATLAS-MONDIAL-DES-LANGAGES-HUMAINS/issues)

---

## 🙏 Remerciements

Merci de contribuer à ce projet ! Chaque contribution, même petite, améliore l'Atlas et le rend plus accessible à tous.

---

*Dernière mise à jour : 2024*

