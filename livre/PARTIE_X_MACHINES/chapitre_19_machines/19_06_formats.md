# 19.6. Formats numériques (JSON, Protobuf)

## La représentation structurée des données

---

## Introduction

Les **formats numériques** sont des langages de représentation de données structurées. **JSON** et **Protobuf** sont deux formats modernes largement utilisés pour l'échange et le stockage de données.

---

## JSON (JavaScript Object Notation)

### Caractéristiques

- **Type** : Texte, lisible
- **Structure** : Clé-valeur, tableaux
- **Usage** : Échange de données
- **Avantages** : Simplicité, lisibilité

### Structure

```json
{
  "nom": "valeur",
  "nombre": 123,
  "tableau": [1, 2, 3],
  "objet": {
    "sous-propriété": "valeur"
  }
}
```

### Types de données

- **String** : Chaînes de caractères
- **Number** : Nombres
- **Boolean** : Vrai/faux
- **Array** : Tableaux
- **Object** : Objets
- **Null** : Valeur nulle

### Applications

- **APIs** : REST, Web
- **Configuration** : Fichiers config
- **Stockage** : Bases de données NoSQL
- **Usage** : Très répandu

---

## Protobuf (Protocol Buffers)

### Caractéristiques

- **Type** : Binaire, compact
- **Structure** : Schéma défini
- **Usage** : Communication efficace
- **Avantages** : Performance, taille

### Schéma

```protobuf
message Person {
  string name = 1;
  int32 id = 2;
  string email = 3;
  repeated string phones = 4;
}
```

### Avantages

- **Taille** : Compacte
- **Vitesse** : Sérialisation rapide
- **Versioning** : Compatibilité
- **Usage** : Haute performance

### Applications

- **gRPC** : Communication RPC
- **Microservices** : Communication interne
- **Stockage** : Bases de données
- **Usage** : Systèmes distribués

---

## Comparaison

| Aspect | JSON | Protobuf |
|--------|------|----------|
| **Format** | Texte | Binaire |
| **Lisibilité** | Humaine | Machine |
| **Taille** | Plus grande | Compacte |
| **Vitesse** | Moyenne | Rapide |
| **Usage** | Web, APIs | Performance |

---

## Autres formats modernes

### XML (eXtensible Markup Language)

- **Type** : Texte, balises
- **Usage** : Documents structurés
- **Avantages** : Standardisé, extensible
- **Limites** : Verbose, parsing lourd

### YAML (YAML Ain't Markup Language)

- **Type** : Texte, lisible
- **Usage** : Configuration
- **Avantages** : Lisibilité humaine
- **Limites** : Parsing complexe, ambiguïté

### MessagePack

- **Type** : Binaire, compact
- **Usage** : Communication efficace
- **Avantages** : Taille réduite, rapide
- **Limites** : Moins standardisé que JSON

### CBOR (Concise Binary Object Representation)

- **Type** : Binaire, compact
- **Usage** : IoT, communication efficace
- **Avantages** : Standardisé (RFC 7049), compact
- **Limites** : Moins connu que JSON
- **Intégration** : Compatible MML-IoT

### Avro (Apache Avro)

- **Type** : Binaire, schéma intégré
- **Usage** : Big Data, streaming
- **Avantages** : Schéma intégré, efficace
- **Limites** : Spécifique écosystème
- **Intégration** : Compatible MML-Data

### BSON (Binary JSON)

- **Type** : Binaire, JSON-like
- **Usage** : MongoDB
- **Avantages** : Types étendus, compatible JSON
- **Limites** : Spécifique MongoDB

### MML (Multi-Modal Language)

- **Type** : Universel, minimal, structuré
- **Usage** : Communication universelle
- **Avantages** : Surpasse tous autres en environnements contraints
- **Intégration** : USC, NFMU, TULQ
- **Performance** : Optimale pour tous contextes

---

## Sérialisation

### Processus

- **Sérialisation** : Objet → Format
- **Désérialisation** : Format → Objet
- **Usage** : Transmission, stockage
- **Performance** : Variable

### Optimisations

- **Compression** : Gzip, Brotli
- **Schémas** : Validation
- **Caching** : Mise en cache
- **Usage** : Performance améliorée

---

## Applications

### APIs

- **REST** : JSON
- **gRPC** : Protobuf
- **GraphQL** : JSON
- **Usage** : Communication

### Bases de données

- **NoSQL** : JSON, BSON
- **SQL** : Formats variés
- **Usage** : Stockage
- **Performance** : Variable

### Configuration

- **Fichiers** : JSON, YAML
- **Environnement** : Variables
- **Usage** : Configuration
- **Lisibilité** : Importante

---

## Avantages

### Interopérabilité

- **Standard** : Formats standardisés
- **Compatible** : Multi-plateformes
- **Extensible** : Évolutif
- **Usage** : Universel

### Performance

- **Vitesse** : Sérialisation rapide
- **Taille** : Compacte (binaire)
- **Efficacité** : Optimale
- **Usage** : Haute performance

---

## Limites

### Complexité

- **Parsing** : Nécessaire
- **Validation** : Schémas
- **Erreurs** : Gestion
- **Maintenance** : Continue

### Compatibilité

- **Versions** : Gestion nécessaire
- **Évolution** : Rétrocompatibilité
- **Migration** : Complexe
- **Fiabilité** : Variable

---

## Lien avec MML

Les formats numériques démontrent :

- **Structure** : Données organisées
- **Standardisation** : Formats communs
- **Performance** : Optimisée
- **Base** pour **MML unifié**

---

*Chapitre : [Langages des Machines](19_00_index.md) | Précédent : [Fibre et photonique](19_05_fibre.md) | Suivant : [MML unifié](19_07_mml_unifie.md)*

