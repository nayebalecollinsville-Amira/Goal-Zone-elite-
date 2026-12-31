# Goal-Zone-elite-
Goal Zone Football Website

<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>GOAL ZONE | Football Centre</title>

<style>
*{box-sizing:border-box;margin:0;padding:0}
body{
 font-family:Arial,sans-serif;
 background:#090909;color:white;
}
header{
 background:linear-gradient(120deg,#160000,#b90000);
 padding:24px 15px;text-align:center;
 border-bottom:3px solid red;
}
header h1{font-size:32px;letter-spacing:3px}
header p{color:#ddd;margin-top:7px}
nav{
 display:flex;overflow-x:auto;gap:8px;
 background:#171717;padding:12px;
 position:sticky;top:0;z-index:5;
}
nav button,.btn{
 border:0;background:#303030;color:white;
 padding:11px 15px;border-radius:7px;
 white-space:nowrap;cursor:pointer;
}
nav button.active,.btn.red{background:#d00000}
.container{padding:15px;max-width:1000px;margin:auto}
.hero{
 background:linear-gradient(120deg,#320000,#a00000);
 padding:22px;border-radius:12px;margin-bottom:18px;
}
.hero h2{font-size:24px;margin-bottom:8px}
.section{display:none}
.section.active{display:block}
h2.heading{margin:18px 0 12px;color:#ff3333}
.card{
 background:#191919;border:1px solid #333;
 padding:15px;border-radius:10px;margin-bottom:12px;
}
.match{
 display:flex;justify-content:space-between;
 align-items:center;gap:8px;
}
.team{flex:1;text-align:center;font-weight:bold}
.score{text-align:center;font-size:22px;font-weight:bold}
.status{color:#ff4545;font-size:12px;margin-top:5px}
.small{font-size:12px;color:#aaa;margin-top:8px}
input,select{
 width:100%;padding:13px;background:#222;
 color:white;border:1px solid #555;border-radius:7px;
 margin:7px 0 12px;
}
button{cursor:pointer}
.grid{
 display:grid;grid-template-columns:repeat(2,1fr);
 gap:10px;
}
.stat{
 background:#202020;padding:17px;border-radius:9px;
 text-align:center;
}
.stat strong{display:block;font-size:22px;color:#ff3333}
table{width:100%;border-collapse:collapse;font-size:13px}
td,th{padding:11px 5px;border-bottom:1px solid #333;text-align:center}
th{color:#ff4444}
.news{border-left:4px solid red}
footer{
 background:#171717;text-align:center;padding:22px;
 margin-top:30px;color:#aaa;font-size:13px;
}
a{color:#ff5555}
#message{color:#ff7777;font-size:13px;margin:10px 0}
@media(max-width:450px){
 header h1{font-size:26px}
 .grid{grid-template-columns:1fr 1fr}
 .container{padding:10px}
}
</style>
</head>

<body>

<header>
<h1>⚽ GOAL ZONE</h1>
<p>Your home of football updates</p>
</header>

<nav>
<button class="active" onclick="showPage('home',this)">Home</button>
<button onclick="showPage('live',this)">Live scores</button>
<button onclick="showPage('fixtures',this)">Fixtures</button>
<button onclick="showPage('tables',this)">Standings</button>
<button onclick="showPage('teams',this)">Teams</button>
<button onclick="showPage('players',this)">Players</button>
<button onclick="showPage('news',this)">News</button>
<button onclick="showPage('settings',this)">Settings</button>
</nav>

<div class="container">

<!-- HOME -->
<section id="home" class="section active">
<div class="hero">
<h2>WELCOME TO GOAL ZONE 🔥</h2>
<p>Everything happening in the world of football, all in one place.</p>
</div>

<div class="grid">
<div class="stat"><strong>⚽</strong>Football matches</div>
<div class="stat"><strong>🌍</strong>World leagues</div>
<div class="stat"><strong>🏆</strong>Competitions</div>
<div class="stat"><strong>⭐</strong>Top players</div>
</div>

<h2 class="heading">Today's matches</h2>
<div id="homeMatches"></div>
<button class="btn red" onclick="showPage('fixtures')">View all fixtures →</button>

<h2 class="heading">Football centre</h2>
<div class="card">
<p>Follow matches, check scores, explore league tables and discover football news.</p>
</div>
</section>

<!-- LIVE -->
<section id="live" class="section">
<h2 class="heading">🔴 LIVE MATCH CENTRE</h2>
<p class="small">Live scores from connected football data.</p>
<div id="liveMatches"></div>
<button class="btn red" onclick="loadLive()">Refresh live scores</button>
</section>

<!-- FIXTURES -->
<section id="fixtures" class="section">
<h2 class="heading">📅 MATCH FIXTURES</h2>
<label>Select date</label>
<input type="date" id="matchDate">
<button class="btn red" onclick="loadFixtures()">Find matches</button>
<div id="fixturesList"></div>
</section>

<!-- TABLES -->
<section id="tables" class="section">
<h2 class="heading">🏆 LEAGUE STANDINGS</h2>
<select id="league">
<option value="39">Premier League</option>
<option value="140">La Liga</option>
<option value="135">Serie A</option>
<option value="78">Bundesliga</option>
<option value="61">Ligue 1</option>
<option value="2">UEFA Champions League</option>
<option value="88">Eredivisie</option>
</select>
<label>Season</label>
<select id="season">
<option value="2026">2026</option>
<option value="2025">2025</option>
</select>
<button class="btn red" onclick="loadTable()">Show standings</button>
<div id="tableResult"></div>
</section>

<!-- TEAMS -->
<section id="teams" class="section">
<h2 class="heading">🔍 FIND FOOTBALL TEAMS</h2>
<input id="teamSearch" placeholder="Search team e.g. Manchester City">
<button class="btn red" onclick="searchTeams()">Search teams</button>
<div id="teamResults"></div>
</section>

<!-- PLAYERS -->
<section id="players" class="section">
<h2 class="heading">⭐ PLAYER SEARCH</h2>
<input id="playerSearch" placeholder="Search player e.g. Haaland">
<label>Season</label>
<select id="playerSeason">
<option value="2026">2026</option>
<option value="2025">2025</option>
</select>
<button class="btn red" onclick="searchPlayers()">Search players</button>
<div id="playerResults"></div>
</section>

<!-- NEWS -->
<section id="news" class="section">
<h2 class="heading">📰 FOOTBALL NEWS</h2>
<div class="card news">
<h3>Transfer centre</h3>
<p>Follow player transfers and club announcements.</p>
<p class="small">Add verified news articles and links here.</p>
</div>
<div class="card news">
<h3>Match reports</h3>
<p>Read match reports, results and competition updates.</p>
</div>
<div class="card news">
<h3>Football world</h3>
<p>Discover stories from football leagues around the world.</p>
</div>
</section>

<!-- SETTINGS -->
<section id="settings" class="section">
<h2 class="heading">⚙️ WEBSITE SETTINGS</h2>
<div class="card">
<h3>Connect football live data</h3>
<p class="small">Get an API key from API-Football and enter it below.</p>
<input type="password" id="apiKey" placeholder="Paste your API key">
<button class="btn red" onclick="saveKey()">Connect API</button>
<p id="message"></p>
</div>
<div class="card">
<h3>About GOAL ZONE</h3>
<p>Your football destination for fixtures, results, leagues and players.</p>
</div>
</section>

</div>

<footer>
<h3>⚽ GOAL ZONE</h3>
<p>Football lives here.</p>
<p>© 2026 GOAL ZONE. All rights reserved.</p>
</footer>

<script>
const API="https://v3.football.api-sports.io";
let key=sessionStorage.getItem("goalzone_key")||"";

const $=id=>document.getElementById(id);

function showPage(page,button){
 document.querySelectorAll(".section").forEach(s=>s.classList.remove("active"));
 $(page).classList.add("active");
 document.querySelectorAll("nav button").forEach(b=>b.classList.remove("active"));
 if(button)button.classList.add("active");

 if(page==="live")loadLive();
 if(page==="fixtures")loadFixtures();
 if(page==="home")loadHome();
}

function saveKey(){
 key=$("apiKey").value.trim();
 if(!key){$("message").textContent="Please enter an API key.";return}
 sessionStorage.setItem("goalzone_key",key);
 $("message").textContent="API key saved for this browser session.";
 loadHome();
}

async function request(endpoint){
 if(!key)throw Error("Enter your API key in Settings first.");
 const response=await fetch(API+endpoint,{
  headers:{"x-apisports-key":key}
 });
 if(!response.ok)throw Error("API request failed: "+response.status);
 const data=await response.json();
 if(data.errors && Object.keys(data.errors).length)
  throw Error(JSON.stringify(data.errors));
 return data.response||[];
}

function dateString(date){
 return date.getFullYear()+"-"+String(date.getMonth()+1).padStart(2,"0")+"-"+String(date.getDate()).padStart(2,"0");
}

function matchCard(m){
 let home=m.teams?.home?.name||"Home";
 let away=m.teams?.away?.name||"Away";
 let gh=m.goals?.home;
 let ga=m.goals?.away;
 let status=m.fixture?.status?.short||"NS";
 let time=m.fixture?.date?new Date(m.fixture.date).toLocaleString():"";
 let live=["1H","2H","HT","ET","BT","P","LIVE"].includes(status);
 return `<div class="card">
 <div class="match">
 <div class="team">${home}</div>
 <div class="score">${gh??"-"} : ${ga??"-"}</div>
 <div class="team">${away}</div>
 </div>
 <div class="status">${live?"🔴 LIVE":status}</div>
 <div class="small">${m.league?.name||""} • ${time}</div>
 </div>`;
}

function renderMatches(data,id){
 $(id).innerHTML=data.length
 ?data.map(matchCard).join("")
 :'<div class="card">No matches found for this selection.</div>';
}

async function loadLive(){
 $("liveMatches").innerHTML='<div class="card">Loading live scores...</div>';
 try{
  const data=await request("/fixtures?live=all");
  renderMatches(data,"liveMatches");
 }catch(e){
  $("liveMatches").innerHTML='<div class="card">'+e.message+'</div>';
 }
}

async function loadFixtures(){
 let date=$("matchDate").value||dateString(new Date());
 $("fixturesList").innerHTML='<div class="card">Loading fixtures...</div>';
 try{
  const data=await request("/fixtures?date="+date);
  renderMatches(data,"fixturesList");
 }catch(e){
  $("fixturesList").innerHTML='<div class="card">'+e.message+'</div>';
 }
}

async function loadHome(){
 if(!key){
  $("homeMatches").innerHTML='<div class="card">Connect your API key in Settings to see real fixtures.</div>';
  return;
 }
 $("homeMatches").innerHTML='<div class="card">Loading matches...</div>';
 try{
  const data=await request("/fixtures?date="+dateString(new Date()));
  renderMatches(data.slice(0,8),"homeMatches");
 }catch(e){
  $("homeMatches").innerHTML='<div class="card">'+e.message+'</div>';
 }
}

async function loadTable(){
 let league=$("league").value;
 let season=$("season").value;
 $("tableResult").innerHTML="Loading standings...";
 try{
  const data=await request(`/standings?league=${league}&season=${season}`);
  const standings=data[0]?.league?.standings?.[0]||[];
  if(!standings.length){
   $("tableResult").innerHTML="No standings available for this season.";
   return;
  }
  $("tableResult").innerHTML=`
  <div class="card" style="overflow-x:auto">
  <table>
  <tr><th>#</th><th>Club</th><th>MP</th><th>W</th><th>D</th><th>L</th><th>PTS</th></tr>
  ${standings.map(t=>`<tr>
  <td>${t.rank}</td>
  <td>${t.team.name}</td>
  <td>${t.all.played}</td>
  <td>${t.all.win}</td>
  <td>${t.all.draw}</td>
  <td>${t.all.lose}</td>
  <td><b>${t.points}</b></td>
  </tr>`).join("")}
  </table></div>`;
 }catch(e){$("tableResult").textContent=e.message}
}

async function searchTeams(){
 let name=$("teamSearch").value.trim();
 if(!name)return;
 $("teamResults").innerHTML="Searching...";
 try{
  const data=await request("/teams?search="+encodeURIComponent(name));
  $("teamResults").innerHTML=data.length?data.map(t=>`
  <div class="card">
  <h3>${t.team.name}</h3>
  <p>${t.team.country||""}</p>
  <p class="small">${t.venue?.name||"Stadium information unavailable"}</p>
  </div>`).join(""):"No teams found.";
 }catch(e){$("teamResults").textContent=e.message}
}

async function searchPlayers(){
 let name=$("playerSearch").value.trim();
 let season=$("playerSeason").value;
 if(!name)return;
 $("playerResults").innerHTML="Searching...";
 try{
  const data=await request("/players?search="+encodeURIComponent(name)+"&season="+season);
  $("playerResults").innerHTML=data.length?data.map(p=>`
  <div class="card">
  <h3>${p.player.name}</h3>
  <p>Age: ${p.player.age??"N/A"}</p>
  <p>Nationality: ${p.player.nationality||"N/A"}</p>
  <p>Club: ${p.statistics?.[0]?.team?.name||"N/A"}</p>
  </div>`).join(""):"No players found.";
 }catch(e){$("playerResults").textContent=e.message}
}

$("matchDate").value=dateString(new Date());
loadHome();
</script>

</body>
</html>
