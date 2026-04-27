<!DOCTYPE html>
<html lang="es">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Matrix Landing</title>
  <style>
    body {
      margin: 0;
      font-family: Arial, sans-serif;
      color: #00ffcc;
      overflow: hidden;
    }

    canvas {
      position: fixed;
      top: 0;
      left: 0;
      z-index: -1;
    }

    .container {
      display: flex;
      justify-content: center;
      align-items: center;
      height: 100vh;
      flex-direction: column;
      text-align: center;
    }

    h1 {
      font-size: 3rem;
      margin-bottom: 20px;
      text-shadow: 0 0 10px #00ffcc;
    }

    .btn {
      background: transparent;
      border: 2px solid #00ffcc;
      padding: 15px 30px;
      font-size: 1.2rem;
      color: #00ffcc;
      cursor: pointer;
      border-radius: 10px;
      transition: 0.3s;
      text-decoration: none;
    }

    .btn:hover {
      background: #00ffcc;
      color: black;
      box-shadow: 0 0 20px #00ffcc;
    }

    .logo {
      width: 120px;
      margin-bottom: 20px;
      filter: drop-shadow(0 0 10px #00ffcc);
    }
  </style>
</head>
<body>
  <canvas id="matrix"></canvas>

  <div class="container">
    <img src="logo.png" alt="logo" class="logo">
    <h1>¡Hola de nuevo!</h1>
    <a class="btn" href="#" onclick="nextPage()">
      ¿Estás listo para Glitch?
    </a>
  </div>

  <script>
    const canvas = document.getElementById('matrix');
    const ctx = canvas.getContext('2d');

    canvas.width = window.innerWidth;
    canvas.height = window.innerHeight;

    const letters = '01';
    const fontSize = 14;
    const columns = canvas.width / fontSize;

    const drops = [];
    for (let i = 0; i < columns; i++) {
      drops[i] = 1;
    }

    function draw() {
      ctx.fillStyle = 'rgba(0, 0, 0, 0.05)';
      ctx.fillRect(0, 0, canvas.width, canvas.height);

      ctx.fillStyle = '#00ffcc';
      ctx.font = fontSize + 'px monospace';

      for (let i = 0; i < drops.length; i++) {
        const text = letters.charAt(Math.floor(Math.random() * letters.length));
        ctx.fillText(text, i * fontSize, drops[i] * fontSize);

        if (drops[i] * fontSize > canvas.height && Math.random() > 0.975) {
          drops[i] = 0;
        }

        drops[i]++;
      }
    }

    setInterval(draw, 35);

    window.addEventListener('resize', () => {
      canvas.width = window.innerWidth;
      canvas.height = window.innerHeight;
    });
  
    let pageIndex = 1;

    function nextPage() {
      pageIndex++;
      window.location.href = `pagina${pageIndex}.html`;
    }

  </script>
</body>
</html>
