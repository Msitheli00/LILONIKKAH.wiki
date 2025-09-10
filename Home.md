Welcome to the LILONIKKAH wiki!
<!doctype html>
<html lang="en">
<head>
<meta charset="utf-8" />
<meta name="viewport" content="width=device-width,initial-scale=1" />
<title>National Treasury — Case Tracker</title>
<link rel="icon" href="favicon.png" />
<style>
  :root{
    --primary:#206a36; /* primary green */
    --accent:#2e8b57;
    --muted:#f4f7f9;
    --card:#ffffff;
    --text:#0f1720;
    --muted-text:#51606a;
    --radius:12px;
    --glass: rgba(255,255,255,0.8);
    --max-width:1100px;
    --shadow: 0 6px 18px rgba(12,20,24,0.06);
    --gap:18px;
    --container-pad:24px;
  }

  *{box-sizing:border-box}
  body{
    margin:0;
    font-family: Inter, Roboto, "Segoe UI", system-ui, -apple-system, "Helvetica Neue", Arial;
    color:var(--text);
    background:#f1f5f7;
    -webkit-font-smoothing:antialiased;
    -moz-osx-font-smoothing:grayscale;
    line-height:1.45;
  }

  a{color:var(--primary); text-decoration:none}
  .wrap{max-width:var(--max-width); margin:0 auto; padding:var(--container-pad);}

  /* top bar */
  header.topbar{
    background:var(--primary);
    color:white;
    padding:10px 0;
  }
  header.topbar .wrap{display:flex; align-items:center; gap:16px; justify-content:space-between}
  .brand{display:flex; align-items:center; gap:12px}
  .crest{
    width:56px; height:56px; border-radius:8px; background:rgba(255,255,255,0.08);
    display:flex; align-items:center; justify-content:center; font-weight:700;
    box-shadow: inset 0 -1px 0 rgba(0,0,0,0.1);
  }
  .brand h1{font-size:18px; margin:0; font-weight:700}
  nav.topnav{display:flex; gap:12px; align-items:center}
  nav.topnav a{color:white; padding:8px 12px; border-radius:8px; font-weight:600; font-size:14px}
  nav.topnav a.cta{background:rgba(255,255,255,0.12)}

  /* hero */
  .hero{
    display:flex; gap:28px; align-items:flex-start; padding:28px 0;
    background:linear-gradient(180deg, rgba(255,255,255,0.6), rgba(255,255,255,0.6));
  }
  .hero-left{flex:1; min-width:260px}
  .hero-image{
    width:100%; height:260px; border-radius:14px; background-image:url('hero-placeholder.jpg');
    background-size:cover; background-position:center; box-shadow:var(--shadow);
  }
  .search-box{
    position:relative; margin-top:-40px; max-width:680px;
  }
  .search-box input{
    width:100%; padding:14px 50px 14px 16px; border-radius:999px; border:1px solid rgba(0,0,0,0.06);
    background:white; font-size:15px; box-shadow:0 8px 24px rgba(12,20,24,0.05);
  }
  .search-box button{
    position:absolute; right:6px; top:6px; bottom:6px; border:0; padding:0 18px; border-radius:999px;
    background:var(--accent); color:white; font-weight:700; cursor:pointer;
  }

  /* main sections */
  .two-col{display:flex; gap:24px; align-items:flex-start; margin-top:18px}
  .col{background:var(--card); border-radius:var(--radius); padding:18px; box-shadow:var(--shadow)}
  .left-col{flex:2; min-width:300px}
  .right-col{flex:1; min-width:260px}

  .cta-btn{display:inline-block; background:var(--accent); color:white; padding:10px 16px; border-radius:10px; font-weight:700}

  /* stat cards */
  .stats{display:flex; gap:12px; margin-top:12px}
  .stat{
    flex:1; background:var(--card); border-radius:12px; padding:12px 14px; box-shadow:var(--shadow); text-align:center;
  }
  .stat .num{font-size:22px; font-weight:800}
  .stat .label{font-size:13px; color:var(--muted-text); margin-top:6px}

  /* bar chart */
  .chart{
    margin-top:18px; padding:14px; border-radius:12px; background:var(--card); box-shadow:var(--shadow);
  }
  .bars{display:flex; gap:10px; align-items:end; height:140px; padding:8px}
  .bar{width:18px; border-radius:6px 6px 0 0; background:linear-gradient(180deg,var(--accent), #2fb36a); display:flex; align-items:flex-end; justify-content:center}
  .bar small{display:block; font-size:11px; margin-bottom:6px; color:rgba(0,0,0,0.6)}

  /* feature cards */
  .features{display:grid; grid-template-columns:repeat(auto-fit,minmax(220px,1fr)); gap:12px; margin-top:18px}
  .feature{
    background:var(--card); padding:16px; border-radius:12px; text-align:center; box-shadow:var(--shadow);
  }
  .feature h3{margin:8px 0 6px; font-size:16px}
  .feature p{margin:0; font-size:13px; color:var(--muted-text)}

  /* recent cases list */
  .cases{margin-top:14px}
  .case-row{display:flex; gap:14px; align-items:center; padding:10px; border-radius:10px; background:var(--card); box-shadow:var(--shadow); margin-bottom:10px}
  .case-info{flex:1}
  .case-id{font-weight:700}
  .case-date{color:var(--muted-text); font-size:13px}
  .badge{padding:6px 10px; border-radius:30px; font-weight:700; font-size:13px}
  .badge.open{background:rgba(34,139,34,0.12); color:var(--primary)}
  .badge.closed{background:rgba(90,90,90,0.08); color:#333}

  /* footer */
  footer{background:var(--primary); color:white; padding:22px 0; margin-top:28px}
  footer .wrap{display:flex; gap:20px; align-items:flex-start; justify-content:space-between; flex-wrap:wrap}
  footer .col{background:transparent; padding:0; box-shadow:none}

  /* small screens */
  @media (max-width:900px){
    .two-col{flex-direction:column}
    .hero{flex-direction:column}
    .hero-image{height:200px}
    .search-box{margin-top:-28px}
  }
</style>
</head>
<body>

<!-- Top navigation -->
<header class="topbar" role="banner">
  <div class="wrap">
    <div class="brand" role="heading" aria-level="1">
      <div class="crest" aria-hidden="true">CT</div>
      <div>
        <div style="font-size:12px; opacity:0.9">Republic of Example</div>
        <h1>National Treasury Portal</h1>
      </div>
    </div>

    <nav class="topnav" role="navigation" aria-label="Main navigation">
      <a href="#home">Home</a>
      <a href="#tracking">Tracking</a>
      <a href="#about">About us</a>
      <a class="cta" href="#signup">Sign up</a>
    </nav>
  </div>
</header>

<main id="home" class="wrap" role="main">
  <!-- Hero -->
  <section class="hero" aria-labelledby="hero-title">
    <div class="hero-left">
      <div class="hero-image" role="img" aria-label="Ministry building (replace with your image)"></div>
      <div class="search-box" style="margin-top: 12px;">
        <label for="q" class="sr-only">Search cases</label>
        <input id="q" type="search" placeholder="Search cases, tenders or topics..." aria-label="Search cases"/>
        <button aria-label="Search">Search</button>
      </div>
    </div>

    <div style="flex:1.1; min-width:260px">
      <h2 id="hero-title" style="margin-top:0">Welcome to the National Treasury Website</h2>
      <p style="color:var(--muted-text)">
        The National Treasury is responsible for managing South Africa's
        national government finances. Use this portal to track cases, find procurement
        information, and access public reports.
      </p>

      <div style="margin-top:12px">
        <a class="cta-btn" href="#about">To know more About Us →</a>
      </div>

      <!-- feature cards right under hero -->
      <div class="features" style="margin-top:18px">
        <div class="feature" id="tracking">
          <div style="font-size:26px">📍</div>
          <h3>Tracking Case</h3>
          <p>How to track a case? Enter an ID or search by reference.</p>
        </div>
        <div class="feature">
          <div style="font-size:26px">✉️</div>
          <h3>Contact Us</h3>
          <p>Questions about a case or procurement process? Reach out.</p>
        </div>
        <div class="feature">
          <div style="font-size:26px">📄</div>
          <h3>Tendering & Procurement</h3>
          <p>View open tenders and procurement documents.</p>
        </div>
      </div>
    </div>
  </section>

  <!-- Two-col: left main (stats/chart/cases) and right column (quick links) -->
  <section class="two-col">
    <div class="left-col col" aria-labelledby="dash-title">
      <h2 id="dash-title" style="margin-top:0">Dashboard</h2>

      <!-- Stats -->
      <div class="stats" role="list" aria-label="Quick stats">
        <div class="stat" role="listitem"><div class="num">25</div><div class="label">Cases Open</div></div>
        <div class="stat" role="listitem"><div class="num">10</div><div class="label">Cases Closed</div></div>
        <div class="stat" role="listitem"><div class="num">5</div><div class="label">Pending</div></div>
      </div>

      <!-- Chart -->
      <div class="chart" aria-hidden="false">
        <h3 style="margin:0 0 8px 0">Recent Trend</h3>
        <div class="bars" aria-hidden="true">
          <!-- heights are represented by inline style percentages -->
          <div class="bar" style="height:38%"><small>Mon</small></div>
          <div class="bar" style="height:58%"><small>Tue</small></div>
          <div class="bar" style="height:78%"><small>Wed</small></div>
          <div class="bar" style="height:68%"><small>Thu</small></div>
          <div class="bar" style="height:92%"><small>Fri</small></div>
          <div class="bar" style="height:74%"><small>Sat</small></div>
          <div class="bar" style="height:82%"><small>Sun</small></div>
        </div>
      </div>

      <!-- Recent cases -->
      <div class="cases" aria-labelledby="recent-title">
        <h3 id="recent-title" style="margin-top:14px; margin-bottom:8px">Recent Cases</h3>

        <article class="case-row" aria-labelledby="case-12345">
          <div class="case-info">
            <div id="case-12345" class="case-id">Case #12345</div>
            <div class="case-date">01/09/2025</div>
          </div>
          <div class="badge open" aria-hidden="true">Open</div>
        </article>

        <article class="case-row" aria-labelledby="case-12344">
          <div class="case-info">
            <div id="case-12344" class="case-id">Case #12344</div>
            <div class="case-date">01/06/2025</div>
          </div>
          <div class="badge closed">Closed</div>
        </article>

        <article class="case-row" aria-labelledby="case-12343">
          <div class="case-info">
            <div id="case-12343" class="case-id">Case #12343</div>
            <div class="case-date">01/04/2025</div>
          </div>
          <div class="badge open">Open</div>
        </article>
      </div>
    </div>

    <aside class="right-col col" aria-label="Quick links & contact">
      <h3 style="margin-top:0">Need Help?</h3>
      <p style="color:var(--muted-text); margin-top:0">Quick access to commonly used features.</p>

      <div style="display:flex; flex-direction:column; gap:10px; margin-top:12px">
        <a href="#tracking" class="feature" style="text-align:left; display:block">
          <strong>Tracking Case</strong><div style="color:var(--muted-text); margin-top:6px; font-size:13px">Find a file or case quickly</div>
        </a>

        <a href="#contact" class="feature" style="text-align:left; display:block">
          <strong>Contact Us</strong><div style="color:var(--muted-text); margin-top:6px; font-size:13px">General enquiries and support</div>
        </a>

        <a href="#reports" class="feature" style="text-align:left; display:block">
          <strong>Reports</strong><div style="color:var(--muted-text); margin-top:6px; font-size:13px">Public reports & downloads</div>
        </a>
      </div>

      <hr style="margin:18px 0; border:none; border-top:1px solid #eef2f4" />

      <div>
        <h4 style="margin:0 0 8px 0">Contact</h4>
        <p style="color:var(--muted-text); margin:0 0 6px 0; font-size:14px">Email: <a href="mailto:support@example.gov">support@example.gov</a></p>
        <p style="color:var(--muted-text); margin:0; font-size:14px">Phone: +27 12 345 6789</p>
      </div>
    </aside>
  </section>
</main>

<!-- footer -->
<footer role="contentinfo">
  <div class="wrap">
    <div style="display:flex; gap:14px; align-items:center; min-width:200px">
      <div class="crest" style="width:80px;height:80px; border-radius:6px">CT</div>
      <div>
        <div style="font-weight:700">National Treasury</div>
        <div style="font-size:13px; color:rgba(255,255,255,0.9)">Republic of Example — © 2025</div>
      </div>
    </div>

    <div style="display:flex; gap:40px; align-items:flex-start; flex-wrap:wrap">
      <div>
        <div style="font-weight:700; margin-bottom:6px">Site map</div>
        <div style="color:rgba(255,255,255,0.9)"><a href="#home" style="color:white">Home</a><br /><a href="#tracking" style="color:white">Tracking</a></div>
      </div>

      <div>
        <div style="font-weight:700; margin-bottom:6px">Follow us</div>
        <div style="color:rgba(255,255,255,0.9)">Twitter · Facebook · LinkedIn</div>
      </div>
    </div>
  </div>
</footer>

<script>
  // small enhancement: sample search behavior (no backend)
  document.querySelector('.search-box button').addEventListener('click', function(){
    const q = document.getElementById('q').value.trim();
    if(!q){ alert('Try typing a case ID or keyword to search'); return; }
    alert('Search: ' + q + '\\n(Implement search backend to return real results.)');
  });
</script>
</body>
</html>
