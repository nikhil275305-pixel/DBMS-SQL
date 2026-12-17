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

//Q. --> GENERAL ORDER OF COMMANDS (CLAUSES) IN SQL.
    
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
    
    
    -- (general order for Query)
    SELECT age, max(followers)
    FROM user
    WHERE age > 13
    GROUP BY age
    HAVING max(followers) > 200
    ORDER BY age;

# ---------------------TABLE QUERIES--------------------------


//Q. --> UPDATE QUERY (TO UPDATE EXISTING ROWS IN A TABLE).   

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
    
    -- (update Query)
    UPDATE user
    SET followers = 600
    WHERE age = 14;
    
    SET SQL_SAFE_UPDATES = 0;   # to handle error of update query

//Q. --> DELETE QUERY (TO DELETE EXISTING ROWS IN A TBALE).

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
    
    -- (delete Query)
    DELETE FROM user
    WHERE age = 17;
    
    DELETE FROM user;   # to delete all data from the table

//Q. --> ALTER QUERY (TO CHANGE SCHEMA OF THE TABLE).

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
    
    -- (alter Query)
    ALTER TABLE user    # to add a new column in the table
    ADD COLUMN city VARCHAR(25) DEFAULT "Delhi"; 
    
    ALTER TABLE user    # to delete a column from the table
    DROP COLUMN age;
    
    ALTER TABLE user    # to change the name of the table
    RENAME TO instaUser;
    
    ALTER TABLE instaUser   # to change the name of the column
    CHANGE COLUMN city site VARCHAR(25) DEFAULT "CP road"; 
    
    ALTER TABLE instaUser   # to modify datatype/constraint of column
    MODIFY followers INT DEFAULT 5;
    
    INSERT INTO instaUser
    (id,name,email,followers,following)
    VALUES
    (7,"saurav","saurav@gmail.com",534,300);
    
    INSERT INTO instaUser
    (id,name,email,following)
    VALUES
    (8,"nazim","nazim@gmail.com",1000);
    
    -- SELECT *     # after changing the name of the table 
    -- FROM user;   # it gives error
    
    SELECT *     # we have to write new changed name here
    FROM instaUser;

//Q. --> TRUNCATE QUERY (TO DELETE TABLE'S DATA).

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
    
    -- (truncate Query)
    TRUNCATE TABLE user;


# ------------------PRACTICE QUESTIONS----------------------

// Q.1 --> 

Qs : Create a database for your college.

Create a table named Teacher to store (id, name, subject, salary)
Insert following data in the table :

23, "ajay", "math", 50,000

47, "bharat", "english", 60,000

18, "chetan", "chemistry", 45,000

9, "divya", "physics", 75,000


    CREATE DATABASE IF NOT EXISTS college;
    
    USE college;
    
    CREATE TABLE IF NOT EXISTS teacher(
    id INT PRIMARY KEY,
    name VARCHAR(30),
    subject VARCHAR(50),
    salary INT
    );
    
    INSERT INTO  teacher
    (id,name,subject,salary)
    VALUES
    (23,"ajay","math",50000),
    (47,"bharat","english",60000),
    (18,"chetan","chemistry",45000),
    (9,"divya","physics",75000);
    
    SELECT *
    FROM teacher;


. Select teachers whose salary is more than 55K

. Rename the salary column of teacher table to ctc

. Update salary of all teachers by giving them an increment of 25%

. Add a new column for teachers called city. The default city should be "Gurgaon"

. Delete the salary column for teacher table    

    CREATE DATABASE IF NOT EXISTS college;
    
    USE college;
    
    CREATE TABLE IF NOT EXISTS teacher(
    id INT PRIMARY KEY,
    name VARCHAR(30),
    subject VARCHAR(50),
    salary INT
    );
    
    INSERT INTO  teacher
    (id,name,subject,salary)
    VALUES
    (23,"ajay","math",50000),
    (47,"bharat","english",60000),
    (18,"chetan","chemistry",45000),
    (9,"divya","physics",75000);
    
    ALTER TABLE teacher
    DROP COLUMN ctc;
    
    ALTER TABLE teacher
    ADD COLUMN city VARCHAR(50) DEFAULT "Gurgaon";
    
    UPDATE teacher 
    SET ctc = ctc + ctc*0.25;
    
    SET SQL_SAFE_UPDATES = 0;
    
    ALTER TABLE teacher
    CHANGE COLUMN salary ctc INT;
    
    SELECT id, name, salary
    FROM teacher
    WHERE salary > 55000;
    
    SELECT *
    FROM teacher;

// Q.2 --> 

Qs: Create a table to store student info (roll_no, name, city, marks).

Insert following data in the table :

110, "adam", "Delhi", 76

108, "bob", "Mumbai", 65

124, "casey", "Pune", 94

112, "duke", "Pune", 80

    CREATE DATABASE IF NOT EXISTS college;
    
    USE college;
    
    CREATE TABLE IF NOT EXISTS student(
    roll_no INT,
    name VARCHAR(50),
    city VARCHAR(50),
    marks INT
    );
    
    INSERT INTO student
    (roll_no,name,city,marks)
    VALUES
    (110,"adam","Delhi",76),
    (108,"bob","Mumbai",65),
    (124,"casey","Pune",94),
    (112,"duke","Pune",80);

. Select all students who scored 75+

. Find names of all cities where students are from

. Find the maximum marks of students from each city

. Find the average of the class

· Add a new column grade, assign grade such that :

   marks > 80, grade = O

   marks 70-80, grade = A

   marks 60-70, grade = B

    CREATE DATABASE IF NOT EXISTS college;

    USE college;
    
    CREATE TABLE IF NOT EXISTS student(
    roll_no INT,
    name VARCHAR(50),
    city VARCHAR(50),
    marks INT
    );
    
    INSERT INTO student
    (roll_no,name,city,marks)
    VALUES
    (110,"adam","Delhi",76),
    (108,"bob","Mumbai",65),
    (124,"casey","Pune",94),
    (112,"duke","Pune",80);
    
    SELECT roll_no,name,marks
    FROM student
    WHERE marks > 75;
    
    SELECT DISTINCT city FROM student;
    
    -- SELECT city
    -- FROM student
    -- GROUP BY city;
    
    SELECT city, max(marks)
    FROM student
    GROUP BY city;
    
    SELECT avg(marks)
    FROM student;
    
    ALTER TABLE student
    ADD COLUMN grade VARCHAR(2);
    
    UPDATE student
    SET grade = "O"
    WHERE marks > 80;
    
    UPDATE student
    SET grade = "A"
    WHERE marks BETWEEN 70 AND 80;
    
    UPDATE student
    SET grade = "B"
    WHERE marks BETWEEN 60 AND 70;
    
    SET SQL_SAFE_UPDATES = 0;
    
    SELECT *
    FROM student;


--------------------------------------------DBMS BY BABBAR------------------------------------------------


# ---------------------JOINS IN SQL--------------------------

// Q. --> JOINS IN SQL { INNER JOIN, LEFT JOIN, RIGHT JOIN, FULL JOIN", SELF JOIN" }.    

