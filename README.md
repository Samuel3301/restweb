# Ex.06 Complex Problem: Restaurant Website
## Date:27/11/2026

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
home.html
<!DOCTYPE html>
<html>
<head>
    <meta charset="UTF-8">
    <title>Home</title>
    <link rel="stylesheet" href="home.css">
</head>
<body>

    <div class="header">
        <a href="home.html">HOME</a>
        <a href="menu.html">MENU</a>
        <a href="admin.html">ADMIN</a>
        <a href="contact.html">CONTACT</a>
    </div>

    <h1>NAMMA KADA</h1>
    <h2>The taste of South India!</h2>

    <p class="quote">"Where every bite feels like home."</p>

    <p class="about">A South Indian restaurant serving crispy dosas, soft idlis, rich Chettinad dishes and fresh filter coffee.</p>

    

    <div class="footer">
        &copy; SamuelRaj S (26002614)
    </div>

</body>
</html>

home.css
body {
    margin: 0;
    padding-bottom: 50px;
    background-color: indigo;
    background-image: url("bg img.jpeg");
    background-size: cover;
    background-attachment: fixed;
    font-family: Verdana, sans-serif;
}

.header {
    float: right;
    margin: 20px;
    padding: 15px;
    background-color: darkviolet;
    border: 3px solid gold;
    border-radius: 10px;
}

.header a {
    margin: 0 25px;
    color: gold;
    font-weight: bold;
    text-decoration: none;
}

.header a:hover {
    color: white;
}

h1 {
    clear: both;
    margin: 0 30px;
    color: gold;
    font-size: 80px;
    text-shadow: 3px 3px 5px black;
}

h2 {
    margin: 0 35px;
    color: lavender;
    font-size: 32px;
    font-weight: normal;
    text-shadow: 2px 2px 4px black;
}

.quote, .about {
    margin: 20px 30px;
    color: white;
    text-align: center;
    font-size: 20px;
    text-shadow: 2px 2px 4px black;
}

.quote {
    color: gold;
    font-style: italic;
}

.photos {
    text-align: center;
}

.photos img {
    width: 40%;
    height: 300px;
    margin: 10px 3%;
    object-fit: cover;
    border: 4px solid gold;
    border-radius: 12px;
}

.footer {
    position: fixed;
    bottom: 0;
    width: 100%;
    padding: 10px 0;
    background-color: darkviolet;
    color: gold;
    text-align: center;
}

menu.html
<!DOCTYPE html>
<html>
<head>
    <meta charset="UTF-8">
    <title>Menu</title>
    <link rel="stylesheet" href="menu.css">
</head>
<body>

    <div class="header">
        <a href="home.html">HOME</a>
        <a href="menu.html">MENU</a>
        <a href="admin.html">ADMIN</a>
        <a href="contact.html">CONTACT</a>
    </div>

    <h1>MENU</h1>

    <div class="cards">

        <div class="card">
            <img src="dosa.jpeg" alt="Masala Dosa">
            <h2>Masala Dosa</h2>
            <p>Rs. 90</p>
        </div>

        <div class="card">
            <img src="idle.jpeg" alt="Idli Sambar">
            <h2>Idli Sambar</h2>
            <p>Rs. 60</p>
        </div>

        <div class="card">
            <img src="medu vada.jpeg" alt="Medu Vada">
            <h2>Medu Vada</h2>
            <p>Rs. 50</p>
        </div>

        <div class="card">
            <img src="pongal.jpeg" alt="Ven Pongal">
            <h2>Ven Pongal</h2>
            <p>Rs. 80</p>
        </div>

        <div class="card">
            <img src="meal.jpeg" alt="South Indian Meals">
            <h2>South Indian Meals</h2>
            <p>Rs. 150</p>
        </div>

        <div class="card">
            <img src="gravy.jpeg" alt="Chicken Chettinad">
            <h2>Chicken Chettinad</h2>
            <p>Rs. 220</p>
        </div>

        <div class="card">
            <img src="briyani.jpeg" alt="Mutton Biryani">
            <h2>Mutton Biryani</h2>
            <p>Rs. 280</p>
        </div>

        <div class="card">
            <img src="coffee.jpeg" alt="Filter Coffee">
            <h2>Filter Coffee</h2>
            <p>Rs. 40</p>
        </div>

    </div>

    <div class="footer">
        &copy; SamuelRaj S (26002614)
    </div>

</body>
</html>

menu.css
body {
    margin: 0;
    padding-bottom: 50px;
    background-color: indigo;
    background-image: url("bg img.jpeg");
    background-size: cover;
    background-attachment: fixed;
    font-family: Verdana, sans-serif;
}

.header {
    float: right;
    margin: 20px;
    padding: 15px;
    background-color: darkviolet;
    border: 3px solid gold;
    border-radius: 10px;
}

.header a {
    margin: 0 25px;
    color: gold;
    font-weight: bold;
    text-decoration: none;
}

.header a:hover {
    color: white;
}

h1 {
    clear: both;
    margin: 0 30px 40px;
    color: gold;
    font-size: 80px;
    text-shadow: 3px 3px 5px black;
}

.cards {
    display: flex;
    gap: 10px;
    margin: 0 20px;
}

.card {
    flex: 1;
    min-width: 0;
    padding: 12px;
    background-color: lavender;
    border: 3px solid gold;
    border-radius: 12px;
    text-align: center;
}

.card img {
    width: 100%;
    height: 320px;
    object-fit: cover;
    border-radius: 10px;
}

.card h2 {
    color: indigo;
    font-size: 17px;
}

