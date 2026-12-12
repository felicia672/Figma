# Ex09 Event Registration Web Application
## Date: 9.12.26

## AIM:
To design, develop and deploy a web application for event registration.

## DESIGN STEPS:

### Step 1:
Create a new frame.

### Step 2:
Select any one preset size of your choice.

### Step 3:
Select the shapes you need.

### Step 4:
Import images as needed.

### Step 5:
Create pages based on your need and link them.

### Step 6:

Validate the HTML and CSS code.

### Step 6:

Publish the website in the given URL.

## DESIGN TOOL:
Figma

## CODE:
```
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>ÉLÉGANCE | Grand Event</title>

    <link rel="preconnect" href="https://fonts.googleapis.com">
    <link href="https://fonts.googleapis.com/css2?family=Cormorant+Garamond:wght@400;500;600;700&family=Poppins:wght@300;400;500;600&display=swap" rel="stylesheet">

    <link rel="stylesheet" href="style.css">
</head>

<body>

    <!-- NAVIGATION -->
    <header>
        <div class="logo">ÉLÉGANCE<span>.</span></div>

        <nav>
            <a href="#home">Home</a>
            <a href="#about">About</a>
            <a href="#details">Event Details</a>
            <a href="#register">Register</a>
        </nav>

        <a href="#register" class="nav-btn">Reserve Your Seat</a>
    </header>


    <!-- HERO SECTION -->
    <section class="hero" id="home">

        <div class="hero-content">
            <p class="subtitle">AN EVENING BEYOND ORDINARY</p>

            <h1>
                Where Elegance<br>
                Meets <span>Experience.</span>
            </h1>

            <p class="hero-text">
                An extraordinary celebration of creativity,
                sophistication and unforgettable moments.
            </p>

            <div class="hero-buttons">
                <a href="#register" class="primary-btn">Register Now ↗</a>
                <a href="#about" class="secondary-btn">Discover More</a>
            </div>

            <div class="event-info">
                <div>
                    <small>DATE</small>
                    <p>25 JANUARY 2027</p>
                </div>

                <div>
                    <small>LOCATION</small>
                    <p>THE GRAND PALACE</p>
                </div>

                <div>
                    <small>TIME</small>
                    <p>06:00 PM ONWARDS</p>
                </div>
            </div>
        </div>

        <div class="hero-image">
            <div class="image-overlay">
                <p>AN EXPERIENCE TO REMEMBER</p>
            </div>
        </div>

    </section>


    <!-- ABOUT SECTION -->
    <section class="about" id="about">

        <p class="section-label">THE EXPERIENCE</p>

        <h2>More Than An Event.<br>
            <span>A Timeless Experience.</span>
        </h2>

        <p class="about-text">
            Step into an evening designed to inspire, connect and
            celebrate. From beautifully curated experiences to
            extraordinary conversations, every detail is thoughtfully
            crafted to make this occasion unforgettable.
        </p>

    </section>


    <!-- EVENT DETAILS -->
    <section class="details" id="details">

        <div class="details-heading">
            <p class="section-label">YOUR EVENING AWAITS</p>
            <h2>The Details</h2>
        </div>

        <div class="details-grid">

            <div class="detail-card">
                <span>01</span>
                <h3>The Date</h3>
                <p>25 January 2027</p>
            </div>

            <div class="detail-card">
                <span>02</span>
                <h3>The Venue</h3>
                <p>The Grand Palace, Chennai</p>
            </div>

            <div class="detail-card">
                <span>03</span>
                <h3>The Time</h3>
                <p>6:00 PM – 10:00 PM</p>
            </div>

            <div class="detail-card">
                <span>04</span>
                <h3>Dress Code</h3>
                <p>Formal & Elegant</p>
            </div>

        </div>
    </section>


    <!-- REGISTRATION SECTION -->
    <section class="registration" id="register">

        <div class="register-content">

            <p class="section-label">SECURE YOUR INVITATION</p>

            <h2>Be Part of<br>
                <span>Something Extraordinary.</span>
            </h2>

            <p class="register-text">
                Complete your registration below and reserve
                your place at this exclusive event.
            </p>

        </div>


        <form class="register-form" id="registrationForm">

            <h3>Guest Registration</h3>
            <p class="form-subtitle">We look forward to welcoming you.</p>

            <label for="name">Full Name</label>
            <input type="text" id="name"
                placeholder="Enter your full name" required>

            <label for="email">Email Address</label>
            <input type="email" id="email"
                placeholder="Enter your email" required>

            <label for="phone">Phone Number</label>
            <input type="tel" id="phone"
                placeholder="Enter your phone number" required>

            <label for="guests">Number of Guests</label>
            <select id="guests" required>
                <option value="">Select guests</option>
                <option value="1">1 Guest</option>
                <option value="2">2 Guests</option>
                <option value="3">3 Guests</option>
                <option value="4">4 Guests</option>
            </select>

            <label for="ticket">Ticket Category</label>
            <select id="ticket" required>
                <option value="">Choose your experience</option>
                <option value="Standard">Standard Access</option>
                <option value="Premium">Premium Access</option>
                <option value="VIP">VIP Experience</option>
            </select>

            <label for="message">Special Requests (Optional)</label>
            <textarea id="message"
                placeholder="Anything we should know?"></textarea>

            <button type="submit">Complete Registration ↗</button>

            <p class="privacy">
                By registering, you agree to our event terms
                and conditions.
            </p>

            <p id="successMessage"></p>

        </form>

    </section>


    <!-- FOOTER -->
    <footer>
        <div class="footer-logo">ÉLÉGANCE.</div>

        <p>Creating moments that last forever.</p>

        <p class="copyright">
            © 2026 ÉLÉGANCE EVENTS. ALL RIGHTS RESERVED.
        </p>
    </footer>


    <script src="script.js"></script>

</body>
</html>
```

## OUTPUT:
<img width="1877" height="902" alt="image" src="https://github.com/user-attachments/assets/1de2c5b1-424c-4073-bfd3-106c05d5b2d4" />
<img width="1880" height="901" alt="image" src="https://github.com/user-attachments/assets/53593aac-4744-4832-ad36-f7b36be69758" />
<img width="1868" height="907" alt="image" src="https://github.com/user-attachments/assets/7398d0f2-b945-4f46-9172-39ca9cb0dce5" />
<img width="1871" height="908" alt="image" src="https://github.com/user-attachments/assets/5b144480-469b-4807-96eb-448027b31263" />
<img width="1881" height="901" alt="image" src="https://github.com/user-attachments/assets/d4b0946c-2be1-4464-a25a-663ffd9e2848" />


## RESULT:
The program to design, develop and deploy a web application for event registration is completed successfully.
