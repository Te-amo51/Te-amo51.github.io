<!DOCTYPE html>
<html lang="es">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>para ti</title>
<link rel="preconnect" href="https://fonts.googleapis.com">
<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
<link href="https://fonts.googleapis.com/css2?family=Press+Start+2P&family=Inter:wght@400;500;600;700&family=JetBrains+Mono:wght@400;500;700&display=swap" rel="stylesheet">
<style>
  :root{
    --void:#0a0714;
    --panel:#130e22;
    --panel2:#1c1430;
    --line:#f3eefc;
    --text:#f3eefc;
    --text-dim:#a99cc9;
    --soul:#ff2f5e;
    --gold:#e8b23d;
    --cyan:#4fd8d4;
    --rh:#d81e2c;
    --wf:#c98a4b;
    --font-pixel:'Press Start 2P', monospace;
    --font-body:'Inter', sans-serif;
    --font-mono:'JetBrains Mono', monospace;
  }
  *{ box-sizing:border-box; margin:0; padding:0; }
  html{ scroll-behavior:smooth; }
  body{ background:var(--void); color:var(--text); font-family:var(--font-body); line-height:1.6; overflow-x:hidden; padding-bottom:74px; }
  ::selection{ background:var(--soul); color:var(--void); }
  a{ color:inherit; }

  .stars{ position:fixed; inset:0; z-index:-2; background:var(--void); }
  .stars::before,.stars::after{
    content:''; position:absolute; inset:0;
    background-image:
      radial-gradient(1.5px 1.5px at 20px 30px, rgba(255,255,255,.5), transparent),
      radial-gradient(1.5px 1.5px at 130px 90px, rgba(255,255,255,.35), transparent),
      radial-gradient(1px 1px at 210px 40px, rgba(255,255,255,.4), transparent),
      radial-gradient(1.5px 1.5px at 300px 150px, rgba(255,255,255,.3), transparent),
      radial-gradient(1px 1px at 60px 170px, rgba(255,255,255,.45), transparent),
      radial-gradient(1px 1px at 400px 60px, rgba(255,255,255,.3), transparent);
    background-size:420px 220px; animation:drift 90s linear infinite; opacity:.55;
  }
  .stars::after{ background-size:600px 320px; animation-duration:140s; animation-direction:reverse; opacity:.3; }
  @keyframes drift{ from{ background-position:0 0; } to{ background-position:-1000px 600px; } }

  .scanlines{ position:fixed; inset:0; z-index:5; pointer-events:none;
    background:repeating-linear-gradient(to bottom, rgba(0,0,0,0) 0px, rgba(0,0,0,0) 2px, rgba(0,0,0,.05) 3px); opacity:.5; }

  .roamers{ position:fixed; inset:0; z-index:1; pointer-events:none; overflow:hidden; }
  .roamer{ position:absolute; width:64px; height:64px; border-radius:12px; overflow:hidden; opacity:.85; }
  .roamer img{ width:100%; height:100%; object-fit:cover; display:block; }
  .roamer.empty{ border:1.5px dashed rgba(243,238,252,.25); }
  .r1{ top:8%; left:6%; animation:float1 22s ease-in-out infinite; }
  .r2{ top:22%; right:8%; animation:float2 26s ease-in-out infinite; }
  .r3{ top:60%; left:4%; animation:float3 19s ease-in-out infinite; }
  .r4{ top:75%; right:10%; animation:float1 24s ease-in-out infinite reverse; }
  .r5{ top:40%; left:50%; animation:float2 30s ease-in-out infinite; }
  @keyframes float1{ 0%,100%{ transform:translate(0,0) rotate(0deg); } 50%{ transform:translate(30px,40px) rotate(6deg); } }
  @keyframes float2{ 0%,100%{ transform:translate(0,0) rotate(0deg); } 50%{ transform:translate(-35px,25px) rotate(-5deg); } }
  @keyframes float3{ 0%,100%{ transform:translate(0,0) rotate(0deg); } 50%{ transform:translate(25px,-30px) rotate(4deg); } }

  section{ position:relative; z-index:2; padding:5rem 1.5rem; max-width:960px; margin:0 auto; }

  .box{ background:var(--panel); border:3px solid var(--line); border-radius:2px; padding:1.5rem 1.75rem; position:relative; }
  .box::after{ content:''; position:absolute; inset:5px; border:1px solid rgba(243,238,252,.15); pointer-events:none; }

  .eyebrow{ font-family:var(--font-mono); font-size:.72rem; letter-spacing:.14em; text-transform:uppercase; color:var(--text-dim); display:flex; align-items:center; gap:.6rem; margin-bottom:.9rem; }
  .eyebrow::before{ content:'♥'; color:var(--soul); }

  h1,h2,h3{ font-weight:600; }
  .pixel{ font-family:var(--font-pixel); line-height:1.9; }

  .hero{ min-height:100svh; display:flex; flex-direction:column; align-items:center; justify-content:center; text-align:center; gap:2rem; padding:2rem 1.5rem; }
  .soul{ width:34px; height:34px; animation:pulse 1.8s ease-in-out infinite; filter:drop-shadow(0 0 10px rgba(255,47,94,.65)); }
  @keyframes pulse{ 0%,100%{ transform:scale(1); } 50%{ transform:scale(1.18); } }
  .hero-title{ font-family:var(--font-pixel); font-size:clamp(1.05rem,3.2vw,1.7rem); line-height:2.1; max-width:20ch; }
  .hero-sub{ font-family:var(--font-mono); font-size:.9rem; color:var(--text-dim); max-width:42ch; }
  .badges{ display:flex; gap:.6rem; flex-wrap:wrap; justify-content:center; }
  .badge{ font-family:var(--font-mono); font-size:.68rem; padding:.35rem .7rem; border-radius:20px; border:1px solid var(--accent); color:var(--accent); }
  .scroll-cue{ font-family:var(--font-mono); font-size:.75rem; color:var(--text-dim); display:flex; flex-direction:column; align-items:center; gap:.4rem; animation:bob 2s ease-in-out infinite; }
  @keyframes bob{ 0%,100%{ transform:translateY(0); } 50%{ transform:translateY(6px); } }

  .section-head{ text-align:center; margin-bottom:2.2rem; }
  .section-title{ font-family:var(--font-pixel); font-size:clamp(.95rem,2.4vw,1.2rem); line-height:1.8; margin-bottom:.6rem; }
  .section-desc{ color:var(--text-dim); max-width:56ch; margin:0 auto; }

  .gif-row{ display:grid; grid-template-columns:repeat(auto-fit,minmax(140px,1fr)); gap:1rem; margin:1.8rem 0; }
  .gif-slot{ aspect-ratio:1/1; border-radius:10px; overflow:hidden; background:rgba(255,255,255,.02); }
  .gif-slot.empty{ border:2px dashed var(--accent, var(--text-dim)); }
  .gif-slot img{ width:100%; height:100%; object-fit:cover; display:block; }

  .roster{ display:grid; grid-template-columns:repeat(auto-fit,minmax(200px,1fr)); gap:1rem; }
  .card{ perspective:1200px; height:220px; }
  .card-inner{ position:relative; width:100%; height:100%; transform-style:preserve-3d; transition:transform .5s cubic-bezier(.4,.2,.2,1); cursor:pointer; }
  .card.flipped .card-inner{ transform:rotateY(180deg); }
  .face{ position:absolute; inset:0; backface-visibility:hidden; border:2px solid var(--line); border-radius:2px; background:var(--panel); padding:1rem; display:flex; flex-direction:column; }
  .face.back{ transform:rotateY(180deg); background:var(--panel2); }
  .glyph{ width:44px; height:44px; margin-bottom:.6rem; }
  .name{ font-weight:600; font-size:1rem; }
  .role{ font-family:var(--font-mono); font-size:.68rem; color:var(--accent); margin-top:.2rem; letter-spacing:.05em; text-transform:uppercase; }
  .desc{ font-size:.82rem; color:var(--text-dim); margin-top:.6rem; }
  .flip-hint{ margin-top:auto; font-family:var(--font-mono); font-size:.65rem; color:var(--text-dim); opacity:.7; }
  .stat-row{ display:flex; justify-content:space-between; font-family:var(--font-mono); font-size:.75rem; color:var(--text-dim); margin-bottom:.35rem; }
  .stat-row b{ color:var(--text); }
  .quote{ margin-top:.7rem; font-size:.82rem; font-style:italic; }

  .mercy{ text-align:center; }
  .mercy-btn{ font-family:var(--font-pixel); font-size:.8rem; background:var(--soul); color:var(--void); border:none; padding:.9rem 1.4rem; border-radius:2px; cursor:pointer; box-shadow:0 0 0 3px var(--line); margin:1rem auto; display:inline-block; transition:transform .15s ease; }
  .mercy-btn:hover{ transform:scale(1.04); }
  .mercy-message{ max-width:60ch; margin:1.6rem auto 0; text-align:left; max-height:0; overflow:hidden; opacity:0; transition:max-height .5s ease, opacity .6s ease; }
  .mercy-message.shown{ max-height:600px; opacity:1; }
  .mercy-message p[contenteditable]{ outline:none; border-bottom:1px dashed rgba(243,238,252,.3); padding-bottom:.3rem; }
  .mercy-message p[contenteditable]:focus{ border-color:var(--soul); }
  .edit-hint{ font-family:var(--font-mono); font-size:.68rem; color:var(--text-dim); margin-top:1rem; }

  footer{ text-align:center; padding:3rem 1.5rem 1rem; color:var(--text-dim); font-family:var(--font-mono); font-size:.72rem; }

  .navbox{ position:fixed; bottom:0; left:0; right:0; z-index:40; display:flex; border-top:3px solid var(--line); background:var(--panel); }
  .navbox a{ flex:1; text-align:center; padding:.85rem .3rem; font-family:var(--font-pixel); font-size:.55rem; color:var(--text); text-decoration:none; border-right:1px solid rgba(243,238,252,.2); transition:background .15s ease; }
  .navbox a:last-child{ border-right:none; }
  .navbox a:hover,.navbox a:focus-visible{ background:var(--panel2); color:var(--soul); }

  .zone-red{ background:linear-gradient(180deg, rgba(216,30,44,.06), transparent 60%); }
  .zone-wf{ background:linear-gradient(180deg, rgba(201,138,75,.06), transparent 60%); }

  @media (max-width:560px){
    section{ padding:3.5rem 1.1rem; }
    .navbox a{ font-size:.46rem; padding:.75rem .15rem; }
    .roamer{ display:none; }
  }
