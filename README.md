<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>FTTH Field Tools — As-Built Software Built on Site, Lagos</title>
<link rel="preconnect" href="https://fonts.googleapis.com">
<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
<link href="https://fonts.googleapis.com/css2?family=Space+Grotesk:wght@400;500;600;700&family=IBM+Plex+Sans:wght@400;500;600&family=IBM+Plex+Mono:wght@400;500&display=swap" rel="stylesheet">
<style>
  :root{
    --conduit:#0B1220;
    --panel:#121B2C;
    --panel-light:#18233A;
    --fiber-cyan:#4DE8D4;
    --fiber-cyan-dim:rgba(77,232,212,0.16);
    --splice-amber:#F2A93C;
    --text-primary:#EAF2F4;
    --text-muted:#8592AD;
    --hairline:rgba(234,242,244,0.10);
  }

  *{box-sizing:border-box; margin:0; padding:0;}

  html{scroll-behavior:smooth;}

  body{
    background:var(--conduit);
    color:var(--text-primary);
    font-family:'IBM Plex Sans', sans-serif;
    line-height:1.6;
    overflow-x:hidden;
  }

  .display{ font-family:'Space Grotesk', sans-serif; }
  .mono{ font-family:'IBM Plex Mono', monospace; }

  a{ color:inherit; }

  .wrap{
    max-width:1080px;
    margin:0 auto;
    padding:0 28px;
  }

  ::selection{ background:var(--fiber-cyan); color:var(--conduit); }

  .grid-bg{
    position:fixed;
    inset:0;
    background-image:
      linear-gradient(var(--hairline) 1px, transparent 1px),
      linear-gradient(90deg, var(--hairline) 1px, transparent 1px);
    background-size:56px 56px;
    mask-image:radial-gradient(circle at 50% 0%, black 0%, transparent 75%);
    opacity:0.5;
    pointer-events:none;
    z-index:0;
  }

  header{
    position:relative;
    z-index:2;
    display:flex;
    align-items:center;
    justify-content:space-between;
    padding:26px 28px;
    max-width:1080px;
    margin:0 auto;
  }
  .brand{
    display:flex;
    align-items:center;
    gap:10px;
    font-family:'Space Grotesk', sans-serif;
    font-weight:600;
    font-size:15px;
    letter-spacing:0.02em;
  }
  .brand-mark{
    width:10px; height:10px;
    border-radius:50%;
    background:var(--fiber-cyan);
    box-shadow:0 0 12px 2px var(--fiber-cyan);
    flex-shrink:0;
  }
  header nav a{
    color:var(--text-muted);
    text-decoration:none;
    font-size:14px;
    margin-left:28px;
    transition:color 0.2s ease;
  }
  header nav a:hover{ color:var(--fiber-cyan); }

  .hero{
    position:relative;
    z-index:2;
    padding:88px 0 110px;
  }
  .eyebrow{
    display:inline-flex;
    align-items:center;
    gap:8px;
    font-family:'IBM Plex Mono', monospace;
    font-size:12.5px;
    letter-spacing:0.14em;
    color:var(--fiber-cyan);
    border:1px solid rgba(77,232,212,0.3);
    background:var(--fiber-cyan-dim);
    padding:6px 12px;
    border-radius:100px;
    margin-bottom:28px;
  }
  .eyebrow::before{
    content:"";
    width:6px; height:6px;
    border-radius:50%;
    background:var(--fiber-cyan);
    animation:pulse-dot 1.8s ease-in-out infinite;
  }
  @keyframes pulse-dot{
    0%,100%{ opacity:1; }
    50%{ opacity:0.25; }
  }

  h1{
    font-family:'Space Grotesk', sans-serif;
    font-weight:600;
    font-size:clamp(34px, 5.2vw, 60px);
    line-height:1.08;
    letter-spacing:-0.01em;
    max-width:800px;
  }
  h1 .accent{ color:var(--fiber-cyan); }

  .hero-sub{
    max-width:560px;
    color:var(--text-muted);
    font-size:17px;
    margin-top:24px;
  }

  .hero-actions{
    display:flex;
    align-items:center;
    gap:20px;
    margin-top:38px;
    flex-wrap:wrap;
  }

  .btn-primary{
    display:inline-flex;
    align-items:center;
    gap:10px;
    background:var(--fiber-cyan);
    color:var(--conduit);
    font-weight:600;
    font-size:15px;
    text-decoration:none;
    padding:14px 24px;
    border-radius:8px;
    transition:transform 0.15s ease, box-shadow 0.15s ease;
    box-shadow:0 0 0 0 rgba(77,232,212,0.5);
  }
  .btn-primary:hover{
    transform:translateY(-2px);
    box-shadow:0 8px 24px -6px rgba(77,232,212,0.5);
  }

  .btn-ghost{
    color:var(--text-muted);
    text-decoration:none;
    font-size:14.5px;
    font-family:'IBM Plex Mono', monospace;
    border-bottom:1px dashed var(--hairline);
    padding-bottom:2px;
    transition:color 0.2s ease, border-color 0.2s ease;
  }
  .btn-ghost:hover{ color:var(--text-primary); border-color:var(--text-muted); }

  .readout{
    margin-top:64px;
    display:grid;
    grid-template-columns:repeat(3, 1fr);
    border-top:1px solid var(--hairline);
    border-bottom:1px solid var(--hairline);
    max-width:640px;
  }
  .readout div{
    padding:16px 20px 16px 0;
    border-right:1px solid var(--hairline);
  }
  .readout div:last-child{ border-right:none; }
  .readout .k{
    font-family:'IBM Plex Mono', monospace;
    font-size:11px;
    letter-spacing:0.08em;
    color:var(--text-muted);
    text-transform:uppercase;
  }
  .readout .v{
    font-family:'Space Grotesk', sans-serif;
    font-size:20px;
    font-weight:600;
    color:var(--text-primary);
    margin-top:6px;
  }

  section{
    position:relative;
    z-index:2;
  }
  .section-head{
    max-width:620px;
    margin-bottom:56px;
  }
  .section-tag{
    font-family:'IBM Plex Mono', monospace;
    font-size:12px;
    letter-spacing:0.14em;
    color:var(--fiber-cyan);
    text-transform:uppercase;
    margin-bottom:14px;
    display:block;
  }
  h2{
    font-family:'Space Grotesk', sans-serif;
    font-weight:600;
    font-size:clamp(26px, 3.4vw, 36px);
    letter-spacing:-0.01em;
  }
  .section-head p{
    color:var(--text-muted);
    margin-top:14px;
    font-size:16px;
  }

  .problem{ padding:60px 0 100px; }
  .problem-grid{
    display:grid;
    grid-template-columns:1fr 1fr;
    gap:1px;
    background:var(--hairline);
    border:1px solid var(--hairline);
    border-radius:14px;
    overflow:hidden;
  }
  .problem-cell{
    background:var(--panel);
    padding:28px;
  }
  .problem-cell .num{
    font-family:'IBM Plex Mono', monospace;
    font-size:12px;
    color:var(--splice-amber);
    letter-spacing:0.08em;
  }
  .problem-cell h3{
    font-family:'Space Grotesk', sans-serif;
    font-size:18px;
    font-weight:600;
    margin-top:10px;
  }
  .problem-cell p{
    color:var(--text-muted);
    font-size:14.5px;
    margin-top:8px;
  }

  .tools{
    padding:40px 0 120px;
  }
  .route-col{
    position:relative;
    display:grid;
    grid-template-columns:56px 1fr;
    gap:0;
  }
  .route-line-wrap{
    position:relative;
    display:flex;
    justify-content:center;
  }
  .route-line{
    position:absolute;
    top:8px;
    bottom:8px;
    width:2px;
    background:linear-gradient(var(--hairline), var(--hairline));
    background-color:var(--hairline);
  }
  .route-line::after{
    content:"";
    position:absolute;
    left:-3px;
    top:0;
    width:8px; height:8px;
    border-radius:50%;
    background:var(--fiber-cyan);
    box-shadow:0 0 10px 3px var(--fiber-cyan-dim), 0 0 4px 1px var(--fiber-cyan);
    animation:travel-pulse 5s linear infinite;
  }
  @keyframes travel-pulse{
    0%{ top:0%; opacity:0; }
    5%{ opacity:1; }
    95%{ opacity:1; }
    100%{ top:100%; opacity:0; }
  }

  .tool-node{
    position:relative;
    z-index:2;
    width:14px; height:14px;
    border-radius:50%;
    background:var(--conduit);
    border:2px solid var(--fiber-cyan);
    margin-top:38px;
  }

  .tool-card{
    background:var(--panel);
    border:1px solid var(--hairline);
    border-radius:14px;
    padding:28px 28px 26px;
    margin-bottom:24px;
    transition:border-color 0.2s ease, transform 0.2s ease;
  }
  .tool-card:hover{
    border-color:rgba(77,232,212,0.35);
    transform:translateX(4px);
  }
  .tool-tag{
    font-family:'IBM Plex Mono', monospace;
    font-size:11.5px;
    letter-spacing:0.06em;
    color:var(--splice-amber);
    background:rgba(242,169,60,0.1);
    border:1px solid rgba(242,169,60,0.25);
    padding:4px 9px;
    border-radius:5px;
    display:inline-block;
  }
  .tool-card h3{
    font-family:'Space Grotesk', sans-serif;
    font-size:21px;
    font-weight:600;
    margin-top:14px;
  }
  .tool-card > p{
    color:var(--text-muted);
    font-size:15px;
    margin-top:10px;
    max-width:560px;
  }
  .tool-specs{
    margin-top:18px;
    display:flex;
    flex-wrap:wrap;
    gap:10px;
  }
  .tool-specs span{
    font-family:'IBM Plex Mono', monospace;
    font-size:12px;
    color:var(--text-muted);
    background:var(--panel-light);
    border:1px solid var(--hairline);
    padding:5px 10px;
    border-radius:6px;
  }

  .why{
    padding:20px 0 110px;
  }
  .why-inner{
    background:var(--panel);
    border:1px solid var(--hairline);
    border-radius:16px;
    padding:44px;
    display:grid;
    grid-template-columns:1.1fr 0.9fr;
    gap:40px;
    align-items:center;
  }
  .why-inner p{
    color:var(--text-muted);
    font-size:16px;
    margin-top:16px;
  }
  .why-inner p + p{ margin-top:12px; }
  .why-stats{
    display:grid;
    gap:18px;
  }
  .why-stats .stat{
    border-left:2px solid var(--fiber-cyan);
    padding-left:16px;
  }
  .why-stats .stat .v{
    font-family:'Space Grotesk', sans-serif;
    font-size:26px;
    font-weight:600;
  }
  .why-stats .stat .k{
    font-family:'IBM Plex Mono', monospace;
    font-size:12px;
    color:var(--text-muted);
    margin-top:2px;
  }

  .contact{
    padding:20px 0 120px;
  }
  .contact-inner{
    border:1px solid var(--hairline);
    border-radius:16px;
    padding:56px 44px;
    text-align:center;
    background:
      radial-gradient(ellipse at 50% 0%, rgba(77,232,212,0.08), transparent 60%),
      var(--panel);
  }
  .contact-inner h2{ max-width:560px; margin:0 auto; }
  .contact-inner p{
    color:var(--text-muted);
    max-width:480px;
    margin:16px auto 0;
    font-size:16px;
  }
  .contact-actions{
    display:flex;
    justify-content:center;
    gap:18px;
    margin-top:32px;
    flex-wrap:wrap;
  }
  .contact-detail{
    margin-top:28px;
    font-family:'IBM Plex Mono', monospace;
    font-size:13.5px;
    color:var(--text-muted);
  }

  footer{
    border-top:1px solid var(--hairline);
    padding:28px 0 50px;
    position:relative;
    z-index:2;
  }
  footer .wrap{
    display:flex;
    justify-content:space-between;
    align-items:center;
    flex-wrap:wrap;
    gap:12px;
  }
  footer p{
    color:var(--text-muted);
    font-size:13px;
    font-family:'IBM Plex Mono', monospace;
  }

  @media (max-width:720px){
    .problem-grid{ grid-template-columns:1fr; }
    .why-inner{ grid-template-columns:1fr; padding:32px 24px; }
    .route-col{ grid-template-columns:30px 1fr; }
    .contact-inner{ padding:40px 24px; }
    .readout{ grid-template-columns:1fr 1fr; }
  }

  @media (prefers-reduced-motion: reduce){
    .route-line::after{ animation:none; }
    .eyebrow::before{ animation:none; }
  }
