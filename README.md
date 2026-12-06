<!DOCTYPE html>
<html lang="id">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no">
<title>GAME BLOK - Putih Hitam Bertopi</title>
<style>
*{margin:0;padding:0;box-sizing:border-box;-webkit-tap-highlight-color:transparent}
body{overflow:hidden;background:#87CEEB;font-family:Arial,sans-serif;touch-action:none}
#game{position:fixed;inset:0}
#hud{position:fixed;top:10px;left:10px;z-index:10;background:rgba(0,0,0,.7);color:#fff;padding:8px 12px;border-radius:12px;font-size:13px;line-height:1.5}
#hud b{color:#FFE600}
#cross{position:fixed;left:50%;top:50%;transform:translate(-50%,-50%);z-index:5;color:#fff;font-size:22px;text-shadow:0 0 5px #000;pointer-events:none}
#controls{position:fixed;bottom:12px;left:0;right:0;z-index:10;display:flex;justify-content:space-between;padding:0 10px;align-items:flex-end}
#dpad{display:grid;grid-template-columns:52px 52px 52px;grid-template-rows:52px 52px 52px;gap:5px}
#actions{display:flex;flex-direction:column;gap:8px;align-items:flex-end}
.btn{width:52px;height:52px;border-radius:50%;border:2px solid #fff;background:rgba(0,0,0,.55);color:#fff;font-size:20px;display:flex;align-items:center;justify-content:center;user-select:none}
.btn:active{background:#FFE600;color:#000}
.btn.big{width:64px;height:64px;font-size:11px;font-weight:bold;text-align:center;line-height:1.1}
.btn.on{background:#FFE600;color:#000}
#topBtns{position:fixed;top:10px;right:10px;z-index:10;display:flex;gap:6px}
.mini{padding:8px 10px;border-radius:20px;border:2px solid #fff;background:rgba(0,0,0,.65);color:#fff;font-size:12px;font-weight:bold}
.mini.on{background:#00FF88;color:#000}
#info{position:fixed;bottom:185px;left:50%;transform:translateX(-50%);z-index:10;background:rgba(0,0,0,.7);color:#fff;padding:6px 12px;border-radius:20px;font-size:12px;white-space:nowrap}
</style>
</head>
<body>
<div id="game"></div>
<div id="hud">🧱 <b>GAME BLOK</b><br>Blok: <span id="cBlok">0</span> | Pos: <span id="cPos">0,0</span><br>Mode: <span id="cMode">PASANG</span></div>
<div id="topBtns">
<button class="mini on" id="btnPasang">🧱 PASANG</button>
<button class="mini" id="btnHapus">❌ HAPUS</button>
<button class="mini" id="btnWarna">🎨 WARNA</button>
</div>
<div id="cross">+</div>
<div id="info">Tahan tombol untuk jalan • Tap PASANG untuk buat blok</div>
<div id="controls">
<div id="dpad">
<div></div><div class="btn" data-k="up">⬆️</div><div></div>
<div class="btn" data-k="left">⬅️</div><div class="btn" data-k="down">⬇️</div><div class="btn" data-k="right">➡️</div>
<div></div><div class="btn" data-k="jump">🦘</div><div></div>
</div>
<div id="actions">
<button class="btn big" id="btnLari">🏃<br>LARI</button>
<button class="btn big" id="btnLompat">⬆️<br>LOMPAT</button>
<button class="btn big" id="btnAksi">🧱<br>BLOK</button>
</div>
</div>

<script type="importmap">{"imports":{"three":"https://unpkg.com/three@0.160.0/build/three.module.js"}}</script>
<script type="module">
import * as THREE from 'three';
let scene=new THREE.Scene(); scene.background=new THREE.Color(0x87ceeb); scene.fog=new THREE.Fog(0x87ceeb,30,90);
let cam=new THREE.PerspectiveCamera(75,innerWidth/innerHeight,0.1,500); cam.position.set(0,5,8);
let rend=new THREE.WebGLRenderer({antialias:true}); rend.setSize(innerWidth,innerHeight); rend.shadowMap.enabled=true; document.getElementById('game').appendChild(rend.domElement);
scene.add(new THREE.AmbientLight(0xffffff,0.8)); let sun=new THREE.DirectionalLight(0xffffff,1.2); sun.position.set(20,30,10); sun.castShadow=true; scene.add(sun);

// KARAKTER PUTIH HITAM BERT0PI
let player=new THREE.Group();
let matPutih=new THREE.MeshLambertMaterial({color:0xffffff});
let matHitam=new THREE.MeshLambertMaterial({color:0x111111});
function box(w,h,d,mat,x,y,z){let m=new THREE.Mesh(new THREE.BoxGeometry(w,h,d),mat); m.position.set(x,y,z); m.castShadow=true; player.add(m); return m;}
let kepala=box(0.9,0.8,0.9,matPutih,0,1.7,0);
let badan=box(1,1,0.6,matPutih,0,0.8,0);
box(0.35,1,0.35,matHitam,-0.7,0.8,0); box(0.35,1,0.35,matHitam,0.7,0.8,0);
box(0.4,0.9,0.4,matHitam,-0.3,-0.3,0); box(0.4,0.9,0.4,matHitam,0.3,-0.3,0);
// TOPI HITAM
let topi=new THREE.Mesh(new THREE.CylinderGeometry(0.55,0.6,0.5,16),matHitam); topi.position.set(0,2.35,0); topi.castShadow=true; player.add(topi);
let pinggir=new THREE.Mesh(new THREE.CylinderGeometry(0.85,0.85,0.08,16),matHitam); pinggir.position.set(0,2.12,0); player.add(pinggir);
let mataL=box(0.15,0.2,0.05,matHitam,-0.2,1.75,0.46); let mataR=box(0.15,0.2,0.05,matHitam,0.2,1.75,0.46);
let senyum=box(0.4,0.08,0.05,matHitam,0,1.45,0.46);
scene.add(player);

// DUNIA TANPA BATAS
let blocks=new Map(); let colors=[0xff3333,0x33ff66,0x3333ff,0xffff33,0xff33ff,0x33ffff,0xffffff,0x111111,0xff8800];
let curColor=0; let mode='pasang';
function key(x,y,z){return x+','+y+','+z}
function addBlock(x,y,z,color,ground=false){
  let k=key(x,y,z); if(blocks.has(k)) return;
  let m=new THREE.Mesh(new THREE.BoxGeometry(1,1,1),new THREE.MeshLambertMaterial({color}));
  m.position.set(x+0.5,y+0.5,z+0.5); m.castShadow=true; m.userData={x,y,z,ground}; scene.add(m); blocks.set(k,m);
}
function genGround(cx,cz){
  for(let x=cx-8;x<cx+8;x++) for(let z=cz-8;z<cz+8;z++){
    if(!blocks.has(key(x,-1,z))){
      let c=(x+z)%2==0?0x55cc55:0x44bb44;
      if(Math.abs(x)%7==0&&Math.abs(z)%7==0) c=0x8B4513;
      addBlock(x,-1,z,c,true);
    }
    // pohon acak
    if(Math.random()<0.02 && !blocks.has(key(x,0,z))){ addBlock(x,0,z,0x8B4513); addBlock(x,1,z,0x228B22); }
  }
}
genGround(0,0);

// KONTROL
let keys={}; let lari=false; let velY=0; let onGround=false; let px=0,pz=0,py=0;
function bindBtn(el,down,up){
  let s=e=>{e.preventDefault(); down()};
  let e2=e=>{e.preventDefault(); if(up)up()};
  el.addEventListener('touchstart',s,{passive:false}); el.addEventListener('mousedown',s);
  el.addEventListener('touchend',e2); el.addEventListener('mouseup',e2); el.addEventListener('mouseleave',e2);
}
document.querySelectorAll('#dpad .btn').forEach(b=>{
  let k=b.dataset.k;
  bindBtn(b,()=>{keys[k]=true; if(k=='jump') doJump();},()=>{keys[k]=false});
});
bindBtn(document.getElementById('btnLompat'),()=>doJump());
let btnLari=document.getElementById('btnLari');
btnLari.onclick=()=>{lari=!lari; btnLari.classList.toggle('on',lari); btnLari.innerHTML=lari?'🏃<br>LARI ON':'🏃<br>LARI'};
function doJump(){ if(onGround){ velY=8; onGround=false; } }
addEventListener('keydown',e=>{ if(e.code=='Space')doJump(); if(e.code=='KeyW')keys.up=true; if(e.code=='KeyS')keys.down=true; if(e.code=='KeyA')keys.left=true; if(e.code=='KeyD')keys.right=true; if(e.code=='ShiftLeft')lari=true; });
addEventListener('keyup',e=>{ if(e.code=='KeyW')keys.up=false; if(e.code=='KeyS')keys.down=false; if(e.code=='KeyA')keys.left=false; if(e.code=='KeyD')keys.right=false; if(e.code=='ShiftLeft')lari=false; });

// AKSI PASANG / HAPUS BLOK
let ray=new THREE.Raycaster(); let mouse=new THREE.Vector2();
function aksiBlok(){
  let dir=new THREE.Vector3(0,0,-1); cam.getWorldDirection(dir);
  let target={x:Math.round(px+dir.x*2), y:Math.round(py+1), z:Math.round(pz+dir.z*2)};
  if(mode=='pasang'){ addBlock(target.x,target.y,target.z,colors[curColor]); }
  else { let k=key(target.x,target.y,target.z); if(blocks.has(k)&&!blocks.get(k).userData.ground){ scene.remove(blocks.get(k)); blocks.delete(k);} }
}
bindBtn(document.getElementById('btnAksi'),()=>aksiBlok());
document.getElementById('btnPasang').onclick=e=>{mode='pasang'; e.target.classList.add('on'); document.getElementById('btnHapus').classList.remove('on'); document.getElementById('cMode').textContent='PASANG'};
document.getElementById('btnHapus').onclick=e=>{mode='hapus'; e.target.classList.add('on'); document.getElementById('btnPasang').classList.remove('on'); document.getElementById('cMode').textContent='HAPUS'};
document.getElementById('btnWarna').onclick=()=>{curColor=(curColor+1)%colors.length; document.getElementById('btnWarna').style.background='#'+colors[curColor].toString(16).padStart(6,'0')};

// LOOP
let last=performance.now();
function loop(now){
  let dt=Math.min(0.05,(now-last)/1000); last=now;
  let speed=lari?10:5;
  let mx=0,mz=0;
  if(keys.up)mz-=1; if(keys.down)mz+=1; if(keys.left)mx-=1; if(keys.right)mx+=1;
  if(mx||mz){ let l=Math.hypot(mx,mz); mx/=l; mz/=l; px+=mx*speed*dt; pz+=mz*speed*dt; player.rotation.y=Math.atan2(mx,mz); }
  velY-=20*dt; py+=velY*dt;
  // tanah
  let groundY=0;
  // cek blok di bawah
  let bx=Math.floor(px), bz=Math.floor(pz);
  if(blocks.has(key(bx,0,bz))||blocks.has(key(bx,-1,bz))) groundY= blocks.has(key(bx,0,bz))?1:0;
  if(py<=groundY){ py=groundY; velY=0; onGround=true; }
  player.position.set(px,py,pz);
  // dunia tanpa batas - generate terus
  genGround(Math.round(px),Math.round(pz));
  // kamera ikut
  cam.position.lerp(new THREE.Vector3(px,py+4,pz+8),0.1); cam.lookAt(px,py+1.5,pz);
  document.getElementById('cBlok').textContent=blocks.size;
  document.getElementById('cPos').textContent=Math.round(px)+','+Math.round(pz);
  rend.render(scene,cam); requestAnimationFrame(loop);
}
requestAnimationFrame(loop);
addEventListener('resize',()=>{cam.aspect=innerWidth/innerHeight; cam.updateProjectionMatrix(); rend.setSize(innerWidth,innerHeight)});
</script>
</body>
</html>
