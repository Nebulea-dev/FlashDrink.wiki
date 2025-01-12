# FlashDrink : Distributeur de boisson facturé à l'unité

## Description du projet

Le projet FlashDrink vise à concevoir un distributeur de boissons connecté et autonome. Ce système permet :

- De distribuer des boissons liquides en utilisant un récipient connecté.

- De débiter automatiquement le compte de l’utilisateur en fonction de sa consommation.

- De proposer une interface utilisateur simple et ergonomique.

Conçu pour des environnements comme les espaces de restauration en libre-service ou les espaces communs, FlashDrink offre une expérience où les utilisateurs peuvent lier un récipient connecté à leur compte via leur smartphone.

## Table des matières

## Membres

Maxence MATHIEU

Axel RILIEVO

## Problématique à résoudre

Dans les espaces de restauration ou les lieux à forte affluence, plusieurs défis subsistent :

- Gestion autonome et simple : Rendre l’utilisation fluide sans interventions complexes.

- Personnalisation de la quantité : Permettre aux utilisateurs de sélectionner précisément la quantité de boisson désirée.

- Gestion des déchets : Favoriser l’utilisation d’un récipient unique et réutilisable pour réduire l’impact environnemental.

- Abstraction du paiement : Simplifier le processus de paiement grâce à une facturation automatique connectée.

FlashDrink cherche à résoudre ces problèmes en proposant un système fluide, connecté et entièrement automatisé.

## Motivations

Ce projet s’inscrit dans une volonté de :

- Répondre aux besoins croissants en terme d'automatisation et de personnalisation dans les espaces publics et les services de restauration.

- Réduire les interactions dans l’expérience utilisateur, notamment en simplifiant le paiement et l'interface avec le distributeur.

- Soutenir une démarche écoresponsable, en favorisant l’utilisation de récipients connectés réutilisables pour limiter les déchets.

## Matériel utilisé

- **Unité de traitement centrale** : Raspberry Pi Zero _(anciennement Arduino Yùn Mini)<sup>1</sup>_.

- **Connecteur récipient** : Lecteur RFID (todo:ref).

- **Afficheur** : 7-Display (todo:ref).

- **Distribution du liquide** : Pompe (todo:ref).

- **Interaction utilisateur** : Bouton classique (todo:ref).

- **Circuit** : breadboard, câblage électrique et tube étanche.

_<sup>1</sup>La première version utilisait un Arduino Yùn Mini pour sa légèreté et sa capacité de connexion Wi-Fi. Cependant, après de multiples tests, il s'est avéré que ce dernier était obsolète, utilisant un protocole Wi-Fi trop âgé._

## Conception

## Vue d'ensemble

Le projet s'articule autour de 3 parties qui communiquent entre elles :
- Le backend, qui contient la base de donnée des utilisateur et l'API REST qui permet d'intéragir avec cette base de données.
- L'application mobile, qui permet à un utilisateur de s'inscrire, se connecter, ajouter des fonds à son compte et de synchroniser un goblet avec le compte.
- Le système embarqué, qui détecte le goblet, demande à au backend les fonds disponibles de l'utilisateur, et verse le liquide quand demandé, dans la limite des fonds disponibles.

Pour résumer ces intéractions, voici un schema :

