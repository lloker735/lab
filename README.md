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
    --bg:#e9e9e7;
    --paper:#f2f2f0;
    --ink:#0d0d0d;
    --ink-2:#2a2a2a;
    --muted:#6b6b6b;
    --line:#0d0d0d;
    --red:#ff3b1f;
    --red-dark:#e02d13;
    --radius:14px;
  }
  *{box-sizing:border-box}
  html,body{background:var(--bg)}
  body{
    color:var(--ink);
    font-family:'Helvetica Neue',Arial,'Segoe UI',sans-serif;
    -webkit-font-smoothing:antialiased;
    min-height:100vh;
    padding:18px;
  }
  a{color:var(--ink); text-decoration:none}

  .frame{
    background:var(--paper);
    border:1px solid var(--line);
    border-radius:var(--radius);
    box-shadow:0 30px 60px rgba(0,0,0,.25), 0 2px 0 rgba(0,0,0,.08);
    overflow:hidden;
    min-height:calc(100vh - 36px);
    position:relative;
  }

  /* ===== ХЕДЕР ===== */
  .site-head{
    display:grid;
    grid-template-columns:auto 1fr auto;
    align-items:center;
    gap:20px;
    padding:18px 24px;
    border-bottom:1px solid rgba(13,13,13,.15);
  }
  .head-left{display:flex; align-items:center; gap:28px}
  .plus1{font-weight:700; font-size:1.1rem; letter-spacing:-.02em}
  .head-nav{display:flex; gap:22px; align-items:center; flex-wrap:wrap}
  .head-nav a, .head-nav button{
    font-size:.66rem; font-weight:600; letter-spacing:.12em; text-transform:uppercase;
    color:var(--ink); background:none; border:none; padding:0; cursor:pointer;
    position:relative;
  }
  .head-nav a:hover, .head-nav button:hover{color:var(--red)}
  .head-nav a::after{
    content:''; position:absolute; left:0; bottom:-4px; width:0; height:1px;
    background:var(--red); transition:width .25s ease;
  }
  .head-nav a:hover::after{width:100%}
  .head-right{display:flex; align-items:center; gap:14px}
  .dots{display:flex; gap:5px}
  .dots i{width:7px; height:7px; border-radius:50%; background:var(--ink); display:block; opacity:.85}
  .btn-red{
    background:var(--red); color:#fff; border:1px solid var(--ink);
    font-size:.66rem; font-weight:700; letter-spacing:.1em; text-transform:uppercase;
    padding:9px 16px; border-radius:999px; cursor:pointer;
    transition:transform .18s ease, background .18s ease;
  }
  .btn-red:hover{background:var(--red-dark); transform:translateY(-2px); color:#fff}
  .btn-ghost{
    background:transparent; color:var(--ink); border:1px solid var(--ink);
    font-size:.66rem; font-weight:700; letter-spacing:.1em; text-transform:uppercase;
    padding:9px 16px; border-radius:999px; cursor:pointer;
    transition:background .18s ease, color .18s ease, transform .18s ease;
  }
  .btn-ghost:hover{background:var(--ink); color:#fff; transform:translateY(-2px)}

  /* ===== ГЛАВНАЯ / ГЕРОЙ ===== */
  .hero{position:relative; padding:26px 24px 26px}
  .hero-grid{
    display:grid;
    grid-template-columns:1fr 1.15fr;
    gap:0;
    min-height:520px;
    position:relative;
  }
  .hero-left{
    display:flex; flex-direction:column; justify-content:space-between;
    padding:10px 24px 24px 0;
  }
  .eyebrow{
    font-size:.6rem; font-weight:700; letter-spacing:.14em; text-transform:uppercase;
    color:var(--muted); margin-bottom:14px;
  }
  .eyebrow-grid{display:grid; grid-template-columns:1fr 1fr; gap:18px; max-width:520px}
  .eyebrow-grid p{font-size:.66rem; line-height:1.55; color:var(--ink-2); margin:0; letter-spacing:.02em}
  .giant{
    font-size:clamp(5rem, 15vw, 11rem);
    line-height:.82; font-weight:800; letter-spacing:-.06em;
    margin:0; color:var(--ink);
  }
  .giant .dot{color:var(--red)}
  .num100{
    font-size:clamp(2.4rem,5vw,3.6rem);
    font-weight:800; letter-spacing:-.04em; line-height:1;
    display:flex; align-items:center; gap:8px;
  }
  .num100 .dash{width:34px; height:4px; background:var(--ink); display:inline-block}
  .num100 small{font-size:.55rem; letter-spacing:.18em; font-weight:600; color:var(--muted); margin-left:8px; text-transform:uppercase}

  .hero-right{position:relative; display:flex; align-items:flex-end; justify-content:flex-end}
  .red-block{
    background:var(--red);
    width:100%;
    height:58%;
    border-radius:2px;
    position:relative;
    margin-top:auto;
  }
  .hero-photo{
    position:absolute; right:4%; bottom:0;
    height:86%;
    width:auto;
    aspect-ratio:3/4;
    max-width:46%;
    background-size:cover;
    background-position:center;
    background-repeat:no-repeat;
    filter:grayscale(1) contrast(1.15);
    border-radius:2px;
    background-color:#2a2a2a;
  }
  .photo-label{
    position:absolute; right:10px; top:28%;
    writing-mode:vertical-rl;
    font-size:.58rem; font-weight:700; letter-spacing:.2em; text-transform:uppercase;
    color:var(--ink); background:rgba(242,242,240,.85); padding:10px 6px;
    border:1px solid rgba(13,13,13,.25);
  }
  .arrow-btn{
    position:absolute; left:0; bottom:0;
    width:44px; height:44px; background:var(--ink); color:#fff;
    border:none; display:flex; align-items:center; justify-content:center;
    font-size:1rem; cursor:pointer; transition:transform .18s ease, background .18s ease;
  }
  .arrow-btn:hover{background:var(--red); transform:translate(3px,-3px)}
  .slide-info{
    position:absolute; left:14px; bottom:58px;
    color:#fff; max-width:300px;
  }
  .slide-info h3{font-size:1.05rem; font-weight:800; letter-spacing:-.02em; margin:0 0 4px}
  .slide-info p{font-size:.64rem; line-height:1.5; margin:0 0 8px; opacity:.95}
  .slide-info .price{
    display:inline-block; background:var(--ink); color:#fff;
    font-size:.6rem; font-weight:700; letter-spacing:.1em; text-transform:uppercase;
    padding:6px 10px;
  }
  .slide-controls{
    position:absolute; left:14px; bottom:14px; display:flex; gap:6px; align-items:center;
  }
  .slide-controls button{
    width:30px; height:30px; border:1px solid #fff; background:rgba(13,13,13,.35);
    color:#fff; display:flex; align-items:center; justify-content:center; cursor:pointer;
    transition:background .18s ease;
  }
  .slide-controls button:hover{background:var(--ink)}
  .slide-dots{display:flex; gap:5px; margin-left:6px}
  .slide-dots i{width:8px; height:8px; border-radius:50%; background:rgba(255,255,255,.6); cursor:pointer; display:block; transition:background .2s}
  .slide-dots i.on{background:var(--red)}

  /* ===== СТРАНИЦЫ ===== */
  .page{display:none}
  .page.active{display:block; animation:fadeUp .35s ease}
  @keyframes fadeUp{from{opacity:0; transform:translateY(10px)}to{opacity:1; transform:translateY(0)}}
  .content-pad{padding:32px 24px 40px}
  .page-title{
    font-size:clamp(2rem,5vw,3.4rem); font-weight:800; letter-spacing:-.05em; line-height:.95;
    margin:0 0 6px;
  }
  .page-title .dot{color:var(--red)}
  .page-sub{font-size:.68rem; letter-spacing:.12em; text-transform:uppercase; color:var(--muted); margin-bottom:26px}

  .panel{
    background:#fff;
    border:1px solid var(--line);
    border-radius:2px;
    padding:26px;
  }
  .form-label{
    font-size:.62rem; font-weight:700; letter-spacing:.12em; text-transform:uppercase;
    margin-bottom:6px;
  }
  .form-control, .form-select{
    background:var(--paper);
    border:1px solid var(--ink);
    border-radius:2px;
    color:var(--ink);
    font-size:.8rem;
    padding:10px 12px;
    transition:border-color .2s ease, box-shadow .2s ease, background .2s ease;
  }
  .form-control:focus, .form-select:focus{
    background:#fff; border-color:var(--red);
    box-shadow:0 0 0 2px rgba(255,59,31,.2); color:var(--ink);
  }
  .form-control::placeholder{color:#9a9a9a; opacity:1}
  .form-select option{background:#fff; color:var(--ink)}
  .invalid-feedback{font-size:.66rem; color:var(--red-dark)}
  .is-invalid{border-color:var(--red) !important; animation:shake .3s}
  @keyframes shake{0%,100%{transform:translateX(0)}25%{transform:translateX(-4px)}75%{transform:translateX(4px)}}

  .btn-main{
    width:100%; background:var(--ink); color:#fff; border:1px solid var(--ink);
    font-size:.7rem; font-weight:700; letter-spacing:.14em; text-transform:uppercase;
    padding:13px 18px; cursor:pointer; border-radius:2px;
    transition:background .2s ease, transform .18s ease;
  }
  .btn-main:hover{background:var(--red); border-color:var(--red); transform:translateY(-2px)}
  .btn-main:disabled{opacity:.6; cursor:default; transform:none}
  .link-under{
    font-size:.68rem; letter-spacing:.06em; text-transform:uppercase; color:var(--ink);
    border-bottom:1px solid var(--ink); padding-bottom:1px;
    transition:color .2s ease, border-color .2s ease;
  }
  .link-under:hover{color:var(--red); border-color:var(--red)}

  /* ===== ТОСТЫ ===== */
  .toast-wrap{position:fixed; top:26px; right:26px; z-index:3000; display:flex; flex-direction:column; gap:8px}
  .app-toast{
    background:var(--ink); color:#fff; font-size:.7rem; letter-spacing:.08em; text-transform:uppercase;
    padding:12px 16px; border-left:4px solid var(--red);
    box-shadow:0 10px 30px rgba(0,0,0,.25); animation:slideIn .3s ease; min-width:220px;
  }
  .app-toast.err{background:var(--red)}
  .app-toast.ok{border-left-color:var(--ink); background:var(--ink)}
  @keyframes slideIn{from{opacity:0; transform:translateX(30px)}to{opacity:1; transform:translateX(0)}}
  .spin{display:inline-block; width:.8rem; height:.8rem; border:2px solid rgba(255,255,255,.4);
    border-top-color:#fff; border-radius:50%; animation:sp .6s linear infinite; margin-right:6px; vertical-align:-1px}
  @keyframes sp{to{transform:rotate(360deg)}}

  /* ===== КАБИНЕТ / КАРТОЧКИ ===== */
  .bk-card{
    background:#fff; border:1px solid var(--line); border-radius:2px; padding:18px;
    height:100%; display:flex; flex-direction:column;
    transition:transform .2s ease, box-shadow .2s ease;
  }
  .bk-card:hover{transform:translateY(-4px); box-shadow:0 14px 30px rgba(0,0,0,.12)}
  .bk-card h5{font-size:.95rem; font-weight:800; letter-spacing:-.02em; margin:0}
  .bk-meta{font-size:.66rem; color:var(--muted); letter-spacing:.04em; margin:2px 0}
  .status-badge{
    font-size:.56rem; font-weight:700; letter-spacing:.12em; text-transform:uppercase;
    padding:4px 8px; border:1px solid var(--ink); border-radius:999px; white-space:nowrap;
  }
  .st-new{background:var(--red); color:#fff; border-color:var(--red)}
  .st-scheduled{background:var(--ink); color:#fff}
  .st-completed{background:#fff; color:var(--ink)}
  .st-cancelled{background:#fff; color:var(--red); border-color:var(--red); text-decoration:line-through}

  /* ===== АДМИНКА ===== */
  .kpi{
    background:#fff; border:1px solid var(--line); border-radius:2px; padding:16px;
    transition:background .2s ease, color .2s ease;
  }
  .kpi:hover{background:var(--ink); color:#fff}
  .kpi:hover .kpi-label{color:#bbb}
  .kpi:hover .kpi-ico{color:var(--red)}
  .kpi .num{font-size:2rem; font-weight:800; letter-spacing:-.04em; line-height:1}
  .kpi-label{font-size:.58rem; font-weight:700; letter-spacing:.12em; text-transform:uppercase; color:var(--muted); margin-top:6px}
  .kpi-ico{font-size:1.1rem; color:var(--red)}
  .chart-box{background:#fff; border:1px solid var(--line); padding:14px; height:100%}
  .chart-box h6{font-size:.6rem; font-weight:700; letter-spacing:.12em; text-transform:uppercase; margin:0 0 8px}

  .filter-bar{background:#fff; border:1px solid var(--line); padding:14px; margin-bottom:14px}
  .filter-bar .form-control, .filter-bar .form-select{padding:7px 10px; font-size:.72rem}
  .table-dark-custom{width:100%; border-collapse:collapse; font-size:.74rem; background:#fff}
  .table-dark-custom thead th{
    font-size:.56rem; font-weight:700; letter-spacing:.12em; text-transform:uppercase;
    text-align:left; padding:10px 12px; border-bottom:1px solid var(--ink); color:var(--muted);
  }
  .table-dark-custom td{padding:10px 12px; border-bottom:1px solid rgba(13,13,13,.12); vertical-align:middle}
  .table-dark-custom tr:hover td{background:#fafafa}

  .view-toggle button{
    background:#fff; border:1px solid var(--ink); color:var(--ink);
    font-size:.6rem; font-weight:700; letter-spacing:.1em; text-transform:uppercase;
    padding:7px 12px; cursor:pointer;
  }
  .view-toggle button.active{background:var(--ink); color:#fff}

  /* ===== ФУТЕР ===== */
  .site-foot{
    border-top:1px solid var(--line); padding:22px 24px;
    display:grid; grid-template-columns:1.2fr 1fr 1fr; gap:20px;
    font-size:.66rem; letter-spacing:.04em;
  }
  .site-foot h6{font-size:.6rem; font-weight:700; letter-spacing:.14em; text-transform:uppercase; margin:0 0 8px}
  .site-foot a{border-bottom:1px solid rgba(13,13,13,.3)}
  .site-foot a:hover{color:var(--red); border-color:var(--red)}
  .foot-brand{font-size:1.4rem; font-weight:800; letter-spacing:-.05em; margin:0 0 6px}
  .foot-brand .dot{color:var(--red)}

  /* ===== МОДАЛКА ===== */
  .modal-content-custom{
    background:var(--paper); border:1px solid var(--ink); border-radius:2px; color:var(--ink);
  }
  .stars i{cursor:pointer; color:var(--ink); font-size:1.4rem; transition:transform .15s ease}
  .stars i:hover{transform:scale(1.15)}
  .stars i.filled{color:var(--red)}

  /* ===== АДАПТИВ ===== */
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
  }
</style>
</head>
<body>

<div class="toast-wrap" id="toastWrap"></div>

<div class="frame">

  <!-- ===== ХЕДЕР ===== -->
  <header class="site-head">
    <div class="head-left">
      <div class="plus1">+1</div>
      <nav class="head-nav" id="navLinks"></nav>
    </div>
    <div></div>
    <div class="head-right">
      <div class="dots"><i></i><i></i><i></i></div>
    </div>
  </header>

  <!-- ===================== ГЛАВНАЯ ===================== -->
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
  </section>

  <!-- ===================== РЕГИСТРАЦИЯ ===================== -->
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

  <!-- ===================== АВТОРИЗАЦИЯ ===================== -->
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

  <!-- ===================== ЛИЧНЫЙ КАБИНЕТ ===================== -->
  <section id="page-cabinet" class="page">
    <div class="content-pad">
      <div class="d-flex flex-wrap justify-content-between align-items-end gap-3 mb-4">
        <div>
          <h2 class="page-title">Кабинет<span class="dot">.</span></h2>
          <div class="page-sub mb-0">Мои заявки и отзывы</div>
        </div>
        <button class="btn-red" data-nav="booking"><i class="bi bi-plus-lg"></i> Новая заявка</button>
      </div>
      <div id="cabinetList" class="row g-3"></div>
    </div>
  </section>

  <!-- ===================== ФОРМА ЗАЯВКИ ===================== -->
  <section id="page-booking" class="page">
    <div class="content-pad">
      <div class="row justify-content-center">
        <div class="col-12 col-md-9 col-lg-7">
          <h2 class="page-title">Заявка<span class="dot">.</span></h2>
          <div class="page-sub">Бронирование съёмочного зала</div>
          <div class="panel">
            <form id="bookingForm" novalidate>
              <div class="mb-3">
                <label class="form-label">Съёмочный зал</label>
                <select class="form-select" name="hall_id" id="hallSelect"></select>
              </div>
              <div class="mb-3">
                <label class="form-label">Дополнительные опции</label>
                <select class="form-select" name="options" id="optionsSelect" multiple size="3"></select>
                <small style="font-size:.62rem; color:var(--muted)">Удерживайте Ctrl/Cmd для выбора нескольких</small>
              </div>
              <div class="mb-3">
                <label class="form-label">Дата и время начала съёмки</label>
                <input type="datetime-local" class="form-control" name="start_datetime" id="dtInput">
                <div class="invalid-feedback" data-err="start_datetime"></div>
              </div>
              <div class="mb-3">
                <label class="form-label">Способ оплаты</label>
                <select class="form-select" name="payment_method">
                  <option value="cash">При очном посещении</option>
                  <option value="sbp">Перевод по СБП</option>
                </select>
              </div>
              <button class="btn-main" type="submit" id="bookBtn">Отправить</button>
            </form>
          </div>
        </div>
      </div>
    </div>
  </section>

  <!-- ===================== АДМИНКА ===================== -->
  <section id="page-admin" class="page">
    <div class="content-pad">
      <div class="d-flex flex-wrap justify-content-between align-items-end gap-3 mb-4">
        <div>
          <h2 class="page-title">Admin<span class="dot">.</span></h2>
          <div class="page-sub mb-0">Панель администратора</div>
        </div>
        <button class="btn-ghost" id="btnRefresh"><i class="bi bi-arrow-clockwise"></i> Обновить</button>
      </div>

      <div class="row g-3 mb-3" id="kpiRow"></div>

      <div class="row g-3 mb-3">
        <div class="col-12 col-lg-6">
          <div class="chart-box"><h6>Популярность залов</h6><canvas id="pieChart" height="200"></canvas></div>
        </div>
        <div class="col-12 col-lg-6">
          <div class="chart-box"><h6>Динамика заявок по дням недели</h6><canvas id="lineChart" height="200"></canvas></div>
        </div>
      </div>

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
  </section>

  <!-- ===== ФУТЕР ===== -->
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
/* =========================================================
   ЛОКАЛЬНАЯ БАЗА ДАННЫХ (localStorage)
   ========================================================= */
const DB_KEY='contentlab_db_v5', SESSION_KEY='contentlab_session';
const SEED={
  users:[{id:1,login:'admin01',password:'Admin12345',full_name:'Администратор Портал',
    phone:'+7 (900) 000-00-00',email:'admin@contentlab.ru',role:'admin'}],
  halls:[
    // Фото переставлены под названия:
    // imgs/1.jpeg — комната с неоновыми линиями → Неоновая комната
    // imgs/2.jpeg — пустая белая комната с хорошим светом → Зал с циклорамой
    // imgs/3.jpeg — интерьерная комната с полками и сиденьями → Интерьерный зал
    {id:1,name:'Неоновая комната',description:'RGB-подсветка и неоновые линии, атмосфера киберпанка.',price_per_hour:2000,
     image:'imgs/1.jpeg', fallback:'imgs/1.jpg'},
    {id:2,name:'Зал с циклорамой',description:'Профессиональный белый циклорам с ровным светом для съёмок в полный рост.',price_per_hour:2500,
     image:'imgs/2.jpeg', fallback:'imgs/2.jpg'},
    {id:3,name:'Интерьерный зал',description:'Уютный интерьер с полками и сиденьями для подкастов и лайфстайл-съёмок.',price_per_hour:1800,
     image:'imgs/3.jpeg', fallback:'imgs/3.jpg'}
  ],
  options:[
    {id:1,name:'Базовый свет',price:500},
    {id:2,name:'Цветной свет RGB',price:700},
    {id:3,name:'Дым-машина',price:1000}
  ],
  bookings:[],
  reviews:[]
};
function loadDB(){
  const r=localStorage.getItem(DB_KEY);
  if(!r){localStorage.setItem(DB_KEY,JSON.stringify(SEED)); return structuredClone(SEED);}
  try{
    const parsed=JSON.parse(r);
    if(!parsed.halls || !parsed.halls[0] || !parsed.halls[0].fallback){
      parsed.halls=SEED.halls;
      parsed.options=SEED.options;
      localStorage.setItem(DB_KEY,JSON.stringify(parsed));
    }
    return parsed;
  }catch{
    localStorage.setItem(DB_KEY,JSON.stringify(SEED)); return structuredClone(SEED);
  }
}
function saveDB(){localStorage.setItem(DB_KEY,JSON.stringify(db));}
let db=loadDB();
function nextId(a){return a.length?Math.max(...a.map(x=>x.id))+1:1;}
function getSession(){try{return JSON.parse(localStorage.getItem(SESSION_KEY))}catch{return null}}
function setSession(u){localStorage.setItem(SESSION_KEY,JSON.stringify(u));}
function clearSession(){localStorage.removeItem(SESSION_KEY);}
function currentUser(){const s=getSession(); if(!s)return null; return db.users.find(u=>u.id===s.id)||null;}

/* ===== Утилиты ===== */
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
function fmtMoney(n){return n.toLocaleString('ru-RU')+' ₽';}
function esc(s){return String(s).replace(/[&<>"']/g,c=>({'&':'&amp;','<':'&lt;','>':'&gt;','"':'&quot;',"'":'&#39;'}[c]));}
function delay(ms){return new Promise(r=>setTimeout(r,ms));}

/* =========================================================
   Навигация
   ========================================================= */
function showPage(name){
  const u=currentUser();
  if(name==='cabinet'&&!u){toast('Требуется авторизация','err'); name='login';}
  if(name==='booking'&&!u){toast('Требуется авторизация','err'); name='login';}
  if(name==='admin'&&(!u||u.role!=='admin')){toast('Доступ только для администратора','err'); name='login';}
  document.querySelectorAll('.page').forEach(p=>p.classList.remove('active'));
  const el=document.getElementById('page-'+name); if(el)el.classList.add('active');
  if(name==='cabinet')renderCabinet();
  if(name==='booking')renderBookingForm();
  if(name==='admin')renderAdmin();
  if(name==='home')renderHome();
  if(name==='register'){initRegisterForm();}
  renderNav();
  window.scrollTo({top:0,behavior:'smooth'});
}
function renderNav(){
  const u=currentUser();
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
  if(lb) lb.onclick=()=>{clearSession(); toast('Вы вышли','ok'); showPage('home');};
}
document.addEventListener('click',e=>{
  const a=e.target.closest('[data-nav]');
  if(a){e.preventDefault(); showPage(a.dataset.nav);}
});

/* =========================================================
   ДОКУМЕНТЫ
   ========================================================= */
const DOCS = {
  privacy: {
    title: 'Политика конфиденциальности',
    sub: 'Портал ContentLab · редакция 2025',
    body: `
      <p>Настоящая Политика конфиденциальности объясняет, какие сведения о посетителях и пользователях портала ContentLab мы получаем, зачем они нужны и как мы заботимся об их сохранности. Открывая сайт и пользуясь его возможностями, вы соглашаетесь с описанными ниже правилами.</p>

      <h2>1. Какие сведения мы собираем</h2>
      <ul>
        <li>логин и пароль (пароль хранится только в зашифрованном виде);</li>
        <li>фамилия, имя и отчество;</li>
        <li>контактный телефон и адрес электронной почты;</li>
        <li>данные о заявках: выбранный съёмочный зал, дата и время начала съёмки, дополнительные опции, способ оплаты;</li>
        <li>отзывы и оценки, которые вы оставляете после завершения съёмки.</li>
      </ul>

      <h2>2. Зачем нужны эти данные</h2>
      <p>Сведения используются исключительно для работы портала: чтобы создать и вести личный кабинет, принять и обработать заявку на бронирование, связаться с вами по вопросам съёмки и собрать обратную связь о качестве услуг. Мы не используем ваши данные для рекламных рассылок без отдельного на то согласия.</p>

      <h2>3. Передача сведений третьим лицам</h2>
      <p>Мы не продаём и не передаём персональные данные посторонним организациям. Исключение составляют случаи, прямо предусмотренные законодательством Российской Федерации, а также технические партнёры, которые обеспечивают работу хостинга и базы данных. Такие партнёры действуют по нашему поручению и обязаны соблюдать конфиденциальность.</p>

      <h2>4. Хранение и защита</h2>
      <p>Данные хранятся на серверах, расположенных на территории Российской Федерации. Доступ к ним имеют только уполномоченные сотрудники студии. Для защиты применяются шифрование паролей, разграничение прав доступа и регулярное резервное копирование.</p>

      <h2>5. Ваши права</h2>
      <p>Вы вправе в любой момент запросить сведения о своих данных, потребовать их уточнения, блокирования или удаления, а также отозвать согласие на обработку. Для этого достаточно написать на hello@contentlab.ru.</p>

      <h2>6. Изменения политики</h2>
      <p>Мы можем обновлять текст Политики. Актуальная редакция всегда доступна на этой странице; дата публикации указана в подзаголовке.</p>

      <p class="doc-note">Оператор: ООО «КонтентЛаб», г. Москва, ул. Съёмочная, 12. Контакты: hello@contentlab.ru, +7 (495) 123-45-67.</p>
    `
  },
  policy: {
    title: 'Политика обработки персональных данных',
    sub: 'Портал ContentLab · редакция 2025',
    body: `
      <p>Документ определяет порядок обработки персональных данных пользователей портала ContentLab и меры, которые мы принимаем для их защиты в соответствии с Федеральным законом № 152-ФЗ «О персональных данных».</p>

      <h2>1. Цели обработки</h2>
      <ul>
        <li>идентификация пользователя при входе в личный кабинет;</li>
        <li>приём и рассмотрение заявок на бронирование съёмочных залов;</li>
        <li>информирование о статусе заявки и подтверждение съёмки;</li>
        <li>сбор обратной связи и улучшение работы сервиса.</li>
      </ul>

      <h2>2. Правовые основания</h2>
      <p>Обработка осуществляется на основании согласия пользователя, которое он даёт при регистрации, а также в целях исполнения договора об оказании услуг бронирования.</p>

      <h2>3. Состав обрабатываемых данных</h2>
      <p>Логин, пароль (в хешированном виде), ФИО, телефон, адрес электронной почты, а также сведения о заявках и отзывах. Иные данные, не указанные в форме регистрации, не собираются.</p>

      <h2>4. Сроки и порядок хранения</h2>
      <p>Данные хранятся до достижения целей обработки либо до отзыва согласия пользователем. По истечении этого срока сведения удаляются или обезличиваются. Резервные копии хранятся не дольше 90 дней.</p>

      <h2>5. Меры защиты</h2>
      <p>Применяются организационные и технические меры: ограничение доступа сотрудников, использование защищённых каналов передачи, хеширование паролей, журналирование действий администраторов, регулярное обновление программного обеспечения.</p>

      <h2>6. Права субъекта данных</h2>
      <p>Пользователь может запросить перечень обрабатываемых сведений, потребовать их исправления или удаления, отозвать согласие. Запрос направляется на hello@contentlab.ru и рассматривается в течение 10 рабочих дней.</p>

      <h2>7. Согласие на обработку персональных данных</h2>
      <p>Оформляя регистрацию на портале ContentLab, пользователь свободно, своей волей и в своём интересе даёт согласие ООО «КонтентЛаб» (г. Москва, ул. Съёмочная, 12) на обработку своих персональных данных на условиях, изложенных ниже.</p>
      <p><strong>Перечень данных:</strong> фамилия, имя, отчество; логин; пароль; контактный телефон; адрес электронной почты; сведения о заявках на бронирование съёмочных залов и оставленных отзывах.</p>
      <p><strong>Цели обработки:</strong> регистрация и ведение личного кабинета; приём, проверка и обработка заявок на бронирование; связь с пользователем для подтверждения съёмки и уточнения деталей; сбор обратной связи о качестве услуг.</p>
      <p><strong>Действия с данными:</strong> согласие распространяется на сбор, запись, систематизацию, накопление, хранение, уточнение, извлечение, использование, передачу (предоставление, доступ), обезличивание, блокирование, удаление и уничтожение данных — как с использованием средств автоматизации, так и без них.</p>
      <p><strong>Срок действия и отзыв:</strong> согласие действует до достижения целей обработки либо до его отзыва. Пользователь вправе отозвать согласие в любой момент, направив письменное уведомление на hello@contentlab.ru. После отзыва данные будут удалены, если отсутствуют иные законные основания для их хранения.</p>
      <p><strong>Подтверждение:</strong> пользователь подтверждает, что ознакомлен с Политикой конфиденциальности и настоящей Политикой обработки персональных данных, понимает свои права и даёт согласие добровольно.</p>

      <h2>8. Заключительные положения</h2>
      <p>Политика действует с момента публикации и до её замены новой редакцией. При изменении законодательства положения документа приводятся в соответствие с требованиями.</p>

      <p class="doc-note">Ответственный за обработку ПДн: администратор портала ContentLab. Контакты: hello@contentlab.ru.</p>
    `
  }
};

document.addEventListener('click',e=>{
  const d=e.target.closest('[data-doc]');
  if(!d) return;
  e.preventDefault();
  const doc = DOCS[d.dataset.doc];
  if(!doc) return;
  const w = window.open('', '_blank');
  if(!w){ toast('Разрешите всплывающие окна','err'); return; }
  w.document.write(`<!DOCTYPE html><html lang="ru"><head><meta charset="utf-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>${doc.title} — ContentLab</title>
    <style>
      :root{--bg:#e9e9e7;--paper:#f2f2f0;--ink:#0d0d0d;--muted:#6b6b6b;--red:#ff3b1f;}
      *{box-sizing:border-box}
      body{margin:0;background:var(--bg);color:var(--ink);font-family:'Helvetica Neue',Arial,sans-serif;-webkit-font-smoothing:antialiased;padding:18px}
      .frame{background:var(--paper);border:1px solid var(--ink);border-radius:14px;box-shadow:0 30px 60px rgba(0,0,0,.25);min-height:calc(100vh - 36px);padding:40px 0}
      .doc-page{max-width:860px;margin:0 auto;padding:0 28px}
      .doc-page h1{font-size:clamp(1.6rem,4vw,2.4rem);font-weight:800;letter-spacing:-.04em;line-height:1;margin:0 0 6px}
      .doc-page .doc-sub{font-size:.66rem;letter-spacing:.14em;text-transform:uppercase;color:var(--muted);margin-bottom:28px;border-bottom:1px solid rgba(13,13,13,.15);padding-bottom:14px}
      .doc-page h2{font-size:.72rem;font-weight:800;letter-spacing:.1em;text-transform:uppercase;margin:26px 0 8px;color:var(--ink)}
      .doc-page h2::before{content:'';display:inline-block;width:16px;height:2px;background:var(--red);vertical-align:middle;margin-right:8px}
      .doc-page p{font-size:.9rem;line-height:1.7;margin:0 0 10px;color:#1a1a1a}
      .doc-page ul{font-size:.9rem;line-height:1.7;padding-left:20px;margin:0 0 10px;color:#1a1a1a}
      .doc-page li{margin-bottom:4px}
      .doc-page strong{font-weight:700}
      .doc-page .doc-note{font-size:.72rem;color:var(--muted);margin-top:30px;padding-top:14px;border-top:1px solid rgba(13,13,13,.2);letter-spacing:.03em}
      .doc-back{display:inline-block;margin-bottom:20px;font-size:.62rem;font-weight:700;letter-spacing:.12em;text-transform:uppercase;color:var(--ink);text-decoration:none;border-bottom:1px solid var(--ink);padding-bottom:2px;cursor:pointer}
      .doc-back:hover{color:var(--red);border-color:var(--red)}
      @media(max-width:600px){body{padding:10px}.doc-page{padding:0 18px}.frame{padding:26px 0}}
    </style>
  </head><body>
    <div class="frame">
      <div class="doc-page">
        <a class="doc-back" onclick="window.close()">← Закрыть документ</a>
        <h1>${doc.title}</h1>
        <div class="doc-sub">${doc.sub}</div>
        ${doc.body}
      </div>
    </div>
  </body></html>`);
  w.document.close();
});

/* =========================================================
   ГЛАВНАЯ: слайдер + фото из imgs/1.jpeg, 2.jpeg, 3.jpeg
   ========================================================= */
let slideIdx=0;
function renderHome(){
  const hall=db.halls[slideIdx];
  const info=document.getElementById('slideInfo');
  info.innerHTML=`<h3>${esc(hall.name)}</h3>
    <p>${esc(hall.description)}</p>
    <span class="price">${fmtMoney(hall.price_per_hour)} / час</span>`;
  setHeroPhoto(hall);
  document.getElementById('slideNum').textContent=String(slideIdx+1).padStart(2,'0');

  const dots=document.getElementById('slideDots');
  dots.innerHTML=db.halls.map((_,i)=>`<i class="${i===slideIdx?'on':''}" data-slide="${i}"></i>`).join('');
  dots.querySelectorAll('i').forEach(d=>d.onclick=()=>{slideIdx=parseInt(d.dataset.slide); renderHome();});

  document.getElementById('heroBook').onclick=()=>{
    const u=currentUser();
    if(!u){toast('Войдите, чтобы забронировать','err'); showPage('login'); return;}
    showPage('booking');
    const sel=document.getElementById('hallSelect'); if(sel) sel.value=hall.id;
  };
}
function setHeroPhoto(hall){
  const el=document.getElementById('heroPhoto');
  if(!el) return;
  // Основной путь: imgs/1.jpeg, imgs/2.jpeg, imgs/3.jpeg + запасные варианты
  const bases=[
    hall.image,
    hall.fallback,
    'imgs/'+hall.id+'.jpeg',
    'imgs/'+hall.id+'.jpg',
    'imgs/'+hall.id+'.png',
    'imgs/'+hall.id+'.webp'
  ];
  el.style.backgroundImage='';
  tryImage([...new Set(bases.filter(Boolean))], 0, el);
}
function tryImage(list, idx, el){
  if(idx>=list.length){
    el.style.background='linear-gradient(135deg,#333,#111)';
    return;
  }
  const url=list[idx];
  const img=new Image();
  img.onload=()=>{
    el.style.background='none';
    el.style.backgroundImage=`url('${url}')`;
    el.style.backgroundSize='cover';
    el.style.backgroundPosition='center';
    el.style.backgroundRepeat='no-repeat';
  };
  img.onerror=()=>tryImage(list, idx+1, el);
  img.src=url;
}
document.getElementById('prevSlide').onclick=()=>{slideIdx=(slideIdx-1+db.halls.length)%db.halls.length; renderHome();};
document.getElementById('nextSlide').onclick=()=>{slideIdx=(slideIdx+1)%db.halls.length; renderHome();};

/* =========================================================
   РЕГИСТРАЦИЯ — усиленная проверка всех полей
   ========================================================= */
const regForm=document.getElementById('registerForm');
const phoneInput=document.getElementById('phoneInput');

/* Автомаска телефона: +7 XXX XXX XX-XX */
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
phoneInput.addEventListener('focus',()=>{
  if(!phoneInput.value) phoneInput.value='+7 ';
});
phoneInput.addEventListener('blur',()=>{
  if(phoneInput.value.trim()==='+7' || phoneInput.value.trim()==='') phoneInput.value='';
});

/* Живая валидация при вводе: убираем ошибку, как только поле исправлено */
function bindLiveValidation(){
  const liveFields=['login','password','full_name','phone','email'];
  liveFields.forEach(name=>{
    const input=regForm.querySelector(`[name="${name}"]`);
    if(!input) return;
    input.addEventListener('input',()=>{
      const fd=new FormData(regForm);
      const d={
        login:(fd.get('login')||'').trim(),
        password:fd.get('password')||'',
        full_name:(fd.get('full_name')||'').trim(),
        phone:(fd.get('phone')||'').trim(),
        email:(fd.get('email')||'').trim(),
        consent:document.getElementById('consentChk').checked
      };
      const errs=validateRegister(d);
      const fb=regForm.querySelector(`[data-err="${name}"]`);
      if(!errs[name]){
        input.classList.remove('is-invalid');
        if(fb){fb.style.display='none'; fb.textContent='';}
      }
    });
  });
  const chk=document.getElementById('consentChk');
  if(chk){
    chk.addEventListener('change',()=>{
      if(chk.checked){
        chk.classList.remove('is-invalid');
        const fb=regForm.querySelector('[data-err="consent"]');
        if(fb){fb.style.display='none'; fb.textContent='';}
      }
    });
  }
}
bindLiveValidation();

/* Проверка уникальности логина (без учёта регистра) */
function isLoginTaken(login){
  return db.users.some(u=>u.login.toLowerCase()===login.toLowerCase());
}

/* Полная валидация формы регистрации */
function validateRegister(d){
  const e={};
  if(!d.login) e.login='Введите логин';
  else if(!/^[A-Za-z0-9]{6,}$/.test(d.login))
    e.login='Логин: латиница и цифры, минимум 6 символов';
  else if(isLoginTaken(d.login))
    e.login='Логин уже занят';

  if(!d.password) e.password='Введите пароль';
  else if(d.password.length<8)
    e.password='Пароль минимум 8 символов';

  if(!d.full_name) e.full_name='Введите ФИО';
  else if(!/^[А-Яа-яЁё\s]+$/u.test(d.full_name))
    e.full_name='ФИО: только кириллица и пробелы';

  if(!d.phone) e.phone='Введите телефон';
  else if(!/^\+7 \d{3} \d{3} \d{2}-\d{2}$/.test(d.phone))
    e.phone='Формат: +7 XXX XXX XX-XX';

  if(!d.email) e.email='Введите email';
  else if(!/^[^\s@]+@[^\s@]+\.[^\s@]+$/.test(d.email))
    e.email='Некорректный email (нужен символ @ и домен)';

  if(!d.consent)
    e.consent='Необходимо согласие с политиками';
  return e;
}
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

/* Подготовка формы регистрации при каждом открытии */
function initRegisterForm(){
  clearErrors(regForm);
  const chk=document.getElementById('consentChk');
  if(chk) chk.checked=false;
}

regForm.addEventListener('submit',async e=>{
  e.preventDefault();
  clearErrors(regForm);
  const fd=new FormData(regForm);
  const d={
    login:(fd.get('login')||'').trim(),
    password:fd.get('password')||'',
    full_name:(fd.get('full_name')||'').trim(),
    phone:(fd.get('phone')||'').trim(),
    email:(fd.get('email')||'').trim(),
    consent:document.getElementById('consentChk').checked
  };
  const errors=validateRegister(d);
  if(Object.keys(errors).length){
    showErrors(regForm,errors);
    toast('Исправьте ошибки в форме','err');
    return;
  }
  const btn=document.getElementById('regBtn');
  setLoading(btn,true,'Создание...');
  await delay(400);

  if(isLoginTaken(d.login)){
    setLoading(btn,false);
    showErrors(regForm,{login:'Логин уже занят'});
    toast('Логин уже занят','err');
    return;
  }

  db.users.push({
    id:nextId(db.users),
    login:d.login,
    password:d.password,
    full_name:d.full_name,
    phone:d.phone,
    email:d.email,
    role:'user'
  });
  saveDB();
  setLoading(btn,false);
  toast('Пользователь создан! Войдите.','ok');
  regForm.reset();
  showPage('login');
});

/* =========================================================
   АВТОРИЗАЦИЯ
   ========================================================= */
const loginForm=document.getElementById('loginForm');
loginForm.addEventListener('submit',async e=>{
  e.preventDefault();
  clearErrors(loginForm);
  const fd=new FormData(loginForm);
  const login=(fd.get('login')||'').trim();
  const password=fd.get('password')||'';
  const errBox=document.getElementById('loginError');
  const btn=document.getElementById('loginBtn');
  setLoading(btn,true,'Вход...');
  await delay(350);
  const user=db.users.find(u=>u.login.toLowerCase()===login.toLowerCase()&&u.password===password);
  setLoading(btn,false);
  if(!user){
    errBox.textContent='Неверный логин или пароль';
    errBox.classList.remove('d-none');
    loginForm.querySelector('[name="login"]').classList.add('is-invalid');
    loginForm.querySelector('[name="password"]').classList.add('is-invalid');
    toast('Неверные учётные данные','err');
    return;
  }
  setSession({id:user.id});
  toast('Добро пожаловать, '+user.full_name.split(' ')[0]+'!','ok');
  loginForm.reset();
  showPage(user.role==='admin'?'admin':'cabinet');
});

/* =========================================================
   ЛИЧНЫЙ КАБИНЕТ
   ========================================================= */
function renderCabinet(){
  const u=currentUser();
  const list=document.getElementById('cabinetList');
  const my=db.bookings.filter(b=>b.user_id===u.id).sort((a,b)=>b.id-a.id);
  if(!my.length){
    list.innerHTML=`<div class="col-12"><div class="panel text-center">
      <i class="bi bi-inbox" style="font-size:2rem; color:var(--muted)"></i>
      <p class="mt-2 mb-3" style="font-size:.75rem; color:var(--muted)">У вас пока нет заявок.</p>
      <button class="btn-main" style="max-width:260px; margin:0 auto" data-nav="booking">Создать заявку</button>
    </div></div>`;
    return;
  }
  list.innerHTML=my.map(b=>{
    const hall=db.halls.find(h=>h.id===b.hall_id);
    const rev=db.reviews.find(r=>r.booking_id===b.id);
    const statusText={new:'Новая',scheduled:'Съёмка назначена',completed:'Завершено',cancelled:'Отменено'}[b.status];
    const payText=b.payment_method==='cash'?'При очном посещении':'Перевод по СБП';
    const opts=(b.options||[]).map(id=>db.options.find(o=>o.id===id)?.name).filter(Boolean);
    const canReview=b.status==='completed'&&!rev;
    return `<div class="col-12 col-md-6 col-lg-4">
      <div class="bk-card">
        <div class="d-flex justify-content-between align-items-start mb-2 gap-2">
          <h5>${esc(hall?.name||'—')}</h5>
          <span class="status-badge st-${b.status}">${statusText}</span>
        </div>
        <p class="bk-meta"><i class="bi bi-calendar"></i> ${fmtDT(b.start_datetime)}</p>
        <p class="bk-meta"><i class="bi bi-wallet2"></i> ${payText}</p>
        ${opts.length?`<p class="bk-meta"><i class="bi bi-sliders"></i> ${opts.join(', ')}</p>`:''}
        ${rev?`<div class="mt-2 p-2" style="border:1px solid var(--line); background:var(--paper)">
          <div style="color:var(--red)">${'★'.repeat(rev.rating)}${'☆'.repeat(5-rev.rating)}</div>
          <p class="bk-meta mb-0">${esc(rev.comment||'')}</p>
        </div>`:''}
        ${canReview?`<button class="btn-main mt-auto" style="margin-top:12px" data-review="${b.id}">
          <i class="bi bi-star"></i> Оставить отзыв</button>`:''}
      </div>
    </div>`;
  }).join('');
  list.querySelectorAll('[data-review]').forEach(btn=>{
    btn.onclick=()=>openReviewModal(parseInt(btn.dataset.review));
  });
}
function openReviewModal(bookingId){
  const modalHtml=`
  <div class="modal fade" id="reviewModal" tabindex="-1">
    <div class="modal-dialog modal-dialog-centered">
      <div class="modal-content modal-content-custom">
        <div class="modal-header" style="border-bottom:1px solid var(--line)">
          <h5 class="modal-title" style="font-size:.9rem; font-weight:800; letter-spacing:-.02em">Отзыв о съёмке</h5>
          <button class="btn-close" data-bs-dismiss="modal"></button>
        </div>
        <div class="modal-body">
          <p class="bk-meta">Заявка №${bookingId}</p>
          <div class="stars mb-3" id="starBox">
            ${[1,2,3,4,5].map(i=>`<i class="bi bi-star" data-star="${i}"></i>`).join('')}
          </div>
          <textarea class="form-control" id="reviewComment" rows="3" placeholder="Ваш комментарий..."></textarea>
        </div>
        <div class="modal-footer" style="border-top:1px solid var(--line)">
          <button class="btn-ghost" data-bs-dismiss="modal">Отмена</button>
          <button class="btn-red" id="saveReview">Отправить</button>
        </div>
      </div>
    </div>
  </div>`;
  document.body.insertAdjacentHTML('beforeend',modalHtml);
  const modalEl=document.getElementById('reviewModal');
  const modal=new bootstrap.Modal(modalEl);
  let rating=0;
  modalEl.querySelectorAll('#starBox i').forEach(st=>{
    st.onclick=()=>{
      rating=parseInt(st.dataset.star);
      modalEl.querySelectorAll('#starBox i').forEach((s,i)=>{
        s.className=i<rating?'bi bi-star-fill filled':'bi bi-star';
      });
    };
  });
  document.getElementById('saveReview').onclick=()=>{
    if(!rating){toast('Поставьте оценку','err'); return;}
    db.reviews.push({id:nextId(db.reviews),booking_id:bookingId,rating,
      comment:document.getElementById('reviewComment').value.trim(),created_at:new Date().toISOString()});
    saveDB();
    modal.hide();
    modalEl.addEventListener('hidden.bs.modal',()=>{modalEl.remove(); renderCabinet();});
    toast('Спасибо за отзыв!','ok');
  };
  modalEl.addEventListener('hidden.bs.modal',()=>modalEl.remove());
  modal.show();
}

/* =========================================================
   ФОРМА ЗАЯВКИ
   ========================================================= */
function renderBookingForm(){
  const hallSel=document.getElementById('hallSelect');
  hallSel.innerHTML=db.halls.map(h=>`<option value="${h.id}">${esc(h.name)} — ${fmtMoney(h.price_per_hour)}/час</option>`).join('');
  const optSel=document.getElementById('optionsSelect');
  optSel.innerHTML=db.options.map(o=>`<option value="${o.id}">${esc(o.name)} (+${fmtMoney(o.price)})</option>`).join('');
  const dt=document.getElementById('dtInput');
  const now=new Date(); now.setMinutes(now.getMinutes()-now.getTimezoneOffset());
  dt.min=now.toISOString().slice(0,16);
}
const bookingForm=document.getElementById('bookingForm');
bookingForm.addEventListener('submit',async e=>{
  e.preventDefault();
  clearErrors(bookingForm);
  const u=currentUser(); if(!u){showPage('login'); return;}
  const fd=new FormData(bookingForm);
  const dtStr=fd.get('start_datetime');
  const errors={};
  if(!dtStr) errors.start_datetime='Укажите дату и время';
  else{
    const chosen=new Date(dtStr);
    if(chosen<new Date()) errors.start_datetime='Нельзя выбрать прошедшую дату';
  }
  if(Object.keys(errors).length){showErrors(bookingForm,errors); toast('Проверьте дату','err'); return;}
  const btn=document.getElementById('bookBtn');
  setLoading(btn,true,'Отправка...');
  await delay(400);
  const selectedOpts=Array.from(document.getElementById('optionsSelect').selectedOptions).map(o=>parseInt(o.value));
  db.bookings.push({id:nextId(db.bookings),user_id:u.id,hall_id:parseInt(fd.get('hall_id')),
    start_datetime:dtStr,payment_method:fd.get('payment_method'),options:selectedOpts,
    status:'new',created_at:new Date().toISOString()});
  saveDB();
  setLoading(btn,false);
  toast('Заявка отправлена администратору!','ok');
  bookingForm.reset();
  showPage('cabinet');
});

/* =========================================================
   АДМИНКА
   ========================================================= */
let pieChart,lineChart;
function renderAdmin(){
  renderKPIs(); renderCharts(); renderHallFilter(); renderAdminTable();
}
function renderKPIs(){
  const all=db.bookings;
  const newCnt=all.filter(b=>b.status==='new').length;
  const today=new Date().toISOString().slice(0,10);
  const todayConfirmed=all.filter(b=>b.status==='scheduled'&&b.start_datetime.slice(0,10)===today).length;
  const paid=all.filter(b=>b.status!=='cancelled').length;
  const paidPct=all.length?Math.round(paid/all.length*100):0;
  document.getElementById('kpiRow').innerHTML=[
    {i:'bi-collection',t:'Всего заявок',v:all.length},
    {i:'bi-hourglass-split',t:'Новых (ожидают)',v:newCnt},
    {i:'bi-calendar-check',t:'Подтверждено на сегодня',v:todayConfirmed},
    {i:'bi-percent',t:'Оплаченных броней',v:paidPct+'%'}
  ].map(k=>`<div class="col-6 col-lg-3"><div class="kpi h-100">
    <i class="bi ${k.i} kpi-ico"></i>
    <div class="num mt-2">${k.v}</div>
    <div class="kpi-label">${k.t}</div>
  </div></div>`).join('');
}
function renderCharts(){
  const hallCounts=db.halls.map(h=>({name:h.name,count:db.bookings.filter(b=>b.hall_id===h.id).length}));
  const pieCtx=document.getElementById('pieChart').getContext('2d');
  if(pieChart) pieChart.destroy();
  pieChart=new Chart(pieCtx,{
    type:'doughnut',
    data:{labels:hallCounts.map(h=>h.name),
      datasets:[{data:hallCounts.map(h=>h.count),backgroundColor:['#ff3b1f','#0d0d0d','#8a8a8a'],borderColor:'#fff',borderWidth:2}]},
    options:{plugins:{legend:{position:'bottom',labels:{color:'#0d0d0d',boxWidth:12,font:{size:11}}}}}
  });
  const days=['Вс','Пн','Вт','Ср','Чт','Пт','Сб'];
  const counts=new Array(7).fill(0);
  db.bookings.forEach(b=>{const d=new Date(b.start_datetime); counts[d.getDay()]++;});
  const lineCtx=document.getElementById('lineChart').getContext('2d');
  if(lineChart) lineChart.destroy();
  lineChart=new Chart(lineCtx,{
    type:'bar',
    data:{labels:days,datasets:[{label:'Заявок',data:counts,
      backgroundColor:'#0d0d0d',borderColor:'#0d0d0d',borderWidth:1,hoverBackgroundColor:'#ff3b1f'}]},
    options:{plugins:{legend:{display:false}},
      scales:{x:{ticks:{color:'#0d0d0d',font:{size:10}},grid:{display:false}},
        y:{ticks:{color:'#0d0d0d',stepSize:1,font:{size:10}},grid:{color:'rgba(13,13,13,.08)'}}}}
  });
}
function renderHallFilter(){
  const sel=document.getElementById('fHall'); const cur=sel.value;
  sel.innerHTML='<option value="">Все</option>'+db.halls.map(h=>`<option value="${h.id}">${esc(h.name)}</option>`).join('');
  sel.value=cur;
}
function filteredBookings(){
  const st=document.getElementById('fStatus').value;
  const hall=document.getElementById('fHall').value;
  const date=document.getElementById('fDate').value;
  const q=(document.getElementById('fSearch').value||'').toLowerCase().trim();
  return db.bookings.filter(b=>{
    if(st&&b.status!==st) return false;
    if(hall&&b.hall_id!==parseInt(hall)) return false;
    if(date&&b.start_datetime.slice(0,10)!==date) return false;
    if(q){
      const u=db.users.find(u=>u.id===b.user_id)||{};
      const hay=((u.full_name||'')+' '+(u.phone||'')).toLowerCase();
      if(!hay.includes(q)) return false;
    }
    return true;
  }).sort((a,b)=>b.id-a.id);
}
function renderAdminTable(){
  const list=filteredBookings();
  const tWrap=document.getElementById('adminTableWrap');
  const cWrap=document.getElementById('adminCardsWrap');
  if(!list.length){
    tWrap.innerHTML=`<div class="panel text-center" style="color:var(--muted); font-size:.72rem">Заявок по фильтру не найдено</div>`;
    cWrap.innerHTML=''; return;
  }
  tWrap.innerHTML=`<div class="panel p-0" style="overflow-x:auto">
    <table class="table-dark-custom">
      <thead><tr><th>№</th><th>ФИО</th><th>Телефон</th><th>Зал</th><th>Дата/время</th><th>Оплата</th><th>Статус</th></tr></thead>
      <tbody>${list.map(b=>{
        const u=db.users.find(u=>u.id===b.user_id)||{};
        const h=db.halls.find(h=>h.id===b.hall_id)||{};
        return `<tr>
          <td>${b.id}</td><td>${esc(u.full_name||'—')}</td><td>${esc(u.phone||'—')}</td>
          <td>${esc(h.name||'—')}</td><td>${fmtDT(b.start_datetime)}</td>
          <td>${b.payment_method==='cash'?'Очно':'СБП'}</td>
          <td>${statusSelect(b)}</td></tr>`;
      }).join('')}</tbody>
    </table></div>`;
  cWrap.innerHTML=list.map(b=>{
    const u=db.users.find(u=>u.id===b.user_id)||{};
    const h=db.halls.find(h=>h.id===b.hall_id)||{};
    return `<div class="col-12 col-md-6 col-lg-4"><div class="bk-card">
      <div class="d-flex justify-content-between align-items-start gap-2 mb-2">
        <h5>№${b.id} · ${esc(h.name||'—')}</h5>
        <span class="status-badge st-${b.status}">${statusText(b.status)}</span>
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
      const id=parseInt(sel.dataset.bk);
      const b=db.bookings.find(x=>x.id===id);
      if(b){b.status=sel.value; saveDB(); toast('Статус обновлён','ok'); renderAdmin();}
    };
  });
}
function statusText(s){return {new:'Новая',scheduled:'Съёмка назначена',completed:'Завершено',cancelled:'Отменено'}[s];}
function statusSelect(b){
  return `<select class="form-select form-select-sm" data-bk="${b.id}" style="min-width:150px; padding:6px 8px; font-size:.66rem">
    ${['new','scheduled','completed','cancelled'].map(s=>`<option value="${s}" ${b.status===s?'selected':''}>${statusText(s)}</option>`).join('')}
  </select>`;
}
['fStatus','fHall','fDate','fSearch'].forEach(id=>{
  const el=document.getElementById(id); if(el) el.addEventListener('input',renderAdminTable);
});
document.getElementById('btnRefresh').onclick=()=>{renderKPIs(); renderCharts(); renderAdminTable(); toast('Дашборд обновлён','ok');};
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

/* =========================================================
   СТАРТ
   ========================================================= */
renderNav();
renderHome();
showPage('home');
</script>
</body>
</html>
