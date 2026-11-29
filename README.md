# Bus_ticket
In this project , we will easily understood the how did the bus tickets will be confirmed in online.
!DOCTYPE html>
<html lang="en">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1, viewport-fit=cover">
<title>RohithBus | Book Bus Tickets Online</title>
<style>
:root{--bg:#f6f7fb;--card:#fff;--text:#1a1f2e;--muted:#5d647a;--accent:#e11d48;--accent2:#f97316;--border:#e2e5ef;--hero1:#1e1b4b;--hero2:#4338ca;box-sizing:border-box;padding-top:env(safe-area-inset-top,0px);padding-bottom:env(safe-area-inset-bottom,0px)}
@media (prefers-color-scheme:dark){:root:not([data-theme="light"]){--bg:#0e1019;--card:#181b2b;--text:#eef0f8;--muted:#9aa2bb;--border:#2a2e47;--hero1:#0b0a24;--hero2:#2e2a82}}
:root[data-theme="dark"]{--bg:#0e1019;--card:#181b2b;--text:#eef0f8;--muted:#9aa2bb;--border:#2a2e47;--hero1:#0b0a24;--hero2:#2e2a82}
*{box-sizing:border-box}
body{margin:0;background:var(--bg);color:var(--text);font-family:system-ui,-apple-system,"Segoe UI",Roboto,sans-serif;line-height:1.5}
header{display:flex;justify-content:space-between;align-items:center;padding:14px 20px;background:var(--hero1);color:#fff;position:sticky;top:env(safe-area-inset-top,0px);z-index:5}
.logo{font-weight:800;font-size:1.3rem}.logo span{color:var(--accent2)}
header a{color:#dfe2ff;text-decoration:none;margin-left:16px;font-size:.92rem}
.hero{background:linear-gradient(160deg,var(--hero1),var(--hero2));color:#fff;padding:44px 20px 90px;text-align:center}
.hero h1{margin:0 0 8px;font-size:clamp(1.8rem,6vw,2.8rem)}
.hero p{margin:0;color:#cfd3ff}
.search{max-width:900px;margin:-56px auto 0;background:var(--card);border:1px solid var(--border);border-radius:16px;padding:20px;display:grid;grid-template-columns:repeat(auto-fit,minmax(160px,1fr));gap:12px;box-shadow:0 10px 30px rgba(0,0,0,.15)}
.search label{display:block;font-size:.78rem;color:var(--muted);margin-bottom:4px;font-weight:600}
.search select,.search input{width:100%;padding:11px;border-radius:10px;border:1px solid var(--border);background:var(--bg);color:var(--text);font-size:1rem}
.search button{align-self:end;padding:12px;border:0;border-radius:10px;background:linear-gradient(90deg,var(--accent),var(--accent2));color:#fff;font-weight:700;font-size:1rem;cursor:pointer}
main{max-width:900px;margin:0 auto;padding:0 20px}
section{padding:30px 0}
h2{margin:0 0 14px;font-size:1.4rem}
.card{background:var(--card);border:1px solid var(--border);border-radius:14px;padding:16px}
.grid{display:grid;grid-template-columns:repeat(auto-fit,minmax(200px,1fr));gap:12px}
.card h3{margin:0 0 4px;font-size:1.02rem}.card p{margin:0;color:var(--muted);font-size:.92rem}
.route{cursor:pointer}.route b{color:var(--accent)}
.bus{display:flex;justify-content:space-between;align-items:center;gap:10px;flex-wrap:wrap;margin-bottom:10px}
.bus .t{font-weight:700}.bus small{color:var(--muted)}
.book{padding:9px 18px;border:0;border-radius:8px;background:var(--accent);color:#fff;font-weight:600;cursor:pointer}
#msg{display:none;margin-top:12px;padding:14px;border-radius:10px;background:#16a34a;color:#fff;font-weight:600}
footer{text-align:center;color:var(--muted);font-size:.88rem;padding:24px 16px;border-top:1px solid var(--border)}
</style>
</head>
<body>
<header>
<div class="logo">Rohith<span>Bus</span></div>
<nav><a href="#routes">Routes</a><a href="#why">Why us</a><a href="#cancel">Cancel</a></nav>
</header>

<div class="hero">
<h1>Book Bus Tickets Online</h1>
<p>Safe, easy and affordable travel across India</p>
</div>

<div class="search">
<div><label>FROM</label><select id="from"><option>Bhopal</option><option>Indore</option><option>Delhi</option><option>Mumbai</option><option>Hyderabad</option><option>Nagpur</option></select></div>
<div><label>TO</label><select id="to"><option>Indore</option><option>Bhopal</option><option>Delhi</option><option>Mumbai</option><option>Hyderabad</option><option>Nagpur</option></select></div>
<div><label>DATE</label><input type="date" id="date"></div>
<div><label>PASSENGERS</label><input type="number" id="pax" min="1" max="6" value="1"></div>
<button onclick="search()">Search Buses</button>
</div>

<main>
<section id="results" style="display:none">
<h2 id="rtitle">Available Buses</h2>
<div id="list"></div>
<div id="msg"></div>
</section>

<section id="routes">
<h2>Popular Routes</h2>
<div class="grid">
<div class="card route" onclick="setRoute('Bhopal','Indore')"><h3>Bhopal → Indore</h3><p>From <b>₹250</b> · 3.5 hrs</p></div>
<div class="card route" onclick="setRoute('Bhopal','Delhi')"><h3>Bhopal → Delhi</h3><p>From <b>₹900</b> · 12 hrs</p></div>
<div class="card route" onclick="setRoute('Indore','Mumbai')"><h3>Indore → Mumbai</h3><p>From <b>₹850</b> · 11 hrs</p></div>
<div class="card route" onclick="setRoute('Nagpur','Hyderabad')"><h3>Nagpur → Hyderabad</h3><p>From <b>₹700</b> · 9 hrs</p></div>
</div>
</section>

<section id="why">
<h2>Why Book With Us</h2>
<div class="grid">
<div class="card"><h3>Instant Booking</h3><p>Pick your seat and get your ticket in seconds.</p></div>
<div class="card"><h3>Easy Cancellation</h3><p>Cancel any time with a quick refund.</p></div>
<div class="card"><h3>Best Prices</h3><p>Transparent fares with no hidden charges.</p></div>
<div class="card"><h3>24/7 Support</h3><p>We are here whenever you need help.</p></div>
</div>
</section>

<section id="cancel">
<h2>Cancel Ticket</h2>
<div class="card">
<p>Enter your ticket number on the booking page to cancel and get your refund.</p>
</div>
</section>
</main>

<footer>
© 2026 RohithBus · Created by Kalava Rohith (Scholar No. 26U010097)
</footer>

<script>
var d=new Date();d.setDate(d.getDate()+1);
document.getElementById('date').value=d.toISOString().slice(0,10);
var buses=[
["Express Travels","AC Sleeper","06:00 AM","09:30 AM",450],
["Royal Cruiser","AC Seater","09:15 AM","01:00 PM",350],
["Night Rider","Non-AC Seater","08:30 PM","12:15 AM",250],
["Star Line","Volvo AC","10:45 PM","02:15 AM",550]];
function setRoute(a,b){document.getElementById('from').value=a;document.getElementById('to').value=b;search();}
function search(){
var f=document.getElementById('from').value,t=document.getElementById('to').value;
var n=document.getElementById('pax').value||1;
var title=document.getElementById('rtitle'),list=document.getElementById('list');
document.getElementById('results').style.display='block';
document.getElementById('msg').style.display='none';
if(f===t){title.textContent='Please choose different cities';list.innerHTML='';return;}
title.textContent='Buses from '+f+' to '+t;
list.innerHTML=buses.map(function(b,i){
return '<div class="card bus"><div><div class="t">'+b[0]+'</div><small>'+b[1]+'</small></div><div><div class="t">'+b[2]+' → '+b[3]+'</div><small>'+n+' passenger(s)</small></div><div class="t">₹'+(b[4]*n)+'</div><button class="book" onclick="book('+i+')">Book Now</button></div>';
}).join('');
document.getElementById('results').scrollIntoView({behavior:'smooth'});
}
function book(i){
var m=document.getElementById('msg');
m.textContent='Booking confirmed with '+buses[i][0]+'! Ticket No: RB'+Math.floor(100000+Math.random()*900000);
m.style.display='block';
}
</script>
</body>
</html>