![schema de la vue d'ensemble des composants](assets/vue_ensemble.png)

### Backend

L'API du Système de Paiement RFID Flask permet aux utilisateurs de :
- Enregistrer et authentifier les comptes utilisateurs.
- Associer des étiquettes RFID aux utilisateurs.
- Effectuer des transactions liées au solde, comme ajouter et retirer des fonds.

L'API communique avec une base de données SQLite pour stocker les informations des utilisateurs, les associations de tags RFID et les soldes.

#### Structure de la base de données

La base de données est construit autour de 2 tables : `users` et `tags`. La première table doit contenir les informations sur les utilisateurs, comme leurs identifiants et leur solde. La seconde table est une table d'association qui indique quels tags sont associés à quels utilisateurs.

Voici un schéma de la base de données :

![schema de la base de données](assets/base_de_donnees.svg)

Et voici des informations plus détaillées sur chaque champs :

- **users** : Stocke les informations des utilisateurs.
  - `id` : Identifiant unique pour l'utilisateur.
  - `username` : Nom de l'utilisateur (unique).
  - `password` : Mot de passe haché.
  - `balance` : Solde du compte de l'utilisateur.

- **tags** : Stocke les associations de tag RFID.
  - `tag_id` : Identifiant unique pour le tag RFID.
  - `user_id` : ID de l'utilisateur associé au tag.


#### Routes de l'API

L'API REST est un script python qui utilise la librairie `Flask` pour facilement créer un serveur web qui réponds en JSON sur un total de 8 routes différentes.

##### 1. **Enregistrer un utilisateur**

**Point de terminaison** : `/registerUser`  
**Méthode** : `POST`  
**Description** : Enregistre un nouvel utilisateur avec un nom d'utilisateur et un mot de passe.

**Corps de la requête** :

```json
{
  "username": "string",
  "password": "string"
}
```

**Réponses** :
- `201` : Utilisateur enregistré avec succès.
- `400` : Le nom d'utilisateur existe déjà ou des champs requis sont manquants.

##### 2. **Connecter un utilisateur (Se connecter)**

**Point de terminaison** : `/connectUser`  
**Méthode** : `POST`  
**Description** : Authentifie un utilisateur avec un nom d'utilisateur et un mot de passe.

**Corps de la requête** :

```json
{
  "username": "string",
  "password": "string"
}
```

**Réponses** :
- `200` : Utilisateur connecté avec succès avec l'ID de l'utilisateur.
- `401` : Nom d'utilisateur ou mot de passe invalide.
- `400` : Champs requis manquants.

##### 3. **Connecter un tag RFID à un utilisateur**

**Point de terminaison** : `/connectTagWithUser`  
**Méthode** : `POST`  
**Description** : Lie un tag RFID à un utilisateur.

**Corps de la requête** :

```json
{
  "tag_id": "string",
  "user_id": "integer"
}
```

**Réponses** :

- `200` : L'étiquette a été connectée à l'utilisateur avec succès.
- `400` : Champs requis manquants.

##### 4. **Déconnecter un tag RFID**

**Point de terminaison** : `/disconnectTag`  
**Méthode** : `POST`  
**Description** : Délie un tag RFID de tout utilisateur associé.

**Corps de la requête** :

```json
{
  "tag_id": "string"
}
```

**Réponses** :

- `200` : Le tag a été déconnectée avec succès.
- `400` : Champs requis manquants.

##### 5. **Ajouter du solde**

**Point de terminaison** : `/addBalance`  
**Méthode** : `POST`  
**Description** : Ajoute du solde au compte d'un utilisateur à l'aide d'un tag RFID.

**Corps de la requête** :

```json
{
  "tag_id": "string",
  "amount": "float"
}
```

**Réponses** :

- `200` : La balance a été ajoutée avec succès.
- `400` : Champs requis manquants.
- `404` : Le tag n'est pas associée à un utilisateur.

##### 6. **Définir le solde**

**Point de terminaison** : `/setBalance`  
**Méthode** : `POST`  
**Description** : Définit le solude du compte d'un utilisateur à l'aide d'un tag RFID.

**Corps de la requête** :

```json
{
  "tag_id": "string",
  "amount": "float"
}
```

**Réponses** :

- `200` : La balance a été définie avec succès.
- `400` : Champs requis manquants.
- `404` : Le tag n'est pas associée à un utilisateur.

##### 7. **Obtenir la balance d'un utilisateur**

**Point de terminaison** : `/getBalance`  
**Méthode** : `GET`  
**Description** : Récupère la balance d'un utilisateur.

**Paramètres de requête** :

- `user_id` : ID de l'utilisateur.

**Réponses** :

- `200` : Retourne la balance de l'utilisateur.
- `400` : Champs requis manquants.
- `404` : Utilisateur introuvable.

##### 8. **Obtenir l'utilisateur d'un tag**

**Point de terminaison** : `/getUserOfTag`  
**Méthode** : `GET`  
**Description** : Récupère l'utilisateur associé à un tag.

**Paramètres de requête** :

- `tag_id` : ID du tag.

**Réponses** :

- `200` : Retourne l'utilisateur associé au tag.
- `400` : Champs requis manquants.
- `404` : Étiquette introuvable.

#### Exécuter l'application

1. **Installer `UV`**
```
curl -LsSf https://astral.sh/uv/install.sh | sh
```

2. **Créer un environnement virtuel (venv)**

```
uv venv
```

3. **Installer les dépendances**

```uv pip sync requirements.txt```

4. **Exécuter le backend**

```
source .venv/bin/activate
gunicorn --workers 4 --bind 0.0.0.0:5000 app:app
```

5. (Optionnel) **Ajouter le backend en tant que service Linux avec `systemctl`**

Placez ce qui suit (et modifiez-le si nécessaire) dans `/etc/systemd/system/flask-drink-payment.service` :

```
[Unit]
Description=Flask Drink Payment System
After=network.target

[Service]
User=ubuntu
WorkingDirectory=/home/ubuntu/objetconnecte
ExecStart=/home/ubuntu/objetconnecte/.venv/bin/gunicorn --workers 4 --bind 0.0.0.0:5000 app:app
Restart=always
Environment="PATH=/home/ubuntu/objetconnecte/.venv/bin"
Environment="PYTHONUNBUFFERED=1"

[Install]
WantedBy=multi-user.target
```

Ensuite, redémarrez les services avec `sudo systemctl enable flask-drink-payment` et `sudo systemctl daemon-reload`

Pour accéder à l'application, rendez-vous sur [http://localhost:5000](http://localhost:5000). 
Si vous voulez y accéder depuis un autre appareil, il faut nécessairement ouvrir les ports de son réseau pour rediriger les requêtes du port 5000 vers la machine qui héberge ce script.

### Application mobile

### Système embarqué

## Scénario d'utilisation

#### Connexion et synchronisation

Un utilisateur se connecte à FlashDrink via son smartphone et lie son récipient connecté à son compte personnel.

#### Interaction avec le distributeur

L’utilisateur positionne son récipient sur le distributeur, se distribue lui-même la quantité souhaitée, et voit le prix s’afficher en temps réel.

#### Consommation et paiement

Le prix final est automatiquement calculé et débité du compte de l’utilisateur sans intervention supplémentaire.

## Temps de travail

## Bilan

## Pistes d'amélioration

Pour améliorer l’expérience utilisateur et rendre le système FlashDrink utilisable au public, plusieurs pistes peuvent être explorées :

- Amélioration de la précision : Intégrer une pompe faite pour la mesure alimentaire, comme une pompe péristaltique.

- Personnalisation avancée : Offrir la possibilité de sélectionner la quantité de boisson directement depuis l’application avant l’utilisation, ainsi que de permettre la sélection parmi plusieurs boissons disponibles sur le distributeur.

- Extension des transactions : Connecter le système à un vrai compte bancaire ou permettre le rechargement du compte utilisateur via des transactions sécurisées.

- Amélioration de l’interface utilisateur : Remplacer l’actuelle interface limitée à 4 chiffres par une interface plus conviviale et intuitive, offrant plus d’informations et d’options.

## Liens

Github
Wiki
