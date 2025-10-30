# TP 8 — Spring @RestController

Ce dépôt contient une implémentation simple d’un service REST Spring Boot pour gérer des comptes bancaires (CRUD), avec base H2 en mémoire, documentation Swagger/OpenAPI et réponses JSON/XML.

## Démarrage rapide
- Java 17+ et Maven requis
- Lancer l’application:
  - IDE: exécuter la classe `ma.rest.spring.Application`
  - CLI: `mvn spring-boot:run`
- Application: http://localhost:8082
- Swagger UI: http://localhost:8082/swagger-ui/index.html
- H2 Console: http://localhost:8082/h2-console (JDBC URL: `jdbc:h2:mem:banque`, user: `sa`, mdp vide)

## Endpoints principaux
- GET `/banque/comptes` — lister tous les comptes
- GET `/banque/comptes/{id}` — récupérer un compte par id
- POST `/banque/comptes` — créer un compte
- PUT `/banque/comptes/{id}` — mettre à jour un compte
- DELETE `/banque/comptes/{id}` — supprimer un compte

Les réponses supportent JSON et XML selon l’en-tête `Accept`.

---

## Étapes du TP et captures

### 1. Création du projet avec Spring Initializr
Projet Spring Boot Web + Spring Data JPA + H2 + Springdoc OpenAPI.

### 2. Configuration de la base de données H2
Connexion à la console H2 et vérification du schéma.

![H2 Console - Login](screens/2025-10-30_22h03_28.png)

![H2 Console - Requête SQL](screens/2025-10-30_22h05_12.png)

### 3. Définition de l’entité JPA
`Compte` avec `id`, `solde`, `dateCreation`, `type` (enum `TypeCompte`).

### 4. Définition de l’énumération `TypeCompte`
Valeurs: `COURANT`, `EPARGNE`.

### 5. Création du dépôt JPA (Repository)
`CompteRepository` étend `JpaRepository`.

### 6. Initialisation des données
Données insérées au démarrage dans `Application` (runner) pour tests rapides.

### 7. Configuration du Service REST avec `@RestController`
CRUD exposé sous `/banque/comptes`. Démarrage réussi ci‑dessous.

![Application démarrée (IDE + logs)](screens/2025-10-30_22h11_27.png)

### 8. Intégration de Swagger dans le projet Spring Boot
Exploration des endpoints via Swagger UI.

![Swagger UI - Sommaire des endpoints](screens/2025-10-30_22h12_01.png)

![Swagger UI - GET by Id](screens/2025-10-30_22h13_11.png)

![Swagger UI - GET all](screens/2025-10-30_22h13_52.png)

### 9. Configuration pour supporter JSON et XML
Les exemples ci‑dessous montrent l’alternance via l’en‑tête `Accept`.

- Postman GET all — JSON

![Postman GET all (JSON)](screens/2025-10-30_23h03_41.png)

- Postman GET all — XML

![Postman GET all (XML)](screens/2025-10-30_23h04_08.png)

### 10. Lancement de l’application
Vérification des endpoints en lecture/écriture.

### 11. Tests avec Postman, Curl ou SoapUI

- XML de la collection précédente (JAX‑RS/Jersey) montrant la compatibilité côté client

![Postman GET all (collection précédente, XML)](screens/2025-10-30_16h21_32.png)

- POST créer un compte — JSON

![Postman POST create (JSON)](screens/2025-10-30_23h06_10.png)

- POST créer un compte — XML

![Postman POST create (XML)](screens/2025-10-30_23h06_10.png)

- PUT mettre à jour — JSON

![Postman PUT update (JSON)](screens/2025-10-30_23h07_24.png)

- PUT mettre à jour — XML

![Postman PUT update (XML)](screens/2025-10-30_23h08_54.png)

- DELETE supprimer — requête

![Postman DELETE](screens/2025-10-30_23h10_19.png)

- SoapUI — réponse XML

![SoapUI GET (XML)](screens/2025-10-30_23h11_05.png)

- SoapUI — réponse JSON

![SoapUI GET (JSON)](screens/2025-10-30_23h13_26.png)

- SoapUI — vérification additionnelle

![SoapUI - autre vue](screens/2025-10-30_23h13_43.png)

---

## Notes
- Le port 8082 est configuré dans `application.properties`.
- Swagger UI provient du starter `springdoc-openapi-starter-webmvc-ui`.
- Pour forcer le format de réponse, régler l’en‑tête `Accept: application/json` ou `application/xml` dans vos clients (Postman, Curl, SoapUI).

