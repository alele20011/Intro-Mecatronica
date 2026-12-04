---
title: "Proyecto Final: Catapulta y Escaneo 3D"
---

<style>
.md-sidebar--secondary, .md-sidebar--primary { display: none !important; }
.md-main__inner.md-grid { max-width: 68rem; }
.md-content { flex: 1 1 100%; max-width: none; width: 100%; }
.md-content__inner { margin: 1rem .6rem; }
.md-content__button { display: none; }
.md-typeset .ap { --ink:#1d1d1f; --mut:#6e6e73; --bg:#f5f5f7; --card:#fff; --acc:#0071e3; --red:#ff3b30;
  font-family:-apple-system,BlinkMacSystemFont,"SF Pro Display","Segoe UI",Roboto,Helvetica,Arial,sans-serif;
  color:var(--ink); -webkit-font-smoothing:antialiased; }
.ap * { box-sizing:border-box; }
.ap h1,.ap h2,.ap h3,.ap h4 { font-family:inherit; margin:0; letter-spacing:-.02em; color:inherit; border:0; }
.ap p { margin:0; }
.ap section { margin:0 0 1.2rem; border-radius:28px; padding:3.2rem 2.4rem; background:var(--bg); overflow:hidden; }
.ap section.dark { background:#000; color:#f5f5f7; }
.ap .eyebrow { font-size:.8rem; font-weight:600; letter-spacing:.12em; text-transform:uppercase; color:var(--acc); margin-bottom:.7rem; }
.ap .dark .eyebrow { color:#2997ff; }
.ap h2.big { font-size:clamp(1.9rem,4.4vw,3rem); font-weight:700; line-height:1.06; margin-bottom:.9rem; }
.ap .lead { font-size:1.12rem; line-height:1.5; color:var(--mut); max-width:40rem; }
.ap .dark .lead { color:#a1a1a6; }
.ap .grad { background:linear-gradient(90deg,#2997ff,#bf5af2 55%,#ff375f); -webkit-background-clip:text; background-clip:text; color:transparent; }
/* HERO */
.ap .hero { background:radial-gradient(120% 90% at 20% 0%,#1d2b64 0%,#000 60%); color:#fff; text-align:center; padding:5rem 1.6rem 3.4rem; position:relative; }
.ap .hero::after { content:""; position:absolute; inset:auto -10% -40% -10%; height:60%; background:radial-gradient(closest-side,rgba(191,90,242,.35),transparent); filter:blur(30px); animation:pulse 7s ease-in-out infinite; }
@keyframes pulse { 50% { transform:translateY(-18px) scale(1.08); opacity:.7; } }
.ap .hero h1 { font-size:clamp(2.3rem,7vw,4.6rem); font-weight:800; line-height:1.02; position:relative; z-index:1; }
.ap .hero .sub { font-size:1.2rem; color:#c7c7cc; margin:1rem auto 0; max-width:34rem; position:relative; z-index:1; }
.ap .meta { margin-top:1.4rem; font-size:.85rem; color:#8e8e93; position:relative; z-index:1; }
.ap .stats { display:grid; grid-template-columns:repeat(4,1fr); gap:.8rem; margin-top:2.6rem; position:relative; z-index:1; }
.ap .stat { background:rgba(255,255,255,.08); backdrop-filter:blur(14px); -webkit-backdrop-filter:blur(14px); border:1px solid rgba(255,255,255,.12); border-radius:20px; padding:1.2rem .6rem; }
.ap .stat b { display:block; font-size:2.3rem; font-weight:700; letter-spacing:-.03em; }
.ap .stat span { font-size:.78rem; color:#a1a1a6; }
/* reveal */
.ap .rv { opacity:0; transform:translateY(26px); transition:opacity .8s cubic-bezier(.2,.7,.2,1),transform .8s cubic-bezier(.2,.7,.2,1); }
.ap .rv.in { opacity:1; transform:none; }
@media (prefers-reduced-motion:reduce) { .ap .rv { opacity:1; transform:none; transition:none; } .ap .hero::after { animation:none; } }
/* TABS / CHIPS */
.ap .chips { display:flex; flex-wrap:wrap; gap:.5rem; margin:1.6rem 0 1.2rem; }
.ap .chip { appearance:none; border:0; cursor:pointer; font:inherit; font-size:.92rem; font-weight:500; padding:.55rem 1.05rem; border-radius:99px; background:#e8e8ed; color:var(--ink); transition:all .25s; }
.ap .chip:hover { background:#d9d9df; }
.ap .chip.on { background:var(--ink); color:#fff; transform:scale(1.04); }
.ap .dark .chip { background:#1d1d1f; color:#f5f5f7; }
.ap .dark .chip.on { background:#f5f5f7; color:#000; }
/* DISTANCE */
.ap .dist-box { background:#0b0b0d; border:1px solid #1f1f23; border-radius:22px; padding:1.2rem; margin-top:1rem; }
.ap .dist-box svg { width:100%; height:auto; display:block; }
.ap .readout { display:flex; align-items:baseline; gap:.8rem; flex-wrap:wrap; margin-top:.8rem; }
.ap .readout b { font-size:3rem; font-weight:700; letter-spacing:-.03em; }
.ap .readout span { color:#a1a1a6; }
.ap .ok { color:#30d158; font-weight:600; }
/* PARTS */
.ap .parts { display:grid; grid-template-columns:1.1fr 1fr; gap:1.4rem; align-items:center; }
.ap .stage { overflow:hidden; padding:0 3.2rem 1.4rem 1rem; background:var(--card); border-radius:22px; min-height:330px; display:flex; align-items:center; justify-content:center; position:relative; box-shadow:0 1px 3px rgba(0,0,0,.06); }
.ap .box { border:2px solid var(--acc); background:linear-gradient(135deg,rgba(0,113,227,.12),rgba(191,90,242,.14)); border-radius:8px; position:relative; transition:width .6s cubic-bezier(.2,.7,.2,1),height .6s cubic-bezier(.2,.7,.2,1); }
.ap .box i { position:absolute; font-style:normal; font-size:.72rem; color:var(--mut); white-space:nowrap; }
.ap .box .w { left:50%; top:100%; transform:translate(-50%,.35rem); }
.ap .box .h { left:100%; top:50%; transform:translate(.5rem,-50%); }
.ap .info h3 { font-size:1.9rem; font-weight:700; margin-bottom:.4rem; }
.ap .info p { color:var(--mut); line-height:1.5; }
.ap .dims { display:flex; gap:.6rem; margin-top:1rem; flex-wrap:wrap; }
.ap .dims div { background:var(--card); border-radius:14px; padding:.7rem 1rem; min-width:5.2rem; }
.ap .dims b { display:block; font-size:1.3rem; }
.ap .dims span { font-size:.72rem; color:var(--mut); }
.ap .note { font-size:.78rem; color:var(--mut); margin-top:1rem; }
/* MECHANISM + PRINT cards */
.ap .cards { display:grid; grid-template-columns:repeat(3,1fr); gap:.9rem; margin-top:1.8rem; }
.ap .card { background:var(--card); border-radius:22px; padding:1.5rem 1.3rem; transition:transform .35s cubic-bezier(.2,.7,.2,1),box-shadow .35s; }
.ap .card:hover { transform:translateY(-6px); box-shadow:0 18px 40px rgba(0,0,0,.12); }
.ap .dark .card { background:#161618; }
.ap .dark .card:hover { box-shadow:0 18px 40px rgba(41,151,255,.18); }
.ap .card .ic { font-size:1.7rem; margin-bottom:.6rem; }
.ap .card h4 { font-size:1.12rem; font-weight:650; margin-bottom:.35rem; }
.ap .card p { font-size:.93rem; line-height:1.45; color:var(--mut); }
.ap .dark .card p { color:#a1a1a6; }
.ap .big-num { font-size:2.6rem; font-weight:700; letter-spacing:-.03em; }
/* PIPELINE */
.ap .steps { display:grid; grid-template-columns:repeat(4,1fr); gap:.8rem; margin-top:1.8rem; }
.ap .step { display:flex; flex-direction:column; justify-content:flex-start; align-items:flex-start; position:relative; background:#161618; border:1px solid #232327; border-radius:20px; padding:1.3rem 1.1rem; cursor:pointer; transition:all .3s; text-align:left; color:inherit; font:inherit; appearance:none; }
.ap .step:hover { border-color:#3a3a40; }
.ap .step.on { background:linear-gradient(160deg,#1c2a52,#2a1a4a); border-color:#4c5fd5; transform:translateY(-4px); }
.ap .step .n { font-size:.75rem; letter-spacing:.1em; color:#2997ff; font-weight:600; }
.ap .step h4 { font-size:1.15rem; margin:.3rem 0 .1rem; font-weight:650; }
.ap .step small { color:#8e8e93; }
.ap .detail { margin-top:1rem; background:#111113; border:1px solid #232327; border-radius:20px; padding:1.4rem 1.5rem; min-height:5.5rem; line-height:1.55; color:#d1d1d6; }
.ap .tools { width:100%; border-collapse:separate; border-spacing:0; margin-top:1.6rem; font-size:.95rem; }
.ap .tools td { padding:.85rem 1rem; border-bottom:1px solid #232327; }
.ap .tools td:first-child { font-weight:600; color:#f5f5f7; white-space:nowrap; }
.ap .tools td:last-child { color:#a1a1a6; }
/* FIGURES */
.ap figure { margin:1.6rem 0 0; }
.ap figure img { width:100%; border-radius:22px; display:block; transition:transform .5s cubic-bezier(.2,.7,.2,1); box-shadow:0 20px 50px rgba(0,0,0,.25); }
.ap figure.tilt { perspective:900px; }
.ap figcaption { font-size:.82rem; color:#8e8e93; margin-top:.8rem; text-align:center; }
.ap .gallery { display:grid; grid-template-columns:repeat(2,1fr); gap:.9rem; }
.ap .gallery:empty { display:none; }
/* CTA */
.ap .cta { text-align:center; }
.ap .btn { display:inline-block; background:var(--acc); color:#fff !important; font-weight:600; padding:.85rem 1.7rem; border-radius:99px; margin-top:1.4rem; text-decoration:none; transition:transform .25s,box-shadow .25s; }
.ap .btn:hover { transform:scale(1.05); box-shadow:0 10px 30px rgba(0,113,227,.4); }
@media (max-width:760px) {
  .ap section { padding:2.2rem 1.2rem; border-radius:22px; }
  .ap .stats,.ap .steps { grid-template-columns:repeat(2,1fr); }
  .ap .parts,.ap .cards,.ap .gallery { grid-template-columns:1fr; }
}

/* ===== v2 ===== */
.ap .hero2 { background:linear-gradient(180deg,#fbfbfd 0%,#f0f0f3 100%); text-align:center; padding:4.2rem 1.6rem 2.6rem; }
.ap .hero2 h1 { font-size:clamp(3rem,10vw,6.4rem); font-weight:800; line-height:.98; letter-spacing:-.045em; }
.ap .hero2 .sub { font-size:clamp(1.2rem,2.6vw,1.7rem); font-weight:600; color:#1d1d1f; margin:.9rem auto 0; letter-spacing:-.01em; }
.ap .hero2 .meta { color:#86868b; margin-top:.8rem; font-size:.88rem; }
.ap .hero-img { margin:2.4rem auto 0; max-width:44rem; border-radius:30px; overflow:hidden; box-shadow:0 40px 80px -30px rgba(0,0,0,.35); transform-origin:50% 0; will-change:transform; }
.ap .hero-img img { width:100%; display:block; }
.ap .stats.light .stat { background:#fff; border:0; box-shadow:0 1px 3px rgba(0,0,0,.06); }
.ap .stats.light .stat b { color:#1d1d1f; }
.ap .stats.light .stat span { color:#86868b; }
.ap .chev { display:inline-block; margin-top:1.8rem; color:#86868b; font-size:.85rem; animation:bob 2s ease-in-out infinite; }
@keyframes bob { 50% { transform:translateY(6px); } }
/* manifiesto */
.ap .mani { background:#000; padding:5rem 2.4rem; }
.ap .mani p { font-size:clamp(1.8rem,4.6vw,3.2rem); font-weight:700; line-height:1.15; letter-spacing:-.03em; max-width:52rem; }
.ap .mani .w { color:#f5f5f7; opacity:.16; transition:opacity .25s linear; }
.ap .mani .w.g { background:linear-gradient(90deg,#2997ff,#bf5af2,#ff375f); -webkit-background-clip:text; background-clip:text; color:transparent; }
/* hotspots */
.ap .hs-wrap { display:grid; grid-template-columns:1.45fr 1fr; gap:1.4rem; align-items:center; margin-top:1.8rem; }
.ap .hs-img { position:relative; border-radius:24px; overflow:hidden; box-shadow:0 30px 60px -25px rgba(0,0,0,.35); }
.ap .hs-img img { width:100%; display:block; }
.ap .dot { position:absolute; width:30px; height:30px; margin:-15px 0 0 -15px; border-radius:50%; border:0; padding:0; cursor:pointer; background:rgba(255,255,255,.95); box-shadow:0 4px 14px rgba(0,0,0,.35); display:flex; align-items:center; justify-content:center; transition:transform .25s; }
.ap .dot::before { content:""; position:absolute; inset:-8px; border-radius:50%; border:2px solid rgba(255,255,255,.9); animation:ring 2s ease-out infinite; }
.ap .dot span { width:10px; height:10px; border-radius:50%; background:#0071e3; transition:all .25s; }
.ap .dot:hover { transform:scale(1.15); }
.ap .dot.on { background:#0071e3; transform:scale(1.2); }
.ap .dot.on span { background:#fff; }
@keyframes ring { 0% { transform:scale(.7); opacity:1; } 100% { transform:scale(1.5); opacity:0; } }
.ap .hs-card { background:#fff; border-radius:24px; padding:1.8rem 1.6rem; box-shadow:0 1px 3px rgba(0,0,0,.06); }
.ap .hs-card .k { font-size:.78rem; font-weight:600; letter-spacing:.1em; text-transform:uppercase; color:#0071e3; }
.ap .hs-card h3 { font-size:1.8rem; font-weight:700; margin:.3rem 0 .6rem; }
.ap .hs-card p { color:#6e6e73; line-height:1.55; }
.ap .hs-card .fade { animation:fin .45s cubic-bezier(.2,.7,.2,1); }
@keyframes fin { from { opacity:0; transform:translateY(10px); } }
.ap .hs-nav { display:flex; gap:.4rem; margin-top:1.2rem; }
.ap .hs-nav button { width:8px; height:8px; border-radius:99px; border:0; padding:0; background:#d2d2d7; cursor:pointer; transition:all .3s; }
.ap .hs-nav button.on { width:26px; background:#1d1d1f; }
/* visor de angulos */
.ap .viewer { position:relative; margin:1.8rem auto 0; max-width:46rem; aspect-ratio:4/3; border-radius:26px; overflow:hidden; background:#e9e9ec; cursor:grab; touch-action:pan-y; user-select:none; }
.ap .viewer.drag { cursor:grabbing; }
.ap .viewer img { position:absolute; inset:0; width:100%; height:100%; object-fit:contain; opacity:0; transition:opacity .35s ease; pointer-events:none; }
.ap .viewer img.on { opacity:1; }
.ap .viewer .lbl { z-index:2; position:absolute; left:50%; bottom:1rem; transform:translateX(-50%); background:rgba(29,29,31,.72); backdrop-filter:blur(10px); -webkit-backdrop-filter:blur(10px); color:#fff; font-size:.82rem; padding:.4rem .9rem; border-radius:99px; }
.ap .viewer .hint { z-index:2; position:absolute; top:1rem; left:50%; transform:translateX(-50%); color:#1d1d1f; background:rgba(255,255,255,.8); font-size:.78rem; padding:.35rem .8rem; border-radius:99px; transition:opacity .4s; }
.ap .vctl { max-width:46rem; margin:1.2rem auto 0; display:flex; align-items:center; gap:1rem; }
.ap .vctl input[type=range] { flex:1; accent-color:#2997ff; }
.ap .vbtn { width:42px; height:42px; border-radius:50%; border:0; cursor:pointer; background:#1d1d1f; color:#f5f5f7; font-size:1.1rem; transition:background .2s; }
.ap .vbtn:hover { background:#2c2c2e; }
.ap .thumbs { display:flex; gap:.6rem; justify-content:center; flex-wrap:wrap; margin-top:1.2rem; }
.ap .thumbs button { width:64px; height:48px; border-radius:10px; overflow:hidden; padding:0; border:2px solid transparent; cursor:pointer; opacity:.5; transition:all .25s; background:#1d1d1f; }
.ap .thumbs button.on { border-color:#2997ff; opacity:1; transform:translateY(-3px); }
.ap .thumbs img { width:100%; height:100%; object-fit:cover; display:block; }
/* galeria horizontal */
.ap .rail { display:flex; gap:1rem; overflow-x:auto; scroll-snap-type:x mandatory; padding:1.6rem 0 1rem; scrollbar-width:none; }
.ap .rail::-webkit-scrollbar { display:none; }
.ap .rail figure { flex:0 0 min(78%,26rem); margin:0; scroll-snap-align:center; }
.ap .rail figure img { aspect-ratio:4/5; object-fit:cover; box-shadow:0 20px 40px -20px rgba(0,0,0,.35); cursor:zoom-in; }
.ap .rail figure img:hover { transform:scale(1.02); }
.ap .rail-nav { display:flex; justify-content:flex-end; gap:.6rem; }
.ap .rail-nav button { width:40px; height:40px; border-radius:50%; border:0; background:#e8e8ed; cursor:pointer; font-size:1rem; color:#1d1d1f; }
.ap .rail-nav button:hover { background:#d9d9df; }
/* lightbox */
.lbx { position:fixed; inset:0; z-index:1000; background:rgba(0,0,0,.88); backdrop-filter:blur(8px); -webkit-backdrop-filter:blur(8px); display:flex; align-items:center; justify-content:center; opacity:0; pointer-events:none; transition:opacity .3s; cursor:zoom-out; }
.lbx.on { opacity:1; pointer-events:auto; }
.lbx img { max-width:92vw; max-height:88vh; border-radius:18px; transform:scale(.94); transition:transform .35s cubic-bezier(.2,.7,.2,1); }
.lbx.on img { transform:none; }
.ap figure.tilt img { cursor:zoom-in; }
@media (max-width:760px) {
  .ap .hs-wrap { grid-template-columns:1fr; }
  .ap .mani { padding:3rem 1.3rem; }
  .ap .dot { width:26px; height:26px; margin:-13px 0 0 -13px; }
}
@media (prefers-reduced-motion:reduce) { .ap .dot::before,.ap .chev { animation:none; } .ap .mani .w { opacity:1; } }

/* ===== visor 3D ===== */
.ap .m3d { background:radial-gradient(120% 80% at 50% 0%,#2a2a30 0%,#0b0b0d 65%); color:#f5f5f7; }
.ap .m3d .eyebrow { color:#2997ff; }
.ap .m3d .lead { color:#a1a1a6; }
.ap .m3d .chip { background:#1d1d1f; color:#f5f5f7; }
.ap .m3d .chip.on { background:#f5f5f7; color:#000; }
.ap .m3d-stage { position:relative; height:min(70vh,560px); border-radius:26px; overflow:hidden; background:radial-gradient(60% 55% at 50% 45%,#3a3a42 0%,#141417 70%); cursor:grab; touch-action:none; }
.ap .m3d-stage:active { cursor:grabbing; }
.ap .m3d-stage canvas { width:100%; height:100%; display:block; }
.ap .m3d-load { position:absolute; inset:0; display:flex; align-items:center; justify-content:center; color:#a1a1a6; font-size:.95rem; pointer-events:none; transition:opacity .4s; }
.ap .m3d-load::before { content:""; width:22px; height:22px; margin-right:.7rem; border-radius:50%; border:2px solid #3a3a3c; border-top-color:#2997ff; animation:spin .8s linear infinite; }
.ap .m3d-load.off { opacity:0; }
@keyframes spin { to { transform:rotate(360deg); } }
.ap .m3d-info { position:absolute; left:1.2rem; bottom:1.1rem; font-size:.8rem; color:#a1a1a6; background:rgba(0,0,0,.45); backdrop-filter:blur(10px); -webkit-backdrop-filter:blur(10px); padding:.45rem .85rem; border-radius:99px; }
.ap .m3d-hint { position:absolute; right:1.2rem; bottom:1.1rem; font-size:.8rem; color:#a1a1a6; }
.ap .m3d-ctl { display:flex; gap:.6rem; flex-wrap:wrap; margin-top:1rem; }
.ap .m3d-ctl a.chip { text-decoration:none; }
.ap .swatch { display:flex; gap:.5rem; align-items:center; margin-left:auto; }
.ap .swatch button { width:26px; height:26px; border-radius:50%; border:2px solid transparent; cursor:pointer; padding:0; }
.ap .swatch button.on { border-color:#f5f5f7; }
.ap .btn.alt { background:#f5f5f7; color:#1d1d1f !important; margin-left:.6rem; }
.ap .dl-sub { display:block; font-size:.8rem; color:#86868b; margin-top:1rem; }
@media (max-width:760px) { .ap .swatch { margin-left:0; } .ap .btn.alt { margin-left:0; } }
</style>

<div class="ap">

<section class="hero2">
<div class="eyebrow">Proyecto de Ingeniería I · IBERO Puebla</div>
<h1>Catapulta.</h1>
<p class="sub">Impresa en 3D. Tensada con ligas. <span class="grad">Treinta metros.</span></p>
<p class="meta">Profesor Oliver Ochoa · Proyecto final con escaneo 3D del equipo</p>
<div class="hero-img" id="heroImg"><img src="../../imVS/59164ddd-9059-482b-b270-2c44d4570177.jpg" alt="Catapulta terminada vista de tres cuartos"></div>
<div class="stats light">
<div class="stat"><b data-count="30">0</b><span>metros, mejor tiro</span></div>
<div class="stat"><b data-count="12">0</b><span>metros pedidos como mínimo</span></div>
<div class="stat"><b data-count="9">0</b><span>rostros escaneados</span></div>
<div class="stat"><b data-count="6">0</b><span>piezas en la catapulta</span></div>
</div>
<span class="chev">Desliza para conocerla ↓</span>
</section>

<section class="mani" id="mani">
<p>Seis piezas impresas en PLA. Cuatro ligas. Ejes de aluminio y una tabla de madera para que la base no se deformara. La regla pedía doce metros. Nuestro mejor tiro llegó a treinta.</p>
</section>


<section class="dark rv">
<div class="eyebrow">Parte 1 · Resultados</div>
<h2 class="big">Pedían 12 metros.<br><span class="grad">Llegamos a 30.</span></h2>
<p class="lead">Con la misma catapulta hicimos tiros con distinta tensión en las ligas. Elige un tiro y míralo volar.</p>
<div class="chips" id="shots">
<button class="chip" data-d="12">Mínimo requerido · 12 m</button>
<button class="chip" data-d="18">Menor tensión · 18 m</button>
<button class="chip on" data-d="30">Mayor tensión · 30 m</button>
</div>
<div class="dist-box">
<svg viewBox="0 0 800 250" id="arc" role="img" aria-label="Trayectoria ilustrativa del lanzamiento">
<line x1="40" y1="210" x2="780" y2="210" stroke="#3a3a3c" stroke-width="2"/>
<g id="ticks"></g>
<line x1="328" y1="70" x2="328" y2="210" stroke="#ff453a" stroke-width="2" stroke-dasharray="5 5"/>
<text x="334" y="82" fill="#ff453a" font-size="13">mínimo 12 m</text>
<path id="path" d="" fill="none" stroke="url(#g)" stroke-width="3" stroke-linecap="round"/>
<defs><linearGradient id="g" x1="0" x2="1"><stop offset="0" stop-color="#2997ff"/><stop offset="1" stop-color="#bf5af2"/></linearGradient></defs>
<circle id="ball" r="8" fill="#fff" cx="40" cy="200"/>
<circle id="land" r="6" fill="#30d158" cx="40" cy="210" opacity="0"/>
</svg>
<div class="readout"><b id="rd">30 m</b><span id="rt"></span></div>
</div>
<p class="note" style="color:#8e8e93;font-size:.78rem;margin-top:.8rem">La trayectoria es ilustrativa. Las distancias (18 m y 30 m) son las medidas en las pruebas. A más tensión en las ligas, más energía almacenada y mayor alcance.</p>
</section>

<section class="rv">
<div class="eyebrow">Recorrido</div>
<h2 class="big">Cada parte, <span class="grad">con un propósito.</span></h2>
<p class="lead">Toca los puntos sobre la foto para ver qué hace cada parte.</p>
<div class="hs-wrap">
<div class="hs-img" id="hsImg"><img src="../../imVS/a500d9da-52f4-42f5-bc84-155cece92996.jpg" alt="Catapulta vista de lado"></div>
<div class="hs-card"><div id="hsTxt"></div><div class="hs-nav" id="hsNav"></div></div>
</div>
</section>

<section class="dark rv">
<div class="eyebrow">Vista completa</div>
<h2 class="big">Gírala. <span class="grad">Desde cada ángulo.</span></h2>
<p class="lead">Arrastra sobre la foto, usa las flechas o mueve la barra.</p>
<div class="viewer" id="viewer"><span class="hint" id="vhint">← Arrastra para girar →</span><span class="lbl" id="vlbl"></span></div>
<div class="vctl"><button class="vbtn" id="vprev" aria-label="Anterior">‹</button><input type="range" id="vr" min="0" max="6" step="1" value="0" aria-label="Ángulo"><button class="vbtn" id="vnext" aria-label="Siguiente">›</button></div>
<div class="thumbs" id="vth"></div>
</section>


<section class="rv">
<div class="eyebrow">Parte 1 · Diseño</div>
<h2 class="big">Seis piezas. <span class="grad">Un ensamble.</span></h2>
<p class="lead">Modelada en SolidWorks como ensamble y exportada a STL, cada pieza se imprime por separado y se reemplaza sola si falla.</p>
<div class="chips" id="pchips"></div>
<div class="parts">
<div class="stage"><div class="box" id="pbox"><i class="w" id="pw"></i><i class="h" id="ph"></i></div></div>
<div class="info"><h3 id="pn"></h3><p id="pf"></p><div class="dims" id="pd"></div></div>
</div>
<p class="note">Dimensiones tomadas de la caja envolvente de cada archivo STL. El dibujo muestra el ancho y el alto a escala entre piezas.</p>
<figure class="slot tilt"><img src="../../imVS/catapulta_ensamble.png" alt="Ensamble de la catapulta en SolidWorks" onerror="this.closest('figure').remove()"><figcaption>Ensamble de la catapulta en SolidWorks</figcaption></figure>
</section>

<section class="rv">
<div class="eyebrow">Parte 1 · Fabricación</div>
<h2 class="big">Impresa, reforzada y <span class="grad">tensada.</span></h2>
<div class="cards">
<div class="card"><div class="ic">🧵</div><h4>4 ligas</h4><p>Almacenan la energía del lanzamiento. Con esa tensión se llegó a los 12 m requeridos.</p></div>
<div class="card"><div class="ic">🔩</div><h4>Ejes de aluminio</h4><p>El cucharón y el seguro giran sobre ejes de aluminio, más resistentes que uno impreso.</p></div>
<div class="card"><div class="ic">🎯</div><h4>Seguro de disparo</h4><p>El seguro se atora con el final del cucharón. Al soltarlo, el cucharón sale disparado.</p></div>
<div class="card"><div class="ic">🖨️</div><h4>PLA en Prusa Core One</h4><p>Todas las piezas de la catapulta se imprimieron en PLA y se laminaron con PrusaSlicer.</p></div>
<div class="card"><div class="big-num">30%</div><h4>Relleno giroide</h4><p>Resiste la fuerza del disparo y la tensión de las ligas en todas las direcciones.</p></div>
<div class="card"><div class="ic">🪵</div><h4>Refuerzo de madera</h4><p>La parte frontal de la base empezaba a deformarse. Una pieza de madera evitó que siguiera cediendo.</p></div>
</div>
<div class="rail-nav"><button id="rl" aria-label="Anterior">‹</button><button id="rr" aria-label="Siguiente">›</button></div>
<div class="rail" id="rail">
<figure><img src="../../imVS/13da6fb9-5740-4eac-a007-9153a76654ab.jpg" alt="Vista frontal, con el seguro y el cordón de disparo" loading="lazy"><figcaption>Vista frontal, con el seguro y el cordón de disparo</figcaption></figure>
<figure><img src="../../imVS/350d6b30-4949-4380-b533-4fb8504ed0bd.jpg" alt="Desde arriba, con las ligas y el cucharón" loading="lazy"><figcaption>Desde arriba, con las ligas y el cucharón</figcaption></figure>
<figure><img src="../../imVS/a500d9da-52f4-42f5-bc84-155cece92996.jpg" alt="Perfil con el refuerzo de madera al frente" loading="lazy"><figcaption>Perfil con el refuerzo de madera al frente</figcaption></figure>
<figure><img src="../../imVS/1a4d168c-72c1-48a6-9eb6-3870ccd455e6.jpg" alt="Perfil del cucharón y la base" loading="lazy"><figcaption>Perfil del cucharón y la base</figcaption></figure>
<figure><img src="../../imVS/6ab0aded-6dce-496e-abf1-3e987ac5b5f3.JPG" alt="Tres cuartos, con los soportes grises" loading="lazy"><figcaption>Tres cuartos, con los soportes grises</figcaption></figure>
<figure><img src="../../imVS/e5d72704-02f4-4a8e-b1e2-29da8a177a98.jpg" alt="Vista trasera" loading="lazy"><figcaption>Vista trasera</figcaption></figure>
</div>
</section>

<section class="dark rv">
<div class="eyebrow">Parte 2 · Escaneo 3D</div>
<h2 class="big">De una cara real a una <span class="grad">figura impresa.</span></h2>
<p class="lead">Nueve integrantes, un escáner y un flujo de cuatro pasos. Toca cada paso.</p>
<div class="steps" id="steps">
<button class="step on" data-i="0"><span class="n">01</span><h4>Escaneo</h4><small>Creality Ferret</small></button>
<button class="step" data-i="1"><span class="n">02</span><h4>Edición</h4><small>PrusaSlicer</small></button>
<button class="step" data-i="2"><span class="n">03</span><h4>Cuerpo 3D</h4><small>Figura completa</small></button>
<button class="step" data-i="3"><span class="n">04</span><h4>Impresión</h4><small>Prusa MK4</small></button>
</div>
<div class="detail" id="sd"></div>
<table class="tools">
<tr><td>Creality Ferret</td><td>Escáner 3D para capturar el rostro de cada integrante</td></tr>
<tr><td>PrusaSlicer</td><td>Cierre de huecos, edición de geometría y laminado</td></tr>
<tr><td>Prusa MK4</td><td>Impresión de las figuras del equipo, 8 cm máximo</td></tr>
<tr><td>Prusa Core One</td><td>Impresión de las piezas de la catapulta</td></tr>
</table>
<h3 style="font-size:1.5rem;font-weight:650;margin:2.4rem 0 .6rem">Por qué hay que cerrar huecos</h3>
<p class="lead">Un escaneo de rostro casi nunca sale como una malla cerrada. Quedan huecos en zonas que el escáner no alcanza a ver, como debajo de la barbilla, detrás de las orejas y en el cabello. Una malla con huecos no es imprimible, porque el laminador no puede decidir qué es interior y qué es exterior. Por eso se cerraron los huecos y se corrigió la geometría en PrusaSlicer antes de imprimir.</p>
<div class="gallery">
<figure class="slot"><img src="../../imVS/escaneo_ferret.jpeg" alt="Escaneo con Creality Ferret" onerror="this.closest('figure').remove()"><figcaption>Escaneo con el Creality Ferret</figcaption></figure>
<figure class="slot"><img src="../../imVS/escaneo_prusa.png" alt="Edición en PrusaSlicer" onerror="this.closest('figure').remove()"><figcaption>Edición del rostro en PrusaSlicer</figcaption></figure>
</div>
<figure class="tilt"><img src="../../imVS/figuras_equipo.jpeg" alt="Figuras impresas del equipo en PLA rojo"><figcaption>Las figuras del equipo, impresas en PLA rojo, de 8 cm como máximo</figcaption></figure>
</section>

<section class="m3d rv" id="m3d">
<div class="eyebrow">Parte 2 · Modelos 3D</div>
<h2 class="big">Gíralos. <span class="grad">Así quedó el equipo.</span></h2>
<p class="lead">Los rostros escaneados con su cuerpo 3D, uno por uno o los cuatro juntos. Arrastra para girar y usa la rueda o dos dedos para acercar.</p>
<div class="chips" id="m3c"></div>
<div class="m3d-stage" id="m3s"><div class="m3d-load" id="m3l">Cargando modelo</div><span class="m3d-info" id="m3i"></span><span class="m3d-hint">Arrastra · Acerca</span></div>
<div class="m3d-ctl"><button class="chip" id="m3rot">Pausar giro</button><button class="chip" id="m3reset">Centrar</button><a class="chip" id="m3dl" download>Descargar este modelo</a>
<div class="swatch" id="m3col"><button style="background:#e8261b" data-c="#e8261b" class="on" aria-label="Rojo PLA"></button><button style="background:#d9d9de" data-c="#d9d9de" aria-label="Gris claro"></button><button style="background:#2997ff" data-c="#2997ff" aria-label="Azul"></button><button style="background:#e3b75b" data-c="#e3b75b" aria-label="Dorado"></button></div></div>
<p class="note" style="color:#8e8e93">Para que carguen rápido, el visor usa versiones simplificadas de los modelos. Los archivos originales completos se descargan al final de la página.</p>
</section>


<section class="rv">
<div class="eyebrow">Conclusiones</div>
<h2 class="big">Lo que nos <span class="grad">llevamos.</span></h2>
<div class="cards">
<div class="card"><h4>Meta superada</h4><p>El mínimo era de 12 m y el mejor tiro alcanzó 30 m. Variar la tensión de las ligas cambió el alcance de 18 m a 30 m.</p></div>
<div class="card"><h4>Piezas separadas</h4><p>Diseñar la catapulta como ensamble permitió imprimir cada pieza en la orientación más conveniente y reemplazar solo la que fallara.</p></div>
<div class="card"><h4>Combinar materiales</h4><p>La tensión de las ligas deformaba la base impresa. Madera en el frente y relleno giroide al 30% resolvieron el problema.</p></div>
<div class="card"><h4>Limpiar la malla</h4><p>El escaneo es solo el primer paso. Lo que más trabajo lleva es cerrar huecos y verificar que sea un sólido imprimible.</p></div>
<div class="card"><h4>Un solo flujo</h4><p>El proyecto reunió CAD, escaneo 3D, laminado e impresión 3D en una misma cadena de trabajo.</p></div>
<div class="card"><h4>Lo que sigue</h4><p>El equipo está diseñando otras dos catapultas para comparar con esta cuando estén terminadas.</p></div>
</div>
</section>

<section class="dark cta rv">
<h2 class="big">Descarga los modelos.</h2>
<p class="lead" style="margin:0 auto">Los archivos de SolidWorks para editar la catapulta, sus seis piezas en STL listas para imprimir y las figuras del equipo en su resolución original.</p>
<a class="btn" href="../../Archi/Catapulta.zip">Descargar STL de la catapulta</a><a class="btn alt" href="../../Archi/Figuras_equipo.zip">Descargar figuras del equipo</a><a class="btn alt" href="../../Archi/Catapulta_SolidWorks.zip">Descargar archivos SolidWorks</a>
<span class="dl-sub">El zip de SolidWorks trae el ensamble Catapulta.SLDASM y las seis piezas .SLDPRT. Descomprime todo en la misma carpeta para que el ensamble encuentre sus piezas.</span>
</section>

</div>

<script>
(function(){
  var root=document.querySelector('.ap'); if(!root) return;
  var reduce=window.matchMedia('(prefers-reduced-motion: reduce)').matches;
  /* reveal + contadores */
  function count(el){var t=+el.dataset.count,s=performance.now(),d=1100;
    function f(n){var p=Math.min((n-s)/d,1);el.textContent=Math.round(t*(1-Math.pow(1-p,3)));if(p<1)requestAnimationFrame(f);}
    reduce?el.textContent=t:requestAnimationFrame(f);}
  var io=new IntersectionObserver(function(es){es.forEach(function(e){if(e.isIntersecting){e.target.classList.add('in');io.unobserve(e.target);}});},{threshold:.12});
  root.querySelectorAll('.rv').forEach(function(e){io.observe(e);});
  root.querySelectorAll('[data-count]').forEach(function(e){count(e);});
  /* tilt */
  root.querySelectorAll('figure.tilt img').forEach(function(img){
    img.addEventListener('mousemove',function(e){var r=img.getBoundingClientRect(),x=(e.clientX-r.left)/r.width-.5,y=(e.clientY-r.top)/r.height-.5;
      img.style.transform='rotateY('+(x*6)+'deg) rotateX('+(-y*6)+'deg) scale(1.015)';});
    img.addEventListener('mouseleave',function(){img.style.transform='';});});
  /* distancia */
  var X0=40,PX=24,GY=210,path=root.querySelector('#path'),ball=root.querySelector('#ball'),land=root.querySelector('#land'),ticks=root.querySelector('#ticks'),raf;
  for(var m=0;m<=30;m+=5){ticks.insertAdjacentHTML('beforeend','<line x1="'+(X0+m*PX)+'" y1="210" x2="'+(X0+m*PX)+'" y2="218" stroke="#636366"/><text x="'+(X0+m*PX)+'" y="236" fill="#8e8e93" font-size="12" text-anchor="middle">'+m+' m</text>');}
  var txt={12:'Distancia mínima pedida por la regla del proyecto.',18:'Tiro con menor tensión en las ligas. Cumple la regla.',30:'Tiro con mayor tensión en las ligas. 2.5 veces el mínimo.'};
  function shoot(d){cancelAnimationFrame(raf);var x1=X0+d*PX,h=50+d*4.2,cx=(X0+x1)/2,cy=GY-h*2-0;
    path.setAttribute('d','M'+X0+' 200 Q'+cx+' '+(200-h*2)+' '+x1+' '+GY);
    var L=path.getTotalLength();path.style.strokeDasharray=L;path.style.strokeDashoffset=reduce?0:L;land.setAttribute('opacity',0);
    root.querySelector('#rd').textContent=d+' m';
    root.querySelector('#rt').innerHTML=(d>=12?'<span class="ok">Cumple &ge; 12 m</span> · ':'')+txt[d];
    if(reduce){var p=path.getPointAtLength(L);ball.setAttribute('cx',p.x);ball.setAttribute('cy',p.y);land.setAttribute('cx',x1);land.setAttribute('opacity',1);return;}
    var s=performance.now(),T=1500+d*25;
    (function f(n){var k=Math.min((n-s)/T,1),e=1-Math.pow(1-k,1.6),p=path.getPointAtLength(L*e);
      ball.setAttribute('cx',p.x);ball.setAttribute('cy',p.y);path.style.strokeDashoffset=L*(1-e);
      if(k<1)raf=requestAnimationFrame(f);else{land.setAttribute('cx',x1);land.setAttribute('opacity',1);}})(s);}
  root.querySelectorAll('#shots .chip').forEach(function(b){b.addEventListener('click',function(){
    root.querySelectorAll('#shots .chip').forEach(function(c){c.classList.remove('on');});b.classList.add('on');shoot(+b.dataset.d);});});
  var shotsIO=new IntersectionObserver(function(es){if(es[0].isIntersecting){shoot(30);shotsIO.disconnect();}},{threshold:.35});
  shotsIO.observe(root.querySelector('.dist-box'));
  shoot(30);
  /* piezas */
  var P=[
   {n:'Base',x:241.8,y:200,z:100,f:'Estructura principal que soporta todo el mecanismo.'},
   {n:'Cucharón',x:260,y:40,z:50,f:'Brazo que recibe y lanza el proyectil.'},
   {n:'Palodil',x:9,y:121,z:9,f:'Eje o varilla del mecanismo.'},
   {n:'PiezaplanB',x:144,y:30,z:80,f:'Pieza de soporte y ajuste.'},
   {n:'Seguro',x:20,y:20,z:140,f:'Se engancha con el extremo del cucharón para mantenerlo tensado y se libera para disparar.'},
   {n:'Keycilindro',x:20,y:30,z:4.5,f:'Llave o tope cilíndrico de fijación.'}];
  var chips=root.querySelector('#pchips'),box=root.querySelector('#pbox'),S=.8;
  function show(i){var p=P[i];
    chips.querySelectorAll('.chip').forEach(function(c,j){c.classList.toggle('on',j===i);});
    box.style.width=Math.max(p.x*S,6)+'px';box.style.height=Math.max(p.y*S,6)+'px';
    root.querySelector('#pw').textContent=p.x+' mm';root.querySelector('#ph').textContent=p.y+' mm';
    root.querySelector('#pn').textContent=p.n;root.querySelector('#pf').textContent=p.f;
    root.querySelector('#pd').innerHTML=[['X',p.x],['Y',p.y],['Z',p.z]].map(function(a){return '<div><b>'+a[1]+'</b><span>'+a[0]+' · mm</span></div>';}).join('');}
  P.forEach(function(p,i){var b=document.createElement('button');b.className='chip';b.textContent=p.n;b.addEventListener('click',function(){show(i);});chips.appendChild(b);});
  show(0);
  /* pasos */
  var D=[
   'Se escaneó el rostro de los 9 integrantes del equipo con el escáner Creality Ferret.',
   'En PrusaSlicer, con el modo rostro, se cerraron los huecos que dejó el escaneo y se editó la geometría de cada modelo.',
   'A cada rostro se le colocó un cuerpo 3D para tener una figura completa.',
   'Se laminó en PrusaSlicer y se imprimió cada figura en PLA, de 8 cm como máximo, en una Prusa MK4.'];
  var st=root.querySelectorAll('#steps .step'),sd=root.querySelector('#sd');
  function step(i){st.forEach(function(s,j){s.classList.toggle('on',j===i);});sd.textContent=D[i];}
  st.forEach(function(s){s.addEventListener('click',function(){step(+s.dataset.i);});});
  step(0);
})();
</script>

<script>
(function(){
  var root=document.querySelector('.ap'); if(!root) return;
  var reduce=window.matchMedia('(prefers-reduced-motion: reduce)').matches;
  var P='../../imVS/';
  /* zoom de portada al hacer scroll */
  var hi=root.querySelector('#heroImg');
  /* manifiesto palabra por palabra */
  var mp=root.querySelector('#mani p'),words=[];
  mp.innerHTML=mp.textContent.trim().split(/\s+/).map(function(w){var g=/treinta|doce/i.test(w);return '<span class="w'+(g?' g':'')+'">'+w+'</span>';}).join(' ');
  words=[].slice.call(mp.querySelectorAll('.w'));
  function onScroll(){
    var vh=innerHeight;
    if(hi&&!reduce){var r=hi.getBoundingClientRect(),p=Math.min(Math.max(1-(r.top/vh),0),1);hi.style.transform='scale('+(0.9+0.1*p)+')';}
    if(!reduce){var m=root.querySelector('#mani').getBoundingClientRect(),q=(vh*0.85-m.top)/(m.height+vh*0.25);q=Math.min(Math.max(q,0),1);
      var n=Math.round(q*words.length);words.forEach(function(w,i){w.style.opacity=i<n?1:.16;});}
  }
  addEventListener('scroll',onScroll,{passive:true});onScroll();
  /* puntos sobre la foto */
  var H=[
   {x:57,y:12,k:'Lanzamiento',t:'Cucharón',d:'Brazo de 260 mm que recibe y lanza el proyectil. Gira sobre un eje de aluminio.'},
   {x:43,y:39,k:'Energía',t:'4 ligas',d:'Almacenan la energía del disparo. Variando su tensión, el alcance pasó de 18 m a 30 m.'},
   {x:23,y:42,k:'Refuerzo',t:'Tabla de madera',d:'La parte frontal de la base empezaba a deformarse por la tensión de las ligas. La madera absorbe ese esfuerzo.'},
   {x:19,y:59,k:'Disparo',t:'Seguro',d:'Se atora con el final del cucharón para mantenerlo tensado. Al soltarlo, el cucharón sale disparado.'},
   {x:17,y:76,k:'Material',t:'Eje de aluminio',d:'Los ejes del cucharón y del seguro son de aluminio, más resistentes que uno impreso.'},
   {x:52,y:76,k:'Estructura',t:'Base',d:'Impresa en PLA en una Prusa Core One con relleno giroide al 30 % para aguantar la fuerza del disparo.'}];
  var hsImg=root.querySelector('#hsImg'),hsTxt=root.querySelector('#hsTxt'),hsNav=root.querySelector('#hsNav'),dots=[],navs=[],cur=0,auto;
  function hs(i,user){cur=i;dots.forEach(function(d,j){d.classList.toggle('on',j===i);});navs.forEach(function(d,j){d.classList.toggle('on',j===i);});
    var h=H[i];hsTxt.innerHTML='<div class="fade"><div class="k">'+h.k+'</div><h3>'+h.t+'</h3><p>'+h.d+'</p></div>';if(user)clearInterval(auto);}
  H.forEach(function(h,i){var b=document.createElement('button');b.className='dot';b.style.left=h.x+'%';b.style.top=h.y+'%';b.setAttribute('aria-label',h.t);b.innerHTML='<span></span>';
    b.addEventListener('click',function(){hs(i,true);});hsImg.appendChild(b);dots.push(b);
    var n=document.createElement('button');n.setAttribute('aria-label',h.t);n.addEventListener('click',function(){hs(i,true);});hsNav.appendChild(n);navs.push(n);});
  hs(0);if(!reduce)auto=setInterval(function(){hs((cur+1)%H.length);},4200);
  /* visor de angulos */
  var V=[['13da6fb9-5740-4eac-a007-9153a76654ab.jpg','Frente'],['a500d9da-52f4-42f5-bc84-155cece92996.jpg','Perfil izquierdo'],['59164ddd-9059-482b-b270-2c44d4570177.jpg','Tres cuartos'],['1a4d168c-72c1-48a6-9eb6-3870ccd455e6.jpg','Perfil'],['6ab0aded-6dce-496e-abf1-3e987ac5b5f3.JPG','Perfil derecho'],['e5d72704-02f4-4a8e-b1e2-29da8a177a98.jpg','Atrás'],['350d6b30-4949-4380-b533-4fb8504ed0bd.jpg','Desde arriba']];
  var vw=root.querySelector('#viewer'),vr=root.querySelector('#vr'),vl=root.querySelector('#vlbl'),vth=root.querySelector('#vth'),vimgs=[],tbs=[],vi=0;
  V.forEach(function(v,i){var im=document.createElement('img');im.src=P+v[0];im.alt=v[1];vw.insertBefore(im,vl);vimgs.push(im);
    var t=document.createElement('button');t.setAttribute('aria-label',v[1]);t.innerHTML='<img src="'+P+v[0]+'" alt="" loading="lazy">';t.addEventListener('click',function(){view(i);});vth.appendChild(t);tbs.push(t);});
  function view(i){vi=(i+V.length)%V.length;vimgs.forEach(function(m,j){m.classList.toggle('on',j===vi);});tbs.forEach(function(m,j){m.classList.toggle('on',j===vi);});vr.value=vi;vl.textContent=V[vi][1]+' · '+(vi+1)+'/'+V.length;}
  vr.addEventListener('input',function(){view(+vr.value);});
  root.querySelector('#vprev').addEventListener('click',function(){view(vi-1);});
  root.querySelector('#vnext').addEventListener('click',function(){view(vi+1);});
  var sx=null,si=0,hint=root.querySelector('#vhint');
  vw.addEventListener('pointerdown',function(e){sx=e.clientX;si=vi;vw.classList.add('drag');vw.setPointerCapture(e.pointerId);hint.style.opacity=0;});
  vw.addEventListener('pointermove',function(e){if(sx===null)return;var step=Math.max(vw.clientWidth/10,40);view(si-Math.round((e.clientX-sx)/step));});
  function up(){sx=null;vw.classList.remove('drag');}
  vw.addEventListener('pointerup',up);vw.addEventListener('pointercancel',up);
  vw.addEventListener('keydown',function(e){if(e.key==='ArrowLeft')view(vi-1);if(e.key==='ArrowRight')view(vi+1);});vw.tabIndex=0;
  view(0);
  /* galeria horizontal */
  var rail=root.querySelector('#rail');
  root.querySelector('#rl').addEventListener('click',function(){rail.scrollBy({left:-rail.clientWidth*.7,behavior:'smooth'});});
  root.querySelector('#rr').addEventListener('click',function(){rail.scrollBy({left:rail.clientWidth*.7,behavior:'smooth'});});
  /* ampliar fotos */
  var lb=document.createElement('div');lb.className='lbx';lb.innerHTML='<img alt="">';document.body.appendChild(lb);
  var li=lb.querySelector('img');
  root.querySelectorAll('.rail img, figure.tilt img, .hero-img img').forEach(function(im){im.style.cursor='zoom-in';im.addEventListener('click',function(){li.src=im.src;li.alt=im.alt;lb.classList.add('on');});});
  lb.addEventListener('click',function(){lb.classList.remove('on');});
  addEventListener('keydown',function(e){if(e.key==='Escape')lb.classList.remove('on');});
})();
</script>

<script type="importmap">{"imports":{"three":"https://cdn.jsdelivr.net/npm/three@0.170.0/build/three.module.js","three/addons/":"https://cdn.jsdelivr.net/npm/three@0.170.0/examples/jsm/"}}</script>
<script type="module">
const stage=document.getElementById('m3s'); if(stage){
const load=document.getElementById('m3l'),info=document.getElementById('m3i'),chips=document.getElementById('m3c'),dl=document.getElementById('m3dl'),rotB=document.getElementById('m3rot');
const B='../../Archi/figuras/';
const M=[['ana','Ana'],['diana','Diana'],['francisco','Francisco'],['romina','Romina'],['equipo','Los cuatro juntos']];
let started=false;
async function start(){
  if(started)return; started=true;
  let THREE,STLLoader,OrbitControls;
  try{THREE=await import('three');({STLLoader}=await import('three/addons/loaders/STLLoader.js'));({OrbitControls}=await import('three/addons/controls/OrbitControls.js'));}
  catch(e){load.textContent='No se pudo cargar el visor 3D. Revisa tu conexión.';return;}
  const reduce=matchMedia('(prefers-reduced-motion: reduce)').matches;
  const r=new THREE.WebGLRenderer({antialias:true,alpha:true});
  r.setPixelRatio(Math.min(devicePixelRatio,2)); r.outputColorSpace=THREE.SRGBColorSpace; r.toneMapping=THREE.ACESFilmicToneMapping;
  r.shadowMap.enabled=true; r.shadowMap.type=THREE.PCFSoftShadowMap;
  stage.prepend(r.domElement);
  const scene=new THREE.Scene(), cam=new THREE.PerspectiveCamera(35,1,0.1,100);
  scene.add(new THREE.HemisphereLight(0xffffff,0x303038,1.6));
  const key=new THREE.DirectionalLight(0xffffff,2.6); key.position.set(3,5,4); key.castShadow=true; key.shadow.mapSize.set(1024,1024);
  Object.assign(key.shadow.camera,{left:-2,right:2,top:2,bottom:-2}); scene.add(key);
  const rim=new THREE.DirectionalLight(0x8fb6ff,1.8); rim.position.set(-4,3,-4); scene.add(rim);
  const floor=new THREE.Mesh(new THREE.PlaneGeometry(8,8),new THREE.ShadowMaterial({opacity:.35})); floor.rotation.x=-Math.PI/2; floor.receiveShadow=true; scene.add(floor);
  const mat=new THREE.MeshStandardMaterial({color:0xe8261b,roughness:.5,metalness:.05});
  const ctl=new OrbitControls(cam,r.domElement); ctl.enableDamping=true; ctl.autoRotate=!reduce; ctl.autoRotateSpeed=1.6; ctl.enablePan=false; ctl.minDistance=1; ctl.maxDistance=8;
  const loader=new STLLoader(), cache={}; let mesh=null, home=null;
  function size(){const w=stage.clientWidth,h=stage.clientHeight;r.setSize(w,h,false);cam.aspect=w/h;cam.updateProjectionMatrix();}
  new ResizeObserver(size).observe(stage); size();
  function frame(g){g.computeBoundingBox();const b=g.boundingBox,s=new THREE.Vector3();b.getSize(s);const k=2/Math.max(s.x,s.y,s.z);
    g.translate(-(b.min.x+b.max.x)/2,-b.min.y,-(b.min.z+b.max.z)/2);g.scale(k,k,k);g.computeVertexNormals();g.computeBoundingBox();return g;}
  function place(g){const s=new THREE.Vector3();g.boundingBox.getSize(s);const t=new THREE.Vector3(0,s.y/2,0);
    const flat=s.y<s.x*.6;const d=flat?Math.max(s.x,s.z)*1.35:Math.max(s.y,s.x*.9)*1.9+.6;home={p:flat?new THREE.Vector3(0,d*.9,d*.75):new THREE.Vector3(d*.55,s.y*.55+d*.18,d),t};cam.position.copy(home.p);ctl.target.copy(t);ctl.update();}
  async function show(i){
    chips.querySelectorAll('.chip').forEach((c,j)=>c.classList.toggle('on',j===i));
    const [id,name]=M[i]; dl.href=B+id+'.stl'; dl.setAttribute('download',id+'.stl'); load.classList.remove('off'); load.textContent='Cargando '+name;
    try{ if(!cache[id]){const g=await loader.loadAsync(B+id+'.stl');if(id==='equipo')g.rotateX(-Math.PI/2);cache[id]=frame(g);} }
    catch(e){load.textContent='No se encontró el modelo de '+name;return;}
    if(mesh) scene.remove(mesh);
    mesh=new THREE.Mesh(cache[id],mat); mesh.castShadow=true; scene.add(mesh); place(cache[id]);
    info.textContent=name+' · '+(cache[id].attributes.position.count/3).toLocaleString('es-MX')+' triángulos'; load.classList.add('off');
  }
  M.forEach((m,i)=>{const b=document.createElement('button');b.className='chip';b.textContent=m[1];b.onclick=()=>show(i);chips.appendChild(b);});
  rotB.onclick=()=>{ctl.autoRotate=!ctl.autoRotate;rotB.textContent=ctl.autoRotate?'Pausar giro':'Girar';};
  if(reduce) rotB.textContent='Girar';
  document.getElementById('m3reset').onclick=()=>{if(home){cam.position.copy(home.p);ctl.target.copy(home.t);ctl.update();}};
  document.querySelectorAll('#m3col button').forEach(b=>b.onclick=()=>{document.querySelectorAll('#m3col button').forEach(x=>x.classList.remove('on'));b.classList.add('on');mat.color.set(b.dataset.c);});
  let vis=true; new IntersectionObserver(e=>{vis=e[0].isIntersecting;}).observe(stage);
  r.setAnimationLoop(()=>{if(!vis)return;ctl.update();r.render(scene,cam);});
  show(0);
}
new IntersectionObserver((e,o)=>{if(e[0].isIntersecting){o.disconnect();start();}},{rootMargin:'400px'}).observe(stage);
}
</script>
