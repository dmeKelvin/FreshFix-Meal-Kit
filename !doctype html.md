<!doctype html>  
<html lang="en">  
<head>  
<meta charset="utf-8" />  
<meta name="viewport" content="width=device-width,initial-scale=1" />  
<title>FreshFix Meal Kits — Fresh Grocery & Meal Kits</title>  
<meta name="description" content="FreshFix Meal Kits — premium meal kits & groceries delivered fresh.">  
<link rel="icon" href="data:image/svg+xml,<svg xmlns='http://www.w3.org/2000/svg' viewBox='0 0 100 100'><circle cx='50' cy='50' r='45' fill='%2300a86b'/><text x='50' y='57' font-size='45' text-anchor='middle' fill='white' font-family='Arial'>F</text></svg>">  
<style>  
  :root{  
    --accent:#00a86b; /* fresh green */  
    --dark:#0f1720;  
    --muted:#6b7280;  
    --card:#ffffff;  
    --glass: rgba(255,255,255,0.06);  
    --max-width:1100px;  
    --radius:12px;  
    --shadow: 0 6px 18px rgba(8,15,20,0.08);  
    --fw-normal:500;  
  }  
  *{box-sizing:border-box}  
  body{  
    margin:0;font-family:Inter,system-ui,-apple-system,"Segoe UI",Roboto,"Helvetica Neue",Arial;  
    color:var(--dark);background:linear-gradient(180deg,#f7fafc 0%, #ffffff 100%);  
    -webkit-font-smoothing:antialiased;-moz-osx-font-smoothing:grayscale;  
  }  
  .wrap{max-width:var(--max-width);margin:36px auto;padding:0 20px}  
  header{display:flex;align-items:center;justify-content:space-between;gap:16px}  
  .brand{display:flex;align-items:center;gap:12px;font-weight:700}  
  .logo{  
    width:56px;height:56px;border-radius:12px;background:linear-gradient(135deg,var(--accent),#009e60);  
    display:flex;align-items:center;justify-content:center;color:#fff;font-size:20px;box-shadow:var(--shadow);  
  }  
  nav{display:flex;gap:14px;align-items:center}  
  nav a{color:var(--muted);text-decoration:none;padding:8px;border-radius:8px;font-weight:600}  
  nav a:hover{color:var(--dark);background:transparent}  
  .cta{background:var(--accent);color:white;padding:10px 14px;border-radius:10px;text-decoration:none;font-weight:700;box-shadow:0 6px 18px rgba(0,168,107,0.18)}  
  /* Hero */  
  .hero{display:grid;grid-template-columns:1fr 420px;gap:28px;align-items:center;margin-top:26px}  
  .hero-card{background:var(--card);padding:36px;border-radius:16px;box-shadow:var(--shadow)}  
  h1{font-size:28px;margin:0 0 12px 0;line-height:1.05;color:var(--dark)}  
  p.lead{margin:0 0 18px 0;color:var(--muted);font-size:15px}  
  .features{display:flex;gap:12px;flex-wrap:wrap;margin-top:12px}  
  .chip{background:var(--glass);padding:8px 10px;border-radius:999px;color:var(--dark);font-weight:600}  
  /* quick order form */  
  .order{margin-top:18px;display:flex;gap:8px}  
  .order input, .order select{flex:1;padding:12px;border-radius:10px;border:1px solid #e6e9ee}  
  .order button{background:var(--accent);color:white;border:none;padding:12px 16px;border-radius:10px;font-weight:700}  
  /* product preview */  
  .products{display:grid;grid-template-columns:repeat(2,1fr);gap:12px;margin-top:18px}  
  .product{display:flex;gap:12px;align-items:center;background:linear-gradient(180deg,#fff,#fbfffd);padding:12px;border-radius:12px;border:1px solid #f0f4f2}  
  .p-thumb{width:74px;height:74px;border-radius:10px;flex-shrink:0;display:grid;place-items:center;overflow:hidden}  
  .p-thumb svg{width:100%;height:100%;object-fit:cover}  
  .p-info h4{margin:0;font-size:16px}  
  .p-info p{margin:4px 0 0 0;color:var(--muted);font-size:13px}  
  .p-price{margin-left:auto;font-weight:800;color:var(--accent)}  
  /* gallery column card */  
  .gallery-card{background:linear-gradient(180deg,#fff,#fcfffc);padding:18px;border-radius:16px;box-shadow:var(--shadow)}  
  /* Sections */  
  section{margin-top:44px}  
  .grid-3{display:grid;grid-template-columns:repeat(3,1fr);gap:18px}  
  .card{background:var(--card);padding:18px;border-radius:12px;border:1px solid #eff3f2}  
  footer{margin:44px 0 80px;color:var(--muted);font-size:14px;padding:18px 0;border-top:1px solid #eef2f1}  
  /* Blog list */  
  .blog-list{display:grid;gap:12px}  
  .blog-item{display:flex;gap:12px;align-items:center;padding:12px;border-radius:10px;border:1px solid #f1f5f4;background:#fff}  
  .blog-item img{width:110px;height:72px;object-fit:cover;border-radius:8px}  
  /* Gallery grid */  
  .gallery-grid{display:grid;grid-template-columns:repeat(3,1fr);gap:8px}  
  .gallery-grid img{width:100%;height:160px;object-fit:cover;border-radius:8px}  
  /* Contact form */  
  .contact-grid{display:grid;grid-template-columns:1fr 380px;gap:18px}  
  .contact-form input,.contact-form textarea{width:100%;padding:12px;border-radius:10px;border:1px solid #e7ece9;margin-bottom:10px}  
  .contact-form button{background:var(--accent);color:white;border:none;padding:12px 16px;border-radius:10px;font-weight:700}  
  /* responsive */  
  @media (max-width:980px){  
    .hero{grid-template-columns:1fr;gap:18px}  
    .products{grid-template-columns:repeat(1,1fr)}  
    .grid-3{grid-template-columns:repeat(1,1fr)}  
    .contact-grid{grid-template-columns:1fr}  
    .gallery-grid{grid-template-columns:repeat(2,1fr)}  
  }  
  @media (max-width:520px){  
    .gallery-grid{grid-template-columns:repeat(1,1fr)}  
    nav{display:none}  
    header{gap:8px}  
    .wrap{padding:12px}  
    h1{font-size:22px}  
  }  
  /* small helpers */  
  .muted{color:var(--muted)}  
  .btn-ghost{background:transparent;border:1px solid #e8f1ee;padding:8px 10px;border-radius:10px}  
  .tag{background:#f3fff6;color:#086b3f;padding:6px 8px;border-radius:8px;font-weight:700}  
</style>  
</head>  
<body>  
  
<div class="wrap">  
  <header>  
    <div class="brand">  
      <div class="logo" aria-hidden="true">F</div>  
      <div>  
        <div style="font-size:14px;color:var(--muted);margin-bottom:2px">FreshFix</div>  
        <div style="font-size:13px;color:var(--accent);font-weight:800">Meal Kits</div>  
      </div>  
    </div>  
  
    <nav aria-label="Main navigation">  
      <a href="#home">Home</a>  
      <a href="#about">About</a>  
      <a href="#services">Services</a>  
      <a href="#blog">Blog</a>  
      <a href="#gallery">Gallery</a>  
      <a href="#contact">Contact</a>  
      <a class="cta" href="#services">Order Now</a>  
    </nav>  
  </header>  
  
  <!-- HERO -->  
  <main id="home" class="hero" role="main" aria-label="FreshFix home">  
    <div class="hero-card">  
      <span class="tag">Fresh · Fast · Local</span>  
      <h1>FreshFix Meal Kits — Fresh groceries & chef-designed meal kits delivered to your door</h1>  
      <p class="lead">Healthy meal kits, pantry essentials, and weekly grocery bundles. Quality ingredients, flexible plans, and sustainable packaging.</p>  
  
      <div class="features" aria-hidden="true">  
        <div class="chip">Free delivery over $40</div>  
        <div class="chip">Locally sourced produce</div>  
        <div class="chip">Chef-curated menus</div>  
      </div>  
  
      <div class="order" style="margin-top:20px">  
        <select id="kitSelect" aria-label="Choose a meal kit">  
          <option value="2-person">2-Person Meal Kit — From $24</option>  
          <option value="family">Family Meal Kit — From $38</option>  
          <option value="vegan">Vegan Meal Kit — From $26</option>  
          <option value="pantry">Pantry Essentials Box — From $29</option>  
        </select>  
        <button onclick="quickAdd()">Quick Add</button>  
      </div>  
  
      <div class="products" style="margin-top:18px">  
        <div class="product">  
          <div class="p-thumb">  
            <!-- SVG placeholder product -->  
            <svg viewBox="0 0 200 200" xmlns="http://www.w3.org/2000/svg">  
              <defs><linearGradient id="g1" x1="0" x2="1"><stop offset="0" stop-color="#b7f3d8"/><stop offset="1" stop-color="#00a86b"/></linearGradient></defs>  
              <rect width="200" height="200" rx="16" fill="url(#g1)"/>  
              <g transform="translate(28,34)" fill="#fff" opacity="0.95">  
                <rect x="0" y="70" width="140" height="10" rx="6" />  
                <circle cx="24" cy="24" r="20"/>  
                <circle cx="62" cy="42" r="12"/>  
              </g>  
            </svg>  
          </div>  
          <div class="p-info">  
            <h4>2-Person Classic Kit</h4>  
            <p class="muted">Fresh ingredients + easy recipes</p>  
          </div>  
          <div class="p-price">$24</div>  
        </div>  
  
        <div class="product">  
          <div class="p-thumb">  
            <svg viewBox="0 0 200 200" xmlns="http://www.w3.org/2000/svg">  
              <defs><linearGradient id="g2" x1="0" x2="1"><stop offset="0" stop-color="#fff1d6"/><stop offset="1" stop-color="#ffb86b"/></linearGradient></defs>  
              <rect width="200" height="200" rx="16" fill="url(#g2)"/>  
              <g transform="translate(28,24)" fill="#fff" opacity="0.95">  
                <rect x="0" y="100" width="120" height="12" rx="6" />  
                <rect x="8" y="10" width="100" height="70" rx="8" />  
              </g>  
            </svg>  
          </div>  
          <div class="p-info">  
            <h4>Family Dinner Box</h4>  
            <p class="muted">Feeds 4 — balanced recipes</p>  
          </div>  
          <div class="p-price">$38</div>  
        </div>  
      </div>  
    </div>  
  
    <aside class="gallery-card" aria-label="Hero gallery & quick gallery">  
      <!-- Banner placeholder image -->  
      <svg width="100%" height="100%" viewBox="0 0 900 560" preserveAspectRatio="xMidYMid slice" xmlns="http://www.w3.org/2000/svg" role="img" aria-label="Fresh meals">  
        <defs>  
          <linearGradient id="bg1" x1="0" x2="1"><stop stop-color="#e9fff3" offset="0"/><stop stop-color="#ffffff" offset="1"/></linearGradient>  
        </defs>  
        <rect width="900" height="560" fill="url(#bg1)"/>  
        <g transform="translate(32,28)">  
          <rect x="0" y="0" width="420" height="240" rx="18" fill="#fff" stroke="#f0f6f1"/>  
          <text x="18" y="40" font-size="20" font-weight="700" fill="#063b2b">FreshFix — Ready-to-cook</text>  
          <text x="18" y="72" font-size="14" fill="#2b6b54">Delicious recipes, pre-measured ingredients, fast delivery.</text>  
          <g transform="translate(260,0)">  
            <circle cx="120" cy="110" r="68" fill="#00a86b" opacity="0.12"/>  
            <rect x="220" y="18" width="120" height="160" rx="14" fill="#fff" stroke="#f0f6f1"/>  
          </g>  
        </g>  
      </svg>  
      <div style="margin-top:14px;display:flex;gap:10px;align-items:center;justify-content:space-between">  
        <div style="display:flex;gap:10px;align-items:center">  
          <div style="width:46px;height:46px;border-radius:12px;background:#fff;display:grid;place-items:center;box-shadow:var(--shadow)">  
            <svg width="24" height="24" viewBox="0 0 24 24" fill="none"><path d="M3 3h18v2H3zM3 7h14v10a2 2 0 0 1-2 2H5a2 2 0 0 1-2-2z" fill="#00a86b"/></svg>  
          </div>  
          <div>  
            <div style="font-weight:700">Sustainable Packaging</div>  
            <div style="font-size:13px;color:var(--muted)">Compostable & recyclable</div>  
          </div>  
        </div>  
        <div style="font-weight:800;color:var(--accent)">See Plans →</div>  
      </div>  
    </aside>  
  </main>  
  
  <!-- ABOUT -->  
  <section id="about" aria-labelledby="aboutTitle">  
    <div style="display:flex;gap:18px;align-items:center;flex-wrap:wrap">  
      <div style="flex:1;min-width:320px">  
        <h2 id="aboutTitle">About FreshFix</h2>  
        <p class="muted">FreshFix Meal Kits was founded to make healthy home-cooking simple. We partner with local farms and trusted suppliers to bring you seasonal produce and chef-designed recipes that save time without sacrificing flavor.</p>  
        <div style="display:flex;gap:10px;margin-top:12px">  
          <div class="card" style="flex:1">  
            <strong>Mission</strong>  
            <p class="muted" style="margin-top:6px">Deliver fresh, sustainable ingredients for delicious meals at home.</p>  
          </div>  
          <div class="card" style="flex:1">  
            <strong>Vision</strong>  
            <p class="muted" style="margin-top:6px">Accessible, zero-waste meal solutions for every kitchen.</p>  
          </div>  
        </div>  
      </div>  
      <div style="width:360px">  
        <!-- About image placeholder -->  
        <svg viewBox="0 0 600 420" width="100%" height="100%" xmlns="http://www.w3.org/2000/svg" style="border-radius:12px;box-shadow:var(--shadow)">  
          <defs><linearGradient id="g3" x1="0" x2="1"><stop offset="0" stop-color="#f0fff6"/><stop offset="1" stop-color="#e9fff3"/></linearGradient></defs>  
          <rect rx="12" width="600" height="420" fill="url(#g3)"/>  
          <g transform="translate(40,40)" fill="#0b3d2a" opacity="0.95">  
            <rect x="0" y="180" width="240" height="10" rx="5"/>  
            <circle cx="120" cy="90" r="68" fill="#00a86b"/>  
          </g>  
        </svg>  
      </div>  
    </div>  
  </section>  
  
  <!-- SERVICES -->  
  <section id="services" aria-labelledby="servicesTitle">  
    <h2 id="servicesTitle">Services</h2>  
    <div class="grid-3" style="margin-top:12px">  
      <div class="card">  
        <h3>Weekly Meal Kits</h3>  
        <p class="muted">Choose family or 2-person plans with 3–5 recipes per week. Skip or pause anytime.</p>  
      </div>  
      <div class="card">  
        <h3>À la carte groceries</h3>  
        <p class="muted">Pantry essentials, fresh produce, dairy, and snacks available for single orders.</p>  
      </div>  
      <div class="card">  
        <h3>Corporate & events</h3>  
        <p class="muted">Cater small corporate lunches, employee meal plans, and event boxes.</p>  
      </div>  
    </div>  
  </section>  
  
  <!-- BLOG -->  
  <section id="blog" aria-labelledby="blogTitle">  
    <h2 id="blogTitle">Blog — Recipes & Tips</h2>  
    <div class="blog-list" style="margin-top:12px">  
      <article class="blog-item">  
        <img src="data:image/svg+xml,%3Csvg xmlns='http://www.w3.org/2000/svg' width='400' height='250'%3E%3Crect width='100%25' height='100%25' fill='%23e6fff2'/%3E%3Ctext x='12' y='36' font-size='20' fill='%2300633a'%3ESimple 30-minute dinners%3C/text%3E%3C/svg%3E" alt="">  
        <div>  
          <h4 style="margin:0">5 Quick Weeknight Meals</h4>  
          <div class="muted" style="font-size:13px;margin-top:6px">Meal ideas that come together in 30 minutes — minimal chopping, maximum flavor.</div>  
        </div>  
      </article>  
  
      <article class="blog-item">  
        <img src="data:image/svg+xml,%3Csvg xmlns='http://www.w3.org/2000/svg' width='400' height='250'%3E%3Crect width='100%25' height='100%25' fill='%23fff7e6'/%3E%3Ctext x='12' y='36' font-size='20' fill='%23b34f00'%3ESustainable packaging tips%3C/text%3E%3C/svg%3E" alt="">  
        <div>  
          <h4 style="margin:0">How we reduce waste</h4>  
          <div class="muted" style="font-size:13px;margin-top:6px">From compostable liners to returnable ice packs — our small steps to reduce waste.</div>  
        </div>  
      </article>  
    </div>  
  </section>  
  
  <!-- GALLERY -->  
  <section id="gallery" aria-labelledby="galleryTitle">  
    <h2 id="galleryTitle">Gallery</h2>  
    <div style="display:flex;gap:12px;margin-top:12px;flex-wrap:wrap">  
      <div style="flex:1;min-width:280px">  
        <div class="gallery-grid">  
          <!-- embedded placeholder images -->  
          <img alt="Meal 1" src="data:image/svg+xml,%3Csvg xmlns='http://www.w3.org/2000/svg' width='600' height='400'%3E%3Crect width='100%25' height='100%25' fill='%23effff4'/%3E%3Ctext x='20' y='40' font-size='18' fill='%23004d33'%3EGrilled Veg Bowl%3C/text%3E%3C/svg%3E">  
          <img alt="Meal 2" src="data:image/svg+xml,%3Csvg xmlns='http://www.w3.org/2000/svg' width='600' height='400'%3E%3Crect width='100%25' height='100%25' fill='%23fff6ea'/%3E%3Ctext x='20' y='40' font-size='18' fill='%23b35600'%3ERoasted Chicken Kit%3C/text%3E%3C/svg%3E">  
          <img alt="Meal 3" src="data:image/svg+xml,%3Csvg xmlns='http://www.w3.org/2000/svg' width='600' height='400'%3E%3Crect width='100%25' height='100%25' fill='%23f0fff8'/%3E%3Ctext x='20' y='40' font-size='18' fill='%2300492d'%3ESeasonal Salad%3C/text%3E%3C/svg%3E">  
          <img alt="Meal 4" src="data:image/svg+xml,%3Csvg xmlns='http://www.w3.org/2000/svg' width='600' height='400'%3E%3Crect width='100%25' height='100%25' fill='%23fff7f0'/%3E%3Ctext x='20' y='40' font-size='18' fill='%23a13d00'%3EVeggie Stir Fry%3C/text%3E%3C/svg%3E">  
          <img alt="Meal 5" src="data:image/svg+xml,%3Csvg xmlns='http://www.w3.org/2000/svg' width='600' height='400'%3E%3Crect width='100%25' height='100%25' fill='%23f7fff9'/%3E%3Ctext x='20' y='40' font-size='18' fill='%23004f2f'%3EBreakfast Box%3C/text%3E%3C/svg%3E">  
          <img alt="Meal 6" src="data:image/svg+xml,%3Csvg xmlns='http://www.w3.org/2000/svg' width='600' height='400'%3E%3Crect width='100%25' height='100%25' fill='%23fff9f0'/%3E%3Ctext x='20' y='40' font-size='18' fill='%23b24a00'%3EPasta Night%3C/text%3E%3C/svg%3E">  
        </div>  
      </div>  
  
      <div style="width:320px">  
        <div class="card">  
          <h3>Customer favorites</h3>  
          <ul style="padding-left:18px;color:var(--muted)">  
            <li>Classic 2-person kit</li>  
            <li>Family Comfort Box</li>  
            <li>Vegan Seasonal Kit</li>  
            <li>Pantry Essentials Bundle</li>  
          </ul>  
          <div style="margin-top:8px">  
            <a class="btn-ghost" href="#services">View all plans</a>  
          </div>  
        </div>  
      </div>  
    </div>  
  </section>  
  
  <!-- CONTACT -->  
  <section id="contact" aria-labelledby="contactTitle">  
    <h2 id="contactTitle">Contact & Delivery</h2>  
    <div class="contact-grid" style="margin-top:12px">  
      <div class="card contact-form">  
        <form id="contactForm" onsubmit="return submitContact(event)">  
          <input type="text" id="name" placeholder="Full name" required>  
          <input type="email" id="email" placeholder="Email address" required>  
          <input type="text" id="subject" placeholder="Subject">  
          <textarea id="message" rows="5" placeholder="How can we help?" required></textarea>  
          <button type="submit">Send message</button>  
        </form>  
        <div id="formResult" style="margin-top:10px;color:var(--muted)"></div>  
      </div>  
  
      <aside class="card" style="height:100%">  
        <h3>Delivery</h3>  
        <p class="muted">We deliver Monday–Saturday across the city. Free delivery over $40. Orders placed before 1pm are usually delivered same-day (zones depending).</p>  
  
        <h4 style="margin-top:12px">Contact</h4>  
        <p style="margin:6px 0 0 0"><strong>Email:</strong> hello@freshfix.com</p>  
        <p style="margin:6px 0 0 0"><strong>Phone:</strong> +233 20 000 0000</p>  
      </aside>  
    </div>  
  </section>  
  
  <footer>  
    <div style="display:flex;justify-content:space-between;align-items:center;flex-wrap:wrap;gap:12px">  
      <div>© <strong>FreshFix Meal Kits</strong> — All rights reserved.</div>  
      <div class="muted">Built with care • Local produce • Sustainable packaging</div>  
    </div>  
  </footer>  
</div>  
  
<script>  
  // small interactivity  
  function quickAdd(){  
    const v = document.getElementById('kitSelect').value;  
    alert('Added to cart: ' + v + ' — proceed to Order page (demo).');  
  }  
  
  function submitContact(e){  
    e.preventDefault();  
    const name = document.getElementById('name').value.trim();  
    const email = document.getElementById('email').value.trim();  
    const subject = document.getElementById('subject').value.trim();  
    const message = document.getElementById('message').value.trim();  
    const el = document.getElementById('formResult');  
    el.textContent = 'Sending message...';  
    // Demo behaviour: simulate send  
    setTimeout(() => {  
      el.textContent = 'Thanks ' + (name || '') + '! We received your message and will reply to ' + (email || '') + ' within 24–48 hours.';  
      document.getElementById('contactForm').reset();  
    }, 900);  
    return false;  
  }  
  
  // Optional: smooth scroll for internal links  
  document.querySelectorAll('a[href^="#"]').forEach(a => {  
    a.addEventListener('click', e => {  
      const target = document.querySelector(a.getAttribute('href'));  
      if(target){ e.preventDefault(); target.scrollIntoView({behavior:'smooth', block:'start'}); }  
    })  
  });  
  
  // Placeholder: in a production site this would be fetched from an API  
  // Example product data (for future dynamic use)  
  const products = [  
    {id:1,name:'2-Person Classic Kit',price:24,desc:'Chef-designed recipes'},  
    {id:2,name:'Family Dinner Box',price:38,desc:'Feeds 4'},  
    {id:3,name:'Vegan Seasonal Kit',price:26,desc:'Plant-based recipes'}  
  ];  
</script>  
</body>  
</html>  
