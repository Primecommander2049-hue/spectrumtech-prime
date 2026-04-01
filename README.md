<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Spectrum Tech Marketing Website</title>

<link href="https://fonts.googleapis.com/css2?family=Poppins:wght@300;400;600;700&display=swap" rel="stylesheet">

<style>
*{
    margin:0;
    padding:0;
    box-sizing:border-box;
    font-family:'Poppins',sans-serif;
}

html,body{
    overflow-x:hidden;
    width:100%;
    scroll-behavior:smooth;
}

body{
    background:#0b0b14;
    color:#fff;
}

/* ================= HEADER ================= */
header{
    position:fixed;
    width:100%;
    padding:15px 6%;
    display:flex;
    justify-content:space-between;
    align-items:center;
    background:rgba(255,255,255,0.05);
    backdrop-filter:blur(15px);
    z-index:1000;
    transition:background .3s ease;
}

header h1{
    font-size:22px;
    background:linear-gradient(45deg,#00ffd5,#00aaff);
    -webkit-background-clip:text;
    -webkit-text-fill-color:transparent;
}

nav{
    display:flex;
    gap:20px;
    flex-wrap:wrap;
}

nav a{
    color:white;
    text-decoration:none;
    font-size:14px;
    transition:.3s;
}

nav a:hover{
    color:#00ffd5;
}

/* ================= HERO ================= */
.hero{
    min-height:100vh;
    display:flex;
    align-items:center;
    justify-content:center;
    text-align:center;
    padding:120px 20px 60px;
    background:
    radial-gradient(circle at top left,#6a5acd,transparent 40%),
    radial-gradient(circle at bottom right,#00f2ff,transparent 40%),
    linear-gradient(135deg,#0b0b14,#14142b);
    background-attachment: fixed;
}

.hero h1{
    font-size:clamp(1.8rem,5vw,3.8rem);
}

.hero span{
    background:linear-gradient(90deg,#00f2ff,#a855f7);
    -webkit-background-clip:text;
    -webkit-text-fill-color:transparent;
}

.hero p{
    margin:20px auto;
    max-width:750px;
    font-size:clamp(.9rem,2.5vw,1.2rem);
    opacity:.9;
}

/* ================= BUTTON ================= */
.btn{
    display:inline-block;
    padding:14px 35px;
    border-radius:50px;
    background:linear-gradient(90deg,#25D366,#00f2ff);
    color:#000;
    font-weight:600;
    text-decoration:none;
    transition:.3s;
}

.btn:hover{
    transform:translateY(-4px);
    box-shadow:0 15px 30px rgba(0,255,255,.5);
}

/* ===== ADDED BUTTON GROUP ===== */
.btn-group{
    display:flex;
    gap:15px;
    justify-content:center;
    flex-wrap:wrap;
}

/* ===== FLOATING BUTTON ===== */
.whatsapp{
    position:fixed;
    bottom:25px;
    right:25px;
    background:#25D366;
    color:#000;
    padding:18px 22px;
    border-radius:50%;
    font-size:1.5rem;
    text-decoration:none;
    box-shadow:0 20px 40px rgba(37,211,102,.6);
    transition:.3s;
}

.whatsapp:hover{
    transform:scale(1.1);
}

/* ================= SECTIONS ================= */
section{
    padding:90px 6%;
}

/* Section Titles */
.section-title{
    text-align:center;
    font-size:clamp(1.6rem,4vw,2.6rem);
    margin-bottom:50px;
}

/* ================= GRIDS ================= */
.services,
.services-grid,
.experience-cards{
    display:grid;
    grid-template-columns:repeat(auto-fit,minmax(250px,1fr));
    gap:25px;
}

/* ================= CARDS ================= */
.card,
.service-card,
.experience-card{
    background:rgba(255,255,255,.06);
    padding:25px;
    border-radius:20px;
    text-align:center;
    transition:.3s;
}

.card:hover,
.service-card:hover,
.experience-card:hover{
    transform:translateY(-10px);
    box-shadow:0 20px 40px rgba(0,255,255,0.25);
}

.service-card .price{
    font-size:1.4rem;
    font-weight:bold;
    color:#00ffd5;
}

/* ================= ABOUT ================= */
.about{
    max-width:900px;
    margin:auto;
    text-align:center;
    opacity:.9;
}

/* ================= TESTIMONIALS ================= */
.experience{
    padding:60px 6%;
}

/* ================= CONTACT ================= */
.contact-box{
    max-width:600px;
    margin:auto;
    background:rgba(255,255,255,.06);
    padding:40px;
    border-radius:20px;
    text-align:center;
}

.contact-box input,
.contact-box textarea{
    width:100%;
    padding:12px;
    margin-bottom:15px;
    border:none;
    border-radius:10px;
    font-size:1rem;
}

.contact-box textarea{
    resize:none;
    min-height:120px;
}

.contact-box button{
    width:100%;
    padding:14px;
    border:none;
    border-radius:30px;
    background:linear-gradient(90deg,#25D366,#00f2ff);
    cursor:pointer;
    font-weight:600;
    color:#000;
    transition: transform 0.3s, box-shadow 0.3s;
}

.contact-box button:hover{
    transform:translateY(-3px);
    box-shadow:0 10px 20px rgba(0,255,255,0.5);
}

/* ================= FOOTER ================= */
footer{
    text-align:center;
    padding:30px;
    background:#111;
}

/* ================= RESPONSIVE ================= */
@media(max-width:768px){
    header{
        flex-direction:column;
        gap:10px;
    }

    nav{
        justify-content:center;
    }

    section{
        padding:70px 5%;
    }
}

@media(max-width:480px){
    .hero{
        padding-top:140px;
    }

    .btn{
        padding:12px 25px;
        font-size:14px;
    }
}

/* ================= SCROLL ANIMATION ================= */
.fade-in{
    opacity:0;
    transform:translateY(40px);
    transition:all .8s ease;
}

.fade-in.show{
    opacity:1;
    transform:translateY(0);
}
</style>
</head>

<body>

<header>
    <h1>Spectrum Tech</h1>
    <nav>
        <a href="#home">Home</a>
        <a href="#webpricing">Web Pricing</a>
        <a href="#designpricing">Design Pricing</a>
        <a href="#contact">Contact</a>
    </nav>
</header>

<!-- HERO -->
<div class="hero" id="home">
    <div>
        <h1>Spectrum Tech. Transforming <span>Visions Into</span> Reality</h1>
        <p>
            To create cutting-edge software and technology solutions that transform businesses and improve lives.
        </p>

        <div class="btn-group">
            <a class="btn" href="#contact">Message Us Now</a>
            <a class="btn" href="file:///C:/Users/USER/Documents/New%20folder%20(2)/tesla.html">More Offers</a>
        </div>
    </div>
</div>

<!-- SERVICES -->
<section>
    <h2 class="section-title">Our Services</h2>
    <div class="services">
        <div class="card">
            <img src="https://images.unsplash.com/photo-1581291518857-4e27b48ff24e" style="width:100%; border-radius:10px; margin-bottom:15px;">
            <h3>Graphic Design</h3>
            <p>Logos, branding, flyers, posters, and social media designs.</p>
        </div>
        <div class="card">
            <img src="https://images.unsplash.com/photo-1677442136019-21780ecad995" style="width:100%; border-radius:10px; margin-bottom:15px;">
            <h3>Web Design</h3>
            <p>Modern, responsive websites for all devices.</p>
        </div>
        <div class="card">
            <img src="https://images.unsplash.com/photo-1522202176988-66273c2fd55f" style="width:100%; border-radius:10px; margin-bottom:15px;">
            <h3>Web Development</h3>
            <p>Fast, secure, and scalable websites.</p>
        </div>
    </div>
</section>

<!-- SOFTWARE DEVELOPMENT -->
<section>
    <h2 class="section-title">Software Development</h2>
    <div class="services">
        <div class="card">
            <h3>Custom Software</h3>
            <p>Tailored systems built specifically for your business operations.</p>
        </div>
        <div class="card">
            <h3>Mobile Apps</h3>
            <p>High-performance Android & iOS apps with modern UI.</p>
        </div>
        <div class="card">
            <h3>Web Applications</h3>
            <p>Dashboards, SaaS platforms, and scalable solutions.</p>
        </div>
    </div>
</section>

<!-- WEB PRICING -->
<section id="webpricing">
    <h2 class="section-title">Web Design & Prices</h2>
    <div class="services-grid">
        <div class="service-card"><h3>Basic</h3><span class="price">₦80,000</span></div>
        <div class="service-card"><h3>Standard</h3><span class="price">₦120,000</span></div>
        <div class="service-card"><h3>Premium</h3><span class="price">₦200,000</span></div>
        <div class="service-card"><h3>Ultimate</h3><span class="price">₦400,000</span></div>
    </div>
</section>

<!-- DESIGN PRICING -->
<section id="designpricing">
    <h2 class="section-title">Graphic Design & Prices</h2>
    <div class="services-grid">
        <div class="service-card"><h3>Basic</h3><span class="price">₦3,000</span></div>
        <div class="service-card"><h3>Standard</h3><span class="price">₦6,000</span></div>
        <div class="service-card"><h3>Professional</h3><span class="price">₦8,000</span></div>
        <div class="service-card"><h3>Exclusive</h3><span class="price">₦10,000</span></div>
    </div>
</section>

<!-- WHY CHOOSE US -->
<section>
    <h2 class="section-title">Why Choose Spectrum Tech?</h2>
    <div class="services">
        <div class="card">
            <h3>Innovative Solutions</h3>
            <p>We use cutting-edge technologies to stay ahead.</p>
        </div>
        <div class="card">
            <h3>Fast Delivery</h3>
            <p>We meet deadlines without compromising quality.</p>
        </div>
        <div class="card">
            <h3>Affordable Pricing</h3>
            <p>Premium services at competitive prices.</p>
        </div>
    </div>
</section>

<!-- TESTIMONIALS -->
<section class="experience">
    <h2 class="section-title">Testimonials</h2>
    <div class="experience-cards">
        <div class="experience-card">"The best design experience!" - Simon</div>
        <div class="experience-card">"Indeed a work worth a while." - Emily</div>
        <div class="experience-card">"Amazing work! My company exceeded expectations." - James</div>
    </div>
</section>

<!-- STATS / IMPACT -->
<section>
    <h2 class="section-title">Our Impact</h2>
    <div class="services">
        <div class="card">
            <h3>150+</h3>
            <p>Projects Completed</p>
        </div>
        <div class="card">
            <h3>100+</h3>
            <p>Happy Clients</p>
        </div>
        <div class="card">
            <h3>5★</h3>
            <p>Client Satisfaction</p>
        </div>
        <div class="card">
            <h3>24/7</h3>
            <p>Support</p>
        </div>
    </div>
</section>

<!-- CONTACT -->
<section id="contact">
    <h2 class="section-title">Send Us a Message</h2>
    <div class="contact-box">
        <input type="text" id="name" placeholder="Your Name" required>
        <textarea id="message" placeholder="Your Message" required></textarea>
        <button onclick="sendMessage()">Send Message on WhatsApp</button>
    </div>
</section>

<footer>
© 2025 Spectrum Tech. All Rights Reserved.
</footer>

<!-- FLOATING WHATSAPP -->
<a class="whatsapp" href="https://wa.me/2348012345678" target="_blank">💬</a>

<!-- WhatsApp Script -->
<script>
function sendMessage() {
    var name = document.getElementById("name").value.trim();
    var message = document.getElementById("message").value.trim();

    if(!name || !message){
        alert("Please enter both your name and message!");
        return;
    }

    var phoneNumber = "2348012345678"; // Replace with your WhatsApp number
    var text = "Hello, my name is " + name + ".\n" + message;
    var encodedText = encodeURIComponent(text);
    var url = "https://wa.me/" + phoneNumber + "?text=" + encodedText;
    
    window.open(url, "_blank");
}
</script>

</body>
</html>
