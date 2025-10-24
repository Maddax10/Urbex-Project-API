# Urbex Project API

API Express + better-sqlite3 (ESM) pour scénarios, missions, users, progress, amis.

---

## 🚀 Installation

- Prérequis

  - Node.js LTS
  - SQLite 3 (JSON1 inclus dans les versions récentes)

- Démarrer
  ```bash
  npm i
  npm start
  ```
  Le serveur démarre sur PORT (voir Variables d’environnement).

---

## ⚙️ Variables d’environnement

- `DB_PATH` – chemin du fichier SQLite (défaut: db/bdd.db)
- `DB_VERBOSE` – log SQL si défini
- `PORT` – port HTTP (défaut: 3000)

---

## 🗄️ Base de données

- Fichier DB: `db/bdd.db` (ignoré par git)
- Connexion: `db/index.js` (better-sqlite3 partagé)
- Schéma: `db/schema.sql` (source d’autorité)

- Foreign keys

  - Doit être activé dans l’API:

  ```js
  // db/index.js
  // db.pragma('foreign_keys = ON');
  ```

  - Recommandé: ON DELETE CASCADE pour les données “enfant” d’un scénario (missions, blocks, progress, deps, liaison scénario→communes). Éviter la cascade pour `users` et `communes` (SET NULL / RESTRICT).

- Vue JSON (full scénario)

  - Vue: `v_scenarios_full_json` (JSON1 requis)
  - Contenu: infos scénario, creator, communes, intro/outro blocks, missions (avec blocks + prerequisites)
  - Important: SQLite renvoie du JSON en TEXT → il faut `JSON.parse(...)` côté API avant de répondre.

- Commandes utiles (Windows PowerShell)

  ```powershell
  # Vérifier la vue
  sqlite3 .\db\bdd.db "SELECT sql FROM sqlite_master WHERE type='view' AND name='v_scenarios_full_json';"

  # Activer l'affichage JSON
  sqlite3 -cmd ".mode json" -cmd ".headers on" .\db\bdd.db "SELECT * FROM v_scenarios_full_json LIMIT 1;"

  # Foreign keys activées ?
  sqlite3 .\db\bdd.db "PRAGMA foreign_keys;"
  ```

---

## 🧭 Routes (aperçu)

- Scénarios

  - `GET /scenarios` – liste
  - `GET /scenarios/:id` – détail
  - `GET /scenarios/:id/full` – détail complet (assemblé côté API)
  - `GET /scenarios/:id/fullVue` – via la vue JSON (parser les champs JSON)
  - `POST /scenarios` – création (auth)
  - `PUT /scenarios/:id` – maj (auth, RBAC)
  - `DELETE /scenarios/:id` – suppression (auth, RBAC, cascade recommandée)

- Missions

  - `POST /scenarios/:id/missions` – ajouter à un scénario (auth)
  - `GET /missions/:id` – détail
  - `GET /scenarios/:id/missions` – missions d’un scénario
  - `PUT /missions/:id` – maj (auth)
  - `PUT /scenarios/:id/missions/reorder` – réordonner (auth)
  - `DELETE /missions/:id` – suppression (auth)

- Players & Friends

  - `GET /players` – liste
  - `GET /players/:id` – détail
  - `GET /me/player` – profil (auth)
  - `PUT /me/player` – maj profil (auth)
  - `GET /me/friends` – mes amis (auth)
  - `GET /friends/:nickname` – chercher par pseudo
  - `POST /friends/add` – créer un lien d’amitié (body: deux IDs, ordre normalisé id1 < id2)
  - `DELETE /friends/delete` – supprimer un lien d’amitié

- Communes
  - `GET /scenarios/communes` – pins/communes liées aux scénarios (filtre `published=1|true` supporté)

---

## 🔐 RBAC (rôles & permissions)

- Fichier: `middleware/rbac.js`
- Règles:
  - `isAdmin(userId)` – admin total
  - `canEditScenario(userId, scenarioId)` – admin ou créateur
  - `canEditMission(userId, missionId)` – selon le scénario parent
  - `canEditBlock(userId, blockId)` – selon owner_type (mission/scenario)

Utilisé par les routes PUT/DELETE pour sécuriser les modifications.

---

## 🧩 Vue JSON: consommation côté API

- Les champs `creator`, `communes`, `intro_blocks`, `missions`, `outro_blocks` sont renvoyés par SQLite en TEXT.  
  Il faut `JSON.parse(...)` avant d’envoyer au client (et parser aussi les sous-tableaux si besoin).

- Exemple minimal (Node + better-sqlite3):
  ```js
  const row = db.prepare('SELECT * FROM v_scenarios_full_json WHERE _id_scenario = ?').get(id);
  const out = {
  	...row,
  	creator: JSON.parse(row.creator),
  	communes: JSON.parse(row.communes),
  	intro_blocks: JSON.parse(row.intro_blocks),
  	missions: JSON.parse(row.missions),
  	outro_blocks: JSON.parse(row.outro_blocks),
  };
  ```

---

## 🧪 Exemples rapides (HTTP)

- Récupérer un scénario complet (vue JSON)

  ```bash
  curl http://localhost:3000/scenarios/201/fullVue
  ```

- Ajouter une mission à un scénario

  ```bash
  curl -X POST http://localhost:3000/scenarios/201/missions \
    -H "Content-Type: application/json" \
    -d '{
      "title_mission":"Nouvelle mission",
      "latitude":50.1,
      "longitude":4.2,
      "riddle_text":"Énigme...",
      "answer_word":"réponse",
      "position_mission":3
    }'
  ```

- Supprimer un scénario (cascade)
  ```bash
  curl -X DELETE http://localhost:3000/scenarios/201
  ```

---

## 🧰 Développement

- Reset schéma puis seed
  ```bash
  npm run db:reset
  npm run seed:fresh
  ```
- Seed incrémental
  ```bash
  npm run seed
  ```
- Options seed (exemples)
  ```bash
  node scripts/seed.js --with-communes --publish=5 --media --verbose
  ```

---

## 🐞 Dépannage

- JSON “double encodé” via la vue

  - Recréer la vue sans `json()` autour des `json_object(...)`
  - Parser côté API (et re‑parser les éléments des tableaux si ce sont des chaînes)

- La suppression ne supprime pas les enfants

  - Vérifier `PRAGMA foreign_keys = ON` côté API
  - Vérifier les FK `ON DELETE CASCADE` dans les tables enfants

- Erreur “row.map is not a function”
  - `.get()` renvoie un objet, pas un tableau. Utiliser `.all()` si tu attends plusieurs lignes.

---
