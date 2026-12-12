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

------------------------------------TABLE QUERIES-------------------------------------------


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


----------------------------PRACTICE QUESTIONS--------------------------------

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


---------------------------------------------JOINS IN SQL-------------------------------------------------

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
----------------------------------------------------SET OPERATIONS--------------------------------------------------------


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


-----------------------------------------------------SUB QUERIES-----------------------------------------------------------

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


------------------------------------------------------VIEW IN SQL------------------------------------------------------------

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



---------------------------------------------COMMON SQL QUERIS FOR INTERVIEWS (TOP 50 QUE + 1)-----------------------------------------------------

-----------------DATABASE NAME --> ORG-----------------

<img width="947" height="390" alt="image" src="https://github.com/user-attachments/assets/42804ee4-9277-471b-b396-c98c0dbaf346" />

<img width="751" height="380" alt="image" src="https://github.com/user-attachments/assets/746fd4ba-42c2-4706-896c-e915c551a28f" />

<img width="765" height="325" alt="image" src="https://github.com/user-attachments/assets/3207aaeb-116a-42f2-9ab8-0a56409561eb" />




-- Q-1. Write an SQL query to fetch "FIRST_NAME" from Worker table using the alias name as <WORKER_NAME>.

-- Q-2. Write an SQL query to fetch "FIRST_NAME" from Worker table in upper case.

-- Q-3. Write an SQL query to fetch unique values of DEPARTMENT from Worker table.

-- Q-4. Write an SQL query to print the first three characters of FIRST_NAME from Worker table.

-- Q-5. Write an SQL query to find the position of the alphabet ('b') in the first name column 'Amitabh' from Worker table.

-- Q-6. Write an SQL query to print the FIRST_NAME from Worker table after removing white spaces from the right side.

-- Q-7. Write an SQL query to print the DEPARTMENT from Worker table after removing white spaces from the left side.

-- Q-8. Write an SQL query that fetches the unique values of DEPARTMENT from Worker table and prints its length. 

-- Q-9. Write an SQL query to print the FIRST_NAME from Worker table after replacing 'a' with

-- Q—10. Write an SQL query to print the FIRST_NAME and LAST_NAME from Worker table into a single column COMPLETE_NAME, space char should separate them.

-- Q-11. Write an SQL query to print alt Worker details from the Worker table order by FIRST NAME Ascending.

-- Q-12. Write an SQL query to print all Worker details from the Worker table order by FIRST_NAME Ascending and DEPARTMENT Descending.

-- Q-13. Write an SQL query to print details for Workers with the first name as "Vipul" and "Satish" from Worker table.

-- Q-14. Write an SQL query to print details of workers excluding first names, "Vipul" and "Satish" from Worker table.

-- Q-15. Write an SQL query to print details of Workers with DEPARTMENT name as "Admin*".

-- Q-16. Write an SQL query to print details of the Workers whose FIRST_NAME contains 'a'.

-- Q-17. Write an SQL query to print details of the Workers whose FIRST_NAME ends with 'a'.

-- Q-18. Write an SQL query to print details of the Workers whose FIRST_NAME ends with 'h' and contains six alphabets

-- Q-19. Write an SQL query to print details of the Workers whose SALARY lies between 100000 and 500000.

-- Q-20. Write an SQL query to print details of the Workers who have joined in Feb'2014.

-- Q-21. Write an SQL query to fetch the count of employees working in the department 'Admin'.

-- Q-22. Write an SQL query to fetch worker full names with salaries >= 50000 and <= 100000.

-- Q-23. Write an SQL query to fetch the no. of workers for each department in the descending order.

-- Q-24. Write an SQL query to print details of the Workers who are also Managers.

-- Q-25. Write an SQL query to fetch number (more than 1) of same titles in the ORG of different types.

-- Q-26. Write an SQL query to show only odd rows from a table.

-- Q-27. Write an SQL query to show only even rows from a table.

-- Q-28. Write an SQL query to clone a new table from another table.

-- Q-29. Write an SQL query to fetch intersecting records of two tables.

-- Q-30. Write an SQL query to show records from one table that another table does not have.

-- Q-31. Write an SQL query to show the current date and time.

-- Q-32. Write an SQL query to show the top n (say 5) records of a table order by descending salary.

-- Q-33. Write an SQL query to determine the nth (say n=5) highest salary from a table.

-- Q-34. Write an SQL query to determine the 5th highest salary without using LIMIT keyword.

-- Q-35. Write an SQL query to fetch the list of employees with the same salary.

-- Q-36. Write an SQL query to show the second highest salary from a table.

