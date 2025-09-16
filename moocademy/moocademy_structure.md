# Structure de la base de données : MOOCademy

## Tables

### 1. courses
- id : INTEGER PRIMARY KEY AUTOINCREMENT
- title : TEXT
- description : TEXT

Chaque cours contient des leçons.

---

### 2. lessons
- id : INTEGER PRIMARY KEY AUTOINCREMENT
- course_id : INTEGER (clé étrangère vers courses)
- title : TEXT
- body : TEXT

Chaque leçon appartient à un cours.

