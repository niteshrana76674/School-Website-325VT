<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Modern Academy - Welcome to Our School</title>
    
    <style>
        /* ==================== GENERAL STYLES ==================== */
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }

        body {
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
            line-height: 1.6;
            color: #333;
            background-color: #f4f4f4;
        }

        /* ==================== HEADER & NAVIGATION ==================== */
        header {
            background-color: #003d7a; /* Dark blue */
            color: white;
            padding: 1rem 0;
            position: sticky;
            top: 0;
            z-index: 100;
            box-shadow: 0 2px 5px rgba(0, 0, 0, 0.1);
        }

        .header-container {
            max-width: 1200px;
            margin: 0 auto;
            display: flex;
            justify-content: space-between;
            align-items: center;
            padding: 0 20px;
        }

        .school-name {
            font-size: 1.8rem;
            font-weight: bold;
            text-decoration: none;
            color: white;
        }

        /* Navigation Menu */
        nav ul {
            list-style: none;
            display: flex;
            gap: 2rem;
        }

        nav ul li a {
            color: white;
            text-decoration: none;
            font-weight: 500;
            transition: color 0.3s ease, border-bottom 0.3s ease;
            padding-bottom: 5px;
            border-bottom: 2px solid transparent;
        }

        nav ul li a:hover {
            color: #ffd700; /* Gold color on hover */
            border-bottom: 2px solid #ffd700;
        }

        /* Mobile Menu Toggle */
        .menu-toggle {
            display: none;
            background: none;
            border: none;
            color: white;
            font-size: 1.5rem;
            cursor: pointer;
        }

        /* ==================== MAIN SECTIONS ==================== */
        main {
            max-width: 1200px;
            margin: 0 auto;
            padding: 0 20px;
        }

        section {
            display: none;
            padding: 3rem 0;
            animation: fadeIn 0.5s ease-in;
        }

        section.active {
            display: block;
        }

        @keyframes fadeIn {
            from {
                opacity: 0;
                transform: translateY(10px);
            }
            to {
                opacity: 1;
                transform: translateY(0);
            }
        }

        /* ==================== HOME SECTION ==================== */
        #home {
            text-align: center;
            background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
            color: white;
            padding: 4rem 2rem;
            border-radius: 8px;
            margin-top: 2rem;
        }

        .banner {
            max-width: 100%;
            height: auto;
            border-radius: 8px;
            margin-top: 2rem;
            box-shadow: 0 4px 6px rgba(0, 0, 0, 0.1);
        }

        .welcome-message {
            font-size: 2.5rem;
            margin-bottom: 1rem;
            font-weight: bold;
        }

        .welcome-subtitle {
            font-size: 1.2rem;
            margin-bottom: 2rem;
        }

        .welcome-btn {
            background-color: #ffd700;
            color: #003d7a;
            padding: 0.8rem 2rem;
            border: none;
            border-radius: 5px;
            font-size: 1rem;
            font-weight: bold;
            cursor: pointer;
            transition: all 0.3s ease;
            margin-top: 1rem;
        }

        .welcome-btn:hover {
            background-color: #ffed4e;
            transform: scale(1.05);
            box-shadow: 0 4px 8px rgba(0, 0, 0, 0.2);
        }

        /* ==================== ABOUT SECTION ==================== */
        #about {
            background-color: white;
            border-radius: 8px;
            padding: 3rem;
            box-shadow: 0 2px 4px rgba(0, 0, 0, 0.1);
            line-height: 1.8;
        }

        #about h2 {
            color: #003d7a;
            font-size: 2rem;
            margin-bottom: 1.5rem;
            border-bottom: 3px solid #ffd700;
            padding-bottom: 0.5rem;
        }

        #about p {
            font-size: 1.05rem;
            margin-bottom: 1rem;
            color: #555;
        }

        /* ==================== COURSES SECTION ==================== */
        #courses {
            background-color: white;
            border-radius: 8px;
            padding: 3rem;
            box-shadow: 0 2px 4px rgba(0, 0, 0, 0.1);
        }

        #courses h2 {
            color: #003d7a;
            font-size: 2rem;
            margin-bottom: 2rem;
            border-bottom: 3px solid #ffd700;
            padding-bottom: 0.5rem;
        }

        .courses-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(280px, 1fr));
            gap: 2rem;
        }

        .course-card {
            background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
            color: white;
            padding: 2rem;
            border-radius: 8px;
            box-shadow: 0 2px 6px rgba(0, 0, 0, 0.1);
            transition: transform 0.3s ease, box-shadow 0.3s ease;
            cursor: pointer;
        }

        .course-card:hover {
            transform: translateY(-10px);
            box-shadow: 0 8px 15px rgba(0, 0, 0, 0.2);
        }

        .course-card h3 {
            font-size: 1.5rem;
            margin-bottom: 0.5rem;
        }

        .course-card p {
            font-size: 0.95rem;
            line-height: 1.6;
        }

        /* ==================== CONTACT SECTION ==================== */
        #contact {
            background-color: white;
            border-radius: 8px;
            padding: 3rem;
            box-shadow: 0 2px 4px rgba(0, 0, 0, 0.1);
            max-width: 600px;
            margin: 0 auto;
        }

        #contact h2 {
            color: #003d7a;
            font-size: 2rem;
            margin-bottom: 2rem;
            border-bottom: 3px solid #ffd700;
            padding-bottom: 0.5rem;
        }

        .form-group {
            margin-bottom: 1.5rem;
        }

        label {
            display: block;
            margin-bottom: 0.5rem;
            color: #333;
            font-weight: 500;
        }

        input,
        textarea {
            width: 100%;
            padding: 0.8rem;
            border: 2px solid #ddd;
            border-radius: 5px;
            font-size: 1rem;
            font-family: inherit;
            transition: border-color 0.3s ease;
        }

        input:focus,
        textarea:focus {
            outline: none;
            border-color: #667eea;
        }

        textarea {
            resize: vertical;
            min-height: 120px;
        }

        .submit-btn {
            background-color: #003d7a;
            color: white;
            padding: 0.8rem 2rem;
            border: none;
            border-radius: 5px;
            font-size: 1rem;
            font-weight: bold;
            cursor: pointer;
            width: 100%;
            transition: all 0.3s ease;
        }

        .submit-btn:hover {
            background-color: #005fa3;
            transform: scale(1.02);
        }

        .submit-btn:active {
            transform: scale(0.98);
        }

        /* ==================== FOOTER ==================== */
        footer {
            background-color: #003d7a;
            color: white;
            text-align: center;
            padding: 2rem;
            margin-top: 3rem;
        }

        footer p {
            font-size: 0.95rem;
        }

        /* ==================== RESPONSIVE DESIGN ==================== */
        @media (max-width: 768px) {
            /* Navigation for mobile */
            nav ul {
                display: none;
                flex-direction: column;
                gap: 1rem;
                position: absolute;
                top: 60px;
                left: 0;
                right: 0;
                background-color: #002d5a;
                padding: 1rem;
                width: 100%;
            }

            nav ul.active {
                display: flex;
            }

            .menu-toggle {
                display: block;
            }

            /* Header adjustments */
            .header-container {
                flex-direction: row;
            }

            .school-name {
                font-size: 1.3rem;
            }

            /* Home section */
            #home {
                padding: 2rem 1rem;
            }

            .welcome-message {
                font-size: 1.8rem;
            }

            .welcome-subtitle {
                font-size: 1rem;
            }

            /* Courses grid */
            .courses-grid {
                grid-template-columns: 1fr;
            }

            /* Contact form */
            #contact {
                padding: 2rem;
            }
        }

        @media (max-width: 480px) {
            .school-name {
                font-size: 1.1rem;
            }

            .welcome-message {
                font-size: 1.5rem;
            }

            #about h2,
            #courses h2,
            #contact h2 {
                font-size: 1.5rem;
            }

            .course-card h3 {
                font-size: 1.2rem;
            }
        }

        /* ==================== ERROR MESSAGE ==================== */
        .error-message {
            color: #d32f2f;
            font-size: 0.9rem;
            margin-top: 0.3rem;
            display: none;
        }

        input.error,
        textarea.error {
            border-color: #d32f2f;
        }
    </style>
