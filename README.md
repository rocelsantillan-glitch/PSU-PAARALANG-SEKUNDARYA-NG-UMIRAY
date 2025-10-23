<!doctype html>
<html lang="en">
<head>
  <meta charset="utf-8">
  <meta name="viewport" content="width=device-width,initial-scale=1">
  <title>Paaralang Sekundarya ng Umiray</title>
  <meta name="description" content="Official website (prototype) of Paaralang Sekundarya ng Umiray — announcements, faculty, learners' corner, programs like ALL-EnMa.">
  <style>
    :root{
      --accent:#2f855a; /* green */
      --accent-dark:#276749;
      --muted:#6b7280;
      --bg:#ffffff;
      --card:#f7fafc;
      font-family:Inter, system-ui, -apple-system, 'Segoe UI', Roboto, 'Helvetica Neue', Arial;
    }
    *{box-sizing:border-box}
    body{margin:0;background:linear-gradient(180deg,#f7fafc 0%, #ffffff 100%);color:#0f172a}
    header{background:var(--accent);color:white;padding:28px 20px;display:flex;align-items:center;gap:18px}
    .logo{width:84px;height:84px;border-radius:12px;background:rgba(255,255,255,0.12);display:flex;align-items:center;justify-content:center;font-weight:700}
    .brand h1{margin:0;font-size:20px}
    .brand p{margin:2px 0 0 0;opacity:.95}
    nav{margin-left:auto}
    nav a{color:white;text-decoration:none;margin-left:18px;font-weight:600}
    .container{max-width:1100px;margin:28px auto;padding:0 18px}
    .hero{display:flex;gap:20px;align-items:center}
    .hero .left{flex:1}
    .hero h2{margin:0 0 8px 0;font-size:28px}
    .quick-links{display:flex;gap:10px;flex-wrap:wrap;margin-top:12px}
    .btn{background:var(--accent);color:white;padding:10px 14px;border-radius:8px;text-decoration:none;font-weight:600}
    .card{background:var(--card);padding:14px;border-radius:12px;box-shadow:0 6px 18px rgba(15,23,42,0.06)}
    .two-cols{display:grid;grid-template-columns:1fr 320px;gap:18px;margin-top:18px}
    h3{margin:0 0 8px 0}
    ul{padding-left:18px}
    .faculty-list{display:grid;grid-template-columns:1fr 1fr;gap:8px}
    .faculty-item{padding:8px;border-radius:8px;background:white;border:1px solid #edf2f7}
    .footer{margin-top:28px;padding:18px;text-align:center;color:var(--muted)}
    .navsticky{position:sticky;top:0;z-index:40}
    /* responsive */
    @media (max-width:880px){
      .two-cols{grid-template-columns:1fr}
      nav{display:none}
      .hero{flex-direction:column;align-items:flex-start}
    }
    /* gallery grid */
    .gallery-grid{display:grid;grid-template-columns:repeat(auto-fit,minmax(160px,1fr));gap:10px}
    .gallery-grid img{width:100%;height:120px;object-fit:cover;border-radius:8px}
    /* announcement list */
    .ann-list{list-style:none;padding:0;margin:0;display:flex;flex-direction:column;gap:10px}
    .ann-item{padding:10px;border-radius:8px;background:white;border:1px solid #e6eef0}
    .contact-grid{display:grid;grid-template-columns:1fr 1fr;gap:10px}
    .small{font-size:13px;color:var(--muted)}
    /* badge */
    .badge{display:inline-block;background:rgba(47,133,90,0.12);color:var(--accent);padding:6px 8px;border-radius:999px;font-weight:700}
    /* form styles */
    input,select,textarea{width:100%;padding:10px;border-radius:8px;border:1px solid #e6eef0}
    label{font-weight:600;font-size:14px}
  </style>
</head>
<body>
  <header class="navsticky">
    <div class="container" style="display:flex;align-items:center">
      <div class="logo">PSU</div>
      <div class="brand">
        <h1>Paaralang Sekundarya ng Umiray</h1>
        <p class="small">Honing Hearts, Shaping Minds</p>
      </div>
      <nav>
        <a href="#home">Home</a>
        <a href="#about">About</a>
        <a href="#faculty">Faculty</a>
        <a href="#learners">Learners' Corner</a>
        <a href="#announcements">Announcements</a>
        <a href="#gallery">Gallery</a>
        <a href="#contact">Contact</a>
      </nav>
    </div>
  </header>

  <main class="container" id="home">
    <section class="hero">
      <div class="left">
        <h2>Welcome to Paaralang Sekundarya ng Umiray</h2>
        <p class="small">Official prototype website. Find news, programs (including <strong>ALL-EnMa</strong>), faculty, schedules, and contact information.</p>

        <div class="quick-links" style="margin-top:14px">
          <a class="btn" href="#announcements">Latest Announcements</a>
          <a class="btn" href="#learners">Learners' Corner</a>
          <a class="btn" href="#contact" style="background:var(--accent-dark)">Contact Us</a>
        </div>

        <div style="margin-top:16px;">
          <div class="card small">
            <strong>Holiday Notice:</strong> No classes on November 30 (Bonifacio Day). <span class="small">(placeholder)</span>
          </div>
        </div>
      </div>
      <div style="width:360px">
        <div class="card">
          <h3>Quick Announcements</h3>
          <ul class="ann-list">
            <li class="ann-item"><strong>Oct 20, 2025:</strong> Brigada Eskwela kickoff meeting — 8:00 AM.</li>
            <li class="ann-item"><strong>Oct 15, 2025:</strong> ALL-EnMa remedial sessions start for Grades 7–10.</li>
            <li class="ann-item"><strong>Oct 5, 2025:</strong> Parent-Teacher conference schedule released.</li>
          </ul>
        </div>
      </div>
    </section>

    <section id="about" style="margin-top:26px">
      <div class="card">
        <h3>About Us</h3>
        <p><strong>Vision:</strong> A community of lifelong learners who are values-driven, innovative, and responsible citizens.</p>
        <p><strong>Mission:</strong> To provide inclusive quality basic education through excellent teaching, community partnerships, and programs that address literacy and numeracy gaps.</p>
        <p><strong>Core Values:</strong> Respect, Integrity, Excellence, Compassion.</p>

        <h4 style="margin-top:12px">History (short)</h4>
        <p class="small">Paaralang Sekundarya ng Umiray was established to serve the learning needs of the Umiray community. Over the years it has grown in both programs and facilities while continuing to strengthen community ties. (This is a placeholder paragraph — replace with your official school history.)</p>

        <h4 style="margin-top:12px">School Officials</h4>
        <ul>
          <li>Catherine A. Mendoza — Principal</li>
          <li>Eden M. Seda — Administrative Assistant</li>
          <li>Marren Ricafort — Administartive Officer</li>
        </ul>
      </div>
    </section>

    <section id="faculty" style="margin-top:18px">
      <h3>Faculty & Staff</h3>
      <div class="card">
        <div class="faculty-list">
          <div class="faculty-item"><strong>Angelie J. Aguilar</strong><div class="small">Mathematics/Junior High School Coordinator</div></div>
          <div class="faculty-item"><strong>Edfel Q. Fajardo</strong><div class="small">Science</div></div>
          <div class="faculty-item"><strong>Noel F. Llamazares</strong><div class="small">Mathematics</div></div>
          <div class="faculty-item"><strong>Rocel L. Santillan</strong><div class="small">English</div></div>
          <div class="faculty-item"><strong>Mhel O. Bayson</strong><div class="small">TLE</div></div>
          <div class="faculty-item"><strong>Realyn R. Azul</strong><div class="small">ICT / MAPEH</div></div>
          <div class="faculty-item"><strong>Rose B. Romantico</strong><div class="small">Science</div></div>
          <div class="faculty-item"><strong>Ruth P. Abiera</strong><div class="small">Science</div></div>
          <div class="faculty-item"><strong>Maria Emelyn R. Ritual</strong><div class="small">MAPEH</div></div>
	  <div class="faculty-item"><strong>Josephine C. Managmpo</strong><div class="small">TLE</div></div>
	  <div class="faculty-item"><strong>Ree-Ann P. Sol</strong><div class="small">AP</div></div>
	  <div class="faculty-item"><strong>Kenneth C. Llamazares</strong><div class="small">Mathematics/Senior High School Coordinator</div></div>
	  <div class="faculty-item"><strong>Glaiza D. Jacob</strong><div class="small">TLE</div></div>
	  <div class="faculty-item"><strong>Gigi May A. De Guia</strong><div class="small">MAPEH</div></div>
	  <div class="faculty-item"><strong>Honeylyn J. De Guia</strong><div class="small">Science</div></div>
	  <div class="faculty-item"><strong>Roanni C. Villarazo</strong><div class="small">Mathematics</div></div>
	  <div class="faculty-item"><strong>Eunniez Marriez C. Llamazares</strong><div class="small">TLE</div></div>
	  <div class="faculty-item"><strong>Mark Hardjie C. Razona</strong><div class="small">English</div></div>
	  <div class="faculty-item"><strong>Ryalyn R. Tiapon</strong><div class="small">AP</div></div>
        </div>
      </div>
    </section>

    <section id="learners" style="margin-top:18px">
      <h3>Students / Learners' Corner</h3>
      <div class="two-cols">
        <div>
          <div class="card">
            <h4>Class Schedules (sample)</h4>
            <p class="small">Download your class schedule from the school registrar or check this placeholder timetable.</p>
            <table style="width:100%;border-collapse:collapse;margin-top:8px">
              <tr><td style="padding:8px;border:1px solid #eef2f7">Grade 7</td><td style="padding:8px;border:1px solid #eef2f7">Mon–Fri 7:30 AM — 3:00 PM</td></tr>
              <tr><td style="padding:8px;border:1px solid #eef2f7">Grade 8</td><td style="padding:8px;border:1px solid #eef2f7">Mon–Fri 7:30 AM — 3:00 PM</td></tr>
            </table>

            <h4 style="margin-top:12px">Activities & Forms</h4>
            <ul>
              <li><a href="#" class="small">Field Trip Consent Form (download)</a></li>
              <li><a href="#" class="small">Learner Registration Form</a></li>
              <li><a href="#" class="small">ALL-EnMa Program Schedule</a></li>
            </ul>
          </div>

          <div class="card" style="margin-top:12px">
            <h4>Programs Featured</h4>
            <p class="small"><strong>ALL-EnMa</strong> — Aid for Learning Loss in English and Math (school-based remedial program). Includes small-group remediation, diagnostic assessments, and family engagement activities.</p>
            <p class="small"><strong>Brigada Eskwela</strong> — Community cleaning and repair drive.</p>
            <p class="small"><strong>Reading Program</strong> — Weekly guided reading sessions for Grades 7–10.</p>
          </div>
        </div>

        <aside>
          <div class="card">
            <h4>Student Services</h4>
            <p class="small">Guidance counseling, remedial classes, scholarship assistance, and school feeding program (if applicable).</p>
            <h4 style="margin-top:10px">Useful Links</h4>
            <ul class="small">
              <li><a href="#">DepEd Region Portal</a></li>
              <li><a href="#">School Forms</a></li>
              <li><a href="#">Parent Portal (coming soon)</a></li>
            </ul>
          </div>
        </aside>
      </div>
    </section>

    <section id="announcements" style="margin-top:18px">
      <h3>Announcements & News</h3>
      <div class="card">
        <ul class="ann-list">
          <li class="ann-item"><strong>Nov 5, 2025 — Inter-school Quiz Bee</strong><div class="small">Selected representatives will compete. See adviser for details.</div></li>
          <li class="ann-item"><strong>Oct 28, 2025 — Parent-Teacher Meeting</strong><div class="small">Parents are requested to attend at 1:00 PM in the auditorium.</div></li>
          <li class="ann-item"><strong>Oct 10, 2025 — Enrollment Opens</strong><div class="small">Online and on-campus enrollment options available.</div></li>
        </ul>
      </div>
    </section>

    <section id="gallery" style="margin-top:18px">
      <h3>Gallery</h3>
      <div class="card">
        <div class="gallery-grid">
          <img src="https://images.unsplash.com/photo-1529070538774-1843cb3265df?auto=format&fit=crop&w=800&q=60" alt="school event">
          <img src="https://images.unsplash.com/photo-1503676260728-1c00da094a0b?auto=format&fit=crop&w=800&q=60" alt="students reading">
          <img src="https://images.unsplash.com/photo-1496307042754-b4aa456c4a2d?auto=format&fit=crop&w=800&q=60" alt="classroom">
          <img src="https://images.unsplash.com/photo-1509062522246-3755977927d7?auto=format&fit=crop&w=800&q=60" alt="assembly">
        </div>
        <p class="small" style="margin-top:10px">Tip: Replace these sample photos with your school's event photos. Use the admin interface (or replace <code>&lt;img src=&quot;...&quot;&gt;</code> URLs) when you host the site.</p>
      </div>
    </section>

    <section id="contact" style="margin-top:18px">
      <h3>Contact Us</h3>
      <div class="card contact-grid">
        <div>
          <p><strong>Address:</strong> Barangay Umiray, Municipality (placeholder), Province (placeholder)</p>
          <p><strong>Phone:</strong> (02) 1234-5678 | <strong>Email:</strong> info@umirayhigh.edu.ph</p>
          <p class="small">Office hours: Mon–Fri 8:00 AM — 4:00 PM</p>

          <h4 style="margin-top:8px">Map</h4>
          <div style="background:#eef2f7;padding:8px;border-radius:8px">[Embedded map placeholder — replace with Google Maps iframe when you have the coordinates]</div>
        </div>
        <div>
          <form onsubmit="event.preventDefault();alert('This is a prototype. Replace with real form handler.');">
            <label for="name">Name</label>
            <input id="name" placeholder="Your name">
            <label for="email" style="margin-top:8px">Email</label>
            <input id="email" placeholder="you@example.com">
            <label for="message" style="margin-top:8px">Message</label>
            <textarea id="message" rows="4" placeholder="How can we help?"></textarea>
            <div style="margin-top:8px"><button class="btn" type="submit">Send Message</button></div>
          </form>
        </div>
      </div>
    </section>

    <section id="extras" style="margin-top:18px">
      <h3>Optional Pages / Extras</h3>
      <div class="card">
        <h4>Enrollment</h4>
        <p class="small">Enrollment checklist: Birth certificate, Report Card, Parent ID, Completed Form 137 (for transferees). Online enrollment form (placeholder).</p>
        <h4 style="margin-top:8px">Alumni</h4>
        <p class="small">Alumni directory and donation/engagement page (coming soon).</p>
        <h4 style="margin-top:8px">ALL-EnMa Program</h4>
        <p class="small">Short description: Aid for Learning Loss in English and Math — targeted remedial classes, diagnostic pre-/post-tests, volunteer tutors, and parent engagement strategies.</p>
      </div>
    </section>

    <div class="footer">
      <div class="small">© Paaralang Sekundarya ng Umiray — Prototype website. Replace placeholder content with your official texts, photos, and contact details.</div>
    </div>
  </main>

  <script>
    // Simple smooth scroll
    document.querySelectorAll('a[href^="#"]').forEach(a=>{
      a.addEventListener('click',e=>{
        e.preventDefault();
        const target=document.querySelector(a.getAttribute('href'));
        if(target) target.scrollIntoView({behavior:'smooth',block:'start'});
      })
    })
  </script>
</body>
</html>
