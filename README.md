# Babyy-
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Bebboo ❤️ NNI 😘🧿</title>

<style>
  :root {
    --primary: #ff4d94;
    --secondary: #ff99cc;
    --glass: rgba(255, 255, 255, 0.2);
    --neon: 0 0 15px #ff4d94, 0 0 30px #ff99cc;
  }

  body {
    margin: 0;
    padding: 0;
    font-family: 'Poppins', sans-serif;
    background: #000; /* Deep dark base for the pink to glow */
    background: radial-gradient(circle at top, #33001b 0%, #000000 100%);
    color: white;
    text-align: center;
    overflow-x: hidden;
    min-height: 100vh;
    display: flex;
    flex-direction: column;
    align-items: center;
  }

  /* Romantic Floating Petals Background */
  .petal {
    position: fixed;
    color: #ffb3d9;
    opacity: 0.3;
    pointer-events: none;
    z-index: 1;
    animation: fall 10s linear infinite;
  }

  @keyframes fall {
    0% { transform: translateY(-10vh) rotate(0deg); opacity: 0; }
    10% { opacity: 0.5; }
    90% { opacity: 0.5; }
    100% { transform: translateY(110vh) rotate(360deg); opacity: 0; }
  }

  h1 { 
    margin-top: 30px; 
    font-size: 2.2rem; 
    color: white;
    text-shadow: var(--neon);
    animation: pulseGlow 2s infinite alternate;
  }

  @keyframes pulseGlow { from { opacity: 0.8; } to { opacity: 1; text-shadow: 0 0 25px #ff4d94; } }

  .box {
    background: var(--glass);
    border-radius: 35px;
    padding: 35px;
    margin: 20px;
    width: 88%;
    max-width: 450px;
    backdrop-filter: blur(25px);
    box-shadow: 0 10px 50px rgba(255, 77, 148, 0.2);
    border: 1px solid rgba(255,255,255,0.2);
    z-index: 10;
    animation: slideIn 0.8s ease-out;
  }

  @keyframes slideIn { from { opacity: 0; transform: scale(0.9); } to { opacity: 1; transform: scale(1); } }

  button {
    background: white;
    color: var(--primary);
    border: none;
    padding: 18px 35px;
    border-radius: 50px;
    font-size: 18px;
    font-weight: bold;
    cursor: pointer;
    margin: 10px;
    transition: 0.3s;
    box-shadow: 0 5px 15px rgba(0,0,0,0.3);
  }

  button:hover { transform: translateY(-5px); box-shadow: 0 10px 25px #ff4d94; }

  .hidden { display: none; }
  .option-btn { width: 100%; margin: 15px 0; display: block; text-align: left; padding-left: 25px; }

  /* BIG GLOWING ORBS */
  .orb-container { display: flex; justify-content: center; gap: 35px; margin: 35px 0; }
  .orb {
    width: 140px; height: 140px;
    border-radius: 50%;
    background: radial-gradient(circle at 30% 30%, #fff, #ffb3d9, #ff4d94);
    display: flex; flex-direction: column; align-items: center; justify-content: center;
    font-size: 16px; font-weight: bold; color: var(--primary);
    animation: float3d 6s infinite ease-in-out;
    box-shadow: var(--neon);
    border: 3px solid white;
    transition: 0.5s;
  }
  .orb:hover { transform: scale(1.1) rotate(10deg); cursor: pointer; }
  .orb span { font-size: 35px; }

  /* PROGRESS TRACKER */
  .progress-bar-container { width: 100%; height: 12px; background: rgba(255,255,255,0.1); border-radius: 10px; margin: 20px 0; overflow: hidden; }
  .progress-fill { height: 100%; width: 0%; background: linear-gradient(90deg, #ff99cc, #ff4d94); transition: 0.5s; box-shadow: 0 0 10px #ff4d94; }

  /* SCRATCH CARD */
  .scratch-wrap { position: relative; width: 280px; height: 140px; margin: 20px auto; background: #fff; border-radius: 20px; overflow: hidden; border: 4px solid #ff99cc; }
  .scratch-content { position: absolute; top: 0; left: 0; width: 100%; height: 100%; display: flex; align-items: center; justify-content: center; color: #ff4d94; font-weight: bold; padding: 10px; font-size: 1.1rem; }
  #scratchCanvas { position: absolute; top: 0; left: 0; z-index: 2; touch-action: none; cursor: crosshair; }

  .heart-pop { position: fixed; pointer-events: none; z-index: 100; animation: popUp 1s ease-out forwards; }
  @keyframes popUp { 0% { transform: scale(0); opacity: 1; } 100% { transform: scale(2) translateY(-100px); opacity: 0; } }

  .no-btn { position: relative; transition: 0.1s; }
</style>
</head>
<body>

<div id="petals-container"></div>

<h1>For NNI 😘🧿</h1>

<div id="startBox" class="box">
  <p style="font-size: 1.3rem;">Welcome to Bebboo's Private Love App ❤️<br><span style="font-size: 0.9rem; opacity: 0.8;">Specially created for the queen of my heart 🧿</span></p>
  <div class="orb-container">
    <div class="orb" onclick="burstHearts()"><span>🧔🏻‍♂️</span>Bebboo</div>
    <div class="orb" onclick="burstHearts()"><span>👩🏻‍❤️‍💋‍👨🏻</span>NNI 😘</div>
  </div>
  <button onclick="startApp()">Unlock My Secrets 🔒💖</button>
</div>

<div id="questionBox" class="hidden box">
  <div style="font-size: 0.8rem; margin-bottom: 5px;">Relationship Goal Met: <span id="percent">0%</span></div>
  <div class="progress-bar-container"><div class="progress-fill" id="progressFill"></div></div>
  <h2 id="questionText" style="min-height: 70px; font-size: 1.2rem;"></h2>
  <div id="options"></div>
</div>

<div id="final" class="hidden box">
  <div class="orb" style="width: 160px; height: 160px; margin: 0 auto 20px;"><span>💍🧿</span>MINE</div>
  <h2>Success! You are now stuck with me forever ❤️</h2>
  <p>Scratch to see your lifetime contract: 👇</p>
  <div class="scratch-wrap">
    <div class="scratch-content">
      🎁 UNLIMITED KISSES, HUGS & ZERO FIGHTS! <br> (Contract Valid for 7 Janams) 🧿💍
    </div>
    <canvas id="scratchCanvas" width="280" height="140"></canvas>
  </div>
  <p><b>I love you more than anyone else ever can. 😘</b></p>
  <button onclick="location.reload()">Restart the Love 😘🧿</button>
</div>

<script>
const questions = [
  { text: "Did you know that you are the 'Password' to my heart? 🔑❤️", type: "yesno" },
  { text: "If I ever get lost, will you promise to find me? 🥺🗺️", type: "yesno" },
  { text: "Which habit of NNI does Bebboo love the most? 🤔", type: "mcq", options: ["The way you talk 🗣️", "Your cute anger 😡🤏", "Your beautiful smile 😊", "Everything about you! 😍"], real: "I choose 'Everything'! Even your anger is cute to me! 🧿😘" },
  { text: "Are you ready to grow old, travel, and eat pasta with me forever? 🍝👵🏻👴🏻", type: "yesno" },
  { text: "What is Bebboo's favorite destination? ✈️", type: "mcq", options: ["Paris 🗼", "London 🎡", "Maldives 🏝️", "Wherever NNI is sitting 🛋️"], real: "My destination is not a place, it's YOU! ❤️" },
  { text: "Do you know that no one in this world is as lucky as me? Because I have you! 🍀💖", type: "yesno" },
  { text: "Can you promise to always stay my 'Safe Place'? 🏰🧿", type: "yesno" },
  { text: "Will you be the mother of my future kids? 👶🏻❤️🍼", type: "yesno" },
  { text: "Do you believe that we are protected from every evil eye? 🧿🙏", type: "yesno" },
  { text: "Final: Will you marry me in every janam we take? 💍💍💍", type: "yesno" }
];

let index = 0;
let noScale = 1;

function startApp() {
  document.getElementById("startBox").classList.add("hidden");
  document.getElementById("questionBox").classList.remove("hidden");
  showQuestion();
  createPetals();
}

function showQuestion() {
  const q = questions[index];
  document.getElementById("questionText").innerText = q.text;
  const opt = document.getElementById("options");
  opt.innerHTML = "";
  
  const perc = Math.floor((index / questions.length) * 100);
  document.getElementById("progressFill").style.width = perc + "%";
  document.getElementById("percent").innerText = perc + "%";

  if (q.type === "yesno") {
    opt.innerHTML = `
      <button onclick="next()">YES! 😭❤️</button>
      <button id="noBtn" class="no-btn" onmouseover="moveNo()" onclick="moveNo()" ontouchstart="moveNo()">NO 🙄</button>
    `;
  } else {
    q.options.forEach(o => {
      const b = document.createElement("button");
      b.className = "option-btn";
      b.innerText = o;
      b.onclick = () => reveal(q.real);
      opt.appendChild(b);
    });
  }
}

function moveNo() {
  const btn = document.getElementById("noBtn");
  const x = Math.random() * 240 - 120;
  const y = Math.random() * 160 - 80;
  noScale = Math.max(0.2, noScale - 0.1); 
  btn.style.transform = `translate(${x}px, ${y}px) scale(${noScale})`;
}

function reveal(txt) {
  document.getElementById("options").innerHTML = `<p style="margin:20px 0; font-weight:bold;">${txt}</p><button onclick="next()">Next Level of Love ❤️</button>`;
}

function next() {
  index++;
  if (index < questions.length) { showQuestion(); burstHearts(); } 
  else { 
    document.getElementById("questionBox").classList.add("hidden");
    document.getElementById("final").classList.remove("hidden");
    initScratch();
  }
}

function initScratch() {
  const canvas = document.getElementById("scratchCanvas");
  const ctx = canvas.getContext("2d");
  ctx.fillStyle = "#C0C0C0"; // Silver scratch layer
  ctx.fillRect(0, 0, canvas.width, canvas.height);
  ctx.fillStyle = "#ff4d94";
  ctx.font = "bold 18px Arial";
  ctx.fillText("SCRATCH WITH LOVE 😘", 40, 75);

  let isDrawing = false;
  const scratch = (e) => {
    if (!isDrawing) return;
    const rect = canvas.getBoundingClientRect();
    const x = (e.clientX || e.touches[0].clientX) - rect.left;
    const y = (e.clientY || e.touches[0].clientY) - rect.top;
    ctx.globalCompositeOperation = 'destination-out';
    ctx.beginPath(); ctx.arc(x, y, 20, 0, Math.PI * 2); ctx.fill();
  };
  canvas.addEventListener("mousedown", () => isDrawing = true);
  canvas.addEventListener("mouseup", () => isDrawing = false);
  canvas.addEventListener("mousemove", scratch);
  canvas.addEventListener("touchstart", () => isDrawing = true);
  canvas.addEventListener("touchend", () => isDrawing = false);
  canvas.addEventListener("touchmove", scratch);
}

function createPetals() {
  const container = document.getElementById("petals-container");
  for(let i=0; i<20; i++) {
    const p = document.createElement("div");
    p.className = "petal";
    p.innerHTML = "🌸";
    p.style.left = Math.random() * 100 + "vw";
    p.style.animationDelay = Math.random() * 5 + "s";
    container.appendChild(p);
  }
}

function burstHearts() {
  for(let i=0; i<10; i++) {
    const h = document.createElement("div");
    h.className = "heart-pop";
    h.innerHTML = ["❤️","🧿","😘","💍"][Math.floor(Math.random()*4)];
    h.style.left = Math.random() * 100 + "vw";
    h.style.top = Math.random() * 100 + "vh";
    document.body.appendChild(h);
    setTimeout(() => h.remove(), 1000);
  }
}
</script>
</body>
</html>
