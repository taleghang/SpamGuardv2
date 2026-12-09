# Réponses - Partie Finale (TALEGHANG TALEGHANG BAURELE | RC )

Serveur utilisé : `https://spamguard.sikapal.org`

---

## Partie A - Explorer l'API

### A.1 Réponse de `/api/sante`

- Sur le PC (navigateur) : `{"statut":"ok"}`
- Sur le téléphone (navigateur) : `{"statut":"ok"}`

### A.3 Tableau des routes

| Méthode | URL | Corps envoyé (JSON) | Code HTTP | Réponse (JSON) |
|---|---|---|---|---|
| GET | `/api/sante` | aucun | 200 | `{"statut": "ok"}` |
| GET | `/api/modele` | aucun | 200 | `{"algorithme": "Naive Bayes", "exactitude": 0.9874, "precision_spam": 0.9927, "rappel_spam": 0.9128, "f1_spam": 0.951, "nb_entrainement": 4459, "nb_test": 1115, "date_entrainement": "2026-11-11 19:17"}` |
| POST | `/api/analyser` | `{"texte": "Congratulations! You won a free iPhone. Click here..."}` | 200 | `{"spam": true, "label": "spam", "probabilite_spam": 0.9994}` |
| POST | `/api/analyser` (texte vide) | `{"texte": " "}` | 422 | `{"status": 422, "message": "Le texte doit contenir entre 1 et 1000 caractères."}` |

### A.4 Fichiers du projet correspondant aux routes

- L'interface Java qui décrit les appels HTTP est **`ApiService`** (package `network`) : elle déclare chaque route avec les annotations Retrofit (`@GET`, `@POST`).
- La classe Java qui correspond à la réponse de `/api/analyser` est **`ReponseAnalyse`** (package `model`) : Gson y transforme le JSON reçu en objet Java.

---

## Partie B - Faire pointer l'app vers le serveur

### B.1 Ligne modifiée

Dans `network/RetrofitClient.java` :

```java
private static final String BASE_URL = "https://spamguard.sikapal.org/";
```

### B.1 Message d'erreur sans le `/` final

Avec `BASE_URL = "https://spamguard.sikapal.org"` (sans `/`), l'application plante au démarrage avec :

```
java.lang.IllegalArgumentException: baseUrl must end in /: https://spamguard.sikapal.org
```

Retrofit exige que l'URL de base se termine par `/` pour pouvoir y ajouter ensuite les chemins relatifs des routes (`api/sante`, `api/analyser`).

### B.2 Éléments retirés

- Fichier `res/xml/network_security_config.xml` supprimé (il n'autorisait que le HTTP en clair vers `10.0.2.2`).
- Attribut `android:networkSecurityConfig` retiré de la balise `<application>` du Manifest.
- Permission `INTERNET` conservée (indispensable pour tout accès réseau).

---

## Partie D - Comprendre les erreurs réseau

`onFailure` affiche maintenant le nom de l'exception et son message, et écrit l'erreur dans le Logcat avec `Log.e("SpamGuard", ...)`.

### Tableau des 5 situations

| # | Situation provoquée | Méthode appelée | Message / exception obtenu (observé) | Explication en une phrase |
|---|---|---|---|---|
| 1 | Absence de connexion | onFailure | `UnknownHostException: Unable to resolve host "spamguard.sikapal.org": No address associated with hostname` | Sans connexion Internet, l'application ne peut pas résoudre le nom de domaine du serveur.|
| 2 | Nom de domaine incorrect | onFailure | `UnknownHostException: Unable to resolve host "spamguard.sikapall.org": No address associated with hostname` | Le nom de domaine incorrect ne peut pas être résolu par le DNS. |
| 3 |  Remplacer temporairement https:// par http:// dans l'URL de base. | onFailure |' UnknownServiceException: CLEARTEXT communication not permitted'. |Android bloque par défaut les communications HTTP non chiffrées lorsque cette autorisation n'est pas configurée. |
| 4 | Route API inexistante | onResponse | Code HTTP `404` (`Not Found`) | Le serveur est accessible, mais la route demandée n'existe pas. |
| 5 | Message composé uniquement d'espaces | onResponse | Code HTTP `422` (`{"status": 422, "message": "Le texte doit contenir entre 1 et 1000 caractères."}`) |  Le serveur refuse le contenu vide après validation et retourne une erreur HTTP 422. |
