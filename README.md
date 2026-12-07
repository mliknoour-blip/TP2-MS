# TP2 REST : Service web « Calculatrice » avec JAX-RS et Tomcat

- **Établissement :** Faculté des Sciences de Sfax — Département d'informatique et des Communications
- **Année Universitaire :** 2026–2027
- **Matière :** Architecture MicroServices
- **Filière :** MPSRCC1
- **Enseignantes :** Corinne Amel ZAYANI, Amal ABID
- **Environnement vérifié :** JDK `17.0.20.1`, Maven `3.9.x` (intégré à IntelliJ IDEA), Jersey `3.1.9`, Jakarta WS-RS `3.1.0`, Apache Tomcat `10.1.61`

---

## 1. Structure du projet Maven (`TP2-MS` / `RestWebApp`)

```text
TP2-MS/
├── pom.xml
├── README.md
└── src/
    └── main/
        └── java/
            └── com/
                └── exemple/
                    └── rest/
                        ├── Calculatrice.java       (logique métier)
                        ├── RestApplication.java    (activation de JAX-RS sous /api)
                        ├── CalculRest.java         (ressource /calcul)
                        ├── Resultat.java           (objet renvoyé en JSON)
                        ├── Operation.java          (objet de l'historique)
                        └── OperationRest.java      (ressource /operations)
```

