
<!DOCTYPE html>
<html lang="id">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Android System Failure</title>

<style>
* {
  box-sizing: border-box;
}

body {
  margin: 0;
  background: black;
  color: red;
  font-family: monospace;
  overflow: hidden;
}

canvas {
  position: fixed;
  inset: 0;
  width: 100%;
  height: 100%;
  z-index: 0;
}

h1 {
  position: fixed;
  top: 15px;
  width: 100%;
  text-align: center;
  color: red;
  text-shadow: 0 0 15px red;
  z-index: 2;
  font-size: 24px;
}

button {
  position: fixed;
  left: 50%;
  transform: translateX(-50%);
  z-index: 1;
  background: black;
  color: red;
  border: 2px solid red;
  padding: 12px 20px;
  font-weight: bold;
  font-family: monospace;
  box-shadow: 0 0 12px red;
}

#resetButton { top: 43%; }
#downloadButton { top: 53%; }

#errorArea, #helmiArea {
  position: fixed;
  inset: 0;
  pointer-events: none;
  z-index: 3;
}

.error, .helmi {
  position: absolute;
  font-weight: bold;
  white-space: nowrap;
}

.error {
  color: red;
  font-size: 13px;
  text-shadow: 0 0 8px red;
  pointer-events: auto;
  cursor: pointer;
}

.helmi {
  color: lime;
  font-size: 17px;
  text-shadow: 0 0 12px lime;
}

#helmiTitle {
  display: none;
  position: fixed;
  top: 40%;
  width: 100%;
  text-align: center;
  font-size: 45px;
  color: lime;
  text-shadow: 0 0 20px lime;
  z-index: 5;
}

#bigHelmi {
  display: none;
  position: fixed;
  top: 50%;
  left: 50%;
  transform: translate(-50%, -50%);
  font-size: clamp(55px, 16vw, 100px);
  color: lime;
  text-shadow: 0 0 25px lime;
  z-index: 6;
  white-space: nowrap;
}

#bigHelmi.show { display: block; }

#skull {
  display: none;
  position: fixed;
  z-index: 7;
  color: red;
  font-size: 12px;
  line-height: 1;
  text-shadow: 0 0 8px red;
  white-space: pre;
  pointer-events: none;
}

#finalError {
  display: none;
  position: fixed;
  z-index: 8;
  color: red;
  font-size: clamp(35px, 10vw, 75px);
  font-weight: bold;
  white-space: nowrap;
  text-shadow: 0 0 20px red;
  pointer-events: none;
}

/* ANDROID CRASH SIMULATION */

#androidCrash {
  display: none;
  position: fixed;
  inset: 0;
  background: black;
  color: white;
  z-index: 20;
  align-items: center;
  justify-content: center;
  flex-direction: column;
  text-align: center;
  padding: 20px;
}

#androidCrash.active {
  display: flex;
}

#androidCrash h2 {
  color: #ff3333;
  font-size: 25px;
  text-shadow: 0 0 15px red;
}

#androidCrash .robot {
  font-size: 65px;
  margin: 15px;
  filter: grayscale(1);
}

#crashMessage {
  color: #aaa;
  font-size: 13px;
  line-height: 1.7;
}

#countdown {
  color: #ff3333;
  font-size: 45px;
  margin-top: 20px;
}

#restartScreen {
  display: none;
  position: fixed;
  inset: 0;
  background: black;
  z-index: 25;
  color: white;
  align-items: center;
  justify-content: center;
  flex-direction: column;
}

#restartScreen.active {
  display: flex;
}

#restartScreen h2 {
  color: #00aaff;
  letter-spacing: 3px;
}

.loader {
  width: 55px;
  height: 55px;
  border: 4px solid #333;
  border-top: 4px solid #00aaff;
  border-radius: 50%;
  animation: spin 1s linear infinite;
  margin: 20px;
}

@keyframes spin {
  to { transform: rotate(360deg); }
}

body.crashFlash {
  animation: crashFlash 0.25s infinite;
}

@keyframes crashFlash {
  0%, 100% { background: black; }
  50% { background: #350000; }
}

#restartButton {
  position: static;
  transform: none;
  z-index: auto;
  margin-top: 20px;
  border-color: #00aaff;
  color: #00aaff;
  box-shadow: 0 0 12px #00aaff;
}
</style>
</head>

