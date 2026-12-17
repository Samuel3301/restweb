# Ex.06 Complex Problem: Restaurant Website
## Date:17/12/2026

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
```
home (1).html


<html>
<head>
  <title>Menu</title>
  <link rel="stylesheet" href="menu (1).css">
</head>
<body>
  <div class="nav">
    <a href="home (1).html">HOME</a>
    <a href="menu (1).html">MENU</a>
    <a href="admin.html">ADMIN</a>
    <a href="contact.html ">CONTACT</a>
  </div>
  <h1><i>MENU</i></h1>

  <div class="menu-items">
    <div class="card">
        <img src="briyani.jpeg">
        <h2>biriyani</h2>
        <p>Rs.120</p>
    </div>
    <div class="card">
        <img src="coffee.jpeg">
        <h2>coffee</h2>
        <p>Rs.60</p>
    </div>
    <div class="card">
        <img src="dosa.jpeg">
        <h2>PannerDosa</h2>
        <p>Rs.70</p>
    </div>
    <div class="card">
        <img src="gravy.jpeg">
        <h2>gravy</h2>
        <p>Rs. 120</p>
    </div>
    <div class="card">
        <img src="meal.jpeg">
        <h2>meal</h2>
        <p>Rs.170</p>
    </div>
  </div>
  <div class="footer">&copy; SAMUELRAJ S 26002614</div>
</body>
</html>

home (1).css

body 
{
    margin: 0;
    background-image: url("bg img.jpeg");
    background-size: cover;  
    color: #14ec2a;
} 
.nav 
{  
    background-color: rgb(192, 226, 255);
    border: 5px;
    width: 100%;
    padding: 10px;
    display: flex;
    justify-content: flex-end;
    align-items: center;
}
.nav a 
{ 
    color: rgb(139, 0, 109); 
    margin: 0 20px; 
}
.footer 
{ 
    background-color: coral; 
    color: black; 
    width: 100%; 
    text-align: center; 
    padding: 3px; 
    position: fixed; 
    bottom: 0; 
}
h1 
{ 
    color: whitesmoke; 
    font-size: 80px; 
    margin: 80px 20px; 
}
h2 
{ 
    font-weight: normal; 
    font-size: 35px; 
    margin:25px;
}
p 
{ 
    text-align: center; 
    font-size: 18px;
}
.menu-items
{
    display: flex;;
    justify-content: space-around;
    gap: 30px;
    margin-top: 200px;
}
.card img
{
    width: 200px; 
    height: 100px; 
    margin: 20px;   
}
.card
{
    background-color: blueviolet;
    width: 200px;
    padding: 50px;
    text-align: center;
}

menu (1).httml


<html>
<head>
  <title>Menu</title>
  <link rel="stylesheet" href="menu (1).css  ">
</head>
<body>
  <div class="nav">
    <a href="home (1).html">HOME</a>
    <a href="menu (1).html">MENU</a>
    <a href="admin.html">ADMIN</a>
    <a href="contact.html ">CONTACT</a>
  </div>
  <h1><i>MENU</i></h1>

  <div class="menu-items">
    <div class="card">
        <img src="briyani.jpeg">
        <h2>biriyani</h2>
        <p>Rs.120</p>
    </div>
    <div class="card">
        <img src="coffee.jpeg">
        <h2>coffee</h2>
        <p>Rs.60</p>
    </div>
    <div class="card">
        <img src="dosa.jpeg">
        <h2>PannerDosa</h2>
        <p>Rs.70</p>
    </div>
    <div class="card">
        <img src="gravy.jpeg">
        <h2>gravy</h2>
        <p>Rs. 120</p>
    </div>
    <div class="card">
        <img src="meal.jpeg">
        <h2>meal</h2>
        <p>Rs.170</p>
    </div>
  </div>
  <div class="footer">&copy; SAMUELRAJ S 26002614</div>
</body>
</html>

menu (1).css


body 
{
    margin: 0;
    background-image: url("bg img.jpeg");
    background-size: cover;  
    color: #14ec2a;
} 
.nav 
{  
    background-color: rgb(192, 226, 255);
    border: 5px;
    width: 100%;
    padding: 10px;
    display: flex;
    justify-content: flex-end;
    align-items: center;
}
.nav a 
{ 
    color: rgb(139, 0, 109); 
    margin: 0 20px; 
}
.footer 
{ 
    background-color: coral; 
    color: black; 
    width: 100%; 
    text-align: center; 
    padding: 3px; 
    position: fixed; 
    bottom: 0; 
}
h1 
{ 
    color: whitesmoke; 
    font-size: 80px; 
    margin: 80px 20px; 
}
h2 
{ 
    font-weight: normal; 
    font-size: 35px; 
    margin:25px;
}
p 
{ 
    text-align: center; 
    font-size: 18px;
}
.menu-items
{
    display: flex;;
    justify-content: space-around;
    gap: 30px;
    margin-top: 200px;
}
.card img
{
    width: 200px; 
    height: 100px; 
    margin: 20px;   
}
.card
{
    background-color: blueviolet;
    width: 200px;
    padding: 50px;
    text-align: center;
}

contact (1).html


<html>
<head>
  <title>Contact</title>
  <link rel="stylesheet" href="contact (1).css">
</head>
<body>
  <div class="nav">
     <a href="home (1).html">HOME</a>
     <a href="menu (1).html">MENU</a>
     <a href="admin.html">ADMIN</a>
     <a href="contact.html ">CONTACT</a>
  </div>
  <h1>CONTACT</h1>
  <div class="info">
    <h2>Visit us at:</h2>
    <p>SAM Restaurant<br>Honorouble SAM office opposite,<br>Delhi</p>

    <h2>Phone:</h2>
    <p>+91 9923913490</p>

    <h2>Email ID:</h2>
    <p>samrestaurant@gmail.com</p>
  </div>

  <div class="footer">&copy; SAMUELRAJ S 26002614</div>
</body>
</html>

contact (1).css


body 
{
    margin: 0;
    background-image: url("bg img.jpeg");
    background-size: cover; 
    background-attachment: fixed;  
    color: rgb(23, 240, 70); 
}
.nav 
{ 
    background-color: rgb(255, 192, 192); 
    border: 5px; 
    width: 100%; 
    padding: 10px; 
    display: flex; 
    justify-content: flex-end;
    top: 0;
}
.nav a 
{ 
    color: rgb(5, 193, 121); 
    margin: 0 20px; 
}
.footer 
{ 
    background-color: rgb(255, 80, 80); 
    color: black; 
    width: 100%; 
    text-align: center; 
    padding: 3px; 
    position: fixed; 
    bottom: 0; 
}


h1 
{ 
    color: rgb(96, 63, 63); 
    font-size: 80px; 
    margin: 80 0 0 20px; 
}
h2 
{ 
    font-weight: normal; 
    font-size: 45px; 
    margin: 25px; 
}
p 
{ 
    text-align: center; 
    font-size: 30px; 
}
.pics 
{ 
    text-align: center; 
}
.pics img 
{ 
    width: 400px; 
    height: 200px; 
    margin: 20px; 
}


admin.html

<html>
<head>
  <title>Admin</title>
  <link rel="stylesheet" href="admin.css">
</head>
<body>
  <div class="nav">
    <a href="home (1).html">HOME</a>
    <a href="menu (1).html">MENU</a>
    <a href="admin.html">ADMIN</a>
    <a href="contact.html ">CONTACT</a>
  </div>
<h1><i>Administration Team</i></h1>
  <div class="cards">
    <div class="card" align="center"><img src="myself.jpeg" ><h3>Sam</h3><p>FOUNDER</p></div>
    <div class="card" align="center"><img src="surya.jpeg" ><h3>Surya</h3><p>Manager</p></div>
    <div class="card" align="center"><img src="vijay.jpeg" ><h3>CM</h3><p>CEO</p></div>
    <div class="card" align="center"><img src="ak.jpeg" ><h3>AJITH </h3><p>Executive Chef</p></div>
    <div class="card" align="center"><img src="VS.jpeg" ><h3>Vs</h3><p>Superintendent</p></div>
  </div>
<div class="footer">&copy; SAMUELRAJ S 26002614</div>
</body>
</html>

admin.css

body 
{
    margin: 0;
    background-image: url("bg img.jpeg");
    background-size: cover;  
    color: gold; 
}
.nav 
{ 
    background-color: rgb(192, 255, 194); 
    border: 5px; 
    width: 100%; 
    padding: 10px; 
    display: flex;
    justify-content: flex-end; 
    top: 0;
}
.nav a 
{ 
    color: darkblue; 
    margin: 0 20px; 
}
.footer 
{ 
    background-color: rgb(80, 133, 255); 
    color: black; 
    width: 100%; 
    text-align: center; 
    padding: 3px; 
    position: fixed; 
    bottom: 0; 
}
h1 
{ 
    color: whitesmoke; 
    font-size: 80px; 
    margin: 80px 0 0 20px; 
}
h2 
{ 
    font-weight: normal; 
    font-size: 35px; 
    margin: 0 0 0 25px; 
}
p 
{ 
    text-align: center; 
    font-size: 18px; 
}
.cards {
    display: flex;
    flex-wrap: wrap;
    justify-content: center;
    gap: 30px;
    padding-bottom: 60px;
}
.card {
    background: blueviolet;
    text-align: center;
    font-size: 18px;
    border-radius: 10px;
    padding: 20px;
    width: 150px;
    border: 3px rebeccapurple;
}
.card img {
    width: 150px;
    height: 300px;
    object-fit: cover;
    border-radius: 10px;
}
.pics 
{ 
    text-align: center; 
}
.pics img 
{ 
    width: 400px; 
    height: 200px; 
    margin: 20px; 
}



```


## OUTPUT:
 
 ![alt text](<Screenshot 2026-12-17 191225.png>)
! [alt text](<Screenshot 2026-12-17 191233.png>) 
! [alt text](<Screenshot 2026-12-17 191241.png>)
! [alt text](<Screenshot 2026-12-17 191253.png>)

## RESULT:
The program for designing software company website using HTML and CSS is completed successfully.
