# Ex.05 Complex Problem: Restaurant Website
## Date: 13-12-2026

## AIM:
To develop a static Restaurant website to display the food items and services provided by them.

## DESIGN STEPS:

### Step 1:
Requirement collection.

### Step 2:
Creating the layout using HTML and CSS.

### Step 3:
Updating the sample content.

### Step 4:
Choose the appropriate style and color scheme.

### Step 5:
Validate the layout in various browsers.

### Step 6:
Validate the HTML code.

### Step 7:
Publish the website in Localhost.

## PROGRAM:
Home.html
```
<html>
<head>
  <title>Home - High Feast</title>
  <link rel="stylesheet" href="home.css">
</head>
<body>
  <header>
      <a href="home.html">HOME</a>
      <a href="menu.html">MENU</a>
      <a href="admin.html">ADMIN</a>
      <a href="contact.html">CONTACT</a>
  </header>
  <div class="content">
    <h1>FOOD BITES</h1>
    <h2>The taste of Tamil Nadu!</h2>
    <p>"South Indian Heritage on Every Plate"</p>
  </div>
  
    
  

  <footer>
    <p>&copy; SANJAY R - 26009894</p>
  </footer>

</body>
</html>
```
Home.css
```
header{
    position: fixed;
    display: flex;
    background-color: cyan;
    top: 0;
    left: 0;
    width: 100%;
    padding: 10px ;
}

body{
    background-color: rgb(173, 196, 230);
    background-image:url("hot coffee.jpg");
}

h1{
    text-align: center;
    color: white;
    font-size: 500%;
}
header a{
    flex: 1;
    text-align: center;
    text-decoration: none;
    color:black;
}

.content{
    display: flex;
    flex-direction: column;
    align-items: center;
    text-align: center;
    padding-top: 20px;
    color: white;
    font-size: 150%;
}

.photos{
    display: flex;
    justify-content: center;
    margin-top: 20px;
}

.photos img{
    width: 500px;
    height: 250px;
}

footer{
    position: fixed;
    bottom: 0;
    left: 0;
    width: 100%;
    background-color: cyan;
    text-align: center;
    padding: 2px;
}
```
Menu.html
```


<html>
<head>
  <title>Menu - FOOD BITES</title>
  <link rel="stylesheet" href="menu.css">
</head>
<body>
  <header>
    <a href="home.html">HOME</a>
    <a href="menu.html">MENU</a>
    <a href="admin.html">ADMIN</a>
    <a href="contact.html">CONTACT</a>
  </header>
  <h1>Menu</h1>
  <div class="container">
    <div class="card">
      <img src="naan.jpg">
      <h3>NAAN</h3>
      <p>Rs. 60</p>
    </div>
    <div class="card">
      <img src="pan cake.jpg">
      <h3>PAN CAKE</h3>
      <p>Rs.50</p>
    </div>
    <div class="card">
      <img src="panner.jpg">
      <h3>PANNER</h3>
      <p>Rs.100</p>
    </div>
    <div class="card">
      <img src="veg meal.jpg">
      <h3>VEG MEAL</h3>
      <p>Rs. 150</p>
    </div>
  </div>

  <footer>&copy; SANJAY R - 26009894 </footer>

</body>
</html>
```
Menu.css
```
header{
    position: fixed;
    display: flex;
    background-color: cyan;
    top: 0;
    left: 0;
    width: 100%;
    padding: 10px ;
}

header a{
    flex: 1;
    text-align: center;
    text-decoration: none;
    color: black;
}
body{
    background-color: lightblue;
    background-image:url("hot coffee.jpg");
}

h1{
    text-align: center;
    margin-top: 100px;
    color:white;
    font-size: 500%;
}

.container{
    display: flex;
    flex-wrap: wrap;
    justify-content: center;
    align-items: center;
    width: 100%;
    margin-top: 100px;
    gap: 50px;
}

.card{
    width: 200px;
    text-align: center;
    padding: 20px;
    background-color: white;
}

.card img{
    width: 100%;
    height: 150px;
}

footer{
    position: fixed;
    bottom: 0;
    left: 0;
    width: 100%;
    background-color: cyan;
    text-align: center;
    padding: 2px;
}

```
Admin.html
```
<html>
<head>
  <title>Administration - FOOD BITES</title>
  <link rel="stylesheet" href="admin.css">
</head>
<body>

  <header>
    <a href="home.html">HOME</a>
    <a href="menu.html">MENU</a>
    <a href="admin.html">ADMIN</a>
    <a href="contact.html">CONTACT</a>
  </header>

  <h1>Administration Team</h1>
  <div class="container">
    <div class="card">
      <img src="SAN.jpeg">
      <h3>SANJAY</h3>
      <p>Manager</p>
    </div>
    <div class="card">
      <img src="thor.jpg">
      <h3>THOR</h3>
      <p>Head Chef</p>
    </div>
    <div class="card">
      <img src="ss.jpg">
      <h3>SADIE SINK</h3>
      <p>Waiter</p>
    </div>
    <div class="card">
      <img src="widow.jpg">
      <h3>WIDOW</h3>
      <p>Cashier</p>
    </div>
  </div>

  <footer>
    <p>&copy; SANJAY R - 26009894</p>
  </footer>

</body>
</html>
```
Admin.css
```
header{
    position: fixed;
    display: flex;
    background-color: cyan;
    top: 0;
    left: 0;
    width: 100%;
    padding: 10px ;
}

header a{
    flex: 1;
    text-align: center;
    text-decoration: none;
    color: black;
}

body{
    background-image:url("hot coffee.jpg");
    background-color: lightblue;
}

h1{
    text-align: center;
    margin-top: 100px;
    color: white;
    font-size: 500%;
}

.container{
    display: flex;
    flex-wrap: wrap;
    justify-content: center;
    align-items: center;
    width: 100%;
    margin-top: 100px;
    gap: 50px;
}

.card{
    width: 200px;
    text-align: center;
    padding: 20px;
    background-color: white;
    padding: 10px;
}

.card img{
    width: 100%;
    height: 200px;
}


footer{
    position: fixed;
    bottom: 0;
    left: 0;
    width: 100%;
    background-color: cyan;
    text-align: center;
    padding: 2px;
}

```
Contact.html
```
<html>
<head>
  <title>Contact - FOOD BITES</title>
  <link rel="stylesheet" href="contact.css">
</head>
<body>
  <header>
    <a href="home.html">HOME</a>
    <a href="menu.html">MENU</a>
    <a href="admin.html">ADMIN</a>
    <a href="contact.html">CONTACT</a>
  </header>

  <h1>Contact</h1>

  <div class="content">
    <h2>Visit us at:</h2>
    <p>High Feast<br>
    15, High Street,<br>
    ANNA NAGAR, EC1A1BB<br>
    CHENNAI</p>
  
    <h2>Phone:</h2>
    <p>+91 9000007641</p>

    <h2>Email ID:</h2>
    <p><a href="FOODBITES@gmail.com">FOODBITES@gmail.com</a></p>
  </div>

  <footer>
    <p>&copy; SANJAY R - 2609894</p>
  </footer>

</body>
</html>
```
Contact.css
```
header{
    position: fixed;
    display: flex;
    background-color: cyan;
    top: 0;
    left: 0;
    width: 100%;
    padding: 10px ;
}

body{
    background-color: lightblue;
    background-image:url("hot coffee.jpg");
}

header a{
    flex: 1;
    text-align: center;
    text-decoration: none;
    color: black;
}

h1{
    text-align: center;
    margin-top: 70px;
    color:white;
    font-size: 500%;
}

.content{
    display: flex;
    flex-direction: column;
    align-items: left;
    text-align: left;
    padding: 20px;
    margin: 20px;
    color: white;
    font-size: 160%;
}

footer{
    position: fixed;
    bottom: 0;
    left: 0;
    width: 100%;
    background-color: cyan;
    text-align: center;
    padding: 2px;
}
```
## OUTPUT:
Home.html
![alt text](image-5.png)
Menu.html
![alt text](image-6.png)
Admin.html
![alt text](image-7.png)
Contact.html
![alt text](image-8.png)

## RESULT:
The program for designing static Restaurant website using HTML and CSS is completed successfully.
