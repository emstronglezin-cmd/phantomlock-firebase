# 🔥 PhantomLock — Configuration Firebase

**Configuration backend Firebase pour l'application PhantomLock**

[![Firebase](https://img.shields.io/badge/Firebase-Realtime_DB-orange?logo=firebase)](https://firebase.google.com)
[![Storage](https://img.shields.io/badge/Firebase-Storage-blue?logo=firebase)](https://firebase.google.com)
[![Auth](https://img.shields.io/badge/Firebase-Auth_SMS-green?logo=firebase)](https://firebase.google.com)

---

## 📁 Structure du repo

```
phantomlock-firebase/
└── firebase_config/
    ├── realtime_db_rules.json       # Règles de sécurité Realtime DB
    ├── storage_rules.txt            # Règles de sécurité Storage
    ├── db_structure_example.json    # Structure de données exemple
    └── firebase_setup_instructions.md  # Guide de configuration complet
```

---

## ⚡ Démarrage rapide

### 1. Créer le projet Firebase
```
https://console.firebase.google.com → Nouveau projet → "PhantomLock"
```

### 2. Appliquer les règles Realtime Database
Copier le contenu de `firebase_config/realtime_db_rules.json` dans :
```
Firebase Console → Realtime Database → Règles
```

### 3. Appliquer les règles Storage
Copier le contenu de `firebase_config/storage_rules.txt` dans :
```
Firebase Console → Storage → Règles
```

### 4. Activer les services nécessaires
- ✅ Authentication → Téléphone (SMS)
- ✅ Realtime Database
- ✅ Cloud Storage
- ✅ Cloud Messaging (FCM)

---

## 🗂️ Structure Realtime Database

```json
{
  "users": {
    "{userId}": {
      "pin": "SHA256_HASH_OF_PIN",
      "fcmToken": "FCM_TOKEN",
      "phone": "+22670000000",
      "isProtected": true,
      "customMessage": "Message sur l'écran bloqué",
      "command": {
        "type": "lock|photo|locate|wipe|message",
        "timestamp": 1700000000000,
        "status": "pending|done|failed",
        "message": "(optionnel)"
      },
      "location": {
        "lat": 12.3656,
        "lng": -1.5353,
        "timestamp": 1700000000000,
        "accuracy": 15.5
      }
    }
  },
  "pin_index": {
    "PH-7742-KX": "{userId}",
    "PH-1234-AB": "{userId2}"
  }
}
```

---

## 🔐 Règles de sécurité

### Realtime Database
- Les utilisateurs ne peuvent lire/écrire **que leurs propres données**
- L'index PIN est **lisible publiquement** (pour la recherche en mode invité)
- L'index PIN est **écrivable seulement par les utilisateurs authentifiés**
- Validation du format de tous les champs

### Storage
- Les photos sont **accessibles seulement par le propriétaire** (`auth.uid == userId`)
- Taille maximale : **5 MB** par photo
- Type accepté : **JPEG uniquement**
- Tout autre accès est **refusé**

---

## 📍 Index PIN — Architecture

L'index PIN est une collection inversée qui permet de retrouver un utilisateur depuis son PIN sans exposer ses données :

```
pin_index/
  "PH-7742-KX" → "userId_abc123"   ✅ Accessible publiquement
  "PH-1234-AB" → "userId_xyz789"

users/
  "userId_abc123" → { données privées }  ❌ Accès restreint
```

**Pourquoi cette architecture ?**
- Le mode invité peut chercher par PIN sans être authentifié
- Les données privées restent protégées
- Le PIN est stocké hashé SHA-256 dans `users/{uid}/pin` pour vérification

---

## 🔗 Repo associé

Application Flutter : **[phantomlock-flutter](https://github.com/YOUR_USERNAME/phantomlock-flutter)**

---

## 📋 Checklist de configuration

- [ ] Projet Firebase créé
- [ ] Application Android ajoutée (package: `com.phantomlock.app`)
- [ ] `google-services.json` téléchargé et placé dans le projet Flutter
- [ ] Firebase Auth SMS activé + numéros de test configurés
- [ ] Realtime Database créée (région europe-west1)
- [ ] Règles Realtime DB publiées (`realtime_db_rules.json`)
- [ ] Cloud Storage activé
- [ ] Règles Storage publiées (`storage_rules.txt`)
- [ ] FCM activé et testé
- [ ] Clé Google Maps API configurée
- [ ] AdMob configuré
- [ ] Produits In-App créés sur Play Console

---

*PhantomLock v2.0 — Configuration Firebase — Mars 2026*