<body>

<canvas id="matrix"></canvas>

<h1>⚠ SYSTEM INFECTED ⚠</h1>

<button id="resetButton">RESET SYSTEM</button>
<button id="downloadButton">DOWNLOAD DATA ANDA</button>

<div id="errorArea"></div>
<div id="helmiArea"></div>
<div id="helmiTitle"></div>
<div id="bigHelmi">HELMI</div>
<div id="skull"><pre id="skullText"></pre></div>
<div id="finalError">ERROR 404</div>

<!-- ANDROID CRASH -->
<div id="androidCrash">
  <div class="robot">☠</div>
  <h2>ANDROID SYSTEM FAILURE</h2>
  <div id="crashMessage">
    SYSTEM ERROR DETECTED<br>
    ANDROID INTERFACE NOT RESPONDING<br>
    SIMULATING SYSTEM CRASH...<br>
    <br>
    PLEASE WAIT
  </div>
  <div id="countdown">5</div>
</div>

<!-- RESTART -->
<div id="restartScreen">
  <h2>ANDROID</h2>
  <div class="loader"></div>
  <p id="restartText">RESTARTING SYSTEM...</p>
  <button id="restartButton">KEMBALI KE SIMULASI</button>
</div>

<script>
// MATRIX

const canvas = document.getElementById("matrix");
const ctx = canvas.getContext("2d");
const fontSize = 14;
let columns, drops;

function resizeMatrix() {
  canvas.width = window.innerWidth;
  canvas.height = window.innerHeight;
  columns = Math.floor(canvas.width / fontSize);
  drops = Array(columns).fill(1);
}

resizeMatrix();
window.addEventListener("resize", resizeMatrix);

setInterval(() => {
  ctx.fillStyle = "rgba(0,0,0,0.08)";
  ctx.fillRect(0, 0, canvas.width, canvas.height);
  ctx.fillStyle = "#00ff41";
  ctx.font = fontSize + "px monospace";

  for (let i = 0; i < drops.length; i++) {
    ctx.fillText(Math.random() > 0.5 ? "1" : "0",
      i * fontSize, drops[i] * fontSize);

    if (drops[i] * fontSize > canvas.height &&
        Math.random() > 0.975) {
      drops[i] = 0;
    }
    drops[i]++;
  }
}, 45);


// SOUND

let audioContext = null;
let soundEnabled = false;

function enableSound() {
  if (!audioContext) {
    const AudioContextClass =
      window.AudioContext || window.webkitAudioContext;

    if (!AudioContextClass) return Promise.resolve();

    audioContext = new AudioContextClass();
  }

  soundEnabled = true;

  if (audioContext.state === "suspended") {
    return audioContext.resume();
  }

  return Promise.resolve();
}

function beep(frequency = 500, duration = 0.12, volume = 0.08) {
  if (!soundEnabled || !audioContext ||
      audioContext.state !== "running") return;

  const oscillator = audioContext.createOscillator();
  const gain = audioContext.createGain();

  oscillator.type = "square";
  oscillator.frequency.value = frequency;
  gain.gain.setValueAtTime(volume, audioContext.currentTime);
  gain.gain.exponentialRampToValueAtTime(
    0.001, audioContext.currentTime + duration
  );

  oscillator.connect(gain);
  gain.connect(audioContext.destination);
  oscillator.start();
  oscillator.stop(audioContext.currentTime + duration);
}

function errorSound() { beep(850, 0.12); }
function helmiSound() { beep(350, 0.4, 0.1); }
function skullSound() { beep(220, 0.25, 0.08); }

function scaryHelmiSound() {
  beep(180, 0.8, 0.12);
  setTimeout(() => beep(120, 0.8, 0.12), 500);
}

function finalAlarm() {
  beep(950, 0.2, 0.1);
  setTimeout(() => beep(650, 0.2, 0.1), 250);
}


// ERROR 404

const errorArea = document.getElementById("errorArea");
let errorCount = 0;
const maxErrors = 200;
let helmiStarted = false;