</style>
</head>
<body>

<div class="grid-bg"></div>

<header>
  <div class="brand"><span class="brand-mark"></span>STONAS&nbsp;FTTH&nbsp;TOOLS</div>
  <nav>
    <a href="#tools">Tools</a>
    <a href="#why">Why</a>
    <a href="#contact">Contact</a>
  </nav>
</header>

<section class="hero">
  <div class="wrap">
    <span class="eyebrow mono">FIELD-BUILT SOFTWARE · LAGOS, NIGERIA</span>
    <h1>As-built documentation, built by someone who's <span class="accent">laid the cable.</span></h1>
    <p class="hero-sub">Four tools born out of real FTTH rollouts across Lagos — for teams tired of messy KMZ files, unverifiable field reports, and as-built maps that take days to draw by hand.</p>
    <div class="hero-actions">
      <a href="#tools" class="btn-primary">See the tools ↓</a>
      <a href="#contact" class="btn-ghost">book a walkthrough</a>
    </div>

    <div class="readout">
      <div>
        <div class="k">Built for</div>
        <div class="v">ISPs &amp; OSP contractors</div>
      </div>
      <div>
        <div class="k">Stack</div>
        <div class="v">QGIS · Flask · Python</div>
      </div>
      <div>
        <div class="k">Tools live</div>
        <div class="v">04</div>
      </div>
    </div>
  </div>
