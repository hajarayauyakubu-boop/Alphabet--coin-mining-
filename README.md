# Alphabet--coin-mining-
ACM
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Alphabet Coin Mining - Learn Crypto Mining</title>
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.4.0/css/all.min.css">
    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
        }

        :root {
            --primary: #2c5aa0;
            --secondary: #00d4ff;
            --accent: #f0f8ff;
            --dark: #1a2b4c;
            --light: #ffffff;
            --success: #28a745;
        }

        body {
            background-color: #f5f7fa;
            color: #333;
            line-height: 1.6;
        }

        .container {
            width: 90%;
            max-width: 1200px;
            margin: 0 auto;
            padding: 0 20px;
        }

        /* Header */
        header {
            background-color: var(--dark);
            color: var(--light);
            box-shadow: 0 2px 10px rgba(0, 0, 0, 0.1);
            position: sticky;
            top: 0;
            z-index: 100;
        }

        .navbar {
            display: flex;
            justify-content: space-between;
            align-items: center;
            padding: 20px 0;
        }

        .logo {
            display: flex;
            align-items: center;
            font-size: 24px;
            font-weight: 700;
            color: var(--secondary);
        }

        .logo i {
            margin-right: 10px;
        }

        .nav-links {
            display: flex;
            list-style: none;
        }

        .nav-links li {
            margin-left: 30px;
        }

        .nav-links a {
            text-decoration: none;
            color: var(--light);
            font-weight: 500;
            transition: color 0.3s;
        }

        .nav-links a:hover {
            color: var(--secondary);
        }

        .auth-buttons {
            display: flex;
            gap: 15px;
        }

        .btn {
            display: inline-block;
            padding: 10px 25px;
            border-radius: 30px;
            font-weight: 600;
            text-decoration: none;
            transition: all 0.3s;
            cursor: pointer;
            border: none;
        }

        .btn-outline {
            border: 2px solid var(--secondary);
            color: var(--secondary);
            background: transparent;
        }

        .btn-primary {
            background-color: var(--secondary);
            color: var(--dark);
        }

        .btn:hover {
            transform: translateY(-3px);
            box-shadow: 0 5px 15px rgba(0, 0, 0, 0.1);
        }

        /* Hero Section */
        .hero {
            background: linear-gradient(135deg, var(--dark) 0%, #1a2b4c 100%);
            color: var(--light);
            padding: 100px 0;
            text-align: center;
        }

        .hero h1 {
            font-size: 3.5rem;
            margin-bottom: 20px;
            font-weight: 700;
        }

        .hero p {
            font-size: 1.2rem;
            max-width: 700px;
            margin: 0 auto 30px;
            color: #ccc;
        }

        .hero-buttons {
            display: flex;
            justify-content: center;
            gap: 20px;
            margin-top: 30px;
        }

        /* Features */
        .section-title {
            text-align: center;
            margin: 60px 0 40px;
            font-size: 2.2rem;
            color: var(--dark);
        }

        .features {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(300px, 1fr));
            gap: 30px;
            margin-bottom: 60px;
        }

        .feature-card {
            background: var(--light);
            border-radius: 10px;
            padding: 30px;
            box-shadow: 0 5px 15px rgba(0, 0, 0, 0.05);
            transition: transform 0.3s;
            text-align: center;
        }

        .feature-card:hover {
            transform: translateY(-10px);
        }

        .feature-icon {
            font-size: 40px;
            color: var(--secondary);
            margin-bottom: 20px;
        }

        .feature-card h3 {
            margin-bottom: 15px;
            color: var(--dark);
        }

        /* Pricing */
        .pricing {
            background: var(--accent);
            padding: 80px 0;
        }

        .pricing-cards {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(280px, 1fr));
            gap: 30px;
        }

        .pricing-card {
            background: var(--light);
            border-radius: 10px;
            padding: 40px 30px;
            box-shadow: 0 5px 20px rgba(0, 0, 0, 0.1);
            text-align: center;
            position: relative;
            transition: transform 0.3s;
        }

        .pricing-card:hover {
            transform: translateY(-10px);
        }

        .pricing-card.popular {
            border: 2px solid var(--secondary);
            transform: scale(1.05);
        }

        .pricing-card.popular:hover {
            transform: scale(1.05) translateY(-10px);
        }

        .popular-badge {
            position: absolute;
            top: -15px;
            left: 50%;
            transform: translateX(-50%);
            background: var(--secondary);
            color: var(--dark);
            padding: 5px 20px;
            border-radius: 30px;
            font-weight: 600;
            font-size: 0.9rem;
        }

        .price {
            font-size: 3rem;
            font-weight: 700;
            color: var(--dark);
            margin: 20px 0;
        }

        .price span {
            font-size: 1rem;
            color: #777;
        }

        .pricing-features {
            list-style: none;
            margin: 30px 0;
            text-align: left;
        }

        .pricing-features li {
            margin-bottom: 15px;
            display: flex;
            align-items: center;
        }

        .pricing-features i {
            color: var(--success);
            margin-right: 10px;
        }

        /* Registration Form */
        .registration {
            padding: 80px 0;
            background: var(--light);
        }

        .form-container {
            max-width: 500px;
            margin: 0 auto;
            background: var(--accent);
            padding: 40px;
            border-radius: 10px;
            box-shadow: 0 5px 20px rgba(0, 0, 0, 0.1);
        }

        .form-toggle {
            display: flex;
            margin-bottom: 30px;
            border-radius: 30px;
            background: #e9ecef;
            padding: 5px;
        }

        .toggle-btn {
            flex: 1;
            text-align: center;
            padding: 10px;
            border-radius: 30px;
            cursor: pointer;
            transition: all 0.3s;
        }

        .toggle-btn.active {
            background: var(--primary);
            color: white;
        }

        .form-group {
            margin-bottom: 20px;
        }

        .form-group label {
            display: block;
            margin-bottom: 8px;
            font-weight: 500;
        }

        .form-control {
            width: 100%;
            padding: 12px 15px;
            border: 1px solid #ddd;
            border-radius: 5px;
            font-size: 1rem;
            transition: border 0.3s;
        }

        .form-control:focus {
            border-color: var(--primary);
            outline: none;
        }

        /* Footer */
        footer {
            background-color: var(--dark);
            color: var(--light);
            padding: 60px 0 20px;
        }

        .footer-content {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(200px, 1fr));
            gap: 40px;
            margin-bottom: 40px;
        }

        .footer-column h3 {
            font-size: 1.2rem;
            margin-bottom: 20px;
            color: var(--secondary);
        }

        .footer-links {
            list-style: none;
        }

        .footer-links li {
            margin-bottom: 10px;
        }

        .footer-links a {
            color: #ccc;
            text-decoration: none;
            transition: color 0.3s;
        }

        .footer-links a:hover {
            color: var(--secondary);
        }

        .social-icons {
            display: flex;
            gap: 15px;
            margin-top: 20px;
        }

        .social-icons a {
            display: flex;
            align-items: center;
            justify-content: center;
            width: 40px;
            height: 40px;
            background-color: #2c3e50;
            border-radius: 50%;
            color: var(--light);
            text-decoration: none;
            transition: background-color 0.3s;
        }

        .social-icons a:hover {
            background-color: var(--secondary);
        }

        .copyright {
            text-align: center;
            padding-top: 20px;
            border-top: 1px solid #444;
            color: #999;
            font-size: 0.9rem;
        }

        /* Responsive */
        @media (max-width: 768px) {
            .nav-links {
                display: none;
            }

            .hero h1 {
                font-size: 2.5rem;
            }

            .hero-buttons {
                flex-direction: column;
                align-items: center;
            }

            .pricing-card.popular {
                transform: none;
            }
            
            .pricing-card.popular:hover {
                transform: translateY(-10px);
            }
        }
    </style>