</style>
</head>
<body>

<div class="stars"></div>
<div class="scanlines"></div>
<div class="roamers">
  <div class="roamer r1"><img src="Cat Spiderman GIF by Respective.gif" onerror="this.style.display='none'; this.parentElement.classList.add('empty')"></div>
  <div class="roamer r2"><img src="Deltarune Gaster GIF.gif" onerror="this.style.display='none'; this.parentElement.classList.add('empty')"></div>
  <div class="roamer r3"><img src="lorenzo-waterman-pumpkin-rabbit.gif" onerror="this.style.display='none'; this.parentElement.classList.add('empty')"></div>
  <div class="roamer r4"><img src="Zoom In Close Up GIF by Xbox.gif" onerror="this.style.display='none'; this.parentElement.classList.add('empty')"></div>
</div>

<section class="hero" id="inicio">
  <svg class="soul" viewBox="0 0 24 24" fill="none">
    <path d="M12 21s-7.5-4.6-10-9.3C.4 8.1 2.2 4 6.2 4c2.3 0 3.9 1.5 5.8 4 1.9-2.5 3.5-4 5.8-4 4 0 5.8 4.1 4.2 7.7C19.5 16.4 12 21 12 21z" fill="#ff2f5e"/>
  </svg>
  <p class="hero-title pixel">Una página hecha<br>con todo lo que te gusta</p>
  <p class="hero-sub">Un pequeño rincón para que explores y sepas cuánto me fijo en las cosas que amas aunque sea poquito</p>
  <div class="badges">
    <span class="badge" style="--accent:var(--soul)">deltarune</span>
    <span class="badge" style="--accent:var(--rh)">red hood / dc</span>
    <span class="badge" style="--accent:var(--wf)">Rachel & Lorenzo </span>
  </div>
  <a class="scroll-cue" href="#deltarune"><span>desplázate</span><span>▼</span></a>
