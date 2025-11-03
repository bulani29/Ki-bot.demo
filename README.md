<!DOCTYPE html>
<html lang="de">
<head>
  <meta charset="utf-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1" />
  <title>BetGalaxy – Online Casino & Sportwetten</title>
  <meta name="description" content="BetGalaxy – Exklusive Slots, Live-Casino und Sportwetten. Sichere dir 100 % Bonus bis zu 500 € + 150 Freispiele. Schnell, sicher, seriös.">
  <link rel="preconnect" href="https://fonts.googleapis.com">
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
  <link href="https://fonts.googleapis.com/css2?family=Montserrat:wght@600;700&family=Poppins:wght@400;500&display=swap" rel="stylesheet">
  <style>
    :root{
      --bg:#0b0b0d;
      --bg-soft:#111115;
      --text:#f7f7f8;
      --muted:#c8c8cf;
      --gold:#ffd700;
      --gold-strong:#f0c200;
      --card:#141418;
      --stroke:#1f1f25;
      --success:#44d28b;
    }
    *{box-sizing:border-box}
    html,body{margin:0;background:var(--bg);color:var(--text);font-family:Poppins,system-ui,Segoe UI,Roboto,Helvetica,Arial,sans-serif;}
    a{color:inherit;text-decoration:none}
    img{max-width:100%;display:block}
    .container{width:min(1200px,92vw);margin-inline:auto}

    /* Buttons */
    .btn{display:inline-flex;align-items:center;gap:.6rem;padding:.9rem 1.1rem;border-radius:999px;border:1px solid var(--gold);color:#111;background:var(--gold);font-weight:600;
      box-shadow:0 10px 24px rgba(255,215,0,.15);transition:all .2s ease}
    .btn:hover{background:var(--gold-strong)}
    .btn.ghost{background:transparent;color:var(--text);border-color:var(--stroke)}
    .badge{display:inline-flex;gap:.4rem;align-items:center;font-size:.78rem;padding:.35rem .65rem;border-radius:999px;border:1px solid var(--stroke);color:var(--muted)}

    /* Header */
    header{position:sticky;top:0;z-index:50;background:linear-gradient(180deg,rgba(11,11,13,.9),rgba(11,11,13,.6));backdrop-filter:saturate(140%) blur(8px);border-bottom:1px solid rgba(255,255,255,.06)}
    .nav{display:flex;align-items:center;justify-content:space-between;padding:.8rem 0}
    .brand{display:flex;align-items:center;gap:.7rem}
    .brand-logo{width:34px;height:34px;border-radius:10px;background:radial-gradient(60% 60% at 50% 40%,var(--gold),#744);box-shadow:0 8px 20px rgba(255,215,0,.18)}
    .brand h1{font:700 1.05rem/1 Montserrat,system-ui}
    nav ul{display:flex;gap:1rem;list-style:none;margin:0;padding:0}
    nav a{padding:.65rem .85rem;border-radius:10px;color:var(--muted)}
    nav a[aria-current="page"], nav a:hover{color:var(--text);background:var(--card)}
    .nav-cta{display:flex;gap:.6rem;align-items:center}
    .hide-mobile{display:none}

    /* Hero */
    .hero{position:relative;overflow:hidden;border-bottom:1px solid var(--stroke)}
    .hero::before{content:"";position:absolute;inset:-20%;background:radial-gradient(70% 50% at 60% 0%,rgba(255,215,0,.18),transparent 60%),
      radial-gradient(50% 40% at 80% 40%,rgba(255,215,0,.14),transparent 60%),
      radial-gradient(60% 40% at 20% 20%,rgba(255,255,255,.055),transparent 60%);
      filter:blur(30px);opacity:.9;z-index:0}
    .hero-inner{position:relative;z-index:1;padding:4.2rem 0 3.2rem;display:grid;gap:2rem}
    .eyebrow{letter-spacing:.1em;text-transform:uppercase;font:600 .8rem/1 Montserrat;color:var(--muted)}
    h2{font:700 clamp(1.8rem,3.2vw,3rem)/1.1 Montserrat;margin:.3rem 0 1rem}
    .lead{color:var(--muted);max-width:60ch}
    .cta-row{display:flex;gap:.8rem;flex-wrap:wrap;margin-top:1.2rem}
    .hero-card{border:1px solid var(--stroke);background:linear-gradient(180deg,var(--card),#0e0e12);border-radius:20px;padding:1rem;display:flex;align-items:center;gap:.8rem;flex-wrap:wrap}

    /* Footer */
    footer{padding:2.2rem 0;color:var(--muted)}
    .footer-grid{display:grid;gap:1.2rem;grid-template-columns:1fr}
    .foot-col h5{font:600 1rem/1 Montserrat;color:var(--text);margin:0 0 .6rem}
    .legal{margin-top:1rem;border-top:1px solid var(--stroke);padding-top:1rem;font-size:.85rem}

    @media(min-width:860px){
      .hide-mobile{display:initial}
      .hero-inner{grid-template-columns:1.4fr 1fr;align-items:center;padding:5.2rem 0 4rem}
      .footer-grid{grid-template-columns:1.2fr .8fr .8fr}
    }
  </style>
</head>
<body>
  <header>
    <div class="container nav">
      <a class="brand" href="#" aria-label="BetGalaxy Startseite">
        <div class="brand-logo" aria-hidden="true"></div>
        <h1>BetGalaxy</h1>
      </a>
      <nav class="hide-mobile">
        <ul>
          <li><a href="#" aria-current="page">Start</a></li>
          <li><a href="#casino">Casino</a></li>
          <li><a href="#live">Live-Casino</a></li>
          <li><a href="#sports">Sportwetten</a></li>
          <li><a href="#promos">Aktionen</a></li>
          <li><a href="#help">Hilfe</a></li>
        </ul>
      </nav>
      <div class="nav-cta">
        <a class="btn ghost" href="#login">Login</a>
        <a class="btn" href="#signup">Jetzt registrieren</a>
      </div>
    </div>
  </header>

  <section class="hero">
    <div class="container hero-inner">
      <div>
        <div class="eyebrow">Exklusive Spiele • Schnelle Auszahlungen</div>
        <h2>Willkommen bei BetGalaxy – Exklusive Slots, Live-Casino & Sportwetten</h2>
        <p class="lead">Sichere dir den <b>100 % Willkommensbonus bis zu 500 €</b> + 150 Freispiele. Spiele die besten Casino-Titel und erlebe echtes Live-Gaming in HD – seriös, schnell und mobil-optimiert.</p>
        <div class="cta-row">
          <a href="#signup" class="btn">Jetzt registrieren</a>
          <a href="#casino" class="btn ghost">Spiele entdecken</a>
          <span class="badge">💻 Desktop • 📱 Mobil</span>
        </div>
        <div class="hero-card">
          <span class="badge">1 Konto</span>
          <span class="badge">2 Einzahlen</span>
          <span class="badge">3 Spielen</span>
          <span class="badge">4 Auszahlen</span>
        </div>
      </div>
      <div aria-hidden="true">
        <div class="hero-card" style="height:100%;justify-content:center;text-align:center;">
          <b>Hero-Visual / Spiel-Screenshot</b>
        </div>
      </div>
    </div>
  </section>

  <footer id="help">
    <div class="container footer-grid">
      <div class="foot-col">
        <h5>BetGalaxy</h5>
        <p class="muted">Die Galaxie der besten Casino-Erlebnisse: Slots, Live-Dealer und Sportwetten – alles an einem Ort.</p>
      </div>
      <div class="foot-col">
        <h5>Rechtliches</h5>
        <p><a href="#">AGB</a> · <a href="#">Datenschutz</a> · <a href="#">Verantwortungsvolles Spielen</a></p>
        <p><a href="#">Lizenz &amp; Anbieter</a></p>
      </div>
      <div class="foot-col">
        <h5>Support</h5>
        <p><a href="#">FAQ</a> · <a href="#">Kontakt</a> · <a href="#">Live-Chat</a></p>
        <p class="muted">Support 24/7</p>
      </div>
    </div>
    <div class="container legal">
      <p>© <span id="year"></span> BetGalaxy. Spielen ab 18. Glücksspiel kann süchtig machen. Bitte spiele verantwortungsvoll.</p>
    </div>
  </footer>

  <script>
    document.getElementById('year').textContent = new Date().getFullYear();
  </script>
</body>
</html>
