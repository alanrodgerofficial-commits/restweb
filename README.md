# Ex.05 Restaurant Website
## Date: 07-12-2026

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
Publish the website in the given URL.

## PROGRAM:
~~~
home.html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Food Corner - Home</title>
    <link rel="stylesheet" href="style.css">
</head>
<body>

<header>
    <div class="logo">🍽 FOOD CORNER</div>
    <nav>
        <a href="home.html" class="active">Home</a>
        <a href="menu.html">Menu</a>
        <a href="administration.html">Administration</a>
        <a href="contact.html">Contact</a>
    </nav>
</header>

<section class="hero">
    <div>
        <h1>Welcome to Food Corner</h1>
        <p>Delicious Food, Amazing Taste and Unforgettable Moments!</p>
        <a href="menu.html" class="btn">Explore Our Menu</a>
    </div>
</section>

<footer>
    <p>© 2026 Food Corner Restaurant | All Rights Reserved</p>
</footer>

</body>
</html>


menu.html

<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Food Corner - Menu</title>
    <link rel="stylesheet" href="style.css">
</head>
<body>

<header>
    <div class="logo">🍽 FOOD CORNER</div>
    <nav>
        <a href="home.html">Home</a>
        <a href="menu.html" class="active">Menu</a>
        <a href="administration.html">Administration</a>
        <a href="contact.html">Contact</a>
    </nav>
</header>

<main class="container">
    <h1 class="heading">Our Delicious Menu</h1>

    <div class="cards">

        <div class="card">
            <img src="images/burger.jpg" alt="Burger">
            <div class="card-content">
                <h3>Classic Burger</h3>
                <p>Fresh and delicious cheese burger.</p>
                <p class="price">₹149</p>
            </div>
        </div>

        <div class="card">
            <img src="images/pizza.jpg" alt="Pizza">
            <div class="card-content">
                <h3>Pizza</h3>
                <p>Hot and cheesy Italian pizza.</p>
                <p class="price">₹249</p>
            </div>
        </div>

        <div class="card">
            <img src="images/fried-rice.jpg" alt="Fried Rice">
            <div class="card-content">
                <h3>Fried Rice</h3>
                <p>Freshly prepared vegetable fried rice.</p>
                <p class="price">₹129</p>
            </div>
        </div>

        <div class="card">
            <img src="images/grilled-chicken.jpg" alt="Chicken">
            <div class="card-content">
                <h3>Grilled Chicken</h3>
                <p>Juicy and tasty grilled chicken.</p>
                <p class="price">₹299</p>
            </div>
        </div>

        <div class="card">
            <img src="images/dessert.jpg" alt="Dessert">
            <div class="card-content">
                <h3>Dessert</h3>
                <p>Sweet and delicious dessert.</p>
                <p class="price">₹99</p>
            </div>
        </div>

        <div class="card">
            <img src="images/fresh-juice.jpg" alt="Juice">
            <div class="card-content">
                <h3>Fresh Juice</h3>
                <p>Refreshing fresh fruit juice.</p>
                <p class="price">₹79</p>
            </div>
        </div>

    </div>
</main>

<footer>
    <p>© 2026 Food Corner Restaurant</p>
</footer>

</body>
</html>

administration.html

<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Food Corner - Administration</title>
    <link rel="stylesheet" href="style.css">
</head>
<body>

<header>
    <div class="logo">🍽 FOOD CORNER</div>
    <nav>
        <a href="home.html">Home</a>
        <a href="menu.html">Menu</a>
        <a href="administration.html" class="active">Administration</a>
        <a href="contact.html">Contact</a>
    </nav>
</header>

<main class="container">
    <h1 class="heading">Our Administration</h1>

    <div class="cards">

        <div class="card">
            <img src="images/manager.jpg" alt="Manager">
            <div class="card-content">
                <h3>Restaurant Manager</h3>
                <p>Responsible for managing restaurant operations and customer service.</p>
            </div>
        </div>

        <div class="card">
            <img src="images/chef.jpg" alt="Chef">
            <div class="card-content">
                <h3>Head Chef</h3>
                <p>Responsible for preparing delicious and quality food.</p>
            </div>
        </div>

        <div class="card">
            <img src="images/receptionist.jpg" alt="Receptionist">
            <div class="card-content">
                <h3>Reception Manager</h3>
                <p>Responsible for welcoming customers and handling enquiries.</p>
            </div>
        </div>

    </div>
</main>

<footer>
    <p>© 2026 Food Corner Restaurant</p>
</footer>

</body>
</html>

contact.html

<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Food Corner - Contact</title>
    <link rel="stylesheet" href="style.css">
</head>
<body>

<header>
    <div class="logo">🍽 FOOD CORNER</div>
    <nav>
        <a href="home.html">Home</a>
        <a href="menu.html">Menu</a>
        <a href="administration.html">Administration</a>
        <a href="contact.html" class="active">Contact</a>
    </nav>
</header>

