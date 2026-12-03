---
title: "Proyecto Final: Carro Miranda"
---

<style>
.md-sidebar--secondary, .md-sidebar--primary { display: none !important; }
.md-main__inner.md-grid { max-width: 68rem; }
.md-content { flex: 1 1 100%; max-width: none; width: 100%; }
.md-content__inner { margin: 1rem .6rem; }
.md-content__button { display: none; }
.md-typeset .ap { --ink:#1d1d1f; --mut:#6e6e73; --bg:#f5f5f7; --card:#fff; --acc:#ff3b30;
  font-family:-apple-system,BlinkMacSystemFont,"SF Pro Display","Segoe UI",Roboto,Helvetica,Arial,sans-serif;
  color:var(--ink); -webkit-font-smoothing:antialiased; font-size:16px; }
.ap * { box-sizing:border-box; }
.ap h1,.ap h2,.ap h3,.ap h4 { font-family:inherit; margin:0; letter-spacing:-.02em; color:inherit; border:0; }
.ap p { margin:0; }
.ap section { margin:0 0 1.2rem; border-radius:28px; padding:3.2rem 2.4rem; background:var(--bg); overflow:hidden; position:relative; }
.ap section.dark { background:#000; color:#f5f5f7; }
.ap .eyebrow { font-size:.8rem; font-weight:600; letter-spacing:.12em; text-transform:uppercase; color:var(--acc); margin-bottom:.7rem; }
.ap .dark .eyebrow { color:#ff6961; }
.ap h2.big { font-size:clamp(1.9rem,4.4vw,3rem); font-weight:700; line-height:1.06; margin-bottom:.9rem; }
.ap .lead { font-size:1.12rem; line-height:1.5; color:var(--mut); max-width:42rem; }
.ap .dark .lead { color:#a1a1a6; }
.ap .grad { background:linear-gradient(90deg,#ffcc00,#ff9f0a 30%,#ff3b30 65%,#ff2d55); -webkit-background-clip:text; background-clip:text; color:transparent; }
.ap .note { font-size:.8rem; color:#8e8e93; margin-top:1rem; line-height:1.45; }
.ap .rv { opacity:0; transform:translateY(26px); transition:opacity .8s cubic-bezier(.2,.7,.2,1),transform .8s cubic-bezier(.2,.7,.2,1); }
.ap .rv.in { opacity:1; transform:none; }
.ap .hero2 { background:linear-gradient(180deg,#fbfbfd 0%,#f0f0f3 100%); text-align:center; padding:4.2rem 1.6rem 2.6rem; }
.ap .hero2 h1 { font-size:clamp(3rem,10vw,6.4rem); font-weight:800; line-height:.98; letter-spacing:-.045em; }
.ap .hero2 .sub { font-size:clamp(1.2rem,2.6vw,1.7rem); font-weight:600; margin:.9rem auto 0; letter-spacing:-.01em; }
.ap .hero2 .meta { color:#86868b; margin-top:.8rem; font-size:.88rem; }
.ap .hero-img { margin:2.4rem auto 0; max-width:50rem; aspect-ratio:16/10; border-radius:30px; overflow:hidden; box-shadow:0 40px 80px -30px rgba(160,20,0,.45); transform-origin:50% 0; will-change:transform; }
.ap .hero-img img { width:100%; height:100%; object-fit:cover; object-position:50% 52%; display:block; }
.ap .stats { display:grid; grid-template-columns:repeat(4,1fr); gap:.8rem; margin-top:2.4rem; }
.ap .stat { background:#fff; border-radius:20px; padding:1.2rem .6rem; box-shadow:0 1px 3px rgba(0,0,0,.06); }
.ap .stat b { display:block; font-size:2.3rem; font-weight:700; letter-spacing:-.03em; }
.ap .stat b small { font-size:1.1rem; font-weight:600; margin-left:.15rem; }
.ap .stat > span { font-size:.78rem; color:#86868b; }
.ap .chev { display:inline-block; margin-top:1.8rem; color:#86868b; font-size:.85rem; animation:bob 2s ease-in-out infinite; }
@keyframes bob { 50% { transform:translateY(6px); } }
.ap .mani { background:#000; padding:5rem 2.4rem; }
.ap .mani p { font-size:clamp(1.8rem,4.6vw,3.2rem); font-weight:700; line-height:1.15; letter-spacing:-.03em; max-width:52rem; }
.ap .mani .w { color:#f5f5f7; opacity:.16; transition:opacity .25s linear; }
.ap .mani .w.g { background:linear-gradient(90deg,#ffcc00,#ff3b30,#ff2d55); -webkit-background-clip:text; background-clip:text; color:transparent; }
.ap .chips { display:flex; flex-wrap:wrap; gap:.5rem; margin:1.4rem 0 1rem; }
.ap .chip { appearance:none; border:0; cursor:pointer; font:inherit; font-size:.92rem; font-weight:500; padding:.55rem 1.05rem; border-radius:99px; background:#e8e8ed; color:var(--ink); transition:all .25s; text-decoration:none; display:inline-block; }
.ap .chip:hover { background:#d9d9df; }
.ap .chip.on { background:var(--ink); color:#fff; transform:scale(1.04); }
.ap .dark .chip, .ap .m3d .chip { background:#1d1d1f; color:#f5f5f7; }
.ap .dark .chip:hover, .ap .m3d .chip:hover { background:#2c2c2e; }
.ap .dark .chip.on, .ap .m3d .chip.on { background:#f5f5f7; color:#000; }
.ap .sim { display:grid; grid-template-columns:minmax(0,1fr) 15rem; gap:1rem; margin-top:1.6rem; align-items:start; }
.ap .sim-stage { width:100%; }
.ap .sim-stage { position:relative; border-radius:22px; overflow:hidden; background:#0d1a10; aspect-ratio:180/110; touch-action:none; cursor:crosshair; box-shadow:0 30px 60px -30px rgba(255,59,48,.35); }
.ap .sim-stage canvas { position:absolute; inset:0; width:100%; height:100%; display:block; }
.ap .sim-gol { position:absolute; inset:0; display:flex; align-items:center; justify-content:center; flex-direction:column; pointer-events:none; opacity:0; transition:opacity .3s; background:radial-gradient(closest-side,rgba(0,0,0,.55),transparent); }
.ap .sim-gol.on { opacity:1; }
.ap .sim-gol b { font-size:clamp(2.4rem,7vw,4.4rem); font-weight:800; letter-spacing:-.04em; color:#fff; text-shadow:0 6px 30px rgba(255,59,48,.8); }
.ap .sim-gol span { color:#ffd60a; font-weight:600; }
.ap .sim-side { display:flex; flex-direction:column; gap:.8rem; }
.ap .panel { background:#161618; border:1px solid #232327; border-radius:20px; padding:1.1rem; }
.ap .panel .k { font-size:.72rem; letter-spacing:.1em; text-transform:uppercase; color:#8e8e93; font-weight:600; }
.ap .panel .mode { font-size:1.5rem; font-weight:700; letter-spacing:-.02em; margin:.2rem 0 .35rem; color:#fff; }
.ap .panel p { font-size:.86rem; line-height:1.45; color:#a1a1a6; min-height:2.5em; }
.ap .panel .row { display:flex; justify-content:space-between; margin-top:.35rem; font-size:.86rem; color:#d1d1d6; }
.ap .panel .row b { color:#fff; font-variant-numeric:tabular-nums; }
.ap .mbar { display:flex; gap:4px; margin-top:.7rem; }
.ap .mbar i { flex:1; height:5px; border-radius:9px; background:#2c2c2e; transition:background .25s; }
.ap .mbar i.on { background:linear-gradient(90deg,#ff9f0a,#ff3b30); }
.ap .hs-wrap { display:grid; grid-template-columns:1.45fr 1fr; gap:1.4rem; align-items:center; margin-top:1.8rem; }
.ap .hs-img { position:relative; border-radius:24px; overflow:hidden; box-shadow:0 30px 60px -25px rgba(0,0,0,.35); }
.ap .hs-img img { width:100%; display:block; }
.ap .dot { position:absolute; width:30px; height:30px; margin:-15px 0 0 -15px; border-radius:50%; border:0; padding:0; cursor:pointer; background:rgba(255,255,255,.95); box-shadow:0 4px 14px rgba(0,0,0,.35); display:flex; align-items:center; justify-content:center; transition:transform .25s; }
.ap .dot::before { content:""; position:absolute; inset:-8px; border-radius:50%; border:2px solid rgba(255,255,255,.9); animation:ring 2s ease-out infinite; }
.ap .dot span { width:10px; height:10px; border-radius:50%; background:var(--acc); transition:all .25s; }
.ap .dot:hover { transform:scale(1.15); }
.ap .dot.on { background:var(--acc); transform:scale(1.2); }
.ap .dot.on span { background:#fff; }
@keyframes ring { 0% { transform:scale(.7); opacity:1; } 100% { transform:scale(1.5); opacity:0; } }
.ap .hs-card { background:#fff; border-radius:24px; padding:1.8rem 1.6rem; box-shadow:0 1px 3px rgba(0,0,0,.06); }
.ap .hs-card .k, .ap .story-txt .k { font-size:.78rem; font-weight:600; letter-spacing:.1em; text-transform:uppercase; color:var(--acc); }
.ap .hs-card h3 { font-size:1.8rem; font-weight:700; margin:.3rem 0 .6rem; }
.ap .hs-card p { color:#6e6e73; line-height:1.55; }
.ap .fade { animation:fin .45s cubic-bezier(.2,.7,.2,1); }
@keyframes fin { from { opacity:0; transform:translateY(10px); } }
.ap .hs-nav { display:flex; gap:.4rem; margin-top:1.2rem; }
.ap .hs-nav button { width:8px; height:8px; border-radius:99px; border:0; padding:0; background:#d2d2d7; cursor:pointer; transition:all .3s; }
.ap .hs-nav button.on { width:26px; background:#1d1d1f; }
.ap .steps { display:grid; grid-template-columns:repeat(6,1fr); gap:.6rem; margin-top:1.8rem; }
.ap .step { display:flex; flex-direction:column; align-items:flex-start; background:#161618; border:1px solid #232327; border-radius:18px; padding:1.1rem .9rem; cursor:pointer; transition:all .3s; text-align:left; color:inherit; font:inherit; appearance:none; }
.ap .step:hover { border-color:#3a3a40; }
.ap .step.on { background:linear-gradient(160deg,#4a1410,#2a0c14); border-color:#ff453a; transform:translateY(-4px); }
.ap .step .n { font-size:.72rem; letter-spacing:.1em; color:#ff6961; font-weight:600; }
.ap .step h4 { font-size:1.02rem; margin:.3rem 0 .1rem; font-weight:650; }
.ap .step small { color:#8e8e93; font-size:.76rem; }
.ap .detail { margin-top:1rem; background:#111113; border:1px solid #232327; border-radius:20px; padding:1.4rem 1.5rem; min-height:6rem; line-height:1.55; color:#d1d1d6; }
.ap .detail b { color:#fff; }
.ap .story { display:grid; grid-template-columns:1.5fr 1fr; gap:1.4rem; align-items:center; margin-top:1.6rem; }
.ap .story-img { position:relative; border-radius:24px; overflow:hidden; aspect-ratio:958/554; background:#000; box-shadow:0 30px 60px -25px rgba(0,0,0,.35); }
.ap .story-img img { position:absolute; inset:0; width:100%; height:100%; object-fit:cover; opacity:0; transform:scale(1.04); transition:opacity .6s ease,transform 2.6s ease; }
.ap .story-img img.on { opacity:1; transform:none; }
.ap .segs { display:flex; gap:6px; margin-bottom:1.2rem; }
.ap .segs button { flex:1; height:4px; border:0; padding:0; border-radius:9px; background:#d2d2d7; cursor:pointer; overflow:hidden; position:relative; }
.ap .segs button i { position:absolute; left:0; top:0; bottom:0; width:0; background:#1d1d1f; }
.ap .segs button.done i { width:100%; }
.ap .segs button.on i { animation:fill 2.8s linear forwards; }
@keyframes fill { to { width:100%; } }
.ap .story-txt h3 { font-size:2rem; font-weight:700; margin:.3rem 0 .6rem; }
.ap .story-txt p { color:#6e6e73; line-height:1.55; }
.ap .lag { background:#0b0b0d; border:1px solid #1f1f23; border-radius:22px; padding:1.2rem; margin-top:1.2rem; }
.ap .lag svg { width:100%; height:auto; display:block; }
.ap .lagctl { display:flex; align-items:center; gap:1rem; flex-wrap:wrap; margin-top:1rem; }
.ap .lagctl label { color:#a1a1a6; font-size:.9rem; }
.ap .lagctl input[type=range] { flex:1; min-width:12rem; accent-color:#ff453a; }
.ap .readout { display:flex; align-items:baseline; gap:.8rem; flex-wrap:wrap; margin-top:.8rem; }
.ap .readout b { font-size:2.6rem; font-weight:700; letter-spacing:-.03em; }
.ap .readout span { color:#a1a1a6; }
.ap .ok { color:#30d158; font-weight:600; }
.ap .bad { color:#ff453a; font-weight:600; }
.ap .m3d { background:radial-gradient(120% 80% at 50% 0%,#3a1a18 0%,#0b0b0d 65%); color:#f5f5f7; }
.ap .m3d .eyebrow { color:#ff6961; }
.ap .m3d .lead { color:#a1a1a6; }
.ap .m3d-stage { position:relative; height:min(66vh,540px); border-radius:26px; overflow:hidden; background:radial-gradient(60% 55% at 50% 45%,#3a3a42 0%,#141417 70%); cursor:grab; touch-action:none; }
.ap .m3d-stage:active { cursor:grabbing; }
.ap .m3d-stage canvas { width:100%; height:100%; display:block; }
.ap .m3d-load { position:absolute; inset:0; display:flex; align-items:center; justify-content:center; color:#a1a1a6; font-size:.95rem; pointer-events:none; transition:opacity .4s; }
.ap .m3d-load::before { content:""; width:22px; height:22px; margin-right:.7rem; border-radius:50%; border:2px solid #3a3a3c; border-top-color:#ff453a; animation:spin .8s linear infinite; }
.ap .m3d-load.off { opacity:0; }
@keyframes spin { to { transform:rotate(360deg); } }
.ap .m3d-info { position:absolute; left:1.2rem; bottom:1.1rem; font-size:.8rem; color:#d1d1d6; background:rgba(0,0,0,.45); backdrop-filter:blur(10px); -webkit-backdrop-filter:blur(10px); padding:.45rem .85rem; border-radius:99px; }
.ap .m3d-info:empty { display:none; }
.ap .m3d-hint { position:absolute; right:1.2rem; bottom:1.1rem; font-size:.8rem; color:#a1a1a6; }
.ap .m3d-ctl { display:flex; gap:.6rem; flex-wrap:wrap; margin-top:1rem; align-items:center; }
.ap .swatch { display:flex; gap:.5rem; align-items:center; margin-left:auto; }
.ap .swatch button { width:26px; height:26px; border-radius:50%; border:2px solid transparent; cursor:pointer; padding:0; }
.ap .swatch button.on { border-color:#f5f5f7; }
.ap .m3d-desc { margin-top:1rem; color:#a1a1a6; line-height:1.5; max-width:44rem; }
.ap .m3d-desc b { color:#fff; }
.ap .cards { display:grid; grid-template-columns:repeat(3,1fr); gap:.9rem; margin-top:1.8rem; }
.ap .card { background:var(--card); border-radius:22px; padding:1.5rem 1.3rem; transition:transform .35s cubic-bezier(.2,.7,.2,1),box-shadow .35s; }
.ap .card:hover { transform:translateY(-6px); box-shadow:0 18px 40px rgba(0,0,0,.12); }
.ap .card .ic { font-size:1.7rem; margin-bottom:.6rem; }
.ap .card h4 { font-size:1.12rem; font-weight:650; margin-bottom:.35rem; }
.ap .card p { font-size:.93rem; line-height:1.45; color:var(--mut); }
.ap .big-num { font-size:2.4rem; font-weight:700; letter-spacing:-.03em; }
.ap .rail { display:flex; gap:1rem; overflow-x:auto; scroll-snap-type:x mandatory; padding:1.4rem 0 .6rem; scrollbar-width:none; }
.ap .rail::-webkit-scrollbar { display:none; }
.ap .rail figure { flex:0 0 min(78%,22rem); margin:0; scroll-snap-align:center; display:block; width:auto; max-width:none; }
.ap .rail figure img { width:100%; aspect-ratio:4/5; object-fit:cover; border-radius:22px; display:block; box-shadow:0 20px 40px -20px rgba(0,0,0,.35); transition:transform .5s cubic-bezier(.2,.7,.2,1); }
.ap .rail figure img:hover { transform:scale(1.02); }
.ap figcaption { font-size:.82rem; color:#8e8e93; margin:.7rem auto 0; text-align:center; font-style:normal; max-width:none; }
.ap .rail-nav { display:flex; justify-content:flex-end; gap:.6rem; margin-top:1.2rem; }
.ap .rail-nav button { width:40px; height:40px; border-radius:50%; border:0; background:#e8e8ed; cursor:pointer; font-size:1rem; color:#1d1d1f; }
.ap .rail-nav button:hover { background:#d9d9df; }
.ap .dark .rail-nav button { background:#1d1d1f; color:#f5f5f7; }
.ap .vrail figure { flex:0 0 min(86%,30rem); }
.ap .vrail video { width:100%; aspect-ratio:16/10; object-fit:cover; border-radius:22px; background:#111; display:block; }
.ap .vrail figcaption { text-align:left; }
.ap .vrail figcaption b { color:#f5f5f7; display:block; font-size:.95rem; }
.ap .tl-top { display:flex; align-items:flex-end; justify-content:space-between; gap:1rem; flex-wrap:wrap; margin-top:1.6rem; }
.ap .tl-ver { font-size:clamp(3.4rem,10vw,6rem); font-weight:800; letter-spacing:-.05em; line-height:.95; }
.ap .tl-date { color:#8e8e93; font-size:.95rem; }
.ap .tl-card { margin-top:1rem; min-height:7rem; }
.ap .tl-card h3 { font-size:1.6rem; font-weight:700; margin-bottom:.4rem; }
.ap .tl-card p { color:#a1a1a6; line-height:1.55; max-width:42rem; }
.ap .tl-chart { margin-top:1.4rem; background:#0b0b0d; border:1px solid #1f1f23; border-radius:20px; padding:1rem 1rem .6rem; }
.ap .tl-chart svg { width:100%; height:auto; display:block; }
.ap .tl-range { width:100%; margin-top:1rem; accent-color:#ff453a; }
.ap .bars { margin-top:1.6rem; display:grid; gap:1.4rem; }
.ap .bar-g h4 { font-size:1.05rem; font-weight:650; margin-bottom:.6rem; }
.ap .bar { display:grid; grid-template-columns:6.5rem 1fr 4.6rem; align-items:center; gap:.8rem; margin:.45rem 0; font-size:.9rem; }
.ap .bar .tr { height:22px; border-radius:99px; background:#e8e8ed; overflow:hidden; }
.ap .bar .fl { height:100%; width:0; border-radius:99px; background:linear-gradient(90deg,#c7c7cc,#8e8e93); transition:width 1.4s cubic-bezier(.2,.7,.2,1); }
.ap .bar .fl.best { background:linear-gradient(90deg,#ff9f0a,#ff3b30); }
.ap .bar b { text-align:right; font-variant-numeric:tabular-nums; }
.ap .flips { display:grid; grid-template-columns:repeat(4,1fr); gap:.8rem; margin-top:1.6rem; }
.ap .flip { perspective:1000px; height:15.5rem; cursor:pointer; border:0; padding:0; background:none; font:inherit; color:inherit; text-align:left; }
.ap .flip .in2 { position:relative; width:100%; height:100%; transition:transform .7s cubic-bezier(.2,.7,.2,1); transform-style:preserve-3d; }
.ap .flip.on .in2 { transform:rotateY(180deg); }
.ap .flip .fa, .ap .flip .fb { position:absolute; inset:0; backface-visibility:hidden; -webkit-backface-visibility:hidden; border-radius:20px; padding:1.2rem 1.1rem; display:flex; flex-direction:column; }
.ap .flip .fa { background:#161618; border:1px solid #232327; }
.ap .flip .fb { background:linear-gradient(160deg,#4a1410,#1d0a10); border:1px solid #ff453a; transform:rotateY(180deg); }
.ap .flip .num { font-size:.72rem; letter-spacing:.1em; color:#ff6961; font-weight:600; }
.ap .flip h4 { font-size:1.08rem; font-weight:650; margin:.4rem 0; color:#fff; }
.ap .flip p { font-size:.84rem; line-height:1.42; color:#a1a1a6; }
.ap .flip .fb p { color:#e5e5ea; }
.ap .flip .fb p b { color:#ffd60a; }
.ap .flip .tap { margin-top:auto; font-size:.75rem; color:#636366; }
.ap .team { display:grid; grid-template-columns:repeat(4,1fr); gap:.8rem; margin-top:1.6rem; }
.ap .pers { background:#fff; border-radius:22px; padding:1.4rem 1.1rem; text-align:center; transition:transform .35s cubic-bezier(.2,.7,.2,1),box-shadow .35s; }
.ap .pers:hover { transform:translateY(-6px); box-shadow:0 18px 40px rgba(0,0,0,.12); }
.ap .av { width:62px; height:62px; border-radius:50%; margin:0 auto .7rem; display:flex; align-items:center; justify-content:center; color:#fff; font-weight:700; font-size:1.2rem; background:linear-gradient(135deg,#ff9f0a,#ff3b30); }
.ap .pers strong { display:block; font-size:.95rem; }
.ap .pers em { display:block; font-style:normal; font-size:.72rem; font-weight:700; color:var(--acc); text-transform:uppercase; letter-spacing:.07em; margin:.3rem 0 .5rem; }
.ap .pers p { font-size:.82rem; line-height:1.42; color:var(--mut); }
.ap .wide { margin-top:1.6rem; border-radius:24px; overflow:hidden; box-shadow:0 30px 60px -25px rgba(0,0,0,.3); }
.ap .wide img { width:100%; display:block; aspect-ratio:16/9; object-fit:cover; object-position:50% 62%; }
.ap .seg { display:inline-flex; background:#e8e8ed; border-radius:12px; padding:3px; margin-top:1.4rem; flex-wrap:wrap; }
.ap .seg button { border:0; background:none; font:inherit; font-size:.9rem; padding:.5rem 1rem; border-radius:9px; cursor:pointer; color:#1d1d1f; }
.ap .seg button.on { background:#fff; box-shadow:0 1px 4px rgba(0,0,0,.12); font-weight:600; }
.ap .pane { display:none; margin-top:1.2rem; }
.ap .pane.on { display:block; animation:fin .45s cubic-bezier(.2,.7,.2,1); }
.ap table.t { width:100%; border-collapse:separate; border-spacing:0; background:#fff; border-radius:18px; overflow:hidden; font-size:.92rem; display:table; }
.ap table.t td, .ap table.t th { padding:.75rem 1rem; border-bottom:1px solid #f0f0f3; text-align:left; vertical-align:top; }
.ap table.t th { font-weight:600; background:#fafafa; }
.ap table.t tr:last-child td { border-bottom:0; }
.ap table.t td:first-child { font-weight:600; }
.ap table.t td:first-child code { white-space:nowrap; }
.ap kbd { font-family:inherit; font-size:.8rem; background:#fff; border:1px solid #d2d2d7; border-bottom-width:2px; border-radius:6px; padding:.1rem .45rem; }
.ap .cta { text-align:center; }
.ap .btn { display:inline-block; background:var(--acc); color:#fff !important; font-weight:600; padding:.85rem 1.7rem; border-radius:99px; margin:1.4rem .3rem 0; text-decoration:none; transition:transform .25s,box-shadow .25s; }
.ap .btn:hover { transform:scale(1.05); box-shadow:0 10px 30px rgba(255,59,48,.45); }
.ap .btn.alt { background:#f5f5f7; color:#1d1d1f !important; }
.ap .refs p { font-size:.85rem; color:var(--mut); line-height:1.5; margin-top:.6rem; padding-left:2rem; text-indent:-2rem; }
.ap .zoom { cursor:zoom-in; }
.lbx { position:fixed; inset:0; z-index:1000; background:rgba(0,0,0,.88); backdrop-filter:blur(8px); -webkit-backdrop-filter:blur(8px); display:flex; align-items:center; justify-content:center; opacity:0; pointer-events:none; transition:opacity .3s; cursor:zoom-out; }
.lbx.on { opacity:1; pointer-events:auto; }
.lbx img { max-width:92vw; max-height:88vh; border-radius:18px; transform:scale(.94); transition:transform .35s cubic-bezier(.2,.7,.2,1); }
.lbx.on img { transform:none; }
@media (max-width:900px) {
  .ap .steps { grid-template-columns:repeat(3,1fr); }
  .ap .flips, .ap .team { grid-template-columns:repeat(2,1fr); }
  .ap .sim { grid-template-columns:1fr; }
}
@media (max-width:760px) {
  .ap section { padding:2.2rem 1.2rem; border-radius:22px; }
  .ap .stats { grid-template-columns:repeat(2,1fr); }
  .ap .hs-wrap, .ap .story, .ap .cards { grid-template-columns:1fr; }
  .ap .mani { padding:3rem 1.3rem; }
  .ap .swatch { margin-left:0; }
  .ap .bar { grid-template-columns:4.2rem 1fr 3.2rem; gap:.5rem; font-size:.82rem; }
  .ap .steps { grid-template-columns:repeat(2,1fr); }
  .ap .dot { width:24px; height:24px; margin:-12px 0 0 -12px; }
  .ap .dot span { width:8px; height:8px; }
}
@media (max-width:560px) {
  .ap .flips, .ap .team { grid-template-columns:1fr; }
  .ap .flip { height:12.5rem; }
  .ap .lag { padding:.8rem; }
}
@media (prefers-reduced-motion:reduce) {
  .ap .rv { opacity:1; transform:none; transition:none; }
  .ap .dot::before, .ap .chev { animation:none; }
  .ap .mani .w { opacity:1; }
}
</style>

<div class="ap">

<section class="hero2">
<div class="eyebrow">Introducción a la Mecatrónica · IBERO Puebla</div>
<h1>Carro Miranda.</h1>
<p class="sub">Ve la cancha. Encuentra la pelota. <span class="grad">Anota solo.</span></p>
<p class="meta">Profesor Miranda · Proyecto Final · Fútbol de robots con visión por computadora</p>
<div class="hero-img" id="heroImg"><img class="zoom" src="../../imVS/carro_vision/carro_piso_rojo.jpg" alt="El Carro Miranda sobre la cancha roja, con su pinza en V al frente"></div>
<div class="stats">
<div class="stat"><b><span data-count="4.2" data-dec="1">0</span><small>s</small></b><span>el gol más rápido en pista</span></div>
<div class="stat"><b data-count="45">0</b><span>versiones del programa</span></div>
<div class="stat"><b data-count="30">0</b><span>decisiones por segundo</span></div>
<div class="stat"><b><span data-count="0.13" data-dec="2">0</span><small>s</small></b><span>de retraso compensado</span></div>
</div>
<span class="chev">Desliza para conocerlo ↓</span>
</section>

<section class="mani" id="mani">
<p>Una cámara arriba de la cancha. Un marcador en el techo. Una computadora que decide treinta veces por segundo cómo encajar la pelota en la V. El primer gol tardó diecisiete segundos. El último, cuatro.</p>
</section>

<section class="dark rv">
<div class="eyebrow">Pruébalo tú</div>
<h2 class="big">Mueve la pelota.<br><span class="grad">Él hace el resto.</span></h2>
<p class="lead">Es el mismo plan de juego del programa real, en pequeño. Arrastra la pelota verde o toca cualquier punto de la cancha, y mira cómo decide: se pone detrás, se alinea, la encaja en la V y la lleva a la portería.</p>
<div class="chips">
<button class="chip" id="simRand">Pelota al azar</button>
<button class="chip on" id="simPlan">Ver su plan</button>
<button class="chip" id="simSlow">Cámara lenta</button>
<button class="chip" id="simReset">Reiniciar</button>
</div>
<div class="sim">
<div class="sim-stage" id="simStage"><canvas id="simCv" aria-label="Simulador del carro: arrastra la pelota"></canvas><div class="sim-gol" id="simGol"><b>¡GOL!</b><span id="simGolT"></span></div></div>
<div class="sim-side">
<div class="panel"><div class="k">Está pensando</div><div class="mode" id="simMode">ATACAR</div><p id="simDesc"></p><div class="mbar" id="simBar"><i></i><i></i><i></i><i></i></div></div>
<div class="panel"><div class="k">Marcador</div><div class="row"><span>Goles</span><b id="simGoals">0</b></div><div class="row"><span>Último gol</span><b id="simLast">—</b></div><div class="row"><span>Tiempo</span><b id="simTime">0.0 s</b></div></div>
<div class="panel"><div class="k">Motores</div><div class="row"><span>izq</span><b id="simIzq">0</b></div><div class="row"><span>der</span><b id="simDer">0</b></div></div>
</div>
</div>
<p class="note">Simulación simplificada en tu navegador con las medidas reales: carro de 20 x 15 cm y pelota de 8 cm. La línea punteada y el punto azul son el plan del carro, igual que en la pantalla del programa.</p>
</section>

<section class="rv">
<div class="eyebrow">Recorrido</div>
<h2 class="big">Cada parte, <span class="grad">con un propósito.</span></h2>
<p class="lead">Toca los puntos sobre la foto para ver qué hace cada parte del carro.</p>
<div class="hs-wrap">
<div class="hs-img" id="hsImg"><img src="../../imVS/carro_vision/carro_detalle.jpg" alt="Carro Miranda de cerca"></div>
<div class="hs-card"><div id="hsTxt"></div><div class="hs-nav" id="hsNav"></div></div>
</div>
</section>

<section class="dark rv">
<div class="eyebrow">Cómo piensa</div>
<h2 class="big">De la imagen al motor, <span class="grad">en 33 milisegundos.</span></h2>
<p class="lead">Cada cuadro de la cámara pasa por seis pasos. Toca cada uno.</p>
<div class="steps" id="steps">
<button class="step on" data-i="0"><span class="n">01</span><h4>Cámara</h4><small>30 cuadros/s</small></button>
<button class="step" data-i="1"><span class="n">02</span><h4>ArUco</h4><small>Dónde estoy</small></button>
<button class="step" data-i="2"><span class="n">03</span><h4>Pelota</h4><small>Dónde está</small></button>
<button class="step" data-i="3"><span class="n">04</span><h4>Predicción</h4><small>Dónde estaré</small></button>
<button class="step" data-i="4"><span class="n">05</span><h4>Estrategia</h4><small>Qué hago</small></button>
<button class="step" data-i="5"><span class="n">06</span><h4>Bluetooth</h4><small>M,izq,der</small></button>
</div>
<div class="detail" id="sd"></div>
</section>

<section class="rv">
<div class="eyebrow">Anatomía de un gol</div>
<h2 class="big">Cuatro decisiones.<br><span class="grad">4.2 segundos.</span></h2>
<p class="lead">Cuadros reales de la prueba del 27 de noviembre con la versión final.</p>
<div class="story">
<div class="story-img" id="stImg"></div>
<div class="story-txt"><div class="segs" id="stSeg"></div><div id="stTxt"></div></div>
</div>
</section>

<section class="dark rv">
<div class="eyebrow">El problema escondido</div>
<h2 class="big">0.13 segundos <span class="grad">lo cambiaban todo.</span></h2>
<p class="lead">Entre que la cámara ve y el carro obedece pasan unos 0.13 s. Con las pilas nuevas el carro gira tan rápido que, cuando le llegaba la orden de parar, ya se había pasado. La solución fue decidir con la posición que tendrá, no con la que la cámara ve. Mueve el retraso y compáralo.</p>
<div class="chips" id="lagMode"><button class="chip" data-p="0">Sin predicción · v42</button><button class="chip on" data-p="1">Con predicción · v43 en adelante</button></div>
<div class="lag">
<svg viewBox="0 0 800 260" id="lagSvg" role="img" aria-label="Ángulo del carro contra el tiempo">
<defs><linearGradient id="lagG" x1="0" x2="1"><stop offset="0" stop-color="#ff9f0a"/><stop offset="1" stop-color="#ff2d55"/></linearGradient></defs>
<g id="lagGrid"></g>
<line x1="50" y1="0" x2="50" y2="230" stroke="#3a3a3c"/>
<line x1="50" y1="230" x2="790" y2="230" stroke="#3a3a3c"/>
<line id="lagTarget" x1="50" x2="790" stroke="#30d158" stroke-width="1.5" stroke-dasharray="6 6"/>
<text id="lagTargetT" x="786" fill="#30d158" font-size="12" text-anchor="end">objetivo 90°</text>
<path id="lagPath" d="" fill="none" stroke="url(#lagG)" stroke-width="3" stroke-linecap="round" stroke-linejoin="round"/>
</svg>
<div class="lagctl"><label for="lagR">Retraso: <b id="lagV" style="color:#fff">0.13 s</b></label><input type="range" id="lagR" min="0" max="0.25" step="0.01" value="0.13"></div>
<div class="readout"><b id="lagB"></b><span id="lagS"></span></div>
</div>
<p class="note">Simulación de un giro de 90° con la misma ganancia en los dos casos. La predicción suma los giros que ya se mandaron y que la cámara todavía no alcanza a ver.</p>
</section>

<section class="m3d rv" id="m3d">
<div class="eyebrow">Diseño · Modelos 3D</div>
<h2 class="big">Gíralo. <span class="grad">Así se imprimió.</span></h2>
<p class="lead">Las piezas impresas del carro, con los mismos STL que mandamos a la impresora. Arrastra para girar y usa la rueda del mouse o dos dedos para acercar.</p>
<div class="chips" id="m3c"></div>
<div class="m3d-stage" id="m3s"><div class="m3d-load" id="m3l">Cargando modelo</div><span class="m3d-info" id="m3i"></span><span class="m3d-hint">Arrastra · Acerca</span></div>
<div class="m3d-ctl"><button class="chip" id="m3rot">Pausar giro</button><button class="chip" id="m3reset">Centrar</button><a class="chip" id="m3dl" href="../../Archi/carro/carroceria.stl" download>Descargar este STL</a>
<div class="swatch" id="m3col"><button style="background:#e8261b" data-c="#e8261b" class="on" aria-label="Rojo"></button><button style="background:#6b4bb8" data-c="#6b4bb8" aria-label="Morado"></button><button style="background:#f2a7c3" data-c="#f2a7c3" aria-label="Rosa"></button><button style="background:#d9d9de" data-c="#d9d9de" aria-label="Gris"></button></div></div>
<p class="m3d-desc" id="m3t"></p>
</section>

<section class="rv">
<div class="eyebrow">Hardware</div>
<h2 class="big">Pequeño por fuera. <span class="grad">Completo por dentro.</span></h2>
<div class="cards">
<div class="card"><div class="ic">🧠</div><h4>ESP32</h4><p>Recibe las órdenes por Bluetooth con el nombre <code>CARRO_VISION</code> y mueve motores y servo. Si en 0.5 s no llega nada, se detiene solo.</p></div>
<div class="card"><div class="ic">⚡</div><h4>TB6612FNG</h4><p>Driver de los dos motores. PWM de 20 kHz y freno corto para parar en seco.</p></div>
<div class="card"><div class="ic">🛞</div><h4>2 motores TT</h4><p>Tracción diferencial: para girar, una llanta va más rápido que la otra.</p></div>
<div class="card"><div class="ic">🦵</div><h4>Servo SG90</h4><p>Mueve la paleta rosa del frente para patear: 90° durante 120 ms y 300 ms para recargar.</p></div>
<div class="card"><div class="ic">🔋</div><h4>2 pilas LiPo 3.7 V</h4><p>Con ellas el carro quedó mucho más rápido, y el programa tuvo que aprender a frenar a tiempo.</p></div>
<div class="card"><div class="big-num">20×15</div><h4>centímetros</h4><p>La huella del carro. La pelota mide 8 cm y entra justa entre los brazos de la V.</p></div>
</div>
<div class="rail-nav"><button id="rl" aria-label="Anterior">‹</button><button id="rr" aria-label="Siguiente">›</button></div>
<div class="rail" id="rail">
<figure><img class="zoom" src="../../imVS/carro_vision/carro_piso_rojo.jpg" alt="El carro terminado" loading="lazy"><figcaption>Terminado, listo para el torneo</figcaption></figure>
<figure><img class="zoom" src="../../imVS/Carfin.jpg" alt="Carro de lado" loading="lazy"><figcaption>Carrocería impresa y pintada a mano</figcaption></figure>
<figure><img class="zoom" src="../../imVS/carsld.jpg" alt="Diseño en SolidWorks" loading="lazy"><figcaption>La base, diseñada en SolidWorks</figcaption></figure>
<figure><img class="zoom" src="../../imVS/carhoyo.jpg" alt="Base impresa" loading="lazy"><figcaption>La base recién impresa</figcaption></figure>
<figure><img class="zoom" src="../../imVS/solcar.jpg" alt="Electrónica soldada" loading="lazy"><figcaption>Motores, servo y cableado soldado</figcaption></figure>
<figure><img class="zoom" src="../../imVS/servito.jpg" alt="Servo SG90" loading="lazy"><figcaption>El servo SG90 del tiro</figcaption></figure>
<figure><img class="zoom" src="../../imVS/llanm.jpg" alt="Medición de la llanta" loading="lazy"><figcaption>Midiendo la llanta con vernier</figcaption></figure>
</div>
</section>

<section class="dark rv">
<div class="eyebrow">45 versiones</div>
<h2 class="big">Cada versión, <span class="grad">un error menos.</span></h2>
<p class="lead">Mueve la barra para recorrer cómo creció el programa. La gráfica muestra cuántas líneas de código tenía cada versión.</p>
<div class="tl-top"><div class="tl-ver grad" id="tlV">v45</div><div class="tl-date" id="tlD"></div></div>
<div class="tl-card" id="tlC"></div>
<div class="tl-chart"><svg viewBox="0 0 800 170" id="tlSvg" role="img" aria-label="Líneas de código por versión"></svg></div>
<input type="range" class="tl-range" id="tlR" min="0" max="11" step="1" value="11" aria-label="Versión">
</section>

<section class="rv">
<div class="eyebrow">Resultados</div>
<h2 class="big">Más rápido. <span class="grad">Más limpio.</span></h2>
<p class="lead">En la pista y en un simulador que copia las medidas del carro real.</p>
<div class="bars" id="bars">
<div class="bar-g"><h4>Tiempo de gol en la pista (menos es mejor)</h4>
<div class="bar"><span>v40 · 20 nov</span><div class="tr"><div class="fl" data-w="100"></div></div><b>16.9 s</b></div>
<div class="bar"><span>v45 · 27 nov</span><div class="tr"><div class="fl best" data-w="25"></div></div><b>4.2 s</b></div></div>
<div class="bar-g"><h4>Veces que sacó la pelota en 80 partidos simulados (menos es mejor)</h4>
<div class="bar"><span>v43</span><div class="tr"><div class="fl" data-w="100"></div></div><b>421</b></div>
<div class="bar"><span>v44</span><div class="tr"><div class="fl best" data-w="23"></div></div><b>97</b></div></div>
<div class="bar-g"><h4>Goles en 80 partidos simulados</h4>
<div class="bar"><span>v43</span><div class="tr"><div class="fl" data-w="89"></div></div><b>71/80</b></div>
<div class="bar"><span>v44</span><div class="tr"><div class="fl best" data-w="100"></div></div><b>80/80</b></div></div>
</div>
</section>

<section class="dark rv">
<div class="eyebrow">Problemas reales</div>
<h2 class="big">Lo que salió mal, <span class="grad">y cómo lo arreglamos.</span></h2>
<p class="lead">Cada uno apareció en un video de prueba. Toca una tarjeta para voltearla.</p>
<div class="flips" id="flips"></div>
</section>

<section class="dark rv">
<div class="eyebrow">En video</div>
<h2 class="big">Las pruebas, <span class="grad">tal cual.</span></h2>
<div class="rail vrail" id="vrail">
<figure><video controls muted playsinline preload="metadata" poster="../../imVS/carro_vision/gol_v45_poster.jpg" src="../../imVS/carro_vision/gol_v45.mp4"></video><figcaption><b>Gol en 4.2 s · v45</b>Rodea, embiste, la lleva y anota (27 nov).</figcaption></figure>
<figure><video controls muted playsinline preload="metadata" poster="../../imVS/carro_vision/n3_primer_gol_poster.jpg" src="../../imVS/carro_vision/n3_primer_gol.mp4"></video><figcaption><b>Primeros goles · v40</b>Gol en 16.9 s (20 nov).</figcaption></figure>
<figure><video controls muted playsinline preload="metadata" poster="../../imVS/carro_vision/n1_llegar_objetivo_poster.jpg" src="../../imVS/carro_vision/n1_llegar_objetivo.mp4"></video><figcaption><b>Nivel 1 · llegar a un ArUco</b>La primera prueba con la cámara (14 nov).</figcaption></figure>
<figure><video controls muted playsinline preload="metadata" poster="../../imVS/carro_vision/depuracion_autogol_poster.jpg" src="../../imVS/carro_vision/depuracion_autogol.mp4"></video><figcaption><b>Depuración del autogol</b>Programa y terminal lado a lado (20 nov).</figcaption></figure>
<figure><video controls muted playsinline preload="metadata" poster="../../imVS/carro_vision/tripie_atasco_poster.jpg" src="../../imVS/carro_vision/tripie_atasco.mp4"></video><figcaption><b>El tripié como obstáculo</b>Las líneas rojas son paredes que aprende al atorarse (27 nov).</figcaption></figure>
</div>
<div class="rail-nav"><button id="vl" aria-label="Anterior">‹</button><button id="vr" aria-label="Siguiente">›</button></div>
</section>

<section class="rv">
<div class="eyebrow">Miranda's Team</div>
<h2 class="big">Cuatro personas. <span class="grad">Un carro.</span></h2>
<div class="team">
<div class="pers"><div class="av">RC</div><strong>Roberto Alejandro Cruz Ortiz</strong><em>Líder técnico · Software</em><p>Programa de visión y control en Python con OpenCV, firmware del ESP32, simulador, integración y pruebas en pista.</p></div>
<div class="pers"><div class="av">AA</div><strong>Alejandra Aguirre Beirana</strong><em>Diseño mecánico</em><p>Chasis en SolidWorks, pinza en V del frente, montaje de motores y servo, y medidas del carro.</p></div>
<div class="pers"><div class="av">PG</div><strong>Paola Ana Gómez Jaramillo</strong><em>Pruebas y cancha</em><p>Armado de la cancha y las porterías, soporte de la cámara, iluminación y grabación de las pruebas.</p></div>
<div class="pers"><div class="av">BM</div><strong>Belem Mixcoatl Palestino</strong><em>Electrónica y documentación</em><p>Soldadura y cableado, alimentación con pilas LiPo, interruptor, bitácora y portafolio en GitHub.</p></div>
</div>
<div class="wide"><img class="zoom" src="../../imVS/carro_vision/carro_equipo.jpg" alt="Los carros de Miranda's Team con sus banderines" loading="lazy"></div>
<figcaption>Los carros de Miranda's Team con sus banderines, listos para el torneo.</figcaption>
</section>

<section class="rv">
<div class="eyebrow">Ficha técnica</div>
<h2 class="big">Todos los datos, <span class="grad">a la mano.</span></h2>
<div class="seg" id="seg"><button class="on" data-t="0">Firmware</button><button data-t="1">Pines</button><button data-t="2">Medidas</button><button data-t="3">Costo</button><button data-t="4">Cómo usarlo</button></div>
<div class="pane on">
<table class="t"><tr><th>Comando</th><th>Qué hace</th></tr>
<tr><td><code>M,izq,der</code></td><td>Velocidad de cada rueda, de -255 a 255</td></tr>
<tr><td><code>K</code></td><td>Patada con el servo: 90° durante 120 ms y 300 ms de recarga</td></tr>
<tr><td><code>S</code></td><td>Alto inmediato</td></tr>
<tr><td>Failsafe</td><td>Sin un <code>M</code> en 500 ms se detienen los motores</td></tr>
<tr><td>PWM</td><td>20 kHz, 8 bits; las velocidades se escalan desde 60 para que el motor siempre arranque</td></tr>
<tr><td>Enlace</td><td>Bluetooth clásico con el nombre <code>CARRO_VISION</code>; el programa encuentra el puerto COM por la MAC del ESP32</td></tr></table>
</div>
<div class="pane">
<table class="t"><tr><th>Señal</th><th>Pin del ESP32</th></tr>
<tr><td>PWMA (motor izquierdo)</td><td>14</td></tr><tr><td>AIN1 / AIN2</td><td>27 / 26</td></tr><tr><td>BIN1 / BIN2</td><td>25 / 33</td></tr><tr><td>PWMB (motor derecho)</td><td>32</td></tr><tr><td>STBY</td><td>4</td></tr><tr><td>Servo de patada</td><td>13</td></tr></table>
</div>
<div class="pane">
<table class="t"><tr><th>Medida</th><th>Valor</th></tr>
<tr><td>Huella del carro</td><td>20 x 15 cm</td></tr><tr><td>Pelota</td><td>8 cm de diámetro</td></tr><tr><td>Lado del marcador (L)</td><td>≈ 5.3 cm; el programa mide todo en L para funcionar con cualquier cámara</td></tr><tr><td>Base impresa</td><td>130 x 150 x 4 mm</td></tr><tr><td>Carrocería impresa</td><td>193 x 111 x 131 mm</td></tr><tr><td>Paleta del servo</td><td>86 x 35 x 6 mm</td></tr><tr><td>Imagen de trabajo</td><td>640 x 360 px a 30 cuadros por segundo</td></tr></table>
</div>
<div class="pane">
<table class="t"><tr><th>Concepto</th><th>MXN</th></tr>
<tr><td>Soporte de celular para la cámara cenital</td><td>150</td></tr><tr><td>Pelota verde de 8 cm y repuesto</td><td>40</td></tr><tr><td>Impresión 3D de la pinza en V (PLA)</td><td>45</td></tr><tr><td>Marcadores ArUco impresos y enmicados</td><td>25</td></tr><tr><td>Cables, jumpers, termofit y cinta doble cara</td><td>40</td></tr><tr><td>Subtotal del proyecto de visión</td><td><b>300</b></td></tr><tr><td>2 pilas LiPo 3.7 V 1200 mAh</td><td>220</td></tr><tr><td>Cargador TP4056</td><td>40</td></tr><tr><td>Total aproximado</td><td><b>560</b></td></tr></table>
<p class="note">El ESP32, el driver, los motores, el servo y la base se reutilizaron del Proyecto 1.</p>
</div>
<div class="pane">
<table class="t"><tr><th>Paso</th><th>Qué hacer</th></tr>
<tr><td>Iniciar</td><td><code>python llegar_pelota_v45.py</code></td></tr>
<tr><td>1. Pelota</td><td>Clic izquierdo en su centro</td></tr>
<tr><td>2. Cancha</td><td><kbd>F</kbd> y 4 clics en las esquinas</td></tr>
<tr><td>3. Portería rival</td><td>3 clics derechos: poste, poste, adentro</td></tr>
<tr><td>4. Nuestra portería</td><td><kbd>L</kbd> y otros 3 clics derechos</td></tr>
<tr><td>5. Arrancar</td><td>Pelota lejos y <kbd>G</kbd></td></tr>
<tr><td>Otras teclas</td><td><kbd>X</kbd> parar · <kbd>V</kbd> medir el carro · <kbd>K</kbd> patear · <kbd>M</kbd> máscara · <kbd>Q</kbd> salir</td></tr>
<tr><td>Si algo falla</td><td><code>diagnostico_camara2.py</code> para la cámara y <code>prueba_motores.py</code> para el carro</td></tr></table>
</div>
</section>

<section class="rv">
<div class="eyebrow">Conclusiones</div>
<h2 class="big">Lo que nos <span class="grad">llevamos.</span></h2>
<div class="cards">
<div class="card"><h4>Medir antes de ajustar</h4><p>Muchas fallas que parecían de la estrategia venían de medir mal: el carro más ancho de un lado, la cámara de lado o una pelota opaca.</p></div>
<div class="card"><h4>El retraso importa</h4><p>0.13 s parecen poco, pero bastan para que un carro rápido oscile. Predecir la posición fue la mejora más grande del control.</p></div>
<div class="card"><h4>Simplificar es avanzar</h4><p>En la v30 había casi 1,500 líneas y nadie podía ajustarlas. Reescribir con unidades claras (L) hizo posible todo lo demás.</p></div>
<div class="card"><h4>Un simulador honesto</h4><p>Cuando el simulador copió el carro real, sus errores fueron los mismos que los de la pista, y se pudieron corregir sin gastar pila.</p></div>
<div class="card"><h4>Mecánica y código juntos</h4><p>La V corta del carro obligó a cambiar la estrategia: solo embiste cuando está alineado y nunca barre la pelota al girar.</p></div>
<div class="card"><h4>Lo que sigue</h4><p>Brazos de la V más largos para sostener la pelota al girar, la cámara bien vertical y un modo de defensa.</p></div>
</div>
</section>

<section class="dark cta rv">
<h2 class="big">Llévatelo.</h2>
<p class="lead" style="margin:0 auto">El programa final, el firmware del ESP32 y los STL del carro.</p>
<a class="btn" href="../../Archi/Carro_Miranda_codigo.zip">Descargar el código</a><a class="btn alt" href="../../Archi/Carro%20Proyecto.zip">Descargar los STL</a>
</section>

<section class="rv refs">
<div class="eyebrow">Referencias</div>
<p>Bradski, G. (2000). The OpenCV library. <i>Dr. Dobb's Journal of Software Tools, 25</i>(11), 120-125.</p>
<p>Espressif Systems. (2023). <i>ESP32 series datasheet</i>. https://www.espressif.com/sites/default/files/documentation/esp32_datasheet_en.pdf</p>
<p>Garrido-Jurado, S., Muñoz-Salinas, R., Madrid-Cuevas, F. J., &amp; Marín-Jiménez, M. J. (2014). Automatic generation and detection of highly reliable fiducial markers under occlusion. <i>Pattern Recognition, 47</i>(6), 2280-2292. https://doi.org/10.1016/j.patcog.2014.01.005</p>
<p>OpenCV. (s. f.). <i>Detection of ArUco markers</i>. https://docs.opencv.org/4.x/d5/dae/tutorial_aruco_detection.html</p>
<p>pySerial. (s. f.). <i>pySerial documentation</i>. https://pyserial.readthedocs.io/</p>
<p>Toshiba. (s. f.). <i>TB6612FNG driver IC for dual DC motor</i> [Hoja de datos]. Toshiba Electronic Devices &amp; Storage Corporation.</p>
</section>

</div>

<script>
(function(){
  var root=document.querySelector('.ap'); if(!root) return;
  var reduce=window.matchMedia('(prefers-reduced-motion: reduce)').matches;
  var P='../../imVS/carro_vision/';
  function count(el){var t=+el.dataset.count,dec=+(el.dataset.dec||0),s=performance.now(),d=1200;
    if(reduce){el.textContent=t.toFixed(dec);return;}
    (function f(n){var p=Math.min((n-s)/d,1);el.textContent=(t*(1-Math.pow(1-p,3))).toFixed(dec);if(p<1)requestAnimationFrame(f);})(s);}
  var io=new IntersectionObserver(function(es){es.forEach(function(e){if(e.isIntersecting){e.target.classList.add('in');io.unobserve(e.target);}});},{threshold:.08});
  root.querySelectorAll('.rv').forEach(function(e){io.observe(e);});
  root.querySelectorAll('[data-count]').forEach(count);
  /* portada y manifiesto */
  var hi=root.querySelector('#heroImg'),mani=root.querySelector('#mani'),mp=mani.querySelector('p');
  mp.innerHTML=mp.textContent.trim().split(/\s+/).map(function(w){var g=/^(V\.|cuatro\.|diecisiete|treinta)$/i.test(w);return '<span class="w'+(g?' g':'')+'">'+w+'</span>';}).join(' ');
  var words=[].slice.call(mp.querySelectorAll('.w'));
  function onScroll(){var vh=innerHeight;if(reduce)return;
    var r=hi.getBoundingClientRect(),p=Math.min(Math.max(1-(r.top/vh),0),1);hi.style.transform='scale('+(0.9+0.1*p).toFixed(4)+')';
    var m=mani.getBoundingClientRect(),q=(vh*0.85-m.top)/(m.height+vh*0.25);q=Math.min(Math.max(q,0),1);
    var n=Math.round(q*words.length);words.forEach(function(w,i){w.style.opacity=i<n?1:.16;});}
  addEventListener('scroll',onScroll,{passive:true});onScroll();
  /* puntos sobre la foto */
  var H=[
   {x:48,y:36,k:'Visión',t:'Techo',d:'Aquí va el marcador ArUco. La cámara lo ve desde arriba y con él sabe dónde está el carro, hacia dónde mira y qué tan grande se ve todo (la unidad L).'},
   {x:72.9,y:66.2,k:'Control de la pelota',t:'Pinza en V',d:'Dos brazos al frente que encajan la pelota de 8 cm. Son cortos, así que el programa solo embiste cuando el carro está alineado con la pelota y la portería.'},
   {x:60.5,y:76.8,k:'Patada',t:'Paleta del servo',d:'Un servo SG90 la extiende 90° durante 120 ms para patear. Es una de las piezas impresas que puedes girar en 3D más abajo.'},
   {x:39,y:60,k:'Estructura',t:'Carrocería impresa',d:'Impresa en 3D (193 x 111 x 131 mm) y pintada a mano. Protege la electrónica y le da al carro su personalidad.'},
   {x:22,y:67,k:'Chasis',t:'Base',d:'Placa de 130 x 150 mm diseñada en SolidWorks. Ahí van el ESP32, el driver TB6612FNG, las pilas LiPo y los motores.'},
   {x:29,y:77,k:'Movimiento',t:'Tracción diferencial',d:'Dos motores TT. Para girar, una llanta va más rápido que la otra; el programa manda la velocidad de cada una con M,izq,der.'}];
  var hsImg=root.querySelector('#hsImg'),hsTxt=root.querySelector('#hsTxt'),hsNav=root.querySelector('#hsNav'),dots=[],navs=[],cur=0,auto=null;
  function hs(i,user){cur=i;dots.forEach(function(d,j){d.classList.toggle('on',j===i);});navs.forEach(function(d,j){d.classList.toggle('on',j===i);});
    var h=H[i];hsTxt.innerHTML='<div class="fade"><div class="k">'+h.k+'</div><h3>'+h.t+'</h3><p>'+h.d+'</p></div>';if(user&&auto){clearInterval(auto);auto=null;}}
  H.forEach(function(h,i){var b=document.createElement('button');b.className='dot';b.style.left=h.x+'%';b.style.top=h.y+'%';b.setAttribute('aria-label',h.t);b.innerHTML='<span></span>';
    b.addEventListener('click',function(){hs(i,true);});hsImg.appendChild(b);dots.push(b);
    var n=document.createElement('button');n.setAttribute('aria-label',h.t);n.addEventListener('click',function(){hs(i,true);});hsNav.appendChild(n);navs.push(n);});
  hs(0);
  if(!reduce){var hsIO=new IntersectionObserver(function(es){if(es[0].isIntersecting&&!auto&&cur===0){auto=setInterval(function(){hs((cur+1)%H.length);},4500);}hsIO.disconnect();},{threshold:.4});hsIO.observe(hsImg);}
  /* pasos */
  var D=[
   '<b>Cámara cenital.</b> El celular, conectado por USB con Camo, ve toda la cancha a 1280 x 720. El programa la reduce a 640 x 360 sin deformarla y procesa 30 cuadros por segundo. Si Windows cambia el número de la cámara, la busca sola.',
   '<b>Marcador ArUco.</b> OpenCV encuentra el marcador del techo y calcula la posición, el rumbo y el tamaño del cuadro negro. Ese tamaño es <b>L</b>: todo el programa mide en L, así funciona igual con cualquier cámara o altura.',
   '<b>La pelota.</b> Se calibra con un clic: el programa aprende su color y su tamaño. Luego busca los picos de la transformada de distancia, así la encuentra aunque esté medio tapada por los brazos de la V.',
   '<b>Predicción.</b> Lo que la cámara ve ya pasó hace 0.13 s. El programa suma las órdenes que ya mandó y que todavía no se ven, y decide con la posición que el carro tendrá cuando le llegue la nueva orden.',
   '<b>Estrategia.</b> Una máquina de estados elige la jugada: BUSCAR, ATACAR, RODEAR, EMBESTIR, LLEVAR o SUELTA. Encima van los seguros: nunca empujar hacia nuestra portería y nunca barrer la pelota al girar.',
   '<b>Bluetooth.</b> Manda <code>M,izq,der</code> al ESP32: la velocidad de cada llanta de -255 a 255. Un suavizador evita tirones y, si se pierde la señal medio segundo, el carro se detiene solo.'];
  var st=root.querySelectorAll('#steps .step'),sd=root.querySelector('#sd');
  function step(i){st.forEach(function(s,j){s.classList.toggle('on',j===i);});sd.innerHTML='<div class="fade">'+D[i]+'</div>';}
  st.forEach(function(s){s.addEventListener('click',function(){step(+s.dataset.i);});});step(0);
  /* anatomia de un gol */
  var S=[['jugada_1.jpg','0.0 s · ATACAR (rodea)','Primero, rodearla','El carro empieza del lado equivocado. Rodea la pelota sin tocarla, a la distancia de su propio ancho más el de la pelota.'],
   ['jugada_2.jpg','1.3 s · EMBESTIR','Alinearse y entrar','Cuando carro, pelota y portería quedan en línea (menos de 30°), va directo a encajarla en el centro de la V.'],
   ['jugada_3.jpg','2.7 s · LLEVAR','Llevarla a la boca','Con la pelota en la V acelera y corrige suave el rumbo para que no se le escape por los lados.'],
   ['jugada_4.jpg','4.2 s · GOL','Gol','La pelota cruza la boca de la portería. El programa solo cuenta el gol si entra por el lado abierto.']];
  var stImg=root.querySelector('#stImg'),stSeg=root.querySelector('#stSeg'),stTxt=root.querySelector('#stTxt'),simgs=[],segs=[],stT=null;
  S.forEach(function(s,i){var im=document.createElement('img');im.src=P+s[0];im.alt=s[2];im.loading='lazy';stImg.appendChild(im);simgs.push(im);
    var b=document.createElement('button');b.setAttribute('aria-label',s[2]);b.innerHTML='<i></i>';b.addEventListener('click',function(){story(i);});stSeg.appendChild(b);segs.push(b);});
  function story(i){clearTimeout(stT);simgs.forEach(function(m,j){m.classList.toggle('on',j===i);});
    segs.forEach(function(b,j){b.classList.remove('on');b.classList.toggle('done',j<i||(reduce&&j===i));void b.offsetWidth;if(j===i&&!reduce)b.classList.add('on');});
    var s=S[i];stTxt.innerHTML='<div class="fade"><div class="k">'+s[1]+'</div><h3>'+s[2]+'</h3><p>'+s[3]+'</p></div>';
    if(!reduce)stT=setTimeout(function(){story((i+1)%S.length);},2800);}
  story(0);clearTimeout(stT);
  var stIO=new IntersectionObserver(function(es){if(es[0].isIntersecting){story(0);stIO.disconnect();}},{threshold:.3});stIO.observe(stImg);
  /* retraso */
  var lagP=1,lagR=root.querySelector('#lagR'),lagPath=root.querySelector('#lagPath'),grid=root.querySelector('#lagGrid');
  var X0=50,X1=790,Y0=230,YS=1.45,TT=3,dtl=1/30;
  for(var a=0;a<=150;a+=30){var y=Y0-a*YS;grid.insertAdjacentHTML('beforeend','<line x1="'+X0+'" y1="'+y+'" x2="'+X1+'" y2="'+y+'" stroke="#1c1c1f"/><text x="'+(X0-8)+'" y="'+(y+4)+'" fill="#636366" font-size="11" text-anchor="end">'+a+'°</text>');}
  for(var t=0.5;t<TT;t+=.5){var x=X0+(X1-X0)*t/TT;grid.insertAdjacentHTML('beforeend','<text x="'+x+'" y="'+(Y0+18)+'" fill="#636366" font-size="11" text-anchor="middle">'+t.toFixed(1)+' s</text>');}
  var ty=Y0-90*YS,tln=root.querySelector('#lagTarget');tln.setAttribute('y1',ty);tln.setAttribute('y2',ty);root.querySelector('#lagTargetT').setAttribute('y',ty-6);
  function lagSim(delay,pred){var D=Math.round(delay/dtl),th=0,w=0,hist=[],cmds=[],tg=Math.PI/2,out=[],kp=9,wm=7,tm=.06;
    for(var i=0;i<=D;i++)hist.push(0);
    for(var k=0;k<TT/dtl;k++){var est=hist[0];if(pred){for(var j=Math.max(0,cmds.length-D);j<cmds.length;j++)est+=cmds[j]*dtl;}
      var wc=Math.max(-wm,Math.min(wm,kp*(tg-est)));cmds.push(wc);
      for(var s=0;s<4;s++){w+=(wc-w)*(dtl/4)/tm;th+=w*dtl/4;}
      hist.push(th);hist.shift();out.push(th*180/Math.PI);}
    return out;}
  var lagRaf=0;
  function lagDraw(){var d=+lagR.value,o=lagSim(d,lagP===1);root.querySelector('#lagV').textContent=d.toFixed(2)+' s';
    var pts=o.map(function(v,i){return (X0+(X1-X0)*(i+1)/o.length).toFixed(1)+' '+(Y0-Math.max(-10,Math.min(160,v))*YS).toFixed(1);});
    lagPath.setAttribute('d','M'+X0+' '+Y0+' L'+pts.join(' L'));
    var L=lagPath.getTotalLength();cancelAnimationFrame(lagRaf);lagPath.style.strokeDasharray=L;
    if(reduce){lagPath.style.strokeDashoffset=0;}else{var s0=performance.now();lagPath.style.strokeDashoffset=L;(function f(n){var k=Math.min(Math.max((n-s0)/900,0),1);lagPath.style.strokeDashoffset=L*(1-k);if(k<1)lagRaf=requestAnimationFrame(f);})(s0);}
    var mx=Math.max.apply(null,o)-90,settle=null;
    for(var i=0;i<o.length;i++){var ok=true;for(var j=i;j<o.length;j++)if(Math.abs(o[j]-90)>5){ok=false;break;}if(ok){settle=i*dtl;break;}}
    var b=root.querySelector('#lagB'),s=root.querySelector('#lagS');
    if(settle===null){b.innerHTML='<span class="bad">Oscila</span>';s.textContent='Se pasa '+Math.round(mx)+'° y nunca se queda quieto: así se veía en los videos.';}
    else{b.textContent=settle.toFixed(2)+' s';s.innerHTML='<span class="ok">Se estabiliza</span> · se pasa solo '+Math.max(0,Math.round(mx))+'°';}}
  lagR.addEventListener('input',lagDraw);
  var lagC=root.querySelectorAll('#lagMode .chip');
  lagC.forEach(function(c){c.addEventListener('click',function(){lagC.forEach(function(x){x.classList.remove('on');});c.classList.add('on');lagP=+c.dataset.p;lagDraw();});});
  var lagIO=new IntersectionObserver(function(es){if(es[0].isIntersecting){lagDraw();lagIO.disconnect();}},{threshold:.3});lagIO.observe(root.querySelector('.lag'));
  /* linea de tiempo */
  var T=[['N1','14 nov',183,'Llegar a un ArUco','Control hacia un marcador objetivo. La primera vez que la cámara del celular movió al carro.'],
   ['N2','14 nov',241,'Llegar a la pelota','Pelota detectada por color en HSV, con los rangos ajustados a mano.'],
   ['v5','16 nov',399,'Calibración con un clic','El color de la pelota ya no se escribe a mano: se le da clic y el programa lo aprende.'],
   ['v7','16 nov',433,'La patada','El servo patea la pelota, primero con una tecla y luego solo.'],
   ['v12','16 nov',743,'El primer gol','Nivel 3: gol en portería vacía y rescate cuando la pelota queda debajo del carro.'],
   ['v22','16 nov',839,'La cancha','El carro ya no se sale de la imagen y libera la pelota atrapada en la orilla.'],
   ['v30','18 nov',1490,'Demasiado','Casi 1,500 líneas. Cada arreglo rompía otra cosa: era imposible de ajustar.'],
   ['v31','18 nov',716,'Simplificar','Se quitó todo lo que no servía para anotar rápido. La mitad de código, mejor resultado.'],
   ['v36','19 nov',967,'Desde cero','Reescritura completa: todo en L, silueta real del carro y pelota por transformada de distancia.'],
   ['v42','20 nov',1709,'Anti-autogol','Portería con boca, pelota verde y la regla de nunca empujar hacia nuestra portería.'],
   ['v44','21 nov',1988,'El retraso y la V corta','Predicción de 0.13 s, solo embiste alineado y nunca barre la pelota al girar.'],
   ['v45','27 nov',2052,'Versión de torneo','Rodea sin tocar la pelota, busca la cámara sola y no se encierra con sus propias paredes.']];
  var tlSvg=root.querySelector('#tlSvg'),tlR=root.querySelector('#tlR'),MX=2100,cx=[],cy=[];
  T.forEach(function(t,i){cx.push(40+i*(720/(T.length-1)));cy.push(140-t[2]/MX*120);});
  var dd='M'+cx.map(function(x,i){return x+' '+cy[i];}).join(' L'),ar=dd+' L'+cx[cx.length-1]+' 140 L'+cx[0]+' 140 Z';
  tlSvg.innerHTML='<defs><linearGradient id="tlA" x1="0" y1="0" x2="0" y2="1"><stop offset="0" stop-color="#ff3b30" stop-opacity=".45"/><stop offset="1" stop-color="#ff3b30" stop-opacity="0"/></linearGradient></defs><path d="'+ar+'" fill="url(#tlA)"/><path d="'+dd+'" fill="none" stroke="#ff453a" stroke-width="2.5" stroke-linejoin="round"/>'+
    cx.map(function(x,i){return '<circle cx="'+x+'" cy="'+cy[i]+'" r="3" fill="#ff453a"/><text x="'+x+'" y="162" fill="#636366" font-size="11" text-anchor="middle">'+T[i][0]+'</text>';}).join('')+
    '<line id="tlL" y1="8" y2="140" stroke="#fff" stroke-opacity=".35"/><circle id="tlP" r="7" fill="#fff" stroke="#ff3b30" stroke-width="3"/><text id="tlN" fill="#fff" font-size="13" font-weight="600" text-anchor="middle"></text>';
  function tl(i){var t=T[i];root.querySelector('#tlV').textContent=t[0];root.querySelector('#tlD').textContent=t[1]+' · '+t[2].toLocaleString('es-MX')+' líneas';
    root.querySelector('#tlC').innerHTML='<div class="fade"><h3>'+t[3]+'</h3><p>'+t[4]+'</p></div>';
    var p=tlSvg.querySelector('#tlP'),l=tlSvg.querySelector('#tlL'),n=tlSvg.querySelector('#tlN');p.setAttribute('cx',cx[i]);p.setAttribute('cy',cy[i]);l.setAttribute('x1',cx[i]);l.setAttribute('x2',cx[i]);
    n.setAttribute('x',Math.min(Math.max(cx[i],40),760));n.setAttribute('y',Math.max(cy[i]-14,14));n.textContent=t[2].toLocaleString('es-MX');}
  tlR.addEventListener('input',function(){tl(+tlR.value);});tl(11);
  /* barras */
  var bIO=new IntersectionObserver(function(es){if(es[0].isIntersecting){root.querySelectorAll('#bars .fl').forEach(function(f,i){setTimeout(function(){f.style.width=f.dataset.w+'%';},reduce?0:i*120);});bIO.disconnect();}},{threshold:.3});
  bIO.observe(root.querySelector('#bars'));
  /* tarjetas que voltean */
  var F=[['Oscilaba y se creía atorado','Al alinearse se pasaba, corregía al revés y el detector de atascos lo tomaba como atorado.','El retraso de 0.13 s con las pilas nuevas. <b>Solución:</b> decidir con la posición futura y ajustar la ganancia a lo que el carro gira de verdad.'],
   ['Autogol','Llevando la pelota en la V la empujó hasta nuestra portería.','Al recentrar la pelota la perseguía aunque fuera hacia nuestro lado. <b>Solución:</b> solo recentra mirando al gol rival, y si la trae mirando a nuestra portería, la suelta.'],
   ['Le pegaba de lado','La golpeaba con un brazo y la mandaba fuera de la cancha.','Embestía con hasta 90° de error y la V es corta. <b>Solución:</b> solo embiste alineado (30°); antes se pone detrás.'],
   ['Barría la pelota','Con la pelota pegada al costado giraba en su lugar y la aventaba.','<b>Solución:</b> el seguro NO BARRER. Si un giro lo mete contra la pelota, primero se aleja en línea recta.'],
   ['La sacaba al rodear','Una de cada cinco veces, el costado la tocaba al rodearla.','Rodeaba a una distancia fija y el carro es más ancho de un lado. <b>Solución:</b> rodea según su ancho real y primero se hace a un lado.'],
   ['No veía la pelota verde','La pelota nueva, verde y opaca, casi no aparecía en la máscara.','La calibración pedía un color muy vivo. <b>Solución:</b> la saturación mínima se ajusta a la pelota que calibres.'],
   ['La cámara se apagaba','El programa se llenaba de avisos y no recibía imagen.','Windows cambiaba el número de la cámara. <b>Solución:</b> prueba todas las cámaras y usa la que manda imagen de verdad.'],
   ['Se encerraba solo','Junto al tripié aprendió paredes adelante y atrás y ya no salía.','<b>Solución:</b> si al acomodarse no avanza, deja de intentarlo, y las paredes aprendidas duran solo 5 s.']];
  var fl=root.querySelector('#flips');
  F.forEach(function(f,i){var b=document.createElement('button');b.className='flip';b.setAttribute('aria-label',f[0]);
    b.innerHTML='<div class="in2"><div class="fa"><span class="num">'+String(i+1).padStart(2,'0')+'</span><h4>'+f[0]+'</h4><p>'+f[1]+'</p><span class="tap">Toca para ver la solución ↻</span></div><div class="fb"><span class="num">Causa y solución</span><p style="margin-top:.5rem">'+f[2]+'</p></div></div>';
    b.addEventListener('click',function(){b.classList.toggle('on');});fl.appendChild(b);});
  /* galerias */
  function railBtns(r,l,rr){var rail=root.querySelector(r);root.querySelector(l).addEventListener('click',function(){rail.scrollBy({left:-rail.clientWidth*.7,behavior:'smooth'});});root.querySelector(rr).addEventListener('click',function(){rail.scrollBy({left:rail.clientWidth*.7,behavior:'smooth'});});}
  railBtns('#rail','#rl','#rr');railBtns('#vrail','#vl','#vr');
  /* ficha tecnica */
  var segB=root.querySelectorAll('#seg button'),panes=root.querySelectorAll('.pane');
  segB.forEach(function(b){b.addEventListener('click',function(){segB.forEach(function(x){x.classList.remove('on');});b.classList.add('on');panes.forEach(function(p,j){p.classList.toggle('on',j===+b.dataset.t);});});});
  /* ampliar fotos */
  var lb=document.createElement('div');lb.className='lbx';lb.innerHTML='<img alt="">';document.body.appendChild(lb);var li=lb.querySelector('img');
  root.querySelectorAll('img.zoom').forEach(function(im){im.addEventListener('click',function(){li.src=im.src;li.alt=im.alt;lb.classList.add('on');});});
  lb.addEventListener('click',function(){lb.classList.remove('on');});addEventListener('keydown',function(e){if(e.key==='Escape')lb.classList.remove('on');});
})();
</script>

<script>
(function(){
  var stage=document.getElementById('simStage'); if(!stage) return;
  var cv=document.getElementById('simCv'),cx=cv.getContext('2d');
  var W=180,Hh=110,M0=40,M1=70,BR=4,FR=9,ARM=14;
  var DESC={ATACAR:'Va a un punto detrás de la pelota, en línea con la portería.','ATACAR (rodea)':'Está del lado equivocado: la rodea sin tocarla, primero haciéndose a un lado.','ATACAR (apunta)':'Ya llegó detrás: se pone de frente a la pelota, despacio.',EMBESTIR:'Carro, pelota y portería en línea: va directo a encajarla en la V.',LLEVAR:'La pelota está en la V: la conduce a la boca de la portería.',GOL:'¡Gol! La pelota cruzó la boca de la portería.'};
  var ORD={'ATACAR (rodea)':0,ATACAR:0,'ATACAR (apunta)':1,EMBESTIR:2,LLEVAR:3,GOL:3};
  var car,ball,mode,side,izq,der,goals=0,tStart,golT=0,plan=true,slow=false,tgt=null,drag=false,lastP=null,running=false,vis=false,last=0,lastMode='',now=0;
  var $=function(id){return document.getElementById(id);};
  function reset(){car={x:40,y:55,th:0};izq=der=0;mode='ATACAR';side=1;goals=0;placeBall(120,30);}
  function placeBall(x,y){ball={x:x,y:y,vx:0,vy:0};tStart=now;golT=0;$('simGol').classList.remove('on');}
  function randBall(){for(var k=0;k<40;k++){var x=25+Math.random()*125,y=12+Math.random()*86;if(Math.hypot(x-car.x,y-car.y)>32){placeBall(x,y);return;}}placeBall(100,55);}
  function wrap(a){while(a>Math.PI)a-=2*Math.PI;while(a<-Math.PI)a+=2*Math.PI;return a;}
  function toCar(px,py){var dx=px-car.x,dy=py-car.y,c=Math.cos(car.th),s=Math.sin(car.th);return [dx*c+dy*s,-dx*s+dy*c];}
  function ir(tx,ty,vmax,wmax){var ang=wrap(Math.atan2(ty-car.y,tx-car.x)-car.th),v,w;
    if(Math.abs(ang)>1.22){v=0;w=(ang>0?1:-1)*170;}else{w=Math.max(-wmax,Math.min(wmax,260*ang));v=vmax*Math.cos(ang);v=Math.min(v,255-Math.abs(w));}
    return [v+w,v-w];}
  function clampF(p){return [Math.max(10,Math.min(W-10,p[0])),Math.max(10,Math.min(Hh-10,p[1]))];}
  function decide(){
    if(golT){mode='GOL';tgt=null;return [0,0];}
    var gx=W+4,gy=Math.max(M0+6,Math.min(M1-6,ball.y)),ux=gx-ball.x,uy=gy-ball.y,ul=Math.hypot(ux,uy)||1;ux/=ul;uy/=ul;
    var nx=-uy,ny=ux,rx=car.x-ball.x,ry=car.y-ball.y,along=rx*ux+ry*uy,lat=rx*nx+ry*ny,dcb=Math.hypot(rx,ry)||1;
    var ab=toCar(ball.x,ball.y);
    var enV=ab[0]>=FR-1&&ab[0]<=ARM+BR+2.5&&Math.abs(ab[1])<4.5;
    var hg=Math.abs(wrap(Math.atan2(gy-car.y,gx-car.x)-car.th));
    if(enV&&hg<2.6){mode='LLEVAR';tgt=[gx,gy];return ir(gx,gy,hg<0.6?255:170,140);}
    var phi=Math.acos(Math.max(-1,Math.min(1,(-rx*ux-ry*uy)/dcb))),cone=(mode==='EMBESTIR'?40:30)*Math.PI/180;
    if(phi<cone&&along<0){mode='EMBESTIR';tgt=[ball.x,ball.y];return ir(ball.x,ball.y,dcb<30?170:230,200);}
    var R=7.5+BR+6;
    if(along>-4&&Math.abs(lat)<R+3){if(mode!=='ATACAR (rodea)')side=lat>=0?1:-1;mode='ATACAR (rodea)';
      var ad=Math.abs(lat)<0.85*R?Math.max(along,8):-10,wp=[ball.x+nx*side*R+ux*ad,ball.y+ny*side*R+uy*ad];
      if(wp[1]<10||wp[1]>Hh-10)side=-side;
      tgt=clampF(wp);return ir(tgt[0],tgt[1],220,200);}
    var d=26+20*Math.min(1,phi/(Math.PI/2)),pt=clampF([ball.x-ux*d,ball.y-uy*d]);
    if(Math.hypot(car.x-pt[0],car.y-pt[1])<7||mode==='ATACAR (apunta)'&&Math.hypot(car.x-pt[0],car.y-pt[1])<12){mode='ATACAR (apunta)';tgt=[ball.x,ball.y];return ir(ball.x,ball.y,110,150);}
    mode='ATACAR';tgt=pt;return ir(pt[0],pt[1],255,200);}
  var RECTS=[[-9,FR,-7.5,7.5],[FR,ARM,4.6,6],[FR,ARM,-6,-4.6]];
  function physics(dt){
    now+=dt*1000;
    var c=decide(),step=5100*dt;izq+=Math.max(-step,Math.min(step,c[0]-izq));der+=Math.max(-step,Math.min(step,c[1]-der));
    var v=(izq+der)/2*0.27,w=(izq-der)/2*0.024;
    car.th=wrap(car.th+w*dt);car.x+=v*Math.cos(car.th)*dt;car.y+=v*Math.sin(car.th)*dt;
    car.x=Math.max(9,Math.min(W-9,car.x));car.y=Math.max(9,Math.min(Hh-9,car.y));
    if(drag)return;
    var cs=Math.cos(car.th),sn=Math.sin(car.th);
    RECTS.forEach(function(r){var ab=toCar(ball.x,ball.y),a=ab[0],b=ab[1],qa=Math.max(r[0],Math.min(r[1],a)),qb=Math.max(r[2],Math.min(r[3],b)),dd=Math.hypot(a-qa,b-qb);
      if(dd<BR){var na,nb;if(dd>1e-6){na=(a-qa)/dd;nb=(b-qb)/dd;}else{na=1;nb=0;}a=qa+na*BR;b=qb+nb*BR;
        ball.x=car.x+a*cs-b*sn;ball.y=car.y+a*sn+b*cs;var ix=na*cs-nb*sn,iy=na*sn+nb*cs,px=ball.x-car.x,py=ball.y-car.y;
        var vcx=v*cs-w*py,vcy=v*sn+w*px,rel=(vcx-ball.vx)*ix+(vcy-ball.vy)*iy;if(rel>0){ball.vx+=1.35*rel*ix;ball.vy+=1.35*rel*iy;}}});
    var f=Math.exp(-dt/1.1);ball.vx*=f;ball.vy*=f;ball.x+=ball.vx*dt;ball.y+=ball.vy*dt;
    var inM=ball.y>M0+1&&ball.y<M1-1;
    if(ball.y<BR){ball.y=BR;ball.vy=Math.abs(ball.vy)*.6;}if(ball.y>Hh-BR){ball.y=Hh-BR;ball.vy=-Math.abs(ball.vy)*.6;}
    if(ball.x<BR&&!inM){ball.x=BR;ball.vx=Math.abs(ball.vx)*.6;}
    if(ball.x>W-BR&&!inM){ball.x=W-BR;ball.vx=-Math.abs(ball.vx)*.6;}
    if(ball.x<-BR)placeBall(60,55);
    if(ball.x>W+BR&&!golT){golT=now;goals++;var t=(golT-tStart)/1000;$('simGolT').textContent='en '+t.toFixed(1)+' s';
      $('simGol').classList.add('on');$('simLast').textContent=t.toFixed(1)+' s';$('simGoals').textContent=goals;}
    if(golT&&now-golT>1700)randBall();
    if(!golT&&now-tStart>25000)randBall();}
  function resize(){var r=stage.getBoundingClientRect(),dpr=Math.min(window.devicePixelRatio||1,2);cv.width=Math.max(1,Math.round(r.width*dpr));cv.height=Math.max(1,Math.round(r.height*dpr));draw();}
  function draw(){if(!car)return;var s=cv.width/W;cx.setTransform(s,0,0,s,0,0);
    cx.fillStyle='#0f2414';cx.fillRect(0,0,W,Hh);
    cx.strokeStyle='rgba(255,255,255,.18)';cx.lineWidth=.5;cx.strokeRect(1,1,W-2,Hh-2);cx.beginPath();cx.moveTo(W/2,1);cx.lineTo(W/2,Hh-1);cx.stroke();cx.beginPath();cx.arc(W/2,Hh/2,15,0,7);cx.stroke();
    cx.lineWidth=1.2;cx.strokeStyle='#30d158';cx.strokeRect(W-10,M0,10,M1-M0);cx.strokeStyle='#64d2ff';cx.strokeRect(0,M0,10,M1-M0);
    cx.font='4px -apple-system,Segoe UI,sans-serif';cx.fillStyle='#30d158';cx.textAlign='right';cx.fillText('GOL RIVAL',W-12,M0-2);cx.fillStyle='#64d2ff';cx.textAlign='left';cx.fillText('MI GOL',12,M0-2);
    if(plan&&tgt){cx.setLineDash([2,2]);cx.strokeStyle='rgba(100,210,255,.8)';cx.lineWidth=.6;cx.beginPath();cx.moveTo(car.x,car.y);cx.lineTo(tgt[0],tgt[1]);cx.stroke();cx.setLineDash([]);
      cx.fillStyle='#0a84ff';cx.beginPath();cx.arc(tgt[0],tgt[1],1.6,0,7);cx.fill();}
    cx.save();cx.translate(car.x,car.y);cx.rotate(car.th);
    cx.fillStyle='rgba(0,0,0,.35)';cx.fillRect(-8.5,-7,18.5,15);
    cx.fillStyle='#1c1c1e';cx.fillRect(-5,-8.4,7,1.6);cx.fillRect(-5,6.8,7,1.6);
    cx.fillStyle='#ff3b30';cx.beginPath();if(cx.roundRect)cx.roundRect(-9,-7.5,18,15,3);else cx.rect(-9,-7.5,18,15);cx.fill();
    cx.fillStyle='#d70015';cx.fillRect(FR,4.6,ARM-FR,1.4);cx.fillRect(FR,-6,ARM-FR,1.4);
    cx.fillStyle='#fff';cx.fillRect(-3.5,-3.5,7,7);cx.fillStyle='#000';cx.fillRect(-2.6,-2.6,5.2,5.2);cx.fillStyle='#fff';cx.fillRect(-1.6,-1.6,1.3,1.3);cx.fillRect(.4,-.6,1.2,2.2);
    cx.strokeStyle='#30d158';cx.lineWidth=1;cx.beginPath();cx.moveTo(0,0);cx.lineTo(16,0);cx.moveTo(13.5,-2);cx.lineTo(16,0);cx.lineTo(13.5,2);cx.stroke();
    cx.restore();
    cx.fillStyle='#2e9e47';cx.beginPath();cx.arc(ball.x,ball.y,BR,0,7);cx.fill();cx.fillStyle='rgba(255,255,255,.25)';cx.beginPath();cx.arc(ball.x-1.2,ball.y-1.2,1.3,0,7);cx.fill();
    cx.strokeStyle='#ffd60a';cx.lineWidth=.6;cx.beginPath();cx.arc(ball.x,ball.y,BR+1.4,0,7);cx.stroke();
    cx.font='bold 4.2px ui-monospace,Consolas,monospace';cx.textAlign='left';cx.fillStyle='#ffd60a';cx.fillText(mode+'  izq='+Math.round(izq)+' der='+Math.round(der),4,7);}
  function ui(){if(mode!==lastMode){lastMode=mode;$('simMode').textContent=mode;$('simDesc').textContent=DESC[mode]||'';
      var k=ORD[mode];document.querySelectorAll('#simBar i').forEach(function(e,i){e.classList.toggle('on',i<=k);});}
    $('simIzq').textContent=Math.round(izq);$('simDer').textContent=Math.round(der);
    $('simTime').textContent=(((golT||now)-tStart)/1000).toFixed(1)+' s';}
  function loop(n){if(!vis){running=false;return;}var dt=Math.min((n-last)/1000,.05);last=n;if(slow)dt*=.35;
    for(var i=0;i<3;i++)physics(dt/3);draw();ui();requestAnimationFrame(loop);}
  function start(){if(running)return;running=true;last=performance.now();requestAnimationFrame(loop);}
  new IntersectionObserver(function(e){vis=e[0].isIntersecting;if(vis)start();}).observe(stage);
  function fp(e){var r=cv.getBoundingClientRect();return [(e.clientX-r.left)/r.width*W,(e.clientY-r.top)/r.height*Hh];}
  cv.addEventListener('pointerdown',function(e){if(golT)return;var p=fp(e);cv.setPointerCapture(e.pointerId);
    if(Math.hypot(p[0]-ball.x,p[1]-ball.y)>8){ball.x=Math.max(BR,Math.min(W-BR,p[0]));ball.y=Math.max(BR,Math.min(Hh-BR,p[1]));}
    drag=true;lastP=[p[0],p[1],performance.now()];ball.vx=ball.vy=0;tStart=now;});
  cv.addEventListener('pointermove',function(e){if(!drag)return;var p=fp(e),n=performance.now();ball.x=Math.max(BR,Math.min(W-BR,p[0]));ball.y=Math.max(BR,Math.min(Hh-BR,p[1]));
    var dt=Math.max((n-lastP[2])/1000,.008);ball.vx=(p[0]-lastP[0])/dt;ball.vy=(p[1]-lastP[1])/dt;lastP=[p[0],p[1],n];});
  function up(){if(!drag)return;drag=false;var sp=Math.hypot(ball.vx,ball.vy);if(sp>90){ball.vx*=90/sp;ball.vy*=90/sp;}if(performance.now()-lastP[2]>80){ball.vx=ball.vy=0;}tStart=now;}
  cv.addEventListener('pointerup',up);cv.addEventListener('pointercancel',up);
  $('simRand').onclick=function(){randBall();};
  $('simReset').onclick=function(){reset();$('simGoals').textContent='0';$('simLast').textContent='—';};
  $('simPlan').onclick=function(){plan=!plan;this.classList.toggle('on',plan);};
  $('simSlow').onclick=function(){slow=!slow;this.classList.toggle('on',slow);};
  reset();new ResizeObserver(resize).observe(stage);resize();ui();
  window.__carroSim={state:function(){return {goals:goals,mode:mode,ball:ball,car:car};}};
})();
</script>

<script type="importmap">{"imports":{"three":"https://cdn.jsdelivr.net/npm/three@0.170.0/build/three.module.js","three/addons/":"https://cdn.jsdelivr.net/npm/three@0.170.0/examples/jsm/"}}</script>
<script type="module">
const stage=document.getElementById('m3s');
if(stage){
const load=document.getElementById('m3l'),info=document.getElementById('m3i'),chips=document.getElementById('m3c'),dl=document.getElementById('m3dl'),rotB=document.getElementById('m3rot'),txt=document.getElementById('m3t');
const B='../../Archi/carro/';
const M=[['carroceria','Carrocería','193 x 111 x 131 mm','<b>La carrocería.</b> Cubre la electrónica y le da al carro su forma. Se imprimió en 3D, se lijó y se pintó a mano. El techo plano es donde va el marcador ArUco.','#e8261b',false],
 ['base','Base','130 x 150 x 4 mm','<b>La base.</b> Diseñada en SolidWorks: sostiene el ESP32, el driver, las pilas y los motores. Los recortes laterales dejan pasar las llantas.','#6b4bb8',true],
 ['empujador','Paleta del servo','86 x 35 x 6 mm','<b>La paleta.</b> Va montada en el servo SG90, al centro de la V. Cuando la pelota está encajada, gira 90° y patea.','#f2a7c3',true]];
M.forEach((m,i)=>{const b=document.createElement('button');b.className='chip'+(i===0?' on':'');b.textContent=m[1];b.dataset.i=i;chips.appendChild(b);});
txt.innerHTML=M[0][3];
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
  const scene=new THREE.Scene(), cam=new THREE.PerspectiveCamera(35,1,0.05,100);
  scene.add(new THREE.HemisphereLight(0xffffff,0x303038,1.6));
  const key=new THREE.DirectionalLight(0xffffff,2.6); key.position.set(3,5,4); key.castShadow=true; key.shadow.mapSize.set(1024,1024);
  Object.assign(key.shadow.camera,{left:-2,right:2,top:2,bottom:-2}); scene.add(key);
  const rim=new THREE.DirectionalLight(0xffb3a8,1.6); rim.position.set(-4,3,-4); scene.add(rim);
  const floor=new THREE.Mesh(new THREE.PlaneGeometry(8,8),new THREE.ShadowMaterial({opacity:.35})); floor.rotation.x=-Math.PI/2; floor.receiveShadow=true; scene.add(floor);
  const mat=new THREE.MeshStandardMaterial({color:0xe8261b,roughness:.5,metalness:.05,side:THREE.DoubleSide});
  const ctl=new OrbitControls(cam,r.domElement); ctl.enableDamping=true; ctl.autoRotate=!reduce; ctl.autoRotateSpeed=1.6; ctl.enablePan=false; ctl.minDistance=.8; ctl.maxDistance=9;
  const loader=new STLLoader(), cache={}; let mesh=null, home=null, req=0;
  function size(){const w=stage.clientWidth,h=stage.clientHeight;if(!w||!h)return;r.setSize(w,h,false);cam.aspect=w/h;cam.updateProjectionMatrix();}
  new ResizeObserver(size).observe(stage); size();
  function frame(g,rot){if(rot)g.rotateX(-Math.PI/2);g.computeBoundingBox();const b=g.boundingBox,s=new THREE.Vector3();b.getSize(s);const k=2/Math.max(s.x,s.y,s.z);
    g.translate(-(b.min.x+b.max.x)/2,-b.min.y,-(b.min.z+b.max.z)/2);g.scale(k,k,k);g.computeVertexNormals();g.computeBoundingBox();return g;}
  function place(g){const s=new THREE.Vector3();g.boundingBox.getSize(s);const t=new THREE.Vector3(0,s.y/2,0);
    const flat=s.y<Math.max(s.x,s.z)*.25;let p;
    if(flat){p=new THREE.Vector3(1.5,2.5,2.4);}else{const d=Math.max(s.y,s.x*.9,s.z*.9)*1.55+.5;p=new THREE.Vector3(d*.62,s.y*.55+d*.22,d);}
    home={p,t};cam.position.copy(p);ctl.target.copy(t);ctl.update();}
  async function show(i){
    const my=++req;
    chips.querySelectorAll('.chip').forEach((c,j)=>c.classList.toggle('on',j===i));
    const [id,name,dims,desc,col,rot]=M[i]; dl.href=B+id+'.stl'; dl.setAttribute('download',id+'.stl'); txt.innerHTML=desc;
    load.classList.remove('off'); load.textContent='Cargando '+name;
    try{ if(!cache[id]){const g=await loader.loadAsync(B+id+'.stl');cache[id]=frame(g,rot);} }
    catch(e){if(my===req)load.textContent='No se encontró el modelo de '+name;return;}
    if(my!==req)return;
    if(mesh) scene.remove(mesh);
    mat.color.set(col); document.querySelectorAll('#m3col button').forEach(b=>b.classList.toggle('on',b.dataset.c===col));
    mesh=new THREE.Mesh(cache[id],mat); mesh.castShadow=true; scene.add(mesh); place(cache[id]);
    info.textContent=name+' · '+dims+' · '+Math.round(cache[id].attributes.position.count/3).toLocaleString('es-MX')+' triángulos';
    load.classList.add('off');
  }
  chips.querySelectorAll('.chip').forEach(b=>b.onclick=()=>show(+b.dataset.i));
  rotB.textContent=ctl.autoRotate?'Pausar giro':'Girar';
  rotB.onclick=()=>{ctl.autoRotate=!ctl.autoRotate;rotB.textContent=ctl.autoRotate?'Pausar giro':'Girar';};
  document.getElementById('m3reset').onclick=()=>{if(home){cam.position.copy(home.p);ctl.target.copy(home.t);ctl.update();}};
  document.querySelectorAll('#m3col button').forEach(b=>b.onclick=()=>{document.querySelectorAll('#m3col button').forEach(x=>x.classList.remove('on'));b.classList.add('on');mat.color.set(b.dataset.c);});
  let vis=true; new IntersectionObserver(e=>{vis=e[0].isIntersecting;}).observe(stage);
  r.setAnimationLoop(()=>{if(!vis)return;ctl.update();r.render(scene,cam);});
  window.__carro3d={ready:()=>!!mesh,info:()=>info.textContent};
  show(0);
}
new IntersectionObserver((e,o)=>{if(e[0].isIntersecting){o.disconnect();start();}},{rootMargin:'400px'}).observe(stage);
}
</script>
