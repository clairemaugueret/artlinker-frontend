# ArtLinker — Frontend

Application mobile **ArtLinker**, une artothèque dans la poche : localiser des œuvres d'art disponibles à l'emprunt près de chez soi, souscrire un abonnement et suivre ses emprunts.

Ce dépôt contient uniquement l'application mobile (React Native / Expo). Elle consomme l'API REST du dépôt `artlinker-backend`, déployée sur `https://artlinker-backend.vercel.app`.

## 🎬 Démonstration

[![Démonstration de l'application ArtLinker](https://img.youtube.com/vi/uOQHqLj4jlE/maxresdefault.jpg)](https://www.youtube.com/watch?v=uOQHqLj4jlE)

▶️ **[Voir la vidéo de présentation](https://www.youtube.com/watch?v=uOQHqLj4jlE)**

## Stack technique

| Rôle | Techno |
| --- | --- |
| Framework | React Native 0.79, Expo SDK 53 (new architecture activée) |
| Navigation | React Navigation 6 (bottom tabs + native stack) |
| State management | Redux Toolkit + React Redux |
| Persistance du store | redux-persist + AsyncStorage |
| Cartographie | react-native-maps, expo-location |
| Paiement | @stripe/stripe-react-native (PaymentSheet) |
| Fichiers | expo-image-picker, expo-document-picker |
| Typographie | Dosis, Montserrat, Nunito (@expo-google-fonts) |
| Carrousels | react-native-snap-carousel, react-native-pager-view |
| Mises à jour OTA | expo-updates (EAS Update) |

## Installation

```bash
yarn install
yarn start        # ouvre Expo Dev Tools
```

Puis, au choix :

```bash
yarn android      # émulateur / appareil Android
yarn ios          # simulateur / appareil iOS
yarn web          # navigateur
```

L'adresse de l'API est centralisée dans [components/FetchAddress.js](components/FetchAddress.js). Pour travailler contre un backend local, il suffit d'y remplacer l'URL de production par celle de la machine de développement (ex. `http://192.168.1.10:3000`).

## Architecture

```
App.js                 navigation, store Redux persisté, chargement des polices, StripeProvider
index.js               point d'entrée Expo
globalStyles.js        design system (couleurs, typographies, boutons, inputs)
screens/               les 14 écrans de l'application
components/            composants et helpers réutilisables
reducers/              les 3 slices Redux
assets/                logos, icônes, marqueurs de carte, images
```

### Navigation

Un `Tab.Navigator` de trois onglets englobe l'application. L'onglet `Stack` est masqué (`tabBarButton` renvoyant `null`) : il héberge la pile de navigation principale, tandis que les onglets **Map** et **Account** restent accessibles depuis la barre du bas.

- **Tabs** : `Stack` (masqué), `Map`, `Account`
- **Stack** : `Home`, `Art`, `Cart`, `Connection`, `Price`, `Sub`, `Grid`, `AccountInfo`, `AccountFavorites`, `AccountLoans`, `AccountOldLoans`, `AccountSub`

Le header est fourni par [components/StackHeader.js](components/StackHeader.js), qui accepte une `height` et une `margin` en props — les écrans du Tab Navigator utilisent des valeurs plus grandes (110 / 25) que ceux de la Stack (55 / 8).

### Écrans

| Écran | Rôle |
| --- | --- |
| `HomeScreen` | Page d'accueil et présentation du concept |
| `MapScreen` | Carte des artothèques et des œuvres : géolocalisation via `expo-location`, recherche par ville via l'API Adresse (data.gouv.fr), carrousel des œuvres du lieu sélectionné |
| `GridScreen` | Affichage des œuvres en grille (`FlatList`) |
| `ArtScreen` | Fiche détaillée d'une œuvre, avec les autres œuvres du même artiste |
| `CartScreen` | Panier : récapitulatif de l'abonnement, paiement Stripe puis création des emprunts |
| `SubScreen` | Choix du type d'abonnement |
| `PriceScreen` | Choix du nombre d'œuvres et calcul du tarif |
| `ConnectionScreen` | Inscription et connexion |
| `AccountScreen` | Tableau de bord du compte, avec les rappels de fin d'emprunt |
| `AccountInfoScreen` | Informations personnelles, avatar et justificatifs |
| `AccountFavoritesScreen` | Œuvres mises en favori |
| `AccountLoansScreen` | Emprunts en cours et restitution d'une œuvre |
| `AccountOldLoansScreen` | Historique des emprunts terminés |
| `AccountSubScreen` | Détail de l'abonnement en cours |

### Store Redux

Le store est persisté sous la clé `artlinker` via AsyncStorage ; un `PersistGate` affiche un `ActivityIndicator` le temps de la réhydratation.

- **[reducers/user.js](reducers/user.js)** — `email`, `token`, `firstname`, `lastname`, `favoriteItems`, `hasSubscribed`, `authorisedLoans`, `ongoingLoans`, `position` (coordonnées GPS), et `reminderUpcomingEndLoans` / `reminderExpiredLoans` qui mémorisent les rappels déjà affichés pour ne pas les répéter. Actions : `loginAndUpdate`, `addPosition`, `updateOnGoingLoans`, `updateSubscription`, `setReminderUpcomingEndLoan`, `setReminderExpiredLoan`, `logout`.
- **[reducers/subscription.js](reducers/subscription.js)** — abonnement en cours de configuration : `type`, `count`, `price`, `subscriptionState`.
- **[reducers/cart.js](reducers/cart.js)** — `artWorkInCart` : œuvres ajoutées au panier (`id`, `image`, `title`, `artist`, `distance`).

### Composants et helpers

- [CustomModal.js](components/CustomModal.js) — modale générique : sans props `buttons`, elle affiche un simple bouton « OK » ; sinon elle rend les boutons fournis avec leurs libellés et actions.
- [IdentityCardModal.js](components/IdentityCardModal.js), [ProofResidencyModal.js](components/ProofResidencyModal.js), [CertificateModal.js](components/CertificateModal.js) — envoi des trois justificatifs requis pour emprunter (pièce d'identité, justificatif de domicile, attestation de responsabilité civile).
- [FetchAddress.js](components/FetchAddress.js) — URL de l'API, importée par tous les écrans.
- [getDistanceInKm.js](components/getDistanceInKm.js) — distance entre deux points GPS (formule de Haversine).
- [FormatDistance.js](components/FormatDistance.js) — affiche en mètres sous 1 km, en kilomètres au-delà.
- [FormatDate.js](components/FormatDate.js) — formatage `fr-FR`.
- [FormatTitleCarousel.js](components/FormatTitleCarousel.js) — génère le titre du carrousel avec le bon article (« Œuvres de », « Œuvres de l' », « Œuvres du »).
- [StrictValidISODate.js](components/StrictValidISODate.js) — valide une date au format `AAAA-MM-JJ` en écartant les dates que JavaScript corrigerait silencieusement (par exemple le 30 février).

## Règles métier côté application

**Rayon de recherche** — la carte et la grille n'affichent que les artothèques et les œuvres situées à moins de 50 km de la position de l'utilisateur, triées par distance croissante (filtrage effectué par le backend).

**Grille tarifaire** ([PriceScreen.js](screens/PriceScreen.js)) — le nombre d'œuvres empruntables dépend du type d'abonnement : 1 à 3 pour les particuliers, 3 à 10 pour les établissements publics et les entreprises.

| Type | Libellé affiché | Tarifs |
| --- | --- | --- |
| `INDIVIDUAL_BASIC_COST` | Particulier | 100 € (1 œuvre) → 250 € (3) |
| `INDIVIDUAL_REDUCT_COST` | Particulier (tarif réduit) | 80 € (1) → 200 € (3) |
| `PUBLIC_ESTABLISHMENT` | Etablissement public | 350 € (3) → 1000 € (10) |
| `LIBERAL_PRO` | Entreprise | 500 € (3) → 1350 € (10) |

**Rappels de fin d'emprunt** ([AccountScreen.js](screens/AccountScreen.js)) — à chaque retour sur l'écran Compte, les emprunts en cours sont comparés à la date du jour : une modale signale les œuvres dont la date de retour est dépassée, ainsi que celles à rendre dans les 14 jours. Les titres déjà signalés sont mémorisés dans le store pour ne pas afficher deux fois le même rappel.

**Parcours d'abonnement et d'emprunt** ([CartScreen.js](screens/CartScreen.js)) — création du customer Stripe, puis de l'abonnement Stripe, confirmation du paiement via la PaymentSheet, enregistrement de l'abonnement côté API, et enfin création des emprunts pour les œuvres du panier.

## Appels à l'API

Toutes les requêtes sont construites à partir de `fetchAddress`.

| Écran / composant | Appel |
| --- | --- |
| `ConnectionScreen` | `POST /users/signup`, `POST /users/signin` |
| `AccountScreen` | `GET /users/:token` |
| `AccountInfoScreen` | `PUT /users/update`, `PUT /users/updateAvatar` |
| `IdentityCardModal` | `PUT /users/addidentitycard` |
| `ProofResidencyModal` | `PUT /users/addproofresidency` |
| `CertificateModal` | `PUT /users/addcertificate` |
| `MapScreen` | `POST /places/all`, `POST /artitems/all` |
| `ArtScreen` | `GET /artitems/:author` |
| `CartScreen` | `POST /payments/create-customer`, `POST /payments/create-subscription`, `POST /subscriptions/create`, `POST /artitems/createloan` |
| `AccountLoansScreen` | `POST /artitems/endloan` |

`MapScreen` interroge par ailleurs l'[API Adresse](https://adresse.data.gouv.fr/) (`api-adresse.data.gouv.fr`) pour convertir un nom de ville en coordonnées.

## Design system

[globalStyles.js](globalStyles.js) centralise la charte graphique et évite de redéfinir les mêmes styles écran par écran.

| Couleur | Valeur |
| --- | --- |
| Rouge foncé (couleur principale) | `#B85449` |
| Rouge clair | `#D27E75` |
| Gris foncé (texte) | `#393837` |
| Gris clair (fonds) | `#F5F5F5` |
| Vert foncé | `#609E72` |
| Vert clair | `#A6CCB1` |

Les styles typographiques (`big`, `h1` à `h4`, `p`), les champs de saisie (`input`, `inputIsFocused`) et les boutons (`buttonRed`, `buttonWhite`) y sont également définis. Les familles de polices passent par `Platform.select` : les noms de fichiers diffèrent entre Android (`Nunito_400Regular`) et iOS (`Nunito-Regular`).

## Déploiement

L'application est configurée pour EAS Update ([app.json](app.json)) : `runtimeVersion` suit la version de l'app et les mises à jour OTA sont servies depuis `https://u.expo.dev/`. Les polices sont préchargées via le plugin `expo-font` au moment du build.

## Points à traiter avant une mise en production

- [App.js](App.js#L4) désactive tous les logs et warnings (`LogBox.ignoreAllLogs()`) — le bloc est signalé en commentaire comme temporaire pour le Demoday et doit être retiré.
- [App.js](App.js#L128) contient la clé publiable Stripe en dur. C'est une clé de test et une clé publiable (donc non secrète), mais la fonction `fetchPublishableKey` appelle un `fetchKey()` qui n'est défini nulle part : l'appel échoue silencieusement à chaque montage et la clé reste celle du `useState`.
- [AccountFavoritesScreen.js](screens/AccountFavoritesScreen.js) est encore une coquille vide, alors que les favoris sont gérés dans le store et renvoyés par l'API.
- [ArtScreen.js](screens/ArtScreen.js#L132) appelle `/artItems/:author` avec un `I` majuscule, là où l'API expose `/artitems`. La casse est sans effet sur le déploiement Vercel actuel mais diverge du routage Express, sensible à la casse.

## Équipe

Projet final réalisé dans le cadre de la formation La Capsule — Claire, Fatoumata, Thomas et Raphaël.

## Droits

© 2025 Claire, Fatoumata, Thomas et Raphaël. Tous droits réservés.

Le code est consultable à titre de démonstration. Toute copie, réutilisation ou redistribution nécessite l'accord de ses auteurs.