<main class="container">

    <h1 class="heading">Contact Us</h1>

    <div class="contact-layout">

        <div class="contact-info">
            <h2>Get In Touch</h2>

            <p>📍 <b>Address:</b><br>
            Chennai, Tamil Nadu, India</p>

            <p>📞 <b>Phone:</b><br>
            +91 98765 43210</p>

            <p>✉ <b>Email:</b><br>
            foodcorner@gmail.com</p>

            <p>🕒 <b>Opening Hours:</b><br>
            10 AM - 10 PM</p>
        </div>

        <form class="contact-form"
        onsubmit="sendMessage(event)">

            <h2>Send Us a Message</h2>

            <input type="text"
            placeholder="Your Name" required>

            <input type="email"
            placeholder="Your Email" required>

            <input type="text"
            placeholder="Subject" required>

            <textarea placeholder="Your Message"
            required></textarea>

            <button type="submit">Send Message</button>

        </form>

    </div>

</main>

<footer>
    <p>© 2026 Food Corner Restaurant</p>
</footer>

<script>
function sendMessage(event) {
    event.preventDefault();
    alert("Thank you for contacting Food Corner!");
    event.target.reset();
}
</script>

</body>
</html>

style.css

* {
    margin: 0;
    padding: 0;
    box-sizing: border-box;
    font-family: Arial, sans-serif;
}

body {
    background: #fff8ef;
    color: #333;
}

header {
    background: #21150f;
    padding: 20px 6%;
    display: flex;
    justify-content: space-between;
    align-items: center;
    flex-wrap: wrap;
    gap: 15px;
}

.logo {
    color: #ffb347;
    font-size: 27px;
    font-weight: bold;
}

nav {
    display: flex;
    gap: 25px;
    flex-wrap: wrap;
}

nav a {
    color: white;
    text-decoration: none;
    font-size: 16px;
    font-weight: bold;
}

nav a:hover,
nav a.active {
    color: #ffb347;
}

.hero {
    min-height: 85vh;
    background:
    linear-gradient(rgba(0,0,0,.6), rgba(0,0,0,.6)),
    url("images/restaurant-bg.jpg") center/cover;
    display: flex;
    justify-content: center;
    align-items: center;
    text-align: center;
    color: white;
    padding: 30px;
}

.hero h1 {
    color: #ffb347;
    font-size: 55px;
    margin-bottom: 20px;
}

.hero p {
    font-size: 20px;
    margin-bottom: 30px;
}

.btn {
    display: inline-block;
    padding: 14px 28px;
    background: #e67e22;
    color: white;
    text-decoration: none;
    border-radius: 30px;
    font-weight: bold;
}

.btn:hover {
    background: #c0392b;
}

.container {
    padding: 65px 7%;
    min-height: 75vh;
}

.heading {
    text-align: center;
    font-size: 38px;
    color: #a84318;
    margin-bottom: 40px;
}

.cards {
    display: grid;
    grid-template-columns:
    repeat(auto-fit, minmax(230px, 1fr));
    gap: 25px;
}

.card {
    background: white;
    border-radius: 12px;
    overflow: hidden;
    box-shadow: 0 5px 18px rgba(0,0,0,.12);
    transition: .3s;
}

.card:hover {
    transform: translateY(-8px);
}

.card img {
    width: 100%;
    height: 210px;
    object-fit: cover;
}

.card-content {
    padding: 20px;
}

.card h3 {
    color: #a84318;
    margin-bottom: 10px;
}

.price {
    color: #e67e22;
    font-size: 20px;
    font-weight: bold;
    margin-top: 12px;
}

.contact-layout {
    display: grid;
    grid-template-columns: repeat(auto-fit,
    minmax(270px, 1fr));
    gap: 35px;
}

.contact-info,
.contact-form {
    background: white;
    padding: 30px;
    border-radius: 12px;
    box-shadow: 0 5px 15px rgba(0,0,0,.1);
}

.contact-info p {
    margin: 20px 0;
    line-height: 1.6;
}

.contact-form input,
.contact-form textarea {
    width: 100%;
    padding: 14px;
    margin: 10px 0;
    border: 1px solid #ddd;
    border-radius: 7px;
}

.contact-form textarea {
    height: 130px;
}

.contact-form button {
    width: 100%;
    padding: 14px;
    background: #e67e22;
    color: white;
    border: none;
    border-radius: 7px;
    cursor: pointer;
    font-size: 16px;
}

footer {
    background: #21150f;
    color: white;
    text-align: center;
    padding: 22px;
}

@media(max-width: 650px) {
    header {
        justify-content: center;
        text-align: center;
    }

    nav {
        justify-content: center;
        gap: 15px;
    }

    .hero h1 {
        font-size: 38px;
    }
}
~~~

## OUTPUT:
<img width="1897" height="1017" alt="Screenshot 2026-12-07 185011" src="https://github.com/user-attachments/assets/0d0aa0d9-6d37-4cdb-acb0-797fff4e6bd3" />


## RESULT:
The program for designing software company website using HTML and CSS is completed successfully.
