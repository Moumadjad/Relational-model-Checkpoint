# Hotel Management Database

## Description

This project consists of converting the provided Entity Relationship model into a relational database schema for a hotel management system.

The database manages:

* Hotels
* Hotel types
* Rooms
* Room categories
* Employees
* Employee hierarchy (manager/subordinate)

## Relational Schema

### TYPE

| Attribute | Key |
| --------- | --- |
| Type_Id   | PK  |
| Type_Name |     |

### HOTEL

| Attribute  | Key                |
| ---------- | ------------------ |
| Hotel_Id   | PK                 |
| Hotel_Name |                    |
| Type_Id    | FK → TYPE(Type_Id) |

### CATEGORY

| Attribute     | Key |
| ------------- | --- |
| Category_Id   | PK  |
| Category_Name |     |
| Price         |     |
| Beds_Numbers  |     |

### ROOM

| Attribute   | Key                        |
| ----------- | -------------------------- |
| Room_Id     | PK                         |
| Floor       |                            |
| Hotel_Id    | FK → HOTEL(Hotel_Id)       |
| Category_Id | FK → CATEGORY(Category_Id) |

### EMPLOYEE

| Attribute           | Key                        |
| ------------------- | -------------------------- |
| Employee_Id         | PK                         |
| Employee_Name       |                            |
| Employee_Speciality |                            |
| Hotel_Id            | FK → HOTEL(Hotel_Id)       |
| Manager_Id          | FK → EMPLOYEE(Employee_Id) |

## Business Rules

1. A hotel belongs to one type.
2. A type can describe many hotels.
3. A hotel contains many rooms.
4. A room belongs to one hotel.
5. A room belongs to one category.
6. A category can be assigned to many rooms.
7. A hotel employs many employees.
8. An employee works in one hotel.
9. An employee can lead several employees.
10. An employee has at most one manager.