function createError(x, y) {
  if (errorCount >= maxErrors) {
    startHelmiSequence();
    return;
  }

  const error = document.createElement("div");
  error.className = "error";
  error.textContent = "ERROR 404";

  error.dataset.x = x;
  error.dataset.y = y;
  error.dataset.vx = (Math.random() * 3 + 1) *
    (Math.random() > 0.5 ? 1 : -1);
  error.dataset.vy = (Math.random() * 3 + 1) *
    (Math.random() > 0.5 ? 1 : -1);

  error.style.left = x + "px";
  error.style.top = y + "px";

  error.onclick = () => {
    enableSound().then(errorSound).catch(() => {});
    multiplyError();
  };

  errorArea.appendChild(error);
  errorCount++;

  if (errorCount >= maxErrors) startHelmiSequence();
}

function multiplyError() {
  for (let i = 0; i < 3; i++) {
    if (errorCount >= maxErrors) break;

    createError(
      Math.random() * Math.max(1, innerWidth - 90),
      Math.random() * Math.max(1, innerHeight - 30)
    );
  }
}

for (let i = 0; i < 8; i++) {
  createError(
    Math.random() * Math.max(1, innerWidth - 90),
    Math.random() * Math.max(1, innerHeight - 30)
  );
}

function moveErrors() {
  document.querySelectorAll(".error").forEach(error => {
    let x = Number(error.dataset.x);
    let y = Number(error.dataset.y);
    let vx = Number(error.dataset.vx);
    let vy = Number(error.dataset.vy);

    x += vx;
    y += vy;

    const maxX = innerWidth - error.offsetWidth;
    const maxY = innerHeight - error.offsetHeight;

    if (x <= 0 || x >= maxX) vx *= -1;
    if (y <= 0 || y >= maxY) vy *= -1;

    x = Math.max(0, Math.min(x, maxX));
    y = Math.max(0, Math.min(y, maxY));

    Object.assign(error.dataset, {
      x, y, vx, vy
    });

    error.style.left = x + "px";
    error.style.top = y + "px";
  });
}

setInterval(moveErrors, 30);


// BUTTONS

document.getElementById("resetButton").onclick = () => {
  for (let i = 0; i < 10; i++) {
    createError(
      Math.random() * Math.max(1, innerWidth - 90),
      Math.random() * Math.max(1, innerHeight - 30)
    );
  }
};

document.getElementById("downloadButton").onclick = () => {
  enableSound().catch(() => {});
  startSkull();
};


// HELMI

function startHelmiSequence() {
  if (helmiStarted) return;
  helmiStarted = true;

  const title = document.getElementById("helmiTitle");
  title.style.display = "block";

  const word = "HELMI";
  let index = 0;

  const typing = setInterval(() => {
    title.textContent += word[index];
    helmiSound();
    index++;

    if (index >= word.length) {
      clearInterval(typing);

      setTimeout(() => {
        title.style.display = "none";
        spreadHelmi();
      }, 1000);
    }
  }, 1000);
}

function spreadHelmi() {
  const area = document.getElementById("helmiArea");
  let count = 0;

  const spreading = setInterval(() => {
    const helmi = document.createElement("div");
    helmi.className = "helmi";
    helmi.textContent = "HELMI";
    helmi.style.left =
      Math.random() * Math.max(1, innerWidth - 70) + "px";
    helmi.style.top =
      Math.random() * Math.max(1, innerHeight - 30) + "px";

    area.appendChild(helmi);
    count++;

    if (count >= 50) {
      clearInterval(spreading);
      showBigHelmi();
    }
  }, 500);
}

function showBigHelmi() {
  document.getElementById("bigHelmi").classList.add("show");
  scaryHelmiSound();
  setTimeout(startFinalSequence, 3000);
}


// BINARY SKULL

const skullPattern = [
"          #######          ",
"       ###########         ",
"     ###############       ",
"    #################      ",
"   ####   #####   ####     ",
"   ###     ###     ###     ",
"   ###     ###     ###     ",
"   ###################     ",
"   ###################     ",
"    #################      ",
"      #############        ",
"       ###########         ",
"         #######           ",
"       ###  ###  ###        ",
"      ###   ###   ###       ",
"     ###    ###    ###      "
];

