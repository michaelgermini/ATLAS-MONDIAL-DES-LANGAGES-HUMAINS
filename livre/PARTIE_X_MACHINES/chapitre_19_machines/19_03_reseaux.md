# 19.3. Protocoles réseaux (TCP/IP, TLS, DNS)

## La communication sur Internet

---

## Introduction

Les **protocoles réseaux** sont les langages qui permettent la communication entre machines sur Internet. **TCP/IP** forme la base, avec **TLS** pour la sécurité et **DNS** pour la résolution de noms.

---

## Modèle TCP/IP

### Couches

#### Couche application

- **Fonction** : Services utilisateur
- **Protocoles** : HTTP, HTTPS, FTP, SMTP
- **Usage** : Applications réseau
- **Exemples** : Web, email, transfert fichiers

#### Couche transport

- **Fonction** : Transport de données
- **Protocoles** : TCP, UDP
- **Usage** : Communication fiable/non fiable
- **Caractéristiques** : Ports, séquences

#### Couche réseau

- **Fonction** : Routage
- **Protocole** : IP (IPv4, IPv6)
- **Usage** : Adressage, routage
- **Caractéristiques** : Adresses IP, paquets

#### Couche liaison

- **Fonction** : Transmission locale
- **Protocoles** : Ethernet, Wi-Fi
- **Usage** : Communication locale
- **Caractéristiques** : Adresses MAC, frames

---

## TCP (Transmission Control Protocol)

### Caractéristiques

- **Type** : Orienté connexion
- **Fiabilité** : Garantie de livraison
- **Ordre** : Préservation de l'ordre
- **Usage** : Applications nécessitant fiabilité

### Fonctionnalités

- **Établissement** : Three-way handshake
- **Contrôle de flux** : Fenêtre glissante
- **Contrôle de congestion** : Évite saturation
- **Terminaison** : Fermeture propre

### Applications

- **Web** : HTTP/HTTPS
- **Email** : SMTP
- **Transfert fichiers** : FTP
- **Usage** : Applications critiques

---

## UDP (User Datagram Protocol)

### Caractéristiques

- **Type** : Sans connexion
- **Fiabilité** : Aucune garantie
- **Vitesse** : Rapide, léger
- **Usage** : Applications temps réel

### Applications

- **DNS** : Résolution de noms
- **Streaming** : Vidéo, audio
- **Jeux** : Temps réel
- **Usage** : Applications sensibles latence

---

## IP (Internet Protocol)

### IPv4

- **Adresses** : 32 bits (4 octets)
- **Format** : xxx.xxx.xxx.xxx
- **Espace** : ~4.3 milliards d'adresses
- **Usage** : Standard actuel

### IPv6

- **Adresses** : 128 bits (16 octets)
- **Format** : xxxx:xxxx:xxxx:xxxx:xxxx:xxxx:xxxx:xxxx
- **Espace** : Pratiquement illimité
- **Usage** : Standard futur

### Routage

- **Fonction** : Acheminement paquets
- **Routers** : Aiguillage
- **Tables** : Routage
- **Usage** : Internet global

---

## TLS (Transport Layer Security)

### Fonction

- **Sécurité** : Chiffrement, authentification
- **Usage** : Communication sécurisée
- **Applications** : HTTPS, email sécurisé
- **Caractéristiques** : Certificats, clés

### Protocole

- **Handshake** : Négociation sécurisée
- **Chiffrement** : Données protégées
- **Authentification** : Vérification identité
- **Intégrité** : Détection modifications

### Versions

- **TLS 1.0-1.2** : Anciennes versions
- **TLS 1.3** : Version moderne
- **Usage** : Sécurité maximale
- **Caractéristiques** : Performance améliorée

---

## DNS (Domain Name System)

### Fonction

- **Résolution** : Noms → Adresses IP
- **Usage** : Navigation Internet
- **Structure** : Hiérarchique
- **Exemples** : google.com → 8.8.8.8

### Structure

- **Domaines** : Niveaux hiérarchiques
- **Serveurs** : DNS récursifs, autoritaires
- **Records** : A, AAAA, CNAME, MX
- **Usage** : Résolution de noms

### Sécurité

- **DNSSEC** : Sécurisation DNS
- **DoH** : DNS over HTTPS
- **DoT** : DNS over TLS
- **Usage** : Protection contre attaques

---

## Applications

### Web

- **HTTP/HTTPS** : Navigation
- **Usage** : Applications web
- **Performance** : Critique
- **Sécurité** : Essentielle

### Email

- **SMTP** : Envoi
- **IMAP/POP** : Réception
- **Usage** : Communication
- **Sécurité** : TLS

### Transfert fichiers

- **FTP** : Transfert
- **SFTP** : Sécurisé
- **Usage** : Partage fichiers
- **Sécurité** : Variable

---

## Avantages

### Universalité

