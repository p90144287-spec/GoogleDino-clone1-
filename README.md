<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Dino Game</title>
  <style>
    body {
      display: flex;
      flex-direction: column;
      align-items: center;
      justify-content: flex-start;
      font-family: sans-serif;
      background-color: #f0f0f0;
      margin: 0;
      padding: 0;
      height: 100vh;
    }

    h1 {
      margin: 10px 0;
    }

    canvas {
      border: 2px solid #333;
      background-color: #fff;
      display: block;
    }

    #score {
      font-size: 20px;
      margin-top: 10px;
    }
  </style>
</head>
<body>
  <h1>Dino Game</h1>
  <canvas id="gameCanvas"></canvas>
  <p id="score">Score: 0</p>

  <script>
    const canvas = document.getElementById('gameCanvas');
    const ctx = canvas.getContext('2d');

    // Set canvas size
    canvas.width = window.innerWidth - 20;
    canvas.height = 200;

    // Dino properties
    let dino = {
      x: 50,
      y: 150,
      width: 40,
      height: 40,
      dy: 0
    };

    let gravity = 0.8;
    let jumpPower = -12;

    // Obstacles
    let obstacles = [];
    let obstacleSpeed = 6;
    let spawnTimer = 0;

    // Score
    let score = 0;

    // Jump function
    function jump() {
      if (dino.y === 150) dino.dy = jumpPower;
    }

    // Listen for keyboard / touch
    window.addEventListener('keydown', e => { if (e.code === 'Space') jump(); });
    window.addEventListener('touchstart', jump);

    // Game loop
    function gameLoop() {
      ctx.clearRect(0, 0, canvas.width, canvas.height);

      // Dino physics
      dino.dy += gravity;
      dino.y += dino.dy;
      if (dino.y > 150) dino.y = 150, dino.dy = 0;

      // Draw Dino
      ctx.fillStyle = 'green';
      ctx.fillRect(dino.x, dino.y, dino.width, dino.height);

      // Spawn obstacles
      spawnTimer++;
      if (spawnTimer > 90) {
        obstacles.push({ x: canvas.width, y: 150, width: 20, height: 40 });
        spawnTimer = 0;
      }

      // Move & draw obstacles
      for (let i = 0; i < obstacles.length; i++) {
        let obs = obstacles[i];
        obs.x -= obstacleSpeed;
        ctx.fillStyle = 'red';
        ctx.fillRect(obs.x, obs.y, obs.width, obs.height);

        // Collision detection
        if (dino.x < obs.x + obs.width &&
            dino.x + dino.width > obs.x &&
            dino.y < obs.y + obs.height &&
            dino.y + dino.height > obs.y) {
          alert('Game Over! Score: ' + score);
          score = 0;
          obstacles = [];
        }

        // Increase score
        if (!obs.passed && obs.x + obs.width < dino.x) {
          score++;
          obs.passed = true;
        }
      }

      // Update score display
      document.getElementById('score').innerText = "Score: " + score;

      requestAnimationFrame(gameLoop);
    }

    gameLoop();
  </script>
</body>
</html>
