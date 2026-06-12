<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Sruthi Portfolio</title>
  <meta name="description" content="Sruthi's portfolio — web projects, skills, and contact information." />

  <!-- Fonts & CSS -->
  <link rel="preconnect" href="https://fonts.googleapis.com">
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
  <link href="https://fonts.googleapis.com/css2?family=Inter:wght@300;400;600;700&display=swap" rel="stylesheet">
  <link rel="stylesheet" href="style.css">
</head>

<body>

  <!-- Header / Navigation -->
  <header class="site-header">
    <nav class="nav container">
      <div class="brand">Sruthi</div>
      <ul class="nav-links">
        <li><a href="#about">About</a></li>
        <li><a href="#projects">Projects</a></li>
        <li><a href="#contact">Contact</a></li>
      </ul>
    </nav>
  </header>

  <!-- Hero -->
  <main class="container">
    <section class="hero" aria-labelledby="hero-heading">
      <h1 id="hero-heading">Welcome to Sruthi's Portfolio</h1>
      <p class="tagline">I'm Sruthi — building accessible, responsive web experiences using HTML, CSS and JavaScript.</p>
      <p><a class="cta" href="#projects">View Projects</a></p>
    </section>

    <!-- About Section -->
  <section id="about">
    <h2>About Me</h2>
    <p>Hello! I'm Sruthi, a passionate web development student focused on front-end development, UI design and building accessible applications.</p>

    <h3>Skills</h3>
    <ul>
      <li>HTML &amp; semantic markup</li>
      <li>CSS</li>
      <li>JavaScript</li>
      <li>Java</li>
    </ul>

    <h3>Education</h3>
  <p> Computer Science and Engineering — NSRIET College</p>
  </section>

  <!-- Projects Section -->
  <section id="projects">
    <h2>My Projects</h2>

    <div class="project-card">
      <h3>To-Do List App</h3>
      <p>A simple app to manage daily tasks. <a href="#" aria-label="Open To-Do List project">Demo</a></p>
    </div>

    <div class="project-card">
      <h3>Weather App</h3>
      <p>Shows real-time weather using a public API. Built with responsive layout and error handling.</p>
    </div>

    <div class="project-card">
      <h3>Smart Attendance System</h3>
      <p>A web-based system to track student attendance with CSV export.</p>
    </div>

    <p class="more-projects">More projects available on <a href="#">GitHub</a>.</p>

  </section>

  <!-- Contact Section -->
  <section id="contact">
    <h2>Contact Me</h2>

    <p>Email: <a href="mailto:sruthi@gmail.com">sruthi@gmail.com</a></p>
    <p>Connect: <a href="https://www.linkedin.com/" target="_blank" rel="noopener">LinkedIn</a> · <a href="https://github.com/" target="_blank" rel="noopener">GitHub</a></p>

    <form id="contact-form">
      <label class="visually-hidden" for="name">Name</label>
      <input id="name" name="name" type="text" placeholder="Your Name" required>

      <label class="visually-hidden" for="email">Email</label>
      <input id="email" name="email" type="email" placeholder="Your Email" required>

      <label class="visually-hidden" for="message">Message</label>
      <textarea id="message" name="message" placeholder="Your Message" required></textarea>

      <button type="submit">Send</button>
      <div id="form-status" aria-live="polite"></div>
    </form>
  </section>

  </main>

  <!-- Footer -->
  <footer class="site-footer">
    <div class="container">
      <p>© 2026 Sruthi — Built with care. <a href="#contact">Get in touch</a></p>
    </div>
  </footer>

  <!-- Small contact form handler (demo) -->
  <script>
    (function(){
      var form = document.getElementById('contact-form');
      if (!form) return;
      form.addEventListener('submit', function(e){
        e.preventDefault();
        var status = document.getElementById('form-status');
        status.textContent = 'Thanks — message received (demo).';
        form.reset();
      });
    })();
  </script>

  <script src="script.js"></script>

</body>
</html>
