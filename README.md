# Ex.05 Complex Problem: Restaurant Website
## Date: 04-11-26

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
        <title> FRESH & FLAVOUR</title>
         <link href="home.css" rel="stylesheet">
    </head> 

    <body>
            <h2 class = "name"> FRESH & FLAVOUR</h2>

        <div class="logo">
            <img src="logo.png">
        </div>
        <hr>

       <div class="items">
          <a href="home.html">HOME -</a>
           <a href="menu.html">MENU -</a>
          <a href="admin.html">ADMINISTRATION -</a>
          <a href="contact.html">CONTACT</a>
       </div> 
        </body>
        <footer>
            <p>SANJAY R(26009894)</p>
        </footer>
 
</html>
```
Home.css
```
body {
    background-image: url("hot coffee.jpg");
    background-size: cover;
    background-position: center;
    background-repeat: no-repeat;
    background-attachment: fixed;
    min-height: 10vh;
    margin: 0;
}
.logo img
{
    width: 150px;
    height: auto;
    position: absolute;
    top: -370px;
    left: 1720px;
}

h1{
    font-size: 50px;
    font-weight: bolder;
    position: absolute;
    top: -650px;
    left: 450px;
}

h2{
    font-size:160px;
    font-weight: bold;
    position: relative;
    top: -150px;
    left: 10px;
    text-align: center;
    color:  gold;
    font-style: italic;
    letter-spacing: 3px;
    border-bottom: 20px ;
}

p{
    font-size: 35px;
    font-weight: lighter;
    position: relative;
    left: 12px;
}
hr{
    color: maroon;
    position: relative;
    bottom: 380px;
   
}
.items {
    font-weight: bold;
    font-size: 35px;
    position: relative;
    left: 0;
    top: -250px;
    letter-spacing: 3px;
    word-spacing: 6px;
    background-color: white;
    display: block;
    width: 100%;
    text-align: center;
    padding: 12px 0;
    box-sizing: border-box;
}

.items a {
    text-decoration: none;
    color: black;
    margin: 0 12px;
}

html, body {
    min-height: 100%;
    margin: 0;
}

body {
    min-height: 100vh;
    display: flex;
    flex-direction: column;
}

footer {
    margin-top: auto;
    width: 100%;
    background-color: gainsboro;
    color: brown;
    text-align: center;
    padding: 15px 0;
    font-size: 25px;
}

footer p {
    margin: 0;
}
```
Menu.html
```


<html>
    <head>
        <title>Menu</title>
        <link href="menu.css" rel="stylesheet">
    </head>

            
    <body>

      <h2 class = "name">MENU</h2>
        
        <div class="items">
          <a href="home.html">HOME -</a>
           <a href="menu.html">MENU -</a>
          <a href="admin.html">ADMINISTRATION -</a>
          <a href="contact.html">CONTACT</a>
       </div> 

       <div class="menuf">
        <div class="food">
            <img src="br.jpg">
                <h3>Chicken Briyani</h3>
                <h4>Price=200</h4>
            </div>
            <div class="food">
                <img src="naan.jpg">
                <h3>Naan</h3>
                <h4> Price=150</h4>
            </div>
            <div class="food">
                <img src="panner.jpg">
                <h3>Pannner masala</h3>
                <h4> Price=150</h4>
            </div>
            <div class="food">
                <img src="veg meal.jpg">
                <h3>Veg meal</h3>
                <h4> Price=200</h4>
            </div>
            <div class="food">
                <img src="pan cake.jpg">
                <h3>Pan Cake</h3>
                <h4> Price=100</h4>
            </div>
            <div class="food">
                <img src="masala dosa.jpg">
                <h3>Masala Dosa</h3>
                <h4>Price=100</h4>
            </div>
       </div>

    </body>
    <footer>
            <p>SANJAY R(26009894)</p>
        </footer>
</html>
```
Menu.css
```
body{
    background-image:url("hot coffee.jpg");
    position: absolute;
    background-size: cover;
    background-repeat: no-repeat;
    bottom: 80px;
    
}
h2
{
    
    font-weight: bold;
    font-size: 130px;
    position: relative;
    left: 200px;
    top: 100px;
    letter-spacing: 10px;
    color: gold;

}

.items{
        font-weight: bold;
    font-size: 35px;
    position: relative;
    left: 980px;
    top: -90px;
    letter-spacing: 3px;
    word-spacing: 6px;
    background-color: rgb(224, 224, 172);
}
.items a{
    text-decoration: none;
    color: black;
}

.menuf {
    display: flex;
    gap: 35px;
    width: 150%;
    margin: 100px;
}

.food {
    background-color:rgb(224, 224, 172);
    padding: 36px;
    text-align: center;
    border-radius: 8px;
    
}
.food img {
    width: 202px;
    height: 240px;
    object-fit: cover;
}

footer p{
    text-align: center;
    color: brown;
    background: gainsboro;
    margin-bottom: 1%;
    top: 40px;
    width:1950px;
    font-size: 30px;
}


