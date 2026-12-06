<!DOCTYPE html>
<html lang="ko">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width,initial-scale=1,maximum-scale=1,user-scalable=no,viewport-fit=cover">
<title>SEOUL LIFE — Open World</title>
<style>
:root{--cyan:#55eaff;--panel:#071522eF}*{box-sizing:border-box}html,body{margin:0;width:100%;height:100%;overflow:hidden;background:#08111c;color:#fff;font-family:system-ui,-apple-system,Segoe UI,sans-serif;touch-action:none}canvas{display:block}
#hud{position:fixed;inset:0;pointer-events:none}.top{position:absolute;left:12px;right:12px;top:calc(10px + env(safe-area-inset-top));display:flex;justify-content:space-between;align-items:flex-start;gap:8px}.brand{font-size:11px;font-weight:1000;letter-spacing:2px;color:var(--cyan);text-shadow:0 0 15px #00cfff}.stats{display:flex;gap:6px}.stat{background:#061421d9;border:1px solid #63e9ff55;border-radius:11px;padding:7px 10px;min-width:65px;text-align:center}.stat strong{display:block;font-size:18px;line-height:1.1}.stat small{font-size:8px;letter-spacing:1px;color:#9db8c7}
#objective{position:absolute;top:54px;left:12px;max-width:min(260px,65vw);padding:9px 11px;border:1px solid #66eaff44;border-radius:11px;background:#071522d9;font-size:10px;color:#c8e8f2}#objective b{display:block;color:#fff;font-size:11px;margin-bottom:3px}
#prompt{position:absolute;left:50%;top:42%;transform:translate(-50%,-50%);background:#061522eF;border:1px solid var(--cyan);border-radius:20px;padding:10px 15px;font-size:12px;font-weight:800;opacity:0;white-space:nowrap}
#toast{position:absolute;top:22%;left:50%;transform:translateX(-50%);font-weight:1000;color:#a8f5ff;text-shadow:0 0 20px #00cfff;opacity:0;white-space:nowrap}
#desktopHelp{position:absolute;right:12px;top:58px;text-align:right;color:#b9d1dc;font-size:9px;line-height:1.7;text-shadow:0 2px 6px #000}
#mobile{display:none;position:absolute;bottom:calc(12px + env(safe-area-inset-bottom));left:12px;right:12px;justify-content:space-between;align-items:end;pointer-events:none}
.pad{display:grid;grid-template-columns:48px 48px 48px;grid-template-rows:48px 48px 48px;gap:4px;pointer-events:auto}.touch{border:1px solid #9befff77;background:#061b2bd9;color:white;border-radius:13px;font-size:17px;font-weight:900;touch-action:none;user-select:none}.touch:active,.touch.down{background:#087da0}.pad .up{grid-column:2;grid-row:1}.pad .left{grid-column:1;grid-row:2}.pad .down{grid-column:2;grid-row:2}.pad .right{grid-column:3;grid-row:2}
.actions{display:grid;grid-template-columns:repeat(2,58px);gap:7px;pointer-events:auto}.actions .touch{height:52px;font-size:10px;letter-spacing:.2px}.actions .wide{grid-column:span 2;height:46px}
#start,#modal{position:fixed;inset:0;display:flex;align-items:center;justify-content:center;background:radial-gradient(ellipse at center,#18384bdc,#040912f5);z-index:10;padding:16px}
.panel{width:min(440px,94vw);max-height:90vh;overflow:auto;padding:24px;border:1px solid #62eaff66;border-radius:22px;background:linear-gradient(145deg,#102b3bee,#07111bee);box-shadow:0 20px 80px #000c;text-align:center}.panel h1{font-size:29px;letter-spacing:3px;margin:0}.panel h1 span{color:var(--cyan)}.panel p{font-size:12px;color:#b8cfdb;line-height:1.65}.mainbtn{border:0;border-radius:12px;padding:13px 22px;background:linear-gradient(90deg,#00a9d0,#48e1d2);font-weight:1000;color:#04121b;letter-spacing:1px;font-size:13px;margin:5px}.secondary{background:#18364a;color:#e6faff;border:1px solid #64dff755}.tiny{font-size:9px!important;color:#7794a5!important}
#modal{display:none;z-index:20;background:#020812bb}.menu{width:min(480px,95vw);max-height:88vh;overflow:auto;background:#0b1c2b;border:1px solid #62eaff77;border-radius:20px;padding:18px;box-shadow:0 20px 70px #000}.menu h2{margin:0 0 10px;color:var(--cyan);font-size:19px}.menu p{font-size:12px;color:#b8ccd6}.menurow{display:flex;justify-content:space-between;align-items:center;gap:10px;padding:10px 0;border-bottom:1px solid #ffffff18;font-size:12px}.menu button{border:1px solid #67eaff77;background:#103149;color:#fff;border-radius:10px;padding:9px 12px;font-weight:800}.menu input{width:130px;accent-color:#36d8f0}.close{float:right}.choice{display:flex;gap:8px;flex-wrap:wrap}.choice button.active{background:#087d9e;border-color:#a5f5ff}
@media(pointer:coarse),(max-width:800px){#mobile{display:flex}#desktopHelp{display:none}.stat{padding:6px 8px;min-width:56px}.stat strong{font-size:16px}.brand{font-size:10px}.actions{grid-template-columns:repeat(2,54px)}.actions .touch{height:48px}}
@media(max-height:500px){.pad{grid-template-columns:42px 42px 42px;grid-template-rows:40px 40px 40px}.actions .touch{height:40px}.actions{grid-template-columns:repeat(2,48px)}}
</style>
</head>
<body>
<div id="world"></div>
<div id="hud">
 <div class="top"><div class="brand">SEOUL LIFE <span style="color:#fff">/ OPEN WORLD</span></div><div class="stats">
  <div class="stat"><strong id="speed">0</strong><small>KM/H</small></div><div class="stat"><strong id="cash">₩ 5만</strong><small>WALLET</small></div><div class="stat"><strong id="wanted">☆☆☆☆☆</strong><small>WANTED</small></div>
 </div></div>
 <div id="objective"><b id="missionTitle">서울 자유 생활</b><span id="missionText">도시를 탐험하고 다양한 활동을 즐겨보세요.</span></div>
 <div id="desktopHelp">WASD / 방향키 이동 · E 상호작용/탑승<br>F 차량에서 내리기 · Shift 달리기/부스트<br>Space 브레이크 · M 미션 · G 차고 · R 리셋</div>
 <div id="prompt"></div><div id="toast"></div>
 <div id="mobile">
  <div class="pad"><button class="touch up" data-key="w">▲</button><button class="touch left" data-key="a">◀</button><button class="touch down" data-key="s">▼</button><button class="touch right" data-key="d">▶</button></div>
  <div class="actions"><button class="touch" data-key="shift">달리기<br>/ 부스트</button><button class="touch" data-key="e">탑승<br>/ 상호작용</button><button class="touch" data-key="space">브레이크</button><button class="touch" data-key="f">내리기</button><button class="touch wide" data-action="mission">미션</button><button class="touch wide" data-action="garage">차고</button></div>
 </div>
</div>
<div id="start"><div class="panel"><h1>SEOUL <span>LIFE</span></h1><p>서울을 닮은 거대한 3D 도심에서 직접 걷고, 차를 타고, 미션을 수행하세요.<br>모바일과 컴퓨터 화면에 맞춰 조작 UI가 자동으로 바뀝니다.</p><button class="mainbtn" id="play">도시 입장하기</button><p class="tiny">3D 그래픽을 불러오려면 인터넷 연결이 필요합니다. 모바일은 가로 화면을 권장합니다.</p></div></div>
<div id="modal"><div class="menu"><button class="close" id="close">닫기 ✕</button><div id="menuContent"></div></div></div>
<script type="module">
import * as THREE from 'https://cdn.jsdelivr.net/npm/three@0.160.0/build/three.module.js';
const mount=document.getElementById('world'),scene=new THREE.Scene();scene.background=new THREE.Color(0x91b9ce);scene.fog=new THREE.Fog(0x91b9ce,150,650);
const camera=new THREE.PerspectiveCamera(65,innerWidth/innerHeight,.1,1200);
const renderer=new THREE.WebGLRenderer({antialias:true,powerPreference:'high-performance'});renderer.setPixelRatio(Math.min(devicePixelRatio,1.6));renderer.setSize(innerWidth,innerHeight);renderer.shadowMap.enabled=true;renderer.shadowMap.type=THREE.PCFSoftShadowMap;renderer.toneMapping=THREE.ACESFilmicToneMapping;renderer.toneMappingExposure=1.1;mount.appendChild(renderer.domElement);
scene.add(new THREE.HemisphereLight(0xc9e9ff,0x34453c,1.5));const sun=new THREE.DirectionalLight(0xffedcf,2.1);sun.position.set(-120,180,100);sun.castShadow=true;sun.shadow.mapSize.set(2048,2048);scene.add(sun);
const mat=(c,r=.8,m=0)=>new THREE.MeshStandardMaterial({color:c,roughness:r,metalness:m});
function cube(parent,w,h,d,m,x,y,z){const o=new THREE.Mesh(new THREE.BoxGeometry(w,h,d),m);o.position.set(x,y,z);o.castShadow=true;o.receiveShadow=true;parent.add(o);return o}
const ground=new THREE.Mesh(new THREE.PlaneGeometry(1400,1400),mat(0x647b69));ground.rotation.x=-Math.PI/2;ground.position.y=-.15;ground.receiveShadow=true;scene.add(ground);
// Large traversable city grid with avenues, sidewalks, blocks and varied buildings
const road=mat(0x303943),side=mat(0xb2b2a5),mark=mat(0xe6e1c8),grass=mat(0x52775a);
for(let k=-8;k<=8;k++){let p=k*70;cube(scene,22,.12,1200,road,p,0,0);cube(scene,1200,.12,22,road,0,0,p);cube(scene,2,.025,1200,mark,p,0.07,0);cube(scene,1200,.025,2,mark,0,.07,p);cube(scene,3,.25,1200,side,p-13,.08,0);cube(scene,3,.25,1200,side,p+13,.08,0);cube(scene,1200,.25,3,side,0,.08,p-13);cube(scene,1200,.25,3,side,0,.08,p+13);}
const facade=[0xc1b8a5,0x9daeb2,0x6d8792,0xb6c5c3,0x8d8e98,0xd1c8b6].map(c=>mat(c));
const glass=[0x31566a,0x477f91,0x243d55,0x73949b].map(c=>new THREE.MeshStandardMaterial({color:c,metalness:.35,roughness:.28}));
const buildings=[],interiors=[];
for(let gx=-8;gx<8;gx++)for(let gz=-8;gz<8;gz++){
 if(Math.abs(gx)<1&&Math.abs(gz)<1)continue;
 const bx=gx*70+35,bz=gz*70+35;
 for(let n=0;n<3;n++){
  let x=bx+(Math.random()-.5)*34,z=bz+(Math.random()-.5)*34,w=9+Math.random()*13,d=9+Math.random()*13,h=12+Math.random()*65;
  let b=cube(scene,w,h,d,facade[Math.floor(Math.random()*facade.length)],x,h/2,z);buildings.push(b);
  let gm=glass[Math.floor(Math.random()*glass.length)];
  for(let yy=3;yy<h-2;yy+=4.2)for(let xx=-w/2+1.2;xx<w/2-1;xx+=2.8){if(Math.random()>.28){cube(scene,.95,1.25,.06,gm,x+xx,yy,z+d/2+.04);}}
  // recognizable rooftop equipment
  if(Math.random()>.45){cube(scene,w*.35,1.6,d*.35,mat(0x596a70,.5,.4),x,h+0.8,z);}
 }
}
// city park
for(let x=-32;x<=32;x+=8)for(let z=-32;z<=32;z+=8){if(Math.random()>.35){let t=new THREE.Group();t.position.set(x,0,z);cube(t,.7,3,.7,mat(0x5b4531),0,1.5,0);let crown=new THREE.Mesh(new THREE.IcosahedronGeometry(2.3,1),mat(0x2c704c));crown.position.y=4; t.add(crown);scene.add(t);}}
cube(scene,42,.25,42,grass,0,.03,0);
// landmarks
const tower=cube(scene,18,120,18,mat(0x3a5669,.25,.5),-185,60,-185);for(let y=5;y<120;y+=8)cube(scene,18.1,.35,18.1,mat(0x52dfff,.2,.6),-185,y,-185);
cube(scene,28,18,24,mat(0x8b7460),105,9,95); // garage shell
// garage entrance dark opening
cube(scene,14,8,.25,mat(0x101a22),105,4,82.8);
const garageZone=new THREE.Vector3(105,0,105);
const doorZones=[{name:'편의점',pos:new THREE.Vector3(36,0,35),color:0x2f8b72},{name:'카페',pos:new THREE.Vector3(-35,0,35),color:0xa16d4d},{name:'정비소',pos:new THREE.Vector3(105,0,95),color:0x637d8b}];
for(const z of doorZones){cube(scene,9,5,8,mat(z.color),z.pos.x,2.5,z.pos.z);cube(scene,5,2.5,.12,mat(0x1b2b36),z.pos.x,3.2,z.pos.z+4.05);}
// Player avatar
const player=new THREE.Group();scene.add(player);
const skin=mat(0xe2b995),shirt=mat(0x16a6b8),pants=mat(0x26384e),shoe=mat(0x111923);
cube(player,.65,.9,.38,shirt,0,1.25,0);cube(player,.48,.48,.45,skin,0,1.95,0);
for(const x of [-.19,.19]){cube(player,.22,.72,.25,pants,x,.43,0);cube(player,.24,.16,.36,shoe,x,.08,.06);}
const armL=cube(player,.18,.72,.2,shirt,-.45,1.28,0),armR=cube(player,.18,.72,.2,shirt,.45,1.28,0);
player.position.set(0,0,8);player.visible=true;
// Cars and multiple vehicles
const carDefs=[{name:'서울 세단',color:0x159fc4,speed:42,price:0},{name:'스포츠 쿠페',color:0xe33e4f,speed:58,price:18000},{name:'오프로드 SUV',color:0x71904a,speed:38,price:12000},{name:'택시',color:0xf0c63c,speed:34,price:5000},{name:'슈퍼카',color:0x9b65db,speed:72,price:60000}];
const cars=[];
function makeCar(def,index,x,z){
 const g=new THREE.Group();const paint=new THREE.MeshPhysicalMaterial({color:def.color,metalness:.65,roughness:.22,clearcoat:1});
 cube(g,2.15,.68,4.5,paint,0,.8,0);cube(g,1.78,.72,2.05,glass[1],0,1.48,-.25);
 cube(g,2,.12,.18,mat(0x17212a,.3,.5),0,1.88,-.25);
 for(const wx of [-1.12,1.12])for(const wz of [-1.45,1.45]){let wh=new THREE.Mesh(new THREE.CylinderGeometry(.46,.46,.28,18),mat(0x080b10));wh.rotation.z=Math.PI/2;wh.position.set(wx,.48,wz);g.add(wh);let hub=new THREE.Mesh(new THREE.CylinderGeometry(.22,.22,.3,16),mat(0xb7c9d0,.2,.8));hub.rotation.z=Math.PI/2;hub.position.set(wx,.48,wz);g.add(hub);}
 for(const xx of [-.7,.7]){cube(g,.45,.16,.12,mat(0xe8f8ff,.2,.2),xx,.92,2.28);cube(g,.45,.16,.12,mat(0xff243a),xx,.9,-2.28);}
 g.position.set(x,0,z);g.userData={def,index,heading:0,owned:index===0};scene.add(g);cars.push(g);return g;
}
const myCars=carDefs.map((d,i)=>makeCar(d,i, i===0?0:18+i*5, i===0?8:18));
let activeCar=null,keys={},started=false,cash=50000,wanted=0,missionIndex=0,missionActive=false,missionTarget=null,garageOpen=false,inside=null;
const police=[];
for(let i=0;i<3;i++){let p=makeCar({name:'경찰차',color:0x17283b,speed:43},100+i, -30-i*7,-60-i*10);p.scale.set(.95,.95,.95);p.userData.police=true;p.userData.lamp=new THREE.PointLight(0x318dff,20,18);p.add(p.userData.lamp);police.push(p);}
const missions=[{title:'첫 배달',desc:'편의점 근처의 배달 지점으로 이동하세요.',target:new THREE.Vector3(36,0,35),reward:12000},{title:'도심 관광',desc:'남쪽 광장의 체크포인트를 방문하세요.',target:new THREE.Vector3(-105,0,175),reward:18000},{title:'차량 테스트',desc:'랜드마크 타워 앞까지 운전하세요.',target:new THREE.Vector3(-185,0,-185),reward:25000}];
const marker=new THREE.Mesh(new THREE.TorusGeometry(3,.25,8,32),new THREE.MeshBasicMaterial({color:0x20eaff}));marker.rotation.x=Math.PI/2;marker.position.y=.5;scene.add(marker);marker.visible=false;
function toast(t){const el=document.getElementById('toast');el.textContent=t;el.style.opacity=1;clearTimeout(toast.timer);toast.timer=setTimeout(()=>el.style.opacity=0,1900);}
function updateHUD(){document.getElementById('cash').textContent='₩ '+Math.round(cash/1000)+'만';document.getElementById('wanted').textContent='★'.repeat(wanted)+'☆'.repeat(5-wanted);}
function setMission(i){missionIndex=i;missionActive=true;missionTarget=missions[i].target;marker.position.set(missionTarget.x,.5,missionTarget.z);marker.visible=true;document.getElementById('missionTitle').textContent=missions[i].title;document.getElementById('missionText').textContent=missions[i].desc+' 보상 ₩'+missions[i].reward.toLocaleString();}
function openMenu(title,html){document.getElementById('menuContent').innerHTML='<h2>'+title+'</h2>'+html;document.getElementById('modal').style.display='flex';}
document.getElementById('close').onclick=()=>document.getElementById('modal').style.display='none';
function garageMenu(){const rows=carDefs.map((d,i)=>{let owned=myCars[i].userData.owned;return `<div class="menurow"><span>${d.name}<br><small>최고속도 ${d.speed} km/h · ${owned?'보유':'가격 ₩'+d.price.toLocaleString()}</small></span><button onclick="window.buyCar(${i})">${owned?'탑승':'구매'}</button></div>`}).join('');
openMenu('차고 & 튜닝',`<p>차량을 구매하거나 원하는 차량으로 교체하고 성능을 조정하세요.</p>${rows}<div class="menurow"><span>엔진 출력 <b id="powerVal">1.0x</b></span><input id="power" type="range" min="1" max="1.5" step=".05" value="1"></div><div class="menurow"><span>차체 색상</span><div class="choice"><button onclick="window.paint(0x159fc4)">블루</button><button onclick="window.paint(0xe33e4f)">레드</button><button onclick="window.paint(0xeeeeee)">화이트</button><button onclick="window.paint(0x222831)">블랙</button></div></div><button onclick="window.applyTune()">튜닝 적용</button>`);}
window.buyCar=(i)=>{const c=myCars[i];if(!c.userData.owned){if(cash<carDefs[i].price){toast('잔액이 부족합니다.');return;}cash-=carDefs[i].price;c.userData.owned=true;updateHUD();}if(activeCar)activeCar.visible=true;activeCar=c;player.visible=false;c.visible=true;document.getElementById('modal').style.display='none';toast(carDefs[i].name+' 탑승');};
window.paint=(color)=>{if(activeCar){activeCar.children[0].material.color.setHex(color);toast('도색 변경');}};
window.applyTune=()=>{if(!activeCar)return;let p=Number(document.getElementById('power').value);activeCar.userData.power=p;document.getElementById('powerVal').textContent=p.toFixed(2)+'x';toast('튜닝 적용 완료');};
function missionMenu(){openMenu('미션 목록',missions.map((m,i)=>`<div class="menurow"><span><b>${m.title}</b><br>${m.desc}</span><button onclick="window.startMission(${i})">시작</button></div>`).join('')+'<p>미션을 완료하면 보상금을 받을 수 있습니다.</p>');}
window.startMission=(i)=>{setMission(i);document.getElementById('modal').style.display='none';toast('미션 시작: '+missions[i].title);};
function enterBuilding(zone){inside=zone;const old=scene.getObjectByName('interior');if(old)scene.remove(old);const room=new THREE.Group();room.name='interior';scene.add(room);cube(room,24,.3,24,mat(0x39434a),0,-.02,0);cube(room,24,5,.3,mat(0x65747b),0,2.5,-12);cube(room,24,5,.3,mat(0x65747b),0,2.5,12);cube(room,.3,5,24,mat(0x65747b),-12,2.5,0);cube(room,.3,5,24,mat(0x65747b),12,2.5,0);cube(room,5,1,3,mat(0x9b7652),-5,.6,-5);cube(room,3,1.2,3,mat(0x7a9eaa),5,.7,-5);cube(room,4,.8,2,mat(0x9b7652),0,.4,5);player.position.set(0,0,8);player.rotation.y=Math.PI;camera.position.set(0,8,19);toast(zone.name+' 내부에 들어왔습니다. E로 나가기');}
function exitBuilding(){inside=null;const old=scene.getObjectByName('interior');if(old)scene.remove(old);player.position.set(doorZones[0].pos.x,0,doorZones[0].pos.z+10);toast('건물 밖으로 나왔습니다.');}
function interact(){if(inside){exitBuilding();return;}if(activeCar){return;}let near=null,dist=999;for(const z of doorZones){let d=player.position.distanceTo(z.pos);if(d<11&&d<dist){near=z;dist=d;}}if(near){enterBuilding(near);return;}let nearest=null;for(const c of myCars){let d=player.position.distanceTo(c.position);if(d<7&&d<dist){nearest=c;dist=d;}}if(nearest){if(!nearest.userData.owned){toast('차고에서 구매해야 합니다.');return;}activeCar=nearest;player.visible=false;activeCar.visible=true;toast(nearest.userData.def.name+' 탑승');return;}if(player.position.distanceTo(garageZone)<27){garageMenu();return;}toast('가까이에서 차량이나 건물 입구를 찾아보세요.');}
function leaveCar(){if(!activeCar)return;player.position.copy(activeCar.position).add(new THREE.Vector3(3,0,0));player.visible=true;activeCar=null;toast('차량에서 내렸습니다.');}
function reset(){if(activeCar){activeCar.position.set(0,0,8);activeCar.userData.heading=0;}else player.position.set(0,0,8);toast('시작 지점으로 이동했습니다.');}
addEventListener('keydown',e=>{let k=e.key.toLowerCase();keys[k]=true;if(k===' ')e.preventDefault();if(k==='e')interact();if(k==='f')leaveCar();if(k==='r')reset();if(k==='m')missionMenu();if(k==='g')garageMenu();});
addEventListener('keyup',e=>keys[e.key.toLowerCase()]=false);
document.querySelectorAll('[data-key]').forEach(el=>{const k=el.dataset.key;const down=e=>{e.preventDefault();keys[k]=true;el.classList.add('down')},up=e=>{e.preventDefault();keys[k]=false;el.classList.remove('down')};el.addEventListener('pointerdown',down);['pointerup','pointercancel','pointerleave'].forEach(ev=>el.addEventListener(ev,up));});
document.querySelectorAll('[data-action]').forEach(el=>el.addEventListener('pointerdown',e=>{e.preventDefault();if(el.dataset.action==='mission')missionMenu();if(el.dataset.action==='garage')garageMenu();}));
let heading=0,speed=0,last=performance.now(),lastWanted=0;
const clock=new THREE.Clock();
function clamp(v,a,b){return Math.max(a,Math.min(b,v));}
function moveActor(dt){
 let f=(keys.w||keys.arrowup?1:0)-(keys.s||keys.arrowdown?1:0),s=(keys.a||keys.arrowleft?1:0)-(keys.d||keys.arrowright?1:0);
 if(activeCar){
  let max=activeCar.userData.def.speed*(activeCar.userData.power||1);if(keys.shift)max*=1.35;
  if(f>0)speed+=24*dt;else if(f<0)speed-=30*dt;else speed-=Math.sign(speed)*10*dt;
  if(keys.space)speed*=Math.pow(.04,dt);speed=clamp(speed,-12,max);
  activeCar.userData.heading+=(s)*(.8+Math.abs(speed)/max)*dt*Math.sign(speed||1);
  activeCar.rotation.y=activeCar.userData.heading;
  activeCar.position.x+=Math.sin(activeCar.userData.heading)*speed*dt;
  activeCar.position.z+=Math.cos(activeCar.userData.heading)*speed*dt;
  activeCar.position.x=clamp(activeCar.position.x,-560,560);activeCar.position.z=clamp(activeCar.position.z,-560,560);
 }else{
  speed=0;if(inside){const v=5*dt;player.position.x+=s*v;player.position.z-=f*v;}
  else{let run=keys.shift?1.7:1;const angle=Math.atan2(s,f||.0001);if(f||s){let dir=new THREE.Vector3(s,0,-f).normalize();player.position.addScaledVector(dir,7*run*dt);player.rotation.y=Math.atan2(dir.x,dir.z);}}
  player.position.x=clamp(player.position.x,-570,570);player.position.z=clamp(player.position.z,-570,570);
 }
}
function updatePolice(dt){
 if(wanted>0&&activeCar){police.forEach((p,i)=>{let dir=activeCar.position.clone().sub(p.position);dir.y=0;let d=dir.length();if(d>7){dir.normalize();p.position.addScaledVector(dir,(12+wanted*3)*dt);p.rotation.y=Math.atan2(dir.x,dir.z);}if(d<5&&performance.now()-lastWanted>2500){cash=Math.max(0,cash-1000);updateHUD();lastWanted=performance.now();toast('경찰에게 잡혔습니다! 벌금 ₩1,000');}});}else police.forEach((p,i)=>{p.position.x+=(Math.sin(performance.now()*.0003+i)*.3)*dt;});
}
function checkMission(){if(missionActive){const pos=activeCar?activeCar.position:player.position;if(pos.distanceTo(missionTarget)<9){cash+=missions[missionIndex].reward;updateHUD();missionActive=false;marker.visible=false;toast('미션 완료! 보상 ₩'+missions[missionIndex].reward.toLocaleString());document.getElementById('missionText').textContent='미션 완료! 다음 미션을 선택하세요.';}}}
function nearestPrompt(){let p=document.getElementById('prompt'),msg='';if(activeCar)msg='F 또는 내리기 버튼 · 차량에서 내리기';else if(inside)msg='E · 건물 밖으로 나가기';else{for(const c of myCars)if(c.userData.owned&&player.position.distanceTo(c.position)<7){msg='E · '+c.userData.def.name+' 탑승';break;}if(!msg)for(const z of doorZones)if(player.position.distanceTo(z.pos)<11){msg='E · '+z.name+' 들어가기';break;}if(!msg&&player.position.distanceTo(garageZone)<27)msg='차고 · G 버튼으로 차량 구매/튜닝';}p.textContent=msg;p.style.opacity=msg?1:0;}
function animate(now){requestAnimationFrame(animate);let dt=Math.min((now-last)/1000,.035);last=now;if(started){moveActor(dt);updatePolice(dt);checkMission();nearestPrompt();}
 const target=activeCar?activeCar.position:player.position;const angle=activeCar?activeCar.userData.heading:player.rotation.y;const offset=new THREE.Vector3(0,activeCar?6:5,activeCar?-12:-10).applyAxisAngle(new THREE.Vector3(0,1,0),angle);camera.position.lerp(target.clone().add(offset),.09);camera.lookAt(target.x,target.y+1.2,target.z);
 document.getElementById('speed').textContent=String(Math.round(Math.abs(speed)*3.6)).padStart(2,'0');renderer.render(scene,camera);}
requestAnimationFrame(animate);
document.getElementById('play').onclick=()=>{started=true;document.getElementById('start').style.display='none';setMission(0);toast('서울에 오신 것을 환영합니다!');};
document.getElementById('close').onclick=()=>document.getElementById('modal').style.display='none';
document.getElementById('modal').addEventListener('pointerdown',e=>{if(e.target.id==='modal')document.getElementById('modal').style.display='none';});
addEventListener('resize',()=>{camera.aspect=innerWidth/innerHeight;camera.updateProjectionMatrix();renderer.setSize(innerWidth,innerHeight);});
updateHUD();
</script>
</body></html>
