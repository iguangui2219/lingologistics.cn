<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Lingo Logistics | Worldwide Supply Chain Solutions</title>
    <meta name="description" content="Lingo Logistics provides global freight forwarding, warehousing, and supply chain solutions across 150+ countries.">
    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }

        :root {
            --primary: #1e3a8a;
            --primary-dark: #1e40af;
            --accent: #dc2626;
            --accent-light: #ef4444;
            --text: #1f2937;
            --text-light: #6b7280;
            --bg: #ffffff;
            --bg-alt: #f8fafc;
            --border: #e5e7eb;
        }

        html {
            scroll-behavior: smooth;
        }

        body {
            font-family: -apple-system, BlinkMacSystemFont, 'Segoe UI', 'Helvetica Neue', Arial, sans-serif;
            color: var(--text);
            line-height: 1.6;
            overflow-x: hidden;
        }

        /* Language Switcher */
        .lang-switcher {
            display: flex;
            align-items: center;
            gap: 0.5rem;
            margin-right: 1.5rem;
        }

        .lang-btn {
            background: none;
            border: 1px solid var(--border);
            padding: 0.4rem 0.8rem;
            border-radius: 6px;
            cursor: pointer;
            font-size: 0.875rem;
            font-weight: 500;
            color: var(--text-light);
            transition: all 0.3s;
            display: flex;
            align-items: center;
            gap: 0.25rem;
        }

        .lang-btn.active {
            background: var(--primary);
            color: white;
            border-color: var(--primary);
        }

        .lang-btn:hover:not(.active) {
            border-color: var(--primary);
            color: var(--primary);
        }

        /* Navigation */
        .navbar {
            position: fixed;
            top: 0;
            width: 100%;
            background: rgba(255, 255, 255, 0.95);
            backdrop-filter: blur(10px);
            z-index: 1000;
            border-bottom: 1px solid var(--border);
            transition: all 0.3s ease;
        }

        .nav-container {
            max-width: 1200px;
            margin: 0 auto;
            padding: 0 2rem;
            display: flex;
            justify-content: space-between;
            align-items: center;
            height: 70px;
        }

        .logo {
            display: flex;
            align-items: center;
            gap: 0.75rem;
            font-size: 1.5rem;
            font-weight: 700;
            color: var(--primary);
            text-decoration: none;
        }

        .logo-icon {
            width: 40px;
            height: 40px;
            background: var(--primary);
            border-radius: 8px;
            display: flex;
            align-items: center;
            justify-content: center;
            color: white;
            font-size: 1.2rem;
            font-weight: 800;
        }

        .nav-links {
            display: flex;
            gap: 2.5rem;
            list-style: none;
        }

        .nav-links a {
            text-decoration: none;
            color: var(--text);
            font-weight: 500;
            font-size: 0.95rem;
            transition: color 0.3s;
            position: relative;
        }

        .nav-links a:hover {
            color: var(--primary);
        }

        .nav-links a::after {
            content: '';
            position: absolute;
            bottom: -5px;
            left: 0;
            width: 0;
            height: 2px;
            background: var(--primary);
            transition: width 0.3s;
        }

        .nav-links a:hover::after {
            width: 100%;
        }

        .nav-cta {
            background: var(--primary);
            color: white;
            padding: 0.6rem 1.5rem;
            border-radius: 6px;
            text-decoration: none;
            font-weight: 600;
            transition: all 0.3s;
        }

        .nav-cta:hover {
            background: var(--primary-dark);
            transform: translateY(-2px);
            box-shadow: 0 4px 12px rgba(30, 58, 138, 0.3);
        }

        .mobile-menu-btn {
            display: none;
            background: none;
            border: none;
            font-size: 1.5rem;
            cursor: pointer;
            color: var(--text);
        }

        /* Hero Section */
        .hero {
            margin-top: 70px;
            min-height: calc(100vh - 70px);
            background: linear-gradient(135deg, var(--primary) 0%, #0f172a 100%);
            display: flex;
            align-items: center;
            position: relative;
            overflow: hidden;
        }

        .hero::before {
            content: '';
            position: absolute;
            top: 0;
            left: 0;
            right: 0;
            bottom: 0;
            background: url('data:image/svg+xml,<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 100 100"><circle cx="50" cy="50" r="40" fill="none" stroke="rgba(255,255,255,0.03)" stroke-width="0.5"/></svg>');
            background-size: 100px 100px;
            opacity: 0.5;
        }

        .hero-container {
            max-width: 1200px;
            margin: 0 auto;
            padding: 4rem 2rem;
            display: grid;
            grid-template-columns: 1fr 1fr;
            gap: 4rem;
            align-items: center;
            position: relative;
            z-index: 1;
        }

        .hero-content h1 {
            font-size: 3.5rem;
            color: white;
            line-height: 1.2;
            margin-bottom: 1.5rem;
            font-weight: 800;
        }

        .hero-content h1 span {
            color: #60a5fa;
        }

        .hero-content p {
            font-size: 1.25rem;
            color: rgba(255, 255, 255, 0.85);
            margin-bottom: 2rem;
            line-height: 1.8;
        }

        .hero-stats {
            display: flex;
            gap: 2rem;
            margin-bottom: 2.5rem;
        }

        .stat-item {
            text-align: center;
        }

        .stat-number {
            font-size: 2rem;
            font-weight: 800;
            color: #60a5fa;
            display: block;
        }

        .stat-label {
            font-size: 0.875rem;
            color: rgba(255, 255, 255, 0.7);
        }

        .hero-buttons {
            display: flex;
            gap: 1rem;
        }

        .btn-primary {
            background: var(--accent);
            color: white;
            padding: 1rem 2rem;
            border-radius: 8px;
            text-decoration: none;
            font-weight: 600;
            display: inline-flex;
            align-items: center;
            gap: 0.5rem;
            transition: all 0.3s;
            border: none;
            cursor: pointer;
            font-size: 1rem;
        }

        .btn-primary:hover {
            background: var(--accent-light);
            transform: translateY(-2px);
            box-shadow: 0 8px 20px rgba(220, 38, 38, 0.3);
        }

        .btn-secondary {
            background: transparent;
            color: white;
            padding: 1rem 2rem;
            border-radius: 8px;
            text-decoration: none;
            font-weight: 600;
            display: inline-flex;
            align-items: center;
            gap: 0.5rem;
            border: 2px solid rgba(255, 255, 255, 0.3);
            transition: all 0.3s;
            cursor: pointer;
            font-size: 1rem;
        }

        .btn-secondary:hover {
            background: rgba(255, 255, 255, 0.1);
            border-color: white;
        }

        .hero-visual {
            position: relative;
        }

        .hero-card {
            background: rgba(255, 255, 255, 0.1);
            backdrop-filter: blur(10px);
            border: 1px solid rgba(255, 255, 255, 0.2);
            border-radius: 16px;
            padding: 2rem;
            color: white;
            animation: float 6s ease-in-out infinite;
        }

        @keyframes float {
            0%, 100% { transform: translateY(0px); }
            50% { transform: translateY(-20px); }
        }

        .tracking-box {
            background: white;
            border-radius: 12px;
            padding: 1.5rem;
            margin-top: 1.5rem;
            box-shadow: 0 10px 40px rgba(0,0,0,0.2);
        }

        .tracking-box h3 {
            color: var(--text);
            font-size: 1rem;
            margin-bottom: 1rem;
        }

        .tracking-input {
            display: flex;
            gap: 0.5rem;
        }

        .tracking-input input {
            flex: 1;
            padding: 0.75rem 1rem;
            border: 2px solid var(--border);
            border-radius: 8px;
            font-size: 1rem;
            outline: none;
            transition: border-color 0.3s;
        }

        .tracking-input input:focus {
            border-color: var(--primary);
        }

        .tracking-input button {
            background: var(--primary);
            color: white;
            border: none;
            padding: 0.75rem 1.5rem;
            border-radius: 8px;
            cursor: pointer;
            font-weight: 600;
            transition: background 0.3s;
        }

        .tracking-input button:hover {
            background: var(--primary-dark);
        }

        /* Services Section */
        .section {
            padding: 6rem 2rem;
            max-width: 1200px;
            margin: 0 auto;
        }

        .section-header {
            text-align: center;
            margin-bottom: 4rem;
        }

        .section-header h2 {
            font-size: 2.5rem;
            color: var(--text);
            margin-bottom: 1rem;
            font-weight: 800;
        }

        .section-header p {
            color: var(--text-light);
            font-size: 1.125rem;
            max-width: 600px;
            margin: 0 auto;
        }

        .services-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(280px, 1fr));
            gap: 2rem;
        }

        .service-card {
            background: white;
            border: 1px solid var(--border);
            border-radius: 16px;
            padding: 2.5rem;
            transition: all 0.3s ease;
            position: relative;
            overflow: hidden;
        }

        .service-card::before {
            content: '';
            position: absolute;
            top: 0;
            left: 0;
            width: 100%;
            height: 4px;
            background: var(--primary);
            transform: scaleX(0);
            transition: transform 0.3s;
        }

        .service-card:hover {
            transform: translateY(-8px);
            box-shadow: 0 20px 40px rgba(0,0,0,0.1);
            border-color: transparent;
        }

        .service-card:hover::before {
            transform: scaleX(1);
        }

        .service-icon {
            width: 60px;
            height: 60px;
            background: var(--bg-alt);
            border-radius: 12px;
            display: flex;
            align-items: center;
            justify-content: center;
            font-size: 1.75rem;
            margin-bottom: 1.5rem;
            color: var(--primary);
        }

        .service-card h3 {
            font-size: 1.25rem;
            margin-bottom: 0.75rem;
            color: var(--text);
        }

        .service-card p {
            color: var(--text-light);
            font-size: 0.95rem;
            line-height: 1.7;
        }

        /* Route Map Section */
        .route-section {
            background: var(--bg-alt);
            padding: 6rem 2rem;
        }

        .route-container {
            max-width: 1200px;
            margin: 0 auto;
        }

        .route-content {
            display: grid;
            grid-template-columns: 1fr 1fr;
            gap: 4rem;
            align-items: center;
        }

        .route-info h2 {
            font-size: 2.5rem;
            margin-bottom: 1.5rem;
            font-weight: 800;
        }

        .route-info p {
            color: var(--text-light);
            font-size: 1.125rem;
            margin-bottom: 2rem;
            line-height: 1.8;
        }

        .route-list {
            list-style: none;
        }

        .route-list li {
            display: flex;
            align-items: center;
            gap: 1rem;
            padding: 1rem 0;
            border-bottom: 1px solid var(--border);
        }

        .route-list li:last-child {
            border-bottom: none;
        }

        .route-dot {
            width: 12px;
            height: 12px;
            background: var(--accent);
            border-radius: 50%;
            flex-shrink: 0;
        }

        .route-list li strong {
            color: var(--text);
            display: block;
            margin-bottom: 0.25rem;
        }

        .route-list li span {
            color: var(--text-light);
            font-size: 0.875rem;
        }

        .route-visual {
            background: white;
            border-radius: 20px;
            padding: 2rem;
            box-shadow: 0 20px 60px rgba(0,0,0,0.08);
            position: relative;
        }

        .world-map {
            width: 100%;
            height: 400px;
            background: linear-gradient(135deg, #f0f9ff 0%, #e0f2fe 100%);
            border-radius: 12px;
            display: flex;
            align-items: center;
            justify-content: center;
            position: relative;
            overflow: hidden;
        }

        .map-placeholder {
            text-align: center;
            color: var(--primary);
        }

        .map-placeholder svg {
            width: 80%;
            height: auto;
            opacity: 0.3;
        }

        .route-line {
            position: absolute;
            height: 2px;
            background: var(--accent);
            opacity: 0.6;
            animation: pulse 2s infinite;
        }

        @keyframes pulse {
            0%, 100% { opacity: 0.3; }
            50% { opacity: 0.8; }
        }

        /* Calculator Section */
        .calc-section {
            padding: 6rem 2rem;
            max-width: 800px;
            margin: 0 auto;
        }

        .calc-box {
            background: white;
            border-radius: 20px;
            padding: 3rem;
            box-shadow: 0 20px 60px rgba(0,0,0,0.08);
            border: 1px solid var(--border);
        }

        .calc-box h2 {
            text-align: center;
            margin-bottom: 2rem;
            font-size: 2rem;
        }

        .form-group {
            margin-bottom: 1.5rem;
        }

        .form-group label {
            display: block;
            margin-bottom: 0.5rem;
            font-weight: 600;
            color: var(--text);
        }

        .form-group input,
        .form-group select {
            width: 100%;
            padding: 0.875rem 1rem;
            border: 2px solid var(--border);
            border-radius: 10px;
            font-size: 1rem;
            outline: none;
            transition: all 0.3s;
            font-family: inherit;
        }

        .form-group input:focus,
        .form-group select:focus {
            border-color: var(--primary);
            box-shadow: 0 0 0 3px rgba(30, 58, 138, 0.1);
        }

        .form-row {
            display: grid;
            grid-template-columns: 1fr 1fr;
            gap: 1rem;
        }

        .calc-result {
            background: var(--bg-alt);
            border-radius: 12px;
            padding: 1.5rem;
            margin-top: 2rem;
            display: none;
        }

        .calc-result.active {
            display: block;
            animation: slideUp 0.5s ease;
        }

        @keyframes slideUp {
            from {
                opacity: 0;
                transform: translateY(20px);
            }
            to {
                opacity: 1;
                transform: translateY(0);
            }
        }

        .calc-result h3 {
            color: var(--primary);
            margin-bottom: 1rem;
        }

        .price-tag {
            font-size: 2.5rem;
            font-weight: 800;
            color: var(--accent);
        }

        /* Testimonials */
        .testimonials {
            background: var(--bg-alt);
            padding: 6rem 2rem;
        }

        .testimonials-container {
            max-width: 1200px;
            margin: 0 auto;
        }

        .testimonial-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(350px, 1fr));
            gap: 2rem;
        }

        .testimonial-card {
            background: white;
            padding: 2rem;
            border-radius: 16px;
            box-shadow: 0 4px 20px rgba(0,0,0,0.05);
        }

        .testimonial-card .stars {
            color: #fbbf24;
            margin-bottom: 1rem;
            font-size: 1.25rem;
        }

        .testimonial-card p {
            color: var(--text);
            font-style: italic;
            margin-bottom: 1.5rem;
            line-height: 1.8;
        }

        .testimonial-author {
            display: flex;
            align-items: center;
            gap: 1rem;
        }

        .author-avatar {
            width: 48px;
            height: 48px;
            background: var(--primary);
            border-radius: 50%;
            display: flex;
            align-items: center;
            justify-content: center;
            color: white;
            font-weight: 700;
        }

        .author-info h4 {
            color: var(--text);
            font-size: 1rem;
        }

        .author-info span {
            color: var(--text-light);
            font-size: 0.875rem;
        }

        /* CTA Section */
        .cta-section {
            background: var(--primary);
            padding: 5rem 2rem;
            text-align: center;
            position: relative;
            overflow: hidden;
        }

        .cta-section::before {
            content: '';
            position: absolute;
            top: -50%;
            left: -50%;
            width: 200%;
            height: 200%;
            background: radial-gradient(circle, rgba(255,255,255,0.1) 1px, transparent 1px);
            background-size: 30px 30px;
            opacity: 0.3;
        }

        .cta-content {
            position: relative;
            z-index: 1;
            max-width: 700px;
            margin: 0 auto;
        }

        .cta-content h2 {
            color: white;
            font-size: 2.5rem;
            margin-bottom: 1rem;
        }

        .cta-content p {
            color: rgba(255, 255, 255, 0.85);
            font-size: 1.25rem;
            margin-bottom: 2rem;
        }

        /* Footer */
        .footer {
            background: #0f172a;
            color: white;
            padding: 4rem 2rem 2rem;
        }

        .footer-container {
            max-width: 1200px;
            margin: 0 auto;
            display: grid;
            grid-template-columns: 2fr 1fr 1fr 1fr;
            gap: 3rem;
            margin-bottom: 3rem;
        }

        .footer-brand h3 {
            font-size: 1.5rem;
            margin-bottom: 1rem;
            display: flex;
            align-items: center;
            gap: 0.75rem;
        }

        .footer-brand p {
            color: rgba(255, 255, 255, 0.7);
            line-height: 1.8;
            margin-bottom: 1.5rem;
        }

        .footer-links h4 {
            font-size: 1.125rem;
            margin-bottom: 1.5rem;
            color: white;
        }

        .footer-links ul {
            list-style: none;
        }

        .footer-links li {
            margin-bottom: 0.75rem;
        }

        .footer-links a {
            color: rgba(255, 255, 255, 0.7);
            text-decoration: none;
            transition: color 0.3s;
        }

        .footer-links a:hover {
            color: white;
        }

        .footer-bottom {
            max-width: 1200px;
            margin: 0 auto;
            padding-top: 2rem;
            border-top: 1px solid rgba(255, 255, 255, 0.1);
            display: flex;
            justify-content: space-between;
            align-items: center;
            color: rgba(255, 255, 255, 0.5);
            font-size: 0.875rem;
        }

        .social-links {
            display: flex;
            gap: 1rem;
        }

        .social-links a {
            width: 40px;
            height: 40px;
            background: rgba(255, 255, 255, 0.1);
            border-radius: 8px;
            display: flex;
            align-items: center;
            justify-content: center;
            color: white;
            text-decoration: none;
            transition: all 0.3s;
        }

        .social-links a:hover {
            background: var(--accent);
            transform: translateY(-3px);
        }

        /* Floating Chat Widget */
        .chat-widget {
            position: fixed;
            bottom: 2rem;
            right: 2rem;
            z-index: 999;
            display: flex;
            flex-direction: column;
            gap: 1rem;
        }

        .chat-btn {
            width: 56px;
            height: 56px;
            border-radius: 50%;
            display: flex;
            align-items: center;
            justify-content: center;
            color: white;
            font-size: 1.5rem;
            cursor: pointer;
            box-shadow: 0 4px 20px rgba(0,0,0,0.3);
            transition: all 0.3s;
            text-decoration: none;
            border: none;
        }

        .chat-btn:hover {
            transform: scale(1.1) translateY(-3px);
        }

        .chat-btn-whatsapp {
            background: #25D366;
        }

        .chat-btn-facebook {
            background: #1877F2;
        }

        .chat-btn-main {
            background: var(--primary);
            position: relative;
        }

        .chat-btn-main::after {
            content: '';
            position: absolute;
            width: 100%;
            height: 100%;
            border-radius: 50%;
            background: var(--primary);
            animation: ripple 2s infinite;
            z-index: -1;
        }

        @keyframes ripple {
            0% { transform: scale(1); opacity: 0.5; }
            100% { transform: scale(1.5); opacity: 0; }
        }

        .chat-tooltip {
            position: absolute;
            right: 70px;
            background: var(--text);
            color: white;
            padding: 0.5rem 1rem;
            border-radius: 8px;
            font-size: 0.875rem;
            white-space: nowrap;
            opacity: 0;
            visibility: hidden;
            transition: all 0.3s;
            pointer-events: none;
        }

        .chat-btn:hover .chat-tooltip {
            opacity: 1;
            visibility: visible;
            right: 75px;
        }

        /* Animations */
        .fade-in {
            opacity: 0;
            transform: translateY(30px);
            transition: all 0.8s ease;
        }

        .fade-in.visible {
            opacity: 1;
            transform: translateY(0);
        }

        /* Mobile Responsive */
        @media (max-width: 968px) {
            .hero-container,
            .route-content {
                grid-template-columns: 1fr;
            }

            .hero-content h1 {
                font-size: 2.5rem;
            }

            .footer-container {
                grid-template-columns: 1fr 1fr;
            }

            .nav-links {
                display: none;
            }

            .lang-switcher {
                margin-right: 0.5rem;
            }

            .lang-btn span {
                display: none;
            }

            .mobile-menu-btn {
                display: block;
            }

            .hero-stats {
                justify-content: center;
            }

            .chat-widget {
                bottom: 1rem;
                right: 1rem;
            }
        }

        @media (max-width: 640px) {
            .hero-content h1 {
                font-size: 2rem;
            }

            .section-header h2 {
                font-size: 1.875rem;
            }

            .form-row {
                grid-template-columns: 1fr;
            }

            .footer-container {
                grid-template-columns: 1fr;
            }

            .footer-bottom {
                flex-direction: column;
                gap: 1rem;
                text-align: center;
            }

            .hero-buttons {
                flex-direction: column;
            }
        }

        /* Scrollbar */
        ::-webkit-scrollbar {
            width: 8px;
        }

        ::-webkit-scrollbar-track {
            background: var(--bg-alt);
        }

        ::-webkit-scrollbar-thumb {
            background: var(--primary);
            border-radius: 4px;
        }

        ::-webkit-scrollbar-thumb:hover {
            background: var(--primary-dark);
        }
    </style>
