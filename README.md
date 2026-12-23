# Smithfiledcoins-<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Smithfield Coins Company | SA Coins & Certificates</title>
<meta name="description" content="Smithfield Coins Company — South African coin dealer in Bloemfontein. Coin certificates, collectible coins, and precious metals. Certificate fee: ZAR 1,650.">
<link href="https://fonts.googleapis.com/css2?family=Playfair+Display:wght@700;900&family=Inter:wght@400;500;600;700&display=swap" rel="stylesheet">
<style>
  :root{
    --gold:#c9a227;
    --gold-light:#e8c547;
    --dark:#0f1a14;
    --dark-2:#16241c;
    --green:#1e3a2a;
    --cream:#f7f4ec;
    --text:#1a1a1a;
    --muted:#6b7280;
  }
  *{margin:0;padding:0;box-sizing:border-box;}
  html{scroll-behavior:smooth;}
  body{font-family:'Inter',sans-serif;color:var(--text);background:var(--cream);line-height:1.6;}

  /* ---------- HEADER ---------- */
  header{
    position:sticky;top:0;z-index:1000;
    background:rgba(15,26,20,.96);
    backdrop-filter:blur(8px);
    border-bottom:1px solid rgba(201,162,39,.35);
  }
  .nav{
    max-width:1200px;margin:0 auto;padding:14px 24px;
    display:flex;align-items:center;justify-content:space-between;
  }
  .logo{display:flex;align-items:center;gap:10px;text-decoration:none;}
  .logo-coin{
    width:40px;height:40px;border-radius:50%;
    background:radial-gradient(circle at 30% 30%,var(--gold-light),var(--gold) 60%,#8a6d14);
    display:flex;align-items:center;justify-content:center;
    font-family:'Playfair Display',serif;font-weight:900;color:var(--dark);
    font-size:18px;box-shadow:0 0 0 2px rgba(201,162,39,.4);
  }
  .logo-text{font-family:'Playfair Display',serif;color:#fff;font-size:1.15rem;font-weight:700;letter-spacing:.5px;}
  .logo-text span{color:var(--gold-light);}
  nav ul{list-style:none;display:flex;gap:28px;}
  nav a{color:#e5e7eb;text-decoration:none;font-size:.93rem;font-weight:500;transition:color .2s;}
  nav a:hover{color:var(--gold-light);}
  .nav-cta{
    background:var(--gold);color:var(--dark)!important;
    padding:9px 18px;border-radius:8px;font-weight:700!important;
    transition:background .2s,transform .2s;
  }
  .nav-cta:hover{background:var(--gold-light);transform:translateY(-1px);}
  .burger{display:none;background:none;border:none;cursor:pointer;flex-direction:column;gap:5px;}
  .burger span{width:26px;height:2.5px;background:var(--gold-light);border-radius:2px;}

  /* ---------- HERO ---------- */
  .hero{
    background:
      radial-gradient(ellipse at 20% 0%,rgba(201,162,39,.18),transparent 55%),
      radial-gradient(ellipse at 80% 100%,rgba(30,58,42,.9),transparent 60%),
      var(--dark);
    color:#fff;padding:90px 24px 80px;position:relative;overflow:hidden;
  }
  .hero::after{
    content:"";position:absolute;inset:0;
    background-image:radial-gradient(rgba(201,162,39,.08) 1px,transparent 1px);
    background-size:26px 26px;pointer-events:none;
  }
  .hero-inner{max-width:1200px;margin:0 auto;display:grid;grid-template-columns:1.15fr .85fr;gap:56px;align-items:center;position:relative;z-index:1;}
  .badge{
    display:inline-flex;align-items:center;gap:8px;
    background:rgba(201,162,39,.15);border:1px solid rgba(201,162,39,.45);
    color:var(--gold-light);font-size:.8rem;font-weight:600;
    padding:7px 14px;border-radius:999px;margin-bottom:22px;letter-spacing:.4px;
  }
  .hero h1{
    font-family:'Playfair Display',serif;font-size:clamp(2.2rem,4.6vw,3.6rem);
    line-height:1.12;font-weight:900;margin-bottom:20px;
  }
  .hero h1 em{color:var(--gold-light);font-style:normal;}
  .hero p{color:#d1d5db;font-size:1.06rem;max-width:540px;margin-bottom:32px;}
  .hero-btns{display:flex;gap:14px;flex-wrap:wrap;}
  .btn{
    display:inline-flex;align-items:center;gap:9px;
    padding:13px 26px;border-radius:10px;font-weight:700;font-size:.95rem;
    text-decoration:none;transition:transform .2s,box-shadow .2s,background .2s;
    cursor:pointer;border:none;
  }
  .btn-gold{background:var(--gold);color:var(--dark);box-shadow:0 8px 24px rgba(201,162,39,.35);}
  .btn-gold:hover{background:var(--gold-light);transform:translateY(-2px);}
  .btn-outline{background:transparent;color:#fff;border:1.5px solid rgba(255,255,255,.35);}
  .btn-outline:hover{border-color:var(--gold-light);color:var(--gold-light);transform:translateY(-2px);}

  .hero-visual{position:relative;height:340px;}
  .coin-big{
    position:absolute;top:50%;left:50%;transform:translate(-50%,-50%);
    width:250px;height:250px;border-radius:50%;
    background:radial-gradient(circle at 32% 28%,#f3dd8a,var(--gold) 55%,#7a5f10);
    display:flex;align-items:center;justify-content:center;
    box-shadow:0 0 0 8px rgba(201,162,39,.15),0 0 0 18px rgba(201,162,39,.07),0 30px 60px rgba(0,0,0,.5);
    animation:float 5s ease-in-out infinite;
  }
  .coin-big span{font-family:'Playfair Display',serif;font-size:4.4rem;font-weight:900;color:#5c470b;text-shadow:0 2px 0 rgba(255,255,255,.35);}
  @keyframes float{0%,100%{transform:translate(-50%,-50%) rotate(-4deg);}50%{transform:translate(-50%,-56%) rotate(4deg);}}
  .coin-sm{
    position:absolute;border-radius:50%;
    background:radial-gradient(circle at 35% 30%,#f3dd8a,var(--gold) 60%,#7a5f10);
    box-shadow:0 10px 26px rgba(0,0,0,.45);
  }
  .coin-sm.one{width:76px;height:76px;top:14px;right:22px;animation:float2 6s ease-in-out infinite;}
  .coin-sm.two{width:58px;height:58px;bottom:18px;left:8px;animation:float2 7s ease-in-out infinite reverse;}
  @keyframes float2{0%,100%{transform:translateY(0);}50%{transform:translateY(-14px);}}

  /* ---------- STATS ---------- */
  .stats{background:var(--green);color:#fff;padding:36px 24px;}
  .stats-inner{max-width:1200px;margin:0 auto;display:grid;grid-template-columns:repeat(4,1fr);gap:24px;text-align:center;}
  .stat h3{font-family:'Playfair Display',serif;font-size:2rem;color:var(--gold-light);}
  .stat p{font-size:.85rem;color:#cbd5e1;letter-spacing:.3px;}

  /* ---------- SECTIONS ---------- */
  section{padding:80px 24px;}
  .container{max-width:1200px;margin:0 auto;}
  .section-head{text-align:center;max-width:640px;margin:0 auto 48px;}
  .eyebrow{color:var(--gold);font-weight:700;font-size:.8rem;letter-spacing:2px;text-transform:uppercase;margin-bottom:10px;display:block;}
  .section-head h2{font-family:'Playfair Display',serif;font-size:clamp(1.8rem,3.4vw,2.5rem);color:var(--dark);margin-bottom:12px;}
  .section-head p{color:var(--muted);}

  /* ---------- SERVICES ---------- */
  .services{background:#fff;}
  .grid-3{display:grid;grid-template-columns:repeat(3,1fr);gap:24px;}
  .card{
    background:var(--cream);border:1px solid #e7e0cf;border-radius:16px;
    padding:32px 28px;transition:transform .25s,box-shadow .25s,border-color .25s;
  }
  .card:hover{transform:translateY(-6px);box-shadow:0 20px 44px rgba(15,26,20,.12);border-color:var(--gold);}
  .card-icon{
    width:52px;height:52px;border-radius:12px;
    background:linear-gradient(135deg,var(--gold-light),var(--gold));
    display:flex;align-items:center;justify-content:center;margin-bottom:18px;
    font-size:1.4rem;
  }
  .card h3{font-family:'Playfair Display',serif;font-size:1.25rem;margin-bottom:10px;color:var(--dark);}
  .card p{color:var(--muted);font-size:.94rem;}

  /* ---------- CERTIFICATE FEE ---------- */
  .fee{background:var(--dark);color:#fff;position:relative;overflow:hidden;}
  .fee::before{
    content:"";position:absolute;top:-120px;right:-120px;width:380px;height:380px;border-radius:50%;
    background:radial-gradient(circle,rgba(201,162,39,.22),transparent 70%);
  }
  .fee-inner{display:grid;grid-template-columns:1fr 1fr;gap:56px;align-items:center;position:relative;z-index:1;}
  .fee h2{font-family:'Playfair Display',serif;font-size:clamp(1.8rem,3.4vw,2.4rem);margin-bottom:16px;}
  .fee p{color:#cbd5e1;margin-bottom:14px;}
  .fee-list{list-style:none;margin-top:20px;}
  .fee-list li{display:flex;gap:10px;align-items:flex-start;margin-bottom:12px;color:#d1d5db;font-size:.95rem;}
  .fee-list li::before{content:"✓";color:var(--gold-light);font-weight:700;}
  .price-card{
    background:linear-gradient(160deg,#1c2e22,#122018);
    border:1.5px solid rgba(201,162,39,.5);border-radius:20px;
    padding:40px 34px;text-align:center;
    box-shadow:0 30px 60px rgba(0,0,0,.45);
  }
  .price-card .label{color:var(--gold-light);font-weight:700;letter-spacing:1.5px;font-size:.78rem;text-transform:uppercase;}
  .price-card .price{font-family:'Playfair Display',serif;font-size:3.2rem;font-weight:900;color:#fff;margin:10px 0 2px;}
  .price-card .price small{font-size:1.1rem;color:var(--gold-light);font-weight:700;margin-right:6px;}
  .price-card .note{color:#9ca3af;font-size:.85rem;margin-bottom:26px;}
  .price-card .btn{width:100%;justify-content:center;}

  /* ---------- ABOUT / ADDRESS ---------- */
  .about{background:#fff;}
  .about-inner{display:grid;grid-template-columns:1fr 1fr;gap:56px;align-items:center;}
  .about h2{font-family:'Playfair Display',serif;font-size:clamp(1.8rem,3.4vw,2.4rem);color:var(--dark);margin-bottom:16px;}
  .about p{color:var(--muted);margin-bottom:16px;}
  .address-box{
    background:var(--cream);border-left:4px solid var(--gold);
    border-radius:0 14px 14px 0;padding:24px 26px;margin-top:24px;
  }
  .address-box .tag{font-size:.75rem;font-weight:700;letter-spacing:1.5px;text-transform:uppercase;color:var(--gold);margin-bottom:8px;display:block;}
  .address-box address{font-style:normal;color:var(--dark);font-weight:600;line-height:1.7;}
  .map-embed{
    border-radius:16px;overflow:hidden;border:1px solid #e7e0cf;
    box-shadow:0 18px 40px rgba(15,26,20,.12);height:360px;
  }
  .map-embed iframe{width:100%;height:100%;border:0;}

  /* ---------- WHY US ---------- */
  .why{background:var(--cream);}
  .grid-4{display:grid;grid-template-columns:repeat(4,1fr);gap:22px;}
  .why-item{background:#fff;border-radius:14px;padding:28px 22px;border:1px solid #e7e0cf;text-align:center;transition:transform .25s,box-shadow .25s;}
  .why-item:hover{transform:translateY(-5px);box-shadow:0 16px 36px rgba(15,26,20,.1);}
  .why-item .num{font-family:'Playfair Display',serif;font-size:2rem;color:var(--gold);font-weight:900;}
  .why-item h4{margin:8px 0 6px;font-size:1rem;color:var(--dark);}
  .why-item p{font-size:.86rem;color:var(--muted);}

  /* ---------- FOOTER ---------- */
  footer{background:var(--dark);color:#cbd5e1;padding:56px 24px 28px;}
  .footer-inner{max-width:1200px;margin:0 auto;display:grid;grid-template-columns:1.4fr 1fr 1fr;gap:40px;padding-bottom:36px;border-bottom:1px solid rgba(255,255,255,.1);}
  footer h4{color:#fff;font-family:'Playfair Display',serif;font-size:1.05rem;margin-bottom:16px;}
  footer p,footer li{font-size:.9rem;color:#9ca3af;margin-bottom:8px;}
  footer ul{list-style:none;}
  footer a{color:#9ca3af;text-decoration:none;transition:color .2s;}
  footer a:hover{color:var(--gold-light);}
  .footer-bottom{max-width:1200px;margin:22px auto 0;display:flex;justify-content:space-between;flex-wrap:wrap;gap:10px;font-size:.82rem;color:#6b7280;}

  /* ---------- WHATSAPP FLOAT ---------- */
  .wa-float{
    position:fixed;bottom:24px;right:24px;z-index:2000;
    display:flex;align-items:center;gap:10px;
    background:#25D366;color:#fff;text-decoration:none;
    padding:13px 20px 13px 15px;border-radius:999px;
    font-weight:700;font-size:.92rem;
    box-shadow:0 12px 30px rgba(37,211,102,.45);
    transition:transform .2s,box-shadow .2s;
    animation:pulse 2.4s infinite;
  }
  .wa-float:hover{transform:translateY(-3px) scale(1.03);box-shadow:0 16px 38px rgba(37,211,102,.6);}
  .wa-float svg{width:26px;height:26px;flex-shrink:0;}
  @keyframes pulse{
    0%{box-shadow:0 12px 30px rgba(37,211,102,.45),0 0 0 0 rgba(37,211,102,.5);}
    70%{box-shadow:0 12px 30px rgba(37,211,102,.45),0 0 0 16px rgba(37,211,102,0);}
    100%{box-shadow:0 12px 30px rgba(37,211,102,.45),0 0 0 0 rgba(37,211,102,0);}
  }

  /* ---------- RESPONSIVE ---------- */
  @media(max-width:960px){
    .hero-inner,.fee-inner,.about-inner{grid-template-columns:1fr;gap:40px;}
    .hero-visual{height:300px;order:-1;}
    .grid-3,.grid-4{grid-template-columns:1fr 1fr;}
    .stats-inner{grid-template-columns:1fr 1fr;gap:28px;}
    .footer-inner{grid-template-columns:1fr 1fr;}
  }
  @media(max-width:640px){
    nav ul{
      display:none;position:absolute;top:100%;left:0;right:0;
      background:var(--dark);flex-direction:column;gap:0;
      padding:12px 24px 20px;border-bottom:1px solid rgba(201,162,39,.35);
    }
    nav ul.open{display:flex;}
    nav ul li{padding:10px 0;border-bottom:1px solid rgba(255,255,255,.07);}
    .burger{display:flex;}
    .grid-3,.grid-4,.footer-inner{grid-template-columns:1fr;}
    .stats-inner{grid-template-columns:1fr 1fr;}
    .wa-float span{display:none;}
    .wa-float{padding:14px;border-radius:50%;}
    .hero{padding:56px 20px 60px;}
    section{padding:56px 20px;}
  }
</style>
</head>
<body>

<!-- ================= HEADER ================= -->
<header>
  <div class="nav">
    <a href="#home" class="logo">
      <div class="logo-coin">S</div>
      <div class="logo-text">Smithfield <span>Coins</span></div>
    </a>
    <nav>
      <ul id="navList">
        <li><a href="#home">Home</a></li>
        <li><a href="#services">Services</a></li>
        <li><a href="#certificate">Certificate Fee</a></li>
        <li><a href="#about">About</a></li>
        <li><a href="#contact" class="nav-cta">Chat with Us</a></li>
      </ul>
    </nav>
    <button class="burger" id="burger" aria-label="Menu">
      <span></span><span></span><span></span>
    </button>
  </div>
</header>

<!-- ================= HERO ================= -->
<section class="hero" id="home">
  <div class="hero-inner">
    <div>
      <span class="badge">🇿🇦 South African Coin Specialists · Bloemfontein</span>
      <h1>Trusted <em>SA Coins</em> &amp; Certificate Services</h1>
      <p>Smithfield Coins Company buys, sells, and authenticates South African collectible coins and precious metals — with official coin certificates issued at a flat, transparent fee.</p>
      <div class="hero-btns">
        <a href="#certificate" class="btn btn-gold">View Certificate Fee</a>
        <a href="#services" class="btn btn-outline">Our Services</a>
      </div>
    </div>
    <div class="hero-visual">
      <div class="coin-big"><span>R</span></div>
      <div class="coin-sm one"></div>
      <div class="coin-sm two"></div>
    </div>
  </div>
</section>

<!-- ================= STATS ================= -->
<div class="stats">
  <div class="stats-inner">
    <div class="stat"><h3>ZAR 1,650</h3><p>Flat Certificate Fee</p></div>
    <div class="stat"><h3>100%</h3><p>Authenticity Guaranteed</p></div>
    <div class="stat"><h3>Bloemfontein</h3><p>Free State, South Africa</p></div>
    <div class="stat"><h3>Fast</h3><p>WhatsApp Response</p></div>
  </div>
</div>

<!-- ================= SERVICES ================= -->
<section class="services" id="services">
  <div class="container">
    <div class="section-head">
      <span class="eyebrow">What We Do</span>
      <h2>Coin Services You Can Trust</h2>
      <p>From single collectible coins to full collections and official certification — we handle every step with care and transparency.</p>
    </div>
    <div class="grid-3">
      <div class="card">
        <div class="card-icon">🪙</div>
        <h3>Buy &amp; Sell SA Coins</h3>
        <p>We trade South African circulation coins, commemorative coins, and proof sets at fair, market-related prices.</p>
      </div>
      <div class="card">
        <div class="card-icon">📜</div>
        <h3>Coin Certificates</h3>
        <p>Official authentication and grading certificates for your coins — issued for a flat fee of ZAR 1,650.</p>
      </div>
      <div class="card">
        <div class="card-icon">🔍</div>
        <h3>Coin Authentication</h3>
        <p>Unsure whether a coin is genuine? Our experts inspect weight, metal content, strike, and surface to confirm authenticity.</p>
      </div>
      <div class="card">
        <div class="card-icon">💎</div>
        <h3>Precious Metals</h3>
        <p>Gold and silver bullion coins and bars — sourced, verified, and priced transparently against live market rates.</p>
      </div>
      <div class="card">
        <div class="card-icon">📦</div>
        <h3>Collection Valuation</h3>
        <p>Inherited or accumulated a collection? We provide a full written valuation for insurance, estate, or sale purposes.</p>
      </div>
      <div class="card">
        <div class="card-icon">🤝</div>
        <h3>Private Consultations</h3>
        <p>Book a one-on-one consultation at our Bloemfontein office or chat with us on WhatsApp for quick advice.</p>
      </div>
    </div>
  </div>
</section>

<!-- ================= CERTIFICATE FEE ================= -->
<section class="fee" id="certificate">
  <div class="container fee-inner">
    <div>
      <span class="eyebrow" style="color:var(--gold-light);">Transparent Pricing</span>
      <h2>South Africa Coin Certificate Fee</h2>
      <p>Every coin certificate issued by Smithfield Coins Company carries a single, flat fee — no hidden charges, no surprises.</p>
      <ul class="fee-list">
        <li>Full physical authentication of your coin</li>
        <li>Official certificate document with unique reference</li>
        <li>Grade and condition assessment</li>
        <li>Secure packaging for the certified coin</li>
        <li>WhatsApp support throughout the process</li>
      </ul>
    </div>
    <div class="price-card">
      <span class="label">Certificate Fee</span>
      <div class="price"><small>ZAR</small>1,650</div>
      <div class="note">Flat fee per coin certificate · South Africa</div>
      <a href="https://wa.me/23409072149902?text=Hello%20Smithfield%20Coins%20Company%2C%20I%20would%20like%20to%20request%20a%20coin%20certificate%20(ZAR%201%2C650)." target="_blank" rel="noopener" class="btn btn-gold">Chat with Us on WhatsApp</a>
    </div>
  </div>
</section>

<!-- ================= ABOUT / ADDRESS ================= -->
<section class="about" id="about">
  <div class="container about-inner">
    <div>
      <span class="eyebrow">About Us</span>
      <h2>Smithfield Coins Company</h2>
      <p>Based in the heart of Bloemfontein, Smithfield Coins Company is a South African coin dealer dedicated to honesty, expertise, and fair dealing. Whether you are a seasoned collector or holding your first coin, we make the process simple and secure.</p>
      <p>We specialise in South African coins, commemorative issues, and precious metal bullion — and we issue official certificates so you can buy, sell, and insure with complete confidence.</p>
      <div class="address-box">
        <span class="tag">Visit Our Office</span>
        <address>
          134, Charlotte Maxeke St,<br>
          Bloemfontein Central,<br>
          Bloemfontein, 9300,<br>
          South Africa
        </address>
      </div>
    </div>
    <div class="map-embed">
      <iframe
        src="https://www.google.com/maps?q=134%20Charlotte%20Maxeke%20St%2C%20Bloemfontein%20Central%2C%20Bloemfontein%2C%209300%2C%20South%20Africa&output=embed"
        loading="lazy" referrerpolicy="no-referrer-when-downgrade"
        title="Smithfield Coins Company Location">
      </iframe>
    </div>
  </div>
</section>

<!-- ================= WHY US ================= -->
<section class="why">
  <div class="container">
    <div class="section-head">
      <span class="eyebrow">Why Choose Us</span>
      <h2>Built on Trust &amp; Expertise</h2>
    </div>
    <div class="grid-4">
      <div class="why-item">
        <div class="num">01</div>
        <h4>Local &amp; Reachable</h4>
        <p>A real Bloemfontein office you can visit — and WhatsApp support whenever you need it.</p>
      </div>
      <div class="why-item">
        <div class="num">02</div>
        <h4>Flat Pricing</h4>
        <p>One clear certificate fee of ZAR 1,650. No hidden extras.</p>
      </div>
      <div class="why-item">
        <div class="num">03</div>
        <h4>Expert Grading</h4>
        <p>Coins inspected by experienced hands for weight, strike, and authenticity.</p>
      </div>
      <div class="why-item">
        <div class="num">04</div>
        <h4>Secure Handling</h4>
        <p>Your coins are stored and packaged with care from drop-off to collection.</p>
      </div>
    </div>
  </div>
</section>

<!-- ================= FOOTER ================= -->
<footer id="contact">
  <div class="footer-inner">
    <div>
      <h4>Smithfield Coins Company</h4>
      <p>South African coin dealers and certificate specialists based in Bloemfontein, Free State.</p>
      <p style="margin-top:12px;">134, Charlotte Maxeke St, Bloemfontein Central, Bloemfontein, 9300, South Africa</p>
    </div>
    <div>
      <h4>Quick Links</h4>
      <ul>
        <li><a href="#home">Home</a></li>
        <li><a href="#services">Services</a></li>
        <li><a href="#certificate">Certificate Fee</a></li>
        <li><a href="#about">About Us</a></li>
      </ul>
    </div>
    <div>
      <h4>Get in Touch</h4>
      <ul>
        <li><a href="https://wa.me/23409072149902" target="_blank" rel="noopener">💬 Chat with us on WhatsApp</a></li>
        <li>Mon – Fri: 9:00 – 17:00</li>
        <li>Sat: 9:00 – 13:00</li>
      </ul>
    </div>
  </div>
  <div class="footer-bottom">
    <span>© 2026 Smithfield Coins Company. All rights reserved.</span>
    <span>Certificate Fee: ZAR 1,650 · South Africa</span>
  </div>
</footer>

<!-- ================= WHATSAPP FLOATING BUTTON ================= -->
<a class="wa-float" href="https://wa.me/23409072149902?text=Hello%20Smithfield%20Coins%20Company%2C%20I%20have%20a%20question." target="_blank" rel="noopener" aria-label="Chat with us on WhatsApp">
  <svg viewBox="0 0 32 32" fill="currentColor" xmlns="http://www.w3.org/2000/svg">
    <path d="M16.004 3C8.832 3 3 8.83 3 16c0 2.29.6 4.53 1.74 6.5L3 29l6.7-1.72A12.96 12.96 0 0 0 16.004 29C23.17 29 29 23.17 29 16S23.17 3 16.004 3zm0 23.6a10.6 10.6 0 0 1-5.4-1.48l-.39-.23-3.98 1.02 1.06-3.88-.25-.4A10.6 10.6 0 1 1 16.004 26.6zm5.82-7.94c-.32-.16-1.88-.93-2.17-1.03-.29-.11-.5-.16-.72.16-.21.32-.82 1.03-1.01 1.24-.18.21-.37.24-.69.08-.32-.16-1.35-.5-2.57-1.58-.95-.85-1.59-1.9-1.78-2.22-.18-.32-.02-.49.14-.65.14-.14.32-.37.48-.56.16-.18.21-.32.32-.53.11-.21.05-.4-.03-.56-.08-.16-.72-1.73-.99-2.37-.26-.62-.53-.54-.72-.55h-.61c-.21 0-.56.08-.85.4-.29.32-1.12 1.09-1.12 2.66 0 1.57 1.15 3.09 1.31 3.3.16.21 2.26 3.45 5.47 4.84.76.33 1.36.53 1.82.68.77.24 1.47.21 2.02.13.62-.09 1.88-.77 2.15-1.51.27-.74.27-1.38.19-1.51-.08-.13-.29-.21-.61-.37z"/>
  </svg>
  <span>Chat with us on WhatsApp</span>
</a>

<script>
  // Mobile menu toggle
  const burger = document.getElementById('burger');
  const navList = document.getElementById('navList');
  burger.addEventListener('click', () => navList.classList.toggle('open'));
  document.querySelectorAll('#navList a').forEach(a =>
    a.addEventListener('click', () => navList.classList.remove('open'))
  );
</script>
</body>
</html>
