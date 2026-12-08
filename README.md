<!DOCTYPE html>
<html lang="de">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1, viewport-fit=cover">
<title>ON-Digitalagentur.de</title>
<meta name="description" content="ON ist eine Full-Service-Digitalagentur für Website, Branding, Social Media, SEO, Marketing, KI-Automatisierung und E-Commerce.">
<link rel="preconnect" href="https://fonts.googleapis.com">
<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
<link href="https://fonts.googleapis.com/css2?family=Unbounded:wght@300;400;600;800&family=Inter:wght@300;400;500;600&family=Noto+Sans+Arabic:wght@300;400;500;600&display=swap" rel="stylesheet">
<style>
:root{
  --black:#070707; --ink:#0e0e0f; --panel:#141416; --line:rgba(255,255,255,.09);
  --white:#ffffff; --silver:#c4c8ce; --silver-2:#8d939b; --silver-3:#e6e8eb; --muted:#8a9099;
  --display:'Unbounded',system-ui,sans-serif; --body:'Inter',system-ui,-apple-system,'Segoe UI',sans-serif;
  --ease:cubic-bezier(.2,.7,.1,1);
  --silver-grad:linear-gradient(120deg,#ffffff 0%,#c4c8ce 40%,#6f757d 70%,#e6e8eb 100%);
}
*{box-sizing:border-box;margin:0;padding:0}
html{scroll-behavior:smooth;-webkit-text-size-adjust:100%}
body{background:var(--black);color:var(--white);font-family:var(--body);font-weight:300;line-height:1.65;overflow-x:hidden;min-height:100vh}
a{color:inherit;text-decoration:none}
button{font:inherit;color:inherit;background:none;border:0;cursor:pointer}
img,svg{display:block;max-width:100%}
::selection{background:var(--silver);color:var(--black)}
.wrap{max-width:1240px;margin:0 auto;padding:0 6vw}

/* ---------- HEADER ---------- */
header{position:fixed;top:0;left:0;right:0;z-index:50;transition:background .5s var(--ease),backdrop-filter .5s,padding .5s;padding:26px 0}
header.scrolled{background:rgba(7,7,7,.82);backdrop-filter:blur(16px);-webkit-backdrop-filter:blur(16px);padding:16px 0;border-bottom:1px solid var(--line)}
.hwrap{display:flex;justify-content:space-between;align-items:center;gap:24px}
.logo{font-family:var(--display);font-weight:800;font-size:22px;letter-spacing:.04em;display:flex;align-items:center;gap:10px}
.logo i{font-style:normal;background:var(--silver-grad);-webkit-background-clip:text;background-clip:text;color:transparent}
.logo small{font-family:var(--body);font-weight:400;font-size:9px;letter-spacing:.32em;color:var(--muted)}
nav.main{display:flex;align-items:center;gap:34px}
nav.main a{font-size:12px;letter-spacing:.18em;text-transform:uppercase;color:var(--silver-2);position:relative;padding:6px 0;transition:color .3s}
nav.main a::after{content:"";position:absolute;left:0;bottom:0;width:100%;height:1px;background:var(--white);transform:scaleX(0);transform-origin:right;transition:transform .5s var(--ease)}
nav.main a:hover,nav.main a.active{color:var(--white)}
nav.main a:hover::after,nav.main a.active::after{transform:scaleX(1);transform-origin:left}
.hright{display:flex;align-items:center;gap:20px}
.lang{display:flex;border:1px solid var(--line);border-radius:999px;overflow:hidden}
.lang button{padding:8px 14px;font-size:11px;letter-spacing:.14em;color:var(--muted);transition:.3s}
.lang button.on{background:var(--white);color:var(--black)}
.burger{display:none;width:34px;height:24px;position:relative}
.burger span{position:absolute;left:0;right:0;height:1px;background:var(--white);transition:.4s var(--ease)}
.burger span:nth-child(1){top:6px}.burger span:nth-child(2){top:16px}
.burger.open span:nth-child(1){top:11px;transform:rotate(45deg)}
.burger.open span:nth-child(2){top:11px;transform:rotate(-45deg)}

/* ---------- BUTTONS ---------- */
.btn{position:relative;display:inline-flex;align-items:center;gap:12px;padding:17px 34px;border-radius:999px;font-size:12px;letter-spacing:.16em;text-transform:uppercase;font-weight:500;overflow:hidden;transition:color .5s var(--ease),transform .4s var(--ease),box-shadow .5s;isolation:isolate;will-change:transform}
.btn::before{content:"";position:absolute;inset:0;background:var(--silver-grad);transform:translateX(-101%);transition:transform .6s var(--ease);z-index:-1;border-radius:inherit}
.btn:hover::before{transform:translateX(0)}
.btn.solid{background:var(--white);color:var(--black)}
.btn.solid:hover{color:var(--black);box-shadow:0 20px 50px rgba(196,200,206,.25)}
.btn.line{border:1px solid rgba(255,255,255,.35);color:var(--white)}
.btn.line:hover{color:var(--black);border-color:transparent}
.btn .arr{transition:transform .5s var(--ease)}
.btn:hover .arr{transform:translateX(6px)}
.btn.wa{background:#25D366;color:#041a0c}
.btn.wa::before{background:linear-gradient(120deg,#8ff0b0,#25D366)}

/* ---------- PAGES ---------- */
.page{display:none;min-height:100vh;padding:160px 0 100px}
.page.active{display:block;animation:pageIn .9s var(--ease) both}
@keyframes pageIn{from{opacity:0;transform:translateY(24px);filter:blur(6px)}to{opacity:1;transform:none;filter:none}}
.eyebrow{font-size:11px;letter-spacing:.34em;text-transform:uppercase;color:var(--silver-2);display:flex;align-items:center;gap:14px}
.eyebrow::before{content:"";width:34px;height:1px;background:var(--silver-2)}
.h1{font-family:var(--display);font-weight:600;font-size:clamp(38px,6.2vw,92px);line-height:1.02;letter-spacing:-.02em;margin:22px 0 26px}
.h2{font-family:var(--display);font-weight:500;font-size:clamp(30px,4.2vw,56px);line-height:1.1;letter-spacing:-.015em;margin:18px 0 22px}
.grad{background:var(--silver-grad);-webkit-background-clip:text;background-clip:text;color:transparent}
.lead{color:var(--silver-2);font-size:clamp(16px,1.6vw,19px);max-width:640px}
.sec{padding:120px 0}
.line-top{border-top:1px solid var(--line)}

/* ---------- HOME HERO ---------- */
.hero{min-height:100vh;display:grid;grid-template-columns:1.15fr .85fr;gap:6vw;align-items:center;padding:150px 0 90px;position:relative;overflow:hidden}
.hero .word{display:inline-block;overflow:hidden;vertical-align:top;margin-right:.22em}
.hero .word span{display:inline-block;transform:translateY(110%);transition:transform 1.1s var(--ease)}
.page.active .hero .word span{transform:none}
.hero .sub{color:var(--silver-2);font-size:clamp(16px,1.5vw,19px);max-width:560px;opacity:0;transform:translateY(20px);transition:.9s .5s var(--ease)}
.page.active .hero .sub{opacity:1;transform:none}
.hero .ctas{display:flex;gap:14px;flex-wrap:wrap;margin-top:44px;opacity:0;transition:.9s .8s var(--ease)}
.page.active .hero .ctas{opacity:1}
.orb{position:relative;width:min(560px,90vw);aspect-ratio:1;justify-self:center}
.orb svg{width:100%;height:100%;animation:spin 40s linear infinite}
.orb .ring{fill:none;stroke:url(#sg);stroke-width:1;stroke-dasharray:6 10}
.orb .core{position:absolute;inset:26%;border-radius:50%;background:radial-gradient(circle at 30% 25%,#ffffff 0%,#c4c8ce 25%,#3a3f46 62%,#0a0a0b 100%);box-shadow:0 0 90px rgba(196,200,206,.25),inset -20px -30px 60px rgba(0,0,0,.6);animation:float 7s ease-in-out infinite}
@keyframes spin{to{transform:rotate(360deg)}}
@keyframes float{0%,100%{transform:translateY(0)}50%{transform:translateY(-16px)}}
.scroll-cue{position:absolute;bottom:34px;left:6vw;font-size:10px;letter-spacing:.3em;color:var(--muted);display:flex;align-items:center;gap:12px}
.scroll-cue b{width:1px;height:46px;background:linear-gradient(var(--white),transparent);animation:cue 2.2s var(--ease) infinite;transform-origin:top}
@keyframes cue{0%{transform:scaleY(0)}50%{transform:scaleY(1)}100%{transform:scaleY(0);transform-origin:bottom}}

/* marquee */
.marquee{border-block:1px solid var(--line);padding:26px 0;overflow:hidden;background:var(--ink)}
.marquee div{display:flex;gap:64px;width:max-content;animation:mq 40s linear infinite;font-family:var(--display);font-weight:300;font-size:clamp(22px,3vw,38px);color:var(--silver-2);letter-spacing:-.01em}
.marquee span{white-space:nowrap}
.marquee span::after{content:"—";margin-left:64px;color:var(--silver-2);opacity:.5}
@keyframes mq{to{transform:translateX(-50%)}}

/* cards / grids */
.grid3{display:grid;grid-template-columns:repeat(3,1fr);gap:1px;background:var(--line);border:1px solid var(--line)}
.card{background:var(--black);padding:46px 40px;position:relative;overflow:hidden;transition:background .6s var(--ease)}
.card::after{content:"";position:absolute;inset:auto -40% -60% auto;width:70%;aspect-ratio:1;border-radius:50%;background:radial-gradient(circle,rgba(196,200,206,.18),transparent 70%);opacity:0;transition:opacity .8s,transform .8s var(--ease);transform:scale(.6)}
.card:hover{background:var(--panel)}
.card:hover::after{opacity:1;transform:scale(1)}
.card .num{font-family:var(--display);font-size:13px;color:var(--silver-2);letter-spacing:.1em}
.card h3{font-family:var(--display);font-weight:500;font-size:22px;margin:30px 0 14px;letter-spacing:-.01em}
.card p{color:var(--muted);font-size:15px}
.card .ico{margin-top:34px;width:44px;height:44px;border:1px solid var(--line);border-radius:50%;display:flex;align-items:center;justify-content:center;transition:.5s var(--ease)}
.card:hover .ico{background:var(--white);color:var(--black);border-color:var(--white)}

/* home: services teaser */
.services-teaser .head{display:flex;justify-content:space-between;align-items:end;flex-wrap:wrap;gap:30px;margin-bottom:60px}

/* split */
.split{display:grid;grid-template-columns:1fr 1fr;gap:6vw;align-items:center}
.stat{display:flex;gap:44px;flex-wrap:wrap;margin-top:50px}
.stat div{border-left:1px solid var(--line);padding-left:20px}
.stat b{display:block;font-family:var(--display);font-size:clamp(26px,3vw,40px);font-weight:500}
.stat small{color:var(--muted);font-size:12px;letter-spacing:.1em;text-transform:uppercase}

/* visual panel (abstract, no fake photos) */
.panel{aspect-ratio:4/5;border:1px solid var(--line);border-radius:4px;position:relative;overflow:hidden;background:
  radial-gradient(ellipse at 30% 20%,#2a2d32 0%,transparent 55%),
  radial-gradient(ellipse at 80% 90%,#1b1d21 0%,transparent 60%),#0d0d0e}
.panel::before{content:"";position:absolute;inset:-20%;background:repeating-linear-gradient(115deg,transparent 0 46px,rgba(255,255,255,.035) 46px 47px);animation:drift 18s linear infinite}
@keyframes drift{to{transform:translate(-60px,40px)}}
.panel .lbl{position:absolute;left:26px;bottom:24px;font-size:11px;letter-spacing:.3em;color:var(--silver-2)}

/* process */
.steps{display:grid;grid-template-columns:repeat(4,1fr);gap:0;counter-reset:s}
.step{padding:40px 30px 40px 0;border-top:1px solid var(--line);position:relative}
.step::before{content:"";position:absolute;top:-1px;left:0;width:0;height:1px;background:var(--white);transition:width 1.2s var(--ease)}
.step.reveal.in::before{width:100%}
.step .n{font-family:var(--display);font-size:13px;color:var(--silver-2)}
.step h4{font-family:var(--display);font-weight:500;font-size:20px;margin:18px 0 10px}
.step p{color:var(--muted);font-size:15px}

/* CTA band */
.cta-band{border:1px solid var(--line);border-radius:6px;padding:90px 6vw;text-align:center;position:relative;overflow:hidden;background:radial-gradient(ellipse at 50% 0%,#1c1e22,transparent 70%),var(--ink)}
.cta-band p{color:var(--silver-2);max-width:560px;margin:20px auto 40px}

/* ---------- SERVICES PAGE ---------- */
.svc-list{display:grid;grid-template-columns:repeat(3,1fr);gap:1px;background:var(--line);border:1px solid var(--line);margin-top:70px}
.svc-list .card{min-height:260px;display:flex;flex-direction:column}
.svc-list .card p{flex:1}

/* ---------- PORTFOLIO ---------- */
.filters{display:flex;gap:10px;flex-wrap:wrap;margin:50px 0 40px}
.filters button{padding:10px 20px;border:1px solid var(--line);border-radius:999px;font-size:12px;letter-spacing:.12em;text-transform:uppercase;color:var(--muted);transition:.4s var(--ease)}
.filters button:hover{color:var(--white);border-color:rgba(255,255,255,.4)}
.filters button.on{background:var(--white);color:var(--black);border-color:var(--white)}
.works{display:grid;grid-template-columns:repeat(3,1fr);gap:22px}
.work{position:relative;aspect-ratio:4/5;border-radius:4px;overflow:hidden;border:1px solid var(--line);cursor:pointer;transition:transform .6s var(--ease),opacity .6s,border-color .6s}
.work:hover{transform:translateY(-8px);border-color:rgba(255,255,255,.25)}
.work .bg{position:absolute;inset:0;transition:transform 1.2s var(--ease)}
.work:hover .bg{transform:scale(1.06)}
.work .shade{position:absolute;inset:0;background:linear-gradient(to top,rgba(0,0,0,.92) 0%,rgba(0,0,0,.1) 60%)}
.work .info{position:absolute;left:24px;right:24px;bottom:24px}
.work .tag{font-size:10px;letter-spacing:.28em;text-transform:uppercase;color:var(--silver)}
.work h3{font-family:var(--display);font-weight:500;font-size:22px;margin-top:8px}
.work.hide{display:none}
.work .note{font-size:12px;color:var(--muted);margin-top:6px}

/* ---------- PRICING ---------- */
.tiers{display:grid;grid-template-columns:repeat(3,1fr);gap:22px;margin-top:70px;align-items:stretch}
.tier{border:1px solid var(--line);border-radius:6px;padding:48px 40px;background:var(--ink);display:flex;flex-direction:column;position:relative;transition:transform .6s var(--ease),border-color .6s}
.tier:hover{transform:translateY(-8px);border-color:rgba(255,255,255,.3)}
.tier.feat{background:linear-gradient(170deg,#202226,#0c0c0d);border-color:rgba(255,255,255,.55)}
.tier.feat::before{content:attr(data-badge);position:absolute;top:-13px;left:40px;background:var(--white);color:var(--black);font-size:10px;letter-spacing:.2em;padding:7px 14px;border-radius:999px;text-transform:uppercase;font-weight:500}
.tier h3{font-family:var(--display);font-weight:500;font-size:24px}
.tier .for{color:var(--muted);font-size:14px;margin-top:8px;min-height:44px}
.tier .price{font-family:var(--display);font-size:44px;font-weight:500;margin:30px 0 4px;letter-spacing:-.02em}
.tier .price small{font-size:13px;font-family:var(--body);color:var(--muted);font-weight:400}
.tier ul{list-style:none;margin:28px 0 36px;flex:1}
.tier li{padding:12px 0;border-bottom:1px solid var(--line);font-size:15px;color:#cfd3d8;display:flex;gap:12px}
.tier li::before{content:"";width:6px;height:6px;margin-top:9px;border-radius:50%;background:var(--silver);flex:0 0 6px}
.tier .btn{justify-content:center}
.pricing-note{color:var(--muted);font-size:13px;margin-top:30px}

/* ---------- ABOUT ---------- */
.values{display:grid;grid-template-columns:repeat(3,1fr);gap:22px;margin-top:70px}
.value{border-top:1px solid var(--line);padding-top:30px}
.value h3{font-family:var(--display);font-weight:500;font-size:20px;margin-bottom:12px}
.value p{color:var(--muted)}

/* ---------- CONTACT ---------- */
.contact-grid{display:grid;grid-template-columns:.9fr 1.1fr;gap:6vw;margin-top:70px}
.cinfo div{padding:26px 0;border-top:1px solid var(--line)}
.cinfo div:last-child{border-bottom:1px solid var(--line)}
.cinfo small{display:block;font-size:11px;letter-spacing:.25em;text-transform:uppercase;color:var(--muted);margin-bottom:8px}
.cinfo a,.cinfo p{font-size:18px;font-family:var(--display);font-weight:300;color:var(--white)}
.cinfo a:hover{color:var(--silver)}
form.cf{display:grid;grid-template-columns:1fr 1fr;gap:18px}
form.cf .full{grid-column:1/-1}
.field{position:relative}
.field input,.field select,.field textarea{width:100%;background:transparent;border:0;border-bottom:1px solid rgba(255,255,255,.22);padding:14px 0;color:var(--white);font:inherit;font-size:16px;outline:none;transition:border-color .4s;border-radius:0}
.field textarea{resize:vertical;min-height:120px}
.field select option{background:var(--ink)}
.field label{position:absolute;left:0;top:14px;font-size:14px;color:var(--muted);pointer-events:none;transition:.4s var(--ease)}
.field input:focus,.field select:focus,.field textarea:focus{border-color:var(--white)}
.field input:focus+label,.field input:not(:placeholder-shown)+label,.field textarea:focus+label,.field textarea:not(:placeholder-shown)+label,.field select:focus+label,.field select:valid+label{top:-12px;font-size:11px;letter-spacing:.14em;color:var(--silver-2)}
.field.error input,.field.error textarea{border-color:#ff7a7a}
.consent{display:flex;gap:12px;align-items:flex-start;font-size:13px;color:var(--muted)}
.consent input{margin-top:4px;accent-color:#fff}
form.cf .btn{justify-self:start}
.msg{font-size:14px;color:var(--silver);min-height:24px}
.socials{display:flex;gap:12px;margin-top:40px;flex-wrap:wrap}
.socials a{width:48px;height:48px;border:1px solid var(--line);border-radius:50%;display:flex;align-items:center;justify-content:center;font-size:12px;letter-spacing:.06em;color:var(--silver-2);transition:.5s var(--ease)}
.socials a:hover{background:var(--white);color:var(--black);border-color:var(--white);transform:translateY(-4px)}

/* ---------- FOOTER ---------- */
footer{border-top:1px solid var(--line);padding:70px 0 40px;background:var(--black)}
.fgrid{display:grid;grid-template-columns:1.4fr 1fr 1fr;gap:40px}
.fgrid h4{font-size:11px;letter-spacing:.25em;text-transform:uppercase;color:var(--muted);font-weight:500;margin-bottom:18px}
.fgrid a,.fgrid p{display:block;color:var(--silver-2);font-size:14px;margin-bottom:10px;transition:color .3s}
.fgrid a:hover{color:var(--white)}
.fbottom{margin-top:60px;padding-top:26px;border-top:1px solid var(--line);display:flex;justify-content:space-between;flex-wrap:wrap;gap:12px;font-size:12px;color:var(--muted)}

/* ---------- WHATSAPP FLOAT ---------- */
.wa-float{position:fixed;right:22px;bottom:22px;z-index:60;width:58px;height:58px;border-radius:50%;background:#25D366;display:flex;align-items:center;justify-content:center;box-shadow:0 10px 30px rgba(37,211,102,.35);transition:transform .4s var(--ease)}
.wa-float:hover{transform:scale(1.08) rotate(-6deg)}
.wa-float svg{width:28px;height:28px;fill:#fff}

/* ---------- REVEAL ---------- */
.reveal{opacity:0;transform:translateY(40px);transition:opacity 1.1s var(--ease),transform 1.1s var(--ease)}
.reveal.in{opacity:1;transform:none}

/* ---------- MOBILE MENU ---------- */
.mobile-menu{position:fixed;inset:0;background:rgba(7,7,7,.97);z-index:45;display:flex;flex-direction:column;justify-content:center;padding:0 8vw;gap:28px;opacity:0;visibility:hidden;transition:.6s var(--ease)}
.mobile-menu.open{opacity:1;visibility:visible}
.mobile-menu a{font-family:var(--display);font-size:32px;font-weight:300}

.legal{max-width:820px}
.legal h3{font-family:var(--display);font-weight:500;font-size:17px;margin:38px 0 12px;letter-spacing:-.01em}
.legal p{color:var(--silver-2);margin-bottom:12px;font-size:15px}
/* ---------- RESPONSIVE ---------- */
@media (max-width:1000px){
  nav.main,.hright .lang{display:none}
  .burger{display:block}
  .hero{grid-template-columns:1fr;padding-top:130px}
  .orb{order:-1;width:min(360px,80vw)}
  .split,.contact-grid{grid-template-columns:1fr}
  .grid3,.svc-list,.works,.tiers,.values{grid-template-columns:1fr 1fr}
  .steps{grid-template-columns:1fr 1fr}
  .fgrid{grid-template-columns:1fr 1fr}
}
@media (max-width:640px){
  .grid3,.svc-list,.works,.tiers,.values,.steps{grid-template-columns:1fr}
  form.cf{grid-template-columns:1fr}
  .page{padding-top:130px}
  .sec{padding:84px 0}
  .fgrid{grid-template-columns:1fr}
  .card{padding:34px 28px}
  .hero .ctas .btn{width:100%;justify-content:center}
  .scroll-cue{display:none}
  .hwrap .logo small{display:none}
}
html[dir=rtl] body,html[dir=rtl] .h1,html[dir=rtl] .h2,html[dir=rtl] .logo,html[dir=rtl] .card h3,html[dir=rtl] .tier h3{font-family:'Noto Sans Arabic',var(--body)}
html[dir=rtl] *{letter-spacing:0!important}
html[dir=rtl] .arr{display:inline-block;transform:scaleX(-1)}
html[dir=rtl] .scroll-cue{left:auto;right:6vw}
html[dir=rtl] .wa-float{right:auto;left:22px}
html[dir=rtl] .step::before{left:auto;right:0}
html[dir=rtl] .tier.feat::before{left:auto;right:40px}
html[dir=rtl] .field label{left:auto;right:0}
html[dir=rtl] .field input:focus+label,html[dir=rtl] .field input:not(:placeholder-shown)+label,html[dir=rtl] .field textarea:focus+label,html[dir=rtl] .field textarea:not(:placeholder-shown)+label{right:0}
html[dir=rtl] .card::after{inset:auto auto -60% -40%}
html[dir=rtl] nav.main a::after{transform-origin:left}
@media (prefers-reduced-motion:reduce){
  *,*::before,*::after{animation:none!important;transition:none!important}
  .reveal{opacity:1;transform:none}
}
</style>
</head>
<body>

<!-- ============ HEADER ============ -->
<header id="top">
  <div class="wrap hwrap">
    <a class="logo" href="#home" aria-label="ON-Digitalagentur.de Startseite"><i>ON-Digitalagentur.de</i></a>
    <nav class="main" id="nav">
      <a href="#home" data-route="home" data-t="nav_home"></a>
      <a href="#about" data-route="about" data-t="nav_about"></a>
      <a href="#services" data-route="services" data-t="nav_services"></a>
      <a href="#portfolio" data-route="portfolio" data-t="nav_portfolio"></a>
      <a href="#pricing" data-route="pricing" data-t="nav_pricing"></a>
    </nav>
    <div class="hright">
      <div class="lang" role="group" aria-label="Sprache">
        <button data-lang="de" class="on">DE</button>
        <button data-lang="en">EN</button>
        <button data-lang="ar">AR</button>
        <button data-lang="fa">FA</button>
        <button data-lang="ku">KU</button>
      </div>
      <a class="btn solid" href="#contact" data-t="nav_cta" style="padding:13px 24px"></a>
      <button class="burger" id="burger" aria-label="Menü"><span></span><span></span></button>
    </div>
  </div>
</header>

<div class="mobile-menu" id="mobileMenu">
  <a href="#home" data-route="home" data-t="nav_home"></a>
  <a href="#about" data-route="about" data-t="nav_about"></a>
  <a href="#services" data-route="services" data-t="nav_services"></a>
  <a href="#portfolio" data-route="portfolio" data-t="nav_portfolio"></a>
  <a href="#pricing" data-route="pricing" data-t="nav_pricing"></a>
  <a href="#contact" data-route="contact" data-t="nav_contact"></a>
</div>

<main>

<!-- ============ HOME ============ -->
<div class="page" id="page-home">
  <section class="hero wrap">
    <div>
      <div class="eyebrow" data-t="home_eyebrow"></div>
      <h1 class="h1" id="heroTitle"></h1>
      <p class="sub" data-t="home_sub"></p>
      <div class="ctas">
        <a class="btn solid" href="#contact"><span data-t="home_cta1"></span><span class="arr">→</span></a>
        <a class="btn line" href="#services"><span data-t="home_cta2"></span></a>
      </div>
    </div>
    <div class="orb" aria-hidden="true">
      <svg viewBox="0 0 200 200">
        <defs>
          <linearGradient id="sg" x1="0" y1="0" x2="1" y2="1">
            <stop offset="0" stop-color="#ffffff"/><stop offset=".5" stop-color="#8d939b"/><stop offset="1" stop-color="#ffffff"/>
          </linearGradient>
        </defs>
        <circle class="ring" cx="100" cy="100" r="96"/>
        <circle class="ring" cx="100" cy="100" r="78" style="animation:spin 25s linear infinite reverse"/>
        <circle class="ring" cx="100" cy="100" r="60" style="stroke-dasharray:2 6"/>
      </svg>
      <div class="core"></div>
    </div>
    <div class="scroll-cue"><b></b><span data-t="scroll"></span></div>
  </section>

  <div class="marquee"><div id="marqueeHome"></div></div>

  <section class="sec services-teaser">
    <div class="wrap">
      <div class="head reveal">
        <div><div class="eyebrow" data-t="svc_eyebrow"></div><h2 class="h2" data-t="teaser_title"></h2></div>
        <a class="btn line" href="#services"><span data-t="all_services"></span><span class="arr">→</span></a>
      </div>
      <div class="grid3" id="teaserGrid"></div>
    </div>
  </section>

  <section class="sec line-top">
    <div class="wrap split">
      <div class="reveal">
        <div class="eyebrow" data-t="about_eyebrow"></div>
        <h2 class="h2" data-t="home_about_title"></h2>
        <p class="lead" data-t="home_about_text"></p>
        <div class="stat">
          <div><b>9</b><small data-t="stat_services"></small></div>
          <div><b>1</b><small data-t="stat_contact"></small></div>
          <div><b>DE / EN</b><small data-t="stat_lang"></small></div>
        </div>
      </div>
      <div class="panel reveal"><div class="lbl">ON — ONE PARTNER</div></div>
    </div>
  </section>

  <section class="sec line-top">
    <div class="wrap">
      <div class="reveal"><div class="eyebrow" data-t="process_eyebrow"></div><h2 class="h2" data-t="process_title"></h2></div>
      <div class="steps" id="stepsHome"></div>
    </div>
  </section>

  <section class="sec">
    <div class="wrap">
      <div class="cta-band reveal">
        <div class="eyebrow" style="justify-content:center" data-t="cta_eyebrow"></div>
        <h2 class="h2" data-t="cta_title"></h2>
        <p data-t="cta_text"></p>
        <a class="btn solid" href="#contact"><span data-t="cta_btn"></span><span class="arr">→</span></a>
      </div>
    </div>
  </section>
</div>

<!-- ============ ABOUT ============ -->
<div class="page" id="page-about">
  <div class="wrap">
    <div class="eyebrow" data-t="about_eyebrow"></div>
    <h1 class="h1" data-t="about_title"></h1>
    <p class="lead" data-t="about_lead"></p>
  </div>
  <section class="sec line-top">
    <div class="wrap split">
      <div class="reveal">
        <h2 class="h2" data-t="about_s1_title"></h2>
        <p class="lead" data-t="about_s1_text"></p>
      </div>
      <div class="panel reveal"><div class="lbl">ON — STRATEGY · DESIGN · TECH</div></div>
    </div>
  </section>
  <section class="sec line-top">
    <div class="wrap">
      <div class="reveal"><div class="eyebrow" data-t="values_eyebrow"></div><h2 class="h2" data-t="values_title"></h2></div>
      <div class="values" id="values"></div>
    </div>
  </section>
  <section class="sec line-top">
    <div class="wrap">
      <div class="reveal"><div class="eyebrow" data-t="process_eyebrow"></div><h2 class="h2" data-t="process_title"></h2></div>
      <div class="steps" id="stepsAbout"></div>
    </div>
  </section>
</div>

<!-- ============ SERVICES ============ -->
<div class="page" id="page-services">
  <div class="wrap">
    <div class="eyebrow" data-t="svc_eyebrow"></div>
    <h1 class="h1" data-t="svc_title"></h1>
    <p class="lead" data-t="svc_lead"></p>
    <div class="svc-list" id="svcList"></div>
    <div class="cta-band reveal" style="margin-top:110px">
      <h2 class="h2" data-t="cta_title"></h2>
      <p data-t="cta_text"></p>
      <a class="btn solid" href="#contact"><span data-t="cta_btn"></span><span class="arr">→</span></a>
    </div>
  </div>
</div>

<!-- ============ PORTFOLIO ============ -->
<div class="page" id="page-portfolio">
  <div class="wrap">
    <div class="eyebrow" data-t="port_eyebrow"></div>
    <h1 class="h1" data-t="port_title"></h1>
    <p class="lead" data-t="port_lead"></p>
    <div class="filters" id="filters"></div>
    <div class="works" id="works"></div>
  </div>
</div>

<!-- ============ PRICING ============ -->
<div class="page" id="page-pricing">
  <div class="wrap">
    <div class="eyebrow" data-t="price_eyebrow"></div>
    <h1 class="h1" data-t="price_title"></h1>
    <p class="lead" data-t="price_lead"></p>
    <div class="tiers" id="tiers"></div>
    <p class="pricing-note" data-t="price_note"></p>
  </div>
</div>

<!-- ============ CONTACT ============ -->
<div class="page" id="page-contact">
  <div class="wrap">
    <div class="eyebrow" data-t="contact_eyebrow"></div>
    <h1 class="h1" data-t="contact_title"></h1>
    <p class="lead" data-t="contact_lead"></p>
    <div class="contact-grid">
      <div class="cinfo reveal">
        <div><small data-t="c_mail"></small><a href="mailto:omedbrifki12345@gmail.com">omedbrifki12345@gmail.com</a></div>
        <div><small data-t="c_phone"></small><a href="tel:+4917631250077">+49 176 31250077</a></div>
        <div><small data-t="c_wa"></small><a href="#" class="wa-link" data-wa="1">WhatsApp: +49 176 31250077</a></div>
        <div><small data-t="c_addr"></small><p>Jüterbog</p></div>
        <div class="socials" style="display:none">
          <a href="#" title="Instagram">IG</a><a href="#" title="LinkedIn">IN</a><a href="#" title="YouTube">YT</a><a href="#" title="Facebook">FB</a>
        </div>
      </div>
      <form class="cf reveal" id="cform" novalidate>
        <div class="field"><input id="fn" name="name" placeholder=" " required><label for="fn" data-t="f_name"></label></div>
        <div class="field"><input id="fe" name="email" type="email" placeholder=" " required><label for="fe" data-t="f_email"></label></div>
        <div class="field"><input id="fc" name="company" placeholder=" "><label for="fc" data-t="f_company"></label></div>
        <div class="field"><select id="fs" name="service" required><option value=""></option></select><label for="fs" data-t="f_service"></label></div>
        <div class="field full"><textarea id="fm" name="message" placeholder=" " required></textarea><label for="fm" data-t="f_msg"></label></div>
        <label class="consent full"><input type="checkbox" id="fk" required><span data-t="f_consent"></span></label>
        <div class="full" style="display:flex;gap:18px;align-items:center;flex-wrap:wrap">
          <button class="btn solid" type="submit"><span data-t="f_send"></span><span class="arr">→</span></button>
          <a class="btn wa" href="#" data-wa="1"><span data-t="f_wa"></span></a>
        </div>
        <div class="full msg" id="cmsg" aria-live="polite"></div>
      </form>
    </div>
  </div>
</div>

<!-- ============ IMPRESSUM ============ -->
<div class="page" id="page-impressum">
  <div class="wrap legal">
    <div class="eyebrow">Rechtliches</div>
    <h1 class="h1">Impressum</h1>
    <h3>Angaben gemäß § 5 DDG</h3>
    <p>Omeed Nadhmi<br>ON-Digitalagentur.de<br>[Straße und Hausnummer]<br>[PLZ] Jüterbog<br>Deutschland</p>
    <h3>Kontakt</h3>
    <p>Telefon: +49 176 31250077<br>E-Mail: omedbrifki12345@gmail.com</p>
    <h3>Umsatzsteuer-ID</h3>
    <p>Umsatzsteuer-Identifikationsnummer gemäß § 27 a UStG: [USt-IdNr., falls vorhanden]</p>
    <h3>Verantwortlich für den Inhalt</h3>
    <p>Omeed Nadhmi, Anschrift wie oben</p>
    <h3>Haftung für Inhalte</h3>
    <p>Als Diensteanbieter sind wir für eigene Inhalte auf diesen Seiten nach den allgemeinen Gesetzen verantwortlich. Zur Haftung für fremde Inhalte, zu Links auf externe Seiten und zum Urheberrecht gelten die gesetzlichen Bestimmungen.</p>
    <p style="color:var(--muted);font-size:13px;margin-top:40px">Hinweis: Platzhalter in eckigen Klammern vor Veröffentlichung ausfüllen und das Impressum rechtlich prüfen lassen.</p>
  </div>
</div>

<!-- ============ DATENSCHUTZ ============ -->
<div class="page" id="page-datenschutz">
  <div class="wrap legal">
    <div class="eyebrow">Rechtliches</div>
    <h1 class="h1">Datenschutz</h1>
    <h3>1. Verantwortlicher</h3>
    <p>Omeed Nadhmi, ON-Digitalagentur.de, [Straße und Hausnummer], [PLZ] Jüterbog, E-Mail: omedbrifki12345@gmail.com</p>
    <h3>2. Kontaktformular und E-Mail</h3>
    <p>Wenn du uns über das Kontaktformular schreibst, öffnet sich dein E-Mail-Programm mit deiner Nachricht. Die Nachricht wird von dort an uns gesendet. Diese Seite speichert deine Eingaben nicht. Wir verwenden deine Angaben ausschließlich zur Bearbeitung deiner Anfrage.</p>
    <h3>3. WhatsApp</h3>
    <p>Über den WhatsApp-Button wirst du zu WhatsApp weitergeleitet. Dort gelten die Datenschutzhinweise von WhatsApp.</p>
    <h3>4. Schriftarten</h3>
    <p>Diese Seite lädt Schriftarten von Google Fonts. Dabei wird deine IP-Adresse an Google übertragen.</p>
    <h3>5. Hosting</h3>
    <p>Hosting-Anbieter: [Name und Anschrift des Hosting-Anbieters]</p>
    <h3>6. Deine Rechte</h3>
    <p>Du hast das Recht auf Auskunft, Berichtigung, Löschung und Einschränkung der Verarbeitung deiner personenbezogenen Daten sowie auf Widerspruch. Wende dich dazu an die oben genannte E-Mail-Adresse. Außerdem kannst du dich bei einer Datenschutz-Aufsichtsbehörde beschweren.</p>
    <p style="color:var(--muted);font-size:13px;margin-top:40px">Hinweis: Platzhalter ausfüllen und die Datenschutzerklärung rechtlich prüfen lassen.</p>
  </div>
</div>

</main>

<!-- ============ FOOTER ============ -->
<footer>
  <div class="wrap">
    <div class="fgrid">
      <div>
        <div class="logo"><i>ON-Digitalagentur.de</i></div>
        <p style="margin-top:20px;max-width:340px;color:var(--muted)" data-t="foot_text"></p>
      </div>
      <div>
        <h4 data-t="foot_nav"></h4>
        <a href="#home" data-route="home" data-t="nav_home"></a>
        <a href="#about" data-route="about" data-t="nav_about"></a>
        <a href="#services" data-route="services" data-t="nav_services"></a>
        <a href="#portfolio" data-route="portfolio" data-t="nav_portfolio"></a>
        <a href="#pricing" data-route="pricing" data-t="nav_pricing"></a>
        <a href="#contact" data-route="contact" data-t="nav_contact"></a>
      </div>
      <div>
        <h4 data-t="foot_contact"></h4>
        <a href="mailto:omedbrifki12345@gmail.com">omedbrifki12345@gmail.com</a>
        <a href="tel:+4917631250077">+49 176 31250077</a>
        <p>Jüterbog</p>
        
      </div>
    </div>
    <div class="fbottom">
      <span>© <span id="year"></span> ON-Digitalagentur.de</span>
      <span><a href="#impressum" style="display:inline" data-t="legal_imprint"></a> · <a href="#datenschutz" style="display:inline" data-t="legal_privacy"></a></span>
    </div>
  </div>
</footer>

<a class="wa-float" href="#" data-wa="1" aria-label="WhatsApp">
  <svg viewBox="0 0 24 24"><path d="M12 2a10 10 0 0 0-8.6 15.1L2 22l5-1.3A10 10 0 1 0 12 2zm5.6 14.3c-.2.6-1.3 1.2-1.8 1.2-.5.1-1 .2-3.4-.7-2.9-1.2-4.7-4.1-4.9-4.3-.1-.2-1.2-1.6-1.2-3s.7-2.1 1-2.4c.2-.3.5-.3.7-.3h.5c.2 0 .4 0 .6.5.2.5.8 1.9.9 2 .1.2.1.4 0 .6-.1.2-.2.4-.3.5l-.5.6c-.2.2-.3.4-.1.7.2.3.9 1.5 2 2.4 1.4 1.2 2.5 1.6 2.9 1.8.3.1.5.1.7-.1.2-.2.8-.9 1-1.2.2-.3.4-.3.7-.2l2.2 1c.3.1.5.2.6.4.1.2.1.8-.1 1.4z"/></svg>
</a>

<script>
/* ============ CONFIG – hier deine Daten eintragen ============ */
const CONFIG = {
  email: 'omedbrifki12345@gmail.com',
  whatsapp: '4917631250077',           // Nummer mit Ländervorwahl, ohne + und Leerzeichen
  phone: '+49 176 31250077'
};

/* ============ TEXTE DE / EN ============ */
const T = {
ar:{
  nav_home:'الرئيسية', nav_about:'من نحن', nav_services:'الخدمات', nav_portfolio:'الأعمال', nav_pricing:'الباقات', nav_contact:'تواصل', nav_cta:'ابدأ مشروعاً',
  home_eyebrow:'وكالة رقمية متكاملة', home_title:['نحن نصمّم.','نحن نطوّر.','نحن نساعد الشركات على النمو.'],
  home_sub:'أفكار إبداعية وتقنيات حديثة وحلول رقمية، كل شيء من مصدر واحد.', home_cta1:'ابدأ مشروعاً', home_cta2:'استكشف الخدمات', scroll:'مرّر',
  svc_eyebrow:'الخدمات', teaser_title:'كل ما يحتاجه حضورك الرقمي.', all_services:'كل الخدمات',
  about_eyebrow:'عن ON', home_about_title:'احضر باحترافية. انمُ على الإنترنت.', home_about_text:'ON وكالة رقمية متكاملة تساعد الشركات على الظهور باحترافية أكبر والنمو عبر الإنترنت. الاستراتيجية والتصميم والتقنية من فريق واحد.',
  stat_services:'خدمات', stat_contact:'جهة اتصال واحدة', stat_lang:'لغات',
  process_eyebrow:'طريقة العمل', process_title:'هكذا نعمل.',
  cta_eyebrow:'جاهز؟', cta_title:'دعنا نناقش مشروعك القادم.', cta_text:'أخبرنا عن شركتك. نرد خلال 24 ساعة.', cta_btn:'اطلب الآن',
  about_title:'وكالة للشركات التي تطمح إلى المزيد.', about_lead:'نجمع الإبداع بالتقنية والاستراتيجية. هدفنا أن يبدو حضورك الرقمي بقوة حضورك في الواقع.',
  about_s1_title:'شريك واحد لكل شيء.', about_s1_text:'لا تحتاج إلى تنسيق عشرة مزودين. من الهوية والموقع إلى الإعلانات والأتمتة، نتولى كل شيء بخطة واضحة وتواصل صريح.',
  values_eyebrow:'قيمنا', values_title:'ما نؤمن به.',
  v1_t:'الوضوح', v1_d:'نقول ما نفعله ونفعل ما نقوله. بلا مصطلحات معقدة.',
  v2_t:'الجودة', v2_d:'كل تفصيلة مهمة، من البكسل إلى العملية خلفه.',
  v3_t:'النمو', v3_d:'نقيس النجاح بنتائجك، لا بالأرقام الشكلية.',
  p1_t:'التعارف', p1_d:'نستمع ونفهم أهدافك وجمهورك وميزانيتك.',
  p2_t:'الفكرة', p2_d:'استراتيجية وتصميم وخارطة طريق واضحة بمراحل محددة.',
  p3_t:'التنفيذ', p3_d:'نبني ونصمم ونختبر حتى يكتمل كل شيء.',
  p4_t:'النمو', p4_d:'الإطلاق والتحليل والتحسين المستمر.',
  svc_title:'خدماتنا', svc_lead:'تسعة تخصصات، وكالة واحدة. نقدم خدمات منفردة أو باقات كاملة.',
  port_eyebrow:'الأعمال', port_title:'مشاريع مختارة', port_lead:'مجموعة من أعمالنا. استبدل هذه العناصر بمشاريعك الحقيقية.',
  f_all:'الكل', f_web:'موقع', f_brand:'هوية', f_social:'تواصل اجتماعي', f_shop:'متجر إلكتروني', f_video:'فيديو',
  price_eyebrow:'الباقات', price_title:'شفاف. واضح. مرن.', price_lead:'اختر باقة كنقطة انطلاق. يمكن تعديل كل مشروع حسب احتياجك.', price_note:'جميع الأسعار غير شاملة ضريبة القيمة المضافة. الأسعار أمثلة فقط، والعرض النهائي يُعد بعد المحادثة.',
  pk1:'البداية', pk1_for:'للمستقلين والشركات الناشئة', pk1_p:'من 990 €',
  pk2:'النمو', pk2_for:'للشركات التي تريد أن تُرى', pk2_p:'من 2,490 €', pk2_badge:'الأكثر طلباً',
  pk3:'المؤسسات', pk3_for:'للشركات ذات الأهداف الكبيرة', pk3_p:'حسب الطلب',
  pk_cta:'اطلب الباقة', pk_cta2:'حدد موعد مكالمة',
  pk1_f:['موقع (حتى 5 صفحات)','تحسين أساسي لمحركات البحث','تصميم متجاوب','نموذج تواصل'],
  pk2_f:['موقع حتى 12 صفحة','الهوية والشعار','بداية التواصل الاجتماعي','أساسيات تحسين محركات البحث','استفسارات مؤتمتة'],
  pk3_f:['كل ما في باقة النمو','متجر إلكتروني','تسويق مستمر','أتمتة بالذكاء الاصطناعي','مسؤول تواصل مخصص'],
  contact_eyebrow:'تواصل', contact_title:'اكتب لنا.', contact_lead:'أخبرنا باختصار عن مشروعك. نرد عادة خلال يوم عمل واحد.',
  c_mail:'البريد الإلكتروني', c_phone:'الهاتف', c_wa:'واتساب', c_addr:'العنوان',
  f_name:'الاسم', f_email:'البريد الإلكتروني', f_company:'الشركة', f_service:'الخدمة', f_msg:'رسالتك',
  f_consent:'قرأت سياسة الخصوصية وأوافق على معالجة بياناتي للرد على استفساري.',
  f_send:'إرسال الطلب', f_wa:'راسلنا عبر واتساب',
  err_req:'يرجى تعبئة جميع الحقول المطلوبة.', err_mail:'يرجى إدخال بريد إلكتروني صحيح.', err_consent:'يرجى الموافقة على سياسة الخصوصية.',
  sent:'شكراً! سيفتح برنامج البريد لديك مع رسالتك. إن لم يحدث ذلك، راسلنا مباشرة على',
  foot_text:'وكالة رقمية للشركات التي تريد أن تبدو محترفة وتنمو عبر الإنترنت.',
  foot_nav:'التنقل', foot_contact:'تواصل', legal_imprint:'البيانات القانونية', legal_privacy:'الخصوصية',
  wa_text:'مرحباً ON، أود معرفة المزيد عن خدماتكم.',
  svcs:[
    ['تطوير المواقع','مواقع سريعة وحديثة تحقق النتائج وتبدو مثالية على كل جهاز.'],
    ['الهوية والتصميم الشعاري','علامة تجارية قوية بشعار وألوان وخطوط يتذكرها الناس.'],
    ['إدارة التواصل الاجتماعي','تخطيط ومحتوى وإدارة المجتمع على القنوات التي يستخدمها عملاؤك.'],
    ['التصميم الجرافيكي','عروض تقديمية ومواد تسويقية ومطبوعات بمعايير تصميم عالية.'],
    ['مونتاج الفيديو','قص وحركة وترجمات للريلز والإعلانات والأفلام التعريفية.'],
    ['تحسين محركات البحث (SEO)','ظهور أفضل في Google عبر تحسين تقني ومحتوى.'],
    ['التسويق الرقمي','حملات وإعلانات ومسارات تحقق استفسارات قابلة للقياس.'],
    ['أتمتة بالذكاء الاصطناعي','عمليات واستفسارات وتقارير تعمل بسرعة وموثوقية أكبر بالذكاء الاصطناعي.'],
    ['المتاجر الإلكترونية','متاجر مع ربط الدفع وإدارة المنتجات ورحلة عميل واضحة.']
  ],
  projects:[
    ['web','موقع','مشروع ألفا','موقع للشركات'],
    ['brand','الهوية','مشروع بيتا','شعار وهوية علامة'],
    ['shop','متجر إلكتروني','مشروع غاما','متجر إلكتروني'],
    ['social','تواصل اجتماعي','مشروع دلتا','نظام محتوى'],
    ['video','فيديو','مشروع إبسيلون','فيلم تعريفي'],
    ['web','موقع','مشروع زيتا','صفحة هبوط وتحسين SEO']
  ]
},
fa:{
  nav_home:'خانه', nav_about:'درباره ما', nav_services:'خدمات', nav_portfolio:'نمونه‌کارها', nav_pricing:'بسته‌ها', nav_contact:'تماس', nav_cta:'شروع پروژه',
  home_eyebrow:'آژانس دیجیتال کامل', home_title:['ما طراحی می‌کنیم.','ما توسعه می‌دهیم.','ما شرکت‌ها را به رشد می‌رسانیم.'],
  home_sub:'ایده‌های خلاق، فناوری مدرن و راه‌حل‌های دیجیتال، همه از یک منبع.', home_cta1:'شروع پروژه', home_cta2:'کشف خدمات', scroll:'اسکرول',
  svc_eyebrow:'خدمات', teaser_title:'هرآنچه حضور دیجیتال شما نیاز دارد.', all_services:'همه خدمات',
  about_eyebrow:'درباره ON', home_about_title:'حرفه‌ای دیده شوید. آنلاین رشد کنید.', home_about_text:'ON یک آژانس دیجیتال کامل است که به شرکت‌ها کمک می‌کند حرفه‌ای‌تر ظاهر شوند، آنلاین بهتر دیده شوند و رشد کنند. استراتژی، طراحی و فناوری از یک تیم.',
  stat_services:'خدمات', stat_contact:'نقطه تماس', stat_lang:'زبان',
  process_eyebrow:'روند کار', process_title:'ما چگونه کار می‌کنیم.',
  cta_eyebrow:'آماده‌اید؟', cta_title:'بیایید درباره پروژه بعدی‌تان صحبت کنیم.', cta_text:'از شرکتتان بگویید. ظرف ۲۴ ساعت پاسخ می‌دهیم.', cta_btn:'همین حالا درخواست دهید',
  about_title:'آژانسی برای شرکت‌هایی که بیشتر می‌خواهند.', about_lead:'ما خلاقیت را با فناوری و استراتژی ترکیب می‌کنیم. هدف این است که حضور آنلاین شما به اندازه حضور واقعی‌تان قدرتمند باشد.',
  about_s1_title:'یک شریک برای همه چیز.', about_s1_text:'لازم نیست با ده ارائه‌دهنده هماهنگ کنید. از برند و وب‌سایت تا تبلیغات و اتوماسیون، همه چیز را با یک برنامه روشن و ارتباط صادقانه مدیریت می‌کنیم.',
  values_eyebrow:'ارزش‌ها', values_title:'به چه چیزی باور داریم.',
  v1_t:'شفافیت', v1_d:'آنچه می‌گوییم انجام می‌دهیم و آنچه انجام می‌دهیم می‌گوییم. بدون اصطلاحات پیچیده.',
  v2_t:'کیفیت', v2_d:'هر جزئیات مهم است، از پیکسل تا فرایند پشت آن.',
  v3_t:'رشد', v3_d:'موفقیت را با نتایج شما می‌سنجیم، نه با اعداد ظاهری.',
  p1_t:'آشنایی', p1_d:'گوش می‌دهیم و اهداف، مخاطبان و بودجه شما را درک می‌کنیم.',
  p2_t:'مفهوم', p2_d:'استراتژی، طراحی و نقشه راه روشن با مراحل مشخص.',
  p3_t:'اجرا', p3_d:'می‌سازیم، طراحی می‌کنیم و آزمایش می‌کنیم تا همه چیز کامل شود.',
  p4_t:'رشد', p4_d:'راه‌اندازی، تحلیل و بهینه‌سازی مداوم.',
  svc_title:'خدمات ما', svc_lead:'۹ تخصص، یک آژانس. خدمات جداگانه یا بسته‌های کامل رزرو کنید.',
  port_eyebrow:'نمونه‌کارها', port_title:'پروژه‌های منتخب', port_lead:'گزیده‌ای از کارهای ما. این نمونه‌ها را با پروژه‌های واقعی جایگزین کنید.',
  f_all:'همه', f_web:'وب‌سایت', f_brand:'برند', f_social:'شبکه‌های اجتماعی', f_shop:'فروشگاه آنلاین', f_video:'ویدیو',
  price_eyebrow:'بسته‌ها', price_title:'شفاف. روشن. انعطاف‌پذیر.', price_lead:'یک بسته را به‌عنوان نقطه شروع انتخاب کنید. هر پروژه قابل تنظیم است.', price_note:'همه قیمت‌ها به‌علاوه مالیات بر ارزش افزوده. این قیمت‌ها نمونه هستند و پیشنهاد نهایی پس از گفتگو تهیه می‌شود.',
  pk1:'شروع', pk1_for:'برای فریلنسرها و استارتاپ‌ها', pk1_p:'از 990 €',
  pk2:'رشد', pk2_for:'برای شرکت‌هایی که می‌خواهند دیده شوند', pk2_p:'از 2,490 €', pk2_badge:'محبوب‌ترین',
  pk3:'سازمانی', pk3_for:'برای شرکت‌ها با اهداف بزرگ', pk3_p:'سفارشی',
  pk_cta:'درخواست بسته', pk_cta2:'رزرو تماس تلفنی',
  pk1_f:['وب‌سایت (تا ۵ صفحه)','سئوی پایه','طراحی واکنش‌گرا','فرم تماس'],
  pk2_f:['وب‌سایت تا ۱۲ صفحه','برند و لوگو','شروع شبکه‌های اجتماعی','اصول سئو','درخواست‌های خودکار'],
  pk3_f:['هر آنچه در بسته رشد است','فروشگاه آنلاین','بازاریابی مستمر','اتوماسیون با هوش مصنوعی','مسئول اختصاصی'],
  contact_eyebrow:'تماس', contact_title:'به ما بنویسید.', contact_lead:'کمی درباره پروژه‌تان بگویید. معمولاً ظرف یک روز کاری پاسخ می‌دهیم.',
  c_mail:'ایمیل', c_phone:'تلفن', c_wa:'واتساپ', c_addr:'نشانی',
  f_name:'نام', f_email:'ایمیل', f_company:'شرکت', f_service:'خدمت', f_msg:'پیام شما',
  f_consent:'سیاست حفظ حریم خصوصی را خوانده‌ام و با پردازش اطلاعاتم برای پاسخ به درخواستم موافقم.',
  f_send:'ارسال درخواست', f_wa:'پیام در واتساپ',
  err_req:'لطفاً همه فیلدهای الزامی را پر کنید.', err_mail:'لطفاً یک ایمیل معتبر وارد کنید.', err_consent:'لطفاً سیاست حریم خصوصی را بپذیرید.',
  sent:'متشکریم! برنامه ایمیل شما با پیامتان باز می‌شود. اگر باز نشد، مستقیم به این آدرس بنویسید:',
  foot_text:'آژانس دیجیتال برای شرکت‌هایی که می‌خواهند حرفه‌ای باشند و آنلاین رشد کنند.',
  foot_nav:'ناوبری', foot_contact:'تماس', legal_imprint:'اطلاعات قانونی', legal_privacy:'حریم خصوصی',
  wa_text:'سلام ON، می‌خواهم بیشتر درباره خدماتتان بدانم.',
  svcs:[
    ['توسعه وب‌سایت','وب‌سایت‌های سریع و مدرن که نتیجه می‌دهند و روی هر دستگاهی بی‌نقص به نظر می‌رسند.'],
    ['برندینگ و طراحی لوگو','برندی قوی با لوگو، رنگ و تایپوگرافی که در ذهن می‌ماند.'],
    ['مدیریت شبکه‌های اجتماعی','برنامه‌ریزی، محتوا و مدیریت جامعه در کانال‌هایی که مشتریان شما استفاده می‌کنند.'],
    ['طراحی گرافیک','ارائه‌ها، مواد تبلیغاتی و چاپ با استاندارد طراحی بالا.'],
    ['تدوین ویدیو','برش، موشن و زیرنویس برای ریلز، تبلیغات و فیلم‌های برند.'],
    ['سئو و بهینه‌سازی موتورهای جستجو','دیده شدن بیشتر در گوگل با بهینه‌سازی فنی و محتوایی.'],
    ['بازاریابی دیجیتال','کمپین‌ها، تبلیغات و قیف‌هایی که درخواست‌های قابل اندازه‌گیری می‌آورند.'],
    ['اتوماسیون با هوش مصنوعی','فرایندها، درخواست‌ها و گزارش‌هایی که با هوش مصنوعی سریع‌تر و مطمئن‌تر کار می‌کنند.'],
    ['فروشگاه‌های آنلاین و تجارت الکترونیک','فروشگاه با اتصال پرداخت، مدیریت محصول و مسیر مشتری شفاف.']
  ],
  projects:[
    ['web','وب‌سایت','پروژه آلفا','وب‌سایت شرکتی'],
    ['brand','برند','پروژه بتا','لوگو و هویت برند'],
    ['shop','تجارت الکترونیک','پروژه گاما','فروشگاه آنلاین'],
    ['social','شبکه‌های اجتماعی','پروژه دلتا','سیستم محتوا'],
    ['video','ویدیو','پروژه اپسیلون','فیلم برند'],
    ['web','وب‌سایت','پروژه زتا','صفحه فرود و سئو']
  ]
},
ku:{
  nav_home:'Serrûpel', nav_about:'Derbarê me', nav_services:'Xizmet', nav_portfolio:'Portfolio', nav_pricing:'Pakêt', nav_contact:'Têkilî', nav_cta:'Projeyê dest pê bike',
  home_eyebrow:'Ajansa dîjîtal a temam', home_title:['Em dizayn dikin.','Em pêşve dibin.','Em pargîdaniyan pêş dixin.'],
  home_sub:'Ramanên afirîner, teknolojiya nûjen û çareseriyên dîjîtal, hemû ji yek dest.', home_cta1:'Projeyê dest pê bike', home_cta2:'Xizmetan bibîne', scroll:'BİGERÎNE',
  svc_eyebrow:'Xizmet', teaser_title:'Her tiştê ku hebûna we hewce dike.', all_services:'Hemû xizmet',
  about_eyebrow:'Derbarê ON', home_about_title:'Bi profesyonel xuya bikin. Li serhêl mezin bibin.', home_about_text:'ON ajansek dîjîtal a temam e ku alîkariya pargîdaniyan dike ku profesyoneltir xuya bikin, li serhêl zêdetir bên dîtin û mezin bibin. Stratêjî, dizayn û teknolojî ji yek tîmê tên.',
  stat_services:'Xizmet', stat_contact:'Kesê hevdîtinê', stat_lang:'Ziman',
  process_eyebrow:'Pêvajo', process_title:'Em çawa dixebitin.',
  cta_eyebrow:'Amade ye?', cta_title:'Em li ser projeya we ya paşerojê biaxivin.', cta_text:'Derbarê pargîdaniya xwe de bêjin. Em di nav 24 saetan de bersiv didin.', cta_btn:'Niha daxwaz bikin',
  about_title:'Ajansek ji bo pargîdaniyên ku bêtir dixwazin.', about_lead:'Em afirînertiyê bi teknolojî û stratêjiyê re digihînin hev. Armanca me ew e ku hebûna we ya serhêl bi qasî ya rastîn bi hêz be.',
  about_s1_title:'Hevalekî ji bo her tiştî.', about_s1_text:'Ne hewce ye ku hûn bi deh peydakeran re hevrêz bikin. Ji marka û malperê heta reklam û otomasyonê, em her tiştî bi planekê zelal û ragihandinek rast birêve dibin.',
  values_eyebrow:'Nirx', values_title:'Em bi çi bawer dikin.',
  v1_t:'Zelaliyê', v1_d:'Em dibêjin çi dikin û dikin çi dibêjin. Bê zimanê teknîkî.',
  v2_t:'Kalîte', v2_d:'Her hûrgul girîng e, ji pîksel heta pêvajoya li paş.',
  v3_t:'Mezinbûn', v3_d:'Em serkeftinê bi encamên we dipîvin, ne bi jimareyên xapînok.',
  p1_t:'Naskirin', p1_d:'Em guhdarî dikin û armanc, koma armanc û budceya we fêm dikin.',
  p2_t:'Têgeh', p2_d:'Stratêjî, dizayn û rêyek zelal bi qonaxên diyarkirî.',
  p3_t:'Pêkanîn', p3_d:'Em ava dikin, dizayn dikin û ceribandinê dikin heta her tişt rast tê.',
  p4_t:'Mezinbûn', p4_d:'Destpêkirin, şopandin û xweşkirina berdewam.',
  svc_title:'Xizmetên me', svc_lead:'Neh beş, yek ajans. Xizmetên cuda an pakêtên tevahî bihêlin.',
  port_eyebrow:'Portfolio', port_title:'Projeyên hilbijartî', port_lead:'Hilbijartinek ji karên me. Van nimûneyan bi projeyên rastîn biguherînin.',
  f_all:'Hemû', f_web:'Malper', f_brand:'Marka', f_social:'Medyaya civakî', f_shop:'Dikana serhêl', f_video:'Vîdeo',
  price_eyebrow:'Pakêt', price_title:'Zelal. Eşkere. Nermik.', price_lead:'Pakêtekê wekî destpêkê hilbijêrin. Her proje dikare were sererastkirin.', price_note:'Hemû biha bi TAX (VAT) ve ne. Ev nimûne ne; pêşniyara dawî piştî axaftinê tê amadekirin.',
  pk1:'Destpêk', pk1_for:'Ji bo serbixwe û startupan', pk1_p:'ji 990 €',
  pk2:'Mezinbûn', pk2_for:'Ji bo pargîdaniyên ku dixwazin bên dîtin', pk2_p:'ji 2.490 €', pk2_badge:'Herî populer',
  pk3:'Enterprise', pk3_for:'Ji bo pargîdaniyên bi armancên mezin', pk3_p:'Taybet',
  pk_cta:'Pakêt bixwaze', pk_cta2:'Telefonê bi rêkeve',
  pk1_f:['Malper (heta 5 rûpel)','SEO ya bingehîn','Dizayna responsive','Formê têkiliyê'],
  pk2_f:['Malper heta 12 rûpel','Marka & logo','Destpêka medyaya civakî','Bingehên SEO','Daxwazên otomatîk'],
  pk3_f:['Her tiştê di Mezinbûnê de','Dikana serhêl & e-commerce','Marketing a berdewam','Otomasyona AI','Kesê hevdîtinê yê taybet'],
  contact_eyebrow:'Têkilî', contact_title:'Bo me binivîsin.', contact_lead:'Bi kurtî derbarê projeya xwe de bêjin. Bi gelemperî di rojekê de bersiv didin.',
  c_mail:'E-nav', c_phone:'Telefon', c_wa:'WhatsApp', c_addr:'Navnîşan',
  f_name:'Nav', f_email:'E-nav', f_company:'Pargîdanî', f_service:'Xizmet', f_msg:'Peyama we',
  f_consent:'Min polîtîka nepenîtiyê xwend û razîm ku daneyên min ji bo bersivdana daxwaza min werin bikaranîn.',
  f_send:'Daxwazê bişîne', f_wa:'Di WhatsApp de binivîse',
  err_req:'Ji kerema xwe hemû qadên pêdivî dagirin.', err_mail:'Ji kerema xwe e-navek rast binivîse.', err_consent:'Ji kerema xwe polîtîka nepenîtiyê qebûl bike.',
  sent:'Spas! Bernameya e-navê ya we bi peyama we vedibe. Eger vebû, rasterast binivîse:',
  foot_text:'Ajansa dîjîtal ji bo pargîdaniyên ku dixwazin profesyonel bin û li serhêl mezin bibin.',
  foot_nav:'Navîgasyon', foot_contact:'Têkilî', legal_imprint:'Impressum', legal_privacy:'Nepenîtî',
  wa_text:'Silav ON, ez dixwazim zêdetir li ser xizmetên we bizanim.',
  svcs:[
    ['Pêşxistina malperê','Malperên bilez û nûjen ku difiroşin û li her amûrekê bi awayekî bêkêmasî xuya dikin.'],
    ['Branding û dizayna logo','Markeyek bi hêz bi logo, reng û tîpografî ku mirov bi bîr tîne.'],
    ['Rêvebirina medyaya civakî','Plan, naverok û lênihêrîna civakê li ser kanalên ku mişteriyên we bikar tînin.'],
    ['Dizayna grafîkî','Pêşkêşî, materyalên reklamê û çapkirin bi standardeke bilind.'],
    ['Montaja vîdeoyê','Birîn, tevgerî û binnivîs ji bo reels, reklam û fîlmên markê.'],
    ['SEO û xweşkirina gerokan','Xuyabûna zêdetir li Google bi xweşkirina teknîkî û naverokî.'],
    ['Marketing a dîjîtal','Kampanya, reklam û qonaxên ku daxwazên pîvandî tînin.'],
    ['Otomasyona AI','Pêvajo, daxwaz û raporên ku bi AI bi lez û pêbawer dixebitin.'],
    ['Dikanên serhêl û e-commerce','Dikan bi girêdana tezmînatê, rêveberiya hilberan û rêyeke zelal ji bo mişterî.']
  ],
  projects:[
    ['web','Malper','Projeya Alpha','Malpera pargîdanî'],
    ['brand','Marka','Projeya Beta','Logo & nasnameya markê'],
    ['shop','E-commerce','Projeya Gamma','Dikana serhêl'],
    ['social','Medyaya civakî','Projeya Delta','Pergala naverokê'],
    ['video','Vîdeo','Projeya Epsilon','Fîlma markê'],
    ['web','Malper','Projeya Zeta','Rûpela glanînê & SEO']
  ]
},
de:{
  nav_home:'Start', nav_about:'Über uns', nav_services:'Leistungen', nav_portfolio:'Portfolio', nav_pricing:'Pakete', nav_contact:'Kontakt', nav_cta:'Projekt starten',
  home_eyebrow:'Full-Service-Digitalagentur', home_title:['Wir gestalten.','Wir entwickeln.','Wir bringen Unternehmen weiter.'],
  home_sub:'Kreative Ideen, moderne Technologien und digitale Lösungen – alles aus einer Hand.',
  home_cta1:'Projekt starten', home_cta2:'Leistungen entdecken', scroll:'SCROLLEN',
  svc_eyebrow:'Leistungen', teaser_title:'Alles, was dein Auftritt braucht.', all_services:'Alle Leistungen',
  about_eyebrow:'Über ON', home_about_title:'Professionell auftreten. Online wachsen.',
  home_about_text:'ON ist eine Full-Service-Digitalagentur, die Unternehmen dabei unterstützt, professioneller aufzutreten, online sichtbarer zu werden und zu wachsen. Strategie, Design und Technik kommen bei uns aus einer Hand.',
  stat_services:'Leistungen', stat_contact:'Ansprechpartner', stat_lang:'Sprachen',
  process_eyebrow:'Ablauf', process_title:'So arbeiten wir.',
  cta_eyebrow:'Bereit?', cta_title:'Lass uns dein nächstes Projekt besprechen.', cta_text:'Erzähl uns von deinem Unternehmen. Wir melden uns innerhalb von 24 Stunden.', cta_btn:'Jetzt anfragen',
  about_title:'Eine Agentur für Unternehmen, die mehr wollen.',
  about_lead:'Wir verbinden Kreativität mit Technik und Strategie. Unser Ziel: dass Unternehmen online so wirken, wie sie offline sind.',
  about_s1_title:'Ein Ansprechpartner für alles.',
  about_s1_text:'Du musst nicht zehn Dienstleister koordinieren. Von der Marke über die Website bis zur Werbung und Automatisierung betreuen wir alles aus einer Hand, mit einem klaren Plan und ehrlicher Kommunikation.',
  values_eyebrow:'Werte', values_title:'Woran wir glauben.',
  v1_t:'Klarheit', v1_d:'Wir sagen, was wir tun, und tun, was wir sagen. Ohne Fachchinesisch.',
  v2_t:'Qualität', v2_d:'Jedes Detail zählt, vom Pixel bis zum Prozess im Hintergrund.',
  v3_t:'Wachstum', v3_d:'Wir messen Erfolg an deinen Ergebnissen, nicht an Eitelkeit.',
  p1_t:'Kennenlernen', p1_d:'Wir hören zu und verstehen Ziele, Zielgruppe und Budget.',
  p2_t:'Konzept', p2_d:'Strategie, Design und ein klarer Fahrplan mit festen Meilensteinen.',
  p3_t:'Umsetzung', p3_d:'Wir bauen, gestalten und testen, bis alles sitzt.',
  p4_t:'Wachstum', p4_d:'Launch, Auswertung und laufende Optimierung.',
  svc_title:'Unsere Leistungen', svc_lead:'Neun Disziplinen, eine Agentur. Wir bieten einzelne Leistungen oder komplette Pakete an.',
  port_eyebrow:'Portfolio', port_title:'Ausgewählte Projekte', port_lead:'Eine Auswahl unserer Arbeiten. Ersetze diese Platzhalter durch echte Projekte.',
  f_all:'Alle', f_web:'Website', f_brand:'Branding', f_social:'Social Media', f_shop:'E-Commerce', f_video:'Video',
  price_eyebrow:'Pakete', price_title:'Transparent. Klar. Flexibel.', price_lead:'Wähle ein Paket als Startpunkt. Jedes Projekt lässt sich individuell anpassen.',
  price_note:'Alle Preise zzgl. MwSt. Die Angebote sind Beispiele und werden nach Gespräch individuell erstellt.',
  pk1:'Start', pk1_for:'Für Selbstständige und Start-ups', pk1_p:'ab 990 €',
  pk2:'Wachstum', pk2_for:'Für Unternehmen, die sichtbar werden wollen', pk2_p:'ab 2.490 €', pk2_badge:'Beliebteste Wahl',
  pk3:'Enterprise', pk3_for:'Für Unternehmen mit großen Zielen', pk3_p:'Individuell',
  pk_cta:'Paket anfragen', pk_cta2:'Gespräch vereinbaren',
  pk1_f:['Website (bis 5 Seiten)','Basis-SEO','Responsive Design','Kontaktformular'],
  pk2_f:['Website bis 12 Seiten','Branding & Logo','Social-Media-Start','SEO-Grundlagen','Automatisierte Anfragen'],
  pk3_f:['Alles aus Wachstum','Online-Shop & E-Commerce','Laufendes Marketing','KI-Automatisierung','Eigener Ansprechpartner'],
  contact_eyebrow:'Kontakt', contact_title:'Schreib uns.', contact_lead:'Erzähl uns kurz von deinem Projekt. Wir antworten meist innerhalb eines Werktags.',
  c_mail:'E-Mail', c_phone:'Telefon', c_wa:'WhatsApp', c_addr:'Adresse',
  f_name:'Name', f_email:'E-Mail', f_company:'Unternehmen', f_service:'Leistung', f_msg:'Deine Nachricht',
  f_consent:'Ich habe die Datenschutzerklärung gelesen und stimme der Verarbeitung meiner Angaben zur Beantwortung meiner Anfrage zu.',
  f_send:'Anfrage senden', f_wa:'Per WhatsApp schreiben',
  err_req:'Bitte fülle alle Pflichtfelder aus.', err_mail:'Bitte gib eine gültige E-Mail-Adresse ein.', err_consent:'Bitte stimme der Datenschutzerklärung zu.',
  sent:'Danke! Dein Mail-Programm öffnet sich mit deiner Nachricht. Falls nicht, schreib uns direkt an',
  foot_text:'Digitalagentur für Unternehmen, die professionell auftreten und online wachsen wollen.',
  foot_nav:'Navigation', foot_contact:'Kontakt', legal_imprint:'Impressum', legal_privacy:'Datenschutz',
  wa_text:'Hallo ON, ich möchte gern mehr über eure Leistungen erfahren.',
  svcs:[
    ['Website-Entwicklung','Schnelle, moderne Websites, die verkaufen und auf jedem Gerät perfekt aussehen.'],
    ['Branding und Logo-Design','Eine starke Marke mit Logo, Farben und Typografie, die im Kopf bleibt.'],
    ['Social-Media-Management','Planung, Content und Community-Betreuung auf den Kanälen, die deine Kunden nutzen.'],
    ['Grafikdesign','Präsentationen, Werbemittel und Drucksachen mit hohem gestalterischem Anspruch.'],
    ['Videobearbeitung','Schnitt, Motion und Untertitel für Reels, Werbung und Imagefilme.'],
    ['SEO und Suchmaschinenoptimierung','Mehr Sichtbarkeit bei Google durch technische und inhaltliche Optimierung.'],
    ['Digitales Marketing','Kampagnen, Anzeigen und Funnels, die messbar Anfragen bringen.'],
    ['KI-Automatisierung','Prozesse, Anfragen und Auswertungen, die mit KI schneller und zuverlässiger laufen.'],
    ['Online-Shops und E-Commerce','Shops mit Zahlungsanbindung, Produktpflege und klarer Customer Journey.']
  ],
  projects:[
    ['web','Website','Projekt Alpha','Corporate-Website'],
    ['brand','Branding','Projekt Beta','Logo & Markenidentität'],
    ['shop','E-Commerce','Projekt Gamma','Online-Shop'],
    ['social','Social Media','Projekt Delta','Content-System'],
    ['video','Video','Projekt Epsilon','Imagefilm'],
    ['web','Website','Projekt Zeta','Landingpage & SEO']
  ]
},
en:{
  nav_home:'Home', nav_about:'About', nav_services:'Services', nav_portfolio:'Portfolio', nav_pricing:'Packages', nav_contact:'Contact', nav_cta:'Start a project',
  home_eyebrow:'Full-service digital agency', home_title:['We design.','We build.','We help companies grow.'],
  home_sub:'Creative ideas, modern technology and digital solutions – all from one hand.',
  home_cta1:'Start a project', home_cta2:'Explore services', scroll:'SCROLL',
  svc_eyebrow:'Services', teaser_title:'Everything your presence needs.', all_services:'All services',
  about_eyebrow:'About ON', home_about_title:'Look professional. Grow online.',
  home_about_text:'ON is a full-service digital agency that helps companies look more professional, become more visible online and grow. Strategy, design and technology come from one team.',
  stat_services:'Services', stat_contact:'Point of contact', stat_lang:'Languages',
  process_eyebrow:'Process', process_title:'How we work.',
  cta_eyebrow:'Ready?', cta_title:'Let’s talk about your next project.', cta_text:'Tell us about your company. We reply within 24 hours.', cta_btn:'Request now',
  about_title:'An agency for companies that want more.',
  about_lead:'We combine creativity with technology and strategy. Our goal: your online presence should look as strong as your business in person.',
  about_s1_title:'One partner for everything.',
  about_s1_text:'You don’t need to coordinate ten providers. From brand and website to advertising and automation, we handle it all with one clear plan and honest communication.',
  values_eyebrow:'Values', values_title:'What we believe in.',
  v1_t:'Clarity', v1_d:'We say what we do and do what we say. No jargon.',
  v2_t:'Quality', v2_d:'Every detail counts, from the pixel to the process behind it.',
  v3_t:'Growth', v3_d:'We measure success by your results, not by vanity metrics.',
  p1_t:'Discovery', p1_d:'We listen and understand your goals, audience and budget.',
  p2_t:'Concept', p2_d:'Strategy, design and a clear roadmap with fixed milestones.',
  p3_t:'Execution', p3_d:'We build, design and test until everything fits.',
  p4_t:'Growth', p4_d:'Launch, analysis and ongoing optimisation.',
  svc_title:'Our services', svc_lead:'Nine disciplines, one agency. Book single services or complete packages.',
  port_eyebrow:'Portfolio', port_title:'Selected projects', port_lead:'A selection of our work. Replace these placeholders with real projects.',
  f_all:'All', f_web:'Website', f_brand:'Branding', f_social:'Social Media', f_shop:'E-Commerce', f_video:'Video',
  price_eyebrow:'Packages', price_title:'Transparent. Clear. Flexible.', price_lead:'Choose a package as a starting point. Every project can be adjusted.',
  price_note:'All prices plus VAT. Examples only; final quotes are made individually after a conversation.',
  pk1:'Start', pk1_for:'For freelancers and start-ups', pk1_p:'from €990',
  pk2:'Growth', pk2_for:'For companies that want to be seen', pk2_p:'from €2,490', pk2_badge:'Most popular',
  pk3:'Enterprise', pk3_for:'For companies with big goals', pk3_p:'Custom',
  pk_cta:'Request package', pk_cta2:'Book a call',
  pk1_f:['Website (up to 5 pages)','Basic SEO','Responsive design','Contact form'],
  pk2_f:['Website up to 12 pages','Branding & logo','Social media start','SEO basics','Automated enquiries'],
  pk3_f:['Everything in Growth','Online shop & e-commerce','Ongoing marketing','AI automation','Dedicated contact person'],
  contact_eyebrow:'Contact', contact_title:'Write to us.', contact_lead:'Tell us briefly about your project. We usually reply within one working day.',
  c_mail:'Email', c_phone:'Phone', c_wa:'WhatsApp', c_addr:'Address',
  f_name:'Name', f_email:'Email', f_company:'Company', f_service:'Service', f_msg:'Your message',
  f_consent:'I have read the privacy policy and agree that my details are processed to answer my enquiry.',
  f_send:'Send enquiry', f_wa:'Message on WhatsApp',
  err_req:'Please fill in all required fields.', err_mail:'Please enter a valid email address.', err_consent:'Please accept the privacy policy.',
  sent:'Thanks! Your mail app will open with your message. If not, write to us directly at',
  foot_text:'Digital agency for companies that want to look professional and grow online.',
  foot_nav:'Navigation', foot_contact:'Contact', legal_imprint:'Imprint', legal_privacy:'Privacy',
  wa_text:'Hi ON, I would like to learn more about your services.',
  svcs:[
    ['Website Development','Fast, modern websites that convert and look flawless on every device.'],
    ['Branding & Logo Design','A strong brand with logo, colours and typography that people remember.'],
    ['Social Media Management','Planning, content and community care on the channels your customers use.'],
    ['Graphic Design','Presentations, marketing material and print with a high design standard.'],
    ['Video Editing','Cuts, motion and subtitles for reels, ads and brand films.'],
    ['SEO & Search Optimisation','More visibility on Google through technical and content optimisation.'],
    ['Digital Marketing','Campaigns, ads and funnels that deliver measurable enquiries.'],
    ['AI Automation','Processes, enquiries and reporting that run faster and more reliably with AI.'],
    ['Online Shops & E-Commerce','Shops with payment integration, product care and a clear customer journey.']
  ],
  projects:[
    ['web','Website','Project Alpha','Corporate website'],
    ['brand','Branding','Project Beta','Logo & brand identity'],
    ['shop','E-Commerce','Project Gamma','Online shop'],
    ['social','Social Media','Project Delta','Content system'],
    ['video','Video','Project Epsilon','Brand film'],
    ['web','Website','Project Zeta','Landing page & SEO']
  ]
}
};

/* ============ STATE ============ */
let lang = 'de';
let filter = 'all';
const t = k => (T[lang][k] ?? T.de[k]);
const ROUTES = ['home','about','services','portfolio','pricing','contact','impressum','datenschutz'];

/* ============ RENDER ============ */
function renderAll(){
  document.documentElement.lang = lang;
  document.documentElement.dir = (lang === 'ar' || lang === 'fa') ? 'rtl' : 'ltr';
  document.querySelectorAll('[data-t]').forEach(el => {
    const v = t(el.dataset.t);
    if (typeof v === 'string') el.textContent = v;
  });
  // hero title with word-split animation
  const words = t('home_title');
  document.getElementById('heroTitle').innerHTML = words.map((w,i) =>
    `<span class="word"><span class="${i===2?'grad':''}" style="transition-delay:${i*0.12}s">${w}</span></span>`).join(' ');
  // marquee
  const items = t('svcs').map(s => `<span>${s[0]}</span>`).join('');
  document.getElementById('marqueeHome').innerHTML = items + items;
  // service cards
  const cardHTML = (s,i) => `
    <div class="card reveal">
      <div class="num">0${i+1}</div>
      <h3>${s[0]}</h3>
      <p>${s[1]}</p>
      <div class="ico"><svg width="16" height="16" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.5"><path d="M5 12h14M13 6l6 6-6 6"/></svg></div>
    </div>`;
  document.getElementById('teaserGrid').innerHTML = t('svcs').slice(0,6).map(cardHTML).join('');
  document.getElementById('svcList').innerHTML = t('svcs').map(cardHTML).join('');
  // process steps
  const steps = [[t('p1_t'),t('p1_d')],[t('p2_t'),t('p2_d')],[t('p3_t'),t('p3_d')],[t('p4_t'),t('p4_d')]];
  const stepHTML = steps.map((s,i)=>`<div class="step reveal"><div class="n">0${i+1}</div><h4>${s[0]}</h4><p>${s[1]}</p></div>`).join('');
  document.getElementById('stepsHome').innerHTML = stepHTML;
  document.getElementById('stepsAbout').innerHTML = stepHTML;
  // values
  document.getElementById('values').innerHTML = [[t('v1_t'),t('v1_d')],[t('v2_t'),t('v2_d')],[t('v3_t'),t('v3_d')]]
    .map(v=>`<div class="value reveal"><h3>${v[0]}</h3><p>${v[1]}</p></div>`).join('');
  // filters + works
  const fl = [['all','f_all'],['web','f_web'],['brand','f_brand'],['social','f_social'],['shop','f_shop'],['video','f_video']];
  document.getElementById('filters').innerHTML = fl.map(([k,key]) =>
    `<button data-filter="${k}" class="${filter===k?'on':''}">${t(key)}</button>`).join('');
  const hues = ['#2a2d33','#1d2024','#34373e','#1a1c20','#2b2f36','#24272c'];
  document.getElementById('works').innerHTML = t('projects').map((p,i)=>`
    <article class="work reveal" data-cat="${p[0]}">
      <div class="bg" style="background:radial-gradient(circle at ${30+i*8}% ${25+i*5}%,#585e67 0%,${hues[i]} 45%,#050505 100%)"></div>
      <div class="shade"></div>
      <div class="info"><div class="tag">${p[1]}</div><h3>${p[2]}</h3><div class="note">${p[3]}</div></div>
    </article>`).join('');
  applyFilter();
  // pricing
  const tiers = [
    {n:t('pk1'),f:t('pk1_for'),p:t('pk1_p'),list:t('pk1_f'),cta:t('pk_cta'),feat:false},
    {n:t('pk2'),f:t('pk2_for'),p:t('pk2_p'),list:t('pk2_f'),cta:t('pk_cta'),feat:true,badge:t('pk2_badge')},
    {n:t('pk3'),f:t('pk3_for'),p:t('pk3_p'),list:t('pk3_f'),cta:t('pk_cta2'),feat:false}
  ];
  document.getElementById('tiers').innerHTML = tiers.map(x=>`
    <div class="tier reveal ${x.feat?'feat':''}" ${x.badge?`data-badge="${x.badge}"`:''}>
      <h3>${x.n}</h3><p class="for">${x.f}</p>
      <div class="price">${x.p}</div>
      <ul>${x.list.map(li=>`<li>${li}</li>`).join('')}</ul>
      <a class="btn ${x.feat?'solid':'line'}" href="#contact"><span>${x.cta}</span><span class="arr">→</span></a>
    </div>`).join('');
  // contact service select
  const sel = document.getElementById('fs');
  const cur = sel.value;
  sel.innerHTML = '<option value=""></option>' + t('svcs').map(s=>`<option>${s[0]}</option>`).join('');
  sel.value = cur;
  // whatsapp links
  document.querySelectorAll('[data-wa]').forEach(a => a.href = waLink());
  revealObserve();
}

function waLink(){
  return `https://wa.me/${CONFIG.whatsapp}?text=${encodeURIComponent(t('wa_text'))}`;
}

function applyFilter(){
  document.querySelectorAll('.work').forEach(w => {
    const show = filter==='all' || w.dataset.cat===filter;
    w.classList.toggle('hide', !show);
  });
}

/* ============ ROUTING ============ */
function route(){
  let r = (location.hash || '#home').slice(1);
  if (!ROUTES.includes(r)) r = 'home';
  document.querySelectorAll('.page').forEach(p => p.classList.toggle('active', p.id === 'page-'+r));
  document.querySelectorAll('nav.main a').forEach(a => a.classList.toggle('active', a.dataset.route === r));
  document.getElementById('mobileMenu').classList.remove('open');
  document.getElementById('burger').classList.remove('open');
  window.scrollTo({top:0, behavior:'instant'});
  revealObserve(true);
  document.title = r === 'home' ? 'ON-Digitalagentur.de' : 'ON-Digitalagentur.de – ' + (T[lang]['nav_'+r] || '');
}
window.addEventListener('hashchange', route);

/* ============ REVEAL ON SCROLL ============ */
let io;
function revealObserve(reset){
  if (!io){
    io = new IntersectionObserver(es => es.forEach(e => {
      if (e.isIntersecting){ e.target.classList.add('in'); io.unobserve(e.target); }
    }), { threshold: 0.12 });
  }
  const page = document.querySelector('.page.active');
  if (!page) return;
  page.querySelectorAll('.reveal').forEach((el,i) => {
    if (reset && !el.classList.contains('in')) {}
    el.style.transitionDelay = ((i % 4) * 80) + 'ms';
    if (!el.classList.contains('in')) io.observe(el);
  });
}

/* ============ HEADER SCROLL ============ */
const header = document.querySelector('header');
addEventListener('scroll', () => header.classList.toggle('scrolled', scrollY > 40), {passive:true});

/* ============ MENU ============ */
document.getElementById('burger').addEventListener('click', e => {
  e.currentTarget.classList.toggle('open');
  document.getElementById('mobileMenu').classList.toggle('open');
});

/* ============ LANG ============ */
document.querySelectorAll('.lang button').forEach(b => b.addEventListener('click', () => {
  lang = b.dataset.lang;
  document.querySelectorAll('.lang button').forEach(x => x.classList.toggle('on', x===b));
  renderAll();
  document.getElementById('cmsg').textContent = '';
}));

/* ============ FILTER ============ */
document.getElementById('filters').addEventListener('click', e => {
  const b = e.target.closest('button'); if (!b) return;
  filter = b.dataset.filter;
  document.querySelectorAll('#filters button').forEach(x => x.classList.toggle('on', x===b));
  applyFilter();
});

/* ============ MAGNETIC BUTTONS ============ */
document.querySelectorAll('.btn').forEach(btn => {
  btn.addEventListener('pointermove', e => {
    if (matchMedia('(hover:none)').matches) return;
    const r = btn.getBoundingClientRect();
    const x = (e.clientX - r.left - r.width/2) * 0.18;
    const y = (e.clientY - r.top - r.height/2) * 0.25;
    btn.style.transform = `translate(${x}px,${y}px)`;
  });
  btn.addEventListener('pointerleave', () => btn.style.transform = '');
});

/* ============ FORM ============ */
const form = document.getElementById('cform');
const msg = document.getElementById('cmsg');
form.addEventListener('submit', e => {
  e.preventDefault();
  let ok = true;
  form.querySelectorAll('.field').forEach(f => f.classList.remove('error'));
  const req = [['fn'],['fe'],['fm']];
  req.forEach(([id]) => {
    const el = document.getElementById(id);
    if (!el.value.trim()){ el.parentElement.classList.add('error'); ok = false; }
  });
  const mail = document.getElementById('fe').value.trim();
  if (mail && !/^[^\s@]+@[^\s@]+\.[^\s@]+$/.test(mail)){
    document.getElementById('fe').parentElement.classList.add('error'); msg.textContent = t('err_mail'); return;
  }
  if (!ok){ msg.textContent = t('err_req'); return; }
  if (!document.getElementById('fk').checked){ msg.textContent = t('err_consent'); return; }
  const name = document.getElementById('fn').value.trim();
  const company = document.getElementById('fc').value.trim();
  const service = document.getElementById('fs').value || '—';
  const text = document.getElementById('fm').value.trim();
  const body = `Name: ${name}\nE-Mail: ${mail}\nUnternehmen: ${company || '—'}\nLeistung: ${service}\n\n${text}`;
  const subject = `Anfrage von ${name} – ${service}`;
  location.href = `mailto:${CONFIG.email}?subject=${encodeURIComponent(subject)}&body=${encodeURIComponent(body)}`;
  msg.innerHTML = `${t('sent')} <a href="mailto:${CONFIG.email}" style="color:#fff;text-decoration:underline">${CONFIG.email}</a>`;
  form.reset();
});
form.querySelectorAll('input,textarea,select').forEach(el => el.addEventListener('input', () => el.parentElement.classList.remove('error')));

/* ============ MISC ============ */
document.getElementById('year').textContent = new Date().getFullYear();
document.querySelector('.wa-float').href = waLink();

/* ============ INIT ============ */
renderAll();
route();
</script>
</body>
</html>
