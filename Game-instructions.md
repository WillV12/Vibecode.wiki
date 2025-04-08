<body>
  <div class="container">
    <h1>🌕 Moon Lander</h1>
    <p class="intro">
      A retro-inspired Moon Lander game built with <span class="highlight">JavaScript</span> and <span class="highlight">p5.js</span>.<br>
      Carefully control your lander, avoid falling asteroids, and touch down safely on flat lunar terrain. <br>
      Perform tricks, dodge close calls, and conserve fuel for extra points!
    </p>

    <h2>🚀 How to Play</h2>
    <ul class="controls">
      <li><span class="key">↑</span> (Up): Fire thrusters <span class="note">(consumes fuel)</span></li>
      <li><span class="key">← / →</span> (Left / Right): Rotate the lander</li>
    </ul>

    <h3>🎯 Objective:</h3>
    <p>Land your spacecraft upright on a <span class="highlight">flat surface</span> with <span class="highlight">low speed</span> to earn points.</p>

    <h3>⚠️ Avoid:</h3>
    <ul class="avoid">
      <li>☄️ <strong>Asteroids:</strong> Colliding with them will destroy your lander.</li>
      <li>🪨 <strong>Steep terrain:</strong> You must land on flat zones.</li>
      <li>💥 <strong>High-speed landings:</strong> Too fast = crash.</li>
      <li>⛽ <strong>Running out of fuel:</strong> No thrust = crash.</li>
    </ul>

    <h3>🏆 Scoring:</h3>
    <ul class="scoring">
      <li>⏱️ Survive longer for passive points.</li>
      <li>💹 Land with more fuel for a <span class="highlight">fuel bonus</span>.</li>
      <li>🔄 Pull off <span class="highlight">full flips</span> in the air for trick points.</li>
      <li>🎯 Get close to asteroids without hitting them for <span class="highlight">near miss bonuses</span>.</li>
    </ul>
  </div>

  <style>
    @import url('https://fonts.googleapis.com/css2?family=Orbitron:wght@400;700&display=swap');

    body {
      background-color: #000;
      color: #0ff;
      font-family: 'Orbitron', sans-serif;
      margin: 0;
      padding: 40px;
    }

    .container {
      max-width: 800px;
      margin: auto;
      background: rgba(0, 0, 0, 0.6);
      border: 2px solid #0ff;
      padding: 32px;
      border-radius: 14px;
      box-shadow: 0 0 20px #0ff;
    }

    h1, h2, h3 {
      text-shadow: 0 0 12px #0ff;
    }

    .intro {
      font-size: 1.1rem;
      margin-bottom: 24px;
      line-height: 1.6;
    }

    ul {
      padding-left: 20px;
      margin-bottom: 20px;
    }

    .controls li, .avoid li, .scoring li {
      margin-bottom: 10px;
    }

    .key {
      display: inline-block;
      background: #0ff;
      color: #000;
      padding: 4px 8px;
      margin-right: 6px;
      border-radius: 6px;
      font-weight: bold;
      box-shadow: 0 0 6px #0ff;
    }

    .highlight {
      color: #ff0;
    }

    .note {
      font-size: 0.9rem;
      color: #aaa;
    }

    strong {
      color: #fff;
    }
  </style>
</body>
