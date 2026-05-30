<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<title>Competitive Resource Allocation Game</title>
<meta name="viewport" content="width=device-width, initial-scale=1.0">

<style>
body {
  margin: 0;
  font-family: Arial, sans-serif;
  background: #0f172a;
  color: #e5e7eb;
}

header {
  text-align: center;
  padding: 30px;
  background: #020617;
}

header h1 {
  color: #38bdf8;
}

.game-container {
  max-width: 900px;
  margin: auto;
  padding: 30px;
}

.resource-box {
  background: #1e293b;
  padding: 20px;
  border-radius: 10px;
  text-align: center;
  margin-bottom: 30px;
}

.players {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 20px;
}

.player {
  background: #020617;
  padding: 20px;
  border-radius: 10px;
}

.player h2 {
  color: #38bdf8;
}

input[type=range] {
  width: 100%;
}

button {
  margin-top: 20px;
  padding: 10px 20px;
  background: #38bdf8;
  color: #020617;
  border: none;
  border-radius: 6px;
  cursor: pointer;
  font-weight: bold;
}

button:hover {
  background: #0ea5e9;
}

.result {
  margin-top: 30px;
  background: #1e293b;
  padding: 20px;
  border-radius: 10px;
  text-align: center;
}

.winner {
  color: #22c55e;
  font-size: 1.3rem;
  font-weight: bold;
}
</style>
</head>

<body>

<header>
  <h1>Competitive Resource Allocation Game</h1>
  <p>Interactive Frontend Demo</p>
</header>

<div class="game-container">

  <div class="resource-box">
    <h2>Total Available Resources: <span id="total">100</span></h2>
  </div>

  <div class="players">
    <div class="player">
      <h2>Agent A</h2>
      <p>Request Resources:</p>
      <input type="range" min="0" max="100" value="50" id="aRange">
      <p>Requested: <span id="aVal">50</span></p>
    </div>

    <div class="player">
      <h2>Agent B</h2>
      <p>Request Resources:</p>
      <input type="range" min="0" max="100" value="50" id="bRange">
      <p>Requested: <span id="bVal">50</span></p>
    </div>
  </div>

  <button onclick="allocate()">Allocate Resources</button>

  <div class="result" id="resultBox">
    <p>Allocate resources to see results</p>
  </div>

</div>

<script>
const totalResources = 100;

const aRange = document.getElementById("aRange");
const bRange = document.getElementById("bRange");
const aVal = document.getElementById("aVal");
const bVal = document.getElementById("bVal");
const resultBox = document.getElementById("resultBox");

aRange.oninput = () => aVal.innerText = aRange.value;
bRange.oninput = () => bVal.innerText = bRange.value;

function allocate() {
  let aReq = parseInt(aRange.value);
  let bReq = parseInt(bRange.value);

  let totalReq = aReq + bReq;

  let aAlloc, bAlloc;

  if (totalReq <= totalResources) {
    aAlloc = aReq;
    bAlloc = bReq;
  } else {
    aAlloc = Math.round((aReq / totalReq) * totalResources);
    bAlloc = totalResources - aAlloc;
  }

  let winner = aAlloc > bAlloc ? "Agent A Wins" :
               bAlloc > aAlloc ? "Agent B Wins" :
               "It's a Tie";

  resultBox.innerHTML = `
    <p>Agent A Allocated: <b>${aAlloc}</b></p>
    <p>Agent B Allocated: <b>${bAlloc}</b></p>
    <p class="winner">${winner}</p>
  `;
}
</script>

</body>
</html>
