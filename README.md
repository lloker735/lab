<!DOCTYPE html>
<html lang="ru">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>ContentLab — бронирование съёмочных залов</title>
<link href="https://cdn.jsdelivr.net/npm/bootstrap@5.3.3/dist/css/bootstrap.min.css" rel="stylesheet">
<link href="https://cdn.jsdelivr.net/npm/bootstrap-icons@1.11.3/font/bootstrap-icons.css" rel="stylesheet">
<script src="https://cdn.jsdelivr.net/npm/chart.js@4.4.1/dist/chart.umd.min.js"></script>
<style>
  :root{
    --bg:#e9e9e7; --paper:#f2f2f0; --ink:#0d0d0d; --ink-2:#2a2a2a;
    --muted:#6b6b6b; --line:#0d0d0d; --red:#ff3b1f; --red-dark:#e02d13; --radius:14px;
  }
  *{box-sizing:border-box}
  html,body{background:var(--bg)}
  body{color:var(--ink); font-family:'Helvetica Neue',Arial,'Segoe UI',sans-serif;
    -webkit-font-smoothing:antialiased; min-height:100vh; padding:18px}
  a{color:var(--ink); text-decoration:none}
  .frame{background:var(--paper); border:1px solid var(--line); border-radius:var(--radius);
    box-shadow:0 30px 60px rgba(0,0,0,.25), 0 2px 0 rgba(0,0,0,.08); overflow:hidden;
    min-height:calc(100vh - 36px); position:relative}

  .site-head{display:grid; grid-template-columns:auto 1fr auto; align-items:center;
    gap:20px; padding:18px 24px; border-bottom:1px solid rgba(13,13,13,.15)}
  .head-left{display:flex; align-items:center; gap:28px}
  .plus1{font-weight:700; font-size:1.1rem; letter-spacing:-.02em}
  .head-nav{display:flex; gap:22px; align-items:center; flex-wrap:wrap}
  .head-nav a, .head-nav button{font-size:.66rem; font-weight:600; letter-spacing:.12em;
    text-transform:uppercase; color:var(--ink); background:none; border:none; padding:0;
    cursor:pointer; position:relative}
  .head-nav a:hover, .head-nav button:hover{color:var(--red)}
  .head-nav a::after{content:''; position:absolute; left:0; bottom:-4px; width:0; height:1px;
    background:var(--red); transition:width .25s ease}
  .head-nav a:hover::after{width:100%}
  .head-right{display:flex; align-items:center; gap:14px}
  .dots{display:flex; gap:5px}
  .dots i{width:7px; height:7px; border-radius:50%; background:var(--ink); display:block; opacity:.85}
  .btn-red{background:var(--red); color:#fff; border:1px solid var(--ink); font-size:.66rem;
    font-weight:700; letter-spacing:.1em; text-transform:uppercase; padding:9px 16px;
    border-radius:999px; cursor:pointer; transition:transform .18s ease, background .18s ease}
  .btn-red:hover{background:var(--red-dark); transform:translateY(-2px); color:#fff}
  .btn-ghost{background:transparent; color:var(--ink); border:1px solid var(--ink);
    font-size:.66rem; font-weight:700; letter-spacing:.1em; text-transform:uppercase;
    padding:9px 16px; border-radius:999px; cursor:pointer; transition:background .18s ease,
    color .18s ease, transform .18s ease}
  .btn-ghost:hover{background:var(--ink); color:#fff; transform:translateY(-2px)}

  .hero{position:relative; padding:26px 24px 26px}
  .hero-grid{display:grid; grid-template-columns:1fr 1.15fr; gap:0; min-height:520px; position:relative}
  .hero-left{display:flex; flex-direction:column; justify-content:space-between; padding:10px 24px 24px 0}
  .eyebrow{font-size:.6rem; font-weight:700; letter-spacing:.14em; text-transform:uppercase;
    color:var(--muted); margin-bottom:14px}
  .eyebrow-grid{display:grid; grid-template-columns:1fr 1fr; gap:18px; max-width:520px}
  .eyebrow-grid p{font-size:.66rem; line-height:1.55; color:var(--ink-2); margin:0; letter-spacing:.02em}
  .giant{font-size:clamp(5rem, 15vw, 11rem); line-height:.82; font-weight:800;
    letter-spacing:-.06em; margin:0; color:var(--ink)}
  .giant .dot{color:var(--red)}
  .num100{font-size:clamp(2.4rem,5vw,3.6rem); font-weight:800; letter-spacing:-.04em;
    line-height:1; display:flex; align-items:center; gap:8px}
  .num100 .dash{width:34px; height:4px; background:var(--ink); display:inline-block}
  .num100 small{font-size:.55rem; letter-spacing:.18em; font-weight:600; color:var(--muted);
    margin-left:8px; text-transform:uppercase}
  .hero-right{position:relative; display:flex; align-items:flex-end; justify-content:flex-end}
  .red-block{background:var(--red); width:100%; height:58%; border-radius:2px; position:relative; margin-top:auto}
  .hero-photo{position:absolute; right:4%; bottom:0; height:86%; width:auto; aspect-ratio:3/4;
    max-width:46%; background-size:cover; background-position:center; background-repeat:no-repeat;
    filter:grayscale(1) contrast(1.15); border-radius:2px; background-color:#2a2a2a}
  .photo-label{position:absolute; right:10px; top:28%; writing-mode:vertical-rl;
    font-size:.58rem; font-weight:700; letter-spacing:.2em; text-transform:uppercase;
    color:var(--ink); background:rgba(242,242,240,.85); padding:10px 6px;
    border:1px solid rgba(13,13,13,.25)}
  .arrow-btn{position:absolute; left:0; bottom:0; width:44px; height:44px; background:var(--ink);
    color:#fff; border:none; display:flex; align-items:center; justify-content:center;
    font-size:1rem; cursor:pointer; transition:transform .18s ease, background .18s ease}
  .arrow-btn:hover{background:var(--red); transform:translate(3px,-3px)}
  .slide-info{position:absolute; left:14px; bottom:58px; color:#fff; max-width:300px}
  .slide-info h3{font-size:1.05rem; font-weight:800; letter-spacing:-.02em; margin:0 0 4px}
  .slide-info p{font-size:.64rem; line-height:1.5; margin:0 0 8px; opacity:.95}
  .slide-info .price{display:inline-block; background:var(--ink); color:#fff; font-size:.6rem;
    font-weight:700; letter-spacing:.1em; text-transform:uppercase; padding:6px 10px}
  .slide-controls{position:absolute; left:14px; bottom:14px; display:flex; gap:6px; align-items:center}
  .slide-controls button{width:30px; height:30px; border:1px solid #fff; background:rgba(13,13,13,.35);
    color:#fff; display:flex; align-items:center; justify-content:center; cursor:pointer;
    transition:background .18s ease}
  .slide-controls button:hover{background:var(--ink)}
  .slide-dots{display:flex; gap:5px; margin-left:6px}
  .slide-dots i{width:8px; height:8px; border-radius:50%; background:rgba(255,255,255,.6);
    cursor:pointer; display:block; transition:background .2s}
  .slide-dots i.on{background:var(--red)}

  .page{display:none}
  .page.active{display:block; animation:fadeUp .35s ease}
  @keyframes fadeUp{from{opacity:0; transform:translateY(10px)}to{opacity:1; transform:translateY(0)}}
  .content-pad{padding:32px 24px 40px}
  .page-title{font-size:clamp(2rem,5vw,3.4rem); font-weight:800; letter-spacing:-.05em;
    line-height:.95; margin:0 0 6px}
  .page-title .dot{color:var(--red)}
  .page-sub{font-size:.68rem; letter-spacing:.12em; text-transform:uppercase; color:var(--muted); margin-bottom:26px}
  .panel{background:#fff; border:1px solid var(--line); border-radius:2px; padding:26px}
  .form-label{font-size:.62rem; font-weight:700; letter-spacing:.12em; text-transform:uppercase; margin-bottom:6px}
  .form-control, .form-select{background:var(--paper); border:1px solid var(--ink); border-radius:2px;
    color:var(--ink); font-size:.8rem; padding:10px 12px; transition:border-color .2s ease,
    box-shadow .2s ease, background .2s ease}
  .form-control:focus, .form-select:focus{background:#fff; border-color:var(--red);
    box-shadow:0 0 0 2px rgba(255,59,31,.2); color:var(--ink)}
  .form-control::placeholder{color:#9a9a9a; opacity:1}
  .form-select option{background:#fff; color:var(--ink)}
  .invalid-feedback{font-size:.66rem; color:var(--red-dark)}
  .is-invalid{border-color:var(--red) !important; animation:shake .3s}
  @keyframes shake{0%,100%{transform:translateX(0)}25%{transform:translateX(-4px)}75%{transform:translateX(4px)}}
  .btn-main{width:100%; background:var(--ink); color:#fff; border:1px solid var(--ink);
    font-size:.7rem; font-weight:700; letter-spacing:.14em; text-transform:uppercase;
    padding:13px 18px; cursor:pointer; border-radius:2px; transition:background .2s ease, transform .18s ease}
  .btn-main:hover{background:var(--red); border-color:var(--red); transform:translateY(-2px)}
  .btn-main:disabled{opacity:.6; cursor:default; transform:none}
  .link-under{font-size:.68rem; letter-spacing:.06em; text-transform:uppercase; color:var(--ink);
    border-bottom:1px solid var(--ink); padding-bottom:1px; transition:color .2s ease, border-color .2s ease}
  .link-under:hover{color:var(--red); border-color:var(--red)}

  .toast-wrap{position:fixed; top:26px; right:26px; z-index:3000; display:flex; flex-direction:column; gap:8px}
  .app-toast{background:var(--ink); color:#fff; font-size:.7rem; letter-spacing:.08em;
    text-transform:uppercase; padding:12px 16px; border-left:4px solid var(--red);
    box-shadow:0 10px 30px rgba(0,0,0,.25); animation:slideIn .3s ease; min-width:220px}
  .app-toast.err{background:var(--red)}
  .app-toast.ok{border-left-color:var(--ink); background:var(--ink)}
  @keyframes slideIn{from{opacity:0; transform:translateX(30px)}to{opacity:1; transform:translateX(0)}}
  .spin{display:inline-block; width:.8rem; height:.8rem; border:2px solid rgba(255,255,255,.4);
    border-top-color:#fff; border-radius:50%; animation:sp .6s linear infinite; margin-right:6px; vertical-align:-1px}
  @keyframes sp{to{transform:rotate(360deg)}}

  .bk-card{background:#fff; border:1px solid var(--line); border-radius:2px; padding:18px;
    height:100%; display:flex; flex-direction:column; transition:transform .2s ease, box-shadow .2s ease}
  .bk-card:hover{transform:translateY(-4px); box-shadow:0 14px 30px rgba(0,0,0,.12)}
  .bk-card h5{font-size:.95rem; font-weight:800; letter-spacing:-.02em; margin:0}
  .bk-meta{font-size:.66rem; color:var(--muted); letter-spacing:.04em; margin:2px 0}
  .status-badge{font-size:.56rem; font-weight:700; letter-spacing:.12em; text-transform:uppercase;
    padding:4px 8px; border:1px solid var(--ink); border-radius:999px; white-space:nowrap}
  .st-new{background:var(--red); color:#fff; border-color:var(--red)}
  .st-scheduled{background:var(--ink); color:#fff}
  .st-completed{background:#fff; color:var(--ink)}
  .st-cancelled{background:#fff; color:var(--red); border-color:var(--red); text-decoration:line-through}

  .kpi{background:#fff; border:1px solid var(--line); border-radius:2px; padding:16px;
    transition:background .2s ease, color .2s ease}
  .kpi:hover{background:var(--ink); color:#fff}
  .kpi:hover .kpi-label{color:#bbb}
  .kpi:hover .kpi-ico{color:var(--red)}
  .kpi .num{font-size:2rem; font-weight:800; letter-spacing:-.04em; line-height:1}
  .kpi-label{font-size:.58rem; font-weight:700; letter-spacing:.12em; text-transform:uppercase;
    color:var(--muted); margin-top:6px}
  .kpi-ico{font-size:1.1rem; color:var(--red)}
  .chart-box{background:#fff; border:1px solid var(--line); padding:14px; height:100%}
  .chart-box h6{font-size:.6rem; font-weight:700; letter-spacing:.12em; text-transform:uppercase; margin:0 0 8px}
  .filter-bar{background:#fff; border:1px solid var(--line); padding:14px; margin-bottom:14px}
  .filter-bar .form-control, .filter-bar .form-select{padding:7px 10px; font-size:.72rem}
  .table-dark-custom{width:100%; border-collapse:collapse; font-size:.74rem; background:#fff}
  .table-dark-custom thead th{font-size:.56rem; font-weight:700; letter-spacing:.12em;
    text-transform:uppercase; text-align:left; padding:10px 12px; border-bottom:1px solid var(--ink); color:var(--muted)}
  .table-dark-custom td{padding:10px 12px; border-bottom:1px solid rgba(13,13,13,.12); vertical-align:middle}
  .table-dark-custom tr:hover td{background:#fafafa}
  .view-toggle button{background:#fff; border:1px solid var(--ink); color:var(--ink);
    font-size:.6rem; font-weight:700; letter-spacing:.1em; text-transform:uppercase;
    padding:7px 12px; cursor:pointer}
  .view-toggle button.active{background:var(--ink); color:#fff}

  .site-foot{border-top:1px solid var(--line); padding:22px 24px; display:grid;
    grid-template-columns:1.2fr 1fr 1fr; gap:20px; font-size:.66rem; letter-spacing:.04em}
  .site-foot h6{font-size:.6rem; font-weight:700; letter-spacing:.14em; text-transform:uppercase; margin:0 0 8px}
  .site-foot a{border-bottom:1px solid rgba(13,13,13,.3)}
  .site-foot a:hover{color:var(--red); border-color:var(--red)}
  .foot-brand{font-size:1.4rem; font-weight:800; letter-spacing:-.05em; margin:0 0 6px}
  .foot-brand .dot{color:var(--red)}

  .modal-content-custom{background:var(--paper); border:1px solid var(--ink); border-radius:2px; color:var(--ink)}
  .stars i{cursor:pointer; color:var(--ink); font-size:1.4rem; transition:transform .15s ease}
  .stars i:hover{transform:scale(1.15)}
  .stars i.filled{color:var(--red)}

  .cal-grid{display:grid; grid-template-columns:repeat(7,1fr); gap:4px}
  .cal-cell{background:#fff; border:1px solid rgba(13,13,13,.15); padding:6px; border-radius:2px;
    min-height:72px; font-size:.6rem; position:relative}
  .cal-cell.busy{background:rgba(255,59,31,.08); border-color:var(--red)}
  .cal-cell .day{font-weight:800; font-size:.62rem; margin-bottom:2px}
  .cal-cell .slot{font-size:.52rem; color:var(--muted); display:block}
  .cal-cell .slot.busy{color:var(--red-dark)}

  .notif-btn{position:relative; background:none; border:none; color:var(--ink); font-size:1.1rem; cursor:pointer}
  .notif-badge{position:absolute; top:-6px; right:-8px; background:var(--red); color:#fff;
    font-size:.5rem; font-weight:800; padding:2px 5px; border-radius:999px; min-width:16px; text-align:center}
  .notif-panel{position:absolute; right:0; top:36px; width:320px; max-width:90vw; background:#fff;
    border:1px solid var(--ink); border-radius:2px; box-shadow:0 20px 40px rgba(0,0,0,.2);
    z-index:2500; display:none}
  .notif-panel.open{display:block}
  .notif-item{padding:10px 12px; border-bottom:1px solid rgba(13,13,13,.1); font-size:.7rem}
  .notif-item.unread{background:rgba(255,59,31,.06); font-weight:600}
  .notif-item small{display:block; color:var(--muted); font-weight:400; margin-top:3px}

  @media (max-width:768px){
    body{padding:10px}
    .site-head{grid-template-columns:1fr auto; padding:14px 16px; gap:10px}
    .head-left{gap:14px}
    .head-nav{gap:12px; flex-wrap:wrap}
    .hero{padding:16px 16px 20px}
    .hero-grid{grid-template-columns:1fr; min-height:auto}
    .hero-left{padding:0 0 16px}
    .eyebrow-grid{grid-template-columns:1fr; gap:8px}
    .giant{font-size:5.6rem; margin:8px 0}
    .hero-right{min-height:380px}
    .red-block{height:52%}
    .hero-photo{height:88%; right:0; max-width:62%; aspect-ratio:4/5}
    .content-pad{padding:22px 16px 30px}
    .site-foot{grid-template-columns:1fr; gap:16px; padding:20px 16px}
    .slide-info{max-width:200px; bottom:60px}
    .photo-label{display:none}
    .toast-wrap{top:14px; right:14px; left:14px}
    .cal-grid{grid-template-columns:repeat(2,1fr)}
    .cal-cell{min-height:64px}
  }
</style>
</head>
<body>

<div class="toast-wrap" id="toastWrap"></div>

<div class="frame">

  <header class="site-head">
    <div class="head-left">
      <div class="plus1">+1</div>
      <nav class="head-nav" id="navLinks"></nav>
    </div>
    <div></div>
    <div class="head-right">
      <div class="dots"><i></i><i></i><i></i></div>
      <div style="position:relative">
        <button class="notif-btn" id="notifBtn" title="Уведомления">
          <i class="bi bi-bell"></i>
          <span class="notif-badge" id="notifBadge" style="display:none">0</span>
        </button>
        <div class="notif-panel" id="notifPanel"></div>
      </div>
    </div>
  </header>

  <section id="page-home" class="page active">
    <div class="hero">
      <div class="hero-grid">
        <div class="hero-left">
          <div>
            <div class="eyebrow">ContentLab — портал бронирования съёмочных залов</div>
            <div class="eyebrow-grid">
              <p>Три локации для фото- и видеоконтента: циклорама, неоновая комната, интерьерный зал.</p>
              <p>Выберите зал, дату и время съёмки — заявка поступит администратору для подтверждения.</p>
            </div>
          </div>
          <h1 class="giant">lab<span class="dot">.</span></h1>
          <div class="num100">
            <span class="dash"></span>
            <span id="slideNum">01</span>
            <small>/ 03</small>
          </div>
        </div>

        <div class="hero-right">
          <div class="red-block" id="redBlock">
            <div class="slide-info" id="slideInfo"></div>
            <div class="slide-controls">
              <button id="prevSlide" aria-label="Назад"><i class="bi bi-arrow-left"></i></button>
              <button id="nextSlide" aria-label="Вперёд"><i class="bi bi-arrow-right"></i></button>
              <div class="slide-dots" id="slideDots"></div>
            </div>
            <button class="arrow-btn" id="heroBook" aria-label="Забронировать"><i class="bi bi-arrow-right"></i></button>
          </div>
          <div class="hero-photo" id="heroPhoto"></div>
          <div class="photo-label">Материалы &amp; Съёмка — 2025</div>
        </div>
      </div>
    </div>

    <div class="content-pad" style="padding-top:0">
      <h2 class="page-title" style="font-size:2rem">Отзывы<span class="dot">.</span></h2>
      <div class="page-sub">Одобренные администратором</div>
      <div id="homeReviews" class="row g-3 mb-4"></div>

      <div class="modal fade" id="hallInfoModal" tabindex="-1">
        <div class="modal-dialog modal-dialog-centered modal-lg">
          <div class="modal-content modal-content-custom" id="hallInfoContent"></div>
        </div>
      </div>
    </div>
  </section>

  <section id="page-register" class="page">
    <div class="content-pad">
      <div class="row justify-content-center">
        <div class="col-12 col-md-9 col-lg-7">
          <h2 class="page-title">Новый пользователь<span class="dot">.</span></h2>
          <div class="page-sub">Регистрация в портале ContentLab</div>
          <div class="panel">
            <form id="registerForm" novalidate>
              <div class="row g-3">
                <div class="col-12">
                  <label class="form-label">Уникальный логин</label>
                  <input class="form-control" name="login" placeholder="studio_user (латиница и цифры, ≥ 6)" autocomplete="username">
                  <div class="invalid-feedback" data-err="login"></div>
                </div>
                <div class="col-12">
                  <label class="form-label">Пароль</label>
                  <input type="password" class="form-control" name="password" placeholder="минимум 8 символов" autocomplete="new-password">
                  <div class="invalid-feedback" data-err="password"></div>
                </div>
                <div class="col-12">
                  <label class="form-label">ФИО</label>
                  <input class="form-control" name="full_name" placeholder="Иванов Иван Иванович" autocomplete="name">
                  <div class="invalid-feedback" data-err="full_name"></div>
                </div>
                <div class="col-12 col-md-6">
                  <label class="form-label">Телефон</label>
                  <input class="form-control" name="phone" id="phoneInput" placeholder="+7 XXX XXX XX-XX" inputmode="tel" autocomplete="tel">
                  <div class="invalid-feedback" data-err="phone"></div>
                </div>
                <div class="col-12 col-md-6">
                  <label class="form-label">Адрес электронной почты</label>
                  <input class="form-control" name="email" placeholder="you@mail.ru" inputmode="email" autocomplete="email">
                  <div class="invalid-feedback" data-err="email"></div>
                </div>
              </div>
              <div class="form-check mt-3">
                <input class="form-check-input" type="checkbox" id="consentChk" name="consent">
                <label class="form-check-label" for="consentChk" style="font-size:.72rem">
                  Я согласен с <a href="#" data-doc="privacy" target="_blank" class="link-under">Политикой конфиденциальности</a>
                  и <a href="#" data-doc="policy" target="_blank" class="link-under">Политикой обработки персональных данных</a>
                </label>
                <div class="invalid-feedback" data-err="consent"></div>
              </div>
              <button class="btn-main mt-3" type="submit" id="regBtn">Создать пользователя</button>
              <p class="text-center mt-3 mb-0" style="font-size:.68rem">
                Уже зарегистрированы? <a href="#" data-nav="login" class="link-under">Авторизация</a>
              </p>
            </form>
          </div>
        </div>
      </div>
    </div>
  </section>

  <section id="page-login" class="page">
    <div class="content-pad">
      <div class="row justify-content-center">
        <div class="col-12 col-md-7 col-lg-5">
          <h2 class="page-title">Вход<span class="dot">.</span></h2>
          <div class="page-sub">Авторизация пользователя</div>
          <div class="panel">
            <form id="loginForm" novalidate>
              <div class="mb-3">
                <label class="form-label">Логин</label>
                <input class="form-control" name="login" autocomplete="username">
                <div class="invalid-feedback" data-err="login"></div>
              </div>
              <div class="mb-3">
                <label class="form-label">Пароль</label>
                <input type="password" class="form-control" name="password" autocomplete="current-password">
                <div class="invalid-feedback" data-err="password"></div>
              </div>
              <div id="loginError" class="d-none mb-3" style="color:var(--red-dark); font-size:.68rem; letter-spacing:.06em; text-transform:uppercase"></div>
              <button class="btn-main" type="submit" id="loginBtn">Войти</button>
              <p class="text-center mt-3 mb-0" style="font-size:.68rem">
                Ещё не зарегистрированы? <a href="#" data-nav="register" class="link-under">Регистрация</a>
              </p>
            </form>
          </div>
        </div>
      </div>
    </div>
  </section>

  <section id="page-cabinet" class="page">
    <div class="content-pad">
      <div class="d-flex flex-wrap justify-content-between align-items-end gap-3 mb-4">
        <div>
          <h2 class="page-title">Кабинет<span class="dot">.</span></h2>
          <div class="page-sub mb-0">Мои заявки, отзывы и профиль</div>
        </div>
        <button class="btn-red" data-nav="booking"><i class="bi bi-plus-lg"></i> Новая заявка</button>
      </div>
      <ul class="nav nav-tabs mb-3" id="cabTabs">
        <li class="nav-item"><a class="nav-link active" data-cab="bookings" href="#">Заявки</a></li>
        <li class="nav-item"><a class="nav-link" data-cab="reviews" href="#">Мои отзывы</a></li>
        <li class="nav-item"><a class="nav-link" data-cab="profile" href="#">Профиль</a></li>
      </ul>
      <div id="cab-bookings"><div id="cabinetList" class="row g-3"></div></div>
      <div id="cab-reviews" style="display:none"></div>
      <div id="cab-profile" style="display:none"></div>
    </div>
  </section>

  <section id="page-booking" class="page">
    <div class="content-pad">
      <div class="row justify-content-center">
        <div class="col-12 col-md-10 col-lg-8">
          <h2 class="page-title">Заявка<span class="dot">.</span></h2>
          <div class="page-sub">Бронирование съёмочного зала с расчётом стоимости</div>
          <div class="panel">
            <form id="bookingForm" novalidate>
              <div class="mb-3">
                <label class="form-label">Съёмочный зал</label>
                <select class="form-select" name="hall_id" id="hallSelect"></select>
              </div>
              <div class="mb-3">
                <label class="form-label">Дата съёмки</label>
                <input type="date" class="form-control" name="date" id="dateInput">
              </div>
              <div class="mb-3">
                <label class="form-label">Время начала</label>
                <input type="time" class="form-control" name="start_time" id="startTimeInput" value="10:00">
              </div>
              <div class="mb-3">
                <label class="form-label">Продолжительность (часов, 1–12)</label>
                <input type="number" class="form-control" name="duration" id="durationInput" min="1" max="12" value="2">
                <div class="invalid-feedback" data-err="duration"></div>
              </div>
              <div class="mb-3">
                <label class="form-label">Дополнительные опции</label>
                <select class="form-select" name="options" id="optionsSelect" multiple size="3"></select>
                <small style="font-size:.62rem; color:var(--muted)">Удерживайте Ctrl/Cmd для выбора нескольких</small>
              </div>
              <div class="mb-3">
                <label class="form-label">Способ оплаты</label>
                <select class="form-select" name="payment_method">
                  <option value="cash">При очном посещении</option>
                  <option value="sbp">Перевод по СБП</option>
                </select>
              </div>
              <div class="mb-3">
                <label class="form-label">Промокод</label>
                <input class="form-control" name="promocode" id="promoInput" placeholder="Введите промокод">
              </div>

              <div class="p-3 mb-3" style="border:1px solid var(--line); background:var(--paper)">
                <div class="d-flex justify-content-between"><span>Стоимость аренды</span><strong id="calcBase">0 ₽</strong></div>
                <div class="d-flex justify-content-between"><span>Опции</span><strong id="calcOpts">0 ₽</strong></div>
                <div class="d-flex justify-content-between"><span>Скидка по промокоду</span><strong id="calcDiscount">0 ₽</strong></div>
                <hr style="border-color:var(--line)">
                <div class="d-flex justify-content-between"><span>Итого</span><strong id="calcTotal">0 ₽</strong></div>
              </div>

              <h6 class="form-label">Занятость зала на выбранную дату</h6>
              <div id="slotGrid" class="cal-grid mb-3"></div>

              <button class="btn-main" type="submit" id="bookBtn">Отправить</button>
            </form>
          </div>
        </div>
      </div>
    </div>
  </section>

  <section id="page-admin" class="page">
    <div class="content-pad">
      <div class="d-flex flex-wrap justify-content-between align-items-end gap-3 mb-4">
        <div>
          <h2 class="page-title">Admin<span class="dot">.</span></h2>
          <div class="page-sub mb-0">Панель администратора</div>
        </div>
        <button class="btn-ghost" id="btnRefresh"><i class="bi bi-arrow-clockwise"></i> Обновить</button>
      </div>

      <ul class="nav nav-tabs mb-3" id="adminTabs">
        <li class="nav-item"><a class="nav-link active" data-adm="dash" href="#">Дашборд</a></li>
        <li class="nav-item"><a class="nav-link" data-adm="bookings" href="#">Заявки</a></li>
        <li class="nav-item"><a class="nav-link" data-adm="halls" href="#">Залы</a></li>
        <li class="nav-item"><a class="nav-link" data-adm="services" href="#">Услуги</a></li>
        <li class="nav-item"><a class="nav-link" data-adm="promo" href="#">Промокоды</a></li>
        <li class="nav-item"><a class="nav-link" data-adm="reviews" href="#">Отзывы</a></li>
      </ul>

      <div id="adm-dash">
        <div class="filter-bar">
          <div class="row g-2 align-items-end">
            <div class="col-6 col-md-3">
              <label class="form-label">Период</label>
              <select class="form-select form-select-sm" id="periodSelect">
                <option value="today">За сегодня</option>
                <option value="week" selected>За неделю</option>
                <option value="month">За месяц</option>
                <option value="all">За всё время</option>
              </select>
            </div>
            <div class="col-6 col-md-3">
              <label class="form-label">С</label>
              <input type="date" class="form-control form-control-sm" id="statFrom">
            </div>
            <div class="col-6 col-md-3">
              <label class="form-label">По</label>
              <input type="date" class="form-control form-control-sm" id="statTo">
            </div>
          </div>
        </div>

        <div class="row g-3 mb-3" id="kpiRow"></div>
        <div class="row g-3 mb-3">
          <div class="col-12 col-lg-6">
            <div class="chart-box"><h6>Популярность залов</h6><canvas id="pieChart" height="200"></canvas></div>
          </div>
          <div class="col-12 col-lg-6">
            <div class="chart-box"><h6>Выручка по месяцам</h6><canvas id="revChart" height="200"></canvas></div>
          </div>
        </div>
        <div class="row g-3 mb-3">
          <div class="col-12">
            <div class="chart-box"><h6>Динамика заявок по дням недели</h6><canvas id="lineChart" height="180"></canvas></div>
          </div>
        </div>
      </div>

      <div id="adm-bookings" style="display:none">
        <div class="filter-bar">
          <div class="row g-2 align-items-end">
            <div class="col-6 col-md-3">
              <label class="form-label">Статус</label>
              <select class="form-select form-select-sm" id="fStatus">
                <option value="">Все</option>
                <option value="new">Новая</option>
                <option value="scheduled">Съёмка назначена</option>
                <option value="completed">Завершено</option>
                <option value="cancelled">Отменено</option>
              </select>
            </div>
            <div class="col-6 col-md-3">
              <label class="form-label">Зал</label>
              <select class="form-select form-select-sm" id="fHall"><option value="">Все</option></select>
            </div>
            <div class="col-6 col-md-3">
              <label class="form-label">Дата съёмки</label>
              <input type="date" class="form-control form-control-sm" id="fDate">
            </div>
            <div class="col-6 col-md-3">
              <label class="form-label">Поиск (ФИО/тел.)</label>
              <input class="form-control form-control-sm" id="fSearch" placeholder="Иванов / +7...">
            </div>
          </div>
          <div class="d-flex flex-wrap gap-2 mt-3 view-toggle">
            <button class="active" id="viewTable">Таблица</button>
            <button id="viewCards">Карточки</button>
          </div>
        </div>
        <div id="adminTableWrap"></div>
        <div id="adminCardsWrap" class="row g-3 d-none"></div>
      </div>

      <div id="adm-halls" style="display:none">
        <div id="hallsAdminList" class="row g-3"></div>
      </div>

      <div id="adm-services" style="display:none">
        <div class="row g-3" id="servicesAdminList"></div>
      </div>

      <div id="adm-promo" style="display:none">
        <div class="panel mb-3">
          <h6 class="form-label">Создать промокод</h6>
          <div class="row g-2">
            <div class="col-6 col-md-3"><input class="form-control" id="promoCode" placeholder="CODE"></div>
            <div class="col-6 col-md-3"><input class="form-control" id="promoValue" type="number" placeholder="Размер"></div>
            <div class="col-6 col-md-3">
              <select class="form-select" id="promoType">
                <option value="percent">%</option>
                <option value="rub">₽</option>
              </select>
            </div>
            <div class="col-6 col-md-3"><input class="form-control" id="promoLimit" type="number" placeholder="Лимит"></div>
          </div>
          <button class="btn-main mt-2" id="addPromoBtn" style="max-width:240px">Добавить</button>
        </div>
        <div id="promoAdminList"></div>
      </div>

      <div id="adm-reviews" style="display:none">
        <div id="reviewsAdminList" class="row g-3"></div>
      </div>
    </div>
  </section>

  <footer class="site-foot">
    <div>
      <div class="foot-brand">lab<span class="dot">.</span></div>
      <p style="margin:0; color:var(--muted)">Съёмочные залы для фото и видео. Москва, ул. Съёмочная, 12.</p>
    </div>
    <div>
      <h6>Режим работы</h6>
      <p style="margin:0">Пн–Вс: 09:00 – 22:00<br>+7 (495) 123-45-67<br>hello@contentlab.ru</p>
    </div>
    <div>
      <h6>Документы</h6>
      <p style="margin:0">
        <a href="#" data-doc="privacy" target="_blank">Политика конфиденциальности</a><br>
        <a href="#" data-doc="policy" target="_blank">Политика обработки персональных данных</a>
      </p>
    </div>
  </footer>
</div>

<script src="https://cdn.jsdelivr.net/npm/bootstrap@5.3.3/dist/js/bootstrap.bundle.min.js"></script>
<script>
class DB {
  constructor(){
    this.KEY='contentlab_db_v7';
    this.sessionKey='contentlab_session';
    this.data=this.load();
  }
  seed(){
    return {
      users:[{id:1,login:'admin01',password:'Admin12345',full_name:'Администратор Портал',
        phone:'+7 (900) 000-00-00',email:'admin@contentlab.ru',role:'admin'}],
      halls:[
        {id:1,name:'Неоновая комната',description:'RGB-подсветка и неоновые линии, атмосфера киберпанка.',price_per_hour:2000,
         image:'imgs/1.jpeg', fallback:'imgs/1.jpg', area:45, height:3.2, equipment:'RGB-свет, софтбоксы, стойки', rules:'Без еды и напитков'},
        {id:2,name:'Зал с циклорамой',description:'Профессиональный белый циклорам с ровным светом для съёмок в полный рост.',price_per_hour:2500,
         image:'imgs/2.jpeg', fallback:'imgs/2.jpg', area:60, height:4.5, equipment:'Циклорам, импульсный свет, фоны', rules:'Сменная обувь'},
        {id:3,name:'Интерьерный зал',description:'Уютный интерьер с полками и сиденьями для подкастов и лайфстайл-съёмок.',price_per_hour:1800,
         image:'imgs/3.jpeg', fallback:'imgs/3.jpg', area:38, height:2.9, equipment:'Микрофоны, кресла, декор', rules:'Тишина во время записи'}
      ],
      options:[{id:1,name:'Базовый свет',price:500},{id:2,name:'Цветной свет RGB',price:700},{id:3,name:'Дым-машина',price:1000}],
      bookings:[], reviews:[], notifications:[],
      promocodes:[{id:1,code:'WELCOME10',type:'percent',value:10,limit:100,used:0,active:true}],
      payments:[]
    };
  }
  load(){
    const r=localStorage.getItem(this.KEY);
    if(!r){ const s=this.seed(); localStorage.setItem(this.KEY,JSON.stringify(s)); return s; }
    try{ const p=JSON.parse(r); if(!p.halls||!p.halls[0]||!p.halls[0].fallback){ const s=this.seed(); p.halls=s.halls; p.options=s.options; localStorage.setItem(this.KEY,JSON.stringify(p)); } return p; }
    catch{ const s=this.seed(); localStorage.setItem(this.KEY,JSON.stringify(s)); return s; }
  }
  save(){ localStorage.setItem(this.KEY, JSON.stringify(this.data)); }
  nextId(a){ return a.length ? Math.max(...a.map(x=>x.id))+1 : 1; }
  getSession(){ try{ return JSON.parse(localStorage.getItem(this.sessionKey)); }catch{ return null; } }
  setSession(u){ localStorage.setItem(this.sessionKey, JSON.stringify(u)); }
  clearSession(){ localStorage.removeItem(this.sessionKey); }
  currentUser(){ const s=this.getSession(); if(!s) return null; return this.data.users.find(u=>u.id===s.id) || null; }
}
const db=new DB();

class PricingCalculator {
  constructor(db){ this.db=db; }
  calc({hallId, date, duration, optionIds, promoCode}){
    const hall=this.db.data.halls.find(h=>h.id===+hallId);
    if(!hall) return {base:0, opts:0, discount:0, total:0};
    const d=new Date(date);
    const isWeekend=[0,6].includes(d.getDay());
    let base=hall.price_per_hour * duration;
    if(isWeekend) base*=1.2;
    const opts=(optionIds||[]).reduce((sum,id)=>{ const o=this.db.data.options.find(x=>x.id===+id); return sum+(o?o.price:0); },0);
    let discount=0;
    if(promoCode){
      const p=this.db.data.promocodes.find(x=>x.code.toLowerCase()===promoCode.toLowerCase() && x.active && x.used<x.limit);
      if(p) discount = p.type==='percent' ? Math.round((base+opts)*p.value/100) : p.value;
    }
    return {base, opts, discount, total: Math.max(0, base+opts-discount)};
  }
}

class NotificationService {
  constructor(db){ this.db=db; }
  add(userId, text){
    this.db.data.notifications.push({id:this.db.nextId(this.db.data.notifications), user_id:userId, text, read:false, created_at:new Date().toISOString()});
    this.db.save();
  }
  unreadCount(userId){ return this.db.data.notifications.filter(n=>n.user_id===userId && !n.read).length; }
}

class BookingService {
  constructor(db){ this.db=db; }
  overlaps(hallId, date, startTime, duration, excludeId=null){
    const [h,m]=startTime.split(':').map(Number);
    const startMin=h*60+m, endMin=startMin+duration*60;
    return this.db.data.bookings.some(b=>{
      if(b.id===excludeId) return false;
      if(b.hall_id!==+hallId || b.status==='cancelled') return false;
      if(b.start_datetime.slice(0,10)!==date) return false;
      const [bh,bm]=b.start_datetime.slice(11,16).split(':').map(Number);
      const bStart=bh*60+bm, bEnd=bStart+(b.duration||2)*60;
      return startMin < bEnd && endMin > bStart;
    });
  }
}

class AuthService {
  constructor(db){ this.db=db; }
  isLoginTaken(login){ return this.db.data.users.some(u=>u.login.toLowerCase()===login.toLowerCase()); }
  register(d){
    const e={};
    if(!d.login) e.login='Введите логин';
    else if(!/^[A-Za-z0-9]{6,}$/.test(d.login)) e.login='Логин: латиница и цифры, минимум 6 символов';
    else if(this.isLoginTaken(d.login)) e.login='Логин уже занят';
    if(!d.password) e.password='Введите пароль';
    else if(d.password.length<8) e.password='Пароль минимум 8 символов';
    if(!d.full_name) e.full_name='Введите ФИО';
    else if(!/^[А-Яа-яЁё\s]+$/u.test(d.full_name)) e.full_name='ФИО: только кириллица и пробелы';
    if(!d.phone) e.phone='Введите телефон';
    else if(!/^\+7 \d{3} \d{3} \d{2}-\d{2}$/.test(d.phone)) e.phone='Формат: +7 XXX XXX XX-XX';
    if(!d.email) e.email='Введите email';
    else if(!/^[^\s@]+@[^\s@]+\.[^\s@]+$/.test(d.email)) e.email='Некорректный email (нужен символ @ и домен)';
    if(!d.consent) e.consent='Необходимо согласие с политиками';
    if(Object.keys(e).length) return {ok:false, errors:e};
    const user={id:this.db.nextId(this.db.data.users), login:d.login, password:d.password, full_name:d.full_name, phone:d.phone, email:d.email, role:'user'};
    this.db.data.users.push(user);
    this.db.save();
    return {ok:true, user};
  }
}
const pricing=new PricingCalculator(db);
const notif=new NotificationService(db);
const bookingSvc=new BookingService(db);
const auth=new AuthService(db);

function toast(msg,type=''){
  const w=document.getElementById('toastWrap');
  const t=document.createElement('div'); t.className='app-toast '+type; t.textContent=msg;
  w.appendChild(t);
  setTimeout(()=>{t.style.opacity='0'; t.style.transform='translateX(30px)'; setTimeout(()=>t.remove(),300);},2600);
}
function setLoading(btn,on,text){
  if(on){btn.disabled=true; btn.dataset.txt=btn.innerHTML; btn.innerHTML='<span class="spin"></span>'+(text||'Отправка...');}
  else{btn.disabled=false; btn.innerHTML=btn.dataset.txt||text;}
}
function fmtDT(s){return new Date(s).toLocaleString('ru-RU',{day:'2-digit',month:'2-digit',year:'numeric',hour:'2-digit',minute:'2-digit'});}
function fmtMoney(n){return (n||0).toLocaleString('ru-RU')+' ₽';}
function esc(s){return String(s).replace(/[&<>"']/g,c=>({'&':'&amp;','<':'&lt;','>':'&gt;','"':'&quot;',"'":'&#39;'}[c]));}
function delay(ms){return new Promise(r=>setTimeout(r,ms));}

function showPage(name){
  const u=db.currentUser();
  if(name==='cabinet'&&!u){toast('Требуется авторизация','err'); name='login';}
  if(name==='booking'&&!u){toast('Требуется авторизация','err'); name='login';}
  if(name==='admin'&&(!u||u.role!=='admin')){toast('Доступ только для администратора','err'); name='login';}
  document.querySelectorAll('.page').forEach(p=>p.classList.remove('active'));
  const el=document.getElementById('page-'+name); if(el) el.classList.add('active');
  if(name==='cabinet') renderCabinet();
  if(name==='booking') renderBookingForm();
  if(name==='admin') renderAdmin();
  if(name==='home') renderHome();
  renderNav();
  window.scrollTo({top:0,behavior:'smooth'});
}
function renderNav(){
  const u=db.currentUser();
  let html='';
  if(u){
    html+=`<a href="#" data-nav="cabinet">Кабинет</a>`;
    if(u.role==='admin') html+=`<a href="#" data-nav="admin">Админ</a>`;
    html+=`<a href="#" data-nav="booking">Заявка</a>`;
    html+=`<button id="logoutBtn">Выйти</button>`;
    html+=`<button class="btn-red" data-nav="booking">Забронировать</button>`;
  }else{
    html+=`<a href="#" data-nav="home">Главная</a>`;
    html+=`<a href="#" data-nav="login">Войти</a>`;
    html+=`<button class="btn-red" data-nav="register">Регистрация</button>`;
  }
  document.getElementById('navLinks').innerHTML=html;
  const lb=document.getElementById('logoutBtn');
  if(lb) lb.onclick=()=>{db.clearSession(); toast('Вы вышли','ok'); showPage('home');};
  renderNotifBadge();
}
document.addEventListener('click',e=>{
  const a=e.target.closest('[data-nav]');
  if(a){e.preventDefault(); showPage(a.dataset.nav);}
});

function renderNotifBadge(){
  const u=db.currentUser();
  const badge=document.getElementById('notifBadge');
  if(!badge) return;
  if(!u){ badge.style.display='none'; return; }
  const cnt=notif.unreadCount(u.id);
  badge.textContent=cnt;
  badge.style.display=cnt>0 ? 'inline-block' : 'none';
}
document.getElementById('notifBtn').onclick=()=>{
  const panel=document.getElementById('notifPanel');
  const u=db.currentUser();
  if(!u){ toast('Войдите в аккаунт','err'); return; }
  const list=db.data.notifications.filter(n=>n.user_id===u.id).sort((a,b)=>b.id-a.id);
  panel.innerHTML = list.length
    ? list.map(n=>`<div class="notif-item ${n.read?'':'unread'}">${esc(n.text)}<small>${fmtDT(n.created_at)}</small></div>`).join('')
    : `<div class="notif-item">Нет уведомлений</div>`;
  panel.classList.toggle('open');
  list.forEach(n=>n.read=true); db.save(); renderNotifBadge();
};
document.addEventListener('click',e=>{
  if(!e.target.closest('#notifPanel') && !e.target.closest('#notifBtn')){
    document.getElementById('notifPanel').classList.remove('open');
  }
});

const DOCS = {
  privacy:{title:'Политика конфиденциальности', sub:'Портал ContentLab · редакция 2025',
    body:`<p>Настоящая Политика конфиденциальности объясняет, какие сведения о посетителях и пользователях портала ContentLab мы получаем, зачем они нужны и как мы заботимся об их сохранности.</p>
      <h2>1. Какие сведения мы собираем</h2><ul><li>логин и пароль;</li><li>ФИО;</li><li>телефон и email;</li><li>данные о заявках;</li><li>отзывы.</li></ul>
      <h2>2. Зачем нужны данные</h2><p>Для работы портала: личный кабинет, обработка заявок, связь и обратная связь.</p>
      <h2>3. Передача третьим лицам</h2><p>Не передаём, кроме случаев, предусмотренных законом.</p>
      <h2>4. Хранение и защита</h2><p>Серверы в РФ, доступ только уполномоченных сотрудников.</p>
      <h2>5. Ваши права</h2><p>Запросить сведения, уточнить, удалить, отозвать согласие — hello@contentlab.ru.</p>`},
  policy:{title:'Политика обработки персональных данных', sub:'Портал ContentLab · редакция 2025',
    body:`<p>Документ определяет порядок обработки персональных данных пользователей портала ContentLab в соответствии с 152-ФЗ.</p>
      <h2>1. Цели обработки</h2><ul><li>идентификация;</li><li>приём заявок;</li><li>информирование;</li><li>обратная связь.</li></ul>
      <h2>2. Правовые основания</h2><p>Согласие пользователя и исполнение договора.</p>
      <h2>3. Состав данных</h2><p>Логин, пароль, ФИО, телефон, email, заявки и отзывы.</p>
      <h2>4. Сроки хранения</h2><p>До достижения целей или отзыва согласия.</p>
      <h2>5. Меры защиты</h2><p>Ограничение доступа, хеширование, журналирование.</p>
      <h2>6. Права субъекта</h2><p>Запрос на hello@contentlab.ru, ответ в течение 10 рабочих дней.</p>
      <h2>7. Согласие на обработку персональных данных</h2><p>Оформляя регистрацию, пользователь даёт согласие ООО «КонтентЛаб» на обработку своих данных: ФИО, логин, пароль, телефон, email, заявки, отзывы. Цели — регистрация, бронирование, связь, обратная связь. Действия — сбор, запись, хранение, использование, передача, удаление. Согласие действует до достижения целей или отзыва на hello@contentlab.ru.</p>`}
};
document.addEventListener('click',e=>{
  const d=e.target.closest('[data-doc]'); if(!d) return; e.preventDefault();
  const doc=DOCS[d.dataset.doc]; if(!doc) return;
  const w=window.open('','_blank'); if(!w){toast('Разрешите всплывающие окна','err'); return;}
  w.document.write(`<!DOCTYPE html><html lang="ru"><head><meta charset="utf-8"><meta name="viewport" content="width=device-width, initial-scale=1.0"><title>${doc.title}</title>
    <style>body{margin:0;background:#e9e9e7;color:#0d0d0d;font-family:Arial,sans-serif;padding:18px}
    .frame{background:#f2f2f0;border:1px solid #0d0d0d;border-radius:14px;padding:40px 0;min-height:calc(100vh - 36px)}
    .doc-page{max-width:860px;margin:0 auto;padding:0 28px}
    h1{font-size:2rem;margin:0 0 6px}.doc-sub{font-size:.66rem;letter-spacing:.14em;text-transform:uppercase;color:#6b6b6b;margin-bottom:28px;border-bottom:1px solid rgba(13,13,13,.15);padding-bottom:14px}
    h2{font-size:.72rem;letter-spacing:.1em;text-transform:uppercase;margin:26px 0 8px}h2::before{content:'';display:inline-block;width:16px;height:2px;background:#ff3b1f;vertical-align:middle;margin-right:8px}
    p,li{font-size:.9rem;line-height:1.7;color:#1a1a1a}ul{padding-left:20px}</style></head><body>
    <div class="frame"><div class="doc-page"><a href="#" onclick="window.close();return false" style="display:inline-block;margin-bottom:20px;font-size:.62rem;font-weight:700;letter-spacing:.12em;text-transform:uppercase;color:#0d0d0d;text-decoration:none;border-bottom:1px solid #0d0d0d;padding-bottom:2px">← Закрыть документ</a>
    <h1>${doc.title}</h1><div class="doc-sub">${doc.sub}</div>${doc.body}</div></div></body></html>`);
  w.document.close();
});

let slideIdx=0;
function renderHome(){
  const hall=db.data.halls[slideIdx];
  const info=document.getElementById('slideInfo');
  info.innerHTML=`<h3>${esc(hall.name)}</h3><p>${esc(hall.description)}</p><span class="price">${fmtMoney(hall.price_per_hour)} / час</span>`;
  setHeroPhoto(hall);
  document.getElementById('slideNum').textContent=String(slideIdx+1).padStart(2,'0');
  const dots=document.getElementById('slideDots');
  dots.innerHTML=db.data.halls.map((_,i)=>`<i class="${i===slideIdx?'on':''}" data-slide="${i}"></i>`).join('');
  dots.querySelectorAll('i').forEach(d=>d.onclick=()=>{slideIdx=parseInt(d.dataset.slide); renderHome();});
  document.getElementById('heroBook').onclick=()=>{
    const u=db.currentUser(); if(!u){toast('Войдите, чтобы забронировать','err'); showPage('login'); return;}
    showPage('booking'); const sel=document.getElementById('hallSelect'); if(sel) sel.value=hall.id;
  };
  renderHomeReviews();
  document.getElementById('heroPhoto').onclick=()=>openHallInfo(hall);
}
function setHeroPhoto(hall){
  const el=document.getElementById('heroPhoto'); if(!el) return;
  const bases=[hall.image, hall.fallback, 'imgs/'+hall.id+'.jpeg', 'imgs/'+hall.id+'.jpg', 'imgs/'+hall.id+'.png', 'imgs/'+hall.id+'.webp'];
  el.style.backgroundImage='';
  tryImage([...new Set(bases.filter(Boolean))], 0, el);
}
function tryImage(list, idx, el){
  if(idx>=list.length){ el.style.background='linear-gradient(135deg,#333,#111)'; return; }
  const url=list[idx], img=new Image();
  img.onload=()=>{ el.style.background='none'; el.style.backgroundImage=`url('${url}')`; el.style.backgroundSize='cover'; el.style.backgroundPosition='center'; };
  img.onerror=()=>tryImage(list, idx+1, el);
  img.src=url;
}
document.getElementById('prevSlide').onclick=()=>{slideIdx=(slideIdx-1+db.data.halls.length)%db.data.halls.length; renderHome();};
document.getElementById('nextSlide').onclick=()=>{slideIdx=(slideIdx+1)%db.data.halls.length; renderHome();};
function renderHomeReviews(){
  const approved=db.data.reviews.filter(r=>r.approved).sort((a,b)=>b.id-a.id).slice(0,6);
  const wrap=document.getElementById('homeReviews');
  if(!approved.length){ wrap.innerHTML=`<div class="col-12 small text-secondary">Пока нет одобренных отзывов.</div>`; return; }
  wrap.innerHTML=approved.map(r=>{
    const b=db.data.bookings.find(x=>x.id===r.booking_id);
    const u=db.data.users.find(x=>x.id===b?.user_id);
    const h=db.data.halls.find(x=>x.id===b?.hall_id);
    return `<div class="col-12 col-md-6 col-lg-4"><div class="bk-card">
      <div style="color:var(--red)">${'★'.repeat(r.rating)}${'☆'.repeat(5-r.rating)}</div>
      <p class="bk-meta mb-2">${esc(r.comment||'')}</p>
      <p class="bk-meta mt-auto mb-0"><strong>${esc(u?.full_name||'Гость')}</strong> · ${esc(h?.name||'—')}</p>
    </div></div>`;
  }).join('');
}
function openHallInfo(hall){
  const content=document.getElementById('hallInfoContent');
  content.innerHTML=`
    <div class="modal-header" style="border-bottom:1px solid var(--line)">
      <h5 class="modal-title" style="font-size:1rem;font-weight:800">${esc(hall.name)}</h5>
      <button class="btn-close" data-bs-dismiss="modal"></button>
    </div>
    <div class="modal-body">
      <p class="bk-meta">${esc(hall.description)}</p>
      <p class="bk-meta"><strong>Площадь:</strong> ${hall.area} м² · <strong>Высота потолков:</strong> ${hall.height} м</p>
      <p class="bk-meta"><strong>Оборудование:</strong> ${esc(hall.equipment)}</p>
      <p class="bk-meta"><strong>Правила:</strong> ${esc(hall.rules)}</p>
      <p class="bk-meta"><strong>Цена:</strong> ${fmtMoney(hall.price_per_hour)}/час</p>
    </div>
    <div class="modal-footer" style="border-top:1px solid var(--line)">
      <button class="btn-ghost" data-bs-dismiss="modal">Закрыть</button>
      <button class="btn-red" id="hallInfoBook">Забронировать</button>
    </div>`;
  const modal=new bootstrap.Modal(document.getElementById('hallInfoModal'));
  modal.show();
  document.getElementById('hallInfoBook').onclick=()=>{
    modal.hide();
    const u=db.currentUser(); if(!u){showPage('login'); return;}
    showPage('booking'); document.getElementById('hallSelect').value=hall.id;
  };
}

const regForm=document.getElementById('registerForm');
const phoneInput=document.getElementById('phoneInput');
phoneInput.addEventListener('input',()=>{
  let digits=phoneInput.value.replace(/\D/g,'');
  if(digits.startsWith('8')) digits='7'+digits.slice(1);
  if(!digits.startsWith('7')) digits='7'+digits;
  digits=digits.slice(0,11);
  let res='+7';
  if(digits.length>1) res+=' '+digits.slice(1,4);
  if(digits.length>4) res+=' '+digits.slice(4,7);
  if(digits.length>7) res+=' '+digits.slice(7,9);
  if(digits.length>9) res+='-'+digits.slice(9,11);
  phoneInput.value=res;
});
phoneInput.addEventListener('focus',()=>{ if(!phoneInput.value) phoneInput.value='+7 '; });
phoneInput.addEventListener('blur',()=>{ if(['','+7'].includes(phoneInput.value.trim())) phoneInput.value=''; });

function showErrors(form,errors){
  Object.entries(errors).forEach(([k,msg])=>{
    const input=form.querySelector(`[name="${k}"]`);
    const fb=form.querySelector(`[data-err="${k}"]`);
    if(input) input.classList.add('is-invalid');
    if(fb){fb.textContent=msg; fb.style.display='block';}
  });
  const chk=document.getElementById('consentChk');
  if(errors.consent&&chk) chk.classList.add('is-invalid');
}
function clearErrors(form){
  form.querySelectorAll('.is-invalid').forEach(el=>el.classList.remove('is-invalid'));
  form.querySelectorAll('.invalid-feedback').forEach(el=>{el.style.display='none'; el.textContent='';});
  const le=document.getElementById('loginError'); if(le) le.classList.add('d-none');
}
function initRegisterForm(){ clearErrors(regForm); const chk=document.getElementById('consentChk'); if(chk) chk.checked=false; }

regForm.addEventListener('submit',async e=>{
  e.preventDefault(); clearErrors(regForm);
  const fd=new FormData(regForm);
  const d={login:(fd.get('login')||'').trim(), password:fd.get('password')||'',
    full_name:(fd.get('full_name')||'').trim(), phone:(fd.get('phone')||'').trim(),
    email:(fd.get('email')||'').trim(), consent:document.getElementById('consentChk').checked};
  const res=auth.register(d);
  if(!res.ok){ showErrors(regForm,res.errors); toast('Исправьте ошибки в форме','err'); return; }
  const btn=document.getElementById('regBtn'); setLoading(btn,true,'Создание...');
  await delay(300);
  setLoading(btn,false);
  toast('Пользователь создан! Войдите.','ok');
  regForm.reset(); showPage('login');
});

const loginForm=document.getElementById('loginForm');
loginForm.addEventListener('submit',async e=>{
  e.preventDefault(); clearErrors(loginForm);
  const fd=new FormData(loginForm);
  const login=(fd.get('login')||'').trim(), password=fd.get('password')||'';
  const errBox=document.getElementById('loginError');
  const btn=document.getElementById('loginBtn'); setLoading(btn,true,'Вход...');
  await delay(250);
  const user=db.data.users.find(u=>u.login.toLowerCase()===login.toLowerCase()&&u.password===password);
  setLoading(btn,false);
  if(!user){
    errBox.textContent='Неверный логин или пароль'; errBox.classList.remove('d-none');
    loginForm.querySelector('[name="login"]').classList.add('is-invalid');
    loginForm.querySelector('[name="password"]').classList.add('is-invalid');
    toast('Неверные учётные данные','err'); return;
  }
  db.setSession({id:user.id});
  toast('Добро пожаловать, '+user.full_name.split(' ')[0]+'!','ok');
  loginForm.reset(); showPage(user.role==='admin'?'admin':'cabinet');
});

let cabTab='bookings';
document.addEventListener('click',e=>{
  const t=e.target.closest('[data-cab]'); if(!t) return; e.preventDefault();
  cabTab=t.dataset.cab;
  document.querySelectorAll('#cabTabs .nav-link').forEach(a=>a.classList.toggle('active', a.dataset.cab===cabTab));
  document.getElementById('cab-bookings').style.display = cabTab==='bookings'?'block':'none';
  document.getElementById('cab-reviews').style.display = cabTab==='reviews'?'block':'none';
  document.getElementById('cab-profile').style.display = cabTab==='profile'?'block':'none';
  if(cabTab==='bookings') renderCabinet();
  if(cabTab==='reviews') renderMyReviews();
  if(cabTab==='profile') renderProfile();
});
function renderCabinet(){
  const u=db.currentUser(); const list=document.getElementById('cabinetList');
  const my=db.data.bookings.filter(b=>b.user_id===u.id).sort((a,b)=>b.id-a.id);
  if(!my.length){
    list.innerHTML=`<div class="col-12"><div class="panel text-center">
      <i class="bi bi-inbox" style="font-size:2rem;color:var(--muted)"></i>
      <p class="mt-2 mb-3" style="font-size:.75rem;color:var(--muted)">У вас пока нет заявок.</p>
      <button class="btn-main" style="max-width:260px;margin:0 auto" data-nav="booking">Создать заявку</button>
    </div></div>`; return;
  }
  list.innerHTML=my.map(b=>{
    const hall=db.data.halls.find(h=>h.id===b.hall_id);
    const rev=db.data.reviews.find(r=>r.booking_id===b.id);
    const statusText={new:'Новая',scheduled:'Съёмка назначена',completed:'Завершено',cancelled:'Отменено'}[b.status];
    const payText=b.payment_method==='cash'?'При очном посещении':'Перевод по СБП';
    const opts=(b.options||[]).map(id=>db.data.options.find(o=>o.id===id)?.name).filter(Boolean);
    const canReview=b.status==='completed'&&!rev;
    const canCancel=b.status==='new';
    const canMove=b.status==='new' || b.status==='scheduled';
    return `<div class="col-12 col-md-6 col-lg-4"><div class="bk-card">
      <div class="d-flex justify-content-between align-items-start mb-2 gap-2">
        <h5>${esc(hall?.name||'—')}</h5><span class="status-badge st-${b.status}">${statusText}</span>
      </div>
      <p class="bk-meta"><i class="bi bi-calendar"></i> ${fmtDT(b.start_datetime)}</p>
      <p class="bk-meta"><i class="bi bi-clock"></i> ${b.duration||2} ч · ${payText}</p>
      ${opts.length?`<p class="bk-meta"><i class="bi bi-sliders"></i> ${opts.join(', ')}</p>`:''}
      ${rev?`<div class="mt-2 p-2" style="border:1px solid var(--line);background:var(--paper)">
        <div style="color:var(--red)">${'★'.repeat(rev.rating)}${'☆'.repeat(5-rev.rating)}</div>
        <p class="bk-meta mb-0">${esc(rev.comment||'')}</p></div>`:''}
      <div class="mt-auto d-flex flex-wrap gap-2" style="margin-top:12px">
        ${canCancel?`<button class="btn-ghost" style="padding:7px 10px;font-size:.58rem" data-cancel="${b.id}">Отменить</button>`:''}
        ${canMove?`<button class="btn-ghost" style="padding:7px 10px;font-size:.58rem" data-move="${b.id}">Перенести</button>`:''}
        ${canReview?`<button class="btn-main" style="padding:7px 10px;font-size:.58rem" data-review="${b.id}">Отзыв</button>`:''}
      </div>
    </div></div>`;
  }).join('');
  list.querySelectorAll('[data-review]').forEach(b=>b.onclick=()=>openReviewModal(parseInt(b.dataset.review)));
  list.querySelectorAll('[data-cancel]').forEach(b=>b.onclick=()=>cancelBooking(parseInt(b.dataset.cancel)));
  list.querySelectorAll('[data-move]').forEach(b=>b.onclick=()=>openMoveModal(parseInt(b.dataset.move)));
}
function cancelBooking(id){
  const b=db.data.bookings.find(x=>x.id===id); if(!b) return;
  if(!confirm('Отменить заявку?')) return;
  b.status='cancelled'; db.save();
  notif.add(b.user_id,'Заявка №'+b.id+' отменена.');
  toast('Заявка отменена','ok'); renderCabinet();
}
function openMoveModal(id){
  const b=db.data.bookings.find(x=>x.id===id); if(!b) return;
  const dt=new Date(b.start_datetime);
  if((dt-new Date()) < 24*3600*1000){ toast('Перенести можно не позднее чем за 24 часа','err'); return; }
  const html=`<div class="modal fade" id="moveModal" tabindex="-1"><div class="modal-dialog modal-dialog-centered"><div class="modal-content modal-content-custom">
    <div class="modal-header" style="border-bottom:1px solid var(--line)"><h5 class="modal-title" style="font-size:.9rem;font-weight:800">Перенос заявки №${b.id}</h5><button class="btn-close" data-bs-dismiss="modal"></button></div>
    <div class="modal-body">
      <label class="form-label">Новая дата и время</label>
      <input type="datetime-local" class="form-control" id="moveDt" value="${b.start_datetime.slice(0,16)}">
    </div>
    <div class="modal-footer" style="border-top:1px solid var(--line)">
      <button class="btn-ghost" data-bs-dismiss="modal">Отмена</button>
      <button class="btn-red" id="saveMove">Сохранить</button>
    </div>
  </div></div></div>`;
  document.body.insertAdjacentHTML('beforeend',html);
  const modalEl=document.getElementById('moveModal');
  const modal=new bootstrap.Modal(modalEl);
  document.getElementById('saveMove').onclick=()=>{
    const val=document.getElementById('moveDt').value;
    if(!val){ toast('Укажите дату','err'); return; }
    const nd=new Date(val);
    if((nd-new Date())<24*3600*1000){ toast('Минимум 24 часа до начала','err'); return; }
    const date=val.slice(0,10), time=val.slice(11,16);
    if(bookingSvc.overlaps(b.hall_id, date, time, b.duration||2, b.id)){
      toast('Это время уже занято','err'); return;
    }
    b.start_datetime=val; db.save();
    notif.add(b.user_id,'Заявка №'+b.id+' перенесена.');
    modal.hide(); modalEl.addEventListener('hidden.bs.modal',()=>{modalEl.remove(); renderCabinet();});
    toast('Время перенесено','ok');
  };
  modalEl.addEventListener('hidden.bs.modal',()=>modalEl.remove());
  modal.show();
}
function openReviewModal(bookingId){
  const html=`<div class="modal fade" id="reviewModal" tabindex="-1"><div class="modal-dialog modal-dialog-centered"><div class="modal-content modal-content-custom">
    <div class="modal-header" style="border-bottom:1px solid var(--line)"><h5 class="modal-title" style="font-size:.9rem;font-weight:800">Отзыв о съёмке</h5><button class="btn-close" data-bs-dismiss="modal"></button></div>
    <div class="modal-body">
      <p class="bk-meta">Заявка №${bookingId}</p>
      <div class="stars mb-3" id="starBox">${[1,2,3,4,5].map(i=>`<i class="bi bi-star" data-star="${i}"></i>`).join('')}</div>
      <textarea class="form-control" id="reviewComment" rows="3" placeholder="Ваш комментарий..."></textarea>
    </div>
    <div class="modal-footer" style="border-top:1px solid var(--line)">
      <button class="btn-ghost" data-bs-dismiss="modal">Отмена</button>
      <button class="btn-red" id="saveReview">Отправить</button>
    </div>
  </div></div></div>`;
  document.body.insertAdjacentHTML('beforeend',html);
  const modalEl=document.getElementById('reviewModal'); const modal=new bootstrap.Modal(modalEl);
  let rating=0;
  modalEl.querySelectorAll('#starBox i').forEach(st=>{ st.onclick=()=>{ rating=parseInt(st.dataset.star);
    modalEl.querySelectorAll('#starBox i').forEach((s,i)=>{ s.className=i<rating?'bi bi-star-fill filled':'bi bi-star'; }); }; });
  document.getElementById('saveReview').onclick=()=>{
    if(!rating){ toast('Поставьте оценку','err'); return; }
    db.data.reviews.push({id:db.nextId(db.data.reviews), booking_id:bookingId, rating,
      comment:document.getElementById('reviewComment').value.trim(), approved:false, created_at:new Date().toISOString()});
    db.save(); modal.hide();
    modalEl.addEventListener('hidden.bs.modal',()=>{modalEl.remove(); renderCabinet();});
    toast('Отзыв отправлен на модерацию','ok');
  };
  modalEl.addEventListener('hidden.bs.modal',()=>modalEl.remove());
  modal.show();
}
function renderMyReviews(){
  const u=db.currentUser(); const wrap=document.getElementById('cab-reviews');
  const my=db.data.bookings.filter(b=>b.user_id===u.id).map(b=>b.id);
  const revs=db.data.reviews.filter(r=>my.includes(r.booking_id)).sort((a,b)=>b.id-a.id);
  if(!revs.length){ wrap.innerHTML=`<div class="panel text-center small text-secondary">Вы ещё не оставляли отзывы.</div>`; return; }
  wrap.innerHTML=`<div class="row g-3">${revs.map(r=>`
    <div class="col-12 col-md-6"><div class="bk-card">
      <div class="d-flex justify-content-between"><div style="color:var(--red)">${'★'.repeat(r.rating)}${'☆'.repeat(5-r.rating)}</div>
      <span class="status-badge">${r.approved?'Одобрен':'На модерации'}</span></div>
      <p class="bk-meta mt-2">${esc(r.comment||'')}</p>
      <div class="mt-auto d-flex gap-2" style="margin-top:12px">
        <button class="btn-ghost" style="padding:6px 10px;font-size:.58rem" data-edit-rev="${r.id}">Изменить</button>
        <button class="btn-ghost" style="padding:6px 10px;font-size:.58rem;color:var(--red)" data-del-rev="${r.id}">Удалить</button>
      </div>
    </div></div>`).join('')}</div>`;
  wrap.querySelectorAll('[data-del-rev]').forEach(b=>b.onclick=()=>{
    const id=parseInt(b.dataset.delRev);
    db.data.reviews=db.data.reviews.filter(r=>r.id!==id); db.save(); toast('Отзыв удалён','ok'); renderMyReviews();
  });
  wrap.querySelectorAll('[data-edit-rev]').forEach(b=>b.onclick=()=>{
    const id=parseInt(b.dataset.editRev); const r=db.data.reviews.find(x=>x.id===id); if(!r) return;
    const html=`<div class="modal fade" id="editRevModal" tabindex="-1"><div class="modal-dialog modal-dialog-centered"><div class="modal-content modal-content-custom">
      <div class="modal-header" style="border-bottom:1px solid var(--line)"><h5 class="modal-title" style="font-size:.9rem;font-weight:800">Редактировать отзыв</h5><button class="btn-close" data-bs-dismiss="modal"></button></div>
      <div class="modal-body">
        <label class="form-label">Оценка</label>
        <input type="number" class="form-control mb-2" id="editRating" min="1" max="5" value="${r.rating}">
        <label class="form-label">Комментарий</label>
        <textarea class="form-control" id="editComment" rows="3">${esc(r.comment||'')}</textarea>
      </div>
      <div class="modal-footer" style="border-top:1px solid var(--line)">
        <button class="btn-ghost" data-bs-dismiss="modal">Отмена</button>
        <button class="btn-red" id="saveEditRev">Сохранить</button>
      </div></div></div></div>`;
    document.body.insertAdjacentHTML('beforeend',html);
    const modalEl=document.getElementById('editRevModal'); const modal=new bootstrap.Modal(modalEl);
    document.getElementById('saveEditRev').onclick=()=>{
      r.rating=Math.min(5,Math.max(1,parseInt(document.getElementById('editRating').value)||5));
      r.comment=document.getElementById('editComment').value.trim();
      r.approved=false; db.save(); modal.hide();
      modalEl.addEventListener('hidden.bs.modal',()=>{modalEl.remove(); renderMyReviews();});
      toast('Отзыв обновлён и отправлен на модерацию','ok');
    };
    modalEl.addEventListener('hidden.bs.modal',()=>modalEl.remove());
    modal.show();
  });
}
function renderProfile(){
  const u=db.currentUser(); const wrap=document.getElementById('cab-profile');
  wrap.innerHTML=`<div class="panel" style="max-width:560px">
    <div class="mb-3"><label class="form-label">ФИО</label><input class="form-control" id="pfName" value="${esc(u.full_name)}" disabled></div>
    <div class="mb-3"><label class="form-label">Телефон</label><input class="form-control" id="pfPhone" value="${esc(u.phone)}"></div>
    <div class="mb-3"><label class="form-label">Email</label><input class="form-control" id="pfEmail" value="${esc(u.email)}"></div>
    <hr>
    <div class="mb-3"><label class="form-label">Новый пароль</label><input type="password" class="form-control" id="pfPass" placeholder="минимум 8 символов"></div>
    <button class="btn-main" id="saveProfile">Сохранить изменения</button>
  </div>`;
  document.getElementById('saveProfile').onclick=()=>{
    const phone=document.getElementById('pfPhone').value.trim();
    const email=document.getElementById('pfEmail').value.trim();
    const pass=document.getElementById('pfPass').value;
    const errors=[];
    if(!/^\+7 \d{3} \d{3} \d{2}-\d{2}$/.test(phone)) errors.push('Телефон в формате +7 XXX XXX XX-XX');
    if(!/^[^\s@]+@[^\s@]+\.[^\s@]+$/.test(email)) errors.push('Некорректный email');
    if(pass && pass.length<8) errors.push('Пароль минимум 8 символов');
    if(errors.length){ toast(errors[0],'err'); return; }
    u.phone=phone; u.email=email; if(pass) u.password=pass;
    db.save(); toast('Профиль обновлён','ok');
  };
}

function renderBookingForm(){
  const u=db.currentUser(); if(!u) return;
  const hallSel=document.getElementById('hallSelect');
  hallSel.innerHTML=db.data.halls.map(h=>`<option value="${h.id}">${esc(h.name)} — ${fmtMoney(h.price_per_hour)}/час</option>`).join('');
  const optSel=document.getElementById('optionsSelect');
  optSel.innerHTML=db.data.options.map(o=>`<option value="${o.id}">${esc(o.name)} (+${fmtMoney(o.price)})</option>`).join('');
  const dateInput=document.getElementById('dateInput');
  const today=new Date(); today.setMinutes(today.getMinutes()-today.getTimezoneOffset());
  dateInput.min=today.toISOString().slice(0,10);
  if(!dateInput.value) dateInput.value=today.toISOString().slice(0,10);
  renderSlotGrid(); updateCalc();
}
function updateCalc(){
  const hallId=document.getElementById('hallSelect').value;
  const date=document.getElementById('dateInput').value;
  const duration=parseInt(document.getElementById('durationInput').value)||1;
  const optionIds=Array.from(document.getElementById('optionsSelect').selectedOptions).map(o=>o.value);
  const promo=document.getElementById('promoInput').value.trim();
  const c=pricing.calc({hallId,date,duration,optionIds,promoCode:promo});
  document.getElementById('calcBase').textContent=fmtMoney(c.base);
  document.getElementById('calcOpts').textContent=fmtMoney(c.opts);
  document.getElementById('calcDiscount').textContent=fmtMoney(c.discount);
  document.getElementById('calcTotal').textContent=fmtMoney(c.total);
}
['hallSelect','dateInput','durationInput','optionsSelect','promoInput'].forEach(id=>{
  const el=document.getElementById(id); if(el) el.addEventListener('input',()=>{ updateCalc(); if(['hallSelect','dateInput'].includes(id)) renderSlotGrid(); });
});
function renderSlotGrid(){
  const hallId=document.getElementById('hallSelect').value;
  const date=document.getElementById('dateInput').value;
  const grid=document.getElementById('slotGrid'); if(!grid) return;
  if(!date){ grid.innerHTML=''; return; }
  const base=new Date(date);
  let html='';
  for(let i=0;i<7;i++){
    const d=new Date(base); d.setDate(base.getDate()+i);
    const ds=d.toISOString().slice(0,10);
    const busy=db.data.bookings.filter(b=>b.hall_id===+hallId && b.start_datetime.slice(0,10)===ds && b.status!=='cancelled');
    html+=`<div class="cal-cell ${busy.length?'busy':''}">
      <div class="day">${ds.slice(8,10)}.${ds.slice(5,7)}</div>
      ${busy.length ? busy.map(b=>`<span class="slot busy">${b.start_datetime.slice(11,16)}–${(parseInt(b.start_datetime.slice(11,13))+ (b.duration||2))%24}:00</span>`).join('') : `<span class="slot">свободно</span>`}
    </div>`;
  }
  grid.innerHTML=html;
}
const bookingForm=document.getElementById('bookingForm');
bookingForm.addEventListener('submit',async e=>{
  e.preventDefault(); clearErrors(bookingForm);
  const u=db.currentUser(); if(!u){showPage('login'); return;}
  const fd=new FormData(bookingForm);
  const date=fd.get('date'), time=fd.get('start_time')||'10:00';
  const duration=parseInt(fd.get('duration'))||1;
  if(duration<1||duration>12){ showErrors(bookingForm,{duration:'Длительность 1–12 часов'}); return; }
  if(bookingSvc.overlaps(fd.get('hall_id'), date, time, duration)){
    toast('Выбранное время уже занято','err'); return;
  }
  const promo=document.getElementById('promoInput').value.trim();
  const calc=pricing.calc({hallId:fd.get('hall_id'), date, duration, optionIds:Array.from(document.getElementById('optionsSelect').selectedOptions).map(o=>o.value), promoCode:promo});
  const btn=document.getElementById('bookBtn'); setLoading(btn,true,'Отправка...');
  await delay(300);
  const dtStr=date+'T'+time;
  const newId=db.nextId(db.data.bookings);
  db.data.bookings.push({id:newId, user_id:u.id, hall_id:parseInt(fd.get('hall_id')),
    start_datetime:dtStr, duration, payment_method:fd.get('payment_method'),
    options:Array.from(document.getElementById('optionsSelect').selectedOptions).map(o=>parseInt(o.value)),
    total:calc.total, status:'new', created_at:new Date().toISOString()});
  if(promo){
    const p=db.data.promocodes.find(x=>x.code.toLowerCase()===promo.toLowerCase());
    if(p) p.used++;
  }
  db.save();
  notif.add(u.id,'Заявка №'+newId+' создана и ожидает подтверждения.');
  setLoading(btn,false);
  toast('Заявка отправлена администратору!','ok');
  bookingForm.reset(); showPage('cabinet');
});

let pieChart,revChart,lineChart;
document.addEventListener('click',e=>{
  const t=e.target.closest('[data-adm]'); if(!t) return; e.preventDefault();
  const tab=t.dataset.adm;
  document.querySelectorAll('#adminTabs .nav-link').forEach(a=>a.classList.toggle('active', a.dataset.adm===tab));
  ['dash','bookings','halls','services','promo','reviews'].forEach(k=>{
    const el=document.getElementById('adm-'+k); if(el) el.style.display = (k===tab?'block':'none');
  });
  if(tab==='dash') renderAdminDash();
  if(tab==='bookings') renderAdminTable();
  if(tab==='halls') renderHallsAdmin();
  if(tab==='services') renderServicesAdmin();
  if(tab==='promo') renderPromoAdmin();
  if(tab==='reviews') renderReviewsAdmin();
});
function renderAdmin(){
  renderAdminDash();
  renderHallFilter();
  renderAdminTable();
  renderHallsAdmin();
  renderServicesAdmin();
  renderPromoAdmin();
  renderReviewsAdmin();
}
function inPeriod(dt){
  const p=document.getElementById('periodSelect')?.value||'week';
  const d=new Date(dt), now=new Date();
  if(p==='today') return d.toDateString()===now.toDateString();
  if(p==='week'){ const w=new Date(now); w.setDate(now.getDate()-7); return d>=w; }
  if(p==='month'){ const m=new Date(now); m.setMonth(now.getMonth()-1); return d>=m; }
  return true;
}
function renderAdminDash(){
  const all=db.data.bookings.filter(b=>inPeriod(b.start_datetime));
  const newCnt=all.filter(b=>b.status==='new').length;
  const today=new Date().toISOString().slice(0,10);
  const todayConfirmed=all.filter(b=>b.status==='scheduled'&&b.start_datetime.slice(0,10)===today).length;
  const revenue=all.filter(b=>b.status!=='cancelled').reduce((s,b)=>s+(b.total||0),0);
  const hours=all.filter(b=>b.status!=='cancelled').reduce((s,b)=>s+(b.duration||2),0);
  const load=Math.min(100, Math.round(hours/(3*12*7)*100));
  const counts={};
  all.forEach(b=>(b.options||[]).forEach(id=>{ const o=db.data.options.find(x=>x.id===id); if(o) counts[o.name]=(counts[o.name]||0)+1; }));
  const popOpt=Object.entries(counts).sort((a,b)=>b[1]-a[1])[0]?.[0]||'—';
  document.getElementById('kpiRow').innerHTML=[
    {i:'bi-collection',t:'Всего заявок',v:all.length},
    {i:'bi-hourglass-split',t:'Новых',v:newCnt},
    {i:'bi-calendar-check',t:'Подтверждено на сегодня',v:todayConfirmed},
    {i:'bi-cash-coin',t:'Выручка',v:fmtMoney(revenue)},
    {i:'bi-speedometer2',t:'Загруженность',v:load+'%'},
    {i:'bi-star',t:'Популярный сервис',v:popOpt}
  ].map(k=>`<div class="col-6 col-lg-4"><div class="kpi h-100">
    <i class="bi ${k.i} kpi-ico"></i><div class="num mt-2">${k.v}</div><div class="kpi-label">${k.t}</div>
  </div></div>`).join('');
  renderCharts(all);
}
function renderCharts(list){
  const hallCounts=db.data.halls.map(h=>({name:h.name,count:list.filter(b=>b.hall_id===h.id).length}));
  if(pieChart) pieChart.destroy();
  pieChart=new Chart(document.getElementById('pieChart'),{type:'doughnut',
    data:{labels:hallCounts.map(h=>h.name), datasets:[{data:hallCounts.map(h=>h.count),
      backgroundColor:['#ff3b1f','#0d0d0d','#8a8a8a'],borderColor:'#fff',borderWidth:2}]},
    options:{plugins:{legend:{position:'bottom',labels:{color:'#0d0d0d',boxWidth:12,font:{size:11}}}}}});
  const months={};
  list.filter(b=>b.status!=='cancelled').forEach(b=>{
    const m=b.start_datetime.slice(0,7);
    months[m]=(months[m]||0)+(b.total||0);
  });
  const mLabels=Object.keys(months).sort();
  if(revChart) revChart.destroy();
  revChart=new Chart(document.getElementById('revChart'),{type:'bar',
    data:{labels:mLabels, datasets:[{label:'Выручка ₽', data:mLabels.map(m=>months[m]),
      backgroundColor:'#ff3b1f'}]},
    options:{plugins:{legend:{display:false}},scales:{y:{beginAtZero:true}}}});
  const days=['Вс','Пн','Вт','Ср','Чт','Пт','Сб'];
  const counts=new Array(7).fill(0);
  list.forEach(b=>{ counts[new Date(b.start_datetime).getDay()]++; });
  if(lineChart) lineChart.destroy();
  lineChart=new Chart(document.getElementById('lineChart'),{type:'bar',
    data:{labels:days, datasets:[{label:'Заявок', data:counts, backgroundColor:'#0d0d0d', hoverBackgroundColor:'#ff3b1f'}]},
    options:{plugins:{legend:{display:false}},scales:{y:{ticks:{stepSize:1}}}}});
}
function renderHallFilter(){
  const sel=document.getElementById('fHall'); if(!sel) return;
  const cur=sel.value;
  sel.innerHTML='<option value="">Все</option>'+db.data.halls.map(h=>`<option value="${h.id}">${esc(h.name)}</option>`).join('');
  sel.value=cur;
}
function filteredBookings(){
  const st=document.getElementById('fStatus').value;
  const hall=document.getElementById('fHall').value;
  const date=document.getElementById('fDate').value;
  const q=(document.getElementById('fSearch').value||'').toLowerCase().trim();
  return db.data.bookings.filter(b=>{
    if(st&&b.status!==st) return false;
    if(hall&&b.hall_id!==parseInt(hall)) return false;
    if(date&&b.start_datetime.slice(0,10)!==date) return false;
    if(q){ const u=db.data.users.find(u=>u.id===b.user_id)||{}; const hay=((u.full_name||'')+' '+(u.phone||'')).toLowerCase(); if(!hay.includes(q)) return false; }
    return true;
  }).sort((a,b)=>b.id-a.id);
}
function renderAdminTable(){
  const list=filteredBookings();
  const tWrap=document.getElementById('adminTableWrap'), cWrap=document.getElementById('adminCardsWrap');
  if(!list.length){ tWrap.innerHTML=`<div class="panel text-center" style="color:var(--muted);font-size:.72rem">Заявок по фильтру не найдено</div>`; cWrap.innerHTML=''; return; }
  tWrap.innerHTML=`<div class="panel p-0" style="overflow-x:auto"><table class="table-dark-custom">
    <thead><tr><th>№</th><th>ФИО</th><th>Телефон</th><th>Зал</th><th>Дата/время</th><th>Оплата</th><th>Статус</th></tr></thead>
    <tbody>${list.map(b=>{
      const u=db.data.users.find(u=>u.id===b.user_id)||{};
      const h=db.data.halls.find(h=>h.id===b.hall_id)||{};
      return `<tr><td>${b.id}</td><td>${esc(u.full_name||'—')}</td><td>${esc(u.phone||'—')}</td>
        <td>${esc(h.name||'—')}</td><td>${fmtDT(b.start_datetime)}</td>
        <td>${b.payment_method==='cash'?'Очно':'СБП'}</td><td>${statusSelect(b)}</td></tr>`;
    }).join('')}</tbody></table></div>`;
  cWrap.innerHTML=list.map(b=>{
    const u=db.data.users.find(u=>u.id===b.user_id)||{};
    const h=db.data.halls.find(h=>h.id===b.hall_id)||{};
    return `<div class="col-12 col-md-6 col-lg-4"><div class="bk-card">
      <div class="d-flex justify-content-between align-items-start gap-2 mb-2">
        <h5>№${b.id} · ${esc(h.name||'—')}</h5><span class="status-badge st-${b.status}">${statusText(b.status)}</span>
      </div>
      <p class="bk-meta"><i class="bi bi-person"></i> ${esc(u.full_name||'—')}</p>
      <p class="bk-meta"><i class="bi bi-telephone"></i> ${esc(u.phone||'—')}</p>
      <p class="bk-meta"><i class="bi bi-calendar"></i> ${fmtDT(b.start_datetime)}</p>
      <p class="bk-meta mb-2"><i class="bi bi-wallet2"></i> ${b.payment_method==='cash'?'Очно':'СБП'}</p>
      ${statusSelect(b)}
    </div></div>`;
  }).join('');
  document.querySelectorAll('select[data-bk]').forEach(sel=>{
    sel.onchange=()=>{
      const id=parseInt(sel.dataset.bk); const b=db.data.bookings.find(x=>x.id===id);
      if(b){ b.status=sel.value; db.save();
        notif.add(b.user_id,'Статус заявки №'+b.id+': '+statusText(b.status));
        toast('Статус обновлён','ok'); renderAdmin(); }
    };
  });
}
function statusText(s){return {new:'Новая',scheduled:'Съёмка назначена',completed:'Завершено',cancelled:'Отменено'}[s];}
function statusSelect(b){
  return `<select class="form-select form-select-sm" data-bk="${b.id}" style="min-width:150px;padding:6px 8px;font-size:.66rem">
    ${['new','scheduled','completed','cancelled'].map(s=>`<option value="${s}" ${b.status===s?'selected':''}>${statusText(s)}</option>`).join('')}
  </select>`;
}
['fStatus','fHall','fDate','fSearch'].forEach(id=>{
  const el=document.getElementById(id); if(el) el.addEventListener('input',renderAdminTable);
});
function renderHallsAdmin(){
  const wrap=document.getElementById('hallsAdminList'); if(!wrap) return;
  wrap.innerHTML=db.data.halls.map(h=>`<div class="col-12 col-md-6 col-lg-4"><div class="bk-card">
    <h5>${esc(h.name)}</h5>
    <p class="bk-meta">${esc(h.description)}</p>
    <p class="bk-meta"><strong>${fmtMoney(h.price_per_hour)}/час</strong> · ${h.area} м² · ${h.height} м</p>
    <div class="mt-auto d-flex gap-2" style="margin-top:12px">
      <button class="btn-ghost" style="padding:6px 10px;font-size:.58rem" data-edit-hall="${h.id}">Редактировать</button>
    </div>
  </div></div>`).join('');
  wrap.querySelectorAll('[data-edit-hall]').forEach(b=>b.onclick=()=>{
    const h=db.data.halls.find(x=>x.id===parseInt(b.dataset.editHall));
    const html=`<div class="modal fade" id="editHallModal" tabindex="-1"><div class="modal-dialog modal-dialog-centered"><div class="modal-content modal-content-custom">
      <div class="modal-header" style="border-bottom:1px solid var(--line)"><h5 class="modal-title" style="font-size:.9rem;font-weight:800">Редактировать зал</h5><button class="btn-close" data-bs-dismiss="modal"></button></div>
      <div class="modal-body">
        <label class="form-label">Название</label><input class="form-control mb-2" id="ehName" value="${esc(h.name)}">
        <label class="form-label">Описание</label><textarea class="form-control mb-2" id="ehDesc" rows="2">${esc(h.description)}</textarea>
        <label class="form-label">Цена/час</label><input class="form-control mb-2" id="ehPrice" type="number" value="${h.price_per_hour}">
        <label class="form-label">Фото (путь)</label><input class="form-control" id="ehImage" value="${esc(h.image)}">
      </div>
      <div class="modal-footer" style="border-top:1px solid var(--line)">
        <button class="btn-ghost" data-bs-dismiss="modal">Отмена</button>
        <button class="btn-red" id="saveHall">Сохранить</button>
      </div></div></div></div>`;
    document.body.insertAdjacentHTML('beforeend',html);
    const modalEl=document.getElementById('editHallModal'); const modal=new bootstrap.Modal(modalEl);
    document.getElementById('saveHall').onclick=()=>{
      h.name=document.getElementById('ehName').value.trim();
      h.description=document.getElementById('ehDesc').value.trim();
      h.price_per_hour=parseInt(document.getElementById('ehPrice').value)||h.price_per_hour;
      h.image=document.getElementById('ehImage').value.trim();
      db.save(); modal.hide();
      modalEl.addEventListener('hidden.bs.modal',()=>{modalEl.remove(); renderHallsAdmin();});
      toast('Зал обновлён','ok');
    };
    modalEl.addEventListener('hidden.bs.modal',()=>modalEl.remove());
    modal.show();
  });
}
function renderServicesAdmin(){
  const wrap=document.getElementById('servicesAdminList'); if(!wrap) return;
  wrap.innerHTML=db.data.options.map(o=>`<div class="col-12 col-md-6 col-lg-4"><div class="bk-card">
    <h5>${esc(o.name)}</h5>
    <p class="bk-meta"><strong>${fmtMoney(o.price)}</strong></p>
    <div class="mt-auto d-flex gap-2" style="margin-top:12px">
      <button class="btn-ghost" style="padding:6px 10px;font-size:.58rem" data-edit-opt="${o.id}">Редактировать</button>
    </div>
  </div></div>`).join('');
  wrap.querySelectorAll('[data-edit-opt]').forEach(b=>b.onclick=()=>{
    const o=db.data.options.find(x=>x.id===parseInt(b.dataset.editOpt));
    const html=`<div class="modal fade" id="editOptModal" tabindex="-1"><div class="modal-dialog modal-dialog-centered"><div class="modal-content modal-content-custom">
      <div class="modal-header" style="border-bottom:1px solid var(--line)"><h5 class="modal-title" style="font-size:.9rem;font-weight:800">Редактировать услугу</h5><button class="btn-close" data-bs-dismiss="modal"></button></div>
      <div class="modal-body">
        <label class="form-label">Название</label><input class="form-control mb-2" id="eoName" value="${esc(o.name)}">
        <label class="form-label">Цена</label><input class="form-control" id="eoPrice" type="number" value="${o.price}">
      </div>
      <div class="modal-footer" style="border-top:1px solid var(--line)">
        <button class="btn-ghost" data-bs-dismiss="modal">Отмена</button>
        <button class="btn-red" id="saveOpt">Сохранить</button>
      </div></div></div></div>`;
    document.body.insertAdjacentHTML('beforeend',html);
    const modalEl=document.getElementById('editOptModal'); const modal=new bootstrap.Modal(modalEl);
    document.getElementById('saveOpt').onclick=()=>{
      o.name=document.getElementById('eoName').value.trim();
      o.price=parseInt(document.getElementById('eoPrice').value)||o.price;
      db.save(); modal.hide();
      modalEl.addEventListener('hidden.bs.modal',()=>{modalEl.remove(); renderServicesAdmin();});
      toast('Услуга обновлена','ok');
    };
    modalEl.addEventListener('hidden.bs.modal',()=>modalEl.remove());
    modal.show();
  });
}
function renderPromoAdmin(){
  const wrap=document.getElementById('promoAdminList'); if(!wrap) return;
  wrap.innerHTML=`<div class="panel p-0" style="overflow-x:auto"><table class="table-dark-custom">
    <thead><tr><th>Код</th><th>Тип</th><th>Значение</th><th>Лимит</th><th>Использовано</th><th>Активен</th></tr></thead>
    <tbody>${db.data.promocodes.map(p=>`<tr>
      <td>${esc(p.code)}</td><td>${p.type==='percent'?'%':'₽'}</td><td>${p.value}</td><td>${p.limit}</td><td>${p.used}</td>
      <td>${p.active?'Да':'Нет'}</td></tr>`).join('')}</tbody></table></div>`;
}
document.getElementById('addPromoBtn').onclick=()=>{
  const code=document.getElementById('promoCode').value.trim();
  const value=parseInt(document.getElementById('promoValue').value);
  const type=document.getElementById('promoType').value;
  const limit=parseInt(document.getElementById('promoLimit').value)||100;
  if(!code||!value){ toast('Заполните код и значение','err'); return; }
  db.data.promocodes.push({id:db.nextId(db.data.promocodes), code, type, value, limit, used:0, active:true});
  db.save(); toast('Промокод добавлен','ok'); renderPromoAdmin();
};
function renderReviewsAdmin(){
  const wrap=document.getElementById('reviewsAdminList'); if(!wrap) return;
  const revs=db.data.reviews.sort((a,b)=>b.id-a.id);
  if(!revs.length){ wrap.innerHTML=`<div class="col-12 panel text-center small text-secondary">Отзывов пока нет.</div>`; return; }
  wrap.innerHTML=revs.map(r=>{
    const b=db.data.bookings.find(x=>x.id===r.booking_id);
    const u=db.data.users.find(x=>x.id===b?.user_id);
    const h=db.data.halls.find(x=>x.id===b?.hall_id);
    return `<div class="col-12 col-md-6"><div class="bk-card">
      <div class="d-flex justify-content-between"><div style="color:var(--red)">${'★'.repeat(r.rating)}${'☆'.repeat(5-r.rating)}</div>
      <span class="status-badge">${r.approved?'Одобрен':'На модерации'}</span></div>
      <p class="bk-meta mt-2">${esc(r.comment||'')}</p>
      <p class="bk-meta">${esc(u?.full_name||'—')} · ${esc(h?.name||'—')}</p>
      <div class="mt-auto d-flex gap-2" style="margin-top:12px">
        ${!r.approved?`<button class="btn-red" style="padding:6px 10px;font-size:.58rem" data-approve="${r.id}">Одобрить</button>`:''}
        <button class="btn-ghost" style="padding:6px 10px;font-size:.58rem;color:var(--red)" data-hide="${r.id}">Скрыть</button>
      </div>
    </div></div>`;
  }).join('');
  wrap.querySelectorAll('[data-approve]').forEach(b=>b.onclick=()=>{
    const r=db.data.reviews.find(x=>x.id===parseInt(b.dataset.approve));
    if(r){ r.approved=true; db.save(); toast('Отзыв одобрен','ok'); renderReviewsAdmin(); renderHomeReviews(); }
  });
  wrap.querySelectorAll('[data-hide]').forEach(b=>b.onclick=()=>{
    const r=db.data.reviews.find(x=>x.id===parseInt(b.dataset.hide));
    if(r){ r.approved=false; db.save(); toast('Отзыв скрыт','ok'); renderReviewsAdmin(); renderHomeReviews(); }
  });
}
document.getElementById('btnRefresh').onclick=()=>{renderAdminDash(); renderAdminTable(); toast('Дашборд обновлён','ok');};
document.getElementById('viewTable').onclick=()=>{
  document.getElementById('adminTableWrap').classList.remove('d-none');
  document.getElementById('adminCardsWrap').classList.add('d-none');
  document.getElementById('viewTable').classList.add('active');
  document.getElementById('viewCards').classList.remove('active');
};
document.getElementById('viewCards').onclick=()=>{
  document.getElementById('adminTableWrap').classList.add('d-none');
  document.getElementById('adminCardsWrap').classList.remove('d-none');
  document.getElementById('viewCards').classList.add('active');
  document.getElementById('viewTable').classList.remove('active');
};

renderNav();
renderHome();
showPage('home');
</script>
</body>
</html>
