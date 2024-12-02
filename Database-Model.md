## Connect to PostgreSQL using Windows Terminal

_Open Windows Terminaland execute following command._
##### Windows PowerShell
`psql -U postgres`

## Create Database
_Execute following command._
#### Windows PowerShell
`CREATE DATABASE UserScoresManagerDB;`

## Connect to your database
_Execute following command._
#### Windows PowerShell
`\c userscoresmanagerdb;  `

_In this command, the letter 'c' stands for "connect"._  

## Create Tables
_Execute following commands._

### User
#### Windows PowerShell
`CREATE TABLE "User"(`  
`UserId INT PRIMARY KEY NOT NULL,`  
`Username CHAR(64) NOT NULL,`  
`EmailAddress CHAR(128) NOT NULL,`  
`Password TEXT NOT NULL);`  

### ScoreBoard
#### Windows PowerShell
`CREATE TABLE "ScoreBoard"(`  
`ScoreId INT PRIMARY KEY NOT NULL,`  
`Date DATE NOT NULL,`  
`Score INT NOT NULL,`  
`UserId INT NOT NULL REFERENCES "User"(UserId))`  

## Other Commands in Windows Terminal
* With `\l`, you will get a list of all PostgreSQL databases.
* If you are connected to a database, With `\dt` you will get all tables of the database with scheme, type, name and owner information.
* If you are connected to a database, With `\dt+` you will get all tables of the database with scheme, type, name, owner, persistence, access method, size and description information.
* If you are connected to a database, with `\dt "TABLENAME"` or `\dt+ "TABLENAME"`, you will get the information described above of TABLENAME.
* With `d+ "TABLENAME"`, you will get all table columns with their data type and nullability state.

⚠️ **Please note that PostgreSQL is case sensitive and you need  
to execute the commands as in this documentation, otherwhise they will not work.**

---

## ER Diagram
```mermaid
erDiagram
    User {
        INT UserId PK
        CHAR(64) Username
        CHAR(128) EmailAddress
        TEXT Password
    }
    ScoreBoard {
        INT ScoreId PK
        DATE Date
        INT Score
        INT UserId FK
    }
    User ||--o{ ScoreBoard : "has"
```

