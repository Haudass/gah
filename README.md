<!DOCTYPE html>
<html lang="fr">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>GAH Immobilier | BTP, Construction et Gestion Immobilière</title>
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.4.0/css/all.min.css">
    <link href="https://fonts.googleapis.com/css2?family=Montserrat:wght@400;600;700&family=Open+Sans:wght@400;600&display=swap" rel="stylesheet">
    <style>
        :root {
            --primary-blue: #1a5f7a;
            --secondary-blue: #2980b9;
            --dark-blue: #0a3d62;
            --orange: #e67e22;
            --light-orange: #f39c12;
            --gray: #34495e;
            --light-gray: #ecf0f1;
            --white: #ffffff;
        }
        
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }
        
        body {
            font-family: 'Open Sans', sans-serif;
            line-height: 1.6;
            color: #333;
            background-color: var(--white);
        }
        
        h1, h2, h3, h4 {
            font-family: 'Montserrat', sans-serif;
            font-weight: 700;
            margin-bottom: 1rem;
        }
        
        .container {
            width: 90%;
            max-width: 1200px;
            margin: 0 auto;
            padding: 0 15px;
        }
        
        /* Header */
        header {
            background-color: var(--white);
            color: var(--dark-blue);
            padding: 1rem 0;
            position: sticky;
            top: 0;
            z-index: 1000;
            box-shadow: 0 2px 10px rgba(0,0,0,0.1);
        }
        
        .header-container {
            display: flex;
            justify-content: space-between;
            align-items: center;
        }
        
        .logo {
            display: flex;
            align-items: center;
        }
        
        .logo h1 {
            font-size: 1.8rem;
            margin-bottom: 0;
            color: var(--dark-blue);
        }
        
        .logo span {
            color: var(--orange);
        }
        
        nav ul {
            display: flex;
            list-style: none;
        }
        
        nav ul li {
            margin-left: 1.5rem;
        }
        
        nav ul li a {
            color: var(--dark-blue);
            text-decoration: none;
            font-weight: 600;
            transition: color 0.3s;
        }
        
        nav ul li a:hover {
            color: var(--orange);
        }
        
        .mobile-menu {
            display: none;
            font-size: 1.5rem;
            cursor: pointer;
            color: var(--dark-blue);
        }
        
        /* Hero Section */
        .hero {
            background: linear-gradient(rgba(10, 61, 98, 0.8), rgba(10, 61, 98, 0.9)), url('https://images.unsplash.com/photo-1541888946425-d81bb19240f5?ixlib=rb-4.0.3&auto=format&fit=crop&w=1350&q=80');
            background-size: cover;
            background-position: center;
            color: white;
            text-align: center;
            padding: 8rem 0;
            position: relative;
        }
        
        .hero::before {
            content: "";
            position: absolute;
            bottom: 0;
            left: 0;
            width: 100%;
            height: 50px;
            background: url('data:image/svg+xml;utf8,<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 1200 120" preserveAspectRatio="none"><path d="M321.39,56.44c58-10.79,114.16-30.13,172-41.86,82.39-16.72,168.19-17.73,250.45-.39C823.78,31,906.67,72,985.66,92.83c70.05,18.48,146.53,26.09,214.34,3V0H0V27.35A600.21,600.21,0,0,0,321.39,56.44Z" fill="%23ffffff"></path></svg>');
            background-size: cover;
        }
        
        .hero h2 {
            font-size: 2.5rem;
            margin-bottom: 1rem;
        }
        
        .hero p {
            font-size: 1.2rem;
            max-width: 700px;
            margin: 0 auto 2rem;
        }
        
        .btn {
            display: inline-block;
            background-color: var(--orange);
            color: white;
            padding: 0.8rem 1.5rem;
            border-radius: 5px;
            text-decoration: none;
            font-weight: 600;
            transition: all 0.3s;
            margin: 0 0.5rem;
        }
        
        .btn:hover {
            background-color: var(--light-orange);
            transform: translateY(-3px);
            box-shadow: 0 5px 15px rgba(0,0,0,0.2);
        }
        
        .btn-outline {
            background-color: transparent;
            border: 2px solid white;
        }
        
        .btn-outline:hover {
            background-color: white;
            color: var(--dark-blue);
        }
        
        /* About Section */
        .about {
            padding: 5rem 0;
            background-color: var(--white);
        }
        
        .section-title {
            text-align: center;
            margin-bottom: 3rem;
            position: relative;
        }
        
        .section-title::after {
            content: "";
            display: block;
            width: 80px;
            height: 4px;
            background-color: var(--orange);
            margin: 0.5rem auto;
        }
        
        .about-content {
            display: flex;
            align-items: center;
            gap: 3rem;
        }
        
        .about-text {
            flex: 1;
        }
        
        .about-image {
            flex: 1;
            border-radius: 10px;
            overflow: hidden;
            box-shadow: 0 10px 30px rgba(0,0,0,0.1);
        }
        
        .about-image img {
            width: 100%;
            height: auto;
            display: block;
            transition: transform 0.5s;
        }
        
        .about-image:hover img {
            transform: scale(1.05);
        }
        
        /* Services Section */
        .services {
            padding: 5rem 0;
            background-color: var(--light-gray);
        }
        
        .services-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(300px, 1fr));
            gap: 2rem;
        }
        
        .service-card {
            background-color: white;
            border-radius: 10px;
            overflow: hidden;
            box-shadow: 0 5px 15px rgba(0,0,0,0.1);
            transition: transform 0.3s;
            text-align: center;
            padding: 2rem;
            border-top: 4px solid var(--orange);
        }
        
        .service-card:hover {
            transform: translateY(-10px);
        }
        
        .service-icon {
            font-size: 3rem;
            color: var(--dark-blue);
            margin-bottom: 1.5rem;
        }
        
        /* Projects Section */
        .projects {
            padding: 5rem 0;
            background-color: var(--white);
        }
        
        .projects-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(300px, 1fr));
            gap: 2rem;
        }
        
        .project-card {
            background-color: white;
            border-radius: 10px;
            overflow: hidden;
            box-shadow: 0 5px 15px rgba(0,0,0,0.1);
            transition: all 0.3s;
        }
        
        .project-card:hover {
            transform: translateY(-5px);
            box-shadow: 0 10px 25px rgba(0,0,0,0.15);
        }
        
        .project-image {
            height: 200px;
            overflow: hidden;
        }
        
        .project-image img {
            width: 100%;
            height: 100%;
            object-fit: cover;
            transition: transform 0.5s;
        }
        
        .project-card:hover .project-image img {
            transform: scale(1.1);
        }
        
        .project-info {
            padding: 1.5rem;
        }
        
        .project-info h3 {
            margin-bottom: 0.5rem;
            color: var(--dark-blue);
        }
        
        /* Hours Section */
        .hours {
            padding: 3rem 0;
            background-color: var(--dark-blue);
            color: white;
            text-align: center;
        }
        
        .hours-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
            gap: 2rem;
            margin-top: 2rem;
        }
        
        .hour-card {
            background-color: rgba(255,255,255,0.1);
            padding: 1.5rem;
            border-radius: 10px;
        }
        
        /* Contact Section */
        .contact {
            padding: 5rem 0;
            background-color: var(--light-gray);
        }
        
        .contact-container {
            display: flex;
            gap: 3rem;
        }
        
        .contact-info {
            flex: 1;
        }
        
        .contact-form {
            flex: 1;
        }
        
        .contact-item {
            display: flex;
            align-items: flex-start;
            margin-bottom: 1.5rem;
            background-color: white;
            padding: 1.5rem;
            border-radius: 10px;
            box-shadow: 0 5px 15px rgba(0,0,0,0.05);
        }
        
        .contact-icon {
            background-color: var(--dark-blue);
            color: white;
            width: 50px;
            height: 50px;
            border-radius: 50%;
            display: flex;
            align-items: center;
            justify-content: center;
            margin-right: 1rem;
            flex-shrink: 0;
            font-size: 1.2rem;
        }
        
        .form-group {
            margin-bottom: 1.5rem;
        }
        
        .form-group label {
            display: block;
            margin-bottom: 0.5rem;
            font-weight: 600;
            color: var(--dark-blue);
        }
        
        .form-control {
            width: 100%;
            padding: 0.8rem 1rem;
            border: 1px solid #ddd;
            border-radius: 8px;
            font-family: 'Open Sans', sans-serif;
            transition: border-color 0.3s;
        }
        
        .form-control:focus {
            outline: none;
            border-color: var(--dark-blue);
            box-shadow: 0 0 0 3px rgba(10, 61, 98, 0.1);
        }
        
        /* Footer */
        footer {
            background-color: var(--dark-blue);
            color: white;
            padding: 3rem 0 1rem;
        }
        
        .footer-content {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(200px, 1fr));
            gap: 2rem;
            margin-bottom: 2rem;
        }
        
        .footer-logo h3 {
            color: var(--orange);
            margin-bottom: 1rem;
        }
        
        .footer-links h4, .footer-contact h4 {
            margin-bottom: 1rem;
            position: relative;
            padding-bottom: 0.5rem;
        }
        
        .footer-links h4::after, .footer-contact h4::after {
            content: "";
            display: block;
            width: 40px;
            height: 3px;
            background-color: var(--orange);
            position: absolute;
            bottom: 0;
            left: 0;
        }
        
        .footer-links ul {
            list-style: none;
        }
        
        .footer-links ul li {
            margin-bottom: 0.5rem;
        }
        
        .footer-links ul li a {
            color: rgba(255,255,255,0.8);
            text-decoration: none;
            transition: color 0.3s;
        }
        
        .footer-links ul li a:hover {
            color: var(--orange);
        }
        
        .social-links {
            display: flex;
            gap: 1rem;
            margin-top: 1rem;
        }
        
        .social-links a {
            display: inline-flex;
            align-items: center;
            justify-content: center;
            width: 40px;
            height: 40px;
            background-color: rgba(255,255,255,0.1);
            border-radius: 50%;
            color: white;
            text-decoration: none;
            transition: all 0.3s;
        }
        
        .social-links a:hover {
            background-color: var(--orange);
            color: var(--dark-blue);
            transform: translateY(-3px);
        }
        
        .copyright {
            text-align: center;
            padding-top: 2rem;
            border-top: 1px solid rgba(255,255,255,0.1);
            color: rgba(255,255,255,0.7);
        }
        
        /* Responsive */
        @media (max-width: 768px) {
            .header-container {
                flex-direction: column;
                text-align: center;
            }
            
            nav ul {
                margin-top: 1rem;
                flex-wrap: wrap;
                justify-content: center;
            }
            
            nav ul li {
                margin: 0.5rem;
            }
            
            .hero {
                padding: 5rem 0;
            }
            
            .hero h2 {
                font-size: 2rem;
            }
            
            .about-content {
                flex-direction: column;
            }
            
            .contact-container {
                flex-direction: column;
            }
            
            .mobile-menu {
                display: block;
                position: absolute;
                top: 1rem;
                right: 1rem;
            }
            
            nav {
                display: none;
                width: 100%;
                margin-top: 1rem;
            }
            
            nav.active {
                display: block;
            }
            
            nav ul {
                flex-direction: column;
            }
            
            nav ul li {
                margin: 0.5rem 0;
            }
        }
    </style>
