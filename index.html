<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>Video Editor</title>
<style>
:root{--bg:#121214;--panel:#1c1c1f;--line:#2e2e33;--text:#f3f3f3;--mute:#8d8d95;--accent:#ff6a13}
*{box-sizing:border-box}
body{margin:0;background:var(--bg);color:var(--text);font-family:system-ui,Segoe UI,Roboto,sans-serif}
.app{max-width:520px;margin:0 auto;min-height:100vh;display:flex;flex-direction:column}
.stage{position:relative;background:#000;aspect-ratio:16/10;overflow:hidden;display:flex;align-items:center;justify-content:center}
.stage video,.stage img{max-width:100%;max-height:100%;display:none}
.ov{position:absolute;left:50%;top:50%;transform:translate(-50%,-50%);cursor:grab;user-select:none;touch-action:none;text-shadow:0 2px 6px #000a;font-weight:700;font-size:28px;white-space:nowrap}
.empty{color:var(--mute);text-align:center;padding:20px}
.ctrl{display:flex;align-items:center;gap:14px;padding:10px 14px;background:var(--panel)}
.ctrl .sp{flex:1}
button{font:inherit;color:var(--text);background:none;border:0;cursor:pointer;padding:8px 10px;border-radius:8px}
button:hover{background:#ffffff14}
button:focus-visible,input:focus-visible{outline:2px solid var(--accent);outline-offset:2px}
.time{color:var(--mute);font-variant-numeric:tabular-nums;font-size:14px}
.tools{display:flex;overflow-x:auto;background:var(--panel);border-top:1px solid var(--line)}
.tools button{flex:0 0 auto;min-width:72px;display:flex;flex-direction:column;align-items:center;gap:2px;font-size:12px;color:var(--mute);border-radius:0}
.tools button span{font-size:20px;color:var(--text)}
.tools button.on{color:var(--accent);box-shadow:inset 0 -3px var(--accent)}
.panel{background:var(--panel);padding:12px 14px;min-height:92px;border-top:1px solid var(--line)}
.row{display:flex;gap:8px;flex-wrap:wrap;align-items:center}
.chip{border:1px solid var(--line);padding:7px 12px;border-radius:20px;font-size:14px}
.chip.on{background:var(--accent);border-color:var(--accent);color:#111}
.range{display:flex;align-items:center;gap:10px;margin:6px 0;font-size:14px}
.range input{flex:1;accent-color:var(--accent)}
.range b{width:46px;text-align:right;color:var(--accent);font-variant-numeric:tabular-nums}
.tlwrap{position:relative;overflow-x:auto;background:var(--bg);padding:14px 50% 22px 14px;flex:1}
.tl{position:relative;display:flex;height:58px;width:max-content}
.clip{position:relative;height:58px;border:2px solid transparent;border-radius:6px;overflow:hidden;background:#333 center/cover;flex:0 0 auto;margin-right:2px}
.clip.sel{border-color:var(--accent)}
.clip small{position:absolute;right:4px;bottom:2px;font-size:11px;background:#000a;padding:0 4px;border-radius:4px}
.ph{position:absolute;top:-8px;bottom:-8px;width:2px;background:var(--accent);pointer-events:none}
.add{position:absolute;right:16px;bottom:16px;width:54px;height:54px;border-radius:50%;background:var(--accent);color:#fff;font-size:30px;display:grid;place-items:center;box-shadow:0 6px 18px #0008}
.add:hover{background:var(--accent)}
.bar{display:flex;justify-content:space-between;padding:0 14px 8px;color:var(--mute);font-size:13px}
</style>
</head>
<body>
<div class="app">
  <div class="stage" id="stage">
    <video id="vid" playsinline></video><img id="img" alt="">
    <div class="empty" id="empty">Tap + to add videos or photos</div>
  </div>

  <div class="ctrl">
    <button id="undo" title="Undo">↶</button><button id="redo" title="Redo">↷</button>
    <span class="sp"></span>
    <button id="prev" title="Start">⏮</button>
    <button id="play" title="Play">▶</button>
    <span class="sp"></span>
    <span class="time" id="time">0:00.0 / 0:00.0</span>
  </div>

  <div class="tools" id="tools">
    <button data-t="trim"><span>✂</span>Trim</button>
    <button data-t="cut"><span>⌧</span>Cut</button>
    <button data-t="split"><span>⫽</span>Split</button>
    <button data-t="music"><span>♪</span>Music</button>
    <button data-t="filter"><span>◐</span>Filter</button>
    <button data-t="effect"><span>✦</span>Effect</button>
    <button data-t="text"><span>T</span>Text</button>
    <button data-t="sticker"><span>☺</span>Sticker</button>
    <button data-t="delete"><span>🗑</span>Delete</button>
  </div>
  <div class="panel" id="panel"></div>

  <div class="bar"><span id="selinfo"></span><span id="total">Total 0:00.0</span></div>
  <div class="tlwrap" id="tlwrap"><div class="tl" id="tl"><div class="ph" id="ph"></div></div></div>
  <button class="add" id="add" title="Add video / photo">+</button>
  <input type="file" id="file" accept="video/*,image/*" multiple hidden>
  <input type="file" id="mfile" accept="audio/*" hidden>
  <audio id="aud"></audio>
</div>

<script>
const $=s=>document.querySelector(s), PX=60, IMG_DUR=3;
const vid=$('#vid'), img=$('#img'), aud=$('#aud');
let clips=[], sel=-1, t=0, playing=false, tool='trim', music=null, last=0, curId=null;
let undoS=[], redoS=[];

/* ---------- helpers ---------- */
const len=c=>c.out-c.in;
const total=()=>clips.reduce((a,c)=>a+len(c),0);
const fmt=s=>{s=Math.max(0,s);return Math.floor(s/60)+':'+(s%60).toFixed(1).padStart(4,'0')};
const uid=()=>Math.random().toString(36).slice(2,9);
const FILTERS={None:'',Warm:'sepia(.4) saturate(1.3)',Cool:'hue-rotate(180deg) saturate(1.1)',Vivid:'saturate(1.8) contrast(1.1)','B&W':'grayscale(1)',Vintage:'sepia(.7) contrast(.9) brightness(1.1)',Fade:'contrast(.8) brightness(1.15)'};
const EFFECTS={None:'',Mirror:'scaleX(-1)',Zoom:'scale(1.25)',Flip:'scaleY(-1)',Blur:'blur'};
const STICKERS=['😀','😍','🔥','⭐','❤️','🎉','👍','🏀','🌴','🎵'];

function snap(){undoS.push(JSON.stringify(clips));if(undoS.length>50)undoS.shift();redoS=[]}
function restore(s){clips=JSON.parse(s);sel=Math.min(sel,clips.length-1);curId=null;t=Math.min(t,total());build();show()}
$('#undo').onclick=()=>{if(!undoS.length)return;redoS.push(JSON.stringify(clips));restore(undoS.pop())};
$('#redo').onclick=()=>{if(!redoS.length)return;undoS.push(JSON.stringify(clips));restore(redoS.pop())};

/* ---------- add media ---------- */
$('#add').onclick=()=>$('#file').click();
$('#file').onchange=async e=>{
  snap();
  for(const f of e.target.files){
    const url=URL.createObjectURL(f);
    if(f.type.startsWith('image/')){
      clips.push({id:uid(),type:'image',url,full:IMG_DUR,in:0,out:IMG_DUR,filter:'',effect:'',ov:[]});
    }else{
      const d=await new Promise(r=>{const v=document.createElement('video');v.preload='metadata';v.onloadedmetadata=()=>r(v.duration||1);v.src=url});
      clips.push({id:uid(),type:'video',url,full:d,in:0,out:d,filter:'',effect:'',ov:[]});
    }
  }
  e.target.value='';sel=clips.length-1;build();show();
};

/* ---------- timeline ---------- */
function build(){
  const tl=$('#tl');tl.querySelectorAll('.clip').forEach(n=>n.remove());
  clips.forEach((c,i)=>{
    const d=document.createElement('div');d.className='clip'+(i===sel?' sel':'');
    d.style.width=Math.max(len(c)*PX,24)+'px';
    if(c.type==='image')d.style.backgroundImage=`url(${c.url})`;
    d.innerHTML=`<small>${len(c).toFixed(1)}s</small>`;
    if(c.type==='video'){const v=document.createElement('video');v.src=c.url+'#t='+c.in;v.muted=true;v.style.cssText='width:100%;height:100%;object-fit:cover;pointer-events:none';d.prepend(v)}
    d.onclick=ev=>{sel=i;const r=d.getBoundingClientRect();const off=Math.min(len(c),Math.max(0,(ev.clientX-r.left)/PX));t=starts()[i]+off;build();show()};
    tl.insertBefore(d,$('#ph'));
  });
  $('#total').textContent='Total '+fmt(total());
  renderPanel();
}
const starts=()=>{let a=0;return clips.map(c=>{const s=a;a+=len(c);return s})};
function locate(x){
  let a=0;for(let i=0;i<clips.length;i++){const l=len(clips[i]);if(x<a+l||i===clips.length-1)return{i,local:Math.min(l,Math.max(0,x-a))};a+=l}
  return null;
}

/* ---------- stage rendering ---------- */
function show(){
  const loc=locate(t);
  $('#empty').style.display=clips.length?'none':'block';
  document.querySelectorAll('.ov').forEach(n=>n.remove());
  if(!loc){vid.style.display=img.style.display='none';updateUI();return}
  const c=clips[loc.i];
  if(!playing&&sel!==loc.i){sel=loc.i;document.querySelectorAll('.clip').forEach((n,k)=>n.classList.toggle('sel',k===sel));renderPanel()}
  const el=c.type==='video'?vid:img;
  (c.type==='video'?img:vid).style.display='none';el.style.display='block';
  if(curId!==c.id){curId=c.id;if(c.type==='video')vid.src=c.url;else img.src=c.url}
  if(c.type==='video'){
    const target=c.in+loc.local;
    if(Math.abs(vid.currentTime-target)>.25||!playing)try{vid.currentTime=target}catch(e){}
    playing?vid.play().catch(()=>{}):vid.pause();
  }
  el.style.filter=(c.filter||'')+(c.effect==='Blur'?' blur(4px)':'');
  el.style.transform=c.effect&&c.effect!=='Blur'?EFFECTS[c.effect]:'';
  c.ov.forEach((o,k)=>{
    const n=document.createElement('div');n.className='ov';n.textContent=o.v;
    n.style.left=o.x+'%';n.style.top=o.y+'%';n.style.fontSize=o.sticker?'54px':'28px';
    drag(n,o);$('#stage').appendChild(n);
  });
  updateUI();
}
function drag(n,o){
  n.onpointerdown=e=>{
    n.setPointerCapture(e.pointerId);const r=$('#stage').getBoundingClientRect();
    n.onpointermove=m=>{o.x=Math.min(95,Math.max(5,(m.clientX-r.left)/r.width*100));o.y=Math.min(95,Math.max(5,(m.clientY-r.top)/r.height*100));n.style.left=o.x+'%';n.style.top=o.y+'%'};
    n.onpointerup=()=>{n.onpointermove=null};
  };
}
function updateUI(){
  $('#time').textContent=fmt(t)+' / '+fmt(total());
  $('#ph').style.left=(t*PX+clips.slice(0,Math.max(0,locate(t)?locate(t).i:0)).length*2)+'px';
  $('#selinfo').textContent=sel>=0?`Clip ${sel+1} of ${clips.length}`:'';
  $('#play').textContent=playing?'⏸':'▶';
}

/* ---------- playback ---------- */
function loop(now){
  if(!playing)return;
  t+=(now-last)/1000;last=now;
  if(t>=total()){t=total();pause();show();return}
  show();requestAnimationFrame(loop);
}
function play(){
  if(!clips.length)return;if(t>=total())t=0;
  playing=true;last=performance.now();
  if(music){aud.currentTime=t%(aud.duration||1e9);aud.play().catch(()=>{})}
  requestAnimationFrame(loop);
}
function pause(){playing=false;vid.pause();aud.pause();updateUI()}
$('#play').onclick=()=>playing?pause():play();
$('#prev').onclick=()=>{pause();t=0;show()};
$('#tlwrap').addEventListener('scroll',()=>{});

/* ---------- tools ---------- */
$('#tools').onclick=e=>{
  const b=e.target.closest('button');if(!b)return;
  const k=b.dataset.t;
  if(k==='split')return doSplit();
  if(k==='delete')return doDelete();
  tool=k;renderPanel();
};
function doSplit(){
  const loc=locate(t);if(!loc)return;const c=clips[loc.i];
  if(loc.local<.1||loc.local>len(c)-.1)return alert('Move the playhead inside a clip to split it.');
  snap();const b=JSON.parse(JSON.stringify(c));b.id=uid();
  c.out=c.in+loc.local;b.in=c.out;clips.splice(loc.i+1,0,b);build();show();
}
function doDelete(){if(sel<0)return;snap();clips.splice(sel,1);sel=Math.min(sel,clips.length-1);curId=null;t=Math.min(t,total());build();show()}

function renderPanel(){
  document.querySelectorAll('#tools button').forEach(b=>b.classList.toggle('on',b.dataset.t===tool));
  const p=$('#panel'),c=clips[sel];
  if(!c){p.innerHTML='<span class="time">Add a clip to start editing.</span>';return}
  if(tool==='trim'||tool==='cut'){
    const cut=tool==='cut',max=c.full;
    p.innerHTML=`<div class="time">${cut?'Choose the part to remove':'Choose the part to keep'}</div>
    <div class="range">Start<input type="range" id="ra" min="0" max="${max}" step="0.1" value="${c.in}"><b id="va">${fmt(c.in)}</b></div>
    <div class="range">End<input type="range" id="rb" min="0" max="${max}" step="0.1" value="${c.out}"><b id="vb">${fmt(c.out)}</b></div>
    <button class="chip on" id="apply">${cut?'Cut out':'Apply trim'}</button>`;
    const ra=$('#ra'),rb=$('#rb');
    ra.oninput=()=>{if(+ra.value>=+rb.value-.1)ra.value=+rb.value-.1;$('#va').textContent=fmt(+ra.value)};
    rb.oninput=()=>{if(+rb.value<=+ra.value+.1)rb.value=+ra.value+.1;$('#vb').textContent=fmt(+rb.value)};
    $('#apply').onclick=()=>{
      const a=+ra.value,b=+rb.value;snap();
      if(!cut){c.in=a;c.out=b}
      else{
        const L={...JSON.parse(JSON.stringify(c)),id:uid(),in:c.in,out:a},R={...JSON.parse(JSON.stringify(c)),id:uid(),in:b,out:c.out};
        const parts=[L,R].filter(x=>x.out-x.in>.05);clips.splice(sel,1,...parts);sel=Math.min(sel,clips.length-1);
      }
      curId=null;t=Math.min(t,total());build();show();
    };
  }
  else if(tool==='filter'||tool==='effect'){
    const f=tool==='filter',list=f?FILTERS:EFFECTS,cur=f?c.filter:c.effect;
    p.innerHTML='<div class="row">'+Object.keys(list).map(n=>`<button class="chip ${(f?list[n]:(n==='None'?'':n))===cur?'on':''}" data-n="${n}">${n}</button>`).join('')+'</div>';
    p.onclick=e=>{const b=e.target.closest('[data-n]');if(!b)return;snap();const n=b.dataset.n;
      if(f)c.filter=list[n];else c.effect=n==='None'?'':n;curId=null;build();show()};
  }
  else if(tool==='text'){
    p.innerHTML='<div class="row"><input id="tx" placeholder="Type your text" style="flex:1;padding:9px;border-radius:8px;border:1px solid var(--line);background:var(--bg);color:var(--text)"><button class="chip on" id="addtx">Add text</button></div><div class="time" style="margin-top:8px">Drag the text on the video to move it.</div>';
    p.onclick=null;
    $('#addtx').onclick=()=>{const v=$('#tx').value.trim();if(!v)return;snap();c.ov.push({v,x:50,y:50});$('#tx').value='';show()};
  }
  else if(tool==='sticker'){
    p.innerHTML='<div class="row">'+STICKERS.map(s=>`<button class="chip" style="font-size:22px" data-s="${s}">${s}</button>`).join('')+'</div>';
    p.onclick=e=>{const b=e.target.closest('[data-s]');if(!b)return;snap();c.ov.push({v:b.dataset.s,x:50,y:50,sticker:1});show()};
  }
  else if(tool==='music'){
    p.innerHTML=`<div class="row"><button class="chip on" id="pick">♪ ${music?'Change music':'Add music'}</button>${music?`<span class="time">${music.name}</span><button class="chip" id="rm">Remove</button>`:''}</div>
    ${music?'<div class="range">Volume<input type="range" id="vol" min="0" max="1" step="0.05" value="'+aud.volume+'"></div>':''}`;
    p.onclick=null;
    $('#pick').onclick=()=>$('#mfile').click();
    if(music){$('#rm').onclick=()=>{music=null;aud.removeAttribute('src');renderPanel()};$('#vol').oninput=e=>aud.volume=+e.target.value}
  }
  if(tool!=='filter'&&tool!=='effect'&&tool!=='sticker'&&tool!=='text'&&tool!=='music')p.onclick=null;
}
$('#mfile').onchange=e=>{const f=e.target.files[0];if(!f)return;aud.src=URL.createObjectURL(f);aud.loop=true;music={name:f.name};e.target.value='';renderPanel()};

/* Keyboard: space = play, S = split, Delete = remove clip */
addEventListener('keydown',e=>{
  if(/INPUT|TEXTAREA/.test(e.target.tagName))return;
  if(e.code==='Space'){e.preventDefault();$('#play').click()}
  if(e.key==='s')doSplit();
  if(e.key==='Delete')doDelete();
});
build();
</script>
</body>
</html>
