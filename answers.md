# ENCE216 Practical B - Answers

Student Name: Osei Ishmael
Index Number: 1705675630

---

### 1. Database Implementation
I implemented SQLite database using the `sqflite` package to persist student records. The `DatabaseHelper` class handles creating the database, creating the `students` table, and performing CRUD operations: `insertStudent`, `getStudents`, `updateStudent`, and `deleteStudent`.

### 2. Data Model
The `Student` class represents a student with 3 fields: `fullName` String, `programme` String, and `level` int. It includes `toMap()` and `fromMap()` methods to convert between Dart objects and SQLite rows.

### 3. UI Features
The app has a form to add new students with TextFields for name, programme, and level. It displays all saved students in a ListView that loads from the database. There are also buttons to update and delete students.

### 4. Persistence Proof
The attached screenshot shows that student data persists after closing and reopening the app. The records are stored in the SQLite database and loaded on app start.

### 5. Challenges
The main challenge was correctly setting up the database path and ensuring the database was initialized before running queries. I solved this by using `getDatabasesPath()` and `openDatabase()` with an `onCreate` callback.