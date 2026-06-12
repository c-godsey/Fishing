<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Drift — NorCal Fly Fishing Intel</title>
<link href="https://fonts.googleapis.com/css2?family=Playfair+Display:ital,wght@0,700;1,400&family=IBM+Plex+Mono:wght@400;500&family=Inter:wght@400;500&display=swap" rel="stylesheet">
<style>
  *, *::before, *::after { box-sizing: border-box; margin: 0; padding: 0; }
  :root {
    --slate:    #1e2b30;
    --water:    #2e4a52;
    --foam:     #d8e4e0;
    --moss:     #4a6741;
    --amber:    #c8874a;
    --paper:    #f0ece4;
    --mist:     #8aa8a4;
    --ink:      #111a1c;
    --light-bg: #e8f0ee;
    --custom:   #7a4a8a;
  }
  body { background:var(--paper); color:var(--ink); font-family:'Inter',sans-serif; font-size:15px; line-height:1.6; min-height:100vh; }

  header { background:var(--slate); color:var(--foam); padding:18px 28px; display:flex; align-items:center; justify-content:space-between; border-bottom:3px solid var(--amber); }
  .logo { font-family:'Playfair Display',serif; font-size:2rem; letter-spacing:.04em; color:#fff; }
  .logo span { color:var(--amber); font-style:italic; }
  .tagline { font-family:'IBM Plex Mono',monospace; font-size:.7rem; color:var(--mist); text-transform:uppercase; letter-spacing:.15em; }

  .river-bar { background:var(--water); padding:12px 28px; display:flex; align-items:center; gap:10px; flex-wrap:wrap; }
  .river-bar label { font-family:'IBM Plex Mono',monospace; font-size:.72rem; color:var(--foam); text-transform:uppercase; letter-spacing:.1em; white-space:nowrap; }
  .river-btn { background:transparent; border:1px solid var(--mist); color:var(--foam); font-family:'IBM Plex Mono',monospace; font-size:.72rem; padding:5px 13px; border-radius:2px; cursor:pointer; transition:all .15s; white-space:nowrap; }
  .river-btn:hover, .river-btn.active { background:var(--amber); border-color:var(--amber); color:var(--ink); }

  main { max-width:1100px; margin:0 auto; padding:28px 20px 60px; display:grid; grid-template-columns:1fr 340px; gap:28px; }
  @media(max-width:780px){ main{ grid-template-columns:1fr; } }

  .section-label { font-family:'IBM Plex Mono',monospace; font-size:.65rem; text-transform:uppercase; letter-spacing:.18em; color:var(--mist); margin-bottom:10px; }

  /* Spot cards */
  .spots-grid { display:flex; flex-direction:column; gap:16px; }
  .spot-card { background:#fff; border:1px solid #d0d9d6; border-left:4px solid var(--moss); padding:18px 20px; cursor:pointer; transition:border-color .15s, box-shadow .15s; }
  .spot-card:hover { border-left-color:var(--amber); box-shadow:0 2px 10px rgba(0,0,0,.07); }
  .spot-card.selected { border-left-color:var(--amber); background:#fffdf8; }
  .spot-card.custom-card { border-left-color:var(--custom); }
  .spot-card.custom-card:hover { border-left-color:var(--amber); }

  .spot-header { display:flex; justify-content:space-between; align-items:flex-start; margin-bottom:6px; gap:8px; }
  .spot-name { font-family:'Playfair Display',serif; font-size:1.1rem; font-weight:700; color:var(--slate); }
  .spot-type { font-family:'IBM Plex Mono',monospace; font-size:.62rem; text-transform:uppercase; letter-spacing:.1em; color:#fff; background:var(--moss); padding:2px 8px; border-radius:2px; white-space:nowrap; flex-shrink:0; }
  .spot-type.euro { background:var(--water); }
  .spot-type.custom { background:var(--custom); }
  .spot-desc { font-size:.88rem; color:#4a5a58; margin-bottom:10px; }
  .spot-meta { display:flex; gap:16px; flex-wrap:wrap; margin-bottom:10px; }
  .meta-item { font-family:'IBM Plex Mono',monospace; font-size:.7rem; color:var(--mist); }
  .meta-item strong { color:var(--ink); }
  .access-row { display:flex; align-items:flex-start; gap:8px; background:#eef4f2; border:1px solid #d4e0dc; border-radius:3px; padding:8px 11px; margin-top:4px; margin-bottom:10px; font-size:.8rem; color:#3a4a48; }
  .access-icon { flex-shrink:0; font-size:.95rem; line-height:1.4; }
  .access-row strong { color:var(--slate); font-family:'IBM Plex Mono',monospace; font-size:.68rem; text-transform:uppercase; letter-spacing:.06em; }
  .spot-details { margin-bottom:10px; border-top:1px dashed #d0d9d6; padding-top:8px; }
  .spot-details summary { font-family:'IBM Plex Mono',monospace; font-size:.66rem; text-transform:uppercase; letter-spacing:.08em; color:var(--water); cursor:pointer; padding:4px 0; outline:none; user-select:none; }
  .spot-details summary:hover { color:var(--amber); }
  .spot-details[open] summary { color:var(--amber); margin-bottom:6px; }
  .detail-grid { display:flex; flex-direction:column; gap:9px; padding:6px 0 4px; }
  .detail-item { display:flex; flex-direction:column; gap:2px; font-size:.82rem; color:#3f4f4d; line-height:1.5; }
  .detail-key { font-family:'IBM Plex Mono',monospace; font-size:.63rem; text-transform:uppercase; letter-spacing:.07em; color:var(--mist); }
  .detail-nav-btn { margin-top:10px; width:100%; background:var(--water); color:var(--foam); border:none; font-family:'IBM Plex Mono',monospace; font-size:.68rem; text-transform:uppercase; letter-spacing:.07em; padding:9px 12px; border-radius:2px; cursor:pointer; transition:opacity .15s; }
  .detail-nav-btn:hover { opacity:.85; }

  /* Map links */
  .map-links { display:flex; gap:8px; flex-wrap:wrap; margin-top:4px; }
  .map-btn { display:inline-flex; align-items:center; gap:5px; font-family:'IBM Plex Mono',monospace; font-size:.65rem; text-transform:uppercase; letter-spacing:.07em; padding:4px 10px; border-radius:2px; text-decoration:none; border:1px solid; cursor:pointer; transition:all .15s; white-space:nowrap; }
  .map-btn-gmaps { color:#1a6b3c; border-color:#1a6b3c; background:transparent; }
  .map-btn-gmaps:hover { background:#1a6b3c; color:#fff; }
  .map-btn-onx { color:#c85a00; border-color:#c85a00; background:transparent; }
  .map-btn-onx:hover { background:#c85a00; color:#fff; }
  .map-btn-osm { color:#3a6ea5; border-color:#3a6ea5; background:transparent; }
  .map-btn-osm:hover { background:#3a6ea5; color:#fff; }
  button.map-btn { font-family:'IBM Plex Mono',monospace; }
  .map-btn-delete { color:#aa3333; border-color:#aa3333; background:transparent; font-size:.6rem; }
  .map-btn-delete:hover { background:#aa3333; color:#fff; }

  /* Flies */
  .fly-row { background:#fff; border:1px solid #d0d9d6; padding:13px 16px; margin-bottom:10px; display:flex; align-items:flex-start; gap:12px; }
  .fly-icon { font-size:1.4rem; line-height:1; flex-shrink:0; margin-top:2px; }
  .fly-name { font-family:'Playfair Display',serif; font-size:.95rem; font-weight:700; color:var(--slate); }
  .fly-detail { font-size:.8rem; color:#5a6e6b; margin-top:2px; }
  .fly-tag { font-family:'IBM Plex Mono',monospace; font-size:.6rem; text-transform:uppercase; padding:1px 6px; border-radius:2px; margin-left:6px; vertical-align:middle; }
  .tag-euro { background:#dce8f0; color:var(--water); }
  .tag-dry  { background:#e8f0dc; color:var(--moss); }
  .tag-nymph { background:#f0e8dc; color:#7a5030; }

  /* AI intel */
  .intel-box { background:var(--slate); color:var(--foam); padding:20px; margin-bottom:20px; }
  .intel-box .section-label { color:var(--mist); }
  .intel-text { font-size:.88rem; line-height:1.7; color:#c8d8d4; margin-bottom:14px; min-height:60px; }
  .intel-text em { color:var(--amber); font-style:normal; }
  .ask-row { display:flex; gap:8px; }
  .ask-input { flex:1; background:rgba(255,255,255,.08); border:1px solid var(--mist); color:var(--foam); font-family:'Inter',sans-serif; font-size:.82rem; padding:8px 12px; outline:none; border-radius:2px; }
  .ask-input::placeholder { color:#6a8a87; }
  .ask-input:focus { border-color:var(--amber); }
  .ask-btn { background:var(--amber); color:var(--ink); border:none; font-family:'IBM Plex Mono',monospace; font-size:.72rem; font-weight:500; text-transform:uppercase; letter-spacing:.08em; padding:8px 16px; cursor:pointer; border-radius:2px; transition:opacity .15s; white-space:nowrap; }
  .ask-btn:hover { opacity:.85; }
  .ask-btn:disabled { opacity:.4; cursor:not-allowed; }

  /* Custom pin form */
  .pin-box { background:var(--light-bg); border:1px solid #c0d0cc; padding:16px; margin-bottom:20px; }
  .pin-box .section-label { color:var(--water); }
  .pin-form { display:grid; gap:8px; }
  .pin-input { width:100%; background:#fff; border:1px solid #b8ccc8; color:var(--ink); font-family:'Inter',sans-serif; font-size:.82rem; padding:7px 10px; border-radius:2px; outline:none; }
  .pin-input:focus { border-color:var(--amber); }
  .pin-row { display:grid; grid-template-columns:1fr 1fr; gap:8px; }
  .pin-submit { background:var(--custom); color:#fff; border:none; font-family:'IBM Plex Mono',monospace; font-size:.7rem; text-transform:uppercase; letter-spacing:.08em; padding:8px 14px; cursor:pointer; border-radius:2px; width:100%; margin-top:2px; transition:opacity .15s; }
  .pin-submit:hover { opacity:.85; }
  .pin-note { font-family:'IBM Plex Mono',monospace; font-size:.62rem; color:var(--mist); margin-top:4px; }

  /* Conditions */
  .conditions-card { background:var(--light-bg); border:1px solid #c0d0cc; padding:16px; margin-bottom:20px; }
  .cond-grid { display:grid; grid-template-columns:1fr 1fr; gap:10px; margin-top:10px; }
  .cond-item { font-family:'IBM Plex Mono',monospace; }
  .cond-value { font-size:1.1rem; font-weight:500; color:var(--slate); }
  .cond-key { font-size:.65rem; text-transform:uppercase; letter-spacing:.1em; color:var(--mist); }

  /* Hatches */
  .hatch-row { display:flex; align-items:center; gap:10px; padding:6px 0; border-bottom:1px solid #dde8e4; font-size:.83rem; }
  .hatch-row:last-child { border-bottom:none; }
  .hatch-insect { flex:1; font-weight:500; color:var(--slate); }
  .hatch-time { font-family:'IBM Plex Mono',monospace; font-size:.68rem; color:var(--mist); }
  .hatch-active { width:8px; height:8px; border-radius:50%; background:#bbb; flex-shrink:0; }
  .hatch-active.on { background:var(--moss); box-shadow:0 0 0 3px rgba(74,103,65,.2); }

  .loading-dots::after { content:''; animation:dots 1.2s steps(3,end) infinite; }
  @keyframes dots { 0%{content:'.';} 33%{content:'..';} 66%{content:'...';} 100%{content:'';} }

  .disclaimer { font-family:'IBM Plex Mono',monospace; font-size:.62rem; color:var(--mist); text-align:center; padding:12px 20px; border-top:1px solid #c8d4d0; margin-top:20px; }

  /* coord display */
  .coord-chip { font-family:'IBM Plex Mono',monospace; font-size:.63rem; color:var(--mist); margin-bottom:8px; }
</style>
</head>
<body>

<header>
  <div>
    <div class="logo">Drift<span>.</span></div>
    <div class="tagline">Northern California Fly Fishing Intel</div>
  </div>
  <div style="text-align:right">
    <div class="tagline" id="current-month" style="font-size:.8rem;color:var(--foam)"></div>
    <div class="tagline" style="margin-top:3px">Euro Nymphing Ready</div>
  </div>
</header>

<div class="river-bar">
  <label>River:</label>
  <button class="river-btn active" onclick="selectRiver(this,'sacramento')">Sacramento</button>
  <button class="river-btn" onclick="selectRiver(this,'mccloud')">McCloud</button>
  <button class="river-btn" onclick="selectRiver(this,'trinity')">Trinity</button>
  <button class="river-btn" onclick="selectRiver(this,'feather')">Feather</button>
  <button class="river-btn" onclick="selectRiver(this,'yuba')">Yuba</button>
  <button class="river-btn" onclick="selectRiver(this,'hat')">Hat Creek</button>
  <button class="river-btn" onclick="selectRiver(this,'truckee')">Truckee</button>
  <button class="river-btn" onclick="selectRiver(this,'american')">American</button>
  <button class="river-btn" onclick="selectRiver(this,'nfamerican')">N. Fork American</button>
  <button class="river-btn" onclick="selectRiver(this,'mfamerican')">M. Fork American</button>
</div>

<main>
  <div>
    <div class="section-label" id="spots-label">Sacramento River — Recommended Spots</div>
    <div style="font-family:'IBM Plex Mono',monospace; font-size:.62rem; color:var(--mist); margin:-4px 0 12px; line-height:1.5;">Built-in spots are intel + access guidance. Use the access landmark to navigate, then save a pin once you find the water. Map buttons appear on your own saved pins.</div>
    <div class="spots-grid" id="spots-container"></div>
    <div style="margin-top:28px">
      <div class="section-label" id="flies-label">Suggested Flies — Current Conditions</div>
      <div id="flies-container"></div>
    </div>
  </div>

  <div>
    <div class="intel-box">
      <div class="section-label">AI Fishing &amp; Navigation Intel</div>
      <div class="intel-text" id="intel-text">Select a spot or ask a question below for current AI-powered intel on hatches, flows, and technique.</div>
      <div class="ask-row">
        <input class="ask-input" id="ask-input" placeholder="Ask about hatches, flows, technique, or how to get there…" onkeydown="if(event.key==='Enter')askAI()">
        <button class="ask-btn" id="ask-btn" onclick="askAI()">Ask</button>
      </div>
    </div>

    <div class="pin-box">
      <div class="section-label">📍 Pin Your Own Spot — Exact Coordinates</div>
      <div class="pin-form">
        <input class="pin-input" id="pin-name" placeholder="Spot name (e.g. 'Big Rock Hole')">
        <div class="pin-row">
          <input class="pin-input" id="pin-lat" placeholder="Latitude (e.g. 40.6812)" type="number" step="any">
          <input class="pin-input" id="pin-lng" placeholder="Longitude (e.g. -122.371)" type="number" step="any">
        </div>
        <input class="pin-input" id="pin-notes" placeholder="Notes (flies, technique, conditions…)">
        <button class="pin-submit" onclick="saveCustomPin()">+ Save Pin to This River</button>
        <div class="pin-note">Drop a pin in onX or Google Maps, copy the lat/lng, and save it here for a dead-accurate location. Saved per river in your browser.</div>
      </div>
    </div>

    <div class="conditions-card">
      <div class="section-label">River Conditions</div>
      <div class="cond-grid" id="conditions-grid"></div>
    </div>

    <div style="margin-bottom:16px">
      <div class="section-label">Active Hatches This Month</div>
      <div id="hatch-container"></div>
    </div>
  </div>
</main>

<div class="disclaimer">
  Map navigation is built around your own saved pins, which use real coordinates you set yourself — those are accurate. Built-in spots provide fishing intel and a named access point (parking, bridge, trailhead) to navigate toward; confirm the exact water on arrival. Always verify flows at waterdata.usgs.gov and respect special regulations on all NorCal wild trout waters. Pins are stored locally in your browser only.
 AI answers are powered by Google Gemini through your own proxy; verify navigation and conditions before relying on them.</div>

<script>
// ── Helpers ────────────────────────────────────────────────────────
// Map links exist ONLY for your own saved pins, which have real coordinates
// you ground-truthed yourself. Built-in spots are intel-only (no map button)
// because reliable coordinates for specific pools/runs aren't something we can
// fabricate — the description and access notes guide you to the water instead.

function gmapsCoordUrl(lat, lng) {
  return `https://www.google.com/maps/search/?api=1&query=${lat},${lng}`;
}
function onxCoordUrl(lat, lng) {
  return `https://app.onxmaps.com/fish/map#${lat},${lng},15z`;
}
function osmCoordUrl(lat, lng) {
  return `https://www.openstreetmap.org/?mlat=${lat}&mlon=${lng}#map=15/${lat}/${lng}`;
}

// Custom pin: exact saved coordinates — three providers + remove.
function customMapLinks(lat, lng, name) {
  const safeName = name.replace(/'/g, "\\'");
  return `
    <div class="map-links">
      <a class="map-btn map-btn-gmaps" href="${gmapsCoordUrl(lat,lng)}" target="_blank" rel="noopener">📍 Google Maps</a>
      <a class="map-btn map-btn-osm" href="${osmCoordUrl(lat,lng)}" target="_blank" rel="noopener">🗺 OpenStreetMap</a>
      <a class="map-btn map-btn-onx" href="${onxCoordUrl(lat,lng)}" target="_blank" rel="noopener">🎣 onX Fish</a>
      <button class="map-btn map-btn-delete" onclick="deleteCustomPin('${safeName}',event)">✕ Remove</button>
    </div>`;
}

// ── Static river data ──────────────────────────────────────────────
const RIVERS = {
  sacramento: {
    name:"Sacramento River",
    usgs:"11370500",
    conditions:{cfs:"~2,400",clarity:"Good",temp:"52°F",regulation:"Wild Trout / Catch & Release"},
    spots:[
      { name:"Posse Grounds / Caldwell Park", type:"Run / Riffle", euroReady:true,
        desc:"Walkable urban Redding water with riffles and runs right off the River Trail. Underrated — fish hold on the inside seams and along the drop-off ledges.",
        access:"Easy — paved parking at Caldwell Park, walk the Sacramento River Trail",
        season:"Year-round; best Oct–Apr for wild rainbows on the swing and tight-line.",
        water:"Fish the riffle-to-run transition and the soft seam along the far ledge. The inside cobble holds fish in higher flows.",
        rigging:"10–11ft 3wt euro rod, 20ft sighter leader, two tungsten nymphs (size 16 point, 18 dropper). 5X fluoro.",
        regs:"Wild trout, catch & release, barbless artificials. Verify current CDFW regs before fishing." ,
        pressure:"Moderate" },
      { name:"Rodgers Ford (Bonnyview area)", type:"Run / Pocket Water", euroReady:true,
        desc:"Classic tailwater run with consistent year-round flows from Keswick releases. Long seams on the far bank stack fish in winter.",
        access:"Dirt pullouts off the frontage roads near Bonnyview; walk down to the gravel bars",
        season:"Prime Dec–Mar during BWO and midge activity; fishable all year.",
        water:"Work the far-bank seam first, then the trough running the length of the run. Fish hold mid-column in the soft water beside the main current.",
        rigging:"Tight-line with size 16–18 tungsten point + size 18–20 midge or baetis dropper. Indicator rig also works in deeper slots.",
        regs:"Wild trout C&R, barbless artificials only.",
        pressure:"Moderate" },
      { name:"Bonnyview Riffle", type:"Riffle / Tailout", euroReady:true,
        desc:"Productive riffle that breaks into a long tailout — easy wade access and lots of holding water for its size.",
        access:"Park near the Bonnyview boat ramp area; short walk to the riffle",
        season:"Caddis and PMD spring–summer; baetis fall–winter.",
        water:"Fish the head of the riffle where oxygenated water concentrates feeding lanes, then swing the tailout for grabs.",
        rigging:"Euro rig in the fast head, switch to a soft-hackle swing through the tailout. 4–5X.",
        regs:"Wild trout C&R, barbless.",
        pressure:"Moderate–High" },
      { name:"Keswick Pool", type:"Deep Pool / Eddy", euroReady:false,
        desc:"Big eddy below Keswick Dam. Fish hang on the seam between still and moving water; deep and technical.",
        access:"Short hike from the pullout below Keswick Dam on the access road",
        season:"Best in summer when fish stack in the cold, oxygenated water below the dam.",
        water:"The current seam where the dam outflow meets the slack eddy is the money line. Fish hold deep on the soft side.",
        rigging:"Indicator nymph rig with split shot to get deep, or a sink-tip and weighted bug. Long 9ft+ leader.",
        regs:"Wild trout C&R, barbless. Closed areas may exist near the dam — verify.",
        pressure:"High" },
      { name:"Yana Riffle (Lake Redding area)", type:"Riffle / Tailout", euroReady:true,
        desc:"Wide riffle breaking into a glassy tailout. Textbook euro water — fast cobble transitioning to soft sandy bottom.",
        access:"Wade from the public bank near Lake Redding Park",
        season:"Year-round; excellent winter baetis fishing.",
        water:"Fish the seam exactly at the riffle break, and the bucket where the fast water dumps into the tailout.",
        rigging:"Two tungsten nymphs, size 16–20. Keep the sighter off the water, lead the flies through the seam.",
        regs:"Wild trout C&R, barbless.",
        pressure:"Low–Moderate" },
      { name:"Anderson River Park Braids", type:"Braided Channel", euroReady:true,
        desc:"River splits into multiple channels around a gravel island. Each braid offers different depth and speed — endless inside seams.",
        access:"Anderson River Park — paved lot, easy walk to the channels",
        season:"Spring and fall best; summer fish hold in the deeper braids.",
        water:"Work the inside seam of each braid and the merge points where channels rejoin — fish stack at confluences.",
        rigging:"Light euro rig, size 16–18, minimal weight in the shallow braids. 5X.",
        regs:"Wild trout C&R, barbless.",
        pressure:"Low" },
      { name:"Balls Ferry", type:"Run / Glide", euroReady:false,
        desc:"Lower-river run with classic glide water — popular with drift boats but wadeable from the access.",
        access:"Balls Ferry boat ramp and public access",
        season:"Fall is prime as fish key on eggs behind spawning salmon.",
        water:"Drift the glides and the gravel drop-offs. Fish behind salmon redds for egg-eating rainbows in fall.",
        rigging:"Indicator rig with an egg pattern trailed by a small nymph. 3–4X.",
        regs:"Wild trout C&R; salmon regs differ — verify season and gear rules.",
        pressure:"Moderate" }
    ],
    flies:[
      {icon:"🪲",name:"Mercer's Micro Mayfly",detail:"#18–20 — Baetis imitation, tan/olive. The workhorse on tailwaters Jan–Mar.",tags:["nymph","euro"]},
      {icon:"🦟",name:"Zebra Midge",detail:"#20–22 — Black thread, silver wire. Fish point fly in slow pools, 10–14 inch dropper.",tags:["nymph","euro"]},
      {icon:"🐌",name:"Hare's Ear Soft Hackle",detail:"#14–16 — Swing through tailouts or use as a dropper. Excellent in off-color water.",tags:["nymph"]},
      {icon:"🦋",name:"CDC Blue-Wing Olive",detail:"#18–20 — Dead-drift during afternoon Baetis hatches Oct–Apr.",tags:["dry"]},
      {icon:"🪝",name:"Iron Lotus",detail:"#16–18 — Tungsten bead, dark olive. Purpose-built euro nymph for Sac tailwater cobble.",tags:["euro"]},
      {icon:"🥚",name:"Egg Pattern (Roe)",detail:"#10–14 — Fall behind salmon redds. Glo-bug yarn, various roe colors.",tags:["nymph"]},
    ]
  },
  mccloud: {
    name:"McCloud River",
    usgs:"11461000",
    conditions:{cfs:"~180",clarity:"Excellent",temp:"47°F",regulation:"Wild Trout — Artificial Only"},
    spots:[
      { name:"Lower Falls", type:"Plunge Pool", euroReady:false,
        desc:"Dramatic plunge pool below Lower McCloud Falls — easy access and stocked rainbows mixed with wild fish.",
        access:"Lower Falls day-use area off Fowlers Camp Rd — paved lot, very short walk",
        season:"Late spring through fall; the most accessible McCloud spot.",
        water:"Fish the foam line below the falls and the soft tailout. Fish hold in the oxygenated churn.",
        rigging:"Dry-dropper or short indicator nymph. 4–5X.",
        regs:"Upper sections artificial-only/C&R; this lower stretch has more liberal regs — verify by section.",
        pressure:"Moderate–High" },
      { name:"Middle Falls / Fowlers Camp", type:"Pocket Water / Run", euroReady:true,
        desc:"Below the spectacular Middle Falls, the river settles into runs and pocket water. Classic tight-line territory.",
        access:"Fowlers Campground trailhead; 1-mile trail to Middle Falls",
        season:"Goldens June–July; caddis all summer.",
        water:"High-gradient pocket water — read every cushion and pillow behind boulders. Fish hold tight in the soft spots.",
        rigging:"Short euro rig, size 14–18, heavy point fly to punch through the broken water.",
        regs:"Check section regs; much of the McCloud is artificial-only.",
        pressure:"Low–Moderate" },
      { name:"Nature Conservancy Preserve", type:"Runs / Pools", euroReady:true,
        desc:"The legendary lower McCloud through the TNC Preserve — wild fish, special regs, limited rod access. Bucket-list water.",
        access:"Drive to Ah-Di-Na Campground, then hike downstream into the Preserve. First-come rod limit on Preserve water.",
        season:"Late spring–fall; runoff dependent.",
        water:"Deep emerald pools and boulder runs. Wild rainbows and the famous redband-strain fish hold deep along ledges and in pool tailouts.",
        rigging:"Euro or indicator, size 14–18. Long fine leaders for the clear pools. 5–6X.",
        regs:"Special wild-trout regs, artificial barbless, rod limit on the Preserve section. Check TNC and CDFW rules before going.",
        pressure:"Low" },
      { name:"Ah-Di-Na Campground Water", type:"Pocket Water / Run", euroReady:true,
        desc:"Wadeable pocket water and runs right around Ah-Di-Na — the staging area for Preserve trips and good fishing in its own right.",
        access:"Ah-Di-Na Campground via the long dirt road past Lake McCloud",
        season:"Summer and early fall after runoff settles.",
        water:"Boulder pockets and short runs. Fish the seams and the heads of each small pool.",
        rigging:"Tight-line, size 14–18, tungsten beads to get down fast in the pockets.",
        regs:"Artificial barbless, wild trout. Verify current regs.",
        pressure:"Low" },
      { name:"Upper McCloud (above Fowlers)", type:"Small Stream / Pockets", euroReady:true,
        desc:"Smaller, brushier water upstream of the falls — wild rainbows and browns in tight pocket water for those willing to walk.",
        access:"Pullouts along the upper river road; expect bushwhacking",
        season:"Summer; lower flows make the small water fishable.",
        water:"Tight pockets, undercut banks, small plunge pools. Stealth matters — these fish spook.",
        rigging:"Short rod, dry-dropper. Size 14–16 attractor dry with a small bead dropper.",
        regs:"Verify section regs; upper stretches may allow more liberal take.",
        pressure:"Very Low" }
    ],
    flies:[
      {icon:"🦗",name:"McCloud Golden Stone",detail:"#8–10 — Tan/gold foam. Monster fish move for this June–July.",tags:["dry"]},
      {icon:"🪲",name:"Copper John (Red)",detail:"#14–16 — High-vis bead, red wire body. Excellent in fast pocket water.",tags:["nymph","euro"]},
      {icon:"🦟",name:"Pheasant Tail",detail:"#16–18 — Classic. Fish it below a Golden Stonefly dry as a 2-fly rig.",tags:["nymph","euro"]},
      {icon:"🦋",name:"Elk Hair Caddis",detail:"#14–16 — Tan. Caddis is everywhere on the McCloud spring through fall.",tags:["dry"]},
      {icon:"🪝",name:"Frenchie",detail:"#14–16 — Tungsten bead, olive with pink hot spot. Outperforms on the upper McCloud.",tags:["euro"]},
      {icon:"🦋",name:"Stimulator",detail:"#10–14 — Orange/yellow. Golden stone adult and general attractor for pocket water.",tags:["dry"]},
    ]
  },
  trinity: {
    name:"Trinity River",
    usgs:"11525500",
    conditions:{cfs:"~640",clarity:"Good",temp:"55°F",regulation:"Steelhead runs — check CDFW regs"},
    spots:[
      { name:"Lewiston Dam Run", type:"Tailwater Run", euroReady:true,
        desc:"Cold tailwater directly below Lewiston Dam — consistent flows, resident trout and the upper limit of the steelhead run.",
        access:"Public access just below Lewiston Dam; easy parking",
        season:"Resident trout year-round; steelhead build from fall into winter.",
        water:"Fish the runs and the bouldery pocket water below the dam. Resident fish hold on the seams; steelhead in the deeper slots.",
        rigging:"Euro rig for trout (size 14–18); for steelhead, indicator with stonefly + egg or swing soft hackles.",
        regs:"Steelhead regs and seasons vary — check CDFW low-flow and barbless rules.",
        pressure:"Moderate" },
      { name:"Bucktail Access", type:"Steelhead Run", euroReady:true,
        desc:"Long gravelly run perfect for swinging soft hackles for winter steelhead; euro nymphing produces when the swing is slow.",
        access:"Easy — roadside pullout off Hwy 299 corridor",
        season:"Winter steelhead Dec–Mar; resident trout in summer.",
        water:"Classic swing water — broad even-depth run. Cover it step-by-step; steelhead hold in the mid-run trough.",
        rigging:"Swing setup with sink-tip and a leech/soft hackle, OR indicator nymph with heavy stone and egg dropper.",
        regs:"Barbless, check steelhead seasons and report-card requirements.",
        pressure:"Moderate" },
      { name:"Junction City Area", type:"Runs / Riffles", euroReady:true,
        desc:"Several public runs and riffles near Junction City — productive resident trout water and steelhead holding lies.",
        access:"Public access points and campgrounds around Junction City off Hwy 299",
        season:"Year-round trout; steelhead fall–winter.",
        water:"Riffle heads and run tailouts. Fish hold where the gradient softens below each riffle.",
        rigging:"Euro nymph size 14–18 for trout; bump up for steelhead.",
        regs:"Verify steelhead regs and any gear restrictions.",
        pressure:"Low–Moderate" },
      { name:"Gray Falls Hole", type:"Deep Pool", euroReady:false,
        desc:"Legendary winter steelhead holding pool. Fish stack on the downstream gravel tail and the soft water along the far wall.",
        access:"Short trail from the Gray Falls area off Hwy 299",
        season:"Peak winter steelhead.",
        water:"Deep pool — work the tailout gravel and the soft seam along the far rock wall where steelhead rest.",
        rigging:"Indicator nymph deep, or swing the tailout. Heavy setups to reach holding depth.",
        regs:"Barbless, steelhead seasons apply.",
        pressure:"High in-season" },
      { name:"Pigeon Point Riffle", type:"Riffle / Seam", euroReady:true,
        desc:"Complex riffle with multiple seams dumping into a wide pool. Great resident rainbow water when steelhead season is closed.",
        access:"Wade from public land near Pigeon Point/Hwy 299",
        season:"Summer resident trout; steelhead pass through fall–winter.",
        water:"Multiple converging seams at the riffle base — each one is a feeding lane. Fish them systematically.",
        rigging:"Light euro rig, size 16–18, for resident rainbows. 5X.",
        regs:"Verify current regs.",
        pressure:"Low" }
    ],
    flies:[
      {icon:"🐟",name:"Intruder (Purple/Black)",detail:"#2/0 — Articulated tube. Classic Trinity winter steelhead swing fly.",tags:["nymph"]},
      {icon:"🦟",name:"Rubber-Leg Stonefly",detail:"#6–8 — Black/brown. Dead-drifted under an indicator OR tight-line for resident rainbows.",tags:["nymph","euro"]},
      {icon:"🦋",name:"PMD Parachute",detail:"#16–18 — Summer evening dry fly when PMDs hatch off the riffles.",tags:["dry"]},
      {icon:"🪝",name:"Walt's Worm",detail:"#12–14 — Tan dubbing, wire rib. Simple, deadly euro nymph for Trinity trout.",tags:["euro"]},
      {icon:"🥚",name:"Glo-Bug (Egg)",detail:"#8–12 — Drifted through runs behind spawning steelhead and salmon.",tags:["nymph"]},
      {icon:"🪶",name:"Silver Hilton (Soft Hackle)",detail:"#4–8 — Classic Trinity swing fly for steelhead.",tags:["nymph"]},
    ]
  },
  feather: {
    name:"Feather River",
    usgs:"11407000",
    conditions:{cfs:"~900",clarity:"Good–Fair",temp:"54°F",regulation:"Wild Trout Section — check CDFW"},
    spots:[
      { name:"Low Flow Channel (Oroville)", type:"Tailwater Run", euroReady:true,
        desc:"The famous Low Flow Channel below the Fish Barrier Dam — cold, clear, consistent tailwater with strong wild rainbows and a great BWO/caddis program.",
        access:"Public access along the LFC in Oroville; multiple pullouts and the Hatchery area",
        season:"Year-round; outstanding fall–winter baetis and spring caddis.",
        water:"Fish the riffle-run seams and the deep slots along the rip-rap. Fish hold tight to structure and along current edges.",
        rigging:"Euro rig size 16–20, light tungsten. 5–6X fluoro for clear water.",
        regs:"Wild trout, barbless artificials in the LFC. Verify current CDFW regs.",
        pressure:"Moderate–High" },
      { name:"Hatchery Riffle", type:"Riffle", euroReady:true,
        desc:"Heavily fished but consistently productive riffle near the Feather River Hatchery — lots of fish, lots of bugs.",
        access:"Park near the hatchery in Oroville; short walk",
        season:"Year-round; salmon egg bite in fall.",
        water:"Standard riffle reading — fish the head, the seams, and the tailout. Egg patterns shine in fall.",
        rigging:"Euro nymph with an egg or attractor point in fall; baetis/caddis nymphs otherwise.",
        regs:"Barbless artificials; salmon regs differ by season.",
        pressure:"High" },
      { name:"Low Gap / Wild Trout Section", type:"Riffle / Pocket", euroReady:true,
        desc:"Upper Feather Wild Trout Section water — boulder-studded riffles with multiple pressure lanes and wild fish.",
        access:"Short walk from access points along the upper river road",
        season:"Spring–fall; PMD hatches April–June.",
        water:"Boulder pocket water — fish every cushion and the seams between fast lanes. Systematic coverage pays.",
        rigging:"Euro rig, size 14–18, tungsten to hold the bottom in the broken water.",
        regs:"Wild trout, barbless artificials.",
        pressure:"Low" },
      { name:"Lake Oroville Forebay Outlet", type:"Tailwater Run", euroReady:true,
        desc:"Cold water below the forebay with deep rip-rap banks holding bigger fish.",
        access:"Paved access road; easy parking",
        season:"Cooler months when fish push toward the cold outflow.",
        water:"Tight-line along the rip-rap wall — fish hold close to the rock. Probe the deep trough at the base.",
        rigging:"Heavier euro point fly to reach depth along the wall; size 14–16.",
        regs:"Barbless artificials.",
        pressure:"Moderate" }
    ],
    flies:[
      {icon:"🪲",name:"Baetis Nymph (Olive)",detail:"#18–20 — Simple olive thread body, grey wingcase. Feather tailwater staple.",tags:["nymph","euro"]},
      {icon:"🦟",name:"Palomino Midge",detail:"#20–22 — White post, black body. Feather fish love midges year-round.",tags:["dry"]},
      {icon:"🪝",name:"Jig Hare's Ear",detail:"#14–16 — Tungsten jig bead, natural hare's ear. Fish the bottom of riffles dead slow.",tags:["euro"]},
      {icon:"🦋",name:"Sparkle Dun (PMD)",detail:"#16–18 — Pale yellow. Afternoon PMD hatches April–June.",tags:["dry"]},
      {icon:"🥚",name:"Egg Pattern",detail:"#10–14 — Fall salmon-egg bite in the lower runs.",tags:["nymph"]},
      {icon:"🦋",name:"Elk Hair Caddis",detail:"#14–16 — Spring caddis emergence is strong on the Feather.",tags:["dry"]},
    ]
  },
  yuba: {
    name:"Lower Yuba River",
    usgs:"11421000",
    conditions:{cfs:"~700",clarity:"Good",temp:"55°F",regulation:"Wild Trout — barbless artificials"},
    spots:[
      { name:"Highway 20 Bridge", type:"Runs / Riffles", euroReady:true,
        desc:"The most popular Lower Yuba access — extensive runs and riffles in both directions, wild rainbows and a renowned skwala/baetis program.",
        access:"Park at the Hwy 20 bridge access; walk up or down the gravel bars",
        season:"Skwala stonefly Feb–Mar is the marquee event; baetis fall–spring; caddis summer.",
        water:"Endless riffle-run-tailout sequences. Fish the inside seams, the drop-off ledges, and the soft water behind gravel bars.",
        rigging:"Euro rig size 14–18; during skwala, a stonefly nymph point with a baetis dropper. Dry-fly the skwala hatch midday.",
        regs:"Wild trout, barbless artificials, C&R encouraged. Verify CDFW regs.",
        pressure:"High" },
      { name:"Parks Bar", type:"Gravel Bar / Runs", euroReady:true,
        desc:"Long gravel-bar runs with classic Yuba structure — wadeable and productive, a bit less crowded than Hwy 20.",
        access:"Parks Bar bridge access off Hwy 20 / Marysville Rd",
        season:"Year-round; skwala and baetis are the highlights.",
        water:"Wide even runs — read the subtle depth changes and seams. Fish hold along the gravel-to-cobble transitions.",
        rigging:"Euro nymph size 14–18, light tungsten. 5X fluoro.",
        regs:"Wild trout, barbless.",
        pressure:"Moderate" },
      { name:"Hammon Bar", type:"Gravel Bar / Flats", euroReady:true,
        desc:"Lower-river gravel bar with broad flats and runs — a hike-in feel and big resident rainbows.",
        access:"Walk in from the Hallwood/Hammon Bar access; longer approach keeps pressure down",
        season:"Spring and fall; summer mornings before heat.",
        water:"Broad flats with subtle buckets and seams. Fish the deeper troughs and the heads of the runs.",
        rigging:"Light euro rig, longer leader for the flats; size 16–18. 5–6X.",
        regs:"Wild trout, barbless.",
        pressure:"Low–Moderate" },
      { name:"Englebright Dam Tailwater", type:"Tailwater Riffle", euroReady:true,
        desc:"Cold, nutrient-rich water just below Englebright Dam — dense midge and PMD hatches, technical fish.",
        access:"Boat-in or long hike from the downstream access; the uppermost Lower Yuba water",
        season:"Year-round; the most consistent cold-water section in summer heat.",
        water:"Methodical riffle work — fish the seams with small nymphs. Fish key on tiny midges and baetis.",
        rigging:"Size 18–22 nymphs, fine tippet. 6X. Precision over power.",
        regs:"Wild trout, barbless.",
        pressure:"Low–Moderate" }
    ],
    flies:[
      {icon:"🦗",name:"Skwala Stonefly Nymph",detail:"#8–12 — The Lower Yuba's signature Feb–Mar event. Brown/olive.",tags:["nymph","euro"]},
      {icon:"🦋",name:"Skwala Adult (Bullethead)",detail:"#10–12 — Midday dry-fly action during the skwala hatch.",tags:["dry"]},
      {icon:"🦟",name:"Crystal Midge",detail:"#20–24 — Clear bead, black thread. Match the prolific midge hatches.",tags:["nymph","euro"]},
      {icon:"🪲",name:"RS2 (Grey)",detail:"#20–22 — Baetis emerger or dun — fish it in the film.",tags:["nymph"]},
      {icon:"🪝",name:"Tactical Hare's Ear",detail:"#16 — Slotted tungsten. Euro workhorse on Yuba riffles.",tags:["euro"]},
      {icon:"🦋",name:"Parachute Adams",detail:"#14–18 — Reliable baetis/general mayfly dry.",tags:["dry"]},
    ]
  },
  hat: {
    name:"Hat Creek",
    usgs:"11355500",
    conditions:{cfs:"~150",clarity:"Crystal Clear",temp:"50°F",regulation:"Wild Trout / Fly Only — Artificial Barbless"},
    spots:[
      { name:"Wild Trout Section — Powerhouse #2 Riffle", type:"Tailwater Riffle", euroReady:true,
        desc:"The top of the famous Wild Trout Section — a forgiving riffle where the broken surface hides your leader from selective fish.",
        access:"Park at the PG&E Powerhouse #2 access off Hwy 299; short walk",
        season:"Year-round; PMD and caddis spring–summer, baetis fall.",
        water:"Fish the riffle seams and the run below. The choppy water lets you get closer than on the flats.",
        rigging:"Euro nymph size 16–20; light tungsten. 5–6X.",
        regs:"Fly-only, artificial barbless, C&R. Verify CDFW Wild Trout rules.",
        pressure:"Moderate" },
      { name:"Wild Trout Section — The Flats", type:"Spring Creek Flat", euroReady:false,
        desc:"The legendary glassy flats — sipping wild rainbows and browns visible from the bank. One of the most technical dry-fly fisheries in the West.",
        access:"Marked pullouts along Hwy 299 / Carbon Bridge area; walk to the flats",
        season:"PMD and caddis late spring–summer; trico mornings late summer.",
        water:"Sight-fish to rising trout. Long downstream presentations, drag-free drifts. Fish feed in distinct lanes — pick a fish and target it.",
        rigging:"Long 12ft+ leader, 6–7X tippet, exact hatch-matching dries. Stealth and presentation over everything.",
        regs:"Fly-only, barbless, C&R.",
        pressure:"High — fish far from the bank" },
      { name:"Carbon Bridge", type:"Run / Flat Transition", euroReady:false,
        desc:"Where the flats transition near the bridge — good vantage to spot risers and find feeding fish.",
        access:"Carbon Bridge pullout off Hwy 299",
        season:"Hatch-dependent; summer evenings best.",
        water:"Mix of moving and flat water. Spot fish, then approach from below with care.",
        rigging:"Fine dry-fly setup, 6X. Emergers in the film during hatches.",
        regs:"Fly-only, barbless, C&R.",
        pressure:"Moderate–High" },
      { name:"Hat Creek Park (upper, stocked)", type:"Small Stream", euroReady:false,
        desc:"Upper, more accessible stocked water for a relaxed day — family-friendly, less technical than the Wild Trout Section.",
        access:"Hat Creek Park / campgrounds along Hwy 89; easy",
        season:"Spring–fall.",
        water:"Small-stream pockets and runs. Stocked rainbows hold in the obvious holding water.",
        rigging:"Dry-dropper, 4–5X. Nothing fussy.",
        regs:"General regs in stocked sections — more liberal than the Wild Trout Section. Verify.",
        pressure:"Moderate" }
    ],
    flies:[
      {icon:"🦋",name:"Pale Morning Dun",detail:"#16–18 — Sparkle dun or parachute. Hat Creek has a world-class PMD hatch.",tags:["dry"]},
      {icon:"🦋",name:"Trico Spinner (Black)",detail:"#22–24 — Morning spinner falls Aug–Sep. Demand patience.",tags:["dry"]},
      {icon:"🪲",name:"Scud (Tan/Olive)",detail:"#14–16 — Spring creek scuds everywhere. Deep-drifted on fluoro.",tags:["nymph","euro"]},
      {icon:"🦟",name:"Krystal Flash Midge",detail:"#20–22 — Works year-round in the slower water.",tags:["nymph"]},
      {icon:"🪝",name:"Czech Nymph",detail:"#12–14 — Weighted, ribbed. For the Powerhouse riffle where euro is practical.",tags:["euro"]},
      {icon:"🦋",name:"E/C Caddis",detail:"#14–16 — Emergent caddis for evening sippers on the flats.",tags:["dry"]},
    ]
  },
  truckee: {
    name:"Truckee River",
    usgs:"10338000",
    conditions:{cfs:"~350",clarity:"Good",temp:"49°F",regulation:"Wild Trout — check CDFW sections"},
    spots:[
      { name:"Glenshire Drive Access", type:"Freestone Run / Riffle", euroReady:true,
        desc:"Popular wadeable freestone water east of Truckee — browns and rainbows in classic riffle-run structure.",
        access:"Pullouts along Glenshire Dr; walk to the river",
        season:"Best summer–fall after runoff; caddis and BWO.",
        water:"Read the pocket water and riffle seams. Browns hold tight to structure and undercut banks.",
        rigging:"Euro rig size 14–18, tungsten. 4–5X for browns.",
        regs:"Wild trout, check barbless/section rules.",
        pressure:"Moderate" },
      { name:"Boca Reservoir Outflow", type:"Tailwater Pool / Run", euroReady:true,
        desc:"Cold consistent releases below Boca Dam create excellent year-round tailwater conditions — deep pools to productive riffles.",
        access:"Short hike from the Boca Rest Area off I-80",
        season:"Year-round; tailwater stays cold in summer.",
        water:"Deep pool below the dam feeding into riffles. A tungsten point with a midge dropper covers the column.",
        rigging:"Euro rig size 16–20; go deeper in the pool with added tungsten. 5X.",
        regs:"Wild trout, verify barbless rules.",
        pressure:"Low–Moderate" },
      { name:"Hirschdale", type:"Riffle / Run", euroReady:true,
        desc:"Broken riffle over cobble into longer runs — one of the least-pressured publicly accessible sections.",
        access:"Hirschdale Rd off I-80 — rough dirt road to the river",
        season:"Summer–fall; stonefly and caddis.",
        water:"Dead-drift the seams. Fish hold along the cobble drop-offs and behind boulders.",
        rigging:"Two stonefly/caddis nymphs, euro style. Size 12–16.",
        regs:"Wild trout, verify rules.",
        pressure:"Low" },
      { name:"Floriston", type:"Flat / Glide", euroReady:false,
        desc:"Long glassy glides with visible fish, especially during evening caddis hatches near the state line.",
        access:"Floriston exit off I-80; short walk",
        season:"Summer evenings for the caddis.",
        water:"Spot risers in the glides. Approach carefully — flat light spooks fish.",
        rigging:"Dry-fly, 5X, 12ft leader. Match the evening caddis.",
        regs:"Wild trout, verify rules.",
        pressure:"Moderate" },
      { name:"Town of Truckee Run", type:"Urban Tailwater Run", euroReady:true,
        desc:"The overlooked stretch through downtown Truckee holds surprisingly good fish on the inside seams.",
        access:"Public pullouts off Hwy 267 / downtown; easy",
        season:"Early mornings before foot traffic; year-round.",
        water:"Fish the inside seams off the gravel bars where slow meets fast.",
        rigging:"Euro rig size 16–18. 5X.",
        regs:"Verify current section regs.",
        pressure:"Moderate" }
    ],
    flies:[
      {icon:"🪝",name:"Perdigon (Black)",detail:"#16–18 — Slick epoxy body, fast sinking. Dominant euro nymph on Truckee cobble.",tags:["euro"]},
      {icon:"🦟",name:"Brassie (Red)",detail:"#18–20 — Wire body midge. Fish it deep in the Boca pools.",tags:["nymph","euro"]},
      {icon:"🦋",name:"Elk Hair Caddis (Tan)",detail:"#14–16 — Strong evening caddis May–Aug.",tags:["dry"]},
      {icon:"🪲",name:"Baetis Nymph (Olive)",detail:"#18–20 — BWO nymphs year-round; best fall and spring.",tags:["nymph","euro"]},
      {icon:"🦗",name:"Pat's Rubber Legs",detail:"#8–12 — Stonefly nymph for the freestone runs.",tags:["nymph","euro"]},
      {icon:"🦋",name:"X-Caddis",detail:"#14–16 — Trailing shuck; fish in the film during caddis.",tags:["dry"]},
    ]
  },
  american: {
    name:"American River (Lower)",
    usgs:"11446500",
    conditions:{cfs:"~1,200",clarity:"Good–Fair",temp:"57°F",regulation:"Check CDFW — steelhead season varies"},
    spots:[
      { name:"Nimbus Basin", type:"Tailwater Pool", euroReady:false,
        desc:"Cold tailwater directly below Nimbus Dam — fish stack in the deep basin and along the rip-rap. The top of the steelhead fishery.",
        access:"Nimbus Flat / Hazel Ave parking; easy",
        season:"Winter steelhead and resident rainbows; mysis bite year-round.",
        water:"Deep basin — fish the rip-rap walls and the seams off the outflow. Fish hold deep along structure.",
        rigging:"Indicator nymph with mysis/egg in winter; nymphs in summer. Get deep with split shot.",
        regs:"Steelhead seasons vary; barbless. Verify CDFW rules.",
        pressure:"High" },
      { name:"Sailor Bar", type:"Gravel Bar / Run", euroReady:true,
        desc:"Wide gravel bars with long fishable runs — accessible and productive for steelhead and resident rainbows.",
        access:"Sailor Bar County Park; easy paved access",
        season:"Steelhead winter; resident rainbows year-round.",
        water:"Work the riffle-to-run transitions and the deeper slots. Steelhead hold in the troughs; rainbows on the seams.",
        rigging:"Euro rig for rainbows (size 14–18); heavier indicator/swing setups for steelhead.",
        regs:"Barbless; steelhead seasons apply.",
        pressure:"Moderate–High" },
      { name:"Sunrise Access", type:"Riffles / Runs", euroReady:true,
        desc:"Extensive riffles and runs around the Sunrise area — lots of water, good wade access, popular with fly anglers.",
        access:"Sunrise Ave river access; paved lots both banks",
        season:"Year-round trout; steelhead in season.",
        water:"Classic riffle reading — heads, seams, tailouts. Fish hold throughout this productive stretch.",
        rigging:"Euro nymph size 14–18. 4–5X.",
        regs:"Barbless; verify steelhead season.",
        pressure:"Moderate–High" },
      { name:"Goethe / River Bend Park", type:"Run / Seam", euroReady:true,
        desc:"Less-trafficked runs with multiple seams along a long corridor — good summer resident trout when steelhead is closed.",
        access:"River Bend Park (formerly Goethe); paved lot",
        season:"Summer resident rainbows; steelhead pass through in winter.",
        water:"Multiple seams along the corridor — each a feeding lane. Fish methodically.",
        rigging:"Light euro rig size 16–18. 5X.",
        regs:"Barbless; verify regs.",
        pressure:"Low–Moderate" },
      { name:"Watt Ave Area", type:"Runs / Flats", euroReady:true,
        desc:"Lower-river runs and flats near Watt Ave — big water, drift-boat popular, wadeable from the bars.",
        access:"Watt Ave river access; paved",
        season:"Fall–winter steelhead; year-round trout.",
        water:"Broad runs and flats — read the subtle troughs. Swing or nymph the seams.",
        rigging:"Euro or indicator; size 14–16. Heavier for steelhead.",
        regs:"Barbless; steelhead seasons apply.",
        pressure:"Moderate" }
    ],
    flies:[
      {icon:"🦐",name:"Mysis Shrimp (White)",detail:"#14–16 — Deadly in the tailwater below Nimbus year-round.",tags:["nymph"]},
      {icon:"🥚",name:"Egg Pattern (Cerise)",detail:"#10–12 — Winter steelhead staple. Drift along the bottom.",tags:["nymph"]},
      {icon:"🪝",name:"Lightning Bug",detail:"#16–18 — Flashy attractor nymph for off-color winter flows.",tags:["nymph","euro"]},
      {icon:"🦟",name:"Zebra Midge",detail:"#20–22 — Year-round producer in the flat tailwater.",tags:["nymph","euro"]},
      {icon:"🦋",name:"PMD Parachute",detail:"#16–18 — Summer evening risers on the gravel-bar runs.",tags:["dry"]},
      {icon:"🪶",name:"Soft Hackle (Partridge)",detail:"#12–16 — Swing for steelhead and resident rainbows.",tags:["nymph"]},
    ]
  },
  nfamerican: {
    name:"North Fork American River",
    usgs:"11427000",
    conditions:{cfs:"~220",clarity:"Excellent",temp:"51°F",regulation:"Wild Trout — check CDFW special regs"},
    spots:[
      { name:"Iowa Hill Bridge", type:"Pool / Run", euroReady:true,
        desc:"Big pool below the historic bridge with a productive run upstream and a glassy tailout — a mix of dry-fly and euro water.",
        access:"Iowa Hill Rd off I-80 at Colfax — dirt, passable most of the year",
        season:"Late spring–fall after runoff drops; goldens June–July.",
        water:"Fish the foam line at the pool head, the run above, and the soft tailout edges separately.",
        rigging:"Euro size 14–16 in the run; dry-dropper in the pool. 5X.",
        regs:"Wild trout, verify special regs.",
        pressure:"Low" },
      { name:"Ponderosa Bridge / Way", type:"Riffle / Run Complex", euroReady:true,
        desc:"Broken riffles over granite cobble with frequent seams — textbook euro water and spooky wild rainbows.",
        access:"Ponderosa Way dirt road (Auburn side) to the bridge; high-clearance helpful",
        season:"Summer–fall low flows.",
        water:"Fish systematically every few feet. Keep your shadow off the water — these wild fish flush easily.",
        rigging:"Tight-line size 14–18, tungsten. Sighter off the surface. 5X.",
        regs:"Wild trout, verify regs.",
        pressure:"Low" },
      { name:"Mineral Bar (Auburn SRA)", type:"Pocket Water / Runs", euroReady:true,
        desc:"Within the Auburn State Recreation Area — accessible canyon pocket water and runs with wild rainbows.",
        access:"Mineral Bar Rd off I-80 at Colfax into Auburn SRA; day-use parking",
        season:"Late spring–fall; runoff dependent.",
        water:"Granite pocket water — read cushions and pillows. Fish hold in the soft spots behind rocks.",
        rigging:"Short euro rig, heavy point fly. Size 12–16.",
        regs:"Auburn SRA day-use; wild trout regs. Verify.",
        pressure:"Low–Moderate" },
      { name:"Giant Gap (canyon)", type:"Gorge Pocket Water", euroReady:true,
        desc:"Remote, spectacular canyon with some of the best wild rainbow fishing in the foothills — for fit, experienced anglers only.",
        access:"Strenuous Euchre Bar or Giant Gap trail; 1,000–1,500ft descent. Not for beginners; go prepared.",
        season:"Summer low flows only — dangerous in high water.",
        water:"High-gradient pocket water — short casts to cushion water, approach from downstream.",
        rigging:"Short 9ft euro rod, size 14–16. Travel light.",
        regs:"Wild trout, verify regs.",
        pressure:"Very Low" }
    ],
    flies:[
      {icon:"🪝",name:"Frenchie (Olive)",detail:"#14–16 — Tungsten bead, pink hot spot. Classic NF American euro nymph.",tags:["euro"]},
      {icon:"🦗",name:"Stonefly Nymph (Brown)",detail:"#8–10 — Big attractor; great stonefly populations June–July.",tags:["nymph","euro"]},
      {icon:"🦋",name:"Royal Wulff",detail:"#12–14 — High-vis attractor dry for pocket water.",tags:["dry"]},
      {icon:"🪲",name:"Copper John (Green)",detail:"#14–16 — Heavy bead, gets down fast in the steep drops.",tags:["nymph","euro"]},
      {icon:"🦋",name:"Stimulator (Orange)",detail:"#10–12 — Golden Stone adult. Deadly June–July.",tags:["dry"]},
      {icon:"🦟",name:"Pheasant Tail",detail:"#16–18 — Universal foothill nymph.",tags:["nymph","euro"]},
    ]
  },
  mfamerican: {
    name:"Middle Fork American River",
    usgs:"11433300",
    conditions:{cfs:"~180",clarity:"Excellent",temp:"52°F",regulation:"Wild Trout — artificial in sections"},
    spots:[
      { name:"Oxbow Reservoir Outflow (Ralston)", type:"Tailwater Run", euroReady:true,
        desc:"Cold tailwater below Oxbow/Ralston that fishes well even in summer — midge and baetis dominant, fine tippet required.",
        access:"Oxbow powerhouse road; check current PG&E access status before going",
        season:"Year-round; reliable cold water in summer heat.",
        water:"Long methodical drifts along the far-bank seam. Fish hold in the consistent tailwater current.",
        rigging:"Euro size 18–20, fine tippet. 6X.",
        regs:"Wild trout, artificial in sections. Verify regs and access.",
        pressure:"Low" },
      { name:"Greenwood Bridge", type:"Pool / Run", euroReady:true,
        desc:"Pools stacked below the old bridge site with classic foothill character — wild browns and rainbows.",
        access:"Moderate hike off the Georgetown Divide / Greenwood area roads",
        season:"Late spring–fall.",
        water:"Fish the seam between the fast chute and the slow pool edge — that's the feeding lane.",
        rigging:"Euro size 14–18; dry-dropper in the pools. 5X.",
        regs:"Wild trout, verify section regs.",
        pressure:"Low–Moderate" },
      { name:"Mammoth Bar (Auburn SRA)", type:"Riffle / Gravel Run", euroReady:false,
        desc:"More accessible than upstream — wide riffles with gravel bars and visible fish in the shallows.",
        access:"Mammoth Bar OHV area staging in Auburn SRA; easy parking",
        season:"Spring–fall; evening risers.",
        water:"Cast to rising fish along the seam edges in the evening. Read the gravel-bar runs.",
        rigging:"Dry-dropper, 5X. Match the evening hatch.",
        regs:"Auburn SRA; wild trout. Verify.",
        pressure:"Moderate" },
      { name:"Ruck-a-Chucky (canyon)", type:"Plunge Pool / Pocket Water", euroReady:true,
        desc:"Below the famous rapids — plunge pools and fast runs holding legendary wild trout, for prepared canyon anglers.",
        access:"Strenuous trail; plan a full day and go prepared.",
        season:"Summer low flows only.",
        water:"Heavy plunge pools — fast water, fish eat quickly. Fish the cushions and pool tailouts.",
        rigging:"Heavy euro point fly + light dropper. Size 12–16. Tungsten.",
        regs:"Wild trout, verify regs.",
        pressure:"Very Low" }
    ],
    flies:[
      {icon:"🪝",name:"Walt's Worm (Tan)",detail:"#12–14 — Simple but devastating on Middle Fork wild fish.",tags:["euro"]},
      {icon:"🦗",name:"Pat's Rubber Legs",detail:"#8–10 — Dead-drift in the deep plunge pools for big fish.",tags:["nymph","euro"]},
      {icon:"🦋",name:"Parachute Caddis",detail:"#14–16 — Caddis is heavy spring through fall.",tags:["dry"]},
      {icon:"🪲",name:"Pheasant Tail (Bead)",detail:"#16–18 — Universal foothill nymph.",tags:["nymph","euro"]},
      {icon:"🦋",name:"Hopper (Tan/Yellow)",detail:"#10–12 — Aug–Sep; cast tight to undercut banks.",tags:["dry"]},
      {icon:"🪝",name:"Perdigon",detail:"#16–18 — Fast-sinking euro point fly for the pockets.",tags:["euro"]},
    ]
  }
};

// Monthly hatch data
const HATCHES = {
  0: [{name:"Midges",active:true},{name:"Baetis (BWO)",active:true},{name:"Stonefly (Skwala)",active:false}],
  1: [{name:"Midges",active:true},{name:"Baetis (BWO)",active:true},{name:"Stonefly (Skwala)",active:false}],
  2: [{name:"Midges",active:true},{name:"Baetis (BWO)",active:true},{name:"Skwala Stonefly",active:true}],
  3: [{name:"PMD",active:true},{name:"Caddis (Spotted Sedge)",active:true},{name:"Baetis",active:true}],
  4: [{name:"PMD",active:true},{name:"Caddis",active:true},{name:"Golden Stonefly",active:true}],
  5: [{name:"Golden Stonefly",active:true},{name:"PMD",active:true},{name:"Caddis",active:true}],
  6: [{name:"Trico",active:true},{name:"Caddis",active:true},{name:"Hoppers",active:false}],
  7: [{name:"Trico",active:true},{name:"Hoppers",active:true},{name:"Caddis",active:true}],
  8: [{name:"Trico",active:true},{name:"Hoppers",active:true},{name:"Baetis",active:false}],
  9: [{name:"Baetis (BWO)",active:true},{name:"Midges",active:true},{name:"October Caddis",active:true}],
  10:[{name:"Baetis (BWO)",active:true},{name:"Midges",active:true},{name:"October Caddis",active:false}],
  11:[{name:"Midges",active:true},{name:"Baetis (BWO)",active:true},{name:"Stonefly nymphs",active:false}],
};

// ── State ──────────────────────────────────────────────────────────
let currentRiver = 'sacramento';
let selectedSpot = null;

// ── Custom pins (localStorage) ─────────────────────────────────────
function pinKey(river) { return `drift_pins_${river}`; }
function loadPins(river) {
  try { return JSON.parse(localStorage.getItem(pinKey(river)) || '[]'); } catch(e) { return []; }
}
function savePins(river, pins) {
  try { localStorage.setItem(pinKey(river), JSON.stringify(pins)); } catch(e) {}
}

function saveCustomPin() {
  const name  = document.getElementById('pin-name').value.trim();
  const lat   = parseFloat(document.getElementById('pin-lat').value);
  const lng   = parseFloat(document.getElementById('pin-lng').value);
  const notes = document.getElementById('pin-notes').value.trim();
  if (!name || isNaN(lat) || isNaN(lng)) {
    alert('Please enter a spot name, latitude, and longitude.');
    return;
  }
  if (lat < 36 || lat > 43 || lng < -125 || lng > -118) {
    if (!confirm('Those coordinates look outside Northern California — save anyway?')) return;
  }
  const pins = loadPins(currentRiver);
  pins.push({ name, lat, lng, notes, custom: true });
  savePins(currentRiver, pins);
  document.getElementById('pin-name').value = '';
  document.getElementById('pin-lat').value = '';
  document.getElementById('pin-lng').value = '';
  document.getElementById('pin-notes').value = '';
  renderRiver(currentRiver);
}

function deleteCustomPin(name, event) {
  event.stopPropagation();
  if (!confirm(`Remove "${name}"?`)) return;
  const pins = loadPins(currentRiver).filter(p => p.name !== name);
  savePins(currentRiver, pins);
  renderRiver(currentRiver);
}

// ── Init ───────────────────────────────────────────────────────────
function init() {
  const months=['January','February','March','April','May','June','July','August','September','October','November','December'];
  const now = new Date();
  document.getElementById('current-month').textContent = months[now.getMonth()] + ' ' + now.getFullYear();
  renderRiver('sacramento');
  renderHatches(now.getMonth());
}

// ── Render ─────────────────────────────────────────────────────────
function renderRiver(key) {
  const data = RIVERS[key];
  document.getElementById('spots-label').textContent = data.name + ' — Recommended Spots';
  document.getElementById('flies-label').textContent = 'Suggested Flies — ' + data.name;

  // Conditions
  const cg = document.getElementById('conditions-grid');
  const c = data.conditions;
  cg.innerHTML = `
    <div class="cond-item"><div class="cond-value">${c.cfs}</div><div class="cond-key">Flow (CFS)</div></div>
    <div class="cond-item"><div class="cond-value">${c.clarity}</div><div class="cond-key">Clarity</div></div>
    <div class="cond-item"><div class="cond-value">${c.temp}</div><div class="cond-key">Water Temp</div></div>
    <div class="cond-item" style="grid-column:1/-1"><div class="cond-value" style="font-size:.75rem">${c.regulation}</div><div class="cond-key">Regulation</div></div>
  `;

  // Built-in spots + custom pins
  const sc = document.getElementById('spots-container');
  sc.innerHTML = '';
  const customPins = loadPins(key);
  const allSpots = [
    ...data.spots.map(s => ({ ...s, custom: false })),
    ...customPins
  ];

  allSpots.forEach(spot => {
    const div = document.createElement('div');
    div.className = 'spot-card' + (spot.custom ? ' custom-card' : '');
    div.onclick = () => selectSpot(div, spot, data.name);

    const badge = spot.custom
      ? `<div class="spot-type custom">📍 My Spot</div>`
      : `<div class="spot-type ${spot.euroReady ? 'euro' : ''}">${spot.euroReady ? '⊕ Euro Ready' : spot.type}</div>`;

    const descText = spot.custom
      ? (spot.notes || 'No notes saved.')
      : spot.desc;

    const metaRow = spot.custom ? '' : `
      <div class="spot-meta">
        <div class="meta-item"><strong>Type:</strong> ${spot.type}</div>
        <div class="meta-item"><strong>Pressure:</strong> ${spot.pressure}</div>
      </div>`;

    // Access point intel — the reliable, named landmark you navigate to.
    const accessRow = spot.custom ? '' : `
      <div class="access-row">
        <span class="access-icon">🅿️</span>
        <span><strong>Access:</strong> ${spot.access}</span>
      </div>`;

    // Rich detail — seasonal timing, water-reading, rigging, regs.
    // Collapsed by default to keep the list scannable; tap to expand.
    const detailBlock = spot.custom ? '' : `
      <details class="spot-details" onclick="event.stopPropagation()">
        <summary>Full intel — timing · water · rigging · regs</summary>
        <div class="detail-grid">
          <div class="detail-item"><span class="detail-key">🗓 When it fishes</span><span>${spot.season || '—'}</span></div>
          <div class="detail-item"><span class="detail-key">🌊 Reading the water</span><span>${spot.water || '—'}</span></div>
          <div class="detail-item"><span class="detail-key">🎣 Rigging</span><span>${spot.rigging || '—'}</span></div>
          <div class="detail-item"><span class="detail-key">📋 Regulations</span><span>${spot.regs || 'Verify current CDFW regs.'}</span></div>
          <div class="detail-item"><span class="detail-key">📊 Pressure</span><span>${spot.pressure || '—'}</span></div>
        </div>
        <button class="detail-nav-btn" onclick="askNavigation('${(spot.name||'').replace(/'/g,"\\\\'")}','${(spot.access||'').replace(/'/g,"\\\\'")}',event)">🧭 Get directions &amp; the walk to water</button>
      </details>`;

    // Map links ONLY for custom pins (real coordinates you saved yourself).
    // Built-in spots are intel-only — no fabricated pins.
    const coordChip = spot.custom
      ? `<div class="coord-chip">${spot.lat.toFixed(4)}°N, ${Math.abs(spot.lng).toFixed(4)}°W &nbsp;·&nbsp; your saved pin</div>`
      : '';

    const links = spot.custom
      ? customMapLinks(spot.lat, spot.lng, spot.name)
      : '';

    div.innerHTML = `
      <div class="spot-header">
        <div class="spot-name">${spot.name}</div>
        ${badge}
      </div>
      ${coordChip}
      <div class="spot-desc">${descText}</div>
      ${metaRow}
      ${accessRow}
      ${detailBlock}
      ${links}
    `;
    sc.appendChild(div);
  });

  // Flies
  const fc = document.getElementById('flies-container');
  fc.innerHTML = '';
  data.flies.forEach(fly => {
    const tags = fly.tags.map(t => `<span class="fly-tag tag-${t}">${t==='euro'?'Euro Nymph':t}</span>`).join('');
    const div = document.createElement('div');
    div.className = 'fly-row';
    div.innerHTML = `<div class="fly-icon">${fly.icon}</div><div><div class="fly-name">${fly.name}${tags}</div><div class="fly-detail">${fly.detail}</div></div>`;
    fc.appendChild(div);
  });

  selectedSpot = null;
  document.getElementById('intel-text').innerHTML = 'Select a spot above for spot-specific intel, or ask a question about <em>' + data.name + '</em> below.';
}

function renderHatches(month) {
  const hc = document.getElementById('hatch-container');
  hc.innerHTML = '';
  HATCHES[month].forEach(h => {
    const div = document.createElement('div');
    div.className = 'hatch-row';
    div.innerHTML = `<div class="hatch-active ${h.active?'on':''}"></div><div class="hatch-insect">${h.name}</div><div class="hatch-time">${h.active?'Active now':'Dormant'}</div>`;
    hc.appendChild(div);
  });
}

function selectRiver(btn, key) {
  document.querySelectorAll('.river-btn').forEach(b => b.classList.remove('active'));
  btn.classList.add('active');
  currentRiver = key;
  renderRiver(key);
}

function selectSpot(el, spot, riverName) {
  document.querySelectorAll('.spot-card').forEach(c => c.classList.remove('selected'));
  el.classList.add('selected');
  selectedSpot = spot;
  const intelText = document.getElementById('intel-text');
  intelText.innerHTML = `<span class="loading-dots">Loading intel for <em>${spot.name}</em></span>`;
  fetchSpotIntel(spot, riverName);
}

// ── AI Intel ───────────────────────────────────────────────────────
async function fetchSpotIntel(spot, riverName) {
  const months=['January','February','March','April','May','June','July','August','September','October','November','December'];
  const month = months[new Date().getMonth()];
  const euroNote = spot.custom ? 'advise on technique based on the water type if known' : (spot.euroReady ? 'good euro nymphing water' : 'not ideal for euro nymphing — suggest best technique');
  const locHint = spot.custom ? ` (coordinates: ${spot.lat}, ${spot.lng})` : '';
  const prompt = `You are a fly fishing guide specializing in Northern California rivers. Give concise, practical fishing intel (3–4 sentences) for: ${spot.name} on the ${riverName}${locHint}. It is ${month}. Focus on: current likely conditions, best approach/technique (note this is ${euroNote}), and one specific tip. Be direct, guide-speak. No fluff.`;

  const out = document.getElementById('intel-text');
  const staticFallback = spot.custom
    ? `<em>${spot.name}</em> — your custom pin at ${spot.lat.toFixed(4)}°N, ${Math.abs(spot.lng).toFixed(4)}°W on the ${riverName}. ${spot.notes || ''} Open in Google Maps or onX to navigate there.`
    : `<em>${spot.name}</em> is ${spot.type.toLowerCase()} water on the ${riverName}. ${spot.desc} ${spot.euroReady ? 'This is classic euro nymphing water — use a 10–11ft rod, 20ft sighter, and two tungsten nymphs.' : 'Approach with a standard dry-dropper or indicator rig.'} <em>Getting there:</em> ${spot.access || 'see access notes'}. Save a pin once you find the water.`;

  try {
    let text = '';
    try { text = await callClaude(prompt, true); }       // try with web search
    catch (e1) { text = await callClaude(prompt, false); } // retry without it
    out.innerHTML = text ? highlightKeywords(text) : highlightKeywords(staticFallback);
  } catch (e) {
    // Total failure — fall back to the built-in description (always useful).
    out.innerHTML = highlightKeywords(staticFallback);
  }
}

async function askAI() {
  const input = document.getElementById('ask-input');
  const btn   = document.getElementById('ask-btn');
  const q = input.value.trim();
  if (!q) return;
  const riverName = RIVERS[currentRiver].name;
  btn.disabled = true;
  btn.textContent = 'Asking…';
  document.getElementById('intel-text').innerHTML = `<span class="loading-dots">Searching for intel</span>`;
  const prompt = `You are a fly fishing guide and local navigation expert for Northern California rivers, currently advising about the ${riverName}. Answer this question concisely and practically (3–6 sentences, guide-speak): "${q}".

If the question is about getting to a spot or river access, give: (1) driving directions to the named access point (nearest highway, exit, road, parking area), and (2) the on-foot/wading route from parking down to the water — distance, terrain, hazards, where to enter. Use web search for current road/access conditions and flag anything seasonal (gates, closures, snow, permits). If you're not certain of a specific access detail, say so and tell them to verify with the land manager or a local fly shop rather than guessing. Include euro nymphing notes only if relevant to a fishing question.`;
  await runIntelQuery(prompt, riverName);
  btn.disabled = false;
  btn.textContent = 'Ask';
  input.value = '';
}

// Triggered from a spot's "Get directions" button — asks the AI for driving +
// walk-to-water navigation for that specific access point.
async function askNavigation(spotName, access, event) {
  if (event) event.stopPropagation();
  const riverName = RIVERS[currentRiver].name;
  // Scroll the intel box into view and show loading.
  document.querySelector('.intel-box').scrollIntoView({ behavior:'smooth', block:'center' });
  document.getElementById('intel-text').innerHTML = `<span class="loading-dots">Mapping the route to ${spotName}</span>`;
  const prompt = `You are a fly fishing guide and local navigation expert for the ${riverName} in Northern California. The angler wants to reach this spot: "${spotName}". The known access point is: "${access}".

Give practical navigation in two parts:
1) DRIVING — from the nearest major highway/town: which exit, which roads, road surface (paved/dirt/4WD), and exactly where to park. Note any gates, seasonal closures, permits, or day-use fees.
2) ON FOOT TO THE WATER — from that parking area: direction, distance, terrain, trail or bushwhack, hazards (steep descent, slick rock, high water), and where to enter the river.

Use web search for current conditions. Be honest: if a specific detail isn't something you can confirm, say so and point them to the land manager (USFS, BLM, state park) or a local fly shop. Keep it tight and usable streamside.`;
  await runIntelQuery(prompt, riverName);
}

// ── AI backend configuration ───────────────────────────────────────
// The app talks to YOUR serverless proxy, which holds the Gemini API key
// secretly and forwards requests to Google. Set this to your deployed
// Cloudflare Worker (or Vercel function) URL. See gemini-proxy-worker.js.
// Example: "https://drift-gemini.yourname.workers.dev"
const AI_PROXY_URL = "https://rough-hat-b400.christiangodsey.workers.dev";

// Shared AI call used by every intel/navigation feature.
// `useWebSearch` toggles Gemini's Google Search grounding (current road/flow
// conditions). The proxy reads this flag and enables grounding accordingly.
async function callAI(prompt, useWebSearch) {
  if (!AI_PROXY_URL || AI_PROXY_URL.includes("YOUR-WORKER-SUBDOMAIN")) {
    throw new Error("AI proxy not configured yet — set AI_PROXY_URL to your Worker URL.");
  }
  const response = await fetch(AI_PROXY_URL, {
    method: "POST",
    headers: { "Content-Type": "application/json" },
    body: JSON.stringify({ prompt, useWebSearch: !!useWebSearch })
  });
  const data = await response.json().catch(() => ({}));
  if (!response.ok || data.error) {
    const msg = (data.error && (data.error.message || data.error)) || `HTTP ${response.status}`;
    throw new Error(typeof msg === 'string' ? msg : JSON.stringify(msg));
  }
  // Proxy returns { text: "..." }.
  const text = (data.text || '').trim();
  if (!text) throw new Error('Empty response from AI');
  return text;
}

// Back-compat alias so existing callers keep working.
async function callClaude(prompt, useWebSearch) {
  return callAI(prompt, useWebSearch);
}

async function runIntelQuery(prompt, riverName) {
  const out = document.getElementById('intel-text');
  // Attempt 1: with web search (current conditions/road status).
  try {
    const text = await callClaude(prompt, true);
    if (text) { out.innerHTML = highlightKeywords(text); return; }
    throw new Error('empty');
  } catch (e1) {
    // Attempt 2: retry without web search — slower/less current but reliable.
    out.innerHTML = `<span class="loading-dots">Web lookup unavailable — answering from knowledge</span>`;
    try {
      const noteForModel = prompt + `\n\n(Note: live web lookup is unavailable. Answer from your own knowledge. Be explicit that road/access conditions should be verified with the land manager or a local fly shop, since you cannot check current status.)`;
      const text = await callClaude(noteForModel, false);
      if (text) {
        out.innerHTML = highlightKeywords(text)
          + `<div style="margin-top:10px;font-family:'IBM Plex Mono',monospace;font-size:.62rem;color:var(--mist);">⚠︎ Answered without a live web check — verify current road, gate, and flow conditions before you go.</div>`;
        return;
      }
      throw new Error('empty');
    } catch (e2) {
      out.innerHTML = `<em>Couldn't reach the AI service.</em> (${(e2 && e2.message) || 'unknown error'}) `
        + `For directions, try Google Maps to the access landmark; verify road and flow conditions at waterdata.usgs.gov or with a local fly shop for the ${riverName}.`;
    }
  }
}

function highlightKeywords(text) {
  return text
    .replace(/\b(euro nymph(?:ing)?|tight[- ]line|tungsten|sighter)\b/gi,'<em>$1</em>')
    .replace(/\b(hatching?|spinner fall|emerger|rising)\b/gi,'<em>$1</em>');
}

init();
</script>
</body>
</html>
