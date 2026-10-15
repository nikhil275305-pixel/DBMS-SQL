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

// Q. --> PRIMARY KEY & FOREIGN KEY AND VISUALISATION WITH ER DIAGRAM.

<img width="470" height="506" alt="image" src="https://github.com/user-attachments/assets/0a7f62aa-af77-4dba-99ab-7e096ef80533" />


    CREATE DATABASE IF NOT EXISTS instagram;

    USE instagram;

    CREATE TABLE IF NOT EXISTS user(
    id INT PRIMARY KEY,
    age INT,
    name VARCHAR(30) NOT NULL,
    email VARCHAR(50) UNIQUE,
    followers INT DEFAULT 0,
    following INT DEFAULT 0,
    CONSTRAINT age_check CHECK (age >= 13) 
    );

    CREATE TABLE post(
    Id INT PRIMARY KEY,
    content VARCHAR(100),
    user_id INT,
    FOREIGN KEY (user_id) REFERENCES user(id)
    );

// Q. --> INSERT INTO TABLE (INSERTION QUERY).

    CREATE DATABASE IF NOT EXISTS instagram;
    
    USE instagram;
    
    CREATE TABLE IF NOT EXISTS user(
    id INT PRIMARY KEY,
    age INT,
    name VARCHAR(30) NOT NULL,
    email VARCHAR(50) UNIQUE,
    followers INT DEFAULT 0,
    following INT DEFAULT 0,
    CONSTRAINT age_check CHECK (age >= 13) 
    );
    
    INSERT INTO user
    (id,age,name,email,followers,following)
    VALUES
    (1,14,"adam","adam@yahoo.in",123,145),
    (2,15,"bob","bob123@gmail.com",200,200),
    (3,16,"casey","casey@email.com",300,306),
    (4,17,"donald","donald@gmail.com",200,105);
    
    -- (IT IS SELECT COMMAND to see all data FROM COLUMN OF TABLE)
    SELECT*FROM user;

