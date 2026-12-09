<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <meta name="theme-color" content="#253d56" />
  <meta name="description" content="Laras Lelana — an independent visual and literary journal of places, people, journeys, and everything we feel." />
  <title>Laras Lelana — Between the earth and everything we feel</title>
  <link rel="preconnect" href="https://fonts.googleapis.com">
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
  <link href="https://fonts.googleapis.com/css2?family=DM+Sans:wght@400;500;600;700&family=Playfair+Display:ital,wght@0,400;0,500;0,600;1,400;1,500&display=swap" rel="stylesheet">
  <style>
    :root {
      --navy: #253D56;
      --navy-deep: #1c3045;
      --sage: #B9CBB5;
      --meadow: #DFE9DC;
      --paper: #F5F7F2;
      --sky: #DCEBFA;
      --haze: #AFC9E3;
      --ink: #263746;
      --muted: #6f7d83;
      --line: rgba(37, 61, 86, .16);
      --serif: "Playfair Display", Georgia, serif;
      --sans: "DM Sans", Arial, sans-serif;
    }
    * { box-sizing: border-box; }
    html { scroll-behavior: smooth; }
    body { margin: 0; background: var(--paper); color: var(--ink); font-family: var(--sans); line-height: 1.65; }
    a { color: inherit; text-decoration: none; }
    img { max-width: 100%; display: block; }
    .wrap { width: min(1160px, calc(100% - 48px)); margin: 0 auto; }
    .eyebrow { text-transform: uppercase; letter-spacing: .19em; font-size: .68rem; font-weight: 700; color: var(--muted); }
    .serif { font-family: var(--serif); font-weight: 400; }
    .nav { position: absolute; z-index: 5; top: 0; left: 0; width: 100%; color: white; }
    .nav-inner { display: flex; align-items: center; justify-content: space-between; padding: 26px 0; border-bottom: 1px solid rgba(255,255,255,.24); }
    .wordmark { font-family: var(--serif); letter-spacing: .14em; font-size: 1.12rem; }
    .nav-links { display: flex; gap: 30px; align-items: center; font-size: .75rem; letter-spacing: .08em; text-transform: uppercase; }
    .nav-links a { opacity: .88; transition: opacity .2s; }
    .nav-links a:hover { opacity: 1; }
    .nav-cta { border: 1px solid rgba(255,255,255,.65); padding: 9px 15px; }
    .menu-toggle { display: none; background: none; color: white; border: 0; font: inherit; font-size: 1.5rem; }
    .hero { min-height: 720px; height: min(92vh, 900px); display: flex; align-items: end; color: white; position: relative; overflow: hidden; background: linear-gradient(180deg, rgba(15,30,43,.30), rgba(15,30,43,.12) 35%, rgba(15,30,43,.78)), url("https://images.unsplash.com/photo-1464822759023-fed622ff2c3b?auto=format&fit=crop&w=2200&q=88") center 48% / cover; }
    .hero-content { padding: 0 0 92px; max-width: 780px; }
    .hero .eyebrow { color: rgba(255,255,255,.78); margin-bottom: 22px; }
    .hero h1 { font-family: var(--serif); font-weight: 400; font-size: clamp(3.6rem, 8.7vw, 7.7rem); line-height: .98; letter-spacing: -.045em; margin: 0 0 25px; }
    .hero h1 span { display: block; font-style: italic; font-size: .55em; letter-spacing: -.02em; margin-top: 12px; }
    .hero-copy { max-width: 490px; color: rgba(255,255,255,.85); font-size: .96rem; margin: 0 0 32px; }
    .button { display: inline-flex; align-items: center; gap: 22px; padding: 13px 18px; border: 1px solid currentColor; font-size: .72rem; text-transform: uppercase; letter-spacing: .14em; transition: background .25s, color .25s; }
    .button:hover { background: white; color: var(--navy); }
    .hero-note { position: absolute; right: max(24px, calc((100vw - 1160px)/2)); bottom: 42px; writing-mode: vertical-rl; font-size: .65rem; letter-spacing: .16em; text-transform: uppercase; color: rgba(255,255,255,.72); }
    .intro { padding: 120px 0 118px; display: grid; grid-template-columns: .8fr 1.2fr; gap: 12%; align-items: start; }
    .intro h2 { font: 400 clamp(2.3rem, 4vw, 4.1rem)/1.16 var(--serif); margin: 15px 0 0; color: var(--navy); }
    .intro-copy { padding-top: 38px; max-width: 540px; }
    .intro-copy p { color: #596873; margin: 0 0 18px; font-size: .97rem; }
    .text-link { display: inline-block; margin-top: 12px; padding-bottom: 5px; border-bottom: 1px solid var(--navy); color: var(--navy); font-size: .73rem; letter-spacing: .12em; text-transform: uppercase; }
    .section-head { display: flex; align-items: end; justify-content: space-between; gap: 24px; margin-bottom: 35px; }
    .section-head h2 { font: 400 clamp(2.2rem, 4vw, 3.5rem)/1.1 var(--serif); color: var(--navy); margin: 9px 0 0; }
    .section-head p { color: var(--muted); max-width: 330px; font-size: .88rem; margin: 0; }
    .activities { background: #e9eee7; padding: 100px 0 112px; }
    .activity-grid { display: grid; grid-template-columns: repeat(4, 1fr); gap: 16px; }
    .activity-card { min-height: 430px; position: relative; overflow: hidden; color: white; display: flex; align-items: end; background-size: cover; background-position: center; }
    .activity-card::before { content: ""; position: absolute; inset: 0; background: linear-gradient(180deg, rgba(15,30,43,.03), rgba(15,30,43,.78)); transition: background .3s; }
    .activity-card:hover::before { background: linear-gradient(180deg, rgba(15,30,43,.12), rgba(15,30,43,.88)); }
    .activity-card:nth-child(1) { background-image: url("https://images.unsplash.com/photo-1470770841072-f978cf4d019e?auto=format&fit=crop&w=900&q=85"); }
    .activity-card:nth-child(2) { background-image: url("https://images.unsplash.com/photo-1441974231531-c6227db76b6e?auto=format&fit=crop&w=900&q=85"); }
    .activity-card:nth-child(3) { background-image: url("https://images.unsplash.com/photo-1455390582262-044cabab277a?auto=format&fit=crop&w=900&q=85"); }
    .activity-card:nth-child(4) { background-image: url("https://images.unsplash.com/photo-1452587925148-ce544e77e70d?auto=format&fit=crop&w=900&q=85"); }
    .activity-content { position: relative; z-index: 1; padding: 25px; }
    .activity-no { font-size: .66rem; letter-spacing: .15em; opacity: .75; }
    .activity-card h3 { font: 400 1.75rem/1.12 var(--serif); margin: 10px 0; }
    .activity-card p { font-size: .78rem; color: rgba(255,255,255,.82); margin: 0; max-width: 220px; }
    .manifesto { background: var(--navy); color: var(--paper); padding: 115px 0 125px; text-align: center; }
    .manifesto .eyebrow { color: var(--haze); }
    .manifesto blockquote { font: 400 clamp(2.2rem, 5.2vw, 4.8rem)/1.22 var(--serif); max-width: 920px; margin: 28px auto 26px; letter-spacing: -.025em; }
    .manifesto blockquote em { color: var(--sage); }
    .manifesto p { max-width: 500px; margin: 0 auto; color: rgba(245,247,242,.72); font-size: .88rem; }
    .featured { padding: 112px 0; }
    .feature-layout { display: grid; grid-template-columns: 1.15fr .85fr; gap: 8%; align-items: center; }
    .feature-image { min-height: 560px; background: url("https://images.unsplash.com/photo-1500530855697-b586d89ba3ee?auto=format&fit=crop&w=1400&q=88") center / cover; }
    .feature-copy { padding: 20px 0; }
    .feature-copy h2 { font: 400 clamp(2.5rem, 4.5vw, 4.2rem)/1.12 var(--serif); color: var(--navy); margin: 16px 0 22px; }
    .feature-copy p { color: #63717a; font-size: .93rem; max-width: 420px; }
    .feature-meta { margin-top: 30px; padding-top: 18px; border-top: 1px solid var(--line); display: flex; gap: 24px; color: var(--muted); font-size: .68rem; letter-spacing: .1em; text-transform: uppercase; }
    .journal { background: #eef2ec; padding: 100px 0 110px; }
    .journal-grid { display: grid; grid-template-columns: repeat(3, 1fr); gap: 24px; }
    .journal-card .journal-image { aspect-ratio: 4 / 3; background-size: cover; background-position: center; margin-bottom: 20px; }
    .journal-card:nth-child(1) .journal-image { background-image: url("https://images.unsplash.com/photo-1470252649378-9c29740c9fa8?auto=format&fit=crop&w=900&q=85"); }
    .journal-card:nth-child(2) .journal-image { background-image: url("https://images.unsplash.com/photo-1472396961693-142e6e269027?auto=format&fit=crop&w=900&q=85"); }
    .journal-card:nth-child(3) .journal-image { background-image: url("https://images.unsplash.com/photo-1500534314209-a25ddb2bd429?auto=format&fit=crop&w=900&q=85"); }
    .journal-card .eyebrow { font-size: .62rem; }
    .journal-card h3 { font: 400 1.55rem/1.25 var(--serif); color: var(--navy); margin: 9px 0; }
    .journal-card p { color: var(--muted); font-size: .82rem; margin: 0; }
    .journal-card a { display: inline-block; margin-top: 14px; font-size: .68rem; text-transform: uppercase; letter-spacing: .13em; border-bottom: 1px solid var(--navy); padding-bottom: 4px; }
    .newsletter { padding: 105px 0; text-align: center; }
    .newsletter h2 { font: 400 clamp(2.5rem, 5vw, 4.5rem)/1.1 var(--serif); color: var(--navy); margin: 14px 0 16px; }
    .newsletter p { color: var(--muted); max-width: 490px; margin: 0 auto 28px; font-size: .9rem; }
    .footer { background: var(--navy-deep); color: var(--paper); padding: 45px 0 28px; }
    .footer-top { display: flex; justify-content: space-between; align-items: start; gap: 30px; padding-bottom: 40px; border-bottom: 1px solid rgba(255,255,255,.18); }
    .footer-brand { font: 400 1.5rem var(--serif); letter-spacing: .13em; }
    .footer-tagline { color: rgba(245,247,242,.65); font: italic 1rem var(--serif); margin-top: 8px; }
    .footer-links { display: flex; gap: 24px; flex-wrap: wrap; font-size: .7rem; letter-spacing: .1em; text-transform: uppercase; color: rgba(245,247,242,.8); }
    .footer-bottom { display: flex; justify-content: space-between; gap: 20px; padding-top: 20px; color: rgba(245,247,242,.5); font-size: .66rem; letter-spacing: .07em; }
    @media (max-width: 900px) {
      .activity-grid { grid-template-columns: repeat(2, 1fr); }
      .activity-card { min-height: 390px; }
      .intro { gap: 7%; }
      .feature-layout { gap: 5%; }
      .feature-image { min-height: 470px; }
    }
    @media (max-width: 680px) {
      .wrap { width: min(100% - 36px, 540px); }
      .nav-inner { padding: 20px 0; }
      .menu-toggle { display: block; }
      .nav-links { display: none; position: absolute; top: 69px; left: 0; width: 100%; padding: 22px 24px 26px; background: var(--navy-deep); flex-direction: column; align-items: start; gap: 18px; }
      .nav-links.open { display: flex; }
      .hero { min-height: 680px; height: 88vh; background-position: 56% center; }
      .hero-content { padding-bottom: 78px; }
      .hero h1 { font-size: clamp(3.5rem, 16vw, 5.6rem); }
      .hero-copy { font-size: .88rem; max-width: 340px; }
      .hero-note { display: none; }
      .intro { padding: 78px 0; display: block; }
      .intro-copy { padding-top: 25px; }
      .activities, .journal { padding: 75px 0; }
      .section-head { display: block; }
      .section-head p { margin-top: 15px; }
      .activity-grid { gap: 10px; }
      .activity-card { min-height: 310px; }
      .activity-content { padding: 16px; }
      .activity-card h3 { font-size: 1.35rem; }
      .activity-card p { font-size: .7rem; }
      .manifesto { padding: 82px 0; }
      .feature-layout { display: flex; flex-direction: column; align-items: stretch; }
      .feature-image { min-height: 390px; }
      .featured { padding: 78px 0; }
      .journal-grid { grid-template-columns: 1fr; gap: 35px; }
      .journal-card .journal-image { aspect-ratio: 16 / 10; }
      .newsletter { padding: 78px 0; }
      .footer-top, .footer-bottom { flex-direction: column; }
      .footer-links { gap: 15px; }
    }
  </style>
</head>
<body>
  <nav class="nav">
    <div class="wrap nav-inner">
      <a class="wordmark" href="#home">LARAS LELANA</a>
      <button class="menu-toggle" aria-label="Open navigation" aria-expanded="false" onclick="toggleMenu()">☰</button>
      <div class="nav-links" id="navLinks">
        <a href="#about">About</a>
        <a href="#activities">Activities</a>
        <a href="#journal">Journal</a>
        <a href="#contact" class="nav-cta">Get in touch</a>
      </div>
    </div>
  </nav>

  <header class="hero" id="home">
    <div class="wrap hero-content">
      <div class="eyebrow">An independent visual & literary journal</div>
      <h1>Laras<br>Lelana<span>Between the earth and everything we feel.</span></h1>
      <p class="hero-copy">A journal of places, people, and passing feelings — collected through photographs, words, and wanderings.</p>
      <a class="button" href="#activities">Explore our world <span aria-hidden="true">↗</span></a>
    </div>
    <div class="hero-note">Photography · Literature · Journeys</div>
  </header>

  <main>
    <section class="wrap intro" id="about">
      <div>
        <div class="eyebrow">A little about us</div>
        <h2 class="serif">Somewhere between seeing and feeling, stories begin.</h2>
      </div>
      <div class="intro-copy">
        <p><strong>Laras Lelana</strong> is an independent creative journal exploring the world through images and words. It is a place to document the quiet details, distant horizons, unexpected encounters, and feelings that make every journey meaningful.</p>
        <p>From outdoor explorations to visual experiments, from personal reflections to written stories — every piece is part of a growing archive of things worth remembering.</p>
        <p><em>Merangkai cerita dalam gambar dan kata. Menemukan makna di sepanjang perjalanan.</em></p>
        <a class="text-link" href="#manifesto">Read our philosophy ↗</a>
      </div>
    </section>

    <section class="activities" id="activities">
      <div class="wrap">
        <div class="section-head">
          <div>
            <div class="eyebrow">What we do</div>
            <h2>Our activities</h2>
          </div>
          <p>Different ways of observing, creating, and keeping a record of the world around us.</p>
        </div>
        <div class="activity-grid">
          <article class="activity-card">
            <div class="activity-content">
              <div class="activity-no">01 / EXPLORE</div>
              <h3>Field Notes</h3>
              <p>Outdoor journeys, hiking diaries, places, and discoveries along the way.</p>
            </div>
          </article>
          <article class="activity-card">
            <div class="activity-content">
              <div class="activity-no">02 / SEE</div>
              <h3>Visual Chapters</h3>
              <p>Photography, photo essays, visual storytelling, and creative experiments.</p>
            </div>
          </article>
          <article class="activity-card">
            <div class="activity-content">
              <div class="activity-no">03 / FEEL</div>
              <h3>Ruang Rasa</h3>
              <p>Poetry, reflections, essays, and little things that are difficult to name.</p>
            </div>
          </article>
          <article class="activity-card">
            <div class="activity-content">
              <div class="activity-no">04 / KEEP</div>
              <h3>The Archive</h3>
              <p>A collection of photographs, edits, processes, and works in progress.</p>
            </div>
          </article>
        </div>
      </div>
    </section>

    <section class="manifesto" id="manifesto">
      <div class="wrap">
        <div class="eyebrow">The Laras Lelana philosophy</div>
        <blockquote>“Not only where we go, but <em>what we find</em> along the way.”</blockquote>
        <p>Some journeys lead us to unfamiliar places. Others lead us inward. We collect both — in frames, in words, and in the spaces between.</p>
      </div>
    </section>

    <section class="featured">
      <div class="wrap feature-layout">
        <div class="feature-image" role="img" aria-label="Open landscape beneath a wide sky"></div>
        <div class="feature-copy">
          <div class="eyebrow">A note from the journal / 001</div>
          <h2 class="serif">The art of paying attention.</h2>
          <p>There is a kind of beauty that asks us to slow down: the shape of a distant hill, the sound of leaves moving, the light that stays for only a moment. This is where our stories often begin.</p>
          <p><em>Barangkali, perjalanan bukan hanya tentang menemukan tempat baru, tetapi belajar melihat hal-hal lama dengan cara yang berbeda.</em></p>
          <a class="text-link" href="#journal">Discover the journal ↗</a>
          <div class="feature-meta"><span>Field note</span><span>Words & photography</span></div>
        </div>
      </div>
    </section>

    <section class="journal" id="journal">
      <div class="wrap">
        <div class="section-head">
          <div>
            <div class="eyebrow">From the journal</div>
            <h2>Stories to wander through</h2>
          </div>
          <p>A living collection of visual chapters, field notes, and written things.</p>
        </div>
        <div class="journal-grid">
          <article class="journal-card">
            <div class="journal-image" role="img" aria-label="Sunrise over a quiet landscape"></div>
            <div class="eyebrow">Field Notes · Outdoors</div>
            <h3>Where the morning finds us</h3>
            <p>A quiet beginning, a changing sky, and the beauty of taking the longer way.</p>
            <a href="#contact">Read the story ↗</a>
          </article>
          <article class="journal-card">
            <div class="journal-image" role="img" aria-label="Wildlife in a green landscape"></div>
            <div class="eyebrow">Visual Chapters · Nature</div>
            <h3>Notes from the living world</h3>
            <p>A photographic study of the small details that make the natural world extraordinary.</p>
            <a href="#contact">View the chapter ↗</a>
          </article>
          <article class="journal-card">
            <div class="journal-image" role="img" aria-label="Open road through a wide landscape"></div>
            <div class="eyebrow">Ruang Rasa · Reflection</div>
            <h3>Everything in between</h3>
            <p>On distance, belonging, and the moments that stay with us long after we leave.</p>
            <a href="#contact">Read the note ↗</a>
          </article>
        </div>
      </div>
    </section>

    <section class="newsletter" id="contact">
      <div class="wrap">
        <div class="eyebrow">Stay a little longer</div>
        <h2>Every story leaves a trace.</h2>
        <p>Follow along as this journal grows — through new places, photographs, written pieces, and everything still waiting to be discovered.</p>
        <a class="button" href="https://www.instagram.com/" target="_blank" rel="noopener noreferrer">Find us on Instagram <span aria-hidden="true">↗</span></a>
      </div>
    </section>
  </main>

  <footer class="footer">
    <div class="wrap">
      <div class="footer-top">
        <div>
          <div class="footer-brand">LARAS LELANA</div>
          <div class="footer-tagline">Between the earth and everything we feel.</div>
        </div>
        <div class="footer-links">
          <a href="#about">About</a>
          <a href="#activities">Activities</a>
          <a href="#journal">Journal</a>
          <a href="#home">Back to top ↑</a>
        </div>
      </div>
      <div class="footer-bottom">
        <span>© <span id="year"></span> Laras Lelana. All stories reserved.</span>
        <span>Made with curiosity, wherever the journey leads.</span>
      </div>
    </div>
  </footer>
  <script>
    function toggleMenu() {
      const links = document.getElementById('navLinks');
      const button = document.querySelector('.menu-toggle');
      const isOpen = links.classList.toggle('open');
      button.setAttribute('aria-expanded', String(isOpen));
    }
    document.getElementById('year').textContent = new Date().getFullYear();
    document.querySelectorAll('.nav-links a').forEach(link => {
      link.addEventListener('click', () => {
        document.getElementById('navLinks').classList.remove('open');
        document.querySelector('.menu-toggle').setAttribute('aria-expanded', 'false');
      });
    });
  </script>
</body>
</html>