- **Standard** : International
- **Interopérabilité** : Universelle
- **Scalabilité** : Internet global
- **Fiabilité** : Robuste

### Applications

- **Web** : Navigation
- **Communication** : Email, chat
- **Services** : Cloud, streaming
- **Innovation** : Continue

---

## Limites

### Sécurité

- **Vulnérabilités** : Possibles
- **Attaques** : DDoS, MITM
- **Protection** : Nécessaire
- **Mise à jour** : Continue

### Performance

- **Latence** : Variable
- **Bande passante** : Limitée
- **Congestion** : Possible
- **Optimisation** : Nécessaire

---

## Communication machine-machine

### Protocoles M2M

- **MQTT** : Message Queuing Telemetry Transport (IoT)
- **CoAP** : Constrained Application Protocol (IoT)
- **AMQP** : Advanced Message Queuing Protocol
- **gRPC** : Remote Procedure Call (microservices)
- **Usage** : Communication efficace machine-machine

### Caractéristiques M2M

- **Léger** : Faible overhead
- **Efficace** : Optimisé performance
- **Asynchrone** : Non-bloquant
- **Scalable** : Supporte millions de connexions

---

## Exemples de protocoles réels

### Exemple HTTP/1.1

**Requête HTTP typique** :
```
GET /index.html HTTP/1.1
Host: www.example.com
User-Agent: Mozilla/5.0
Accept: text/html,application/xhtml+xml
Accept-Language: fr-FR,fr;q=0.9
Connection: keep-alive
```

**Réponse HTTP typique** :
```
HTTP/1.1 200 OK
Content-Type: text/html; charset=UTF-8
Content-Length: 1234
Server: Apache/2.4.41
Date: Mon, 23 May 2024 22:38:34 GMT

<!DOCTYPE html>
<html>...
</html>
```

### Exemple TCP/IP - Paquet IP

**Structure d'un paquet IPv4** :
```
Version (4 bits) | IHL (4 bits) | Type of Service (8 bits) | Total Length (16 bits)
Identification (16 bits) | Flags (3 bits) | Fragment Offset (13 bits)
Time To Live (8 bits) | Protocol (8 bits) | Header Checksum (16 bits)
Source Address (32 bits)
Destination Address (32 bits)
Options (variable)
Data (variable)
```

**Exemple concret** :
```
Version: 4
IHL: 5 (20 bytes header)
Total Length: 1500 bytes
Protocol: 6 (TCP)
Source: 192.168.1.100
Destination: 8.8.8.8
TTL: 64
```

### Exemple DNS - Requête

**Requête DNS pour "example.com"** :
```
Header:
  ID: 0x1234
  Flags: 0x0100 (recursive query)
  Questions: 1
  Answers: 0
  Authority: 0
  Additional: 0

Question:
  Name: example.com
  Type: A (IPv4 address)
  Class: IN (Internet)
```

**Réponse DNS** :
```
Header:
  ID: 0x1234
  Flags: 0x8180 (response, recursive)
  Questions: 1
  Answers: 1
  Authority: 0
  Additional: 0

Answer:
  Name: example.com
  Type: A
  Class: IN
  TTL: 3600
  Data: 93.184.216.34
```

### Exemple TLS Handshake

**Client Hello** :
```
Version: TLS 1.3
Random: [32 bytes]
Cipher Suites: TLS_AES_256_GCM_SHA384, TLS_CHACHA20_POLY1305_SHA256
Extensions:
  - Server Name: example.com
  - Supported Groups: x25519, secp256r1
  - Signature Algorithms: rsa_pss_rsae_sha256
```

**Server Hello** :
```
Version: TLS 1.3
Random: [32 bytes]
Cipher Suite: TLS_AES_256_GCM_SHA384
Extensions:
  - Key Share: [public key]
```

### Exemple MQTT (IoT)

**Message CONNECT** :
```
Fixed Header:
  Message Type: CONNECT (1)
  Flags: 0x00
  Remaining Length: 45

Variable Header:
  Protocol Name: MQTT
  Protocol Level: 4
  Connect Flags: 0x02 (clean session)
  Keep Alive: 60

Payload:
  Client ID: sensor-001
```

**Message PUBLISH** :
```
Fixed Header:
  Message Type: PUBLISH (3)
  Flags: 0x00
  Remaining Length: 25

Variable Header:
  Topic: sensors/temperature
  Message ID: 1

Payload:
  {"temp": 23.5, "humidity": 65, "timestamp": 1234567890}
```

---

## Lien avec MML

Les protocoles réseaux démontrent :

- **Standardisation** : Internationale
- **Interopérabilité** : Universelle
- **Sécurité** : Intégrée
- **M2M** : Communication machine-machine optimisée
- **Base** pour **MML unifié**

---

*Chapitre : [Langages des Machines](19_00_index.md) | Précédent : [Binaire et CPU](19_02_binaire.md) | Suivant : [Radio](19_04_radio.md)*

