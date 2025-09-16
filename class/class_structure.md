# Structure de la base de données : The Class

## Tables

### 1. students
- id : INTEGER PRIMARY KEY AUTOINCREMENT
- name : TEXT
- course_id : INTEGER (clé étrangère vers courses)

Chaque étudiant est inscrit à un seul cours.

---

### 2. courses
- id : INTEGER PRIMARY KEY AUTOINCREMENT
- title : TEXT
- description : TEXT

Chaque cours peut avoir plusieurs étudiants.

