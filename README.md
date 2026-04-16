<html>
<head>
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>LifeAI - Final System</title>

<style>
body {
    font-family: 'Segoe UI', sans-serif;
    background: radial-gradient(circle at top, #0f172a, #020617);
    color: #e2e8f0;
    padding: 20px;
}
.container {
    max-width: 420px;
    margin: auto;
}
.card {
    background: rgba(255,255,255,0.05);
    border-radius: 20px;
    padding: 18px;
    margin-top: 15px;
}
input, select {
    width: 100%;
    padding: 12px;
    margin-top: 8px;
    border-radius: 12px;
    background: #020617;
    color: white;
    border: none;
}
button {
    width: 100%;
    padding: 14px;
    margin-top: 12px;
    border-radius: 12px;
    background: linear-gradient(135deg,#22c55e,#4ade80);
    font-weight: bold;
    border: none;
}
.small { font-size: 12px; opacity: 0.7; }
</style>
</head>

<body>
<div class="container">

<h2>🚀 LifeAI</h2>
<p class="small">Used by 100+ users 🚀</p>

<!-- LOGIN -->
<div class="card">
<h3>Login</h3>
<input type="email" id="email" placeholder="Email">
<button onclick="login()">Login</button>
</div>

<!-- INPUT -->
<div class="card">
<h3>Analyze Yourself</h3>

<input type="date" id="dob">
<input type="time" id="tob">
<input type="text" id="pob" placeholder="Place">

<select id="goal">
<option value="career">Career</option>
<option value="money">Money</option>
<option value="health">Health</option>
</select>

<!-- NEW INPUTS -->
<input type="number" id="sleep" placeholder="Sleep hours (0-10)">
<input type="number" id="focus" placeholder="Focus level (0-10)">
<input type="number" id="stress" placeholder="Stress level (0-10)">

<button onclick="predict()">Analyze</button>
</div>

<!-- RESULT -->
<div id="output" class="card"></div>

<!-- FEEDBACK -->
<div class="card">
<p>Was this helpful?</p>
<button onclick="feedback(true)">✅ Yes</button>
<button onclick="feedback(false)">❌ No</button>
</div>

<!-- SHARE -->
<div class="card">
<button onclick="share()">📤 Share</button>
</div>

<!-- PREMIUM -->
<div class="card">
<button onclick="togglePremium()">Toggle Premium 🔓</button>
<p class="small">Premium gives deeper insights</p>
</div>

<!-- DASHBOARD -->
<div id="stats" class="card"></div>

</div>

<script>

// STORAGE
let users = JSON.parse(localStorage.getItem("users") || "[]");
let feedbacks = JSON.parse(localStorage.getItem("feedbacks") || "[]");
let premium = JSON.parse(localStorage.getItem("premium") || "false");

// LOGIN
function login(){
    let email = document.getElementById("email").value;
    if(!email){ alert("Enter email"); return; }
    localStorage.setItem("user", email);
    alert("Logged in as " + email);
}

// AI LOGIC
function predict(){

let dob = document.getElementById("dob").value;
let tob = document.getElementById("tob").value;
let pob = document.getElementById("pob").value;
let goal = document.getElementById("goal").value;

let sleep = parseFloat(document.getElementById("sleep").value || 5);
let focus = parseFloat(document.getElementById("focus").value || 5);
let stress = parseFloat(document.getElementById("stress").value || 5);

if(!dob || !tob || !pob){
    alert("Fill required fields");
    return;
}

// FEATURE ENGINEERING
let age = new Date().getFullYear() - new Date(dob).getFullYear();
let hour = parseInt(tob.split(":")[0]);

let discipline = hour < 6 ? 80 : hour < 12 ? 65 : 50;
let environment = pob.length * 2;

// MODEL (IMPROVED)
let score = (discipline*0.3) + (sleep*5) + (focus*6) - (stress*4) + (environment*0.2);
score = Math.max(0, Math.min(100, Math.round(score)));

// OUTPUT
let personality = age % 2 === 0 ? "Analytical Thinker" : "Creative Explorer";
let risk = score > 70 ? "Low" : score > 40 ? "Medium" : "High";

let advice = {
career: "Build skills + consistency",
money: "Avoid shortcuts, invest wisely",
health: "Sleep + reduce stress"
};

// PREMIUM EXTRA
let premiumInsight = premium ? `<br><b>Deep Insight:</b> Your biggest growth factor is ${focus > stress ? "focus" : "stress control"}` : "";

let result = `
<b>Personality:</b> ${personality}<br>
<b>Success Probability:</b> ${score}%<br>
<b>Risk Level:</b> ${risk}<br>
<b>Advice:</b> ${advice[goal]}
${premiumInsight}
`;

document.getElementById("output").innerHTML = result;

// SAVE
users.push({dob,tob,pob,goal,score});
localStorage.setItem("users", JSON.stringify(users));

updateStats();
}

// FEEDBACK
function feedback(val){
    feedbacks.push(val);
    localStorage.setItem("feedbacks", JSON.stringify(feedbacks));
    alert("Feedback saved");
    updateStats();
}

// SHARE
function share(){
    if(navigator.share){
        navigator.share({
            title: "LifeAI",
            text: "Try this AI app 🔥",
            url: window.location.href
        });
    } else {
        alert("Sharing not supported");
    }
}

// PREMIUM
function togglePremium(){
    premium = !premium;
    localStorage.setItem("premium", JSON.stringify(premium));
    alert("Premium: " + premium);
}

// DASHBOARD
function updateStats(){
let total = users.length;
let correct = feedbacks.filter(f=>f).length;
let accuracy = total ? Math.round((correct/total)*100) : 0;

document.getElementById("stats").innerHTML = `
<h3>📊 Dashboard</h3>
Users: ${total}<br>
Accuracy: ${accuracy}%<br>
Premium Users: ${premium ? 1 : 0}
`;
}

updateStats();

</script>
</body>
</html>
