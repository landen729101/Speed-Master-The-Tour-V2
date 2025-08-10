<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8" />
<meta name="viewport" content="width=device-width, initial-scale=1, user-scalable=no" />
<title>Speed Master Legends 3D-Style</title>
<style>
  @import url('https://fonts.googleapis.com/css2?family=Orbitron:wght@700&display=swap');
  html, body {
    margin: 0; padding: 0; height: 100%;
    background: #111;
    font-family: 'Orbitron', monospace, monospace;
    color: #0f0;
    overflow: hidden;
    user-select: none;
    -webkit-tap-highlight-color: transparent;
  }
  #container {
    max-width: 400px;
    height: 90vh;
    margin: 10px auto;
    position: relative;
    border-radius: 20px;
    box-shadow: 0 0 30px #0f0;
    background: #111;
    display: flex;
    flex-direction: column;
    align-items: center;
  }
  canvas {
    border-radius: 16px;
    background: #222;
    width: 100%;
    height: 70vh;
    touch-action: none;
  }
  #startOverlay, #gameOverOverlay {
    position: absolute;
    inset: 0;
    background: rgba(0,0,0,0.95);
    display: flex;
    flex-direction: column;
    align-items: center;
    justify-content: center;
    border-radius: 20px;
    padding: 20px;
    z-index: 10;
    user-select: none;
  }
  #startOverlay.hidden, #gameOverOverlay.hidden {
    display: none;
  }
  #startOverlay h1, #gameOverOverlay h1 {
    font-size: 3rem;
    margin-bottom: 15px;
    text-shadow: 0 0 8px #0f0;
  }
  label, select {
    font-size: 1.2rem;
    margin-top: 8px;
    color: #0f0;
  }
  input[type=text] {
    margin-top: 10px;
    font-size: 1.2rem;
    padding: 10px;
    width: 70%;
    border-radius: 12px;
    border: 2px solid #0f0;
    background: #111;
    color: #0f0;
    text-align: center;
    font-weight: 700;
    user-select: text;
  }
  button {
    margin-top: 20px;
    padding: 15px 30px;
    font-size: 1.4rem;
    font-weight: 700;
    border-radius: 20px;
    border: none;
    background: #0a0;
    color: #eee;
    box-shadow: 0 0 20px #0f0;
    cursor: pointer;
    user-select: none;
    transition: background-color 0.3s ease;
  }
  button:hover {
    background: #0f0;
    color: #000;
  }
  #scoreDisplay {
    margin-top: 8px;
    font-size: 1.7rem;
    font-weight: 700;
    letter-spacing: 2px;
    user-select: none;
    text-shadow: 0 0 6px #0f0;
  }
  #leaderboardList {
    margin-top: 15px;
    max-height: 140px;
    width: 80%;
    overflow-y: auto;
    border: 2px solid #0f0;
    border-radius: 14px;
    background: #111;
    padding: 12px;
    font-weight: 700;
    font-size: 1.1rem;
    user-select: none;
    color: #0f0;
  }
  #leaderboardList li {
    margin-bottom: 6px;
  }
  #backgroundSelector {
    margin-top: 15px;
    font-size: 1.1rem;
    padding: 8px;
    border-radius: 12px;
    background: #111;
    color: #0f0;
    border: 2px solid #0f0;
    user-select: none;
    font-weight: 700;
  }
</style>
</head>
<body>
<div id="container">
  <canvas id="gameCanvas" width="360" height="600"></canvas>

  <div id="startOverlay">
    <h1>Speed Master</h1>
    <label for="playerName">Enter Your Name</label>
    <input id="playerName" type="text" maxlength="12" placeholder="Your Name" autocomplete="off" autocorrect="off" autocapitalize="words" spellcheck="false" />
    
    <label for="backgroundSelector">Choose Background</label>
    <select id="backgroundSelector">
      <option value="city">City</option>
      <option value="desert">Desert</option>
      <option value="island">Island</option>
    </select>

    <button id="startBtn">Start Race</button>

    <h2>Leaderboard</h2>
    <ol id="leaderboardList"></ol>
  </div>

  <div id="scoreDisplay" style="display:none;">Score: 0</div>

  <div id="gameOverOverlay" class="hidden">
    <h1>Game Over</h1>
    <p id="finalScore"></p>
    <button id="restartBtn">Play Again</button>
    <h2>Leaderboard</h2>
    <ol id="gameOverLeaderboard"></ol>
  </div>
</div>

