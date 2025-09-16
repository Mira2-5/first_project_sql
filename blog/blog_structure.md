# Structure de la base de données : Blog

## Tables

### 1. users
- id : INTEGER PRIMARY KEY AUTOINCREMENT
- name : TEXT

Chaque utilisateur a un nom. Il peut écrire plusieurs articles.

---

### 2. articles
- id : INTEGER PRIMARY KEY AUTOINCREMENT
- user_id : INTEGER (clé étrangère vers users)
- title : TEXT
- content : TEXT

Chaque article appartient à un utilisateur.

---

### 3. categories
- id : INTEGER PRIMARY KEY AUTOINCREMENT
- title : TEXT

Chaque catégorie a un titre et peut regrouper plusieurs articles.

---

### 4. article_categories (table de jointure)
- article_id : INTEGER (clé étrangère vers articles)
- category_id : INTEGER (clé étrangère vers categories)

Cette table lie les articles aux catégories (relation N-N).

---

### 5. tags
- id : INTEGER PRIMARY KEY AUTOINCREMENT
- title : TEXT
- color : TEXT

Chaque tag a un titre et une couleur. Il est utilisé pour classer les catégories.

---

### 6. category_tags (table de jointure)
- category_id : INTEGER (clé étrangère vers categories)
- tag_id : INTEGER (clé étrangère vers tags)

Cette table lie les catégories aux tags (relation N-N).


