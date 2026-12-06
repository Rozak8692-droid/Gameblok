<!DOCTYPE html>
<html lang="id">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no">
<title>GAME BLOK V2 - 3D Angkat & Simpan</title>
<style>
*{margin:0;padding:0;box-sizing:border-box;-webkit-tap-highlight-color:transparent}
body{overflow:hidden;background:#87CEEB;font-family:Arial,sans-serif;touch-action:none}
#game{position:fixed;inset:0}
#hud{position:fixed;top:10px;left:10px;z-index:10;background:rgba(0,0,0,.75);color:#fff;padding:8px 12px;border-radius:12px;font-size:13px;line-height:1.6}
#hud b{color:#FFE600}
#cross{position:fixed;left:50%;top:45%;transform:translate(-50%,-50%);z-index:5;color:#fff;font-size:24px;text-shadow:0 0 6px #000;pointer-events:none}
#controls{position:fixed;bottom:10px;left:0;right:0;z-index:10;display:flex;justify-content:space-between;padding:0 8px;align-items:flex-end}
#dpad{display:grid;grid-template-columns:52px 52px 52px;grid-template-rows:52px 52px 52px;gap:5px}
#actions{display:flex;flex-direction:column;gap:6px;align-items:flex-end}
.btn{width:52px;height:52px;border-radius:50%;border:2px solid #fff;background:rgba(0,0,0,.6);color:#fff;font-size:20px;display:flex;align-items:center;justify-content:center;user-select:none}
.btn:active{background:#FFE600;color:#000}
.btn.big{width:64px;height:56px;font-size:11px;font-weight:bold;text-align:center;line-height:1.1;border-radius:14px}
.btn.on{background:#FFE600;color:#000}
#topBtns{position:fixed;top:10px;right:8px;z-index:10;display:flex;flex-wrap:wrap;gap:5px;justify-content:flex-end;max-width:190px}
.mini{padding:7px 9px;border-radius:20px;border:2px solid #fff;background:rgba(0,0,0,.65);color:#fff;font-size:11px;font-weight:bold}
.mini.on{background:#00FF88;color:#000}
#info{position:fixed;bottom:190px;left:50%;transform:translateX(-50%);z-index:10;background:rgba(0,0,0,.7);color:#fff;padding:6px 12px;border-radius:20px;font-size:11px;white-space:nowrap}
#toast{position:fixed;top:50%;left:50%;transform:translate(-50%,-50%);z-index:20;background:#000;color:#fff;padding:12px 18px;border-radius:12px;font-weight:bold;display:none}
</style>
</head>
<body>
<div id="game"></div>
<div id="hud">🧱 <b>BLOK V2 - 3D</b><br>Blok: <span id="cBlok">0</span> | Bawa: <span id="cBawa">-</span><br>Pos: <span id="cPos">0,0</span></div>
<div id="topBtns">
<button class="mini" id="btnSimpan">💾 SIMPAN</button>
<button class="mini" id="btnLanjut">📂 LANJUT</button>
<button class="mini" id="btnWarna">🎨 WARNA</button>
<button class="mini" id="btnReset">🗑️ RESET</button>
</div>
<div id="cross">+</div>
<div id="info">Deketin blok -> ANGKAT -> jalan -> LETAK buat nyusun</div>
<div id="toast">Tersimpan!</div>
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

<script type="importmap">{"imports":{"three":"https://unpkg.com/three@0.160.0/build/three.module.js"}}</script>
<script type="module">
import * as THREE from 'three';
let scene=new THREE.Scene(); scene.background=new THREE.Color(0x87ceeb); scene.fog=new THREE.Fog(0x87ceeb,40,110);
let cam=new THREE.PerspectiveCamera(70,innerWidth/innerHeight,0.1,500); cam.position.set(0,6,9);
let rend=new THREE.WebGLRenderer({antialias:true}); rend.setSize(innerWidth,innerHeight); rend.shadowMap.enabled=true; rend.shadowMap.type=THREE.PCFSoftShadowMap; document.getElementById('game').appendChild(rend.domElement);
scene.add(new THREE.AmbientLight(0xffffff,0.9));
let sun=new THREE.DirectionalLight(0xffffff,1.4); sun.position.set(25,35,15); sun.castShadow=true; sun.shadow.camera.left=-40; sun.shadow.camera.right=40; sun.shadow.camera.top=40; sun.shadow.camera.bottom=-40; scene.add(sun);
// AWAN 3D
for(let i=0;i<6;i++){ let c=new THREE.Mesh(new THREE.BoxGeometry(6,1,3),new THREE.MeshLambertMaterial({color:0xffffff})); c.position.set(-30+i*12,18, -20+Math.random()*20); scene.add(c); }

// KARAKTER PUTIH HITAM BERT0PI - KAKI NAPAK TANAH
let player=new THREE.Group(); scene.add(player);
let matPutih=new THREE.MeshLambertMaterial({color:0xffffff});
let matHitam=new THREE.MeshLambertMaterial({color:0x111111});
function box(parent,w,h,d,mat,x,y,z){let m=new THREE.Mesh(new THREE.BoxGeometry(w,h,d),mat); m.position.set(x,y,z); m.castShadow=true; m.receiveShadow=true; parent.add(m); return m;}
// Kaki di bawah, y=0 adalah tanah
let kakiKiri=box(player,0.38,0.7,0.38,matHitam,-0.28,0.35,0);
let kakiKanan=box(player,0.38,0.7,0.38,matHitam,0.28,0.35,0);
box(player,1,1,0.6,matPutih,0,1.2,0); // badan
box(player,0.32,0.9,0.32,matHitam,-0.68,1.2,0); // tangan kiri
box(player,0.32,0.9,0.32,matHitam,0.68,1.2,0); // tangan kanan
box(player,0.9,0.8,0.9,matPutih,0,2.1,0); // kepala
box(player,0.15,0.2,0.05,matHitam,-0.2,2.15,0.46);
box(player,0.15,0.2,0.05,matHitam,0.2,2.15,0.46);
box(player,0.4,0.08,0.05,matHitam,0,1.85,0.46);
// TOPI
let topi=new THREE.Mesh(new THREE.CylinderGeometry(0.55,0.6,0.55,16),matHitam); topi.position.set(0,2.78,0); topi.castShadow=true; player.add(topi);
let pinggir=new THREE.Mesh(new THREE.CylinderGeometry(0.9,0.9,0.08,16),matHitam); pinggir.position.set(0,2.52,0); player.add(pinggir);
// BAYANGAN KARAKTER
let bayangan=new THREE.Mesh(new THREE.CircleGeometry(0.8,20),new THREE.MeshBasicMaterial({color:0x000000,transparent:true,opacity:0.25})); bayangan.rotation.x=-Math.PI/2; bayangan.position.y=0.02; player.add(bayangan);

// DUNIA
let blocks=new Map(); let colors=[0xff3333,0x33ff66,0x3333ff,0xffff33,0xff33ff,0x33ffff,0xffffff,0xff8800,0x8B4513];
let curColor=0; let carried=null; let carriedColor=0xffffff;
function key(x,y,z){return x+','+y+','+z}
function addBlock(x,y,z,color,ground=false){
  let k=key(x,y,z); if(blocks.has(k)) return null;
  let m=new THREE.Mesh(new THREE.BoxGeometry(0.98,0.98,0.98),new THREE.MeshLambertMaterial({color}));
  m.position.set(x+0.5,y+0.5,z+0.5); m.castShadow=true; m.receiveShadow=true; m.userData={x,y,z,ground}; scene.add(m); blocks.set(k,m); return m;
}
function genGround(cx,cz){
  for(let x=cx-10;x<cx+10;x++) for(let z=cz-10;z<cz+10;z++){
    if(!blocks.has(key(x,-1,z))){
      let c=((x+z)%2==0)?0x5ED85E:0x4AC94A; // rumput hijau kotak-kotak 3D
      if(Math.abs(x)%9==0 && Math.abs(z)%9==0) c=0xC2A878; // jalan tanah
      addBlock(x,-1,z,c,true);
    }
    if(Math.random()<0.015 && !blocks.has(key(x,0,z))){
      addBlock(x,0,z,0x8B4513); addBlock(x,1,z,0x1E7A1E);
    }
  }
}
genGround(0,0);
// BLOK AWAL BIAR BISA LANGSUNG ANGKAT
addBlock(2,0,2,0xff3333); addBlock(3,0,2,0x3333ff); addBlock(2,0,3,0xffff33);

// KONTROL
let keys={}; let lari=false; let velY=0; let onGround=true; let px=0,pz=0,py=0;
function bind(el,fn){ el.addEventListener('touchstart',e=>{e.preventDefault(); fn()},{passive:false}); el.addEventListener('mousedown',e=>{e.preventDefault(); fn()}); }
function bindHold(el,on,off){ el.addEventListener('touchstart',e=>{e.preventDefault(); on()},{passive:false}); el.addEventListener('touchend',()=>off&&off()); el.addEventListener('mousedown',e=>{e.preventDefault(); on()}); el.addEventListener('mouseup',()=>off&&off()); el.addEventListener('mouseleave',()=>off&&off()); }
document.querySelectorAll('#dpad .btn').forEach(b=>{
  let k=b.dataset.k; bindHold(b,()=>{keys[k]=true; if(k=='jump')doJump();},()=>{keys[k]=false});
});
bind(document.getElementById('btnLompat'),doJump);
let btnLari=document.getElementById('btnLari'); bind(btnLari,()=>{lari=!lari; btnLari.classList.toggle('on',lari)});
function doJump(){ if(onGround){ velY=8.5; onGround=false; } }
addEventListener('keydown',e=>{ if(e.code=='Space')doJump(); if(e.code=='KeyW')keys.up=true; if(e.code=='KeyS')keys.down=true; if(e.code=='KeyA')keys.left=true; if(e.code=='KeyD')keys.right=true; });
addEventListener('keyup',e=>{ if(e.code=='KeyW')keys.up=false; if(e.code=='KeyS')keys.down=false; if(e.code=='KeyA')keys.left=false; if(e.code=='KeyD')keys.right=false; });

// ANGKAT & LETAK
function showToast(t){ let el=document.getElementById('toast'); el.textContent=t; el.style.display='block'; setTimeout(()=>el.style.display='none',1500); }
bind(document.getElementById('btnAngkat'),()=>{
  if(carried){ showToast('Udah bawa blok!'); return; }
  // cari blok terdekat di depan / sekitar
  let bx=Math.round(px), bz=Math.round(pz);
  let target=null;
  for(let dx=-1;dx<=1;dx++) for(let dz=-1;dz<=1;dz++) for(let dy=0;dy<=2;dy++){
    let k=key(bx+dx,dy,bz+dz); if(blocks.has(k)&&!blocks.get(k).userData.ground){ target=blocks.get(k); break; }
    if(target) break;
  }
  if(!target){ showToast('Deketin blok dulu!'); return; }
  carriedColor=target.material.color.getHex(); scene.remove(target); blocks.delete(key(target.userData.x,target.userData.y,target.userData.z));
  carried=new THREE.Mesh(new THREE.BoxGeometry(1,1,1),new THREE.MeshLambertMaterial({color:carriedColor}));
  carried.castShadow=true; carried.position.set(0,3.4,0); player.add(carried);
  document.getElementById('cBawa').textContent='🧱'; showToast('Blok keangkat!');
});
bind(document.getElementById('btnLetak'),()=>{
  if(!carried){ showToast('Angkat blok dulu!'); return; }
  // letak di depan karakter, numpuk di atas blok yang ada
  let dirX=Math.round(Math.sin(player.rotation.y)), dirZ=Math.round(Math.cos(player.rotation.y));
  let tx=Math.round(px)+dirX, tz=Math.round(pz)+dirZ;
  let ty=0; while(blocks.has(key(tx,ty,tz))) ty++;
  addBlock(tx,ty,tz,carriedColor);
  player.remove(carried); carried=null; document.getElementById('cBawa').textContent='-'; showToast('Blok tersusun!');
});
document.getElementById('btnWarna').onclick=()=>{curColor=(curColor+1)%colors.length; showToast('Warna blok: '+curColor);};

// SIMPAN & LANJUT - localStorage
function saveGame(){
  let data={px,pz,py,blocks:[...blocks.values()].filter(b=>!b.userData.ground).map(b=>({x:b.userData.x,y:b.userData.y,z:b.userData.z,c:b.material.color.getHex()}))};
  localStorage.setItem('gameBlokV2',JSON.stringify(data)); showToast('💾 Tersimpan! Bisa dilanjut besok');
}
function loadGame(){
  let s=localStorage.getItem('gameBlokV2'); if(!s){ showToast('Belum ada simpanan'); return; }
  let d=JSON.parse(s);
  // hapus blok buatan lama
  [...blocks.values()].forEach(b=>{ if(!b.userData.ground){ scene.remove(b); blocks.delete(key(b.userData.x,b.userData.y,b.userData.z)); }});
  d.blocks.forEach(b=>addBlock(b.x,b.y,b.z,b.c)); px=d.px; pz=d.pz; py=d.py; showToast('📂 Lanjutan dimuat!');
}
document.getElementById('btnSimpan').onclick=saveGame;
document.getElementById('btnLanjut').onclick=loadGame;
document.getElementById('btnReset').onclick=()=>{ if(confirm('Hapus semua bangunan?')){ localStorage.removeItem('gameBlokV2'); location.reload(); }};
// auto-save tiap 10 detik
setInterval(()=>{ if(blocks.size>0) saveGame(); },10000);

// LOOP - KAKI NAPAK TANAH
let last=performance.now(); let anim=0;
function loop(now){
  let dt=Math.min(0.05,(now-last)/1000); last=now; anim+=dt;
  let speed=lari?10:5; let mx=0,mz=0;
  if(keys.up)mz-=1; if(keys.down)mz+=1; if(keys.left)mx-=1; if(keys.right)mx+=1;
  if(mx||mz){ let l=Math.hypot(mx,mz); mx/=l; mz/=l; px+=mx*speed*dt; pz+=mz*speed*dt; player.rotation.y=Math.atan2(mx,mz); kakiKiri.position.y=0.35+Math.abs(Math.sin(anim*10))*0.15; kakiKanan.position.y=0.35+Math.abs(Math.cos(anim*10))*0.15; }
  velY-=22*dt; py+=velY*dt;
  let bx=Math.floor(px), bz=Math.floor(pz);
  let groundY=0; if(blocks.has(key(bx,0,bz))) groundY=1; if(blocks.has(key(bx,1,bz))) groundY=2;
  if(py<=groundY){ py=groundY; velY=0; onGround=true; }
  player.position.set(px,py,pz);
  genGround(Math.round(px),Math.round(pz));
  cam.position.lerp(new THREE.Vector3(px,py+5.5,pz+9),0.12); cam.lookAt(px,py+1.5,pz);
  document.getElementById('cBlok').textContent=blocks.size;
  document.getElementById('cPos').textContent=Math.round(px)+','+Math.round(pz);
  rend.render(scene,cam); requestAnimationFrame(loop);
}
requestAnimationFrame(loop);
addEventListener('resize',()=>{cam.aspect=innerWidth/innerHeight; cam.updateProjectionMatrix(); rend.setSize(innerWidth,innerHeight)});
</script>
</body>
</html>
