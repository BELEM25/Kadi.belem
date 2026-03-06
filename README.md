<!DOCTYPE html>
<html lang="fr">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Kadizatou Belem | Développeuse Web</title>
  <link href="https://cdn.jsdelivr.net/npm/tailwindcss@3.3.2/dist/tailwind.min.css" rel="stylesheet">
  <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.4.0/css/all.min.css">
</head>
<body class="bg-gray-50 text-gray-800">

  <!-- Navigation -->
  <header class="bg-white shadow">
    <div class="container mx-auto flex justify-between items-center p-4">
      <h1 class="text-2xl font-bold">Kadizatou Belem</h1>
      <nav>
        <ul class="flex gap-6">
          <li><a href="#home" class="hover:text-blue-600">Home</a></li>
          <li><a href="#about" class="hover:text-blue-600">About</a></li>
          <li><a href="#skills" class="hover:text-blue-600">Skills</a></li>
          <li><a href="#services" class="hover:text-blue-600">Services</a></li>
          <li><a href="#projects" class="hover:text-blue-600">Projects</a></li>
          <li><a href="#contact" class="hover:text-blue-600">Contact</a></li>
        </ul>
      </nav>
    </div>
  </header>

  <!-- Home Section -->
  <section id="home" class="min-h-screen flex flex-col justify-center items-center text-center bg-blue-50">
    <h2 class="text-4xl font-bold mb-4">Kadizatou Belem</h2>
    <h3 class="text-xl mb-6">Développeuse Web & Créatrice de Solutions Digitales</h3>
    <p class="max-w-xl mb-6">Je transforme des idées en projets web fonctionnels et élégants, en combinant design, performance et expérience utilisateur.</p>
    <a href="#projects" class="bg-blue-600 text-white px-6 py-3 rounded hover:bg-blue-700 transition">Voir mes projets</a>
  </section>

  <!-- About Section -->
  <section id="about" class="container mx-auto py-20">
    <h2 class="text-3xl font-bold mb-8 text-center">About Me</h2>
    <div class="grid md:grid-cols-2 gap-10 items-center">
      <img src="https://via.placeholder.com/400x400?text=Kadizatou+Belem" alt="Kadizatou Belem" class="rounded shadow">
      <div>
        <p class="mb-4">Passionnée par le développement web, je combine un solide bagage en programmation, bases de données et gestion de projets pour créer des applications performantes et intuitives.</p>
        <p class="mb-4">Mon objectif : transformer les besoins des clients en solutions digitales élégantes, fiables et impactantes.</p>
        <div class="flex gap-6 mt-6">
          <div>
            <h3 class="text-2xl font-bold">1+</h3>
            <p>Années d'expérience</p>
          </div>
          <div>
            <h3 class="text-2xl font-bold">5+</h3>
            <p>Projets complétés</p>
          </div>
          <div>
            <h3 class="text-2xl font-bold">15+</h3>
            <p>Clients satisfaits</p>
          </div>
        </div>
      </div>
    </div>
  </section>

  <!-- Skills Section -->
  <section id="skills" class="bg-gray-100 py-20">
    <div class="container mx-auto">
      <h2 class="text-3xl font-bold mb-10 text-center">Skills</h2>
      <div class="grid md:grid-cols-2 lg:grid-cols-4 gap-8">
        <div class="bg-white p-6 rounded shadow text-center">
          <i class="fab fa-html5 text-orange-500 text-4xl mb-4"></i>
          <h3 class="font-bold mb-2">HTML</h3>
          <p>Expert - Structuration et sémantique web</p>
        </div>
        <div class="bg-white p-6 rounded shadow text-center">
          <i class="fab fa-css3-alt text-blue-600 text-4xl mb-4"></i>
          <h3 class="font-bold mb-2">CSS & Tailwind</h3>
          <p>Expert - Responsive & Design moderne</p>
        </div>
        <div class="bg-white p-6 rounded shadow text-center">
          <i class="fab fa-js text-yellow-400 text-4xl mb-4"></i>
          <h3 class="font-bold mb-2">JavaScript</h3>
          <p>Avancé - Interactivité et dynamique web</p>
        </div>
        <div class="bg-white p-6 rounded shadow text-center">
          <i class="fas fa-database text-blue-500 text-4xl mb-4"></i>
          <h3 class="font-bold mb-2">PHP & MySQL</h3>
          <p>Avancé - Backend & Gestion de données</p>
        </div>
      </div>
    </div>
  </section>

  <!-- Services Section -->
  <section id="services" class="container mx-auto py-20">
    <h2 class="text-3xl font-bold mb-10 text-center">Services</h2>
    <div class="grid md:grid-cols-3 gap-8">
      <div class="bg-white p-6 rounded shadow text-center">
        <i class="fas fa-code text-blue-600 text-4xl mb-4"></i>
        <h3 class="font-bold mb-2">Développement Web</h3>
        <p>Création de sites web et applications responsives sur mesure.</p>
      </div>
      <div class="bg-white p-6 rounded shadow text-center">
        <i class="fas fa-shopping-cart text-green-600 text-4xl mb-4"></i>
        <h3 class="font-bold mb-2">E-commerce</h3>
        <p>Mise en place de boutiques en ligne avec gestion produits et paiement.</p>
      </div>
      <div class="bg-white p-6 rounded shadow text-center">
        <i class="fas fa-project-diagram text-purple-600 text-4xl mb-4"></i>
        <h3 class="font-bold mb-2">Applications sur mesure</h3>
        <p>Développement d'outils personnalisés pour améliorer vos process.</p>
      </div>
    </div>
  </section>

  <!-- Projects Section -->
  <section id="projects" class="bg-gray-100 py-20">
    <div class="container mx-auto">
      <h2 class="text-3xl font-bold mb-10 text-center">Projects</h2>
      <div class="grid md:grid-cols-2 gap-10">
        <!-- Portfolio Project -->
        <div class="bg-white rounded shadow overflow-hidden">
          <img src="https://via.placeholder.com/600x300?text=Portfolio" alt="Portfolio" class="w-full">
          <div class="p-6">
            <h3 class="font-bold mb-2">Portfolio Web Moderne</h3>
            <p class="mb-2">Mon portfolio interactif pour présenter mes projets et compétences.</p>
            <div class="flex gap-4 mt-4">
              <a href="https://github.com/KadizatouBelem/portfolio" class="bg-blue-600 text-white px-4 py-2 rounded hover:bg-blue-700 transition">Code</a>
              <a href="https://kadizatoubelem.github.io/portfolio" class="bg-green-600 text-white px-4 py-2 rounded hover:bg-green-700 transition">Demo</a>
            </div>
          </div>
        </div>
        <!-- Boutique Project -->
        <div class="bg-white rounded shadow overflow-hidden">
          <img src="https://via.placeholder.com/600x300?text=Boutique" alt="Boutique" class="w-full">
          <div class="p-6">
            <h3 class="font-bold mb-2">Boutique en Ligne</h3>
            <p class="mb-2">Site e-commerce complet avec gestion de produits et paiement sécurisé.</p>
            <div class="flex gap-4 mt-4">
              <a href="https://github.com/KadizatouBelem/boutique" class="bg-blue-600 text-white px-4 py-2 rounded hover:bg-blue-700 transition">Code</a>
              <a href="https://reallygreatsite.com/boutique" class="bg-green-600 text-white px-4 py-2 rounded hover:bg-green-700 transition">Demo</a>
            </div>
          </div>
        </div>
        <!-- Empreinte Digitale Project -->
        <div class="bg-white rounded shadow overflow-hidden">
          <img src="https://via.placeholder.com/600x300?text=Empreinte+Digitale" alt="Empreinte Digitale" class="w-full">
          <div class="p-6">
            <h3 class="font-bold mb-2">Gestion des Empreintes Digitales</h3>
            <p class="mb-2">Application pour gérer les empreintes digitales avec sécurité et suivi.</p>
            <div class="flex gap-4 mt-4">
              <a href="https://github.com/KadizatouBelem/empreinte-digitale" class="bg-blue-600 text-white px-4 py-2 rounded hover:bg-blue-700 transition">Code</a>
            </div>
          </div>
        </div>
      </div>
    </div>
  </section>

  <!-- Contact Section -->
  <section id="contact" class="container mx-auto py-20">
    <h2 class="text-3xl font-bold mb-10 text-center">Contact</h2>
    <div class="grid md:grid-cols-2 gap-10 items-center">
      <div>
        <p class="mb-4">Vous voulez collaborer ou en savoir plus ? Contactez-moi !</p>
        <ul class="space-y-2">
          <li><i class="fas fa-envelope"></i> Email: <a href="mailto:kadizatou@example.com" class="text-blue-600">kadizatou@example.com</a></li>
          <li><i class="fas fa-phone"></i> Phone: +226 67267593</li>
          <li><i class="fab fa-linkedin"></i> LinkedIn: <a href="https://linkedin.com/in/kadizatoubelem" class="text-blue-600">linkedin.com/in/kadizatoubelem</a></li>
        </ul>
      </div>
      <img src="https://via.placeholder.com/400x400?text=Contact+Image" alt="Contact" class="rounded shadow">
    </div>
  </section>

  <!-- Footer -->
  <footer class="bg-white shadow py-6 text-center">
    <p>© 2026 Kadizatou Belem. Tous droits réservés.</p>
  </footer>

</body>
</html>
