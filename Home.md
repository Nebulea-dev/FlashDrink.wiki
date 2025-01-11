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

### Backend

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
