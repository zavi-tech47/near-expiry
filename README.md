[index.html](https://github.com/user-attachments/files/36972889/index.html)
# near-expiry<!DOCTYPE html>
<html>
<head>
<base target="_top">
<title>Near Expiry</title>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1, viewport-fit=cover">
<style>
  :root { --navy:#1F3864; --navy2:#2C4F8A; --red:#C62828; --amber:#B26B00; --gold:#C99A00; --green:#2E7D32;
          --line:#DDE2EA; --bg:#F2F4F8; --muted:#667085; --ink:#1A1F2B; }
  * { box-sizing:border-box; -webkit-tap-highlight-color:transparent; }
  html, body { margin:0; background:var(--bg); color:var(--ink); font-family:Arial, Helvetica, sans-serif; font-size:16px; }
  body { padding-bottom:96px; }
  button { font-family:inherit; cursor:pointer; }

  header { background:linear-gradient(135deg, var(--navy), var(--navy2)); color:#fff; padding:12px 14px 14px; position:sticky; top:0; z-index:20;
           box-shadow:0 2px 8px rgba(0,0,0,.15); }
  .brand { display:flex; align-items:center; gap:10px; }
  .brand img { height:40px; max-width:110px; object-fit:contain; background:#fff; border-radius:8px; padding:3px; }
  .brand .t1 { font-size:17px; font-weight:bold; line-height:1.15; }
  .brand .t2 { font-size:12px; opacity:.85; }
  .brand .me { margin-left:auto; background:rgba(255,255,255,.16); border:1px solid rgba(255,255,255,.35); color:#fff;
               border-radius:18px; padding:7px 12px; font-size:13px; max-width:46%; white-space:nowrap; overflow:hidden; text-overflow:ellipsis; }
  .steps { display:flex; gap:6px; margin-top:12px; }
  .steps div { flex:1; height:5px; border-radius:3px; background:rgba(255,255,255,.25); }
  .steps div.on { background:#fff; }
  .stepname { font-size:12px; margin-top:6px; opacity:.9; }

  main { max-width:620px; margin:0 auto; padding:12px; }
  .screen { display:none; } .screen.on { display:block; }
  .card { background:#fff; border:1px solid var(--line); border-radius:14px; padding:14px; margin-bottom:12px; }
  .card h2 { font-size:16px; margin:0 0 10px; color:var(--navy); }
  .muted { color:var(--muted); font-size:13px; }
  label, .lbl { display:block; font-size:13px; font-weight:bold; margin:14px 0 6px; color:#344054; }
  input, select, textarea { width:100%; font-size:17px; padding:12px; min-height:50px; border:1.5px solid var(--line); border-radius:10px;
                            background:#fff; font-family:inherit; color:var(--ink); }
  input:focus, select:focus, textarea:focus { outline:none; border-color:var(--navy2); box-shadow:0 0 0 3px rgba(44,79,138,.15); }
  textarea { min-height:70px; }
  .row { display:flex; gap:10px; } .row > * { flex:1; min-width:0; }

  .btn { display:block; width:100%; border:0; border-radius:12px; padding:15px; font-size:17px; font-weight:bold; min-height:54px; }
  .btn.primary { background:var(--navy); color:#fff; } .btn.primary:disabled { background:#A9B4C6; }
  .btn.green { background:var(--green); color:#fff; }
  .btn.light { background:#E6EBF4; color:var(--navy); }
  .btn.scan { background:var(--navy); color:#fff; font-size:19px; min-height:64px; display:flex; align-items:center; justify-content:center; gap:10px; }
  .linkbtn { background:none; border:0; color:var(--navy2); font-size:14px; padding:10px 0; text-decoration:underline; }

  .pick { display:flex; flex-direction:column; gap:8px; }
  .pick button { text-align:left; background:#fff; border:1.5px solid var(--line); border-radius:12px; padding:14px; font-size:16px; color:var(--ink);
                 min-height:56px; display:flex; align-items:center; gap:10px; }
  .pick button:active { background:#EEF3FB; border-color:var(--navy2); }
  .pick button .av { flex:0 0 38px; height:38px; border-radius:50%; background:#E6EBF4; color:var(--navy); font-weight:bold;
                     display:flex; align-items:center; justify-content:center; font-size:14px; }
  .pick button .tx { flex:1; min-width:0; } .pick button small { display:block; color:var(--muted); font-size:12px; margin-top:2px; }
  .pick button .go { color:var(--muted); font-size:20px; }

  .chips { display:flex; flex-wrap:wrap; gap:8px; }
  .chips.scroll { flex-wrap:nowrap; overflow-x:auto; padding-bottom:4px; }
  .chip { flex:0 0 auto; border:1.5px solid var(--line); background:#fff; border-radius:22px; padding:10px 14px; font-size:15px; color:#344054; min-height:44px; }
  .chip.on { background:var(--navy); border-color:var(--navy); color:#fff; }

  .outlet { background:#EEF3FB; border:1px solid #C9D6EE; border-radius:12px; padding:12px; display:flex; align-items:center; gap:10px; margin-bottom:12px; }
  .outlet .tx { flex:1; min-width:0; font-weight:bold; font-size:15px; } .outlet small { display:block; font-weight:normal; color:var(--muted); font-size:12px; margin-top:2px; }
  .outlet button { background:#fff; border:1px solid #C9D6EE; border-radius:18px; padding:8px 12px; font-size:13px; color:var(--navy); }

  .found { border-radius:12px; padding:12px; margin-top:10px; font-size:15px; display:none; }
  .found.ok { display:block; background:#E9F6EC; border:1px solid #B7DFC0; }
  .found.warn { display:block; background:#FFF6E5; border:1px solid #F1D19A; }
  .found b { display:block; margin-bottom:3px; } .found small { color:#475467; }
  .found .x { float:right; background:none; border:0; color:var(--muted); font-size:13px; text-decoration:underline; padding:0 0 6px 8px; }

  .results { border:1.5px solid var(--line); border-radius:12px; max-height:300px; overflow-y:auto; margin-top:8px; display:none; background:#fff; }
  .results button { display:block; width:100%; text-align:left; background:#fff; border:0; border-bottom:1px solid #EEF0F3; padding:12px; font-size:15px; color:var(--ink); }
  .results button:active { background:#EEF3FB; } .results small { color:var(--muted); display:block; font-size:12px; margin-top:2px; }

  .seg { display:flex; background:#E6EBF4; border-radius:10px; padding:3px; margin-bottom:8px; }
  .seg button { flex:1; border:0; background:none; padding:10px; border-radius:8px; font-size:14px; color:var(--navy); min-height:42px; }
  .seg button.on { background:#fff; font-weight:bold; box-shadow:0 1px 3px rgba(0,0,0,.12); }
  .days { margin-top:8px; font-size:14px; font-weight:bold; min-height:20px; }

  .stepper { display:flex; align-items:stretch; border:1.5px solid var(--line); border-radius:10px; overflow:hidden; background:#fff; }
  .stepper button { flex:0 0 54px; border:0; background:#E6EBF4; color:var(--navy); font-size:24px; font-weight:bold; }
  .stepper input { border:0; border-radius:0; text-align:center; min-height:50px; }

  .item { border:1px solid var(--line); border-left:6px solid var(--muted); border-radius:12px; padding:12px; margin-bottom:10px; background:#fff; }
  .item.s-exp { border-left-color:var(--red); } .item.s-30 { border-left-color:#E5484D; } .item.s-60 { border-left-color:var(--amber); }
  .item.s-90 { border-left-color:var(--gold); } .item.s-ok { border-left-color:var(--green); }
  .item .top { display:flex; gap:8px; align-items:flex-start; } .item .nm { flex:1; font-weight:bold; font-size:15px; }
  .item .del { border:0; background:#FDECEC; color:var(--red); border-radius:16px; padding:6px 12px; font-size:13px; }
  .item .meta { color:#475467; font-size:13px; margin-top:4px; line-height:1.4; }
  .badge { display:inline-block; font-size:12px; font-weight:bold; padding:3px 9px; border-radius:10px; color:#fff; margin-top:6px; }
  .b-exp { background:var(--red); } .b-30 { background:#E5484D; } .b-60 { background:var(--amber); } .b-90 { background:var(--gold); } .b-ok { background:var(--green); } .b-na { background:var(--muted); }
  .empty { text-align:center; color:var(--muted); font-size:14px; padding:14px 0; }

  .bar { position:fixed; left:0; right:0; bottom:0; z-index:30; background:#fff; border-top:1px solid var(--line);
         padding:10px 12px calc(10px + env(safe-area-inset-bottom)); display:none; box-shadow:0 -2px 10px rgba(0,0,0,.08); }
  .bar.on { display:block; } .bar .in { max-width:620px; margin:0 auto; display:flex; gap:10px; align-items:center; }
  .bar .count { flex:0 0 auto; font-size:13px; color:var(--muted); text-align:center; line-height:1.2; }
  .bar .count b { display:block; font-size:22px; color:var(--navy); }

  .toast { position:fixed; left:12px; right:12px; bottom:96px; z-index:40; max-width:596px; margin:0 auto; padding:14px; border-radius:12px;
           font-size:15px; color:#fff; background:#263247; box-shadow:0 6px 18px rgba(0,0,0,.25); display:none; }
  .toast.ok { background:var(--green); } .toast.err { background:var(--red); } .toast.on { display:block; }
  .shade { position:fixed; inset:0; background:rgba(16,24,40,.45); z-index:50; display:none; align-items:flex-end; }
  .shade.on { display:flex; }
  .sheet { background:#fff; width:100%; border-radius:18px 18px 0 0; padding:18px 16px calc(18px + env(safe-area-inset-bottom)); max-width:620px; margin:0 auto; }
  .sheet p { font-size:16px; margin:0 0 16px; line-height:1.4; }

  .done { text-align:center; padding:26px 10px 10px; }
  .done .tick { width:76px; height:76px; border-radius:50%; background:var(--green); color:#fff; font-size:42px; line-height:76px; margin:0 auto 14px; }
  .done h2 { margin:0 0 6px; color:var(--ink); font-size:20px; }
  .hist div { display:flex; justify-content:space-between; gap:8px; padding:10px 0; border-bottom:1px solid #EEF0F3; font-size:14px; }
  .hist div span:last-child { color:var(--muted); white-space:nowrap; }
  /* live scanner */
  .scanner { position:fixed; inset:0; z-index:60; background:#000; display:none; }
  .scanner.on { display:block; }
  .scanner video { position:absolute; inset:0; width:100%; height:100%; object-fit:cover; }
  .scanner .frame { position:absolute; left:8%; right:8%; top:34%; height:22%; border:3px solid #fff; border-radius:14px;
                    box-shadow:0 0 0 9999px rgba(0,0,0,.45); }
  .scanner .laser { position:absolute; left:6%; right:6%; top:50%; height:2px; background:#FF3B30; box-shadow:0 0 8px #FF3B30; animation:sweep 1.6s ease-in-out infinite; }
  @keyframes sweep { 0%,100% { transform:translateY(-38px); } 50% { transform:translateY(38px); } }
  .scanner .frame.hit { border-color:#34C759; }
  .scanner .tip { position:absolute; left:0; right:0; top:calc(34% - 54px); text-align:center; color:#fff; font-size:16px; font-weight:bold; text-shadow:0 1px 3px #000; }
  .scanner .tools { position:absolute; left:12px; right:12px; bottom:calc(18px + env(safe-area-inset-bottom)); display:flex; gap:10px; }
  .scanner .tools button { flex:1; border:0; border-radius:12px; min-height:54px; font-size:16px; font-weight:bold; background:rgba(255,255,255,.92); color:#1F3864; }
  .scanner .tools button.close { background:#fff; }
  #loading { text-align:center; padding:60px 10px; color:var(--muted); }
  .help { text-align:center; color:var(--muted); font-size:12px; padding:6px 0 0; }
</style>
</head>
<body>
<header>
  <div class="brand">
    <img id="logo" alt="" style="display:none">
    <div><div class="t1" id="coName">Near Expiry</div><div class="t2" id="coSub">Route 826</div></div>
    <button class="me" id="meBtn" type="button" style="display:none"></button>
  </div>
  <div class="steps"><div id="st1"></div><div id="st2"></div><div id="st3"></div></div>
  <div class="stepname" id="stepName">Loading…</div>
</header>

<main>
  <div id="loading">Loading outlets and products…</div>

  <section class="screen" id="sMe">
    <div class="card">
      <h2>Who are you?</h2>
      <div class="muted" style="margin-bottom:10px">Tap your name. The phone will remember it.</div>
      <div class="pick" id="meList"></div>
    </div>
  </section>

  <section class="screen" id="sOutlet">
    <div class="card" id="resumeCard" style="display:none;background:#FFF6E5;border-color:#F1D19A">
      <b id="resumeText"></b>
      <div style="height:10px"></div>
      <button class="btn primary" id="resumeBtn" type="button">Continue that visit</button>
    </div>
    <div class="card">
      <h2>Which outlet are you in?</h2>
      <input id="oq" type="search" placeholder="Search outlet" autocomplete="off">
      <div style="height:10px"></div>
      <div class="pick" id="outletList"></div>
      <button class="linkbtn" id="allOutlets" type="button">Show all outlets</button>
      <label for="vdate">Visit date</label>
      <input type="date" id="vdate">
    </div>
    <div class="card" id="histCard" style="display:none">
      <h2>Sent today from this phone</h2>
      <div class="hist" id="hist"></div>
    </div>
  </section>

  <section class="screen" id="sItems">
    <div class="outlet"><div class="tx" id="oName"></div><button type="button" id="chOutlet">Change</button></div>

    <div class="card">
      <h2>Add a near-expiry item</h2>
      <button class="btn scan" id="scan" type="button"><span style="font-size:24px">📷</span><span> Scan barcode</span></button>
      <input type="file" id="cam" accept="image/*" capture="environment" style="display:none">
      <div class="muted" style="text-align:center;margin-top:6px">Hold the barcode in front of the camera. It reads by itself.</div>

      <label for="bc">Or type the barcode</label>
      <div class="row">
        <input id="bc" inputmode="numeric" autocomplete="off" placeholder="Barcode number" maxlength="40" style="flex:3">
        <button class="btn light" id="bcGo" type="button" style="flex:1;min-height:50px;padding:10px">Find</button>
      </div>
      <button class="linkbtn" id="byName" type="button">No barcode? Search by product name</button>
      <div id="nameBox" style="display:none">
        <input id="q" type="search" placeholder="e.g. Rahma 750, Tiffany, Noor" autocomplete="off">
        <div class="chips scroll" id="cats" style="margin-top:8px"></div>
        <div class="results" id="res"></div>
        <button class="linkbtn" id="otherSku" type="button">Not in the list? Type the name</button>
        <div id="otherBox" style="display:none"><input id="otherName" maxlength="200" placeholder="Product name as on the pack"></div>
      </div>
      <div class="found" id="found"></div>

      <div class="lbl">Expiry date <span style="color:var(--red)">*</span></div>
      <div class="seg" id="expMode"><button type="button" class="on" data-m="d">Full date</button><button type="button" data-m="m">Month / Year only</button></div>
      <input type="date" id="exp">
      <div class="row" id="expMY" style="display:none"><select id="expM"></select><select id="expY"></select></div>
      <div class="days" id="days"></div>

      <label for="qty">Quantity <span class="muted">(optional)</span></label>
      <div class="stepper"><button type="button" id="qMinus">−</button><input type="number" id="qty" min="0" step="1" inputmode="numeric" placeholder="-"><button type="button" id="qPlus">+</button></div>
      <div class="lbl">UOM <span class="muted">(optional)</span></div>
      <div class="chips" id="uom"></div>

      <label for="batch">Batch / lot no <span class="muted">(optional)</span></label>
      <input id="batch" maxlength="60" autocomplete="off">

      <div class="lbl">Where is it?</div>
      <div class="chips" id="loc"></div>
      <div class="lbl">What should happen?</div>
      <div class="chips" id="act"></div>

      <button class="linkbtn" id="remBtn" type="button">+ Add a remark</button>
      <textarea id="rem" maxlength="300" style="display:none" placeholder="Remark"></textarea>
      <div style="height:12px"></div>
      <button class="btn green" id="add" type="button">+ Add this item</button>
    </div>

    <div class="card">
      <h2 id="listTitle">Items in this visit</h2>
      <div id="items"></div>
    </div>
    <div class="help" id="help1"></div>
  </section>

  <section class="screen" id="sDone">
    <div class="card done">
      <div class="tick">✓</div>
      <h2 id="doneTitle">Sent</h2>
      <div class="muted" id="doneSub"></div>
      <div style="height:18px"></div>
      <button class="btn primary" id="nextOutlet" type="button">Next outlet</button>
      <div style="height:10px"></div>
      <button class="btn light" id="sameOutlet" type="button">Add more at this outlet</button>
    </div>
    <div class="help" id="help2"></div>
  </section>
</main>

<div class="bar" id="bar"><div class="in">
  <div class="count"><b id="cnt">0</b>items</div>
  <button class="btn primary" id="submit" type="button" disabled>Send visit</button>
</div></div>

<div class="scanner" id="scanner">
  <video id="vid" playsinline muted autoplay></video>
  <div class="tip" id="scanTip">Point the camera at the barcode</div>
  <div class="frame" id="frame"><div class="laser"></div></div>
  <div class="tools">
    <button type="button" id="torch" style="display:none">🔦 Light</button>
    <button type="button" id="usePhoto">📷 Take photo</button>
    <button type="button" class="close" id="scanClose">✕ Close</button>
  </div>
</div>

<div class="toast" id="toast"></div>
<div class="shade" id="shade"><div class="sheet">
  <p id="askText"></p>
  <div class="row"><button class="btn light" id="askNo" type="button">No</button><button class="btn primary" id="askYes" type="button">Yes</button></div>
</div></div>

<script>
/* ===== Settings for hosting this page OUTSIDE Google (GitHub Pages) =====
   Paste your Apps Script web app URL (ends with /exec) between the quotes.
   Inside Google Apps Script this is ignored. */
var API_URL = 'https://script.google.com/macros/s/AKfycbzTD-ctozYF5b2mvfBPAESh_-XHUwHadbkRRy8wlQFJA6FY6QVpcGHKrL67cqMp5B_x/exec';

/* When the page is not running inside Apps Script, talk to the web app over the internet. */
(function () {
  if (window.google && google.script && google.script.run) return;
  function call(name, arg, ok, bad) {
    if (!API_URL) { bad(new Error('API_URL is not set in this page')); return; }
    var req = name === 'getMaster'
      ? fetch(API_URL + '?api=master', { redirect: 'follow' })
      : fetch(API_URL, { method: 'POST', redirect: 'follow', headers: { 'Content-Type': 'text/plain;charset=utf-8' }, body: JSON.stringify(arg) });
    req.then(function (r) { return r.json(); })
      .then(function (j) { if (j && j.ok) ok(j.data); else bad(new Error((j && j.error) || 'Server error')); })
      .catch(function () { bad(new Error('no connection')); });
  }
  function runner(ok, bad) {
    return {
      withSuccessHandler: function (f) { return runner(f, bad); },
      withFailureHandler: function (f) { return runner(ok, f); },
      getMaster: function () { call('getMaster', null, ok || function () {}, bad || function () {}); },
      submitVisit: function (v) { call('submitVisit', v, ok || function () {}, bad || function () {}); }
    };
  }
  window.google = window.google || {};
  google.script = { run: runner(null, null) };
})();
</script>
<script>
(function () {
  var M = null, items = [], pick = null, BC = {}, skuCat = {}, cat = 'All', showAll = false, sending = false;
  var me = '', outlet = null, unit = '', loc = 'Shelf', act = 'Return / pick up', expMode = 'd';
  var UOMS = ['Pcs', 'Case'];
  var LOCS = ['Shelf', 'Store room', 'Chiller', 'Freezer', 'Promo stand'];
  var ACTS = ['Return / pick up', 'Swap', 'Price-off / promo', 'Move to front', 'No action'];
  var MONTHS = ['Jan', 'Feb', 'Mar', 'Apr', 'May', 'Jun', 'Jul', 'Aug', 'Sep', 'Oct', 'Nov', 'Dec'];
  var $ = function (id) { return document.getElementById(id); };
  var store = {
    get: function (k) { try { return JSON.parse(localStorage.getItem('ne826_' + k)); } catch (e) { return null; } },
    set: function (k, v) { try { localStorage.setItem('ne826_' + k, JSON.stringify(v)); } catch (e) {} }
  };
  function el(tag, cls, text) { var e = document.createElement(tag); if (cls) e.className = cls; if (text != null) e.textContent = text; return e; }
  function initials(n) { return n.split(/\s+/).map(function (w) { return w[0] || ''; }).join('').slice(0, 2).toUpperCase(); }
  function nice(n) { return String(n || '').replace(/_/g, ' '); }
  function uomChips() { chipGroup('uom', UOMS, function () { return unit; }, function (v) { unit = unit === v ? '' : v; }); }

  var tt = null;
  function toast(text, kind) {
    var t = $('toast'); t.textContent = text; t.className = 'toast on ' + (kind || '');
    clearTimeout(tt); tt = setTimeout(function () { t.className = 'toast'; }, kind === 'err' ? 6000 : 3000);
  }
  var askCb = null;
  function ask(text, yesLabel, cb) { $('askText').textContent = text; $('askYes').textContent = yesLabel || 'Yes'; askCb = cb; $('shade').className = 'shade on'; }
  $('askNo').onclick = function () { $('shade').className = 'shade'; askCb = null; };
  $('askYes').onclick = function () { $('shade').className = 'shade'; var c = askCb; askCb = null; if (c) c(); };

  function show(id) {
    ['sMe', 'sOutlet', 'sItems', 'sDone'].forEach(function (s) { $(s).className = 'screen' + (s === id ? ' on' : ''); });
    var step = { sMe: 1, sOutlet: 1, sItems: 2, sDone: 3 }[id];
    [1, 2, 3].forEach(function (i) { $('st' + i).className = i <= step ? 'on' : ''; });
    $('stepName').textContent = { sMe: 'Step 1 of 3 · Your name', sOutlet: 'Step 1 of 3 · Choose outlet', sItems: 'Step 2 of 3 · Add items', sDone: 'Step 3 of 3 · Sent' }[id];
    $('bar').className = 'bar' + (id === 'sItems' ? ' on' : '');
    if (id === 'sDone') $('toast').className = 'toast';
    $('meBtn').style.display = me ? 'block' : 'none';
    window.scrollTo(0, 0);
  }

  function start(m) {
    M = m;
    $('coName').textContent = m.company || 'Near Expiry';
    $('coSub').textContent = 'Near Expiry · Route ' + m.route + (m.companySub ? ' · ' + m.companySub : '');
    if (m.logo) { $('logo').onerror = function () { this.style.display = 'none'; }; $('logo').src = m.logo; $('logo').style.display = 'block'; }
    if (m.help) { $('help1').textContent = $('help2').textContent = 'Need help? ' + m.help; }
    m.skus.forEach(function (s) { skuCat[s[0]] = s[2]; });
    (m.barcodes || []).forEach(function (b) { var k = normBc(b[0]); if (k && !BC[k]) BC[k] = b; });

    var names = [];
    m.outlets.forEach(function (o) { if (names.indexOf(o[2]) < 0) names.push(o[2]); });
    names.sort();
    names.forEach(function (n) {
      var count = m.outlets.filter(function (o) { return o[2] === n; }).length;
      var b = rowBtn(initials(n), n, count + (count === 1 ? ' outlet' : ' outlets'));
      b.onclick = function () { me = n; store.set('merch', n); $('meBtn').textContent = '👤 ' + n; renderOutlets(); show('sOutlet'); };
      $('meList').appendChild(b);
    });

    var cats = ['All'];
    m.skus.forEach(function (s) { if (cats.indexOf(s[2]) < 0) cats.push(s[2]); });
    cats.forEach(function (c) {
      var b = el('button', 'chip' + (c === 'All' ? ' on' : ''), c); b.type = 'button';
      b.onclick = function () { cat = c; Array.prototype.forEach.call($('cats').children, function (x) { x.classList.toggle('on', x === b); }); search(); };
      $('cats').appendChild(b);
    });
    uomChips();
    chipGroup('loc', LOCS, function () { return loc; }, function (v) { loc = v; });
    chipGroup('act', ACTS, function () { return act; }, function (v) { act = v; });

    var y = Number(m.today.slice(0, 4));
    MONTHS.forEach(function (mn, i) { var o = el('option', null, mn); o.value = String(i + 1); $('expM').appendChild(o); });
    for (var k = y - 1; k <= y + 4; k++) { var o = el('option', null, String(k)); o.value = String(k); $('expY').appendChild(o); }
    $('expM').value = String(Number(m.today.slice(5, 7))); $('expY').value = String(y);

    $('vdate').value = m.today;
    var saved = store.get('merch');
    if (saved && names.indexOf(saved) >= 0) { me = saved; $('meBtn').textContent = '👤 ' + me; }
    var d = store.get('draft');
    if (d && d.items && d.items.length) {
      items = d.items;
      var o2 = m.outlets.filter(function (x) { return x[0] === d.siteId; })[0];
      if (o2) {
        $('resumeText').textContent = items.length + ' unsent item(s) for ' + o2[1]; $('resumeCard').style.display = 'block';
        $('resumeBtn').onclick = function () { if (d.date) $('vdate').value = d.date; openOutlet(o2); };
      }
    }
    renderHist();
    $('loading').style.display = 'none';
    if (me) { renderOutlets(); show('sOutlet'); } else show('sMe');
  }

  function rowBtn(av, title, sub) {
    var b = el('button'); b.type = 'button';
    b.appendChild(el('span', 'av', av));
    var t = el('span', 'tx', title); if (sub) t.appendChild(el('small', null, sub)); b.appendChild(t);
    b.appendChild(el('span', 'go', '›'));
    return b;
  }

  function chipGroup(id, vals, get, set) {
    var box = $(id); box.innerHTML = '';
    vals.forEach(function (v) {
      var b = el('button', 'chip' + (get() === v ? ' on' : ''), v); b.type = 'button';
      b.onclick = function () { set(v); chipGroup(id, vals, get, set); if (id === 'uom') renderFound(); };
      box.appendChild(b);
    });
  }

  function renderOutlets() {
    var q = $('oq').value.trim().toLowerCase(), box = $('outletList'); box.innerHTML = '';
    var list = M.outlets.filter(function (o) { return (showAll || o[2] === me) && (!q || (o[1] + ' ' + o[0]).toLowerCase().indexOf(q) >= 0); });
    if (!list.length) box.appendChild(el('div', 'empty', 'No outlet found.'));
    list.forEach(function (o) {
      var b = rowBtn('🏪', o[1], 'Site ' + o[0] + (o[2] !== me ? ' · ' + o[2] : ''));
      b.onclick = function () { openOutlet(o); };
      box.appendChild(b);
    });
    $('allOutlets').textContent = showAll ? 'Show only my outlets' : 'Show all Route ' + M.route + ' outlets';
  }

  function openOutlet(o) {
    var d = store.get('draft');
    if (items.length && d && d.siteId && d.siteId !== o[0]) {
      var old = M.outlets.filter(function (x) { return x[0] === d.siteId; })[0];
      return ask('You have ' + items.length + ' unsent item(s) for ' + (old ? old[1] : 'another outlet') + '. Delete them and start ' + o[1] + '?',
        'Delete & start', function () { items = []; store.set('draft', null); $('resumeCard').style.display = 'none'; openOutlet(o); });
    }
    outlet = o;
    $('oName').textContent = o[1];
    $('oName').appendChild(el('small', null, 'Site ' + o[0] + ' · Visit ' + $('vdate').value));
    save(false); renderItems(); resetForm(); show('sItems');
  }

  function renderHist() {
    var h = (store.get('hist') || []).filter(function (x) { return x.day === M.today; }), box = $('hist');
    box.innerHTML = '';
    $('histCard').style.display = h.length ? 'block' : 'none';
    h.slice().reverse().forEach(function (x) { var r = el('div'); r.appendChild(el('span', null, x.outlet)); r.appendChild(el('span', null, x.n + ' items · ' + x.time)); box.appendChild(r); });
  }

  function normBc(x) { return String(x || '').replace(/\D/g, '').replace(/^0+/, ''); }

  function lookupBarcode() {
    var raw = $('bc').value.trim();
    if (!raw) return;
    var b = BC[normBc(raw)];
    if (b) {
      pick = { sku: b[1], name: b[2] || b[1], category: skuCat[b[1]] || 'Product', price: b[4], uom: b[3] };
      if (b[3] && UOMS.indexOf(b[3]) >= 0) { unit = b[3]; uomChips(); }
      $('nameBox').style.display = 'none';
    } else {
      pick = null;
    }
    renderFound();
  }

  function priceFor(sku, u, fallback) {
    if (sku && u) { for (var k in BC) { if (BC[k][1] === sku && String(BC[k][3]).toLowerCase() === u.toLowerCase()) return BC[k][4]; } }
    return fallback || '';
  }

  function renderFound() {
    var f = $('found'); f.innerHTML = ''; f.className = 'found';
    var raw = $('bc').value.trim();
    if (pick) {
      var x = el('button', 'x', 'Clear'); x.type = 'button'; x.onclick = clearPick; f.appendChild(x);
      f.appendChild(el('b', null, '✓ ' + nice(pick.name)));
      var p = priceFor(pick.sku, unit, pick.price), u = unit || pick.uom;
      f.appendChild(el('small', null, pick.category + (raw ? ' · ' + raw : '') + (p ? ' · OMR ' + p + (u ? ' per ' + u : '') : '')));
      f.className = 'found ok';
    } else if (raw) {
      var x2 = el('button', 'x', 'Clear'); x2.type = 'button'; x2.onclick = clearPick; f.appendChild(x2);
      f.appendChild(el('b', null, 'Barcode ' + raw + ' is not in the list'));
      f.appendChild(el('small', null, 'It will still be saved. Tap "Search by product name" to choose the product, or just add it.'));
      f.className = 'found warn';
    }
  }
  function clearPick() { pick = null; $('bc').value = ''; $('otherName').value = ''; $('otherBox').style.display = 'none'; renderFound(); }

  function search() {
    var q = $('q').value.trim().toLowerCase(), res = $('res');
    res.innerHTML = '';
    if (!q && cat === 'All') { res.style.display = 'none'; return; }
    var words = q.split(/\s+/).filter(Boolean);
    var hits = M.skus.filter(function (s) {
      if (cat !== 'All' && s[2] !== cat) return false;
      var t = (s[1] + ' ' + s[0]).toLowerCase().replace(/_/g, ' ');
      return words.every(function (w) { return t.indexOf(w) >= 0; });
    }).slice(0, 60);
    if (!hits.length) res.appendChild(el('div', 'empty', 'No match. Try fewer words.'));
    hits.forEach(function (s) {
      var b = el('button', null, nice(s[1])); b.type = 'button';
      b.appendChild(el('small', null, s[2] + ' · ' + s[0]));
      b.onclick = function () {
        pick = { sku: s[0], name: s[1], category: s[2] };
        for (var k in BC) { if (BC[k][1] === s[0]) { pick.price = BC[k][4]; pick.uom = BC[k][3]; break; } }
        res.style.display = 'none'; $('q').value = ''; $('nameBox').style.display = 'none'; renderFound();
      };
      res.appendChild(b);
    });
    res.style.display = 'block';
  }

  var zxing = null;
  function loadZxing() {
    if (zxing) return zxing;
    var urls = ['https://unpkg.com/@zxing/library@0.21.3/umd/index.min.js',
                'https://cdn.jsdelivr.net/npm/@zxing/library@0.21.3/umd/index.min.js'];
    zxing = new Promise(function (ok, bad) {
      (function next(i) {
        if (window.ZXing) return ok(window.ZXing);
        if (i >= urls.length) { zxing = null; return bad(new Error('scanner did not load')); }
        var s = document.createElement('script'); s.src = urls[i];
        s.onload = function () { ok(window.ZXing); }; s.onerror = function () { next(i + 1); };
        document.head.appendChild(s);
      })(0);
    });
    return zxing;
  }
  function shrink(file) {
    return new Promise(function (ok, bad) {
      var img = new Image(), url = URL.createObjectURL(file);
      img.onload = function () {
        var k = Math.min(1, 1600 / Math.max(img.width, img.height)), c = document.createElement('canvas');
        c.width = Math.round(img.width * k); c.height = Math.round(img.height * k);
        c.getContext('2d').drawImage(img, 0, 0, c.width, c.height); URL.revokeObjectURL(url); ok(c);
      };
      img.onerror = function () { bad(new Error('photo')); };
      img.src = url;
    });
  }
  function viaZxing(canvas) {
    return loadZxing().then(function (Z) {
      var hints = new Map(); hints.set(Z.DecodeHintType.TRY_HARDER, true);
      return new Z.BrowserMultiFormatReader(hints).decodeFromImageUrl(canvas.toDataURL('image/jpeg', 0.9)).then(function (r) { return r.getText(); });
    });
  }
  /* ---------- live camera scanner ---------- */
  var FORMATS = ['ean_13', 'ean_8', 'upc_a', 'upc_e', 'code_128', 'code_39', 'itf'];
  var cam = { stream: null, timer: null, reader: null, busy: false, track: null, torch: false };

  function gotCode(code) {
    code = String(code || '').trim();
    if (!code) return;
    $('frame').classList.add('hit');
    beep(); if (navigator.vibrate) navigator.vibrate(80);
    setTimeout(function () { stopScan(); $('bc').value = code; lookupBarcode(); }, 180);
  }

  function beep() {
    try {
      var C = window.AudioContext || window.webkitAudioContext; if (!C) return;
      var a = beep.ctx || (beep.ctx = new C()), o = a.createOscillator(), g = a.createGain();
      o.frequency.value = 1500; g.gain.value = 0.15; o.connect(g); g.connect(a.destination);
      o.start(); o.stop(a.currentTime + 0.12);
    } catch (e) {}
  }

  function startScan() {
    if (!navigator.mediaDevices || !navigator.mediaDevices.getUserMedia) { photoFallback('This phone browser cannot open the live camera here.'); return; }
    $('frame').classList.remove('hit'); $('scanTip').textContent = 'Starting camera…';
    $('scanner').className = 'scanner on';
    try { beep.ctx = beep.ctx || new (window.AudioContext || window.webkitAudioContext)(); } catch (e) {}
    navigator.mediaDevices.getUserMedia({ audio: false, video: { facingMode: { ideal: 'environment' }, width: { ideal: 1280 }, height: { ideal: 720 } } })
      .then(function (stream) {
        cam.stream = stream; cam.track = stream.getVideoTracks()[0];
        var v = $('vid'); v.srcObject = stream; v.setAttribute('playsinline', ''); v.muted = true;
        return v.play().then(function () {
          $('scanTip').textContent = 'Point the camera at the barcode';
          try {
            var caps = cam.track.getCapabilities ? cam.track.getCapabilities() : {};
            $('torch').style.display = caps.torch ? 'block' : 'none';
            if (caps.focusMode && caps.focusMode.indexOf('continuous') >= 0) cam.track.applyConstraints({ advanced: [{ focusMode: 'continuous' }] });
          } catch (e) {}
          if ('BarcodeDetector' in window) return nativeLoop();
          return zxingLoop();
        });
      })
      .catch(function (e) {
        stopScan();
        var denied = e && (e.name === 'NotAllowedError' || e.name === 'SecurityError');
        photoFallback(denied ? 'Camera permission was blocked. Allow camera for this site in the browser settings, or use a photo.' : 'Live camera could not start.');
      });
  }

  function nativeLoop() {
    var det;
    try { det = new BarcodeDetector({ formats: FORMATS }); } catch (e) { return zxingLoop(); }
    var v = $('vid');
    (function tick() {
      if (!cam.stream) return;
      if (!cam.busy && v.readyState >= 2) {
        cam.busy = true;
        det.detect(v).then(function (r) { cam.busy = false; if (r && r.length && cam.stream) gotCode(r[0].rawValue); })
          .catch(function () { cam.busy = false; });
      }
      cam.timer = setTimeout(tick, 120);
    })();
  }

  // Reads frames from the live video and decodes them with ZXing (used when the phone has no built-in detector).
  function zxingLoop() {
    return loadZxing().then(function (Z) {
      if (!cam.stream) return;
      var hints = new Map();
      hints.set(Z.DecodeHintType.POSSIBLE_FORMATS, [Z.BarcodeFormat.EAN_13, Z.BarcodeFormat.EAN_8, Z.BarcodeFormat.UPC_A,
        Z.BarcodeFormat.UPC_E, Z.BarcodeFormat.CODE_128, Z.BarcodeFormat.CODE_39, Z.BarcodeFormat.ITF]);
      hints.set(Z.DecodeHintType.TRY_HARDER, true);
      var reader = new Z.MultiFormatReader(); reader.setHints(hints);
      var v = $('vid'), c = document.createElement('canvas'), g = c.getContext('2d', { willReadFrequently: true });
      (function tick() {
        if (!cam.stream) return;
        if (v.readyState >= 2 && v.videoWidth) {
          var k = Math.min(1, 960 / v.videoWidth);
          c.width = Math.round(v.videoWidth * k); c.height = Math.round(v.videoHeight * k);
          g.drawImage(v, 0, 0, c.width, c.height);
          try {
            var bmp = new Z.BinaryBitmap(new Z.HybridBinarizer(new Z.HTMLCanvasElementLuminanceSource(c)));
            var r = reader.decode(bmp);
            if (r) { gotCode(r.getText()); return; }
          } catch (e) { /* no barcode in this frame */ }
        }
        cam.timer = setTimeout(tick, 150);
      })();
    }).catch(function () {
      stopScan(); photoFallback('The scanner could not load (no internet?).');
    });
  }

  function stopScan() {
    clearTimeout(cam.timer); cam.timer = null; cam.busy = false;
    if (cam.stream) { cam.stream.getTracks().forEach(function (t) { t.stop(); }); cam.stream = null; }
    cam.track = null; cam.torch = false; $('vid').srcObject = null;
    $('scanner').className = 'scanner';
  }

  function photoFallback(why) {
    toast(why + ' Opening photo mode: take a close, clear photo of the barcode.', 'err');
    setTimeout(function () { $('cam').value = ''; $('cam').click(); }, 400);
  }

  function readBarcode(file) {
    var lbl = $('scan').lastChild;
    $('scan').disabled = true; lbl.textContent = ' Reading…';
    shrink(file).then(function (canvas) {
      if ('BarcodeDetector' in window) {
        return new BarcodeDetector({ formats: ['ean_13', 'ean_8', 'upc_a', 'upc_e', 'code_128', 'code_39', 'itf'] })
          .detect(canvas).then(function (r) { return r.length ? r[0].rawValue : viaZxing(canvas); })
          .catch(function () { return viaZxing(canvas); });
      }
      return viaZxing(canvas);
    }).then(function (code) {
      $('bc').value = code; lookupBarcode();
      if (navigator.vibrate) navigator.vibrate(60);
    }).catch(function () {
      toast('Could not read the barcode. Hold closer with the barcode flat and sharp, or type the number.', 'err');
    }).then(function () { $('scan').disabled = false; lbl.textContent = ' Scan barcode'; });
  }

  function expValue() {
    if (expMode === 'd') return $('exp').value;
    var y = Number($('expY').value), m = Number($('expM').value), last = new Date(y, m, 0).getDate();
    return y + '-' + String(m).padStart(2, '0') + '-' + String(last).padStart(2, '0');
  }
  function daysLeft(exp, visit) {
    if (!exp) return null;
    return Math.round((new Date(exp + 'T00:00:00') - new Date((visit || M.today) + 'T00:00:00')) / 86400000);
  }
  function bucket(d) {
    if (d === null) return ['No date', 'b-na', ''];
    if (d < 0) return ['Expired ' + (-d) + ' days ago', 'b-exp', 's-exp'];
    if (d <= 30) return [d + ' days left', 'b-30', 's-30'];
    if (d <= 60) return [d + ' days left', 'b-60', 's-60'];
    if (d <= M.nearDays) return [d + ' days left', 'b-90', 's-90'];
    return [d + ' days left · not near expiry', 'b-ok', 's-ok'];
  }
  function showDays() {
    var v = expValue(), d = daysLeft(v, $('vdate').value), h = $('days');
    if (d === null) { h.textContent = ''; return; }
    h.textContent = (expMode === 'm' ? 'End of month ' + v + ' · ' : '') + bucket(d)[0];
    h.style.color = d <= 30 ? 'var(--red)' : (d <= M.nearDays ? 'var(--amber)' : 'var(--green)');
  }
  Array.prototype.forEach.call($('expMode').children, function (b) {
    b.onclick = function () {
      expMode = b.getAttribute('data-m');
      Array.prototype.forEach.call($('expMode').children, function (x) { x.classList.toggle('on', x === b); });
      $('exp').style.display = expMode === 'd' ? 'block' : 'none'; $('expMY').style.display = expMode === 'm' ? 'flex' : 'none';
      showDays();
    };
  });

  function resetForm() {
    pick = null; $('bc').value = ''; $('q').value = ''; $('res').style.display = 'none'; $('nameBox').style.display = 'none';
    $('otherName').value = ''; $('otherBox').style.display = 'none';
    $('exp').value = ''; $('qty').value = ''; $('batch').value = ''; $('rem').value = ''; $('rem').style.display = 'none';
    unit = ''; uomChips(); renderFound(); showDays();
  }

  function addItem(force) {
    var bcv = $('bc').value.trim(), other = $('otherBox').style.display !== 'none' ? $('otherName').value.trim() : '';
    var p = pick || (other ? { sku: '', name: other, category: 'Not in list' } : null);
    if (!p && bcv) p = { sku: '', name: 'Barcode ' + bcv + ' (not in list)', category: 'Not in list' };
    if (!p) return toast('First scan the barcode, type it, or search the product name.', 'err');
    var exp = expValue();
    if (!exp) return toast('Enter the expiry date from the pack.', 'err');
    var qs = $('qty').value.trim(), q = qs === '' ? '' : Number(qs);
    if (q !== '' && !(q >= 0)) return toast('Quantity must be a number, or leave it empty.', 'err');
    var d = daysLeft(exp, $('vdate').value);
    if (d > M.nearDays && !force) return ask('This item has ' + d + ' days left (more than ' + M.nearDays + '). Add it anyway?', 'Add anyway', function () { addItem(true); });
    items.push({ barcode: bcv, price: p.price || '', sku: p.sku, name: p.name, category: p.category, batch: $('batch').value.trim(),
      expiry: exp, qty: q, unit: unit, location: loc, action: act, remarks: $('rem').value.trim() });
    save(true); renderItems(); resetForm();
    toast('✓ Added. Scan the next item, or tap Send visit.', 'ok');
    if (navigator.vibrate) navigator.vibrate(40);
    window.scrollTo({ top: 0, behavior: 'smooth' });
  }

  function renderItems() {
    var box = $('items'); box.innerHTML = '';
    $('cnt').textContent = items.length;
    $('submit').disabled = !items.length || sending;
    $('listTitle').textContent = 'Items in this visit (' + items.length + ')';
    if (!items.length) { box.appendChild(el('div', 'empty', 'No items yet. Scan the first one above.')); return; }
    items.forEach(function (it, i) {
      var b = bucket(daysLeft(it.expiry, $('vdate').value));
      var c = el('div', 'item ' + b[2]);
      var top = el('div', 'top'); top.appendChild(el('div', 'nm', nice(it.name)));
      var del = el('button', 'del', 'Remove'); del.type = 'button';
      del.onclick = function () { ask('Remove ' + nice(it.name) + '?', 'Remove', function () { items.splice(i, 1); save(true); renderItems(); }); };
      top.appendChild(del); c.appendChild(top);
      var pr = parseFloat(priceFor(it.sku, it.unit, it.price));
      var val = (it.qty !== '' && !isNaN(pr)) ? ' · OMR ' + (it.qty * pr).toFixed(3) : '';
      c.appendChild(el('div', 'meta', 'Exp ' + it.expiry + (it.qty !== '' ? ' · Qty ' + it.qty + (it.unit ? ' ' + it.unit : '') : '') + val));
      c.appendChild(el('div', 'meta', (it.barcode ? it.barcode + ' · ' : '') + (it.batch ? 'Batch ' + it.batch + ' · ' : '') + it.location + ' · ' + it.action + (it.remarks ? ' · ' + it.remarks : '')));
      c.appendChild(el('span', 'badge ' + b[1], b[0]));
      box.appendChild(c);
    });
  }

  // resetId: the list changed, so it is a new submission (keeps added items from being skipped).
  function save(resetId) {
    var d = store.get('draft') || {};
    store.set('draft', { items: items, siteId: outlet ? outlet[0] : d.siteId, date: $('vdate').value, id: resetId ? null : d.id });
  }

  function submit() {
    if (!items.length || sending || !outlet) return;
    var d = store.get('draft') || {};
    if (!d.id) d.id = 'V' + Date.now().toString(36).toUpperCase() + Math.random().toString(36).slice(2, 6).toUpperCase();
    store.set('draft', { items: items, siteId: outlet[0], date: $('vdate').value, id: d.id });
    sending = true; $('submit').disabled = true; $('submit').textContent = 'Sending…';
    google.script.run
      .withSuccessHandler(function (r) {
        sending = false; $('submit').textContent = 'Send visit';
        var n = items.length;
        var h = store.get('hist') || [];
        h.push({ day: M.today, outlet: outlet[1], n: n, time: new Date().toTimeString().slice(0, 5) });
        store.set('hist', h.slice(-50));
        items = []; store.set('draft', null); renderItems(); renderHist(); $('resumeCard').style.display = 'none';
        $('doneTitle').textContent = (r && r.duplicate ? 'Already sent' : n + (n === 1 ? ' item sent' : ' items sent'));
        $('doneSub').textContent = outlet[1];
        if (navigator.vibrate) navigator.vibrate([40, 60, 40]);
        show('sDone');
      })
      .withFailureHandler(function (e) {
        sending = false; $('submit').textContent = 'Send visit'; renderItems();
        toast('Not sent: ' + (e && e.message ? e.message : 'no signal') + '. Items are kept on this phone. Tap Send visit again.', 'err');
      })
      .submitVisit({ id: d.id, merch: me, siteId: outlet[0], outlet: outlet[1], date: $('vdate').value, items: items });
  }

  $('meBtn').onclick = function () {
    if (items.length) return toast('Send or remove the items in this visit first.', 'err');
    show('sMe');
  };
  $('oq').oninput = renderOutlets;
  $('allOutlets').onclick = function () { showAll = !showAll; renderOutlets(); };
  $('vdate').onchange = function () { save(false); showDays(); };
  $('chOutlet').onclick = function () {
    renderOutlets(); show('sOutlet');
    if (items.length) {
      var o = outlet; $('resumeText').textContent = items.length + ' unsent item(s) for ' + o[1]; $('resumeCard').style.display = 'block';
      $('resumeBtn').onclick = function () { openOutlet(o); };
    }
  };
  $('scan').onclick = startScan;
  $('scanClose').onclick = stopScan;
  $('usePhoto').onclick = function () { stopScan(); $('cam').value = ''; $('cam').click(); };
  $('torch').onclick = function () {
    if (!cam.track) return;
    cam.torch = !cam.torch;
    cam.track.applyConstraints({ advanced: [{ torch: cam.torch }] }).catch(function () {});
  };
  document.addEventListener('visibilitychange', function () { if (document.hidden) stopScan(); });
  $('cam').onchange = function () { if (this.files && this.files[0]) readBarcode(this.files[0]); };
  $('bcGo').onclick = lookupBarcode;
  $('bc').onkeydown = function (e) { if (e.key === 'Enter') { e.preventDefault(); lookupBarcode(); } };
  $('bc').onchange = lookupBarcode;
  $('byName').onclick = function () { var b = $('nameBox'); b.style.display = b.style.display === 'none' ? 'block' : 'none'; if (b.style.display === 'block') $('q').focus(); };
  $('q').oninput = search;
  $('otherSku').onclick = function () { pick = null; $('otherBox').style.display = 'block'; $('otherName').focus(); renderFound(); };
  $('exp').onchange = showDays; $('expM').onchange = showDays; $('expY').onchange = showDays;
  $('qMinus').onclick = function () { var v = Number($('qty').value) || 0; $('qty').value = v > 1 ? v - 1 : ''; };
  $('qPlus').onclick = function () { $('qty').value = (Number($('qty').value) || 0) + 1; };
  $('remBtn').onclick = function () { $('rem').style.display = 'block'; $('rem').focus(); };
  $('add').onclick = function () { addItem(false); };
  $('submit').onclick = submit;
  $('nextOutlet').onclick = function () { outlet = null; $('oq').value = ''; renderOutlets(); show('sOutlet'); };
  $('sameOutlet').onclick = function () { openOutlet(outlet); };

  google.script.run
    .withSuccessHandler(start)
    .withFailureHandler(function (e) { $('loading').textContent = 'Could not load: ' + (e && e.message ? e.message : 'no connection') + '. Close and open the link again.'; })
    .getMaster();
})();
</script>
</body>
</html>
