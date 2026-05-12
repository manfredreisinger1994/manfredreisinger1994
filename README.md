<!DOCTYPE html>
<html lang="de">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Rentenreform 2026 – Interaktive Lerneinheit</title>
<link href="https://fonts.googleapis.com/css2?family=Syne:wght@400;600;700;800&family=DM+Sans:ital,wght@0,300;0,400;0,500;1,300&display=swap" rel="stylesheet">
<style>
  :root {
    --ink: #1a1a2e;
    --bg: #f4f1eb;
    --card: #ffffff;
    --accent1: #e63946;
    --accent2: #2a7fba;
    --accent3: #2d6a4f;
    --accent4: #f4a261;
    --accent5: #9b5de5;
    --muted: #6b7280;
    --border: #d9d3c7;
    --tag-bg: #1a1a2e;
    --tag-fg: #f4f1eb;
    --highlight: #fff3cd;
    --progress-fill: #e63946;
  }

  *, *::before, *::after { box-sizing: border-box; margin: 0; padding: 0; }

  body {
    font-family: 'DM Sans', sans-serif;
    background: var(--bg);
    color: var(--ink);
    line-height: 1.6;
    overflow-x: hidden;
  }

  /* ── HERO ── */
  .hero {
    background: var(--ink);
    color: var(--bg);
    padding: 3rem 2rem 2.5rem;
    position: relative;
    overflow: hidden;
  }
  .hero::before {
    content: '';
    position: absolute; inset: 0;
    background: repeating-linear-gradient(
      -45deg,
      transparent,
      transparent 40px,
      rgba(255,255,255,.03) 40px,
      rgba(255,255,255,.03) 41px
    );
  }
  .hero-inner { max-width: 900px; margin: 0 auto; position: relative; z-index: 1; }
  .hero-label {
    font-family: 'Syne', sans-serif;
    font-size: .7rem;
    letter-spacing: .2em;
    text-transform: uppercase;
    color: var(--accent4);
    margin-bottom: .5rem;
  }
  .hero h1 {
    font-family: 'Syne', sans-serif;
    font-size: clamp(2rem, 5vw, 3.2rem);
    font-weight: 800;
    line-height: 1.1;
    margin-bottom: 1rem;
  }
  .hero h1 span { color: var(--accent4); }
  .hero-sub {
    font-size: 1rem;
    color: rgba(244,241,235,.75);
    max-width: 620px;
    margin-bottom: 1.5rem;
    font-style: italic;
  }
  .progress-bar-wrap {
    background: rgba(255,255,255,.15);
    border-radius: 4px;
    height: 6px;
    max-width: 400px;
  }
  .progress-bar-fill {
    height: 100%;
    background: var(--accent4);
    border-radius: 4px;
    width: 0%;
    transition: width .5s ease;
  }
  .progress-label {
    font-size: .75rem;
    color: rgba(244,241,235,.6);
    margin-top: .4rem;
    letter-spacing: .05em;
  }

  /* ── NAV TABS ── */
  .tabs-wrap {
    background: var(--card);
    border-bottom: 2px solid var(--border);
    position: sticky;
    top: 0;
    z-index: 100;
    box-shadow: 0 2px 8px rgba(0,0,0,.06);
  }
  .tabs {
    max-width: 900px; margin: 0 auto;
    display: flex; gap: 0;
    overflow-x: auto;
    scrollbar-width: none;
  }
  .tabs::-webkit-scrollbar { display: none; }
  .tab-btn {
    font-family: 'Syne', sans-serif;
    font-size: .8rem;
    font-weight: 700;
    letter-spacing: .04em;
    text-transform: uppercase;
    border: none; background: none;
    padding: 1rem 1.4rem;
    color: var(--muted);
    cursor: pointer;
    border-bottom: 3px solid transparent;
    white-space: nowrap;
    transition: color .2s, border-color .2s;
    position: relative;
    bottom: -2px;
  }
  .tab-btn:hover { color: var(--ink); }
  .tab-btn.active { color: var(--ink); border-bottom-color: var(--accent1); }
  .tab-btn .tab-num {
    display: inline-flex;
    align-items: center; justify-content: center;
    width: 18px; height: 18px;
    border-radius: 50%;
    background: var(--border);
    color: var(--muted);
    font-size: .65rem;
    margin-right: .35rem;
    transition: background .2s, color .2s;
  }
  .tab-btn.active .tab-num { background: var(--accent1); color: #fff; }
  .tab-btn.done .tab-num { background: var(--accent3); color: #fff; }

  /* ── MAIN CONTENT ── */
  .content { max-width: 900px; margin: 0 auto; padding: 2rem 1.5rem 4rem; }
  .section { display: none; animation: fadeIn .3s ease; }
  .section.active { display: block; }
  @keyframes fadeIn { from { opacity: 0; transform: translateY(8px); } to { opacity: 1; transform: none; } }

  /* ── SECTION HEADERS ── */
  .section-header {
    display: flex; align-items: flex-start; gap: 1rem;
    margin-bottom: 1.5rem;
  }
  .section-icon {
    flex-shrink: 0;
    width: 48px; height: 48px;
    border-radius: 12px;
    display: flex; align-items: center; justify-content: center;
    font-size: 1.4rem;
  }
  .icon-bg1 { background: #fde8ea; }
  .icon-bg2 { background: #dbeffe; }
  .icon-bg3 { background: #d1fae5; }
  .icon-bg4 { background: #fef3c7; }
  .icon-bg5 { background: #ede9fe; }

  .section-title {
    font-family: 'Syne', sans-serif;
    font-size: 1.5rem;
    font-weight: 800;
  }
  .section-desc { color: var(--muted); font-size: .9rem; margin-top: .2rem; }

  /* ── CARDS ── */
  .card {
    background: var(--card);
    border: 1.5px solid var(--border);
    border-radius: 12px;
    padding: 1.5rem;
    margin-bottom: 1.25rem;
    transition: box-shadow .2s;
  }
  .card:hover { box-shadow: 0 4px 16px rgba(0,0,0,.07); }
  .card-title {
    font-family: 'Syne', sans-serif;
    font-size: 1rem;
    font-weight: 700;
    margin-bottom: .6rem;
    display: flex; align-items: center; gap: .5rem;
  }

  /* ── COMPARISON TABLE ── */
  .compare-grid {
    display: grid;
    grid-template-columns: 1fr 1fr 1fr;
    gap: 1px;
    background: var(--border);
    border: 1.5px solid var(--border);
    border-radius: 12px;
    overflow: hidden;
    margin-bottom: 1.5rem;
  }
  .cg-header {
    background: var(--ink);
    color: var(--bg);
    padding: .8rem 1rem;
    font-family: 'Syne', sans-serif;
    font-weight: 700;
    font-size: .85rem;
    text-align: center;
  }
  .cg-header.h1 { background: var(--accent2); }
  .cg-header.h2 { background: var(--accent5); }
  .cg-header.h3 { background: #444; }
  .cg-cell {
    background: var(--card);
    padding: .85rem 1rem;
    font-size: .88rem;
    line-height: 1.5;
    vertical-align: top;
  }
  .cg-cell.label {
    background: #f8f7f4;
    font-weight: 600;
    font-size: .8rem;
    color: var(--muted);
    letter-spacing: .03em;
    text-transform: uppercase;
  }
  .cg-cell ul { list-style: none; padding: 0; }
  .cg-cell ul li::before { content: '→ '; color: var(--muted); }

  /* ── HIGHLIGHT BOX ── */
  .info-box {
    border-left: 4px solid var(--accent2);
    background: #f0f7ff;
    padding: 1rem 1.2rem;
    border-radius: 0 8px 8px 0;
    margin-bottom: 1.2rem;
    font-size: .9rem;
  }
  .info-box.warn { border-color: var(--accent4); background: #fff8f0; }
  .info-box.danger { border-color: var(--accent1); background: #fff5f5; }
  .info-box.success { border-color: var(--accent3); background: #f0fdf4; }
  .info-box strong { display: block; margin-bottom: .3rem; font-family: 'Syne', sans-serif; font-size: .85rem; }

  /* ── TIMELINE ── */
  .timeline { position: relative; padding-left: 2rem; margin: 1rem 0 1.5rem; }
  .timeline::before {
    content: '';
    position: absolute; left: .55rem; top: 0; bottom: 0;
    width: 2px; background: var(--border);
  }
  .tl-item { position: relative; margin-bottom: 1.2rem; }
  .tl-dot {
    position: absolute; left: -2rem;
    width: 14px; height: 14px;
    border-radius: 50%;
    background: var(--accent2);
    border: 2px solid var(--card);
    box-shadow: 0 0 0 2px var(--accent2);
    top: .3rem;
  }
  .tl-date {
    font-size: .72rem;
    font-family: 'Syne', sans-serif;
    font-weight: 700;
    text-transform: uppercase;
    letter-spacing: .06em;
    color: var(--accent2);
  }
  .tl-text { font-size: .9rem; margin-top: .15rem; }

  /* ── QUIZ ── */
  .quiz-card {
    background: var(--card);
    border: 1.5px solid var(--border);
    border-radius: 12px;
    padding: 1.5rem;
    margin-bottom: 1.25rem;
  }
  .quiz-question {
    font-family: 'Syne', sans-serif;
    font-weight: 700;
    font-size: 1rem;
    margin-bottom: 1rem;
    line-height: 1.4;
  }
  .quiz-question .q-num {
    display: inline-block;
    background: var(--ink); color: var(--bg);
    font-size: .7rem;
    padding: .1rem .45rem;
    border-radius: 4px;
    margin-right: .4rem;
    vertical-align: middle;
    font-weight: 800;
  }
  .quiz-options { display: flex; flex-direction: column; gap: .6rem; }
  .quiz-opt {
    display: flex; align-items: flex-start; gap: .8rem;
    padding: .75rem 1rem;
    border: 1.5px solid var(--border);
    border-radius: 8px;
    cursor: pointer;
    transition: border-color .2s, background .2s;
    font-size: .9rem;
    background: #fafafa;
    user-select: none;
  }
  .quiz-opt:hover { border-color: var(--accent2); background: #f0f7ff; }
  .quiz-opt.correct { border-color: var(--accent3); background: #f0fdf4; pointer-events: none; }
  .quiz-opt.wrong { border-color: var(--accent1); background: #fff5f5; pointer-events: none; }
  .quiz-opt.disabled { pointer-events: none; opacity: .5; }
  .opt-letter {
    flex-shrink: 0;
    width: 26px; height: 26px;
    border-radius: 6px;
    background: var(--border);
    display: flex; align-items: center; justify-content: center;
    font-family: 'Syne', sans-serif;
    font-weight: 700; font-size: .75rem;
    transition: background .2s, color .2s;
  }
  .quiz-opt.correct .opt-letter { background: var(--accent3); color: #fff; }
  .quiz-opt.wrong .opt-letter { background: var(--accent1); color: #fff; }
  .quiz-feedback {
    margin-top: .8rem;
    padding: .7rem 1rem;
    border-radius: 8px;
    font-size: .88rem;
    display: none;
  }
  .quiz-feedback.show { display: block; }
  .quiz-feedback.ok { background: #f0fdf4; color: #166534; }
  .quiz-feedback.nok { background: #fff5f5; color: #991b1b; }
  .quiz-score-wrap {
    background: var(--ink);
    color: var(--bg);
    border-radius: 12px;
    padding: 1.5rem;
    text-align: center;
    display: none;
  }
  .quiz-score-wrap.show { display: block; }
  .quiz-score-num {
    font-family: 'Syne', sans-serif;
    font-size: 3rem;
    font-weight: 800;
    color: var(--accent4);
  }

  /* ── BEURTEILUNG / SLIDERS ── */
  .beurt-grid { display: grid; grid-template-columns: 1fr 1fr; gap: 1rem; margin-bottom: 1.5rem; }
  @media(max-width:600px){ .beurt-grid { grid-template-columns: 1fr; } }
  .beurt-card {
    background: var(--card);
    border: 1.5px solid var(--border);
    border-radius: 12px;
    padding: 1.25rem;
  }
  .beurt-card-title {
    font-family: 'Syne', sans-serif;
    font-weight: 700;
    font-size: .9rem;
    margin-bottom: 1rem;
    display: flex; align-items: center; gap: .4rem;
  }
  .slider-row { margin-bottom: .8rem; }
  .slider-label { font-size: .8rem; color: var(--muted); margin-bottom: .25rem; display: flex; justify-content: space-between; }
  .slider-label span { font-weight: 600; color: var(--ink); }
  input[type=range] {
    width: 100%; accent-color: var(--accent2);
    cursor: pointer;
  }
  .radar-result {
    background: var(--card);
    border: 1.5px solid var(--border);
    border-radius: 12px;
    padding: 1.5rem;
    margin-bottom: 1.5rem;
  }
  .radar-bars { display: flex; flex-direction: column; gap: .7rem; }
  .r-bar-row { display: grid; grid-template-columns: 140px 1fr 1fr; gap: .5rem; align-items: center; font-size: .82rem; }
  .r-bar-label { font-weight: 500; color: var(--muted); }
  .r-bar-track { background: #eee; border-radius: 4px; height: 10px; overflow: hidden; }
  .r-bar-fill { height: 100%; border-radius: 4px; transition: width .5s ease; }
  .fill-blue { background: var(--accent2); }
  .fill-purple { background: var(--accent5); }
  .r-bar-val { font-size: .75rem; font-weight: 700; width: 28px; text-align: center; }

  /* ── FAZIT / TEXT AREA ── */
  .fazit-area {
    background: var(--card);
    border: 1.5px solid var(--border);
    border-radius: 12px;
    padding: 1.5rem;
    margin-bottom: 1.25rem;
  }
  .fazit-prompt {
    font-size: .88rem;
    color: var(--muted);
    margin-bottom: .8rem;
    font-style: italic;
  }
  textarea {
    width: 100%;
    min-height: 100px;
    border: 1.5px solid var(--border);
    border-radius: 8px;
    padding: .75rem 1rem;
    font-family: 'DM Sans', sans-serif;
    font-size: .9rem;
    resize: vertical;
    color: var(--ink);
    background: #fafafa;
  }
  textarea:focus { outline: none; border-color: var(--accent2); background: #fff; }
  .char-count { font-size: .72rem; color: var(--muted); text-align: right; margin-top: .25rem; }

  /* ── ARGUMENT KARTEN ── */
  .arg-grid { display: grid; grid-template-columns: 1fr 1fr; gap: 1rem; margin-bottom: 1.5rem; }
  @media(max-width:600px){ .arg-grid { grid-template-columns: 1fr; } }
  .arg-card {
    border: 1.5px solid var(--border);
    border-radius: 10px;
    padding: 1rem 1.1rem;
    font-size: .88rem;
    position: relative;
    transition: transform .15s;
  }
  .arg-card:hover { transform: translateY(-2px); }
  .arg-card.pro { border-left: 4px solid var(--accent3); background: #f0fdf4; }
  .arg-card.con { border-left: 4px solid var(--accent1); background: #fff5f5; }
  .arg-tag {
    font-family: 'Syne', sans-serif;
    font-size: .65rem;
    font-weight: 700;
    letter-spacing: .1em;
    text-transform: uppercase;
    margin-bottom: .4rem;
  }
  .arg-tag.pro-tag { color: var(--accent3); }
  .arg-tag.con-tag { color: var(--accent1); }

  /* ── BUTTONS ── */
  .btn {
    display: inline-flex; align-items: center; gap: .4rem;
    padding: .65rem 1.3rem;
    border: none; border-radius: 8px;
    font-family: 'Syne', sans-serif;
    font-weight: 700; font-size: .8rem;
    letter-spacing: .04em; text-transform: uppercase;
    cursor: pointer;
    transition: transform .15s, box-shadow .15s;
  }
  .btn:hover { transform: translateY(-1px); box-shadow: 0 4px 12px rgba(0,0,0,.12); }
  .btn:active { transform: none; }
  .btn-primary { background: var(--ink); color: var(--bg); }
  .btn-accent { background: var(--accent1); color: #fff; }
  .btn-blue { background: var(--accent2); color: #fff; }
  .btn-outline {
    background: transparent;
    border: 1.5px solid var(--border);
    color: var(--ink);
  }
  .btn-row { display: flex; gap: .7rem; flex-wrap: wrap; margin-top: 1rem; }

  /* ── SÄULEN VISUALISIERUNG ── */
  .pillars { display: flex; gap: 1rem; margin-bottom: 1.5rem; }
  @media(max-width:600px){ .pillars { flex-direction: column; } }
  .pillar {
    flex: 1;
    border-radius: 12px;
    padding: 1.2rem;
    text-align: center;
    border: 2px solid transparent;
    transition: border-color .2s;
  }
  .pillar:hover { border-color: currentColor; }
  .pillar.p1 { background: #dbeffe; color: var(--accent2); }
  .pillar.p2 { background: #ede9fe; color: var(--accent5); }
  .pillar.p3 { background: #d1fae5; color: var(--accent3); }
  .pillar-emoji { font-size: 1.8rem; margin-bottom: .4rem; }
  .pillar-name { font-family: 'Syne', sans-serif; font-weight: 800; font-size: .9rem; }
  .pillar-desc { font-size: .78rem; margin-top: .3rem; opacity: .75; color: var(--ink); }

  /* ── BADGES ── */
  .badge {
    display: inline-block;
    padding: .1rem .5rem;
    border-radius: 4px;
    font-size: .68rem;
    font-family: 'Syne', sans-serif;
    font-weight: 700;
    letter-spacing: .05em;
    text-transform: uppercase;
    vertical-align: middle;
  }
  .badge-red { background: #fde8ea; color: #c1121f; }
  .badge-blue { background: #dbeffe; color: #1d6fa4; }
  .badge-green { background: #d1fae5; color: #166534; }
  .badge-gray { background: #f3f4f6; color: #4b5563; }
  .badge-orange { background: #fef3c7; color: #92400e; }

  /* ── RESPONSIVE ── */
  @media(max-width:600px){
    .compare-grid { grid-template-columns: 1fr; }
    .cg-header:not(:first-child) { display: none; }
  }

  /* accordion */
  .accordion { margin-bottom: 1rem; }
  .acc-head {
    display: flex; justify-content: space-between; align-items: center;
    padding: .9rem 1.1rem;
    background: var(--card);
    border: 1.5px solid var(--border);
    border-radius: 10px;
    cursor: pointer;
    font-family: 'Syne', sans-serif;
    font-weight: 700; font-size: .9rem;
    transition: background .15s;
    user-select: none;
  }
  .acc-head:hover { background: #f8f7f4; }
  .acc-head.open { border-radius: 10px 10px 0 0; border-bottom-color: transparent; }
  .acc-arrow { transition: transform .25s; font-size: .85rem; }
  .acc-head.open .acc-arrow { transform: rotate(180deg); }
  .acc-body {
    display: none;
    padding: 1rem 1.1rem;
    background: var(--card);
    border: 1.5px solid var(--border);
    border-top: none;
    border-radius: 0 0 10px 10px;
    font-size: .9rem;
    line-height: 1.7;
  }
  .acc-body.open { display: block; }

  hr.divider { border: none; border-top: 1.5px solid var(--border); margin: 1.5rem 0; }

  .step-indicator {
    display: flex; gap: .4rem; align-items: center;
    font-size: .75rem; color: var(--muted);
    margin-bottom: 1.2rem;
  }
  .step-dot {
    width: 8px; height: 8px; border-radius: 50%;
    background: var(--border);
  }
  .step-dot.done { background: var(--accent3); }
  .step-dot.active { background: var(--accent1); }

  footer {
    text-align: center;
    font-size: .75rem;
    color: var(--muted);
    padding: 2rem;
    border-top: 1.5px solid var(--border);
    margin-top: 2rem;
  }

  .two-col { display: grid; grid-template-columns: 1fr 1fr; gap: 1rem; }
  @media(max-width:600px){ .two-col { grid-template-columns: 1fr; } }

  .number-highlight {
    font-family: 'Syne', sans-serif;
    font-size: 2rem;
    font-weight: 800;
    line-height: 1;
    display: block;
    margin-bottom: .2rem;
  }
  .stat-card {
    background: var(--ink);
    color: var(--bg);
    border-radius: 12px;
    padding: 1.2rem;
    text-align: center;
  }
  .stat-card.alt { background: var(--accent2); }
  .stat-card.alt2 { background: var(--accent5); }
  .stat-card p { font-size: .78rem; opacity: .8; margin-top: .25rem; }
</style>
</head>
<body>

<!-- HERO -->
<div class="hero">
  <div class="hero-inner">
    <div class="hero-label">Wirtschaft · Klasse 12 · Oberstufe</div>
    <h1>Rente in Deutschland:<br><span>Reform oder Risiko?</span></h1>
    <p class="hero-sub">Erarbeite selbstständig die aktuellen Lösungsansätze für die Probleme der gesetzlichen Rentenversicherung – und beurteile ihre Umsetzungschancen.</p>
    <div class="progress-bar-wrap"><div class="progress-bar-fill" id="progressBar"></div></div>
    <div class="progress-label" id="progressLabel">0 von 5 Abschnitten bearbeitet</div>
  </div>
</div>

<!-- NAV TABS -->
<div class="tabs-wrap">
  <div class="tabs">
    <button class="tab-btn active" data-tab="0"><span class="tab-num" id="tn0">1</span>Ausgangslage</button>
    <button class="tab-btn" data-tab="1"><span class="tab-num" id="tn1">2</span>Frühstart-Rente</button>
    <button class="tab-btn" data-tab="2"><span class="tab-num" id="tn2">3</span>pAV-Reform</button>
    <button class="tab-btn" data-tab="3"><span class="tab-num" id="tn3">4</span>Vergleich & Quiz</button>
    <button class="tab-btn" data-tab="4"><span class="tab-num" id="tn4">5</span>Beurteilung</button>
  </div>
</div>

<div class="content">

<!-- ─── TAB 0: AUSGANGSLAGE ─── -->
<div class="section active" id="tab0">
  <div class="section-header">
    <div class="section-icon icon-bg1">📊</div>
    <div>
      <div class="section-title">Das Problem: Warum steht die Rente unter Druck?</div>
      <div class="section-desc">Verstehe zunächst die Ursachen – bevor du die Lösungen bewertest.</div>
    </div>
  </div>

  <div class="info-box">
    <strong>📌 Lernziel</strong>
    Du kannst die strukturellen Probleme der gesetzlichen Rentenversicherung benennen und die drei Säulen des deutschen Rentensystems erklären.
  </div>

  <!-- Drei Säulen -->
  <div class="card">
    <div class="card-title">🏛️ Die drei Säulen der Altersvorsorge in Deutschland</div>
    <div class="pillars">
      <div class="pillar p1">
        <div class="pillar-emoji">🏛️</div>
        <div class="pillar-name">1. Säule</div>
        <div style="font-family:'Syne',sans-serif;font-size:.85rem;font-weight:700;margin-top:.2rem;color:var(--accent2)">Gesetzliche Rente</div>
        <div class="pillar-desc">Umlageverfahren: Beiträge der Arbeitnehmer finanzieren direkt die aktuellen Rentner (Generationenvertrag)</div>
      </div>
      <div class="pillar p2">
        <div class="pillar-emoji">🏢</div>
        <div class="pillar-name">2. Säule</div>
        <div style="font-family:'Syne',sans-serif;font-size:.85rem;font-weight:700;margin-top:.2rem;color:var(--accent5)">Betriebliche AV</div>
        <div class="pillar-desc">Über den Arbeitgeber organisierte Zusatzversorgung, z.&nbsp;B. Pensionskassen oder Direktversicherungen</div>
      </div>
      <div class="pillar p3">
        <div class="pillar-emoji">💼</div>
        <div class="pillar-name">3. Säule</div>
        <div style="font-family:'Syne',sans-serif;font-size:.85rem;font-weight:700;margin-top:.2rem;color:var(--accent3)">Private AV</div>
        <div class="pillar-desc">Freiwillige, individuell organisierte Vorsorge – bisher vor allem die Riester-Rente</div>
      </div>
    </div>
  </div>

  <!-- Kerndaten -->
  <div class="two-col" style="margin-bottom:1.25rem;">
    <div class="stat-card">
      <span class="number-highlight">48 %</span>
      <p>Rentenniveau – bis 2031 per Gesetz gesichert (Rentenpaket 2025)</p>
    </div>
    <div class="stat-card alt">
      <span class="number-highlight">~21 Mio.</span>
      <p>Menschen über 67 Jahre bis 2040 – heute sind es 16,7 Mio. (2020)</p>
    </div>
  </div>
  <div class="two-col" style="margin-bottom:1.5rem;">
    <div class="stat-card alt2">
      <span class="number-highlight">~15 Mio.</span>
      <p>Riester-Verträge (Ende 2024) – davon 20–25 % ruhend</p>
    </div>
    <div class="stat-card" style="background:var(--accent3)">
      <span class="number-highlight">3 Säulen</span>
      <p>Alle drei Säulen sollen durch die Reform 2025/26 zukunftsfest gemacht werden</p>
    </div>
  </div>

  <!-- Kernprobleme accordion -->
  <div class="card-title" style="font-family:'Syne',sans-serif;font-weight:700;font-size:1rem;margin-bottom:.8rem;">🔍 Kernprobleme im Detail – zum Aufklappen</div>

  <div class="accordion">
    <div class="acc-head" onclick="toggleAcc(this)">👴 Demografischer Wandel <span class="acc-arrow">▼</span></div>
    <div class="acc-body">Das Umlageverfahren basiert auf dem Generationenvertrag: Erwerbstätige zahlen Beiträge, aus denen die heutigen Rentner finanziert werden. Durch niedrige Geburtenraten und steigende Lebenserwartung verschlechtert sich das Verhältnis von Beitragszahlern zu Rentenempfängern stetig. 2020 gab es rund 16,7 Mio. Menschen über 67 Jahre – bis 2040 sollen es knapp 21 Mio. sein. Weniger Beitragszahler müssen für mehr Rentner aufkommen. <br><br>
    <strong>Folge:</strong> Ohne Reformen müssten entweder die Beiträge steigen, das Rentenniveau sinken oder das Renteneintrittsalter weiter angehoben werden.
    </div>
  </div>
  <div class="accordion">
    <div class="acc-head" onclick="toggleAcc(this)">💸 Scheitern der Riester-Rente <span class="acc-arrow">▼</span></div>
    <div class="acc-body">Die 2001 eingeführte Riester-Rente sollte die private Säule stärken und das gesunkene Niveau der gesetzlichen Rente kompensieren. In der Praxis litt sie unter hohen Abschluss- und Verwaltungskosten, geringen Renditen durch Garantieverpflichtungen (100 % Beitragserhalt) und einer extrem komplexen Förderstruktur. Ende 2024 gab es knapp 15 Mio. Riester-Verträge – davon wurden 20–25 % nicht mehr aktiv bespart. Die Reform ist deshalb politisch unumstritten.
    </div>
  </div>
  <div class="accordion">
    <div class="acc-head" onclick="toggleAcc(this)">⚖️ Rentenniveau und Altersarmut <span class="acc-arrow">▼</span></div>
    <div class="acc-body">Das Rentenniveau zeigt, wie viel Rente jemand bekommt, der 45 Jahre lang immer zum Durchschnittslohn gearbeitet hat – im Verhältnis zum aktuellen Durchschnittslohn. Es gibt also an, wie sich die Renten zu den Löhnen entwickeln. Das Rentenniveau liegt aktuell bei 48 % und ist bis 2031 durch das Rentenpaket 2025 gesetzlich stabilisiert. Dennoch droht für Geringverdiener, Selbstständige und Personen mit Erwerbslücken Altersarmut – da ihre Rentenansprüche oft nicht existenzsichernd sind.
    </div>
  </div>
  <div class="accordion">
    <div class="acc-head" onclick="toggleAcc(this)">🔐 Finanzierungslücke der gesetzlichen Rente <span class="acc-arrow">▼</span></div>
    <div class="acc-body">Die gesetzliche Rentenversicherung erhält neben Beitragseinnahmen auch Bundeszuschüsse aus dem Steueraufkommen. Diese Bundeszuschüsse werden langfristig steigen, wenn das Beitragssatzniveau gedeckelt bleiben soll. Das belastet den Bundeshaushalt. Private und betriebliche Altersvorsorge sollen deshalb stärker werden, um die Abhängigkeit vom Umlageverfahren zu reduzieren.
    </div>
  </div>

  <div class="btn-row">
    <button class="btn btn-primary" onclick="goTab(1)">Weiter zur Frühstart-Rente →</button>
  </div>
</div>

<!-- ─── TAB 1: FRÜHSTART-RENTE ─── -->
<div class="section" id="tab1">
  <div class="section-header">
    <div class="section-icon icon-bg2">🌱</div>
    <div>
      <div class="section-title">Die Frühstart-Rente</div>
      <div class="section-desc">Staatlich gefördertes Altersvorsorgedepot für Kinder – Lösung für die nächste Generation?</div>
    </div>
  </div>

  <div class="info-box">
    <strong>📌 Lernziel</strong>
    Du kannst Funktionsweise, Ziele und offene Fragen der Frühstart-Rente erklären und erste Argumente für eine Beurteilung formulieren.
  </div>

  <div class="card">
    <div class="card-title">💡 Die Idee in einem Satz</div>
    <p style="font-size:1.05rem;font-weight:500;">Der Staat zahlt ab dem 6. Lebensjahr monatlich <strong style="color:var(--accent2)">10 Euro</strong> in ein privates Depot für jedes Kind ein – bis zum Rentenalter gesperrt.</p>
  </div>

  <!-- Key Facts Grid -->
  <div class="two-col">
    <div class="card" style="margin-bottom:0;">
      <div class="card-title">📋 Eckdaten</div>
      <table style="width:100%;font-size:.85rem;border-collapse:collapse;">
        <tr><td style="padding:.35rem 0;color:var(--muted);width:45%">Staatliche Prämie</td><td><strong>10 €/Monat</strong> (120 €/Jahr)</td></tr>
        <tr><td style="padding:.35rem 0;color:var(--muted)">Beginn</td><td>Ab dem 6. Lebensjahr</td></tr>
        <tr><td style="padding:.35rem 0;color:var(--muted)">Ende Förderung</td><td>Mit 18 Jahren (Volljährigkeit)</td></tr>
        <tr><td style="padding:.35rem 0;color:var(--muted)">Sperrfrist</td><td>Bis zum Renteneintrittsalter</td></tr>
        <tr><td style="padding:.35rem 0;color:var(--muted)">Anbieter</td><td>Privatwirtschaftlich, frei wählbar</td></tr>
        <tr><td style="padding:.35rem 0;color:var(--muted)">Zuzahlung</td><td>Durch Eltern/Dritte möglich</td></tr>
        <tr><td style="padding:.35rem 0;color:var(--muted)">Kabinettsbeschluss</td><td>17. Dezember 2025 (Eckpunkte)</td></tr>
        <tr><td style="padding:.35rem 0;color:var(--muted)">Gesetzesbeschluss</td><td>Geplant 2026</td></tr>
        <tr><td style="padding:.35rem 0;color:var(--muted)">Erster Start</td><td>Voraussichtlich 1. Januar 2027 (rückwirkend ab 2026)</td></tr>
        <tr><td style="padding:.35rem 0;color:var(--muted)">Erster Jahrgang</td><td>Geburtsjahrgang 2020</td></tr>
      </table>
    </div>
    <div class="card" style="margin-bottom:0;">
      <div class="card-title">📈 Zinseszins-Effekt</div>
      <p style="font-size:.85rem;margin-bottom:.8rem;">Bei 10 €/Monat über 12 Jahre (Schulzeit) sind das <strong>1.440 €</strong> staatliche Einzahlungen. Durch Kapitalmarkterträge kann daraus langfristig deutlich mehr werden:</p>
      <div style="background:#f0f7ff;border-radius:8px;padding:.9rem;font-size:.82rem;">
        <p style="margin-bottom:.4rem;">⚡ <strong>Anlagehorizont:</strong> ca. 55–60 Jahre (6 bis 67)</p>
        <p style="margin-bottom:.4rem;">📊 <strong>Bei 5 % Ø-Rendite p.a.:</strong> ~ca. 25.000–30.000 € geschätztes Endkapital</p>
        <p style="color:var(--muted);font-size:.77rem;margin-top:.5rem;">⚠️ Hochrechnung unter Annahme konstanter Rendite – tatsächliche Werte abhängig von Marktentwicklung, Kosten und Einzahlungsverhalten der Eltern</p>
      </div>
      <div class="info-box warn" style="margin-top:.8rem;margin-bottom:0">
        <strong>Kapitalmarktrisiko</strong>
        Im Gegensatz zur gesetzlichen Rente gibt es keine staatliche Garantie auf das eingezahlte Kapital. Die Rendite hängt von der Marktentwicklung ab.
      </div>
    </div>
  </div>

  <hr class="divider">

  <!-- Timeline -->
  <div class="card-title" style="font-family:'Syne',sans-serif;font-weight:700;margin-bottom:.8rem;">🗓️ Zeitplan der Frühstart-Rente</div>
  <div class="timeline">
    <div class="tl-item">
      <div class="tl-dot" style="background:var(--accent5)"></div>
      <div class="tl-date">April 2025</div>
      <div class="tl-text">Koalitionsvertrag CDU/CSU–SPD: Frühstart-Rente als Vorhaben beschlossen</div>
    </div>
    <div class="tl-item">
      <div class="tl-dot"></div>
      <div class="tl-date">17. Dezember 2025</div>
      <div class="tl-text">Kabinett beschließt <strong>Eckpunktepapier</strong> zur Frühstart-Rente (kein verbindliches Gesetz)</div>
    </div>
    <div class="tl-item">
      <div class="tl-dot" style="background:var(--accent4)"></div>
      <div class="tl-date">2026</div>
      <div class="tl-text">Gesetzentwurf soll durch Bundestag und Bundesrat verabschiedet werden</div>
    </div>
    <div class="tl-item">
      <div class="tl-dot" style="background:var(--accent3)"></div>
      <div class="tl-date">1. Januar 2027</div>
      <div class="tl-text">Geplanter Start; rückwirkende Zahlungen ab 1. Januar 2026 für Jahrgang 2020</div>
    </div>
    <div class="tl-item">
      <div class="tl-dot" style="background:var(--accent3)"></div>
      <div class="tl-date">Ab 2029</div>
      <div class="tl-text">Weitere Geburtsjahrgänge sollen schrittweise einbezogen werden</div>
    </div>
  </div>

  <!-- Auffanglösung -->
  <div class="accordion">
    <div class="acc-head" onclick="toggleAcc(this)">🛡️ Was passiert, wenn Eltern kein Depot eröffnen? <span class="acc-arrow">▼</span></div>
    <div class="acc-body">Damit alle anspruchsberechtigten Kinder von der Förderung profitieren – unabhängig von der Initiative der Eltern – ist eine <strong>Auffanglösung</strong> geplant. Der nicht abgerufene Förderbetrag wird dann kollektiv nach Kohorten (Geburtsjahrgängen) angelegt. Die genauen Details dieser Auffanglösung sind jedoch noch nicht vollständig geklärt.</div>
  </div>
  <div class="accordion">
    <div class="acc-head" onclick="toggleAcc(this)">🔗 Verbindung zur privaten Altersvorsorge-Reform <span class="acc-arrow">▼</span></div>
    <div class="acc-body">Ab dem 18. Lebensjahr soll das Depot nahtlos in die reformierte, staatlich geförderte private Altersvorsorge übergehen und weiter bespart werden können. Die Bundesregierung betont eine enge Verzahnung beider Vorhaben – konkrete Produktanforderungen für den Übergang sind aber noch in der Klärung.</div>
  </div>
  <div class="accordion">
    <div class="acc-head" onclick="toggleAcc(this)">❓ Noch offene Fragen <span class="acc-arrow">▼</span></div>
    <div class="acc-body">
    <ul style="list-style:none;padding:0;font-size:.88rem;line-height:1.9;">
      <li>→ Wird das Depot-Vermögen beim BAföG als Vermögen angerechnet?</li>
      <li>→ Welche genauen Produktanforderungen gelten für die Anbieter?</li>
      <li>→ Wie läuft der Anbieterwechsel ab? Welche Kosten entstehen?</li>
      <li>→ Wie konkret funktioniert der Übergang mit 18 in die neue pAV?</li>
      <li>→ Reichen 10 €/Monat als Anreiz für eine spürbare Wirkung?</li>
    </ul>
    </div>
  </div>

  <hr class="divider">

  <!-- Argumente -->
  <div class="card-title" style="font-family:'Syne',sans-serif;font-weight:700;margin-bottom:.8rem;">⚖️ Argumente – Pro & Contra</div>
  <div class="arg-grid">
    <div class="arg-card pro">
      <div class="arg-tag pro-tag">✅ Pro</div>
      <p>Frühzeitiger Kapitalaufbau durch Zinseszinseffekt über Jahrzehnte</p>
    </div>
    <div class="arg-card con">
      <div class="arg-tag con-tag">❌ Contra</div>
      <p>Nur 10 €/Monat – zu geringer staatlicher Beitrag für spürbare Wirkung?</p>
    </div>
    <div class="arg-card pro">
      <div class="arg-tag pro-tag">✅ Pro</div>
      <p>Förderung unabhängig vom Elterneinkommen – alle Kinder profitieren</p>
    </div>
    <div class="arg-card con">
      <div class="arg-tag con-tag">❌ Contra</div>
      <p>Kapitalmarktrisiko: Keine Garantien für das eingezahlte Geld</p>
    </div>
    <div class="arg-card pro">
      <div class="arg-tag pro-tag">✅ Pro</div>
      <p>Stärkt finanzielle Bildung: Kinder und Jugendliche beschäftigen sich früh mit Altersvorsorge</p>
    </div>
    <div class="arg-card con">
      <div class="arg-tag con-tag">❌ Contra</div>
      <p>Keine Lösung für aktuelle Rentner – erst in 50–60 Jahren wirksam</p>
    </div>
    <div class="arg-card pro">
      <div class="arg-tag pro-tag">✅ Pro</div>
      <p>Kapitaldeckung ergänzt das Umlageverfahren – breitere Basis der Altersvorsorge</p>
    </div>
    <div class="arg-card con">
      <div class="arg-tag con-tag">❌ Contra</div>
      <p>Gesetz noch nicht beschlossen – politische Umsetzungsrisiken bleiben</p>
    </div>
  </div>

  <div class="btn-row">
    <button class="btn btn-outline" onclick="goTab(0)">← Zurück</button>
    <button class="btn btn-primary" onclick="goTab(2)">Weiter zur pAV-Reform →</button>
  </div>
</div>

<!-- ─── TAB 2: pAV-REFORM ─── -->
<div class="section" id="tab2">
  <div class="section-header">
    <div class="section-icon icon-bg5">💼</div>
    <div>
      <div class="section-title">Die Reform der privaten Altersvorsorge (2026)</div>
      <div class="section-desc">Riester-Nachfolger: Das Altersvorsorgereformgesetz – flexibler, renditeorientierter, günstiger?</div>
    </div>
  </div>

  <div class="info-box" style="border-color:var(--accent5);background:#f5f3ff;">
    <strong>📌 Lernziel</strong>
    Du kannst die Kernelemente des Altersvorsorgereformgesetzes von der Riester-Rente abgrenzen und Chancen wie Risiken der Reform benennen.
  </div>

  <div class="card">
    <div class="card-title">🔑 Das Wichtigste in Kürze</div>
    <p style="font-size:.9rem;line-height:1.7;">Am <strong>27. März 2026</strong> hat der Deutsche Bundestag das <strong>Altersvorsorgereformgesetz</strong> verabschiedet. Es löst ab <strong>1. Januar 2027</strong> die Riester-Rente durch neue, flexiblere und renditestärkere Produkte ab. Der Bundesrat muss noch zustimmen – ein Scheitern gilt aber als unwahrscheinlich.</p>
  </div>

  <!-- Vergleich Riester vs neu -->
  <div class="card-title" style="font-family:'Syne',sans-serif;font-weight:700;margin-bottom:.8rem;">📊 Riester-Rente vs. Neues Altersvorsorgedepot</div>

  <div class="compare-grid">
    <div class="cg-header h3">Merkmal</div>
    <div class="cg-header h2">🏦 Riester-Rente (bis 2026)</div>
    <div class="cg-header h1">📈 Neues AV-Depot (ab 2027)</div>

    <div class="cg-cell label">Produkttyp</div>
    <div class="cg-cell">Versicherungs- oder Fondsprodukt mit starren Vorgaben</div>
    <div class="cg-cell">Flexibles Depot (Fonds/ETF), auch Garantieprodukte möglich</div>

    <div class="cg-cell label">Garantie</div>
    <div class="cg-cell">100 % Beitragserhalt verpflichtend</div>
    <div class="cg-cell">0 %, 80 % oder 100 % – frei wählbar</div>

    <div class="cg-cell label">Rendite-chancen</div>
    <div class="cg-cell">Eingeschränkt (Garantiepflicht)</div>
    <div class="cg-cell">Deutlich höher bei Depot ohne Garantie (z. B. globale ETF)</div>

    <div class="cg-cell label">Grundzulage</div>
    <div class="cg-cell">175 €/Jahr (starr)</div>
    <div class="cg-cell">50 Cent je € bis 360 €, danach 25 Cent je €; max. 1.800 €/Jahr</div>

    <div class="cg-cell label">Kinderzulage</div>
    <div class="cg-cell">185 € (vor 2008) / 300 € (ab 2008) je Kind</div>
    <div class="cg-cell">300 € je Kind/Jahr bereits ab 25 €/Monat Eigensparbeitrag</div>

    <div class="cg-cell label">Berechtigte</div>
    <div class="cg-cell">Vorwiegend sozialversicherungspflichtig Beschäftigte</div>
    <div class="cg-cell">Auch Selbstständige vollständig einbezogen</div>

    <div class="cg-cell label">Kosten</div>
    <div class="cg-cell">Hohe Abschluss- und Verwaltungskosten</div>
    <div class="cg-cell">Kostendeckel 1,0 % für Standardprodukt; Standardprodukt verpflichtend</div>

    <div class="cg-cell label">Flexibilität</div>
    <div class="cg-cell">Gering – komplizierte Regelungen</div>
    <div class="cg-cell">Höher – Anbieterwechsel möglich; Standardprodukt einfach</div>

    <div class="cg-cell label">Auszahlung</div>
    <div class="cg-cell">Lebenslange Rente verpflichtend</div>
    <div class="cg-cell">Flexibler – lebenslange Auszahlung nicht mehr zwingend</div>

    <div class="cg-cell label">Altverträge</div>
    <div class="cg-cell">Bestandsschutz – können weitergeführt werden</div>
    <div class="cg-cell">Ab 2027 keine neuen Riester-Abschlüsse; freiwilliger Wechsel möglich</div>
  </div>

  <!-- Neue Zulage visualisiert -->
  <div class="card">
    <div class="card-title">💰 Neue Zulagenstruktur – so funktioniert die Förderung</div>
    <div style="font-size:.88rem;margin-bottom:.8rem;color:var(--muted)">Wie viel zahlt der Staat dazu, wenn ich selbst einzahle?</div>
    <div style="background:#f8f7f4;border-radius:8px;padding:1rem;font-size:.85rem;line-height:1.9;">
      <p>🟢 <strong>Für die ersten 360 € Eigenbeitrag/Jahr:</strong> 50 Cent staatlicher Zuschuss je eingesetztem Euro = max. 180 € Zulage</p>
      <p>🟡 <strong>Für weitere bis 1.440 € (gesamt max. 1.800 €):</strong> 25 Cent je Euro = max. weitere 360 € Zulage</p>
      <p>🔵 <strong>Maximale Grundzulage:</strong> 540 € pro Jahr</p>
      <p>👶 <strong>Kinderzulage:</strong> 300 € je Kind, bereits ab 25 €/Monat Eigensparbeitrag</p>
    </div>
    <div class="info-box warn" style="margin-top:.8rem;margin-bottom:0">
      <strong>⚠️ Achtung: Kostendeckel umstritten</strong>
      Der Kostendeckel von 1,0 % für Standardprodukte war im Gesetzgebungsverfahren heftig umstritten. Verbraucherschützer hielten ihn für zu hoch; die Kreditwirtschaft wollte ihn ganz aufheben.
    </div>
  </div>

  <!-- Positionen verschiedener Akteure -->
  <div class="card-title" style="font-family:'Syne',sans-serif;font-weight:700;margin-bottom:.8rem;">🎭 Wer sagt was? – Positionen der Akteure</div>
  <div class="accordion">
    <div class="acc-head" onclick="toggleAcc(this)">🏦 Finanzwirtschaft / Fondsbranche <span class="acc-arrow">▼</span></div>
    <div class="acc-body"><strong>Grundsätzlich positiv.</strong> Branchenvertreter wie Fidelity International begrüßten die Reform als „entscheidenden Schritt". Der GDV (Versicherungsverband) begrüßte die stärkere Kapitalmarktorientierung: Viele Länder seien diesen Weg bereits vor 20+ Jahren gegangen. Positiv bewertet wird die Wahlmöglichkeit zwischen drei Garantiestufen.</div>
  </div>
  <div class="accordion">
    <div class="acc-head" onclick="toggleAcc(this)">🛡️ Verbraucherschützer & Gewerkschaften <span class="acc-arrow">▼</span></div>
    <div class="acc-body"><strong>Kritisch.</strong> Verbraucherschützer halten den Kostendeckel von 1,0 % für Standardprodukte für zu hoch. Gewerkschaften sorgen sich um Personen mit niedrigem Einkommen und unregelmäßiger Beschäftigung. Kritisiert wird auch der mögliche Verzicht auf eine lebenslange Auszahlung – damit sei die Gefahr, das Kapital zu früh aufzubrauchen, gegeben.</div>
  </div>
  <div class="accordion">
    <div class="acc-head" onclick="toggleAcc(this)">🏛️ Deutsche Rentenversicherung <span class="acc-arrow">▼</span></div>
    <div class="acc-body"><strong>Unterstützend, aber mit Vorbehalt.</strong> Die DRV begrüßt die Reform und den Bürokratieabbau, warnt aber: Der Verzicht auf eine lebenslange Auszahlung sei „bedenklich", da die Riester-Rente ursprünglich eingeführt wurde, um Teile der gesetzlichen Rente zu ersetzen. Sie befürwortet, die bestehende Infrastruktur auch für die Frühstart-Rente zu nutzen.</div>
  </div>
  <div class="accordion">
    <div class="acc-head" onclick="toggleAcc(this)">🟢 Bündnis 90/Die Grünen – Bürgerfonds als Alternative <span class="acc-arrow">▼</span></div>
    <div class="acc-body"><strong>Teilweise kritisch, eigener Gegenvorschlag.</strong> Die Grünen (MdB Schmidt) schlugen einen staatlich organisierten Bürgerfonds vor, der sich problemlos mit der Frühstart-Rente verbinden ließe und eine kostengünstige, renditestarke, unkomplizierte Anlage sichere. Dieser Antrag wurde im Bundestag beraten, aber abgelehnt.</div>
  </div>

  <hr class="divider">
  <div class="card-title" style="font-family:'Syne',sans-serif;font-weight:700;margin-bottom:.8rem;">⚖️ Argumente – Pro & Contra Reform</div>
  <div class="arg-grid">
    <div class="arg-card pro">
      <div class="arg-tag pro-tag">✅ Pro</div>
      <p>Höhere Renditechancen durch Wegfall der 100 %-Garantiepflicht (ETF möglich)</p>
    </div>
    <div class="arg-card con">
      <div class="arg-tag con-tag">❌ Contra</div>
      <p>Kein Kapitalschutz bei Depot ohne Garantie – Verlustrisiko bei schlechten Marktphasen</p>
    </div>
    <div class="arg-card pro">
      <div class="arg-tag pro-tag">✅ Pro</div>
      <p>Erstmals Selbstständige vollständig einbezogen – breiterer Zugang zur Förderung</p>
    </div>
    <div class="arg-card con">
      <div class="arg-tag con-tag">❌ Contra</div>
      <p>Kostendeckel 1,5 % für Standardprodukte von Verbraucherschützern als zu hoch kritisiert</p>
    </div>
    <div class="arg-card pro">
      <div class="arg-tag pro-tag">✅ Pro</div>
      <p>Proportionale Zulage fördert auch Geringverdiener stärker als das alte starre Modell</p>
    </div>
    <div class="arg-card con">
      <div class="arg-tag con-tag">❌ Contra</div>
      <p>Verzicht auf lebenslange Auszahlung kann zu frühem Verbrauch des Kapitals führen</p>
    </div>
    <div class="arg-card pro">
      <div class="arg-tag pro-tag">✅ Pro</div>
      <p>Standardprodukt verpflichtend – senkt Markteinstiegshürden für Kapitalmarktunerfahrene</p>
    </div>
    <div class="arg-card con">
      <div class="arg-tag con-tag">❌ Contra</div>
      <p>Riester-Verlierer: Für Personen mit vielen Kindern und geringem Einkommen kann Riester weiterhin besser sein</p>
    </div>
  </div>

  <div class="btn-row">
    <button class="btn btn-outline" onclick="goTab(1)">← Zurück</button>
    <button class="btn btn-primary" onclick="goTab(3)">Weiter zum Vergleich & Quiz →</button>
  </div>
</div>

<!-- ─── TAB 3: VERGLEICH & QUIZ ─── -->
<div class="section" id="tab3">
  <div class="section-header">
    <div class="section-icon icon-bg4">🧩</div>
    <div>
      <div class="section-title">Vergleich & Wissenscheck</div>
      <div class="section-desc">Festige dein Verständnis mit einem interaktiven Quiz zu beiden Reformvorhaben.</div>
    </div>
  </div>

  <!-- Systemvergleich 3 Wege -->
  <div class="card" style="margin-bottom:1.5rem;">
    <div class="card-title">🗺️ Gesamtbild: Drei Wege der Altersvorsorge im Vergleich</div>
    <div class="compare-grid" style="margin-bottom:0;">
      <div class="cg-header h3">Kriterium</div>
      <div class="cg-header" style="background:#1a1a2e;">🏛️ Gesetzl. Rente</div>
      <div class="cg-header h2">🌱 Frühstart-Rente</div>

      <div class="cg-cell label">Finanzierungs-modell</div>
      <div class="cg-cell">Umlageverfahren (Generationenvertrag)</div>
      <div class="cg-cell">Kapitaldeckungsverfahren (privates Depot)</div>

      <div class="cg-cell label">Zielgruppe</div>
      <div class="cg-cell">Alle Erwerbstätigen</div>
      <div class="cg-cell">Alle Kinder ab 6 Jahren (Schulpflicht in DE)</div>

      <div class="cg-cell label">Staatl. Beitrag</div>
      <div class="cg-cell">Beitragssatz 18,6 % (je hälftig AN/AG) + Bundeszuschuss</div>
      <div class="cg-cell">10 €/Monat staatliche Prämie</div>

      <div class="cg-cell label">Risiko</div>
      <div class="cg-cell">Politisch (Beitragssatz, Rentenniveau) + demografisch</div>
      <div class="cg-cell">Kapitalmarktrisiko (Verlust möglich)</div>

      <div class="cg-cell label">Wirkung</div>
      <div class="cg-cell">Sofort für aktuelle Rentner wirksam</div>
      <div class="cg-cell">Erst in 50–60 Jahren für erste Jahrgangskohorte</div>

      <div class="cg-cell label">Reformstand 2026</div>
      <div class="cg-cell">Rentenniveau 48 % bis 2031 gesichert</div>
      <div class="cg-cell">Eckpunkte beschlossen; Gesetz in Vorbereitung</div>
    </div>
  </div>

  <!-- QUIZ -->
  <div class="card-title" style="font-family:'Syne',sans-serif;font-weight:700;margin-bottom:.8rem;">🎯 Wissensquiz – 8 Fragen</div>

  <div id="quizContainer">
    <!-- Q1 -->
    <div class="quiz-card" id="qcard0">
      <div class="quiz-question"><span class="q-num">F 1</span> Welches Finanzierungsprinzip liegt der gesetzlichen Rentenversicherung zugrunde?</div>
      <div class="quiz-options">
        <div class="quiz-opt" onclick="answer(0,0,'a')"><span class="opt-letter">A</span>Kapitaldeckungsverfahren – Beiträge werden angespart</div>
        <div class="quiz-opt" onclick="answer(0,0,'b')"><span class="opt-letter">B</span>Umlageverfahren – Beiträge der Erwerbstätigen finanzieren direkt die Rentner</div>
        <div class="quiz-opt" onclick="answer(0,0,'c')"><span class="opt-letter">C</span>Mischverfahren aus Umlagen und Kapitalstock</div>
      </div>
      <div class="quiz-feedback" id="qf0"></div>
    </div>

    <!-- Q2 -->
    <div class="quiz-card" id="qcard1">
      <div class="quiz-question"><span class="q-num">F 2</span> Wie hoch ist die monatliche staatliche Prämie der Frühstart-Rente?</div>
      <div class="quiz-options">
        <div class="quiz-opt" onclick="answer(1,1,'a')"><span class="opt-letter">A</span>25 € pro Monat</div>
        <div class="quiz-opt" onclick="answer(1,1,'b')"><span class="opt-letter">B</span>10 € pro Monat</div>
        <div class="quiz-opt" onclick="answer(1,1,'c')"><span class="opt-letter">C</span>50 € pro Monat</div>
      </div>
      <div class="quiz-feedback" id="qf1"></div>
    </div>

    <!-- Q3 -->
    <div class="quiz-card" id="qcard2">
      <div class="quiz-question"><span class="q-num">F 3</span> Ab welchem Lebensjahr beginnt die Frühstart-Rente und bis wann läuft die staatliche Förderung?</div>
      <div class="quiz-options">
        <div class="quiz-opt" onclick="answer(2,2,'a')"><span class="opt-letter">A</span>Ab Geburt bis 21. Lebensjahr</div>
        <div class="quiz-opt" onclick="answer(2,2,'b')"><span class="opt-letter">B</span>Ab 6. Lebensjahr bis zur Volljährigkeit (18 Jahre)</div>
        <div class="quiz-opt" onclick="answer(2,2,'c')"><span class="opt-letter">C</span>Ab 10. Lebensjahr bis zum Renteneintritt</div>
      </div>
      <div class="quiz-feedback" id="qf2"></div>
    </div>

    <!-- Q4 -->
    <div class="quiz-card" id="qcard3">
      <div class="quiz-question"><span class="q-num">F 4</span> Was ist der zentrale Unterschied zwischen dem neuen Altersvorsorgedepot und der Riester-Rente beim Thema Garantie?</div>
      <div class="quiz-options">
        <div class="quiz-opt" onclick="answer(3,3,'a')"><span class="opt-letter">A</span>Beim neuen Depot ist eine 100 %-Garantie immer verpflichtend</div>
        <div class="quiz-opt" onclick="answer(3,3,'b')"><span class="opt-letter">B</span>Beim neuen Depot kann zwischen 0 %, 80 % und 100 % Garantie gewählt werden; Riester hatte 100 % verpflichtend</div>
        <div class="quiz-opt" onclick="answer(3,3,'c')"><span class="opt-letter">C</span>Beim neuen Depot gibt es gar keine Garantieoption mehr</div>
      </div>
      <div class="quiz-feedback" id="qf3"></div>
    </div>

    <!-- Q5 -->
    <div class="quiz-card" id="qcard4">
      <div class="quiz-question"><span class="q-num">F 5</span> Wann hat der Bundestag das Altersvorsorgereformgesetz beschlossen?</div>
      <div class="quiz-options">
        <div class="quiz-opt" onclick="answer(4,4,'a')"><span class="opt-letter">A</span>17. Dezember 2025</div>
        <div class="quiz-opt" onclick="answer(4,4,'b')"><span class="opt-letter">B</span>27. März 2026</div>
        <div class="quiz-opt" onclick="answer(4,4,'c')"><span class="opt-letter">C</span>1. Januar 2027</div>
      </div>
      <div class="quiz-feedback" id="qf4"></div>
    </div>

    <!-- Q6 -->
    <div class="quiz-card" id="qcard5">
      <div class="quiz-question"><span class="q-num">F 6</span> Welche Personengruppe kann das neue Altersvorsorgedepot erstmals vollständig nutzen – anders als bei der Riester-Rente?</div>
      <div class="quiz-options">
        <div class="quiz-opt" onclick="answer(5,5,'a')"><span class="opt-letter">A</span>Rentnerinnen und Rentner</div>
        <div class="quiz-opt" onclick="answer(5,5,'b')"><span class="opt-letter">B</span>Selbstständige</div>
        <div class="quiz-opt" onclick="answer(5,5,'c')"><span class="opt-letter">C</span>Beamtinnen und Beamte</div>
      </div>
      <div class="quiz-feedback" id="qf5"></div>
    </div>

    <!-- Q7 -->
    <div class="quiz-card" id="qcard6">
      <div class="quiz-question"><span class="q-num">F 7</span> Wie lautet ein zentrales Argument der Kritiker der pAV-Reform bezüglich der Auszahlungsphase?</div>
      <div class="quiz-options">
        <div class="quiz-opt" onclick="answer(6,6,'a')"><span class="opt-letter">A</span>Die Auszahlung erfolgt zu früh, bereits mit 55 Jahren</div>
        <div class="quiz-opt" onclick="answer(6,6,'b')"><span class="opt-letter">B</span>Der Verzicht auf eine lebenslange Auszahlung birgt das Risiko, das Kapital zu früh aufzubrauchen</div>
        <div class="quiz-opt" onclick="answer(6,6,'c')"><span class="opt-letter">C</span>Die Auszahlung ist auf 10 Jahre begrenzt</div>
      </div>
      <div class="quiz-feedback" id="qf6"></div>
    </div>

    <!-- Q8 -->
    <div class="quiz-card" id="qcard7">
      <div class="quiz-question"><span class="q-num">F 8</span> Bis wann ist das Rentenniveau von 48 % durch das Rentenpaket 2025 gesetzlich stabilisiert?</div>
      <div class="quiz-options">
        <div class="quiz-opt" onclick="answer(7,7,'a')"><span class="opt-letter">A</span>Bis 2028</div>
        <div class="quiz-opt" onclick="answer(7,7,'b')"><span class="opt-letter">B</span>Bis 2031</div>
        <div class="quiz-opt" onclick="answer(7,7,'c')"><span class="opt-letter">C</span>Bis 2035</div>
      </div>
      <div class="quiz-feedback" id="qf7"></div>
    </div>

    <div class="quiz-score-wrap" id="quizScore">
      <div style="font-family:'Syne',sans-serif;font-size:.85rem;text-transform:uppercase;letter-spacing:.1em;color:var(--accent4);margin-bottom:.5rem;">Quiz abgeschlossen!</div>
      <div class="quiz-score-num" id="scoreNum">0/8</div>
      <p style="margin-top:.5rem;opacity:.8;">richtige Antworten</p>
      <div id="scoreMsg" style="margin-top:1rem;font-size:.9rem;opacity:.9;"></div>
    </div>
  </div>

  <div class="btn-row">
    <button class="btn btn-outline" onclick="goTab(2)">← Zurück</button>
    <button class="btn btn-primary" onclick="goTab(4)">Weiter zur Beurteilung →</button>
  </div>
</div>

<!-- ─── TAB 4: BEURTEILUNG ─── -->
<div class="section" id="tab4">
  <div class="section-header">
    <div class="section-icon icon-bg3">🎯</div>
    <div>
      <div class="section-title">Beurteilung & eigene Stellungnahme</div>
      <div class="section-desc">Jetzt bist du dran – beurteile die Umsetzungswahrscheinlichkeit und formuliere deine eigene Position.</div>
    </div>
  </div>

  <div class="info-box success">
    <strong>📌 Aufgabenstellung (schriftlich)</strong>
    Beurteile die beiden Reformvorhaben hinsichtlich ihrer Umsetzungswahrscheinlichkeit, ihrer wirtschaftlichen Wirksamkeit und ihrer sozialen Gerechtigkeit. Vergleiche sie abschließend mit dem aktuellen System der gesetzlichen Rentenversicherung.
  </div>

  <!-- Slider-Beurteilung -->
  <div class="card-title" style="font-family:'Syne',sans-serif;font-weight:700;margin-bottom:.8rem;">📏 Schritt 1: Deine Einschätzung auf einen Blick</div>
  <p style="font-size:.85rem;color:var(--muted);margin-bottom:1rem;">Bewege die Regler und vergib deine persönliche Einschätzung (0 = sehr niedrig / schlecht, 10 = sehr hoch / gut).</p>

  <div class="beurt-grid">
    <div class="beurt-card">
      <div class="beurt-card-title" style="color:var(--accent2)">🌱 Frühstart-Rente</div>

      <div class="slider-row">
        <div class="slider-label">Umsetzungswahrscheinlichkeit <span id="v_fr_p">5</span>/10</div>
        <input type="range" min="0" max="10" value="5" oninput="updateSlider('fr_p',this.value)">
      </div>
      <div class="slider-row">
        <div class="slider-label">Wirtschaftliche Wirksamkeit <span id="v_fr_w">5</span>/10</div>
        <input type="range" min="0" max="10" value="5" oninput="updateSlider('fr_w',this.value)">
      </div>
      <div class="slider-row">
        <div class="slider-label">Soziale Gerechtigkeit <span id="v_fr_s">5</span>/10</div>
        <input type="range" min="0" max="10" value="5" oninput="updateSlider('fr_s',this.value)">
      </div>
      <div class="slider-row">
        <div class="slider-label">Langfristige Stabilität <span id="v_fr_l">5</span>/10</div>
        <input type="range" min="0" max="10" value="5" oninput="updateSlider('fr_l',this.value)">
      </div>
    </div>

    <div class="beurt-card">
      <div class="beurt-card-title" style="color:var(--accent5)">💼 pAV-Reform (AV-Depot)</div>

      <div class="slider-row">
        <div class="slider-label">Umsetzungswahrscheinlichkeit <span id="v_pav_p">5</span>/10</div>
        <input type="range" min="0" max="10" value="5" oninput="updateSlider('pav_p',this.value)">
      </div>
      <div class="slider-row">
        <div class="slider-label">Wirtschaftliche Wirksamkeit <span id="v_pav_w">5</span>/10</div>
        <input type="range" min="0" max="10" value="5" oninput="updateSlider('pav_w',this.value)">
      </div>
      <div class="slider-row">
        <div class="slider-label">Soziale Gerechtigkeit <span id="v_pav_s">5</span>/10</div>
        <input type="range" min="0" max="10" value="5" oninput="updateSlider('pav_s',this.value)">
      </div>
      <div class="slider-row">
        <div class="slider-label">Langfristige Stabilität <span id="v_pav_l">5</span>/10</div>
        <input type="range" min="0" max="10" value="5" oninput="updateSlider('pav_l',this.value)">
      </div>
    </div>
  </div>

  <!-- Visualisierung der Slider-Ergebnisse -->
  <div class="radar-result">
    <div class="card-title" style="margin-bottom:1rem;">📊 Dein Beurteilungsprofil im Vergleich</div>
    <div class="radar-bars" id="radarBars">
      <!-- dynamisch -->
    </div>
    <div style="display:flex;gap:1rem;margin-top:1rem;font-size:.78rem;">
      <span style="display:flex;align-items:center;gap:.4rem;"><span style="display:inline-block;width:12px;height:12px;border-radius:3px;background:var(--accent2)"></span> Frühstart-Rente</span>
      <span style="display:flex;align-items:center;gap:.4rem;"><span style="display:inline-block;width:12px;height:12px;border-radius:3px;background:var(--accent5)"></span> pAV-Reform</span>
    </div>
  </div>

  <!-- Begründungs-Textbereiche -->
  <div class="card-title" style="font-family:'Syne',sans-serif;font-weight:700;margin-bottom:.8rem;">✍️ Schritt 2: Begründe deine Einschätzungen</div>

  <div class="fazit-area">
    <div class="card-title">🌱 Frühstart-Rente – Beurteilung</div>
    <div class="fazit-prompt">Begründe, warum du die Frühstart-Rente so eingeschätzt hast. Beziehe dich auf Umsetzungswahrscheinlichkeit, wirtschaftliche Wirksamkeit und soziale Gerechtigkeit. Beachte auch den aktuellen Stand des Gesetzgebungsverfahrens.</div>
    <textarea id="text_fr" placeholder="Deine Beurteilung der Frühstart-Rente..." oninput="countChars('text_fr','cc_fr')"></textarea>
    <div class="char-count" id="cc_fr">0 Zeichen</div>
  </div>

  <div class="fazit-area">
    <div class="card-title">💼 pAV-Reform (Altersvorsorgedepot) – Beurteilung</div>
    <div class="fazit-prompt">Begründe, warum du das neue Altersvorsorgedepot so eingeschätzt hast. Berücksichtige die Unterschiede zur Riester-Rente, die Reaktionen der Akteure und mögliche Schwächen des Gesetzes.</div>
    <textarea id="text_pav" placeholder="Deine Beurteilung des neuen Altersvorsorgedepots..." oninput="countChars('text_pav','cc_pav')"></textarea>
    <div class="char-count" id="cc_pav">0 Zeichen</div>
  </div>

  <div class="fazit-area">
    <div class="card-title">⚖️ Gesamtfazit: Vergleich mit dem aktuellen Rentensystem</div>
    <div class="fazit-prompt">Stelle abschließend dar: Wie ergänzen oder ersetzen die beiden Reformen das bestehende System? Welchen Mehrwert bieten sie, und wo siehst du die größten Schwachstellen? Formuliere einen abschließenden Standpunkt.</div>
    <textarea id="text_fazit" placeholder="Dein Gesamtfazit..." oninput="countChars('text_fazit','cc_fazit')"></textarea>
    <div class="char-count" id="cc_fazit">0 Zeichen</div>
  </div>

  <hr class="divider">

  <!-- Reflexionsfragen -->
  <div class="card">
    <div class="card-title">💬 Diskussionsfragen für die Klasse</div>
    <div style="font-size:.9rem;line-height:2;">
      <p>1. Ist es gerecht, dass die Frühstart-Rente zunächst nur für den Geburtsjahrgang 2020 gilt? Wen benachteiligt das?</p>
      <p>2. Können kapitalgedeckte Systeme (Frühstart, pAV-Depot) das Umlageverfahren langfristig ersetzen – oder nur ergänzen?</p>
      <p>3. Wer profitiert stärker vom neuen System: Gutverdiener oder Geringverdiener? Begründe!</p>
      <p>4. Warum könnte die Frühstart-Rente trotz positivem Grundkonzept politisch scheitern?</p>
      <p>5. Inwiefern ist die Rentenreform auch eine Frage der Generationengerechtigkeit?</p>
    </div>
  </div>

  <!-- Quellen -->
  <div class="card">
    <div class="card-title">🔗 Originalquellen zum Weiterlesen</div>
    <div style="font-size:.85rem;line-height:2;">
      <p>📰 <a href="https://www.tagesschau.de/inland/innenpolitik/fruehstart-rente-eckpunkte-100.html" target="_blank" style="color:var(--accent2)">Tagesschau: Frühstart-Rente – Eckpunkte der Bundesregierung</a></p>
      <p>📰 <a href="https://www.tagesschau.de/wirtschaft/verbraucher/private-altersvorsorge-riesterreform-100.html" target="_blank" style="color:var(--accent2)">Tagesschau: Reform der privaten Altersvorsorge (Riester-Nachfolge)</a></p>
      <p>🏛️ <a href="https://www.bundesregierung.de/breg-de/aktuelles/kabinett-fruehstart-rente-2399880" target="_blank" style="color:var(--accent2)">Bundesregierung: Kabinett beschließt Eckpunkte Frühstart-Rente</a></p>
      <p>🏛️ <a href="https://www.bundesfinanzministerium.de/Content/DE/FAQ/fruehstart-rente.html" target="_blank" style="color:var(--accent2)">Bundesfinanzministerium: FAQ Frühstart-Rente</a></p>
      <p>🏛️ <a href="https://www.bundesregierung.de/breg-de/aktuelles/reform-private-altersvorsorge-2400072" target="_blank" style="color:var(--accent2)">Bundesregierung: FAQ Reform private Altersvorsorge</a></p>
      <p>🏛️ <a href="https://www.bundestag.de/dokumente/textarchiv/2026/kw13-de-altersvorsorge-1156798" target="_blank" style="color:var(--accent2)">Bundestag: Beschluss Altersvorsorgedepot (27.03.2026)</a></p>
    </div>
  </div>

  <div class="btn-row">
    <button class="btn btn-outline" onclick="goTab(3)">← Zurück</button>
    <button class="btn btn-accent" onclick="finalize()">✓ Lerneinheit abschließen</button>
  </div>
</div>

</div><!-- /content -->

<footer>
  Lernwebsite Wirtschaft | Klasse 12 | Bayern | Thema: Rentenreform 2026 — Frühstart-Rente & Altersvorsorgereformgesetz<br>
  Quellen: Bundesregierung, Bundesfinanzministerium, Bundestag, Tagesschau (Stand: April 2026)
</footer>

<script>
// ── STATE ──
const tabsDone = [false,false,false,false,false];
let currentTab = 0;

// Quiz correct answers (0-indexed options a=0, b=1, c=2)
const quizAnswers = [1, 1, 1, 1, 1, 1, 1, 1]; // b,b,b,b,b,b,b,b
const quizFeedback = [
  {ok:"✅ Richtig! Die gesetzliche RV basiert auf dem Umlageverfahren – dem sogenannten Generationenvertrag. Beiträge fließen direkt in die aktuellen Rentenzahlungen.", nok:"❌ Falsch. Die gesetzliche RV nutzt das Umlageverfahren: Beiträge der heutigen Erwerbstätigen finanzieren die aktuellen Rentnerinnen und Rentner."},
  {ok:"✅ Richtig! Der Staat zahlt monatlich 10 Euro in das Vorsorgedepot des Kindes – ab dem 6. Lebensjahr bis zur Volljährigkeit.", nok:"❌ Falsch. Die staatliche Prämie beträgt 10 Euro pro Monat (120 € pro Jahr)."},
  {ok:"✅ Richtig! Die Förderung beginnt ab dem 6. Lebensjahr und endet mit 18 Jahren. Das Depot bleibt bis zum Renteneintritt gesperrt.", nok:"❌ Falsch. Die staatliche Förderung läuft vom 6. Lebensjahr bis zur Volljährigkeit (18 Jahre)."},
  {ok:"✅ Richtig! Das neue AV-Depot bietet Wahlmöglichkeiten bei der Garantie (0, 80 oder 100 %), während Riester 100 % Beitragserhalt zwingend vorschrieb.", nok:"❌ Falsch. Beim neuen Depot ist die Garantie flexibel wählbar (0, 80 oder 100 %). Bei Riester war 100 % Beitragserhalt verpflichtend."},
  {ok:"✅ Richtig! Der Bundestag hat das Altersvorsorgereformgesetz am 27. März 2026 verabschiedet.", nok:"❌ Falsch. Das Kabinett beschloss den Entwurf am 17.12.2025 – der Bundestag verabschiedete das Gesetz am 27. März 2026."},
  {ok:"✅ Richtig! Selbstständige konnten Riester bisher nur eingeschränkt nutzen. Das neue AV-Depot bezieht sie vollständig ein.", nok:"❌ Falsch. Erstmals vollständig einbezogen werden Selbstständige und Freiberufler – sie hatten bei Riester nur eingeschränkten Zugang."},
  {ok:"✅ Richtig! Kritiker warnen: Ohne eine verpflichtende lebenslange Auszahlung könnten Sparer ihr Kapital zu früh aufbrauchen.", nok:"❌ Falsch. Das zentrale Kritikargument zur Auszahlungsphase ist der Verzicht auf eine lebenslange Auszahlung – das birgt das Risiko des vorzeitigen Kapitalverbrauchs."},
  {ok:"✅ Richtig! Das Rentenpaket 2025 stabilisiert das Rentenniveau von 48 % bis 2031.", nok:"❌ Falsch. Das Rentenniveau von 48 % ist durch das Rentenpaket 2025 bis zum Jahr 2031 gesetzlich festgeschrieben."}
];
let quizAnswered = 0;
let quizCorrect = 0;

// ── TABS ──
function goTab(n) {
  document.querySelectorAll('.section').forEach((s,i) => {
    s.classList.toggle('active', i === n);
  });
  document.querySelectorAll('.tab-btn').forEach((b,i) => {
    b.classList.toggle('active', i === n);
  });
  tabsDone[currentTab] = true;
  currentTab = n;
  updateProgress();
  window.scrollTo({top:0,behavior:'smooth'});
}

document.querySelectorAll('.tab-btn').forEach((btn, i) => {
  btn.addEventListener('click', () => goTab(i));
});

function updateProgress() {
  const done = tabsDone.filter(Boolean).length;
  document.getElementById('progressBar').style.width = (done/5*100) + '%';
  document.getElementById('progressLabel').textContent = done + ' von 5 Abschnitten bearbeitet';
  tabsDone.forEach((d, i) => {
    const el = document.getElementById('tn'+i);
    const btn = el.parentElement;
    if(d && i !== currentTab) {
      btn.classList.add('done');
      el.textContent = '✓';
    }
  });
}

// ── ACCORDION ──
function toggleAcc(head) {
  const body = head.nextElementSibling;
  head.classList.toggle('open');
  body.classList.toggle('open');
}

// ── QUIZ ──
function answer(qIdx, correctIdx, chosen) {
  const letters = ['a','b','c'];
  const chosenIdx = letters.indexOf(chosen);
  const isCorrect = chosenIdx === quizAnswers[qIdx];

  const card = document.getElementById('qcard'+qIdx);
  const opts = card.querySelectorAll('.quiz-opt');
  const fb = document.getElementById('qf'+qIdx);

  opts.forEach((opt, i) => {
    if(i === quizAnswers[qIdx]) opt.classList.add('correct');
    else if(i === chosenIdx && !isCorrect) opt.classList.add('wrong');
    else opt.classList.add('disabled');
  });

  fb.textContent = isCorrect ? quizFeedback[qIdx].ok : quizFeedback[qIdx].nok;
  fb.className = 'quiz-feedback show ' + (isCorrect ? 'ok' : 'nok');

  if(isCorrect) quizCorrect++;
  quizAnswered++;

  if(quizAnswered === 8) {
    setTimeout(showScore, 500);
  }
}

function showScore() {
  const wrap = document.getElementById('quizScore');
  document.getElementById('scoreNum').textContent = quizCorrect + '/8';
  let msg = '';
  if(quizCorrect >= 7) msg = '🎉 Ausgezeichnet! Du hast das Thema gut verstanden.';
  else if(quizCorrect >= 5) msg = '👍 Gut gemacht! Lies dir die falsch beantworteten Fragen nochmal durch.';
  else msg = '📚 Noch mal nachlesen empfohlen – schau dir die entsprechenden Abschnitte nochmal an.';
  document.getElementById('scoreMsg').textContent = msg;
  wrap.classList.add('show');
  wrap.scrollIntoView({behavior:'smooth',block:'center'});
}

// ── SLIDERS ──
const sliderVals = { fr_p:5, fr_w:5, fr_s:5, fr_l:5, pav_p:5, pav_w:5, pav_s:5, pav_l:5 };
function updateSlider(key, val) {
  sliderVals[key] = parseInt(val);
  document.getElementById('v_'+key).textContent = val;
  renderRadar();
}

const radarLabels = [
  { key:'p', label:'Umsetzungs-<br>wahrscheinlichkeit' },
  { key:'w', label:'Wirtschaftliche<br>Wirksamkeit' },
  { key:'s', label:'Soziale<br>Gerechtigkeit' },
  { key:'l', label:'Langfristige<br>Stabilität' }
];

function renderRadar() {
  const container = document.getElementById('radarBars');
  container.innerHTML = radarLabels.map(r => {
    const frVal = sliderVals['fr_'+r.key];
    const pavVal = sliderVals['pav_'+r.key];
    return `
      <div class="r-bar-row">
        <div class="r-bar-label">${r.label}</div>
        <div>
          <div style="font-size:.7rem;color:var(--accent2);margin-bottom:2px">🌱 Frühstart-Rente</div>
          <div class="r-bar-track"><div class="r-bar-fill fill-blue" style="width:${frVal*10}%"></div></div>
        </div>
        <div>
          <div style="font-size:.7rem;color:var(--accent5);margin-bottom:2px">💼 pAV-Reform</div>
          <div class="r-bar-track"><div class="r-bar-fill fill-purple" style="width:${pavVal*10}%"></div></div>
        </div>
      </div>`;
  }).join('');
}
renderRadar();

// ── CHAR COUNT ──
function countChars(textId, countId) {
  const len = document.getElementById(textId).value.length;
  document.getElementById(countId).textContent = len + ' Zeichen';
}

// ── FINALIZE ──
function finalize() {
  tabsDone[4] = true;
  updateProgress();
  alert('✅ Lerneinheit abgeschlossen!\n\nDeine Beurteilungen wurden notiert. Bereite dich nun auf die Klassendiskussion vor – bring deine Argumente mit!');
}
</script>
</body>
</html>

