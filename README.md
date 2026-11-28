# POCA — Your Photocard Universe

Site statique hébergé sur GitHub Pages avec Firebase.

Fonctionnalités :
- Connexion avec Google.
- Connexion par e-mail et mot de passe.
- Profils utilisateurs.
- Photocards.
- Abonnements entre utilisateurs.
- Notifications.
- Stockage des données avec Cloud Firestore.

## 1. Configuration Firebase

**Projet Firebase :** `poca-c927d`

**Application Web :** `poca-web`

### Configuration Firebase

À intégrer dans le fichier `index.html` :

```javascript
import { initializeApp } from "firebase/app";
import { getAnalytics } from "firebase/analytics";

const firebaseConfig = {
  apiKey: "AIzaSyAQMVgpxMe1EnQa_vfV_nYuKyqc2hgYvjw",
  authDomain: "poca-c927d.firebaseapp.com",
  projectId: "poca-c927d",
  storageBucket: "poca-c927d.firebasestorage.app",
  messagingSenderId: "120274768919",
  appId: "1:120274768919:web:fe0942fca83e0af4803852",
  measurementId: "G-MZVNH6JJYX"
};

const app = initializeApp(firebaseConfig);
const analytics = getAnalytics(app);
```

Attention : ce code nécessite un script JavaScript de type module.

## 2. Authentication

Dans Firebase :

1. Build → Authentication.
2. Cliquer sur Commencer.
3. Activer Google.
4. Activer E-mail / Mot de passe.
5. Dans Authorized domains, ajouter le domaine GitHub Pages et le domaine personnalisé de POCA.

## 3. Cloud Firestore

Dans Firebase :

1. Build → Firestore Database.
2. Créer une base de données.
3. Choisir le mode Production.
4. Utiliser l'identifiant `(default)`.
5. Ouvrir l'onglet Règles.
6. Coller les règles ci-dessous.
7. Cliquer sur Publier.

## 4. Règles Firestore

```javascript
rules_version = '2';

service cloud.firestore {
  match /databases/{database}/documents {

    match /users/{u} {
      allow read: if request.auth != null;
      allow write: if request.auth != null
        && request.auth.uid == u;
    }

    match /follows/{id} {
      allow read: if request.auth != null;

      allow create: if request.auth != null
        && request.resource.data.from == request.auth.uid
        && id == request.auth.uid + '_'
          + request.resource.data.to;

      allow delete: if request.auth != null
        && resource.data.from == request.auth.uid;
    }

    match /cards/{id} {
      allow read: if resource.data.vis == 'public'
        || (request.auth != null &&
          (resource.data.uid == request.auth.uid
          || (resource.data.vis == 'friends'
          && exists(
            /databases/$(database)/documents/follows/$(request.auth.uid + '_' + resource.data.uid)
          ))));

      allow create: if request.auth != null
        && request.resource.data.uid == request.auth.uid;

      allow update: if request.auth != null
        && (resource.data.uid == request.auth.uid
        || request.resource.data.diff(resource.data)
          .affectedKeys().hasOnly(['likes','saved','cm']));

      allow delete: if request.auth != null
        && resource.data.uid == request.auth.uid;
    }

    match /notifs/{id} {
      allow create: if request.auth != null
        && request.resource.data.from == request.auth.uid;

      allow read: if request.auth != null
        && resource.data.to == request.auth.uid;

      allow update: if request.auth != null
        && resource.data.to == request.auth.uid;
    }
  }
}
```

Ces règles reprennent celles du README fourni. Elles doivent être testées et renforcées avant une mise en production publique.

## 5. GitHub Pages

1. Déposer `index.html` à la racine du dépôt.
2. Aller dans Settings → Pages.
3. Choisir Deploy from a branch.
4. Sélectionner `main`.
5. Sélectionner `/ (root)`.
6. Enregistrer.

## 6. Vérification finale

- [ ] Firebase connecté.
- [ ] Authentication Google activée.
- [ ] Authentication E-mail activée.
- [ ] Domaines autorisés ajoutés.
- [ ] Cloud Firestore créé.
- [ ] Règles Firestore publiées.
- [ ] Configuration Firebase intégrée dans `index.html`.
- [ ] GitHub Pages publié.
- [ ] Connexion Google testée.
- [ ] Création de compte par e-mail testée.

**POCA — Your Photocard Universe**
