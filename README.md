<!DOCTYPE html>
<html lang="ar" dir="rtl">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1, viewport-fit=cover">
<title>Ares stick · ستوديو الستيكمان</title>
<link href="https://fonts.googleapis.com/css2?family=Tajawal:wght@500;700;800&display=swap" rel="stylesheet">
<style>
:root{color-scheme:dark;--bg:#0b0d17;--card:#141828;--card2:#1d2237;--line:#2a3050;--tx:#f2f4ff;--mu:#8e96b8;--ac:#ffa02e;--ac2:#ff6a3d;--red:#f04545;box-sizing:border-box;padding-top:env(safe-area-inset-top,0px);padding-bottom:env(safe-area-inset-bottom,0px)}
html{scroll-padding-top:env(safe-area-inset-top,0px)}
*{box-sizing:border-box;-webkit-tap-highlight-color:transparent}
html{height:100%}body{margin:0 auto;background:var(--bg);color:var(--tx);font-family:Tajawal,system-ui,sans-serif;max-width:560px;padding:0 14px 8px;height:100%;overflow:hidden;display:flex;flex-direction:column}
header{display:flex;flex:none;justify-content:space-between;align-items:center;padding:8px 4px}
.brand{display:flex;gap:12px;align-items:center}
.logo{width:48px;height:48px;border-radius:14px;background:linear-gradient(135deg,var(--ac),var(--ac2));display:grid;place-items:center;font-size:26px;box-shadow:0 0 24px #ff8a2e55}
.brand b{display:block;font-size:22px;font-weight:800;letter-spacing:.3px}
.brand small{color:var(--mu);font-size:13px}
.pill{background:var(--card2);border:1px solid var(--line);border-radius:20px;padding:7px 12px;font-size:13px;color:var(--ac)}
.stage{background:#000;border:1px solid var(--line);border-radius:26px;padding:10px;display:flex;flex-direction:column;align-items:center;gap:8px;height:38dvh;flex:none}
canvas#c{width:100%;flex:1 1 0;min-height:0;object-fit:contain;border-radius:14px;display:block}
.row{display:flex;flex-wrap:wrap;gap:8px;justify-content:center}
.chip{font:inherit;font-size:14px;font-weight:700;color:var(--tx);background:var(--card2);border:1px solid var(--line);border-radius:22px;padding:9px 14px;cursor:pointer}
.chip.on{background:linear-gradient(135deg,var(--ac),var(--ac2));color:#1c1000;border-color:transparent;box-shadow:0 4px 16px #ff8a2e44}
.panel{margin-top:10px;flex:1;min-height:0;display:flex;flex-direction:column;background:var(--card);border:1px solid var(--line);border-radius:26px;padding:12px}#body{flex:1;min-height:0;overflow-y:auto;overscroll-behavior:contain;padding-bottom:12px}#ctl{flex-wrap:nowrap;overflow-x:auto;justify-content:flex-start;width:100%;scrollbar-width:none;flex:none}#ctl .chip{flex:none;white-space:nowrap;padding:7px 11px;font-size:12.5px}
.rec{display:flex;gap:10px;flex:none}
#rec{flex:1;font:inherit;font-size:19px;font-weight:800;color:#fff;border:0;border-radius:18px;padding:12px;background:linear-gradient(135deg,#ff5757,#d92b20);box-shadow:0 6px 22px #f0454544;cursor:pointer}
#rec.live{animation:pulse 1.1s infinite}
@keyframes pulse{50%{opacity:.65}}
.sq{width:58px;font-size:22px;background:var(--card2);border:1px solid var(--line);border-radius:18px;cursor:pointer;color:var(--tx)}
.sq.on{background:#1e7a45;border-color:#35c77a}
nav{display:flex;flex:none;gap:6px;overflow-x:auto;margin:0 0 8px;padding:5px;background:linear-gradient(180deg,#171b2e,#0d1020);border:1px solid var(--line);border-radius:22px;scrollbar-width:none;scroll-snap-type:x proximity}
nav button{flex:1;min-width:64px;font:inherit;font-size:13px;font-weight:700;color:var(--mu);background:none;border:0;border-radius:17px;padding:6px 4px;scroll-snap-align:center;cursor:pointer;display:grid;gap:2px;justify-items:center}
nav button span{font-size:20px}
nav button.on{background:linear-gradient(135deg,var(--ac),var(--ac2));color:#1c1000}
h3{margin:16px 0 10px;font-size:16px;border-inline-start:4px solid var(--ac);padding-inline-start:8px}
.grid{display:grid;grid-template-columns:repeat(4,1fr);gap:9px}
.pb{font:inherit;color:var(--tx);background:var(--card2);border:1px solid var(--line);border-radius:18px;padding:12px 2px;cursor:pointer;display:grid;gap:4px;justify-items:center;font-size:14px;font-weight:700;position:relative}
.pb i{font-style:normal;font-size:28px}
.pb.sel{border-color:var(--ac);box-shadow:0 0 0 2px #ffa02e55,0 0 18px #ffa02e33}
.stk canvas{width:100%;background:#f4f1ea;border-radius:12px;display:block}
.stk{padding:6px 5px 8px}
.stk em{position:absolute;top:8px;inset-inline-start:8px;font-style:normal;width:28px;height:28px;border-radius:50%;background:#000a;display:grid;place-items:center;font-size:14px;color:#fff}
.sw{width:44px;height:44px;border-radius:50%;border:3px solid var(--line);cursor:pointer;padding:0}
.sw.on{border-color:var(--ac)}
.bgs{display:grid;grid-template-columns:repeat(3,1fr);gap:9px}
.bgs .pb i{width:100%;height:46px;border-radius:10px;border:1px solid #fff3}
.hint{color:var(--mu);font-size:13px;line-height:1.7;margin:6px 0 0}
input[type=range]{width:100%;accent-color:var(--ac)}
#toast{position:fixed;inset-inline:0;bottom:calc(24px + env(safe-area-inset-bottom,0px));margin:auto;width:max-content;max-width:90%;background:#fffffff2;color:#111;padding:11px 18px;border-radius:16px;font-weight:700;font-size:14px;opacity:0;transition:.25s;pointer-events:none}
#toast.show{opacity:1}
.tl{display:flex;flex-wrap:wrap;gap:8px;min-height:50px;padding:10px;background:#0d1020;border-radius:14px;margin:10px 0}
.tl button{font-size:26px;background:var(--card2);border:1px solid var(--line);border-radius:12px;padding:4px 8px;cursor:pointer}#body>*{animation:fi .28s ease}@keyframes fi{from{opacity:0;transform:translateY(8px)}}.eg{display:grid;grid-template-columns:repeat(6,1fr);gap:8px}.eg .pb{padding:8px 0}.ti{width:100%;font:inherit;color:var(--tx);background:var(--card2);border:1px solid var(--line);border-radius:14px;padding:12px}

/* PicsArt-style editor layout */
body{max-width:560px;padding:0;background:#0d0d10}
header{padding:8px 12px;background:#0d0d10}
.logo{width:36px;height:36px;border-radius:11px;font-size:20px;box-shadow:none}
.brand{gap:9px}.brand b{font-size:17px}.brand small{font-size:11px}
.tools{display:flex;gap:8px;align-items:center}
.ib{width:40px;height:40px;border-radius:50%;border:0;background:#1c1c22;color:var(--tx);font-size:18px;cursor:pointer;display:grid;place-items:center;padding:0}
.ib.on{background:#1e7a45}
#rec{flex:none;padding:10px 16px;font-size:15px;border-radius:22px;box-shadow:none;white-space:nowrap}
.stage{position:relative;flex:1 1 0;min-height:0;height:auto;border:0;border-radius:0;padding:10px 12px;background-color:#16161b;background-image:linear-gradient(45deg,#1c1c23 25%,transparent 25%,transparent 75%,#1c1c23 75%),linear-gradient(45deg,#1c1c23 25%,transparent 25%,transparent 75%,#1c1c23 75%);background-size:24px 24px;background-position:0 0,12px 12px}
canvas#c{border-radius:0;box-shadow:none}
.fab{position:absolute;inset-inline-start:12px;bottom:12px;display:flex;flex-direction:column;gap:8px}
.fab .ib{background:#000a;backdrop-filter:blur(6px);border:1px solid #ffffff22}
#ctl{display:none;position:absolute;top:10px;inset-inline:10px;width:auto;z-index:5;background:#101014f5;border:1px solid var(--line);border-radius:18px;padding:10px;flex-wrap:wrap;justify-content:center;overflow:visible}
#ctl.show{display:flex}
.panel{margin:0;height:30dvh;flex:none;border-radius:22px 22px 0 0;border:0;border-top:1px solid #2a2a34;background:#121217;padding:4px 14px 0}
.panel.min{height:auto}.panel.min #body{display:none}
#grab{display:block;width:46px;height:5px;border-radius:3px;background:#3a3a46;margin:6px auto 10px;cursor:pointer;flex:none;padding:0;border:0}
nav{margin:0;border-radius:0;border:0;border-top:1px solid #23232b;background:#0d0d10;padding:6px 4px;gap:0}
nav button{border-radius:12px;padding:6px 2px;min-width:68px;font-size:11.5px;font-weight:700}
nav button span{font-size:22px;filter:grayscale(.5)}
nav button.on{background:none;color:var(--ac)}
nav button.on span{filter:none}
nav button.on::after{content:'';width:18px;height:3px;border-radius:2px;background:var(--ac);margin-top:2px}
.sl{display:block;font-size:13px;color:var(--mu);margin-top:8px}
.ly{background:var(--card2);border:1px solid var(--line);border-radius:14px;padding:8px 10px;margin-bottom:8px}.ly.sel{border-color:var(--ac)}.ly.off{opacity:.45}
.sr{display:flex;align-items:center;justify-content:space-between;gap:6px;margin:2px 0}.sr .ti{flex:1;min-width:0;padding:8px 10px}
.sr button,.sr b button{background:none;border:0;font:inherit;font-size:17px;color:var(--tx);cursor:pointer;padding:4px}
#edit{position:fixed;inset:0;z-index:50;background:#0d0d10;display:flex;flex-direction:column;max-width:560px;margin:auto;padding-top:env(safe-area-inset-top,0px);padding-bottom:env(safe-area-inset-bottom,0px)}
#edit[hidden]{display:none}#toast{z-index:99}
.etop,.ectl{display:flex;align-items:center;gap:8px;padding:8px 12px;flex:none}.etop .sp{flex:1}
#easp{background:#1c1c22;color:var(--tx);border:0;border-radius:14px;padding:9px 12px;font:inherit}
#eexp{border:0;border-radius:20px;padding:10px 16px;font:inherit;font-weight:800;background:#fff;color:#111;cursor:pointer}
.epv{flex:1 1 0;min-height:0;display:flex;align-items:center;justify-content:center;padding:4px 12px;background:#000}
.epv canvas{max-width:100%;max-height:100%;touch-action:none}
.ectl{justify-content:center;padding:6px 12px}.ectl .big{width:48px;height:48px;background:#fff;color:#111}
#etm{font-size:12px;color:var(--mu);min-width:92px;text-align:center;direction:ltr}
.tlw{position:relative;flex:none;height:24dvh;background:#101015}
#tl{direction:ltr;height:100%;overflow:auto;scrollbar-width:none}
#tlin{width:max-content;min-width:100%;padding-top:2px;padding-bottom:50px}
#ph{position:absolute;top:0;bottom:0;left:50%;width:2px;background:#ff4d4d;z-index:2;pointer-events:none}
#tkw{position:relative;min-height:40px}
.rul{position:relative;height:18px;font-size:10px;color:#8a8fa8}.rul b{position:absolute;font-weight:500;transform:translateX(-50%)}
.trk{position:relative;height:32px;margin:4px 0}.trk.t0{height:50px}
.bk{position:absolute;top:0;bottom:0;border-radius:8px;overflow:hidden;font-size:11px;padding:2px 6px;color:#fff;white-space:nowrap;border:2px solid transparent;display:flex;align-items:center;cursor:pointer}
.bk.sel{border-color:#ffd23f;touch-action:none}.bk u{position:absolute;top:0;bottom:0;width:18px;background:#ffd23f;color:#111;text-decoration:none;display:grid;place-items:center;font-weight:900;touch-action:none;z-index:2}
.bk u[data-h=l]{left:0}.bk u[data-h=r]{right:0}.bk span{pointer-events:none;padding:0 18px;overflow:hidden}
.bv{background:#3b6fd4}.bi{background:#2fa36b}.bs{background:#e6892e}.bt{background:#2aa6c9}.be{background:#d9488b}.ba{background:#8b5cf6}
#efab{position:absolute;left:8px;bottom:8px;z-index:3;width:50px;height:50px;border-radius:50%;border:0;background:linear-gradient(135deg,#ffa02e,#ff6a3d);color:#fff;font-size:30px;box-shadow:0 4px 16px #ff6a3d66;cursor:pointer}
.tlh{position:absolute;inset:40px 0 auto;text-align:center;color:var(--mu);font-size:13px;pointer-events:none}
#pp{flex:none;max-height:20dvh;overflow-y:auto;padding:8px 12px;background:#121217;border-top:1px solid #23232b}
#pp .row{justify-content:flex-start;margin:4px 0}#pp .chip{padding:6px 10px;font-size:12.5px}
.etb{display:flex;overflow-x:auto;gap:2px;padding:6px 4px;background:#0d0d10;border-top:1px solid #23232b;flex:none;scrollbar-width:none}
.etb button{flex:none;min-width:66px;background:none;border:0;color:var(--tx);font:inherit;font-size:11px;font-weight:700;display:grid;justify-items:center;gap:2px;cursor:pointer}.etb button span{font-size:22px}
.cs{width:30px;height:30px;border-radius:50%;border:2px solid #444;cursor:pointer;padding:0}.cs.on{border-color:var(--ac)}
#addm{position:absolute;left:8px;bottom:66px;z-index:4;background:#1c1c24;border:1px solid #2f2f3a;border-radius:16px;padding:6px;display:grid;gap:2px;box-shadow:0 8px 30px #000a}
#addm[hidden]{display:none}#addm button{background:none;border:0;color:var(--tx);font:inherit;font-size:14px;padding:10px 14px;text-align:right;cursor:pointer;white-space:nowrap;border-radius:10px}#addm button:active{background:#2a2a36}
</style>
</head>
<body>
<header>
  <div class="brand"><div class="logo">🧍</div><div><b>Ares stick</b><small>ستوديو الستيكمان</small></div></div>
  <div class="tools"><button class="ib" id="edb" title="محرر الفيديو">🎬</button><button class="ib" id="mic" title="مايك">🎤</button><button class="ib" id="fmtb" title="الجودة">⚙️</button><button id="rec">● تسجيل</button></div>
</header>
<section class="stage">
  <canvas id="c" width="720" height="1280"></canvas>
  <div class="row" id="ctl"></div>
  <div class="fab"><button class="ib" id="fr" title="رجّع الموقع">🎯</button><button class="ib" id="ff" title="قلب">↔️</button></div>
</section>
<section class="panel" id="sheet"><button id="grab" aria-label="toggle"></button><div id="body"></div></section>
<nav id="tabs"></nav>
<div id="edit" hidden>
 <div class="etop"><button class="ib" id="eback">→</button><select id="easp"><option>9:16</option><option>16:9</option><option>1:1</option><option>4:5</option></select><span class="sp"></span><button class="ib" id="eset">⚙️</button><button id="eexp">⬆ تصدير</button></div>
 <div class="epv"><canvas id="ec" width="720" height="1280"></canvas></div>
 <div class="ectl"><button class="ib" id="eun">↶</button><button class="ib" id="ere">↷</button><button class="ib" id="ep0">⏮</button><button class="ib big" id="epl">▶</button><span id="etm">0:00.0 / 0:00.0</span><button class="ib" id="ezo">➖</button><button class="ib" id="ezi">➕</button></div>
 <div class="tlw"><div id="tl"><div id="tlin"></div></div><i id="ph"></i><button id="efab">+</button><div id="addm" hidden><button data-t="bgd">🖼️ خلفية (ورا الشخصية)</button><button data-t="vid">🎞️ فيديو / صورة (مقطع)</button><button data-t="ovl">🧩 طبقة فوق</button><button data-t="cmp">⚖️ مقارنة (2 صور/مقاطع)</button><button data-t="stk">🧍 ستيكمان</button></div></div>
 <div id="pp"></div>
 <div class="etb" id="etb"></div>
</div>
<input type=file id=efv accept="video/*,image/*" multiple hidden><input type=file id=efb accept="video/*,image/*" hidden><input type=file id=efc accept="video/*,image/*" multiple hidden><input type=file id=efo accept="video/*,image/*" hidden><input type=file id=efa accept="audio/*,video/*" hidden>
<div id="toast"></div>
<input type=file id=file accept=image/* hidden><input type=file id=vfile accept=video/* hidden><input type=file id=lfile accept=video/*,image/* hidden>
<script>
const $=s=>document.querySelector(s);
const D={la:[-8,-4],ra:[8,4],ll:[-5,0],rl:[5,0],tl:0,f:['dot','none','smile'],p:'',a:''};
const P=[
{n:'وقف',e:'🧍'},
{n:'هدر',e:'🗣️',ra:[50,110],f:['dot','up','talk'],a:'ra1'},
{n:'فكّر',e:'🤔',ra:[20,205],f:['dot','worried','flat'],tl:-5,p:'?'},
{n:'ما عرفت',e:'🤷',la:[-35,-100],ra:[35,100],f:['dot','worried','wavy'],tl:6,p:'?'},
{n:'سلّم',e:'👋',ra:[130,170],a:'ra1'},
{n:'شير',e:'👉',ra:[95,95],f:['dot','none','flat']},
{n:'لا',e:'🙅',la:[35,125],ra:[-35,-125],f:['dot','angry','frown']},
{n:'إييه',e:'👍',ra:[60,160],f:['wink','none','smile'],p:'👍@rh'},
{n:'فرحان',e:'😄',la:[-150,-165],ra:[150,165],f:['happy','none','big'],a:'bob'},
{n:'ضحك',e:'😂',la:[-20,70],ra:[20,-70],f:['happy','none','big'],tl:-8,p:'💦',a:'bob'},
{n:'بكا',e:'😭',la:[-150,100],ra:[150,-100],f:['closed','sad','frown'],p:'💧'},
{n:'غضبان',e:'😡',la:[-15,10],ra:[15,-10],ll:[-12,0],rl:[12,0],f:['dot','angry','frown'],p:'💢',a:'shake'},
{n:'مصدوم',e:'😲',la:[-70,-80],ra:[70,80],ll:[-12,0],rl:[12,0],f:['wide','up','o'],p:'!'},
{n:'بغيتك',e:'😍',la:[-15,60],ra:[15,-60],f:['heart','none','smile'],tl:5,p:'❤️',a:'bob'},
{n:'نعس',e:'😴',f:['closed','none','flat'],tl:12,p:'💤'},
{n:'خايف',e:'😨',la:[-130,-165],ra:[130,165],f:['wide','worried','wavy'],p:'💧',a:'shake'},
{n:'مبروك',e:'🎉',la:[-170,-175],ra:[170,175],f:['happy','none','big'],p:'🎉',a:'jump'},
{n:'صفّق',e:'👏',la:[-30,70],ra:[30,-70],a:'clap'},
{n:'فكرة',e:'💡',ra:[160,175],f:['dot','up','smile'],p:'💡'},
{n:'كوول',e:'😎',la:[-40,40],ra:[40,-40],f:['shades','none','smile'],tl:-4}
].map(p=>({...D,...p}));
const GR='الأساسيات ⭐',0,8],['مشاعر 😀',8,16],['أكشن 🔥',16,20;
const BGS='green','أخضر (كروما)','#00b140'],['white','أبيض','#fff'],['dark','داكن','#0f1220'],['blue','أزرق','linear-gradient(135deg,#1e3c72,#2a98d8)'],['paper','ورقة','#fbf6e9'],['mount','جبال 🏔️','linear-gradient(#4a90d9,#cfe8ff 55%,#3e7d3c 56%)'],['beach','شاطئ 🏖️','linear-gradient(#59b9f0,#bfe9ff 40%,#1aa6c8 41%,#0b6fa4 60%,#f3dca0 61%)'],['sunset','غروب 🌅','linear-gradient(#2b1055,#ff6a3d 60%,#ffd36b 75%,#1b1030 76%)'],['studio','استوديو 🎬','radial-gradient(#4a5070,#0c0e16)'],['city','مدينة 🌃','linear-gradient(#0b1030,#4b2a6e 70%,#14101e 71%)'],['space','فضاء 🪐','radial-gradient(#2a1a5e,#000)';
const HATS=['بلا','قبعة صوف','🎩','👑','🧢','🎓','👒','🪖','⛑️','🥳'],COLS=['#111','#2b3a67','#c0392b','#e67e22','#27ae60','#8e44ad'];
const O={pr:{ti:0,tt:'',na:0,nt:'',vs:0,va:'الأول',vb:'التاني',tm:0,tn:30,md:'d',pb:0},seed:7,vs:0,px:0,py:0,bg:'white',hat:0,scarf:0,col:'#111',zoom:1,flip:0,sway:0,shadow:1};
let res=720,fps=60,fmt='p',pid=0,tab='poses',recording=0,mr,chunks=[],micOn=0,an,buf,tl=[],tpl=0,tdur=1.6,tidx=0,tmr;
const cur={la:[-8,-4],ra:[8,4],ll:[-5,0],rl:[5,0],tl:0};
const cv=$('#c'),cx=cv.getContext('2d');

/* ---------- drawing ---------- */
function bgd(c,w,h,b){if(b=='img'&&O.img){const i=O.img,s=Math.max(w/i.width,h/i.height);c.drawImage(i,(w-i.width*s)/2,(h-i.height*s)/2,i.width*s,i.height*s);return}
 if(b=='vid'&&V.videoWidth){const s=Math.max(w/V.videoWidth,h/V.videoHeight);c.drawImage(V,(w-V.videoWidth*s)/2,(h-V.videoHeight*s)/2,V.videoWidth*s,V.videoHeight*s);return}
 if(SC[b]){const k=b+O.seed+w+h;if(bgc.k!=k){const q=document.createElement('canvas');q.width=w;q.height=h;SC[b](q.getContext('2d'),w,h,mk(O.seed*7+b.length));bgc={k,q}}c.drawImage(bgc.q,0,0);return}
 let g;
 if(b=='sunset'){g=c.createLinearGradient(0,0,0,h);g.addColorStop(0,'#2b1055');g.addColorStop(.6,'#ff6a3d');g.addColorStop(1,'#ffd36b')}
 else if(b=='blue'){g=c.createLinearGradient(0,0,w,h);g.addColorStop(0,'#1e3c72');g.addColorStop(1,'#2a98d8')}
 else g={green:'#00b140',white:'#ffffff',dark:'#0f1220',paper:'#fbf6e9'}[b];
 c.fillStyle=g;c.fillRect(0,0,w,h);
 if(b=='paper'){c.strokeStyle='#dfd6bd';c.lineWidth=2;for(let y=h*.06;y<h;y+=h*.045){c.beginPath();c.moveTo(0,y);c.lineTo(w,y);c.stroke()}}
}
function limb(c,x,y,a,L){const r=Math.PI/180,ex=x+Math.sin(a[0]*r)*L,ey=y+Math.cos(a[0]*r)*L,hx=ex+Math.sin(a[1]*r)*L,hy=ey+Math.cos(a[1]*r)*L;
 c.beginPath();c.moveTo(x,y);c.lineTo(ex,ey);c.lineTo(hx,hy);c.stroke();return[hx,hy]}
function face(c,f,T,lv){
 let[E,B,M]=f,open=.5+.5*Math.sin(T*13);
 if(lv>.1){M='talk';open=Math.min(1,lv*3)}
 c.strokeStyle=c.fillStyle='#111';c.lineCap='round';c.textAlign='center';c.textBaseline='middle';
 for(const s of[-1,1]){const x=s*19;c.lineWidth=4.5;c.beginPath();
  if(E=='dot'||(E=='wink'&&s<0)){c.arc(x,4,5.5,0,7);c.fill()}
  else if(E=='wide'){c.lineWidth=3.5;c.arc(x,3,10,0,7);c.stroke();c.beginPath();c.arc(x,3,3.5,0,7);c.fill()}
  else if(E=='happy'){c.arc(x,9,8,Math.PI*1.1,Math.PI*1.9);c.stroke()}
  else if(E=='closed'||E=='wink'){c.moveTo(x-8,5);c.lineTo(x+8,5);c.stroke()}
  else if(E=='heart'){c.font='24px serif';c.fillText('❤️',x,6)}}
 if(E=='shades'){c.beginPath();c.roundRect(-38,-7,76,22,9);c.fill()}
 const bw=B=='angry'?-30,-28,-10,-17],[10,-17,30,-28:B=='up'?-30,-25,-10,-25],[10,-25,30,-25:B!='none'?-30,-17,-10,-26],[10,-26,30,-17:[];
 c.lineWidth=4.5;for(const b of bw){c.beginPath();c.moveTo(b[0],b[1]);c.lineTo(b[2],b[3]);c.stroke()}
 c.lineWidth=5;c.beginPath();
 if(M=='flat'){c.moveTo(-13,32);c.lineTo(13,32);c.stroke()}
 else if(M=='smile'){c.arc(0,20,16,.15*Math.PI,.85*Math.PI);c.stroke()}
 else if(M=='big'){c.arc(0,22,21,0,Math.PI);c.closePath();c.fill()}
 else if(M=='frown'){c.arc(0,46,16,1.15*Math.PI,1.85*Math.PI);c.stroke()}
 else if(M=='o'){c.arc(0,32,8,0,7);c.fill()}
 else if(M=='wavy'){c.moveTo(-16,32);c.quadraticCurveTo(-8,22,0,32);c.quadraticCurveTo(8,42,16,32);c.stroke()}
 else if(M=='talk'){c.ellipse(0,32,12,3+open*11,0,0,7);c.fill()}
}
function fig(c,s,o,T,lv){
 const w=c.canvas.width,h=c.canvas.height,sn=Math.sin(T*8);
 let dx=0,dy=0;const la=s.la.slice(),ra=s.ra.slice();
 if(s.a=='ra1')ra[1]+=sn*(s.ra[1]>150?25:14);
 if(s.a=='bob')dy=-5*Math.abs(Math.sin(T*6));
 if(s.a=='jump')dy=-34*Math.abs(Math.sin(T*5));
 if(s.a=='shake')dx=Math.sin(T*45)*3;
 if(s.a=='clap'){const d=14*Math.abs(Math.sin(T*9));la[1]+=d;ra[1]-=d}
 if(o.bg)bgd(c,w,h,o.bg);
 if(o.lay)o.lay(c,0);
 c.save();
 const z=o.zoom*(o.sway?1+.05*Math.sin(T*.9):1),k=Math.min(w/360,h/440)*z;
 c.translate(w/2+(o.sway?Math.sin(T*.6)*w*.03:0)+(o.px||0)*w,h/2+(o.py||0)*h);c.scale(o.flip?-k:k,k);c.translate(dx,16);
 c.lineCap=c.lineJoin='round';
 if(o.shadow){c.strokeStyle='rgba(120,120,120,.5)';c.lineWidth=4;for(let i=0;i<10;i++){c.beginPath();c.moveTo(-80+i*16,174);c.lineTo(-62+i*16,165);c.stroke()}}
 c.translate(0,dy);
 c.strokeStyle=c.fillStyle=o.col;
 c.lineWidth=24;
 const lf=limb(c,-11,18,s.ll,70),rf=limb(c,11,18,s.rl,70);
 lf,-1],[rf,1.forEach(([f,d])=>{c.beginPath();c.ellipse(f[0]+d*8,f[1]+4,20,9,0,0,7);c.fill()});
 c.lineWidth=36;c.beginPath();c.moveTo(0,-88);c.lineTo(0,18);c.stroke();
 c.lineWidth=22;
 const lh=limb(c,-20,-84,la,54),rh=limb(c,20,-84,ra,54);
 [lh,rh].forEach(q=>{c.beginPath();c.arc(q[0],q[1],13,0,7);c.fill()});
 if(o.scarf){c.strokeStyle='#b9bdc9';c.lineWidth=18;c.beginPath();c.moveTo(-26,-90);c.lineTo(26,-90);c.stroke();c.lineWidth=13;c.beginPath();c.moveTo(16,-86);c.lineTo(22,-30);c.stroke()}
 c.save();c.translate(0,-100);c.rotate(s.tl*Math.PI/180);c.translate(0,-50);
 c.fillStyle='#fdfdfb';c.strokeStyle='#111';c.lineWidth=6;c.beginPath();c.arc(0,0,55,0,7);c.fill();c.stroke();
 if(!o.hat){c.lineWidth=4;c.beginPath();c.moveTo(-8,-55);c.quadraticCurveTo(-6,-72,16,-68);c.moveTo(4,-55);c.quadraticCurveTo(10,-68,28,-64);c.stroke()}
 face(c,s.f,T,lv);
 if(o.hat==1){c.fillStyle='#e0a83a';c.strokeStyle='#111';c.lineWidth=5;c.beginPath();c.moveTo(-56,-22);c.quadraticCurveTo(-60,-96,0,-96);c.quadraticCurveTo(60,-96,56,-22);c.closePath();c.fill();c.stroke();
  c.fillStyle='#b9822a';c.beginPath();c.roundRect(-60,-40,120,22,9);c.fill();c.stroke();
  c.fillStyle='#e0a83a';c.beginPath();c.arc(0,-104,12,0,7);c.fill();c.stroke()}
 else if(o.hat==9){c.fillStyle='#ff4d8d';c.strokeStyle='#111';c.lineWidth=5;c.beginPath();c.moveTo(-34,-40);c.lineTo(6,-118);c.lineTo(40,-40);c.closePath();c.fill();c.stroke();c.fillStyle='#ffd23f';c.beginPath();c.arc(6,-120,9,0,7);c.fill();c.stroke()}else if(o.hat>1){c.font='80px serif';c.textAlign='center';c.textBaseline='middle';c.fillText(HATS[o.hat],0,-58)}
 c.restore();
 if(s.p){const[e,at]=s.p.split('@');c.textAlign='center';c.textBaseline='middle';c.fillStyle='#111';
  if(e=='?'||e=='!'){c.font='bold 84px Tajawal,sans-serif';c.save();c.translate(92,-200);c.rotate(.2);c.fillText(e,0,0);c.restore()}
  else{c.font='46px serif';if(at)c.fillText(e,rh[0],rh[1]-24);else c.fillText(e,92,-196)}}
 c.restore();
 if(o.lay)o.lay(c,1);
 if(o.txt)bubble(c,o.txt,w,h);
}
function bubble(c,t,w,h){c.save();c.setTransform(1,0,0,1,0,0);const fs=Math.round(Math.min(w,h)/14);c.font='800 '+fs+'px Tajawal,sans-serif';c.direction='rtl';c.textAlign='center';c.textBaseline='middle';const tw=Math.min(c.measureText(t).width+fs*1.4,w*.92),bh=fs*2,bx=(w-tw)/2,by=h*(O.pr.ti&&O.pr.tt?.17:.05);c.fillStyle='#fff';c.strokeStyle='#111';c.lineWidth=4;c.beginPath();c.roundRect(bx,by,tw,bh,bh/3);c.fill();c.stroke();c.beginPath();c.moveTo(w/2-fs*.4,by+bh);c.lineTo(w/2,by+bh+fs*.7);c.lineTo(w/2+fs*.4,by+bh);c.fill();c.fillStyle='#111';c.fillText(t,w/2,by+bh/2,tw-fs);c.restore()}
function lvl(){if(!an)return 0;an.getByteTimeDomainData(buf);let m=0;for(const v of buf)m=Math.max(m,Math.abs(v-128));return m/128}
let lt=0,vt=0,spd=1;
function loop(ts){const dt=Math.min(.1,(ts-lt)/1000||0);lt=ts;vt+=dt*spd;
 const g=P[pid],f=Math.min(.6,.16*spd);
 for(const k of['la','ra','ll','rl'])for(let i=0;i<2;i++)cur[k][i]+=(g[k][i]-cur[k][i])*f;
 cur.tl+=(g.tl-cur.tl)*f;
 if(V.videoWidth)V.playbackRate=spd;
 fig(cx,{...cur,f:g.f,p:g.p,a:g.a},{...O,lay:drawLy},vt,lvl());drawEm(cx);drawPr(cx);
 requestAnimationFrame(loop);
}

/* ---------- ui ---------- */
function toast(t){const e=$('#toast');e.textContent=t;e.classList.add('show');clearTimeout(e._t);e._t=setTimeout(()=>e.classList.remove('show'),2400)}
function size(){const p=fmt=='p';cv.width=p?res:Math.round(res*16/9);cv.height=p?Math.round(res*16/9):res}
function rows(){
 const m=(g,a,c)=>a.map(([v,l])=>`<button class="chip${v==c?' on':''}" data-g="${g}" data-v="${v}">${l}</button>`).join('');
 $('#ctl').innerHTML=m('fmt','p','📱 9:16 عمودي'],['l','🖥 16:9 أفقي',fmt)+m('res',720,'HD 720'],[1080,'Full HD 1080',res)+m('fps',24,'FPS 24'],[30,'FPS 30'],[60,'FPS 60',fps);
}
$('#ctl').onclick=e=>{const b=e.target.closest('[data-g]');if(!b)return;if(recording)return toast('وقّف التسجيل أولا');
 const g=b.dataset.g,v=b.dataset.v;if(g=='fmt')fmt=v;if(g=='res')res=+v;if(g=='fps')fps=+v;size();rows()};
const TABS='poses','حركات','🎬'],['stk','ملصقات','😀'],['look','الشكل','👕'],['bg','الخلفية','🖼️'],['snd','أصوات','🔊'],['emo','إيموجي','🤩'],['cam','تحكم','🎯'],['ed','مونتاج','🎞️'],['lay','طبقات','🧩'],['props','لوازم','🧰';
function tabs(){$('#tabs').innerHTML=TABS.map(t=>`<button class="${t[0]==tab?'on':''}" data-t="${t[0]}"><span>${t[2]}</span>${t[1]}</button>`).join('')}
$('#tabs').onclick=e=>{const b=e.target.closest('[data-t]');if(b){const sh=$('#sheet');if(b.dataset.t==tab)sh.classList.toggle('min');else{tab=b.dataset.t;sh.classList.remove('min');tabs();render()}$('#tabs .on').scrollIntoView({inline:'center',block:'nearest'})}};
const pbtn=(i,a)=>`<button class="pb${i==pid?' sel':''}" data-a="${a}" data-v="${i}" data-p="${i}"><i>${P[i].e}</i>${P[i].n}</button>`;
function render(){
 let h='';
 if(tab=='poses')for(const[t,a,b]of GR){h+=`<h3>${t}</h3><div class="grid">`;for(let i=a;i<b;i++)h+=pbtn(i,'p');h+='</div>'}
 if(tab=='stk'){h='<p class="hint">20 ملصق ستيكمان بتعابير مختلفة. دوز على الملصق باش يتطبق، وعلى ⬇ باش تحمّلو PNG بخلفية شفافة.</p><div class="grid" style="margin-top:10px">'+P.map((p,i)=>`<div class="pb stk${i==pid?' sel':''}" data-a="p" data-v="${i}" data-p="${i}"><canvas width="200" height="240" data-i="${i}"></canvas><em data-a="dl" data-v="${i}">⬇</em>${p.n}</div>`).join('')+'</div>'}
 if(tab=='look'){h='<h3>فقاعة كلام 💬</h3><input id=bt class=ti><h3>القبعة</h3><div class="row">'+HATS.map((t,i)=>`<button class="chip${O.hat==i?' on':''}" data-a="hat" data-v="${i}">${t}</button>`).join('')+'</div><h3>إكسسوار</h3><div class="row"><button class="chip'+(O.scarf?' on':'')+'" data-a="scarf">🧣 وشاح</button></div><h3>لون الجسم</h3><div class="row">'+COLS.map(c=>`<button class="sw${O.col==c?' on':''}" style="background:${c}" data-a="col" data-v="${c}"></button>`).join('')+'</div>'}
 if(tab=='bg')h='<div class="row" style="margin-bottom:12px"><button class="chip on" data-a="rnd">🎲 خلفية عشوائية</button><button class="chip" data-a="rsd">🔄 غيّر التفاصيل</button></div><div class="bgs">'+BGS.map(b=>`<button class="pb${O.bg==b[0]?' sel':''}" data-a="bg" data-v="${b[0]}"><i style="background:${b[2]}"></i>${b[1]}</button>`).join('')+`</div><div class="row" style="margin-top:12px"><button class="chip${O.shadow?' on':''}" data-a="sh">ظل الأرض</button><button class='chip${O.bg=='img'?' on':''}' data-a='pick'>🖼️ صورة من المعرض</button><button class='chip${O.bg=='vid'?' on':''}' data-a='pickv'>🎞️ مقطع من المعرض</button><button class='chip${O.vs?' on':''}' data-a='vsnd'>🔊 صوت المقطع</button>${V.getAttribute('src')?`<button class='chip' data-a='novid'>✖ حيّد المقطع</button>`:''}${O.img?`<button class='chip' data-a='noimg'>✖ حيّد الصورة</button>`:''}</div><p class="hint">الأخضر كروما: استعملو فـ CapCut باش تحيد الخلفية.</p>`;
 if(tab=='ed')h=`<div class='row'><button class='chip on' data-a='sadd'>➕ لقطة (${P[pid].e})</button><button class='chip${spOn?' on':''}' data-a='splay'>${spOn?'⏹ وقّف':'▶ شغّل'}</button><button class='chip' data-a='sclr'>🗑 مسح</button></div><p class='hint'>كل لقطة: وضعية + كلام + مدة + سرعة ⚡. عطّل لقطة بالعين 👁. زر التسجيل كيشغّل اللقطات وكيوقف فالأخير.</p><div style='margin-top:10px'>`+SH.map((x,i)=>`<div class='ly${i==si&&spOn?' sel':''}${x.on?'':' off'}'><div class='sr'><span>${i+1}. ${P[x.p].e}</span><input class='ti' data-si='${i}' value='${esc(x.t)}' placeholder='كلام اللقطة'></div><div class='sr'><button data-a='sdur' data-v='${i}:-.5'>➖</button><span>${x.d}ث</span><button data-a='sdur' data-v='${i}:.5'>➕</button><button data-a='ssp' data-v='${i}'>⚡${x.sp}x</button><button data-a='spose' data-v='${i}'>${P[pid].e}↻</button><button data-a='son' data-v='${i}'>${x.on?'👁':'🚫'}</button><button data-a='sup' data-v='${i}'>⬆️</button><button data-a='sdel' data-v='${i}'>🗑</button></div></div>`).join('')+'</div>';
 if(tab=='lay'){const L=LY[ls];h=`<div class='row'><button class='chip on' data-a='ladd'>🎞️ مقطع / صورة فوق</button></div><h3>الطبقات (${LY.length})</h3>`+(LY.length?LY.map((l,i)=>`<div class='ly${i==ls?' sel':''}${l.on?'':' off'}' data-a='lsel' data-v='${i}'><div class='sr'><span>${l.v?'🎞️':'🖼️'} ${esc(l.n)}</span><b><button data-a='lon' data-v='${i}'>${l.on?'👁':'🚫'}</button><button data-a='ltop' data-v='${i}'>${l.top?'🔝':'⬇️'}</button>${l.v?`<button data-a='lmu' data-v='${i}'>${l.mu?'🔇':'🔊'}</button>`:''}<button data-a='ldel' data-v='${i}'>🗑</button></b></div></div>`).join(''):`<p class='hint'>زيد مقطع أو صورة من المعرض فوق الفيديو، وجرّو وقرّص عليه فالشاشة.</p>`)+(L?`<h3>تحكم فالطبقة</h3>${sl('ls','الحجم',Math.round(L.s*100),5,200)}${sl('lo','الشفافية',Math.round(L.op*100),5,100)}${sl('lr','الدوران',L.r,-180,180)}${L.v?sl('lv','السرعة',Math.round(L.rate*100),25,300)+sl('li','قص: البداية',Math.round(L.in*10),0,Math.round(L.dur*10))+sl('lu','قص: النهاية',Math.min(Math.round(L.out*10),Math.round(L.dur*10)),0,Math.round(L.dur*10)):''}<div class='row' style='margin-top:10px'><button class='chip' data-a='lcen'>⊕ وسّط الطبقة</button></div><p class='hint'>🔝 فوق الشخصية · ⬇️ تحت الشخصية</p>`:'')}
 if(tab=='props'){const R=O.pr,tg=(k,l)=>`<button class='chip${R[k]?' on':''}' data-a='ptg' data-v='${k}'>${l}</button>`;h=`<h3>قوالب جاهزة</h3><div class='row'>${Object.keys(TP).map(k=>`<button class='chip' data-a='ptp' data-v='${k}'>${TP[k].n}</button>`).join('')}</div><h3>لوازم الفيديو</h3><div class='row'>${tg('ti','🏷️ عنوان')}${tg('na','👤 شريط اسم')}${tg('vs','⚖️ VS')}${tg('tm','⏱️ مؤقت')}${tg('pb','▬ تقدم')}</div><h3>النصوص</h3><input id='pt' class='ti' placeholder='العنوان' value='${esc(R.tt)}'><input id='pn' class='ti' style='margin-top:8px' placeholder='الاسم (مثال: الملك ...)' value='${esc(R.nt)}'><div class='sr' style='margin-top:8px'><input id='pva' class='ti' placeholder='الطرف الأول' value='${esc(R.va)}'><input id='pvb' class='ti' placeholder='الطرف التاني' value='${esc(R.vb)}'></div><h3>المؤقت</h3><div class='row'>${[10,30,60,120].map(q=>`<button class='chip${R.tn==q?' on':''}' data-a='ptn' data-v='${q}'>${q}ث</button>`).join('')}<button class='chip' data-a='pmd'>${R.md=='d'?'⬇ تنازلي':'⬆ تصاعدي'}</button><button class='chip on' data-a='pgo'>▶ ابدأ</button></div>`}
 if(tab=='emo'){const G='وجوه','😀 😂 🥹 😍 😎 🤔 😱 😡 🥳 😴 🤯 🥺'],['إشارات','👍 👎 👏 🙏 💪 👀 🧠 🫶'],['رموز','❤️ 🔥 ⭐ 💯 ✅ ❌ ❓ ❗ 💰 🚀 💡 🎉'],['أشياء','🎤 🎬 📱 💻 🎮 ⚽ 🍕 ☕ 🎁 👑'],['ملوك وأساطير','👑 ⚔️ 🗡️ 🏰 📜 🏺 🔱 🐉 🛡️ ⚡ 🌙 ☠️ 🧙 🪙 🗿 🔥'],['تحليل','📊 📈 📉 🔍 ✔️ ⚖️ 🧩 ⏳ ⬅️ ➡️ ⬆️ ⬇️';h=`<p class='hint'>دوز على إيموجي باش تزيدو، جرّو فالشاشة، وقرّص بصبعين باش تكبّرو.</p><div class='row'><button class='chip' data-a='esm'>➖ أصغر</button><button class='chip' data-a='ebg'>➕ أكبر</button><button class='chip' data-a='edel'>🗑 حيّد</button><button class='chip' data-a='eclr'>🧹 مسح الكل</button></div>`+G.map(g=>`<h3>${g[0]}</h3><div class='eg'>${g[1].split(' ').map(s=>`<button class='pb' data-a='em' data-v='${s}'><i>${s}</i></button>`).join('')}</div>`).join('')}
 if(tab=='snd')h=`<div class='row'><button class='chip${auto?' on':''}' data-a='auto'>🔁 صوت تلقائي مع الحركة</button></div><h3>مستوى الصوت</h3><input type='range' id='vol' min='0' max='100' value='${vol*100}'><h3>مؤثرات</h3><div class='grid'>${SF.map(s=>`<button class='pb' data-a='snd' data-v='${s[0]}'><i>${s[1]}</i>${s[2]}</button>`).join('')}</div><p class='hint'>الأصوات كتتسجل مع الفيديو.</p>`;
 if(tab=='cam')h=`<h3>حجم الشخصية</h3><p class='hint'>جرّ الشخصية فوق الشاشة باش تحرّكها، وقرّص بصبعين باش تكبّرها.</p><input type="range" id="zm" min="30" max="220" value="${O.zoom*100}"><div class="row" style="margin-top:14px"><button class="chip${O.flip?' on':''}" data-a="flip">↔ قلب</button><button class="chip${O.sway?' on':''}" data-a="sway">🎥 حركة كاميرا ناعسة</button><button class='chip' data-a='rst'>⟲ رجّع الموقع</button></div>`;
 if(tab=='mon')h=`<p class="hint">رتّب وضعيات وشغّلها بالتسلسل، وسجّل الفيديو كامل.</p><div class="tl">${tl.length?tl.map((i,k)=>`<button data-a="trm" data-v="${k}">${P[i].e}</button>`).join(''):'<span class="hint">خاوي. زيد الوضعية الحالية.</span>'}</div><div class="row"><button class="chip" data-a="tadd">➕ زيد ${P[pid].e}</button><button class="chip${tpl?' on':''}" data-a="tplay">${tpl?'⏹ وقّف':'▶ شغّل'}</button><button class="chip" data-a="tclr">🗑 مسح</button></div><h3>مدة كل وضعية</h3><div class="row">${[1,1.6,2.5].map(d=>`<button class="chip${tdur==d?' on':''}" data-a="tdur" data-v="${d}">${d} ثانية</button>`).join('')}</div>`;
 $('#body').innerHTML=h;
 const bt=$('#bt');if(bt){bt.value=O.txt||'';bt.placeholder='كتب شي كلام...'}
 if(tab=='stk')document.querySelectorAll('canvas[data-i]').forEach(q=>fig(q.getContext('2d'),P[+q.dataset.i],{...O,bg:null,zoom:.97,flip:0,sway:0,shadow:0,txt:'',px:0,py:0},0,0));
}
function mark(){document.querySelectorAll('[data-p]').forEach(e=>e.classList.toggle('sel',+e.dataset.p==pid))}
function setPose(i){pid=i;mark();autoSnd(i);if(tab=='mon'&&!tpl)render()}
async function save(blob,name){
 const d=(typeof claude!=='undefined'&&claude.use)?await claude.use('downloads'):null;
 if(!d){const a=document.createElement('a');a.href=URL.createObjectURL(blob);a.download=name;document.body.appendChild(a);a.click();a.remove();toast('تحفظ ✅');return}
 try{await d.save({filename:name,data:blob});toast('تحفظ ✅')}catch(e){if(e&&e.code!='declined')toast('وقع مشكل فالحفظ')}
}
function dl(i){const q=document.createElement('canvas');q.width=q.height=512;fig(q.getContext('2d'),P[i],{...O,bg:null,zoom:1,flip:0,sway:0,shadow:0,txt:'',px:0,py:0},0,0);q.toBlob(b=>save(b,'sticker-'+(i+1)+'.png'))}
$('#body').onclick=e=>{const b=e.target.closest('[data-a]');if(!b)return;const a=b.dataset.a,v=b.dataset.v;
 if(a=='p')return setPose(+v);
 if(a=='dl')return dl(+v);
 if(edAct(a,v))return;
 if(a=='pick')return $('#file').click();
 if(a=='pickv')return $('#vfile').click();
 if(a=='rnd'){const k=['mount','beach','sunset','studio','city','space'];O.bg=k[Math.floor(Math.random()*k.length)];O.seed=Math.random()*1e6|0}
 if(a=='rsd')O.seed=Math.random()*1e6|0;
 if(a=='vsnd'){O.vs^=1;if(vg)vg.gain.value=O.vs?1:0}
 if(a=='novid'){V.pause();V.removeAttribute('src');if(O.bg=='vid')O.bg='white'}
 if(a=='em'){EM.push({e:v,x:.5+(Math.random()-.5)*.4,y:.22+Math.random()*.12,s:1.3});sel=EM.length-1;return}
 if(a=='esm'||a=='ebg'){if(sel>=0)EM[sel].s=Math.min(4,Math.max(.3,EM[sel].s*(a=='ebg'?1.18:.85)));return}
 if(a=='edel'){if(sel>=0)EM.splice(sel,1);sel=-1;return}
 if(a=='eclr'){EM.length=0;sel=-1;return}
 if(a=='rst'){O.px=0;O.py=0;O.zoom=1}
 if(a=='snd')return play(v);
 if(a=='auto')auto^=1;
 if(a=='noimg'){O.img=null;if(O.bg=='img')O.bg='white'}
 if(a=='hat')O.hat=+v;if(a=='scarf')O.scarf^=1;if(a=='col')O.col=v;if(a=='bg')O.bg=v;if(a=='sh')O.shadow^=1;if(a=='flip')O.flip^=1;if(a=='sway')O.sway^=1;
 if(a=='tadd')tl.push(pid);if(a=='trm')tl.splice(+v,1);if(a=='tclr'){tl=[];tstop()}if(a=='tdur'){tdur=+v;if(tpl){tstop();tgo()}}
 if(a=='tplay'){tpl?tstop():tgo()}
 render()};
$('#body').oninput=e=>{const i=e.target.id;if(i=='zm')O.zoom=e.target.value/100;if(i=='bt')O.txt=e.target.value;
 const v=e.target.value,R=O.pr,L=LY[ls];if(i=='pt')R.tt=v;if(i=='pn')R.nt=v;if(i=='pva')R.va=v;if(i=='pvb')R.vb=v;if(e.target.dataset.si!=null)SH[+e.target.dataset.si].t=v;
 if(L){if(i=='ls')L.s=v/100;if(i=='lo')L.op=v/100;if(i=='lr')L.r=+v;if(i=='lv')L.rate=v/100;if(i=='li'){L.in=v/10;L.el.currentTime=L.in}if(i=='lu')L.out=Math.max(L.in+.1,v/10)}if(i=='vol'){vol=e.target.value/100;if(master)master.gain.value=vol}};
function tgo(){if(!tl.length)return toast('زيد وضعيات الأول');tpl=1;tidx=0;pid=tl[0];autoSnd(pid);tmr=setInterval(()=>{tidx=(tidx+1)%tl.length;pid=tl[tidx];autoSnd(pid)},tdur*1000)}
function tstop(){clearInterval(tmr);tpl=0}

/* ---------- scenes ---------- */
const V=document.createElement('video');V.loop=true;V.playsInline=true;let vsrc,vg,bgc={};
const mk=s=>()=>(s=(s*1664525+1013904223)>>>0)/4294967296;
const lg=(c,x0,y0,x1,y1,st)=>{const g=c.createLinearGradient(x0,y0,x1,y1);st.forEach(s=>g.addColorStop(s[0],s[1]));return g};
const rg=(c,x,y,r0,r1,st)=>{const g=c.createRadialGradient(x,y,r0,x,y,r1);st.forEach(s=>g.addColorStop(s[0],s[1]));return g};
const hzn=(w,h)=>h*(w<h?.68:.78);
function cloud(c,x,y,s){c.beginPath();0,0,1],[.9,.2,.8],[-.9,.2,.7],[.3,-.4,.8.forEach(q=>{const X=x+q[0]*s,Y=y+q[1]*s,R=q[2]*s*.8;c.moveTo(X+R,Y);c.arc(X,Y,R,0,7)});c.fill()}
function pine(c,x,y,s,col){c.fillStyle=col;2.4,.9,.8],[1.8,.3,1],[1.2,0,1.2.forEach(q=>{c.beginPath();c.moveTo(x,y-s*q[0]);c.lineTo(x+s*q[2],y-s*q[1]);c.lineTo(x-s*q[2],y-s*q[1]);c.fill()})}
function ridge(c,w,y0,amp,n,col,r,snow){const st=w/n,pk=[];c.fillStyle=col;c.beginPath();c.moveTo(-10,y0+10);for(let i=0;i<=n;i++){const x=i*st,y=y0-amp*(.45+.55*r());pk.push([x,y]);c.lineTo(x,y);c.lineTo(x+st/2,y0-amp*.12)}c.lineTo(w+10,y0+10);c.closePath();c.fill();
 if(snow){c.fillStyle='#fff';pk.forEach(([x,y])=>{const d=(y0-y)*.3,k=(st/2)/(y0-amp*.12-y);c.beginPath();c.moveTo(x,y);c.lineTo(x+d*k,y+d);c.lineTo(x+d*k*.4,y+d*.75);c.lineTo(x-d*k*.2,y+d);c.lineTo(x-d*k,y+d*.8);c.closePath();c.fill()})}}
const SC={
mount(c,w,h,r){const hz=hzn(w,h);c.fillStyle=lg(c,0,0,0,hz,0,'#3f86d8'],[1,'#d6ecff');c.fillRect(0,0,w,h);c.fillStyle='#ffffffcc';for(let i=0;i<4;i++)cloud(c,r()*w,h*(.06+r()*.2),w*.05+r()*w*.03);
 ridge(c,w,hz,h*.3,5,'#8aa6c4',r,1);ridge(c,w,hz+h*.02,h*.2,7,'#56768b',r,0);c.fillStyle=lg(c,0,hz,0,h,0,'#4f9a45'],[1,'#2d6a34');c.fillRect(0,hz,w,h-hz);for(let i=0;i<9;i++)pine(c,r()*w,hz+h*(.01+r()*.05),w*.03+r()*w*.02,'#1f5a35')},
beach(c,w,h,r){const hz=hzn(w,h),sy=hz*.8;c.fillStyle=lg(c,0,0,0,sy,0,'#4bb3ee'],[1,'#d8f3ff');c.fillRect(0,0,w,h);c.fillStyle=rg(c,w*.25,sy*.55,0,w*.3,0,'#fff6c8'],[.2,'#ffe27a'],[1,'#ffe27a00');c.fillRect(0,0,w,sy);
 c.fillStyle='#ffffffdd';for(let i=0;i<3;i++)cloud(c,r()*w,h*(.05+r()*.12),w*.04+r()*w*.03);c.fillStyle=lg(c,0,sy,0,hz,0,'#2bc1d8'],[1,'#0b78ad');c.fillRect(0,sy,w,hz-sy);
 c.strokeStyle='#ffffff99';c.lineWidth=3;for(let i=0;i<14;i++){const x=r()*w,y=sy+r()*(hz-sy);c.beginPath();c.moveTo(x,y);c.lineTo(x+w*.05,y);c.stroke()}
 c.fillStyle=lg(c,0,hz,0,h,0,'#f6e2a8'],[1,'#e6c67e');c.beginPath();c.moveTo(0,hz);for(let x=0;x<w-1;x+=w/12)c.quadraticCurveTo(x+w/24,hz-h*.012,x+w/12,hz);c.lineTo(w,h);c.lineTo(0,h);c.fill();
 c.strokeStyle='#fff';c.lineWidth=5;c.beginPath();c.moveTo(0,hz-2);for(let x=0;x<w-1;x+=w/12)c.quadraticCurveTo(x+w/24,hz-h*.015,x+w/12,hz-2);c.stroke();
 const bx=w*.86,tx=w*.8,ty=hz-h*.3;c.strokeStyle='#7a4a24';c.lineWidth=w*.025;c.beginPath();c.moveTo(bx,hz+h*.02);c.quadraticCurveTo(bx+w*.03,hz-h*.15,tx,ty);c.stroke();
 c.strokeStyle='#2f9e44';c.lineWidth=w*.018;for(let i=0;i<6;i++){const a=i*Math.PI/3+.3;c.beginPath();c.moveTo(tx,ty);c.quadraticCurveTo(tx+Math.cos(a)*w*.1,ty-Math.abs(Math.sin(a))*w*.08-w*.02,tx+Math.cos(a)*w*.16,ty+w*.05+Math.sin(a)*w*.03);c.stroke()}},
sunset(c,w,h,r){const hz=hzn(w,h);c.fillStyle=lg(c,0,0,0,hz,0,'#241046'],[.45,'#8a2f8e'],[.75,'#ff6a3d'],[1,'#ffc46b');c.fillRect(0,0,w,h);
 c.fillStyle=rg(c,w*.5,hz,0,w*.7,0,'#fff3b0'],[.12,'#ffd36b'],[.4,'#ff8a3d44'],[1,'#ff6a3d00');c.fillRect(0,0,w,hz);c.fillStyle='#fff6c0';c.beginPath();c.arc(w*.5,hz,w*.16,Math.PI,0);c.fill();
 c.strokeStyle='#2a0f3a';c.lineWidth=3;for(let i=0;i<5;i++){const x=r()*w,y=h*(.1+r()*.25),s=w*.015;c.beginPath();c.moveTo(x-s,y);c.quadraticCurveTo(x-s/2,y-s,x,y);c.quadraticCurveTo(x+s/2,y-s,x+s,y);c.stroke()}
 c.fillStyle=lg(c,0,hz,0,h,0,'#3b1a4a'],[1,'#120a22');c.fillRect(0,hz,w,h-hz);c.fillStyle='#ffb35a55';for(let i=0;i<8;i++)c.fillRect(w*.5-w*(.16-i*.012),hz+h*.01+i*h*.012,w*(.32-i*.024),3)},
studio(c,w,h,r){const hz=hzn(w,h);c.fillStyle=rg(c,w/2,h*.4,0,Math.max(w,h)*.8,0,'#454b6c'],[1,'#0a0c14');c.fillRect(0,0,w,h);c.fillStyle=lg(c,0,hz,0,h,0,'#1c2033'],[1,'#07080d');c.fillRect(0,hz,w,h-hz);
 c.strokeStyle='#ffffff14';c.lineWidth=2;for(let i=1;i<7;i++){c.beginPath();c.moveTo(0,hz+i*i*h*.008);c.lineTo(w,hz+i*i*h*.008);c.stroke()}
 for(const s of[-1,1]){c.fillStyle=lg(c,0,0,0,hz,0,'#ffffff30'],[1,'#ffffff00');c.beginPath();c.moveTo(w/2+s*w*.4,0);c.lineTo(w/2+s*w*.5,0);c.lineTo(w/2+s*w*.05,hz+h*.1);c.lineTo(w/2-s*w*.12,hz+h*.1);c.fill()}
 c.fillStyle=rg(c,w/2,hz+h*.1,0,w*.4,0,'#ffb35a66'],[1,'#ffb35a00');c.beginPath();c.ellipse(w/2,hz+h*.1,w*.4,h*.05,0,0,7);c.fill();
 for(const s of[-1,1]){const x=s<0?w*.04:w*.8,bw=w*.16,bh=h*.09;c.strokeStyle='#555';c.lineWidth=4;c.beginPath();c.moveTo(x+bw/2,h*.12+bh);c.lineTo(x+bw/2,hz+h*.08);c.stroke();c.fillStyle='#fff';c.shadowColor='#fff';c.shadowBlur=w*.04;c.beginPath();c.roundRect(x,h*.12,bw,bh,10);c.fill();c.shadowBlur=0}
 c.fillStyle='#d92b20';c.beginPath();c.roundRect(w*.38,h*.03,w*.24,h*.045,10);c.fill();c.fillStyle='#fff';c.font='800 '+Math.round(Math.min(w,h)*.04)+'px sans-serif';c.textAlign='center';c.textBaseline='middle';c.fillText('ON AIR',w/2,h*.0525)},
city(c,w,h,r){const hz=hzn(w,h);c.fillStyle=lg(c,0,0,0,hz,0,'#090d2b'],[.7,'#3b2266'],[1,'#c0507a');c.fillRect(0,0,w,h);c.fillStyle='#fff';for(let i=0;i<50;i++){c.globalAlpha=r()*.8;c.fillRect(r()*w,r()*hz*.6,2,2)}c.globalAlpha=1;
 c.fillStyle='#f6f1d0';c.beginPath();c.arc(w*.78,h*.12,Math.min(w,h)*.06,0,7);c.fill();
 for(let L=0;L<2;L++){let x=-10;c.fillStyle=L?'#0f0c20':'#1a1535';while(x<w){const bw=w*(.07+r()*.07),bh=h*(.12+r()*.2)*(L?.7:1);c.fillRect(x,hz-bh,bw,bh+2);if(!L){c.fillStyle='#ffd36b';for(let yy=hz-bh+10;yy<hz-10;yy+=h*.025)for(let xx=x+6;xx<x+bw-8;xx+=w*.02)if(r()<.45)c.fillRect(xx,yy,w*.008,h*.012);c.fillStyle='#1a1535'}x+=bw+2}}
 c.fillStyle=lg(c,0,hz,0,h,0,'#1a1228'],[1,'#07060f');c.fillRect(0,hz,w,h-hz)},
space(c,w,h,r){const hz=hzn(w,h);c.fillStyle=rg(c,w*.3,h*.3,0,Math.max(w,h),0,'#2a1a5e'],[1,'#02030a');c.fillRect(0,0,w,h);c.fillStyle=rg(c,w*.8,h*.75,0,w*.5,0,'#ff4d8d55'],[1,'#ff4d8d00');c.fillRect(0,0,w,h);
 c.fillStyle='#fff';for(let i=0;i<120;i++){c.globalAlpha=.3+r()*.7;const s=r()*2.5+.5;c.fillRect(r()*w,r()*h,s,s)}c.globalAlpha=1;
 const px=w*.75,py=h*.2,pr=Math.min(w,h)*.12;c.fillStyle=rg(c,px-pr*.3,py-pr*.3,pr*.1,pr,0,'#ffd9a0'],[1,'#c0583a');c.beginPath();c.arc(px,py,pr,0,7);c.fill();c.strokeStyle='#e9c9a066';c.lineWidth=pr*.18;c.beginPath();c.ellipse(px,py,pr*1.7,pr*.4,-.3,0,7);c.stroke();
 c.fillStyle=lg(c,0,hz,0,h,0,'#4a4660'],[1,'#17141f');c.fillRect(0,hz,w,h-hz)}
};
/* ---------- sounds ---------- */
let ac,master,dest,vol=.8,auto=1;
function A(){if(!ac){ac=new (window.AudioContext||window.webkitAudioContext)();master=ac.createGain();master.gain.value=vol;dest=ac.createMediaStreamDestination();master.connect(ac.destination);master.connect(dest)}if(ac.state=='suspended')ac.resume();return ac}
function tone(f,d,o={}){A();const t=ac.currentTime+(o.at||0),os=ac.createOscillator(),g=ac.createGain();os.type=o.type||'sine';os.frequency.setValueAtTime(f,t);if(o.to)os.frequency.exponentialRampToValueAtTime(o.to,t+d);g.gain.setValueAtTime(o.v||.4,t);g.gain.exponentialRampToValueAtTime(.001,t+d);os.connect(g);g.connect(master);os.start(t);os.stop(t+d+.02)}
function noise(d,o={}){A();const t=ac.currentTime+(o.at||0),n=Math.floor(ac.sampleRate*d),b=ac.createBuffer(1,n,ac.sampleRate),a=b.getChannelData(0);for(let i=0;i<n;i++)a[i]=Math.random()*2-1;const s=ac.createBufferSource(),fl=ac.createBiquadFilter(),g=ac.createGain();s.buffer=b;fl.type=o.ft||'bandpass';fl.frequency.setValueAtTime(o.f||1000,t);if(o.to)fl.frequency.exponentialRampToValueAtTime(o.to,t+d);g.gain.setValueAtTime(o.v||.5,t);g.gain.exponentialRampToValueAtTime(.001,t+d);s.connect(fl);fl.connect(g);g.connect(master);s.start(t)}
const SF='ding','🔔','دينغ',()=>{tone(1175,1);tone(1760,1,{v:.15})}],['pop','🎈','بوب',()=>tone(500,.12,{to:90,v:.6})],['whoosh','💨','ووش',()=>noise(.5,{f:400,to:3500,v:.6})],['boing','🦘','بوينغ',()=>{tone(180,.35,{to:520});tone(520,.35,{at:.3,to:200})}],['sad','😢','فشل',()=>[392,370,349,311].forEach((f,i)=>tone(f,.5,{type:'sawtooth',at:i*.5,v:.18}))],['rim','🥁','با دم تش',()=>{tone(150,.12,{to:60,v:.7});tone(120,.12,{at:.16,to:50,v:.7});noise(.5,{at:.34,ft:'highpass',f:6000,v:.5})}],['clap','👏','تصفيق',()=>{for(let i=0;i<14;i++)noise(.07,{at:i*.07+Math.random()*.04,f:1800,v:.5})}],['coin','🪙','عملة',()=>{tone(988,.1,{type:'square',v:.2});tone(1319,.5,{type:'square',at:.09,v:.2})}],['magic','✨','سحر',()=>[1047,1319,1568,2093,2637].forEach((f,i)=>tone(f,.4,{at:i*.07,v:.2}))],['alarm','🚨','إنذار',()=>{for(let i=0;i<4;i++)tone(880,.18,{type:'square',at:i*.25,v:.15})}],['hmm','❓','هاه؟',()=>tone(350,.4,{to:620,type:'triangle'})],['wow','😲','واو',()=>tone(250,.55,{to:900,type:'triangle'})],['cam','📸','كاميرا',()=>{noise(.04,{f:3000,v:.8});noise(.05,{at:.08,f:2000,v:.8})}],['boom','💥','بوم',()=>{noise(.9,{ft:'lowpass',f:400,to:60,v:1});tone(80,.8,{to:30,v:.8})}],['laugh','🤣','ضحكة',()=>[0,.18,.36,.54].forEach(t=>tone(420-t*100,.12,{type:'sawtooth',at:t,v:.2}))],['tada','🎉','تادا',()=>{tone(523,.15,{type:'triangle'});tone(659,.15,{at:.15,type:'triangle'});tone(784,.6,{at:.3,type:'triangle'})};
const AUTO={2:'hmm',3:'hmm',4:'pop',7:'coin',9:'laugh',10:'sad',11:'boom',12:'wow',13:'magic',15:'whoosh',16:'tada',17:'clap',18:'ding'};
function play(k){const s=SF.find(x=>x[0]==k);if(s)try{A();s[3]()}catch(e){toast('الصوت ماشي متاح')}}
function autoSnd(i){if(auto&&AUTO[i])play(AUTO[i])}
/* ---------- mic + recording ---------- */
$('#mic').onclick=async()=>{
 if(micOn){micOn=0;an=null;window._ms&&window._ms.getTracks().forEach(t=>t.stop());window._ms=null;$('#mic').classList.remove('on');return}
 try{const ms=await navigator.mediaDevices.getUserMedia({audio:true});window._ms=ms;A();const sr=ac.createMediaStreamSource(ms);an=ac.createAnalyser();an.fftSize=512;buf=new Uint8Array(512);sr.connect(an);sr.connect(dest);micOn=1;$('#mic').classList.add('on');toast('المايك خدام: الستيكمان كيهدر معاك 🎤')}
 catch(err){toast('المايك ماشي متاح فهاد الصفحة')}
};
$('#rec').onclick=()=>{
 const r=$('#rec');
 if(recording){mr.stop();return}
 if(!window.MediaRecorder)return toast('المتصفح ما كيدعمش التسجيل');
 const st=cv.captureStream(fps);
 A();dest.stream.getAudioTracks().forEach(t=>st.addTrack(t));
 const mt=['video/mp4;codecs=avc1','video/webm;codecs=vp9','video/webm'].find(m=>MediaRecorder.isTypeSupported(m))||'';
 mr=new MediaRecorder(st,mt?{mimeType:mt,videoBitsPerSecond:res>720?12e6:6e6}:{});chunks=[];
 mr.ondataavailable=e=>e.data.size&&chunks.push(e.data);
 mr.onstop=()=>{recording=0;clearInterval(mr._i);r.textContent='● تسجيل';r.classList.remove('live');
  const type=mr.mimeType||'video/webm';save(new Blob(chunks,{type}),'stickman.'+(type.includes('mp4')?'mp4':'webm'))};
 mr.start(250);recording=1;r.classList.add('live');const t0=Date.now();
 mr._i=setInterval(()=>{const s=Math.floor((Date.now()-t0)/1000);r.textContent='■ وقّف · '+String(Math.floor(s/60)).padStart(2,'0')+':'+String(s%60).padStart(2,'0')},500);
 if(SH.some(x=>x.on))sgo(1);if(O.pr.tm)tmStart();
};
/* ---------- montage / layers / props ---------- */
let SH=[],si=-1,spOn=0,stm,sonce=0,s0=0,LY=[],ls=-1,lastLs=-1,tm0=0;
const esc=t=>(t||'').replace(/&/g,'&amp;').replace(/'/g,'&#39;').replace(/"/g,'&quot;').replace(/</g,'&lt;');
const sl=(id,t,v,mn,mx)=>`<label class='sl'>${t}<input type='range' id='${id}' min='${mn}' max='${mx}' value='${v}'></label>`;
const TP={
an:{n:'🔍 تحليل',bg:'dark',ti:'تحليل',pb:1,em:['🔍','📊'],sh:2,'خلّينا نحلّلو الموضوع',2.5],[5,'النقطة الأولى',2.5],[3,'والتانية؟',2],[18,'الخلاصة!',2.5},
cp:{n:'⚖️ مقارنة',bg:'studio',vs:['الأول','التاني'],pb:1,em:['⚖️'],sh:1,'شنو الفرق بيناتهم؟',2.5],[5,'هادا',2],[5,'وهادا',2],[3,'شكون الأحسن؟',2.5},
kg:{n:'👑 ملوك',bg:'sunset',ti:'ملوك التاريخ',na:'الملك ...',hat:3,em:['🏰','⚔️'],sh:1,'كان يا مكان ملك عظيم',3],[12,'والكل كان كيخاف منو',2.5],[16,'وانتصر!',2},
my:{n:'🏺 أسطورة',bg:'mount',ti:'أسطورة قديمة',em:['📜','🐉'],sh:1,'كاينة أسطورة قديمة',3],[15,'مخيفة بزاف',2.5],[18,'والحقيقة؟',2.5},
ex:{n:'📚 تفسير',bg:'paper',ti:'تفسير',tm:30,em:['💡'],sh:0,'نبداو',2],[1,'الفكرة هي...',3],[18,'فهمتي؟',2}};
function applyTp(k){const t=TP[k],R=O.pr;sstop();EM.length=0;sel=-1;O.bg=t.bg;O.hat=t.hat||0;R.ti=t.ti?1:0;R.tt=t.ti||'';R.na=t.na?1:0;R.nt=t.na||'';R.vs=t.vs?1:0;if(t.vs){R.va=t.vs[0];R.vb=t.vs[1]}R.pb=t.pb?1:0;R.tm=t.tm?1:0;if(t.tm){R.tn=t.tm;R.md='d';tm0=performance.now()}
 (t.em||[]).forEach((e,i)=>EM.push({e,x:.25+.5*i,y:.3,s:1.3}));SH=t.sh.map(a=>({p:a[0],t:a[1],d:a[2],sp:1,on:1}));render();toast('تطبّق القالب ✅')}
function tmStart(){O.pr.tm=1;tm0=performance.now()}
function sgo(once){if(!SH.some(x=>x.on))return toast('زيد لقطة مفعّلة الأول');spOn=1;sonce=!!once;si=-1;nxt()}
function sstop(){clearTimeout(stm);spOn=0;spd=1;si=-1;if(tab=='ed')render()}
function nxt(){clearTimeout(stm);let n=0;do{si++;if(si>=SH.length){si=0;if(sonce){sstop();if(recording&&mr)setTimeout(()=>mr.stop(),400);return}}n++}while(!SH[si].on&&n<=SH.length+1);
 const x=SH[si];pid=x.p;spd=x.sp;O.txt=x.t;s0=performance.now();autoSnd(pid);stm=setTimeout(nxt,x.d/x.sp*1000);mark();if(tab=='ed')render()}
function prog(){if(!spOn||si<0)return 0;let tot=0,bef=0;SH.forEach((x,k)=>{if(x.on){tot+=x.d/x.sp;if(k<si)bef+=x.d/x.sp}});return tot?Math.min(1,(bef+Math.min(SH[si].d/SH[si].sp,(performance.now()-s0)/1000))/tot):0}
function lyBox(l){const e=l.el,iw=e.videoWidth||e.width||1,ih=e.videoHeight||e.height||1,W=l.s*cv.width;return[W,W*ih/iw]}
function drawLy(c,top){const w=c.canvas.width,h=c.canvas.height;LY.forEach((l,i)=>{if(!l.on||!!l.top!=!!top)return;const e=l.el,iw=e.videoWidth||e.width,ih=e.videoHeight||e.height;if(!iw)return;
 if(l.v){if(e.currentTime>=l.out||e.currentTime<l.in-.05)e.currentTime=l.in;if(e.paused)e.play().catch(()=>{});e.playbackRate=Math.min(4,Math.max(.25,l.rate*spd))}
 const W=l.s*w,H=W*ih/iw;c.save();c.translate(l.x*w,l.y*h);c.rotate(l.r*Math.PI/180);c.globalAlpha=l.op;c.drawImage(e,-W/2,-H/2,W,H);c.globalAlpha=1;
 if(i==ls&&!recording){c.strokeStyle='#ffa02e';c.lineWidth=4;c.setLineDash([12,8]);c.strokeRect(-W/2,-H/2,W,H)}c.restore()})}
function drawPr(c){const R=O.pr,w=c.canvas.width,h=c.canvas.height,m=Math.min(w,h);c.save();c.direction='rtl';c.textAlign='center';c.textBaseline='middle';
 const pill=(x,y,bw,bh,col,t,fs,tc)=>{c.fillStyle=col;c.beginPath();c.roundRect(x-bw/2,y-bh/2,bw,bh,bh/2.5);c.fill();c.fillStyle=tc||'#fff';c.font='800 '+fs+'px Tajawal,sans-serif';c.fillText(t,x,y,bw*.92)};
 const y1=h*.07+m*.1,y2=y1+m*.1;
 if(R.vs){c.fillStyle='#ffffff55';c.fillRect(w/2-2,0,4,h);pill(w*.25,y2,w*.4,m*.07,'#2b6fe0dd',R.va,m*.04);pill(w*.75,y2,w*.4,m*.07,'#e0392bdd',R.vb,m*.04);c.fillStyle='#fff';c.beginPath();c.arc(w/2,y2,m*.05,0,7);c.fill();c.fillStyle='#111';c.font='900 '+m*.045+'px sans-serif';c.fillText('VS',w/2,y2)}
 if(R.ti&&R.tt)pill(w/2,h*.07,w*.86,m*.1,'#111e',R.tt,m*.06,'#ffd36b');
 if(R.na&&R.nt)pill(w/2,h*.9,w*.6,m*.075,'#ffa02eee',R.nt,m*.045,'#1a1000');
 if(R.tm){const t=(performance.now()-tm0)/1000,v=R.md=='d'?Math.max(0,R.tn-t):t,q=Math.floor(v);pill(w/2,y1,m*.3,m*.07,R.md=='d'&&v<=0?'#d92b20':'#111e',String(Math.floor(q/60)).padStart(2,'0')+':'+String(q%60).padStart(2,'0'),m*.05,'#fff')}
 if(R.pb){const p=prog();c.fillStyle='#ffffff30';c.fillRect(w*.05,h*.975,w*.9,m*.014);c.fillStyle='#ffa02e';c.fillRect(w*.05,h*.975,w*.9*p,m*.014)}
 c.restore()}
function edAct(a,v){const n=+v,L=LY[ls];
 if(a=='sadd'){SH.push({p:pid,t:'',d:2,sp:1,on:1});render();return 1}
 if(a=='splay'){spOn?sstop():sgo();render();return 1}
 if(a=='sclr'){sstop();SH=[];render();return 1}
 if(a=='sdur'){const[i,d]=v.split(':');SH[i].d=Math.max(.5,+(SH[i].d+ +d).toFixed(1));render();return 1}
 if(a=='ssp'){const q=[.5,1,2,3];SH[n].sp=q[(q.indexOf(SH[n].sp)+1)%4];render();return 1}
 if(a=='spose'){SH[n].p=pid;render();return 1}
 if(a=='son'){SH[n].on^=1;render();return 1}
 if(a=='sup'){if(n>0)[SH[n-1],SH[n]]=[SH[n],SH[n-1]];render();return 1}
 if(a=='sdel'){SH.splice(n,1);render();return 1}
 if(a=='ladd'){$('#lfile').click();return 1}
 if(a=='lsel'){ls=n;render();return 1}
 if(a=='lon'){LY[n].on^=1;render();return 1}
 if(a=='ltop'){LY[n].top^=1;render();return 1}
 if(a=='lmu'){const l=LY[n];l.mu^=1;if(l.g)l.g.gain.value=l.mu?0:1;render();return 1}
 if(a=='ldel'){if(LY[n].v)LY[n].el.pause();LY.splice(n,1);ls=-1;render();return 1}
 if(a=='lcen'){if(L){L.x=.5;L.y=.5}return 1}
 if(a=='ptg'){O.pr[v]^=1;if(v=='tm'&&O.pr.tm)tm0=performance.now();render();return 1}
 if(a=='ptn'){O.pr.tn=n;tm0=performance.now();render();return 1}
 if(a=='pmd'){O.pr.md=O.pr.md=='d'?'u':'d';render();return 1}
 if(a=='pgo'){tmStart();render();return 1}
 if(a=='ptp'){applyTp(v);return 1}
 return 0}
$('#lfile').onchange=e=>{const f=e.target.files[0];if(!f)return;const u=URL.createObjectURL(f),vd=f.type.startsWith('video'),el=vd?document.createElement('video'):new Image(),l={n:f.name.slice(0,18),el,v:vd,x:.5,y:.5,s:.5,r:0,op:1,rate:1,in:0,out:1e9,dur:0,on:1,top:1,mu:1};
 if(vd){el.playsInline=true;el.onloadedmetadata=()=>{l.dur=el.duration;l.out=el.duration;if(tab=='lay')render()};el.src=u;el.play().catch(()=>{});try{A();const sr=ac.createMediaElementSource(el);l.g=ac.createGain();l.g.gain.value=0;sr.connect(l.g);l.g.connect(master)}catch(x){el.muted=true}}else{el.onload=()=>{if(tab=='lay')render()};el.src=u}
 LY.push(l);ls=LY.length-1;tab='lay';tabs();render();e.target.value=''};
/* ---------- drag / pinch / emoji ---------- */
const EM=[],ptrs=new Map();let sel=-1,pdist=0;cv.style.touchAction='none';
function pos(e){const r=cv.getBoundingClientRect(),s=Math.min(r.width/cv.width,r.height/cv.height),cw=cv.width*s,ch=cv.height*s;return[(e.clientX-r.left-(r.width-cw)/2)/cw,(e.clientY-r.top-(r.height-ch)/2)/ch]}
function drawEm(c){const w=c.canvas.width,h=c.canvas.height,m=Math.min(w,h);c.save();c.textAlign='center';c.textBaseline='middle';EM.forEach((q,i)=>{const f=q.s*m*.16;c.font=f+'px serif';c.fillText(q.e,q.x*w,q.y*h);if(i==sel&&!recording){c.strokeStyle='#ffa02e';c.lineWidth=4;c.setLineDash([12,8]);c.strokeRect(q.x*w-f*.7,q.y*h-f*.7,f*1.4,f*1.4)}});c.restore()}
cv.onpointerdown=e=>{cv.setPointerCapture(e.pointerId);ptrs.set(e.pointerId,pos(e));if(ptrs.size==1){const[x,y]=ptrs.get(e.pointerId),w=cv.width,h=cv.height;sel=-1;ls=-1;
 for(let i=EM.length-1;i>=0;i--){const q=EM[i];if(Math.hypot((x-q.x)*w,(y-q.y)*h)<q.s*Math.min(w,h)*.12){sel=i;break}}
 if(sel<0)for(let i=LY.length-1;i>=0;i--){const l=LY[i];if(!l.on)continue;const[W,H]=lyBox(l),dx=(x-l.x)*w,dy=(y-l.y)*h,r=-l.r*Math.PI/180,rx=dx*Math.cos(r)-dy*Math.sin(r),ry=dx*Math.sin(r)+dy*Math.cos(r);if(Math.abs(rx)<W/2&&Math.abs(ry)<H/2){ls=i;break}}
}else pdist=0};
cv.onpointermove=e=>{if(!ptrs.has(e.pointerId))return;const p=pos(e),o=ptrs.get(e.pointerId);ptrs.set(e.pointerId,p);
 if(ptrs.size==2){const a=[...ptrs.values()],d=Math.hypot((a[0][0]-a[1][0])*cv.width,(a[0][1]-a[1][1])*cv.height);if(pdist){const r=d/pdist;if(ls>=0)LY[ls].s=Math.min(2,Math.max(.05,LY[ls].s*r));else if(sel<0)O.zoom=Math.min(2.2,Math.max(.3,O.zoom*r));else EM[sel].s=Math.min(4,Math.max(.3,EM[sel].s*r))}pdist=d;return}
 const dx=p[0]-o[0],dy=p[1]-o[1];if(ls>=0){LY[ls].x+=dx;LY[ls].y+=dy}else if(sel<0){O.px+=dx;O.py+=dy}else{EM[sel].x+=dx;EM[sel].y+=dy}};
cv.onpointerup=cv.onpointercancel=e=>{ptrs.delete(e.pointerId);pdist=0;if(tab=='lay'&&lastLs!=ls){lastLs=ls;render()}};
$('#vfile').onchange=e=>{const f=e.target.files[0];if(!f)return;V.src=URL.createObjectURL(f);V.play().catch(()=>{V.muted=true;V.play()});try{A();if(!vsrc){vsrc=ac.createMediaElementSource(V);vg=ac.createGain();vg.gain.value=O.vs?1:0;vsrc.connect(vg);vg.connect(master)}}catch(x){}O.bg='vid';render();toast('تبدّل المقطع ✅');e.target.value=''};
$('#file').onchange=e=>{const f=e.target.files[0];if(!f)return;const im=new Image();im.onload=()=>{O.img=im;O.bg='img';render();toast('تبدلات الخلفية ✅')};im.onerror=()=>toast('الصورة ما تحمّلاتش');im.src=URL.createObjectURL(f);e.target.value=''};
$('#fmtb').onclick=()=>$('#ctl').classList.toggle('show');
cv.addEventListener('pointerdown',()=>$('#ctl').classList.remove('show'));
$('#fr').onclick=()=>{O.px=0;O.py=0;O.zoom=1};
$('#ff').onclick=()=>{O.flip^=1};
$('#grab').onclick=()=>$('#sheet').classList.toggle('min');
size();rows();tabs();render();requestAnimationFrame(loop);
</script>
<script>
/* ===== Video editor ===== */
const E={items:[],sel:0,t:0,tot:0,play:0,pps:60,asp:'9:16',res:720,fps:30,bgc:'#000000',open:0,l:0,id:1,ign:0,exp:0,pick:0,mt:0};
const EM_={},eH=[],eF=[],ec=$('#ec'),ex=ec.getContext('2d'),TL=$('#tl'),TI=$('#tlin');
const EASP={'9:16':[9,16],'16:9':[16,9],'1:1':[1,1],'4:5':[4,5]},ETR=[3,2,1,0,5,4],EAN='none','بلا'],['pop','🎈 تكبير'],['zoom','💓 نبض'],['sr','➡️ يمين'],['sl','⬅️ يسار'],['su','⬇️ فوق'],['fade','✨ تلاشي';
const EFL={none:'',bw:'grayscale(1)',sepia:'sepia(.9)',vivid:'saturate(1.7) contrast(1.1)',cool:'hue-rotate(185deg) saturate(1.2)',warm:'sepia(.35) saturate(1.5)',blur:'blur(4px)'};
const EFN={none:'بلا',bw:'أبيض/أسود',sepia:'قديم',vivid:'حيوي',cool:'بارد',warm:'دافئ',blur:'ضباب'};
const EEMO='😀 😂 🥹 😍 😎 🤔 😱 😡 🥳 😴 👍 👏 🙏 💪 👀 🧠 ❤️ 🔥 ⭐ 💯 ✅ ❌ ❓ ❗ 💰 🚀 💡 🎉 👑 ⚔️ 🗡️ 🏰 📜 🏺 🔱 🐉 🛡️ ⚡ 🌙 ☠️ 🧙 🪙 🗿 📊 📈 📉 🔍 ⚖️ ⏳ ⬅️ ➡️ ⬆️ ⬇️'.split(' ');
const eT=t=>{t=Math.max(0,t);return Math.floor(t/60)+':'+(t%60).toFixed(1).padStart(4,'0')};
const eD=it=>it.fill?Math.max(.3,E.mt-it.st):it.k=='t'||it.k=='e'?it.d:(it.out-it.in)/it.sp;
const eFind=id=>E.items.find(i=>i.id==id);
const eJ=()=>JSON.stringify(E.items,(k,v)=>k=='el'||k=='g'?undefined:v);
function eSnap(){eH.push(eJ());if(eH.length>60)eH.shift();eF.length=0}
function eRest(j){E.items.forEach(i=>i.el&&i.el.pause());E.items=JSON.parse(j);if(!eFind(E.sel))E.sel=0;eRender()}
function eUndo(){if(eH.length){eF.push(eJ());eRest(eH.pop())}}
function eRedo(){if(eF.length){eH.push(eJ());eRest(eF.pop())}}
function eLay(){let a=0;E.items.filter(i=>i.tr==0).forEach(i=>{i.st=a;a+=eD(i)});if(!a)E.items.forEach(i=>{if(!i.fill)a=Math.max(a,i.st+eD(i))});E.mt=a||(E.items.length?5:0);E.tot=E.items.length?E.mt:0}
function eLab(it){const n={v:'🎞️ ',i:'🖼️ ',s:'🧍 ',t:'🔤 ',e:(it.e||'')+' ',a:'🎵 '}[it.k]+(it.name||it.txt||'');return n+' '+eD(it).toFixed(1)+'s'}
function eAdd(o){eSnap();const it={id:E.id++,st:E.t,in:0,sp:1,vol:1,fi:0,fo:0,f:'none',br:1,x:.5,y:.5,s:.5,r:0,op:1,fit:'contain',...o};E.items.push(it);E.sel=it.id;eLay();E.pick=0;eRender();return it}
function eKind(f){const t=f.type||'',n=(f.name||'').toLowerCase();if(t.startsWith('video')||/\.(mp4|mov|webm|mkv|3gp|m4v|avi)$/.test(n))return'v';if(t.startsWith('audio')||/\.(mp3|wav|m4a|aac|ogg|opus|flac)$/.test(n))return'a';return'i'}
function eLoad(f,k0){return new Promise(r=>{const u=URL.createObjectURL(f),k=k0||eKind(f),m={url:u,name:(f.name||'ملف').slice(0,20),k};let done=0;
 const fail=()=>{if(done)return;done=1;if(!k0&&k=='i')return eLoad(f,'v').then(r);if(!k0&&k=='v')return eLoad(f,'i').then(r);r(null)},ok=()=>{if(done)return;done=1;r(m)};setTimeout(fail,9000);
 if(k=='i'){const im=new Image();im.onload=()=>{m.el=im;m.dur=1e9;ok()};im.onerror=fail;im.src=u}
 else{const e=document.createElement(k=='v'?'video':'audio');e.preload='metadata';e.onloadedmetadata=()=>{m.dur=e.duration;ok()};e.onerror=fail;e.src=u}})}
async function eFiles(files,mode){for(const f of files){const m=await eLoad(f);if(!m){toast('هاد الملف ما تقراش، جرّب ملف آخر');continue}const id='m'+E.id++;EM_[id]=m;const au=m.k=='a'||mode=='a',k=au?'a':m.k;
 if(mode=='b'&&au){toast('الخلفية خاصها صورة أو فيديو');continue}
 eAdd(mode=='b'?{k,tr:5,st:0,fill:1,fit:'cover',m:id,out:k=='i'?4:m.dur,name:m.name,s:1}:{k,tr:au?4:mode=='o'?1:0,m:id,out:k=='i'?(mode=='o'?4:3):m.dur,name:m.name,s:mode=='o'?.45:1});toast('تزاد ✅')}}
async function eCompare(fs){fs=fs.slice(0,2);if(fs.length<2)toast('اختار 2 (صورتين أو مقطعين) للمقارنة');const por=ec.height>ec.width,L=['الأول','التاني'];let k=0;
 for(const f of fs){const m=await eLoad(f);if(!m||m.k=='a')continue;const id='m'+E.id++;EM_[id]=m;const i=k++,x=por?.5:.25+.5*i,y=por?.27+.46*i:.42;
  eAdd({k:m.k,tr:1,m:id,out:m.k=='i'?6:m.dur,name:m.name,s:por?.8:.46,x,y,fr:1,an:i?'sr':'sl'});
  eAdd({k:'t',tr:3,d:6,txt:L[i],sz:.055,col:'#ffd23f',box:1,x,y:por?y+.16:.72,r:0,an:'pop'})}
 if(k==2)eAdd({k:'t',tr:3,d:6,txt:'VS',sz:.09,col:'#ffffff',box:0,x:.5,y:por?.5:.42,r:0,an:'pop'});E.sel=0;eRender()}
function eEl(it){if(!it.el){const m=EM_[it.m],e=it.k=='a'?new Audio():document.createElement('video');e.preload='auto';e.playsInline=true;e.src=m.url;it.el=e;try{A();const s=ac.createMediaElementSource(e);it.g=ac.createGain();s.connect(it.g);it.g.connect(master)}catch(x){}}return it.el}
function eSync(it,lt,a){const e=eEl(it),span=it.out-it.in,want=it.in+(it.fill&&span>.1?(lt*it.sp)%span:lt*it.sp);e.playbackRate=Math.min(16,Math.max(.0625,it.sp));
 if(E.play){if(e.paused)e.play().catch(()=>{});if(Math.abs(e.currentTime-want)>.4)e.currentTime=want}else{if(!e.paused)e.pause();if(!e.seeking&&Math.abs(e.currentTime-want)>.05)e.currentTime=want}
 const v=it.vol*a;if(it.g)it.g.gain.value=v;else e.volume=Math.min(1,v)}
function eAn(c,it,lt,w){const an=it.an;if(!an||an=='none')return;const p=Math.min(1,lt/.45),e=1-Math.pow(1-p,3);
 if(an=='pop'){const q=p-1,k=Math.max(.01,1+2.70158*q*q*q+1.70158*q*q);c.scale(k,k)}else if(an=='zoom'){const k=1+.08*Math.sin(lt*6);c.scale(k,k)}
 else if(an=='sr')c.translate(w*(1-e),0);else if(an=='sl')c.translate(-w*(1-e),0);else if(an=='su')c.translate(0,-w*(1-e));else if(an=='fade')c.globalAlpha*=e}
function eItem(c,it,t,w,h){const lt=t-it.st,d=eD(it),hasBg=it.k=='s'&&E.items.some(i=>i.tr==5&&t>=i.st&&t<i.st+eD(i));let a=it.k=='t'||it.k=='e'||it.tr==1?it.op:1;if(it.fi&&lt<it.fi)a*=lt/it.fi;if(it.fo&&d-lt<it.fo)a*=(d-lt)/it.fo;a=Math.max(0,Math.min(1,a));
 if(it.k=='a'){eSync(it,lt,a);return}
 c.save();c.globalAlpha=a;const fl=[EFL[it.f]||'',it.br!=1?'brightness('+it.br+')':''].join(' ').trim();if(fl)c.filter=fl;
 if(it.k=='t'||it.k=='e'){c.translate(it.x*w,it.y*h);c.rotate((it.r||0)*Math.PI/180);eAn(c,it,lt,w);const fs=Math.round(it.sz*Math.min(w,h));c.direction='rtl';c.textAlign='center';c.textBaseline='middle';
  if(it.k=='e'){c.font=fs+'px serif';c.fillText(it.e,0,0)}else{c.font='800 '+fs+'px Tajawal,sans-serif';
   if(it.box){const tw=c.measureText(it.txt).width+fs*.8;c.fillStyle='#000b';c.beginPath();c.roundRect(-tw/2,-fs*.75,tw,fs*1.5,fs*.3);c.fill()}else{c.lineWidth=fs*.14;c.strokeStyle='#000';c.lineJoin='round';c.strokeText(it.txt,0,0)}c.fillStyle=it.col;c.fillText(it.txt,0,0)}}
 else if(it.k=='s'){c.restore();c.save();c.globalAlpha=a;if(it.tr==1){c.translate(w/2,h/2);eAn(c,it,lt,w);c.translate(-w/2,-h/2)}fig(c,P[it.p],{...O,bg:it.tr==0&&!hasBg?(it.bg||'white'):null,zoom:it.s,px:it.x,py:it.y,flip:0,sway:0,txt:it.txt||'',lay:0,shadow:it.tr==0?1:0},lt,0)}
 else{const m=EM_[it.m];let el=m.el,iw,ih;if(it.k=='v'){eSync(it,lt,Math.max(0,Math.min(1,a>0?1:0)));el=it.el;iw=el.videoWidth;ih=el.videoHeight}else{iw=el.width;ih=el.height}
  if(iw){if(it.tr==0||it.tr==5){const s=it.fit=='cover'?Math.max(w/iw,h/ih):Math.min(w/iw,h/ih);c.drawImage(el,(w-iw*s)/2,(h-ih*s)/2,iw*s,ih*s)}else{const W=it.s*w,H=W*ih/iw;c.translate(it.x*w,it.y*h);c.rotate(it.r*Math.PI/180);eAn(c,it,lt,w);
   if(it.fr){const shp=()=>{c.beginPath();if(it.fr==2)c.arc(0,0,Math.min(W,H)/2,0,7);else c.roundRect(-W/2,-H/2,W,H,W*.04)};c.save();shp();c.shadowColor='#000a';c.shadowBlur=W*.05;c.fillStyle='#fff';c.fill();c.shadowBlur=0;c.lineWidth=W*.035;c.strokeStyle='#fff';c.stroke();shp();c.clip();c.drawImage(el,-W/2,-H/2,W,H);c.restore()}else c.drawImage(el,-W/2,-H/2,W,H)}}
  if(it.k=='v'&&it.g)it.g.gain.value=it.vol*a}
 c.restore()}
function eDraw(c,t){const w=c.canvas.width,h=c.canvas.height;c.setTransform(1,0,0,1,0,0);c.globalAlpha=1;c.filter='none';c.fillStyle=E.bgc;c.fillRect(0,0,w,h);
 E.items.forEach(i=>{if(i.el&&!i.el.paused&&!(t>=i.st&&t<i.st+eD(i)))i.el.pause()});
 for(const tr of[5,0,1,2,3,4])E.items.forEach(i=>{if(i.tr==tr&&t>=i.st&&t<i.st+eD(i)+.001)eItem(c,i,t,w,h)})}
function eTL(){const pps=E.pps,half=TL.clientWidth/2;TI.style.paddingLeft=TI.style.paddingRight=half+'px';const st=pps<25?10:pps<50?5:pps<110?2:1;
 let h='<div id="tkw" style="width:'+Math.max(1,E.tot)*pps+'px"><div class="rul">';for(let s=0;s<=E.tot+1;s+=st)h+='<b style="left:'+s*pps+'px">'+Math.floor(s/60)+':'+String(Math.round(s%60)).padStart(2,'0')+'</b>';h+='</div>';
 for(const tr of ETR)h+='<div class="trk t'+tr+'">'+E.items.filter(i=>i.tr==tr).map(it=>'<div class="bk b'+it.k+(it.id==E.sel?' sel':'')+'" data-id="'+it.id+'" style="left:'+it.st*pps+'px;width:'+Math.max(10,eD(it)*pps)+'px">'+(it.id==E.sel?'<u data-h="l">‹</u><u data-h="r">›</u>':'')+'<span>'+eLab(it)+'</span></div>').join('')+'</div>';
 TI.innerHTML=h+'</div>'+(E.items.length?'':'<div class="tlh">دوز على + باش تزيد فيديو أو صورة من المعرض</div>');E.ign=performance.now();TL.scrollLeft=E.t*pps}
function ePlace(){eLay();TI.querySelectorAll('.bk').forEach(b=>{const it=eFind(+b.dataset.id);if(!it)return;b.style.left=it.st*E.pps+'px';b.style.width=Math.max(10,eD(it)*E.pps)+'px';b.querySelector('span').textContent=eLab(it)});const k=$('#tkw');if(k)k.style.width=Math.max(1,E.tot)*E.pps+'px'}
const ech=(a,v,l,on)=>'<button class="chip'+(on?' on':'')+'" data-e="'+a+'" data-v="'+v+'">'+l+'</button>';
function ePP(){const it=eFind(E.sel),pp=$('#pp');let h='';
 if(E.pick){pp.innerHTML='<div class="row">'+EEMO.map(e=>'<button class="chip" data-e="aem" data-v="'+e+'" style="font-size:22px">'+e+'</button>').join('')+'</div>';return}
 if(!it){h='<div class="row">'+ech('res',720,'HD 720',E.res==720)+ech('res',1080,'Full HD 1080',E.res==1080)+ech('fps',30,'30 FPS',E.fps==30)+ech('fps',60,'60 FPS',E.fps==60)+'</div><div class="row"><span class="hint">لون الخلفية:</span>'+['#000000','#ffffff','#1a1a2e','#0b6e4f','#7a1f1f','#2b3a67'].map(c=>'<button class="cs'+(E.bgc==c?' on':'')+'" style="background:'+c+'" data-e="bgc" data-v="'+c+'"></button>').join('')+'</div><p class="hint">اختار مقطع فالتايملاين باش تعدّلو (قص، سرعة، صوت، فلتر...)</p>';pp.innerHTML=h;return}
 const mu=it.k=='v'||it.k=='a',vis=it.k=='v'||it.k=='i'||it.k=='s';
 h='<div class="row">'+ech('split','','✂️ قسّم')+ech('dup','','⧉ نسخ')+ech('del','','🗑 حذف')+(it.tr==0?ech('mvl','','⬅️')+ech('mvr','','➡️'):'')+'</div>';
 if(mu)h+='<div class="row"><span class="hint">السرعة</span>'+[.25,.5,1,1.5,2,4].map(s=>ech('sp',s,s+'x',it.sp==s)).join('')+'</div>'+sl('ev','🔊 الصوت',Math.round(it.vol*100),0,200);
 h+=sl('efi','ظهور تدريجي',Math.round(it.fi*10),0,30)+sl('efo','اختفاء تدريجي',Math.round(it.fo*10),0,30);
 if(vis)h+='<div class="row">'+Object.keys(EFN).map(k=>ech('fl',k,EFN[k],it.f==k)).join('')+'</div>'+(it.k!='s'?sl('ebr','☀️ السطوع',Math.round(it.br*100),30,170):'');
 if((it.k=='v'||it.k=='i')&&(it.tr==0||it.tr==5))h+='<div class="row">'+ech('fit','contain','ملاءمة',it.fit=='contain')+ech('fit','cover','ملء الشاشة',it.fit=='cover')+(it.tr==5?ech('fill','','🔁 تغطية كل الفيديو',it.fill):'')+'</div>';
 if(it.tr==1||it.k=='s')h+=sl('es','الحجم',Math.round(it.s*100),5,it.k=='s'?250:200);
 if(it.tr==1)h+=sl('eop','الشفافية',Math.round(it.op*100),5,100)+sl('er','الدوران',it.r,-180,180);
 if(it.tr==1&&(it.k=='v'||it.k=='i'))h+='<div class="row"><span class="hint">إطار</span>'+ech('fr',0,'بلا',!it.fr)+ech('fr',1,'▢ إطار',it.fr==1)+ech('fr',2,'⚪ دائري',it.fr==2)+'</div>';
 if(it.tr==1||it.tr==2||it.tr==3)h+='<div class="row"><span class="hint">حركة الدخول</span>'+EAN.map(a=>ech('an',a[0],a[1],(it.an||'none')==a[0])).join('')+'</div>';
 if(it.k=='s'){h+='<div class="row">'+P.map((p,i)=>ech('pose',i,p.e,it.p==i)).join('')+'</div>';
  if(it.tr==0)h+='<div class="row">'+BGS.map(b=>ech('sbg',b[0],b[1],it.bg==b[0])).join('')+'</div>';
  h+='<div class="row">'+ech('strk','',it.tr==0?'🧩 حوّلو لطبقة فوق الفيديو':'🎞️ رجّعو مقطع رئيسي')+'</div><input id="etx" class="ti" placeholder="فقاعة كلام" value="'+esc(it.txt)+'">'}
 if(it.k=='t'){h+='<input id="etx" class="ti" value="'+esc(it.txt)+'">'+sl('esz','حجم الخط',Math.round(it.sz*100),2,30)+sl('er','الدوران',it.r||0,-180,180)+'<div class="row">'+['#ffffff','#ffd23f','#ff4d8d','#4dd0ff','#111111'].map(c=>'<button class="cs'+(it.col==c?' on':'')+'" style="background:'+c+'" data-e="col" data-v="'+c+'"></button>').join('')+ech('box','','▭ خلفية',it.box)+'</div>'}
 if(it.k=='e')h+=sl('esz','الحجم',Math.round(it.sz*100),4,60)+sl('er','الدوران',it.r||0,-180,180);
 pp.innerHTML=h}
function eTime(){$('#etm').textContent=eT(E.t)+' / '+eT(E.tot)}
function eRender(){eLay();eTL();ePP();eTime()}
function eAct(a,v){const it=eFind(E.sel);
 if(a=='res'){E.res=+v;eSize();ePP();return}if(a=='fps'){E.fps=+v;ePP();return}if(a=='bgc'){E.bgc=v;ePP();return}
 if(a=='aem'){eAdd({k:'e',tr:2,d:3,e:v,sz:.2,x:.5,y:.4,r:0,name:v});return}
 if(!it)return;
 if(a=='del'){eSnap();if(it.el)it.el.pause();E.items.splice(E.items.indexOf(it),1);E.sel=0;eRender();return}
 if(a=='dup'){eSnap();const c={...it,id:E.id++,el:0,g:0};if(it.tr)c.st=it.st+eD(it);E.items.splice(E.items.indexOf(it)+1,0,c);E.sel=c.id;eRender();return}
 if(a=='split'){const ofs=E.t-it.st;if(ofs<=.1||ofs>=eD(it)-.1)return toast('حط المؤشر وسط المقطع');eSnap();const c={...it,id:E.id++,el:0,g:0};
  if(it.k=='t'||it.k=='e'){c.d=it.d-ofs;it.d=ofs;c.st=E.t}else{const q=ofs*it.sp;c.in=it.in+q;it.out=it.in+q;c.st=E.t}E.items.splice(E.items.indexOf(it)+1,0,c);E.sel=c.id;eRender();return}
 if(a=='mvl'||a=='mvr'){const m=E.items.filter(i=>i.tr==0),k=m.indexOf(it),j=k+(a=='mvl'?-1:1);if(j<0||j>=m.length)return;eSnap();const x=E.items.indexOf(it),y=E.items.indexOf(m[j]);[E.items[x],E.items[y]]=[E.items[y],E.items[x]];eRender();return}
 eSnap();
 if(a=='fill')it.fill^=1;if(a=='fr')it.fr=+v;if(a=='an')it.an=v;if(a=='sp')it.sp=+v;if(a=='fl')it.f=v;if(a=='fit')it.fit=v;if(a=='pose'){it.p=+v;it.name='ستيكمان '+P[+v].e}if(a=='sbg')it.bg=v;if(a=='col')it.col=v;if(a=='box')it.box^=1;
 if(a=='strk'){if(it.tr==0){it.tr=1;it.st=E.t;it.s=1}else it.tr=0}
 eRender()}
$('#pp').onclick=e=>{const b=e.target.closest('[data-e]');if(b)eAct(b.dataset.e,b.dataset.v)};
$('#pp').addEventListener('pointerdown',e=>{if(e.target.type=='range'||e.target.id=='etx')eSnap()});
$('#pp').oninput=e=>{const it=eFind(E.sel);if(!it)return;const id=e.target.id,v=+e.target.value,m={ev:()=>it.vol=v/100,efi:()=>it.fi=v/10,efo:()=>it.fo=v/10,ebr:()=>it.br=v/100,es:()=>it.s=v/100,eop:()=>it.op=v/100,er:()=>it.r=v,esz:()=>it.sz=v/100};
 if(id=='etx')it.txt=e.target.value;else if(m[id])m[id]();ePlace();eTime()};
let eDg=null;
TI.onpointerdown=e=>{const bk=e.target.closest('.bk');if(!bk)return;const it=eFind(+bk.dataset.id);if(E.sel!=it.id){E.sel=it.id;E.pick=0;ePP();TI.querySelectorAll('.bk').forEach(b=>{b.classList.toggle('sel',b==bk)});eTL();return}
 const hd=e.target.closest('[data-h]');if(!hd&&it.tr==0)return;eSnap();eDg={it,h:hd?hd.dataset.h:'m',x:e.clientX,st:it.st,in:it.in,out:it.out,d:it.d};TI.setPointerCapture(e.pointerId);e.preventDefault()};
TI.onpointermove=e=>{if(!eDg)return;const g=eDg,it=g.it,dt=(e.clientX-g.x)/E.pps,tx=it.k=='t'||it.k=='e',lim=it.k=='v'||it.k=='a'?EM_[it.m].dur:1e9;
 if(g.h=='m')it.st=Math.max(0,g.st+dt);
 else if(tx){if(g.h=='l'){const nd=Math.max(.3,g.d-dt);it.d=nd;it.st=g.st+(g.d-nd)}else it.d=Math.max(.3,g.d+dt)}
 else if(g.h=='l'){const ni=Math.max(0,Math.min(g.out-.2,g.in+dt*it.sp));it.in=ni;if(it.tr)it.st=g.st+(ni-g.in)/it.sp}
 else it.out=Math.max(g.in+.2,Math.min(lim,g.out+dt*it.sp));
 ePlace();eTime()};
TI.onpointerup=TI.onpointercancel=()=>{if(eDg){eDg=null;eRender()}};
TI.onclick=e=>{if(!e.target.closest('.bk')&&E.sel){E.sel=0;E.pick=0;eRender()}};
TL.onscroll=()=>{if(E.play||eDg||performance.now()-E.ign<120)return;E.t=Math.max(0,Math.min(E.tot,TL.scrollLeft/E.pps));eTime()};
TL.addEventListener('touchstart',()=>{if(E.play&&!E.exp)eStop()},{passive:true});
function ePlay(){if(!E.tot)return toast('زيد مقطع الأول');if(E.t>=E.tot-.05)E.t=0;A();E.play=1;$('#epl').textContent='⏸'}
function eStop(){E.play=0;$('#epl').textContent='▶';E.items.forEach(i=>i.el&&i.el.pause())}
function eloop(ts){if(!E.open)return;const dt=Math.min(.1,(ts-E.l)/1000||0);E.l=ts;
 if(E.play){E.t+=dt;if(E.t>=E.tot){E.t=E.tot;eStop();if(E.exp)eExpEnd()}E.ign=performance.now();TL.scrollLeft=E.t*E.pps}
 eDraw(ex,E.t);eTime();requestAnimationFrame(eloop)}
function eSize(){const[a,b]=EASP[E.asp],r=E.res;ec.width=a>=b?Math.round(r*a/b):r;ec.height=a>=b?r:Math.round(r*b/a)}
async function eExport(){if(E.exp){eStop();eExpEnd();return}if(!E.tot)return toast('زيد مقطع الأول');if(!window.MediaRecorder)return toast('المتصفح ما كيدعمش التصدير');eStop();A();
 const st=ec.captureStream(E.fps);dest.stream.getAudioTracks().forEach(t=>st.addTrack(t));
 const mt=['video/mp4;codecs=avc1','video/webm;codecs=vp9','video/webm'].find(m=>MediaRecorder.isTypeSupported(m))||'',ch=[];
 const mr=new MediaRecorder(st,mt?{mimeType:mt,videoBitsPerSecond:E.res>720?12e6:6e6}:{});mr.ondataavailable=e=>e.data.size&&ch.push(e.data);
 mr.onstop=()=>{E.exp=0;$('#eexp').textContent='⬆ تصدير';const ty=mr.mimeType||'video/webm';save(new Blob(ch,{type:ty}),'ares-stick.'+(ty.includes('mp4')?'mp4':'webm'))};
 E.mr=mr;E.t=0;E.exp=1;mr.start(500);ePlay();$('#eexp').textContent='■ وقّف'}
function eExpEnd(){if(E.mr&&E.mr.state=='recording')setTimeout(()=>E.mr.stop(),300)}
const ep=new Map();let epd=0;
ec.onpointerdown=e=>{ec.setPointerCapture(e.pointerId);ep.set(e.pointerId,[e.clientX,e.clientY]);epd=0;if(E.sel)eSnap()};
ec.onpointermove=e=>{const it=eFind(E.sel);if(!it||!ep.has(e.pointerId))return;const o=ep.get(e.pointerId);ep.set(e.pointerId,[e.clientX,e.clientY]);const r=ec.getBoundingClientRect();
 if(ep.size==2){const a=[...ep.values()],d=Math.hypot(a[0][0]-a[1][0],a[0][1]-a[1][1]);if(epd){const k=d/epd;if(it.k=='t'||it.k=='e')it.sz=Math.max(.02,Math.min(.6,it.sz*k));else if(it.tr==1||it.k=='s')it.s=Math.max(.05,Math.min(3,it.s*k))}epd=d;return}
 if((it.tr==0||it.tr==5)&&it.k!='s'||it.k=='a')return;it.x+=(e.clientX-o[0])/r.width;it.y+=(e.clientY-o[1])/r.height};
ec.onpointerup=ec.onpointercancel=e=>{ep.delete(e.pointerId);epd=0};
const ETB='bgd','🖼️','خلفية'],['vid','🎞️','فيديو/صورة'],['stk','🧍','ستيكمان'],['txt','🔤','نص'],['emo','😀','ستيكر'],['ovl','🧩','طبقة'],['cmp','⚖️','مقارنة'],['aud','🎵','صوت';
$('#etb').innerHTML=ETB.map(b=>'<button data-t="'+b[0]+'"><span>'+b[1]+'</span>'+b[2]+'</button>').join('');
function eTool(t){$('#addm').hidden=true;
 if(t=='vid')$('#efv').click();if(t=='ovl')$('#efo').click();if(t=='aud')$('#efa').click();if(t=='bgd')$('#efb').click();if(t=='cmp')$('#efc').click();
 if(t=='stk')eAdd({k:'s',tr:0,p:pid,out:3,name:'ستيكمان '+P[pid].e,bg:(O.bg=='img'||O.bg=='vid')?'white':O.bg,s:1,x:0,y:0});
 if(t=='txt')eAdd({k:'t',tr:3,d:3,txt:'نص جديد',sz:.07,col:'#ffffff',box:0,x:.5,y:.2,r:0,an:'pop'});
 if(t=='emo'){E.pick=!E.pick;ePP()}}
$('#etb').onclick=e=>{const b=e.target.closest('[data-t]');if(b)eTool(b.dataset.t)};
$('#addm').onclick=e=>{const b=e.target.closest('[data-t]');if(b)eTool(b.dataset.t)};
$('#efv').onchange=e=>{eFiles([...e.target.files],'m');e.target.value=''};
$('#efo').onchange=e=>{eFiles([...e.target.files],'o');e.target.value=''};
$('#efa').onchange=e=>{eFiles([...e.target.files],'a');e.target.value=''};
$('#efab').onclick=()=>{$('#addm').hidden=!$('#addm').hidden};
$('#efb').onchange=e=>{eFiles([...e.target.files],'b');e.target.value=''};
$('#efc').onchange=e=>{eCompare([...e.target.files]);e.target.value=''};
$('#eun').onclick=eUndo;$('#ere').onclick=eRedo;$('#epl').onclick=()=>E.play?eStop():ePlay();
$('#ep0').onclick=()=>{E.t=0;TL.scrollLeft=0};
$('#ezi').onclick=()=>{E.pps=Math.min(300,E.pps*1.4);eTL()};$('#ezo').onclick=()=>{E.pps=Math.max(12,E.pps/1.4);eTL()};
$('#eset').onclick=()=>{E.sel=0;E.pick=0;eRender()};
$('#easp').onchange=e=>{E.asp=e.target.value;eSize()};
$('#eexp').onclick=eExport;
$('#eback').onclick=()=>{eStop();E.open=0;$('#edit').hidden=true};
$('#edb').onclick=()=>{$('#edit').hidden=false;E.open=1;eSize();eRender();requestAnimationFrame(eloop)};

</script>
</body>
</html>
