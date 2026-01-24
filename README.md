<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>JustListen - Free, Ad-Free Music Streaming</title>
    <link rel="preconnect" href="https://fonts.googleapis.com">
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
    <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;600&family=Playfair+Display:wght@700&display=swap" rel="stylesheet">
    <style>
        /* Reset and Base Styles */
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }
        body {
            font-family: 'Inter', sans-serif;
            background: linear-gradient(135deg, #0a0a2e, #16213e, #1a1a2e);
            color: #e0e0e0;
            line-height: 1.6;
            overflow-x: hidden;
        }
        h1, h2, h3 {
            font-family: 'Playfair Display', serif;
        }
        a {
            color: #00d4ff;
            text-decoration: none;
        }
        a:hover {
            text-decoration: underline;
        }

        /* Glassmorphism Utility */
        .glass {
            background: rgba(255, 255, 255, 0.1);
            backdrop-filter: blur(10px);
            border: 1px solid rgba(255, 255, 255, 0.2);
            border-radius: 15px;
            box-shadow: 0 8px 32px rgba(0, 0, 0, 0.3);
        }

        /* Header */
        header {
            position: fixed;
            top: 0;
            width: 100%;
            padding: 1rem 2rem;
            display: flex;
            justify-content: space-between;
            align-items: center;
            z-index: 1000;
            background: rgba(10, 10, 46, 0.8);
            backdrop-filter: blur(10px);
        }
        .logo {
            font-size: 1.5rem;
            font-weight: 700;
            color: #00d4ff;
        }

        /* Hero Section */
        .hero {
            height: 100vh;
            display: flex;
            flex-direction: column;
            justify-content: center;
            align-items: center;
            text-align: center;
            padding: 2rem;
            background: url('https://via.placeholder.com/1920x1080/0a0a2e/ffffff?text=Music+Background') no-repeat center/cover;
        }
        .hero h1 {
            font-size: 3rem;
            margin-bottom: 1rem;
            animation: fadeIn 2s ease-in-out;
        }
        .hero p {
            font-size: 1.2rem;
            margin-bottom: 2rem;
            max-width: 600px;
        }
        .cta-button {
            padding: 0.75rem 1.5rem;
            background: linear-gradient(45deg, #00d4ff, #1a1a2e);
            color: white;
            border: none;
            border-radius: 25px;
            cursor: pointer;
            font-size: 1rem;
            transition: transform 0.3s;
        }
        .cta-button:hover {
            transform: scale(1.05);
        }

        /* Login/Sign-Up Form */
        .form-container {
            max-width: 400px;
            margin: 2rem auto;
            padding: 2rem;
            glass;
            animation: slideUp 1s ease-out;
        }
        .form-container h2 {
            text-align: center;
            margin-bottom: 1.5rem;
        }
        input {
            width: 100%;
            padding: 0.75rem;
            margin-bottom: 1rem;
            border: 1px solid rgba(255, 255, 255, 0.3);
            border-radius: 10px;
            background: rgba(255, 255, 255, 0.1);
            color: #e0e0e0;
            font-size: 1rem;
        }
        input:focus {
            outline: none;
            border-color: #00d4ff;
            box-shadow: 0 0 10px rgba(0, 212, 255, 0.5);
        }
        button {
            width: 100%;
            padding: 0.75rem;
            margin-bottom: 1rem;
            background: #00d4ff;
            color: #1a1a2e;
            border: none;
            border-radius: 10px;
            cursor: pointer;
            font-size: 1rem;
            transition: background 0.3s;
        }
        button:hover {
            background: #0099cc;
        }
        .social-login {
            display: flex;
            justify-content: space-between;
        }
        .social-login button {
            width: 48%;
            background: rgba(255, 255, 255, 0.1);
            color: #e0e0e0;
        }

        /* Features Section */
        .features {
            padding: 4rem 2rem;
            text-align: center;
        }
        .features h2 {
            margin-bottom: 2rem;
        }
        .feature-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
            gap: 2rem;
        }
        .feature {
            padding: 2rem;
            glass;
            transition: transform 0.3s;
        }
        .feature:hover {
            transform: translateY(-10px);
        }

        /* Footer */
        footer {
            padding: 2rem;
            text-align: center;
            background: rgba(10, 10, 46, 0.8);
        }

        /* Animations */
        @keyframes fadeIn {
            from { opacity: 0; transform: translateY(20px); }
            to { opacity: 1; transform: translateY(0); }
        }
        @keyframes slideUp {
            from { opacity: 0; transform: translateY(50px); }
            to { opacity: 1; transform: translateY(0); }
        }

        /* Responsive */
        @media (max-width: 768px) {
            .hero h1 { font-size: 2rem; }
            .feature-grid { grid-template-columns: 1fr; }
        }
    </style>
</head>
<body>
    <header>
        <div class="logo">JustListen</div>
        <nav>
            <a href="#features">Features</a> | <a href="#signup">Sign Up</a>
        </nav>
    </header>

    <section class="hero">
        <h1>Just Listen. Freely.</h1>
        <p>Experience unlimited, ad-free music streaming like Spotify—but completely free. Discover millions of songs, podcasts, and more with personalized playlists and a sleek, immersive interface.</p>
        <button class="cta-button" onclick="document.getElementById('signup').scrollIntoView()">Get Started</button>
    </section>

    <section id="signup" class="form-container">
        <h2>Sign Up or Log In</h2>
        <form>
            <input type="email" placeholder="Email" required>
            <input type="password" placeholder="Password" required>
            <button type="submit">Sign Up</button>
            <div class="social-login">
                <button type="button">Sign Up with Google</button>
                <button type="button">Sign Up with Apple</button>
            </div>
        </form>
        <p>Already have an account? <a href="#">Log In</a></p>
    </section>

    <section id="features" class="features">
        <h2>Why JustListen?</h2>
        <div class="feature-grid">
            <div class="feature">
                <h3>Ad-Free & Free Forever</h3>
                <p>No subscriptions, no interruptions. Stream unlimited music without cost.</p>
            </div>
            <div class="feature">
                <h3>Personalized Discovery</h3>
                <p>AI-driven playlists and recommendations tailored to your taste.</p>
            </div>
            <div class="feature">
                <h3>High-Quality Audio</h3>
                <p>Enjoy lossless streaming and offline downloads up to 320 kbps.</p>
            </div>
            <div class="feature">
                <h3>Glassmorphism Design</h3>
                <p>A modern, blue-themed interface with smooth animations and glass effects.</p>
            </div>
        </div>
    </section>

    <footer>
        <p>&copy; 2023 JustListen. Democratizing music access worldwide.</p>
        <p><a href="#">Privacy Policy</a> | <a href="#">Terms of Service</a></p>
    </footer>

    <script>
        // Simple JS for form animation (expand on focus)
        document.querySelectorAll('input').forEach(input => {
            input.addEventListener('focus', () => {
                input.style.transform = 'scale(1.02)';
            });
            input.addEventListener('blur', () => {
                input.style.transform = 'scale(1)';
            });
        });
    </script>
</body>
</html>