</section>

<section class="problem">
  <div class="wrap">
    <div class="section-head">
      <span class="section-tag">The problem on site</span>
      <h2>Fiber rollout runs at OSP speed. Paperwork doesn't.</h2>
      <p>Every closure, splice and span generates data that has to end up somewhere accurate — and right now, most teams are pushing it through spreadsheets and memory.</p>
    </div>
    <div class="problem-grid">
      <div class="problem-cell">
        <div class="num mono">01</div>
        <h3>As-built exports eat hours</h3>
        <p>Turning a KMZ into a client-ready as-built register still means manual cell-by-cell work, span by span.</p>
      </div>
      <div class="problem-cell">
        <div class="num mono">02</div>
        <h3>Contractor reports can't be trusted</h3>
        <p>Photos get reused, locations get faked, and supervisors find out only after the invoice is signed off.</p>
      </div>
      <div class="problem-cell">
        <div class="num mono">03</div>
        <h3>No one has live visibility</h3>
        <p>Network status lives in someone's head or a WhatsApp group, not somewhere the whole team can check.</p>
      </div>
      <div class="problem-cell">
        <div class="num mono">04</div>
        <h3>Cartography takes a specialist</h3>
        <p>Producing a clean, symbol-accurate as-built layout in QGIS is slow when it's done by hand, every time.</p>
      </div>
    </div>
  </div>
