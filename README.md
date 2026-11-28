# POCA — Your Photocard Universe

Site statique (GitHub Pages) + Firebase (connexion Google / email, base Firestore).

## 1. Firebase (gratuit)
1. https://console.firebase.google.com → Ajouter un projet.
2. Build → Authentication → Commencer → activer **Google** et **E-mail/Mot de passe**.
3. Authentication → Settings → Authorized domains → ajouter `TONPSEUDO.github.io`.
4. Build → Firestore Database → Créer (mode production), puis onglet Règles : colle le bloc ci-dessous et Publier.
5. Paramètres du projet → Vos applications → Web (</>) → copie `firebaseConfig` dans `index.html` (début du script).

## 2. GitHub Pages
Dépose `index.html` à la racine d’un dépôt → Settings → Pages → Deploy from branch → main / root.

## Règles Firestore
```
rules_version = '2';
service cloud.firestore {
  match /databases/{database}/documents {
    match /users/{u} {
      allow read: if request.auth != null;
      allow write: if request.auth != null && request.auth.uid == u;
    }
    match /follows/{id} {
      allow read: if request.auth != null;
      allow create: if request.auth != null && request.resource.data.from == request.auth.uid && id == request.auth.uid + '_' + request.resource.data.to;
      allow delete: if request.auth != null && resource.data.from == request.auth.uid;
    }
    match /cards/{id} {
      allow read: if resource.data.vis == 'public'
        || (request.auth != null && (resource.data.uid == request.auth.uid
        || (resource.data.vis == 'friends' && exists(/databases/$(database)/documents/follows/$(request.auth.uid + '_' + resource.data.uid)))));
      allow create: if request.auth != null && request.resource.data.uid == request.auth.uid;
      allow update: if request.auth != null && (resource.data.uid == request.auth.uid
        || request.resource.data.diff(resource.data).affectedKeys().hasOnly(['likes','saved','cm']));
      allow delete: if request.auth != null && resource.data.uid == request.auth.uid;
    }
    match /notifs/{id} {
      allow create: if request.auth != null && request.resource.data.from == request.auth.uid;
      allow read: if request.auth != null && resource.data.to == request.auth.uid;
      allow update: if request.auth != null && resource.data.to == request.auth.uid;
    }
  }
}
```
