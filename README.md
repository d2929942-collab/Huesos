
<!DOCTYPE html>
<html lang="ru">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<meta name="theme-color" content="#09090d">
<title>NEON STUDIO — Создаём цифровое будущее</title>

<style>
@import url('https://fonts.googleapis.com/css2?family=Manrope:wght@400;500;600;700;800&display=swap');

:root {
  --bg: #09090d;
  --panel: #111117;
  --red: #ff304f;
  --white: #f8f8fc;
  --muted: #92929e;
  --border: rgba(255,255,255,.09);
}

* {
  margin: 0;
  padding: 0;
  box-sizing: border-box;
  scroll-behavior: smooth;
}

body {
  background: var(--bg);
  color: var(--white);
  font-family: 'Manrope', sans-serif;
  overflow-x: hidden;
}

a { color: inherit; text-decoration: none; }
button { font-family: inherit; cursor: pointer; }

.container {
  width: min(1160px, 90%);
  margin: auto;
}

header {
  position: fixed;
  top: 0;
  left: 0;
  width: 100%;
  z-index: 100;
  background: rgba(9,9,13,.82);
  backdrop-filter: blur(20px);
  border-bottom: 1px solid var(--border);
}

.nav {
  height: 78px;
  display: flex;
  align-items: center;
  justify-content: space-between;
}

.logo {
  font-size: 23px;
  font-weight: 800;
  letter-spacing: -1px;
}

.logo span { color: var(--red); }

.nav-links {
  display: flex;
  align-items: center;
  gap: 32px;
}

.nav-links a {
  color: var(--muted);
  font-size: 13px;
  transition: .3s;
}

.nav-links a:hover { color: var(--red); }

.btn {
  display: inline-flex;
  justify-content: center;
  align-items: center;
  padding: 14px 24px;
  border-radius: 9px;
  border: 1px solid var(--red);
  background: var(--red);
  color: white;
  font-weight: 800;
  font-size: 13px;
  transition: .3s;
}

.btn:hover {
  transform: translateY(-3px);
  box-shadow: 0 8px 30px rgba(255,48,79,.3);
}

.btn-outline {
  background: transparent;
  color: white;
}

.menu-toggle {
  display: none;
  background: none;
  border: none;
  color: white;
  font-size: 28px;
}

.hero {
  min-height: 760px;
  display: flex;
  align-items: center;
  position: relative;
  overflow: hidden;
  padding: 140px 0 100px;
}

.hero::before {
  content: "";
  position: absolute;
  width: 550px;
  height: 550px;
  background: var(--red);
  opacity: .13;
  filter: blur(150px);
  right: -100px;
  top: 100px;
  border-radius: 50%;
}

.hero-content {
  position: relative;
  z-index: 2;
  max-width: 780px;
}

.tag {
  display: inline-block;
  color: #ff637b;
  background: rgba(255,48,79,.1);
  border: 1px solid rgba(255,48,79,.25);
  padding: 9px 15px;
  border-radius: 50px;
  font-size: 11px;
  font-weight: 800;
  letter-spacing: 2px;
  margin-bottom: 28px;
}

.hero h1 {
  font-size: clamp(43px, 7vw, 86px);
  line-height: 1.08;
  letter-spacing: -5px;
  font-weight: 800;
  margin-bottom: 25px;
}

.hero h1 span {
  color: var(--red);
  text-shadow: 0 0 40px rgba(255,48,79,.35);
}

.hero p {
  color: var(--muted);
  max-width: 510px;
  font-size: 15px;
  line-height: 1.9;
  margin-bottom: 35px;
}

.hero-buttons {
  display: flex;
  gap: 14px;
  flex-wrap: wrap;
}

.hero-bottom {
  display: flex;
  gap: 60px;
  margin-top: 75px;
}

.stat strong {
  font-size: 30px;
  display: block;
}

.stat span {
  color: var(--muted);
  font-size: 11px;
}

section {
  padding: 110px 0;
}

.section-label {
  color: var(--red);
  font-size: 11px;
  letter-spacing: 3px;
  font-weight: 800;
  margin-bottom: 15px;
}

.section-title {
  font-size: clamp(30px, 5vw, 49px);
  letter-spacing: -2px;
  margin-bottom: 18px;
}

.section-desc {
  color: var(--muted);
  font-size: 14px;
  line-height: 1.8;
  max-width: 550px;
  margin-bottom: 48px;
}

