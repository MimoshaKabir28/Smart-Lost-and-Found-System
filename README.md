
# Smart Lost and Found System

A simple Java console project for campus. Students can report lost and found items, and a security officer can match the items and return them to the owner.

This project was made by **Group 5** for our Object-Oriented Programming (OOP) course.

## Problem
Students often lose things like wallets, umbrellas and ID cards in the library or cafeteria. There is no single record of lost and found items, so it is hard to find the owner or the finder.

## Objectives
- Report lost items and found items
- Match a lost item with a found item by name
- Return the item to the owner and update its status
- Use the main OOP concepts in Java

## Users
- **Owner (Student):** reports a lost item
- **Finder (Student):** reports a found item
- **Security Officer:** matches items and returns them

## Classes
| Class | Role |
|---|---|
| `Student` | Stores student ID, name and phone |
| `Item` (abstract) | Parent class with name, place, student and status |
| `LostItem` | Item reported lost (has last seen time) |
| `FoundItem` | Item reported found (has stored place) |
| `SecurityOfficer` | Matches items and returns them to the owner |
| `LostFoundApp` | Main class that runs the program |

## OOP Concepts Used
- **Encapsulation:** private attributes with getter and setter methods
- **Inheritance:** `LostItem` and `FoundItem` extend `Item`
- **Polymorphism:** `showInfo()` is overridden in each child class
- **Abstraction:** `Item` is an abstract class with an abstract `showInfo()` method

## Item Status
`Open` → `Matched` → `Returned`

## How to Run
1. Install Java JDK 8 or higher.
2. Download or clone this repository.
3. Open a terminal in the project folder and run:

```bash
javac LostFoundApp.java
java LostFoundApp
```

## Sample Output
```
--- All reports ---
LOST | Black Wallet | Place: Library | Last seen: 10:30 AM | Student: Rahim | Status: Open
LOST | Blue Umbrella | Place: Cafeteria | Last seen: 1:15 PM | Student: Rahim | Status: Open
FOUND | Black Wallet | Place: Library | Kept at: Security Office | Finder: Sadia | Status: Open

--- Matching ---
Karim: Blue Umbrella does not match Black Wallet.
Karim: Black Wallet is matched.

--- Return ---
Karim returned Black Wallet to Rahim (01711111111).

--- Final reports ---
LOST | Black Wallet | Place: Library | Last seen: 10:30 AM | Student: Rahim | Status: Returned
LOST | Blue Umbrella | Place: Cafeteria | Last seen: 1:15 PM | Student: Rahim | Status: Open
FOUND | Black Wallet | Place: Library | Kept at: Security Office | Finder: Sadia | Status: Returned
```
