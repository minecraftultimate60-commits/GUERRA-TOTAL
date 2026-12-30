# GUERRA-TOTAL

<!DOCTYPE html>
<html lang="pt-BR"><head><meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1, viewport-fit=cover, user-scalable=no">
<title>Guerra Total: Zona de Conflito</title>
<meta name="claude:search" content="Jogo de guerra 3D em terceira pessoa em mundo aberto, no navegador. O jogador cumpre missões, dirige veículos e enfrenta tropas e um tanque chefe, com clima e ciclo de dia e noite. Funciona com teclado e mouse ou toque.">
<style>
html,body{margin:0;height:100%;overflow:hidden;background:#121a14;color:#f0ead8;font:15px system-ui,sans-serif;touch-action:none;user-select:none}
canvas{display:block}
.h{position:fixed;text-shadow:0 1px 3px #000;pointer-events:none}
#st{left:10px;top:calc(8px + env(safe-area-inset-top,0px));width:170px}
.b{height:8px;background:#0008;margin:2px 0 5px}.b i{display:block;height:100%}
#ms{right:10px;top:calc(52px + env(safe-area-inset-top,0px));text-align:right;max-width:46%}
#cr{left:50%;top:50%;transform:translate(-50%,-50%);font-size:26px}
#tip{left:0;right:0;top:64%;text-align:center}
#fl{inset:0;background:#c22;opacity:0}
#rd{left:10px;top:calc(150px + env(safe-area-inset-top,0px));border-radius:50%;background:#0d130fbb;border:1px solid #b9a66a}
button,select,input{font:inherit;background:#26321fdd;color:#f0ead8;border:1px solid #b9a66a;border-radius:4px;padding:10px 14px}
#menu{position:fixed;inset:0;display:flex;flex-direction:column;justify-content:center;gap:10px;padding:env(safe-area-inset-top,16px) 8vw;background:linear-gradient(90deg,#0d130ff2,#0d130f55);overflow:auto}
h1{font:900 clamp(34px,8vw,72px)/.95 Impact,"Arial Narrow",sans-serif;margin:0;color:#e2c46c}
#menu button{width:240px;text-align:left}p{max-width:52ch;margin:4px 0}
.t{position:fixed;width:62px;height:62px;border-radius:50%;padding:0;font:600 11px system-ui;display:none;flex-direction:column;align-items:center;justify-content:center;touch-action:none;border:2px solid #fff7;background:#0c140c88;margin:0 env(safe-area-inset-right,0px) env(safe-area-inset-bottom,0px) env(safe-area-inset-left,0px)}
.t b{font-size:20px;line-height:1.1}.t.on{background:#e2c46ccc;color:#111}
#joy{left:24px;bottom:24px;width:130px;height:130px}#joy i{width:56px;height:56px;border-radius:50%;background:#e2c46ccc;pointer-events:none}
body.rot{position:fixed;top:0;transform-origin:0 0;transform:rotate(90deg)}
#pz{position:fixed;right:10px;top:calc(6px + env(safe-area-inset-top,0px))}
[hidden]{display:none!important}
</style></head><body>
<div id="fl" class="h"></div>
<div id="st" class="h"></div><canvas id="rd" class="h" width="110" height="110"></canvas><div id="ms" class="h"></div><div id="cr" class="h">+</div><div id="tip" class="h"></div>
<button id="pz">Pausa</button>
<button class="t" id="joy" aria-label="Mover"><i></i></button>
<button class="t" data-k="fire" style="right:22px;bottom:42px;width:92px;height:92px;background:#a82a1eaa"><b>◎</b>Atirar</button>
<button class="t" data-k="Space" style="right:128px;bottom:20px"><b>⤒</b>Pular</button>
<button class="t" data-k="ShiftLeft" style="left:34px;bottom:168px"><b>»</b>Correr</button>
<button class="t" data-k="KeyG" style="right:126px;bottom:92px"><b>●</b>Granada</button>
<button class="t" data-k="KeyR" style="right:38px;bottom:144px"><b>↻</b>Recarga</button>
<button class="t" data-k="KeyE" style="right:110px;bottom:165px"><b>✋</b>Usar</button>
<button class="t" data-k="KeyF" style="right:24px;bottom:215px"><b>⛟</b>Veículo</button>
<div id="menu">
<h1 id="ttl">Guerra Total:<br>Zona de Conflito</h1>
<p id="msg">A Aliança Azul resiste à Legião Rubra. Cumpra quatro operações e destrua o tanque Colosso.</p>
<button id="play">Jogar</button><button id="re" hidden>Reiniciar campanha</button>
<button id="bc">Configurações</button><button id="bk">Créditos</button><button id="hz">Jogar na horizontal</button>
<div id="cfg" hidden><p>Gráficos <select id="q"><option value="0">Leves (celular)</option><option value="1">Altos, com sombras</option></select></p><p>Sensibilidade <input id="sen" type="range" min="1" max="8" value="3"></p><p>Volume <input id="vol" type="range" min="0" max="10" value="6"></p></div>
<p id="cred" hidden>Jogo de ficção criado com Claude, renderizado com Three.js. Facções e equipamentos são inventados.</p>
<p>WASD move, mouse mira, clique atira, Espaço pula, Shift corre, E interage, F entra ou sai de veículos, R recarrega, G lança granada.</p>
</div>
<script src="https://cdnjs.cloudflare.com/ajax/libs/three.js/r128/three.min.js"></script>
<script>
const $=s=>document.getElementById(s),T=THREE,R=(a,b)=>a+Math.random()*(b-a),V=(x,y,z)=>new T.Vector3(x,y,z);
const touch=matchMedia('(pointer:coarse)').matches;
const ren=new T.WebGLRenderer({antialias:true,powerPreference:'high-performance'});document.body.prepend(ren.domElement);
const sc=new T.Scene(),cam=new T.PerspectiveCamera(68,1,.3,900);
sc.background=new T.Color();sc.fog=new T.Fog(0,60,420);
const hemi=new T.HemisphereLight(0xbfd8ff,0x4a3f2a,.7),sun=new T.DirectionalLight(0xfff0d0,1),boom=new T.PointLight(0xff8a30,0,70);
sc.add(hemi,sun,sun.target,boom);
Object.assign(sun.shadow.camera,{left:-55,right:55,top:55,bottom:-55,far:300});sun.shadow.mapSize.set(1024,1024);
let rot=false;
$('hz').onclick=async()=>{if(rot){rot=false;document.exitFullscreen&&document.fullscreenElement&&document.exitFullscreen()}else{try{await document.documentElement.requestFullscreen();await screen.orientation.lock('landscape')}catch(e){rot=innerHeight>innerWidth}}quality()};
function quality(){const h=$('q').value==1;ren.shadowMap.enabled=h;sun.castShadow=h;const r=rot&&innerHeight>innerWidth,W=r?innerHeight:innerWidth,Hh=r?innerWidth:innerHeight,s=document.body.style;document.body.classList.toggle('rot',r);s.width=W+'px';s.height=Hh+'px';s.left=r?innerWidth+'px':'0';ren.setPixelRatio(Math.min(devicePixelRatio,h?2.5:2));ren.setSize(W,Hh);cam.aspect=W/Hh;cam.updateProjectionMatrix();sc.traverse(o=>{if(o.material)o.material.needsUpdate=true})}
$('q').value=touch?0:1;$('q').onchange=quality;addEventListener('resize',quality);

// terreno
function tex(draw,n){const c=document.createElement('canvas');c.width=c.height=128;draw(c.getContext('2d'));const t=new T.CanvasTexture(c);t.wrapS=t.wrapT=T.RepeatWrapping;t.repeat.set(n,n);t.anisotropy=8;return t}
const win=tex(x=>{x.fillStyle='#ddd';x.fillRect(0,0,128,128);for(let i=0;i<16;i++){x.fillStyle=Math.random()<.15?'#e8b85a':'#222a33';x.fillRect(i%4*32+7,(i/4|0)*32+6,18,21)}},2);
const flat=[[0,0,45],[0,180,75],[-180,-40,55],[170,-70,45],[60,-220,60]];
function H(x,z){let h=Math.sin(x*.035)*Math.cos(z*.028)*5+Math.sin((x+z)*.011)*4+Math.pow(Math.max(0,Math.hypot(x,z)-280)/22,2)*(3+Math.sin(x*.07)+Math.cos(z*.06));for(const[a,b,r]of flat)h*=Math.min(1,Math.max(0,(Math.hypot(x-a,z-b)-r)/40));return h}
const mats={},M=c=>mats[c]||(mats[c]=new T.MeshStandardMaterial({color:c,roughness:.85,flatShading:true}));
{const g=new T.PlaneGeometry(900,900,150,150);g.rotateX(-Math.PI/2);const p=g.attributes.position,col=[];
for(let i=0;i<p.count;i++){const x=p.getX(i),z=p.getZ(i),y=H(x,z);p.setY(i,y);const c=new T.Color(y>45?0xe8edf0:y>18?0x6d675c:0x4d6336).multiplyScalar(R(.85,1.1));col.push(c.r,c.g,c.b)}
g.setAttribute('color',new T.Float32BufferAttribute(col,3));g.computeVertexNormals();const m=new T.Mesh(g,new T.MeshStandardMaterial({map:tex(x=>{for(let i=0;i<4096;i++){const v=R(190,255)|0;x.fillStyle=`rgb(${v},${v},${v})`;x.fillRect(i%64*2,(i/64|0)*2,2,2)}},160),vertexColors:true,roughness:1}));m.receiveShadow=true;sc.add(m)}
function box(w,h,d,c,x,y,z,par=sc){const m=new T.Mesh(new T.BoxGeometry(w,h,d),M(c));m.position.set(x,y,z);m.castShadow=m.receiveShadow=true;par.add(m);return m}
const walls=[],trees=[];
function solid(w,h,d,c,x,z){const m=box(w,h,d,c,x,H(x,z)+h/2,z);walls.push(new T.Box3(V(x-w/2,-5,z-d/2),V(x+w/2,H(x,z)+h,z+d/2)));return m}
// cidade destruída
for(let i=-2;i<=2;i++)for(let j=-2;j<=2;j++){if(!i||!j)continue;const x=i*26,z=180+j*26,h=R(5,22);solid(13,h,13,0,x,z).material=new T.MeshStandardMaterial({color:[0x9a948a,0xb09278,0x7d8288][(i+j+6)%3],map:win,roughness:.8});for(let k=0;k<5;k++)box(R(1,4),R(.5,3),R(1,4),0x55504a,x+R(-9,9),R(0,1),z+R(-9,9)).rotation.set(R(0,1),R(0,3),R(0,1));box(3,R(2,5),3,0x3c3a37,x+R(-5,5),h+1,z+R(-5,5));box(14,.6,14,0x3c3a37,x,h,z)}
// bases
for(const[x,z,c]of[[-180,-40,0x6b3a32],[170,-70,0x34506b],[0,0,0x34506b]]){for(const[a,b]of[[-22,-18],[22,-18],[-22,18]])solid(12,5,9,c,x+a,z+b);solid(4,14,4,0x555a50,x+28,z+24);box(7,3,7,c,x+28,15,z+24);for(let i=-30;i<=30;i+=6)if(Math.abs(i)>8)box(5,1.3,1.5,0x9a8a62,x+i,.6,z+34)}
// florestas
{const n=1400,tr=new T.InstancedMesh(new T.CylinderGeometry(.3,.5,3,5),M(0x4a3625),n),lf=new T.InstancedMesh(new T.ConeGeometry(2.4,7,6),M(0x24462a),n),o=new T.Object3D();
for(let i=0;i<n;){const x=R(-320,320),z=R(-320,320);if(flat.some(f=>Math.hypot(x-f[0],z-f[1])<f[2]+8))continue;const s=R(.7,1.5);o.scale.setScalar(s);o.position.set(x,H(x,z)+1.5*s,z);o.updateMatrix();tr.setMatrixAt(i,o.matrix);o.position.y+=4*s;o.updateMatrix();lf.setMatrixAt(i++,o.matrix);trees.push([x,z,.5*s])}
lf.castShadow=true;sc.add(tr,lf)}
{const n=6000,g=new T.InstancedMesh(new T.ConeGeometry(.18,.7,3),M(0x6d8a42),n),o=new T.Object3D();for(let i=0;i<n;i++){const x=R(-220,220),z=R(-220,220);o.position.set(x,H(x,z)+.25,z);o.scale.setScalar(R(.6,1.5));o.updateMatrix();g.setMatrixAt(i,o.matrix)}sc.add(g)}

// personagens e veículos
function soldier(c){const g=new T.Group(),a=g.arms=new T.Group(),skin=0xc89b78;box(.82,1,.45,c,0,1.5,0,g);box(.9,.62,.56,0x3b432d,0,1.66,0,g);box(.62,.7,.3,0x4a4a32,0,1.6,-.42,g);box(.86,.14,.52,0x1c1c18,0,1.08,0,g);box(.44,.46,.44,skin,0,2.27,0,g);box(.56,.24,.58,0x33402c,0,2.55,0,g);box(.36,.08,.04,0x151515,0,2.32,.23,g);
const limb=(p,q,w,col)=>{const u=V(...p),v=V(...q),m=box(w,w,u.distanceTo(v),col,0,0,0,a);m.position.copy(u).lerp(v,.5);m.lookAt(v)};
limb([-.54,0,0],[-.62,-.45,.2],.28,c);limb([-.62,-.45,.2],[-.3,-.3,.65],.22,c);limb([.54,0,0],[.45,-.42,.55],.28,c);limb([.45,-.42,.55],[-.15,-.22,1.2],.22,c);box(.18,.18,.18,skin,-.28,-.3,.66,a);box(.18,.18,.18,skin,-.17,-.24,1.2,a);
box(.18,.26,.9,0x2b3036,-.24,-.14,.85,a);box(.09,.09,.75,0x555d66,-.24,-.1,1.65,a);box(.15,.28,.45,0x7a5a34,-.24,-.18,.22,a);box(.13,.42,.2,0x15171a,-.24,-.44,.95,a);box(.1,.12,.4,0x111111,-.24,.07,.8,a);a.position.y=1.9;g.add(a);
g.legs=[-.23,.23].map(x=>{const p=new T.Group();p.position.set(x,1,0);box(.34,.85,.36,0x2d3128,0,-.42,0,p);box(.36,.22,.5,0x17140f,0,-.9,.06,p);g.add(p);return p});sc.add(g);return g}
function vehicle(type,x,z,c){const g=new T.Group(),tank=type!='Jipe'&&type!='Caminhão',L=type=='Jipe'?4:6;box(3,1.1,L,c,0,1.2,0,g);
if(tank){for(const s of[-1.7,1.7])box(.8,1,L+.6,0x1d1f1c,s,.7,0,g);const t=g.turret=new T.Group();t.position.y=2.3;box(2.2,1,2.6,c,0,0,0,t);box(.35,.35,4,0x222222,0,0,3,t);g.add(t)}
else{box(2.8,1.3,1.8,c,0,2.3,type=='Jipe'?0:1.8,g);if(type=='Caminhão')box(3,2,3.4,0x66704a,0,2.7,-1.2,g);for(const a of[-1.6,1.6])for(const b of[-L/3,L/3]){const w=new T.Mesh(new T.CylinderGeometry(.75,.75,.6,10),M(0x151515));w.rotation.z=Math.PI/2;w.position.set(a,.75,b);g.add(w)}}
g.position.set(x,H(x,z),z);sc.add(g);return{g,type,tank,v:0,hp:{Jipe:150,'Caminhão':250,Tanque:500}[type]}}

let units=[],cars=[],fx=[],P,S,run=false,yaw=0,pitch=.15,K={},time=60,msg='',msgT=0;
const beam=new T.Mesh(new T.CylinderGeometry(1,1,120,8,1,true),new T.MeshBasicMaterial({color:0xffd34d,transparent:true,opacity:.3,depthWrite:false}));sc.add(beam);
function unit(team,x,z,boss){const g=boss?vehicle('Tanque',x,z,0x7a201a).g:soldier(team?0x8c2f25:0x2f5f8c);if(boss)g.scale.setScalar(2);g.position.set(x,H(x,z),z);const u={g,team,boss,hp:boss?1500:team?60:140,cd:R(0,2),home:g.position.clone(),alert:false};units.push(u);return u}
const squad=(n,team,x,z,r=30)=>{for(let i=0;i<n;i++)unit(team,x+R(-r,r),z+R(-r,r))};
const MIS=[
['Limpe a cidade em ruínas',0,180,()=>squad(8,1,0,180,45)],
['Recupere os dados na base inimiga (E)',-180,-40,()=>squad(9,1,-180,-40)],
['Proteja os aliados no posto avançado',170,-70,()=>{squad(5,0,170,-70,15);squad(10,1,170,30,30)}],
['Chefe: destrua o tanque Colosso',60,-220,()=>{unit(1,60,-220,true);squad(6,1,60,-220,35)}]];
function say(t){msg=t;msgT=4}
function mission(i){S.m=i;try{localStorage.gt=JSON.stringify([i,S.xp,S.lv])}catch(e){}MIS[i][3]();units.forEach(u=>{if(u.team&&!u.patrol)u.goal=true});beam.position.set(MIS[i][1],60,MIS[i][2]);say('Nova missão: '+MIS[i][0])}
function reset(){units.forEach(u=>sc.remove(u.g));cars.forEach(c=>sc.remove(c.g));fx.forEach(f=>sc.remove(f.m));units=[];cars=[];fx=[];
if(P)sc.remove(P.g);P={g:soldier(0x3d7a55),hp:100,en:100,ammo:30,res:150,nade:3,cd:0,rl:0,vy:0,car:null};S={xp:0,lv:1,over:false};nades.forEach(n=>sc.remove(n.m));nades=[];let m=0;try{const d=JSON.parse(localStorage.gt);if(MIS[d[0]]){m=d[0];S.xp=d[1];S.lv=d[2]}}catch(e){}yaw=0;
for(const[x,z]of[[0,0],[170,-70]]){cars.push(vehicle('Jipe',x+10,z+8,0x56683f),vehicle('Caminhão',x-10,z+10,0x4d5a3a),vehicle('Tanque',x,z-14,0x3f5236))}
for(const[x,z]of[[90,90],[-90,110],[-90,-150]]){squad(3,1,x,z,15);units.slice(-3).forEach(u=>u.patrol=true)}
S.crates=[[8,-8],[30,150],[-150,-20],[150,-80],[40,-180]].map(([x,z])=>({m:box(1.6,1.2,1.6,0xb08a35,x,H(x,z)+.6,z),x,z}));
mission(m)}

function burst(p,n,c,s,size){for(let i=0;i<n;i++){const m=new T.Mesh(new T.BoxGeometry(size,size,size),new T.MeshBasicMaterial({color:c,transparent:true}));m.position.copy(p);sc.add(m);fx.push({m,v:V(R(-s,s),R(0,s*1.3),R(-s,s)),t:R(.4,1.1)})}}
function tracer(a,b,c){const m=new T.Line(new T.BufferGeometry().setFromPoints([a,b]),new T.LineBasicMaterial({color:c,transparent:true}));sc.add(m);fx.push({m,t:.07})}
let shake=0,nades=[],AC,nb,rainG;
const vol=()=>$('vol').value/10;
function noise(f,v){const s=AC.createBufferSource(),l=AC.createBiquadFilter(),g=AC.createGain();s.buffer=nb;s.loop=true;l.frequency.value=f;g.gain.value=v;s.connect(l);l.connect(g);g.connect(AC.destination);s.start();return[s,g]}
function audio(){try{if(AC)return AC.resume();AC=new(window.AudioContext||window.webkitAudioContext)();nb=AC.createBuffer(1,AC.sampleRate,AC.sampleRate);const d=nb.getChannelData(0);for(let i=0;i<d.length;i++)d[i]=R(-1,1);rainG=noise(2500,0)[1]}catch(e){}}
function snd(f,v,d){v*=vol();if(!AC||v<=0)return;const[s,g]=noise(f,v),t=AC.currentTime;g.gain.setValueAtTime(v,t);g.gain.exponentialRampToValueAtTime(.001,t+d);s.stop(t+d)}
function mark(){const c=$('cr');c.textContent='×';c.style.color='#ff5a40';setTimeout(()=>{c.textContent='+';c.style.color=''},150)}
function explode(p,dmg,team){burst(p,30,0xff8b25,14,.8);burst(p,14,0x333333,7,1.6);boom.position.copy(p).y+=3;boom.intensity=6;shake=Math.max(0,1-p.distanceTo(P.g.position)/80);snd(250,.15+shake,1.4);
units.filter(u=>u.team!=team).forEach(u=>{if(u.g.position.distanceTo(p)<9)hurt(u,dmg)});if(team&&P.g.position.distanceTo(p)<8)damage(dmg*.3)}
function hurt(u,d){u.hp-=d;u.alert=true;if(u.hp>0||u.dead)return;u.dead=true;const p=u.g.position;
if(u.boss){explode(p,0,0);u.g.turret.rotation.z=.5}else u.g.rotation.x=-Math.PI/2;
setTimeout(()=>sc.remove(u.g),4000);units=units.filter(a=>a!=u);
if(u.team){S.xp+=u.boss?500:25;const l=1+Math.floor(S.xp/150);if(l>S.lv){S.lv=l;P.res+=60;P.hp=100;say('Nível '+l+': '+['rifle Falcão (mais dano)','carregador de 45 tiros','colete Titã (menos dano)','munição de alto impacto'][Math.min(l-2,3)])}}}
function damage(d){if(S.over)return;if(P.car){P.car.hp-=d*(P.car.tank?.4:1);if(P.car.hp<=0){const c=P.car;leave();cars=cars.filter(a=>a!=c);sc.remove(c.g);explode(c.g.position,0,1)}return}
P.hp-=d*(S.lv>3?.6:1);$('fl').style.opacity=.4;if(P.hp<=0)end('Você caiu em combate')}
function end(t){S.over=true;run=false;$('ttl').textContent=t;$('msg').textContent='Pontuação: '+S.xp+' XP';const won=t[0]=='V';if(won)try{localStorage.removeItem('gt')}catch(e){}$('play').hidden=won;$('play').textContent='Tentar a missão de novo';$('re').hidden=false;show()}
const clear=(a,b)=>{const d=b.clone().sub(a),l=d.length(),r=new T.Ray(a,d.normalize()),q=V();return!walls.some(w=>r.intersectBox(w,q)&&q.distanceTo(a)<l)};
const up=(p,y)=>V(p.x,p.y+y,p.z);
function shoot(){const tank=P.car&&P.car.tank;if(P.car&&!tank)return;if(P.cd>0||P.rl>0)return;
if(!tank){if(!P.ammo)return reload();P.ammo--}P.cd=tank?1.4:.12;snd(tank?350:1800,tank?.9:.3,tank?.7:.1);
const o=cam.position.clone(),d=cam.getWorldDirection(V());let best=300,hit=null;
for(const u of units){if(!u.team)continue;const c=up(u.g.position,u.boss?3:1.5),t=c.clone().sub(o).dot(d);if(t>0&&t<best&&o.clone().addScaledVector(d,t).distanceTo(c)<(u.boss?5:1.1)&&clear(o,c)){best=t;hit=u}}
if(!hit){const q=V(),r=new T.Ray(o,d);for(const w of walls)if(r.intersectBox(w,q))best=Math.min(best,q.distanceTo(o));for(let t=8;t<best;t+=3){const p=o.clone().addScaledVector(d,t);if(p.y<H(p.x,p.z)){best=t;break}}}
const e=o.clone().addScaledVector(d,best),a=up(P.g.position,tank?2.6:1.75);if(!tank)a.add(V(Math.sin(yaw)*2-Math.cos(yaw)*.25,0,Math.cos(yaw)*2+Math.sin(yaw)*.25));tracer(a,e,0xffe08a);burst(a.clone().addScaledVector(d,1.5),2,0xfff0a0,2,.12);if(hit)mark();
units.forEach(u=>{if(u.g.position.distanceTo(P.g.position)<60)u.alert=true});
if(tank){explode(e,200,0);if(hit&&hit.boss)hurt(hit,0)}else{burst(e,4,0xffc060,5,.15);if(hit)hurt(hit,S.lv>4?38:S.lv>1?28:20)}}
function reload(){const max=S.lv>2?45:30;if(P.rl<=0&&P.res&&P.ammo<max)P.rl=1.4}
function leave(){const c=P.car;P.car=null;P.g.visible=true;P.g.position.x+=Math.cos(c.g.rotation.y)*4;P.g.position.z-=Math.sin(c.g.rotation.y)*4}
function press(k){if(!run)return;if(k=='KeyR')reload();if(k=='KeyG'&&!P.car&&P.nade){P.nade--;const m=box(.35,.35,.35,0x222a18,0,0,0);m.position.copy(up(P.g.position,2));nades.push({m,t:1.6,v:V(Math.sin(yaw)*22,9-pitch*14,Math.cos(yaw)*22)})}
if(k=='KeyF'){if(P.car)leave();else{const c=cars.find(c=>c.g.position.distanceTo(P.g.position)<7);if(c){P.car=c;P.g.visible=false;yaw=c.g.rotation.y}}}
if(k=='KeyE'){const p=P.g.position,c=S.crates.find(c=>Math.hypot(c.x-p.x,c.z-p.z)<4);
if(c){P.hp=100;P.res+=90;P.nade=3;sc.remove(c.m);S.crates=S.crates.filter(a=>a!=c);say('Suprimentos coletados')}
else if(S.m==1&&Math.hypot(p.x+180,p.z+40)<12){say('Dados recuperados');S.xp+=100;mission(2)}}}
function collide(p,r){for(const w of walls){const a=w.min,b=w.max;if(p.x>a.x-r&&p.x<b.x+r&&p.z>a.z-r&&p.z<b.z+r&&p.y<b.y){const d=[p.x-a.x+r,b.x+r-p.x,p.z-a.z+r,b.z+r-p.z],i=d.indexOf(Math.min(...d));if(i<2)p.x+=i?d[1]:-d[0];else p.z+=i==3?d[3]:-d[2]}}
for(const t of trees){const x=p.x-t[0],z=p.z-t[1],n=t[2]+r,d=x*x+z*z;if(d<n*n&&d>.0001){const k=n/Math.sqrt(d);p.x=t[0]+x*k;p.z=t[1]+z*k}}
p.x=Math.max(-330,Math.min(330,p.x));p.z=Math.max(-330,Math.min(330,p.z))}
const walk=(g,m,t)=>g.legs&&g.legs.forEach((l,i)=>l.rotation.x=m?Math.sin(t*10+i*Math.PI)*.7:0);

// clima
const rg=new T.BufferGeometry(),rp=new Float32Array(3600);for(let i=0;i<1200;i++)rp.set([R(-40,40),R(0,40),R(-40,40)],i*3);rg.setAttribute('position',new T.BufferAttribute(rp,3));
const rain=new T.Points(rg,new T.PointsMaterial({color:0xaac4dd,size:.22,transparent:true,opacity:.7}));rain.frustumCulled=false;sc.add(rain);
let flash=0,weather=0;const orb=new T.Mesh(new T.SphereGeometry(10,16,12),new T.MeshBasicMaterial({color:0xfff1bd,fog:false}));sc.add(orb);
function sky(dt){time+=dt;const a=time/240*Math.PI*2,day=Math.max(0,Math.min(1,Math.sin(a)*2+.4));weather=Math.floor(time/50)%4;
const c=new T.Color(0x0a1020).lerp(new T.Color([0x8fbbe0,0xaab3b4,0x6f7c88,0x3d4550][weather]),day);if(weather==3&&Math.random()<dt*.25)flash=1;flash=Math.max(0,flash-dt*4);c.lerp(new T.Color(0xffffff),flash*.6);
sc.background.copy(c);sc.fog.color.copy(c);sc.fog.near=weather==1?8:50;sc.fog.far=[450,110,230,190][weather];
const p=P.g.position;sun.position.set(p.x+Math.cos(a)*100,30+day*80,p.z+50);sun.target.position.copy(p);orb.position.set(p.x+Math.cos(a)*350,Math.sin(a)*220,p.z+175);orb.visible=weather<2;sun.intensity=day*(weather>1?.4:1.1)+.1+flash;hemi.intensity=.3+day*.45+flash;
rain.visible=weather>1;if(rainG)rainG.gain.value=run&&rain.visible?.08*vol():0;rain.position.set(p.x,p.y,p.z);if(rain.visible){for(let i=1;i<3600;i+=3){rp[i]-=dt*(weather==3?55:35);if(rp[i]<0)rp[i]=40}rg.attributes.position.needsUpdate=true}}

function update(dt){const c=P.car,body=c?c.g:P.g,p=body.position;
let f=(K.KeyW?1:0)-(K.KeyS?1:0)-joy.y,s=(K.KeyD?1:0)-(K.KeyA?1:0)+joy.x;
const fw=V(Math.sin(yaw),0,Math.cos(yaw)),rt=V(-Math.cos(yaw),0,Math.sin(yaw));
if(c){c.v+=(f*(c.tank?14:c.type=='Jipe'?32:22)-c.v)*dt*1.5;body.rotation.y-=s*dt*1.6*Math.min(1,Math.abs(c.v)/6+(c.tank?.6:0))*(c.v<0?-1:1);p.x+=Math.sin(body.rotation.y)*c.v*dt;p.z+=Math.cos(body.rotation.y)*c.v*dt;collide(p,2.5);p.y=H(p.x,p.z);
if(c.tank)c.g.turret.rotation.y=yaw-body.rotation.y;P.g.position.copy(p);if(Math.abs(c.v)>8)units.filter(u=>u.team&&!u.boss&&u.g.position.distanceTo(p)<3).forEach(u=>hurt(u,999))}
else{const move=Math.hypot(f,s)>.1,sprint=(K.ShiftLeft||K.ShiftRight)&&P.en>1&&move;P.en=Math.max(0,Math.min(100,P.en+(sprint?-20:12)*dt));
if(move){const v=fw.multiplyScalar(f).addScaledVector(rt,s).normalize();p.addScaledVector(v,(sprint?15:8)*dt)}collide(p,.6);
const g=H(p.x,p.z);if(K.Space&&p.y<=g+.05)P.vy=9;P.vy-=24*dt;p.y+=P.vy*dt;if(p.y<g){p.y=g;P.vy=0}P.g.rotation.y=yaw;P.g.arms.rotation.x=pitch;walk(P.g,move,time*(sprint?1.5:1))}
P.cd-=dt;if(P.rl>0&&(P.rl-=dt)<=0){const n=Math.min(P.res,(S.lv>2?45:30)-P.ammo);P.ammo+=n;P.res-=n}
const dist=c?15:5,h=c?5:2.8,look=V(Math.sin(yaw)*Math.cos(pitch),-Math.sin(pitch),Math.cos(yaw)*Math.cos(pitch));
cam.position.set(p.x,p.y+h,p.z).addScaledVector(look,-dist).addScaledVector(V(-Math.cos(yaw),0,Math.sin(yaw)),c?0:1.4);cam.position.y=Math.max(cam.position.y,H(cam.position.x,cam.position.z)+.8);
cam.lookAt(cam.position.clone().add(look));cam.position.x+=R(-shake,shake);cam.position.y+=R(-shake,shake);shake=Math.max(0,shake-dt*2);
if(K.fire)shoot();
// IA
for(const u of units){const g=u.g,q=g.position;let t=null,d=u.alert?110:55;
for(const o of units)if(o.team!=u.team){const k=q.distanceTo(o.g.position);if(k<d){d=k;t=o.g.position}}
const me=u.team&&q.distanceTo(P.g.position)<d;if(me){t=P.g.position;d=q.distanceTo(t)}
let dest=null;if(t){u.alert=true;g.rotation.y=Math.atan2(t.x-q.x,t.z-q.z);if(u.boss)g.turret.rotation.y=0;if(d>(u.boss?35:25))dest=t;
u.cd-=dt;if(u.cd<0&&d<90){u.cd=u.boss?3:R(.8,1.8);const a=up(q,u.boss?5:1.6),b=up(t,1.3);
if(clear(a,b)){tracer(a,b,u.team?0xff6040:0x60b0ff);snd(1100,.18*Math.max(0,1-q.distanceTo(P.g.position)/90),.08);if(u.boss){const e=b.clone();e.x+=R(-6,6);e.z+=R(-6,6);e.y-=1.3;setTimeout(()=>run&&explode(e,70,1),350)}else if(Math.random()<.55){if(me)damage(6);else{const o=units.find(o=>o.g.position==t);o&&hurt(o,7)}}}}}
else if(u.rush)dest=V(170,0,-70);else if(u.team){if(!u.to||q.distanceTo(u.to)<2)u.to=up(u.home,0).add(V(R(-12,12),0,R(-12,12)));dest=u.to}
if(dest){const k=V(dest.x-q.x,0,dest.z-q.z).normalize();q.addScaledVector(k,(u.boss?5:t?4.5:2)*dt);if(!t)g.rotation.y=Math.atan2(k.x,k.z)}collide(q,u.boss?5:.6);q.y=H(q.x,q.z);walk(g,!!dest,time)}
// missões
const foes=units.filter(u=>u.goal&&!u.dead);
if(S.m==0&&!foes.length){S.xp+=100;mission(1)}
else if(S.m==2){if(!units.some(u=>!u.team))end('Os aliados caíram');else if(!foes.length){S.xp+=150;mission(3)}}
else if(S.m==3&&!units.some(u=>u.boss))end('Vitória da Aliança Azul');
for(const e of fx){e.t-=dt;if(e.v){e.v.y-=14*dt;e.m.position.addScaledVector(e.v,dt)}e.m.material.opacity=Math.min(1,e.t*2);if(e.t<=0){sc.remove(e.m);e.m.geometry.dispose();e.m.material.dispose()}}
fx=fx.filter(e=>e.t>0);
if(S.m==2&&Math.hypot(p.x-170,p.z+70)<130)foes.forEach(u=>u.rush=u.alert=true);
for(const n of nades){const q=n.m.position;n.v.y-=24*dt;q.addScaledVector(n.v,dt);collide(q,.3);const g=H(q.x,q.z)+.2;if(q.y<g){q.y=g;n.v.multiplyScalar(.6);n.v.y*=-.7}if((n.t-=dt)<=0){explode(q.clone(),150,0);sc.remove(n.m)}}nades=nades.filter(n=>n.t>0);
const X=$('rd').getContext('2d'),sn=Math.sin(yaw),cs=Math.cos(yaw),dot=(w,col,s,edge)=>{const x=w.x-p.x,z=w.z-p.z;let a=(z*sn-x*cs)*.45,b=-(x*sn+z*cs)*.45;const l=Math.hypot(a,b);if(l>50){if(!edge)return;a*=50/l;b*=50/l}X.fillStyle=col;X.fillRect(55+a-s/2,55+b-s/2,s,s)};X.clearRect(0,0,110,110);cars.forEach(a=>dot(a.g.position,'#8c8',5));units.forEach(u=>dot(u.g.position,u.team?'#f54':'#6bf',u.boss?10:4));dot(beam.position,'#fd4',8,true);X.fillStyle='#fff';X.fillRect(53,52,4,7);boom.intensity*=Math.exp(-6*dt);$('fl').style.opacity*=.9;
// painel
const bar=(n,v,c)=>`${n} ${Math.ceil(v)}<div class="b"><i style="width:${Math.min(100,v)}%;background:${c}"></i></div>`;
$('st').innerHTML=bar('Vida',P.hp,'#d0533f')+bar('Energia',P.en,'#d9b441')+(c?c.type+' '+Math.ceil(c.hp):P.rl>0?'Recarregando…':`<b style="font-size:18px">${S.lv>1?'Falcão':'AR-7'} ${P.ammo}/${P.res}</b><br>${P.nade} granadas`)+`<br>Nível ${S.lv}, ${S.xp} XP`;
const[n,mx,mz]=MIS[S.m],ang=Math.atan2(mx-p.x,mz-p.z)-yaw,dir=['em frente','à esquerda','atrás','à direita'][(Math.round(ang/(Math.PI/2))%4+4)%4];
$('ms').innerHTML=`<b>${n}</b><br>${Math.round(Math.hypot(mx-p.x,mz-p.z))} m ${dir}<br>${foes.length} inimigos, ${['céu limpo','neblina','chuva','tempestade'][weather]}`;
msgT-=dt;const near=!c&&cars.find(a=>a.g.position.distanceTo(p)<7);$('tip').textContent=msgT>0?msg:near?'F: entrar no '+near.type:S.crates.some(a=>Math.hypot(a.x-p.x,a.z-p.z)<4)?'E: pegar suprimentos':''}

// controles
const joy={x:0,y:0};
function show(){$('menu').hidden=false;if(document.pointerLockElement)document.exitPointerLock()}
function start(){audio();$('menu').hidden=true;run=true;K={};if(touch)document.querySelectorAll('.t').forEach(b=>{b.style.display='flex';b.classList.remove('on')});else lock()}
function lock(){try{const r=ren.domElement.requestPointerLock();r&&r.catch(()=>{})}catch(e){}}
function pause(){if(!run)return;run=false;$('play').textContent='Continuar';$('re').hidden=false;show()}
$('play').onclick=()=>{if(S.over){reset();$('ttl').textContent='Guerra Total: Zona de Conflito'}start()};$('pz').onclick=pause;
$('re').onclick=()=>{try{localStorage.removeItem('gt')}catch(e){}reset();$('ttl').innerHTML='Guerra Total:<br>Zona de Conflito';$('play').hidden=false;start()};
$('bc').onclick=()=>$('cfg').hidden=!$('cfg').hidden;$('bk').onclick=()=>$('cred').hidden=!$('cred').hidden;
document.addEventListener('pointerlockchange',()=>{if(!document.pointerLockElement)pause()});
addEventListener('keydown',e=>{if(!run)return;if(e.code=='Space')e.preventDefault();if(e.code=='Escape')return pause();K[e.code]=true;if(!e.repeat)press(e.code)});
addEventListener('keyup',e=>K[e.code]=false);addEventListener('blur',()=>K={});
function aim(dx,dy){const s=$('sen').value*.001;yaw-=dx*s;pitch=Math.max(-.6,Math.min(.9,pitch+dy*s))}
const cv=ren.domElement,looks={},turn=(x,y)=>document.body.classList.contains('rot')?[y,-x]:[x,y],track=e=>looks[e.pointerId]=[e.clientX,e.clientY];
cv.onpointerdown=e=>{if(e.pointerType=='mouse'){if(e.button==0){K.fire=true;if(!document.pointerLockElement)lock()}}else track(e)};
addEventListener('pointermove',e=>{if(!run)return;if(e.pointerType=='mouse'){if(document.pointerLockElement||e.buttons)aim(...turn(e.movementX,e.movementY))}else{const l=looks[e.pointerId];if(l){const[x,y]=turn(e.clientX-l[0],e.clientY-l[1]);aim(x*2,y*2);track(e)}}});
addEventListener('pointerup',e=>{delete looks[e.pointerId];if(e.pointerType=='mouse')K.fire=false});addEventListener('pointercancel',e=>delete looks[e.pointerId]);
document.querySelectorAll('[data-k]').forEach(b=>{const k=b.dataset.k,sprint=k=='ShiftLeft';b.onpointerdown=e=>{K[k]=sprint?!K[k]:true;b.classList.toggle('on',K[k]);if(k=='fire')track(e);press(k)};b.onpointerup=b.onpointercancel=()=>{if(!sprint){K[k]=false;b.classList.remove('on')}}});
const J=$('joy'),knob=J.firstChild,stick=(x,y)=>{const l=Math.max(1,Math.hypot(x,y));joy.x=x/l;joy.y=y/l;knob.style.transform=`translate(${joy.x*38}px,${joy.y*38}px)`};
J.onpointerdown=J.onpointermove=e=>{if(!e.buttons)return;const r=J.getBoundingClientRect(),[x,y]=turn(e.clientX-r.left-r.width/2,e.clientY-r.top-r.height/2);stick(x/45,y/45)};
J.onpointerup=J.onpointercancel=()=>stick(0,0);

quality();reset();if(S.m){$('play').textContent='Continuar';$('re').hidden=false}let last=0;
ren.setAnimationLoop(t=>{const dt=Math.min(.05,(t-last)/1000);last=t;if(run)update(dt);else{const a=t*6e-5;cam.position.set(Math.sin(a)*90,35,180+Math.cos(a)*90);cam.lookAt(0,5,180)}sky(run?dt:0);ren.render(sc,cam)});
</script></body></html>