### Fichiers principaux
- [pom.xml](file:///c:/Users/nourm/IdeaProjects/TP2-MS/pom.xml) — Configuration Maven (`packaging: war`, `finalName: RestWebApp`, dépendances `jakarta.ws.rs-api`, `jersey-container-servlet`, `jersey-hk2`, `jersey-media-json-binding`, et `failOnMissingWebXml=false` pour `maven-war-plugin` car aucun `web.xml` n'est utilisé).
- [Calculatrice.java](file:///c:/Users/nourm/IdeaProjects/TP2-MS/src/main/java/com/exemple/rest/Calculatrice.java) — Logique métier : `somme`, `soustraction`, `produit`, `division`.
- [RestApplication.java](file:///c:/Users/nourm/IdeaProjects/TP2-MS/src/main/java/com/exemple/rest/RestApplication.java) — Activation de JAX-RS avec `@ApplicationPath("/api")`.
- [CalculRest.java](file:///c:/Users/nourm/IdeaProjects/TP2-MS/src/main/java/com/exemple/rest/CalculRest.java) — Endpoints `/calcul/somme`, `/calcul/soustraction`, `/calcul/produit`, `/calcul/division`, `/calcul/produit/{a}/{b}`, `/calcul/somme/detail`, `/calcul/division/detail`.
- [Resultat.java](file:///c:/Users/nourm/IdeaProjects/TP2-MS/src/main/java/com/exemple/rest/Resultat.java) — Modèle JavaBeans sérialisé en JSON pour les calculs détaillés.
- [Operation.java](file:///c:/Users/nourm/IdeaProjects/TP2-MS/src/main/java/com/exemple/rest/Operation.java) — Modèle d'opération persisté en mémoire (`id`, `operateur`, `a`, `b`, `resultat`).
- [OperationRest.java](file:///c:/Users/nourm/IdeaProjects/TP2-MS/src/main/java/com/exemple/rest/OperationRest.java) — Endpoints CRUD complets (`POST`, `GET`, `PUT`, `DELETE`) sous `/operations`.

### Construction et déploiement
```powershell
mvn clean package
```
Produit `target/RestWebApp.war` (`BUILD SUCCESS`), déployé dans `TOMCAT_HOME/webapps/RestWebApp.war` sous Apache Tomcat `10.1.61`.

---

## 2. Partie A : Questions de conception (A.2)

1. **Pourquoi les calculs directs utilisent-ils le verbe `GET` et non `POST` ?**
   Les calculs directs se contentent de lire/calculer une information à partir des paramètres fournis sans créer ni modifier aucune ressource sur le serveur. Conformément à la sémantique HTTP/REST, une opération de lecture pure, sûre (*safe*) et idempotente utilise le verbe `GET`, tandis que `POST` est réservé à la création de ressources ou au déclenchement d'actions modifiant l'état du serveur.

2. **Dans l'URI `/calcul/somme?a=2&b=3`, comment s'appelle la partie située après le point d'interrogation ?**
   La partie située après le `?` (`a=2&b=3`) s'appelle la **chaîne de requête** (*query string*), qui contient les paramètres de requête sous forme de paires clé=valeur séparées par `&`.

3. **Quelle différence y a-t-il entre `/operations` et `/operations/3` ?**
   `/operations` désigne la **collection** (l'ensemble de toutes les opérations enregistrées), tandis que `/operations/3` désigne une **ressource individuelle** précise au sein de cette collection (l'opération identifiée par `id = 3`).

4. **Quel code de statut HTTP le serveur doit-il renvoyer si le client demande `/operations/99` et que cette opération n'existe pas ?**
   Le serveur doit renvoyer le code de statut **`404 Not Found`**.

---

## 3. Partie C : Test et Question C.1

### Test `C.7` — `GET /RestWebApp/api/calcul/somme?a=2&b=3`
```http
HTTP/1.1 200 
Content-Type: text/plain
Content-Length: 1

5
```

### Question C.1 — Remplacer `GET` par `POST` sur `/calcul/somme?a=2&b=3`
Requête envoyée :
```bash
curl -i -X POST "http://localhost:8080/RestWebApp/api/calcul/somme?a=2&b=3"
```
Sortie obtenue :
```http
HTTP/1.1 405 
Allow: GET,OPTIONS
Content-Type: text/html;charset=utf-8
Content-Language: en
Content-Length: 726

...HTTP Status 405 – Method Not Allowed...
```
**Explication :** On obtient le code de statut **`405 Method Not Allowed`** (accompagné de l'en-tête `Allow: GET,OPTIONS`). La ressource `/calcul/somme` existe bien sur le serveur, mais aucune méthode Java annotée `@POST` n'est définie pour ce chemin : seule la méthode `GET` (et `OPTIONS` par défaut) est autorisée.

---

## 4. Partie D : Compléter la calculatrice — Observations et Questions

### Tests D.1, D.2 et D.4 réalisés
- `GET /RestWebApp/api/calcul/soustraction?a=10&b=4` → `200` (`Content-Type: text/plain`), corps : `6`
- `GET /RestWebApp/api/calcul/produit?a=6&b=7` → `200` (`Content-Type: text/plain`), corps : `42`
- `GET /RestWebApp/api/calcul/division?a=7&b=2` → `200` (`Content-Type: text/plain`), corps : `3.5`
- `GET /RestWebApp/api/calcul/division?a=7&b=0` → `400` (`Content-Type: text/plain`), corps : `Erreur : division par 0 impossible`
- `GET /RestWebApp/api/calcul/produit/6/7` → `200` (`Content-Type: text/plain`), corps : `42`

### Observations D.3
1. `GET /RestWebApp/api/calcul/somme?a=2` (paramètre `b` absent) :
   ```http
   HTTP/1.1 200 
   Content-Type: text/plain
   Content-Length: 1

   2
   ```
2. `GET /RestWebApp/api/calcul/somme?a=abc&b=3` (paramètre `a` non entier) :
   ```http
   HTTP/1.1 404 
   Content-Type: text/html;charset=utf-8
   Content-Length: 714

   ...HTTP Status 404 – Not Found...
   ```

### Réponses aux questions D.1, D.2 et D.3

- **Question D.1 — Quelle valeur JAX-RS donne-t-il à un paramètre entier absent ?**
  JAX-RS attribue la valeur **`0`** (la valeur par défaut du type primitif Java `int`) au paramètre absent `b`, ce qui explique que `somme(2, 0)` retourne `2`.

- **Question D.2 — Quel statut obtenez-vous lorsque le paramètre n'est pas un entier ? La méthode `somme` a-t-elle été exécutée ?**
  On obtient le statut **`404 Not Found`**. **Non**, la méthode `somme` n'a pas été exécutée : JAX-RS/Jersey tente de convertir la chaîne `"abc"` en `int` avant d'invoquer la méthode, échoue (`NumberFormatException` encapsulée dans `QueryParamException`) et interrompt le traitement en renvoyant `404`.

- **Question D.3 — Quelle différence y a-t-il entre `@QueryParam` et `@PathParam` ? Laquelle de ces deux annotations utilisera-t-on pour lire l'identifiant dans `/operations/{id}` ?**
  `@QueryParam` extrait la valeur d'un paramètre nommé dans la chaîne de requête après le `?` (ex. `?a=2&b=3`), alors que `@PathParam` extrait une valeur directement intégrée dans un segment du chemin de l'URI (ex. `/produit/{a}/{b}`). Pour lire l'identifiant dans `/operations/{id}`, on utilise **`@PathParam("id")`**.

---

## 5. Partie E : Échanger des données en JSON

### Tests E.2, E.3 et E.4 réalisés
- `GET /RestWebApp/api/calcul/somme/detail?a=2&b=3` → `200`, `Content-Type: application/json`, corps :
  `{"a":2,"b":3,"operation":"somme","resultat":5.0}`
- `GET /RestWebApp/api/calcul/somme/detail?a=2&b=3` avec `-H "Accept: application/json"` → `200`, corps :
  `{"a":2,"b":3,"operation":"somme","resultat":5.0}`
- `GET /RestWebApp/api/calcul/somme/detail?a=2&b=3` avec `-H "Accept: application/xml"` → `406 Not Acceptable`
- `GET /RestWebApp/api/calcul/division/detail?a=7&b=2` → `200`, `Content-Type: application/json`, corps :
  `{"a":7,"b":2,"operation":"division","resultat":3.5}`
- `GET /RestWebApp/api/calcul/division/detail?a=7&b=0` → `400`, `Content-Type: application/json`, corps :
  `{"erreur":"Division par 0 impossible"}`

### Réponses aux questions E.1 et E.2

- **Question E.1 — Qui a effectué la conversion en JSON ? D'où viennent les noms `a`, `b`, `operation` et `resultat` ?**
  La conversion de l'objet Java `Resultat` en texte JSON est effectuée automatiquement par **Jersey** via le fournisseur JSON-B apporté par la dépendance **`jersey-media-json-binding`** (implémenté par Eclipse Yasson). Les noms des clés JSON (`a`, `b`, `operation`, `resultat`) proviennent des **accesseurs JavaBeans** (`getA()`, `getB()`, `getOperation()`, `getResultat()`) de la classe `Resultat`.

- **Question E.2 — Pourquoi la seconde requête (`Accept: application/xml`) est-elle refusée ?**
  Le client demande explicitement une réponse au format XML (`Accept: application/xml`), mais la méthode `sommeDetail` est annotée `@Produces(MediaType.APPLICATION_JSON)` et ne peut produire que du JSON. Lors de la négociation de contenu (*content negotiation*), le serveur ne dispose d'aucune représentation compatible et renvoie **`406 Not Acceptable`**.

---

## 6. Partie F : Tests de la ressource `/operations` (F.3, F.4, F.5)

Préfixe de toutes les URI ci-dessous : `http://localhost:8080/RestWebApp/api`

### Étape F.3 : Création (`POST`) et Lecture (`GET`)

#### Test 1 — `POST /operations` (`{"operateur":"somme","a":8,"b":2}`)
```bash
curl -i -X POST -H "Content-Type: application/json" -d "{\"operateur\":\"somme\",\"a\":8,\"b\":2}" "http://localhost:8080/RestWebApp/api/operations"
```
```http
HTTP/1.1 201 
Location: http://localhost:8080/RestWebApp/api/operations/1
Content-Type: application/json
Content-Length: 56

{"a":8,"b":2,"id":1,"operateur":"somme","resultat":10.0}
```

#### Test 2 — `POST /operations` (`{"operateur":"division","a":7,"b":2}`)
```bash
curl -i -X POST -H "Content-Type: application/json" -d "{\"operateur\":\"division\",\"a\":7,\"b\":2}" "http://localhost:8080/RestWebApp/api/operations"
```
```http
HTTP/1.1 201 
Location: http://localhost:8080/RestWebApp/api/operations/2
Content-Type: application/json
Content-Length: 58

{"a":7,"b":2,"id":2,"operateur":"division","resultat":3.5}
```

#### Test 3 — `GET /operations`
```bash
curl -i "http://localhost:8080/RestWebApp/api/operations"
```
```http
HTTP/1.1 200 
Content-Type: application/json
Content-Length: 117

[{"a":8,"b":2,"id":1,"operateur":"somme","resultat":10.0},{"a":7,"b":2,"id":2,"operateur":"division","resultat":3.5}]
```

#### Test 4 — `GET /operations/2`
```bash
curl -i "http://localhost:8080/RestWebApp/api/operations/2"
```
```http
HTTP/1.1 200 
Content-Type: application/json
Content-Length: 58

{"a":7,"b":2,"id":2,"operateur":"division","resultat":3.5}
```

#### Test 5 — `GET /operations/99`
```bash
curl -i "http://localhost:8080/RestWebApp/api/operations/99"
```
```http
HTTP/1.1 404 
Content-Type: text/html;charset=utf-8
Content-Length: 714
```
*(Statut `404 Not Found`, aucun corps renvoyé par l'application — page HTML 404 par défaut de Tomcat).*

#### Test 6 — `POST /operations` (`{"operateur":"division","a":7,"b":0}`)
```bash
curl -i -X POST -H "Content-Type: application/json" -d "{\"operateur\":\"division\",\"a\":7,\"b\":0}" "http://localhost:8080/RestWebApp/api/operations"
```
```http
HTTP/1.1 400 
Content-Type: application/json
Content-Length: 30
Connection: close

{"erreur":"Calcul impossible"}
```

#### Test 7 — `POST /operations` (`{"operateur":"racine","a":9,"b":0}`)
```bash
curl -i -X POST -H "Content-Type: application/json" -d "{\"operateur\":\"racine\",\"a\":9,\"b\":0}" "http://localhost:8080/RestWebApp/api/operations"
```
```http
HTTP/1.1 400 
Content-Type: application/json
Content-Length: 30
Connection: close

{"erreur":"Calcul impossible"}
```

---

### Étape F.4 : Modification (`PUT /operations/{id}`)

#### Cas d'erreur vérifiés :
1. `PUT /operations/99` avec `{"operateur":"produit","a":8,"b":2}` → **`404 Not Found`** (identifiant inexistant)
2. `PUT /operations/1` avec `{"operateur":"division","a":8,"b":0}` → **`400 Bad Request`**, corps : `{"erreur":"Calcul impossible"}`

#### Test nominal — `PUT /operations/1` (`{"operateur":"produit","a":8,"b":2}`)
```bash
curl -i -X PUT -H "Content-Type: application/json" -d "{\"operateur\":\"produit\",\"a\":8,\"b\":2}" "http://localhost:8080/RestWebApp/api/operations/1"
```
```http
HTTP/1.1 200 
Content-Type: application/json
Content-Length: 58

{"a":8,"b":2,"id":1,"operateur":"produit","resultat":16.0}
```

#### Vérification — `GET /operations/1`
```bash
curl -i "http://localhost:8080/RestWebApp/api/operations/1"
```
```http
HTTP/1.1 200 
Content-Type: application/json
Content-Length: 58

{"a":8,"b":2,"id":1,"operateur":"produit","resultat":16.0}
```

---

### Étape F.5 : Suppression (`DELETE /operations/{id}`)

#### Test 1 — `DELETE /operations/1`
```bash
curl -i -X DELETE "http://localhost:8080/RestWebApp/api/operations/1"
```
```http
HTTP/1.1 204 
Date: Mon, 07 Dec 2026 20:50:52 GMT
```
*(Statut `204 No Content`, corps vide).*

#### Test 2 — `GET /operations/1`
```bash
curl -i "http://localhost:8080/RestWebApp/api/operations/1"
```
```http
HTTP/1.1 404 
Content-Type: text/html;charset=utf-8
Content-Length: 714
```
*(Statut `404 Not Found` : l'opération 1 a bien été supprimée).*

#### Test 3 — `DELETE /operations/1` (deuxième suppression)
```bash
curl -i -X DELETE "http://localhost:8080/RestWebApp/api/operations/1"
```
```http
HTTP/1.1 404 
Content-Type: text/html;charset=utf-8
Content-Length: 714
```
*(Statut `404 Not Found` : l'opération 1 n'existe plus).*

---

## 7. Questions de synthèse

### 1. Tableau récapitulatif des URI et codes de statut HTTP possibles

#### Famille 1 : Les calculs directs (`/calcul/...`)

| Verbe | URI | Rôle | Codes de statut HTTP possibles |
| --- | --- | --- | --- |
| `GET` | `/calcul/somme?a=2&b=3` | Retourne `a + b` | `200` (OK), `404` (paramètre non entier), `405` (verbe non supporté) |
| `GET` | `/calcul/soustraction?a=2&b=3` | Retourne `a - b` | `200` (OK), `404` (paramètre non entier), `405` (verbe non supporté) |
| `GET` | `/calcul/produit?a=2&b=3` | Retourne `a × b` | `200` (OK), `404` (paramètre non entier), `405` (verbe non supporté) |
| `GET` | `/calcul/division?a=6&b=3` | Retourne `a ÷ b` | `200` (OK), `400` (division par 0), `404` (paramètre non entier), `405` (verbe non supporté) |

*(Note : les endpoints JSON `/calcul/somme/detail` et `/calcul/division/detail` peuvent en plus renvoyer `406 Not Acceptable` si l'en-tête `Accept` du client n'est pas compatible avec `application/json`.)*

#### Famille 2 : L'historique des opérations (`/operations`)

| Verbe | URI | Rôle | Codes de statut HTTP possibles |
| --- | --- | --- | --- |
| `POST` | `/operations` | Crée une opération (calcul effectué et enregistré) | `201` (Created), `400` (calcul impossible : division par 0 ou opérateur invalide) |
| `GET` | `/operations` | Retourne toutes les opérations enregistrées | `200` (OK) |
| `GET` | `/operations/{id}` | Retourne l'opération numéro `id` | `200` (OK), `404` (opération introuvable) |
| `PUT` | `/operations/{id}` | Modifie l'opération numéro `id` | `200` (OK), `400` (calcul impossible), `404` (opération introuvable) |
| `DELETE` | `/operations/{id}` | Supprime l'opération numéro `id` | `204` (No Content), `404` (opération introuvable) |

---

### 2. Annotations JAX-RS utilisées dans ce TP et leur rôle

- **`@ApplicationPath`** : Définit le préfixe d'URI de base de l'application JAX-RS (ici `/api`) et active JAX-RS sans fichier `web.xml`.
- **`@Path`** : Associe une classe ressource ou une méthode à un chemin d'URI relatif.
- **`@GET`** : Indique que la méthode répond aux requêtes HTTP de type `GET`.
- **`@POST`** : Indique que la méthode répond aux requêtes HTTP de type `POST`.
- **`@PUT`** : Indique que la méthode répond aux requêtes HTTP de type `PUT`.
- **`@DELETE`** : Indique que la méthode répond aux requêtes HTTP de type `DELETE`.
- **`@Produces`** : Spécifie le format MIME (ex. `text/plain`, `application/json`) des données renvoyées dans la réponse HTTP.
- **`@Consumes`** : Spécifie le format MIME (ex. `application/json`) attendu dans le corps de la requête HTTP entrante.
- **`@QueryParam`** : Extrait un paramètre de la chaîne de requête (`?a=2`) et le convertit vers le paramètre de la méthode Java.
- **`@PathParam`** : Extrait une valeur variable directement depuis un segment du chemin de l'URI (`/{id}`).
- **`@Context`** : Injecte un objet contextuel JAX-RS (ici `UriInfo` pour construire l'URI `Location` de la ressource créée).

---

### 3. Différence entre JAX-RS et Jersey
**JAX-RS** (*Jakarta RESTful Web Services*) est une **spécification standard** (définissant les annotations et interfaces dans le paquetage `jakarta.ws.rs.*`), tandis que **Jersey** est l'**implémentation concrète** (de référence) qui exécute cette spécification à l'exécution : il analyse les annotations, route les requêtes HTTP reçues par Tomcat vers les méthodes Java correspondantes et gère la sérialisation/désérialisation JSON.

---

### 4. Rôle de Tomcat et pourquoi le projet produit un `.war` plutôt qu'un `.jar` exécutable
**Apache Tomcat** est un **conteneur de servlets** (serveur web Java) : il écoute les connexions HTTP sur le port `8080`, gère les threads et exécute les applications web conformes à la spécification Jakarta Servlet (dont le `ServletContainer` de Jersey). Le projet produit un fichier **`.war`** (*Web Application Archive*) parce que l'application ne contient pas de serveur web intégré ni de méthode `main()` : elle doit être empaquetée comme archive web standard pour être déployée dans un serveur externe tel que Tomcat, contrairement à un `.jar` exécutable autonome (comme avec Spring Boot qui embarque Tomcat).

---

### 5. Principe *stateless* vs conservation de la liste des opérations
Le principe ***stateless*** (sans état) signifie que le serveur ne doit conserver **aucun état de session propre au client** entre deux requêtes (chaque requête doit être autonome et contenir toutes les informations nécessaires pour être comprise). En revanche, la liste `OPERATIONS` stocke l'**état des ressources métier** partagées de l'application (qui seraient normalement enregistrées en base de données) et non un contexte de session utilisateur : cela respecte donc pleinement l'architecture REST.

---

### 6. Comparaison de la répétition de `POST /operations` et `PUT /operations/1`
- **Envoyer deux fois la même requête `POST /operations`** crée **deux ressources différentes** avec deux identifiants distincts (`id=1`, puis `id=2`), ce qui modifie l'état du serveur à chaque envoi (`POST` n'est **pas idempotent**).
- **Envoyer deux fois la même requête `PUT /operations/1`** remplace à chaque fois la ressource d'identifiant `1` par le même contenu : après la seconde requête, l'état du serveur est strictement identique à celui obtenu après la première (`PUT` est **idempotent**).
