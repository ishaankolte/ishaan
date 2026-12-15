<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="utf-8">
<title>Fix My City</title>
<meta name="claude:search" content="Fix My City is a civic complaint app for India. Citizens report potholes, garbage, water, streetlight and drainage problems with their details and location. The app finds the nearest municipal corporation and prepares the complaint for sending, with a tracker. Olive green design with shiny French-panel borders.">
<meta name="viewport" content="width=device-width, initial-scale=1, viewport-fit=cover">
<link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/leaflet/1.9.4/leaflet.css">
<script src="https://cdnjs.cloudflare.com/ajax/libs/leaflet/1.9.4/leaflet.js"></script>
<style>
:root{--bg:#f8f2dc;--card:#fffbea;--ink:#2a2d17;--mute:#77704f;--line:#e6dbb0;--pri:#5a6b22;--acc:#d4a82a;--soft:#eef0cc;box-sizing:border-box;padding-top:env(safe-area-inset-top,0px);padding-bottom:env(safe-area-inset-bottom,0px);color-scheme:light}
@media (prefers-color-scheme:dark){:root:not([data-theme="light"]){--bg:#121715;--card:#1b2320;--ink:#eef2ef;--mute:#9aa8a1;--line:#2b3631;--pri:#b3c66a;--acc:#e3bc4b;--soft:#2a2f1c;color-scheme:dark}}
:root[data-theme="dark"]{--bg:#121715;--card:#1b2320;--ink:#eef2ef;--mute:#9aa8a1;--line:#2b3631;--pri:#b3c66a;--soft:#2a2f1c;color-scheme:dark}
*{box-sizing:border-box}body{margin:0;background:var(--bg);color:var(--ink);font-family:'Segoe UI',system-ui,-apple-system,sans-serif;line-height:1.5}
header{background:linear-gradient(135deg,#3b4615,#566a1f 55%,#6b8130);color:#f3ecdd;padding:16px 20px 64px;border-bottom:5px solid;border-image:linear-gradient(90deg,#8a7a2c,#f6efb8,#c9a43a,#fff3b0,#8a7a2c) 1}
.brand{max-width:860px;margin:0 auto;display:flex;align-items:center;gap:10px;font-family:Georgia,serif;font-size:22px;font-weight:700}
.brand small{font-family:system-ui,sans-serif;font-size:11px;letter-spacing:.14em;text-transform:uppercase;opacity:.85;color:#f3ecdd;margin-left:auto}
.hero{display:grid;grid-template-columns:1.05fr .95fr;gap:22px;align-items:center}@media(max-width:700px){.hero{grid-template-columns:1fr}}
.tag{display:inline-block;font-size:12px;letter-spacing:.12em;text-transform:uppercase;color:var(--pri);font-weight:700;margin-bottom:6px}
.hero h1{margin:0 0 10px;line-height:1.1}.hero p{color:var(--mute);margin:0 0 18px}
.hero svg{width:100%;height:auto;border-radius:20px;display:block}
.sec{margin-top:18px}.sec h2{font-size:26px}
.pgrid{display:grid;grid-template-columns:repeat(auto-fill,minmax(190px,1fr));gap:12px;margin-top:14px}
.pc{background:var(--bg);border:1px solid #bfae5a;border-radius:16px;padding:16px;box-shadow:inset 0 0 0 3px var(--card),inset 0 0 0 4px rgba(90,107,34,.4)}
.pc i{display:flex;width:44px;height:44px;border-radius:50%;background:var(--soft);align-items:center;justify-content:center;font-style:normal;font-size:22px;margin-bottom:10px}
.pc b{display:block;margin-bottom:3px}.pc:nth-child(even) i{background:rgba(212,168,42,.3)}.how div:nth-child(even){border-color:var(--acc)}.how div:nth-child(even) em{color:var(--acc)}.pc span{font-size:13px;color:var(--mute)}
.how{display:grid;grid-template-columns:repeat(3,1fr);gap:12px;margin-top:14px}@media(max-width:700px){.how{grid-template-columns:1fr}}
.how div{border-left:3px solid var(--pri);padding:4px 0 4px 14px}.how em{font-family:Georgia,serif;font-size:30px;color:var(--pri);font-style:normal}
.band{background:var(--pri);color:#f3ecdd;border-bottom:8px solid #e8c85a;border-radius:18px;padding:26px;text-align:center;margin-top:18px}.band h2{color:#f3ecdd}.band .btn{background:#e8c85a;color:#2a2d17}
.leaf{display:inline-block;width:10px;height:10px;background:var(--acc);border-radius:2px 8px 2px 8px;margin-right:6px}
.logo{font-size:15px;letter-spacing:.14em;text-transform:uppercase;opacity:.85}
h1{font-family:Georgia,serif;font-size:clamp(30px,6vw,48px);margin:8px 0}
header p{max-width:560px;margin:0 auto;opacity:.92}
.flag{height:5px;background:linear-gradient(90deg,#d4a82a,#e8c85a,#5a6b22)}
main{max-width:860px;margin:-44px auto 40px;padding:0 16px}
.tabs{display:flex;gap:8px;margin-bottom:14px}
.tabs button{flex:1;padding:12px;border:1px solid var(--line);background:var(--card);color:var(--ink);border-radius:12px;font-weight:600;cursor:pointer;font-size:15px}
.tabs button.on{background:var(--pri);color:var(--card);border-color:var(--pri)}
.card{position:relative;background:linear-gradient(var(--card),var(--card)) padding-box,linear-gradient(125deg,#7d6e22,#f6efb8 22%,#b99a2e 45%,#fff3b0 60%,#8a7a2c 82%,#e8d27a) border-box;border:4px solid transparent;border-radius:18px;padding:20px;box-shadow:0 10px 30px rgba(60,70,20,.12)}
.card::before{content:'';position:absolute;inset:5px;border:1px solid rgba(90,107,34,.55);border-radius:12px;pointer-events:none}
h2{font-family:Georgia,serif;margin:0 0 4px;color:var(--pri)}.sub{color:var(--mute);margin:0 0 18px;font-size:14px}
.cats{display:grid;grid-template-columns:repeat(auto-fill,minmax(120px,1fr));gap:10px;margin-bottom:18px}
.cat{border:1.5px solid var(--line);border-radius:14px;padding:12px 6px;text-align:center;cursor:pointer;background:var(--bg);color:var(--ink);font-size:13px}
.cat span{display:block;font-size:26px}.cat.on{border-color:var(--pri);background:var(--soft);font-weight:600}
.grid{display:grid;grid-template-columns:1fr 1fr;gap:14px}@media(max-width:600px){.grid{grid-template-columns:1fr}}
label{font-size:13px;font-weight:600;display:block;margin-bottom:5px}
input,select,textarea{width:100%;padding:11px 12px;border:1px solid var(--line);border-radius:10px;background:var(--bg);color:var(--ink);font:inherit}
input:focus,select:focus,textarea:focus{outline:2px solid var(--pri);border-color:transparent}
.full{grid-column:1/-1}
.btn{border:0;border-radius:12px;padding:13px 20px;font-weight:700;font-size:15px;cursor:pointer;background:var(--acc);color:#2a2d17}
.btn.g{background:var(--pri);color:var(--card)}.btn.o{background:var(--card);color:var(--ink);border:1px solid var(--line)}
.row{display:flex;gap:10px;flex-wrap:wrap;align-items:center}
.hint{font-size:12px;color:var(--mute);margin-top:4px}
.route{background:var(--soft);border-radius:14px;padding:14px;margin:16px 0;display:none}
.route b{color:var(--pri)}
.item{border:1px solid #bfae5a;border-radius:14px;padding:14px;margin-bottom:10px;background:var(--bg);box-shadow:inset 0 0 0 3px var(--card),inset 0 0 0 4px rgba(90,107,34,.4)}
.badge{display:inline-block;padding:2px 10px;border-radius:99px;font-size:12px;font-weight:700;background:#fde9d2;color:#9a5300}
.badge.p{background:#dcecff;color:#1d4f91}.badge.r{background:#d9f3e4;color:#14703a}
.steps{display:flex;gap:6px;margin-top:10px}.steps i{flex:1;height:5px;border-radius:9px;background:var(--line)}.steps i.d{background:var(--pri)}
.stats{display:grid;grid-template-columns:repeat(3,1fr);gap:10px;margin-bottom:14px}
.stat{text-align:center;padding:12px;border-radius:14px;background:var(--soft)}.stat:nth-child(even){background:rgba(212,168,42,.25)}.stat b{font-size:24px;color:var(--pri);display:block}
.ok{text-align:center;padding:10px 0}.ok .tick{font-size:54px}
#prev{max-width:160px;border-radius:10px;margin-top:8px;display:none}
footer{text-align:center;color:var(--mute);font-size:12px;padding:0 16px 30px}
.hide{display:none}
#map{height:340px;border-radius:14px;border:1px solid var(--line);margin-top:12px;isolation:isolate;position:relative}
.leaflet-pane,.leaflet-tile,.leaflet-marker-icon,.leaflet-layer,.leaflet-tile-container{position:absolute;left:0;top:0}.leaflet-container{overflow:hidden;background:#d9d3bf;touch-action:none}.leaflet-tile{visibility:hidden}.leaflet-tile-loaded{visibility:inherit}.leaflet-zoom-animated{transform-origin:0 0}.leaflet-tile-pane{z-index:200}.leaflet-overlay-pane{z-index:400}.leaflet-overlay-pane svg{position:absolute}.leaflet-marker-pane{z-index:600}.leaflet-top,.leaflet-bottom{position:absolute;z-index:1000;pointer-events:none}.leaflet-top{top:0}.leaflet-right{right:0}.leaflet-bottom{bottom:0}.leaflet-left{left:0}.leaflet-control{position:relative;z-index:800;pointer-events:auto;float:left;clear:both;margin:10px}.leaflet-right .leaflet-control{float:right}.leaflet-control-zoom a{display:block;width:30px;height:30px;line-height:30px;text-align:center;background:#fff;color:#222;text-decoration:none;font-weight:700;border-bottom:1px solid #ccc}.leaflet-control-attribution{font-size:10px;background:rgba(255,255,255,.75);color:#333;padding:0 5px;margin:0}.pin{font-size:30px;line-height:1;filter:drop-shadow(0 2px 2px rgba(0,0,0,.4))}
</style>
</head>
<body>
<div class="flag"></div>
<header>
  <div class='brand'><svg width='46' height='46' viewBox='0 0 48 48' aria-hidden='true'><defs><linearGradient id='gl' x1='0' y1='0' x2='1' y2='1'><stop offset='0' stop-color='#fff3b0'/><stop offset='.5' stop-color='#d4a82a'/><stop offset='1' stop-color='#8a7a2c'/></linearGradient></defs><circle cx='24' cy='24' r='23' fill='url(#gl)'/><circle cx='24' cy='24' r='20' fill='#46521a'/><circle cx='24' cy='24' r='17.500' fill='none' stroke='url(#gl)' stroke-width='.8'/><path d='M24 8c-4.600 0-8.200 3.500-8.200 8 0 6 8.200 14 8.200 14s8.200-8 8.200-14c0-4.500-3.600-8-8.200-8z' fill='url(#gl)'/><circle cx='24' cy='16' r='3.200' fill='#46521a'/><path d='M12 38v-3h3v-3h3v3h2v-5h3v5h2v-3h3v3h2v-2h3v5z' fill='url(#gl)'/></svg>Fix My City<small>Citizen Action · India</small><button id='thm' onclick='toggleTheme()' title='Switch light / dark' style='background:rgba(255,255,255,.15);border:1px solid rgba(255,255,255,.4);color:#fff;border-radius:10px;padding:6px 10px;cursor:pointer;font-size:16px'>🌓</button></div>
</header>
<main>
  <div class="tabs">
    <button id='t0' class='on' onclick='tab(0)'>🏠 Home</button><button id='t1' onclick='tab(1)'>📝 Report</button>
    <button id="t2" onclick="tab(2)">📍 My complaints</button>
  </div>

  <section id='v0'>
<div class='card hero'><div><span class='tag'><i class='leaf'></i>Citizen Action Platform</span><h1>Your street. Your voice. Fixed.</h1><p>Fix My City connects everyday citizens with their local municipal body. Report a civic problem in under a minute and we route it to the nearest authority, with a complaint ID you can follow up on.</p><div class='row'><button class='btn g' onclick='tab(1)'>Report a problem →</button><button class='btn o' onclick="document.getElementById('how').scrollIntoView({behavior:'smooth'})">How it works</button></div></div>
<svg viewBox='0 0 520 330' role='img' aria-label='Illustration of a tidy Indian city street'><defs><pattern id='w' width='14' height='18' patternUnits='userSpaceOnUse'><rect x='3' y='4' width='7' height='9' fill='#f3ecdd' opacity='.8'/></pattern><g id='bl'><rect x='50' y='130' width='62' height='130'/><rect x='122' y='86' width='72' height='174'/><rect x='204' y='152' width='56' height='108'/><rect x='270' y='106' width='68' height='154'/><rect x='348' y='164' width='64' height='96'/></g></defs><rect width='520' height='330' fill='#efe3c8'/><circle cx='420' cy='72' r='36' fill='#e6bf4a'/><path d='M0 238Q130 178 260 226T520 206V330H0z' fill='#c9cf9a'/><use href='#bl' fill='#56632a'/><use href='#bl' fill='url(#w)'/><rect y='258' width='520' height='72' fill='#4b4a3a'/><path d='M0 294h520' stroke='#e9dfc2' stroke-width='3' stroke-dasharray='22 16'/><g><rect x='440' y='206' width='7' height='56' fill='#6b4f2a'/><circle cx='443' cy='196' r='30' fill='#7d8a3a'/><rect x='20' y='216' width='7' height='46' fill='#6b4f2a'/><circle cx='23' cy='208' r='24' fill='#8a9a46'/></g><g transform='translate(236 20)'><path d='M24 0C11 0 1 10 1 23c0 17 23 42 23 42s23-25 23-42C47 10 37 0 24 0z' fill='#d4a82a'/><circle cx='24' cy='23' r='11' fill='#f3ecdd'/><path d='M18 23l5 5 9-10' stroke='#56632a' stroke-width='3.500' fill='none' stroke-linecap='round' stroke-linejoin='round'/></g></svg></div>
<div class='stats' style='margin-top:14px'><div class='stat'><b>40+</b>Municipal bodies</div><div class='stat'><b>10</b>Problem types</div><div class='stat'><b>60 sec</b>To report</div></div>
<div class='card sec'><span class='tag'><i class='leaf'></i>About us</span><h2>Why we exist</h2><p class='sub' style='font-size:15px'>Potholes, overflowing garbage, dark streetlights and leaking pipes are part of daily life in many Indian neighbourhoods. The hard part is not noticing them, it is knowing who to tell and how. Fix My City gives every citizen a simple, single place to raise a problem, pick the right municipal authority, and keep a record of what they reported. Our aim is cleaner, safer and better-maintained cities, one complaint at a time.</p></div>
<div class='card sec'><span class='tag'><i class='leaf'></i>What we solve</span><h2>Problems we help you report</h2><div class='pgrid'><div class='pc'><i>🕳️</i><b>Roads &amp; potholes</b><span>Damaged roads, broken footpaths, open manholes.</span></div><div class='pc'><i>🗑️</i><b>Garbage &amp; sanitation</b><span>Uncollected waste, dumping, dirty public toilets.</span></div><div class='pc'><i>💧</i><b>Water supply</b><span>No water, low pressure, pipe leakage.</span></div><div class='pc'><i>💡</i><b>Streetlights</b><span>Dark lanes and faulty lights that put people at risk.</span></div><div class='pc'><i>🌊</i><b>Drainage &amp; sewage</b><span>Choked drains, waterlogging, sewage overflow.</span></div><div class='pc'><i>🌳</i><b>Parks &amp; trees</b><span>Unkept gardens, fallen or dangerous trees.</span></div><div class='pc'><i>🔊</i><b>Noise &amp; pollution</b><span>Loud disturbances, burning waste, dust and smoke.</span></div><div class='pc'><i>🐕</i><b>Stray animals</b><span>Stray dog and cattle issues on public roads.</span></div></div></div>
<div class='card sec' id='how'><span class='tag'><i class='leaf'></i>How it works</span><h2>Three simple steps</h2><div class='how'><div><em>1</em><br><b>Describe it</b><br><span class='hint'>Pick a category, add details and an optional photo.</span></div><div><em>2</em><br><b>We find your authority</b><br><span class='hint'>Share your location or choose your city and we match the nearest municipal body.</span></div><div><em>3</em><br><b>Send &amp; track</b><br><span class='hint'>Send it by email or WhatsApp and follow its progress with your complaint ID.</span></div></div></div>
<div class='card sec'><span class='tag'><i class='leaf'></i>In an emergency</span><h2>National helplines</h2><p class='sub'>Civic complaints are not for emergencies. In danger, call these instead.</p><div class='pgrid'><div class='pc'><i>🚨</i><b>112</b><span>All-in-one emergency number</span></div><div class='pc'><i>👮</i><b>100</b><span>Police</span></div><div class='pc'><i>🚒</i><b>101</b><span>Fire brigade</span></div><div class='pc'><i>🚑</i><b>108</b><span>Ambulance (most states)</span></div><div class='pc'><i>👩</i><b>181</b><span>Women helpline</span></div><div class='pc'><i>🧒</i><b>1098</b><span>Childline</span></div></div></div>
<div class='band'><h2>See something that needs fixing?</h2><p style='opacity:.9;margin:0 0 14px'>It takes about a minute, and it makes your area better for everyone.</p><button class='btn' onclick='tab(1)'>Report a problem now →</button></div>
</section>

<section id="v1" class="card hide">
    <div id="formBox">
      <h2>What's the problem?</h2><p class="sub">Choose a category, then tell us where and who you are.</p>
      <div class="cats" id="cats"></div>
      <div class="grid">
        <div class="full"><label>Describe the issue *</label><textarea id="desc" rows="3" placeholder="e.g. Large pothole near the bus stop, causing accidents"></textarea></div>
        <div class="full"><label>How urgent is it?</label><select id="urg"><option>Normal</option><option>Urgent</option><option>Dangerous – needs action now</option></select></div>
        <div class="full row"><button class="btn o" type="button" onclick="dictate()">🎤 Speak instead of typing</button><label style="margin:0;font-weight:500"><input type="checkbox" id="anon" style="width:auto"> Hide my phone number in the message</label></div>
        <div class="full"><label>Photo (optional)</label><input type="file" id="photo" accept="image/*"><img id="prev" alt="preview"></div>
        <div><label>Your name *</label><input id="name" placeholder="Full name"></div>
        <div><label>Mobile number *</label><input id="phone" inputmode="numeric" maxlength="10" placeholder="10-digit number"></div>
        <div class="full"><label>Email (optional)</label><input id="email" type="email" placeholder="you@example.com"></div>
        <div><label>State *</label><select id="state"></select></div>
        <div><label>City / Town *</label><select id="city"></select></div>
        <div><label>Area / Locality *</label><input id="area" placeholder="Colony, street, landmark"></div>
        <div><label>PIN code *</label><input id="pin" inputmode="numeric" maxlength="6" placeholder="6-digit PIN"></div>
      </div>
      <div class="row" style="margin-top:14px">
        <button class="btn g" id="locBtn" onclick="locate()">📡 Start live location</button>
        <span class="hint" id="locMsg">Auto-detects the nearest municipal body anywhere in India.</span>
      </div>
      <div id='map' aria-label='World map'></div><p class='hint'>🌍 Live world map: tap anywhere to drop a pin, drag the pin to fine-tune it, or start live location to follow you. Your pin picks the nearest municipal body.</p>
      <div class="route" id="route"></div>
      <div class="row" style="margin-top:16px"><button class="btn" onclick="submitC()">Submit complaint →</button></div>
    </div>
    <div id="doneBox" class="hide"></div>
  </section>

  <section id="v2" class="card hide">
    <h2>My complaints</h2><p class="sub">Saved on this device. Status updates as the municipal body responds.</p>
    <div class="stats"><div class="stat"><b id="s1">0</b>Total</div><div class="stat"><b id="s2">0</b>In progress</div><div class="stat"><b id="s3">0</b>Resolved</div></div>
    <div id="ins"></div>
    <div class="row" style="margin:12px 0"><input id="q" placeholder="🔎 Search by ID, area or problem" oninput="q=this.value.toLowerCase();render()" style="flex:1;min-width:180px"><select id="flt" onchange="flt=this.value;render()" style="width:auto"><option>All</option><option>Submitted</option><option>Forwarded</option><option>In progress</option><option>Resolved</option></select></div>
    <div id="list"></div>
  </section>
</main>
<footer>Fix My City · Built for every Indian neighbourhood · Emergency? Dial 112</footer>

<script>
const CATS=[["🕳️","Potholes / Roads"],["🗑️","Garbage"],["💧","Water supply"],["💡","Streetlight"],["🌊","Drainage / Sewage"],["🚰","Water leakage"],["🌳","Parks / Trees"],["🔊","Noise / Pollution"],["🐕","Stray animals"],["📌","Other"]];
/* Municipal bodies: [name, state, lat, lng] */
const M=[
["Brihanmumbai Municipal Corporation","Maharashtra",19.076,72.8777],["Pune Municipal Corporation","Maharashtra",18.5204,73.8567],["Nashik Municipal Corporation","Maharashtra",19.9975,73.7898],["Nagpur Municipal Corporation","Maharashtra",21.1458,79.0882],["Thane Municipal Corporation","Maharashtra",19.2183,72.9781],["Aurangabad Municipal Corporation","Maharashtra",19.8762,75.3433],
["Municipal Corporation of Delhi","Delhi",28.6139,77.209],["Gurugram Municipal Corporation","Haryana",28.4595,77.0266],["Greater Bengaluru Authority (BBMP)","Karnataka",12.9716,77.5946],["Mysuru City Corporation","Karnataka",12.2958,76.6394],["Greater Chennai Corporation","Tamil Nadu",13.0827,80.2707],["Coimbatore City Municipal Corporation","Tamil Nadu",11.0168,76.9558],
["Greater Hyderabad Municipal Corporation","Telangana",17.385,78.4867],["Greater Visakhapatnam Municipal Corporation","Andhra Pradesh",17.6868,83.2185],["Kolkata Municipal Corporation","West Bengal",22.5726,88.3639],["Ahmedabad Municipal Corporation","Gujarat",23.0225,72.5714],["Surat Municipal Corporation","Gujarat",21.1702,72.8311],["Vadodara Municipal Corporation","Gujarat",22.3072,73.1812],
["Jaipur Municipal Corporation","Rajasthan",26.9124,75.7873],["Jodhpur Municipal Corporation","Rajasthan",26.2389,73.0243],["Lucknow Municipal Corporation","Uttar Pradesh",26.8467,80.9462],["Kanpur Municipal Corporation","Uttar Pradesh",26.4499,80.3319],["Varanasi Municipal Corporation","Uttar Pradesh",25.3176,82.9739],["Noida Authority","Uttar Pradesh",28.5355,77.391],
["Bhopal Municipal Corporation","Madhya Pradesh",23.2599,77.4126],["Indore Municipal Corporation","Madhya Pradesh",22.7196,75.8577],["Patna Municipal Corporation","Bihar",25.5941,85.1376],["Ranchi Municipal Corporation","Jharkhand",23.3441,85.3096],["Bhubaneswar Municipal Corporation","Odisha",20.2961,85.8245],["Raipur Municipal Corporation","Chhattisgarh",21.2514,81.6296],
["Chandigarh Municipal Corporation","Chandigarh",30.7333,76.7794],["Ludhiana Municipal Corporation","Punjab",30.901,75.8573],["Amritsar Municipal Corporation","Punjab",31.634,74.8723],["Dehradun Municipal Corporation","Uttarakhand",30.3165,78.0322],["Shimla Municipal Corporation","Himachal Pradesh",31.1048,77.1734],["Srinagar Municipal Corporation","Jammu & Kashmir",34.0837,74.7973],
["Guwahati Municipal Corporation","Assam",26.1445,91.7362],["Thiruvananthapuram Corporation","Kerala",8.5241,76.9366],["Kochi Municipal Corporation","Kerala",9.9312,76.2673],["Kozhikode Corporation","Kerala",11.2588,75.7804],["Panaji Corporation (CCP)","Goa",15.4909,73.8278],["Imphal Municipal Corporation","Manipur",24.817,93.9368]
];
let cat=null,found=null,pic="";
const $=id=>document.getElementById(id);
const states=[...new Set(M.map(m=>m[1]))].sort();
$("cats").innerHTML=CATS.map((c,i)=>`<div class="cat" onclick="pick(${i})" id="c${i}"><span>${c[0]}</span>${c[1]}</div>`).join("");
$("state").innerHTML='<option value="">Select state</option>'+states.map(s=>`<option>${s}</option>`).join("");
$("state").onchange=()=>{const s=$("state").value;$("city").innerHTML='<option value="">Select city</option>'+M.filter(m=>m[1]==s).map(m=>`<option value="${M.indexOf(m)}">${m[0].replace(/ (Municipal )?Corporation.*|Authority.*/,"")}</option>`).join("");found=null;$("route").style.display="none"};
$("city").onchange=()=>{const i=$("city").value;if(i!=="")setRoute(M[i],null)};
$("photo").onchange=e=>{const f=e.target.files[0];if(!f)return;const r=new FileReader();r.onload=()=>{pic=r.result;$("prev").src=pic;$("prev").style.display="block"};r.readAsDataURL(f)};
function pick(i){cat=i;document.querySelectorAll(".cat").forEach((e,j)=>e.classList.toggle("on",j==i))}
function tab(n){[0,1,2].forEach(i=>{$("v"+i).classList.toggle("hide",n!=i);$("t"+i).classList.toggle("on",n==i)});if(n==2)render();window.scrollTo({top:0,behavior:"smooth"})}
function dist(a,b,c,d){const R=6371,t=x=>x*Math.PI/180,h=Math.sin(t(c-a)/2)**2+Math.cos(t(a))*Math.cos(t(c))*Math.sin(t(d-b)/2)**2;return 2*R*Math.asin(Math.sqrt(h))}
function setRoute(m,km){found=m;const r=$("route");r.style.display="block";r.innerHTML=`🏛️ Your complaint will be routed to <b>${m[0]}</b>, ${m[1]}${km!=null?` — about ${Math.round(km)} km from you`:""}.`}
function locate(){
  if(!navigator.geolocation){$("locMsg").textContent="Location isn't available on this device. Pick your state and city instead.";return}
  $("locMsg").textContent="Finding the nearest municipal body…";
  navigator.geolocation.getCurrentPosition(p=>{
    let best=null,bd=1e9;M.forEach(m=>{const d=dist(p.coords.latitude,p.coords.longitude,m[2],m[3]);if(d<bd){bd=d;best=m}});
    $("state").value=best[1];$("state").onchange();$("city").value=M.indexOf(best);setRoute(best,bd);
    $("locMsg").textContent="Location detected ✓ ("+p.coords.latitude.toFixed(3)+", "+p.coords.longitude.toFixed(3)+")";
    window._pos=[p.coords.latitude,p.coords.longitude];
  },()=>{$("locMsg").textContent="Couldn't get location. Please choose your state and city."},{timeout:10000})
}
function get(){try{return JSON.parse(localStorage.getItem("fmc")||"[]")}catch(e){return[]}}
function save(a){try{localStorage.setItem("fmc",JSON.stringify(a))}catch(e){}}
function submitC(){
  const v=id=>$(id).value.trim();
  if(cat===null)return alert("Please choose a problem category.");
  if(!v("desc"))return alert("Please describe the problem.");
  if(!v("name"))return alert("Please enter your name.");
  if(!/^[6-9]\d{9}$/.test(v("phone")))return alert("Enter a valid 10-digit Indian mobile number.");
  if(v("email")&&!/^\S+@\S+\.\S+$/.test(v("email")))return alert("Enter a valid email or leave it blank.");
  if(!found)return alert("Please pick your state and city, or use your current location.");
  if(!v("area"))return alert("Please enter your area / locality.");
  if(!/^\d{6}$/.test(v("pin")))return alert("Enter a valid 6-digit PIN code.");
  const id="FMC-"+Date.now().toString(36).toUpperCase().slice(-6);
  const c={id,cat:CATS[cat][1],icon:CATS[cat][0],desc:v("desc"),name:v("name"),phone:v("phone"),email:v("email"),area:v("area"),pin:v("pin"),to:found[0],state:found[1],pos:window._pos||null,date:Date.now(),stage:0,urg:$('urg').value.split(' ')[0],anon:$('anon').checked,pic:pic};
  const a=get();a.unshift(c);save(a);done(c)
}
function text(c){return `Complaint ID: ${c.id}\nTo: ${c.to}\nCategory: ${c.cat}\nIssue: ${c.desc}\nLocation: ${c.area}, PIN ${c.pin}, ${c.state}${c.pos?`\nMap: https://maps.google.com/?q=${c.pos[0]},${c.pos[1]}`:""}\nUrgency: ${c.urg||"Normal"}\nComplainant: ${c.name}${c.anon?"":", "+c.phone}${c.email?", "+c.email:""}\nKindly look into this at the earliest.`}
function done(c){
  $("formBox").classList.add("hide");const d=$("doneBox");d.classList.remove("hide");
  const t=encodeURIComponent(text(c));
  d.innerHTML=`<div class="ok"><div class="tick">✅</div><h2>Complaint registered</h2><p class="sub">ID <b>${c.id}</b> · routed to <b>${c.to}</b></p></div>
  <pre style="white-space:pre-wrap;background:var(--bg);border:1px solid var(--line);border-radius:12px;padding:14px;font-size:13px">${esc(text(c))}</pre>
  <p class="hint">Send it to the municipal office through any channel below. Keep your ID for follow-up.</p>
  <div class="row" style="margin-top:10px"><a class="btn g" style="text-decoration:none" href="mailto:?subject=${encodeURIComponent("Civic complaint "+c.id+" – "+c.cat)}&body=${t}">✉️ Email it</a>
  <a class="btn g" style="text-decoration:none" target="_blank" href="https://wa.me/?text=${t}">💬 WhatsApp</a>
  <button class="btn o" onclick="navigator.clipboard&&navigator.clipboard.writeText(${esc(JSON.stringify(text(c))).replace(/'/g,"&#39;")}).then(()=>this.textContent='Copied ✓')">📋 Copy</button>
  <button class="btn" onclick="again()">+ New complaint</button></div>`
}
function again(){$("doneBox").classList.add("hide");$("formBox").classList.remove("hide");["desc","name","phone","email","area","pin"].forEach(i=>$(i).value="");cat=null;pic="";$("prev").style.display="none";$("photo").value="";$("anon").checked=false;$("urg").selectedIndex=0;document.querySelectorAll(".cat").forEach(e=>e.classList.remove("on"));window.scrollTo(0,0)}
function esc(s){return String(s).replace(/[&<>"]/g,m=>({"&":"&amp;","<":"&lt;",">":"&gt;",'"':"&quot;"}[m]))}
const ST=[["Submitted","",0],["Forwarded","p",1],["In progress","p",2],["Resolved","r",3]];
function render(){
  const a=get();$("s1").textContent=a.length;$("s2").textContent=a.filter(x=>x.stage>0&&x.stage<3).length;$("s3").textContent=a.filter(x=>x.stage==3).length;
  $("list").innerHTML=a.length?a.map(c=>`<div class="item"><div class="row" style="justify-content:space-between"><b>${c.icon} ${esc(c.cat)}</b><span class="badge ${ST[c.stage][1]}">${ST[c.stage][0]}</span></div>
  <div style="margin:6px 0;font-size:14px">${esc(c.desc)}</div><div class="hint">${esc(c.id)} · ${esc(c.area)}, ${esc(c.state)} · ${esc(c.to)} · ${new Date(c.date).toLocaleDateString("en-IN")}</div>
  <div class="steps">${[0,1,2,3].map(i=>`<i class="${i<=c.stage?"d":""}"></i>`).join("")}</div>
  <div class="row" style="margin-top:10px"><button class="btn o" onclick="adv('${c.id}')">Update status</button><button class="btn o" onclick="del('${c.id}')">Delete</button></div></div>`).join(""):'<p class="sub">No complaints yet. Report your first problem to get started.</p>'
}
function adv(id){const a=get();const c=a.find(x=>x.id==id);if(c&&c.stage<3)c.stage++;save(a);render()}
function del(id){save(get().filter(x=>x.id!=id));render()}
</script>
<script>
let map,mk,acc,wid=null;
const pinIcon=()=>L.divIcon({className:'',html:"<div class='pin'>📍</div>",iconSize:[30,30],iconAnchor:[15,30]});
function initMap(){
  if(map)return;
  if(typeof L==='undefined'){$('map').innerHTML='<p class="hint" style="padding:20px">The map library could not load. Check your internet connection, or choose your state and city above.</p>';return}
  map=L.map('map',{minZoom:2,worldCopyJump:true}).setView([20.6,78.9],4);
  L.tileLayer('https://tile.openstreetmap.org/{z}/{x}/{y}.png',{maxZoom:19,attribution:'© OpenStreetMap contributors'}).addTo(map);
  map.on('click',e=>setPin(e.latlng.lat,e.latlng.lng,false));
  get().forEach(c=>{if(c.pos)L.circleMarker(c.pos,{radius:6,color:'#56632a',fillColor:'#d4a82a',fillOpacity:.9}).addTo(map).bindTooltip(c.id+' · '+c.cat)});
}
function setPin(lat,lng,fly,accuracy){
  window._pos=[lat,lng];
  if(!mk){mk=L.marker([lat,lng],{icon:pinIcon(),draggable:true}).addTo(map);mk.on('dragend',()=>{const p=mk.getLatLng();setPin(p.lat,p.lng,false)})}else mk.setLatLng([lat,lng]);
  if(accuracy){if(!acc)acc=L.circle([lat,lng],{radius:accuracy,color:'#56632a',weight:1,fillOpacity:.12}).addTo(map);else acc.setLatLng([lat,lng]).setRadius(accuracy)}else if(acc){map.removeLayer(acc);acc=null}
  if(fly)map.setView([lat,lng],Math.max(map.getZoom(),16));
  let best=null,bd=1e9;M.forEach(m=>{const d=dist(lat,lng,m[2],m[3]);if(d<bd){bd=d;best=m}});
  $('state').value=best[1];$('state').onchange();$('city').value=M.indexOf(best);setRoute(best,bd);
  $('locMsg').textContent='Pinned at '+lat.toFixed(5)+', '+lng.toFixed(5)+(accuracy?' (±'+Math.round(accuracy)+' m)':'');
}
function locate(){
  initMap();if(!map)return;
  if(wid!==null){navigator.geolocation.clearWatch(wid);wid=null;$('locBtn').textContent='📡 Start live location';$('locMsg').textContent='Live tracking stopped. Your pin stays where it is.';return}
  if(!navigator.geolocation){$('locMsg').textContent='Location is not available here. Tap the map to drop a pin instead.';return}
  $('locMsg').textContent='Getting your live location…';let first=true;
  wid=navigator.geolocation.watchPosition(p=>{setPin(p.coords.latitude,p.coords.longitude,first,p.coords.accuracy);first=false;$('locBtn').textContent='⏹ Stop live location'},()=>{wid=null;$('locMsg').textContent='Could not get your location. Allow location access, or tap the map to drop a pin.'},{enableHighAccuracy:true,maximumAge:5000,timeout:20000});
}
let flt='All',q='';
function toggleTheme(){const r=document.documentElement;const d=r.dataset.theme?r.dataset.theme==='dark':matchMedia('(prefers-color-scheme:dark)').matches;r.dataset.theme=d?'light':'dark'}
function dictate(){const S=window.SpeechRecognition||window.webkitSpeechRecognition;if(!S)return alert('Voice typing is not supported in this browser. Try Chrome.');const r=new S();r.lang='en-IN';r.onresult=e=>{$('desc').value=($('desc').value+' '+e.results[0][0].transcript).trim()};r.onerror=()=>alert('Could not hear you. Please allow microphone access and try again.');r.start()}
$('photo').onchange=e=>{const f=e.target.files[0];if(!f)return;const r=new FileReader();r.onload=()=>{const im=new Image();im.onload=()=>{const s=Math.min(1,320/Math.max(im.width,im.height)),cv=document.createElement('canvas');cv.width=im.width*s;cv.height=im.height*s;cv.getContext('2d').drawImage(im,0,0,cv.width,cv.height);pic=cv.toDataURL('image/jpeg',.6);$('prev').src=pic;$('prev').style.display='block'};im.src=r.result};r.readAsDataURL(f)};
function remind(id){const c=get().find(x=>x.id==id);if(!c)return;const d=Math.floor((Date.now()-c.date)/864e5);const b='Reminder: complaint '+c.id+' ('+c.cat+' at '+c.area+', '+c.state+') was filed '+d+' day(s) ago and is still pending. Kindly update the status.';location.href='mailto:?subject='+encodeURIComponent('Reminder – complaint '+c.id)+'&body='+encodeURIComponent(b)}
function render(){
  const all=get();$('s1').textContent=all.length;$('s2').textContent=all.filter(x=>x.stage>0&&x.stage<3).length;$('s3').textContent=all.filter(x=>x.stage==3).length;
  const cnt={};all.forEach(c=>cnt[c.cat]=(cnt[c.cat]||0)+1);const mx=Math.max(1,...Object.values(cnt));
  $('ins').innerHTML=all.length?'<div class="item"><b>📊 Your reports by category</b>'+Object.entries(cnt).map(([k,v])=>`<div style="display:flex;align-items:center;gap:8px;margin-top:6px;font-size:13px"><span style="width:130px">${esc(k)}</span><i style="height:8px;border-radius:9px;background:linear-gradient(90deg,var(--pri),var(--acc));width:${v/mx*50}%"></i><b>${v}</b></div>`).join('')+'</div>':'';
  const a=all.filter(c=>(flt=='All'||ST[c.stage][0]==flt)&&(!q||(c.id+c.desc+c.cat+c.area).toLowerCase().includes(q)));
  $('list').innerHTML=a.length?a.map(c=>{const d=Math.floor((Date.now()-c.date)/864e5),hot=c.urg=='Dangerous',img=c.pic?`<img src="${c.pic}" alt="" style="width:64px;height:64px;object-fit:cover;border-radius:10px;float:right;margin-left:10px">`:'';return `<div class="item">${img}<div class="row" style="justify-content:space-between"><b>${c.icon} ${esc(c.cat)}</b><span class="badge ${ST[c.stage][1]}">${ST[c.stage][0]}</span></div>
  <div style="margin:6px 0;font-size:14px">${esc(c.desc)}</div><div class="hint">${esc(c.id)} · ${esc(c.area)}, ${esc(c.state)} · ${esc(c.to)} · ${new Date(c.date).toLocaleDateString('en-IN')}</div>
  <div class="hint"><span class="badge" style="${hot?'background:#fbd6d2;color:#9b1c10':''}">${esc(c.urg||'Normal')}</span> ${c.stage<3?'⏳ Pending '+d+' day'+(d==1?'':'s'):'✅ Closed'}</div>
  <div class="steps">${[0,1,2,3].map(i=>`<i class="${i<=c.stage?'d':''}"></i>`).join('')}</div>
  <div class="row" style="margin-top:10px"><button class="btn o" onclick="adv('${c.id}')">Update status</button>${c.stage<3?`<button class="btn o" onclick="remind('${c.id}')">⏰ Send reminder</button>`:''}<button class="btn o" onclick="del('${c.id}')">Delete</button></div></div>`}).join(''):'<p class="sub">'+(all.length?'No complaints match your search.':'No complaints yet. Report your first problem to get started.')+'</p>';
}
const _tab=tab;window.tab=function(n){_tab(n);if(n==1){initMap();setTimeout(()=>map&&map.invalidateSize(),200)}};
</script>
</body>
</html>
