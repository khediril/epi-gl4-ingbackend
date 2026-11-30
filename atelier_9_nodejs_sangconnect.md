# Atelier 9 — Tests automatisés d'une API Node.js avec Vitest et Supertest

**Module :** Ingénierie Backend
**Projet fil rouge :** SangConnect — API de gestion des dons de sang
**Durée :** 3 heures
**Technologies :** Node.js, Express.js, Prisma, MySQL, Vitest, Supertest
**Prérequis :** Ateliers 1 à 9
**Niveau :** 4ème année cycle ingénieur

---

# 1. Introduction

Depuis le premier atelier, nous avons progressivement construit l'API REST **SangConnect**.

Nous avons notamment appris à :

* construire une architecture en couches : Route, Controller, Service, Repository ;
* valider les données avec **Zod** ;
* persister les données avec **Prisma et MySQL** ;
* gérer les relations entre entités ;
* mettre en place l'authentification avec **JWT** ;
* gérer les rôles et les autorisations ;
* renforcer la sécurité de l'API.

Notre API permet maintenant de gérer :

```text
/api/donors
/api/users
/api/auth
/api/centers
/api/donations
```

Cependant, un problème important apparaît.

Que se passe-t-il si une modification du code introduit une régression dans une fonctionnalité déjà fonctionnelle ?

Jusqu'à présent, nous avons testé l'API **manuellement**, avec Postman ou cURL.

Cette approche présente plusieurs limites :

* elle est lente ;
* elle est répétitive ;
* elle est sujette aux oublis ;
* elle ne permet pas de détecter rapidement une régression.

Nous devons donc mettre en place un mécanisme permettant de **vérifier automatiquement le comportement de l'API** après chaque modification du code.

Dans cet atelier, nous allons introduire **Vitest** pour les tests unitaires et **Supertest** pour les tests d'intégration.

---

# 2. Objectifs de l'atelier

À la fin de cet atelier, l'étudiant devra être capable de :

* expliquer pourquoi les tests automatisés sont nécessaires ;
* distinguer tests unitaires et tests d'intégration ;
* installer et configurer Vitest ;
* installer et utiliser Supertest ;
* séparer `app.js` et `server.js` ;
* écrire un test unitaire ;
* écrire un test d'intégration ;
* tester les validations Zod ;
* tester les réponses HTTP (200, 400, 404) ;
* configurer une base de données dédiée aux tests ;
* nettoyer les données entre les tests ;
* tester l'authentification JWT ;
* mesurer la couverture du code.

L'architecture finale sera :

```text
Client HTTP
     │
     ▼
   Route
     │
     ▼
 Validation
     │
     ▼
 Controller
     │
     ▼
  Service
     │
     ▼
 Repository
     │
     ▼
 Données
```

Les tests viendront se brancher à plusieurs niveaux :

```text
Tests unitaires      → fonctions / services
Tests d'intégration  → routes HTTP complètes
```

---

# 3. Préparation : reprendre le projet de l'Atelier 9

Nous allons continuer directement avec le projet développé précédemment.

Placez-vous dans le dossier :

```bash
cd sangconnect
```

Vérifiez que le projet contient notamment :

```text
sangconnect/
├── package.json
├── package-lock.json
├── prisma/
└── src/
    ├── server.js
    ├── routes/
    ├── controllers/
    ├── services/
    ├── repositories/
    ├── middlewares/
    └── validators/
```

---

# 4. Pourquoi automatiser les tests ?

Avant d'ajouter des tests, il est utile de distinguer deux grandes familles.

## Tests unitaires

Un test unitaire vérifie le comportement d'une fonction **isolée**.

Par exemple :

```javascript
isAdult(18)   → true
isAdult(16)   → false
```

Ce test ne dépend :

* ni du serveur HTTP ;
* ni de la base de données ;
* ni du réseau.

## Tests d'intégration

Un test d'intégration vérifie le comportement d'un **ensemble de composants qui collaborent**.

Par exemple :

