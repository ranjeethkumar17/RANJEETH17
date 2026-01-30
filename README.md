# RANJEETH17<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Sri Balaji Sweet Shop - Pure Taste, Traditional Quality</title>
    <meta name="description" content="Discover authentic Indian sweets and namkeen at Sri Balaji Sweet Shop, opposite Hafizpet Railway Station. Family-run with quality ingredients and hygienic preparation.">
    <meta name="keywords" content="Sri Balaji Sweet Shop, best sweet shop near Hafizpet, Indian sweets, namkeen, laddus, halwa, kaju items, festival specials, Hafizpet Railway Station">
    <meta name="author" content="Sri Balaji Sweet Shop">
    <link rel="icon" href="favicon.ico" type="image/x-icon"> <!-- Add a favicon -->
    <style>
        /* Google Fonts for traditional touch */
        @import url('https://fonts.googleapis.com/css2?family=Noto+Sans:wght@400;700&family=Playfair+Display:wght@700&display=swap');

        /* Reset and base styles */
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }
        body {
            font-family: 'Noto Sans', sans-serif;
            line-height: 1.6;
            color: #333;
            background-color: #FFFDD0; /* Cream */
        }
        h1, h2, h3 {
            font-family: 'Playfair Display', serif;
            color: #800000; /* Maroon */
        }
        a {
            text-decoration: none;
            color: #FF9933; /* Saffron */
        }
        a:hover {
            color: #FFD700; /* Gold */
        }

        /* Header */
        header {
            background-color: #800000; /* Maroon */
            color: #FFFDD0; /* Cream */
            padding: 1rem;
            position: fixed;
            width: 100%;
            top: 0;
            z-index: 100;
        }
        nav {
            display: flex;
            justify-content: space-between;
            align-items: center;
        }
        .logo {
            font-size: 1.5rem;
            font-weight: 700;
        }
        .nav-links {
            list-style: none;
            display: flex;
        }
        .nav-links li {
            margin-left: 1rem;
        }
        .nav-links a {
            color: #FFFDD0;
        }
        .menu-toggle {
            display: none;
            font-size: 1.5rem;
            cursor: pointer;
        }

        /* Mobile menu */
        @media (max-width: 768px) {
            .nav-links {
                display: none;
                flex-direction: column;
                position: absolute;
                top: 100%;
                left: 0;
                width: 100%;
                background-color: #800000;
                padding: 1rem;
            }
            .nav-links.active {
                display: flex;
            }
            .menu-toggle {
                display: block;
            }
        }

        /* Sections */
        section {
            padding: 4rem 1rem;
            max-width: 1200px;
            margin: 0 auto;
        }
        .hero {
            background: linear-gradient(to right, #FF9933, #FFD700), url('https://source.unsplash.com/featured/?indian-sweets') no-repeat center/cover;
            color: #FFFDD0;
            text-align: center;
            padding: 6rem 1rem;
            margin-top: 60px; /* Account for fixed header */
        }
        .hero h1 {
            font-size: 2.5rem;
            margin-bottom: 1rem;
        }
        .hero p {
            font-size: 1.2rem;
        }
        .featured {
            display: flex;
            justify-content: space-around;
            flex-wrap: wrap;
        }
        .product-card {
            background: #FFFDD0;
            border: 2px solid #FFD700;
            border-radius: 8px;
            padding: 1rem;
            margin: 1rem;
            text-align: center;
            width: 200px;
        }
        .product-card img {
            width: 100%;
            height: 150px;
            object-fit: cover;
            border-radius: 8px;
        }
        .gallery {
            display: grid;
            grid-template-columns: repeat(auto-fill, minmax(250px, 1fr));
            gap: 1rem;
        }
        .gallery img {
            width: 100%;
            height: 200px;
            object-fit: cover;
            border-radius: 8px;
        }
        .contact {
            text-align: center;
        }
        .map {
            margin: 2rem 0;
        }
        .whatsapp-btn {
            background-color: #25D366;
            color: white;
            padding: 0.5rem 1rem;
            border-radius: 5px;
            display: inline-block;
            margin-top: 1rem;
        }

        /* Footer */
        footer {
            background-color: #800000;
            color: #FFFDD0;
            text-align: center;
            padding: 1rem;
        }
    </style>
</head>
<body>
    <header>
        <nav>
            <div class="logo">Sri Balaji Sweet Shop</div>
            <ul class="nav-links">
                <li><a href="#home">Home</a></li>
                <li><a href="#about">About Us</a></li>
                <li><a href="#products">Our Products</a></li>
                <li><a href="#special-orders">Special Orders</a></li>
                <li><a href="#location">Location & Contact</a></li>
                <li><a href="#gallery">Gallery</a></li>
            </ul>
            <div class="menu-toggle" onclick="toggleMenu()">☰</div>
        </nav>
    </header>

    <section id="home" class="hero">
        <h1>Pure Taste, Traditional Quality</h1>
        <p>Authentic Indian sweets and namkeen, made with love and the finest ingredients.</p>
        <div class="featured">
            <div class="product-card">
                <img src="https://source.unsplash.com/featured/?laddus" alt="Laddus">
                <h3>Laddus</h3>
                <p>Delicious, melt-in-mouth sweets.</p>
            </div>
            <div class="product-card">
                <img src="https://source.unsplash.com/featured/?halwa" alt="Halwa">
                <h3>Halwa</h3>
                <p>Rich and flavorful traditional dessert.</p>
            </div>
            <div class="product-card">
                <img src="https://source.unsplash.com/featured/?kaju" alt="Kaju Items">
                <h3>Kaju Items</h3>
                <p>Cashew-based delicacies.</p>
            </div>
        </div>
    </section>

    <section id="about">
        <h2>About Us</h2>
        <p>At Sri Balaji Sweet Shop, we're a family-run business dedicated to bringing you the authentic taste of traditional Indian sweets. Located conveniently opposite Hafizpet Railway Station, we use only the highest quality ingredients, ensuring hygiene and purity in every bite. Our sweets are made with love, just like home.</p>
    </section>

    <section id="products">
        <h2>Our Products</h2>
        <div class="featured">
            <div class="product-card">
                <img src="https://source.unsplash.com/featured/?milk-sweets" alt="Milk Sweets">
                <h3>Milk Sweets</h3>
                <p>Creamy and indulgent.</p>
            </div>
            <div class="product-card">
                <img src="https://source.unsplash.com/featured/?dry-fruit-sweets" alt="Dry Fruit Sweets">
                <h3>Dry Fruit Sweets</h3>
                <p>Nutritious and exotic.</p>
            </div>
            <div class="product-card">
                <img src="https://source.unsplash.com/featured/?mixture" alt="Mixture">
                <h3>Mixture</h3>
                <p>Crunchy namkeen snack.</p>
            </div>
            <div class="product-card">
                <img src="https://source.unsplash.com/featured/?sev" alt="Sev">
                <h3>Sev</h3>
                <p>Spicy and savory.</p>
            </div>
            <div class="product-card">
                <img src="https://source.unsplash.com/featured/?chips" alt="Chips">
                <h3>Chips</h3>
                <p>Crispy potato delights.</p>
            </div>
            <div class="product-card">
                <img src="https://source.unsplash.com/featured/?festival-specials" alt="Festival Specials">
                <h3>Festival Specials</h3>
                <p>Seasonal treats for celebrations.</p>
            </div>
        </div>
    </section>

    <section id="special-orders">
        <h2>Special Orders</h2>
        <p>We cater to your special occasions! From festival sweets to bulk orders for weddings and parties, contact us to customize your order.</p>
        <a href="tel:+91-XXXXXXXXXX" class="whatsapp-btn">Call to Order</a>
    </section>

    <section id="location" class="contact">
        <h2>Location & Contact</h2>
        <p>Opposite Hafizpet Railway Station – Easy to reach and trusted by locals.</p>
        <p>Phone: <a href="tel:+91-XXXXXXXXXX">+91-XXXXXXXXXX</a></p>
        <div class="map">
            <iframe src="https://www.google.com/maps/embed?pb=!1m18!1m12!1m3!1d3806.0000!2d78.0000!3d17.0000!2m3!1f0!2f0!3f0!3m2!1i1024!2i768!4f13.1!3m3!1m2!1s0x0%3A0x0!2zMTfCsDAwJzAwLjAiTiA3OMKwMDAnMDAuMCJF!5e0!3m2!1sen!2sin!4v0000000000000!5m2!1sen!2sin" width="100%" height="300" style="border:0;" allowfullscreen="" loading="lazy"></iframe>
        </div>
        <a href="https://wa.me/91XXXXXXXXXX?text=Hi%20Sri%20Balaji%20Sweet%20Shop%2C%20I'd%20like%20to%20place%20an%20order." class="whatsapp-btn">Order via WhatsApp</a>
    </section>

    <section id="gallery">
        <h2>Gallery</h2>
        <div class="gallery">
            <img src="https://source.unsplash.com/featured/?sweet-shop" alt="Store Interior">
            <img src="https://source.unsplash.com/featured/?indian-sweets-display" alt="Sweets Display">
            <img src="https://source.unsplash.com/featured/?namkeen" alt="Namkeen Items">
            <img src="https://source.unsplash.com/featured/?festival-sweets" alt="Festival Specials">
        </div>
    </section>

    <footer>
        <p>&copy; 2023 Sri Balaji Sweet Shop. All rights reserved. Made with ❤️ for traditional tastes.</p>
    </footer>

    <script>
        function toggleMenu() {
            const navLinks = document.querySelector('.nav-links
