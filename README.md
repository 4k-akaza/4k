https://github.com/4k-akaza/4k.git# <!DOCTYPE html>
<html lang="fr">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>4K Entrepreneur | L'Entrepreneur de l'Innovation</title>
    <!-- Chargement de Tailwind CSS -->
    <script src="https://cdn.tailwindcss.com"></script>
    <script>
        tailwind.config = {
            theme: {
                extend: {
                    colors: {
                        'primary-dark': '#121212',
                        'secondary-dark': '#1E1E1E',
                        'accent': '#00BFFF', /* Bleu ciel vibrant, synonyme d'innovation */
                        'text-light': '#E0E0E0',
                        'text-muted': '#A0A0A0',
                    },
                    fontFamily: {
                        sans: ['Inter', 'sans-serif'],
                    },
                }
            }
        }
    </script>
    <style>
        @import url('https://fonts.googleapis.com/css2?family=Inter:wght@100..900&display=swap');

        /* Assure que la section Hero prend toute la hauteur de la fenêtre */
        #hero-section {
            min-height: 85vh;
            display: flex;
            align-items: center;
        }

        /* Style pour les cartes de service */
        .service-card {
            transition: transform 0.3s ease-in-out, box-shadow 0.3s ease-in-out;
        }
        .service-card:hover {
            transform: translateY(-5px);
            box-shadow: 0 15px 30px rgba(0, 191, 255, 0.2);
        }
    </style>