```text
Requête HTTP
   ↓
Route
   ↓
Middleware
   ↓
Controller
   ↓
Service
   ↓
Base de données
   ↓
Réponse HTTP
```

Ce type de test garantit que le câblage entre les couches fonctionne.

Les deux familles sont complémentaires.

---

# 5. Installation de Vitest et Supertest

Dans le terminal :

```bash
npm install --save-dev vitest supertest
```

Si le projet utilise TypeScript :

```bash
npm install --save-dev @types/supertest
```

Vérifiez :

```bash
npm list vitest
npm list supertest
```

### À retenir

Ces outils sont installés avec `--save-dev` car ils ne sont utiles qu'en développement, pas en production.

---

# 6. Configuration des scripts

Ajoutez les scripts suivants dans `package.json` :

```json
{
  "scripts": {
    "dev": "node src/server.js",
    "start": "node src/server.js",
    "test": "vitest",
    "test:run": "vitest run",
    "test:coverage": "vitest run --coverage"
  }
}
```

Si votre projet possède déjà des scripts, conservez-les et ajoutez uniquement les scripts de test.

---

# 7. Configurer Vitest

Créez à la racine du projet :

```text
vitest.config.js
```

Ajoutez :

```javascript
import { defineConfig } from "vitest/config";

export default defineConfig({
    test: {
        environment: "node",
        include: ["tests/**/*.test.js"],
        testTimeout: 10000,
        hookTimeout: 10000,
        fileParallelism: false
    }
});
```

## Comprendre la configuration

* `environment` indique qu'il s'agit d'un environnement Node.js (et non navigateur).
* `include` indique quels fichiers seront considérés comme tests.
* `testTimeout` limite la durée maximale d'un test.
* `fileParallelism` désactive l'exécution parallèle des fichiers, ce qui évite les conflits sur la base de données.

Créez ensuite l'arborescence suivante :

```text
sangconnect/
│
├── src/
│   ├── controllers/
│   ├── services/
│   ├── repositories/
│   ├── routes/
│   ├── middlewares/
│   ├── app.js
│   └── server.js
│
├── tests/
│   ├── unit/
│   ├── integration/
│   └── helpers/
│
├── prisma/
├── vitest.config.js
└── package.json
```

---

# 8. Séparer l'application du serveur HTTP

Dans les ateliers précédents, le fichier `server.js` contient à la fois :

* la création de l'application Express ;
* le démarrage du serveur avec `listen()`.

Cette organisation ne convient pas aux tests d'intégration.

## Problème

Si les tests importent `server.js`, ils démarrent un serveur réel sur un port réseau.

Cela pose plusieurs problèmes :

* conflits de port entre les exécutions ;
* arrêt du serveur nécessaire en fin de test ;
* démarrage plus lent ;
* état global partagé.

## Solution

Nous allons séparer :

* `app.js` : configure Express et exporte l'application ;
* `server.js` : démarre le serveur.

## Créer `src/app.js`

Déplacez la création et la configuration d'Express dans :

```text
src/app.js
```

Ajoutez :

```javascript
import express from "express";

// Importer ici les middlewares et les routes
// déjà présents dans votre projet.

const app = express();

app.use(express.json());

// Exemple :
// app.use("/api/donors", donorRoutes);
// app.use("/api/users", userRoutes);

export default app;
```

## Modifier `src/server.js`

Le fichier `server.js` devient :

```javascript
import app from "./app.js";

const PORT = process.env.PORT || 3000;

app.listen(PORT, () => {
    console.log(`Serveur démarré sur le port ${PORT}`);
});
```

Nous avons désormais :

```text
src/app.js       → configure Express (importable)
src/server.js    → démarre le serveur (exécution réelle)
```

Adaptez les imports de routes et de middlewares à l'architecture réelle de SangConnect.

### À retenir

* `app.js` configure l'application Express.
* `server.js` démarre réellement le serveur.
* Les tests importent directement `app.js`, sans ouvrir un port réseau.

---

# 9. Premier test unitaire

Un test unitaire vérifie le comportement d'une fonction indépendamment du serveur HTTP et de la base de données.

