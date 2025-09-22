# LibraryDB-Project
Library Management System SQL database solution
# Library Management System - MySQL Database

## Description
This project implements a **relational database** for a Library Management System using MySQL.  
It manages books, authors, library members, and book loans, demonstrating **one-to-many** and **many-to-many** relationships.

---

## Database Schema

### Tables
1. **Authors**  
   - `authorID` (Primary Key)  
   - `fullName`  
   - `bio`

2. **Books**  
   - `bookID` (Primary Key)  
   - `title`  
   - `isbn` (Unique)  
   - `genre`  
   - `publicationYear`

3. **Members**  
   - `memberID` (Primary Key)  
   - `fullName`  
   - `email` (Unique)  
   - `phone`  
   - `membershipDate`

4. **Loans**  
   - `loanID` (Primary Key)  
   - `memberID` (Foreign Key → Members)  
   - `bookID` (Foreign Key → Books)  
   - `loanDate`  
   - `returnDate`

5. **BookAuthors** (Many-to-Many)  
   - `bookID` (Foreign Key → Books)  
   - `authorID` (Foreign Key → Authors)  
   - Composite Primary Key (`bookID`, `authorID`)

---

## Relationships
- **One-to-Many:** Members → Loans  
- **Many-to-Many:** Books ↔ Authors (via BookAuthors)  

---

## SQL Implementation
All SQL statements for creating the database and tables are included in the file:  
**`LibraryDB.sql`**

---

## How to Use
1. Open MySQL (e.g., via XAMPP, MySQL Workbench, or terminal).  
2. Run the SQL script to create the database and tables:  
```sql
SOURCE path/to/LibraryDB.sql;
