# Structure de la base de données : The News

## Tables

### 1. users
- id : INTEGER PRIMARY KEY AUTOINCREMENT
- name : TEXT

Les utilisateurs peuvent poster des liens et commenter.

---

### 2. links
- id : INTEGER PRIMARY KEY AUTOINCREMENT
- user_id : INTEGER (clé étrangère vers users)
- url : TEXT
- title : TEXT

Un lien est posté par un utilisateur.

---

### 3. comments
- id : INTEGER PRIMARY KEY AUTOINCREMENT
- user_id : INTEGER (clé étrangère vers users)
- link_id : INTEGER (clé étrangère vers links, optionnel)
- parent_comment_id : INTEGER (clé étrangère vers comments, optionnel)
- content : TEXT

Chaque commentaire est soit :
- lié à un lien (commentaire principal), **ou**
- lié à un autre commentaire (commentaire de commentaire)

⚠️ Pour éviter les niveaux infinis, on ne permet **qu'un seul niveau de parent_comment_id** (pas de chaîne infinie).