</section>

<section id="deltarune">
  <div class="section-head">
    <p class="section-title pixel">deltarune</p>
    <p class="section-desc">Un mundo donde nos veo reflejados ya que nuestras acciones tienen consecuencias.</p>
  </div>
  <div class="roster" id="roster"></div>
  <div class="gif-row" style="--accent:var(--soul)">
    <div class="gif-slot"><img src="Deltarune Tobyfox GIF.gif" onerror="this.style.display='none'; this.parentElement.classList.add('empty')"></div>
    <div class="gif-slot"><img src="Deltarune Wtf GIF.gif" onerror="this.style.display='none'; this.parentElement.classList.add('empty')"></div>
    <div class="gif-slot"><img src="Kris Deltarune GIF.gif" onerror="this.style.display='none'; this.parentElement.classList.add('empty')"></div>
  </div>
</section>

<section id="redhood" class="zone-red">
  <div class="section-head">
    <p class="section-title pixel" style="color:var(--rh)">Red hood</p>
    <p class="section-desc">El nigga que volvió de la muerte.</p>
  </div>
  <div class="roster">
    <div class="card">
      <div class="card-inner">
        <div class="face front" style="--accent:var(--rh)">
          <svg class="glyph" viewBox="0 0 52 52"><path d="M14 22c0-10 8-16 12-16s12 6 12 16v10c0 8-6 14-12 14s-12-6-12-14z" fill="#d81e2c"/><ellipse cx="20" cy="26" rx="3" ry="4" fill="#0a0714"/><ellipse cx="32" cy="26" rx="3" ry="4" fill="#0a0714"/></svg>
          <p class="name">Red Hood</p>
          <p class="role" style="color:var(--rh)">Justicia sin filtro</p>
          <p class="desc">Fue el segundo en usar el nombre de Robin. Volvió distinto: más duro, me recuerda a ti por tu disposición de volver a intentarlo y cada vez mejor.</p>
        </div>
        <div class="face back" style="--accent:var(--rh)">
          <p class="name">Red Hood</p>
          <div style="margin-top:.7rem;">
            <div class="stat-row"><span>ciudad</span><b>Gotham</b></div>
            <div class="stat-row"><span>estilo</span><b>directo, sin rodeos</b></div>
          </div>
          <p class="quote" style="color:var(--rh)">"No todos merecen una segunda oportunidad, pero yo la tomé de todos modos."</p>
          <p class="flip-hint">toca para regresar ◂</p>
        </div>
      </div>
    </div>
    <div class="card">
      <div class="card-inner">
        <div class="face front" style="--accent:var(--rh)">
          <svg class="glyph" viewBox="0 0 52 52"><path d="M26 4c-14 4-18 14-18 24 0 12 8 20 18 20s18-8 18-20c0-10-4-20-18-24z" fill="#111014" stroke="#d81e2c" stroke-width="2"/><path d="M18 26c3-3 13-3 16 0" stroke="#d81e2c" stroke-width="2" fill="none"/></svg>
          <p class="name">Batman</p>
          <p class="role" style="color:var(--rh)">el vigilante</p>
          <p class="desc">Protege la ciudad como puede así como tu nos proteges a nosotros.</p>
        </div>
        <div class="face back" style="--accent:var(--rh)">
          <p class="name">Batman</p>
          <div style="margin-top:.7rem;">
            <div class="stat-row"><span>regla de oro</span><b>nunca matar</b></div>
            <div class="stat-row"><span>punto débil</span><b>su propia familia</b></div>
          </div>
          <p class="quote" style="color:var(--rh)">"Me recuerda a ti porque eres determinada y a pesar de todo sigues adelante con la frente en alto."</p>
          <p class="flip-hint">toca para regresar ◂</p>
        </div>
      </div>
    </div>
  </div>
  <div class="gif-row" style="--accent:var(--rh)">
    <div class="gif-slot"><img src="14239.gif" onerror="this.style.display='none'; this.parentElement.classList.add('empty')"></div>
    <div class="gif-slot"><img src="dc-comics-dc-logo.gif" onerror="this.style.display='none'; this.parentElement.classList.add('empty')"></div>
    <div class="gif-slot"><img src="dgn52sa-6ac43836-d5f7-463e-abfb-0d9c5d5253ef.gif" onerror="this.style.display='none'; this.parentElement.classList.add('empty')"></div>
  </div>