</head>
<body class="bg-primary-dark text-text-light font-sans">

    <!-- Navigation Fixe -->
    <nav class="sticky top-0 z-50 bg-primary-dark bg-opacity-95 shadow-xl border-b border-gray-800">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
            <div class="flex justify-between items-center h-16">
                <!-- Logo 4K -->
                <a href="#hero-section" class="flex items-center text-3xl font-extrabold tracking-tight">
                    <span class="text-accent">4K</span>
                    <span class="text-text-light ml-1 font-light">Entrepreneur</span>
                </a>
                
                <!-- Menu Desktop -->
                <div class="hidden md:flex space-x-8">
                    <a href="#services" class="text-text-light hover:text-accent font-medium transition duration-300">Services</a>
                    <a href="#realisations" class="text-text-light hover:text-accent font-medium transition duration-300">Réalisations</a>
                    <a href="#about" class="text-text-light hover:text-accent font-medium transition duration-300">À Propos</a>
                    <a href="#contact" class="px-4 py-1.5 bg-accent text-primary-dark font-semibold rounded-full hover:bg-opacity-80 transition duration-300">Contact</a>
                </div>

                <!-- Bouton Menu Mobile -->
                <button id="mobileMenuButton" class="md:hidden text-text-light hover:text-accent focus:outline-none" aria-label="Menu">
                    <svg class="w-6 h-6" fill="none" stroke="currentColor" viewBox="0 0 24 24" xmlns="http://www.w3.org/2000/svg"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M4 6h16M4 12h16m-7 6h7"></path></svg>
                </button>
            </div>
        </div>

        <!-- Menu Mobile (caché par défaut) -->
        <div id="mobileMenu" class="md:hidden hidden bg-secondary-dark border-t border-gray-700">
            <a href="#services" class="block px-4 py-3 text-base hover:bg-gray-700 transition duration-300" onclick="toggleMobileMenu()">Services</a>
            <a href="#realisations" class="block px-4 py-3 text-base hover:bg-gray-700 transition duration-300" onclick="toggleMobileMenu()">Réalisations</a>
            <a href="#about" class="block px-4 py-3 text-base hover:bg-gray-700 transition duration-300" onclick="toggleMobileMenu()">À Propos</a>
            <a href="#contact" class="block px-4 py-3 text-base bg-accent text-primary-dark font-semibold transition duration-300" onclick="toggleMobileMenu()">Contactez-nous</a>
        </div>
    </nav>

    <!-- Section d'Accueil (Hero) -->
    <section id="hero-section" class="px-4 sm:px-6 lg:px-8 max-w-7xl mx-auto">
        <div class="py-16 text-center lg:text-left">
            <p class="text-accent text-lg font-medium mb-3">CONSEIL | STRATÉGIE | PERFORMANCE</p>
            <h1 class="text-4xl sm:text-6xl lg:text-7xl font-extrabold leading-tight tracking-tighter mb-6">
                Propulsez votre <span class="text-accent">vision</span> au format <span class="text-accent">4K</span>.
            </h1>
            <p class="text-xl sm:text-2xl text-text-muted max-w-3xl mx-auto lg:mx-0 mb-10">
                Nous transformons les défis complexes en opportunités claires, en offrant des stratégies sur mesure pour une croissance à haute résolution.
            </p>
            <a href="#contact" class="inline-block px-10 py-4 bg-accent text-primary-dark text-lg font-bold rounded-full shadow-lg hover:bg-opacity-80 transition duration-300 transform hover:scale-105">
                Commencer un projet
            </a>
            <a href="#services" class="inline-block ml-4 text-text-light border border-text-light px-8 py-4 text-lg font-bold rounded-full hover:bg-gray-800 transition duration-300">
                Découvrir nos services
            </a>
        </div>
    </section>

    <!-- Section Services -->
    <section id="services" class="py-16 md:py-24 px-4 sm:px-6 lg:px-8 bg-secondary-dark">
        <div class="max-w-7xl mx-auto text-center">
            <h2 class="text-4xl sm:text-5xl font-bold mb-4">Nos Domaines d'Expertise</h2>
            <p class="text-xl text-text-muted mb-12 max-w-3xl mx-auto">
                Des solutions précises et efficaces pour atteindre l'excellence opérationnelle.
            </p>

            <div class="grid grid-cols-1 md:grid-cols-3 gap-8">
                <!-- Carte 1: Stratégie Digitale -->
                <div class="service-card bg-primary-dark p-8 rounded-xl border border-gray-800">
                    <div class="text-accent mb-4">
                        <!-- Icone d'Innovation (Ampoule) -->
                        <svg class="w-10 h-10 mx-auto" fill="none" stroke="currentColor" viewBox="0 0 24 24" xmlns="http://www.w3.org/2000/svg"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M9.663 17h4.673M12 3v1m6.364 1.636l-.707.707M5.636 5.636l-.707.707m12.728 0a9 9 0 01-12.728 0m12.728 0c.757 0 1.48.2 2.121.564m-12.728 0c-.757 0-1.48-.2-2.121-.564M15 13a3 3 0 11-6 0 3 3 0 016 0z"></path></svg>
                    </div>
                    <h3 class="text-2xl font-semibold mb-3">Stratégie Digitale</h3>
                    <p class="text-text-muted">
                        Développement de feuilles de route numériques, transformation des processus et intégration de l'IA pour maximiser votre impact en ligne.
                    </p>
                </div>
                
                <!-- Carte 2: Conseil en Croissance -->
                <div class="service-card bg-primary-dark p-8 rounded-xl border border-gray-800">
                    <div class="text-accent mb-4">
                        <!-- Icone de Croissance (Graphique) -->
                        <svg class="w-10 h-10 mx-auto" fill="none" stroke="currentColor" viewBox="0 0 24 24" xmlns="http://www.w3.org/2000/svg"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M13 7h8m0 0v8m0-8l-8 8-4-4-6 6"></path></svg>
                    </div>
                    <h3 class="text-2xl font-semibold mb-3">Conseil en Croissance</h3>
                    <p class="text-text-muted">
                        Analyse de marché, optimisation des modèles économiques et stratégies d'expansion pour des résultats mesurables et durables.
                    </p>
                </div>

                <!-- Carte 3: Gestion de Projet (4K) -->
                <div class="service-card bg-primary-dark p-8 rounded-xl border border-gray-800">
                    <div class="text-accent mb-4">
                        <!-- Icone de Précision (Viseur) -->
                        <svg class="w-10 h-10 mx-auto" fill="none" stroke="currentColor" viewBox="0 0 24 24" xmlns="http://www.w3.org/2000/svg"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M21 12a9 9 0 01-9 9m9-9a9 9 0 00-9-9m9 9h-3M12 9v3m0 0l-3 3"></path></svg>
                    </div>
                    <h3 class="text-2xl font-semibold mb-3">Gestion de Projet 4K</h3>
                    <p class="text-text-muted">
                        Nous pilotons vos projets avec une méthodologie agile, assurant une livraison à la fois rapide, précise et de haute qualité (4K).
                    </p>
                </div>
            </div>
        </div>
    </section>

    <!-- Section Réalisations/Portfolio -->
    <section id="realisations" class="py-16 md:py-24 px-4 sm:px-6 lg:px-8 max-w-7xl mx-auto">
        <div class="text-center mb-12">
            <h2 class="text-4xl sm:text-5xl font-bold mb-4">Études de Cas Clés</h2>
            <p class="text-xl text-text-muted">
                Quand la stratégie se traduit en succès.
            </p>
        </div>

        <div class="space-y-12">
            <!-- Réalisation 1 -->
            <div class="bg-secondary-dark p-6 rounded-xl shadow-2xl border border-gray-700 md:flex items-center">
                <div class="md:w-1/2 p-4">
                    <h3 class="text-3xl font-bold text-accent mb-3">Plateforme "Innovatech"</h3>
                    <p class="text-text-light text-lg mb-4">
                        Accélération numérique et refonte complète de l'expérience utilisateur pour une startup de la FinTech.
                    </p>
                    <ul class="list-disc list-inside space-y-2 text-text-muted">
                        <li>Objectif : Augmenter la conversion de 80%.</li>
                        <li>Solution 4K : Migration Cloud et déploiement d'un nouveau CRM.</li>
                        <li>Résultat : **110% d'augmentation de la base utilisateur** en 6 mois.</li>
                    </ul>
                    <a href="#contact" class="mt-6 inline-block text-accent hover:text-white font-medium">Lire l'étude de cas complète &rarr;</a>
                </div>
                <div class="md:w-1/2 mt-6 md:mt-0">
                    <img src="https://placehold.co/600x400/292929/00BFFF?text=Innovatech+Platform" alt="Maquette de plateforme digitale" class="w-full rounded-lg object-cover">
                </div>
            </div>
            
            <!-- Réalisation 2 -->
            <div class="bg-secondary-dark p-6 rounded-xl shadow-2xl border border-gray-700 md:flex items-center flex-row-reverse">
                <div class="md:w-1/2 p-4">
                    <h3 class="text-3xl font-bold text-accent mb-3">Optimisation Logistique</h3>
                    <p class="text-text-light text-lg mb-4">
                        Rationalisation des coûts opérationnels pour une entreprise de distribution internationale.
                    </p>
                    <ul class="list-disc list-inside space-y-2 text-text-muted">
                        <li>Objectif : Réduire les coûts logistiques de 15%.</li>
                        <li>Solution 4K : Audit complet et implémentation d'un système de gestion des stocks automatisé.</li>
                        <li>Résultat : **Réduction des coûts de 18%** et amélioration de 25% de la vitesse de livraison.</li>
                    </ul>
                    <a href="#contact" class="mt-6 inline-block text-accent hover:text-white font-medium">Lire l'étude de cas complète &rarr;</a>
                </div>
                <div class="md:w-1/2 mt-6 md:mt-0">
                    <img src="https://placehold.co/600x400/292929/00BFFF?text=Logistique+Optimisée" alt="Entrepôt moderne avec des systèmes" class="w-full rounded-lg object-cover">
                </div>
            </div>
        </div>
    </section>

    <!-- Section À Propos et Valeurs -->
    <section id="about" class="py-16 md:py-24 px-4 sm:px-6 lg:px-8 bg-primary-dark border-t border-gray-800">
        <div class="max-w-7xl mx-auto">
            <div class="text-center mb-12">
                <h2 class="text-4xl sm:text-5xl font-bold mb-4">Notre Philosophie 4K</h2>
                <p class="text-xl text-text-muted">
                    Clarté, Ambition, Précision et Impact.
                </p>
            </div>

            <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-4 gap-8 text-center">
                <!-- Valeur 1: Clarté -->
                <div class="p-6 rounded-lg bg-secondary-dark">
                    <div class="text-accent mb-3">
                        <svg class="w-8 h-8 mx-auto" fill="none" stroke="currentColor" viewBox="0 0 24 24" xmlns="http://www.w3.org/2000/svg"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M15 12a3 3 0 11-6 0 3 3 0 016 0z"></path><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M2.458 12C3.732 7.943 7.523 5 12 5c4.477 0 8.268 2.943 9.542 7-1.274 4.057-5.065 7-9.542 7-4.477 0-8.268-2.943-9.542-7z"></path></svg>
                    </div>
                    <h4 class="text-xl font-semibold mb-2">Clarté</h4>
                    <p class="text-text-muted text-sm">Simplifier les complexités pour des décisions rapides et informées.</p>
                </div>
                
                <!-- Valeur 2: Ambition -->
                <div class="p-6 rounded-lg bg-secondary-dark">
                    <div class="text-accent mb-3">
                        <svg class="w-8 h-8 mx-auto" fill="none" stroke="currentColor" viewBox="0 0 24 24" xmlns="http://www.w3.org/2000/svg"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M13 10V3L4 14h7v7l9-11h-7z"></path></svg>
                    </div>
                    <h4 class="text-xl font-semibold mb-2">Ambition</h4>
                    <p class="text-text-muted text-sm">Viser les objectifs les plus élevés pour dépasser la concurrence.</p>
                </div>

                <!-- Valeur 3: Précision -->
                <div class="p-6 rounded-lg bg-secondary-dark">
                    <div class="text-accent mb-3">
                        <svg class="w-8 h-8 mx-auto" fill="none" stroke="currentColor" viewBox="0 0 24 24" xmlns="http://www.w3.org/2000/svg"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M9 5H7a2 2 0 00-2 2v12a2 2 0 002 2h10a2 2 0 002-2V7a2 2 0 00-2-2h-2m-9 4h9"></path></svg>
                    </div>
                    <h4 class="text-xl font-semibold mb-2">Précision</h4>
                    <p class="text-text-muted text-sm">Chaque détail compte pour une exécution sans faille.</p>
                </div>

                <!-- Valeur 4: Impact -->
                <div class="p-6 rounded-lg bg-secondary-dark">
                    <div class="text-accent mb-3">
                        <svg class="w-8 h-8 mx-auto" fill="none" stroke="currentColor" viewBox="0 0 24 24" xmlns="http://www.w3.org/2000/svg"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M12 8c1.657 0 3 .895 3 2s-1.343 2-3 2 3-8-4-8-4 8-4 8-4 8 4 8 4 8-4 8-4 8-4 8-4 8z"></path><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M16 11V7h4M4 17h4v4"></path></svg>
                    </div>
                    <h4 class="text-xl font-semibold mb-2">Impact</h4>
                    <p class="text-text-muted text-sm">Générer une valeur réelle et mesurable pour nos clients.</p>
                </div>
            </div>
        </div>
    </section>

    <!-- Section Contact (CTA Final) -->
    <section id="contact" class="py-16 md:py-24 px-4 sm:px-6 lg:px-8 bg-secondary-dark border-t border-gray-700">
        <div class="max-w-4xl mx-auto">
            <div class="text-center mb-12">
                <h2 class="text-4xl sm:text-5xl font-bold mb-4">Prêt à collaborer ?</h2>
                <p class="text-xl text-text-muted">
                    Discutons de vos objectifs. Une consultation de 30 minutes peut éclairer votre prochaine grande décision.
                </p>
            </div>

            <div class="bg-primary-dark p-8 rounded-xl shadow-2xl border border-gray-800">
                <form action="#" method="POST" class="space-y-6">
                    <!-- Nom et Email en grille -->
                    <div class="grid grid-cols-1 sm:grid-cols-2 gap-6">
                        <div>
                            <label for="name" class="block text-sm font-medium text-text-light mb-2">Nom Complet</label>
                            <input type="text" id="name" name="name" required
                                class="w-full px-4 py-3 bg-secondary-dark border border-gray-600 rounded-lg focus:ring-accent focus:border-accent text-text-light">
                        </div>
                        <div>
                            <label for="email" class="block text-sm font-medium text-text-light mb-2">Adresse E-mail</label>
                            <input type="email" id="email" name="email" required
                                class="w-full px-4 py-3 bg-secondary-dark border border-gray-600 rounded-lg focus:ring-accent focus:border-accent text-text-light">
                        </div>
                    </div>
                    
                    <!-- Projet -->
                    <div>
                        <label for="project" class="block text-sm font-medium text-text-light mb-2">Votre Projet</label>
                        <textarea id="project" name="project" rows="5" required
                            class="w-full px-4 py-3 bg-secondary-dark border border-gray-600 rounded-lg focus:ring-accent focus:border-accent text-text-light resize-none"
                            placeholder="Décrivez brièvement vos défis et ce que vous attendez d'une collaboration avec 4K Entrepreneur."></textarea>
                    </div>
                    
                    <!-- Bouton d'Envoi -->
                    <div class="pt-4">
                        <button type="submit"
                                class="w-full px-6 py-3 bg-accent text-primary-dark font-bold text-lg rounded-lg shadow-md hover:bg-opacity-90 transition duration-300 transform hover:scale-[1.01]">
                            Envoyer la Demande
                        </button>
                    </div>
                </form>
            </div>
        </div>
    </section>

    <!-- Footer -->
    <footer class="bg-primary-dark py-8 border-t border-gray-800">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 text-center">
            <p class="text-text-muted text-sm mb-2">&copy; 2024 4K Entrepreneur | Tous droits réservés.</p>
            <div class="flex justify-center space-x-4">
                <a href="#" class="text-text-muted hover:text-accent transition duration-300">Politique de Confidentialité</a>
                <span class="text-text-muted">|</span>
                <a href="#" class="text-text-muted hover:text-accent transition duration-300">Mentions Légales</a>
            </div>
        </div>
    </footer>

    <script>
        const mobileMenuButton = document.getElementById('mobileMenuButton');
        const mobileMenu = document.getElementById('mobileMenu');

        function toggleMobileMenu() {
            mobileMenu.classList.toggle('hidden');
        }

        // Écouteur pour le bouton de menu mobile
        mobileMenuButton.addEventListener('click', toggleMobileMenu);

        // Ajoute un effet de défilement doux (smooth scrolling) pour les ancres
        document.querySelectorAll('a[href^="#"]').forEach(anchor => {
            anchor.addEventListener('click', function (e) {
                e.preventDefault();

                document.querySelector(this.getAttribute('href')).scrollIntoView({
                    behavior: 'smooth'
                });
                // Cache le menu mobile après le clic sur un lien
                if (!mobileMenu.classList.contains('hidden')) {
                    toggleMobileMenu();
                }
            });
        });
    </script>
</body>
</html>

4k
