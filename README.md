# DBMS-SQL
// Q. --> CREATION OF DATABASE & TABLE (WITHOUT CONSTRAINTS) IN MYSQL USING SQL.

    CREATE DATABASE instagram;

    CREATE TABLE user(
    Id INT,
    age INT,
    name VARCHAR(30),
    email VARCHAR(50),
    followers INT,
    following INT 
    );

// Q. --> CREATION OF DATABASE & TABLE WITH CONSTRAINTS IN MYSQL USING SQL.

    CREATE DATABASE IF NOT EXISTS instagram;

    CREATE TABLE IF NOT EXISTS user(
    Id INT,
    age INT,
    name VARCHAR(30) NOT NULL,
    email VARCHAR(50) UNIQUE,
    followers INT DEFAULT 0,
    following INT DEFAULT 0,
    CONSTRAINT age_check CHECK (age >= 13) 
    );
