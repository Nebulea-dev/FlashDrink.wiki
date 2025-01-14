# FlashDrink : Distributeur de boisson facturé à l'unité

## Description du projet

Le projet FlashDrink vise à concevoir un distributeur de boissons connecté et autonome, pour des environnements comme les espaces de restauration en libre-service ou les espaces communs.
Ce système propose une interface utilisateur simple etergonomique, qui permet à l'utilisateur de choisir sa quantité de boisson, évitant ainsi le gachis alimentaire. 

L'utilisateur obtient un goblet connecté, qui peut être associé à son compte.
Une fois son goblet associé, le système se charge de débiter automatiquement le compte de l'utilisateur en fonction de sa consommation.

## Table des matières

1. [Description du projet](#description-du-projet)
2. [Membres](#membres)
3. [Problématique à résoudre](#problématique-à-resoudre)
4. [Motivations](#motivations)
5. [Matériel utilisé](#materiel-utilisé)
6. [Installation](#installation)
   1. [Backend](#backend---installation)
   2. [Système embarqué](#système-embarqué---installation)
   3. [Application mobile](#application-mobile---installation)
7. [Conception](#conception)
   1. [Vue d'ensemble](#vue-densemble)
   2. [Backend](#backend---conception)
      1. [Structure de la base de données](#structure-de-la-base-de-données)
      2. [Routes de l'API](#routes-de-lapi)
   3. [Application mobile](#application-mobile---conception)
   4. [Système embarqué](#système-embarqué---conception)
      1. [Raspberry pi 3](#raspberry-pi-3)
      2. [Programme du distributeur](#programme-du-distributeur)
      3. [Exécuter le programme](#exécuter-le-programme)
      4. [Automate d'état](#automate-détat)
      5. [Branchements et explication des composants](#branchements-et-explication-des-composants)
8. [Scénario d'utilisation](#scénario-dutilisation)
9. [Budget](#budget)
10. [Bilan](#bilan)
11. [Pistes d'amélioration](#pistes-damélioration)
12. [Liens](#liens)

## Membres

Maxence MATHIEU

Axel RILIEVO

## Problématique à résoudre

Dans les espaces de restauration ou les lieux à forte affluence, plusieurs défis subsistent :

- Gestion des déchets : Favoriser l’utilisation d’un récipient unique et réutilisable pour réduire l’impact environnemental, et limiter le gachis de boisson.
- Personnalisation de la quantité : Permettre aux utilisateurs de sélectionner précisément la quantité de boisson désirée.
- Abstraction du paiement : Simplifier le processus de paiement grâce à une facturation automatique connectée.
- Gestion autonome et simple : Rendre l’utilisation fluide sans interventions complexes.

FlashDrink cherche à concevoir un distributeur de boissons connecté, autonome et écoresponsable, tout en offrant une expérience utilisateur fluide.

## Motivations

Ce projet s’inscrit principalement dans une volonté de réduire le gaspillage. Combien de fois êtes vous allé dans un fast-food, que le menu que vous aviez choisi vous force à prendre une boisson de 50cl, tout ça pour ne pas en boire la moitié ? FlashDrink a pour objectif de transformer cette situation en un mauvais souvenir.

À titre plus personnel, FlashDrink est l'occasion d'apprendre le fonctionnement de systèmes embarqués, de découvrir le monde de l'éléctronique, et de manipuler des composants uniques comme les lecteurs RFID. C'est aussi une opportunité de créer un système complet, robuste et documenté, avec une interface homme-machine intuitive.
## Matériel utilisé

- **Microcontrolleur** : [Raspberry Pi 3 Model B](https://www.raspberrypi.com/products/raspberry-pi-3-model-b/), *40.00€*.

- **Connecteur récipient** : Lecteur RFID [MFRC522](https://www.google.com/search?q=MFRC522), *7.00€*.

- **Afficheur** : 7-Display [TM1637](https://www.google.com/search?q=TM1637), *7.00€*.

- **Distribution du liquide** : Pompe submergée, *3.80€*.

- **Interaction utilisateur** : Bouton classique d'arcade, *3.70€*.

- **MOSFET** : [Pololu Power Switch](https://www.pololu.com/product/2808), **3.95€**.

- **Circuit** : câblage électrique et tube étanche, *4.00€*.

- **Impression 3D** : 400 grammes de PLA, **8.00€**.

Au total, le prix du matériel utilisé s'élève à **77.45€**

## Installation


### Backend - Installation

On commence par se connecter à la machine qui va héberger le backend, par SSH ou par interface graphique.
Puis, dans un terminal, on se déplace dans le dossier `backend` du dépot github, et on exécute les étapes suivantes :

1. **Installez `UV`**
```
curl -LsSf https://astral.sh/uv/install.sh | sh
```

2. **Créez un environnement virtuel (venv)**

```
uv venv
```

3. **Installez les dépendances**

```uv pip sync requirements.txt```

4. **Exécutez le backend**

```
source venv/bin/activate
gunicorn --workers 4 --bind 0.0.0.0:5000 app:app
```

5. (Optionnel) **Ajoutez le backend en tant que service Linux avec `systemctl`**

Placez ce qui suit (et modifiez-le si nécessaire) dans `/etc/systemd/system/flask-drink-payment.service` :

```
[Unit]
Description=Flash Drink Payment System
After=network.target

[Service]
User=ubuntu
WorkingDirectory=/home/ubuntu/objetconnecte
ExecStart=/home/ubuntu/objetconnecte/venv/bin/gunicorn --workers 4 --bind 0.0.0.0:5000 app:app
Restart=always
Environment="PATH=/home/ubuntu/objetconnecte/venv/bin"
Environment="PYTHONUNBUFFERED=1"

[Install]
WantedBy=multi-user.target
```

Ensuite, redémarrez les services avec `sudo systemctl enable flash-drink-payment` et `sudo systemctl daemon-reload`

Pour accéder à l'application, rendez-vous sur [http://localhost:5000](http://localhost:5000). 
Si vous voulez y accéder depuis un autre appareil, il faut nécessairement ouvrir les ports de son réseau pour rediriger les requêtes du port 5000 vers la machine qui héberge ce script.


### Système embarqué - Installation

Pour exécuter le script sur le microcontrolleur du système embarqué, on utilise la même méthode que pour lancer le backend.
On commence par se connecter au microcontrolleur, par SSH ou par interface graphique.
Puis, dans un terminal, on se déplace dans le dossier `raspberry` du dépot github, et on exécute les étapes suivantes :

1. **Installez `UV`**
```
curl -LsSf https://astral.sh/uv/install.sh | sh
```

2. **Créez un environnement virtuel (venv)**

```
uv venv
```

3. **Installez les dépendances**

```uv pip sync requirements.txt```

4. **Exécutez le script**

```
source venv/bin/activate
```

```
python main.py
```

5. (Optionnel) **Ajoutez le script en tant que service Linux avec `systemctl`**

Placez ce qui suit (et modifiez-le si nécessaire) dans `/etc/systemd/system/flask-drink-embedded.service` :

```
[Unit]
Description=Flash Drink Embedded System
After=network.target

[Service]
User=flashdrink
WorkingDirectory=/home/flashdrink/dev/FlashDrink/raspberry
ExecStart=/home/flashdrink/dev/FlashDrink/raspberry/venv/bin/python /home/flashdrink/dev/FlashDrink/raspberry/main.py
Restart=always
Environment="PATH=/home/flashdrink/dev/FlashDrink/raspberry/venv/bin"
Environment="PYTHONUNBUFFERED=1"

[Install]
WantedBy=multi-user.target
```

Ensuite, redémarrez les services avec `sudo systemctl enable flask-drink-embedded` et `sudo systemctl daemon-reload`

Le script se lancera au démarage du Raspberry Pi 3.

Pour brancher les composants, suivre le diagramme suivant : 

![Branchements raspberry pi 3](assets/branchements.png)

### Application mobile - Installation

**Nous conseillons très fortement de simplement télécharger l'application, qui se trouve dans [l'onglet release du git](https://github.com/Nebulea-dev/FlashDrink/releases/latest).**
Build l'application demande de nombreuses dépendances, beaucoup de configuration et des efforts de debug assez significatifs, parce que React Native est pas toujours très sympathique.

Si vous souhaitez tout de même build l'application vous même, alors suivez les instructions ci-dessous. 
Dans un premier temps, on se place dans le dossier `mobile-app` du dépot github, puis :

1. **Installez les dépendances**

Allez sur la [documentation de React Native](https://reactnative.dev/docs/set-up-your-environment) pour voir comment installer `node`, `JDK`, `Android Studio`, `Android SDK`, et comment les configurer

2. **Configurer l'application en mode Release**

Allez sur cet [article Medium](https://medium.com/@tywosemail/building-an-apk-file-for-a-react-native-android-project-involves-several-steps-e97d1294aafc) qui explique comment générer les clés publiques et privées de l'application, et où les placer

3. **Build l'application**

Exécutez le script `build.sh`, qui va générer l'APK `app-release.apk` à la racine du dossier `mobile-app`, 

## Conception

### Vue d'ensemble

Le projet s'articule autour de 4 parties qui communiquent entre elles :
- Un goblet avec un tag RFID.
- Le backend, qui contient la base de donnée des utilisateur et l'API REST qui permet d'intéragir avec cette base de données.
- L'application mobile, qui permet à un utilisateur de s'inscrire, se connecter, ajouter des fonds à son compte et de synchroniser un goblet avec le compte.
- Le système embarqué, qui détecte le goblet, demande à au backend les fonds disponibles de l'utilisateur, et verse le liquide quand demandé, dans la limite des fonds disponibles.

Pour résumer ces intéractions, voici un schema :

![Schema de la vue d'ensemble des composants](assets/vue_ensemble.png)

### Backend - Conception

L'API du Système de Paiement RFID Flask permet aux utilisateurs de :
- Enregistrer et authentifier les comptes utilisateurs.
- Associer des étiquettes RFID aux utilisateurs.
- Effectuer des transactions liées au solde, comme ajouter et retirer des fonds.

L'API communique avec une base de données SQLite pour stocker les informations des utilisateurs, les associations de tags RFID et les soldes.

#### Structure de la base de données

La base de données est construit autour de 2 tables : `users` et `tags`. La première table doit contenir les informations sur les utilisateurs, comme leurs identifiants et leur solde. La seconde table est une table d'association qui indique quels tags sont associés à quels utilisateurs.

Voici un schéma de la base de données :

![Schema de la base de données](assets/base_de_donnees.svg)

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

### Application mobile - Conception

L'application mobile a pour objectif de pouvoir s’inscrire, se connecter, ajouter des fonds à son compte et de synchroniser un goblet avec le compte.

Pour créer cette application, on utilise le framework [**React Native**](https://reactnative.dev/), ce qui nous permet de coder l'application en **TypeScript**, et que celle-ci soit cross-platforme (iOS & Android). 
La très grande majorité des fichiers sont les fichiers de base, nécessaires au fonctionnement d'une application React Native.
Les fichiers intéressants sont les suivants : `App.tsx`, `screens/LoginScreen.tsx`, `screens/RegisterScreen.tsx` et `screens/ScanScreen.tsx`.

#### App.tsx

`App.tsx` est le fichier racine qui contient le point d'entrée l'application. 
Pour faire une analogie, on peut voir la fonction `App` comme la fonction `main` d'un programme.

Voici un extrait du code pour comprendre la logique de l'application :

```typescript
const App: React.FC = () => {
  const [userId, setUserId] = useState<number | null>(null);
  const [isRegistering, setIsRegistering] = useState<boolean>(false);

  if (userId) {
    return <ScanScreen userId={userId} />;
  }

  return isRegistering ? (
    <RegisterScreen onNavigateToLogin={() => setIsRegistering(false)} />
  ) : (
    <LoginScreen
      onLoginSuccess={setUserId}
      onNavigateToRegister={() => setIsRegistering(true)}
    />
  );
};
```

On remarque que si `userId` est défini, l'utilisateur est connecté, et on affiche la vue `ScanScreen`. 
Sinon on affiche la vue `LoginScreen` par défaut, et si l'utilisateur souhaite s'inscrire, on affiche la vue `RegisterScreen`.

#### Vues

Les 3 différentes vues vont ensuite faire des requêtes HTTP vers l'API en fonction des actions de l'utilisateur.

Voici un extrait de comment ces requêtes sont faites :

```typescript
const handleLogin = async () => {
  setLoading(true);
  try {
    const response = await fetch(`${BACKEND_URL}connectUser`, {
      method: 'POST',
      headers: { 'Content-Type': 'application/json' },
      body: JSON.stringify({ username, password }),
    });
    const result = await response.json();

    if (response.ok) {
      onLoginSuccess(result.user_id);
    } else {
      Alert.alert('Login Failed', result.error || 'Invalid credentials');
    }
  } catch (error) {
    Alert.alert('Error', 'Could not connect to the server');
  } finally {
    setLoading(false);
  }
};
```

On utilise une constante `BACKEND_URL` qui contient l'URL de l'API, et on utilise la fonction `fetch` pour envoyer une requête HTTP.

### Système embarqué - Conception

Le système embarqué dans le distributeur de boisson est constitué de 7 composants différents :

- Un raspberry pi 3
- Un lecteur RFID
- Un tag RFID
- Une pompe submergée
- Un bouton
- Un afficheur 7-Display
- Un composant "MOSFET"

Le bouton est le seul moyen pour l'utilisateur d'intéragir avec le distributeur directement, autre qu'avec l'application mobile.

L'afficheur 7-Display permet de voir la quantité de crédits restant sur le compte de l'utilisateur. Chaque crédit compte pour un centime d'euro.

Le lecteur RFID permet de scanner un tag RFID pour lier le goblet au compte de son utilisateur.

#### Raspberry pi 3

Le raspberry pi 3 est le composant central du distributeur. C'est celui qui possède tout le code, et qui interface avec les autre composants pour faire fonctionner le distributeur.

Plusieurs autres microcontrolleurs ont été essayés avant de passer au raspberry pi 3, comme l'Arduino Yun Mini, et le Raspberry Pi Zero. Cependant, le fonctionnement de la connexion sans fil de ces microcontrolleurs s'est avérée trop difficile à configurer. Le raspberry pi 3 a le bon goût d'avoir un port HDMI qui permet de facilement configurer la connexion sans fil avec l'interface graphique. 

Le système d'exploitation utilisé sur la raspberry pi 3 est `raspbian` à la version du `2024-11-19`. Cela permet d'avoir une version à jour de Debian, de python, et d'autres dépendances essentielles.

#### Programme du distributeur

Le programme du distributeur est écrit en python pour plusieurs raisons :
- Simplicité d'utilisation, à la fois dans le code et dans l'installation des dépendances en une commande.
- Très large pannel de dépendances prêtes à l'emploi, comme celle du lecteur RFID et du 7-Display.
- Possibilité d'envoyer des requêtes HTTP vers l'API très simplement avec le package `requests`.

Le code est divisé en plusieurs fichiers, un pour chaque composant ou fonctionalité du distributeur : 
- `API.py` pour les requêtes HTTP vers l'API.
- `Button.py` pour détecter si le bouton est appuyé ou non.
- `Display.py` pour configurer quoi afficher sur le 7-Display.
- `Pump.py` pour envoyer ou non du courant dans la pompe grâce au MOSFET
- `RFID.py` pour la détection et la lecture de tags par le lecteur RFID.

Et enfin, `main.py` contient le programme principal, qui utilise les méthodes des classes de ces différents composants pour faire fonctionner le distributeur.

#### Automate d'état

Le programme principal fonctionne avec un automate d'états qui décrit les différents états dans lequel peut être le distributeur, et comment transitionner d'un état à l'autre.

Voici l'automate d'états :

![Automate d'états du distributeur](assets/automate_etats.png)

#### Branchements et explication des composants

Les différents composants sont reliés au raspberry pi 3 à travers les différents pins de celui-ci. Voici un résumé des rôles de chaque pin du raspberry pi 3 :

![Pin layout du raspberry pi 3](assets/pin_layout.jpg)

Voici comment les branchements des différents composants sont faits :

- Les fils oranges sont du courant de 3.3V ou 5V.
- Les fils noirs sont la masse
- Les fils violets sont des fils de GPIO en mode écoute
- Les fils vers sont des fils de GPIO en mode écriture

![Branchements raspberry pi 3](assets/branchements.png)

On remarque deux choses : premièrement, le bouton et le lecteur RFID sont des composants indépendants du reste du distributeur. 
Ces derniers lisent une entrée qui est envoyée sur un pin GPIO en mode écoute, qui peut ensuite être lu par le programme. 
Enfin, la pompe n'est pas alimentée directement. A la place, son courant vient d'un MOSFET qui ne laisse passer de courant que si le pin GPIO vert est allumé.

## Démonstration

## Scénario d'utilisation

### Connexion

Un utilisateur lance l'application FlashDrink sur son smartphone. Il a le choix entre se connecter ou bien créer un compte. S'il possède déjà un compte, il peut se connecter avec ses identifiants

<img src="assets/app/login.png" alt="Page de connexion" width="200">

Si l'utilisateur n'a pas de compte, il peut cliquer sur le lien `Don't have an account? Register`. Cela le mène vers la page d'inscription, où il peut créer ses indentifiants

<img src="assets/app/register.png" alt="Page d'inscription" width="200">

### Synchronisation

Une fois connecté sur l'applicaiton, l'utilisateur peut faire 2 actions : synchroniser son goblet à son compte, ou ajouter du solde à son compte.

<img src="assets/app/main_page.png" alt="Page principale" width="200">

Pour relier son goblet à son compte, il clique sur le bouton `Scan a Tag` qui fait passer l'application en mode "Scan de tag RFID". 

<img src="assets/app/scan_tag.png" alt="Interface lorsque l'application cherche un tag" width="200">

Lorsque l'utilisateur place le goblet sur le scanneur RFID de son smartphone (souvent placé à l'arrière du smartphone), l'application l'informe que le tag a été scanné avec succès.

<img src="assets/app/scan_tag_success.png" alt="Notification de succès de scan de tag" width="200">

Il peut à présent choisir de déconnecter son compte du tag en cliquant sur le bouton `Disconnect Tag`

<img src="assets/app/main_page_scanned.png" alt="Interface lorsqu'un tag est synchonisé" width="200">

Si l'utilisateur clique sur ce  bouton, l'application l'informe que le tag a bien été déconnecté

<img src="assets/app/disconnect_success.png" alt="Notification de succès de déconnexion du tag" width="200">

### Ajout de solde

Pour ajouter du solde à son compte, l'utilisateur peut rentrer un nombre dans le champ textuel, puis appuyer sur le bouton `Add Balance`

<img src="assets/app/balance.png" alt="Interface pour ajouter du solde à son compte" width="200">

Lorsque l'utilisateur clique sur ce bouton, l'applicaiton l'informe que le solde a bien été ajouté

<img src="assets/app/balance_success.png" alt="Notification de succès d'ajout de solde" width="200">

### Interaction avec le distributeur

L’utilisateur positionne son récipient sur le distributeur, se distribue lui-même la quantité souhaitée, et voit son solde restant s’afficher en temps réel.

https://github.com/user-attachments/assets/1016d74c-b476-4518-9d06-095db83a6a90

## Budget

- [Raspberry Pi 3 Model B](https://www.raspberrypi.com/products/raspberry-pi-3-model-b/) : *40.00€*.

- Lecteur RFID [MFRC522](https://www.google.com/search?q=MFRC522) : *7.00€*.

- 7-Display [TM1637](https://www.google.com/search?q=TM1637) : *7.00€*.

- Pompe submergée : *3.80€*.

- Bouton classique d'arcade : *3.70€*.

- [Pololu Power Switch](https://www.pololu.com/product/2808) : **3.95€**.

- câblage électrique et tube étanche : *4.00€*.

- 400 grammes de PLA : **8.00€**.

Le prix du matériel utilisé s'élève au total à **77.45€**

Le temps de travail en présentiel au FabLab était de **15 heures**. L'investissement en temps de travail personnel est estimé à **25 heures**. On estime alors que le temps total de travail est de **40 heures**

Avec un taux horraire de **11,65 €/heure/personne** (salaire minimal en France), on arrive à un total de **932€** de salaire.

On arrive donc à un total de **1009.45€** pour le temps de travail et le prix du matériel.

## Bilan

En conclusion, le projet FlashDrink a permis de concevoir un distributeur de boissons autonome et connecté, répondant au problème gaspillage alimentaire.

Nous sommes assez fier d'avoir pu créer une solution complète qui est facile d'utilisation, qui simplifie les paiements, et qui pourrait être utilisé dans tous les environnements de restauration en libre-service. 
À travers une solution matérielle et logicielle intégrée, le système offre une gestion optimisée de la consommation des utilisateurs, tout en favorisant une démarche écoresponsable grâce à l’utilisation de récipients réutilisables et à la réduction des déchets alimentaires.
Le travail réalisé a permis d'explorer de nombreux domaines technologiques, allant des systèmes embarqués avec le Raspberry Pi, à la création d'une application mobile avec React Native, sans oublier la mise en place d'un backend avec une API et une base de données.

## Pistes d'amélioration

Pour améliorer l’expérience utilisateur et rendre le système FlashDrink utilisable au public, plusieurs pistes peuvent être explorées :

- Amélioration de la précision : Intégrer une pompe faite pour la mesure alimentaire, comme une pompe péristatique.

- Personnalisation avancée : Offrir la possibilité de sélectionner la quantité de boisson directement depuis l’application avant l’utilisation, ainsi que de permettre la sélection parmi plusieurs boissons disponibles sur le distributeur.

- Extension des transactions : Connecter le système à un vrai compte bancaire ou permettre le rechargement du compte utilisateur via des transactions sécurisées.

- Amélioration de l’interface utilisateur : Remplacer l’actuelle interface limitée à 4 chiffres par une interface plus conviviale et intuitive, offrant plus d’informations et d’options.

- Changer de MOSFET : Remplacer le MOSFET actuel et complexe par un MOFSET beaucoup plus simple, ce qui empêcherait la pompe de parfois s'allumer lors de l'allumage du microcontrolleur.

## Liens

- [Github](https://github.com/Nebulea-dev/FlashDrink)
- [Wiki](https://github.com/Nebulea-dev/FlashDrink/wiki)
