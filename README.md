<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0"/>
  <title>BUTICO XTUDIOX — Digital Advertising Experts</title>
  <meta name="description" content="Data-driven Google Ads, social media, programmatic & creative design. Book your free consultation.">

  <!-- 🔥 REPLACE YOUR_PIXEL_ID BELOW WITH YOUR REAL META PIXEL ID -->
  <script>
    !function(f,b,e,v,n,t,s)
    {if(f.fbq)return;n=f.fbq=function(){n.callMethod?
    n.callMethod.apply(n,arguments):n.queue.push(arguments)};
    if(!f._fbq)f._fbq=n;n.push=n;n.loaded=!0;n.version='2.0';
    n.queue=[];t=b.createElement(e);t.async=!0;
    t.src=v;s=b.getElementsByTagName(e)[0];
    s.parentNode.insertBefore(t,s)}(window, document,'script',
    'https://connect.facebook.net/en_US/fbevents.js');
    fbq('init', 'YOUR_PIXEL_ID');
    fbq('track', 'PageView');
  </script>
  <noscript>
    <img height="1" width="1" style="display:none"
    src="https://www.facebook.com/tr?id=YOUR_PIXEL_ID&ev=PageView&noscript=1"/>
  </noscript>

  <style>
    @import url('https://fonts.googleapis.com/css2?family=Inter:wght@300;400;500;600;700;800&display=swap');

    * {
      margin: 0;
      padding: 0;
      box-sizing: border-box;
    }

    :root {
      --black: #000000;
      --indigo: #4F46E5;
      --indigo-dark: #4338CA;
      --gold: #D4AF37;
      --gold-light: #E6C25D;
      --off-white: #FAFAFA;
      --light-bg: #F8F9FF;
    }

    body {
      font-family: 'Inter', sans-serif;
      color: var(--black);
      background-color: #fff;
      overflow-x: hidden;
    }

    a { text-decoration: none; color: inherit; }

    .container {
      width: min(90%, 1200px);
      margin-inline: auto;
    }

    section {
      padding-block: 100px;
    }

    .section-title {
      font-size: clamp(2rem, 5vw, 3rem);
      font-weight: 800;
      text-align: center;
      margin-bottom: 1.5rem;
      background: linear-gradient(90deg, var(--black) 0%, var(--indigo) 100%);
      -webkit-background-clip: text;
      background-clip: text;
      color: transparent;
    }

    .section-subtitle {
      text-align: center;
      font-size: 1.25rem;
      color: #555;
      max-width: 650px;
      margin: 0 auto 4rem;
      line-height: 1.6;
    }

    .btn {
      display: inline-block;
      padding: 14px 36px;
      border-radius: 50px;
      font-weight: 700;
      font-size: 1.05rem;
      text-align: center;
      transition: all 0.3s ease;
      box-shadow: 0 4px 20px rgba(79, 70, 229, 0.25);
    }

    .btn-primary {
      background: var(--indigo);
      color: white;
    }

    .btn-primary:hover {
      background: var(--indigo-dark);
      transform: translateY(-3px);
      box-shadow: 0 6px 25px rgba(79, 70, 229, 0.4);
    }

    .btn-gold {
      background: var(--gold);
      color: var(--black);
      box-shadow: 0 4px 15px rgba(212, 175, 55, 0.3);
    }

    .btn-gold:hover {
      background: var(--gold-light);
      transform: translateY(-3px);
      box-shadow: 0 6px 20px rgba(212, 175, 55, 0.4);
    }

    header {
      position: fixed;
      top: 0;
      width: 100%;
      padding: 20px 5%;
      background: transparent;
      z-index: 100;
      display: flex;
      justify-content: space-between;
      align-items: center;
    }

    .logo {
      font-size: 1.9rem;
      font-weight: 800;
      color: white;
      letter-spacing: -0.5px;
    }

    .logo span {
      color: var(--gold);
    }

    .hero-section {
      width: 100%;
      height: 100vh;
      position: relative;
      display: flex;
      align-items: center;
      justify-content: center;
      color: white;
      background: linear-gradient(135deg, #000000, #4F46E5);
      overflow: hidden;
    }

    #particles-js {
      position: absolute;
      width: 100%;
      height: 100%;
      top: 0;
      left: 0;
      z-index: 1;
    }

    .hero-text {
      position: relative;
      text-align: center;
      backdrop-filter: blur(12px);
      -webkit-backdrop-filter: blur(12px);
      background: rgba(255, 255, 255, 0.08);
      padding: 2.5rem 3rem;
      border-radius: 24px;
      max-width: 700px;
      z-index: 3;
      box-shadow: 0 10px 30px rgba(0, 0, 0, 0.2);
      border: 1px solid rgba(255, 255, 255, 0.12);
    }

    .hero-text h1 {
      font-size: clamp(2.6rem, 6vw, 4rem);
      font-weight: 800;
      margin-bottom: 1.2rem;
      line-height: 1.2;
      text-shadow: 0 2px 6px rgba(0,0,0,0.2);
    }

    .hero-text p {
      font-size: 1.25rem;
      margin-bottom: 2rem;
      opacity: 0.95;
      max-width: 600px;
      margin-left: auto;
      margin-right: auto;
    }

    .services-grid {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(280px, 1fr));
      gap: 30px;
    }

    .service-card {
      background: white;
      padding: 32px 24px;
      border-radius: 20px;
      text-align: center;
      box-shadow: 0 10px 30px rgba(0,0,0,0.04);
      transition: all 0.4s ease;
    }

    .service-card:hover {
      transform: translateY(-10px);
      box-shadow: 0 15px 40px rgba(79, 70, 229, 0.15);
    }

    .service-card h3 {
      font-size: 1.4rem;
      margin: 1.2rem 0 1rem;
      color: var(--black);
    }

    .service-card p {
      color: #555;
      font-size: 1.05rem;
    }

    .case-studies {
      background: var(--off-white);
    }

    .case-item {
      background: white;
      border-radius: 18px;
      padding: 30px;
      margin-bottom: 24px;
      box-shadow: 0 5px 20px rgba(0,0,0,0.03);
    }

    .testimonials-grid {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(300px, 1fr));
      gap: 30px;
    }

    .testimonial {
      background: white;
      padding: 32px;
      border-radius: 20px;
      box-shadow: 0 8px 25px rgba(0,0,0,0.05);
      position: relative;
    }

    .testimonial::before {
      content: '"';
      position: absolute;
      top: 20px;
      left: 20px;
      font-size: 5rem;
      font-family: Georgia, serif;
      color: var(--gold);
      opacity: 0.15;
    }

    .contact {
      background: var(--black);
      color: white;
    }

    .contact .section-title,
    .contact .section-subtitle {
      color: white;
    }

    .contact .section-title {
      background: linear-gradient(90deg, white 0%, var(--gold) 100%);
      -webkit-background-clip: text;
      background-clip: text;
      color: transparent;
    }

    .contact-form {
      max-width: 650px;
      margin: 0 auto;
    }

    .form-group {
      margin-bottom: 22px;
    }

    .form-group input,
    .form-group textarea {
      width: 100%;
      padding: 16px;
      border-radius: 12px;
      border: 1px solid #333;
      background: #111;
      color: white;
      font-size: 1.05rem;
      font-family: 'Inter', sans-serif;
    }

    .form-group textarea {
      min-height: 160px;
      resize: vertical;
    }

    footer {
      background: #0a0a0a;
      color: #aaa;
      text-align: center;
      padding: 40px 0 30px;
      font-size: 1rem;
    }

    @media (max-width: 768px) {
      header { padding: 20px 5%; }
      .hero-text { padding: 1.8rem 1.5rem; }
      #particles-js { display: none; }
      section { padding-block: 70px; }
    }
  </style>