</section>

<section id="waterman" class="zone-wf">
  <div class="section-head">
    <p class="section-title pixel" style="color:var(--wf)">The walten files:<br>Los Waterman</p>
    <p class="section-desc">Lorenzo y Rachel Waterman: el matrimonio más aterrador (y de alguna forma, como nosotros) .</p>
  </div>
  <div class="box" style="border-color:var(--wf);">
    <p class="eyebrow" style="--accent:var(--wf)">ship favorito</p>
    <p style="margin-bottom:.8rem;">Son dueños de la casa más temida del pueblo, y encontraron el uno en el otro a su combinación perfecta: igual de retorcidos, igual de leales. Me recuerda a nosotros, porque a pesar de nuestros defectos, gustos y disgustos nos amamos.</p>
    <p style="color:var(--text-dim); font-size:.88rem;">Me encanta esta pareja, just like us.</p>
  </div>
  <div class="gif-row" style="--accent:var(--wf); margin-top:1.6rem;">
    <div class="gif-slot"><img src="lorenzo-waterman-pumpkin-rabbit (1).gif" onerror="this.style.display='none'; this.parentElement.classList.add('empty')"></div>
    <div class="gif-slot"><img src="pumpkin-rabbit-witch-sheep.gif" onerror="this.style.display='none'; this.parentElement.classList.add('empty')"></div>
    <div class="gif-slot"><img src="12075524_e5447.gif" onerror="this.style.display='none'; this.parentElement.classList.add('empty')"></div>
  </div>