```
Admin.html
```
<html>
    <head>
        <title>Menu</title>
        <link href="admin.css" rel="stylesheet">
    </head>

            
    <body>

      <h2 class = "name">ADMINISTRATION TEAM</h2>
        
        <div class="items">
          <a href="home.html">HOME -</a>
           <a href="menu.html">MENU -</a>
          <a href="admin.html">ADMINISTRATION -</a>
          <a href="contact.html">CONTACT</a>
       </div> 

       <div class="Admin">
        <div class="Position">
            <img src="SAN.jpeg"restweb>
                <h3>SANJAY </h3>
                <h4>CEO</h4>
            </div>
            <div class="Position">
                <img src="ss.jpg">
                <h3>SADIE SINK</h3>
                <h4>CHAIR PERSON</h4>
            </div>
            <div class="Position">
                <img src="thor.jpg">
                <h3>THOR</h3>
                <h4>OPERATION MANAGER</h4>
            </div>
            <div class="Position">
                <img src="widow.jpg">
                <h3>WIDOW</h3>
                <h4>HR MANAGER</h4>
            </div>
            <div class="Position">
                <img src="doom.webp">
                <h3>DOOM</h3>
                <h4>EXECUTIVE CHEF</h4>
            </div>
            <div class="Position">
                <img src="wanda.jpg">
                <h3>WANDA</h3>
                <h4>CUSTOMER SERVICE MANAGER</h4>
            </div>
       </div>

    </body>
    <footer>
            <p>SANJAY R(26009894)</p>
        </footer>
</html>
```
Admin.css
```
body{
    background-image:url("hot coffee.jpg");
    position: absolute;
    background-size: cover;
    background-repeat: no-repeat;
    bottom: 80px;
    
}
h2
{
    
    font-weight: bold;
    font-size: 120px;
    position: relative;
    left: 200px;
    top: 200px;
    letter-spacing: 10px;
    color: gold;

}

.items{
        font-weight: bold;
    font-size: 35px;
    position: relative;
    left: 800px;
    top: -100px;
    letter-spacing: 3px;
    word-spacing: 6px;
    background-color: rgb(224, 224, 172);
    display: inline;
}
.items a{
    text-decoration: none;
    color: black;
}

.Admin {
    display: flex;
    gap: 35px;
    width: 150%;
    margin: 100px;
}

.Position {
    background-color:rgb(232, 232, 161);
    padding: 15px;
    text-align: center;
    border-radius: 8px;
}
.Position img {
    width: 230px;
    height: 300px;
    object-fit: cover;
}
footer p{
    text-align: center;
    color: brown;
    background: gainsboro;
    margin-bottom: 1%;
    top: 40px;
    width:1950px;
    font-size: 30px;
}


```
Contact.html
```
<html>
    <head>
        <title>CONTACT</title>
        <link href="contact.css" rel="stylesheet">
    </head>
    <body>
    <h1>CONTACT</h1>
      <div class="items">
          <a href="home.html">HOME -</a>
           <a href="menu.html">MENU -</a>
          <a href="admin.html">ADMINISTRATION -</a>
          <a href="contact.html">CONTACT</a>
       </div> 
 
    <h2><b>Visit us at:</b></h2> 
    <p>Place, Gandhi Nagar, Chennai.</p>
    <h2><b>Phone:</b></h2>
    <p>+91 9000001678</p>
    <h2><b>Email:</b></h2>
    <p>freshflavour1826@gmail.com</p>
    </body>
    <footer>
            <p>SANJAY R(26009894)</p>
        </footer>


</html>

```
Contact.css
```
body{
    background-image:url("hot coffee.jpg");
    position: absolute;
    background-size: cover;
    background-repeat: no-repeat;
    bottom: 80px;
    
}
h1
{
    
    font-weight: bold;
    font-size: 120px;
    position: relative;
    left: 100px;
    top: 130px;
    letter-spacing: 10px;
    color:  gold;

}

.items{
        font-weight: bold;
    font-size: 35px;
    position: relative;
    left: 980px;
    top: -150px;
    letter-spacing: 3px;
    word-spacing: 6px;
    background-color: rgb(224, 224, 172);;
}
.items a{
    text-decoration: none;
    color:black;
}

h2{
    text-align: left;
    font-style: oblique;
    font-size: 50px;
    color: rgb(51, 115, 145);
    position: relative;
    text-shadow: 3px 3px 0px lightblue;

}
p{
    text-align: left;
    font-family: 'Times New Roman', Times, serif;
    color: white;
    font-size: 30px;
    display: inline;
    text-shadow: 2px 1px 0px white;
    position:relative;
    bottom: 40px;


}
footer p{
    text-align: center;
    color: brown;
    background: gainsboro;
    margin-bottom: 1%;
    top: 40px;
    width:1950px;
    display: block;
}
```
## OUTPUT:
Home.html
![alt text](image-1.png)
Menu.html
![alt text](image-2.png)
Admin.html
![alt text](image-3.png)
Contact.html
![alt text](image-4.png)

## RESULT:
The program for designing static Restaurant website using HTML and CSS is completed successfully.
