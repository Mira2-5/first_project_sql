# Structure de la base de données : The Pinterest

## Tables

### 1. users
- id : INTEGER PRIMARY KEY AUTOINCREMENT
- name : TEXT

Chaque utilisateur peut créer des pins et commenter.

---

### 2. pins
- id : INTEGER PRIMARY KEY AUTOINCREMENT
- user_id : INTEGER (clé étrangère vers users)
- image_url : TEXT
- description : TEXT (optionnel)

Chaque pin est créé par un utilisateur et contient une image.

---

### 3. comments
- id : INTEGER PRIMARY KEY AUTOINCREMENT
- user_id : INTEGER (clé étrangère vers users)
- pin_id : INTEGER (clé étrangère vers pins)
- content : TEXT

Chaque commentaire appartient à un utilisateur et est lié à un pin.
On ne peut pas commenter les commentaires.

