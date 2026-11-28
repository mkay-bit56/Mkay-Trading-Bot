# Mkay-Trading-Bot
Trading bot
Trading<!doctype html>
<html lang="en">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<meta name="theme-color" content="#080d18">
<title>MKAY Trading Bot — Demo</title>
<style>
:root{--bg:#080d18;--panel:#101a2b;--panel2:#142238;--line:#24344c;--muted:#8da1bd;--text:#edf4ff;--green:#35d39a;--red:#ff667d;--blue:#69a7ff;--gold:#f4c76b}
*{box-sizing:border-box}body{margin:0;background:radial-gradient(circle at 80% -10%,#1a3154 0,transparent 35%),var(--bg);color:var(--text);font:15px/1.5 Inter,system-ui,-apple-system,Segoe UI,Roboto,sans-serif}
.wrap{max-width:1180px;margin:auto;padding:22px}.top{display:flex;align-items:center;justify-content:space-between;gap:16px;margin-bottom:22px}.brand{display:flex;align-items:center;gap:12px}.logo{width:42px;height:42px;border-radius:13px;background:linear-gradient(135deg,#5ea5ff,#765cff);display:grid;place-items:center;font-weight:900;color:white;box-shadow:0 8px 25px #527dff44}.brand h1{font-size:17px;letter-spacing:1.5px;margin:0}.brand small{display:block;color:var(--muted);font-size:11px;letter-spacing:2px}.pill{border:1px solid #286c5a;background:#10372f;color:#8af0c9;border-radius:30px;padding:7px 12px;font-size:12px;font-weight:700}
.grid{display:grid;grid-template-columns:1.55fr 1fr;gap:16px}.panel{background:linear-gradient(160deg,#121f33,#0e1727);border:1px solid var(--line);border-radius:18px;padding:18px;box-shadow:0 14px 40px #0003}.stats{display:grid;grid-template-columns:repeat(3,1fr);gap:12px;margin-bottom:16px}.stat span{color:var(--muted);font-size:11px;letter-spacing:1px}.stat strong{display:block;font-size:25px;margin-top:5px}.positive{color:var(--green)}.negative{color:var(--red)}.sectionhead{display:flex;justify-content:space-between;align-items:center;gap:12px;margin-bottom:12px}.sectionhead h2{font-size:15px;margin:0}.sub{color:var(--muted);font-size:12px}.chartbox{height:245px;position:relative;background:linear-gradient(180deg,#0c1728,#0a1321);border:1px solid #1e3048;border-radius:13px;overflow:hidden}.chartbox canvas{width:100%;height:100%}.chartlabel{position:absolute;top:12px;left:14px;color:#9db2d0;font-size:12px}.controls{display:grid;grid-template-columns:1fr 1fr;gap:10px;margin-top:14px}.field label{display:block;color:var(--muted);font-size:12px;margin-bottom:6px}.field select,.field input{width:100%;background:#0b1423;border:1px solid #2a3c55;color:var(--text);padding:11px;border-radius:10px;font:inherit}.actions{display:flex;gap:10px;margin-top:14px}.btn{border:0;border-radius:11px;padding:12px 16px;font-weight:800;cursor:pointer;flex:1;color:#07131c}.buy{background:var(--green)}.sell{background:var(--red)}.secondary{background:#1a2b43;color:#dbe8fb;border:1px solid #304663}.btn:active{transform:translateY(1px)}.signal{display:flex;align-items:center;justify-content:space-between;padding:13px;background:#0b1727;border:1px solid #203550;border-radius:12px;margin-top:12px}.signal strong{font-size:13px}.tag{font-size:11px;padding:5px 9px;border-radius:20px;background:#183a32;color:#8af0c9}.list{margin-top:15px}.trade{display:flex;justify-content:space-between;gap:10px;padding:12px 0;border-bottom:1px solid #1d2c42;font-size:13px}.trade:last-child{border:0}.empty{color:var(--muted);font-size:13px;padding:16px 0}.notice{margin-top:16px;padding:13px 15px;border:1px solid #66532d;background:#2b2416;color:#e8d5a4;border-radius:12px;font-size:12px}.footer{text-align:center;color:#7185a2;font-size:11px;margin:20px 0 4px}
@media(max-width:780px){.wrap{padding:14px}.grid{grid-template-columns:1fr}.stats{gap:8px}.stat strong{font-size:20px}.panel{padding:15px}.chartbox{height:220px}.top{align-items:flex-start}}
</style>
</head>
<body>
<div class="wrap">
<header class="top">
 <div class="brand"><div class="logo">M</div><div><h1>MKAY TRADING BOT</h1><small>MARKET PRACTICE TERMINAL</small></div></div>
 <div class="pill">● DEMO MODE ONLY</div>
</header>
<div class="stats">
 <div class="panel stat"><span>DEMO BALANCE</span><strong id="balance">$10,000.00</strong></div>
 <div class="panel stat"><span>OPEN P/L</span><strong id="pnl" class="positive">$0.00</strong></div>
 <div class="panel stat"><span>ACTIVE POSITIONS</span><strong id="count">0</strong></div>
</div>
<div class="grid">
 <main class="panel">
  <div class="sectionhead"><div><h2>Market overview</h2><div class="sub">Illustrative simulated price feed</div></div><div class="pill" style="background:#172b45;border-color:#2c4d75;color:#9bc5ff">SIMULATED</div></div>
  <div class="sectionhead"><div><strong id="price" style="font-size:25px">$1,250.00</strong><div class="sub" id="change">+0.00 (0.00%)</div></div><div class="sub">Practice asset: MKAY/USD</div></div>
  <div class="chartbox"><div class="chartlabel">MKAY/USD · Demo chart</div><canvas id="chart"></canvas></div>
  <div class="controls">
   <div class="field"><label for="asset">Practice market</label><select id="asset"><option>MKAY/USD</option><option>BTC/USD (simulated)</option><option>ETH/USD (simulated)</option></select></div>
   <div class="field"><label for="amount">Practice amount ($)</label><input id="amount" type="number" min="1" max="1000" value="100"></div>
  </div>
  <div class="actions"><button class="btn buy" id="buy">PRACTICE BUY</button><button class="btn sell" id="sell">PRACTICE SELL</button></div>
  <div class="signal"><div><strong>Practice signal</strong><div class="sub" id="signalText">Waiting for simulated movement…</div></div><span class="tag" id="signalTag">NEUTRAL</span></div>
 </main>
 <aside class="panel">
  <div class="sectionhead"><h2>Demo positions</h2><button class="btn secondary" id="reset" style="flex:0;padding:7px 10px;font-size:11px">Reset demo</button></div>
  <div class="sub">Positions use virtual funds only. No broker is connected.</div>
  <div class="list" id="positions"><div class="empty">No practice positions yet. Use Practice Buy or Practice Sell to test the interface.</div></div>
  <div class="notice"><b>Learning mode:</b> This is a front-end practice simulator. Prices and signals are fictional, trades do not reach Deriv or Binance, and no real money can be deposited or traded.</div>
 </aside>
</div>
<div class="footer">MKAY TRADING BOT · Website prototype · Demo environment</div>
</div>
<script>
const $=id=>document.getElementById(id);
let price=1250, start=price, balance=10000, positions=[], history=Array.from({length:48},(_,i)=>price+(Math.random()-.5)*18);
const money=n=>'$'+n.toLocaleString('en-US',{minimumFractionDigits:2,maximumFractionDigits:2});
function draw(){const c=$('chart'),r=c.getBoundingClientRect(),d=devicePixelRatio||1;c.width=r.width*d;c.height=r.height*d;const x=c.getContext('2d');x.scale(d,d);let w=r.width,h=r.height,min=Math.min(...history)-15,max=Math.max(...history)+15;
x.strokeStyle='#1d3048';x.lineWidth=1;for(let i=1;i<5;i++){let y=h*i/5;x.beginPath();x.moveTo(0,y);x.lineTo(w,y);x.stroke()}
x.beginPath();history.forEach((v,i)=>{let px=i/(history.length-1)*w,py=h-(v-min)/(max-min)*h;i?x.lineTo(px,py):x.moveTo(px,py)});x.strokeStyle='#68a8ff';x.lineWidth=2.2;x.stroke();
let g=x.createLinearGradient(0,0,0,h);g.addColorStop(0,'#4b91ff33');g.addColorStop(1,'#4b91ff00');x.lineTo(w,h);x.lineTo(0,h);x.closePath();x.fillStyle=g;x.fill()}
function update(){ $('price').textContent=money(price);let ch=price-start;$('change').textContent=(ch>=0?'+':'')+ch.toFixed(2)+' ('+(ch/start*100).toFixed(2)+'%)';$('change').className='sub '+(ch>=0?'positive':'negative');
let pnl=positions.reduce((s,p)=>s+(price-p.entry)*p.units*(p.side==='BUY'?1:-1),0);$('balance').textContent=money(balance);$('pnl').textContent=(pnl>=0?'+':'')+money(pnl);$('pnl').className=pnl>=0?'positive':'negative';$('count').textContent=positions.length;
$('positions').innerHTML=positions.length?positions.map((p,i)=>{let v=(price-p.entry)*p.units*(p.side==='BUY'?1:-1);return `<div class="trade"><div><b>${p.side}</b> · ${p.asset}<div class="sub">${p.units.toFixed(4)} units @ ${money(p.entry)}</div></div><b class="${v>=0?'positive':'negative'}">${v>=0?'+':''}${money(v)} <button data-close="${i}" style="display:block;margin-top:5px;background:#233650;color:#dceaff;border:0;border-radius:6px;padding:4px 7px">Close</button></b></div>`}).join(''):'<div class="empty">No practice positions yet.</div>';
$('positions').querySelectorAll('[data-close]').forEach(b=>b.onclick=()=>closePosition(+b.dataset.close));
}
function open(side){let amt=Math.max(1,Math.min(1000,Number($('amount').value)||100));if(amt>balance){alert('Not enough virtual demo balance.');return}balance-=amt;positions.push({side,entry:price,units:amt/price,asset:$('asset').value,cost:amt});update()}
function closePosition(i){let p=positions[i];let value=p.units*price;let profit=(price-p.entry)*p.units*(p.side==='BUY'?1:-1);balance+=p.cost+profit;positions.splice(i,1);update()}
$('buy').onclick=()=>open('BUY');$('sell').onclick=()=>open('SELL');
$('reset').onclick=()=>{balance=10000;positions=[];price=1250;start=price;history=Array.from({length:48},()=>price+(Math.random()-.5)*18);update();draw()};
function tick(){price=Math.max(50,price+(Math.random()-.48)*8);history.push(price);if(history.length>65)history.shift();let diff=history.at(-1)-history.at(-6);$('signalText').textContent=diff>5?'Simulated momentum is upward.':diff< -5?'Simulated momentum is downward.':'No clear simulated direction.';$('signalTag').textContent=diff>5?'BUY BIAS':diff< -5?'SELL BIAS':'NEUTRAL';$('signalTag').style.background=diff>5?'#183a32':diff< -5?'#45212c':'#30313b';$('signalTag').style.color=diff>5?'#8af0c9':diff< -5?'#ff9bab':'#cbd4e2';update();draw()}
window.addEventListener('resize',draw);update();draw();setInterval(tick,1800);
</script>
</body>
</html>