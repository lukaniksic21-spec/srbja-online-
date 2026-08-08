<!DOCTYPE html>
<html lang="sr">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Србија Онлајн - srbija-online.rs</title>
  <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.4.0/css/all.min.css">
  <style>
    /* --- CSS VARIJABLE I RESET --- */
    :root {
      --primary-red: #d31227;
      --dark-blue: #0b1d3a;
      --nav-blue: #0f274a;
      --bg-light: #f4f6f9;
      --text-main: #222222;
      --text-muted: #666666;
      --border-color: #e2e8f0;
    }

    * {
      box-sizing: border-box;
      margin: 0;
      padding: 0;
      font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
    }

    body {
      background-color: var(--bg-light);
      color: var(--text-main);
      line-height: 1.5;
    }

    a {
      text-decoration: none;
      color: inherit;
    }

    /* --- TOP HEADER --- */
    .top-header {
      background-color: #ffffff;
      border-bottom: 1px solid var(--border-color);
      padding: 12px 5%;
      display: flex;
      justify-content: space-between;
      align-items: center;
      flex-wrap: wrap;
      gap: 15px;
    }

    /* LOGO DIZAJN */
    .logo-container {
      display: flex;
      align-items: center;
      cursor: pointer;
    }

    .logo-img {
      height: 55px; /* Prilagođeno visini headera */
      width: auto;
      object-fit: contain;
    }

    .header-info-group {
      display: flex;
      align-items: center;
      gap: 25px;
      font-size: 12px;
    }

    .info-box {
      border-right: 1px solid var(--border-color);
      padding-right: 20px;
    }

    .info-box:last-child {
      border-right: none;
      padding-right: 0;
    }

    .info-title {
      font-weight: 700;
      text-transform: uppercase;
      color: var(--primary-red);
      margin-bottom: 3px;
    }

    .currency-item {
      display: flex;
      gap: 8px;
      margin-bottom: 2px;
    }

    .currency-item span.up { color: #28a745; font-weight: bold; }

    .weather-box {
      display: flex;
      align-items: center;
      gap: 10px;
    }

    .weather-temp {
      font-size: 20px;
      font-weight: bold;
      color: var(--dark-blue);
    }

    .search-social {
      display: flex;
      align-items: center;
      gap: 15px;
    }

    .social-icons a {
      color: #555;
      margin-left: 8px;
      font-size: 16px;
      transition: color 0.2s;
    }

    .social-icons a:hover { color: var(--primary-red); }

    .search-bar {
      position: relative;
    }

    .search-bar input {
      padding: 6px 30px 6px 12px;
      border: 1px solid #ccc;
      border-radius: 20px;
      font-size: 12px;
      outline: none;
      width: 160px;
    }

    .search-bar i {
      position: absolute;
      right: 10px;
      top: 50%;
      transform: translateY(-50%);
      color: #777;
      font-size: 12px;
    }

    /* --- NAVIGACIJA --- */
    .main-nav {
      background-color: var(--primary-red);
      display: flex;
      justify-content: center;
      box-shadow: 0 3px 6px rgba(0,0,0,0.1);
      position: sticky;
      top: 0;
      z-index: 1000;
    }

    .nav-container {
      display: flex;
      list-style: none;
      overflow-x: auto;
      max-width: 1200px;
      width: 100%;
    }

    .nav-container li a {
      display: block;
      padding: 12px 16px;
      color: #ffffff;
      font-weight: 700;
      font-size: 13px;
      text-transform: uppercase;
      white-space: nowrap;
      transition: background-color 0.2s;
    }

    .nav-container li a:hover,
    .nav-container li.active a {
      background-color: var(--dark-blue);
    }

    /* --- GLAVNI SADRŽAJ --- */
    .container {
      max-width: 1200px;
      margin: 20px auto;
      padding: 0 15px;
    }

    /* --- HERO VEST --- */
    .hero-news {
      position: relative;
      background: linear-gradient(to right, rgba(11, 29, 58, 0.92), rgba(11, 29, 58, 0.75)), 
                  url('https://images.unsplash.com/photo-1541872703-74c5e44368f9?auto=format&fit=crop&w=1200&q=80') center/cover;
      color: #ffffff;
      border-radius: 6px;
      overflow: hidden;
      margin-bottom: 25px;
      min-height: 400px;
      display: flex;
      flex-direction: column;
      justify-content: flex-end;
      padding: 40px;
      cursor: pointer;
      box-shadow: 0 4px 15px rgba(0,0,0,0.15);
    }

    .hero-badge {
      background-color: var(--primary-red);
      color: #fff;
      padding: 5px 12px;
      font-size: 12px;
      font-weight: bold;
      text-transform: uppercase;
      width: fit-content;
      border-radius: 3px;
      margin-bottom: 15px;
    }

    .hero-title {
      font-size: 34px;
      font-weight: 800;
      line-height: 1.2;
      margin-bottom: 15px;
      max-width: 800px;
    }

    .hero-desc {
      font-size: 16px;
      color: #d0d7de;
      margin-bottom: 20px;
      max-width: 700px;
    }

    .btn-read-more {
      background-color: var(--primary-red);
      color: #fff;
      padding: 10px 22px;
      font-weight: 700;
      font-size: 13px;
      border: none;
      border-radius: 4px;
      cursor: pointer;
      width: fit-content;
      text-transform: uppercase;
      transition: background 0.2s;
    }

    .btn-read-more:hover {
      background-color: #b00d1e;
    }

    /* --- GRID SADRŽAJ --- */
    .content-grid {
      display: grid;
      grid-template-columns: 2.8fr 1.2fr;
      gap: 25px;
    }

    .section-header {
      display: flex;
      align-items: center;
      justify-content: space-between;
      border-bottom: 2px solid var(--dark-blue);
      padding-bottom: 8px;
      margin-bottom: 20px;
    }

    .section-title {
      font-size: 18px;
      font-weight: 800;
      color: var(--dark-blue);
      text-transform: uppercase;
    }

    /* --- VESTI GRID --- */
    .news-grid {
      display: grid;
      grid-template-columns: repeat(auto-fill, minmax(220px, 1fr));
      gap: 20px;
    }

    .news-card {
      background: #ffffff;
      border-radius: 6px;
      overflow: hidden;
      box-shadow: 0 2px 8px rgba(0,0,0,0.06);
      transition: transform 0.2s, box-shadow 0.2s;
      cursor: pointer;
      display: flex;
      flex-direction: column;
    }

    .news-card:hover {
      transform: translateY(-4px);
      box-shadow: 0 6px 15px rgba(0,0,0,0.1);
    }

    .news-card-img {
      height: 140px;
      width: 100%;
      object-fit: cover;
    }

    .news-card-body {
      padding: 15px;
      display: flex;
      flex-direction: column;
      flex-grow: 1;
    }

    .news-card-title {
      font-size: 15px;
      font-weight: 700;
      color: var(--dark-blue);
      margin-bottom: 10px;
      line-height: 1.3;
    }

    .news-card-meta {
      margin-top: auto;
      display: flex;
      justify-content: space-between;
      font-size: 11px;
      color: var(--text-muted);
      font-weight: 600;
    }

    .news-card-category {
      color: var(--primary-red);
      text-transform: uppercase;
    }

    /* --- SIDEBAR NAJČITANIJE --- */
    .sidebar {
      background: #ffffff;
      padding: 20px;
      border-radius: 6px;
      box-shadow: 0 2px 8px rgba(0,0,0,0.06);
      height: fit-content;
    }

    .trending-list {
      list-style: none;
    }

    .trending-item {
      display: flex;
      gap: 15px;
      padding: 12px 0;
      border-bottom: 1px solid var(--border-color);
      cursor: pointer;
    }

    .trending-item:last-child {
      border-bottom: none;
    }

    .trending-number {
      font-size: 24px;
      font-weight: 900;
      color: var(--primary-red);
      line-height: 1;
    }

    .trending-content {
      display: flex;
      flex-direction: column;
    }

    .trending-title {
      font-size: 13px;
      font-weight: 700;
      color: var(--dark-blue);
      margin-bottom: 4px;
      line-height: 1.3;
    }

    .trending-category {
      font-size: 10px;
      text-transform: uppercase;
      color: var(--text-muted);
      font-weight: bold;
    }

    /* --- SPONZORI --- */
    .sponsors-bar {
      margin-top: 40px;
      background: #ffffff;
      padding: 20px;
      border-radius: 6px;
      display: flex;
      justify-content: space-around;
      align-items: center;
      flex-wrap: wrap;
      gap: 20px;
      box-shadow: 0 2px 8px rgba(0,0,0,0.05);
    }

    .sponsor-logo {
      font-size: 18px;
      font-weight: 900;
      color: var(--dark-blue);
      display: flex;
      align-items: center;
      gap: 8px;
      opacity: 0.8;
      transition: opacity 0.2s;
    }

    .sponsor-logo:hover { opacity: 1; }

    /* --- STRANICA ZA DETALJE VESTI --- */
    .article-view {
      display: none;
      background: #ffffff;
      padding: 35px;
      border-radius: 6px;
      box-shadow: 0 2px 10px rgba(0,0,0,0.06);
    }

    .back-btn {
      display: inline-flex;
      align-items: center;
      gap: 8px;
      background: var(--dark-blue);
      color: #fff;
      padding: 8px 16px;
      border-radius: 4px;
      font-size: 13px;
      font-weight: bold;
      cursor: pointer;
      margin-bottom: 20px;
      border: none;
    }

    .article-header-category {
      color: var(--primary-red);
      text-transform: uppercase;
      font-weight: bold;
      font-size: 13px;
      margin-bottom: 8px;
    }

    .article-full-title {
      font-size: 32px;
      font-weight: 800;
      color: var(--dark-blue);
      line-height: 1.2;
      margin-bottom: 15px;
    }

    .article-meta-info {
      font-size: 13px;
      color: var(--text-muted);
      border-bottom: 1px solid var(--border-color);
      padding-bottom: 15px;
      margin-bottom: 25px;
      display: flex;
      gap: 20px;
    }

    .article-main-image {
      width: 100%;
      max-height: 450px;
      object-fit: cover;
      border-radius: 6px;
      margin-bottom: 25px;
    }

    .article-body-text {
      font-size: 17px;
      line-height: 1.7;
      color: #333333;
    }

    .article-body-text p {
      margin-bottom: 18px;
    }

    /* --- FOOTER --- */
    footer {
      background-color: var(--dark-blue);
      color: #ffffff;
      margin-top: 50px;
      padding: 40px 5% 20px;
    }

    .footer-content {
      max-width: 1200px;
      margin: 0 auto;
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(200px, 1fr));
      gap: 30px;
      padding-bottom: 30px;
      border-bottom: 1px solid rgba(255,255,255,0.1);
    }

    .footer-col h4 {
      color: var(--primary-red);
      margin-bottom: 15px;
      font-size: 16px;
      text-transform: uppercase;
    }

    .footer-col ul {
      list-style: none;
    }

    .footer-col ul li {
      margin-bottom: 8px;
      font-size: 13px;
      color: #bdc3c7;
    }

    .footer-bottom {
      text-align: center;
      padding-top: 20px;
      font-size: 12px;
      color: #7f8c8d;
    }

    /* --- RESPONSIVE --- */
    @media (max-width: 900px) {
      .content-grid {
        grid-template-columns: 1fr;
      }
      .top-header {
        flex-direction: column;
        align-items: flex-start;
      }
      .hero-title {
        font-size: 24px;
      }
    }
  </style>