-- Q-37. Write an SQL query to show one row twice in results from a table.

-- Q-38. Write an SQL query to list worker_id who does not get bonus.

-- Q-39. Write an SQL query to fetch the first 50% records from a table.

-- Q-40. Write an SQL query to fetch the departments that have less than 4 people in it.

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






SQL functions are grouped into categories based on how they process data—ranging from single-row scalar operations to multi-row aggregate and window calculations. Because there are hundreds of functions across different database engines (like MySQL, PostgreSQL, SQL Server, and Oracle), they are best understood by their core functional categories.

1. Aggregate Functions

Aggregate functions compute a single summary value from a set of rows, often used alongside GROUP BY.

• COUNT(). Returns the total number of rows or non-null values.

• SUM(). Calculates the total sum of a numeric column.

• AVG(). Returns the average value of a numeric group.

• MIN() / MAX(). Finds the lowest or highest value in a set.






2. Window (Analytic) Functions

Window functions perform calculations across a set of table rows related to the current row without collapsing them into a single output row.

• ROW_NUMBER(). Assigns a unique sequential integer to each row within a partition.

• RANK() / DENSE_RANK(). Assigns a rank to each row based on order, either leaving gaps for ties (RANK) or keeping numbers consecutive (DENSE_RANK).

• LEAD() / LAG(). Accesses data from a subsequent or preceding row without needing a self-join.

• NTILE(). Distributes rows into a specified number of roughly equal buckets.






3. String (Character) Functions

String functions manipulate, format, and extract information from text data.

• CONCAT() / CONCAT_WS(). Joins two or more strings together, optionally with a separator.

• SUBSTRING() / SUBSTR(). Extracts a specific portion of a text string.

• UPPER() / LOWER(). Converts all characters in a string to uppercase or lowercase.

• TRIM() / LTRIM() / RTRIM(). Removes leading, trailing, or both types of whitespace from a string.

• LENGTH() / LEN(). Returns the number of characters in a string.

• REPLACE(). Swaps all occurrences of a specified substring with a new substring.






4. Numeric (Math) Functions

Numeric functions perform mathematical operations on numeric inputs and return numeric values.

• ROUND(). Rounds a number to a specified number of decimal places.

• CEILING() / CEIL(). Rounds a number up to the nearest integer.

• FLOOR(). Rounds a number down to the nearest integer.

• ABS(). Returns the absolute (positive) value of a number.

• POWER() / SQRT(). Raises a number to a specified power or finds its square root.

• MOD(). Returns the remainder of a division operation.






5. Date and Time Functions

Date functions retrieve, format, and calculate intervals between date and time values.

• NOW() / GETDATE() / SYSDATE. Returns the current system date and time (syntax varies by database).

• DATEADD() / ADDDATE(). Adds a specific time or date interval to a given date.

• DATEDIFF(). Calculates the difference between two dates.

• EXTRACT() / DATEPART(). Pulls out a single part of a date, such as the year, month, or day.






6. Conversion and Conditional Functions

These functions handle data type transformations and null/conditional logic.

• CAST() / CONVERT(). Changes a value from one data type to another (e.g., text to integer).

• COALESCE(). Evaluates arguments in order and returns the first non-null value.

• NULLIF(). Returns NULL if two expressions are equal; otherwise, it returns the first expression.

• CASE / IIF(). Evaluates conditions and returns a result when the first condition is met.



For deeper vendor-specific lists, consult the official Microsoft SQL Server Function Reference or the W3Schools SQL Function Guide.

<img width="841" height="321" alt="image" src="https://github.com/user-attachments/assets/4a0a7c2a-2832-4060-b2ce-4472c44e8bca" />

<img width="866" height="417" alt="image" src="https://github.com/user-attachments/assets/8fd5d53d-d397-4092-8f40-b2d272dcd56d" />

<img width="860" height="468" alt="image" src="https://github.com/user-attachments/assets/5b9e8feb-01e7-458e-b712-3ac4c6ef326e" />

<img width="845" height="411" alt="image" src="https://github.com/user-attachments/assets/029013b7-e0b9-4ecb-adbc-0326c1dcc6c1" />

<img width="867" height="356" alt="image" src="https://github.com/user-attachments/assets/e2e20520-4d48-42a8-b6f3-7529be71a91d" />

<img width="858" height="377" alt="image" src="https://github.com/user-attachments/assets/297319ea-f591-4f21-8776-154c556b3ce6" />

<img width="855" height="607" alt="image" src="https://github.com/user-attachments/assets/04f089e1-2664-4b19-8831-68a66cc5ff8a" />

