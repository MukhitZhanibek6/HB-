<!DOCTYPE html>
<html lang="ru">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0"/>
  <title>С Днём Рождения! 🎉</title>
  <style>
    body {
      margin: 0;
      font-family: 'Segoe UI', -apple-system, sans-serif;
      background: linear-gradient(-45deg, #ffe4f1, #f3e0ff, #e0f2fe, #fff0f5, #f9e4ff);
      background-size: 600% 600%;
      animation: gradient 22s ease infinite;
      overflow: hidden;
      text-align: center;
      color: #fff;
      min-height: 100vh;
      position: relative;
    }

    @keyframes gradient {
      0%   { background-position: 0% 50%; }
      50%  { background-position: 100% 50%; }
      100% { background-position: 0% 50%; }
    }

    .card {
      background: rgba(255,255,255,0.16);
      backdrop-filter: blur(16px);
      padding: 45px 40px;
      border-radius: 36px;
      box-shadow: 0 12px 70px rgba(0,0,0,0.2);
      display: inline-block;
      position: relative;
      z-index: 10;
      max-width: 92%;
      margin: 50px auto 30px;
      pointer-events: auto;
    }

    h1 {
      font-size: 3.8em;
      margin: 0 0 18px;
      text-shadow: 0 4px 18px rgba(0,0,0,0.35);
    }

    h2 {
      font-size: 2.6em;
      font-weight: 400;
      margin: 0 0 12px;
    }

    .age {
      font-size: 1.5em;
      opacity: 0.92;
      margin: 0 0 30px;
    }

    .main-wish {
      font-size: 1.6em;
      line-height: 1.55;
      margin: 0 0 35px;
      opacity: 0.96;
    }

    button {
      padding: 18px 48px;
      font-size: 1.35em;
      border: none;
      border-radius: 60px;
      background: linear-gradient(135deg, #ffffff, #f5e9ff);
      color: #9f7aea;
      font-weight: 600;
      cursor: pointer;
      box-shadow: 0 8px 30px rgba(159,122,234,0.35);
      transition: all 0.32s;
    }

    button:hover {
      transform: translateY(-4px) scale(1.06);
      box-shadow: 0 14px 45px rgba(159,122,234,0.5);
    }

    #wish {
      margin-top: 35px;
      font-size: 1.7em;
      line-height: 1.65;
      min-height: 3em;
      color: #fff;
      text-shadow: 0 2px 10px rgba(0,0,0,0.45);
    }

    .cake {
      font-size: 100px;
      margin: 40px 0 25px;
      filter: drop-shadow(0 10px 30px rgba(255,220,120,0.65));
    }

    .candle {
      font-size: 44px;
      animation: glow 2.2s infinite alternate;
    }

    @keyframes glow {
      from { text-shadow: 0 0 12px #ffffaa, 0 0 30px #ffdd44; }
      to   { text-shadow: 0 0 25px #ffff88, 0 0 50px #ffaa33, 0 0 80px #ff6633; }
    }

    /* Шарики */
    .balloon {
      position: absolute;
      bottom: -220px;
      width: 85px;
      height: 110px;
      border-radius: 50%;
      background: radial-gradient(circle at 38% 32%, rgba(255,255,255,0.9), transparent 58%),
                  hsl(var(--hue), 92%, 68%);
      box-shadow: inset -18px -18px 45px rgba(0,0,0,0.22),
                  0 18px 45px rgba(0,0,0,0.32);
      animation: float linear forwards;
      z-index: 5;
      pointer-events: none;
    }

    .balloon::after {
      content: '';
      position: absolute;
      bottom: -80px;
      left: 50%;
      width: 2px;
      height: 110px;
      background: linear-gradient(transparent, rgba(0,0,0,0.45));
      transform: translateX(-50%);
    }

    @keyframes float {
      0%   { transform: translateY(0) rotate(8deg); }
      100% { transform: translateY(-150vh) rotate(-14deg); }
    }

    /* Конфетти */
    .confetti {
      position: absolute;
      width: 11px;
      height: 18px;
      top: -60px;
      transform-origin: center;
      animation: fall linear forwards;
      z-index: 6;
      pointer-events: none;
    }

    @keyframes fall {
      0%   { transform: translateY(-60px) rotate(0deg); opacity: 1; }
      100% { transform: translateY(150vh) rotate(1260deg); opacity: 0; }
    }

    /* Искры */
    .sparkle {
      position: absolute;
      width: 7px;
      height: 7px;
      background: white;
      border-radius: 50%;
      animation: sparkle 2.4s infinite ease-in-out;
      z-index: 5;
      pointer-events: none;
    }

    @keyframes sparkle {
      0%,100% { opacity: 0.55; box-shadow: 0 0 10px white; }
      50%     { opacity: 1;   box-shadow: 0 0 35px 18px white; }
    }
  </style>
</head>
<body>

<div class="card">
  <h1>🎉 С Днём Рождения! 🎉</h1>
  <h2>Бекетова Амангуль</h2>
  <div class="age">15.02.1978 — 48 лет</div>
  <div class="main-wish">Пусть каждый день будет наполнен радостью, теплом и любовью! ✨</div>
  
  <button onclick="newWish()">Открыть пожелание</button>
  
  <div id="wish"></div>
  
  <div class="cake">🎂</div>
  <div class="candle">🕯️🕯️🕯️</div>
</div>

<script>
// Искры
for(let i = 0; i < 70; i++){
  let s = document.createElement('div');
  s.className = 'sparkle';
  s.style.top  = Math.random() * 100 + 'vh';
  s.style.left = Math.random() * 100 + 'vw';
  s.style.animationDelay = Math.random() * 5 + 's';
  document.body.appendChild(s);
}

// Шарики
function createBalloon() {
  const b = document.createElement('div');
  b.className = 'balloon';
  b.style.setProperty('--hue', Math.floor(Math.random() * 360));
  b.style.left = Math.random() * 100 + 'vw';
  const dur = 10 + Math.random() * 11;
  b.style.animation = `float ${dur}s linear forwards`;
  b.style.animationDelay = Math.random() * 3 + 's';
  document.body.appendChild(b);
  setTimeout(() => b.remove(), dur * 1000 + 3000);
}

setInterval(createBalloon, 1100 + Math.random() * 700);

for(let i = 0; i < 12; i++) {
  setTimeout(createBalloon, i * 350);
}

// Конфетти
function confettiBurst(count = 180) {
  for(let i = 0; i < count; i++){
    let c = document.createElement('div');
    c.className = 'confetti';
    c.style.left = Math.random() * 100 + 'vw';
    c.style.background = `hsl(${Math.random()*360}, 100%, ${55 + Math.random()*30}%)`;
    c.style.animationDuration = (4 + Math.random() * 5) + 's';
    c.style.animationDelay = Math.random() * 1.2 + 's';
    document.body.appendChild(c);
    setTimeout(() => c.remove(), 10000);
  }

  document.querySelectorAll('.sparkle').forEach(s => {
    s.style.animation = 'none';
    setTimeout(() => { s.style.animation = 'sparkle 2.4s infinite ease-in-out'; }, 120);
  });
}

// Авто-конфетти при открытии
setTimeout(() => {
  confettiBurst(220);
}, 600);

// Пожелания — только 5 штук, без имени
const wishes = [
  "Пусть счастье сопровождает каждый твой день! 💖✨",
  "Крепкого здоровья, море позитива и любви! 🌸❤️",
  "Пусть каждый день приносит новые причины улыбаться! 🌈😊",
  "Любви без границ, вдохновения без конца и тепла в сердце! 🌟💕",
  "Пусть этот год станет самым счастливым, ярким и волшебным в твоей жизни! 🎇🙏"
];

function newWish() {
  confettiBurst(160);
  const text = wishes[Math.floor(Math.random() * wishes.length)];
  const wishDiv = document.getElementById('wish');
  wishDiv.innerHTML = '';
  let i = 0;
  function type() {
    if (i < text.length) {
      wishDiv.innerHTML += text.charAt(i);
      i++;
      setTimeout(type, 38);
    }
  }
  type();
}
</script>
</body>
</html>