</head>
<body>

  <header>
    <div class="logo">BUTICO <span>XTUDIOX</span></div>
    <a href="#contact" class="btn btn-gold">Book Consultation</a>
  </header>

  <section class="hero-section">
    <div id="particles-js"></div>
    <div class="hero-text">
      <h1>First you learn.<br>Then you remove the ‘L’.</h1>
      <p>We turn data into profit through precision digital advertising.</p>
      <a href="#contact" class="btn btn-gold">Get Your Free Ad Audit</a>
    </div>
  </section>

  <section id="services">
    <div class="container">
      <h2 class="section-title">Our Services</h2>
      <p class="section-subtitle">End-to-end digital advertising solutions for businesses of all sizes.</p>
      <div class="services-grid">
        <div class="service-card">
          <h3>Google Ads</h3>
          <p>High-converting search, display, and YouTube campaigns powered by AI-driven optimization.</p>
        </div>
        <div class="service-card">
          <h3>Social Media Ads</h3>
          <p>Meta, TikTok, LinkedIn, and X campaigns tailored to your audience and goals.</p>
        </div>
        <div class="service-card">
          <h3>Programmatic Advertising</h3>
          <p>Real-time, data-driven ad buying across premium publishers and platforms.</p>
        </div>
        <div class="service-card">
          <h3>Analytics & Tracking</h3>
          <p>Granular insights, attribution modeling, and performance dashboards.</p>
        </div>
        <div class="service-card">
          <h3>Creative Design</h3>
          <p>Scroll-stopping visuals, video ads, and ad copy that converts.</p>
        </div>
        <div class="service-card">
          <h3>Ad Packages</h3>
          <p>Pre-built performance bundles for e-commerce, lead gen, and brand awareness.</p>
        </div>
      </div>
    </div>
  </section>

  <section id="cases" class="case-studies">
    <div class="container">
      <h2 class="section-title">Case Studies</h2>
      <p class="section-subtitle">Real results. Real clients.</p>
      <div class="case-item">
        <h3>E-commerce Brand — ROAS 5.2x in 90 Days</h3>
        <p>Launched automated Google & Meta campaigns with dynamic creative, reducing CPA by 38%.</p>
      </div>
      <div class="case-item">
        <h3>B2B SaaS — 217 Qualified Leads/Month</h3>
        <p>LinkedIn + programmatic combo filled sales pipeline with high-intent decision-makers.</p>
      </div>
      <div class="case-item">
        <h3>Local Service — 300% More Booking Calls</h3>
        <p>Hyperlocal Google Ads + call tracking drove measurable offline conversions.</p>
      </div>
    </div>
  </section>

  <section id="testimonials">
    <div class="container">
      <h2 class="section-title">Trusted By Founders & Marketers</h2>
      <div class="testimonials-grid">
        <div class="testimonial">
          <p>BUTICO XTUDIOX tripled our ad efficiency in 60 days. Their creative team is unmatched.</p>
          <strong>— Maya R., E-commerce CEO</strong>
        </div>
        <div class="testimonial">
          <p>Finally, an agency that speaks data AND creativity. Worth every penny.</p>
          <strong>— David T., Growth Director</strong>
        </div>
        <div class="testimonial">
          <p>They booked our calendar solid with qualified demos. No fluff, just results.</p>
          <strong>— Jordan L., SaaS Founder</strong>
        </div>
      </div>
    </div>
  </section>

  <section id="contact" class="contact">
    <div class="container">
      <h2 class="section-title">Ready to Scale?</h2>
      <p class="section-subtitle">Book a free 30-minute consultation or request a custom ad package.</p>
      <div class="contact-form">
        <form id="leadForm">
          <div class="form-group">
            <input type="text" placeholder="Your Name" required>
          </div>
          <div class="form-group">
            <input type="email" placeholder="Your Email" required>
          </div>
          <div class="form-group">
            <input type="text" placeholder="Company / Website">
          </div>
          <div class="form-group">
            <textarea placeholder="Tell us your goals..."></textarea>
          </div>
          <button type="submit" class="btn btn-gold">Send & Book Call</button>
        </form>
        <p style="margin-top:24px; font-size:1.05rem;">
          Prefer to book directly? 
          <a href="https://calendly.com/yourname" target="_blank" style="color:#D4AF37; text-decoration:underline;">
            Schedule on Calendly
          </a>
        </p>
      </div>
    </div>
  </section>

  <footer>
    <div class="container">
      <p>&copy; 2025 BUTICO XTUDIOX. All rights reserved.</p>
      <p>First you learn. Then you remove the ‘L’.</p>
    </div>
  </footer>

  <!-- Scripts -->
  <script src="https://cdn.jsdelivr.net/npm/tsparticles@2.12.0/tsparticles.bundle.min.js"></script>
  <script src="https://cdnjs.cloudflare.com/ajax/libs/gsap/3.12.5/gsap.min.js"></script>
  <script src="https://cdnjs.cloudflare.com/ajax/libs/gsap/3.12.5/ScrollTrigger.min.js"></script>
  <script>
    document.addEventListener('DOMContentLoaded', () => {
      if (window.innerWidth > 768) {
        tsParticles.load("particles-js", {
          fpsLimit: 60,
          particles: {
            number: { value: 40, density: { enable: true, area: 800 } },
            color: { value: ["#D4AF37", "#4F46E5", "#FFFFFF"] },
            opacity: { value: { min: 0.1, max: 0.4 } },
            size: { value: { min: 1, max: 4 } },
            move: { enable: true, speed: 0.8, random: true },
            links: { enable: true, distance: 120, color: "#4F46E5", opacity: 0.12, width: 0.6 }
          },
          interactivity: {
            detectsOn: "canvas",
            events: { onHover: { enable: true, mode: "repulse" } }
          }
        });
      }

      const hero = document.querySelector('.hero-section');
      gsap.to(hero, {
        background: "linear-gradient(160deg, #000000, #4F46E5)",
        scrollTrigger: { trigger: hero, start: "top top", end: "+=300", scrub: 1 }
      });

      gsap.from(".hero-text h1", { opacity: 0, y: 30, duration: 1.2 });
      gsap.from(".hero-text p, .hero-text .btn", { opacity: 0, y: 20, duration: 1, delay: 0.3, stagger: 0.15 });

      gsap.utils.toArray(".service-card").forEach((card, i) => {
        gsap.from(card, {
          scrollTrigger: { trigger: ".services-grid", start: "top 85%" },
          opacity: 0, y: 30, duration: 0.6, delay: i * 0.1
        });
      });

      const animate = (selector, delay = 0) => {
        gsap.utils.toArray(selector).forEach(el => {
          gsap.from(el, {
            scrollTrigger: { trigger: el, start: "top 90%" },
            opacity: 0, y: 40, duration: 0.8, delay
          });
        });
      };
      animate(".case-item", 0.2);
      animate(".testimonial", 0.1);
      animate(".contact-form", 0.3);

      document.getElementById('leadForm')?.addEventListener('submit', function(e) {
        e.preventDefault();
        if (typeof fbq !== 'undefined') fbq('track', 'Lead');
        alert('Thank you! We’ll contact you shortly.');
      });
    });
  </script>
</body>
</html>

  href="https://calendly.com/yourname"

  
