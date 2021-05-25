### Introduction to SQL Injection 

It is one of the most frequently used on-line strikes.    
The major objective of an [SQL Injection](https://www.tutorialandexample.com/what-is-sql-injection/) is to get access to the database of a web site.  So, to get an SQL injection to work, one needs a web program that's connected to a database.   

Since the database contains all of the data including the administrator password i.e., the login password of the owner, the attacker of the web site can access the admin page to edit the website by filling a web form.  

The web-form contains username and passwords.  When the user inputs something in the input area of the internet form, the SQL SELECT query is applied on the database.   If the inputs have been matched, then user gets the access else the access will be denied to the user.  There are particular websites that don't have the mechanism to block any other input signal.  

Such sites are vulnerable to **SQL injection**.  In cases like this, any SQL query may be fed as input and the system will execute it.  For instance, the attacker can enter a query to download the whole database, delete the database, then modify the database and produce the condition always correct.  

If a password condition is made consistently accurate, so no issues if any password is entered.  For your password, system accessibility the ones which are stored in the database, but if a question is made to drop the password table in the database, the system will start to shoot any password.  This manner, the attacker could get access to this database readily.  He can understand all the passwords of all those people logged into the website, the various tables and their contents, the internal structure of the website and any other information related to the website. 
 
This method is named SQL injection where you inject a question to the database to control it and gain unauthorized access to it.   This is the most dangerous type of site attack for an SQL based database.  One way to stop such attacks is to block the unnecessary inputs other than the usernames and passwords.   So avoid dynamic enter commands.  Prevent the database using web application firewall. 
 
In addition, do not reveal any confidential information regarding the site to anybody.  Websites may suffer massive data and monetary losses because of such SQL strikes.  

**Example: **
Suppose, there is a web application using a [database](https://www.javatpoint.com/what-is-database) connected to it.  This web application may be taking input from the consumer and keeping the info on the database or extracting the data in the database and displaying it to the user.

In cases, there is an SQL query or database query that's generated on the web application which is send into the database and this question is executed on the database and relevant information is returned back to the web application.  This is the way the normal scenario works.

Therefore, when the attacker utilizes SQL injection, he tries to control this database query so as to make it do something it is ideally not supposed to do.  So, the attacker alters the SQL query, manipulates it injects some malicious string from the SQL query and then make it do something in unauthorized manner.  So now the database query is manipulated by the attacker, then this malicious question is sent to the database, it's implemented there and the relevant results are returned.
This is known as **SQL injection**.   SQL attacks are something the attacker uses to take control on database servers.

### The best way to prevent SQL injection
**Avoid using dynamic SQL**
The inputs provided by the consumer shouldn't be directly put in the SQL query that will be operated on the database.  Instead of using dynamic SQL, an individual ought to use stored procedures, prepared statements and parameterized queries as they are safer as compared to dynamic SQL queries.
The type of information which will be given from the consumer must be properly matched and confirmed with the anticipated type.
**Sensitive information should not be in plaintext**
Before storing the confidential information such as passwords to the database, it should be suitably encrypted with hashes.  Salting has to be put on the encrypted hashes to deliver an extra layer of safety to the confidential information.
Database errors Shouldn't Be shown directly to the consumer Error information displayed to the attacker might help him to find details about the database.