Créons une fonction utilitaire simple pour illustrer la démarche.

Créez :

```text
src/utils/age.js
```

Ajoutez :

```javascript
export function isAdult(age) {
    return age >= 18;
}
```

Créez maintenant un fichier de test :

```text
tests/unit/age.test.js
```

Ajoutez :

```javascript
import { describe, it, expect } from "vitest";
import { isAdult } from "../../src/utils/age.js";

describe("Fonction isAdult", () => {

    it("doit retourner true pour un âge de 18 ans", () => {
        expect(isAdult(18)).toBe(true);
    });

    it("doit retourner true pour un âge supérieur à 18", () => {
        expect(isAdult(25)).toBe(true);
    });

    it("doit retourner false pour un âge inférieur à 18", () => {
        expect(isAdult(16)).toBe(false);
    });

});
```

Exécutez les tests :

```bash
npm test
```

Pour lancer les tests une seule fois (et sortir) :

```bash
npm run test:run
```

---

# 10. Comprendre la structure d'un test Vitest

Un test Vitest s'articule autour de trois éléments principaux.

## `describe()`

Regroupe plusieurs tests liés à un même sujet.

```javascript
describe("Fonction isAdult", () => { ... });
```

## `it()` (ou `test()`)

Définit un cas de test individuel.

```javascript
it("doit retourner true pour un âge de 18 ans", () => { ... });
```

## `expect()`

Vérifie le résultat obtenu.

```javascript
expect(isAdult(18)).toBe(true);
```

Quelques fonctions utiles :

| Fonction | Rôle |
|---|---|
| `toBe()` | Comparer une valeur primitive |
| `toEqual()` | Comparer des objets ou tableaux |
| `toHaveProperty()` | Vérifier la présence d'une propriété |
| `toThrow()` | Vérifier qu'une fonction déclenche une erreur |
| `toContain()` | Vérifier la présence dans un tableau ou une chaîne |

Documentation : https://vitest.dev/api/

---

# 11. Introduction à Supertest

Supertest permet d'envoyer des requêtes à une application Express **sans ouvrir de port réseau**.

Il fonctionne directement avec l'objet `app` exporté.

Le traitement devient :

```text
Test
 │
 ▼
Supertest
 │
 ▼
app (Express)
 │
 ▼
Route → ... → Réponse
```

Nous pouvons ainsi tester un endpoint complet en quelques lignes.

---

# 12. Créer un premier test d'intégration

On suppose que l'API possède une route :

```text
GET /api/donors
```

Créons un test.

Créez :

```text
tests/integration/donors.test.js
```

Ajoutez :

```javascript
import { describe, it, expect } from "vitest";
import request from "supertest";

import app from "../../src/app.js";

describe("API Donors", () => {

    it("GET /api/donors doit retourner une liste de donneurs", async () => {

        const response = await request(app)
            .get("/api/donors");

        expect(response.status).toBe(200);

        expect(response.headers["content-type"])
            .toMatch(/application\/json/);

        expect(Array.isArray(response.body)).toBe(true);

    });

});
```

## Comprendre le test

* `request(app)` crée une requête interne à l'application.
* `.get("/api/donors")` envoie la requête.
* `await` attend la réponse.
* `response.status` contient le code HTTP retourné.
* `response.body` contient le corps décodé automatiquement.

**Attention :** adaptez le chemin et la structure de la réponse à votre véritable API.

Si votre contrôleur retourne `{ data: [...] }`, vérifiez alors :

```javascript
expect(Array.isArray(response.body.data)).toBe(true);
```

---

# 13. Tester les validations Zod

Une API ne doit pas uniquement fonctionner lorsque les données sont correctes.

Elle doit aussi **rejeter les requêtes invalides**.

Dans l'Atelier 4, nous avons mis en place une validation Zod.

Il est maintenant indispensable de la tester.

On suppose que la route suivante existe :

```text
POST /api/donors
```

Et que la création exige :

* un nom valide ;
* un email valide.

