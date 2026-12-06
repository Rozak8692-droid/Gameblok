<!DOCTYPE html>
<html lang="id">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no">
<title>BLOK V3 - Kota Online 5 Orang</title>
<style>
*{margin:0;padding:0;box-sizing:border-box;-webkit-tap-highlight-color:transparent}
body{overflow:hidden;background:#87CEEB;font-family:Arial,sans-serif;touch-action:none}
#game{position:fixed;inset:0}
#hud{position:fixed;top:10px;left:10px;z-index:10;background:rgba(0,0,0,.75);color:#fff;padding:8px 12px;border-radius:12px;font-size:12px;line-height:1.6}
#hud b{color:#FFE600}
#cross{position:fixed;left:50%;top:45%;transform:translate(-50%,-50%);z-index:5;color:#fff;font-size:22px;text-shadow:0 0 6px #000;pointer-events:none}
#controls{position:fixed;bottom:10px;left:0;right:0;z-index:10;display:flex;justify-content:space-between;padding:0 8px;align-items:flex-end}
#dpad{display:grid;grid-template-columns:52px 52px 52px;grid-template-rows:52px 52px 52px;gap:5px}
#actions{display:flex;flex-direction:column;gap:6px;align-items:flex-end}
.btn{width:52px;height:52px;border-radius:50%;border:2px solid #fff;background:rgba(0,0,0,.6);color:#fff;font-size:20px;display:flex;align-items:center;justify-content:center}
.btn:active{background:#FFE600;color:#000}
.btn.big{width:64px;height:54px;font-size:11px;font-weight:bold;text-align:center;line-height:1.1;border-radius:14px}
.btn.on{background:#FFE600;color:#000}
#topBtns{position:fixed;top:10px;right:8px;z-index:10;display:flex;flex-wrap:wrap;gap:5px;justify-content:flex-end;max-width:210px}
.mini{padding:7px 9px;border-radius:20px;border:2px solid #fff;background:rgba(0,0,0,.65);color:#fff;font-size:11px;font-weight:bold}
.mini.on{background:#00FF88;color:#000}
#info{position:fixed;bottom:190px;left:50%;transform:translateX(-50%);z-index:10;background:rgba(0,0,0,.7);color:#fff;padding:6px 12px;border-radius:20px;font-size:11px;white-space:nowrap}
#toast{position:fixed;top:40%;left:50%;transform:translate(-50%,-50%);z-index:20;background:#000;color:#fff;padding:12px 18px;border-radius:12px;font-weight:bold;display:none;text-align:center}
#roomBox{position:fixed;top:50%;left:50%;transform:translate(-50%,-50%);z-index:30;background:#fff;color:#000;padding:16px;border-radius:16px;width:300px;display:none;text-align:center}
#roomBox input{width:100%;padding:10px;margin:8px 0;border-radius:10px;border:1px solid #ccc;font-size:16px;text-align:center}
#roomBox button{width:100%;padding:10px;margin:4px 0;border:none;border-radius:10px;background:#000;color:#fff;font-weight:bold}
</style>
</head>
<body>
<div id="game"></div>
<div id="hud">🧱 <b>KOTA BLOK V3</b><br>Pemain: <span id="cPemain">1/5</span> | Blok: <span id="cBlok">0</span><br>Bawa: <span id="cBawa">-</span> | Pos: <span id="cPos">0,0</span><br>Room: <span id="cRoom">OFFLINE</span></div>
<div id="topBtns">
<button class="mini" id="btnRoom">👥 MABAR</button>
<button class="mini" id="btnSimpan">💾 SIMPAN</button>
<button class="mini" id="btnWarna">🎨 WARNA</button>
<button class="mini" id="btnSuara">🔊 SUARA: ON</button>
</div>
<div id="cross">+</div>
<div id="info">Geser layar = putar kamera 3D • Deketin blok -> ANGKAT -> LETAK</div>
<div id="toast"></div>
<div id="roomBox">
<h3>👥 Mabar Max 5 Orang</h3>
<p style="font-size:12px">Buat room, copy link, kirim ke temen</p>
<input id="inpRoom" placeholder="Kode room, misal: BOS123">
<button id="btnBuatRoom">BUAT ROOM BARU</button>
<button id="btnJoinRoom" style="background:#FFE600;color:#000">GABUNG ROOM</button>
<button id="btnCopyLink" style="background:#00AA55">📋 COPY LINK MABAR</button>
<button id="btnTutupRoom" style="background:#ccc;color:#000">Tutup</button>
<p id="roomInfo" style="font-size:11px;margin-top:8px"></p>
</div>
<div id="controls">
<div id="dpad">
<div></div><div class="btn" data-k="up">⬆️</div><div></div>
<div class="btn" data-k="left">⬅️</div><div class="btn" data-k="down">⬇️</div><div class="btn" data-k="right">➡️</div>
<div></div><div class="btn" data-k="jump">🦘</div><div></div>
</div>
<div id="actions">
<button class="btn big" id="btnAngkat">✋<br>ANGKAT</button>
<button class="btn big" id="btnLetak">🧱<br>LETAK</button>
<button class="btn big" id="btnLari">🏃<br>LARI</button>
<button class="btn big" id="btnLompat">⬆️<br>LOMPAT</button>
</div>
</div>

<script src="https://unpkg.com/peerjs@1.5.4/dist/peerjs.min.js"></script>
<script type="importmap">{"imports":{"three":"https://unpkg.com/three@0.160.0/build/three.module.js"}}</script>
<script type="module">
import * as THREE from 'three';
// ===== SUARA =====
let audioCtx=null, suaraOn=true, lastStep=0;
function initAudio(){ if(!audioCtx) audioCtx=new (window.AudioContext||window.webkitAudioContext)(); if(audioCtx.state=='suspended') audioCtx.resume(); }
document.addEventListener('touchstart',initAudio,{once:true}); document.addEventListener('click',initAudio,{once:true});
function beep(freq,dur,type='square',vol=0.15){ if(!suaraOn||!audioCtx) return; let o=audioCtx.createOscillator(), g=audioCtx.createGain(); o.type=type; o.frequency.value=freq; g.gain.setValueAtTime(vol,audioCtx.currentTime); g.gain.exponentialRampToValueAtTime(0.01,audioCtx.currentTime+dur); o.connect(g); g.connect(audioCtx.destination); o.start(); o.stop(audioCtx.currentTime+dur); }
function sLangkah(){ beep(180,0.08,'square',0.08); }
function sLetak(){ beep(120,0.15,'square',0.2); setTimeout(()=>beep(80,0.2,'sine',0.2),30); }
function sAngkat(){ beep(400,0.1,'sine',0.15); setTimeout(()=>beep(600,0.12,'sine',0.15),80); }
function sLompat(){ beep(300,0.12,'sine',0.12); }
document.getElementById('btnSuara').onclick=e=>{ suaraOn=!suaraOn; e.target.textContent=suaraOn?'🔊 SUARA: ON':'🔇 SUARA: OFF'; initAudio(); };

// ===== 3D =====
let scene=new THREE.Scene(); scene.background=new THREE.Color(0x87ceeb); scene.fog=new THREE.Fog(0x87ceeb,45,120);
let cam=new THREE.PerspectiveCamera(70,innerWidth/innerHeight,0.1,500);
let rend=new THREE.WebGLRenderer({antialias:true}); rend.setSize(innerWidth,innerHeight); rend.shadowMap.enabled=true; document.getElementById('game').appendChild(rend.domElement);
scene.add(new THREE.AmbientLight(0xffffff,0.9));
let sun=new THREE.DirectionalLight(0xffffff,1.3); sun.position.set(25,35,15); sun.castShadow=true; sun.shadow.camera.left=-50; sun.shadow.camera.right=50; sun.shadow.camera.top=50; sun.shadow.camera.bottom=-50; scene.add(sun);
for(let i=0;i<6;i++){ let c=new THREE.Mesh(new THREE.BoxGeometry(7,1,3),new THREE.MeshLambertMaterial({color:0xffffff})); c.position.set(-30+i*12,20,-25); scene.add(c); }

// KARAKTER
let player=new THREE.Group(); scene.add(player);
let matPutih=new THREE.MeshLambertMaterial({color:0xffffff}); let matHitam=new THREE.MeshLambertMaterial({color:0x111111});
function box(parent,w,h,d,mat,x,y,z){let m=new THREE.Mesh(new THREE.BoxGeometry(w,h,d),mat); m.position.set(x,y,z); m.castShadow=true; m.receiveShadow=true; parent.add(m); return m;}
let kakiKiri=box(player,0.38,0.7,0.38,matHitam,-0.28,0.35,0); let kakiKanan=box(player,0.38,0.7,0.38,matHitam,0.28,0.35,0);
box(player,1,1,0.6,matPutih,0,1.2,0); box(player,0.32,0.9,0.32,matHitam,-0.68,1.2,0); box(player,0.32,0.9,0.32,matHitam,0.68,1.2,0);
box(player,0.9,0.8,0.9,matPutih,0,2.1,0); box(player,0.15,0.2,0.05,matHitam,-0.2,2.15,0.46); box(player,0.15,0.2,0.05,matHitam,0.2,2.15,0.46); box(player,0.4,0.08,0.05,matHitam,0,1.85,0.46);
let topi=new THREE.Mesh(new THREE.CylinderGeometry(0.55,0.6,0.55,16),matHitam); topi.position.set(0,2.78,0); topi.castShadow=true; player.add(topi);
let pinggir=new THREE.Mesh(new THREE.CylinderGeometry(0.9,0.9,0.08,16),matHitam); pinggir.position.set(0,2.52,0); player.add(pinggir);

// KOTA - JALAN, RUMAH, TOKO, LAMPU
let blocks=new Map(); let colors=[0xff3333,0x33ff66,0x3333ff,0xffff33,0xff33ff,0x33ffff,0xffffff,0xff8800];
let curColor=0, carried=null, carriedColor=0xffffff;
function key(x,y,z){return x+','+y+','+z}
function addBlock(x,y,z,color,ground=false,keep=false){ let k=key(x,y,z); if(blocks.has(k)) return null; let m=new THREE.Mesh(new THREE.BoxGeometry(0.98,0.98,0.98),new THREE.MeshLambertMaterial({color})); m.position.set(x+0.5,y+0.5,z+0.5); m.castShadow=true; m.receiveShadow=true; m.userData={x,y,z,ground,keep}; scene.add(m); blocks.set(k,m); return m; }
function bangunKota(){
  // Jalan utama - aspal abu-abu
  for(let x=-20;x<=20;x++){ addBlock(x,-1,0,0x333333,true,true); addBlock(x,-1,1,0x333333,true,true); addBlock(x,-1,-1,0xffffff,true,true); }
  for(let z=-20;z<=20;z++){ addBlock(0,-1,z,0x333333,true,true); addBlock(1,-1,z,0x333333,true,true); }
  // Rumah 1
  for(let x=-8;x<=-4;x++) for(let z=5;z<=9;z++) addBlock(x,0,z,0xFFD700,true,true);
  for(let x=-8;x<=-4;x++) for(let z=5;z<=9;z++) addBlock(x,1,z,0xFFEEEE,true,true);
  addBlock(-6,2,7,0xff3333,true,true); // atap
  // Toko
  for(let x=5;x<=9;x++) for(let z=5;z<=9;z++) addBlock(x,0,z,0x33AAFF,true,true);
  for(let x=5;x<=9;x++) addBlock(x,1,z,0xFFFFFF,true,true);
  addBlock(7,2,7,0x3333ff,true,true);
  // Taman & Lampu
  for(let i=0;i<8;i++){ let lx=-15+i*4; addBlock(lx,0,-4,0x8B4513,true,true); addBlock(lx,1,-4,0x228B22,true,true); }
  // Blok bebas buat diangkat
  addBlock(2,0,3,0xff3333); addBlock(3,0,3,0x3333ff); addBlock(2,0,4,0xffff33); addBlock(4,0,3,0x33ff66);
}
function genGround(cx,cz){
  for(let x=cx-12;x<cx+12;x++) for(let z=cz-12;z<cz+12;z++){
    if(!blocks.has(key(x,-1,z))){
      // kalau di jalur jalan jangan timpa
      if(Math.abs(z)<=1 && Math.abs(x)<=20) continue;
      let c=((x+z)%2==0)?0x5ED85E:0x4AC94A; addBlock(x,-1,z,c,true);
    }
  }
}
bangunKota(); genGround(0,0);

// KONTROL + KAMERA 3D BISA DIPUTAR
let keys={}; let lari=false, velY=0, onGround=true, px=0,pz=0,py=0;
let camAngle=0, camDist=9, camHeight=5.5, dragging=false, lastX=0,lastY=0;
let gameEl=document.getElementById('game');
gameEl.addEventListener('touchstart',e=>{ if(e.touches.length==1){ dragging=true; lastX=e.touches[0].clientX; lastY=e.touches[0].clientY; }},{passive:true});
gameEl.addEventListener('touchmove',e=>{ if(dragging&&e.touches.length==1){ camAngle-=(e.touches[0].clientX-lastX)*0.01; camHeight=Math.max(2,Math.min(12,camHeight-(e.touches[0].clientY-lastY)*0.02)); lastX=e.touches[0].clientX; lastY=e.touches[0].clientY; }},{passive:true});
gameEl.addEventListener('touchend',()=>dragging=false);
gameEl.addEventListener('mousedown',e=>{ dragging=true; lastX=e.clientX; lastY=e.clientY; });
addEventListener('mousemove',e=>{ if(dragging){ camAngle-=(e.clientX-lastX)*0.01; camHeight=Math.max(2,Math.min(12,camHeight-(e.clientY-lastY)*0.02)); lastX=e.clientX; lastY=e.clientY; }});
addEventListener('mouseup',()=>dragging=false);

function bind(el,fn){ el.addEventListener('touchstart',e=>{e.preventDefault(); initAudio(); fn()},{passive:false}); el.addEventListener('mousedown',e=>{e.preventDefault(); fn()}); }
function bindHold(el,on,off){ el.addEventListener('touchstart',e=>{e.preventDefault(); initAudio(); on()},{passive:false}); el.addEventListener('touchend',()=>off&&off()); el.addEventListener('mousedown',e=>{e.preventDefault(); on()}); el.addEventListener('mouseup',()=>off&&off()); el.addEventListener('mouseleave',()=>off&&off()); }
document.querySelectorAll('#dpad .btn').forEach(b=>{ let k=b.dataset.k; bindHold(b,()=>{keys[k]=true; if(k=='jump')doJump();},()=>{keys[k]=false}); });
bind(document.getElementById('btnLompat'),doJump);
let btnLari=document.getElementById('btnLari'); bind(btnLari,()=>{lari=!lari; btnLari.classList.toggle('on',lari)});
function doJump(){ if(onGround){ velY=8.5; onGround=false; sLompat(); } }

function showToast(t){ let el=document.getElementById('toast'); el.textContent=t; el.style.display='block'; setTimeout(()=>el.style.display='none',1800); }
bind(document.getElementById('btnAngkat'),()=>{
  if(carried){ showToast('Udah bawa blok!'); return; }
  let bx=Math.round(px), bz=Math.round(pz), target=null;
  for(let dx=-1;dx<=1;dx++) for(let dz=-1;dz<=1;dz++) for(let dy=0;dy<=2;dy++){ let k=key(bx+dx,dy,bz+dz); if(blocks.has(k)&&!blocks.get(k).userData.ground&&!blocks.get(k).userData.keep){ target=blocks.get(k); break; } if(target) break; }
  if(!target){ showToast('Deketin blok bebas dulu!'); return; }
  carriedColor=target.material.color.getHex(); scene.remove(target); blocks.delete(key(target.userData.x,target.userData.y,target.userData.z));
  carried=new THREE.Mesh(new THREE.BoxGeometry(1,1,1),new THREE.MeshLambertMaterial({color:carriedColor})); carried.castShadow=true; carried.position.set(0,3.4,0); player.add(carried);
  document.getElementById('cBawa').textContent='🧱'; sAngkat(); broadcast({type:'angkat',x:target.userData.x,y:target.userData.y,z:target.userData.z});
});
bind(document.getElementById('btnLetak'),()=>{
  if(!carried){ showToast('Angkat blok dulu!'); return; }
  let dirX=Math.round(Math.sin(player.rotation.y)), dirZ=Math.round(Math.cos(player.rotation.y));
  let tx=Math.round(px)+dirX, tz=Math.round(pz)+dirZ, ty=0; while(blocks.has(key(tx,ty,tz))) ty++;
  addBlock(tx,ty,tz,carriedColor); player.remove(carried); carried=null; document.getElementById('cBawa').textContent='-'; sLetak();
  broadcast({type:'letak',x:tx,y:ty,z:tz,c:carriedColor});
});
document.getElementById('btnWarna').onclick=()=>{curColor=(curColor+1)%colors.length; showToast('Warna: '+curColor)};
document.getElementById('btnSimpan').onclick=()=>{ let data={px,pz,blocks:[...blocks.values()].filter(b=>!b.userData.ground&&!b.userData.keep).map(b=>({x:b.userData.x,y:b.userData.y,z:b.userData.z,c:b.material.color.getHex()}))}; localStorage.setItem('blokV3',JSON.stringify(data)); showToast('💾 Tersimpan!'); };

// ===== MABAR MAX 5 - PeerJS =====
let peer=null, conns=[], myId='p'+Math.floor(Math.random()*99999), roomCode='', isHost=false, otherPlayers={};
function updatePemain(){ document.getElementById('cPemain').textContent=(1+Object.keys(otherPlayers).length)+'/5'; document.getElementById('cRoom').textContent=roomCode||'OFFLINE'; }
function makeOther(id){ if(otherPlayers[id]) return; let g=new THREE.Group(); let b=new THREE.Mesh(new THREE.BoxGeometry(1,2.5,0.6),new THREE.MeshLambertMaterial({color:0xff8800})); b.position.y=1.25; b.castShadow=true; g.add(b); let h=new THREE.Mesh(new THREE.BoxGeometry(0.9,0.8,0.9),new THREE.MeshLambertMaterial({color:0xffffff})); h.position.y=2.9; g.add(h); scene.add(g); otherPlayers[id]=g; updatePemain(); }
function broadcast(msg){ conns.forEach(c=>{ try{ c.send(msg); }catch(e){} }); }
function handleMsg(id,msg){
  if(msg.type=='pos'){ makeOther(id); let g=otherPlayers[id]; g.position.set(msg.x,msg.y,msg.z); g.rotation.y=msg.rot; }
  if(msg.type=='letak'){ addBlock(msg.x,msg.y,msg.z,msg.c); }
  if(msg.type=='angkat'){ let k=key(msg.x,msg.y,msg.z); if(blocks.has(k)){ scene.remove(blocks.get(k)); blocks.delete(k); } }
  if(msg.type=='join'){ if(Object.keys(otherPlayers).length>=4){ return; } }
}
function setupPeer(idRoom){
  peer=new Peer(myId+'-'+idRoom);
  peer.on('open',()=>{ showToast('Room '+idRoom+' aktif!'); updatePemain(); });
  peer.on('connection',conn=>{
    if(conns.length>=4){ conn.on('open',()=>conn.send({type:'full'})); return; }
    conns.push(conn); conn.on('data',d=>handleMsg(conn.peer,d)); conn.on('close',()=>{ if(otherPlayers[conn.peer]){ scene.remove(otherPlayers[conn.peer]); delete otherPlayers[conn.peer]; updatePemain(); } });
    makeOther(conn.peer);
  });
  peer.on('error',e=>{ if(e.type=='unavailable-id') showToast('Room penuh / sudah ada'); });
}
document.getElementById('btnRoom').onclick=()=>{ document.getElementById('roomBox').style.display='block'; let p=new URLSearchParams(location.search); if(p.get('room')) document.getElementById('inpRoom').value=p.get('room'); };
document.getElementById('btnTutupRoom').onclick=()=>document.getElementById('roomBox').style.display='none';
document.getElementById('btnBuatRoom').onclick=()=>{
  roomCode=document.getElementById('inpRoom').value.trim()||('BOS'+Math.floor(Math.random()*999)); isHost=true; setupPeer(roomCode);
  document.getElementById('roomInfo').textContent='Room: '+roomCode+' - Copy link & kirim ke temen (max 5)';
  updatePemain();
};
document.getElementById('btnJoinRoom').onclick=()=>{
  roomCode=document.getElementById('inpRoom').value.trim(); if(!roomCode){ showToast('Isi kode room dulu'); return; }
  // join ke host: host id = pXXXXX-room, kita coba connect ke host dengan id yang sama? host pakai myId random, jadi kita pakai peer khusus
  // Untuk demo, kita buat peer dan coba connect ke semua kemungkinan tidak bisa, jadi kita pakai mode: host adalah peer dengan id 'host-'+room
  peer=new Peer(myId+'-'+roomCode);
  peer.on('open',()=>{
    let conn=peer.connect('host-'+roomCode);
    conn.on('open',()=>{ conns.push(conn); showToast('Berhasil gabung!'); updatePemain(); });
    conn.on('data',d=>handleMsg('host',d));
    conn.on('close',()=>showToast('Host keluar'));
  });
  // host juga listen sebagai host-
  let hostPeer=new Peer('host-'+roomCode);
  hostPeer.on('connection',c=>{ conns.push(c); c.on('data',d=>handleMsg(c.peer,d)); makeOther(c.peer); });
};
document.getElementById('btnCopyLink').onclick=async()=>{
  let code=document.getElementById('inpRoom').value.trim()||roomCode||'BOS123';
  let link=location.origin+location.pathname+'?room='+code;
  try{ await navigator.clipboard.writeText(link); showToast('Link tercopy! Kirim ke temen'); }catch(e){ prompt('Copy link ini:',link); }
};
// auto join dari link
let params=new URLSearchParams(location.search);
if(params.get('room')){ setTimeout(()=>{ document.getElementById('inpRoom').value=params.get('room'); document.getElementById('roomBox').style.display='block'; },1000); }

// LOOP
let last=performance.now(), anim=0, lastBroadcast=0;
function loop(now){
  let dt=Math.min(0.05,(now-last)/1000); last=now; anim+=dt;
  let speed=lari?10:5; let mx=0,mz=0;
  // gerak relatif kamera
  let fwdX=Math.sin(camAngle), fwdZ=Math.cos(camAngle);
  if(keys.up){ mx+= -fwdX; mz+= -fwdZ; } if(keys.down){ mx+=fwdX; mz+=fwdZ; } if(keys.left){ mx+= -fwdZ; mz+= fwdX; } if(keys.right){ mx+=fwdZ; mz+= -fwdX; }
  if(mx||mz){ let l=Math.hypot(mx,mz); mx/=l; mz/=l; px+=mx*speed*dt; pz+=mz*speed*dt; player.rotation.y=Math.atan2(mx,mz); kakiKiri.position.y=0.35+Math.abs(Math.sin(anim*10))*0.15; kakiKanan.position.y=0.35+Math.abs(Math.cos(anim*10))*0.15; if(now-lastStep>350){ lastStep=now; sLangkah(); } }
  velY-=22*dt; py+=velY*dt;
  let bx=Math.floor(px), bz=Math.floor(pz), groundY=0; if(blocks.has(key(bx,0,bz))) groundY=1; if(blocks.has(key(bx,1,bz))) groundY=2;
  if(py<=groundY){ py=groundY; velY=0; onGround=true; }
  player.position.set(px,py,pz);
  genGround(Math.round(px),Math.round(pz));
  // kamera orbit 3D
  let camX=px+Math.sin(camAngle)*camDist, camZ=pz+Math.cos(camAngle)*camDist;
  cam.position.lerp(new THREE.Vector3(camX,py+camHeight,camZ),0.15); cam.lookAt(px,py+1.5,pz);
  // broadcast posisi mabar
  if(now-lastBroadcast>100 && conns.length>0){ lastBroadcast=now; broadcast({type:'pos',x:px,y:py,z:pz,rot:player.rotation.y}); }
  document.getElementById('cBlok').textContent=blocks.size; document.getElementById('cPos').textContent=Math.round(px)+','+Math.round(pz);
  rend.render(scene,cam); requestAnimationFrame(loop);
}
requestAnimationFrame(loop);
addEventListener('resize',()=>{cam.aspect=innerWidth/innerHeight; cam.updateProjectionMatrix(); rend.setSize(innerWidth,innerHeight)});
</script>
</body>
</html>