</head>
<body>

  <header class="top-header">
    
    <div class="logo-container" onclick="showHome()">
      <img src="c:\Users\ADMIN\Pictures\Saved Pictures\srbija-online-email-potpis-logo-600px.png" alt="Србија Онлајн" class="logo-img">
    </div>

    <div class="header-info-group">
      <div class="info-box">
        <div class="info-title">Курсна листа</div>
        <div class="currency-item"><span>EUR</span> <strong>117.23</strong> <span class="up">▲</span></div>
        <div class="currency-item"><span>USD</span> <strong>108.32</strong> <span class="up">▲</span></div>
        <div class="currency-item"><span>CHF</span> <strong>124.11</strong> <span class="up">▲</span></div>
      </div>

      <div class="info-box">
        <div class="info-title">Време у Београду</div>
        <div class="weather-box">
          <i class="fa-solid fa-sun" style="color: #f39c12; font-size: 24px;"></i>
          <div>
            <div class="weather-temp">23°</div>
            <div style="font-size: 10px; color: #666;">Сунчано (Осећај 24°)</div>
          </div>
        </div>
      </div>
    </div>

    <div class="search-social">
      <div class="social-icons">
        <a href="#"><i class="fa-brands fa-facebook-f"></i></a>
        <a href="#"><i class="fa-brands fa-instagram"></i></a>
        <a href="#"><i class="fa-brands fa-x-twitter"></i></a>
        <a href="#"><i class="fa-brands fa-youtube"></i></a>
        <a href="#"><i class="fa-brands fa-linkedin-in"></i></a>
      </div>
      <div class="search-bar">
        <input type="text" placeholder="Претрага...">
        <i class="fa-solid fa-magnifying-glass"></i>
      </div>
    </div>
  </header>

  <nav class="main-nav">
    <ul class="nav-container" id="navMenu">
      <li class="active"><a href="#" onclick="filterCategory('naslovna')">Насловна</a></li>
      <li><a href="#" onclick="filterCategory('вести')">Вести</a></li>
      <li><a href="#" onclick="filterCategory('политика')">Политика</a></li>
      <li><a href="#" onclick="filterCategory('друштво')">Друштво</a></li>
      <li><a href="#" onclick="filterCategory('хроника')">Хроника</a></li>
      <li><a href="#" onclick="filterCategory('економија')">Економија</a></li>
      <li><a href="#" onclick="filterCategory('планета')">Планета</a></li>
      <li><a href="#" onclick="filterCategory('спорт')">Спорт</a></li>
      <li><a href="#" onclick="filterCategory('џет сет')">Џет Сет</a></li>
      <li><a href="#" onclick="filterCategory('магазин')">Магазин</a></li>
      <li><a href="#" onclick="filterCategory('забава')">Забава</a></li>
    </ul>
  </nav>

  <main class="container">

    <div id="homeView">
      
      <section class="hero-news" onclick="openArticle(0)">
        <span class="hero-badge">Најважнија Вест</span>
        <h2 class="hero-title">ТРАМП ДОЛАЗИ У СРБИЈУ: Историјска посета најављена за јесен</h2>
        <p class="hero-desc">Председник Вучић потврдио предстојећи сусрет са председником САД Доналдом Трампом у Београду. Очекују се важни економски и политички разговори.</p>
        <button class="btn-read-more">Читај више</button>
      </section>

      <div class="content-grid">
        
        <div>
          <div class="section-header">
            <h3 class="section-title">Издвајамо</h3>
          </div>
          <div class="news-grid" id="newsGrid">
            </div>
        </div>

        <aside class="sidebar">
          <div class="section-header">
            <h3 class="section-title">Најчитаније</h3>
          </div>
          <ul class="trending-list" id="trendingList">
            </ul>
        </aside>

      </div>

      <section class="sponsors-bar">
        <div class="sponsor-logo"><i class="fa-solid fa-globe"></i> EXPO 2027 BEOGRAD</div>
        <div class="sponsor-logo"><i class="fa-solid fa-plane"></i> AirSERBIA</div>
        <div class="sponsor-logo"><i class="fa-solid fa-building-columns"></i> БАНКА ПОШТАНСКА ШТЕДИОНИЦА</div>
        <div class="sponsor-logo"><i class="fa-solid fa-bolt"></i> ЕПС ЕНЕРГИЈА</div>
      </section>

    </div>

    <div id="articleView" class="article-view">
      <button class="back-btn" onclick="showHome()"><i class="fa-solid fa-arrow-left"></i> Назад на насловну</button>
      <div class="article-header-category" id="artCategory">ПОЛИТИКА</div>
      <h1 class="article-full-title" id="artTitle">Наслов вести...</h1>
      <div class="article-meta-info">
        <span><i class="fa-regular fa-clock"></i> <span id="artTime">пре 1 сат</span></span>
        <span><i class="fa-regular fa-user"></i> Редакција Србија Онлајн</span>
      </div>
      <img src="" id="artImage" class="article-main-image" alt="Slika vesti">
      <div class="article-body-text" id="artBody">
        </div>
    </div>

  </main>

  <footer>
    <div class="footer-content">
      <div class="footer-col">
        <h4>Србија Онлајн</h4>
        <ul>
          <li>О нама</li>
          <li>Marketing</li>
          <li>Услови коришћења</li>
          <li>Контакт</li>
        </ul>
      </div>
      <div class="footer-col">
        <h4>Категорије</h4>
        <ul>
          <li>Вести / Политика</li>
          <li>Друштво / Хроника</li>
          <li>Економија / Планета</li>
          <li>Спорт / Забава</li>
        </ul>
      </div>
      <div class="footer-col">
        <h4>Контакт</h4>
        <ul>
          <li>Београд, Србија</li>
          <li>Email: redakcija@srbija-online.rs</li>
          <li>Tel: +381 11 123 4567</li>
        </ul>
      </div>
    </div>
    <div class="footer-bottom">
      &copy; 2026 Србија Онлајн (srbija-online.rs). Сва права задржана. MEMBER OF ELEGMA GROUP.
    </div>
  </footer>

  <script>
    const newsData = [
      {
        id: 0,
        title: "ТРАМП ДОЛАЗИ У СРБИЈУ: Историјска посета најављена за јесен",
        category: "ПОЛИТИКА",
        time: "пре 30 минута",
        image: "https://images.unsplash.com/photo-1541872703-74c5e44368f9?auto=format&fit=crop&w=1200&q=80",
        content: `
          <p>Председник Србије Александар Вучић потврдио је да је договорен званични сусрет са председником САД Доналдом Трампом у Београду, који је планиран за предстојећу јесен.</p>
          <p>Ово ће бити једна од најважнијих дипломатских посета Србији у последњих неколико деценија. Главне теме разговора биће унапређење економске сарадње, нове америчке инвестиције у регионалну инфраструктуру, као и питања геополитичке стабилности на Западном Балкану.</p>
          <p>"Ово је велики дан за српску дипломатију. Посета америчког председника потврђује све јаче партнерске односе наше две земље", истакао је председник у ванредном обраћању.</p>
        `
      },
      {
        id: 1,
        title: "Скупштина усвојила нове економске законе",
        category: "ПОЛИТИКА",
        time: "пре 1 сат",
        image: "https://images.unsplash.com/photo-1541872703-74c5e44368f9?auto=format&fit=crop&w=600&q=80",
        content: `
          <p>На народном заседању Народне скупштине већином гласова усвојен је пакет нових економских закона који за циљ имају олакшање пословања за мала и средња предузећа.</p>
          <p>Закони обухватају пореске олакшице за младе предузетнике, као и дигитализацију административних процедура.</p>
        `
      },
      {
        id: 2,
        title: "Велики број грађана на улицама градова широм Србије",
        category: "ДРУШТВО",
        time: "пре 2 сата",
        image: "https://images.unsplash.com/photo-1517048676732-d65bc937f952?auto=format&fit=crop&w=600&q=80",
        content: `
          <p>Сунчани викенд измамио је хиљаде грађана на шеталишта и паркове широм Београда, Новог Сада и Ниша.</p>
          <p>Ујутру су забележене гужве на главним градским саобраћајницама, док су угоститељи забележили рекордну посећеност током целог дана.</p>
        `
      },
      {
        id: 3,
        title: "Ухапшена група због организованог криминала",
        category: "ХРОНИКА",
        time: "пре 3 сата",
        image: "https://images.unsplash.com/photo-1508847154043-be5407fcaa5a?auto=format&fit=crop&w=600&q=80",
        content: `
          <p>У великој акцији полиције и безбедносних служби јутрос је ухапшено више лица осумњичених за учешће у организованом криминалу.</p>
          <p>Акција је спроведена на више локација у престоници, а заплењена је и већа количина доказа.</p>
        `
      },
      {
        id: 4,
        title: "Раст привреде у првом кварталу 2026. године",
        category: "ЕКОНОМИЈА",
        time: "пре 4 сата",
        image: "https://images.unsplash.com/photo-1460925895917-afdab827c52f?auto=format&fit=crop&w=600&q=80",
        content: `
          <p>Завод за статистику објавио је најновије податке према којима је забележен раст БДП-а од 3.8% у првом тромесечју ове године.</p>
          <p>Главни покретачи овог раста били су сектори грађевинарства, информационих технологија и индустријске производње.</p>
        `
      }
    ];

    const trendingData = [
      { id: 1, title: "Вучић: Србија наставља путем напретка и инвестиција", category: "ПОЛИТИКА" },
      { id: 2, title: "Време данас: Сунчано и топло са температуром до 25°C", category: "ДРУШТВО" },
      { id: 3, title: "Хаос на улицама, блокиран саобраћај у центру", category: "ХРОНИКА" },
      { id: 4, title: "Нови фантастичан успех српских спортиста у Европи", category: "СПОРТ" },
      { id: 5, title: "Србија међу најбрже растућим економијама региона", category: "ЕКОНОМИЈА" }
    ];

    function renderNewsGrid() {
      const newsGrid = document.getElementById('newsGrid');
      newsGrid.innerHTML = '';

      newsData.slice(1).forEach(news => {
        const card = document.createElement('div');
        card.className = 'news-card';
        card.onclick = () => openArticle(news.id);
        card.innerHTML = `
          <img src="${news.image}" class="news-card-img" alt="${news.title}">
          <div class="news-card-body">
            <h4 class="news-card-title">${news.title}</h4>
            <div class="news-card-meta">
              <span class="news-card-category">${news.category}</span>
              <span>${news.time}</span>
            </div>
          </div>
        `;
        newsGrid.appendChild(card);
      });
    }

    function renderTrending() {
      const trendingList = document.getElementById('trendingList');
      trendingList.innerHTML = '';

      trendingData.forEach((item, index) => {
        const li = document.createElement('li');
        li.className = 'trending-item';
        li.onclick = () => openArticle(0);
        li.innerHTML = `
          <div class="trending-number">${index + 1}</div>
          <div class="trending-content">
            <div class="trending-title">${item.title}</div>
            <div class="trending-category">${item.category}</div>
          </div>
        `;
        trendingList.appendChild(li);
      });
    }

    function openArticle(id) {
      const news = newsData.find(n => n.id === id) || newsData[0];
      
      document.getElementById('artCategory').innerText = news.category;
      document.getElementById('artTitle').innerText = news.title;
      document.getElementById('artTime').innerText = news.time;
      document.getElementById('artImage').src = news.image;
      document.getElementById('artBody').innerHTML = news.content;

      document.getElementById('homeView').style.display = 'none';
      document.getElementById('articleView').style.display = 'block';
      window.scrollTo({ top: 0, behavior: 'smooth' });
    }

    function showHome() {
      document.getElementById('articleView').style.display = 'none';
      document.getElementById('homeView').style.display = 'block';
      window.scrollTo({ top: 0, behavior: 'smooth' });
    }

    function filterCategory(categoryName) {
      const navItems = document.querySelectorAll('#navMenu li');
      navItems.forEach(li => li.classList.remove('active'));
      if (event && event.target) {
        event.target.parentElement.classList.add('active');
      }

      showHome();
      if(categoryName !== 'naslovna') {
        alert('Филтрирање за категорију: ' + categoryName.toUpperCase());
      }
    }

    renderNewsGrid();
    renderTrending();
  </script>
</body>
</html>