.services-grid {
  display: grid;
  grid-template-columns: repeat(3,1fr);
  gap: 18px;
}

.service-card {
  background: linear-gradient(145deg,#15151d,#0e0e13);
  border: 1px solid var(--border);
  padding: 34px;
  border-radius: 15px;
  transition: .35s;
}

.service-card:hover {
  border-color: var(--red);
  transform: translateY(-7px);
  box-shadow: 0 15px 40px rgba(255,48,79,.08);
}

.service-icon {
  font-size: 31px;
  margin-bottom: 25px;
}

.service-card h3 {
  font-size: 18px;
  margin-bottom: 13px;
}

.service-card p {
  color: var(--muted);
  font-size: 12px;
  line-height: 1.9;
}

.portfolio {
  background: #0d0d12;
}

.projects {
  display: grid;
  grid-template-columns: repeat(2,1fr);
  gap: 25px;
}

.project {
  border-radius: 16px;
  overflow: hidden;
  background: var(--panel);
  border: 1px solid var(--border);
  transition: .3s;
}

.project:hover { transform: translateY(-6px); }

.project-image {
  height: 260px;
  display: flex;
  justify-content: center;
  align-items: center;
  font-size: 65px;
  position: relative;
  overflow: hidden;
}

.project-image.one {
  background: radial-gradient(circle at 50% 50%,#62202e,#171019 65%);
}

.project-image.two {
  background: radial-gradient(circle at 50% 50%,#164a60,#10151e 65%);
}

.project-image.three {
  background: radial-gradient(circle at 50% 50%,#51317c,#17101e 65%);
}

.project-image.four {
  background: radial-gradient(circle at 50% 50%,#4c4920,#161610 65%);
}

.project-info { padding: 25px; }

.project-info h3 {
  font-size: 19px;
  margin-bottom: 8px;
}

.project-info p {
  color: var(--muted);
  font-size: 12px;
}

.project-info span {
  color: var(--red);
  display: inline-block;
  font-size: 10px;
  margin-top: 15px;
  letter-spacing: 1px;
}

.price-grid {
  display: grid;
  grid-template-columns: repeat(3,1fr);
  gap: 20px;
}

.price-card {
  background: var(--panel);
  padding: 32px;
  border: 1px solid var(--border);
  border-radius: 15px;
}

.price-card.featured {
  border-color: var(--red);
  box-shadow: 0 0 35px rgba(255,48,79,.08);
}

.price-card h3 {
  font-size: 18px;
  margin-bottom: 18px;
}

.price {
  font-size: 35px;
  font-weight: 800;
  margin-bottom: 22px;
}

.price small {
  font-size: 12px;
  color: var(--muted);
}

.price-card ul {
  list-style: none;
  margin-bottom: 28px;
}

.price-card li {
  color: var(--muted);
  font-size: 12px;
  padding: 11px 0;
  border-bottom: 1px solid var(--border);
}

.price-card li::before {
  content: "✓";
  color: var(--red);
  margin-right: 10px;
}

.contact {
  background: radial-gradient(circle at 50% 100%,rgba(255,48,79,.1),transparent 50%);
}

.contact-box {
  background: linear-gradient(140deg,#17131b,#101015);
  border: 1px solid rgba(255,48,79,.25);
  padding: 65px 35px;
  border-radius: 20px;
  text-align: center;
}

.contact-box h2 {
  font-size: clamp(30px,5vw,52px);
  margin-bottom: 18px;
}

.contact-box p {
  color: var(--muted);
  margin: 0 auto 30px;
  max-width: 470px;
  font-size: 13px;
  line-height: 1.8;
}

footer {
  padding: 35px 0;
  border-top: 1px solid var(--border);
}

.footer-content {
  display: flex;
  justify-content: space-between;
  gap: 20px;
  flex-wrap: wrap;
  align-items: center;
}

footer p {
  color: var(--muted);
  font-size: 11px;
}

.socials {
  display: flex;
  gap: 20px;
  color: var(--muted);
  font-size: 12px;
}

.socials a:hover { color: var(--red); }

.reveal {
  opacity: 0;
  transform: translateY(25px);
  transition: .7s ease;
}

.reveal.visible {
  opacity: 1;
  transform: translateY(0);
}

@media(max-width:850px) {
  .nav-links {
    display: none;
    position: absolute;
    top: 78px;
    left: 0;
    width: 100%;
    background: #101015;
    padding: 25px;
    flex-direction: column;
    align-items: stretch;
    gap: 23px;
    border-bottom: 1px solid var(--border);
  }

  .nav-links.active { display: flex; }
  .menu-toggle { display: block; }
  .nav > .btn { display: none; }

  .services-grid, .price-grid {
    grid-template-columns: repeat(2,1fr);
  }
}

@media(max-width:600px) {
  .hero { min-height: 680px; }
  .hero h1 { letter-spacing: -2px; }
  .hero-bottom { gap: 30px; }
  .stat strong { font-size: 24px; }
  .services-grid, .projects, .price-grid {
    grid-template-columns: 1fr;
  }
  section { padding: 75px 0; }
  .contact-box { padding: 45px 20px; }
}
</style>
</head>

<body>

<header>
  <div class="container nav">
    <a href="#home" class="logo">NEON<span>.</span>STUDIO</a>

    <nav class="nav-links" id="navLinks">
      <a href="#home">Главная</a>
      <a href="#services">Услуги</a>
      <a href="#portfolio">Работы</a>
      <a href="#prices">Цены</a>
      <a href="#contact">Контакты</a>
    </nav>

    <a href="#contact" class="btn">Заказать проект</a>

    <button class="menu-toggle" id="menuToggle" aria-label="Открыть меню">☰</button>
  </div>
</header>

<main>

<section class="hero" id="home">
  <div class="container">
    <div class="hero-content">
      <div class="tag">● DIGITAL CREATIVE AGENCY</div>

      <h1>
        СОЗДАЁМ<br>
        ЦИФРОВОЕ<br>
        <span>БУДУЩЕЕ.</span>
      </h1>

      <p>
        Разрабатываем уникальные сайты, создаём современные
        интерфейсы и превращаем идеи в цифровые продукты.
        Твой бренд заслуживает большего.
      </p>

      <div class="hero-buttons">
        <a href="#portfolio" class="btn">Наши проекты ↗</a>
        <a href="#services" class="btn btn-outline">Наши услуги</a>
      </div>

      <div class="hero-bottom">
        <div class="stat">
          <strong>50+</strong>
          <span>Реализованных проектов</span>
        </div>
        <div class="stat">
          <strong>30+</strong>
          <span>Довольных клиентов</span>
        </div>
        <div class="stat">
          <strong>100%</strong>
          <span>Внимание к деталям</span>
        </div>
      </div>
    </div>
  </div>
</section>

<section id="services">
  <div class="container">
    <div class="section-label">01 / ЧТО МЫ ДЕЛАЕМ</div>
    <h2 class="section-title">Наши услуги</h2>
    <p class="section-desc">
      Всё необходимое для создания сильного цифрового присутствия.
    </p>

    <div class="services-grid">
      <div class="service-card reveal">
        <div class="service-icon">✦</div>
        <h3>Веб-дизайн</h3>
        <p>Создаём стильные, современные и удобные интерфейсы для твоего бизнеса.</p>
      </div>

      <div class="service-card reveal">
        <div class="service-icon">⌘</div>
        <h3>Разработка сайтов</h3>
        <p>Разрабатываем быстрые, адаптивные и функциональные сайты.</p>
      </div>

      <div class="service-card reveal">
        <div class="service-icon">◈</div>
        <h3>Брендинг</h3>
        <p>Разрабатываем визуальную идентичность, которая выделяет тебя среди конкурентов.</p>
      </div>

      <div class="service-card reveal">
        <div class="service-icon">◎</div>
        <h3>UX / UI дизайн</h3>
        <p>Продумываем пользовательский опыт и удобную навигацию.</p>
      </div>

      <div class="service-card reveal">
        <div class="service-icon">↗</div>
        <h3>Продвижение</h3>
        <p>Помогаем улучшать присутствие бренда в интернете.</p>
      </div>

      <div class="service-card reveal">
        <div class="service-icon">⚡</div>
        <h3>Поддержка</h3>
        <p>Обновляем, улучшаем и поддерживаем готовые проекты.</p>
      </div>
    </div>
  </div>
</section>

<section class="portfolio" id="portfolio">
  <div class="container">
    <div class="section-label">02 / ПОРТФОЛИО</div>
    <h2 class="section-title">Избранные проекты</h2>
    <p class="section-desc">
      Концепты цифровых продуктов с характером и индивидуальным стилем.
    </p>

    <div class="projects">
      <div class="project reveal">
        <div class="project-image one">✂️</div>
        <div class="project-info">
          <h3>BARBER CLUB</h3>
          <p>Современный сайт премиального барбершопа.</p>
          <span>WEB DESIGN / DEVELOPMENT</span>
        </div>
      </div>

      <div class="project reveal">
        <div class="project-image two">◈</div>
        <div class="project-info">
          <h3>TECH STORE</h3>
          <p>Концепция интернет-магазина электроники.</p>
          <span>ECOMMERCE / UI DESIGN</span>
        </div>
      </div>

      <div class="project reveal">
        <div class="project-image three">✧</div>
        <div class="project-info">
          <h3>CREATIVE SPACE</h3>
          <p>Платформа для творческих специалистов.</p>
          <span>BRANDING / WEB DESIGN</span>
        </div>
      </div>

      <div class="project reveal">
        <div class="project-image four">⌘</div>
        <div class="project-info">
          <h3>GAMING WORLD</h3>
          <p>Концепция игрового цифрового пространства.</p>
          <span>WEB DEVELOPMENT / UI</span>
        </div>
      </div>
    </div>
  </div>
</section>

<section id="prices">
  <div class="container">
    <div class="section-label">03 / СТОИМОСТЬ</div>
    <h2 class="section-title">Выбери свой пакет</h2>
    <p class="section-desc">
      Примерные цены для демонстрации. Финальная стоимость
      зависит от сложности проекта.
    </p>

    <div class="price-grid">
      <div class="price-card reveal">
        <h3>START</h3>
        <div class="price">5 000 ₽</div>
        <ul>
          <li>Одностраничный сайт</li>
          <li>Современный дизайн</li>
          <li>Адаптация под телефон</li>
          <li>Базовая анимация</li>
        </ul>
        <a href="#contact" class="btn btn-outline">Выбрать</a>
      </div>

      <div class="price-card featured reveal">
        <div class="tag">ПОПУЛЯРНЫЙ</div>
        <h3>PRO</h3>
        <div class="price">12 000 ₽</div>
        <ul>
          <li>До 5 страниц</li>
          <li>Индивидуальный дизайн</li>
          <li>Адаптивная разработка</li>
          <li>Интерактивные элементы</li>
        </ul>
        <a href="#contact" class="btn">Выбрать</a>
      </div>

      <div class="price-card reveal">
        <h3>PREMIUM</h3>
        <div class="price">25 000 ₽</div>
        <ul>
          <li>Индивидуальный проект</li>
          <li>До 10 страниц</li>
          <li>Расширенный функционал</li>
          <li>Приоритетная поддержка</li>
        </ul>
        <a href="#contact" class="btn btn-outline">Выбрать</a>
      </div>
    </div>
  </div>
</section>

<section class="contact" id="contact">
  <div class="container">
    <div class="contact-box reveal">
      <div class="section-label">04 / НАЧНЁМ РАБОТАТЬ?</div>
      <h2>ТВОЯ ИДЕЯ.<br><span style="color:#ff304f">НАШ ДИЗАЙН.</span></h2>
      <p>
        Расскажи нам о своей идее. Вместе создадим
        что-то действительно особенное.
      </p>
      <a href="mailto:hello@example.com?subject=Новый%20проект" class="btn">
        Обсудить проект ↗
      </a>
    </div>
  </div>
</section>

</main>

<footer>
  <div class="container footer-content">
    <a href="#home" class="logo">NEON<span>.</span>STUDIO</a>
    <p>© 2026 NEON STUDIO. Все права защищены.</p>
    <div class="socials">
      <a href="#contact">Контакты</a>
      <a href="#portfolio">Портфолио</a>
    </div>
  </div>
</footer>

<script>
const menuToggle = document.getElementById('menuToggle');
const navLinks = document.getElementById('navLinks');

menuToggle.addEventListener('click', () => {
  navLinks.classList.toggle('active');
  menuToggle.textContent =
    navLinks.classList.contains('active') ? '✕' : '☰';
});

document.querySelectorAll('.nav-links a').forEach(link => {
  link.addEventListener('click', () => {
    navLinks.classList.remove('active');
    menuToggle.textContent = '☰';
  });
});

// Появление элементов при прокрутке
const observer = new IntersectionObserver(entries => {
  entries.forEach(entry => {
    if (entry.isIntersecting) {
      entry.target.classList.add('visible');
      observer.unobserve(entry.target);
    }
  });
}, { threshold: 0.12 });

document.querySelectorAll('.reveal').forEach(element => {
  observer.observe(element);
});
</script>

</body>
</html>