.card p {
    color: darkviolet;
    font-weight: bold;
}

.footer {
    position: fixed;
    bottom: 0;
    width: 100%;
    padding: 10px 0;
    background-color: darkviolet;
    color: gold;
    text-align: center;
}
 admin.html
 <!DOCTYPE html>
<html>
<head>
    <meta charset="UTF-8">
    <title>Admin</title>
    <link rel="stylesheet" href="admin.css">
</head>
<body>

    <div class="header">
        <a href="home.html">HOME</a>
        <a href="menu.html">MENU</a>
        <a href="admin.html">ADMIN</a>
        <a href="contact.html">CONTACT</a>
    </div>

    <h1>ADMINISTRATION TEAM</h1>

    <div class="cards">

        <div class="card">
            <img src="myself.jpeg" alt="Owner">
            <h2>Sam</h2>
            <p>Owner</p>
        </div>

        <div class="card">
            <img src="vijay.jpeg" alt="Manager">
            <h2>CM vijay</h2>
            <p>Manager</p>
        </div>

        <div class="card">
            <img src="surya.jpeg" alt="Head Chef">
            <h2>Surya</h2>
            <p>Head Chef</p>
        </div>

        <div class="card">
            <img src="ak.jpeg" alt="Operations Manager">
            <h2>Ak</h2>
            <p>Operations Manager</p>
        </div>

        <div class="card">
            <img src="mani.jpeg" alt="HR Manager">
            <h2>Maikandan</h2>
            <p>HR Manager</p>
        </div>

        <div class="card">
            <img src="VS.jpeg" alt="Customer Service Manager">
            <h2>vijay sethupathy</h2>
            <p>assistant manager</p>
        </div>

    </div>

    <div class="footer">
        &copy; SamuelRaj S (26002614)
    </div>

</body>
</html>

admin.css
body {
    margin: 0;
    padding-bottom: 50px;
    background-color: indigo;
    background-image: url("bg img.jpeg");
    background-size: cover;
    background-attachment: fixed;
    font-family: Verdana, sans-serif;
}

.header {
    float: right;
    margin: 20px;
    padding: 15px;
    background-color: darkviolet;
    border: 3px solid gold;
    border-radius: 10px;
}

.header a {
    margin: 0 25px;
    color: gold;
    font-weight: bold;
    text-decoration: none;
}

.header a:hover {
    color: white;
}

h1 {
    clear: both;
    margin: 0 30px 40px;
    color: gold;
    font-size: 80px;
    text-shadow: 3px 3px 5px black;
}

.cards {
    display: flex;
    gap: 10px;
    margin: 0 20px;
}

.card {
    flex: 1;
    min-width: 0;
    padding: 12px;
    background-color: lavender;
    border: 3px solid gold;
    border-radius: 12px;
    text-align: center;
}

.card img {
    width: 100%;
    height: 240px;
    object-fit: cover;
    border-radius: 100px;
}

.card h2 {
    color: indigo;
    font-size: 17px;
}

.card p {
    color: darkviolet;
    font-weight: bold;
}

.footer {
    position: fixed;
    bottom: 0;
    width: 100%;
    padding: 10px 0;
    background-color: darkviolet;
    color: gold;
    text-align: center;
}

contact.html
<!DOCTYPE html>
<html>
<head>
    <meta charset="UTF-8">
    <title>Contact</title>
    <link rel="stylesheet" href="contact.css">
</head>
<body>

    <div class="header">
        <a href="home.html">HOME</a>
        <a href="menu.html">MENU</a>
        <a href="admin.html">ADMIN</a>
        <a href="contact.html">CONTACT</a>
    </div>

    <h1>CONTACT</h1>

    <div class="details">

        <h2>Visit us at:</h2>
        <p>
            Namma Kada<br>
            12, Temple View Street,<br>
            Anna Nagar, Chennai<br>
            Tamil Nadu, India
        </p>

        <h2>Phone:</h2>
        <p>+91 7397728983</p>

        <h2>Email ID:</h2>
        <p>nammakadaa@gmail.com</p>

    </div>

    <div class="footer">
        &copy; SamuelRaj S (26002614)
    </div>

</body>
</html>

conatct.css
body {
    margin: 0;
    padding-bottom: 50px;
    background-color: indigo;
    background-image: url("bg img.jpeg");
    background-size: cover;
    background-attachment: fixed;
    font-family: Verdana, sans-serif;
}

.header {
    float: right;
    margin: 20px;
    padding: 15px;
    background-color: darkviolet;
    border: 3px solid gold;
    border-radius: 10px;
}

.header a {
    margin: 0 25px;
    color: gold;
    font-weight: bold;
    text-decoration: none;
}

.header a:hover {
    color: white;
}

h1 {
    clear: both;
    margin: 0 30px;
    color: gold;
    font-size: 80px;
    text-shadow: 3px 3px 5px black;
}

.details {
    margin: 20px 60px;
    color: white;
    text-shadow: 2px 2px 4px black;
}

.details h2 {
    margin: 20px 0 5px;
    color: gold;
}

.details p {
    margin: 0;
    line-height: 1.5;
}

.footer {
    position: fixed;
    bottom: 0;
    width: 100%;
    padding: 10px 0;
    background-color: darkviolet;
    color: gold;
    text-align: center;
}

```


## OUTPUT:
![alt text](<Screenshot (70).png>)
![alt text](<Screenshot (71).png>)
![alt text](<Screenshot (72).png>)
![alt text](<Screenshot (73).png>)
## RESULT:
The program for designing software company website using HTML and CSS is completed successfully.