</section>

<section id="Para-ti">
  <div class="mercy">
    <p class="section-title pixel">Y ahora,<br>algo para ti mon cher</p>
    <p class="section-desc">Toca el corazón.</p>
    <button class="mercy-btn" id="mercyBtn" type="button">Abrir mensaje click buscar</button>
    <div class="mercy-message" id="mercyMessage">
      <div class="box">
        <p class="eyebrow">Para Natalia</p>
        <p contenteditable="true">Representas muchas cosas para mí, hice esta página para expresar lo mucho que te amo y aprecio, el miedo que me da perderte y lo especial que eres para mí, porque para mí la relación es un baile sin descanso, bajo la luna y las nubes poco visibles de la noche, con altibajos pero también, con amor, representas para mí lo mucho que para Ralsei reprenstan todos los del equipo, representas para mí lo que para redhood represento su reconciliación con Batman (ya que según leí representa un antes y después.) y representas para mí lo que para la pareja Waterman representa llevar a cabo un asesinato juntos (supongo q lo gozan).</p>
        <p style="margin-top:1rem; color:var(--text-dim); font-size:.85rem;" contenteditable="true">— Con cariño, Yerik</p>
      </div>
      <p class="edit-hint">Psssst: Te amo.</p>
    </div>
  </div>
</section>

<footer>
  Hecho con cariño... ¡Y SUEÑO PQ SON LAS 3:00 A.M.!
</footer>

<nav class="navbox">
  <a href="#inicio">INICIO</a>
  <a href="#deltarune">DELTARUNE</a>
  <a href="#redhood">RED HOOD</a>
  <a href="#waterman">WATERMAN</a>
  <a href="#para-ti">PARA TI</a>