</section>

<section class="tools" id="tools">
  <div class="wrap">
    <div class="section-head">
      <span class="section-tag">The route</span>
      <h2>Four tools, one deployment workflow</h2>
      <p>Each one solves a specific point of failure in FTTH documentation — from the moment a technician closes out a span to the moment a client signs off the as-built.</p>
    </div>

    <div class="route-col">
      <div class="route-line-wrap">
        <div class="route-line"></div>
      </div>
      <div>
        <div class="tool-node"></div>
        <div class="tool-card">
          <span class="tool-tag mono">KMZ → XLSX</span>
          <h3>As-Built Exporter</h3>
          <p>Converts field KMZ files straight into a formatted as-built register — closure-aware span distances, automatic span bucketing, and street names matched in from OpenStreetMap, all merged into client-ready Excel sheets.</p>
          <div class="tool-specs">
            <span>closure-aware distance calc</span>
            <span>span bucketing</span>
            <span>street matching (Overpass API)</span>
            <span>merged-cell formatting</span>
          </div>
        </div>

        <div class="tool-node"></div>
        <div class="tool-card">
          <span class="tool-tag mono">FIELD / QA</span>
          <h3>Field Verification App</h3>
          <p>Stops fraudulent completion reports before they reach payroll. Technicians submit from the actual site — the app checks the location, the device, and the photo before a supervisor ever sees it.</p>
          <div class="tool-specs">
            <span>geofencing</span>
            <span>GPS mock detection</span>
            <span>SHA-256 image hashing</span>
            <span>AI photo similarity checks</span>
            <span>flagged review queue</span>
          </div>
        </div>

        <div class="tool-node"></div>
        <div class="tool-card">
          <span class="tool-tag mono">MAP / LIVE</span>
          <h3>Real-Time Web Map</h3>
          <p>A password-protected map your whole team can open — closures, spans and site status updated live, so nobody's asking "where are we on this route" in a group chat.</p>
          <div class="tool-specs">
            <span>Flask + SQLite</span>
            <span>Leaflet.js map layer</span>
            <span>team access control</span>
          </div>
        </div>

        <div class="tool-node"></div>
        <div class="tool-card">
          <span class="tool-tag mono">QGIS / LAYOUT</span>
          <h3>As-Built Layout Tool</h3>
          <p>A QGIS processing algorithm that generates a print-ready cartographic as-built layout automatically — correct symbology, correct scale, correct labels, without redrawing it by hand for every job.</p>
          <div class="tool-specs">
            <span>QGIS Processing Algorithm</span>
            <span>automated symbology</span>
            <span>print-ready layout</span>
          </div>
        </div>
      </div>
    </div>
  </div>
