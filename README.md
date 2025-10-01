<!DOCTYPE html>
<html lang="es">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0"/>
  <title>Carta Secreta para Paolo</title>
  <style>
    body {
      font-family: 'Poppins', sans-serif;
      margin: 0;
      padding: 0;
      background: linear-gradient(135deg, #fce4ec, #f8bbd0);
      overflow: hidden;
    }
    .screen {
      display: none;
      justify-content: center;
      align-items: center;
      height: 100vh;
      text-align: center;
      padding: 20px;
    }
    .active {
      display: flex;
    }
    .password-screen {
      flex-direction: column;
    }
    .keypad {
      display: grid;
      grid-template-columns: repeat(3, 60px);
      gap: 10px;
      margin-top: 20px;
      justify-content: center;
    }
    .key {
      background-color: #f06292;
      color: white;
      border: none;
      border-radius: 15px;
      font-size: 20px;
      padding: 15px;
      cursor: pointer;
      transition: transform 0.2s;
    }
    .key:hover {
      transform: scale(1.1);
      background-color: #ec407a;
    }
    .input-display {
      font-size: 24px;
      margin-top: 20px;
      letter-spacing: 8px;
    }
    .notepad {
      background-color: #fff0f6;
      border: 3px solid #f8bbd0;
      padding: 25px;
      border-radius: 25px;
      max-width: 500px;
      text-align: left;
      line-height: 1.6;
      box-shadow: 0px 4px 20px rgba(0,0,0,0.1);
      z-index: 2;
      position: relative;
      animation: fadeIn 1s ease-in-out;
    }
    .notepad h3, .notepad h4 {
      text-align: center;
      margin-top: 0;
      color: #d81b60;
    }
    .music-btn {
      display: block;
      margin: 20px auto 0;
      padding: 12px 20px;
      background: #d81b60;
      color: white;
      border: none;
      border-radius: 20px;
      font-size: 16px;
      cursor: pointer;
      transition: background 0.3s;
    }
    .music-btn:hover {
      background: #ad1457;
    }
    /* Corazones flotando */
    .heart {
      position: fixed;
      bottom: -10px;
      color: #e91e63;
      font-size: 20px;
      animation: floatUp 6s linear infinite;
      z-index: 1;
    }
    @keyframes floatUp {
      0% { transform: translateY(0) scale(1); opacity: 1; }
      100% { transform: translateY(-110vh) scale(1.5); opacity: 0; }
    }
    @keyframes fadeIn {
      from { opacity: 0; transform: translateY(20px); }
      to { opacity: 1; transform: translateY(0); }
    }
  </style>
</head>
<body>
<!-- Pantalla de contraseña -->
<div id="passwordScreen" class="screen password-screen active">
  <h2>🔒 Ingresa la clave</h2>
  <div class="input-display" id="inputDisplay">••••</div>
  <div class="keypad">
    <button class="key" onclick="enterDigit('1')">1</button>
    <button class="key" onclick="enterDigit('2')">2</button>
    <button class="key" onclick="enterDigit('3')">3</button>
    <button class="key" onclick="enterDigit('4')">4</button>
    <button class="key" onclick="enterDigit('5')">5</button>
    <button class="key" onclick="enterDigit('6')">6</button>
    <button class="key" onclick="enterDigit('7')">7</button>
    <button class="key" onclick="enterDigit('9')">9</button>
    <button class="key" onclick="enterDigit('8')">8</button>
    <div></div>
    <button class="key" onclick="enterDigit('0')">0</button>
    <div></div>
  </div>
</div>

<!-- Pantalla de carta -->
<div id="notepadScreen" class="screen">
  <div class="notepad">
    <h3>11 Agosto 2023</h3>
    <h4>💌 Para ti, mi amado Paolo</h4>
    <p>
      Mi amor, no sabes lo afortunada que me siento de caminar de tu mano en esta vida.  
      Eres mi alegría, mi refugio y la razón por la que cada día despierto con una sonrisa.
    </p>
    <p>
      A tu lado entendí que el amor no son solo palabras, sino cada abrazo, cada mirada y cada silencio compartido.  
      Me haces sentir completa, y no hay nada en este mundo que desee más que seguir construyendo nuestro futuro juntos.
    </p>
    <p>
      Te amo con todo lo que soy, con lo que fui y con lo que seré.  
      Gracias por existir, por amarme y por ser ese sueño hecho realidad.  
      Lo nuestro es eterno, y sé que lo mejor aún está por venir. 💕
    </p>
    <button class="music-btn" onclick="playMusic()">🎶 Reproducir nuestra canción</button>
  </div>
</div>

<!-- Música de fondo con YouTube (oculta) -->
<iframe id="ytplayer" width="0" height="0"
src="https://youtu.be/YUQxOhU7h-8?si=uUXGmRYyvBlbmiJn" 
frameborder="0" allow="autoplay"></iframe>

<script>
  const correctPassword = '0110';
  let input = '';
  function enterDigit(digit) {
    if (input.length < 4) {
      input += digit;
    }
    const display = document.getElementById('inputDisplay');
    display.textContent = input.padEnd(4, '•');
    if (input.length === 4) {
      if (input === correctPassword) {
        document.getElementById('passwordScreen').classList.remove('active');
        document.getElementById('notepadScreen').classList.add('active');
        startHearts();
      } else {
        alert('❌ Contraseña incorrecta, intenta de nuevo');
        input = '';
        display.textContent = '••••';
      }
    }
  }

  // Corazones flotando
  function startHearts() {
    setInterval(() => {
      const heart = document.createElement('div');
      heart.classList.add('heart');
      heart.textContent = '❤';
      heart.style.left = Math.random() * 100 + 'vw';
      heart.style.fontSize = Math.random() * 20 + 15 + 'px';
      document.body.appendChild(heart);
      setTimeout(() => {
        heart.remove();
      }, 6000);
    }, 500);
  }

  // Música
  function playMusic() {
    const iframe = document.getElementById('ytplayer').contentWindow;
    iframe.postMessage('{"event":"command","func":"playVideo","args":""}', '*');
  }
</script>
</body>
</html>