Ajoutez dans `tests/integration/donors.test.js` :

```javascript
it("doit rejeter un donneur avec des données invalides", async () => {

    const response = await request(app)
        .post("/api/donors")
        .send({
            name: "",
            email: "adresse-invalide"
        });

    expect(response.status).toBe(400);

    expect(response.body).toHaveProperty("message");

});
```

Le nom de la propriété `message` doit correspondre au format retourné par votre middleware de validation.

---

# 14. Tester une ressource inexistante

Un endpoint GET par identifiant doit retourner **404** lorsque la ressource n'existe pas.

Ajoutez :

```javascript
it("doit retourner 404 pour un donneur inexistant", async () => {

    const response = await request(app)
        .get("/api/donors/999999");

    expect(response.status).toBe(404);

});
```

Ce test suppose que cet identifiant n'existe pas dans la base de test.

### À retenir

Tester un identifiant inexistant permet de vérifier que le middleware de gestion d'erreurs retourne bien le bon code HTTP et le bon message, et non une erreur `500` générique.

---

# 15. Préparer une base de données de test

Les tests d'intégration **modifient les données**.

Il est donc indispensable de ne jamais utiliser la base de production.

## Créer une base dédiée

Créez une base MySQL dédiée :

```text
sangconnect_test
```

Puis créez un fichier :

```text
.env.test
```

Ajoutez :

```env
DATABASE_URL="mysql://root:password@localhost:3306/sangconnect_test"

JWT_SECRET="secret-de-test-uniquement"
NODE_ENV="test"
```

Appliquez les migrations Prisma sur cette base :

```bash
npx prisma migrate deploy
```

La commande doit être exécutée avec la variable `DATABASE_URL` pointant vers la base de test.

### À retenir

Ne placez jamais les identifiants de production dans un fichier de test.

---

# 16. Nettoyer les données entre les tests

Un test d'intégration peut créer des donneurs, des centres, des dons...

Si ces données restent d'un test à l'autre, les tests deviennent :

* imprévisibles ;
* dépendants de l'ordre d'exécution ;
* difficiles à déboguer.

Il faut donc **nettoyer** entre les tests.

Créez :

```text
tests/helpers/database.js
```

Ajoutez :

```javascript
import { PrismaClient } from "@prisma/client";

export const prisma = new PrismaClient();

export async function cleanDatabase() {

    // Adapter les modèles à votre schéma Prisma.
    // Supprimer d'abord les entités dépendantes,
    // puis les entités référencées.

    // Exemple :
    // await prisma.donation.deleteMany();
    // await prisma.donor.deleteMany();
    // await prisma.user.deleteMany();

}
```

Dans un fichier de test :

```javascript
import { beforeEach, afterAll } from "vitest";
import { prisma, cleanDatabase } from "../helpers/database.js";

beforeEach(async () => {
    await cleanDatabase();
});

afterAll(async () => {
    await prisma.$disconnect();
});
```

## Comprendre les hooks

* `beforeEach()` s'exécute avant chaque test.
* `afterEach()` s'exécute après chaque test.
* `beforeAll()` s'exécute une seule fois avant tous les tests.
* `afterAll()` s'exécute une seule fois après tous les tests.

L'ordre de suppression doit respecter les contraintes de clés étrangères.

---

# 17. Tester l'authentification JWT

Dans les ateliers précédents, nous avons mis en place l'authentification JWT.

Il est indispensable de vérifier ce mécanisme automatiquement.

On suppose qu'une route permet de consulter le profil de l'utilisateur connecté :

```text
GET /api/users/me
```

## Refuser une requête sans token

Ajoutez :

```javascript
it("doit refuser l'accès sans token", async () => {

    const response = await request(app)
        .get("/api/users/me");

    expect([401, 403]).toContain(response.status);

});
```

## Refuser un token invalide

Ajoutez :

```javascript
it("doit refuser un token invalide", async () => {

    const response = await request(app)
        .get("/api/users/me")
        .set("Authorization", "Bearer faux-token");

    expect([401, 403]).toContain(response.status);

});
```

