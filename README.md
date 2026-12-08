
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>HACKING EMPIRE 2026</title>

<style>
* {
  margin: 0;
  padding: 0;
  box-sizing: border-box;
}

body {
  background: #050505;
  color: white;
  font-family: Arial, sans-serif;
}

header {
  height: 75px;
  background: #0b0b0b;
  border-bottom: 1px solid #321010;
  display: flex;
  align-items: center;
  justify-content: space-between;
  padding: 0 30px;
}

.logo {
  font-size: 22px;
  font-weight: bold;
  letter-spacing: 2px;
}

.logo span {
  color: #ff3030;
}

.status {
  color: #ff4545;
  font-size: 12px;
}

.container {
  display: flex;
  min-height: calc(100vh - 75px);
}

.sidebar {
  width: 230px;
  background: #090909;
  border-right: 1px solid #251010;
  padding: 25px 15px;
}

.sidebar h3 {
  color: #777;
  font-size: 11px;
  margin-bottom: 20px;
}

.sidebar button {
  width: 100%;
  background: transparent;
  color: #aaa;
  border: none;
  padding: 15px;
  text-align: left;
  cursor: pointer;
  border-radius: 7px;
  margin-bottom: 6px;
}

.sidebar button:hover,
.sidebar button.active {
  background: #241010;
  color: #ff4545;
}

main {
  flex: 1;
  padding: 35px;
}

.welcome {
  margin-bottom: 30px;
}

.welcome h1 {
  font-size: 30px;
  margin-bottom: 10px;
}

.welcome h1 span {
  color: #ff3030;
}

.welcome p {
  color: #888;
}

.cards {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(190px, 1fr));
  gap: 18px;
}

.card {
  background: #101010;
  border: 1px solid #292020;
  border-radius: 10px;
  padding: 22px;
  cursor: pointer;
  transition: .2s;
}

.card:hover {
  border-color: #ff3030;
  transform: translateY(-3px);
}

.card h2 {
  font-size: 16px;
  margin: 15px 0 8px;
}

.card p {
  color: #888;
  font-size: 12px;
}

.icon {
  color: #ff3838;
  font-size: 27px;
}

.panel {
  display: none;
  background: #101010;
  border: 1px solid #302020;
  border-radius: 10px;
  padding: 25px;
  margin-top: 25px;
}

.panel.show {
  display: block;
}

.panel h2 {
  color: #ff4545;
  margin-bottom: 15px;
}

input, select {
  background: #080808;
  border: 1px solid #493030;
  color: white;
  padding: 12px;
  border-radius: 6px;
  margin: 8px 0;
  width: 100%;
}

.action {
  background: #a51d1d;
  color: white;
  padding: 12px 20px;
  border: none;
  border-radius: 6px;
  cursor: pointer;
  margin-top: 8px;
}

.action:hover {
  background: #e02d2d;
}

.result {
  color: #ddd;
  margin-top: 15px;
}

footer {
  color: #555;
  margin-top: 40px;
  font-size: 12px;
}

@media(max-width:650px) {
  .container { flex-direction: column; }
  .sidebar { width: 100%; }
  main { padding: 20px; }
}
</style>
</head>

<body>

<header>
  <div class="logo">HACKING <span>EMPIRE</span> 2026</div>
  <div class="status">● SYSTEM ONLINE</div>
</header>

<div class="container">

<aside class="sidebar">
  <h3>MAIN MENU</h3>
  <button class="active" onclick="showPage('home',this)">⌂ Dashboard</button>
  <button onclick="showPage('fruit',this)">🍎 Fruit Finder</button>
  <button onclick="showPage('stats',this)">📊 Player Stats</button>
  <button onclick="showPage('inventory',this)">🎒 Inventory</button>
  <button onclick="showPage('boss',this)">⚔ Boss Information</button>
  <button onclick="showPage('values',this)">💎 Fruit Values</button>
  <button onclick="showPage('alerts',this)">🔔 Notifications</button>
</aside>

<main>

<section id="home" class="page">
  <div class="welcome">
    <h1>WELCOME TO <span>HACKING EMPIRE</span></h1>
    <p>Your Blox Fruits companion dashboard.</p>
  </div>

  <div class="cards">
    <div class="card" onclick="showPage('fruit')">
      <div class="icon">🍎</div>
      <h2>Fruit Finder</h2>
      <p>Search fruit information.</p>
    </div>

    <div class="card" onclick="showPage('stats')">
      <div class="icon">📊</div>
      <h2>Player Stats</h2>
      <p>View your player information.</p>
    </div>

    <div class="card" onclick="showPage('inventory')">
      <div class="icon">🎒</div>
      <h2>Inventory Viewer</h2>
      <p>View your saved inventory notes.</p>
    </div>

    <div class="card" onclick="showPage('boss')">
      <div class="icon">⚔</div>
      <h2>Boss Information</h2>
      <p>Boss tracking information.</p>
    </div>

    <div class="card" onclick="showPage('values')">
      <div class="icon">💎</div>
      <h2>Fruit Values</h2>
      <p>Check fruit trading references.</p>
    </div>

    <div class="card" onclick="showPage('alerts')">
      <div class="icon">🔔</div>
      <h2>Notifications</h2>
      <p>Fruit alert settings.</p>
    </div>
  </div>
