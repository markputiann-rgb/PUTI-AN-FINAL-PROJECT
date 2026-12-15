<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Mark Elikien C. Puti-an | Creative Portfolio</title>

<style>
* {
    box-sizing: border-box;
}

:root {
    --ink: #111018;
    --panel: #1b1924;
    --paper: #f6f0e8;
    --muted: #c7bfce;
    --orange: #ff7043;
    --pink: #f45b9a;
    --purple: #9b7bff;
    --line: rgba(255,255,255,.14);
}

html {
    scroll-behavior: smooth;
}

body {
    margin: 0;
    min-height: 100vh;
    padding: 28px 18px;
    background-color: var(--ink);
    background-image:
        radial-gradient(ellipse at 12% 12%,
        rgba(244,91,154,.22), transparent 32%),
        radial-gradient(ellipse at 90% 78%,
        rgba(155,123,255,.2), transparent 35%),
        linear-gradient(135deg,
        #111018, #191522 55%, #0b0a10);
    color: var(--paper);
    font-family: Arial, Helvetica, sans-serif;
    overflow-x: hidden;
}

body::before {
    content: "";
    position: fixed;
    inset: 0;
    pointer-events: none;
    opacity: .14;
    background-image:
        radial-gradient(#fff .6px, transparent .6px);
    background-size: 8px 8px;
}

button {
    font: inherit;
    cursor: pointer;
}

.cover-page,
.portfolio-wrapper {
    position: relative;
    isolation: isolate;
    overflow: hidden;
    background: rgba(27,25,36,.88);
    border: 1px solid var(--line);
    border-radius: 28px;
    box-shadow: 0 28px 80px rgba(0,0,0,.4);
    backdrop-filter: blur(14px);
}

.cover-page {
    max-width: 960px;
    min-height: 570px;
    margin: 5vh auto;
    display: flex;
    flex-direction: column;
    align-items: flex-start;
    justify-content: center;
    padding: clamp(30px,7vw,85px);
}

.cover-page::before,
.portfolio-wrapper::before {
    content: "";
    position: absolute;
    z-index: -1;
    width: 340px;
    height: 340px;
    right: -95px;
    top: -110px;
    border-radius: 50%;
    background: linear-gradient(
        135deg, var(--orange), var(--pink), var(--purple)
    );
    filter: blur(2px);
    opacity: .72;
}

.cover-page::after {
    content: "ART / MUSIC / MOVEMENT";
    position: absolute;
    right: 30px;
    bottom: 25px;
    color: rgba(255,255,255,.32);
    font-size: 10px;
    letter-spacing: 4px;
    writing-mode: vertical-rl;
}

.eyebrow {
    display: inline-flex;
    align-items: center;
    gap: 10px;
    color: #ffb49e;
    font-size: 12px;
    font-weight: 800;
    letter-spacing: 3px;
    text-transform: uppercase;
}

.eyebrow::before {
    content: "";
    width: 28px;
    height: 2px;
    background: var(--orange);
}

.cover-page h1 {
    max-width: 750px;
    margin: 22px 0 18px;
    font-size: clamp(46px,9vw,100px);
    line-height: .94;
    letter-spacing: -5px;
    text-transform: uppercase;
}

.cover-page h1 span {
    display: block;
    color: transparent;
    -webkit-text-stroke: 1.5px var(--paper);
}

.cover-page p {
    max-width: 520px;
    color: var(--muted);
    font-size: 17px;
    line-height: 1.8;
    margin: 0 0 28px;
}

.primary-btn,
.small-btn {
    border: 0;
    color: #171018;
    font-weight: 900;
    text-transform: uppercase;
    letter-spacing: 1px;
    background: linear-gradient(
        110deg, var(--orange), #ffb16e
    );
    box-shadow: 0 8px 26px rgba(255,112,67,.22);
    transition: transform .2s, filter .2s;
}

.primary-btn {
    padding: 15px 24px;
    border-radius: 999px;
}

.primary-btn:hover,
.small-btn:hover {
    transform: translateY(-3px);
    filter: brightness(1.1);
}

.main-page {
    display: none;
    max-width: 1160px;
    margin: 20px auto;
    position: relative;
    z-index: 1;
}

.main-page.active {
    display: block;
}

.floating-toggle {
    display: flex;
    justify-content: flex-end;
    gap: 10px;
    flex-wrap: wrap;
    margin-bottom: 16px;
}

.small-btn {
    padding: 11px 16px;
    border-radius: 999px;
    font-size: 11px;
}

.small-btn.secondary {
    background: transparent;
    border: 1px solid var(--line);
    color: var(--paper);
    box-shadow: none;
}

.portfolio-wrapper {
    padding: clamp(20px,4vw,48px);
}

.portfolio-wrapper::before {
    width: 280px;
    height: 280px;
    right: -150px;
    top: 150px;
    opacity: .25;
    filter: blur(35px);
}

.hero {
    display: grid;
    grid-template-columns: 220px 1fr;
    gap: 34px;
    align-items: center;
    padding: 12px 0 36px;
    border-bottom: 1px solid var(--line);
}

.avatar {
    width: 190px;
    height: 220px;
    border-radius: 100px 100px 28px 28px;
    display: flex;
    align-items: center;
    justify-content: center;
    margin: auto;
    background: linear-gradient(
        145deg, var(--orange), var(--pink) 50%, var(--purple)
    );
    color: #171018;
    font-size: 55px;
    font-weight: 1000;
    letter-spacing: -4px;
    box-shadow: 12px 12px 0 rgba(255,255,255,.06);
    transform: rotate(-3deg);
    border: 5px solid rgba(255,255,255,.13);
}

.intro h1 {
    margin: 15px 0;
    font-size: clamp(32px,5vw,58px);
    line-height: 1;
    letter-spacing: -2px;
    text-transform: uppercase;
    overflow-wrap: anywhere;
}

.highlight {
    display: inline-block;
    padding: 8px 12px;
    border-radius: 5px;
    background: rgba(244,91,154,.13);
    border: 1px solid rgba(244,91,154,.45);
    color: #ff9ac4;
    font-size: 11px;
    letter-spacing: 2px;
    text-transform: uppercase;
    font-weight: 800;
}

.intro p {
    max-width: 650px;
    color: var(--muted);
    font-size: 16px;
    line-height: 1.8;
}

.section-heading {
    display: flex;
    align-items: center;
    gap: 14px;
    margin: 30px 0 16px;
    font-size: 12px;
    letter-spacing: 3px;
    text-transform: uppercase;
    color: #ffb49e;
}

.section-heading::after {
    content: "";
    height: 1px;
    flex: 1;
    background: var(--line);
}

.stats-grid {
    display: grid;
    grid-template-columns: repeat(3,minmax(0,1fr));
    gap: 16px;
}

.card,
.details ul,
.form-box {
    position: relative;
    overflow: hidden;
    background: linear-gradient(
        145deg,
        rgba(255,255,255,.065),
        rgba(255,255,255,.018)
    );
    border: 1px solid var(--line);
    border-radius: 18px;
    padding: 22px;
}

.card::before {
    content: "";
    position: absolute;
    right: -25px;
    top: -25px;
    width: 75px;
    height: 75px;
    border-radius: 50%;
    background: var(--pink);
    opacity: .12;
    filter: blur(4px);
}

.card:nth-child(2)::before {
    background: var(--orange);
}

.card:nth-child(3)::before {
    background: var(--purple);
}

.label {
    display: block;
    margin-bottom: 14px;
    color: var(--orange);
    font-size: 11px;
    letter-spacing: 2px;
    text-transform: uppercase;
    font-weight: 900;
}

.card p,
.form-box p {
    position: relative;
    color: var(--paper);
    font-size: 15px;
    line-height: 1.8;
    margin: 0;
}

.details {
    display: grid;
    grid-template-columns: 1fr 1fr;
    gap: 16px;
}

.details ul {
    list-style: none;
    margin: 0;
    padding: 22px;
}

.details li {
    padding: 12px 0;
    color: var(--muted);
    border-bottom: 1px solid rgba(255,255,255,.09);
    font-size: 14px;
    line-height: 1.5;
}

.details li::before {
    content: "✦";
    color: var(--pink);
    margin-right: 10px;
}

.details li:last-child {
    border-bottom: 0;
}

.form-box {
    margin-top: 16px;
    background: linear-gradient(
        110deg,
        rgba(255,112,67,.12),
        rgba(155,123,255,.1)
    );
}

.form-box h2 {
    font-size: 24px;
    margin: 0 0 12px;
    text-transform: uppercase;
    letter-spacing: -.5px;
}

.footer {
    margin-top: 22px;
    text-align: center;
    color: #8f8799;
    font-size: 11px;
    letter-spacing: 2px;
    text-transform: uppercase;
}


.avatar {
    width: 150px;
    height: 150px;
    border-radius: 0;
}

    .hero {
        grid-template-columns: 1fr; 
        text-align: center;
        gap: 22px;
    }

    .avatar {
        width: 150px;
        height: 170px;
        font-size: 44px;
    }

    .intro p {
        margin-left: auto;
        margin-right: auto;
    }

    .stats-grid,
    .details {
        grid-template-columns: 1fr;
    }

    .cover-page {
        min-height: 540px;
    }

    .cover-page h1 {
        letter-spacing: -2px;
    }

    .cover-page::after {
        font-size: 8px;
        right: 14px;
    }

    .portfolio-wrapper {
        padding: 24px 17px;
    }

    .floating-toggle {
        justify-content: center;
    }
}


/* ARTISTIC EDITION — editorial collage / expressive portfolio */
@import url('https://fonts.googleapis.com/css2?family=DM+Mono:wght@400;500&family=Space+Grotesk:wght@400;500;600;700&family=Syne:wght@700;800&display=swap');
:root {
  --ink:#11110f; --panel:#191916; --paper:#f4f0e6; --muted:#b9b5aa;
  --orange:#ff5b35; --pink:#ff3f91; --purple:#b4ff39; --line:rgba(244,240,230,.16);
}
body {
  font-family:'Space Grotesk',Arial,sans-serif;
  background-color:#11110f;
  background-image:linear-gradient(120deg,rgba(255,91,53,.07),transparent 38%),
    radial-gradient(circle at 82% 15%,rgba(180,255,57,.09),transparent 24%),
    repeating-linear-gradient(0deg,transparent 0 39px,rgba(255,255,255,.025) 40px);
}
body::before {opacity:.08;background-size:5px 5px;}
.cover-page,.portfolio-wrapper {
  border-radius:5px;border:1px solid rgba(244,240,230,.22);
  background:rgba(25,25,22,.94);backdrop-filter:blur(18px);
  box-shadow:14px 14px 0 rgba(255,91,53,.12),0 35px 100px rgba(0,0,0,.45);
}
.cover-page {min-height:650px;margin:4vh auto;padding:clamp(28px,8vw,100px);}
.cover-page::before {width:390px;height:390px;right:-110px;top:-105px;border-radius:48% 52% 61% 39%;
  background:linear-gradient(135deg,#ff5b35 0 28%,#ff3f91 52%,#b4ff39 100%);opacity:.9;transform:rotate(-18deg);}
.cover-page::after {content:'CREATIVE PRACTICE  /  001';writing-mode:horizontal-tb;right:28px;bottom:26px;
  font-family:'DM Mono',monospace;color:rgba(244,240,230,.55);letter-spacing:2px;}
.eyebrow {font-family:'DM Mono',monospace;color:var(--purple);letter-spacing:2px;font-size:11px;}
.eyebrow::before {background:var(--purple);width:36px;}
.cover-page h1,.intro h1,.form-box h2 {font-family:'Syne','Space Grotesk',sans-serif;font-weight:800;}
.cover-page h1 {font-size:clamp(54px,10vw,112px);letter-spacing:-.075em;line-height:.88;margin:30px 0 24px;max-width:800px;}
.cover-page h1 span {-webkit-text-stroke:1.6px var(--paper);text-shadow:5px 5px 0 rgba(255,63,145,.12);}
.cover-page p {font-size:17px;max-width:470px;color:#c9c5ba;}
.primary-btn,.small-btn {background:var(--purple);color:#11110f;border-radius:3px;box-shadow:5px 5px 0 var(--orange);font-family:'DM Mono',monospace;font-size:11px;}
.primary-btn {padding:17px 24px;}
.primary-btn:hover,.small-btn:hover {transform:translate(-2px,-2px);box-shadow:8px 8px 0 var(--orange);}
.main-page {max-width:1180px;}
.portfolio-wrapper {padding:clamp(22px,5vw,58px);}
.portfolio-wrapper::before {width:300px;height:300px;right:-140px;top:200px;background:var(--purple);opacity:.12;}
.hero {grid-template-columns:260px 1fr;gap:48px;padding:20px 0 48px;border-bottom:1px dashed rgba(244,240,230,.3);}
.avatar {width:220px;height:250px;border-radius:4px;transform:rotate(-4deg);border:8px solid var(--paper);
  background:linear-gradient(145deg,#ff5b35 0 35%,#ff3f91 35% 65%,#b4ff39 65%);
  box-shadow:12px 12px 0 var(--purple);position:relative;}
.avatar::before {content:'M / C';font-family:'Syne',sans-serif;font-size:45px;font-weight:800;color:#11110f;transform:rotate(4deg);}
.intro h1 {font-size:clamp(38px,6vw,72px);letter-spacing:-.07em;line-height:.92;margin:18px 0;}
.highlight {background:var(--purple);border:0;color:#11110f;border-radius:2px;font-family:'DM Mono',monospace;letter-spacing:1px;}
.section-heading {font-family:'DM Mono',monospace;color:var(--purple);letter-spacing:2px;margin:38px 0 18px;}
.section-heading::after {background:repeating-linear-gradient(90deg,var(--line) 0 8px,transparent 8px 13px);}
.stats-grid {gap:18px;}
.card,.details ul,.form-box {border-radius:4px;border:1px solid rgba(244,240,230,.2);background:#20201b;padding:25px;}
.card {transition:transform .25s,border-color .25s;}
.card:hover {transform:translateY(-7px) rotate(-1deg);border-color:var(--purple);}
.card:nth-child(2) {transform:translateY(12px);}
.card:nth-child(2):hover {transform:translateY(4px) rotate(1deg);}
.card::before {background:var(--purple);opacity:.17;}
.label {font-family:'DM Mono',monospace;color:var(--orange);letter-spacing:1.5px;}
.details {gap:18px;}
.details ul {position:relative;}
.details ul:first-child {border-top:4px solid var(--orange);}
.details ul:last-child {border-top:4px solid var(--purple);}
.details li::before {content:'↗';color:var(--purple);font-weight:bold;}
.form-box {margin-top:30px;background:linear-gradient(110deg,rgba(255,91,53,.13),rgba(180,255,57,.07));border-left:5px solid var(--orange);}
.form-box h2 {font-size:clamp(25px,4vw,42px);letter-spacing:-.04em;}
.footer {font-family:'DM Mono',monospace;letter-spacing:1.5px;}
@media(max-width:700px){
  .hero{grid-template-columns:1fr;gap:30px;}
  .avatar{width:165px;height:180px;}
  .cover-page{min-height:570px;}
  .cover-page::before{width:250px;height:250px;right:-120px;top:-90px;}
  .card:nth-child(2){transform:none;}
}


/* Interactive card states + accessible keyboard focus */
.card {
  cursor: pointer;
  min-height: 190px;
  transform: translateZ(0);
  transition: transform .28s cubic-bezier(.2,.8,.2,1),
              box-shadow .28s ease, border-color .28s ease,
              background .28s ease;
  will-change: transform;
}
.card:hover,
.card:focus-visible {
  transform: translateY(-9px) rotate(-1deg) scale(1.015);
  border-color: var(--purple);
  box-shadow: 8px 8px 0 rgba(180,255,57,.18), 0 18px 35px rgba(0,0,0,.25);
  outline: none;
}
.card.is-active {
  transform: translateY(-5px) scale(1.025);
  border-color: var(--orange);
  background: linear-gradient(145deg,rgba(255,91,53,.16),rgba(180,255,57,.08));
  box-shadow: 0 0 0 2px rgba(255,91,53,.12), 10px 10px 0 rgba(255,91,53,.15);
}
.card.is-active::after {
  content: '✦ SELECTED';
  display: inline-block;
  margin-top: 16px;
  color: var(--purple);
  font: 10px 'DM Mono', monospace;
  letter-spacing: 1.5px;
}
.primary-btn:focus-visible,
.small-btn:focus-visible {
  outline: 3px solid var(--paper);
  outline-offset: 4px;
}

/* Responsive tablet and mobile layouts */
@media (max-width: 900px) {
  body { padding: 18px 14px; }
  .hero { grid-template-columns: 200px minmax(0,1fr); gap: 30px; }
  .avatar { width: 175px; height: 195px; }
  .stats-grid { grid-template-columns: repeat(2,minmax(0,1fr)); }
  .card:nth-child(2) { transform: none; }
  .card:nth-child(2):hover { transform: translateY(-9px) rotate(1deg); }
}
@media (max-width: 640px) {
  body { padding: 12px 10px; }
  .cover-page { min-height: 520px; margin: 2vh auto; padding: 28px 22px; }
  .cover-page h1 { font-size: clamp(42px,13vw,68px); letter-spacing: -.06em; }
  .cover-page p { font-size: 15px; line-height: 1.65; }
  .cover-page::before { width: 230px; height: 230px; right: -100px; top: -75px; }
  .cover-page::after { right: 14px; bottom: 14px; font-size: 8px; letter-spacing: 1px; }
  .floating-toggle { justify-content: stretch; }
  .floating-toggle button { flex: 1 1 140px; }
  .portfolio-wrapper { padding: 22px 16px; }
  .hero { grid-template-columns: 1fr; text-align: center; gap: 28px; padding-bottom: 32px; }
  .avatar { width: 145px; height: 155px; margin: 8px auto; }
  .intro h1 { font-size: clamp(34px,10vw,52px); }
  .intro p { font-size: 15px; margin-left: auto; margin-right: auto; }
  .stats-grid, .details { grid-template-columns: 1fr; }
  .card { min-height: 0; }
  .card:nth-child(2) { transform: none; }
  .card:nth-child(2):hover { transform: translateY(-7px) rotate(1deg); }
  .section-heading { margin-top: 28px; font-size: 10px; letter-spacing: 1.5px; }
  .card, .details ul, .form-box { padding: 20px; }
}
@media (prefers-reduced-motion: reduce) {
  *, *::before, *::after { scroll-behavior: auto !important; transition: none !important; animation: none !important; }
}

/* Extra detail layer: creative profile, process, and mini timeline */
.detail-layer {
  margin-top: 34px;
  padding-top: 8px;
}
.detail-intro {
  display:flex; align-items:flex-end; justify-content:space-between;
  gap:18px; flex-wrap:wrap; margin: 12px 0 20px;
}
.detail-intro h2 {
  font:800 clamp(28px,5vw,54px)/.95 'Syne','Space Grotesk',sans-serif;
  letter-spacing:-.06em; margin:0; max-width:650px;
}
.detail-intro p {
  max-width:390px; margin:0; color:var(--muted);
  font-size:14px; line-height:1.75;
}
.detail-grid {
  display:grid; grid-template-columns:repeat(2,minmax(0,1fr)); gap:18px;
}
.detail-panel {
  position:relative; padding:clamp(20px,3vw,30px);
  border:1px solid rgba(244,240,230,.2); background:#1c1c17;
  overflow:hidden; min-width:0;
}
.detail-panel::after {
  content:attr(data-mark); position:absolute; right:12px; top:-22px;
  font:800 100px/1 'Syne',sans-serif; color:rgba(244,240,230,.045);
  pointer-events:none;
}
.detail-panel h3 {
  margin:0 0 12px; font:800 23px 'Syne',sans-serif;
  letter-spacing:-.04em; position:relative;
}
.detail-panel p { color:var(--muted); line-height:1.8; font-size:14px; margin:0; position:relative; }
.tag-list { display:flex; flex-wrap:wrap; gap:8px; margin-top:18px; }
.tag {
  display:inline-block; padding:8px 10px; border:1px solid rgba(244,240,230,.22);
  color:var(--paper); font:10px 'DM Mono',monospace; letter-spacing:.7px;
}
.process-list { display:grid; gap:12px; margin-top:18px; }
.process-step { display:grid; grid-template-columns:42px 1fr; gap:12px; align-items:start; }
.process-step b {
  color:var(--purple); font:12px 'DM Mono',monospace; padding-top:3px;
}
.process-step strong { display:block; margin-bottom:4px; color:var(--paper); }
.process-step span { display:block; color:var(--muted); font-size:13px; line-height:1.65; }
.timeline { margin-top:18px; border-left:1px solid rgba(180,255,57,.45); padding-left:20px; display:grid; gap:18px; }
.timeline-item { position:relative; }
.timeline-item::before {
  content:""; position:absolute; left:-25px; top:5px; width:8px; height:8px;
  background:var(--purple); border:2px solid #1c1c17; border-radius:50%;
}
.timeline-item small { color:var(--orange); font:10px 'DM Mono',monospace; letter-spacing:1px; }
.timeline-item strong { display:block; margin:5px 0; }
.timeline-item p { font-size:13px; }
.detail-panel.wide { grid-column:1/-1; }
.detail-toggle {
  margin-top:18px; padding:10px 13px; color:var(--purple); background:transparent;
  border:1px solid rgba(180,255,57,.45); font:11px 'DM Mono',monospace;
}
.detail-extra { display:none; margin-top:15px; padding-top:15px; border-top:1px dashed var(--line); }
.detail-extra.open { display:block; animation:detailReveal .35s ease both; }
@keyframes detailReveal { from {opacity:0; transform:translateY(8px)} to {opacity:1;transform:translateY(0)} }
@media(max-width:700px) {
  .detail-grid { grid-template-columns:1fr; }
  .detail-panel.wide { grid-column:auto; }
  .detail-intro { align-items:flex-start; }
  .detail-intro h2 { font-size:clamp(30px,10vw,44px); }
}
@media(prefers-reduced-motion:reduce) {
  .detail-extra.open { animation:none; }
}

</style>
</head>

<body>

<div class="cover-page" id="coverPage">
    <span class="eyebrow">Personal portfolio / 2026</span>

    <h1>
        Mark Elikien
        <span>C. Puti-an</span>
    </h1>

    <p>
        A little space for my creativity, interests, and the things
        that inspire me — from painting and music to dance and basketball.
    </p>

    <button class="primary-btn" onclick="showMainPage()">
        Explore my portfolio ↗
    </button>
</div>

<main class="main-page" id="mainPage">

    <div class="floating-toggle">
        <button class="small-btn secondary" onclick="toggleCoverPage()">
            Toggle cover
        </button>

        <button class="small-btn" onclick="backToCoverPage()">
            Back to cover ↗
        </button>
    </div>

    <div class="portfolio-wrapper">

        <section class="hero">
            <div class="avatar"> </div>

            <div class="intro">
                <span class="eyebrow">Get to know me</span>

                <h1>Mark Elikien<br>C. Puti-an</h1>

                <span class="highlight">
                    Creative mind · Active life
                </span>

                <p>
                    Hello! I am Mark Elikien C. Puti-an, a creative
                    individual who enjoys painting, rap, dancing,
                    and playing basketball. I love expressing myself
                    through art, music, and especially esmiringhoy.
                </p>
            </div>
        </section>

        <div class="section-heading">01 / The basics</div>

        <section class="stats-grid">

            <article class="card">
                <span class="label">Personal information</span>
                <p>
                    <strong>Name</strong><br>
                    Mark Elikien C. Puti-an<br><br>
                    <strong>Age</strong><br>
                    24 years old
                </p>
            </article>

            <article class="card">
                <span class="label">Hobbies</span>
                <p>
                    Painting, rap, dance, and basketball.
                    These activities let me express my creativity
                    and stay active.
                </p>
            </article>

            <article class="card">
                <span class="label">Interests</span>
                <p>
                    Visual arts, music, dancing, sports,
                    and learning new skills.
                </p>
            </article>

        </section>

        <div class="section-heading">02 / What I enjoy</div>

        <section class="details">

            <ul>
                <span class="label">My hobbies</span>
                <li>Painting and creating art</li>
                <li>Listening to and enjoying rap music</li>
                <li>Dancing and learning new moves</li>
                <li>Playing basketball with friends</li>
            </ul>

            <ul>
                <span class="label">My personal goals</span>
                <li>Improve my artistic skills</li>
                <li>Explore music and creative expression</li>
                <li>Develop my dancing abilities</li>
                <li>Stay active and improve in basketball</li>
            </ul>

        </section>


        <!-- 03 / Expanded creative profile -->
        <section class="detail-layer" aria-labelledby="detailTitle">
          <div class="section-heading">03 / Beyond the basics</div>
          <div class="detail-intro">
            <h2 id="detailTitle">A closer look<br>at my creative side.</h2>
            <p>A more detailed snapshot of what motivates me, how I explore ideas, and the skills I want to keep developing.</p>
          </div>

          <div class="detail-grid">
            <article class="detail-panel" data-mark="A">
              <span class="label">Creative identity</span>
              <h3>Curious by nature.<br>Creative by choice.</h3>
              <p>I enjoy experimenting with different ways to express myself. Art gives me room to imagine, music helps me connect with rhythm and emotion, and movement keeps me energized.</p>
              <div class="tag-list">
                <span class="tag">VISUAL EXPRESSION</span><span class="tag">RHYTHM</span><span class="tag">MOVEMENT</span><span class="tag">COLLABORATION</span>
              </div>
            </article>

            <article class="detail-panel" data-mark="B">
              <span class="label">My creative process</span>
              <h3>From spark<br>to finished idea.</h3>
              <div class="process-list">
                <div class="process-step"><b>01</b><div><strong>Observe</strong><span>Collect inspiration from everyday life, people, sounds, and visual details.</span></div></div>
                <div class="process-step"><b>02</b><div><strong>Experiment</strong><span>Try different approaches, practice, and allow room for unexpected ideas.</span></div></div>
                <div class="process-step"><b>03</b><div><strong>Refine</strong><span>Review the result, notice what can improve, and keep learning.</span></div></div>
              </div>
            </article>

            <article class="detail-panel" data-mark="C">
              <span class="label">Skills I’m building</span>
              <h3>Always in<br>progress.</h3>
              <p>These are areas I want to strengthen through practice and exploration—not a list of claimed professional qualifications.</p>
              <div class="tag-list">
                <span class="tag">PAINTING TECHNIQUES</span><span class="tag">MUSIC & FLOW</span><span class="tag">DANCE CONFIDENCE</span><span class="tag">TEAM PLAY</span><span class="tag">CREATIVE DISCIPLINE</span>
              </div>
              <button class="detail-toggle" type="button" aria-expanded="false" aria-controls="skillsExtra" onclick="toggleDetail('skillsExtra', this)">＋ READ MY PERSONAL NOTES</button>
              <div class="detail-extra" id="skillsExtra">
                <p>I believe improvement comes from consistency. I want to keep practicing, learning from feedback, and being open to new techniques while developing my own style.</p>
              </div>
            </article>

            <article class="detail-panel" data-mark="D">
              <span class="label">Personal timeline</span>
              <h3>Small steps<br>make a direction.</h3>
              <div class="timeline">
                <div class="timeline-item"><small>INTEREST</small><strong>Discover what excites me</strong><p>Explore painting, rap, dance, and basketball as outlets for creativity and energy.</p></div>
                <div class="timeline-item"><small>PRACTICE</small><strong>Keep showing up</strong><p>Build confidence by trying, repeating, and learning from each experience.</p></div>
                <div class="timeline-item"><small>NEXT CHAPTER</small><strong>Make and share more</strong><p>Continue developing my abilities and find opportunities to present creative work.</p></div>
              </div>
            </article>

            <article class="detail-panel wide" data-mark="✳">
              <span class="label">Personal statement</span>
              <h3>“Creativity grows when I give myself permission to explore.”</h3>
              <p>My portfolio is a work in progress, just like me. I want it to reflect not only the things I enjoy today, but also the new ideas, skills, and experiences I discover along the way.</p>
              <button class="detail-toggle" type="button" aria-expanded="false" aria-controls="statementExtra" onclick="toggleDetail('statementExtra', this)">＋ SHOW MORE</button>
              <div class="detail-extra" id="statementExtra">
                <p>Whether I’m making art, enjoying music, dancing, or playing a game with others, I value creativity, effort, and the opportunity to improve. I’m excited to keep building my own path and documenting the journey here.</p>
              </div>
            </article>
          </div>
        </section>

        <section class="form-box">
            <h2>Thanks for stopping by.</h2>
            <p>
                This portfolio shares a little about who I am and
                the activities I enjoy. I believe creativity grows
                when you keep exploring, practicing, and trying new things.
            </p>
        </section>

        <div class="footer">
            Made with creativity · Mark's portfolio
        </div>

    </div>
</main>

<script>

function toggleDetail(id, button) {
    const panel = document.getElementById(id);
    const isOpen = panel.classList.toggle('open');
    button.setAttribute('aria-expanded', String(isOpen));
    button.textContent = isOpen ? '− SHOW LESS' : '＋ ' + (id === 'skillsExtra' ? 'READ MY PERSONAL NOTES' : 'SHOW MORE');
}

function showMainPage() {
    document.getElementById("coverPage").style.display = "none";
    document.getElementById("mainPage").classList.add("active");
    window.scrollTo({top: 0, behavior: "smooth"});
}

function backToCoverPage() {
    document.getElementById("mainPage").classList.remove("active");
    document.getElementById("coverPage").style.display = "flex";
    window.scrollTo({top: 0, behavior: "smooth"});
}

function toggleCoverPage() {
    const cover = document.getElementById("coverPage");

    cover.style.display =
        getComputedStyle(cover).display === "none"
        ? "flex"
        : "none";
}

// Make the information cards interactive with mouse, touch, and keyboard.
document.querySelectorAll('.card').forEach((card) => {
    card.setAttribute('tabindex', '0');
    card.setAttribute('role', 'button');
    card.setAttribute('aria-pressed', 'false');
    card.setAttribute('aria-label', card.querySelector('.label')?.textContent.trim() + ' card. Select to highlight.');

    function toggleCard() {
        const active = card.classList.toggle('is-active');
        card.setAttribute('aria-pressed', String(active));
    }

    card.addEventListener('click', toggleCard);
    card.addEventListener('keydown', (event) => {
        if (event.key === 'Enter' || event.key === ' ') {
            event.preventDefault();
            toggleCard();
        }
    });
});

</script>

</body>
</html>