//Q. --> SELETC COMMAND (TO SEE DATA FROM TABLE).

    CREATE DATABASE IF NOT EXISTS instagram;
    
    USE instagram;
    
    CREATE TABLE IF NOT EXISTS user(
    id INT PRIMARY KEY,
    age INT,
    name VARCHAR(30) NOT NULL,
    email VARCHAR(50) UNIQUE,
    followers INT DEFAULT 0,
    following INT DEFAULT 0,
    CONSTRAINT age_check CHECK (age >= 13) 
    );
    
    INSERT INTO user
    (id,age,name,email,followers,following)
    VALUES
    (1,14,"adam","adam@yahoo.in",123,145),
    (2,15,"bob","bob123@gmail.com",200,200),
    (3,16,"casey","casey@email.com",300,306),
    (4,17,"donald","donald@gmail.com",200,105);
    
    -- (to see some specific column's data)
    SELECT id,name,email,age 
    FROM user;
    
    -- (to see unique data of columns)
    SELECT DISTINCT followers 
    FROM user;
    
    -- (to see all data) 
    SELECT*FROM user;

//Q. --> WHERE CLAUSE (TO DEFINE SOME CONDITIONS ON TABLE).

    CREATE DATABASE IF NOT EXISTS instagram;
    
    USE instagram;
    
    CREATE TABLE IF NOT EXISTS user(
    id INT PRIMARY KEY,
    age INT,
    name VARCHAR(30) NOT NULL,
    email VARCHAR(50) UNIQUE,
    followers INT DEFAULT 0,
    following INT DEFAULT 0,
    CONSTRAINT age_check CHECK (age >= 13) 
    );
    
    INSERT INTO user
    (id,age,name,email,followers,following)
    VALUES
    (1,14,"adam","adam@yahoo.in",123,145),
    (2,15,"bob","bob123@gmail.com",200,200),
    (3,16,"casey","casey@email.com",300,306),
    (4,17,"donald","donald@gmail.com",200,105);
    
    
    -- (where clause)
    SELECT * 
    FROM user
    WHERE followers >= 200;
    
    SELECT name,followers
    FROM user
    WHERE followers >= 200;
    
    SELECT name,age
    FROM user
    WHERE age < 15;

//Q. --> FREQUENTLY USED OPERATOR IN SQL.

    CREATE DATABASE IF NOT EXISTS instagram;
    
    USE instagram;
    
    CREATE TABLE IF NOT EXISTS user(
    id INT PRIMARY KEY,
    age INT,
    name VARCHAR(30) NOT NULL,
    email VARCHAR(50) UNIQUE,
    followers INT DEFAULT 0,
    following INT DEFAULT 0,
    CONSTRAINT age_check CHECK (age >= 13) 
    );
    
    INSERT INTO user
    (id,age,name,email,followers,following)
    VALUES
    (1,14,"adam","adam@yahoo.in",123,145),
    (2,15,"bob","bob123@gmail.com",200,200),
    (3,16,"casey","casey@email.com",300,306),
    (4,17,"donald","donald@gmail.com",200,105);
    
    -- (operators)
    SELECT name,age 
    FROM user
    WHERE age + 1 = 18;
    
    SELECT name,age,followers
    FROM user
    WHERE age > 14 AND followers > 200;
    
    SELECT name,age,followers
    FROM user
    WHERE age > 14 OR followers > 200;
    
    SELECT name, followers
    FROM user
    WHERE followers BETWEEN 100 AND 200;
    
    SELECT name,email
    FROM user
    WHERE email IN ("adam@yahoo.in","bob123@gmail.com","abcd@gmail.com");
    
    SELECT name,age
    FROM user
    WHERE age NOT IN (14,16);


//Q. --> LIMIT CLAUSE (RETURNS LIMITED TOUPLES (ROWS)).    

    CREATE DATABASE IF NOT EXISTS instagram;
    
    USE instagram;
    
    CREATE TABLE IF NOT EXISTS user(
    id INT PRIMARY KEY,
    age INT,
    name VARCHAR(30) NOT NULL,
    email VARCHAR(50) UNIQUE,
    followers INT DEFAULT 0,
    following INT DEFAULT 0,
    CONSTRAINT age_check CHECK (age >= 13) 
    );
    
    INSERT INTO user
    (id,age,name,email,followers,following)
    VALUES
    (1,14,"adam","adam@yahoo.in",123,145),
    (2,15,"bob","bob123@gmail.com",200,200),
    (3,16,"casey","casey@email.com",300,306),
    (4,17,"donald","donald@gmail.com",200,105);
    
    -- (limit clause)
    SELECT name, age, email, followers
    FROM user 
    LIMIT 2;
    
    SELECT name, age, email
    FROM user 
    WHERE age > 15
    LIMIT 2;

//Q. --> ORDER BY CLAUSE (TO SORT THE COLUMN'S DATA). 

    CREATE DATABASE IF NOT EXISTS instagram;
    
    USE instagram;
    
    CREATE TABLE IF NOT EXISTS user(
    id INT PRIMARY KEY,
    age INT,
    name VARCHAR(30) NOT NULL,
    email VARCHAR(50) UNIQUE,
    followers INT DEFAULT 0,
    following INT DEFAULT 0,
    CONSTRAINT age_check CHECK (age >= 13) 
    );
    
    INSERT INTO user
    (id,age,name,email,followers,following)
    VALUES
    (1,14,"adam","adam@yahoo.in",123,145),
    (2,15,"bob","bob123@gmail.com",200,200),
    (3,16,"casey","casey@email.com",300,306),
    (4,17,"donald","donald@gmail.com",200,105);
    
    INSERT INTO user
    (id,age,name,email,followers,following)
    VALUES
    (5,19,"sonu","sonu@gmail.com",534,300),
    (6,20,"zayn","zyan@gmail.com",10000,1000);
    
    -- (order by clause)
    SELECT name,followers
    FROM user
    ORDER BY followers ASC;
    
    SELECT name,age
    FROM user
    ORDER BY age DESC;
    
    SELECT name,following
    FROM user
    ORDER BY following; -- (by default in ASC)
    
    SELECT name,followers
    FROM user
    ORDER BY name DESC;
    
//Q. --> AGGREGATE FUNCTION ( TO RETURN SINGLE VALUE BY MAKING CALCULATIONS).

    CREATE DATABASE IF NOT EXISTS instagram;
    
    USE instagram;
    
    CREATE TABLE IF NOT EXISTS user(
    id INT PRIMARY KEY,
    age INT,
    name VARCHAR(30) NOT NULL,
    email VARCHAR(50) UNIQUE,
    followers INT DEFAULT 0,
    following INT DEFAULT 0,
    CONSTRAINT age_check CHECK (age >= 13) 
    );
    
    INSERT INTO user
    (id,age,name,email,followers,following)
    VALUES
    (1,14,"adam","adam@yahoo.in",123,145),
    (2,15,"bob","bob123@gmail.com",200,200),
    (3,16,"casey","casey@email.com",300,306),
    (4,17,"donald","donald@gmail.com",200,105);
    
    INSERT INTO user
    (id,age,name,email,followers,following)
    VALUES
    (5,19,"sonu","sonu@gmail.com",534,300),
    (6,20,"zayn","zyan@gmail.com",10000,1000);
    
    -- (aggregate functions)
    SELECT count(followers)
    FROM user
    WHERE  followers > 200;
    
    SELECT max(age)
    FROM user;
    
    SELECT min(age)
    FROM user;
    
    SELECT sum(followers)
    FROM user;
    
    SELECT avg(age)
    FROM user;

//Q. --> GROUP BY CLAUSE (TO GROUP ROWS THAT SHARE THE SAME VALUES OF COLUMN'S DATA).

    CREATE DATABASE IF NOT EXISTS instagram;
    
    USE instagram;
    
    CREATE TABLE IF NOT EXISTS user(
    id INT PRIMARY KEY,
    age INT,
    name VARCHAR(30) NOT NULL,
    email VARCHAR(50) UNIQUE,
    followers INT DEFAULT 0,
    following INT DEFAULT 0,
    CONSTRAINT age_check CHECK (age >= 13) 
    );
    
    INSERT INTO user
    (id,age,name,email,followers,following)
    VALUES
    (1,14,"adam","adam@yahoo.in",123,145),
    (2,15,"bob","bob123@gmail.com",200,200),
    (3,16,"casey","casey@email.com",300,306),
    (4,17,"donald","donald@gmail.com",200,105);
    
    INSERT INTO user
    (id,age,name,email,followers,following)
    VALUES
    (5,14,"sonu","sonu@gmail.com",534,300),
    (6,17,"zayn","zyan@gmail.com",10000,1000);
    
    -- (group by clause)
    SELECT age   # only made group not done any work
    FROM user
    GROUP BY age;
    
    SELECT count(id) # made group and done counting work
    FROM user
    GROUP BY age;
    
    SELECT age,count(id)
    FROM user
    GROUP BY age;
    
    SELECT age, count(age)
    FROM user
    GROUP BY age;
    
    SELECT age, max(followers)
    FROM user
    GROUP BY age;

//Q. --> HAVING BY CLAUSE (TO APPLY ANY CONDITION AFTER GROUPING).

    CREATE DATABASE IF NOT EXISTS instagram;
    
    USE instagram;
    
    CREATE TABLE IF NOT EXISTS user(
    id INT PRIMARY KEY,
    age INT,
    name VARCHAR(30) NOT NULL,
    email VARCHAR(50) UNIQUE,
    followers INT DEFAULT 0,
    following INT DEFAULT 0,
    CONSTRAINT age_check CHECK (age >= 13) 
    );
    
    INSERT INTO user
    (id,age,name,email,followers,following)
    VALUES
    (1,14,"adam","adam@yahoo.in",123,145),
    (2,15,"bob","bob123@gmail.com",200,200),
    (3,16,"casey","casey@email.com",300,306),
    (4,17,"donald","donald@gmail.com",200,105);
    
    INSERT INTO user
    (id,age,name,email,followers,following)
    VALUES
    (5,14,"sonu","sonu@gmail.com",534,300),
    (6,17,"zayn","zyan@gmail.com",10000,1000);
    
    -- (having cluase)
    SELECT age, max(followers)
    FROM user
    GROUP BY age
    HAVING max(followers) > 200;