</head>
<body>

    <!-- Navigation -->
    <nav class="navbar">
        <div class="nav-container">
            <a href="#" class="logo">
                <div class="logo-icon">L</div>
                <span class="brand-name">Lingo Logistics</span>
            </a>
            <ul class="nav-links">
                <li><a href="#services" data-en="Services" data-zh="服务范围">Services</a></li>
                <li><a href="#routes" data-en="Global Routes" data-zh="全球线路">Global Routes</a></li>
                <li><a href="#calculator" data-en="Freight Calculator" data-zh="运费估算">Freight Calculator</a></li>
                <li><a href="#about" data-en="About Us" data-zh="关于我们">About Us</a></li>
                <li><a href="#contact" data-en="Contact" data-zh="联系我们">Contact</a></li>
            </ul>
            
            <div style="display: flex; align-items: center;">
                <div class="lang-switcher">
                    <button class="lang-btn active" onclick="switchLang('en')" id="btn-en">
                        🇺🇸 <span>EN</span>
                    </button>
                    <button class="lang-btn" onclick="switchLang('zh')" id="btn-zh">
                        🇨🇳 <span>中文</span>
                    </button>
                </div>
                <a href="#contact" class="nav-cta" data-en="Get a Quote" data-zh="立即咨询">Get a Quote</a>
            </div>
            
            <button class="mobile-menu-btn">☰</button>
        </div>
    </nav>

    <!-- Hero Section -->
    <section class="hero">
        <div class="hero-container">
            <div class="hero-content fade-in">
                <h1 data-en="Connecting the World,<br><span>One Mile at a Time</span>" data-zh="连接世界，<br><span>每一公里</span>">Connecting the World,<br><span>One Mile at a Time</span></h1>
                <p data-en="Lingo Logistics delivers efficient, reliable, and intelligent supply chain solutions for enterprises worldwide. From ocean freight to air cargo, warehousing to last-mile delivery — we make cross-border logistics simple and transparent." data-zh="Lingo Logistics 致力于为全球企业提供高效、可靠、智能的供应链解决方案。从海运到空运，从仓储到配送，我们让跨境物流变得简单透明。">Lingo Logistics delivers efficient, reliable, and intelligent supply chain solutions for enterprises worldwide. From ocean freight to air cargo, warehousing to last-mile delivery — we make cross-border logistics simple and transparent.</p>
                
                <div class="hero-stats">
                    <div class="stat-item">
                        <span class="stat-number">150+</span>
                        <span class="stat-label" data-en="Countries Served" data-zh="覆盖国家">Countries Served</span>
                    </div>
                    <div class="stat-item">
                        <span class="stat-number">500K+</span>
                        <span class="stat-label" data-en="Orders Annually" data-zh="年处理订单">Orders Annually</span>
                    </div>
                    <div class="stat-item">
                        <span class="stat-number">99.2%</span>
                        <span class="stat-label" data-en="On-Time Delivery" data-zh="准时送达率">On-Time Delivery</span>
                    </div>
                </div>

                <div class="hero-buttons">
                    <a href="#calculator" class="btn-primary" data-en="Get a Quote →" data-zh="获取报价 →">
                        Get a Quote →
                    </a>
                    <a href="#services" class="btn-secondary" data-en="Explore Services" data-zh="了解服务">
                        Explore Services
                    </a>
                </div>
            </div>

            <div class="hero-visual fade-in">
                <div class="hero-card">
                    <h3 data-en="🚢 Track Your Shipment in Real Time" data-zh="🚢 实时追踪您的货物">🚢 Track Your Shipment in Real Time</h3>
                    <p style="color: rgba(255,255,255,0.8); font-size: 0.9rem;" data-en="Enter your tracking number to monitor cargo status instantly" data-zh="输入运单号，随时掌握货物动态">Enter your tracking number to monitor cargo status instantly</p>
                    
                    <div class="tracking-box">
                        <h3 data-en="Track & Trace" data-zh="单号查询">Track & Trace</h3>
                        <div class="tracking-input">
                            <input type="text" placeholder="Enter tracking number, e.g. LINGO-2026-XXXXX" id="trackInput" data-placeholder-en="Enter tracking number, e.g. LINGO-2026-XXXXX" data-placeholder-zh="请输入运单号，如 LINGO-2026-XXXXX">
                            <button onclick="trackOrder()" data-en="Track" data-zh="查询">Track</button>
                        </div>
                        <div id="trackResult" style="margin-top: 1rem; display: none;">
                            <div style="padding: 1rem; background: #f0f9ff; border-radius: 8px; border-left: 4px solid var(--primary);">
                                <strong style="color: var(--primary);" data-en="In Transit" data-zh="运输中">In Transit</strong>
                                <p style="color: var(--text-light); font-size: 0.875rem; margin-top: 0.5rem;" data-en="Shanghai Port → Port of Los Angeles | ETA: May 12, 2026" data-zh="上海港 → 洛杉矶港 | 预计到达：2026-05-12">Shanghai Port → Port of Los Angeles | ETA: May 12, 2026</p>
                            </div>
                        </div>
                    </div>
                </div>
            </div>
        </div>
    </section>

    <!-- Services Section -->
    <section class="section" id="services">
        <div class="section-header fade-in">
            <h2 data-en="Comprehensive Logistics Solutions" data-zh="全方位物流解决方案">Comprehensive Logistics Solutions</h2>
            <p data-en="Wherever your cargo needs to go, we provide professional transportation and warehousing services" data-zh="无论您的货物去往何处，我们都能提供专业的运输与仓储服务">Wherever your cargo needs to go, we provide professional transportation and warehousing services</p>
        </div>
        
        <div class="services-grid">
            <div class="service-card fade-in">
                <div class="service-icon">🚢</div>
                <h3 data-en="Ocean Freight" data-zh="国际海运">Ocean Freight</h3>
                <p data-en="Covering major ports worldwide with FCL and LCL services. Strategic partnerships with top carriers including MSK, COSCO, and MSC ensure competitive rates and guaranteed space." data-zh="覆盖全球主要港口，提供整箱(FCL)与拼箱(LCL)服务。与MSK、COSCO、MSC等顶级船司深度合作，确保舱位与价格优势。">Covering major ports worldwide with FCL and LCL services. Strategic partnerships with top carriers including MSK, COSCO, and MSC ensure competitive rates and guaranteed space.</p>
            </div>
            
            <div class="service-card fade-in">
                <div class="service-icon">✈️</div>
                <h3 data-en="Air Freight" data-zh="国际空运">Air Freight</h3>
                <p data-en="Ideal for time-critical shipments with access to 200+ airports globally. Door-to-door and airport-to-airport options available, with delivery to major business hubs within 48 hours." data-zh="紧急货物首选，通达全球200+机场。提供门到门、机场到机场多种方案，最快48小时送达主要商业城市。">Ideal for time-critical shipments with access to 200+ airports globally. Door-to-door and airport-to-airport options available, with delivery to major business hubs within 48 hours.</p>
            </div>
            
            <div class="service-card fade-in">
                <div class="service-icon">🚛</div>
                <h3 data-en="Land & Rail Transport" data-zh="陆运与铁路">Land & Rail Transport</h3>
                <p data-en="Core operator of China-Europe Railway Express with stable schedules on Central Asia and Russia routes. Integrated with domestic trunk networks for seamless multimodal connectivity." data-zh="中欧班列核心运营商，中亚、中俄线路稳定发车。配合国内干线运输网络，实现无缝多式联运。">Core operator of China-Europe Railway Express with stable schedules on Central Asia and Russia routes. Integrated with domestic trunk networks for seamless multimodal connectivity.</p>
            </div>
            
            <div class="service-card fade-in">
                <div class="service-icon">🏭</div>
                <h3 data-en="Warehousing" data-zh="仓储管理">Warehousing</h3>
                <p data-en="Self-operated warehouses at major Chinese ports offering bonded storage, sorting, packaging, and inventory management. Dropshipping fulfillment supported." data-zh="国内主要口岸城市拥有自营仓库，提供保税仓储、分拣包装、库存管理一体化服务，支持一件代发。">Self-operated warehouses at major Chinese ports offering bonded storage, sorting, packaging, and inventory management. Dropshipping fulfillment supported.</p>
            </div>
            
            <div class="service-card fade-in">
                <div class="service-icon">📋</div>
                <h3 data-en="Customs Brokerage" data-zh="报关清关">Customs Brokerage</h3>
                <p data-en="AEO Advanced Certified enterprise with professional customs teams handling all commodity classifications. Pre-classification and pre-valuation services for industry-leading clearance speed." data-zh="AEO高级认证企业，专业报关团队处理各类商品进出口申报，预归类、预审价，通关效率行业领先。">AEO Advanced Certified enterprise with professional customs teams handling all commodity classifications. Pre-classification and pre-valuation services for industry-leading clearance speed.</p>
            </div>
            
            <div class="service-card fade-in">
                <div class="service-icon">📦</div>
                <h3 data-en="Supply Chain Consulting" data-zh="供应链咨询">Supply Chain Consulting</h3>
                <p data-en="End-to-end supply chain optimization tailored to your business. Data-driven strategies reduce logistics costs by 15%-30% while improving inventory turnover rates." data-zh="为企业定制端到端供应链优化方案，通过数据分析降低物流成本15%-30%，提升库存周转率。">End-to-end supply chain optimization tailored to your business. Data-driven strategies reduce logistics costs by 15%-30% while improving inventory turnover rates.</p>
            </div>
        </div>
    </section>

    <!-- Global Routes -->
    <section class="route-section" id="routes">
        <div class="route-container">
            <div class="route-content">
                <div class="route-info fade-in">
                    <h2 data-en="Global Logistics Network" data-zh="通达全球的物流网络">Global Logistics Network</h2>
                    <p data-en="We have established stable transportation networks across major global trade corridors. Whether your cargo crosses oceans or continents, Lingo Logistics provides optimal route planning." data-zh="我们在全球主要贸易通道建立了稳定的运输网络，无论您的货物需要跨越大洋还是穿越大陆，Lingo Logistics 都能提供最优路径规划。">We have established stable transportation networks across major global trade corridors. Whether your cargo crosses oceans or continents, Lingo Logistics provides optimal route planning.</p>
                    
                    <ul class="route-list">
                        <li>
                            <div class="route-dot"></div>
                            <div>
                                <strong data-en="Asia-Pacific Routes" data-zh="亚太航线">Asia-Pacific Routes</strong>
                                <span data-en="China ↔ Japan, Korea, Southeast Asia, Australia | 6 weekly sailings" data-zh="中国 ↔ 日韩、东南亚、澳洲 | 每周6班船期">China ↔ Japan, Korea, Southeast Asia, Australia | 6 weekly sailings</span>
                            </div>
                        </li>
                        <li>
                            <div class="route-dot"></div>
                            <div>
                                <strong data-en="Trans-Pacific Routes" data-zh="跨太平洋航线">Trans-Pacific Routes</strong>
                                <span data-en="China ↔ US West Coast, US East Coast, Canada | Express 14-day transit" data-zh="中国 ↔ 美西、美东、加拿大 | 快船14天达">China ↔ US West Coast, US East Coast, Canada | Express 14-day transit</span>
                            </div>
                        </li>
                        <li>
                            <div class="route-dot"></div>
                            <div>
                                <strong data-en="Europe-Asia Routes" data-zh="欧亚航线">Europe-Asia Routes</strong>
                                <span data-en="China ↔ Major European ports | Sea + rail intermodal options" data-zh="中国 ↔ 欧洲主要港口 | 海运+铁路联运">China ↔ Major European ports | Sea + rail intermodal options</span>
                            </div>
                        </li>
                        <li>
                            <div class="route-dot"></div>
                            <div>
                                <strong data-en="Middle East & Africa Routes" data-zh="中东非洲航线">Middle East & Africa Routes</strong>
                                <span data-en="China ↔ Dubai, South Africa, East Africa | Direct dedicated lines" data-zh="中国 ↔ 迪拜、南非、东非 | 专线直达">China ↔ Dubai, South Africa, East Africa | Direct dedicated lines</span>
                            </div>
                        </li>
                        <li>
                            <div class="route-dot"></div>
                            <div>
                                <strong data-en="China-Europe Railway Express" data-zh="中欧班列">China-Europe Railway Express</strong>
                                <span data-en="Xi'an/Chongqing/Yiwu ↔ Duisburg/Malaszewicze/Warsaw | 15-day transit" data-zh="西安/重庆/义乌 ↔ 杜伊斯堡/马拉/华沙 | 15天达">Xi'an/Chongqing/Yiwu ↔ Duisburg/Malaszewicze/Warsaw | 15-day transit</span>
                            </div>
                        </li>
                    </ul>
                </div>
                
                <div class="route-visual fade-in">
                    <div class="world-map">
                        <div class="map-placeholder">
                            <svg viewBox="0 0 800 400" fill="none" xmlns="http://www.w3.org/2000/svg">
                                <path d="M150 200 Q200 150 250 200 T350 200" stroke="#1e3a8a" stroke-width="2" stroke-dasharray="5,5">
                                    <animate attributeName="stroke-dashoffset" from="100" to="0" dur="3s" repeatCount="indefinite"/>
                                </path>
                                <path d="M400 180 Q450 120 500 180 T600 160" stroke="#dc2626" stroke-width="2" stroke-dasharray="5,5">
                                    <animate attributeName="stroke-dashoffset" from="100" to="0" dur="2s" repeatCount="indefinite"/>
                                </path>
                                <circle cx="200" cy="200" r="8" fill="#1e3a8a" opacity="0.8">
                                    <animate attributeName="r" values="8;12;8" dur="2s" repeatCount="indefinite"/>
                                </circle>
                                <circle cx="600" cy="160" r="8" fill="#dc2626" opacity="0.8">
                                    <animate attributeName="r" values="8;12;8" dur="2s" repeatCount="indefinite"/>
                                </circle>
                                <text x="200" y="230" text-anchor="middle" fill="#1e3a8a" font-size="14" font-weight="bold">Shanghai</text>
                                <text x="600" y="190" text-anchor="middle" fill="#dc2626" font-size="14" font-weight="bold">Los Angeles</text>
                                <text x="400" y="250" text-anchor="middle" fill="#6b7280" font-size="12" data-en="Real-time route monitoring..." data-zh="实时航线监控中...">Real-time route monitoring...</text>
                            </svg>
                        </div>
                    </div>
                    <div style="margin-top: 1.5rem; display: grid; grid-template-columns: 1fr 1fr; gap: 1rem;">
                        <div style="text-align: center; padding: 1rem; background: var(--bg-alt); border-radius: 10px;">
                            <div style="font-size: 1.5rem; font-weight: 800; color: var(--primary);">86</div>
                            <div style="font-size: 0.875rem; color: var(--text-light);" data-en="Direct Ports" data-zh="直航港口">Direct Ports</div>
                        </div>
                        <div style="text-align: center; padding: 1rem; background: var(--bg-alt); border-radius: 10px;">
                            <div style="font-size: 1.5rem; font-weight: 800; color: var(--accent);">24/7</div>
                            <div style="font-size: 0.875rem; color: var(--text-light);" data-en="Real-time Tracking" data-zh="实时追踪">Real-time Tracking</div>
                        </div>
                    </div>
                </div>
            </div>
        </div>
    </section>

    <!-- Calculator Section -->
    <section class="calc-section" id="calculator">
        <div class="calc-box fade-in">
            <h2 data-en="📊 Smart Freight Calculator" data-zh="📊 智能运费估算">📊 Smart Freight Calculator</h2>
            <p style="text-align: center; color: var(--text-light); margin-bottom: 2rem;" data-en="Enter cargo details to get an instant reference quote" data-zh="输入货物信息，快速获取参考报价">Enter cargo details to get an instant reference quote</p>
            
            <form id="calcForm" onsubmit="calculate(event)">
                <div class="form-row">
                    <div class="form-group">
                        <label data-en="Origin" data-zh="起运地">Origin</label>
                        <select id="from">
                            <option>Shanghai / 上海</option>
                            <option>Shenzhen / 深圳</option>
                            <option>Ningbo / 宁波</option>
                            <option>Qingdao / 青岛</option>
                            <option>Guangzhou / 广州</option>
                        </select>
                    </div>
                    <div class="form-group">
                        <label data-en="Destination" data-zh="目的地">Destination</label>
                        <select id="to">
                            <option>Los Angeles / 洛杉矶</option>
                            <option>New York / 纽约</option>
                            <option>Hamburg / 汉堡</option>
                            <option>Tokyo / 东京</option>
                            <option>Sydney / 悉尼</option>
                        </select>
                    </div>
                </div>
                
                <div class="form-row">
                    <div class="form-group">
                        <label data-en="Shipping Mode" data-zh="运输方式">Shipping Mode</label>
                        <select id="mode">
                            <option value="sea" data-en="Ocean (FCL)" data-zh="海运 (FCL)">Ocean (FCL)</option>
                            <option value="sea-lcl" data-en="Ocean (LCL)" data-zh="海运 (LCL)">Ocean (LCL)</option>
                            <option value="air" data-en="Air Freight" data-zh="空运">Air Freight</option>
                            <option value="rail" data-en="Rail Transport" data-zh="铁路">Rail Transport</option>
                        </select>
                    </div>
                    <div class="form-group">
                        <label data-en="Weight (KG)" data-zh="货物重量 (KG)">Weight (KG)</label>
                        <input type="number" id="weight" placeholder="e.g. 1000 / 例如 1000" required>
                    </div>
                </div>
                
                <div class="form-row">
                    <div class="form-group">
                        <label data-en="Volume (CBM)" data-zh="体积 (CBM)">Volume (CBM)</label>
                        <input type="number" id="volume" placeholder="e.g. 2.5 / 例如 2.5" step="0.1">
                    </div>
                    <div class="form-group">
                        <label data-en="Cargo Type" data-zh="货物类型">Cargo Type</label>
                        <select id="type">
                            <option data-en="General Cargo" data-zh="普通货物">General Cargo</option>
                            <option data-en="Dangerous Goods" data-zh="危险品">Dangerous Goods</option>
                            <option data-en="Cold Chain" data-zh="冷链货物">Cold Chain</option>
                            <option data-en="Oversized Cargo" data-zh="超大件">Oversized Cargo</option>
                        </select>
                    </div>
                </div>
                
                <button type="submit" class="btn-primary" style="width: 100%; justify-content: center; margin-top: 1rem;" data-en="Calculate Freight" data-zh="计算运费">
                    Calculate Freight
                </button>
            </form>
            
            <div id="calcResult" class="calc-result">
                <h3 data-en="Estimated Quote" data-zh="估算结果">Estimated Quote</h3>
                <div style="display: flex; justify-content: space-between; align-items: center; margin-bottom: 1rem;">
                    <span data-en="Estimated Cost:" data-zh="预估运费：">Estimated Cost:</span>
                    <span class="price-tag" id="price">$0</span>
                </div>
                <div style="display: grid; grid-template-columns: 1fr 1fr 1fr; gap: 1rem; font-size: 0.875rem; color: var(--text-light);">
                    <div>⏱️ <span data-en="Transit:" data-zh="预计时效：">Transit:</span> <strong id="time">-</strong></div>
                    <div>🚢 <span data-en="Carrier:" data-zh="船司/航司：">Carrier:</span> <strong>Lingo Select</strong></div>
                    <div>📅 <span data-en="Next Departure:" data-zh="最早船期：">Next Departure:</span> <strong id="date">-</strong></div>
                </div>
                <p style="margin-top: 1rem; font-size: 0.875rem; color: var(--text-light);" data-en="* This is a reference estimate. Actual pricing confirmed upon booking. Dangerous and special cargo subject to additional review." data-zh="* 此为参考报价，实际价格以订舱确认为准。危险品及特殊货物需额外审核。">* This is a reference estimate. Actual pricing confirmed upon booking. Dangerous and special cargo subject to additional review.</p>
            </div>
        </div>
    </section>

    <!-- Testimonials -->
    <section class="testimonials">
        <div class="testimonials-container">
            <div class="section-header fade-in">
                <h2 data-en="Trusted by Industry Leaders" data-zh="客户信赖之选">Trusted by Industry Leaders</h2>
                <p data-en="Over 5,000 enterprises choose Lingo Logistics as their logistics partner" data-zh="超过5000家企业选择 Lingo Logistics 作为其物流合作伙伴">Over 5,000 enterprises choose Lingo Logistics as their logistics partner</p>
            </div>
            
            <div class="testimonial-grid">
                <div class="testimonial-card fade-in">
                    <div class="stars">★★★★★</div>
                    <p data-en="Three years with Lingo Logistics, and their China-Europe Railway Express service has reduced our delivery cycle from 45 days to 18 days. Inventory turnover improved by 40%. Professional team, transparent pricing — highly recommended!" data-zh="与 Lingo Logistics 合作三年，他们的中欧班列服务帮我们将交货周期从45天缩短到18天，库存周转率提升了40%。专业的团队，透明的价格，强烈推荐！">Three years with Lingo Logistics, and their China-Europe Railway Express service has reduced our delivery cycle from 45 days to 18 days. Inventory turnover improved by 40%. Professional team, transparent pricing — highly recommended!</p>
                    <div class="testimonial-author">
                        <div class="author-avatar">MZ</div>
                        <div class="author-info">
                            <h4>Michael Zhang</h4>
                            <span data-en="Supply Chain Director, Cross-border E-commerce Enterprise" data-zh="某跨境电商企业 供应链总监">Supply Chain Director, Cross-border E-commerce Enterprise</span>
                        </div>
                    </div>
                </div>
                
                <div class="testimonial-card fade-in">
                    <div class="stars">★★★★★</div>
                    <p data-en="As an auto parts supplier, timing is everything. Lingo Logistics's air freight expedited service has repeatedly saved us from production line shutdowns. A truly strategic-level partner." data-zh="作为汽车零部件供应商，我们对时效要求极高。Lingo Logistics 的空运加急服务多次帮我们化解了产线断供危机，是真正的战略级合作伙伴。">As an auto parts supplier, timing is everything. Lingo Logistics's air freight expedited service has repeatedly saved us from production line shutdowns. A truly strategic-level partner.</p>
                    <div class="testimonial-author">
                        <div class="author-avatar">LX</div>
                        <div class="author-info">
                            <h4>Lisa Xue</h4>
                            <span data-en="Logistics Manager, Auto Parts Group" data-zh="某汽车零部件集团 物流经理">Logistics Manager, Auto Parts Group</span>
                        </div>
                    </div>
                </div>
                
                <div class="testimonial-card fade-in">
                    <div class="stars">★★★★★</div>
                    <p data-en="From customs clearance to warehousing to final delivery, Lingo Logistics's one-stop service saves us tremendous effort. Their digital tracking system keeps us informed every step of the way." data-zh="从报关到仓储再到配送，Lingo Logistics 提供的一站式服务让我们省心省力。特别是他们的数字化追踪系统，让我们随时掌握货物状态。">From customs clearance to warehousing to final delivery, Lingo Logistics's one-stop service saves us tremendous effort. Their digital tracking system keeps us informed every step of the way.</p>
                    <div class="testimonial-author">
                        <div class="author-avatar">WJ</div>
                        <div class="author-info">
                            <h4>William Jian</h4>
                            <span data-en="COO, Imported Food Enterprise" data-zh="某进口食品企业 运营总经理">COO, Imported Food Enterprise</span>
                        </div>
                    </div>
                </div>
            </div>
        </div>
    </section>

    <!-- CTA Section -->
    <section class="cta-section" id="contact">
        <div class="cta-content fade-in">
            <h2 data-en="Ready to Optimize Your Supply Chain?" data-zh="准备好优化您的供应链了吗？">Ready to Optimize Your Supply Chain?</h2>
            <p data-en="Contact our logistics experts today for customized solutions and exclusive quotes" data-zh="立即联系我们的物流专家，获取定制化解决方案与专属报价">Contact our logistics experts today for customized solutions and exclusive quotes</p>
            <div style="display: flex; gap: 1rem; justify-content: center; flex-wrap: wrap;">
                <a href="mailto:contact@lingologistics.com" class="btn-primary" style="font-size: 1.125rem; padding: 1.25rem 2.5rem;" data-en="📧 Send Inquiry" data-zh="📧 发送需求">
                    📧 Send Inquiry
                </a>
                <a href="tel:+86-400-888-9999" class="btn-secondary" style="font-size: 1.125rem; padding: 1.25rem 2.5rem;" data-en="📞 +86 400-888-9999" data-zh="📞 400-888-9999">
                    📞 +86 400-888-9999
                </a>
            </div>
        </div>
    </section>

    <!-- Footer -->
    <footer class="footer">
        <div class="footer-container">
            <div class="footer-brand">
                <h3>
                    <div class="logo-icon" style="display: inline-flex; vertical-align: middle;">L</div>
                    <span class="brand-name">Lingo Logistics</span>
                </h3>
                <p data-en="Founded in 2008 and headquartered in Shanghai, Lingo Logistics Group is a leading integrated logistics service provider. We are committed to creating sustainable supply chain value for clients through technological innovation and network optimization." data-zh="Lingo Logistics 集团成立于2008年，总部位于上海，是全球领先的综合物流服务提供商。我们致力于通过技术创新与网络优化，为客户创造可持续的供应链价值。">Founded in 2008 and headquartered in Shanghai, Lingo Logistics Group is a leading integrated logistics service provider. We are committed to creating sustainable supply chain value for clients through technological innovation and network optimization.</p>
                <div class="social-links">
                    <a href="https://www.facebook.com/LingoLogistics" target="_blank" title="Facebook">f</a>
                    <a href="https://wa.me/008615807312804" target="_blank" title="WhatsApp">W</a>
                    <a href="mailto:contact@lingologistics.com" title="Email">📧</a>
                </div>
            </div>
            
            <div class="footer-links">
                <h4 data-en="Services" data-zh="服务产品">Services</h4>
                <ul>
                    <li><a href="#" data-en="Ocean Freight" data-zh="国际海运">Ocean Freight</a></li>
                    <li><a href="#" data-en="Air Freight" data-zh="国际空运">Air Freight</a></li>
                    <li><a href="#" data-en="Rail Transport" data-zh="中欧班列">Rail Transport</a></li>
                    <li><a href="#" data-en="Warehousing" data-zh="仓储配送">Warehousing</a></li>
                    <li><a href="#" data-en="Customs Brokerage" data-zh="报关清关">Customs Brokerage</a></li>
                </ul>
            </div>
            
            <div class="footer-links">
                <h4 data-en="Support" data-zh="支持中心">Support</h4>
                <ul>
                    <li><a href="#" data-en="Track & Trace" data-zh="运单追踪">Track & Trace</a></li>
                    <li><a href="#" data-en="Download Center" data-zh="下载中心">Download Center</a></li>
                    <li><a href="#" data-en="FAQ" data-zh="常见问题">FAQ</a></li>
                    <li><a href="#" data-en="API Integration" data-zh="API接口">API Integration</a></li>
                    <li><a href="#" data-en="Feedback" data-zh="投诉建议">Feedback</a></li>
                </ul>
            </div>
            
            <div class="footer-links">
                <h4 data-en="Contact" data-zh="联系我们">Contact</h4>
                <ul>
                    <li><a href="#" data-en="HQ: Pudong, Shanghai" data-zh="总部：上海市浦东新区">HQ: Pudong, Shanghai</a></li>
                    <li><a href="tel:+86-400-888-9999">Tel: +86 400-888-9999</a></li>
                    <li><a href="mailto:contact@lingologistics.com">Email: contact@lingologistics.com</a></li>
                    <li><a href="#" data-en="Hours: 7×24 Support" data-zh="工作时间：7×24小时">Hours: 7×24 Support</a></li>
                </ul>
            </div>
        </div>
        
        <div class="footer-bottom">
            <div>© 2026 <span class="brand-name">Lingo Logistics</span> Group. <span data-en="All Rights Reserved." data-zh="版权所有">All Rights Reserved.</span></div>
            <div>
                <a href="#" style="color: rgba(255,255,255,0.5); text-decoration: none; margin-right: 1rem;" data-en="Privacy Policy" data-zh="隐私政策">Privacy Policy</a>
                <a href="#" style="color: rgba(255,255,255,0.5); text-decoration: none;" data-en="Terms of Service" data-zh="服务条款">Terms of Service</a>
            </div>
        </div>
    </footer>

    <!-- Floating Chat Widget -->
    <div class="chat-widget">
        <a href="https://www.facebook.com/LingoLogistics" target="_blank" class="chat-btn chat-btn-facebook" title="Facebook Messenger">
            <span class="chat-tooltip" data-en="Chat on Facebook" data-zh="Facebook 咨询">Chat on Facebook</span>
            <svg width="24" height="24" viewBox="0 0 24 24" fill="currentColor">
                <path d="M12 2C6.477 2 2 6.145 2 11.263c0 2.94 1.437 5.565 3.688 7.3V22l4.13-2.27c1.103.305 2.272.47 3.474.47 5.523 0 10-4.145 10-9.263S17.523 2 12 2zm1.294 12.11l-2.61-2.78-5.092 2.78 5.596-5.95 2.68 2.78 5.012-2.78-5.586 5.95z"/>
            </svg>
        </a>
        <a href="https://wa.me/008615807312804" target="_blank" class="chat-btn chat-btn-whatsapp" title="WhatsApp">
            <span class="chat-tooltip" data-en="Chat on WhatsApp" data-zh="WhatsApp 咨询">Chat on WhatsApp</span>
            <svg width="24" height="24" viewBox="0 0 24 24" fill="currentColor">
                <path d="M17.472 14.382c-.297-.149-1.758-.867-2.03-.967-.273-.099-.471-.148-.67.15-.197.297-.767.966-.94 1.164-.173.199-.347.223-.644.075-.297-.15-1.255-.463-2.39-1.475-.883-.788-1.48-1.761-1.653-2.059-.173-.297-.018-.458.13-.606.134-.133.298-.347.446-.52.149-.174.198-.298.298-.497.099-.198.05-.371-.025-.52-.075-.149-.669-1.612-.916-2.207-.242-.579-.487-.5-.669-.51-.173-.008-.371-.01-.57-.01-.198 0-.52.074-.792.372-.272.297-1.04 1.016-1.04 2.479 0 1.462 1.065 2.875 1.213 3.074.149.198 2.096 3.2 5.077 4.487.709.306 1.262.489 1.694.625.712.227 1.36.195 1.871.118.571-.085 1.758-.719 2.006-1.413.248-.694.248-1.289.173-1.413-.074-.124-.272-.198-.57-.347m-5.421 7.403h-.004a9.87 9.87 0 01-5.031-1.378l-.361-.214-3.741.982.998-3.648-.235-.374a9.86 9.86 0 01-1.51-5.26c.001-5.45 4.436-9.884 9.888-9.884 2.64 0 5.122 1.03 6.988 2.898a9.825 9.825 0 012.893 6.994c-.003 5.45-4.437 9.884-9.885 9.884m8.413-18.297A11.815 11.815 0 0012.05 0C5.495 0 .16 5.335.157 11.892c0 2.096.547 4.142 1.588 5.945L.057 24l6.305-1.654a11.882 11.882 0 005.683 1.448h.005c6.554 0 11.89-5.335 11.893-11.893a11.821 11.821 0 00-3.48-8.413Z"/>
            </svg>
        </a>
        <button class="chat-btn chat-btn-main" onclick="toggleChat()" title="Live Chat">
            <span class="chat-tooltip" data-en="Live Chat" data-zh="在线客服">Live Chat</span>
            <svg width="24" height="24" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round">
                <path d="M21 15a2 2 0 0 1-2 2H7l-4 4V5a2 2 0 0 1 2-2h14a2 2 0 0 1 2 2z"></path>
            </svg>
        </button>
    </div>

    <script>
        // Language Data
        const langData = {
            en: {
                title: 'Lingo Logistics | Worldwide Supply Chain Solutions',
                brand: 'Lingo Logistics'
            },
            zh: {
                title: 'Lingo Logistics | 全球供应链解决方案专家',
                brand: 'Lingo Logistics'
            }
        };

        let currentLang = 'en';

        // Language Switcher
        function switchLang(lang) {
            currentLang = lang;
            
            // Update buttons
            document.getElementById('btn-en').classList.toggle('active', lang === 'en');
            document.getElementById('btn-zh').classList.toggle('active', lang === 'zh');
            
            // Update document title
            document.title = langData[lang].title;
            
            // Update all elements with data-en/data-zh attributes
            document.querySelectorAll('[data-en]').forEach(el => {
                if (el.tagName === 'INPUT') {
                    el.placeholder = el.getAttribute(`data-placeholder-${lang}`) || el.getAttribute(`data-${lang}`);
                } else if (el.tagName === 'OPTION') {
                    el.textContent = el.getAttribute(`data-${lang}`) || el.textContent;
                } else {
                    el.innerHTML = el.getAttribute(`data-${lang}`);
                }
            });
            
            // Update brand names
            document.querySelectorAll('.brand-name').forEach(el => {
                el.textContent = langData[lang].brand;
            });
            
            // Save preference
            localStorage.setItem('lingo-lang', lang);
        }

        // Initialize language from localStorage or browser
        function initLang() {
            const saved = localStorage.getItem('lingo-lang');
            const browserLang = navigator.language.startsWith('zh') ? 'zh' : 'en';
            const initialLang = saved || browserLang;
            switchLang(initialLang);
        }

        // Scroll Animation
        const observerOptions = {
            threshold: 0.1,
            rootMargin: "0px 0px -50px 0px"
        };

        const observer = new IntersectionObserver((entries) => {
            entries.forEach(entry => {
                if (entry.isIntersecting) {
                    entry.target.classList.add('visible');
                }
            });
        }, observerOptions);

        document.querySelectorAll('.fade-in').forEach(el => observer.observe(el));

        // Navbar scroll effect
        let lastScroll = 0;
        window.addEventListener('scroll', () => {
            const navbar = document.querySelector('.navbar');
            const currentScroll = window.pageYOffset;
            
            if (currentScroll > 100) {
                navbar.style.boxShadow = '0 4px 20px rgba(0,0,0,0.1)';
            } else {
                navbar.style.boxShadow = 'none';
            }
            
            lastScroll = currentScroll;
        });

        // Tracking Simulation
        function trackOrder() {
            const input = document.getElementById('trackInput');
            const result = document.getElementById('trackResult');
            
            if (input.value.trim()) {
                result.style.display = 'block';
                result.style.animation = 'none';
                setTimeout(() => {
                    result.style.animation = 'slideUp 0.5s ease';
                }, 10);
            } else {
                input.style.borderColor = 'var(--accent)';
                setTimeout(() => {
                    input.style.borderColor = 'var(--border)';
                }, 2000);
            }
        }

        // Calculator
        function calculate(e) {
            e.preventDefault();
            
            const weight = parseFloat(document.getElementById('weight').value) || 0;
            const mode = document.getElementById('mode').value;
            const type = document.getElementById('type').value;
            
            let basePrice = 0;
            let time = '';
            let timeZh = '';
            let date = new Date();
            
            switch(mode) {
                case 'sea':
                    basePrice = weight * 1.2;
                    time = '25-30 days';
                    timeZh = '25-30天';
                    date.setDate(date.getDate() + 7);
                    break;
                case 'sea-lcl':
                    basePrice = weight * 1.8;
                    time = '30-35 days';
                    timeZh = '30-35天';
                    date.setDate(date.getDate() + 5);
                    break;
                case 'air':
                    basePrice = weight * 5.5;
                    time = '3-5 days';
                    timeZh = '3-5天';
                    date.setDate(date.getDate() + 1);
                    break;
                case 'rail':
                    basePrice = weight * 2.2;
                    time = '15-18 days';
                    timeZh = '15-18天';
                    date.setDate(date.getDate() + 3);
                    break;
            }
            
            if (type === 'Dangerous Goods' || type === '危险品') basePrice *= 1.5;
            if (type === 'Cold Chain' || type === '冷链货物') basePrice *= 1.3;
            if (type === 'Oversized Cargo' || type === '超大件') basePrice *= 1.2;
            
            const resultDiv = document.getElementById('calcResult');
            document.getElementById('price').textContent = '$' + Math.round(basePrice).toLocaleString();
            document.getElementById('time').textContent = currentLang === 'zh' ? timeZh : time;
            document.getElementById('date').textContent = date.toISOString().split('T')[0];
            
            resultDiv.classList.add('active');
        }

        // Toggle Chat Widget
        function toggleChat() {
            const widget = document.querySelector('.chat-widget');
            widget.classList.toggle('expanded');
            alert(currentLang === 'zh' ? '在线客服功能即将接入，请使用 Facebook 或 WhatsApp 直接联系。' : 'Live chat coming soon. Please use Facebook or WhatsApp to contact us directly.');
        }

        // Smooth scroll for navigation links
        document.querySelectorAll('a[href^="#"]').forEach(anchor => {
            anchor.addEventListener('click', function (e) {
                e.preventDefault();
                const target = document.querySelector(this.getAttribute('href'));
                if (target) {
                    target.scrollIntoView({
                        behavior: 'smooth',
                        block: 'start'
                    });
                }
            });
        });

        // Mobile menu toggle
        document.querySelector('.mobile-menu-btn').addEventListener('click', function() {
            alert(currentLang === 'zh' ? '移动端菜单功能在此演示中简化为响应式布局。' : 'Mobile menu functionality simplified for this demo.');
        });

        // Initialize
        initLang();
    </script>
</body>
</html>
