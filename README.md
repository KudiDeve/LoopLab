# LoopLab
Automation website.
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8" />
<meta name="viewport" content="width=device-width, initial-scale=1.0"/>
<title>LoopLab – Automation That Works While You Sleep</title>
<link href="https://fonts.googleapis.com/css2?family=Syne:wght@400;700;800&family=DM+Mono:wght@300;400;500&display=swap" rel="stylesheet"/>
<style>
  :root {
    --bg: #0a0a0f;
    --surface: #13131a;
    --border: #1e1e2e;
    --accent: #c8f04a;
    --accent2: #7b5cfa;
    --accent3: #f04a8e;
    --text: #f0f0f0;
    --muted: #7a7a9a;
    --card: #0f0f18;
  }

  *, *::before, *::after { box-sizing: border-box; margin: 0; padding: 0; }
  html { scroll-behavior: smooth; }

  body {
    background: var(--bg);
    color: var(--text);
    font-family: 'DM Mono', monospace;
    overflow-x: hidden;
    cursor: none;
  }

  .cursor { width:12px; height:12px; background:var(--accent); border-radius:50%; position:fixed; top:0; left:0; pointer-events:none; z-index:9999; mix-blend-mode:difference; }
  .cursor-ring { width:36px; height:36px; border:1.5px solid var(--accent); border-radius:50%; position:fixed; top:0; left:0; pointer-events:none; z-index:9998; transition:all .18s ease; opacity:.5; }

  body::before { content:''; position:fixed; inset:0; background-image:url("data:image/svg+xml,%3Csvg viewBox='0 0 256 256' xmlns='http://www.w3.org/2000/svg'%3E%3Cfilter id='n'%3E%3CfeTurbulence type='fractalNoise' baseFrequency='0.9' numOctaves='4' stitchTiles='stitch'/%3E%3C/filter%3E%3Crect width='100%25' height='100%25' filter='url(%23n)' opacity='1'/%3E%3C/svg%3E"); opacity:.025; pointer-events:none; z-index:1000; }

  nav { display:flex; align-items:center; justify-content:space-between; padding:24px 48px; border-bottom:1px solid var(--border); position:sticky; top:0; background:rgba(10,10,15,0.9); backdrop-filter:blur(12px); z-index:100; }
  .logo { font-family:'Syne',sans-serif; font-weight:800; font-size:1.5rem; letter-spacing:-0.03em; }
  .logo span { color:var(--accent); }
  .logo sub { font-size:.5rem; color:var(--muted); vertical-align:middle; margin-left:4px; font-weight:400; }
  nav a { color:var(--muted); text-decoration:none; font-size:.75rem; letter-spacing:.08em; transition:color .2s; }
  nav a:hover { color:var(--accent); }
  .nav-links { display:flex; gap:32px; }
  .nav-cta { background:var(--accent); color:#000 !important; padding:10px 22px; font-weight:500; font-family:'Syne',sans-serif; font-size:.8rem !important; letter-spacing:.05em !important; clip-path:polygon(0 0,calc(100% - 10px) 0,100% 10px,100% 100%,10px 100%,0 calc(100% - 10px)); transition:all .2s !important; }
  .nav-cta:hover { background:#d9ff5a; transform:translateY(-1px); }

  .hero { min-height:92vh; display:grid; grid-template-columns:1fr 1fr; align-items:center; padding:80px 48px; gap:60px; position:relative; overflow:hidden; }
  .hero::after { content:''; position:absolute; width:600px; height:600px; background:radial-gradient(circle,rgba(123,92,250,.15) 0%,transparent 70%); right:-100px; top:50%; transform:translateY(-50%); pointer-events:none; }

  .hero-badge { display:inline-flex; align-items:center; gap:8px; background:var(--surface); border:1px solid var(--border); padding:6px 14px; font-size:.7rem; letter-spacing:.1em; color:var(--accent); margin-bottom:28px; animation:fadeUp .6s ease both; }
  .hero-badge::before { content:'●'; font-size:.5rem; animation:pulse 1.5s infinite; }
  @keyframes pulse { 0%,100%{opacity:1} 50%{opacity:.3} }

  h1 { font-family:'Syne',sans-serif; font-size:clamp(2.8rem,5vw,4.5rem); font-weight:800; line-height:1.0; letter-spacing:-0.04em; animation:fadeUp .7s .1s ease both; }
  h1 em { font-style:normal; color:var(--accent); display:block; }
  h1 .strike { text-decoration:line-through; color:var(--muted); font-size:.6em; display:block; letter-spacing:0; }
  .hero-sub { color:var(--muted); font-size:.9rem; line-height:1.8; margin-top:24px; max-width:460px; animation:fadeUp .7s .2s ease both; }
  .hero-actions { display:flex; gap:16px; margin-top:36px; flex-wrap:wrap; animation:fadeUp .7s .3s ease both; }

  .btn-primary { background:var(--accent); color:#000; padding:14px 32px; font-family:'Syne',sans-serif; font-weight:700; font-size:.85rem; letter-spacing:.04em; border:none; cursor:pointer; clip-path:polygon(0 0,calc(100% - 12px) 0,100% 12px,100% 100%,12px 100%,0 calc(100% - 12px)); transition:all .2s; text-decoration:none; display:inline-block; }
  .btn-primary:hover { background:#d9ff5a; transform:translateY(-2px); }
  .btn-ghost { color:var(--text); padding:14px 28px; font-family:'Syne',sans-serif; font-size:.85rem; border:1px solid var(--border); text-decoration:none; display:inline-block; transition:all .2s; }
  .btn-ghost:hover { border-color:var(--accent); color:var(--accent); }

  .hero-visual { position:relative; animation:fadeUp .9s .2s ease both; }
  .flow-card { background:var(--card); border:1px solid var(--border); padding:20px 24px; font-size:.72rem; color:var(--muted); position:relative; margin-bottom:12px; transition:border-color .3s; }
  .flow-card:hover { border-color:var(--accent); }
  .flow-card .node-label { color:var(--accent); font-size:.6rem; letter-spacing:.12em; margin-bottom:6px; display:block; }
  .flow-card .node-title { color:var(--text); font-family:'Syne',sans-serif; font-size:.95rem; font-weight:700; }
  .flow-connector { width:2px; height:20px; background:linear-gradient(to bottom,var(--accent),var(--accent2)); margin-left:28px; opacity:.5; }
  .flow-card.active { border-color:var(--accent); }
  .flow-card.active .node-label { color:var(--accent3); }
  .status-dot { width:8px; height:8px; background:var(--accent); border-radius:50%; position:absolute; right:20px; top:50%; transform:translateY(-50%); animation:pulse 2s infinite; }

  @keyframes fadeUp { from{opacity:0;transform:translateY(24px)} to{opacity:1;transform:translateY(0)} }

  .stats-bar { border-top:1px solid var(--border); border-bottom:1px solid var(--border); display:flex; justify-content:space-around; padding:32px 48px; background:var(--surface); }
  .stat { text-align:center; }
  .stat-num { font-family:'Syne',sans-serif; font-size:2rem; font-weight:800; color:var(--accent); letter-spacing:-0.03em; }
  .stat-label { font-size:.68rem; color:var(--muted); letter-spacing:.1em; margin-top:4px; }

  .section { padding:100px 48px; }
  .section-tag { font-size:.65rem; letter-spacing:.18em; color:var(--accent); margin-bottom:12px; display:block; }
  .section-title { font-family:'Syne',sans-serif; font-size:clamp(2rem,4vw,3rem); font-weight:800; letter-spacing:-0.03em; max-width:600px; line-height:1.1; margin-bottom:60px; }
  .section-title span { color:var(--accent2); }

  .packages-grid { display:grid; grid-template-columns:repeat(auto-fit,minmax(280px,1fr)); gap:2px; background:var(--border); }
  .pkg-card { background:var(--card); padding:36px 32px; position:relative; overflow:hidden; transition:background .3s; cursor:pointer; }
  .pkg-card::before { content:''; position:absolute; inset:0; background:linear-gradient(135deg,transparent 60%,rgba(200,240,74,.04)); transition:opacity .3s; }
  .pkg-card:hover { background:#111118; }
  .pkg-icon { font-size:2rem; margin-bottom:20px; display:block; }
  .pkg-name { font-family:'Syne',sans-serif; font-size:1.1rem; font-weight:700; margin-bottom:8px; }
  .pkg-desc { color:var(--muted); font-size:.75rem; line-height:1.7; margin-bottom:24px; }
  .pkg-features { list-style:none; margin-bottom:28px; }
  .pkg-features li { font-size:.72rem; color:var(--muted); padding:5px 0; border-bottom:1px solid var(--border); display:flex; align-items:center; gap:8px; }
  .pkg-features li::before { content:'→'; color:var(--accent); font-size:.65rem; }
  .pkg-price { font-family:'Syne',sans-serif; font-size:1.8rem; font-weight:800; color:var(--accent); letter-spacing:-0.03em; }
  .pkg-price sub { font-size:.9rem; color:var(--muted); font-weight:400; vertical-align:baseline; }
  .pkg-cta { display:block; margin-top:20px; background:transparent; border:1px solid var(--border); color:var(--text); padding:11px 0; text-align:center; font-family:'Syne',sans-serif; font-size:.78rem; font-weight:600; letter-spacing:.05em; cursor:pointer; transition:all .2s; text-decoration:none; width:100%; }
  .pkg-cta:hover { background:var(--accent); color:#000; border-color:var(--accent); }
  .pkg-card.featured { background:#0e0e1a; outline:2px solid var(--accent); outline-offset:-2px; }
  .featured-badge { position:absolute; top:0; right:0; background:var(--accent); color:#000; font-size:.58rem; font-weight:700; letter-spacing:.1em; padding:5px 12px; font-family:'Syne',sans-serif; }

  /* DELIVERY STRIP */
  .delivery-strip { background:var(--surface); border-top:1px solid var(--border); border-bottom:1px solid var(--border); padding:48px; }
  .delivery-strip-inner { max-width:900px; margin:0 auto; }
  .delivery-title { font-family:'Syne',sans-serif; font-size:1.6rem; font-weight:800; letter-spacing:-0.03em; margin-bottom:8px; }
  .delivery-title span { color:var(--accent); }
  .delivery-sub { color:var(--muted); font-size:.78rem; line-height:1.7; margin-bottom:36px; }
  .delivery-steps { display:grid; grid-template-columns:repeat(5,1fr); gap:0; }
  .d-step { display:flex; flex-direction:column; align-items:center; text-align:center; position:relative; }
  .d-step:not(:last-child)::after { content:''; position:absolute; right:0; top:22px; width:1px; height:40px; background:var(--border); }
  .d-icon { width:44px; height:44px; border:1.5px solid var(--border); border-radius:50%; display:flex; align-items:center; justify-content:center; font-size:1.1rem; margin-bottom:12px; background:var(--card); }
  .d-step.active .d-icon { border-color:var(--accent); background:rgba(200,240,74,.08); }
  .d-label { font-family:'Syne',sans-serif; font-size:.7rem; font-weight:700; margin-bottom:4px; }
  .d-desc { font-size:.62rem; color:var(--muted); line-height:1.5; padding:0 8px; }

  .how-section { background:var(--surface); }
  .steps { display:grid; grid-template-columns:repeat(auto-fit,minmax(200px,1fr)); border:1px solid var(--border); }
  .step { padding:40px 32px; border-right:1px solid var(--border); position:relative; }
  .step:last-child { border-right:none; }
  .step-num { font-family:'Syne',sans-serif; font-size:3.5rem; font-weight:800; color:var(--border); line-height:1; margin-bottom:16px; }
  .step-title { font-family:'Syne',sans-serif; font-size:1rem; font-weight:700; margin-bottom:10px; }
  .step-desc { color:var(--muted); font-size:.73rem; line-height:1.7; }

  /* CHECKOUT MODAL */
  .modal-overlay { display:none; position:fixed; inset:0; background:rgba(0,0,0,.85); z-index:500; align-items:center; justify-content:center; backdrop-filter:blur(6px); }
  .modal-overlay.open { display:flex; }
  .modal { background:var(--card); border:1px solid var(--border); padding:48px; max-width:540px; width:90%; position:relative; }
  .modal::before { content:''; position:absolute; top:0; left:0; right:0; height:3px; background:linear-gradient(90deg,var(--accent),var(--accent2),var(--accent3)); }
  .modal-close { position:absolute; top:20px; right:20px; background:none; border:none; color:var(--muted); font-size:1.2rem; cursor:pointer; }
  .modal-close:hover { color:var(--text); }
  .modal-pkg-name { font-family:'Syne',sans-serif; font-size:1.1rem; font-weight:800; color:var(--accent); margin-bottom:4px; }
  .modal-price { font-family:'Syne',sans-serif; font-size:2.5rem; font-weight:800; letter-spacing:-0.04em; margin-bottom:24px; }
  .modal-price sub { font-size:1rem; color:var(--muted); font-weight:400; }
  .modal-includes { list-style:none; margin-bottom:28px; }
  .modal-includes li { font-size:.75rem; color:var(--muted); padding:6px 0; border-bottom:1px solid var(--border); display:flex; gap:8px; }
  .modal-includes li::before { content:'✓'; color:var(--accent); }
  .modal-field { margin-bottom:16px; }
  .modal-field label { display:block; font-size:.62rem; letter-spacing:.12em; color:var(--muted); margin-bottom:6px; }
  .modal-field input { width:100%; background:var(--surface); border:1px solid var(--border); color:var(--text); padding:11px 14px; font-family:'DM Mono',monospace; font-size:.8rem; outline:none; transition:border-color .2s; }
  .modal-field input:focus { border-color:var(--accent); }
  .pay-btn { width:100%; background:var(--accent); color:#000; border:none; padding:16px; font-family:'Syne',sans-serif; font-size:.9rem; font-weight:700; letter-spacing:.05em; cursor:pointer; transition:all .2s; margin-top:8px; clip-path:polygon(0 0,calc(100% - 12px) 0,100% 12px,100% 100%,12px 100%,0 calc(100% - 12px)); }
  .pay-btn:hover { background:#d9ff5a; }
  .stripe-note { font-size:.62rem; color:var(--muted); text-align:center; margin-top:12px; display:flex; align-items:center; justify-content:center; gap:6px; }

  /* SUCCESS SCREEN */
  .success-screen { display:none; position:fixed; inset:0; background:var(--bg); z-index:600; flex-direction:column; align-items:center; justify-content:center; padding:48px; text-align:center; }
  .success-screen.open { display:flex; }
  .success-loop { font-family:'Syne',sans-serif; font-size:5rem; font-weight:800; color:var(--accent); letter-spacing:-0.05em; margin-bottom:8px; animation:fadeUp .6s ease both; }
  .success-tagline { font-size:.8rem; color:var(--muted); letter-spacing:.12em; margin-bottom:40px; animation:fadeUp .6s .1s ease both; }
  .success-box { background:var(--surface); border:1px solid var(--border); padding:36px 40px; max-width:520px; width:100%; text-align:left; position:relative; animation:fadeUp .6s .2s ease both; }
  .success-box::before { content:''; position:absolute; top:0; left:0; right:0; height:3px; background:linear-gradient(90deg,var(--accent),var(--accent2)); }
  .success-box h3 { font-family:'Syne',sans-serif; font-size:1.2rem; font-weight:800; margin-bottom:8px; }
  .success-box p { color:var(--muted); font-size:.78rem; line-height:1.7; margin-bottom:20px; }
  .what-next { list-style:none; }
  .what-next li { font-size:.75rem; color:var(--muted); padding:8px 0; border-bottom:1px solid var(--border); display:flex; align-items:flex-start; gap:10px; }
  .what-next li .num { color:var(--accent); font-family:'Syne',sans-serif; font-weight:800; font-size:.9rem; min-width:20px; }
  .success-back { margin-top:32px; color:var(--muted); font-size:.72rem; text-decoration:none; border-bottom:1px solid var(--border); padding-bottom:2px; cursor:pointer; animation:fadeUp .6s .3s ease both; }
  .success-back:hover { color:var(--accent); border-color:var(--accent); }

  .form-section { max-width:640px; margin:0 auto; }
  .intake-form { background:var(--card); border:1px solid var(--border); padding:48px; position:relative; }
  .intake-form::before { content:''; position:absolute; top:0; left:0; right:0; height:3px; background:linear-gradient(90deg,var(--accent),var(--accent2),var(--accent3)); }
  .form-title { font-family:'Syne',sans-serif; font-size:1.5rem; font-weight:800; margin-bottom:8px; }
  .form-sub { color:var(--muted); font-size:.75rem; margin-bottom:36px; line-height:1.6; }
  .field { margin-bottom:20px; }
  .field label { display:block; font-size:.65rem; letter-spacing:.12em; color:var(--muted); margin-bottom:8px; }
  .field input,.field select,.field textarea { width:100%; background:var(--surface); border:1px solid var(--border); color:var(--text); padding:12px 16px; font-family:'DM Mono',monospace; font-size:.8rem; outline:none; transition:border-color .2s; appearance:none; }
  .field input:focus,.field select:focus,.field textarea:focus { border-color:var(--accent); }
  .field textarea { min-height:100px; resize:vertical; }
  .field select option { background:var(--surface); }
  .field-row { display:grid; grid-template-columns:1fr 1fr; gap:16px; }
  .submit-btn { width:100%; background:var(--accent); color:#000; border:none; padding:16px; font-family:'Syne',sans-serif; font-size:.9rem; font-weight:700; letter-spacing:.05em; cursor:pointer; transition:all .2s; margin-top:8px; clip-path:polygon(0 0,calc(100% - 12px) 0,100% 12px,100% 100%,12px 100%,0 calc(100% - 12px)); }
  .submit-btn:hover { background:#d9ff5a; }
  .form-note { font-size:.65rem; color:var(--muted); text-align:center; margin-top:16px; line-height:1.6; }
  .intake-success { display:none; text-align:center; padding:40px; }

  .marquee-wrap { overflow:hidden; border-top:1px solid var(--border); border-bottom:1px solid var(--border); padding:14px 0; background:var(--surface); }
  .marquee-track { display:flex; gap:48px; animation:marquee 20s linear infinite; width:max-content; }
  .marquee-item { font-family:'Syne',sans-serif; font-size:.7rem; font-weight:700; letter-spacing:.15em; color:var(--muted); white-space:nowrap; display:flex; align-items:center; gap:12px; }
  .marquee-item span { color:var(--accent); }
  @keyframes marquee { from{transform:translateX(0)} to{transform:translateX(-50%)} }

  footer { border-top:1px solid var(--border); padding:32px 48px; display:flex; justify-content:space-between; align-items:center; font-size:.68rem; color:var(--muted); }
  footer a { color:var(--muted); text-decoration:none; }
  footer a:hover { color:var(--accent); }

  @media(max-width:768px){
    nav{padding:16px 24px;}
    .nav-links{display:none;}
    .hero{grid-template-columns:1fr;padding:48px 24px;}
    .hero-visual{display:none;}
    .section{padding:64px 24px;}
    .stats-bar{padding:24px;flex-wrap:wrap;gap:24px;}
    .intake-form{padding:32px 24px;}
    .field-row{grid-template-columns:1fr;}
    footer{flex-direction:column;gap:12px;text-align:center;}
    .steps{grid-template-columns:1fr;}
    .step{border-right:none;border-bottom:1px solid var(--border);}
    .delivery-steps{grid-template-columns:1fr 1fr;gap:24px;}
    .d-step::after{display:none;}
    .modal{padding:32px 24px;}
  }
</style>
</head>
<body>

<div class="cursor" id="cursor"></div>
<div class="cursor-ring" id="cursorRing"></div>

<!-- CHECKOUT MODAL -->
<div class="modal-overlay" id="checkoutModal">
  <div class="modal">
    <button class="modal-close" onclick="closeModal()">✕</button>
    <div class="modal-pkg-name" id="modalPkgName">CRM + Lead Capture</div>
    <div class="modal-price" id="modalPrice">$500 <sub>flat</sub></div>
    <ul class="modal-includes">
      <li>Done-for-you automation build</li>
      <li>Your template delivered instantly after payment</li>
      <li>Step-by-step setup guide included</li>
      <li>14 days of email support</li>
      <li>Loom video walkthrough</li>
    </ul>
    <div class="modal-field">
      <label>YOUR NAME</label>
      <input type="text" id="checkoutName" placeholder="First Last" />
    </div>
    <div class="modal-field">
      <label>EMAIL — YOUR TEMPLATE GOES HERE</label>
      <input type="email" id="checkoutEmail" placeholder="you@example.com" />
    </div>
    <button class="pay-btn" onclick="handleCheckout()">Pay & Get Instant Access ⚡</button>
    <div class="stripe-note">🔒 Secure checkout · Template delivered automatically</div>
  </div>
</div>

<!-- SUCCESS SCREEN -->
<div class="success-screen" id="successScreen">
  <div class="success-loop">LOOP<span style="color:var(--text)">LAB</span></div>
  <div class="success-tagline">// YOU'RE IN THE LOOP</div>
  <div class="success-box">
    <h3>⚡ Payment confirmed. You're live.</h3>
    <p>Your automation template is on its way to <strong id="confirmedEmail" style="color:var(--accent)"></strong>. Check your inbox — it should arrive within a few minutes (check spam if you don't see it).</p>
    <ul class="what-next">
      <li><span class="num">1</span> Open the email from hello@looplab.studio</li>
      <li><span class="num">2</span> Download your automation template + setup guide</li>
      <li><span class="num">3</span> Watch the Loom walkthrough (under 10 min)</li>
      <li><span class="num">4</span> Replace the [PLACEHOLDER] fields with your info</li>
      <li><span class="num">5</span> Activate your workflow — you're running on loop</li>
    </ul>
  </div>
  <span class="success-back" onclick="closeSuccess()">← Back to LoopLab</span>
</div>

<!-- NAV -->
<nav>
  <div class="logo">Loop<span>Lab</span><sub>™</sub></div>
  <div class="nav-links">
    <a href="#packages">Packages</a>
    <a href="#how-it-works">How It Works</a>
    <a href="#delivery">Delivery</a>
    <a href="#contact">Contact</a>
  </div>
  <a href="#packages" class="nav-cta">Get Started →</a>
</nav>

<!-- HERO -->
<section class="hero">
  <div class="hero-left">
    <div class="hero-badge">⚡ Automation Studio · Dallas, TX</div>
    <h1>
      <span class="strike">Manual Work</span>
      Build Smarter.
      <em>Make Money in Your Sleep.</em>
    </h1>
    <p class="hero-sub">
      LoopLab builds custom automation workflows that eliminate busywork, capture leads, and keep your business running 24/7. Pay once. Download your template. Go live in an hour.
    </p>
    <div class="hero-actions">
      <a href="#packages" class="btn-primary">View Packages →</a>
      <a href="#delivery" class="btn-ghost">See How Delivery Works</a>
    </div>
  </div>
  <div class="hero-visual">
    <div class="flow-card active">
      <span class="node-label">TRIGGER</span>
      <div class="node-title">Client pays via Stripe</div>
      <div class="status-dot"></div>
    </div>
    <div class="flow-connector"></div>
    <div class="flow-card">
      <span class="node-label">ACTION</span>
      <div class="node-title">Webhook fires instantly</div>
    </div>
    <div class="flow-connector"></div>
    <div class="flow-card">
      <span class="node-label">ACTION</span>
      <div class="node-title">Template auto-selected by package</div>
    </div>
    <div class="flow-connector"></div>
    <div class="flow-card">
      <span class="node-label">ACTION</span>
      <div class="node-title">Email + template delivered</div>
    </div>
    <div class="flow-connector"></div>
    <div class="flow-card">
      <span class="node-label">COMPLETE</span>
      <div class="node-title">Client sets up. Loop runs. ✓</div>
    </div>
  </div>
</section>

<!-- MARQUEE -->
<div class="marquee-wrap">
  <div class="marquee-track">
    <div class="marquee-item">CRM AUTOMATION <span>✦</span></div>
    <div class="marquee-item">LEAD CAPTURE <span>✦</span></div>
    <div class="marquee-item">EMAIL SEQUENCES <span>✦</span></div>
    <div class="marquee-item">SMS DRIPS <span>✦</span></div>
    <div class="marquee-item">APPOINTMENT FLOWS <span>✦</span></div>
    <div class="marquee-item">SOCIAL SCHEDULING <span>✦</span></div>
    <div class="marquee-item">ZAPIER · MAKE · N8N <span>✦</span></div>
    <div class="marquee-item">INSTANT DELIVERY <span>✦</span></div>
    <div class="marquee-item">CRM AUTOMATION <span>✦</span></div>
    <div class="marquee-item">LEAD CAPTURE <span>✦</span></div>
    <div class="marquee-item">EMAIL SEQUENCES <span>✦</span></div>
    <div class="marquee-item">SMS DRIPS <span>✦</span></div>
    <div class="marquee-item">APPOINTMENT FLOWS <span>✦</span></div>
    <div class="marquee-item">SOCIAL SCHEDULING <span>✦</span></div>
    <div class="marquee-item">ZAPIER · MAKE · N8N <span>✦</span></div>
    <div class="marquee-item">INSTANT DELIVERY <span>✦</span></div>
  </div>
</div>

<!-- STATS -->
<div class="stats-bar">
  <div class="stat"><div class="stat-num">2min</div><div class="stat-label">TEMPLATE DELIVERY</div></div>
  <div class="stat"><div class="stat-num">$500</div><div class="stat-label">STARTING PRICE</div></div>
  <div class="stat"><div class="stat-num">100%</div><div class="stat-label">AUTOMATED DELIVERY</div></div>
  <div class="stat"><div class="stat-num">∞</div><div class="stat-label">LOOPS RUNNING</div></div>
</div>

<!-- HOW DELIVERY WORKS -->
<section class="delivery-strip" id="delivery">
  <div class="delivery-strip-inner">
    <span class="section-tag">// ZERO MANUAL WORK ON YOUR END</span>
    <div class="delivery-title">You get paid. <span>We deliver automatically.</span></div>
    <p class="delivery-sub">The entire fulfillment process is automated. Once you check out, a webhook fires and your template arrives in your inbox — no waiting, no back-and-forth.</p>
    <div class="delivery-steps">
      <div class="d-step active">
        <div class="d-icon">💳</div>
        <div class="d-label">You pay</div>
        <div class="d-desc">Secure Stripe checkout</div>
      </div>
      <div class="d-step active">
        <div class="d-icon">⚡</div>
        <div class="d-label">Webhook fires</div>
        <div class="d-desc">Stripe notifies n8n instantly</div>
      </div>
      <div class="d-step active">
        <div class="d-icon">🎯</div>
        <div class="d-label">Package matched</div>
        <div class="d-desc">Right template auto-selected</div>
      </div>
      <div class="d-step active">
        <div class="d-icon">📬</div>
        <div class="d-label">Email sent</div>
        <div class="d-desc">Template + Loom delivered</div>
      </div>
      <div class="d-step active">
        <div class="d-icon">🔁</div>
        <div class="d-label">You're live</div>
        <div class="d-desc">Set up in under an hour</div>
      </div>
    </div>
  </div>
</section>

<!-- PACKAGES -->
<section class="section" id="packages">
  <span class="section-tag">// PICK YOUR PACKAGE</span>
  <h2 class="section-title">Pay once. <span>Download. Run forever.</span></h2>
  <div class="packages-grid">

    <div class="pkg-card">
      <span class="pkg-icon">🎯</span>
      <div class="pkg-name">CRM + Lead Capture</div>
      <p class="pkg-desc">Stop losing leads to spreadsheets. A fully automated pipeline from form submission to CRM entry to follow-up task.</p>
      <ul class="pkg-features">
        <li>Lead form → CRM auto-entry</li>
        <li>Auto-tag & segment contacts</li>
        <li>Instant lead notification</li>
        <li>Follow-up task creation</li>
        <li>HubSpot, GHL, Airtable ready</li>
      </ul>
      <div class="pkg-price">$500 <sub>flat</sub></div>
      <button class="pkg-cta" onclick="openModal('CRM + Lead Capture','$500',500)">Buy & Get Instant Access →</button>
    </div>

    <div class="pkg-card featured">
      <div class="featured-badge">MOST POPULAR</div>
      <span class="pkg-icon">📬</span>
      <div class="pkg-name">Email + SMS Drip Sequences</div>
      <p class="pkg-desc">A 10-step nurture sequence that warms up cold leads and converts them — while you're completely offline.</p>
      <ul class="pkg-features">
        <li>5–10 step drip sequence</li>
        <li>Conditional logic branches</li>
        <li>Email + SMS combined flows</li>
        <li>Unsubscribe handling built in</li>
        <li>Mailchimp, ActiveCampaign, Twilio</li>
      </ul>
      <div class="pkg-price">$800 <sub>flat</sub></div>
      <button class="pkg-cta" onclick="openModal('Email + SMS Drip Sequences','$800',800)">Buy & Get Instant Access →</button>
    </div>

    <div class="pkg-card">
      <span class="pkg-icon">📅</span>
      <div class="pkg-name">Appointment Booking Flows</div>
      <p class="pkg-desc">Book more, miss less. Confirmations, reminders, and no-show re-booking — all automatic.</p>
      <ul class="pkg-features">
        <li>Booking → calendar sync</li>
        <li>Auto-confirmation emails + texts</li>
        <li>24hr & 1hr reminders</li>
        <li>No-show re-booking flow</li>
        <li>Calendly, GHL, Cal.com ready</li>
      </ul>
      <div class="pkg-price">$750 <sub>flat</sub></div>
      <button class="pkg-cta" onclick="openModal('Appointment Booking Flows','$750',750)">Buy & Get Instant Access →</button>
    </div>

    <div class="pkg-card">
      <span class="pkg-icon">📲</span>
      <div class="pkg-name">Social Media Scheduling</div>
      <p class="pkg-desc">Fill a content calendar once a week. Posts go live automatically across every platform, every time.</p>
      <ul class="pkg-features">
        <li>Content calendar → auto-post</li>
        <li>Multi-platform publishing</li>
        <li>Platform-specific formatting</li>
        <li>Repurpose content across channels</li>
        <li>Buffer, Airtable, Make ready</li>
      </ul>
      <div class="pkg-price">$600 <sub>flat</sub></div>
      <button class="pkg-cta" onclick="openModal('Social Media Scheduling','$600',600)">Buy & Get Instant Access →</button>
    </div>

  </div>
  <p style="text-align:center;color:var(--muted);font-size:.72rem;margin-top:32px;">
    Need multiple automations? Bundle pricing available. <a href="#contact" style="color:var(--accent);text-decoration:none;">Ask about it →</a>
  </p>
</section>

<!-- HOW IT WORKS -->
<section class="section how-section" id="how-it-works">
  <span class="section-tag">// THE PROCESS</span>
  <h2 class="section-title">From checkout <span>to live in an hour.</span></h2>
  <div class="steps">
    <div class="step">
      <div class="step-num">01</div>
      <div class="step-title">Pick your package</div>
      <p class="step-desc">Choose the automation that fits your business. Click buy — checkout takes 60 seconds via Stripe.</p>
    </div>
    <div class="step">
      <div class="step-num">02</div>
      <div class="step-title">Check your inbox</div>
      <p class="step-desc">Your template, setup guide, and Loom walkthrough video arrive automatically — usually within 2 minutes.</p>
    </div>
    <div class="step">
      <div class="step-num">03</div>
      <div class="step-title">Fill in your info</div>
      <p class="step-desc">Replace the [PLACEHOLDER] fields with your business details. Takes about 15 minutes.</p>
    </div>
    <div class="step">
      <div class="step-num">04</div>
      <div class="step-title">Activate & go live</div>
      <p class="step-desc">Import the workflow, connect your tools, hit activate. Your business runs on loop from here.</p>
    </div>
  </div>
</section>

<!-- CUSTOM PROJECT CONTACT -->
<section class="section" id="contact">
  <div class="form-section">
    <span class="section-tag" style="text-align:center;display:block;">// NEED SOMETHING CUSTOM?</span>
    <h2 class="section-title" style="text-align:center;margin:0 auto 48px;">Got a bigger<br><span>automation idea?</span></h2>
    <div class="intake-form">
      <div id="formContent">
        <div class="form-title">Custom Project Inquiry</div>
        <p class="form-sub">Not sure which package fits, need multiple automations, or have a workflow that's totally custom? Tell us about it and we'll scope it out.</p>
        <div class="field-row">
          <div class="field">
            <label>YOUR NAME</label>
            <input type="text" id="fname" placeholder="First Last" />
          </div>
          <div class="field">
            <label>BUSINESS NAME</label>
            <input type="text" id="biz" placeholder="Acme Co." />
          </div>
        </div>
        <div class="field-row">
          <div class="field">
            <label>EMAIL</label>
            <input type="email" id="email" placeholder="you@example.com" />
          </div>
          <div class="field">
            <label>PHONE (OPTIONAL)</label>
            <input type="tel" id="phone" placeholder="(555) 000-0000" />
          </div>
        </div>
        <div class="field">
          <label>TOOLS YOU'RE ALREADY USING</label>
          <input type="text" id="tools" placeholder="e.g. HubSpot, Mailchimp, Calendly, Google Sheets..." />
        </div>
        <div class="field">
          <label>DESCRIBE YOUR AUTOMATION PROBLEM</label>
          <textarea id="details" placeholder="What's slipping through the cracks? What do you wish ran automatically?"></textarea>
        </div>
        <button class="submit-btn" onclick="handleInquiry()">Send My Project Inquiry ⚡</button>
        <p class="form-note">No commitment — we'll scope everything and send you a flat-rate quote within 24 hours.</p>
      </div>
      <div class="intake-success" id="intakeSuccess">
        <div style="font-size:2rem;margin-bottom:16px;">⚡</div>
        <div style="font-family:'Syne',sans-serif;font-size:1.3rem;font-weight:800;margin-bottom:8px;">Message received.</div>
        <p style="color:var(--muted);font-size:.78rem;line-height:1.7;">We'll have a custom quote in your inbox within 24 hours. Keep an eye out for hello@looplab.studio.</p>
      </div>
    </div>
  </div>
</section>

<footer>
  <div class="logo" style="font-size:1rem;">Loop<span style="color:var(--accent)">Lab</span></div>
  <div>© 2025 LoopLab. All rights reserved.</div>
  <div><a href="mailto:hello@looplab.studio">hello@looplab.studio</a></div>
</footer>

<script>
// Custom cursor
const cursor = document.getElementById('cursor');
const ring = document.getElementById('cursorRing');
let mx=0,my=0,rx=0,ry=0;
document.addEventListener('mousemove',e=>{
  mx=e.clientX;my=e.clientY;
  cursor.style.left=mx-6+'px';cursor.style.top=my-6+'px';
});
(function animRing(){rx+=(mx-rx-18)*.12;ry+=(my-ry-18)*.12;ring.style.left=rx+'px';ring.style.top=ry+'px';requestAnimationFrame(animRing);})();

// Flow card animation
const cards=document.querySelectorAll('.flow-card');
let active=0;
setInterval(()=>{cards.forEach(c=>c.classList.remove('active'));active=(active+1)%cards.length;cards[active].classList.add('active');},1800);

// Checkout modal
let currentPkg='';
function openModal(name,price,amount){
  currentPkg=name;
  document.getElementById('modalPkgName').textContent=name;
  document.getElementById('modalPrice').innerHTML=price+'<sub> flat</sub>';
  document.getElementById('checkoutModal').classList.add('open');
}
function closeModal(){document.getElementById('checkoutModal').classList.remove('open');}
document.getElementById('checkoutModal').addEventListener('click',e=>{if(e.target===document.getElementById('checkoutModal'))closeModal();});

// Checkout handler — connects to your Stripe + n8n webhook
function handleCheckout(){
  const name=document.getElementById('checkoutName').value.trim();
  const email=document.getElementById('checkoutEmail').value.trim();
  if(!name||!email){alert('Please enter your name and email.');return;}
  if(!email.includes('@')){alert('Please enter a valid email.');return;}

  // LIVE SETUP INSTRUCTIONS:
  // 1. Create a Stripe Payment Link for each package at stripe.com/payment-links
  // 2. Replace the URLs below with your actual Stripe payment links
  // 3. Stripe will redirect back to this page with ?success=true after payment
  // 4. In Stripe Dashboard > Webhooks, add your n8n webhook URL to listen for checkout.session.completed
  // 5. In n8n, use the Stripe Trigger node → IF node to match product → Gmail node to send template

  const stripeLinks = {
    'CRM + Lead Capture':        'https://buy.stripe.com/YOUR_CRM_LINK',
    'Email + SMS Drip Sequences':'https://buy.stripe.com/YOUR_DRIP_LINK',
    'Appointment Booking Flows': 'https://buy.stripe.com/YOUR_BOOKING_LINK',
    'Social Media Scheduling':   'https://buy.stripe.com/YOUR_SOCIAL_LINK',
  };

  // Pre-fill Stripe with the customer email using the prefill param
  const baseUrl = stripeLinks[currentPkg] || '#';
  const stripeUrl = baseUrl + '?prefilled_email=' + encodeURIComponent(email) + '&client_reference_id=' + encodeURIComponent(name);

  // DEMO: Show success screen (remove this block once Stripe links are live)
  document.getElementById('confirmedEmail').textContent=email;
  closeModal();
  document.getElementById('successScreen').classList.add('open');
  document.body.style.overflow='hidden';

  // PRODUCTION: Uncomment the line below and remove the demo block above
  // window.location.href = stripeUrl;
}

// Check for Stripe redirect back with ?success=true
window.addEventListener('DOMContentLoaded',()=>{
  const params=new URLSearchParams(window.location.search);
  if(params.get('success')==='true'){
    const email=params.get('email')||'your inbox';
    document.getElementById('confirmedEmail').textContent=email;
    document.getElementById('successScreen').classList.add('open');
    document.body.style.overflow='hidden';
    window.history.replaceState({},'',window.location.pathname);
  }
});

function closeSuccess(){
  document.getElementById('successScreen').classList.remove('open');
  document.body.style.overflow='';
}

// Custom inquiry form
function handleInquiry(){
  const email=document.getElementById('email').value;
  const name=document.getElementById('fname').value;
  if(!name||!email){alert('Please fill in your name and email.');return;}
  document.getElementById('formContent').style.display='none';
  document.getElementById('intakeSuccess').style.display='block';
}
</script>
</body>
</html>