let skullX = 30, skullY = 100;
let skullVX = 3, skullVY = 2;
let skullRunning = false;

function makeBinarySkull() {
  const result = skullPattern.map(row =>
    row.split("").map(char =>
      char === "#" ? (Math.random() > 0.5 ? "1" : "0") : " "
    ).join("")
  );

  document.getElementById("skullText").textContent =
    result.join("\n");
}

function startSkull() {
  if (skullRunning) return;

  skullRunning = true;
  document.getElementById("skull").style.display = "block";

  makeBinarySkull();
  setInterval(makeBinarySkull, 150);
  moveSkull();
}

function moveSkull() {
  if (!skullRunning) return;

  const skull = document.getElementById("skull");

  skullX += skullVX;
  skullY += skullVY;

  const maxX = innerWidth - skull.offsetWidth;
  const maxY = innerHeight - skull.offsetHeight;

  if (skullX <= 0 || skullX >= maxX) {
    skullVX *= -1;
    skullSound();
  }

  if (skullY <= 0 || skullY >= maxY) {
    skullVY *= -1;
    skullSound();
  }

  skullX = Math.max(0, Math.min(skullX, maxX));
  skullY = Math.max(0, Math.min(skullY, maxY));

  skull.style.left = skullX + "px";
  skull.style.top = skullY + "px";

  requestAnimationFrame(moveSkull);
}


// FINAL ERROR

let finalX = 20, finalY = 20;
let finalVX = 4, finalVY = 3;
let finalRunning = false;

function startFinalSequence() {
  startSkull();
  setTimeout(showFinalError, 4000);
}

function showFinalError() {
  document.getElementById("finalError").style.display = "block";

  if (!finalRunning) {
    finalRunning = true;
    moveFinalError();
  }
}

function moveFinalError() {
  if (!finalRunning) return;

  const element = document.getElementById("finalError");

  finalX += finalVX;
  finalY += finalVY;

  const maxX = innerWidth - element.offsetWidth;
  const maxY = innerHeight - element.offsetHeight;

  if (finalX <= 0 || finalX >= maxX) {
    finalVX *= -1;
    finalAlarm();
  }

  if (finalY <= 0 || finalY >= maxY) {
    finalVY *= -1;
    finalAlarm();
  }

  finalX = Math.max(0, Math.min(finalX, maxX));
  finalY = Math.max(0, Math.min(finalY, maxY));

  element.style.left = finalX + "px";
  element.style.top = finalY + "px";

  requestAnimationFrame(moveFinalError);
}


// ANDROID CRASH SIMULATION

let crashStarted = false;

function startAndroidCrash() {
  if (crashStarted) return;
  crashStarted = true;

  document.body.classList.add("crashFlash");

  const crash = document.getElementById("androidCrash");
  crash.classList.add("active");

  let seconds = 5;
  document.getElementById("countdown").textContent = seconds;

  const timer = setInterval(() => {
    seconds--;
    document.getElementById("countdown").textContent = seconds;

    beep(300 + seconds * 80, 0.12, 0.06);

    if (seconds <= 0) {
      clearInterval(timer);
      document.body.classList.remove("crashFlash");
      crash.classList.remove("active");
      showRestartScreen();
    }
  }, 1000);
}

function showRestartScreen() {
  const screen = document.getElementById("restartScreen");
  screen.classList.add("active");

  document.getElementById("restartText").textContent =
    "RESTARTING SYSTEM...";

  setTimeout(() => {
    document.getElementById("restartText").textContent =
      "ANDROID DI RESET";
  }, 3000);
}

document.getElementById("restartButton").onclick = () => {
  document.getElementById("restartScreen").classList.remove("active");
  document.getElementById("androidCrash").classList.remove("active");
  document.body.classList.remove("crashFlash");
  crashStarted = false;
};


// Mulai efek Android setelah ERROR raksasa muncul
function showFinalError() {
  const element = document.getElementById("finalError");
  element.style.display = "block";

  if (!finalRunning) {
    finalRunning = true;
    moveFinalError();
  }

  setTimeout(startAndroidCrash, 8000);
}

</script>
</body>
</html>

