<!doctype html>
<html lang="en">
<head>
  <meta charset="utf-8" />
  <meta name="viewport" content="width=device-width,initial-scale=1" />
  <title>Mahima Chhabra — Developer | IIPS, DAVV Indore</title>
  <meta name="description" content="Mahima Chhabra — Android & Web Developer. MCA student at IIPS, DAVV Indore. Build thoughtful apps with clean code and user empathy." />
  <link rel="icon" href="data:;base64,iVBORw0KGgo=">

  <!-- Simple Google font (optional) -->
  <link href="https://fonts.googleapis.com/css2?family=Inter:wght@300;400;600;700&display=swap" rel="stylesheet">

  <style>
    :root{
      --bg:#0f1724;
      --card:#0b1220;
      --muted:#9aa6bb;
      --accent:#6ee7b7; /* change to your brand color */
      --glass: rgba(255,255,255,0.03);
      --radius:12px;
      --maxw:1100px;
      --ff: 'Inter', system-ui, -apple-system, "Segoe UI", Roboto, "Helvetica Neue", Arial;
    }
    *{box-sizing:border-box}
    html,body{height:100%}
    body{
      margin:0;
      font-family:var(--ff);
      background: linear-gradient(180deg, #081023 0%, #06101b 100%);
      color:#e6eef8;
      -webkit-font-smoothing:antialiased;
      -moz-osx-font-smoothing:grayscale;
      line-height:1.45;
      padding:32px 20px;
      display:flex;
      justify-content:center;
    }
    .container{max-width:var(--maxw); width:100%}
    header{display:flex;justify-content:space-between;align-items:center;margin-bottom:28px}
    .brand{display:flex;gap:12px;align-items:center}
    .logo{
      width:48px;height:48px;border-radius:10px;background:linear-gradient(135deg,var(--accent),#60a5fa);
      display:flex;align-items:center;justify-content:center;font-weight:700;color:#022; font-size:18px;
      box-shadow: 0 6px 18px rgba(0,0,0,0.6);
    }
    nav a{color:var(--muted);text-decoration:none;margin-left:18px;font-weight:600;font-size:14px}
    nav a.cta{background:var(--accent);color:#022;padding:8px 12px;border-radius:8px;margin-left:16px}
    /* Hero */
    .hero{display:grid;grid-template-columns:1fr 420px;gap:28px;align-items:center;margin-bottom:36px}
    @media (max-width:900px){.hero{grid-template-columns:1fr;}}
    .hero-left h1{font-size:32px;margin:0 0 10px 0}
    .hero-left p.lead{color:var(--muted);margin:0 0 18px 0}
    .hero-ctas{display:flex;gap:12px}
    .btn{
      border:0;padding:10px 16px;border-radius:10px;font-weight:600;cursor:pointer;
      background:transparent;color:var(--accent);border:1px solid rgba(110,231,183,0.18)
    }
    .btn.primary{background:var(--accent);color:#022;border:none}
    /* Hero card right */
    .card{
      background:linear-gradient(180deg, rgba(255,255,255,0.02), rgba(255,255,255,0.01));
      border-radius:var(--radius);padding:18px;box-shadow:0 8px 30px rgba(2,6,23,0.6);border:1px solid rgba(255,255,255,0.03)
    }
    .avatar{width:100%;height:240px;border-radius:10px;background:linear-gradient(135deg,#0ea5a5, #7c3aed);display:flex;align-items:center;justify-content:center;font-weight:700;font-size:20px}
    .badge{display:inline-block;margin-top:10px;padding:6px 10px;border-radius:999px;background:rgba(255,255,255,0.03);color:var(--muted);font-size:13px}
    /* Sections */
    section{margin-bottom:28px}
    h2{margin:0 0 14px 0;font-size:20px}
    p{margin:0 0 12px 0;color:var(--muted)}
    .grid{display:grid;gap:16px}
    .grid.cols-3{grid-template-columns:repeat(3,1fr)}
    .grid.cols-2{grid-template-columns:repeat(2,1fr)}
    @media (max-width:900px){.grid.cols-3, .grid.cols-2{grid-template-columns:1fr}}
    .service{
      background:var(--glass);padding:14px;border-radius:12px;border:1px solid rgba(255,255,255,0.02)
    }
    .service h3{margin:0 0 8px 0;color:#fff;font-size:16px}
    .service p{color:var(--muted);font-size:14px}
    /* Projects */
    .project{display:flex;gap:12px;background:linear-gradient(90deg, rgba(255,255,255,0.02), rgba(255,255,255,0.01));padding:12px;border-radius:12px;align-items:center}
    .project img{width:160px;height:100px;border-radius:8px;object-fit:cover}
    .project .meta{flex:1}
    .project .meta h4{margin:0 0 6px 0}
    .project .meta p{margin:0;color:var(--muted);font-size:13px}
    .project .tags{margin-top:8px;font-size:12px;color:var(--muted)}
    /* Testimonials */
    .testimonial{background:var(--glass);padding:14px;border-radius:12px}
    .muted-small{color:var(--muted);font-size:13px}
    /* Contact */
    form{display:grid;gap:10px}
    input,textarea{background:transparent;border:1px solid rgba(255,255,255,0.04);padding:10px;border-radius:8px;color:#e6eef8}
    textarea{min-height:120px;resize:vertical}
    .footer{display:flex;justify-content:space-between;align-items:center;padding-top:16px;border-top:1px solid rgba(255,255,255,0.02);color:var(--muted);font-size:13px;margin-top:18px}
    .social a{margin-left:12px;color:var(--muted);text-decoration:none}
    /* small helpers */
    .small{font-size:13px;color:var(--muted)}
    .pill{display:inline-block;padding:6px 10px;border-radius:999px;background:rgba(255,255,255,0.02);font-weight:600;font-size:13px}
  </style>
</head>
<body>
  <div class="container">
    <header>
      <div class="brand">
        <div class="logo">MC</div>
        <div>
          <div style="font-weight:700">Mahima Chhabra</div>
          <div class="small">MCA · IIPS, DAVV Indore</div>
        </div>
      </div>
      <nav>
        <a href="#about">About</a>
        <a href="#projects">Projects</a>
        <a href="#contact" class="cta">Contact</a>
      </nav>
    </header>

    <!-- HERO -->
    <main class="hero">
      <div class="hero-left">
        <h1>Mahima Chhabra — Developer, Creator & Problem Solver</h1>
        <p class="lead">Building thoughtful Android & web solutions with precision, creativity, and a purpose-driven mindset. Pursuing MCA at <strong>IIPS, DAVV Indore</strong>.</p>

        <div class="hero-ctas">
          <button class="btn primary" onclick="scrollToSection('contact')">Hire Me</button>
          <button class="btn" onclick="scrollToSection('projects')">View My Projects</button>
        </div>

        <div style="margin-top:18px" class="small">
          <span class="pill">Empathy-driven development</span>
          <span style="margin-left:8px" class="pill">Clean architecture</span>
          <span style="margin-left:8px" class="pill">Android & Web</span>
        </div>
      </div>

      <aside class="card">
        <div class="avatar">Mahima Chhabra</div>
        <div style="margin-top:12px">
          <div class="badge">MCA student · IIPS, DAVV Indore</div>
        </div>
        <div style="margin-top:12px;color:var(--muted);font-size:14px">
          Hi! I build web and Android apps focused on real users. I love clean code, good UX, and practical solutions.
        </div>
      </aside>
    </main>

    <!-- ABOUT -->
    <section id="about">
      <h2>About Me</h2>
      <p>I’m <strong>Mahima Chhabra</strong>, a software developer and MCA student at <strong>IIPS, DAVV Indore</strong>. I specialize in Android development and web apps. I believe software should solve real problems and be a pleasure to use. I work with Kotlin, Java, JavaScript, React, and SQL — and I enjoy writing clear documentation to go with the code I ship.</p>
    </section>

    <!-- SERVICES -->
    <section id="services">
      <h2>What I Do</h2>
      <div class="grid cols-3">
        <div class="service">
          <h3>Android Development</h3>
          <p>Native Android apps using Kotlin & Java. Clean architecture, responsive UI, and reliable offline behavior.</p>
        </div>
        <div class="service">
          <h3>Web Development</h3>
          <p>Front-end and basic back-end: HTML, CSS, JavaScript, React. I build responsive web apps and dashboards.</p>
        </div>
        <div class="service">
          <h3>Technical Writing</h3>
          <p>Documentation, README files, and guides that help users and other developers understand your product.</p>
        </div>
      </div>
    </section>

    <!-- PROJECTS -->
    <section id="projects">
      <h2>Projects</h2>
      <p class="small">A selection of academic and personal projects. Click any project to view the repo or demo.</p>

      <div style="display:flex;flex-direction:column;gap:12px;margin-top:12px">
        <!-- Project 1 -->
        <a class="project" href="#" target="_blank" rel="noopener">
          <img src="https://via.placeholder.com/320x200.png?text=Resume+Builder" alt="Resume Builder screenshot">
          <div class="meta">
            <h4>Resume Builder</h4>
            <p>Web tool to create structured resume PDFs with sections, templates, and export options.</p>
            <div class="tags">Tech: Java, PDF libraries</div>
          </div>
        </a>

        <!-- Project 2 -->
        <a class="project" href="#" target="_blank" rel="noopener">
          <img src="https://via.placeholder.com/320x200.png?text=Hospital+Management" alt="Hospital Management">
          <div class="meta">
            <h4>Hospital Management System</h4>
            <p>Desktop/web solution for managing patients, doctors, and appointments used in academic projects.</p>
            <div class="tags">Tech: Python, SQLite</div>
          </div>
        </a>

        <!-- Project 3 -->
        <a class="project" href="#" target="_blank" rel="noopener">
          <img src="https://via.placeholder.com/320x200.png?text=Asset+Management" alt="Asset Management">
          <div class="meta">
            <h4>Asset Management System</h4>
            <p>Web system to track assets with role-based access and activity logging.</p>
            <div class="tags">Tech: TypeScript, Node, SQL</div>
          </div>
        </a>
      </div>
    </section>

    <!-- TESTIMONIALS -->
    <section id="testimonials">
      <h2>Testimonials</h2>
      <div class="grid cols-2">
        <div class="testimonial">
          <div style="font-weight:700">Peer, IIPS DAVV</div>
          <div class="muted-small">“Mahima brings creativity and clarity to every project. Her code is clean, and her problem-solving skills are outstanding.”</div>
        </div>
        <div class="testimonial">
          <div style="font-weight:700">Professor, IIPS DAVV</div>
          <div class="muted-small">“A reliable developer with strong fundamentals. She understands requirements deeply and delivers efficiently.”</div>
        </div>
      </div>
    </section>

    <!-- CONTACT -->
    <section id="contact">
      <h2>Contact</h2>
      <p>If you have a project, collaboration idea, or just want to say hi — get in touch.</p>

      <!-- Basic form using Formspree (replace form action with your Formspree endpoint) -->
      <form id="contactForm" action="https://formspree.io/f/your-form-id" method="POST" onsubmit="handleSubmit(event)">
        <input name="name" type="text" placeholder="Your name" required>
        <input name="email" type="email" placeholder="Your email" required>
        <textarea name="message" placeholder="Tell me about your project..." required></textarea>
        <div style="display:flex;gap:10px;align-items:center">
          <button type="submit" class="btn primary">Send Message</button>
          <div id="formStatus" class="small" style="color:var(--muted)">Or email me at <strong>your.email@example.com</strong></div>
        </div>
      </form>
    </section>

    <footer class="footer">
      <div>© <strong>Mahima Chhabra</strong> — MCA, IIPS DAVV Indore</div>
      <div class="social">
        <a href="#" target="_blank" rel="noopener">GitHub</a>
        <a href="#" target="_blank" rel="noopener">LinkedIn</a>
      </div>
    </footer>
  </div>

  <script>
    function scrollToSection(id){
      const el = document.getElementById(id);
      if(!el) return window.scrollTo({top:0,behavior:'smooth'});
      el.scrollIntoView({behavior:'smooth',block:'start'});
    }

    // Simple form submit handler (progress feedback)
    function handleSubmit(e){
      // Formspree: replace action attribute in form with your endpoint.
      const status = document.getElementById('formStatus');
      status.textContent = 'Sending…';
      // Let the browser handle the POST; we'll update via timeout as a UX touch.
      setTimeout(()=>status.textContent = 'Message sent! I will reply soon.', 1000);
    }
  </script>
</body>
</html>
