<!DOCTYPE html>
<html lang="es">
<head>
  <meta charset="UTF-8">
  <title>La ISO Samuel</title>
  <meta name="viewport" content="width=device-width, initial-scale=1.0">

  <style>
    * {
      margin: 0;
      padding: 0;
      box-sizing: border-box;
      font-family: monospace;
    }

    body {
      background: black;
      color: #00ff00;
      overflow: hidden;
    }

    canvas {
      position: fixed;
      top: 0;
      left: 0;
      z-index: -1;
    }

    header {
      padding: 20px;
      text-align: center;
      border-bottom: 1px solid #00ff00;
      text-shadow: 0 0 10px #00ff00;
    }

    header h1 {
      font-size: 28px;
      animation: glitch 1s infinite;
    }

    .container {
      height: 80vh;
      display: flex;
      justify-content: center;
      align-items: center;
      flex-direction: column;
      text-align: center;
    }

    .title {
      font-size: 50px;
      margin-bottom: 20px;
      text-shadow: 0 0 20px #00ff00;
    }

    .typing {
      border-right: 3px solid #00ff00;
      white-space: nowrap;
      overflow: hidden;
      width: 0;
      animation: typing 4s steps(30) forwards, blink 0.5s infinite;
    }

    .btn {
      margin-top: 30px;
      padding: 10px 25px;
      border: 1px solid #00ff00;
      background: transparent;
      color: #00ff00;
      cursor: pointer;
      transition: 0.3s;
    }

    .btn:hover {
      background: #00ff00;
      color: black;
      box-shadow: 0 0 20px #00ff00;
    }

    @keyframes typing {
      from { width: 0 }
      to { width: 320px }
    }

    @keyframes blink {
      50% { border-color: transparent }
    }

    @keyframes glitch {
      0% { text-shadow: 2px 2px red; }
      25% { text-shadow: -2px 2px blue; }
      50% { text-shadow: 2px -2px lime; }
      75% { text-shadow: -2px -2px red; }
      100% { text-shadow: 2px 2px blue; }
    }
  </style>
</head>

<body>

<canvas id="matrix"></canvas>

<header>
  <h1>LA ISO SAMUEL</h1>
</header>

<div class="container">
  <div class="title">[ ACCESO AUTORIZADO ]</div>
  <div class="typing">Sistema iniciado... Bienvenido, Samuel.</div>
  <button class="btn">Entrar</button>
</div>

<script>
  const canvas = document.getElementById("matrix");
  const ctx = canvas.getContext("2d");

  canvas.height = window.innerHeight;
  canvas.width = window.innerWidth;

  const letters = "01ABCDEFGHIJKLMNOPQRSTUVWXYZ";
  const fontSize = 14;
  const columns = canvas.width / fontSize;

  const drops = [];
  for (let i = 0; i < columns; i++) {
    drops[i] = 1;
  }

  function draw() {
    ctx.fillStyle = "rgba(0, 0, 0, 0.05)";
    ctx.fillRect(0, 0, canvas.width, canvas.height);

    ctx.fillStyle = "#00ff00";
    ctx.font = fontSize + "px monospace";

    for (let i = 0; i < drops.length; i++) {
      const text = letters.charAt(Math.floor(Math.random() * letters.length));
      ctx.fillText(text, i * fontSize, drops[i] * fontSize);

      if (drops[i] * fontSize > canvas.height && Math.random() > 0.975) {
        drops[i] = 0;
      }

      drops[i]++;
    }
  }

  setInterval(draw, 33);
</script>

</body>
</html>