</head>
<body>
    <!-- Header -->
    <header>
        <div class="container">
            <nav class="navbar">
                <div class="logo">
                    <i class="fas fa-coins"></i>
                    <span>Alphabet Coin Mining</span>
                </div>
                <ul class="nav-links">
                    <li><a href="#">Home</a></li>
                    <li><a href="#">Learn</a></li>
                    <li><a href="#">Mining Tools</a></li>
                    <li><a href="#">Pricing</a></li>
                    <li><a href="#">About</a></li>
                </ul>
                <div class="auth-buttons">
                    <button class="btn btn-outline" onclick="showLogin()">Login</button>
                    <button class="btn btn-primary" onclick="showRegister()">Sign Up</button>
                </div>
            </nav>
        </div>
    </header>

    <!-- Hero Section -->
    <section class="hero">
        <div class="container">
            <h1>Learn Cryptocurrency Mining The Right Way</h1>
            <p>Master the fundamentals of blockchain mining with our comprehensive educational platform. Start with free lessons or upgrade to premium for advanced strategies.</p>
            <div class="hero-buttons">
                <button class="btn btn-primary" onclick="showRegister()">Start Learning Free</button>
                <button class="btn btn-outline" onclick="scrollToPricing()">View Premium Plans</button>
            </div>
        </div>
    </section>

    <!-- Features -->
    <section class="container">
        <h2 class="section-title">What You'll Learn</h2>
        <div class="features">
            <div class="feature-card">
                <div class="feature-icon">
                    <i class="fas fa-laptop-code"></i>
                </div>
                <h3>Mining Fundamentals</h3>
                <p>Understand blockchain technology, proof of work, and how mining actually functions in the crypto ecosystem.</p>
            </div>
            <div class="feature-card">
                <div class="feature-icon">
                    <i class="fas fa-calculator"></i>
                </div>
                <h3>Profitability Analysis</h3>
                <p>Learn to calculate mining profitability, electricity costs, and ROI for different cryptocurrencies.</p>
            </div>
            <div class="feature-card">
                <div class="feature-icon">
                    <i class="fas fa-tools"></i>
                </div>
                <h3>Hardware Setup</h3>
                <p>Step-by-step guides for setting up mining rigs, optimizing performance, and troubleshooting issues.</p>
            </div>
        </div>
    </section>

    <!-- Pricing -->
    <section class="pricing" id="pricing">
        <div class="container">
            <h2 class="section-title">Membership Plans</h2>
            <div class="pricing-cards">
                <div class="pricing-card">
                    <h3>Free Tier</h3>
                    <div class="price">$0 <span>/ forever</span></div>
                    <ul class="pricing-features">
                        <li><i class="fas fa-check"></i> Basic mining tutorials</li>
                        <li><i class="fas fa-check"></i> Community forum access</li>
                        <li><i class="fas fa-check"></i> Weekly newsletter</li>
                        <li><i class="fas fa-times"></i> Advanced strategies</li>
                        <li><i class="fas fa-times"></i> Personalized coaching</li>
                        <li><i class="fas fa-times"></i> Mining calculator tools</li>
                    </ul>
                    <button class="btn btn-outline" onclick="showRegister()">Get Started</button>
                </div>
                <div class="pricing-card popular">
                    <div class="popular-badge">MOST POPULAR</div>
                    <h3>Premium</h3>
                    <div class="price">$29 <span>/ month</span></div>
                    <ul class="pricing-features">
                        <li><i class="fas fa-check"></i> All free features</li>
                        <li><i class="fas fa-check"></i> Advanced mining strategies</li>
                        <li><i class="fas fa-check"></i> Hardware optimization guides</li>
                        <li><i class="fas fa-check"></i> Exclusive webinars</li>
                        <li><i class="fas fa-check"></i> Profitability calculators</li>
                        <li><i class="fas fa-check"></i> Direct expert support</li>
                    </ul>
                    <button class="btn btn-primary" onclick="showRegister()">Go Premium</button>
                </div>
                <div class="pricing-card">
                    <h3>Pro Miner</h3>
                    <div class="price">$99 <span>/ month</span></div>
                    <ul class="pricing-features">
                        <li><i class="fas fa-check"></i> All premium features</li>
                        <li><i class="fas fa-check"></i> Custom mining setup</li>
                        <li><i class="fas fa-check"></i> 1-on-1 coaching sessions</li>
                        <li><i class="fas fa-check"></i> Early access to new content</li>
                        <li><i class="fas fa-check"></i> Portfolio analysis</li>
                        <li><i class="fas fa-check"></i> Priority support</li>
                    </ul>
                    <button class="btn btn-outline" onclick="showRegister()">Choose Pro</button>
                </div>
            </div>
        </div>
    </section>

    <!-- Registration Form -->
    <section class="registration" id="registration">
        <div class="container">
            <div class="form-container">
                <div class="form-toggle">
                    <div class="toggle-btn active" id="login-toggle">Login</div>
                    <div class="toggle-btn" id="register-toggle">Register</div>
                </div>
                
                <form id="login-form">
                    <div class="form-group">
                        <label for="login-email">Email or Phone</label>
                        <input type="text" id="login-email" class="form-control" placeholder="Enter your email or phone number" required>
                    </div>
                    <div class="form-group">
                        <label for="login-password">Password</label>
                        <input type="password" id="login-password" class="form-control" placeholder="Enter your password" required>
                    </div>
                    <button type="submit" class="btn btn-primary" style="width: 100%;">Login to Account</button>
                </form>
                
                <form id="register-form" style="display: none;">
                    <div class="form-group">
                        <label for="register-name">Full Name</label>
                        <input type="text" id="register-name" class="form-control" placeholder="Enter your full name" required>
                    </div>
                    <div class="form-group">
                        <label for="register-email">Email Address</label>
                        <input type="email" id="register-email" class="form-control" placeholder="Enter your email" required>
                    </div>
                    <div class="form-group">
                        <label for="register-phone">Phone Number (Optional)</label>
                        <input type="tel" id="register-phone" class="form-control" placeholder="Enter your phone number">
                    </div>
                    <div class="form-group">
                        <label for="register-password">Password</label>
                        <input type="password" id="register-password" class="form-control" placeholder="Create a password" required>
                    </div>
                    <div class="form-group">
                        <label for="register-plan">Select Plan</label>
                        <select id="register-plan" class="form-control" required>
                            <option value="free">Free Tier</option>
                            <option value="premium">Premium - $29/month</option>
                            <option value="pro">Pro Miner - $99/month</option>
                        </select>
                    </div>
                    <button type="submit" class="btn btn-primary" style="width: 100%;">Create Account</button>
                </form>
            </div>
        </div>
    </section>

    <!-- Footer -->
    <footer>
        <div class="container">
            <div class="footer-content">
                <div class="footer-column">
                    <h3>Alphabet Coin Mining</h3>
                    <p>Educational platform for learning cryptocurrency mining strategies and techniques.</p>
                    <div class="social-icons">
                        <a href="#"><i class="fab fa-twitter"></i></a>
                        <a href="#"><i class="fab fa-discord"></i></a>
                        <a href="#"><i class="fab fa-youtube"></i></a>
                        <a href="#"><i class="fab fa-telegram"></i></a>
                    </div>
                </div>
                <div class="footer-column">
                    <h3>Learning Resources</h3>
                    <ul class="footer-links">
                        <li><a href="#">Mining Basics</a></li>
                        <li><a href="#">Hardware Guides</a></li>
                        <li><a href="#">Profitability Calculator</a></li>
                        <li><a href="#">Glossary</a></li>
                        <li><a href="#">Blog</a></li>
                    </ul>
                </div>
                <div class="footer-column">
                    <h3>Company</h3>
                    <ul class="footer-links">
                        <li><a href="#">About Us</a></li>
                        <li><a href="#">Contact</a></li>
                        <li><a href="#">Privacy Policy</a></li>
                        <li><a href="#">Terms of Service</a></li>
       