</section>

<section class="why" id="why">
  <div class="wrap">
    <div class="why-inner">
      <div>
        <span class="section-tag">Why these tools</span>
        <h2>Built on the same sites they're meant to serve</h2>
        <p>These aren't tools designed in an office and handed down to the field — they came out of actually running FTTH deployment work in Lagos, hitting the same closure counts, the same contractor headaches, and the same client deadlines your team faces.</p>
        <p>That means the assumptions baked into each tool match how Nigerian OSP work actually runs — not a generic template pulled from somewhere else.</p>
      </div>
      <div class="why-stats">
        <div class="stat">
          <div class="v">4</div>
          <div class="k">tools in active use</div>
        </div>
        <div class="stat">
          <div class="v">Lagos</div>
          <div class="k">deployed &amp; field-tested</div>
        </div>
        <div class="stat">
          <div class="v">OSP-first</div>
          <div class="k">built around real closures, not demo data</div>
        </div>
      </div>
    </div>
  </div>
</section>

<section class="contact" id="contact">
  <div class="wrap">
    <div class="contact-inner">
      <span class="section-tag">Get in touch</span>
      <h2>Bring this to your next deployment</h2>
      <p>Whether it's one tool or all four, I'll walk you through exactly how it fits into your team's current workflow — no long onboarding, no rip-and-replace.</p>
      <div class="contact-actions">
        <a href="mailto:youremail@example.com?subject=FTTH%20Tools%20Inquiry" class="btn-primary">Email me →</a>
        <a href="https://wa.me/2340000000000" class="btn-ghost">message on WhatsApp</a>
      </div>
      <div class="contact-detail">youremail@example.com &nbsp;·&nbsp; +234 000 000 0000 &nbsp;·&nbsp; Lagos, Nigeria</div>
    </div>
  </div>
</section>

<footer>
  <div class="wrap">
    <p>© 2026 Stonas FTTH Tools — Lagos, Nigeria</p>
    <p>Built for ISPs &amp; fiber contractors</p>
  </div>
</footer>

</body>
</html>
