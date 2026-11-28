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

Projet Firebase : `poca-c927d`  
Application Web : `poca-web`

### Méthode utilisée dans ce projet : CDN (compat)

Le fichier `index.html` actuel utilise l'API Firebase **compat** (`firebase.auth()` et `firebase.firestore()`).
Il faut donc conserver les scripts CDN compat, et ne pas coller le code `type="module"` avec `import { ... }` dans le script actuel : ce sont deux syntaxes différentes.

Les scripts Firebase sont chargés dans `index.html` avant le code de l'application :

```html
<script src="https://www.gstatic.com/firebasejs/10.12.2/firebase-app-compat.js"></script>
<script src="https://www.gstatic.com/firebasejs/10.12.2/firebase-auth-compat.js"></script>
<script src="https://www.gstatic.com/firebasejs/10.12.2/firebase-firestore-compat.js"></script>
```

La configuration du projet se trouve ensuite dans `index.html` :

```javascript
var firebaseConfig = {
  apiKey: "AIzaSyAQMVgpxMe1EnQa_vfV_nYuKyqc2hgYvjw",
  authDomain: "poca-c927d.firebaseapp.com",
  projectId: "poca-c927d",
  storageBucket: "poca-c927d.firebasestorage.app",
  messagingSenderId: "120274768919",
  appId: "1:120274768919:web:fe0942fca83e0af4803852"
};
```

Le code initialise ensuite Firebase avec `firebase.initializeApp(firebaseConfig)`, puis Authentication et Firestore.

## 2. Authentication

Dans Firebase :

1. Build → Authentication.
2. Cliquer sur Commencer.
3. Activer Google.
4. Activer E-mail / Mot de passe.
5. Dans Authorized domains, ajouter le domaine GitHub Pages et le domaine personnalisé de POCA, s'il y en a un.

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

Attention : ces règles sont celles prévues pour le projet, mais elles doivent être testées et renforcées avant une mise en production publique. En particulier, les autorisations de lecture des profils et de modification des réactions doivent être vérifiées.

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
- [ ] Cloud Firestore créé avec l'identifiant `(default)`.
- [ ] Règles Firestore publiées et testées.
- [ ] Configuration Firebase intégrée dans `index.html`.
- [ ] GitHub Pages publié.
- [ ] Connexion Google testée.
- [ ] Création de compte par e-mail testée.