Utilisez le code HTTP exact retenu dans votre middleware d'authentification.

---

# 18. Générer des tokens pour les tests

Pour tester les routes protégées avec un token **valide**, il faut générer un token avec les mêmes mécanismes que l'application.

Créez :

```text
tests/helpers/tokens.js
```

Ajoutez :

```javascript
import jwt from "jsonwebtoken";

export function generateToken(user) {

    return jwt.sign(
        {
            id: user.id,
            role: user.role
        },
        process.env.JWT_SECRET,
        { expiresIn: "1h" }
    );

}
```

Adaptez le payload (`id`, `role`, etc.) au format réellement utilisé par votre middleware d'authentification.

## Exemple d'utilisation

```javascript
import { generateToken } from "../helpers/tokens.js";

it("doit autoriser un administrateur", async () => {

    const token = generateToken({
        id: 1,
        role: "ADMIN"
    });

    const response = await request(app)
        .get("/api/admin/users")
        .set("Authorization", `Bearer ${token}`);

    expect(response.status).toBe(200);

});
```

---

# 19. Tester les rôles et les autorisations

Dans SangConnect, les utilisateurs possèdent différents rôles :

* `ADMIN` ;
* `AGENT_CENTRE` ;
* éventuellement d'autres rôles selon votre implémentation.

On suppose que seule une personne ayant le rôle `ADMIN` peut accéder à :

```text
GET /api/admin/users
```

## Refuser un agent non administrateur

Ajoutez :

```javascript
it("doit refuser l'accès à un agent non administrateur", async () => {

    const token = generateToken({
        id: 2,
        role: "AGENT_CENTRE"
    });

    const response = await request(app)
        .get("/api/admin/users")
        .set("Authorization", `Bearer ${token}`);

    expect(response.status).toBe(403);

});
```

## Autoriser un administrateur

Ajoutez :

```javascript
it("doit autoriser l'accès à un administrateur", async () => {

    const token = generateToken({
        id: 1,
        role: "ADMIN"
    });

    const response = await request(app)
        .get("/api/admin/users")
        .set("Authorization", `Bearer ${token}`);

    expect(response.status).toBe(200);

});
```

### À retenir

Il faut tester à la fois :

* les accès **autorisés** ;
* les accès **refusés**.

Un test qui ne vérifie que le cas nominal ne garantit pas que l'autorisation fonctionne réellement.

---

# 20. Organiser une suite de tests

Une suite de tests doit être organisée pour faciliter la maintenance.

L'organisation proposée est :

```text
tests/
│
├── unit/
│   ├── age.test.js
│   ├── donor.service.test.js
│   └── user.service.test.js
│
├── integration/
│   ├── donors.test.js
│   ├── users.test.js
│   ├── auth.test.js
│   └── admin.test.js
│
└── helpers/
    ├── database.js
    ├── fixtures.js
    └── tokens.js
```

L'essentiel est de séparer :

* les tests unitaires (fonctions, services) ;
* les tests d'intégration (routes HTTP) ;
* les helpers (utilitaires partagés).

---

# 21. Lancer l'ensemble de la suite

Pour lancer les tests en mode interactif :

```bash
npm test
```

Pour lancer les tests une seule fois :

```bash
npm run test:run
```

Si un test échoue, identifiez :

* la requête envoyée ;
* la réponse attendue ;
* la réponse obtenue.

Corrigez, puis relancez.

---

# 22. Mesurer la couverture du code

La couverture indique quelles parties du code sont exécutées pendant les tests.

Installez le fournisseur de couverture :

```bash
npm install --save-dev @vitest/coverage-v8
```

Puis lancez :

```bash
npm run test:coverage
```

Vitest produit un rapport indiquant :

* le pourcentage de lignes exécutées ;
* le pourcentage de fonctions exécutées ;
* le pourcentage de branches exécutées ;
* les fichiers insuffisamment testés.

### À retenir

Une couverture de 100 % ne garantit pas l'absence de bugs. Elle indique seulement que tout le code a été **exécuté** au moins une fois, pas qu'il a été testé correctement.

