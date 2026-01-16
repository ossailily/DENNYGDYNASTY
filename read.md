<!DOCTYPE html>
<html lang="en">

<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>DENNYGDNASTY</title>
    <link rel="stylesheet" href="https://cdn.jsdelivr.net/npm/bootstrap@5.3.2/dist/css/bootstrap.min.css">
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.5.0/css/all.min.css">
    <link rel="stylesheet" href="assets/css/style.css">
    <link rel="icon" type="image/png" href="/assets/img/lm.png">
    <link href="https://cdn.jsdelivr.net/npm/aos@2.3.4/dist/aos.css" rel="stylesheet">

</head>

<body>
    <!-- Navbar -->
    <nav class="navbar">
        <div class="logo">Dennygnasty</div>

        <!-- Hamburger Icon (visible only on mobile) -->
        <div class="hamburger">
            <span></span>
            <span></span>
            <span></span>
        </div>

        <ul class="nav-links">
            <li><a href="#home">Home</a></li>
            <li><a href="#about">About</a></li>
            <li><a href="#menu">Menu</a></li>
            <li><a href="#gallery">Gallery</a></li>
            <li><a href="#contact">Contact</a></li>
        </ul>
    </nav>


    <!-- Hero Section -->
    <section id="home" class="hero">
        <div class="hero-content">
            <h1>Dennygnasty</h1>
            <p>Fresh Cakes • Delicious Small Chops • Unforgettable Surprises</p>
            <a href="#contact" class="cta-btn">Order Now</a>
        </div>
        <div class="hero-overlay"></div>
    </section>

    <!-- About Placeholder -->
    <section id="about" class="section">
        <div class="container">
            <h2>About Dennygnasty</h2>
            <p>Coming soon... Handcrafted with love in [Location]. Specializing in custom cakes, party small chops, and
                surprise deliveries.</p>
        </div>
    </section>

    <!-- Menu Placeholder -->
    <section id="menu" class="section">
        <div class="container">
            <h2>Our Menu</h2>
            <p>Menu items and prices coming soon...</p>
        </div>
    </section>

    <!-- Gallery Placeholder -->
    <section id="gallery" class="section">
        <div class="container">
            <h2>Gallery</h2>
            <div class="gallery-grid">
                <!-- We'll add images later -->
                <div class="placeholder-img">Cake Photo 1</div>
                <div class="placeholder-img">Small Chops 1</div>
                <div class="placeholder-img">Surprise Box 1</div>
                <!-- Add more when she sends photos -->
            </div>
        </div>
    </section>

    <!-- Contact & Map -->
    <section id="contact" class="section">
        <div class="container">
            <h2>Contact Us</h2>
            <p>WhatsApp: Coming soon<br>Call: Coming soon<br>Address: Coming soon</p>
            <div class="map-placeholder">
                <p>Google Map will be here</p>
            </div>
        </div>
    </section>

    <!-- Floating WhatsApp Button -->
    <a href="https://wa.me/234" class="whatsapp-float" target="_blank">
        <img src="https://upload.wikimedia.org/wikipedia/commons/6/6b/WhatsApp.svg" alt="WhatsApp">
    </a>

    <script src="js/main.js"></script>
    <!-- SCRIPTS -->
    <script src="https://cdn.jsdelivr.net/npm/bootstrap@5.3.2/dist/js/bootstrap.bundle.min.js"></script>

    <script src="https://cdn.jsdelivr.net/npm/aos@2.3.4/dist/aos.js"></script>


    <script>
        // Smooth scrolling for nav links
        document.querySelectorAll('a[href^="#"]').forEach(anchor => {
            anchor.addEventListener('click', function (e) {
                e.preventDefault();
                document.querySelector(this.getAttribute('href')).scrollIntoView({
                    behavior: 'smooth'
                });
            });
        });
    </script>
    <script>
        // Smooth scrolling (already there)
document.querySelectorAll('a[href^="#"]').forEach(anchor => {
    anchor.addEventListener('click', function (e) {
        e.preventDefault();
        document.querySelector(this.getAttribute('href')).scrollIntoView({
            behavior: 'smooth'
        });
    });
});

// Hamburger menu toggle
const hamburger = document.querySelector('.hamburger');
const navLinks = document.querySelector('.nav-links');

hamburger.addEventListener('click', () => {
    navLinks.classList.toggle('active');
    hamburger.classList.toggle('active'); // optional for animation
});
    </script>
</body>


</html>



* {
    margin: 0;
    padding: 0;
    box-sizing: border-box;
}

body {
    font-family: 'Poppins', sans-serif;
    color: #333;
    line-height: 1.6;
}

.container {
    max-width: 1200px;
    margin: 0 auto;
    padding: 0 20px;
}

/* Navbar */
.navbar {
    position: fixed;
    top: 0;
    width: 100%;
    background: rgba(255, 255, 255, 0.95);
    padding: 20px 50px;
    box-shadow: 0 2px 10px rgba(0,0,0,0.1);
    z-index: 1000;
    display: flex;
    justify-content: space-between;
    align-items: center;
}

.logo {
    font-family: 'Playfair Display', serif;
    font-size: 28px;
    color: #d4a017;
    font-weight: bold;
}