====> { " --> MEANS EMULATED }

    CREATE DATABASE temp;
    
    USE temp;
    
    CREATE TABLE employee(
    id INT PRIMARY KEY,
    f_name VARCHAR(30),
    l_name VARCHAR(30),
    age INT,
    emailID VARCHAR(50),
    phone_no INT,
    city VARCHAR(50)
    );
    
    INSERT INTO employee
    (id,f_name,l_name,age,emailID,phone_no,city)
    VALUES
    (1,"Aman","Proto",32,"aman@gmail.com",898,"Delhi"),
    (2,"Yagya","Narayan",44,"yagay@gmail.com",222,"Palam"),
    (3,"Rahul","BD",22,"rahul@gmail.com",444,"Kolkata"),
    (4,"Jain","Harmit",31,"jain@gmail.com",666,"Raipur"),
    (5,"PK","Pandey",21,"pk@gmail.com",555,"Jaipur");
    
    CREATE TABLE project(
    id INT PRIMARY KEY,
    empID INT,
    name VARCHAR(50),
    start_date DATE,
    clientID INT,
    FOREIGN KEY (empID) REFERENCES employee (id)
    );
    
    INSERT INTO project
    (id,empID,name,start_date,clientID)
    VALUES
    (1,1,"A",'2021-04-21',3),
    (2,2,"B",'2021-03-12',1),
    (3,3,"C",'2021-01-16',5),
    (4,3,"D",'2021-04-27',2),
    (5,5,"E",'2021-05-01',4);
    
    CREATE TABLE client(
    id INT PRIMARY KEY,
    f_name VARCHAR(30),
    l_name VARCHAR(30),
    age INT,
    emailID VARCHAR(50),
    phone_no INT,
    city VARCHAR(50),
    empID INT,
    FOREIGN KEY (empID) REFERENCES employee (id)
    );
    
    INSERT INTO client 
    (id,f_name,l_name,age,emailID,phone_no,city,empID)
    VALUES
    (1,'Mac','Rogers',47,'mac@hotmail.com',333,'Kolkata',3),
    (2,'Max','Poirier',27,'max@gmail.com',222,'Kolkata',3),
    (3,'Peter','Jain',24,'peter@abc.com',111,'Delhi',1),
    (4,'Sushant','Aggarwal',23,'sushant@yahoo.com',45454,'Hydrabad',5),
    (5,'Pratap','Singh',36,'p@xyz.com',77767,'Mumbai',2);


    -- CONSIDERING employee TABLE AS LEFT TABLE AND  project, client TABLE AS RIGHT TABLE.
    
    -- (inner join - 1)
    SELECT e.id,e.f_name,e.l_name,p.name
    FROM employee e
    INNER JOIN project p
    ON e.id = p.empID;
    
    -- (inner join - 2)
    SELECT e.id,e.f_name,e.l_name,p.name
    FROM employee e
    INNER JOIN project p
    WHERE e.id = p.empID;
    
    -- (left join)
    SELECT e.*,p.* FROM employee e
    LEFT JOIN project p
    ON p.empID = e.id;
    
    -- (right join)
    SELECT e.id,e.f_name,p.id,p.name FROM employee AS e
    RIGHT JOIN project AS p
    ON p.empID = e.id;
    
    -- (full join) --> (EMULATED BY LEFT JOIN AND RIGHT JOIN)
    SELECT * FROM employee e
    LEFT JOIN project p
    ON e.id = p.empID
    UNION 
    SELECT * FROM employee e
    RIGHT JOIN project p
    ON e.id = p.empID;
    
    -- (self join) --> (EMULATED BY INNER JOIN)
    SELECT * FROM employee e1
    INNER JOIN employee e2
    ON e1.id = e2.id;
    
    
//Q.3 --> ENLIST ALL EMPLOYEES ID'S, NAMES ALONG WITH THE PROJET ALLOCATED TO THEM.

    CREATE DATABASE temp;
    
    USE temp;
    
    CREATE TABLE employee(
    id INT PRIMARY KEY,
    f_name VARCHAR(30),
    l_name VARCHAR(30),
    age INT,
    emailID VARCHAR(50),
    phone_no INT,
    city VARCHAR(50)
    );
    
    INSERT INTO employee
    (id,f_name,l_name,age,emailID,phone_no,city)
    VALUES
    (1,"Aman","Proto",32,"aman@gmail.com",898,"Delhi"),
    (2,"Yagya","Narayan",44,"yagay@gmail.com",222,"Palam"),
    (3,"Rahul","BD",22,"rahul@gmail.com",444,"Kolkata"),
    (4,"Jain","Harmit",31,"jain@gmail.com",666,"Raipur"),
    (5,"PK","Pandey",21,"pk@gmail.com",555,"Jaipur");
    
    CREATE TABLE project(
    id INT PRIMARY KEY,
    empID INT,
    name VARCHAR(50),
    start_date DATE,
    clientID INT,
    FOREIGN KEY (empID) REFERENCES employee (id)
    );
    
    INSERT INTO project
    (id,empID,name,start_date,clientID)
    VALUES
    (1,1,"A",'2021-04-21',3),
    (2,2,"B",'2021-03-12',1),
    (3,3,"C",'2021-01-16',5),
    (4,3,"D",'2021-04-27',2),
    (5,5,"E",'2021-05-01',4);
    
    CREATE TABLE client(
    id INT PRIMARY KEY,
    f_name VARCHAR(30),
    l_name VARCHAR(30),
    age INT,
    emailID VARCHAR(50),
    phone_no INT,
    city VARCHAR(50),
    empID INT,
    FOREIGN KEY (empID) REFERENCES employee (id)
    );
    
    INSERT INTO client 
    (id,f_name,l_name,age,emailID,phone_no,city,empID)
    VALUES
    (1,'Mac','Rogers',47,'mac@hotmail.com',333,'Kolkata',3),
    (2,'Max','Poirier',27,'max@gmail.com',222,'Kolkata',3),
    (3,'Peter','Jain',24,'peter@abc.com',111,'Delhi',1),
    (4,'Sushant','Aggarwal',23,'sushant@yahoo.com',45454,'Hydrabad',5),
    (5,'Pratap','Singh',36,'p@xyz.com',77767,'Mumbai',2);

    -- (INNER JOIN )
    SELECT e.id,e.f_name,e.l_name,p.name
    FROM project p
    INNER JOIN employee e
    WHERE p.empID = e.id;


//Q.4 --> SELECT OUT ALL THE EMPLOYEES ID'S AND CONTACT DETAILS WHO HAVE BEEN WORKING FROM JAIPUR WITH CLIENT'S NAME WORKING IN HYDRABAD.

    CREATE DATABASE temp;
    
    USE temp;
    
    CREATE TABLE employee(
    id INT PRIMARY KEY,
    f_name VARCHAR(30),
    l_name VARCHAR(30),
    age INT,
    emailID VARCHAR(50),
    phone_no INT,
    city VARCHAR(50)
    );
    
    INSERT INTO employee
    (id,f_name,l_name,age,emailID,phone_no,city)
    VALUES
    (1,"Aman","Proto",32,"aman@gmail.com",898,"Delhi"),
    (2,"Yagya","Narayan",44,"yagay@gmail.com",222,"Palam"),
    (3,"Rahul","BD",22,"rahul@gmail.com",444,"Kolkata"),
    (4,"Jain","Harmit",31,"jain@gmail.com",666,"Raipur"),
    (5,"PK","Pandey",21,"pk@gmail.com",555,"Jaipur");
    
    CREATE TABLE project(
    id INT PRIMARY KEY,
    empID INT,
    name VARCHAR(50),
    start_date DATE,
    clientID INT,
    FOREIGN KEY (empID) REFERENCES employee (id)
    );
    
    INSERT INTO project
    (id,empID,name,start_date,clientID)
    VALUES
    (1,1,"A",'2021-04-21',3),
    (2,2,"B",'2021-03-12',1),
    (3,3,"C",'2021-01-16',5),
    (4,3,"D",'2021-04-27',2),
    (5,5,"E",'2021-05-01',4);
    
    CREATE TABLE client(
    id INT PRIMARY KEY,
    f_name VARCHAR(30),
    l_name VARCHAR(30),
    age INT,
    emailID VARCHAR(50),
    phone_no INT,
    city VARCHAR(50),
    empID INT,
    FOREIGN KEY (empID) REFERENCES employee (id)
    );
    
    INSERT INTO client 
    (id,f_name,l_name,age,emailID,phone_no,city,empID)
    VALUES
    (1,'Mac','Rogers',47,'mac@hotmail.com',333,'Kolkata',3),
    (2,'Max','Poirier',27,'max@gmail.com',222,'Kolkata',3),
    (3,'Peter','Jain',24,'peter@abc.com',111,'Delhi',1),
    (4,'Sushant','Aggarwal',23,'sushant@yahoo.com',45454,'Hydrabad',5),
    (5,'Pratap','Singh',36,'p@xyz.com',77767,'Mumbai',2);
    
    
    -- (empID, emp_contact_details, emp_city_jaipur, client_name,nclient_city_hydrabad)    
    SELECT e.id,e.emailID,e.phone_no,e.city,c.f_name,c.l_name,c.city FROM employee e
    INNER JOIN client c
    ON e.id = c.empID
    WHERE e.city = 'Jaipur' AND c.city = 'Hydrabad';


//Q.5 --> FETCH OUT EACH PROJECT ALLOCATED TO EACH EMPLOYEE.

    CREATE DATABASE temp;
    
    USE temp;
    
    CREATE TABLE employee(
    id INT PRIMARY KEY,
    f_name VARCHAR(30),
    l_name VARCHAR(30),
    age INT,
    emailID VARCHAR(50),
    phone_no INT,
    city VARCHAR(50)
    );
    
    INSERT INTO employee
    (id,f_name,l_name,age,emailID,phone_no,city)
    VALUES
    (1,"Aman","Proto",32,"aman@gmail.com",898,"Delhi"),
    (2,"Yagya","Narayan",44,"yagay@gmail.com",222,"Palam"),
    (3,"Rahul","BD",22,"rahul@gmail.com",444,"Kolkata"),
    (4,"Jain","Harmit",31,"jain@gmail.com",666,"Raipur"),
    (5,"PK","Pandey",21,"pk@gmail.com",555,"Jaipur");
    
    CREATE TABLE project(
    id INT PRIMARY KEY,
    empID INT,
    name VARCHAR(50),
    start_date DATE,
    clientID INT,
    FOREIGN KEY (empID) REFERENCES employee (id)
    );
    
    INSERT INTO project
    (id,empID,name,start_date,clientID)
    VALUES
    (1,1,"A",'2021-04-21',3),
    (2,2,"B",'2021-03-12',1),
    (3,3,"C",'2021-01-16',5),
    (4,3,"D",'2021-04-27',2),
    (5,5,"E",'2021-05-01',4);
    
    CREATE TABLE client(
    id INT PRIMARY KEY,
    f_name VARCHAR(30),
    l_name VARCHAR(30),
    age INT,
    emailID VARCHAR(50),
    phone_no INT,
    city VARCHAR(50),
    empID INT,
    FOREIGN KEY (empID) REFERENCES employee (id)
    );
    
    INSERT INTO client 
    (id,f_name,l_name,age,emailID,phone_no,city,empID)
    VALUES
    (1,'Mac','Rogers',47,'mac@hotmail.com',333,'Kolkata',3),
    (2,'Max','Poirier',27,'max@gmail.com',222,'Kolkata',3),
    (3,'Peter','Jain',24,'peter@abc.com',111,'Delhi',1),
    (4,'Sushant','Aggarwal',23,'sushant@yahoo.com',45454,'Hydrabad',5),
    (5,'Pratap','Singh',36,'p@xyz.com',77767,'Mumbai',2);
    
    
    -- each project, coressponding to each emp
    SELECT * FROM employee e
    LEFT JOIN project p
    ON p.empID = e.id;

//Q.6 --> LIST OUT ALL THE PROJECT ALONG WITH THE EMPLOYEE'S NAME AND THEIR RESPECTIVE ALLOCATED EMAIL ID.

    CREATE DATABASE temp;
    
    USE temp;
    
    CREATE TABLE employee(
    id INT PRIMARY KEY,
    f_name VARCHAR(30),
    l_name VARCHAR(30),
    age INT,
    emailID VARCHAR(50),
    phone_no INT,
    city VARCHAR(50)
    );
    
    INSERT INTO employee
    (id,f_name,l_name,age,emailID,phone_no,city)
    VALUES
    (1,"Aman","Proto",32,"aman@gmail.com",898,"Delhi"),
    (2,"Yagya","Narayan",44,"yagay@gmail.com",222,"Palam"),
    (3,"Rahul","BD",22,"rahul@gmail.com",444,"Kolkata"),
    (4,"Jain","Harmit",31,"jain@gmail.com",666,"Raipur"),
    (5,"PK","Pandey",21,"pk@gmail.com",555,"Jaipur");
    
    CREATE TABLE project(
    id INT PRIMARY KEY,
    empID INT,
    name VARCHAR(50),
    start_date DATE,
    clientID INT,
    FOREIGN KEY (empID) REFERENCES employee (id)
    );
    
    INSERT INTO project
    (id,empID,name,start_date,clientID)
    VALUES
    (1,1,"A",'2021-04-21',3),
    (2,2,"B",'2021-03-12',1),
    (3,3,"C",'2021-01-16',5),
    (4,3,"D",'2021-04-27',2),
    (5,5,"E",'2021-05-01',4);
    
    CREATE TABLE client(
    id INT PRIMARY KEY,
    f_name VARCHAR(30),
    l_name VARCHAR(30),
    age INT,
    emailID VARCHAR(50),
    phone_no INT,
    city VARCHAR(50),
    empID INT,
    FOREIGN KEY (empID) REFERENCES employee (id)
    );
    
    INSERT INTO client 
    (id,f_name,l_name,age,emailID,phone_no,city,empID)
    VALUES
    (1,'Mac','Rogers',47,'mac@hotmail.com',333,'Kolkata',3),
    (2,'Max','Poirier',27,'max@gmail.com',222,'Kolkata',3),
    (3,'Peter','Jain',24,'peter@abc.com',111,'Delhi',1),
    (4,'Sushant','Aggarwal',23,'sushant@yahoo.com',45454,'Hydrabad',5),
    (5,'Pratap','Singh',36,'p@xyz.com',77767,'Mumbai',2);
    
    
    -- all project, corresponding emp_name, emp_emlID 
    SELECT p.id, p.name, e.f_name, e.l_name, e.emailID FROM employee e
    RIGHT JOIN project p
    ON e.id = p.empID;

//Q.7 --> LIST OUT ALL THE COMBINATIONS POSSIBLE FOR THE EMPLOYEE'S NAME AND PROJECTS THAT CAN EXISTS.

    CREATE DATABASE temp;
    
    USE temp;
    
    CREATE TABLE employee(
    id INT PRIMARY KEY,
    f_name VARCHAR(30),
    l_name VARCHAR(30),
    age INT,
    emailID VARCHAR(50),
    phone_no INT,
    city VARCHAR(50)
    );
    
    INSERT INTO employee
    (id,f_name,l_name,age,emailID,phone_no,city)
    VALUES
    (1,"Aman","Proto",32,"aman@gmail.com",898,"Delhi"),
    (2,"Yagya","Narayan",44,"yagay@gmail.com",222,"Palam"),
    (3,"Rahul","BD",22,"rahul@gmail.com",444,"Kolkata"),
    (4,"Jain","Harmit",31,"jain@gmail.com",666,"Raipur"),
    (5,"PK","Pandey",21,"pk@gmail.com",555,"Jaipur");
    
    CREATE TABLE project(
    id INT PRIMARY KEY,
    empID INT,
    name VARCHAR(50),
    start_date DATE,
    clientID INT,
    FOREIGN KEY (empID) REFERENCES employee (id)
    );
    
    INSERT INTO project
    (id,empID,name,start_date,clientID)
    VALUES
    (1,1,"A",'2021-04-21',3),
    (2,2,"B",'2021-03-12',1),
    (3,3,"C",'2021-01-16',5),
    (4,3,"D",'2021-04-27',2),
    (5,5,"E",'2021-05-01',4);
    
    CREATE TABLE client(
    id INT PRIMARY KEY,
    f_name VARCHAR(30),
    l_name VARCHAR(30),
    age INT,
    emailID VARCHAR(50),
    phone_no INT,
    city VARCHAR(50),
    empID INT,
    FOREIGN KEY (empID) REFERENCES employee (id)
    );
    
    INSERT INTO client 
    (id,f_name,l_name,age,emailID,phone_no,city,empID)
    VALUES
    (1,'Mac','Rogers',47,'mac@hotmail.com',333,'Kolkata',3),
    (2,'Max','Poirier',27,'max@gmail.com',222,'Kolkata',3),
    (3,'Peter','Jain',24,'peter@abc.com',111,'Delhi',1),
    (4,'Sushant','Aggarwal',23,'sushant@yahoo.com',45454,'Hydrabad',5),
    (5,'Pratap','Singh',36,'p@xyz.com',77767,'Mumbai',2);
    
    
    -- all possible combinations of emp_name and project that can exist
    SELECT e.f_name,e.l_name,p.id, p.name FROM employee e
    CROSS JOIN project p;

//Q.8 --> CAN WE USE JOINS W/O USING 'JOIN' KEYWORD?

    -- YES, using comma(,) and WHERE with common atributes
    
    -- for Q.3 INSTEAD OF INNER JOIN the syntax is
    SELECT e.id, e.f_name, e.l_name, p.id, p.name 
    FROM employee e, project p 
    WHERE e.id=p.empID;

# --------------------SET OPERATIONS------------------------


Q. --> SET OPERATIONS IN SQL { UNION, INTERSECT", MINUS" }.  

====> { " --> MEANS EMULATED }

    CREATE DATABASE temp;
    
    USE temp;
    
    CREATE TABLE dept1(
    empID int PRIMARY KEY,
    name VARCHAR (20),
    role  VARCHAR (50)
    );
    
    CREATE TABLE dept2(
    empID int PRIMARY KEY,
    name VARCHAR (20),
    role VARCHAR (50)
    );
    
    INSERT INTO dept1
    (empID,name,role)
    VALUES
    (1,'A','engineer'),
    (2,'B','salesman'),
    (3,'C','manager'),
    (4,'D','saleaman'),
    (5,'E','engineer');
    
    INSERT INTO dept2
    (empID,name,role)
    VALUES
    (3,'C','manager'),
    (6,'F','marketing'),
    (7,'G','salesman');
    
    select* FROM dept2;
    
    -- (union)
    SELECT * FROM dept1
    UNION
    SELECT * FROM dept2;
    
    -- (intersect) --> (EMULATED BY INNER JOIN)
    SELECT * FROM dept1
    INNER JOIN dept2
    using (empID);
    
    -- (minus) --> (EMULATED BY LEFT JOIN)
    SELECT * FROM dept1 d1
    LEFT JOIN dept2 d2
    ON d1.empID = d2.empID
    WHERE  d2.empID IS NULL;

//Q.9 --> LIST OUT ALL THE EMPLOYEE IN THE COMPANY.

    CREATE DATABASE temp;
    
    USE temp;
    
    CREATE TABLE dept1(
    empID int PRIMARY KEY,
    name VARCHAR (20),
    role  VARCHAR (50)
    );
    
    CREATE TABLE dept2(
    empID int PRIMARY KEY,
    name VARCHAR (20),
    role VARCHAR (50)
    );
    
    INSERT INTO dept1
    (empID,name,role)
    VALUES
    (1,'A','engineer'),
    (2,'B','salesman'),
    (3,'C','manager'),
    (4,'D','saleaman'),
    (5,'E','engineer');
    
    INSERT INTO dept2
    (empID,name,role)
    VALUES
    (3,'C','manager'),
    (6,'F','marketing'),
    (7,'G','salesman');
    
    -- all employee in cmpny
    SELECT * FROM dept1
    UNION 
    SELECT * FROM dept2;

//Q.10 --> LIST OUT ALL THE EMPLOYESS IN ALL DEPARTMENTS WHO WORKS AS SALESMAN.

    CREATE DATABASE temp;
    
    USE temp;
    
    CREATE TABLE dept1(
    empID int PRIMARY KEY,
    name VARCHAR (20),
    role  VARCHAR (50)
    );
    
    CREATE TABLE dept2(
    empID int PRIMARY KEY,
    name VARCHAR (20),
    role VARCHAR (50)
    );
    
    INSERT INTO dept1
    (empID,name,role)
    VALUES
    (1,'A','engineer'),
    (2,'B','salesman'),
    (3,'C','manager'),
    (4,'D','salesman'),
    (5,'E','engineer');
    
    INSERT INTO dept2
    (empID,name,role)
    VALUES
    (3,'C','manager'),
    (6,'F','marketing'),
    (7,'G','salesman');
    
    -- all emply in all dept as salesman
    SELECT * FROM dept1
    WHERE role = 'salesman'
    UNION 
    SELECT * FROM dept2
    WHERE role = 'salesman';

//Q.11 --> LIST OUT ALL THE EMPLOYESS WHO WORK IN ALL DEPARTMENTS.

    CREATE DATABASE temp;
    
    USE temp;
    
    CREATE TABLE dept1(
    empID int PRIMARY KEY,
    name VARCHAR (20),
    role  VARCHAR (50)
    );
    
    CREATE TABLE dept2(
    empID int PRIMARY KEY,
    name VARCHAR (20),
    role VARCHAR (50)
    );
    
    INSERT INTO dept1
    (empID,name,role)
    VALUES
    (1,'A','engineer'),
    (2,'B','salesman'),
    (3,'C','manager'),
    (4,'D','salesman'),
    (5,'E','engineer');
    
    INSERT INTO dept2
    (empID,name,role)
    VALUES
    (3,'C','manager'),
    (6,'F','marketing'),
    (7,'G','salesman');

    -- all emply who work in all deptmnts
    SELECT d1.* FROM dept1 d1
    INNER JOIN dept2 
    using (empID);

//Q.12 --> LIST OUT ALL THE EMPLOYE WORKING IN DEPARTMENT 1 BUT NOT IN DEPARTMENT 2.

    CREATE DATABASE temp;
    
    USE temp;
    
    CREATE TABLE dept1(
    empID int PRIMARY KEY,
    name VARCHAR (20),
    role  VARCHAR (50)
    );
    
    CREATE TABLE dept2(
    empID int PRIMARY KEY,
    name VARCHAR (20),
    role VARCHAR (50)
    );
    
    INSERT INTO dept1
    (empID,name,role)
    VALUES
    (1,'A','engineer'),
    (2,'B','salesman'),
    (3,'C','manager'),
    (4,'D','salesman'),
    (5,'E','engineer');
    
    INSERT INTO dept2
    (empID,name,role)
    VALUES
    (3,'C','manager'),
    (6,'F','marketing'),
    (7,'G','salesman');
    
    -- all emply in dept1 but not in dept2
    SELECT d1.* FROM dept1 d1
    LEFT JOIN dept2 d2
    using (empID) WHERE d2.empID IS NULL;

<img width="940" height="370" alt="image" src="https://github.com/user-attachments/assets/e92b4d66-d159-44ba-b2af-f792ddcb9370" />


# ---------------------SUB QUERIES---------------------------

employee Table

<img width="526" height="160" alt="image" src="https://github.com/user-attachments/assets/1f3ef016-e97d-42ae-810c-9dab068475b3" />

project Table

<img width="331" height="157" alt="image" src="https://github.com/user-attachments/assets/6d75fbe9-9a28-427b-a08c-9fc750c24107" />

client Table

<img width="336" height="162" alt="image" src="https://github.com/user-attachments/assets/d4fff4a0-4399-4aa0-b907-4bfc0a649b6f" />




---------------WHERE CLAUSE SAME TABLE---------------

//Q.13 --> SELECT EMPLOYEE AGE > 30.

    -- employee with age > 30
    SELECT * FROM employee WHERE age IN (SELECT age FROM employee WHERE age > 30);

-------------WHERE CLAUSE DIFFERENT TABLE-------------

//Q.14 --> GIVE EMPLOYEE DETAILS WORKING IN MORE THAN 1 PROJECT.

    -- employee detail working in more than 1 project
    SELECT * FROM employee WHERE id IN (              # faced  difficulty to solve 
    SELECT empID FROM project GROUP BY empID HAVING count(empID) > 1);

---------------SINGLE VALUE SUB QUERY-----------------

//Q.15 --> SELECT MAX AGE PERSON WHOSE FIRST NAME HAS 'A'.
    
    SELECT max(age) FROM employee WHERE age IN (      # had trouble solving this 
    SELECT age FROM employee WHERE f_name LIKE "%a%");

//Q.16 --> GIVE EMPLOYEE DETAILS HAVING AGE > AUG(AGE).

    -- emplys having age > avg(age)
    SELECT * FROM employee WHERE age > ( SELECT avg(age) FROM employee );

---------------CO-RELATED SUB QUERIES------------------

//Q.17 --> FIND 3RD OLDEST EMPLOYEE.

    -- 3rd oldest emply
    SELECT * FROM employee  e1 WHERE 3 = (            # faced  difficulty to to understand the soln
    SELECT count(age) FROM employee e2 WHERE e2.age >= e1.age );


<img width="932" height="276" alt="image" src="https://github.com/user-attachments/assets/7b6e0949-3b08-468f-b05b-272e10e59b40" />


# ----------------------VIEW IN SQL---------------------------

//Q. --> CREATING A VIEW.

    -- view creation
    CREATE VIEW custom_view AS SELECT f_name, age FROM employee; 

//Q. --> VIEWING FROM VIEW.

    -- viewing from view
    SELECT * FROM custom_view;

//Q. --> ALTERING THE VIEW.

    -- altering the view 
    ALTER VIEW custom_view AS SELECT f_name, l_name, age FROM employee;

//Q. --> DROPING THE VIEW.

    -- droping a view
    DROP VIEW custom_view;
    
    -- for good practice 
    DROP VIEW IF EXISTS custom_view;


# ---------------------SQL FUNCTIONS-------------------------

SQL functions are grouped into categories based on how they process data—ranging from single-row scalar operations to multi-row aggregate and window calculations. Because there are hundreds of functions across different database engines (like MySQL, PostgreSQL, SQL Server, and Oracle), they are best understood by their core functional categories.

<img width="841" height="321" alt="image" src="https://github.com/user-attachments/assets/4a0a7c2a-2832-4060-b2ce-4472c44e8bca" />

<img width="866" height="417" alt="image" src="https://github.com/user-attachments/assets/8fd5d53d-d397-4092-8f40-b2d272dcd56d" />

<img width="860" height="468" alt="image" src="https://github.com/user-attachments/assets/5b9e8feb-01e7-458e-b712-3ac4c6ef326e" />

<img width="845" height="411" alt="image" src="https://github.com/user-attachments/assets/029013b7-e0b9-4ecb-adbc-0326c1dcc6c1" />

<img width="867" height="356" alt="image" src="https://github.com/user-attachments/assets/e2e20520-4d48-42a8-b6f3-7529be71a91d" />

<img width="858" height="377" alt="image" src="https://github.com/user-attachments/assets/297319ea-f591-4f21-8776-154c556b3ce6" />


For deeper vendor-specific lists, consult the official[ Microsoft SQL Server Function Reference](https://learn.microsoft.com/en-us/sql/t-sql/functions/functions?view=sql-server-ver17) or the [W3Schools SQL Function Guide](https://www.w3schools.com/sql/sql_ref_sqlserver.asp).

<img width="855" height="607" alt="image" src="https://github.com/user-attachments/assets/04f089e1-2664-4b19-8831-68a66cc5ff8a" />    


# ------UNDERSTING ALL FUNCTION WITHOUT TABLE--------


<img width="697" height="783" alt="image" src="https://github.com/user-attachments/assets/ac1d247b-0e41-4184-a2cf-6256452a9a2a" />

<img width="687" height="783" alt="image" src="https://github.com/user-attachments/assets/3e984888-1e6c-465a-a81d-140c64b2b0d8" />

<img width="522" height="817" alt="image" src="https://github.com/user-attachments/assets/6cce521c-bc21-45a3-8128-02fcf1699db5" />

<img width="521" height="763" alt="image" src="https://github.com/user-attachments/assets/1a4af833-2596-4259-89a0-aa4456630ffe" />

<img width="510" height="587" alt="image" src="https://github.com/user-attachments/assets/b45760e4-f66b-4a1d-b68a-6a295724a459" />

<img width="528" height="577" alt="image" src="https://github.com/user-attachments/assets/ed22fe59-c151-490b-b3e4-98b7c78b5a03" />


# ------UNDERSTING WITH GIVEN TABLE IN PICTURE--------


<img width="947" height="390" alt="image" src="https://github.com/user-attachments/assets/42804ee4-9277-471b-b396-c98c0dbaf346" />

<img width="751" height="380" alt="image" src="https://github.com/user-attachments/assets/746fd4ba-42c2-4706-896c-e915c551a28f" />

<img width="670" height="382" alt="image" src="https://github.com/user-attachments/assets/3ceb6435-0340-46cf-93a0-ba873c0bbd8b" />




# 1. AGGREGATE FUNCTIONS
   
--> COUNT() — 

USE CASE: COUNT HOW MANY EMPLOYEES WORK IN EACH DEPARTMENT.

       SELECT DEPARTMENT, COUNT(*) AS headcount FROM WORKER GROUP BY DEPARTMENT;
       -- HR: 2, Admin: 5, Account: 1

--> SUM() — 

USE CASE: CALCULATE THE COMPANY'S TOTAL MONTHLY SALARY EXPENSE.

    SELECT SUM(SALARY) AS total_payroll FROM WORKER;
    -- Output: 2145000

--> AVG() — 

USE CASE: FIND THE AVERAGE SALARY PER DEPARTMENT.

    SELECT DEPARTMENT, AVG(SALARY) AS avg_salary FROM WORKER GROUP BY DEPARTMENT;
    -- HR: 200000.00
--> MIN() / MAX() — 

USE CASE: FIND THE LOWEST AND HIGHEST SALARIES IN THE TABLE.

    SELECT MIN(SALARY) AS lowest, MAX(SALARY) AS highest FROM WORKER;
    -- Output: 75000 and 500000
    ```[cite: 1]




# 2. WINDOW (ANALYTIC) FUNCTIONS

--> ROW_NUMBER() — 

USE CASE: ASSIGN A UNIQUE SEQUENTIAL ID TO ROWS SORTED BY SALARY.

    SELECT FIRST_NAME, SALARY, ROW_NUMBER() OVER(ORDER BY SALARY DESC) AS row_num FROM WORKER; 
    -- 1, 2, 3, 4...
--> RANK() / DENSE_RANK() — 

USE CASE: RANK SALARIES WITH TIES (AMITABH AND VIVEK BOTH EARN 500000).

    SELECT FIRST_NAME, SALARY,
           RANK() OVER(ORDER BY SALARY DESC) AS rnk,            -- 1, 1, 3 (skips 2)
           DENSE_RANK() OVER(ORDER BY SALARY DESC) AS dense_rnk -- 1, 1, 2 (no gap)
    FROM WORKER;
--> LEAD() / LAG() — 

USE CASE: COMPARE A WORKER'S SALARY DIRECTLY WITH THE PREVIOUS OR NEXT ROW.

    SELECT FIRST_NAME, SALARY,
           LAG(SALARY) OVER(ORDER BY SALARY) AS prev_sal,  -- Salary of row above
           LEAD(SALARY) OVER(ORDER BY SALARY) AS next_sal  -- Salary of row below
    FROM WORKER;
--> NTILE() — 

USE CASE: DIVIDE WORKERS INTO 4 EQUAL SALARY BRACKETS (QUARTILES).

    SELECT FIRST_NAME, SALARY, NTILE(4) OVER(ORDER BY SALARY DESC) AS tier FROM WORKER;
    -- Assigns buckets 1 to 4
    ```[cite: 2]




# 3. STRING (CHARACTER) FUNCTIONS
   
--> CONCAT() / CONCAT_WS() — 

USE CASE: MERGE FIRST AND LAST NAMES INTO A FULL NAME.

    SELECT CONCAT_WS(' ', FIRST_NAME, LAST_NAME) AS full_name FROM WORKER;
    -- Output: 'Monika Arora'
--> SUBSTRING() / SUBSTR() — 

USE CASE: EXTRACT THE FIRST 3 LETTERS OF A NAME TO BUILD A USER CODE.

    SELECT SUBSTR(FIRST_NAME, 1, 3) AS short_code FROM WORKER; -- Output: 'Mon'
--> UPPER() / LOWER() — 

USE CASE: STANDARDIZE TEXT CASING FOR CLEAN DISPLAY OR CASE-INSENSITIVE MATCHING.

    SELECT UPPER(FIRST_NAME), LOWER(DEPARTMENT) FROM WORKER; -- Output: 'MONIKA', 'hr'
--> TRIM() / LTRIM() / RTRIM() — 

USE CASE: STRIP ACCIDENTAL EXTRA SPACES FROM IMPORTED TEXT.

    SELECT TRIM('   Monika   ') AS clean_name;
    -- Output: 'Monika' (LTRIM/RTRIM strip left/right only)
--> LENGTH() / LEN() — 

USE CASE: CHECK CHARACTER COUNT (E.G., VALIDATING MINIMUM PASSWORD/CODE LENGTH; LEN() IS SQL SERVER).

    SELECT FIRST_NAME, LENGTH(FIRST_NAME) AS name_length FROM WORKER; -- 'Monika' -> 6
--> REPLACE() — 

USE CASE: SWAP A SPECIFIC WORD OR CHARACTER INSIDE EXISTING TEXT.

    SELECT REPLACE(DEPARTMENT, 'Admin', 'Administration') FROM WORKER; -- 'Admin' -> 'Administration'
    ```[cite: 3]





# 4. Numeric (Math) Functions

--> ROUND() — 

USE CASE: ROUND DECIMAL NUMBERS (LIKE MONTHLY PAY OR TAX) TO 2 DECIMAL PLACES.

    SELECT ROUND(SALARY / 12, 2) AS monthly_pay FROM WORKER; -- 100000 / 12 -> 8333.33
--> CEILING() / CEIL() — 

USE CASE: ALWAYS ROUND UP TO THE NEXT WHOLE INTEGER (E.G., BILLING HOURS OR SHIPPING BOXES).

    SELECT CEIL(4.1) AS rounded_up; -- Output: 5
--> FLOOR() — 

USE CASE: ALWAYS ROUND DOWN TO THE NEAREST WHOLE INTEGER (E.G., COMPLETED YEARS OF SERVICE).

    SELECT FLOOR(4.9) AS rounded_down; -- Output: 4
--> ABS() — 

USE CASE: GET THE POSITIVE DIFFERENCE BETWEEN TWO NUMBERS REGARDLESS OF ORDER.

    SELECT ABS(75000 - 100000) AS salary_gap; -- Output: 25000
--> POWER() / SQRT() — 

USE CASE: CALCULATE EXPONENTS (COMPOUND GROWTH) OR SQUARE ROOTS.

    SELECT POWER(5, 2) AS squared, SQRT(25) AS square_root; -- Output: 25 and 5
--> MOD() — 

USE CASE: FIND THE REMAINDER AFTER DIVISION (USEFUL FOR FILTERING ODD VS. EVEN IDs).

    SELECT WORKER_ID, MOD(WORKER_ID, 2) AS remainder FROM WORKER; -- 0 = even ID, 1 = odd ID
    ```[cite: 4]





# 5. DATE AND TIME FUNCTIONS

--> NOW() / GETDATE() / SYSDATE — 

USE CASE: RECORD THE CURRENT TIMESTAMP WHEN INSERTING A TRANSACTION (NOW() IN MYSQL, GETDATE() IN SQL SERVER).

    SELECT NOW() AS current_dt; -- Output: '2026-12-12 15:58:00'
--> DATEADD() / ADDDATE() — 

USE CASE: CALCULATE A FUTURE DEADLINE, SUCH AS A 90-DAY PROBATION END DATE (ADDDATE() IN MYSQL).

    SELECT JOINING_DATE, ADDDATE(JOINING_DATE, INTERVAL 90 DAY) AS probation_end FROM WORKER;
--> DATEDIFF() — 

USE CASE: COUNT THE EXACT NUMBER OF DAYS BETWEEN TWO DATES (E.G., TENURE).

    SELECT DATEDIFF('2016-02-20', '2014-02-20') AS days_elapsed; -- Output: 730
--> EXTRACT() / DATEPART() — 

USE CASE: ISOLATE JUST THE YEAR OR MONTH FOR YEARLY GROUPING (DATEPART() IN SQL SERVER).

    SELECT FIRST_NAME, EXTRACT(YEAR FROM JOINING_DATE) AS join_year FROM WORKER; -- Output: 2014
    ```[cite: 5]





# 6. CONVERSION AND CONDITIONAL FUNCTIONS

--> CAST() / CONVERT() — 

USE CASE: CHANGE A VALUE'S DATA TYPE (E.G., STRIPPING THE TIME OFF A DATETIME).

    SELECT CAST(JOINING_DATE AS DATE) AS clean_date FROM WORKER; -- '2014-02-20 09:00:00' -> '2014-02-20'
--> COALESCE() — 

USE CASE: REPLACE NULL VALUES WITH A SAFE DEFAULT (E.G., 0 WHEN AN EMPLOYEE HAS NO BONUS).

    SELECT COALESCE(BONUS_AMMOUNT, 0) AS final_bonus FROM BONUS; -- Returns 0 if BONUS_AMMOUNT is NULL
--> NULLIF() — 

USE CASE: PREVENT DIVISION-BY-ZERO ERRORS BY TURNING 0 INTO NULL.

    SELECT 5000 / NULLIF(0, 0) AS safe_division; -- Returns NULL instead of crashing
--> CASE / IIF() — 

USE CASE: ADD IF-ELSE LOGIC INSIDE A QUERY TO LABEL DATA (IIF() IS SQL SERVER SHORTHAND).

    SELECT FIRST_NAME, SALARY,
       CASE WHEN SALARY >= 300000 THEN 'Executive' ELSE 'Staff' END AS pay_band
    FROM WORKER;
    ```[cite: 6]





# ---COMMON SQL QUERIS FOR INTERVIEWS (TOP 50 QUE + 1)---

-----------------DATABASE NAME --> ORG-----------------

<img width="947" height="390" alt="image" src="https://github.com/user-attachments/assets/42804ee4-9277-471b-b396-c98c0dbaf346" />

<img width="751" height="380" alt="image" src="https://github.com/user-attachments/assets/746fd4ba-42c2-4706-896c-e915c551a28f" />

<img width="670" height="382" alt="image" src="https://github.com/user-attachments/assets/85d717f2-1dc1-4491-bc9a-f6b326362f0b" />





-- Q-1. Write an SQL query to fetch "FIRST_NAME" from Worker table using the alias name as <WORKER_NAME>.

    SELECT FIRST_NAME AS WORKER_NAME FROM WORKER;

-- Q-2. Write an SQL query to fetch "FIRST_NAME" from Worker table in upper case.

    SELECT UPPER(FIRST_NAME) FROM WORKER;
    -- or
    SELECT UCASE(FIRST_NAME) FROM WORKER;

-- Q-3. Write an SQL query to fetch unique values of DEPARTMENT from Worker table.

    SELECT DISTINCT DEPARTMENT FROM WORKER;
    -- using group by command
    SELECT DEPARTMENT FROM WORKER
    GROUP BY DEPARTMENT;

-- Q-4. Write an SQL query to print the first three characters of FIRST_NAME from Worker table.

    SELECT SUBSTR(FIRST_NAME,1,3) FROM WORKER;

-- Q-5. Write an SQL query to find the position of the alphabet ('b') in the first name column 'Amitabh' from Worker table. 

    SELECT INSTR(FIRST_NAME,'B') AS POSITION FROM WORKER 
    WHERE FIRST_NAME = 'Amitabh';

-- Q-6. Write an SQL query to print the FIRST_NAME from Worker table after removing white spaces from the right side.

    SELECT RTRIM(FIRST_NAME) AS RTRIMED_FNAME FROM WORKER;

-- Q-7. Write an SQL query to print the DEPARTMENT from Worker table after removing white spaces from the left side.

    SELECT LTRIM(DEPARTMENT) AS LTRIM_DEPT FROM WORKER;

-- Q-8. Write an SQL query that fetches the unique values of DEPARTMENT from Worker table and prints its length.

    SELECT DISTINCT DEPARTMENT, LENGTH(DEPARTMENT) FROM WORKER;
    -- or
    SELECT DEPARTMENT, LENGTH(DEPARTMENT) FROM WORKER
    GROUP BY DEPARTMENT;

-- Q-9. Write an SQL query to print the FIRST_NAME from Worker table after replacing 'a' with 'A'.

    SELECT REPLACE(FIRST_NAME,'a','A') FROM WORKER;
    --or
    SELECT REPLACE(FIRST_NAME,'a','A') AS F_NAME FROM WORKER;

-- Q—10. Write an SQL query to print the FIRST_NAME and LAST_NAME from Worker table into a single column COMPLETE_NAME, space char should separate them.

    SELECT CONCAT_WS(' ',FIRST_NAME, LAST_NAME) AS COMPLETE_NAME 
    FROM WORKER;
    -- or
    SELECT CONCAT(FIRST_NAME,' ',LAST_NAME) AS COMPLETE_NAME 
    FROM WORKER;
    
-- Q-11. Write an SQL query to print all Worker details from the Worker table order by FIRST NAME Ascending.

    SELECT * FROM WORKER ORDER BY FIRST_NAME;
    -- or
    SELECT * FROM WORKER ORDER BY FIRST_NAME ASC;

-- Q-12. Write an SQL query to print all Worker details from the Worker table order by FIRST_NAME Ascending and DEPARTMENT Descending.

    SELECT * FROM WORKER 
    ORDER BY FIRST_NAME ASC, DEPARTMENT DESC;
    -- or
    SELECT * FROM WORKER 
    ORDER BY FIRST_NAME, DEPARTMENT DESC;

-- Q-13. Write an SQL query to print details for Workers with the first name as "Vipul" and "Satish" from Worker table.

    SELECT * FROM WORKER
    WHERE FIRST_NAME IN ('Vipul', 'Satish');

-- Q-14. Write an SQL query to print details of workers excluding first names, "Vipul" and "Satish" from Worker table.

    SELECT * FROM WORKER 
    WHERE FIRST_NAME NOT IN ('Vipul', 'Satish');

-- Q-15. Write an SQL query to print details of Workers with DEPARTMENT name as "Admin*".

'*' --> MEANS ANY CHARACTER FOLLOW THIS (AFTER THIS ANY TYPE OF CARACHTER CAN EXISTS)

    SELECT * FROM WORKER 
    WHERE DEPARTMENT LIKE 'Admin%';

-- Q-16. Write an SQL query to print details of the Workers whose FIRST_NAME contains 'a'.

    SELECT * FROM WORKER
    WHERE FIRST_NAME LIKE '%a%';

-- Q-17. Write an SQL query to print details of the Workers whose FIRST_NAME ends with 'a'.

    SELECT * FROM WORKER
    WHERE FIRST_NAME LIKE '%a';

-- Q-18. Write an SQL query to print details of the Workers whose FIRST_NAME ends with 'h' and contains six alphabets.

    SELECT * FROM WORKER
    WHERE FIRST_NAME LIKE '%h' AND LENGTH(FIRST_NAME) = 6;
    -- or 
    -- by preceding 5 underscore
    SELECT * FROM WORKER
    WHERE FIRST_NAME LIKE '_____h';

-- Q-19. Write an SQL query to print details of the Workers whose SALARY lies between 100000 and 500000.

    SELECT * FROM WORKER
    WHERE SALARY BETWEEN 100000 AND 500000;

-- Q-20. Write an SQL query to print details of the Workers who have joined in Feb'2014.

    SELECT * FROM WORKER 
    WHERE YEAR(JOINING_DATE) = 2014 AND MONTH(JOINING_DATE) = 02;

    -- if exact date is known
    SELECT * FROM WORKER 
    WHERE DATE(JOINING_DATE) = '2014-02-20';

-- Q-21. Write an SQL query to fetch the count of employees working in the department 'Admin'.

    SELECT DEPARTMENT,COUNT(*) AS EMPLOYEE_COUNT 
    FROM WORKER
    WHERE DEPARTMENT = 'Admin';


-- Q-22. Write an SQL query to fetch worker full names with salaries >= 50000 and <= 100000.

    SELECT CONCAT_WS(' ',FIRST_NAME, LAST_NAME) AS FULL_NAME, SALARY  
    FROM WORKER
    WHERE SALARY BETWEEN 50000 AND 100000;

-- Q-23. Write an SQL query to fetch the no. of workers for each department in the descending order.

    -- faced problem while solving
    SELECT DISTINCT DEPARTMENT, COUNT(WORKER_ID) AS NO_OF_WORKER 
    FROM WORKER
    GROUP BY DEPARTMENT
    ORDER BY NO_OF_WORKER;

<img width="937" height="701" alt="image" src="https://github.com/user-attachments/assets/e0186eac-b3c9-4a8b-90d7-9d9dd97bef60" />

<img width="947" height="516" alt="image" src="https://github.com/user-attachments/assets/38d54e3c-7cc2-4d04-a00e-80ba4f2fe516" />

<img width="933" height="418" alt="Screenshot 2026-12-14 164204" src="https://github.com/user-attachments/assets/27229a35-1814-42bc-bf8a-90bddd9c57c7" />





-- Q-24. Write an SQL query to print details of the Workers who are also Managers.

    -- first time didn't understand that here I hava to 
    -- apply INNER JOIN
    SELECT W.*, T.WORKER_TITLE FROM WORKER W
    INNER JOIN TITLE T 
    WHERE W.WORKER_ID = T.WORKER_REF_ID 
    AND T.WORKER_TITLE = 'Manager';

-- Q-25. Write an SQL query to fetch number (more than 1) of same titles in the ORG of different types.

    SELECT WORKER_TITLE,COUNT(WORKER_TITLE) AS COUNT 
    FROM TITLE
    GROUP BY  WORKER_TITLE
    HAVING COUNT > 1;

-- Q-26. Write an SQL query to show only odd rows from a table.

    -- only odd rows
    SELECT * FROM WORKER   
    WHERE MOD(WORKER_ID,2) != 0;
    -- or
    SELECT * FROM WORKER   
    WHERE MOD(WORKER_ID,2) <> 0;

-- Q-27. Write an SQL query to show only even rows from a table.

    SELECT * FROM WORKER   
    WHERE MOD(WORKER_ID,2) = 0;

-- Q-28. Write an SQL query to clone a new table from another table.

    #USING BOTH QUERIES WE CAN CLONE A TABLE 
    
    -- to create clone table without data means only shema
    CREATE TABLE WORKER_CLONE LIKE WORKER;
    -- to insert all data of worker table int worker_clone 
    INSERT INTO WORKER_CLONE SELECT * FROM WORKER;

-- Q-29. Write an SQL query to fetch intersecting records of two tables.

    #intersect,union and minus
    #used for only those tables 
    #who has common attributes
    -- intersect
    SELECT W.* FROM WORKER W
    INNER JOIN WORKER_CLONE
    USING (WORKER_ID);

-- Q-30. Write an SQL query to show records from one table that another table does not have.

    -- minus
    SELECT W.* FROM WORKER W
    LEFT JOIN WORKER_CLONE WC
    USING (WORKER_ID) 
    WHERE WC.WORKER_ID IS NULL;

-- Q-31. Write an SQL query to show the current date and time.

    -- current date ( only )
    SELECT curDATE();
    -- for current date & time
    SELECT NOW();

-- Q-32. Write an SQL query to show the top n (say 5) records of a table order by descending salary.

    -- top n highest salary 
    SELECT * FROM WORKER
    ORDER BY SALARY DESC LIMIT 5;

-- Q-33. Write an SQL query to determine the nth (say n=5) highest salary from a table.

    -- n_th highest salary 
    -- you can also do it by co-related sub query
    SELECT * FROM WORKER
    ORDER BY SALARY DESC LIMIT 4,1;

-- Q-34. Write an SQL query to determine the 5th highest salary without using LIMIT keyword.

    -- n_th highest salary ( co-related sub query )
    SELECT * FROM WORKER W1
    WHERE 5 = ( SELECT COUNT(SALARY) FROM WORKER W2
    WHERE W2.SALARY >= W1.SALARY );
    -- or
    SELECT * FROM WORKER w1
    WHERE 5 = ( SELECT COUNT(w2.SALARY) FROM WORKER w2
    WHERE w2.SALARY >= w1.SALARY );
    -- or
    -- this is better one may be
    SELECT * FROM WORKER w1
    WHERE 4 = ( SELECT COUNT(DISTINCT w2.SALARY) FROM WORKER w2
    WHERE w2.SALARY >= w1.SALARY );

-- Q-35. Write an SQL query to fetch the list of employees with the same salary.

    -- equal salary ( co-related sub query)
    SELECT * FROM WORKER w1
    WHERE 1 < ( SELECT COUNT(SALARY) FROM WORKER W2 #u can use COUNT(w2.SALARY)
    WHERE w2.SALARY = w1.SALARY );
    -- or
    SELECT w1.* FROM WORKER w1, WORKER w2
    WHERE w2.SALARY = w1.SALARY AND w1.WORKER_ID != w2.WORKER_ID;

-- Q-36. Write an SQL query to show the second highest salary from a table.

    -- n_th highest salary ( co-related sub query )
    SELECT MAX(SALARY) AS 2ND_HIGHEST_SALARY 
    FROM WORKER
    WHERE SALARY NOT IN (SELECT MAX(SALARY) 
    FROM WORKER);

-- Q-37. Write an SQL query to show one row twice in results from a table.

    -- to single row twice
    SELECT * FROM WORKER
    UNION ALL
    SELECT * FROM WORKER ORDER BY WORKER_ID;

-- Q-38. Write an SQL query to list worker_id who does not get bonus.

    SELECT w.WORKER_ID FROM WORKER w
    LEFT JOIN BONUS b
    ON w.WORKER_ID = b.WORKER_REF_ID
    WHERE b.WORKER_REF_ID IS NULL;
    
    -- or (by sub query )
    SELECT WORKER_ID FROM WORKER WHERE WORKER_ID 
    NOT IN (SELECT WORKER_REF_ID FROM BONUS);

-- Q-39. Write an SQL query to fetch the first 50% records from a table.

    SELECT * FROM WORKER 
    WHERE WORKER_ID <= ( SELECT COUNT(WORKER_ID)/2 
    FROM WORKER );

-- Q-40. Write an SQL query to fetch the departments that have less than 4 people in it.

    -- struggled to solve this
    SELECT DEPARTMENT, COUNT(DEPARTMENT) AS depCOUNT 
    FROM WORKER GROUP BY DEPARTMENT HAVING depCOUNT < 4;

-- Q-41. Write an SQL query to show all departments along with the number of people in there.

-- Q-42. Write an SQL query to show the last record from a table.

-- Q-43. Write an SQL query to fetch the first row of a table.

-- Q-44. Write an SQL query to fetch the last five records from a table.

-- Q-45. Write an SQL query to print the name of employees having the highest salary in each department.

-- Q-46. Write an SQL query to fetch three max salaries from a table.

-- Q-47. Write an SQL query to fetch three min salaries from a table.

-- Q-48. Write an SQL query to fetch nth max salaries from a table.

-- Q-49. Write an SQL query to fetch departments along with the total salaries paid for each of them.

-- Q-50. Write an SQL query to fetch the names of workers who earn the highest salary.






