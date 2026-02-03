# NOI-DOI-TREI-FRATI-NDTF-
<html lang="ro">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>NOI DOI TREI FRAȚI 🍻</title>

<style>
* { box-sizing: border-box; font-family: Arial Black, Arial; }

body {
    margin: 0;
    height: 100vh;
    overflow: hidden;
    background:
      radial-gradient(circle at top, rgba(255,0,200,0.25), transparent 40%),
      radial-gradient(circle at bottom, rgba(0,200,255,0.25), transparent 40%),
      linear-gradient(120deg, #050505, #111);
    color: white;
}

/* CLUB LIGHTS */
body.club {
    animation: club 8s infinite alternate;
}
@keyframes club {
    from { filter: hue-rotate(0deg); }
    to { filter: hue-rotate(120deg); }
}

/* DRUNK EFFECT */
body.drunk {
    animation: drunk 1.8s infinite;
}
@keyframes drunk {
    0% { transform: rotate(0deg); }
    25% { transform: rotate(0.3deg); }
    50% { transform: rotate(-0.3deg); }
    75% { transform: rotate(0.3deg); }
    100% { transform: rotate(0deg); }
}

/* HUD */
#hud {
    position: fixed;
    top: 12px;
    left: 12px;
    display: flex;
    gap: 10px;
    z-index: 10;
}

.hud-box {
    background: rgba(0,0,0,0.8);
    padding: 8px 12px;
    border-radius: 12px;
    font-size: 14px;
    box-shadow: 0 0 10px rgba(255,255,255,0.2);
}

/* PLAY BUTTON */
#musicBtn {
    position: fixed;
    bottom: 15px;
    left: 15px;
    background: rgba(0,0,0,0.85);
    color: white;
    padding: 12px 16px;
    border-radius: 50px;
    font-size: 14px;
    box-shadow: 0 0 15px cyan;
    z-index: 10;
}

/* POPUP */
.overlay {
    position: fixed;
    inset: 0;
    background: rgba(0,0,0,0.75);
    display: flex;
    align-items: center;
    justify-content: center;
    padding: 15px;
    z-index: 9;
}

.popup {
    background: #111;
    padding: 26px;
    width: 100%;
    max-width: 360px;
    text-align: center;
    border-radius: 18px;
    border: 2px solid cyan;
    box-shadow: 0 0 25px cyan;
}

.buttons {
    display: flex;
    justify-content: center;
    gap: 15px;
    position: relative;
}

button {
    padding: 12px 22px;
    font-size: 16px;
    border-radius: 12px;
    border: none;
    cursor: pointer;
}

.yes { background: #27ae60; color: white; }
.no {
    background: #e74c3c;
    color: white;
    position: relative;
}

/* FINAL */
#final {
    display: none;
    position: fixed;
    inset: 0;
    background: radial-gradient(circle, rgba(0,0,0,0.7), #000);
    font-size: 42px;
    text-align: center;
    align-items: center;
    justify-content: center;
    flex-direction: column;
    text-shadow: 0 0 25px magenta;
    z-index: 5;
}

/* CONFETTI */
.confetti {
    position: absolute;
    top: -20px;
    font-size: 22px;
    opacity: 0.9;
    animation: fall linear;
}
@keyframes fall {
    from { transform: translateY(-30px) rotate(0); }
    to { transform: translateY(110vh) rotate(360deg); }
}

/* YOUTUBE PLAYER (HIDDEN) */
#player {
    width: 1px;
    height: 1px;
    opacity: 0;
}
</style>
</head>

<body class="club">

<div id="hud">
  <div class="hud-box">🍺 Beri: <span id="count">0</span></div>
  <div class="hud-box">🏆 NOI: <span id="lb">0</span></div>
</div>

<button id="musicBtn">▶ Play</button>

<div id="player"></div>

<!-- POPUPS -->
<div class="overlay" id="overlay">
  <div class="popup">
    <h2 id="text">Salut copii 👋<br>NOI DOI TREI FRAȚI</h2>
    <div class="buttons" id="buttons">
      <button class="yes" onclick="next()">Să continuăm</button>
    </div>
  </div>
</div>

<!-- FINAL -->
<div id="final">
  AȘA VĂ VREAU 🍻🔥<br>
  NOI DOI TREI FRAȚI<br>
  <small>(apasă oriunde)</small>
</div>

<script src="https://www.youtube.com/iframe_api"></script>
<script>
let step = 0;
let beers = 0;
let player;
let playing = false;
let finalActive = false;

/* YOUTUBE INIT */
function onYouTubeIframeAPIReady() {
    player = new YT.Player('player', {
        videoId: 'Qiw7g46HyF4',
        playerVars: { autoplay: 0 }
    });
}

/* PLAY / PAUSE */
document.getElementById("musicBtn").onclick = () => {
    if (!player) return;
    if (!playing) {
        player.playVideo();
        playing = true;
        document.getElementById("musicBtn").innerText = "⏸ Pause";
    } else {
        player.pauseVideo();
        playing = false;
        document.getElementById("musicBtn").innerText = "▶ Play";
    }
};

function addBeer() {
    beers++;
    document.getElementById("count").innerText = beers;
    document.getElementById("lb").innerText = beers;
    if (beers >= 3) document.body.classList.add("drunk");
}

function next() {
    addBeer();
    step++;

    if (step === 1) {
        document.getElementById("text").innerHTML =
          "Sunteți pregătiți? 😎<br>NOI DOI TREI FRAȚI";
        document.getElementById("buttons").innerHTML = `
          <button class="yes" onclick="next()">Da</button>
          <button class="no" onmouseover="run(this)">Nu</button>
        `;
    }

    if (step === 2) {
        document.getElementById("text").innerHTML =
          "Bem și noi o bere? 🍺";
        document.getElementById("buttons").innerHTML = `
          <button class="yes" onclick="finish()">Da</button>
          <button class="no" onmouseover="run(this)">Nu</button>
        `;
    }
}

function run(btn) {
    btn.style.position = "absolute";
    btn.style.left = Math.random() * 65 + "%";
    btn.style.top = Math.random() * 65 + "%";
}

function finish() {
    addBeer();
    document.getElementById("overlay").style.display = "none";
    document.getElementById("final").style.display = "flex";
    finalActive = true;
    startConfetti();
}

/* CLICK PE FINAL = BERE */
document.body.addEventListener("click", () => {
    if (finalActive) addBeer();
});

/* CONFETTI */
function startConfetti() {
    setInterval(() => {
        const c = document.createElement("div");
        c.className = "confetti";
        c.innerText = Math.random() > 0.5 ? "🍺" : "🎉";
        c.style.left = Math.random() * 100 + "vw";
        c.style.animationDuration = (3 + Math.random() * 3) + "s";
        document.body.appendChild(c);
        setTimeout(() => c.remove(), 7000);
    }, 300);
}
</script>

</body>
</html>