</section>

<section id="fruit" class="page panel">
  <h2>🍎 FRUIT FINDER</h2>
  <p>Search the fruit reference list.</p>
  <input id="fruitSearch" placeholder="Enter fruit name...">
  <button class="action" onclick="findFruit()">SEARCH</button>
  <div class="result" id="fruitResult"></div>
</section>

<section id="stats" class="page panel">
  <h2>📊 PLAYER STATS</h2>
  <p>Enter your player details manually.</p>
  <input id="playerLevel" type="number" placeholder="Your level">
  <input id="playerBeli" type="number" placeholder="Your Beli">
  <input id="playerFragments" type="number" placeholder="Your Fragments">
  <button class="action" onclick="saveStats()">SAVE STATS</button>
  <div class="result" id="statsResult"></div>
</section>

<section id="inventory" class="page panel">
  <h2>🎒 INVENTORY NOTES</h2>
  <input id="itemName" placeholder="Enter fruit or item name">
  <button class="action" onclick="addItem()">ADD ITEM</button>
  <div class="result" id="inventoryResult"></div>
</section>

<section id="boss" class="page panel">
  <h2>⚔ BOSS INFORMATION</h2>
  <p>Boss reference and tracking.</p>
  <select id="bossSelect">
    <option>Diamond</option>
    <option>Jeremy</option>
    <option>Fajita</option>
    <option>Don Swan</option>
    <option>Cake Prince</option>
    <option>rip_indra</option>
  </select>
  <button class="action" onclick="bossInfo()">VIEW BOSS</button>
  <div class="result" id="bossResult"></div>
</section>

<section id="values" class="page panel">
  <h2>💎 FRUIT VALUE CHECKER</h2>
  <p>Enter a fruit to see a reference note.</p>
  <input id="valueFruit" placeholder="Fruit name">
  <button class="action" onclick="checkValue()">CHECK</button>
  <div class="result" id="valueResult"></div>
  <p style="color:#777;font-size:11px;margin-top:15px">
    Reference values are not live market prices.
  </p>
</section>

<section id="alerts" class="page panel">
  <h2>🔔 NOTIFICATION SETTINGS</h2>
  <p>Configure browser notifications for this website.</p>
  <button class="action" onclick="enableAlerts()">ENABLE NOTIFICATIONS</button>
  <div class="result" id="alertResult"></div>
</section>

<footer>HACKING EMPIRE 2026 • BLACK RED EDITION</footer>

</main>
</div>

<script>
function showPage(id, button) {
  document.querySelectorAll('.page').forEach(p => {
    p.style.display = 'none';
  });

  const page = document.getElementById(id);
  page.style.display = id === 'home' ? 'block' : 'block';
  page.classList.toggle('show', id !== 'home');

  document.querySelectorAll('.sidebar button').forEach(b => {
    b.classList.remove('active');
  });

  if(button) button.classList.add('active');
}

const fruits = [
  "Rocket", "Spin", "Blade", "Spring", "Bomb",
  "Smoke", "Spike", "Flame", "Ice", "Sand",
  "Dark", "Light", "Magma", "Quake", "Buddha",
  "Love", "Spider", "Sound", "Phoenix", "Portal",
  "Rumble", "Pain", "Blizzard", "Gravity",
  "Mammoth", "T-Rex", "Dough", "Shadow",
  "Venom", "Control", "Spirit", "Leopard",
  "Dragon", "Kitsune", "Gas", "Yeti"
];

function findFruit() {
  const q = document.getElementById('fruitSearch').value.trim();
  const found = fruits.filter(f =>
    f.toLowerCase().includes(q.toLowerCase())
  );

  document.getElementById('fruitResult').textContent =
    q ? (found.length ? found.join(", ") : "Fruit not found.") :
    "Enter a fruit name first.";
}

function saveStats() {
  const level = document.getElementById('playerLevel').value;
  const beli = document.getElementById('playerBeli').value;
  const fragments = document.getElementById('playerFragments').value;

  document.getElementById('statsResult').textContent =
    `Level: ${level || "Not entered"} | Beli: ${beli || "Not entered"} | Fragments: ${fragments || "Not entered"}`;
}

function addItem() {
  const name = document.getElementById('itemName').value.trim();
  if (!name) return;

  const result = document.getElementById('inventoryResult');
  const item = document.createElement('p');
  item.textContent = "• " + name;
  result.appendChild(item);
  document.getElementById('itemName').value = "";
}

function bossInfo() {
  const boss = document.getElementById('bossSelect').value;
  document.getElementById('bossResult').textContent =
    "Selected boss: " + boss +
    ". Check the official game for current spawn status.";
}

function checkValue() {
  const name = document.getElementById('valueFruit').value.trim();
  document.getElementById('valueResult').textContent =
    name ? name + ": Value information needs a verified, updated reference." :
    "Enter a fruit name.";
}

async function enableAlerts() {
  const result = document.getElementById('alertResult');

  if (!("Notification" in window)) {
    result.textContent = "Browser notifications are not supported.";
    return;
  }

  const permission = await Notification.requestPermission();
  result.textContent = permission === "granted"
    ? "Browser notifications enabled. Live fruit alerts require a data source."
    : "Notification permission not granted.";
}

showPage('home');
</script>

</body>
</html>