---

# 23. Synthèse des concepts

Dans cet atelier, nous avons ajouté plusieurs concepts importants à notre projet.

## Vitest

Framework de tests unitaires et d'intégration.

```javascript
describe(...)
it(...)
expect(...)
```

---

## Supertest

Envoie des requêtes HTTP à une application Express sans ouvrir de port réseau.

```javascript
await request(app).get("/api/donors");
```

---

## `describe()` / `it()` / `expect()`

Structure de base d'un test :

* regrouper ;
* décrire un cas ;
* vérifier une attente.

---

## `beforeEach()` / `afterAll()`

Permettent d'exécuter du code avant ou après les tests.

---

## `app.js` / `server.js`

Séparation indispensable pour tester sans démarrer un serveur réel.

---

## Base de données de test

Base isolée, dédiée aux tests, nettoyée entre les exécutions.

---

## JWT dans les tests

Génération de tokens valides, invalides, ou avec des rôles différents.

---

# 24. Architecture finale de l'Atelier 10

L'application SangConnect possède maintenant une architecture encore plus complète :

```text
sangconnect/
│
├── package.json
├── package-lock.json
├── vitest.config.js
├── .env.test
│
├── prisma/
│   └── schema.prisma
│
├── src/
│   ├── app.js
│   ├── server.js
│   ├── routes/
│   ├── controllers/
│   ├── services/
│   ├── repositories/
│   ├── validators/
│   └── middlewares/
│
└── tests/
    ├── unit/
    ├── integration/
    └── helpers/
```

Le flux d'une requête reste inchangé :

```text
Client
  │
  ▼
Express
  │
  ▼
Route
  │
  ▼
Validation
  │
  ▼
Controller
  │
  ▼
Service
  │
  ▼
Repository
  │
  ▼
MySQL
```

Et les tests viennent s'ajouter :

```text
Tests unitaires       → Service / fonction
Tests d'intégration   → app.js → route → ... → base
```

---

# 25. Comparaison Atelier 9 → Atelier 10

## Atelier 9

Nous avions :

```text
Client
   ↓
Route
   ↓
Validation
   ↓
Controller
   ↓
Service
   ↓
Repository
   ↓
MySQL
```

Les vérifications étaient faites manuellement avec Postman ou cURL.

---

## Atelier 10

Nous avons ajouté :

```text
Tests automatisés
   │
   ├── unitaires  → fonctions / services
   └── intégration → routes HTTP
```

Chaque modification du code peut maintenant être vérifiée en quelques secondes.

L'architecture devient plus robuste et plus fiable.

---

# 26. Préparation de l'Atelier 11

Jusqu'à présent, l'API est testée localement, à la main ou via des tests automatisés.

Mais une fois déployée en production, comment garantir :

* la disponibilité ;
* la performance ;
* la sécurité ;
* la surveillance des erreurs ?

Dans l'Atelier 11, nous aborderons :

* le déploiement de l'API ;
* la conteneurisation avec Docker ;
* la gestion des variables d'environnement ;
* la journalisation ;
* le monitoring.

Les tests que nous venons d'écrire seront alors un atout majeur pour valider chaque déploiement.

---

# 27. Documentation officielle

- Vitest — Guide : https://vitest.dev/guide/
- Vitest — API : https://vitest.dev/api/
- Supertest — Documentation et exemples : https://github.com/ladjs/supertest
- Express — Tests d'applications : https://expressjs.com/
- Prisma — Tests et intégration : https://www.prisma.io/docs/orm/prisma-client/testing

---

**Bilan de l'atelier**

Vous avez appris à automatiser les tests d'une API Node.js avec Vitest et Supertest.

Vous êtes désormais capables de vérifier le comportement des fonctions métier, des endpoints HTTP, des validations, de l'authentification et des autorisations.

Cette étape permet de faire évoluer SangConnect avec davantage de confiance, en détectant rapidement les régressions introduites par les nouvelles fonctionnalités.
