<!DOCTYPE html>
<html lang="ky">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <meta name="theme-color" content="#f8f4eb">
  <meta name="description" content="Ибрагим жана Айдананын үйлөнүү үлпөт тоюна чакыруу.">
  <title>Ибрагим & Айдана — Үйлөнүү үлпөт тоюна чакыруу</title>
  <link rel="preconnect" href="https://fonts.googleapis.com">
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
  <link href="https://fonts.googleapis.com/css2?family=Cormorant+Garamond:wght@400;500;600;700&family=Manrope:wght@400;500;600;700&display=swap" rel="stylesheet">
  <style>
    :root {
      --cream: #fbf8f1;
      --paper: #fffdf8;
      --gold: #b8954d;
      --gold-dark: #8c6d32;
      --ink: #332d24;
      --muted: #746b5d;
      --line: rgba(184,149,77,.35);
      --shadow: 0 18px 55px rgba(73, 56, 25, .12);
    }
    * { box-sizing: border-box; }
    html { scroll-behavior: smooth; }
    body {
      margin: 0;
      color: var(--ink);
      background:
        radial-gradient(ellipse at 10% 5%, rgba(225,211,180,.22), transparent 30%),
        radial-gradient(ellipse at 90% 35%, rgba(225,211,180,.18), transparent 28%),
        var(--cream);
      font-family: "Manrope", Arial, sans-serif;
    }
    body.locked { overflow: hidden; }
    button { font: inherit; }
    .envelope-screen {
      position: fixed; inset: 0; z-index: 20;
      display: grid; place-items: center;
      padding: 22px;
      background: linear-gradient(145deg, #fffefa, #eee7d8);
      transition: opacity .9s ease, visibility .9s ease;
    }
    .envelope-screen.opened { opacity: 0; visibility: hidden; pointer-events: none; }
    .envelope-wrap { width: min(88vw, 430px); text-align: center; }
    .envelope {
      width: 100%; padding: 0; border: 0; background: transparent;
      cursor: pointer; position: relative; display: block;
      filter: drop-shadow(0 18px 25px rgba(75,58,30,.15));
      transition: transform .35s ease;
    }
    .envelope:hover { transform: translateY(-5px); }
    .envelope img { width: 100%; display: block; border-radius: 8px; }
    .envelope-hint {
      margin: 18px 0 0; color: var(--gold-dark);
      letter-spacing: .16em; text-transform: uppercase; font-size: 11px;
    }
    .tap-note { margin-top: 8px; color: #8d8373; font-size: 12px; }
    .site { opacity: 0; transform: translateY(20px); transition: opacity 1s ease, transform 1s ease; }
    .site.visible { opacity: 1; transform: none; }
    .hero {
      min-height: 100svh; display: grid; place-items: center;
      padding: 64px 20px 48px; text-align: center; position: relative; overflow: hidden;
    }
    .hero::before, .hero::after {
      content: "✿"; position: absolute; color: rgba(184,149,77,.16);
      font-size: clamp(90px, 18vw, 210px); pointer-events: none;
    }
    .hero::before { left: -35px; top: 4%; transform: rotate(-25deg); }
    .hero::after { right: -35px; bottom: 2%; transform: rotate(25deg); }
    .hero-inner { width: min(100%, 760px); position: relative; z-index: 1; }
    .eyebrow { color: var(--gold-dark); letter-spacing: .24em; font-size: 11px; text-transform: uppercase; }
    .couple-photo {
      width: min(76vw, 360px); aspect-ratio: 4 / 5; object-fit: cover;
      border-radius: 48% 48% 8px 8px; border: 5px solid #fffdf8;
      box-shadow: var(--shadow); margin: 28px auto 24px; display: block;
    }
    h1, h2, .names, .script {
      font-family: "Cormorant Garamond", Georgia, serif;
      font-weight: 500;
    }
    h1 { color: var(--gold-dark); font-size: clamp(48px, 10vw, 86px); line-height: .95; margin: 12px 0; }
    .amp { color: var(--gold); font-style: italic; }
    .ornament { display: flex; align-items: center; gap: 15px; justify-content: center; color: var(--gold); margin: 22px auto; }
    .ornament::before, .ornament::after { content: ""; width: min(24vw, 130px); height: 1px; background: var(--line); }
    .intro { max-width: 610px; margin: 0 auto; line-height: 1.9; color: var(--muted); font-size: 14px; }
    .section { padding: 66px 20px; }
    .section-inner { width: min(100%, 850px); margin: auto; }
    .section-title { text-align: center; color: var(--gold-dark); font-size: clamp(34px, 7vw, 50px); margin: 0 0 10px; }
    .section-sub { text-align: center; color: var(--muted); font-size: 12px; letter-spacing: .12em; text-transform: uppercase; }
    .invitation-card {
      margin: 32px auto 0; padding: clamp(26px, 6vw, 52px);
      background: rgba(255,253,248,.88); border: 1px solid var(--line);
      outline: 1px solid rgba(184,149,77,.12); outline-offset: 7px;
      box-shadow: var(--shadow); text-align: center; max-width: 720px;
    }
    .invitation-card p { line-height: 1.95; color: #554d41; font-size: 14px; }
    .names { font-size: clamp(40px, 8vw, 62px); color: var(--gold-dark); margin: 12px 0; }
    .details { display: grid; grid-template-columns: repeat(3, 1fr); gap: 12px; margin-top: 28px; }
    .detail {
      padding: 22px 12px; background: #f8f3e9; border: 1px solid rgba(184,149,77,.18);
      min-height: 125px; display: flex; flex-direction: column; justify-content: center; gap: 8px;
    }
    .detail .icon { color: var(--gold-dark); font-size: 22px; }
    .detail small { color: var(--muted); font-size: 10px; letter-spacing: .12em; text-transform: uppercase; }
    .detail strong { font-size: 14px; }
    .gallery {
      display: grid; grid-template-columns: 1fr 1fr; gap: 18px;
      align-items: center; margin-top: 30px;
    }
    .gallery img {
      display: block; width: 100%; max-height: 520px; object-fit: cover;
      border: 5px solid #fffdf8; box-shadow: var(--shadow);
    }
    .gallery img:first-child { border-radius: 180px 180px 8px 8px; }
    .gallery img:last-child { border-radius: 8px 8px 180px 180px; }
    .map-link {
      display: inline-flex; align-items: center; justify-content: center;
      margin-top: 22px; padding: 13px 22px; color: white; background: var(--gold-dark);
      border-radius: 999px; text-decoration: none; font-size: 12px; letter-spacing: .04em;
      transition: background .2s ease, transform .2s ease;
    }
    .map-link:hover { background: #6f5428; transform: translateY(-2px); }
    .host { text-align: center; color: var(--muted); margin-top: 22px; font-size: 13px; }
    .host strong { color: var(--gold-dark); font-family: "Cormorant Garamond", Georgia, serif; font-size: 28px; }
    .footer { text-align: center; padding: 35px 20px 55px; color: #918675; font-family: "Cormorant Garamond", Georgia, serif; font-size: 22px; }
    .music-button {
      position: fixed; z-index: 10; right: 18px; bottom: 18px;
      width: 48px; height: 48px; border-radius: 50%; border: 1px solid var(--line);
      color: var(--gold-dark); background: rgba(255,253,248,.94); box-shadow: var(--shadow);
      cursor: pointer; display: none; font-size: 19px;
    }
    .music-button.show { display: block; }
    @media (max-width: 600px) {
      .hero { min-height: auto; padding-top: 55px; }
      .details { grid-template-columns: 1fr; }
      .detail { min-height: 95px; }
      .gallery { grid-template-columns: 1fr; max-width: 390px; margin-left: auto; margin-right: auto; }
      .gallery img { max-height: 480px; }
      .gallery img:first-child, .gallery img:last-child { border-radius: 150px 150px 8px 8px; }
    }
    @media (prefers-reduced-motion: reduce) {
      *, *::before, *::after { scroll-behavior: auto !important; transition-duration: .01ms !important; }
    }
  </style>
</head>
<body class="locked">
  <section class="envelope-screen" id="envelopeScreen" aria-label="Чакыруу конверти">
    <div class="envelope-wrap">
      <button class="envelope" id="openInvitation" aria-label="Чакыруу конвертин ачуу">
        <img src="assets/envelope.jpg" alt="Ак жана алтын түстөгү чакыруу конверти">
      </button>
      <p class="envelope-hint">Сизге атайын чакыруу</p>
      <p class="tap-note">Конвертти басып ачыңыз</p>
    </div>
  </section>

  <audio id="weddingMusic" src="assets/wedding-music.mp3" preload="auto" loop></audio>
  <button class="music-button" id="musicToggle" aria-label="Музыканы токтотуу же улантуу" title="Музыка">♫</button>

  <main class="site" id="siteContent">
    <section class="hero">
      <div class="hero-inner">
        <div class="eyebrow">Үйлөнүү үлпөт тоюна чакыруу</div>
        <img class="couple-photo" src="assets/couple-3d.jpg" alt="Үйлөнүү үлпөтүндөгү жубайлардын сүрөтү">
        <h1>Ибрагим <span class="amp">&</span> Айдана</h1>
        <div class="ornament">❧</div>
        <p class="intro">
          Урматтуу коноктор! Сиздерди Ибрагим менен Айдананын үйлөнүү үлпөт тоюна
          арналган салтанаттуу кечебизге чын жүрөктөн чакырабыз.
          Кубанычыбызга ортоктош болуп, той төрүбүздөн орун алып кетишиңиздерди күтөбүз!
        </p>
      </div>
    </section>

    <section class="section">
      <div class="section-inner">
        <h2 class="section-title">Тойго чакырабыз</h2>
        <div class="section-sub">Бул өзгөчө күнү биз менен болуңуздар</div>
        <div class="invitation-card">
          <div class="eyebrow">Урматтуу коноктор!</div>
          <div class="names">Ибрагим <span class="amp">&</span> Айдана</div>
          <div class="ornament">❦</div>
          <p>
            Сиздерди биздин бакытка бөлөнгөн күнүбүздө жан дүйнөбүзгө кубаныч тартуулап,
            ак дасторконубуздун төрүнөн орун алып, тойго келип конок болуп кетүүгө чакырабыз!
          </p>
          <div class="details">
            <div class="detail">
              <span class="icon">◷</span>
              <small>Башталышы</small>
              <strong>18:00</strong>
            </div>
            <div class="detail">
              <span class="icon">⌖</span>
              <small>Шаар</small>
              <strong>Базар-Коргон</strong>
            </div>
            <div class="detail">
              <span class="icon">♧</span>
              <small>Ресторан</small>
              <strong>«Долоно»</strong>
            </div>
          </div>
          <p class="host">Тойго чакыргандар<br><strong>Алима</strong></p>
          <a class="map-link" href="https://www.google.com/maps/search/?api=1&query=Ресторан+Долоно+Базар-Коргон" target="_blank" rel="noopener">
            Даректи картадан көрүү
          </a>
        </div>
      </div>
    </section>

    <section class="section">
      <div class="section-inner">
        <h2 class="section-title">Эсте калар көз ирмемдер</h2>
        <div class="section-sub">Биздин кубанычты бөлүшүңүздөр</div>
        <div class="gallery" style="grid-template-columns: minmax(0, 420px); justify-content: center;">
          <img src="assets/groom.jpg" alt="Ибрагимдин сүрөтү">
        </div>
      </div>
    </section>

    <footer class="footer">
      <div class="ornament">❧</div>
      Сиздерди күтүү менен, Ибрагим & Айдана
    </footer>
  </main>

  <script>
    const openButton = document.getElementById("openInvitation");
    const envelopeScreen = document.getElementById("envelopeScreen");
    const siteContent = document.getElementById("siteContent");
    const music = document.getElementById("weddingMusic");
    const musicToggle = document.getElementById("musicToggle");

    openButton.addEventListener("click", async () => {
      envelopeScreen.classList.add("opened");
      document.body.classList.remove("locked");
      siteContent.classList.add("visible");
      musicToggle.classList.add("show");

      // Телефондун браузери музыканы колдонуучу баскандан кийин гана ойнотууга уруксат берет.
      try {
        await music.play();
        musicToggle.textContent = "♫";
        musicToggle.setAttribute("aria-label", "Музыканы токтотуу");
      } catch (error) {
        musicToggle.textContent = "▶";
        musicToggle.setAttribute("aria-label", "Музыканы ойнотуу");
      }
    });

    musicToggle.addEventListener("click", async () => {
      if (music.paused) {
        try {
          await music.play();
          musicToggle.textContent = "♫";
          musicToggle.setAttribute("aria-label", "Музыканы токтотуу");
        } catch (error) {
          musicToggle.textContent = "▶";
        }
      } else {
        music.pause();
        musicToggle.textContent = "▶";
        musicToggle.setAttribute("aria-label", "Музыканы ойнотуу");
      }
    });
  </script>
</body>
</html>