</head>
<body>
    <!-- ==================== HEADER ==================== -->
    <header>
        <div class="header-container">
            <a href="#" class="school-name">🎓 Modern Academy</a>
            <button class="menu-toggle" id="menuToggle">☰</button>
            <nav>
                <ul id="navMenu">
                    <li><a href="#" onclick="showSection('home')">Home</a></li>
                    <li><a href="#" onclick="showSection('about')">About</a></li>
                    <li><a href="#" onclick="showSection('courses')">Courses</a></li>
                    <li><a href="#" onclick="showSection('contact')">Contact</a></li>
                </ul>
            </nav>
        </div>
    </header>

    <!-- ==================== MAIN CONTENT ==================== -->
    <main>
        <!-- HOME SECTION -->
        <section id="home" class="active">
            <div class="welcome-message">Welcome to Modern Academy</div>
            <div class="welcome-subtitle">Your Gateway to Quality Education</div>
            <p style="font-size: 1.1rem; margin-bottom: 1rem;">
                Join us in our mission to provide excellence in education and shape the future leaders of tomorrow.
            </p>
            <button class="welcome-btn" id="welcomeBtn">Click to Learn More!</button>
            <!-- Banner image placeholder -->
            <svg class="banner" viewBox="0 0 800 300" xmlns="http://www.w3.org/2000/svg">
                <defs>
                    <linearGradient id="bannerGrad" x1="0%" y1="0%" x2="100%" y2="100%">
                        <stop offset="0%" style="stop-color:#87ceeb;stop-opacity:1" />
                        <stop offset="100%" style="stop-color:#4a90e2;stop-opacity:1" />
                    </linearGradient>
                </defs>
                <rect width="800" height="300" fill="url(#bannerGrad)"/>
                <circle cx="100" cy="80" r="40" fill="#ffd700"/>
                <rect x="150" y="150" width="150" height="100" fill="white" rx="10"/>
                <rect x="350" y="150" width="150" height="100" fill="white" rx="10"/>
                <rect x="550" y="150" width="150" height="100" fill="white" rx="10"/>
                <text x="225" y="210" font-size="24" fill="#333" text-anchor="middle">Learning</text>
                <text x="425" y="210" font-size="24" fill="#333" text-anchor="middle">Growing</text>
                <text x="625" y="210" font-size="24" fill="#333" text-anchor="middle">Succeeding</text>
            </svg>
        </section>

        <!-- ABOUT SECTION -->
        <section id="about">
            <h2>About Modern Academy</h2>
            <p>
                Modern Academy is a leading educational institution dedicated to providing world-class education 
                to students of all ages. With over 20 years of experience in the field of education, we have successfully 
                produced thousands of successful graduates who are now making their mark in various fields.
            </p>
            <p>
                Our institution is equipped with state-of-the-art facilities, experienced faculty members, and a 
                comprehensive curriculum designed to meet the needs of the modern world. We believe in a student-centric 
                approach to learning that emphasizes critical thinking, creativity, and innovation.
            </p>
            <p>
                Our mission is to inspire and empower students to achieve their full potential and become responsible 
                citizens who contribute positively to society. We provide a nurturing environment where every student 
                can flourish academically and personally.
            </p>
        </section>

        <!-- COURSES SECTION -->
        <section id="courses">
            <h2>Our Courses</h2>
            <div class="courses-grid">
                <!-- Course 1 -->
                <div class="course-card">
                    <h3>📚 Mathematics</h3>
                    <p>
                        Master the fundamentals and advanced concepts of mathematics. Our experienced instructors 
                        teach problem-solving skills that are essential for success in science and engineering fields.
                    </p>
                </div>

                <!-- Course 2 -->
                <div class="course-card">
                    <h3>🔬 Science</h3>
                    <p>
                        Explore the wonders of physics, chemistry, and biology through hands-on experiments and 
                        interactive learning. Develop a deeper understanding of the natural world.
                    </p>
                </div>

                <!-- Course 3 -->
                <div class="course-card">
                    <h3>📖 English Literature</h3>
                    <p>
                        Enhance your reading, writing, and communication skills. Study classic and contemporary 
                        literature while developing critical thinking abilities.
                    </p>
                </div>

                <!-- Course 4 -->
                <div class="course-card">
                    <h3>💻 Computer Science</h3>
                    <p>
                        Learn programming languages, web development, and software engineering principles. 
                        Prepare for the digital future with cutting-edge technology skills.
                    </p>
                </div>
            </div>
        </section>

        <!-- CONTACT SECTION -->
        <section id="contact">
            <h2>Get in Touch</h2>
            <form id="contactForm">
                <!-- Name Input -->
                <div class="form-group">
                    <label for="name">Full Name</label>
                    <input type="text" id="name" name="name" placeholder="Enter your full name">
                    <span class="error-message" id="nameError">Please enter your name</span>
                </div>

                <!-- Email Input -->
                <div class="form-group">
                    <label for="email">Email Address</label>
                    <input type="email" id="email" name="email" placeholder="Enter your email">
                    <span class="error-message" id="emailError">Please enter a valid email</span>
                </div>

                <!-- Message Input -->
                <div class="form-group">
                    <label for="message">Message</label>
                    <textarea id="message" name="message" placeholder="Write your message here..."></textarea>
                    <span class="error-message" id="messageError">Please enter your message</span>
                </div>

                <!-- Submit Button -->
                <button type="submit" class="submit-btn">Send Message</button>
            </form>
        </section>
    </main>

    <!-- ==================== FOOTER ==================== -->
    <footer>
        <p>&copy; 2026 Modern Academy. All rights reserved. | Designed for Education Excellence</p>
    </footer>

    <!-- ==================== JAVASCRIPT ==================== -->
    <script>
        // ==================== SECTION NAVIGATION ====================
        /**
         * This function shows the selected section and hides others
         * @param {string} sectionId - The ID of the section to display
         */
        function showSection(sectionId) {
            // Get all sections
            const sections = document.querySelectorAll('section');
            
            // Hide all sections
            sections.forEach(section => {
                section.classList.remove('active');
            });
            
            // Show the selected section
            const selectedSection = document.getElementById(sectionId);
            if (selectedSection) {
                selectedSection.classList.add('active');
            }
            
            // Close mobile menu if open
            const navMenu = document.getElementById('navMenu');
            navMenu.classList.remove('active');
        }

        // ==================== MOBILE MENU TOGGLE ====================
        /**
         * This function toggles the mobile navigation menu
         */
        document.getElementById('menuToggle').addEventListener('click', function() {
            const navMenu = document.getElementById('navMenu');
            navMenu.classList.toggle('active');
        });

        // ==================== WELCOME BUTTON ====================
        /**
         * This button displays a welcome alert message
         * It demonstrates an interactive feature as requested
         */
        document.getElementById('welcomeBtn').addEventListener('click', function() {
            alert('🎓 Welcome to Modern Academy!\n\nWe are excited to have you here. Explore our courses and services to begin your learning journey!');
        });

        // ==================== FORM VALIDATION ====================
        /**
         * This function validates the contact form
         * It checks:
         * - Name field is not empty
         * - Email is in valid format
         * - Message field is not empty
         */
        function validateForm() {
            // Get form inputs
            const name = document.getElementById('name').value.trim();
            const email = document.getElementById('email').value.trim();
            const message = document.getElementById('message').value.trim();

            // Reset error states
            document.getElementById('name').classList.remove('error');
            document.getElementById('email').classList.remove('error');
            document.getElementById('message').classList.remove('error');
            document.getElementById('nameError').style.display = 'none';
            document.getElementById('emailError').style.display = 'none';
            document.getElementById('messageError').style.display = 'none';

            let isValid = true;

            // Validate name
            if (name === '') {
                document.getElementById('name').classList.add('error');
                document.getElementById('nameError').style.display = 'block';
                isValid = false;
            }

            // Validate email format using regular expression
            const emailPattern = /^[^\s@]+@[^\s@]+\.[^\s@]+$/;
            if (email === '') {
                document.getElementById('email').classList.add('error');
                document.getElementById('emailError').textContent = 'Please enter your email';
                document.getElementById('emailError').style.display = 'block';
                isValid = false;
            } else if (!emailPattern.test(email)) {
                document.getElementById('email').classList.add('error');
                document.getElementById('emailError').textContent = 'Please enter a valid email address';
                document.getElementById('emailError').style.display = 'block';
                isValid = false;
            }

            // Validate message
            if (message === '') {
                document.getElementById('message').classList.add('error');
                document.getElementById('messageError').style.display = 'block';
                isValid = false;
            }

            return isValid;
        }

        // ==================== FORM SUBMISSION ====================
        /**
         * This function handles form submission
         * It validates the form and displays a success message
         */
        document.getElementById('contactForm').addEventListener('submit', function(event) {
            // Prevent form from actually submitting to a server
            event.preventDefault();

            // Validate the form
            if (validateForm()) {
                // Get form values for display
                const name = document.getElementById('name').value;
                
                // Show success message
                alert('Thank you for contacting us, ' + name + '!\n\nWe have received your message and will get back to you soon. Your inquiry is important to us!');

                // Reset the form
                document.getElementById('contactForm').reset();
            }
        });

        // ==================== INITIALIZE ====================
        /**
         * Show home section by default when page loads
         */
        showSection('home');
    </script>
</body>
</html>