<script>
(() => {
  const canvas = document.getElementById('gameCanvas');
  const ctx = canvas.getContext('2d');
  const startOverlay = document.getElementById('startOverlay');
  const gameOverOverlay = document.getElementById('gameOverOverlay');
  const startBtn = document.getElementById('startBtn');
  const restartBtn = document.getElementById('restartBtn');
  const playerNameInput = document.getElementById('playerName');
  const leaderboardList = document.getElementById('leaderboardList');
  const gameOverLeaderboard = document.getElementById('gameOverLeaderboard');
  const scoreDisplay = document.getElementById('scoreDisplay');
  const finalScore = document.getElementById('finalScore');
  const backgroundSelector = document.getElementById('backgroundSelector');

  const WIDTH = canvas.width;
  const HEIGHT = canvas.height;

  const laneCount = 3;
  const roadWidth = WIDTH * 0.7;
  const laneWidth = roadWidth / laneCount;
  const roadLeft = (WIDTH - roadWidth) / 2;

  let playerName = '';
  let backgroundType = 'city';
  let score = 0;
  let speed = 6;
  let maxSpeed = 14;
  let traffic = [];
  let spawnTimer = 0;
  let spawnInterval = 90; // frames
  let playerLane = 1; // 0 left, 1 center, 2 right
  let targetLane = 1;
  let carX = 0;
  let carY = HEIGHT - 130;
  let carWidth = 60;
  let carHeight = 120;
  let gameRunning = false;
  let explosion = null;
  let explosionParticles = [];
  let crashSound = null;
  let bgMusic = null;

  // Unlockable cars (colors + style intensity)
  const carUnlocks = [
    {score: 0, color:'#2ecc71', name:'Basic Green'},
    {score: 10, color:'#3498db', name:'Cool Blue'},
    {score: 25, color:'#e74c3c', name:'Sporty Red'},
    {score: 50, color:'#f1c40f', name:'Flashy Yellow'},
    {score: 75, color:'#9b59b6', name:'Royal Purple'},
    {score: 150, color:'#e67e22', name:'Bright Orange'},
    {score: 300, color:'#1abc9c', name:'Aqua Turbo'},
    {score: 500, color:'#34495e', name:'Steel Gray'},
    {score: 1000, color:'#ffffff', name:'Ultimate White'},
  ];

  // Sounds
  function loadSounds(){
    crashSound = new Audio('https://cdn.pixabay.com/download/audio/2022/03/23/audio_75bb4940e7.mp3?filename=explosion-2-6590.mp3');
    crashSound.volume = 0.4;

    bgMusic = new Audio('https://cdn.pixabay.com/download/audio/2022/03/29/audio_ebff882d41.mp3?filename=retro-game-loop-10870.mp3');
    bgMusic.loop = true;
    bgMusic.volume = 0.3;
  }

  // Utility: darken or lighten hex color
  function shadeColor(color, percent) {
    let f=parseInt(color.slice(1),16),t=percent<0?0:255,p=percent<0?percent*-1:percent;
    let R=f>>16,G=f>>8&0x00FF,B=f&0x0000FF;
    return "#" + (0x1000000 + (Math.round((t-R)*p)+R)*0x10000 + (Math.round((t-G)*p)+G)*0x100 + (Math.round((t-B)*p)+B)).toString(16).slice(1);
  }

  // Draw road with perspective lines (vanishing point)
  function drawRoad() {
    ctx.clearRect(0, 0, WIDTH, HEIGHT);

    // Draw sky + background color based on backgroundType
    if(backgroundType==='city'){
      ctx.fillStyle = '#233'; // dark blueish
      ctx.fillRect(0,0,WIDTH,HEIGHT);
      // Draw city skyline silhouette (simple rectangles)
      ctx.fillStyle = '#0a0';
      for(let i=0; i<10; i++){
        const x = i * (WIDTH/10);
        const h = 60 + (i%3)*20;
        ctx.fillRect(x, HEIGHT-300 - h, WIDTH/15, h);
      }
    } else if(backgroundType==='desert'){
      const gradient = ctx.createLinearGradient(0,0,0,HEIGHT);
      gradient.addColorStop(0, '#edc9af');
      gradient.addColorStop(1, '#f7e8a4');
      ctx.fillStyle = gradient;
      ctx.fillRect(0,0,WIDTH,HEIGHT);

      // Draw some cacti simple
      ctx.fillStyle = '#086608';
      for(let i=0; i<5; i++){
        let x = 30 + i*70;
        let y = HEIGHT - 150;
        ctx.fillRect(x, y, 10, 50);
        ctx.fillRect(x-10, y+10, 10, 15);
        ctx.fillRect(x+10, y+10, 10, 15);
      }
    } else if(backgroundType==='island'){
      // ocean and beach
      let ocean = ctx.createLinearGradient(0,0,0,HEIGHT);
      ocean.addColorStop(0, '#4db8ff');
      ocean.addColorStop(1, '#003366');
      ctx.fillStyle = ocean;
      ctx.fillRect(0,0,WIDTH,HEIGHT);

      // sand bottom
      ctx.fillStyle = '#f4e6c9';
      ctx.fillRect(0, HEIGHT-100, WIDTH, 100);

      // palm tree trunks
      ctx.fillStyle = '#5a2d0c';
      for(let i=0; i<4; i++){
        let x = 40 + i*80;
        ctx.fillRect(x, HEIGHT-150, 10, 50);
      }
      // palm fronds (simplified)
      ctx.fillStyle = '#2c7c12';
      for(let i=0; i<4; i++){
        let x = 35 + i*80;
        ctx.beginPath();
        ctx.ellipse(x, HEIGHT-160, 30, 15, Math.PI/4, 0, Math.PI*2);
        ctx.fill();
      }
    }

    // Draw road base trapezoid
    ctx.fillStyle = '#222';
    ctx.beginPath();
    ctx.moveTo(roadLeft, HEIGHT);
    ctx.lineTo(WIDTH-roadLeft, HEIGHT);
    ctx.lineTo(WIDTH*0.6, 0);
    ctx.lineTo(WIDTH*0.4, 0);
    ctx.closePath();
    ctx.fill();

    // Draw lane lines perspective
    ctx.strokeStyle = '#0f0';
    ctx.lineWidth = 4;
    for(let lane=1; lane<laneCount; lane++){
      ctx.beginPath();
      const x1 = roadLeft + lane*laneWidth;
      const x2 = WIDTH*0.4 + lane*laneWidth*(WIDTH*0.2/roadWidth);
      ctx.moveTo(x1, HEIGHT);
      ctx.lineTo(x2, 0);
      ctx.stroke();
    }
  }

  // Convert lane and Y-position into screen coords with perspective scaling
  function projectPos(lane, yPos) {
    // yPos from bottom up (0 bottom, negative above)
    // Calculate scale based on distance from bottom
    const distFactor = 1 - yPos / HEIGHT;
    const scale = 0.5 + 0.5 * distFactor; // scale from 0.5 (far) to 1 (near)

    // X base at bottom lane center
    const laneCenterBottom = roadLeft + laneWidth/2 + lane*laneWidth;
    // Shift X for perspective — lanes appear to converge at top
    const laneCenterTop = WIDTH*0.4 + lane*laneWidth*(WIDTH*0.2/roadWidth);

    // Interpolate X by distance factor
    const x = laneCenterBottom * distFactor + laneCenterTop * (1-distFactor);

    // Y is linear from bottom - yPos
    const y = HEIGHT - yPos;

    return {x, y, scale};
  }

  // Draw a car at lane, yPos (distance from bottom)
  function drawCar(lane, yPos, color, width=carWidth, height=carHeight) {
    const pos = projectPos(lane, yPos);
    const w = width * pos.scale;
    const h = height * pos.scale;
    const x = pos.x - w/2;
    const y = pos.y - h;

    // Car body with gradient shading
    let grad = ctx.createLinearGradient(x, y, x, y + h);
    grad.addColorStop(0, shadeColor(color, -20));
    grad.addColorStop(0.5, color);
    grad.addColorStop(1, shadeColor(color, -50));
    ctx.fillStyle = grad;

    // Body shape (rounded rect)
    const radius = 10 * pos.scale;
    ctx.beginPath();
    ctx.moveTo(x + radius, y);
    ctx.lineTo(x + w - radius, y);
    ctx.quadraticCurveTo(x + w, y, x + w, y + radius);
    ctx.lineTo(x + w, y + h - radius);
    ctx.quadraticCurveTo(x + w, y + h, x + w - radius, y + h);
    ctx.lineTo(x + radius, y + h);
    ctx.quadraticCurveTo(x, y + h, x, y + h - radius);
    ctx.lineTo(x, y + radius);
    ctx.quadraticCurveTo(x, y, x + radius, y);
    ctx.closePath();
    ctx.fill();

    // Outline
    ctx.lineWidth = 1.5 * pos.scale;
    ctx.strokeStyle = shadeColor(color, -70);
    ctx.stroke();

    // Windows (semi-transparent)
    ctx.fillStyle = `rgba(255,255,255,${0.25 * pos.scale})`;
    ctx.beginPath();
    ctx.moveTo(x + w*0.2, y + h*0.3);
    ctx.lineTo(x + w*0.8, y + h*0.3);
    ctx.lineTo(x + w*0.7, y + h*0.65);
    ctx.lineTo(x + w*0.3, y + h*0.65);
    ctx.closePath();
    ctx.fill();

    // Wheels - ellipse shapes
    ctx.fillStyle = '#222';
    ctx.beginPath();
    ctx.ellipse(x + w*0.25, y + h*0.9, w*0.12, h*0.15, 0, 0, Math.PI*2);
    ctx.ellipse(x + w*0.75, y + h*0.9, w*0.12, h*0.15, 0, 0, Math.PI*2);
    ctx.fill();

    // Wheel highlights
    ctx.fillStyle = '#555';
    ctx.beginPath();
    ctx.ellipse(x + w*0.25, y + h*0.9, w
