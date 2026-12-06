
<html lang="ru">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Бухгалтерские услуги — [Название компании]</title>
<meta name="description" content="Ведение бухгалтерского и налогового учёта, отчётность, регистрация ИП и ООО. Опыт более 10 лет. Первая консультация бесплатно.">
<meta property="og:title" content="Бухгалтерские услуги — [Название компании]">
<meta property="og:description" content="Ведение учёта, отчётность, регистрация бизнеса. Первая консультация бесплатно.">
<style>
  :root {
    --primary: #1f4e79;      /* основной синий */
    --primary-dark: #163a5a;
    --accent: #c9a227;       /* золотой акцент */
    --bg: #f5f7fa;
    --text: #1c2733;
    --muted: #5c6b7a;
    --card: #ffffff;
    --border: #e2e8ef;
    --radius: 14px;
  }
  * { box-sizing: border-box; margin: 0; padding: 0; }
  html { scroll-behavior: smooth; }
  body {
    font-family: system-ui, -apple-system, "Segoe UI", Roboto, Arial, sans-serif;
    color: var(--text); background: var(--bg); line-height: 1.6;
  }
  img { max-width: 100%; display: block; border-radius: var(--radius); }
  a { color: var(--primary); }

  /* ===== Шапка ===== */
  header.site-header {
    position: sticky; top: 0; z-index: 100;
    background: rgba(255,255,255,.95); backdrop-filter: blur(8px);
    border-bottom: 1px solid var(--border);
  }
  .nav-wrap {
    max-width: 1140px; margin: 0 auto; padding: .8rem 1.2rem;
    display: flex; align-items: center; justify-content: space-between; gap: 1rem;
  }
  .logo {
    font-weight: 800; font-size: 1.15rem; color: var(--primary);
    text-decoration: none; display: flex; align-items: center; gap: .5rem;
  }
  .logo::before { content: "₽"; background: var(--primary); color: #fff; width: 32px; height: 32px; border-radius: 8px; display: grid; place-items: center; font-size: 1.1rem; }
  nav ul { display: flex; gap: 1.1rem; list-style: none; flex-wrap: wrap; align-items: center; }
  nav a { text-decoration: none; color: var(--muted); font-size: .92rem; font-weight: 500; }
  nav a:hover { color: var(--primary); }
  .nav-cta {
    background: var(--primary); color: #fff !important; padding: .45rem 1rem;
    border-radius: 999px; font-weight: 600 !important;
  }
  .nav-cta:hover { background: var(--primary-dark); }

  /* ===== Hero ===== */
  .hero {
    max-width: 1140px; margin: 0 auto; padding: 4rem 1.2rem 3rem;
    display: grid; grid-template-columns: 1.2fr .8fr; gap: 2.5rem; align-items: center;
  }
  .hero .badge {
    display: inline-block; background: #e8eef5; color: var(--primary);
    padding: .35rem .9rem; border-radius: 999px; font-size: .8rem; font-weight: 600;
    margin-bottom: 1rem;
  }
  .hero h1 { font-size: clamp(1.9rem, 4vw, 2.8rem); line-height: 1.15; margin-bottom: 1rem; }
  .hero h1 em { color: var(--primary); font-style: normal; }
  .hero p { color: var(--muted); font-size: 1.05rem; margin-bottom: 1.5rem; max-width: 560px; }
  .btn {
    display: inline-block; background: var(--primary); color: #fff; text-decoration: none;
    padding: .8rem 1.8rem; border-radius: 999px; font-weight: 600;
    transition: transform .15s, background .2s;
  }
  .btn:hover { background: var(--primary-dark); transform: translateY(-2px); }
  .btn.secondary { background: transparent; color: var(--primary); border: 2px solid var(--primary); margin-left: .5rem; }
  .btn.secondary:hover { background: #e8eef5; }
  .hero-card {
    background: var(--card); border-radius: var(--radius); padding: 1.6rem;
    box-shadow: 0 8px 30px rgba(31,78,121,.12); border-top: 4px solid var(--accent);
  }
  .hero-card h3 { font-size: 1.05rem; margin-bottom: .8rem; color: var(--primary); }
  .hero-card ul { list-style: none; display: grid; gap: .5rem; font-size: .92rem; }
  .hero-card li::before { content: "✓"; color: var(--accent); font-weight: 800; margin-right: .5rem; }

  /* ===== Секции ===== */
  section { max-width: 1140px; margin: 0 auto; padding: 3.5rem 1.2rem; }
  section h2 {
    font-size: clamp(1.4rem, 3vw, 2rem); margin-bottom: 1.5rem;
    position: relative; padding-left: 1rem;
  }
  section h2::before {
    content: ""; position: absolute; left: 0; top: .15em; bottom: .15em; width: 6px;
    background: var(--accent); border-radius: 3px;
  }
  .lead { color: var(--muted); max-width: 780px; margin-bottom: 1.5rem; }

  /* ===== Услуги ===== */
  .services { display: grid; grid-template-columns: repeat(auto-fit, minmax(260px, 1fr)); gap: 1.2rem; }
  .service {
    background: var(--card); border-radius: var(--radius); padding: 1.5rem;
    box-shadow: 0 2px 12px rgba(0,0,0,.05); border: 1px solid var(--border);
    transition: transform .15s, box-shadow .2s;
  }
  .service:hover { transform: translateY(-4px); box-shadow: 0 8px 24px rgba(31,78,121,.12); }
  .service .icon {
    width: 46px; height: 46px; border-radius: 12px; background: #e8eef5;
    display: grid; place-items: center; font-size: 1.3rem; margin-bottom: 1rem;
  }
  .service h3 { font-size: 1.05rem; margin-bottom: .5rem; }
  .service p { font-size: .92rem; color: var(--muted); }
  .service .price { margin-top: .9rem; font-weight: 700; color: var(--primary); font-size: .95rem; }

  /* ===== Тарифы ===== */
  .plans { display: grid; grid-template-columns: repeat(auto-fit, minmax(260px, 1fr)); gap: 1.2rem; }
  .plan {
    background: var(--card); border-radius: var(--radius); padding: 1.8rem 1.5rem;
    border: 1px solid var(--border); text-align: center; position: relative;
  }
  .plan.featured { border: 2px solid var(--primary); box-shadow: 0 8px 30px rgba(31,78,121,.15); }
  .plan .tag {
    position: absolute; top: -12px; left: 50%; transform: translateX(-50%);
    background: var(--accent); color: #1c2733; font-size: .75rem; font-weight: 700;
    padding: .25rem .8rem; border-radius: 999px; white-space: nowrap;
  }
  .plan h3 { font-size: 1.1rem; margin-bottom: .5rem; }
  .plan .cost { font-size: 1.8rem; font-weight: 800; color: var(--primary); margin: .6rem 0; }
  .plan .cost small { font-size: .85rem; font-weight: 500; color: var(--muted); }
  .plan ul { list-style: none; text-align: left; margin: 1rem 0 1.4rem; display: grid; gap: .45rem; font-size: .9rem; }
  .plan li::before { content: "✓"; color: var(--accent); font-weight: 800; margin-right: .5rem; }

  /* ===== Преимущества ===== */
  .features { display: grid; grid-template-columns: repeat(auto-fit, minmax(220px, 1fr)); gap: 1.2rem; }
  .feature {
    background: var(--card); border-radius: var(--radius); padding: 1.4rem;
    text-align: center; border: 1px solid var(--border);
  }
  .feature .num { font-size: 1.8rem; font-weight: 800; color: var(--primary); }
  .feature p { font-size: .9rem; color: var(--muted); margin-top: .3rem; }

  /* ===== Команда ===== */
  .team { display: grid; grid-template-columns: repeat(auto-fit, minmax(200px, 1fr)); gap: 1.2rem; }
  .person {
    background: var(--card); border-radius: var(--radius); padding: 1.5rem; text-align: center;
    border: 1px solid var(--border); transition: transform .15s;
  }
  .person:hover { transform: translateY(-4px); }
  .person .avatar {
    width: 80px; height: 80px; border-radius: 50%; background: linear-gradient(135deg, var(--primary), #3a6fa0);
    color: #fff; display: grid; place-items: center; font-weight: 700; font-size: 1.4rem;
    margin: 0 auto 1rem; overflow: hidden;
  }
  .person .avatar img { width: 100%; height: 100%; object-fit: cover; border-radius: 50%; }
  .person h3 { font-size: 1.02rem; margin-bottom: .2rem; }
  .person .role { color: var(--accent); font-size: .85rem; font-weight: 600; }
  .person .exp { font-size: .82rem; color: var(--muted); margin-top: .3rem; }

  /* ===== Отзывы ===== */
  .reviews { display: grid; grid-template-columns: repeat(auto-fit, minmax(280px, 1fr)); gap: 1.2rem; }
  .review {
    background: var(--card); border-radius: var(--radius); padding: 1.4rem;
    border: 1px solid var(--border); font-size: .93rem;
  }
  .review .stars { color: var(--accent); margin-bottom: .5rem; letter-spacing: 2px; }
  .review .author { margin-top: .8rem; font-weight: 700; font-size: .88rem; }
  .review .author span { display: block; font-weight: 400; color: var(--muted); font-size: .8rem; }

  /* ===== FAQ ===== */
  .faq { display: grid; gap: .8rem; max-width: 860px; }
  details {
    background: var(--card); border: 1px solid var(--border); border-radius: 12px;
    padding: 1rem 1.2rem;
  }
  summary { cursor: pointer; font-weight: 600; color: var(--primary); list-style: none; }
  summary::-webkit-details-marker { display: none; }
  summary::after { content: "+"; float: right; font-weight: 700; color: var(--accent); }
  details[open] summary::after { content: "−"; }
  details p { margin-top: .7rem; font-size: .92rem; color: var(--muted); }

  /* ===== Форма ===== */
  .contact-grid { display: grid; grid-template-columns: 1fr 1fr; gap: 2rem; align-items: start; }
  .form-card {
    background: var(--card); border-radius: var(--radius); padding: 2rem;
    box-shadow: 0 4px 24px rgba(0,0,0,.06); border: 1px solid var(--border);
  }
  .form-card form { display: grid; gap: 1rem; }
  .form-card label { font-size: .85rem; font-weight: 600; color: var(--muted); display: block; margin-bottom: .3rem; }
  .form-card input, .form-card textarea, .form-card select {
    width: 100%; padding: .75rem .9rem; border: 1px solid var(--border); border-radius: 10px;
    font: inherit; background: #fbfcfd; transition: border-color .2s;
  }
  .form-card input:focus, .form-card textarea:focus, .form-card select:focus { outline: none; border-color: var(--primary); }
  .form-card textarea { min-height: 110px; resize: vertical; }
  .form-card button {
    background: var(--primary); color: #fff; border: 0; padding: .85rem; border-radius: 10px;
    font: inherit; font-weight: 600; cursor: pointer; transition: background .2s;
  }
  .form-card button:hover { background: var(--primary-dark); }
  .form-note { font-size: .78rem; color: var(--muted); margin-top: .4rem; }
  .contact-info { display: grid; gap: 1rem; }
  .contact-item {
    background: var(--card); border-radius: var(--radius); padding: 1.2rem 1.4rem;
    border: 1px solid var(--border); display: flex; gap: 1rem; align-items: flex-start;
  }
  .contact-item .ci-icon { font-size: 1.4rem; }
  .contact-item h4 { font-size: .95rem; margin-bottom: .2rem; }
  .contact-item p, .contact-item a { font-size: .9rem; color: var(--muted); text-decoration: none; }
  .contact-item a:hover { color: var(--primary); }

  /* ===== Футер ===== */
  footer {
    background: #12202e; color: #b9c6d3; padding: 2.5rem 1.2rem 1.5rem; margin-top: 2rem;
  }
  .footer-grid {
    max-width: 1140px; margin: 0 auto; display: grid;
    grid-template-columns: repeat(auto-fit, minmax(200px, 1fr)); gap: 1.5rem;
  }
  footer h4 { color: #fff; font-size: .95rem; margin-bottom: .8rem; }
  footer ul { list-style: none; display: grid; gap: .4rem; font-size: .88rem; }
  footer a { color: #b9c6d3; text-decoration: none; }
  footer a:hover { color: var(--accent); }
  .footer-bottom {
    max-width: 1140px; margin: 1.8rem auto 0; padding-top: 1.2rem;
    border-top: 1px solid #24384a; font-size: .82rem; text-align: center; color: #7d8fa1;
  }

  /* ===== Адаптив ===== */
  @media (max-width: 860px) {
    .hero { grid-template-columns: 1fr; padding-top: 2.5rem; }
    .contact-grid { grid-template-columns: 1fr; }
  }
  @media (max-width: 640px) {
    nav ul { gap: .6rem; }
    nav a { font-size: .82rem; }
    .btn.secondary { margin-left: 0; margin-top: .6rem; }
  }
</style>
</head>
<body>

<!-- ================= ШАПКА ================= -->
<header class="site-header">
  <div class="nav-wrap">
    <a class="logo" href="#top">БухПрофи</a>
    <nav>
      <ul>
        <li><a href="#services">Услуги</a></li>
        <li><a href="#plans">Тарифы</a></li>
        <li><a href="#why">Почему мы</a></li>
        <li><a href="#team">Команда</a></li>
        <li><a href="#reviews">Отзывы</a></li>
        <li><a href="#faq">Вопросы</a></li>
        <li><a class="nav-cta" href="#contact">Консультация</a></li>
      </ul>
    </nav>
  </div>
</header>

<!-- ================= HERO ================= -->
<div class="hero" id="top">
  <div>
    <div class="badge">Более 10 лет на рынке · 200+ клиентов</div>
    <h1>Бухгалтерия под ключ — <em>без штрафов и нервов</em></h1>
    <p>Ведём бухгалтерский и налоговый учёт для ИП и ООО. Сдаём отчётность в срок, оптимизируем налоги законно, консультируем по любому вопросу.</p>
    <a class="btn" href="#contact">Бесплатная консультация</a>
    <a class="btn secondary" href="#plans">Смотреть тарифы</a>
  </div>
  <div class="hero-card">
    <h3>Что вы получаете</h3>
    <ul>
      <li>Ведение учёта и сдача отчётности</li>
      <li>Расчёт зарплаты и взносов</li>
      <li>Консультации в течение дня</li>
      <li>Личный бухгалтер и договор</li>
      <li>Ответственность за ошибки — в договоре</li>
    </ul>
  </div>
</div>

<!-- ================= УСЛУГИ ================= -->
<section id="services">
  <h2>Наши услуги</h2>
  <p class="lead">Полный спектр бухгалтерских услуг для малого и среднего бизнеса. Работаем с ОСНО, УСН, патентом и НПД.</p>
  <div class="services">
    <div class="service">
      <div class="icon">📊</div>
      <h3>Ведение бухгалтерского учёта</h3>
      <p>Полное сопровождение: первичная документация, проводки, отчётность в ФНС, СФР и статистику.</p>
      <div class="price">от 5 000 ₽/мес</div>
    </div>
    <div class="service">
      <div class="icon">🧾</div>
      <h3>Налоговая отчётность</h3>
      <p>Декларации, расчёт авансовых платежей, сверка с налоговой, ответы на требования.</p>
      <div class="price">от 3 000 ₽/мес</div>
    </div>
    <div class="service">
      <div class="icon">💰</div>
      <h3>Расчёт зарплаты</h3>
      <p>Начисление зарплаты, отпускных, больничных, расчёт НДФЛ и страховых взносов, отчётность по сотрудникам.</p>
      <div class="price">от 1 500 ₽/сотрудник</div>
    </div>
    <div class="service">
      <div class="icon">🏢</div>
      <h3>Регистрация бизнеса</h3>
      <p>Регистрация ИП и ООО, подготовка документов, выбор системы налогообложения, открытие расчётного счёта.</p>
      <div class="price">от 3 500 ₽</div>
    </div>
    <div class="service">
      <div class="icon">🔍</div>
      <h3>Налоговая оптимизация</h3>
      <p>Законное снижение налоговой нагрузки, анализ рисков, выбор оптимального режима.</p>
      <div class="price">индивидуально</div>
    </div>
    <div class="service">
      <div class="icon">💬</div>
      <h3>Разовые консультации</h3>
      <p>Ответы на вопросы по учёту, налогам, отчётности, кадровым документам.</p>
      <div class="price">от 1 500 ₽/час</div>
    </div>
  </div>
</section>

<!-- ================= ТАРИФЫ ================= -->
<section id="plans">
  <h2>Тарифы</h2>
  <p class="lead">Прозрачные цены без скрытых доплат. Первый месяц — бесплатно при годовой оплате.</p>
  <div class="plans">
    <div class="plan">
      <h3>Старт</h3>
      <div class="cost">5 000 ₽<small>/мес</small></div>
      <ul>
        <li>Для ИП без сотрудников</li>
        <li>УСН и патент</li>
        <li>Ведение учёта</li>
        <li>Сдача отчётности</li>
        <li>Консультации по телефону</li>
      </ul>
      <a class="btn" href="#contact" style="width:100%">Выбрать</a>
    </div>
    <div class="plan featured">
      <span class="tag">Популярный выбор</span>
      <h3>Бизнес</h3>
      <div class="cost">9 900 ₽<small>/мес</small></div>
      <ul>
        <li>Для ООО и ИП с сотрудниками</li>
        <li>Все режимы налогообложения</li>
        <li>Ведение учёта и отчётность</li>
        <li>Расчёт зарплаты (до 5 чел.)</li>
        <li>Личный бухгалтер</li>
      </ul>
      <a class="btn" href="#contact" style="width:100%">Выбрать</a>
    </div>
    <div class="plan">
      <h3>Премиум</h3>
      <div class="cost">от 15 000 ₽<small>/мес</small></div>
      <ul>
        <li>Для компаний с оборотом</li>
        <li>Полное сопровождение</li>
        <li>Налоговая оптимизация</li>
        <li>Юридическая поддержка</li>
        <li>Приоритетные консультации</li>
      </ul>
      <a class="btn" href="#contact" style="width:100%">Выбрать</a>
    </div>
  </div>
</section>

<!-- ================= ПОЧЕМУ МЫ ================= -->
<section id="why">
  <h2>Почему нам доверяют</h2>
  <div class="features">
    <div class="feature"><div class="num">10+</div><p>лет опыта в бухгалтерии и налогах</p></div>
    <div class="feature"><div class="num">200+</div><p>клиентов на постоянном обслуживании</p></div>
    <div class="feature"><div class="num">0</div><p>штрафов из-за наших ошибок</p></div>
    <div class="feature"><div class="num">24 ч</div><p>среднее время ответа на вопрос</p></div>
  </div>
</section>

<!-- ================= КОМАНДА ================= -->
<section id="team">
  <h2>Наша команда</h2>
  <p class="lead">Сертифицированные бухгалтеры и налоговые консультанты с профильным образованием и опытом в разных отраслях.</p>
  <div class="team">
    <div class="person">
      <div class="avatar">АИ</div>
      <h3>Анна Иванова</h3>
      <div class="role">Главный бухгалтер</div>
      <div class="exp">Опыт 15 лет · ОСНО, УСН, патент</div>
    </div>
    <div class="person">
      <div class="avatar">СП</div>
      <h3>Сергей Петров</h3>
      <div class="role">Налоговый консультант</div>
      <div class="exp">Опыт 12 лет · оптимизация налогов</div>
    </div>
    <div class="person">
      <div class="avatar">ЕС</div>
      <h3>Елена Смирнова</h3>
      <div class="role">Бухгалтер по зарплате</div>
      <div class="exp">Опыт 8 лет · кадры и взносы</div>
    </div>
    <div class="person">
      <div class="avatar">МК</div>
      <h3>Михаил Козлов</h3>
      <div class="role">Специалист по регистрации</div>
      <div class="exp">Опыт 6 лет · ИП, ООО, НПД</div>
    </div>
  </div>
</section>

<!-- ================= ОТЗЫВЫ ================= -->
<section id="reviews">
  <h2>Отзывы клиентов</h2>
  <div class="reviews">
    <div class="review">
      <div class="stars">★★★★★</div>
      «Работаем с командой второй год. Отчётность всегда вовремя, на вопросы отвечают быстро. Сняли с себя головную боль по налогам.»
      <div class="author">Ольга, владелец магазина<span>ИП, УСН</span></div>
    </div>
    <div class="review">
      <div class="stars">★★★★★</div>
      «Помогли зарегистрировать ООО и выбрать систему налогообложения. Сэкономили нам деньги и время. Рекомендую.»
      <div class="author">Дмитрий, директор<span>ООО, ОСНО</span></div>
    </div>
    <div class="review">
      <div class="stars">★★★★★</div>
      «Профессиональная команда. Разобрались с запущенной бухгалтерией, восстановили учёт и сдали всю отчётность. Спасибо!»
      <div class="author">Наталья, самозанятая<span>НПД</span></div>
    </div>
  </div>
</section>

<!-- ================= FAQ ================= -->
<section id="faq">
  <h2>Частые вопросы</h2>
  <div class="faq">
    <details open>
      <summary>Сколько стоит ведение бухгалтерии?</summary>
      <p>Стоимость зависит от формы бизнеса, системы налогообложения и количества сотрудников. Для ИП без сотрудников — от 5 000 ₽/мес. Точную цену назовём после бесплатной консультации.</p>
    </details>
    <details>
      <summary>Работаете ли вы с самозанятыми и НПД?</summary>
      <p>Да, мы консультируем самозанятых и помогаем с отчётностью по НПД.</p>
    </details>
    <details>
      <summary>Можно ли вести учёт дистанционно?</summary>
      <p>Да. Мы работаем по всей России: обмен документами через ЭДО, онлайн-банк и мессенджеры. Личное присутствие не требуется.</p>
    </details>
    <details>
      <summary>Что будет, если налоговая найдёт ошибку?</summary>
      <p>Мы несём ответственность за ошибки по договору: компенсируем штрафы, возникшие по нашей вине, и исправляем отчётность.</p>
    </details>
    <details>
      <summary>Как начать сотрудничество?</summary>
      <p>Оставьте заявку в форме ниже или позвоните. Мы проведём бесплатную консультацию, оценим объём работы и предложим тариф.</p>
    </details>
  </div>
</section>

<!-- ================= КОНТАКТЫ ================= -->
<section id="contact">
  <h2>Получить консультацию</h2>
  <p class="lead">Оставьте заявку — перезвоним в течение рабочего дня. Первая консультация бесплатно.</p>
  <div class="contact-grid">
    <div class="form-card">
      <!-- Замените ВАШ_ID на свой из formspree.io -->
      <form action="https://formspree.io/f/ВАШ_ID" method="POST">
        <div>
          <label for="name">Ваше имя</label>
          <input type="text" id="name" name="name" required placeholder="Иван Иванов">
        </div>
        <div>
          <label for="phone">Телефон</label>
          <input type="tel" id="phone" name="phone" required placeholder="+7 (___) ___-__-__">
        </div>
        <div>
          <label for="email">E-mail</label>
          <input type="email" id="email" name="email" required placeholder="you@example.com">
        </div>
        <div>
          <label for="topic">Тема обращения</label>
          <select id="topic" name="topic">
            <option>Ведение бухгалтерии</option>
            <option>Налоговая отчётность</option>
            <option>Расчёт зарплаты</option>
            <option>Регистрация ИП/ООО</option>
            <option>Налоговая оптимизация</option>
            <option>Другое</option>
          </select>
        </div>
        <div>
          <label for="message">Сообщение</label>
          <textarea id="message" name="message" placeholder="Опишите вашу ситуацию или задайте вопрос"></textarea>
        </div>
        <button type="submit">Отправить заявку</button>
        <p class="form-note">Нажимая «Отправить», вы соглашаетесь на обработку персональных данных.</p>
      </form>
    </div>
    <div class="contact-info">
      <div class="contact-item">
        <div class="ci-icon">📞</div>
        <div>
          <h4>Телефон</h4>
          <a href="tel:+79900004453">+7 (000) 000-44-53</a>
        </div>
      </div>
      <div class="contact-item">
        <div class="ci-icon">✉️</div>
        <div>
          <h4>E-mail</h4>
          <a href="mailto:buh.otchet@melgu.ru">buh.otchet@melgu.ru</a>
        </div>
      </div>
      <div class="contact-item">
        <div class="ci-icon">📍</div>
        <div>
          <h4>Адрес</h4>
          <p>г. Мелитополь, просп. Богдана Хмельницького, д. 18</p>
        </div>
      </div>
      <div class="contact-item">
        <div class="ci-icon">🕒</div>
        <div>
          <h4>Режим работы</h4>
          <p>Пн–Пт: 9:00–18:00<br>Сб–Вс: выходной</p>
        </div>
      </div>
    </div>
  </div>
</section>

<!-- ================= ФУТЕР ================= -->
<footer>
  <div class="footer-grid">
    <div>
      <h4>БухПрофи</h4>
      <p style="font-size:.88rem">Бухгалтерские услуги для ИП и ООО. Ведение учёта, отчётность, консультации.</p>
    </div>
    <div>
      <h4>Услуги</h4>
      <ul>
        <li><a href="#services">Бухгалтерский учёт</a></li>
        <li><a href="#services">Налоговая отчётность</a></li>
        <li><a href="#services">Расчёт зарплаты</a></li>
        <li><a href="#services">Регистрация бизнеса</a></li>
      </ul>
    </div>
    <div>
      <h4>Компания</h4>
      <ul>
        <li><a href="#why">О нас</a></li>
        <li><a href="#team">Команда</a></li>
        <li><a href="#reviews">Отзывы</a></li>
        <li><a href="#faq">Вопросы</a></li>
      </ul>
    </div>
    <div>
      <h4>Контакты</h4>
      <ul>
        <li><a href="tel:+70000000000">+7 (990) 000-44-53</a></li>
        <li><a href="buh.otchet@melgu.ru">buh.otchet@melgu.ru</a></li>
        <li>г. Мелитополь, просп. Богдана Хмельницького, д. 18</li>
      </ul>
    </div>
  </div>
  <div class="footer-bottom">
    © <span id="year"></span> БухПрофи. Все
