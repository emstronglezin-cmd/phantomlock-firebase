# 🔥 Configuration Firebase — PhantomLock

## Étape 1 : Créer le projet Firebase

1. Allez sur [https://console.firebase.google.com](https://console.firebase.google.com)
2. Cliquez sur **Ajouter un projet**
3. Nom du projet : `PhantomLock`
4. Activez Google Analytics (optionnel)
5. Cliquez sur **Créer le projet**

---

## Étape 2 : Ajouter l'application Android

1. Dans la console Firebase, cliquez sur l'icône **Android**
2. **Package name** : `com.phantomlock.app`
3. **Surnom** : PhantomLock Android
4. **Certificat SHA-1** : Obtenez-le avec :
   ```bash
   keytool -list -v -keystore ~/.android/debug.keystore -alias androiddebugkey -storepass android -keypass android
   ```
5. Téléchargez `google-services.json`
6. Placez-le dans : `android/app/google-services.json`

---

## Étape 3 : Activer Firebase Auth (SMS)

1. Console Firebase → **Authentication** → **Méthode de connexion**
2. Activez **Téléphone** (Phone)
3. Ajoutez des numéros de test pour le développement :
   - Numéro : `+226 70 00 00 00`
   - Code : `123456`

---

## Étape 4 : Configurer la Realtime Database

1. Console Firebase → **Realtime Database** → **Créer une base de données**
2. Choisissez **Commencer en mode verrouillé**
3. Sélectionnez la région **europe-west1** (recommandé)
4. Une fois créée, allez dans **Règles** et collez le contenu de `realtime_db_rules.json`
5. **Publiez les règles**

---

## Étape 5 : Configurer Firebase Storage

1. Console Firebase → **Storage** → **Commencer**
2. Mode **production**
3. Région : **europe-west1**
4. Une fois créé, allez dans **Règles** et collez le contenu de `storage_rules.txt`
5. **Publiez les règles**

---

## Étape 6 : Configurer Firebase Cloud Messaging (FCM)

1. Console Firebase → **Cloud Messaging**
2. FCM est activé automatiquement avec Firebase
3. Notez la **Server Key** (clé serveur) pour les notifications push futures
4. Ajoutez l'API `Firebase Cloud Messaging API (V1)` si nécessaire

---

## Étape 7 : Configurer Google Maps

1. Allez sur [https://console.cloud.google.com](https://console.cloud.google.com)
2. Activez les APIs :
   - **Maps SDK for Android**
   - **Directions API**
   - **Geocoding API**
3. Créez une clé API et ajoutez-la dans `android/app/build.gradle` :
   ```gradle
   manifestPlaceholders = [MAPS_API_KEY: "VOTRE_CLE_API_MAPS"]
   ```

---

## Étape 8 : Configurer AdMob

1. Allez sur [https://admob.google.com](https://admob.google.com)
2. Créez une application **PhantomLock Android**
3. Créez 3 blocs publicitaires :
   - Bannière (320×50)
   - Interstitiel
   - (Optionnel) Rewarded
4. Remplacez les IDs de test dans `constants.dart` par vos vrais IDs
5. Ajoutez votre **App ID AdMob** dans `build.gradle` :
   ```gradle
   manifestPlaceholders = [ADMOB_APP_ID: "ca-app-pub-XXXXXXXX~YYYYYYYY"]
   ```

---

## Étape 9 : Configurer Google Play Billing (In-App Purchases)

1. Allez sur [https://play.google.com/console](https://play.google.com/console)
2. Créez les produits dans-l'app :

| ID Produit | Type | Prix |
|-----------|------|------|
| `phantomlock_photo_thief` | Achat unique | 1,99 $ |
| `phantomlock_route` | Achat unique | 0,99 $ |
| `phantomlock_wipe` | Achat unique | 1,99 $ |
| `phantomlock_pack_complet` | Achat unique | 2,99 $ |

---

## Résumé des fichiers à modifier

| Fichier | Ce qui change |
|---------|--------------|
| `android/app/google-services.json` | Remplacer le placeholder par le vrai fichier |
| `android/app/build.gradle` | Clé Google Maps + App ID AdMob |
| `lib/core/constants.dart` | IDs AdMob de production |
| `lib/services/firebase_service.dart` | URL de la DB Realtime si nécessaire |

---

## ✅ Checklist finale

- [ ] `google-services.json` en place
- [ ] Règles Realtime DB publiées
- [ ] Règles Storage publiées
- [ ] Firebase Auth SMS activé
- [ ] Clé Google Maps configurée
- [ ] AdMob configuré
- [ ] In-App Purchases créés sur Play Console
- [ ] Build de release signé

---

*PhantomLock v2.0 — Configuration Firebase*
