<!DOCTYPE html>
<html lang="zh-TW">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>宗孝珩律師事務所</title>

<style>
body {
  margin: 0;
  font-family: "Noto Sans TC", sans-serif;
  background: #f8f9fb;
  color: #1a1a1a;
}

nav {
  position: fixed;
  width: 100%;
  background: rgba(13,27,42,0.9);
  color: white;
  padding: 15px 40px;
  display: flex;
  justify-content: space-between;
  z-index: 1000;
}
nav a {
  color: white;
  margin-left: 20px;
  text-decoration: none;
}

.hero {
  height: 100vh;
  background: linear-gradient(rgba(13,27,42,0.7), rgba(13,27,42,0.7)),
              url('https://images.unsplash.com/photo-1589829545856-d10d557cf95f');
  background-size: cover;
  display: flex;
  align-items: center;
  justify-content: center;
  text-align: center;
  color: white;
}
.hero h1 { font-size: 48px; }
.hero p { font-size: 20px; }

section {
  padding: 80px 40px;
  max-width: 1100px;
  margin: auto;
}

.title {
  font-size: 28px;
  margin-bottom: 20px;
}

.services {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(220px,1fr));
  gap: 20px;
}
.card {
  background: white;
  padding: 25px;
  border-radius: 12px;
  box-shadow: 0 10px 20px rgba(0,0,0,0.05);
  transition: 0.3s;
}
.card:hover { transform: translateY(-5px); }

.contact {
  background: #0d1b2a;
  color: white;
  text-align: center;
  padding: 60px 20px;
}
.contact a {
  color: #4cc9f0;
  text-decoration: none;
}

footer {
  text-align: center;
  padding: 20px;
  background: #08121c;
  color: #aaa;
}

.fade {
  opacity: 0;
  transform: translateY(30px);
  transition: 1s;
}
.fade.show {
  opacity: 1;
  transform: translateY(0);
}

@media(max-width:768px){
  .hero h1 { font-size: 32px; }
}
</style>
</head>

<body>

<nav>
  <div>宗孝珩律師事務所</div>
  <div>
    <a href="#about">關於</a>
    <a href="#services">服務</a>
    <a href="#contact">聯絡</a>
  </div>
</nav>

<div class="hero">
  <div>
    <h1>專業守護您的權益</h1>
    <p>民事｜刑事｜勞資｜家事｜強制執行</p>
  </div>
</div>

<section id="about" class="fade">
  <div class="title">關於本所</div>
  <p>
    宗孝珩律師事務所致力於提供專業、迅速且具策略性的法律服務，
    以客戶權益為核心，協助您在複雜的法律問題中找到最佳解決方案。
  </p>
</section>

<section id="services" class="fade">
  <div class="title">專業領域</div>
  <div class="services">
    <div class="card">一般民事案件</div>
    <div class="card">刑事辯護</div>
    <div class="card">勞資爭議</div>
    <div class="card">家事案件</div>
    <div class="card">強制執行</div>
  </div>
</section>

<section id="contact" class="contact fade">
  <h2>立即諮詢</h2>
  <p>電話：<a href="tel:0918309126">0918-309-126</a></p>
  <p>LINE：stanleycheer</p>
</section>

<footer>
  © 2026 宗孝珩律師事務所
</footer>

<script>
const faders = document.querySelectorAll('.fade');

const appearOnScroll = new IntersectionObserver(function(entries){
  entries.forEach(entry => {
    if(!entry.isIntersecting) return;
    entry.target.classList.add('show');
  });
});

faders.forEach(fader => {
  appearOnScroll.observe(fader);
});
</script>

</body>
</html>
