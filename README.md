Host a Login Page on EC2 and Save to RDS (2-Tier Architecture)

🛠️ Tech Stack

Frontend: HTML

Backend: PHP

Database: Amazon RDS (MySQL)

Platform: Amazon EC2 (Ubuntu server)

Security Groups: Allow ports 80, 22, and 3306 in security groups

Step 1: Create RDS MySQL Database

Engine: MySQL

DB Name: LoginDB

Username: admin

Password: Test.1234..

Public Access: ✅ Yes

Endpoint Example:

login-db.cj4x7kld6rdb.ap-south-1.rds.amazonaws.com

Step 2: Configure RDS from EC2 (Optional)

Install MySQL Client on EC2:

sudo apt update -y

sudo apt install mysql-server -y

Connect to RDS from EC2:

mysql -h login-db.cj4x7kld6rdb.ap-south-1.rds.amazonaws.com -u admin -p

Create Database \& Table:

CREATE DATABASE LoginDB;



USE LoginDB;



CREATE TABLE users (

&#x20;   id INT AUTO\_INCREMENT PRIMARY KEY,

&#x20;   username VARCHAR(50) NOT NULL,

&#x20;   password VARCHAR(255) NOT NULL

);

Step 3: Setup EC2 Instance (Ubuntu)

sudo apt update -y

sudo apt install apache2 php libapache2-mod-php php-mysql -y

sudo systemctl start apache2

sudo systemctl enable apache2

sudo rm /var/www/html/index.html

📄 Step 4: Add HTML + PHP Code

✅ Save this as /var/www/html/index.php

<?php

session\_start();



$host = "rds.c7a0ge8ccl27.ap-south-1.rds.amazonaws.com";  // Replace RDS endpoint

$db\_user = "admin";  // Replace DB master username

$db\_pass = "5OvXbfTpoIlClznb6CKk";  // Replace DB master passwd

$db\_name = "LoginDB";  //Replace Database Name



$conn = new mysqli($host, $db\_user, $db\_pass, $db\_name);

if ($conn->connect\_error) {

&#x20;   die("Database connection failed: " . $conn->connect\_error);

}



// Register

if (isset($\_POST\["register"])) {

&#x20;   $username = $conn->real\_escape\_string($\_POST\['username']);

&#x20;   $password = $\_POST\['password'];



&#x20;   $check\_query = "SELECT \* FROM users WHERE username=?";

&#x20;   $stmt = $conn->prepare($check\_query);

&#x20;   $stmt->bind\_param("s", $username);

&#x20;   $stmt->execute();

&#x20;   $stmt->store\_result();



&#x20;   if ($stmt->num\_rows > 0) {

&#x20;       $error = "Username already exists!";

&#x20;   } else {

&#x20;       $query = "INSERT INTO users (username, password) VALUES (?, ?)";

&#x20;       $stmt = $conn->prepare($query);

&#x20;       $stmt->bind\_param("ss", $username, $password);

&#x20;       if ($stmt->execute()) {

&#x20;           $success = "Registration successful! You can now log in.";

&#x20;       } else {

&#x20;           $error = "Error: " . $stmt->error;

&#x20;       }

&#x20;   }

&#x20;   $stmt->close();

}



// Login

if (isset($\_POST\["login"])) {

&#x20;   $username = $conn->real\_escape\_string($\_POST\['username']);

&#x20;   $password = $\_POST\['password'];



&#x20;   $query = "SELECT password FROM users WHERE username=?";

&#x20;   $stmt = $conn->prepare($query);

&#x20;   $stmt->bind\_param("s", $username);

&#x20;   $stmt->execute();

&#x20;   $result = $stmt->get\_result();



&#x20;   if ($result->num\_rows > 0) {

&#x20;       $row = $result->fetch\_assoc();

&#x20;       if ($password == $row\['password']) {

&#x20;           $\_SESSION\['username'] = $username;

&#x20;       } else {

&#x20;           $error = "Invalid username or password!";

&#x20;       }

&#x20;   } else {

&#x20;       $error = "Invalid username or password!";

&#x20;   }

}



if (isset($\_GET\["logout"])) {

&#x20;   session\_destroy();

&#x20;   header("Location: index.php");

&#x20;   exit();

}

?>



<!-- HTML Section -->

<!DOCTYPE html>

<html lang="en">

<head>

&#x20;   <meta charset="UTF-8">

&#x20;   <title>Login \& Register</title>

&#x20;   <style>

&#x20;       body { font-family: Arial; background: #f4f4f4; padding: 50px; text-align: center; }

&#x20;       .container { background: #fff; padding: 20px; border-radius: 10px; width: 300px; margin: auto; box-shadow: 0 0 10px gray; }

&#x20;       input { width: 90%; padding: 8px; margin: 6px 0; border-radius: 4px; border: 1px solid gray; }

&#x20;       .btn { background: blue; color: white; padding: 10px; border: none; width: 100%; cursor: pointer; }

&#x20;       .btn:hover { background: darkblue; }

&#x20;       .logout-btn { background: red; padding: 8px; color: white; border: none; cursor: pointer; }

&#x20;       .error { color: red; }

&#x20;       .success { color: green; }

&#x20;   </style>

</head>

<body>



<?php if (isset($\_SESSION\['username'])): ?>

&#x20;   <div class="container">

&#x20;       <h1>Welcome, <?php echo $\_SESSION\['username']; ?>!</h1>

&#x20;       <p>You have successfully logged in.</p>

&#x20;       <a href="index.php?logout=true" class="logout-btn">Logout</a>

&#x20;   </div>

<?php else: ?>

&#x20;   <div class="container">

&#x20;       <h2>Login</h2>

&#x20;       <?php if (isset($error)) echo "<p class='error'>$error</p>"; ?>

&#x20;       <form method="POST">

&#x20;           <input type="text" name="username" placeholder="Enter Username" required><br>

&#x20;           <input type="password" name="password" placeholder="Enter Password" required><br>

&#x20;           <input type="submit" class="btn" name="login" value="Login">

&#x20;       </form>



&#x20;       <h2>Register</h2>

&#x20;       <?php if (isset($success)) echo "<p class='success'>$success</p>"; ?>

&#x20;       <form method="POST">

&#x20;           <input type="text" name="username" placeholder="Enter Username" required><br>

&#x20;           <input type="password" name="password" placeholder="Enter Password" required><br>

&#x20;           <input type="submit" class="btn" name="register" value="Register">

&#x20;       </form>

&#x20;   </div>

<?php endif; ?>



</body>

</html>

✅ To Verify

Login into Mysql and check the table



use LoginDB;

select \* from users;

📁 Folder Structure

/var/www/html/

├── index.php      # Contains both frontend and backend code`

Troubleshooting

Check Apache logs for errors:

sudo tail -f /var/log/apache2/error.log

## Screenshots

![Login Page](screenshots/login-page.png)
![EC2](screenshots/EC2.png)
![RDS](screenshots/database.png)