.nav-links {
    list-style: none;
    display: flex;
    gap: 30px;
}

.nav-links a {
    text-decoration: none;
    color: #4a2c2a;
    font-weight: 500;
    transition: color 0.3s;
}

.nav-links a:hover {
    color: #d4a017;
}

/* Hamburger Menu */
.hamburger {
    display: none;
    flex-direction: column;
    cursor: pointer;
}

.hamburger span {
    width: 25px;
    height: 3px;
    background: #4a2c2a;
    margin: 4px 0;
    transition: 0.3s;
}

/* Mobile Styles */
@media (max-width: 768px) {
    .hamburger {
        display: flex;
    }
    
    .nav-links {
        position: fixed;
        top: 80px;
        left: -100%;
        height: 100vh;
        width: 100%;
        background: rgba(255, 255, 255, 0.98);
        flex-direction: column;
        align-items: center;
        justify-content: flex-start;
        padding-top: 50px;
        transition: left 0.4s ease;
    }
    
    .nav-links.active {
        left: 0;
    }
    
    .nav-links li {
        margin: 20px 0;
    }
    
    .nav-links a {
        font-size: 24px;
    }
    
    .navbar {
        padding: 20px;
    }
}

/* Hero */
.hero {
    height: 100vh;
    background: linear-gradient(rgba(0, 0, 0, 0.4), rgba(0, 0, 0, 0.4)),
        url('https://img.freepik.com/free-photo/top-view-delicious-cake-arrangement_23-2148933608.jpg?semt=ais_hybrid&w=740&q=80') center/cover no-repeat;
    display: flex;
    align-items: center;
    justify-content: center;
    text-align: center;
    color: white;
}

.hero-content h1 {
    font-family: 'Playfair Display', serif;
    font-size: 70px;
    margin-bottom: 20px;
}

.hero-content p {
    font-size: 24px;
    margin-bottom: 40px;
}

.cta-btn {
    background: #d4a017;
    color: white;
    padding: 15px 30px;
    border-radius: 50px;
    text-decoration: none;
    font-weight: bold;
    transition: 0.3s;
}

.cta-btn:hover {
    background: #b58900;
}

/* Sections */
.section {
    padding: 100px 0;
    text-align: center;
}

.section h2 {
    font-family: 'Playfair Display', serif;
    font-size: 40px;
    color: #4a2c2a;
    margin-bottom: 30px;
}

/* Gallery Placeholder */
.gallery-grid {
    display: grid;
    grid-template-columns: repeat(auto-fit, minmax(300px, 1fr));
    gap: 20px;
}

.placeholder-img {
    height: 300px;
    background: #f0f0f0;
    border-radius: 10px;
    display: flex;
    align-items: center;
    justify-content: center;
    font-size: 18px;
    color: #999;
}

/* WhatsApp Float */
.whatsapp-float {
    position: fixed;
    width: 60px;
    height: 60px;
    bottom: 30px;
    right: 30px;
    background: #25d366;
    border-radius: 50%;
    text-align: center;
    box-shadow: 0 4px 10px rgba(0, 0, 0, 0.2);
    z-index: 1000;
    display: flex;
    align-items: center;
    justify-content: center;
}

.whatsapp-float img {
    width: 35px;
}

/* Mobile Responsive */
@media (max-width: 768px) {
    .navbar {
        padding: 20px;
        flex-direction: column;
    }

    .nav-links {
        margin-top: 20px;
        gap: 20px;
    }

    .hero-content h1 {
        font-size: 50px;
    }
}









    <!-- Instructor & Students Section -->

    <section id="instructor" class="section instructor-section">
        <div class="container">
            <h2 class="section-title">Meet Your Instructor & Happy Students</h2>
            <p class="section-subtitle">Learn from the best and join our growing family</p>

            <div class="instructor-grid">
                <!-- Instructor Photo -->
                <div class="instructor-card">
                    <img src="assets/img/dennyimg4.jpg" alt="Dennygdynasty - Your Instructor" class="instructor-img">
                    <div class="card-overlay">
                        <h3>Dennygdynasty</h3>
                        <p>Professional Baker & Trainer<br>
                            Passionate about teaching the art of perfect cakes & small chops</p>
                    </div>
                </div>

                <!-- Students Group Photo -->
                <div class="instructor-card">
                    <img src="assets/img/dennystudents3.jpg" alt="Dennygdynasty with her happy students"
                        class="instructor-img">
                    <div class="card-overlay">
                        <h3>Our Proud Students</h3>
                        <p>Graduates who have mastered baking & decorating under expert guidance<br>
                            Ready to start their own journey!</p>
                    </div>
                </div>
            </div>

            <div class="instructor-cta">
                <p>Join our next batch and become part of this success story 🎓</p>
                <a href="https://wa.me/2347043912511?text=Hi, I saw your training photos and want to join the next class!"
                    class="cta-btn large">Enroll Now</a>
            </div>
        </div>
    </section>




i want you to work on the responsiveness of all this phones please

    samsung Galaxy A51/71
    iphone 14 pro max
    iphone 12 pro
    iphone xr
    iphone 11
    ipad mini
    ipad air
    pixel 7