</nav>

<script>
  const chars = [
    { name:'Ralsei', role:'príncipe del mundo oscuro', accent:'#4fd8d4',
      desc:'Anima al equipo sin descanso y me recuerda a ti animandome a cumplirlo todo.',
      lv:'1', item:'bufanda tejida', quote:'"¡Eres igual de dulce que sus pays en el juego (o eso supongo jamás los he probado)!"',
      glyph:`<path d="M26 6 L44 40 Q26 30 8 40 Z" fill="#4fd8d4"/><circle cx="26" cy="28" r="4" fill="#0a0714"/>` },
    { name:'Susie', role:'Compañera del equipo', accent:'#ff2f5e',
      desc:'Grande, intimidante, con fama de problemática. Bajo esa fachada, es leal just like you!!!!.',
      lv:'6', item:'hacha de entrenamiento', quote:'"Nada me recuerda más que tratas de ser ruda pero leal (good girl igual)."',
      glyph:`<polygon points="26,6 42,44 10,44" fill="#ff2f5e"/><circle cx="20" cy="34" r="2.5" fill="#0a0714"/><circle cx="32" cy="34" r="2.5" fill="#0a0714"/>` },
    { name:'Kris', role:'protagonista silencioso como tu sin buscar problemas en tu día a día', accent:'#a99cc9',
      desc:'Con liderazgo y las agallas de tomarlo todo, como tu tomando las riendas de asuntos dificiles.',
      lv:'??', item:'cuchara vieja', quote:'"..."',
      glyph:`<circle cx="26" cy="18" r="9" fill="#a99cc9"/><rect x="14" y="30" width="24" height="18" rx="3" fill="#a99cc9"/>` },
    { name:'Lancer', role:'El carnal chicken nugget man', accent:'#7f9bff',
      desc:'Nada q decir, simplemente... IGUAL D FUNNY Q TU.',
      lv:'2', item:'lanza de juguete', quote:'"Casi le pongo cancer en el nombre"',
      glyph:`<rect x="18" y="6" width="16" height="36" rx="4" fill="#0a0714" stroke="#7f9bff" stroke-width="3"/><circle cx="26" cy="16" r="3" fill="#7f9bff"/>` }
  ];
  const roster = document.getElementById('roster');
  chars.forEach(c => {
    const card = document.createElement('div');
    card.className = 'card';
    card.innerHTML = `
      <div class="card-inner">
        <div class="face front" style="--accent:${c.accent}">
          <svg class="glyph" viewBox="0 0 52 52">${c.glyph}</svg>
          <p class="name">${c.name}</p>
          <p class="role" style="color:${c.accent}">${c.role}</p>
          <p class="desc">${c.desc}</p>
          <p class="flip-hint">toca para ver más ▸</p>
        </div>
        <div class="face back" style="--accent:${c.accent}">
          <p class="name">${c.name}</p>
          <div style="margin-top:.7rem;">
            <div class="stat-row"><span>LV</span><b>${c.lv}</b></div>
            <div class="stat-row"><span>objeto</span><b>${c.item}</b></div>
          </div>
          <p class="quote" style="color:${c.accent}">${c.quote}</p>
          <p class="flip-hint">toca para regresar ◂</p>
        </div>
      </div>`;
    card.addEventListener('click', () => card.classList.toggle('flipped'));
    roster.appendChild(card);
  });

  const mercyBtn = document.getElementById('mercyBtn');
  const mercyMsg = document.getElementById('mercyMessage');
  mercyBtn.addEventListener('click', () => {
    mercyMsg.classList.toggle('shown');
    mercyBtn.textContent = mercyMsg.classList.contains('shown') ? 'Ocultar mensaje' : 'Abrir mensaje';
    if(mercyMsg.classList.contains('shown')){ mercyMsg.scrollIntoView({behavior:'smooth', block:'center'}); }
  });
</script>

</body>
</html>