</head>
<body>
    <!-- Header -->
    <header>
        <div class="container header-container">
            <div class="logo">
                <h1>GAH <span>Immobilier</span></h1>
            </div>
            <div class="mobile-menu">
                <i class="fas fa-bars"></i>
            </div>
            <nav>
                <ul>
                    <li><a href="#accueil">Accueil</a></li>
                    <li><a href="#apropos">À Propos</a></li>
                    <li><a href="#services">Services</a></li>
                    <li><a href="#projets">Projets</a></li>
                    <li><a href="#contact">Contact</a></li>
                </ul>
            </nav>
        </div>
    </header>

    <!-- Hero Section -->
    <section class="hero" id="accueil">
        <div class="container">
            <h2>Votre Partenaire en BTP et Immobilier</h2>
            <p>Expertise, qualité et professionnalisme pour tous vos projets de construction, rénovation et gestion immobilière</p>
            <a href="#services" class="btn">Nos Services</a>
            <a href="#contact" class="btn btn-outline">Nous Contacter</a>
        </div>
    </section>

    <!-- About Section -->
    <section class="about" id="apropos">
        <div class="container">
            <h2 class="section-title">À Propos de GAH Immobilier</h2>
            <div class="about-content">
                <div class="about-text">
                    <h3>Notre Expertise au Service de Vos Projets</h3>
                    <p>GAH Immobilier est une entreprise spécialisée dans le BTP, la construction et la gestion immobilière. Forte de son expérience et de son savoir-faire, notre entreprise accompagne particuliers et professionnels dans la réalisation de leurs projets.</p>
                    <p>Notre équipe de professionnels qualifiés met à votre disposition son expertise pour garantir la qualité et la réussite de tous vos chantiers, de la conception à la livraison.</p>
                    <p>Engagés dans une démarche qualité, nous nous efforçons de répondre aux attentes de nos clients avec rigueur et professionnalisme.</p>
                </div>
                <div class="about-image">
                    <img src="https://images.unsplash.com/photo-1541888946425-d81bb19240f5?ixlib=rb-4.0.3&auto=format&fit=crop&w=1350&q=80" alt="GAH Immobilier - BTP et Construction">
                </div>
            </div>
        </div>
    </section>

    <!-- Services Section -->
    <section class="services" id="services">
        <div class="container">
            <h2 class="section-title">Nos Prestations</h2>
            <div class="services-grid">
                <div class="service-card">
                    <div class="service-icon">
                        <i class="fas fa-drafting-compass"></i>
                    </div>
                    <h3>Topographie et Finitions</h3>
                    <p>Services de topographie professionnelle et finitions de qualité pour tous vos projets.</p>
                </div>
                
                <div class="service-card">
                    <div class="service-icon">
                        <i class="fas fa-hard-hat"></i>
                    </div>
                    <h3>Entrepreneur Général</h3>
                    <p>Gestion complète de vos projets de construction et de rénovation.</p>
                </div>
                
                <div class="service-card">
                    <div class="service-icon">
                        <i class="fas fa-home"></i>
                    </div>
                    <h3>Vente et Achat Immobilier</h3>
                    <p>Conseil et accompagnement dans vos transactions immobilières.</p>
                </div>
                
                <div class="service-card">
                    <div class="service-icon">
                        <i class="fas fa-tint"></i>
                    </div>
                    <h3>Assainissement</h3>
                    <p>Solutions complètes pour l'assainissement et le traitement des eaux.</p>
                </div>
                
                <div class="service-card">
                    <div class="service-icon">
                        <i class="fas fa-mountain"></i>
                    </div>
                    <h3>Terrassement et Bâtiment</h3>
                    <p>Travaux de terrassement et construction de bâtiments résidentiels et commerciaux.</p>
                </div>
                
                <div class="service-card">
                    <div class="service-icon">
                        <i class="fas fa-expand-arrows-alt"></i>
                    </div>
                    <h3>Ouverture de Zones</h3>
                    <p>Aménagement et préparation de terrains pour la construction.</p>
                </div>
                
                <div class="service-card">
                    <div class="service-icon">
                        <i class="fas fa-bolt"></i>
                    </div>
                    <h3>Électrification</h3>
                    <p>Installations électriques complètes pour particuliers et professionnels.</p>
                </div>
                
                <div class="service-card">
                    <div class="service-icon">
                        <i class="fas fa-faucet"></i>
                    </div>
                    <h3>Adduction d'Eau Potable</h3>
                    <p>Solutions d'approvisionnement en eau potable pour tous types de projets.</p>
                </div>
                
                <div class="service-card">
                    <div class="service-icon">
                        <i class="fas fa-building"></i>
                    </div>
                    <h3>Gestion Immobilière</h3>
                    <p>Gestion complète de votre patrimoine immobilier.</p>
                </div>
                
                <div class="service-card">
                    <div class="service-icon">
                        <i class="fas fa-water"></i>
                    </div>
                    <h3>Aménagement de Forage</h3>
                    <p>Étude et réalisation de forages pour l'approvisionnement en eau.</p>
                </div>
                
                <div class="service-card">
                    <div class="service-icon">
                        <i class="fas fa-tools"></i>
                    </div>
                    <h3>Construction et Extension</h3>
                    <p>Réalisation de constructions neuves et extensions de bâtiments existants.</p>
                </div>
                
                <div class="service-card">
                    <div class="service-icon">
                        <i class="fas fa-ruler-combined"></i>
                    </div>
                    <h3>Dimensionnement de Structure</h3>
                    <p>Études techniques et dimensionnement de structures pour vos projets.</p>
                </div>
                
                <div class="service-card">
                    <div class="service-icon">
                        <i class="fas fa-hammer"></i>
                    </div>
                    <h3>Construction et Réhabilitation</h3>
                    <p>Rénovation et réhabilitation de bâtiments existants.</p>
                </div>
            </div>
        </div>
    </section>

    <!-- Hours Section -->
    <section class="hours">
        <div class="container">
            <h2 class="section-title" style="color: white;">Horaires d'Ouverture</h2>
            <div class="hours-grid">
                <div class="hour-card">
                    <h3>Lundi au Vendredi</h3>
                    <p>Matin : 08H00 à 12H30</p>
                    <p>Après-midi : 13H30 à 17H30</p>
                </div>
                
                <div class="hour-card">
                    <h3>Samedi</h3>
                    <p>08H00 à 12H30</p>
                </div>
                
                <div class="hour-card">
                    <h3>Dimanche</h3>
                    <p>Fermé</p>
                </div>
            </div>
        </div>
    </section>

    <!-- Contact Section -->
    <section class="contact" id="contact">
        <div class="container">
            <h2 class="section-title">Contactez-nous</h2>
            <div class="contact-container">
                <div class="contact-info">
                    <div class="contact-item">
                        <div class="contact-icon">
                            <i class="fas fa-phone"></i>
                        </div>
                        <div>
                            <h3>Téléphones</h3>
                            <p>05 04 06 16 03</p>
                            <p>05 00 15 87 23</p>
                        </div>
                    </div>
                    
                    <div class="contact-item">
                        <div class="contact-icon">
                            <i class="fas fa-envelope"></i>
                        </div>
                        <div>
                            <h3>Email</h3>
                            <p>gshomozh@gmail.com</p>
                        </div>
                    </div>
                    
                    <div class="contact-item">
                        <div class="contact-icon">
                            <i class="fas fa-map-marker-alt"></i>
                        </div>
                        <div>
                            <h3>Adresse</h3>
                            <p>Bureau principal - Zone d'activité</p>
                        </div>
                    </div>
                    
                    <div class="contact-item">
                        <div class="contact-icon">
                            <i class="fas fa-university"></i>
                        </div>
                        <div>
                            <h3>Comptes Bancaires</h3>
                            <p>NSA 031 004 3243</p>
                            <p>MSN 334316228183</p>
                        </div>
                    </div>
                </div>
                
                <div class="contact-form">
                    <form id="contactForm">
                        <div class="form-group">
                            <label for="name">Nom complet</label>
                            <input type="text" id="name" class="form-control" required>
                        </div>
                        
                        <div class="form-group">
                            <label for="phone">Téléphone</label>
                            <input type="tel" id="phone" class="form-control" required>
                        </div>
                        
                        <div class="form-group">
                            <label for="email">Email</label>
                            <input type="email" id="email" class="form-control" required>
                        </div>
                        
                        <div class="form-group">
                            <label for="service">Service demandé</label>
                            <select id="service" class="form-control" required>
                                <option value="">Sélectionnez un service</option>
                                <option value="topographie">Topographie et Finitions</option>
                                <option value="entrepreneur">Entrepreneur Général</option>
                                <option value="immobilier">Vente et Achat Immobilier</option>
                                <option value="assainissement">Assainissement</option>
                                <option value="terrassement">Terrassement et Bâtiment</option>
                                <option value="electrification">Électrification</option>
                                <option value="eau">Adduction d'Eau Potable</option>
                                <option value="gestion">Gestion Immobilière</option>
                                <option value="forage">Aménagement de Forage</option>
                                <option value="construction">Construction et Extension</option>
                                <option value="structure">Dimensionnement de Structure</option>
                                <option value="rehabilitation">Construction et Réhabilitation</option>
                            </select>
                        </div>
                        
                        <div class="form-group">
                            <label for="message">Message</label>
                            <textarea id="message" class="form-control" rows="5" placeholder="Décrivez votre projet ou posez vos questions..." required></textarea>
                        </div>
                        
                        <button type="submit" class="btn">Envoyer la demande</button>
                    </form>
                </div>
            </div>
        </div>
    </section>

    <!-- Footer -->
    <footer>
        <div class="container">
            <div class="footer-content">
                <div class="footer-logo">
                    <h3>GAH Immobilier</h3>
                    <p>Votre partenaire de confiance en BTP, construction et gestion immobilière.</p>
                </div>
                
                <div class="footer-links">
                    <h4>Liens rapides</h4>
                    <ul>
                        <li><a href="#accueil">Accueil</a></li>
                        <li><a href="#apropos">À Propos</a></li>
                        <li><a href="#services">Services</a></li>
                        <li><a href="#projets">Projets</a></li>
                        <li><a href="#contact">Contact</a></li>
                    </ul>
                </div>
                
                <div class="footer-contact">
                    <h4>Coordonnées</h4>
                    <p><i class="fas fa-phone"></i> 05 04 06 16 03</p>
                    <p><i class="fas fa-phone"></i> 05 00 15 87 23</p>
                    <p><i class="fas fa-envelope"></i> gshomozh@gmail.com</p>
                    
                    <div class="social-links">
                        <a href="#"><i class="fab fa-facebook-f"></i></a>
                        <a href="#"><i class="fab fa-linkedin-in"></i></a>
                        <a href="#"><i class="fab fa-instagram"></i></a>
                    </div>
                </div>
            </div>
            
            <div class="copyright">
                <p>&copy; 2024 GAH Immobilier. Tous droits réservés.</p>
            </div>
        </div>
    </footer>

    <script>
        // Mobile Menu Toggle
        document.querySelector('.mobile-menu').addEventListener('click', function() {
            document.querySelector('nav').classList.toggle('active');
        });
        
        // Contact Form Submission
        document.getElementById('contactForm').addEventListener('submit', function(e) {
            e.preventDefault();
            
            const name = document.getElementById('name').value;
            const phone = document.getElementById('phone').value;
            const email = document.getElementById('email').value;
            const service = document.getElementById('service').value;
            const message = document.getElementById('message').value;
            
            // Create email message
            const emailSubject = `Demande de devis - ${service}`;
            const emailBody = `Nom: ${name}%0D%0ATéléphone: ${phone}%0D%0AEmail: ${email}%0D%0AService: ${service}%0D%0AMessage: ${message}`;
            const emailUrl = `mailto:gshomozh@gmail.com?subject=${encodeURIComponent(emailSubject)}&body=${emailBody}`;
            
            // Open email client
            window.location.href = emailUrl;
            
            // Reset form
            this.reset();
        });
        
        // Smooth scrolling for anchor links
        document.querySelectorAll('a[href^="#"]').forEach(anchor => {
            anchor.addEventListener('click', function(e) {
                e.preventDefault();
                
                const targetId = this.getAttribute('href');
                if(targetId === '#') return;
                
                const targetElement = document.querySelector(targetId);
                if(targetElement) {
                    window.scrollTo({
                        top: targetElement.offsetTop - 80,
                        behavior: 'smooth'
                    });
                    
                    // Close mobile menu if open
                    document.querySelector('nav').classList.remove('active');
                }
            });
        });
    </script>
</body>
</html>
