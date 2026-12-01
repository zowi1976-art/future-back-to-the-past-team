<!DOCTYPE html>
<html lang="es"><head><meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1, viewport-fit=cover">
<title>FUTURE BACK TO THE PAST · INNOVATION: THE WAY BACK</title>
<link rel="preconnect" href="https://fonts.googleapis.com"><link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
<link href="https://fonts.googleapis.com/css2?family=Orbitron:wght@600;800&family=Inter:wght@400;600&family=JetBrains+Mono:wght@400;600&family=Special+Elite&family=Press+Start+2P&display=swap" rel="stylesheet">
<style>
:root{--bg:#05030f;--fg:#e8e6ff;--a1:#00e5ff;--a2:#ff2bd6;--card:rgba(255,255,255,.06);--line:rgba(255,255,255,.18);--muted:#b5b2d6;--grain:0;--glitch:0;
--disp:'Orbitron','Trebuchet MS',sans-serif;--body:'Inter',system-ui,sans-serif;--mono:'JetBrains Mono',ui-monospace,Menlo,monospace;--retro:'Special Elite','Courier New',monospace;
box-sizing:border-box;padding-top:env(safe-area-inset-top,0px);padding-bottom:env(safe-area-inset-bottom,0px)}
html{scroll-behavior:smooth;scroll-padding-top:env(safe-area-inset-top,0px)}
*,*::before,*::after{box-sizing:inherit}
body{margin:0;background:var(--bg);color:var(--fg);font:400 1.05rem/1.65 var(--body);overflow-x:hidden}
body::after{content:"";position:fixed;inset:0;pointer-events:none;opacity:calc(var(--grain)*.22);z-index:60;background:repeating-radial-gradient(circle at 17% 23%,#fff 0 .4px,transparent .5px 3px);mix-blend-mode:overlay}
body::before{content:"";position:fixed;inset:0;pointer-events:none;z-index:0;background:linear-gradient(var(--line) 1px,transparent 1px) 0 0/100% 48px,linear-gradient(90deg,var(--line) 1px,transparent 1px) 0 0/48px 100%;opacity:calc(.28 - var(--grain)*.22);mask-image:linear-gradient(transparent,#000 60%,transparent)}
main,header{position:relative;z-index:1}
section{min-height:80vh;padding:clamp(4rem,9vw,8rem) clamp(1.2rem,6vw,6rem);max-width:1180px;margin:auto}
h1,h2,h3{font-family:var(--disp);line-height:1.1;margin:.2em 0 .5em}
h2{font-size:clamp(1.6rem,4vw,2.9rem)}
h3{font-size:1.1rem}
.tag{font:600 .8rem var(--mono);color:var(--a1);letter-spacing:.06em}
p{max-width:68ch}
a{color:var(--a1)}
.card{background:var(--card);border:1px solid var(--line);border-radius:4px 18px 4px 18px;padding:1.2rem 1.3rem;backdrop-filter:blur(6px)}
.grid{display:grid;gap:1rem;grid-template-columns:repeat(auto-fit,minmax(250px,1fr));margin:1.5rem 0}
button,.btn{font:600 .95rem var(--mono);color:var(--fg);background:transparent;border:1px solid var(--a1);padding:.7rem 1.2rem;border-radius:2px 14px 2px 14px;cursor:pointer;text-decoration:none;display:inline-block;transition:background .2s,box-shadow .2s}
button:hover,.btn:hover{background:color-mix(in srgb,var(--a1) 22%,transparent);box-shadow:0 0 18px var(--a1)}
:focus-visible{outline:3px solid var(--a2);outline-offset:3px}
.q{font:600 clamp(1.15rem,2.4vw,1.7rem)/1.4 var(--disp);border-left:4px solid var(--a2);padding-left:1rem;max-width:30em}
.hero{min-height:100vh;display:flex;flex-direction:column;justify-content:center;text-align:center;align-items:center;max-width:none}
.hero h1{font-size:clamp(2.2rem,8vw,6rem);font-weight:800;background:linear-gradient(90deg,var(--a1),var(--a2));-webkit-background-clip:text;background-clip:text;color:transparent;filter:drop-shadow(0 0 16px color-mix(in srgb,var(--a2) 55%,transparent))}
.hero h1 small{display:block;font-size:.55em;font-style:italic}
.hero h2{font-size:clamp(1rem,2.6vw,1.6rem);letter-spacing:.08em}
.disc{width:110px;height:110px;border-radius:50%;margin:1rem auto;background:conic-gradient(from 0,var(--a1),var(--a2),var(--a1),var(--a2),var(--a1));position:relative;animation:spin 6s linear infinite;transition:border-radius 1.2s,width 1.2s,height 1.2s,animation-duration 1s}
.disc::after{content:"";position:absolute;inset:38%;border-radius:50%;background:var(--bg)}
.disc.screen{border-radius:8px;width:170px;height:100px;animation:none;background:linear-gradient(135deg,var(--a1),var(--a2))}
.disc.screen::after{inset:30% 38%;border-radius:0;clip-path:polygon(0 0,100% 50%,0 100%)}
@keyframes spin{to{transform:rotate(360deg)}}
.scroll{margin-top:2rem;font:.8rem var(--mono);animation:bob 2s ease-in-out infinite}
@keyframes bob{50%{transform:translateY(8px)}}
.meta{font:.85rem var(--mono);color:var(--muted)}
/* nav */
#bar{position:fixed;top:0;left:0;height:3px;background:linear-gradient(90deg,var(--a1),var(--a2));z-index:80;width:0}
nav{position:fixed;right:.6rem;top:50%;transform:translateY(-50%);z-index:70;display:flex;flex-direction:column;gap:.55rem}
nav a{display:flex;align-items:center;justify-content:flex-end;gap:.5rem;text-decoration:none;font:.72rem var(--mono);color:var(--fg)}
nav a span{opacity:0;transition:opacity .2s;background:var(--bg);padding:.1rem .4rem;border:1px solid var(--line)}
nav a:hover span,nav a:focus span{opacity:1}
nav a i{width:11px;height:11px;border-radius:50%;border:2px solid var(--a1);background:transparent}
nav a.on i{background:var(--a2);border-color:var(--a2);box-shadow:0 0 10px var(--a2)}
#snd{position:fixed;left:.7rem;bottom:.7rem;z-index:80;display:flex;gap:.6rem;align-items:center;padding:.4rem .7rem;background:var(--bg);border:1px solid var(--line);border-radius:20px;font:.75rem var(--mono)}
#snd button{padding:.3rem .7rem;font-size:.75rem}
#snd input{width:80px;accent-color:var(--a2)}
/* timeline */
.tl{display:flex;gap:.4rem;flex-wrap:wrap;margin:1rem 0}
.tl button{flex:1 1 130px;border-radius:2px}
.tl button[aria-selected=true]{background:var(--a2);color:#fff;border-color:var(--a2)}
#tlbox{min-height:7.5rem}
/* comparator */
.cmp{display:grid;grid-template-columns:1fr 1fr;gap:1rem}
.cmp .card{transition:opacity .3s,transform .3s}
.cmp.show-t .d,.cmp.show-d .t{opacity:.25;transform:scale(.97)}
@media(max-width:640px){.cmp{grid-template-columns:1fr}}
.glitch.on{animation:gl .5s steps(2) infinite;text-shadow:2px 0 var(--a1),-2px 0 var(--a2)}
@keyframes gl{25%{transform:translate(2px,-1px)}50%{transform:translate(-2px,1px)}75%{transform:translate(1px,1px)}}
/* chart */
.chart{margin:1.5rem 0}
.chart .row{display:grid;grid-template-columns:minmax(110px,32%) 1fr 3.5rem;gap:.6rem;align-items:center;margin:.45rem 0;font-size:.9rem}
.chart .tr{background:var(--line);height:20px;border-radius:2px}
.chart .fl{height:100%;border-radius:2px;background:linear-gradient(90deg,var(--a1),var(--a2));width:0;transition:width 1.2s cubic-bezier(.2,.8,.2,1)}
.chart .row:hover .fl,.chart .row:focus .fl{filter:brightness(1.4)}
.src{font:.78rem/1.5 var(--mono);color:var(--muted);margin-top:.6rem}
.badge{display:inline-block;font:600 .7rem var(--mono);padding:.1rem .5rem;border-radius:20px;border:1px solid currentColor}
.mx{color:#5cf29b}.int{color:#ffd24d}.no{color:#ff7a7a}
#tip{position:fixed;z-index:90;background:#000;color:#fff;padding:.4rem .7rem;font:.78rem var(--mono);border:1px solid var(--a1);pointer-events:none;display:none;max-width:260px}
.kpi{font:800 2.4rem var(--disp);color:var(--a1)}
details{border-top:1px solid var(--line);padding:.6rem 0}summary{cursor:pointer;font-weight:600}
.closing{font:clamp(1.4rem,3.4vw,2.4rem)/1.3 var(--retro);color:var(--a1);margin-top:3rem}
ol.refs{padding-left:1.2rem;font-size:.92rem}ol.refs li{margin:.7rem 0}
.rv{opacity:0;transform:translateY(18px);transition:.7s}.rv.in{opacity:1;transform:none}
@media(prefers-reduced-motion:reduce){*{animation:none!important;transition:none!important}.rv{opacity:1;transform:none}html{scroll-behavior:auto}}
@media(max-width:700px){nav{display:none}body{font-size:1rem}}
:root{--pix:'Press Start 2P','Courier New',monospace}
.hud{position:fixed;top:.6rem;left:50%;transform:translateX(-50%);z-index:75;display:flex;gap:.9rem;align-items:center;padding:.45rem .9rem;background:color-mix(in srgb,var(--bg) 85%,transparent);border:2px solid var(--a1);box-shadow:4px 4px 0 var(--a2);font:.55rem var(--pix);white-space:nowrap}
#hl{color:var(--a2)}.xp{width:110px;height:10px;border:2px solid var(--fg)}.xp i{display:block;height:100%;width:0;background:repeating-linear-gradient(90deg,var(--a1) 0 6px,var(--a2) 6px 8px)}
.lvl{display:inline-flex;gap:.6rem;align-items:center;font:.7rem var(--pix);color:var(--a2);border:2px solid var(--a2);padding:.5rem .8rem;margin-bottom:.8rem;box-shadow:3px 3px 0 var(--a1)}
#toast{position:fixed;top:3.6rem;left:50%;transform:translate(-50%,-150%);z-index:85;font:.65rem var(--pix);background:var(--a2);color:#fff;padding:.7rem 1rem;border:2px solid #fff;box-shadow:4px 4px 0 #000;opacity:0;max-width:92vw}
#toast.show{animation:toast 2.8s steps(12) forwards}
@keyframes toast{0%{transform:translate(-50%,-150%);opacity:1}12%,80%{transform:translate(-50%,0);opacity:1}100%{transform:translate(-50%,-150%);opacity:0}}
#crt{position:fixed;inset:0;pointer-events:none;z-index:65;background:repeating-linear-gradient(transparent 0 2px,rgba(0,0,0,.18) 2px 3px);opacity:.5}
#cv{position:fixed;inset:0;z-index:0;pointer-events:none;opacity:.6}
.sp{image-rendering:pixelated;filter:drop-shadow(0 0 6px currentColor)}
.hero{position:relative}.sprites{position:absolute;inset:0;pointer-events:none}.sprites span{position:absolute;animation:flt 4s ease-in-out infinite}
@keyframes flt{50%{transform:translateY(-14px)}}
.card{box-shadow:5px 5px 0 color-mix(in srgb,var(--a1) 45%,transparent)}
.card:hover{transform:translate(-2px,-2px);box-shadow:7px 7px 0 var(--a2)}
button,.btn{box-shadow:4px 4px 0 var(--a2)}button:active,.btn:active{transform:translate(3px,3px);box-shadow:1px 1px 0 var(--a2)}
h2{text-shadow:3px 3px 0 color-mix(in srgb,var(--a2) 60%,transparent)}
.hero .btn{font-family:var(--pix);font-size:.8rem;padding:1rem 1.4rem;animation:bl 1.2s steps(2) infinite}
@keyframes bl{50%{box-shadow:4px 4px 0 var(--a1),0 0 22px var(--a2)}}
.chart .tr{border:2px solid var(--fg);height:22px;background:transparent}.chart .fl{background:repeating-linear-gradient(90deg,var(--a1) 0 10px,var(--a2) 10px 14px)}
@media(max-width:700px){.hud{gap:.5rem;font-size:.42rem;padding:.4rem .5rem}.xp{width:44px}}
</style></head>
<body>
<canvas id="cv" aria-hidden="true"></canvas><div id="crt" aria-hidden="true"></div>
<div class="hud" aria-hidden="true"><span id="hl">♥♥♥</span><span id="hs">ETAPA 1/5</span><div class="xp"><i id="xp"></i></div><span id="hd">DATOS 00</span></div><div id="toast" role="status"></div>
<div id="bar"></div><div id="tip" role="tooltip"></div>
<nav aria-label="Capítulos" id="nav"></nav>
<div id="snd"><span id="sst">Sonido: apagado</span><button id="sbt" aria-pressed="false">Activar</button><input id="vol" type="range" min="0" max="100" value="30" aria-label="Volumen"></div>

<header>
<section class="hero" id="s1" data-n="Portada">
 <p class="meta">UNAM · FCA · Licenciatura en Negocios Internacionales · Seminario de Negocios Internacionales III · Grupo 1746 · Semestre 2027-1</p>
 <div class="disc" id="disc" aria-hidden="true"></div>
 <h1>FUTURE<small>BACK TO THE PAST</small></h1>
 <h2>INNOVATION: THE WAY BACK</h2>
 <p>De la innovación digital a la recuperación de modelos tradicionales de consumo.</p>
 <p class="q" style="margin-top:1.5rem;text-align:left">¿Qué sucede cuando una innovación transforma por completo la manera de consumir y, años después, los consumidores comienzan a recuperar aquello que esa misma innovación desplazó?</p>
 <p style="margin-top:1.5rem"><a class="btn" href="#s2" id="go">▶ INICIAR EXPERIENCIA</a></p>
 <div class="scroll">Desliza para explorar ↓</div>
</section></header>

<main>
<section id="s2" data-n="Punto de partida">
 <p class="tag">ETAPA 1 · EL FUTURO</p><h2>Before the innovation</h2>
 <p>Antes de la expansión del streaming, el entretenimiento se consumía comprando CD, DVD y Blu-ray: el contenido se poseía, se coleccionaba y dependía de un soporte físico y de una distribución tradicional, con límites de disponibilidad y de espacio de almacenamiento.</p>
 <h3>Comparador de modelos de consumo</h3>
 <p class="meta">Pulsa un modelo para resaltarlo. Son tipos ideales: existen excepciones (p. ej., compras digitales, descargas, discos que se rayan o se pierden).</p>
 <p><button data-c="t">Modelo tradicional</button> <button data-c="d">Modelo digital</button> <button data-c="">Ver ambos</button></p>
 <div class="cmp" id="cmp">
  <div class="card t"><h3>Tradicional (físico)</h3><p>Compra única del soporte.<br>Propiedad del ejemplar adquirido.<br>Conservación en una colección personal.<br>Acceso al contenido adquirido, mientras exista el soporte y un reproductor.</p></div>
  <div class="card d"><h3>Digital (streaming)</h3><p>Suscripción o pago por acceso.<br>Catálogo digital bajo demanda.<br>Disponibilidad según la plataforma.<br>Dependencia de las condiciones del servicio (precio, licencias, catálogo).</p></div>
 </div>
</section>

<section id="s3" data-n="La innovación">
 <p class="tag">ETAPA 2 · LA TRANSFORMACIÓN</p><h2>The innovation</h2>
 <p>Desde el enfoque del Manual de Oslo (OCDE y Eurostat, 2018), el streaming se analiza aquí como una <b>innovación de producto en forma de servicio digital</b>: el producto pasa de un bien tangible a un servicio con acceso bajo demanda, catálogos amplios y uso desde distintos dispositivos. Es un concepto distinto de la <b>innovación del modelo de negocio</b> (acceso por suscripción), aunque ambas se relacionan.</p>
 <div class="tl" role="tablist" id="tl"></div>
 <div class="card" id="tlbox" aria-live="polite"></div>
 <p class="meta">Solo se usan hitos documentados en las fuentes del proyecto; no se incluyen fechas de lanzamiento no verificadas.</p>
</section>

<section id="s4" data-n="Modelo de negocio">
 <p class="tag">ETAPA 2 · LA ECONOMÍA DE LAS SUSCRIPCIONES</p><h2>The new business model</h2>
 <p>El acceso digital se consolidó mediante suscripciones: pagos recurrentes a cambio de un catálogo, en vez de una compra única. Esto abrió competencia entre plataformas, fragmentación de contenidos y nuevas formas de monetización (publicidad, límites a cuentas compartidas, precios).</p>
 <h3>Comprar vs. acceder</h3>
 <p class="meta">Mueve el control: meses de pago acumulado de un servicio de acceso frente a una compra única. Ilustración conceptual; los montos son parámetros tuyos, no datos de la investigación.</p>
 <div class="card"><label>Precio de un disco (MXN) <input id="pd" type="number" value="300" min="1" style="width:6em"></label>
  <label style="margin-left:1rem">Suscripción mensual (MXN) <input id="ps" type="number" value="150" min="1" style="width:6em"></label>
  <p id="calc" aria-live="polite" style="margin:.8rem 0 0"></p></div>
 <p>Referencia documentada: en México, el gasto promedio de los hogares en plataformas SVOD fue de MXN $316 mensuales al segundo trimestre de 2026 (The CIU, citado en BajaNews, 2026 · dato de hogares, no de Generación Z).</p>
</section>

<section id="s5" data-n="Paradoja digital">
 <p class="tag">ETAPA 3 · LA CONTRADICCIÓN</p><h2 class="glitch" id="gl">The digital paradox</h2>
 <p>La innovación genera nuevas contradicciones que pueden debilitar el valor percibido. Estas tarjetas explican cada concepto y su evidencia.</p>
 <div class="grid" id="paradox"></div>
</section>

<section id="s6" data-n="El regreso">
 <p class="tag">ETAPA 4 · EL REGRESO</p><h2>The way back</h2>
 <p>Algunos consumidores recuperan prácticas tradicionales: comprar y conservar contenidos físicos. Los motivos documentados son la propiedad, la permanencia, una escucha más intencional, el valor coleccionable o social y la independencia de las suscripciones.</p>
 <p><b>No es una sustitución del streaming ni un fenómeno generalizado.</b> Es una recuperación parcial dentro de un entorno híbrido, donde ambos modelos coexisten. Incluso Spotify, según Newsweek, sostiene que el interés por lo físico puede convivir con el streaming.</p>
 <div class="grid">
  <div class="card"><h3>Propiedad</h3><p>“Todo es prestado”: el contenido pagado puede desaparecer (testimonio recogido por Afshar, 2026).</p></div>
  <div class="card"><h3>Comunidad</h3><p>En EE. UU., videoclubs renovados funcionan como puntos de encuentro; Vidiots (Los Ángeles) reporta 170 alquileres diarios (Tones, 2026).</p></div>
  <div class="card"><h3>Mercado de nicho</h3><p>Sellos como Criterion reportan alzas interanuales; las ventas siguen muy por debajo de su apogeo (Tones, 2026).</p></div>
 </div>
</section>

<section id="s7" data-n="Evidencia">
 <p class="tag">EVIDENCIA Y HALLAZGOS</p><h2>What does the data say?</h2>
 <p>Cada dato está etiquetado por ámbito. <span class="badge mx">MÉXICO</span> <span class="badge int">INTERNACIONAL</span> No se mezclan en un mismo indicador.</p>
 <h3><span class="badge mx">A</span> Evidencia sobre México (población general)</h3>
 <div class="grid">
  <div class="card"><div class="kpi">~2 M</div>cuentas de streaming canceladas en seis meses (cierre de 2025–inicio de 2026), con ViX, Disney+ y Prime Video como las más afectadas.<div class="src">The CIU vía Calderón (2026), El Financiero. Población general.</div></div>
  <div class="card"><div class="kpi">14 %</div>de usuarios mexicanos dio de baja al menos un servicio, sobre todo por precio, multiplicación de plataformas y rotación por estrenos o deportes.<div class="src">The CIU vía Calderón (2026) · El CEO (2026).</div></div>
  <div class="card"><div class="kpi">+20 000</div>reclamaciones ante PROFECO en 2024 por cobros recurrentes y trabas para cancelar. En nov. 2025 el Senado aprobó reformar el art. 76 Bis de la LFPC.<div class="src">El Economista (2025).</div></div>
 </div>
 <div class="chart card" id="c1"></div>
 <h3><span class="badge int">B</span> Evidencia internacional</h3>
 <div class="chart card" id="c2"></div>
 <div class="chart card" id="c3"></div>
 <h3><span class="badge no">C</span> Limitaciones de la evidencia</h3>
 <div class="card"><ul>
  <li>Las cifras mexicanas miden hogares o usuarios totales; no existen microdatos abiertos que aíslen a la Generación Z de 18 a 29 años.</li>
  <li>No hay estadísticas mexicanas que midan un repunte juvenil en compras de CD o DVD. Se mantiene como hipótesis comparativa.</li>
  <li>El 59 % proviene de EE. UU., R. U. y Australia; Animal MX define Gen Z como 14–29 años y reporta 6 250 encuestados, mientras que el ensayo del equipo cita más de 5 500. Hay que verificar el informe primario.</li>
  <li>Newsweek y Xataka son notas periodísticas con testimonios; Newsweek trata música (Spotify), no video.</li>
 </ul></div>
</section>

<section id="s8" data-n="Discusión">
 <p class="tag">DISCUSIÓN</p><h2>Is the future really new?</h2>
 <p class="meta">Cada respuesta indica si es evidencia (E), interpretación (I) o inferencia (F).</p>
 <details open><summary>¿Cómo transformó el streaming el consumo tradicional?</summary><p><b>E:</b> la rotación y las cancelaciones muestran un consumo basado en acceso, no en propiedad. <b>I:</b> el usuario trata las plataformas como utilidades intermitentes.</p></details>
 <details><summary>¿Por qué puede debilitarse el valor percibido?</summary><p><b>E:</b> el 47 % de estadounidenses dice pagar demasiado y el 41 % cree que el contenido no justifica el precio (Xataka, 2026, citando estudios). <b>I:</b> precio, anuncios y fragmentación erosionan la ecuación de valor descrita por Wu et al. (2025) y Carissa et al. (2023).</p></details>
 <details><summary>¿Qué factores explican la recuperación de prácticas anteriores?</summary><p><b>E:</b> propiedad, permanencia y coleccionismo en testimonios (Afshar, 2026; Tones, 2026). <b>F:</b> se relaciona con la fatiga de suscripciones, pero la investigación documental no prueba causalidad.</p></details>
 <details><summary>¿Es un fracaso de la innovación?</summary><p><b>I:</b> no. El streaming sigue creciendo (19.8 % en EE. UU. en 2025, según Xataka). Lo que se debilita es la fidelidad, no la innovación.</p></details>
 <details><summary>¿Pueden coexistir ambos modelos?</summary><p><b>E:</b> el físico es el 1.4 % del entretenimiento doméstico en EE. UU. y coexiste con el streaming. <b>F:</b> la coexistencia parece más probable que la sustitución.</p></details>
</section>

<section id="s9" data-n="Conclusiones">
 <p class="tag">ETAPA 5 · EL PASADO REINTERPRETADO</p><h2>Back to the future</h2>
 <div class="q" style="margin-bottom:1rem">¿Cómo se manifiesta la reversión de una innovación de producto en los servicios digitales de entretenimiento, a través de la recuperación de modelos tradicionales de consumo entre la Generación Z durante 2024–2026?</div>
 <p>La reversión se manifiesta como una <b>recuperación parcial y de nicho de prácticas de consumo</b> (poseer, comprar y conservar), junto con rotación de suscripciones, y no como un abandono del streaming ni una reversión de las plataformas.</p>
 <h3>Contraste con la hipótesis</h3>
 <div class="card"><p style="margin:0 0 .6rem"><b>Veredicto: la evidencia respalda parcialmente la hipótesis.</b></p>
  <p><span class="badge mx">Respaldado</span> El streaming transformó el consumo hacia el acceso. La fatiga de suscripciones, el aumento de precios y la rotación están documentados (México en población general, e internacionalmente en la Generación Z).</p>
  <p><span class="badge int">Respaldado como nicho, con datos de EE. UU.</span> Hay interés juvenil por CD, DVD y Blu-ray motivado por la propiedad.</p>
  <p><span class="badge no">No comprobable</span> Que la Generación Z mexicana regrese a los formatos físicos: faltan datos desagregados por edad. Tampoco se demuestra causalidad entre fatiga y retorno físico.</p></div>
 <p class="closing">“The future doesn’t always replace the past. Sometimes, it brings it back.”</p>
</section>

<section id="s10" data-n="Referencias">
 <p class="tag">THE SOURCES BEHIND THE STORY</p><h2>Referencias (APA 7)</h2>
 <p class="meta">Tomadas de la ficha del equipo. Las marcadas con ⚠ necesitan revisión bibliográfica; no se completaron con suposiciones.</p>
 <ol class="refs">
  <li>Afshar, M. F. (2026, 12 de marzo). Gen Zers are canceling Spotify and buying CDs instead—Here’s why. <i>Newsweek</i>. <a href="https://www.newsweek.com/authors/melissa-afshar?page=27">enlace</a> ⚠ el enlace remite a la página de la autora; ubicar la URL del artículo.</li>
  <li>Calderón, C. (2026, 6 de marzo). México cancela cuentas de streaming: ViX, Disney+ y Prime Video registran casi 2 millones de bajas. <i>El Financiero</i>. <a href="https://www.elfinanciero.com.mx/empresas/2026/03/06/mexico-cancela-cuentas-de-streaming-vix-disney-y-prime-video-registran-casi-2-millones-de-bajas/">enlace</a></li>
  <li>Camarillo, A. (2026, 7 de mayo). La Generación Z no es fiel a los servicios de streaming, revela estudio. <i>Animal MX</i>. <a href="https://grupoanimal.mx/entretenimiento/gen-z-consumo-streaming-videojuegos">enlace</a></li>
  <li>Carissa, N. E., Erlangga, M., Evik, C. S., &amp; Handayani, P. W. (2023). The influence of perceived usefulness, satisfaction, and personalization on subscription video on demand continuance intentions. <i>CommIT Journal, 17</i>(2). <a href="https://doi.org/10.21512/commit.v17i2.86">https://doi.org/10.21512/commit.v17i2.86</a></li>
  <li>Deloitte Insights. (2026, 25 de marzo). <i>2026 Digital Media Trends</i>. <a href="https://www.deloitte.com/us/en/insights/industry/technology/digital-media-trends-consumption-habits-survey.html">enlace</a></li>
  <li>El CEO. (2026, 27 de febrero). Crisis del streaming: aumenta cancelación de suscripciones de Vix, Disney y Amazon en México. <a href="https://elceo.com/negocios/crisis-del-streaming-aumenta-cancelacion-de-suscripciones-de-vix-disney-y-amazon-en-mexico/">enlace</a></li>
  <li>El Economista. (2025, 14 de noviembre). Cancelación fácil de suscripciones: Senado aprueba nuevas reglas para Netflix, HBO y Spotify. <a href="https://www.eleconomista.com.mx/finanzaspersonales/cancelacion-facil-suscripciones-senado-aprueba-nuevas-reglas-netflix-hbo-spotify-20251114-786522.html">enlace</a></li>
  <li>Gutiérrez, A. L. (2025, 13 de mayo). Netflix pierde terreno en México en medio de la guerra del streaming. <i>Expansión</i>. ⚠ sin URL en la ficha; fecha por verificar.</li>
  <li>IGN Entertainment. (2026, 30 de abril). <i>Generations in Play: 2026 Audience Insights Report</i>. <a href="https://www.ign.com/special/generationsinplay/">enlace</a></li>
  <li>OCDE &amp; Eurostat. (2018). <i>Oslo manual 2018: Guidelines for collecting, reporting and using data on innovation</i> (4.ª ed.). OECD Publishing. <a href="https://doi.org/10.1787/9789264304604-en">https://doi.org/10.1787/9789264304604-en</a></li>
  <li>Tefertiller, A. (2020). Cable cord-cutting and streaming adoption: Advertising avoidance and technology acceptance in television innovation. <i>Telematics and Informatics, 51</i>, 101416. <a href="https://doi.org/10.1016/j.tele.2020.101416">https://doi.org/10.1016/j.tele.2020.101416</a></li>
  <li>Tones, J. (2026, 7 de marzo). La Generación Z ha encontrado el remedio a la fatiga de las suscripciones de streaming: volver a comprar DVDs. <i>Xataka</i>. <a href="https://www.xataka.com/cine-y-tv/generacion-z-ha-encontrado-remedio-a-fatiga-suscripciones-streaming-volver-a-comprar-dvds">enlace</a></li>
  <li>Wu, T., Jiang, N., Sharif, S. P., et al. (2025). ⚠ Título, revista y DOI incompletos en la ficha; completar desde la fuente (PLOS ONE).</li>
 </ol>
</section>
</main>

<script>
const =(s,r=document)=>r.querySelector(s),$=(s,r=document)=>[...r.querySelectorAll(s)];
/* Paleta por etapa (progresivo) */
const ST=[["#05030f","#e8e6ff","#00e5ff","#ff2bd6"],["#0a0a1f","#e0e6ff","#5b8cff","#b04bff"],["#150a18","#f2dfe8","#ff3b6b","#35f0ff"],["#2a1c12","#f3e6d0","#e0a040","#c0663a"],["#1e1830","#f4e9dc","#ff9f6b","#6be3ff"]];
const hx=h=>[1,3,5].map(i=>parseInt(h.substr(i,2),16));
const mix=(a,b,t)=>'#'+hx(a).map((v,i)=>Math.round(v+(hx(b)[i]-v)*t).toString(16).padStart(2,'0')).join('');
function theme(){const m=document.documentElement.scrollHeight-innerHeight,p=m>0?scrollY/m:0;
 const x=Math.min(p*4,3.999),i=Math.floor(x),t=x-i,r=document.documentElement.style;
 ['--bg','--fg','--a1','--a2'].forEach((k,j)=>r.setProperty(k,mix(ST[i][j],ST[i+1][j],t)));
 r.setProperty('--grain',Math.max(0,(p-.5)*2).toFixed(2));
 $('#bar').style.width=p*100+'%';
 $('#gl').classList.toggle('on',p>.38&&p<.62&&!matchMedia('(prefers-reduced-motion:reduce)').matches);
 document.body.style.fontFamily=p>.88?"var(--retro),var(--body)":"";
 if(audio.ctx)soundTune(p);
 const cur=$$('section[data-n]').filter(s=>s.getBoundingClientRect().top<innerHeight/2).pop();
 $$('#nav a').forEach(a=>a.classList.toggle('on',cur&&a.hash==='#'+cur.id));}
/* Nav */
('#nav').innerHTML=('section[data-n]').map(s=>`<ahref="#{s.id}"><span>${s.dataset.n}</span><i></i></a>`).join('');
/* Hero disc: físico → digital */
setTimeout(()=>$('#disc').classList.add('screen'),2200);
/* Comparador */
$$('[data-c]').forEach(b=>b.onclick=()=>{$('#cmp').className='cmp'+(b.dataset.c?' show-'+b.dataset.c:'')});
/* Línea del tiempo */
const TL=[["Formatos físicos","Antes del streaming, el consumo se basaba en CD, DVD y Blu-ray: propiedad y colección. En EE. UU., las ventas físicas de video cayeron un 40 % entre 2019 y 2023 (Xataka, 2026)."],
["Innovación digital","Los productos se convierten en servicios digitales con acceso bajo demanda (Oslo, OCDE y Eurostat, 2018). Esta etapa se explica con el marco conceptual; no se fija un año de lanzamiento."],
["Streaming","El acceso por suscripción se consolida. En México, la cuota de Netflix pasó del 74.6 % (2020) al 22 % (1T 2025) al entrar más competidores, según Expansión."],
["Fatiga de suscripciones","Alzas de precio, anuncios y rotación. México: ~2 M de bajas en seis meses (The CIU vía Calderón, 2026); noviembre de 2025: el Senado aprueba la reforma de cancelación fácil (El Economista, 2025)."],
["Recuperación parcial","EE. UU., 2025: las ventas físicas de video sumaron 870 M USD (−9.3 %; el 4K UHD creció 12 %), y representan el 1.4 % del entretenimiento doméstico (Xataka, 2026). Es un fenómeno de nicho."]];
('#tl').innerHTML=TL.map((t,i)=>`<buttonrole="tab"aria-selected="{i==0}" data-i="i">{t[0]}</button>`).join('');
function tl(i){$('#tlbutton').forEach((b,j)=>b.setAttribute('aria-selected',i==j));('#tlbox').innerHTML=`<h3>TL[i][0]</h3><p>{TL[i][1]}</p>`}
$('#tl').onclick=e=>e.target.dataset.i&&tl(+e.target.dataset.i);tl(0);
/* Calculadora */
function calc(){const d=+('#pd').value,s=+('#ps').value,m=Math.ceil(d/s);
 $('#calc').textContent=`Con estos valores, tras ${m} mes(es) de suscripción pagarías lo mismo que un disco. El disco puedes conservarlo; la suscripción da acceso a un catálogo mientras pagues y mientras el contenido siga disponible.`}
('#pd').oninput=('#ps').oninput=calc;calc();
/* Tarjetas */
const PX=[["Fatiga de suscripciones","Agotamiento financiero y cognitivo ante la fragmentación de catálogos y el alza de tarifas (definición operativa del equipo).","Estadounidenses: el 47 % cree que paga demasiado; el promedio es de cuatro suscripciones por hogar (Xataka, 2026)."],
["Rotación (churn and return)","Contratar una plataforma para un estreno o evento y cancelarla después.","Internacional: el 59 % de la Gen Z encuestada (IGN, 2026). México: el 14 % de los usuarios canceló al menos un servicio (The CIU)."],
["Fragmentación de catálogos","El contenido se dispersa entre varias plataformas y cambia sin aviso por contratos de licencia o razones fiscales.","Tones (2026) lo describe como motivo para volver a comprar DVD."],
["Incrementos de precio y publicidad","Las plataformas elevaron tarifas, restringieron cuentas compartidas e introdujeron planes con anuncios.","La nota de Expansión (2025) lo atribuye a Netflix en México; el efecto sobre cada plataforma no está medido."],
["Pérdida de propiedad","Pagar por acceso implica que el contenido puede retirarse o cambiar de condiciones.","Testimonio en Newsweek (2026): el contenido puede ‘borrarse’ aunque se pague."],
["Valor percibido","Evaluación de utilidad, satisfacción y alternativas que decide si se mantiene la suscripción.","Carissa et al. (2023); Wu et al. (2025, n = 506); Tefertiller (2020, n = 599)."]];
('#paradox').innerHTML=PX.map(p=>`<divclass="card"><h3>{p[0]}</h3><p>${p[1]}</p><p class="src">Evidencia: ${p[2]}</p></div>`).join('');
/* Gráficos */
const CH=[["c1","Cuota de Netflix en el mercado de streaming en México","badge mx|MÉXICO",[["2020",74.6],["1T 2025",22]],"Cuota de mercado (%)","Expansión (Gutiérrez, 2025), con datos de JustWatch / The CIU","Pérdida de 52.6 puntos porcentuales en cinco años, atribuida por la nota a cambios de política y a más competidores. No mide a la Generación Z."],
["c2","Hábitos de la Generación Z encuestada: rotación","badge int|EE. UU., R. U. Y AUSTRALIA",[["Se suscribe y cancela para ver una sola serie",59]],"% de la Gen Z encuestada","IGN Entertainment (2026) vía Camarillo (2026), 7 may 2026","Indica rotación oportunista. No debe extrapolarse a México."],
["c3","Generación Z: compra de formatos físicos","badge int|EE. UU., R. U. Y AUSTRALIA",[["Ya no compra música física",71],["Ya no compra series/películas físicas",70]],"% de la Gen Z encuestada","IGN Entertainment (2026) vía Camarillo (2026)","Contrapeso importante: una mayoría de la Gen Z encuestada dejó de comprar formatos físicos, lo que respalda leer la recuperación como parcial y de nicho."]];
const tip=$('#tip');
CH.forEach(([id,t,b,rows,u,s,i])=>{const[bc,bl]=b.split('|');
 ('#'+id).innerHTML=`<h3>{t} <span class="bc">{bl}</span></h3>`+rows.map(r=>`<div class="row" tabindex="0" data-tip="${r[0]}: ${r[1]} % · s"><span>{r[0]}</span><div class="tr"><div class="fl" data-w="r[1]"></div></div><b>{r[1]} %</b></div>`).join('')+`<p class="src">Unidad: ${u}. Fuente: s.</p><p>{i}</p>`});
document.addEventListener('mousemove',e=>{const r=e.target.closest('[data-tip]');if(r){tip.style.display='block';tip.textContent=r.dataset.tip;tip.style.left=Math.min(e.clientX+14,innerWidth-280)+'px';tip.style.top=e.clientY+14+'px'}else tip.style.display='none'});
/* Revelado */
const io=new IntersectionObserver(es=>es.forEach(e=>{if(e.isIntersecting){e.target.classList.add('in');$$('.fl',e.target).forEach(f=>f.style.width=f.dataset.w+'%')}}),{threshold:.15});
$$('.card,.chart,h2').forEach(el=>{if(!el.closest('#paradox,.hero'))el.classList.add('rv');io.observe(el)});
/* Audio (apagado por defecto; síntesis propia, sin música protegida) */
const audio={};
function soundTune(p){const t=audio.ctx.currentTime;audio.o1.frequency.setTargetAtTime(p<.5?110+p*80:150-(p-.5)*70,t,.5);audio.o1.type=p<.45?'sawtooth':p<.75?'square':'triangle';audio.lp.frequency.setTargetAtTime(p<.45?1400:p<.75?700:420,t,.5);audio.o2.frequency.setTargetAtTime(p<.45?220.8:p<.75?165:200,t,.5);audio.n.gain.setTargetAtTime(p>.4&&p<.8?.25:.06,t,.5)}
function start(){const C=new (window.AudioContext||window.webkitAudioContext)(),g=C.createGain(),lp=C.createBiquadFilter(),o1=C.createOscillator(),o2=C.createOscillator(),n=C.createGain();
 const buf=C.createBuffer(1,C.sampleRate,C.sampleRate),d=buf.getChannelData(0);for(let i=0;i<d.length;i++)d[i]=Math.random()*2-1;
 const ns=C.createBufferSource();ns.buffer=buf;ns.loop=true;ns.connect(n);n.connect(lp);o1.connect(lp);o2.connect(lp);lp.connect(g);g.connect(C.destination);o2.type='sine';o1.start();o2.start();ns.start();
 Object.assign(audio,{ctx:C,g,lp,o1,o2,n});setVol();theme()}
function setVol(){if(audio.g)audio.g.gain.value=$('#vol').value/100*.08}
$('#vol').oninput=setVol;
$('#sbt').onclick=function(){if(!audio.ctx)start();const on=audio.ctx.state!=='running';on?audio.ctx.resume():audio.ctx.suspend();this.setAttribute('aria-pressed',on);this.textContent=on?'Silenciar':'Activar';$('#sst').textContent='Sonido: '+(on?'encendido':'apagado')};
/* ===== CAPA DE VIDEOJUEGO ===== */
let PG=0;
const SP={inv:["00100000100","00010001000","00111111100","01101110110","11111111111","10111111101","10100000101","00011011000"],heart:["0110110","1111111","1111111","0111110","0011100","0001000"],disc:["00111100","01111110","11100111","11000011","11000011","11100111","01111110","00111100"],play:["1000","1100","1110","1111","1110","1100","1000"]};
const spr=(k,s=6)=>{const g=SP[k];let r='';g.forEach((row,y)=>[...row].forEach((c,x)=>{if(c=='1')r+=`<rect x="x"y="{y}" width="1" height="1"/>`}));return `<svg class="sp" viewBox="0 0 ${g[0].length} g.length"width="{g[0].length*s}" height="g.length*s"fill="currentColor"shape-rendering="crispEdges"aria-hidden="true">{r}</svg>`};
('#s1').insertAdjacentHTML('afterbegin',`<divclass="sprites"aria-hidden="true"><spanstyle="left:8%;top:16%;color:var(--a1)">{spr('inv',8)}</span><span style="left:86%;top:22%;color:var(--a2);animation-delay:-1s">spr('disc',9)</span><spanstyle="left:12%;top:72%;color:var(--a2);animation-delay:-2s">{spr('heart',8)}</span><span style="left:82%;top:74%;color:var(--a1);animation-delay:-.5s">${spr('play',9)}</span></div>`);
const IC=['inv','play','heart','disc','heart','disc','play','inv','heart'];
$$('section[data-n]').forEach((s,i)=>{if(i)s.insertAdjacentHTML('afterbegin',`<div class="lvl">${spr(IC[i-1],4)} NIVEL ${i}/9 · ${s.dataset.n}</div>`)});
/* Fondo de partículas por etapa: lluvia neón → barras glitch → polvo cálido */
const cv=$('#cv'),cx=cv.getContext('2d');let W,HH,PT=[],col=['#0ff','#f0f'],fr=0;
function rs(){W=cv.width=innerWidth;HH=cv.height=innerHeight;PT=Array.from({length:Math.min(90,W/14|0)},()=>({x:Math.random()*W,y:Math.random()*HH,s:2+(Math.random()*4|0),v:.3+Math.random()*1.5,c:Math.random()<.5}))}
rs();addEventListener('resize',rs);
function draw(){fr++;if(fr%20==1){const cs=getComputedStyle(document.documentElement);col=[cs.getPropertyValue('--a1'),cs.getPropertyValue('--a2')]}
 cx.clearRect(0,0,W,HH);cx.globalAlpha=.5;
 PT.forEach(q=>{cx.fillStyle=q.c?col[0]:col[1];
  if(PG<.45){q.y+=q.v*3;cx.fillRect(q.x,q.y,q.s*.6,q.s*7)}
  else if(PG<.7){q.x+=(Math.random()-.5)*6;q.y+=q.v;cx.fillRect(q.x,q.y,q.s*6,q.s*.8)}
  else{q.y-=q.v*.5;q.x+=Math.sin((q.y+fr)/40)*.4;cx.fillRect(q.x,q.y,q.s,q.s)}
  if(q.y>HH)q.y=-20;if(q.y<-20)q.y=HH;if(q.x>W)q.x=0;if(q.x<0)q.x=W});
 requestAnimationFrame(draw)}
if(!matchMedia('(prefers-reduced-motion:reduce)').matches)draw();
/* HUD, logros y contador de datos */
function hud(){const m=document.documentElement.scrollHeight-innerHeight;PG=m>0?scrollY/m:0;('#xp').style.width=PG*100+'%';('#hs').textContent='ETAPA '+Math.min(5,Math.floor(PG*5)+1)+'/5'}
let got=0;const els=$$('.card,.chart'),tot=els.length,io2=new IntersectionObserver(es=>es.forEach(e=>{if(e.isIntersecting){got++;io2.unobserve(e.target);$('#hd').textContent='DATOS '+String(got).padStart(2,'0')+'/'+tot}}),{threshold:.3});els.forEach(el=>io2.observe(el));
function toast(t){const el=$('#toast');el.textContent=t;el.classList.remove('show');void el.offsetWidth;el.classList.add('show');[523,659,784].forEach((f,k)=>setTimeout(()=>blip(f),k*90))}
const seen=new Set(),io3=new IntersectionObserver(es=>es.forEach(e=>{const i=$$('section[data-n]').indexOf(e.target);if(e.isIntersecting&&i>0&&!seen.has(i)){seen.add(i);toast(`★ NIVEL ${i} DESBLOQUEADO · ${e.target.dataset.n}`)}}),{threshold:.35});$$('section[data-n]').forEach(s=>io3.observe(s));
/* Sonido nuevo: chiptune generativo (apagado por defecto). Cyber = pulso rápido; transición = sierra + ruido glitch; regreso = triángulo cálido y crujido de vinilo */
function setVol(){if(audio.g)audio.g.gain.value=$('#vol').value/100*.22}
function soundTune(){}
function blip(f=660){if(audio.ctx&&audio.ctx.state==='running'){const t=audio.ctx.currentTime;audio.t(f,t,.08,'square',.4);audio.t(f*1.5,t+.07,.1,'square',.4)}}
function start(){const C=new (window.AudioContext||window.webkitAudioContext)(),g=C.createGain();g.connect(C.destination);audio.ctx=C;audio.g=g;setVol();
 const buf=C.createBuffer(1,C.sampleRate/2,C.sampleRate),d=buf.getChannelData(0);for(let i=0;i<d.length;i++)d[i]=Math.random()*2-1;
 audio.n=(t,dur,v)=>{const s=C.createBufferSource(),e=C.createGain();s.buffer=buf;e.gain.setValueAtTime(v,t);e.gain.exponentialRampToValueAtTime(.001,t+dur);s.connect(e);e.connect(g);s.start(t);s.stop(t+dur)};
 audio.t=(f,t,dur,ty,v)=>{const o=C.createOscillator(),e=C.createGain();o.type=ty;o.frequency.value=f;e.gain.setValueAtTime(v,t);e.gain.exponentialRampToValueAtTime(.001,t+dur);o.connect(e);e.connect(g);o.start(t);o.stop(t+dur)};
 const MIN=[220,261.6,293.7,329.6,392,440,523.3,587.3],MAJ=[261.6,293.7,329.6,392,440,523.3,587.3,659.3],PAT=[0,2,4,2,5,4,3,1,0,2,4,7,5,4,2,3];let st=0,nx=C.currentTime+.1;
 setInterval(()=>{if(C.state!=='running')return;while(nx<C.currentTime+.25){const p=PG,bpm=p<.4?128:p<.7?104:80,sc=p<.7?MIN:MAJ,ty=p<.4?'square':p<.7?'sawtooth':'triangle';
  audio.t(sc[PAT[st%16]]*(p<.4?2:1),nx,.12,ty,p<.4?.18:.3);
  if(st%4==0)audio.t(sc[st%32<16?0:3]/2,nx,.3,'triangle',.5);
  if(p<.7&&st%4==2)audio.n(nx,.04,.25);
  if(p>.4&&p<.7&&Math.random()<.2)audio.n(nx,.08,.4);
  if(p>=.7&&Math.random()<.35)audio.n(nx,.01,.12);
  st++;nx+=60/bpm/4}},60)}
$('#sbt').onclick=function(){let on;if(!audio.ctx){start();on=true}else{on=audio.ctx.state!=='running';on?audio.ctx.resume():audio.ctx.suspend()}this.setAttribute('aria-pressed',on);this.textContent=on?'Silenciar':'Activar';$('#sst').textContent='Sonido: '+(on?'encendido':'apagado');if(on)blip()};
document.addEventListener('click',e=>{if(e.target.closest('button,.btn,nav a'))blip(880)});
addEventListener('scroll',hud,{passive:true});hud();
addEventListener('scroll',theme,{passive:true});addEventListener('resize',theme);theme();
</script>
</body></html>
