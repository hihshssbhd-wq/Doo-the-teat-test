# Doo-the-teat-test
<!DOCTYPE html><html lang="en"><head><meta charset="utf-8"><title>Ragdoll Sandbox</title><meta name="mobile-web-app-capable" content="yes"><meta name="apple-mobile-web-app-capable" content="yes"><meta name="theme-color" content="#1b2230">
<meta name="viewport" content="width=device-width, initial-scale=1, viewport-fit=cover">
<style>
:root{--pn:#fffe;--fg:#222;--bd:#789;--ac:#d33;box-sizing:border-box;padding-top:env(safe-area-inset-top,0px);padding-bottom:env(safe-area-inset-bottom,0px)}
@media(prefers-color-scheme:dark){:root:not([data-theme=light]){--pn:#1c2230ee;--fg:#eee;--bd:#567}}
:root[data-theme=dark]{--pn:#1c2230ee;--fg:#eee;--bd:#567}
html{scroll-padding-top:env(safe-area-inset-top,0px);height:100%}
body{margin:0;height:100%;overflow:hidden;background:#6fb4e8;color:var(--fg);font:12px system-ui,sans-serif;touch-action:none;user-select:none;-webkit-user-select:none}
canvas{position:fixed;inset:0;width:100%;height:100%}
.bar{position:fixed;left:0;right:0;display:flex;flex-wrap:nowrap;overflow-x:auto;overflow-y:hidden;scrollbar-width:none;touch-action:pan-x;-webkit-overflow-scrolling:touch;gap:3px;padding:3px;background:var(--pn);z-index:2;align-items:center}.bar::-webkit-scrollbar,#sl::-webkit-scrollbar,#cl::-webkit-scrollbar{display:none}
#top{top:env(safe-area-inset-top,0px)}#bot{bottom:env(safe-area-inset-bottom,0px);flex-direction:column;align-items:stretch}
#sl,#cl{display:flex;gap:3px;flex-wrap:nowrap;overflow-x:auto;scrollbar-width:none;touch-action:pan-x;flex:none}
button{background:var(--pn);color:var(--fg);border:1px solid var(--bd);border-radius:6px;padding:3px 6px;font:11px system-ui,sans-serif;white-space:nowrap;flex:none;touch-action:pan-x}#pd button,#fm button{touch-action:none}
button.on{background:var(--ac);color:#fff;border-color:var(--ac)}
/* scrollable panels (TV) */
.tvs{overflow-y:auto;overscroll-behavior:contain}.tvs,.tvs *{touch-action:pan-y!important}.tvs>*{flex-shrink:0}
.tvs::-webkit-scrollbar{width:10px}.tvs::-webkit-scrollbar-thumb{background:#888;border-radius:5px}.tvs::-webkit-scrollbar-track{background:#8883}
#gh{position:fixed;z-index:5;pointer-events:none;background:var(--ac);color:#fff;padding:4px 8px;border-radius:6px;display:none}
input[type=range]{width:70px}
#mn{position:fixed;z-index:6;display:none;gap:4px;flex-direction:column;background:var(--pn);padding:4px;border-radius:8px;border:1px solid var(--bd)}
#top{flex-direction:column;align-items:stretch;gap:2px;overflow:hidden}.lane{display:flex;gap:3px;flex:none;width:100%;overflow-x:auto;overflow-y:hidden;scrollbar-width:none;touch-action:pan-x}.lane::-webkit-scrollbar{display:none}
#rdMenu{position:fixed;inset:0;z-index:30;display:flex;align-items:center;justify-content:center;padding:max(14px,env(safe-area-inset-top)) 14px max(14px,env(safe-area-inset-bottom));background:linear-gradient(#6fb4e8b8,#1b2230d9);-webkit-backdrop-filter:blur(7px);backdrop-filter:blur(7px);touch-action:manipulation;overflow-y:auto}
#rdMenu .card{width:min(320px,100%);margin:auto;padding:20px 18px 16px;border-radius:14px;background:#1b2230f2;color:#eef4fa;border:1px solid #567;text-align:center;box-shadow:0 10px 40px #0007}
#rdMenu h1{margin:0 0 4px;font:800 32px/1.05 system-ui,sans-serif;letter-spacing:-.5px;transform-origin:50% 0;animation:rdHang 1.6s ease-out 1}
#rdMenu p{margin:0 0 16px;font:13px/1.4 system-ui,sans-serif;color:#b9c7d6}
#rdMenu .col{display:flex;flex-direction:column;gap:8px}
#rdMenu button{width:100%;padding:12px 14px;font:600 16px system-ui,sans-serif;border-radius:9px;border:1px solid #567;background:#27314a;color:#eef4fa;touch-action:manipulation}
#rdMenu button:hover{background:#314060}
#rdMenu button.go{background:var(--ac);border-color:var(--ac);color:#fff;font-size:19px;padding:14px}
#rdMenu button.go:hover{background:#e84a4a}
#rdMenu button:focus-visible{outline:3px solid #cfe9f7;outline-offset:2px}
#rdMenu small{display:block;margin-top:12px;font:12px system-ui,sans-serif;color:#9fb0c2}
@keyframes rdHang{0%{transform:rotate(-9deg)}30%{transform:rotate(6deg)}55%{transform:rotate(-3deg)}80%{transform:rotate(1.5deg)}100%{transform:rotate(0)}}
@media(prefers-reduced-motion:reduce){#rdMenu h1{animation:none}}
#rdMenu .cover{display:block;width:calc(100% + 36px);margin:-20px -18px 14px;border-radius:14px 14px 0 0;height:auto}
#rdMenu h1{font-size:30px}
</style></head><body>
<canvas id="c"></canvas>
<div class="bar" id="top"></div>
<div class="bar" id="bot"><div id="sl"></div><div id="cl"></div></div>
<div id="gh"></div><div id="mn"></div>
<script>
var PCH={bh:10,sw:20,wm:15,met:5,date:5,brk:.5,preg:10,drk:75,wx:50,dis:20,sch:50},RX=[],TUPD=[],HR=0,TRW=0,WNEED=1,T3={on:0,cx:-1e9,cy:-1e9,pd:0,uz:0,sz:0,yaw:0,pitch:.3,fz:0};const $=i=>document.getElementById(i),C=$('c');let X=C.getContext('2d');const X0=X;
let W,H,uid=0,E=[],G=[],B=[],L=[],BM=[],Z=[],fr=0,flash=0,shake=0,sel=[0,0],pour=0,mx=0,my=0,gd=null,tk=0,acc=0;
const st={pause:0,slow:0,build:0,g:.4},cam={x:0,y:-150,z:1};
const R=Math.random,rr=(a,b)=>a+R()*(b-a),pk=a=>a[R()*a.length|0],sg=Math.sign,hy=Math.hypot;
function rs(){W=C.width=innerWidth;H=C.height=innerHeight}onresize=rs;rs();
let sx=x=>(x-cam.x)*cam.z+W/2,sy=y=>(y-cam.y)*cam.z+H/2;const wx=x=>T3.on&&x===T3.cx?T3.unp(x,T3.cy).x:(x-W/2)/cam.z+cam.x,wy=y=>T3.on&&y===T3.cy?T3.unp(T3.cx,y).y:(y-H/2)/cam.z+cam.y;
const S=[['👤','People',['Human','Monster','Anti Monster','Doctor','Builder','Soldier','Shadow','Robot','Kidnapper','Ukrainian','Skinwalker','Still Life','Titan','Element Bender','Digger','Mafia','Fat Ragdoll']],['🔫','Guns',['Pistol','Shotgun','Rocket','Rifle','Laser','Minigun','Flamethrower']],['🔪','Melee',['Knife','Sword','Axe','Sickle','Staff']],['📦','Props',['Crate','Ball','Plank','Barrel','Block','Ramp','Beam','Radio','Chair']],['💉','Syringes',['Immortal','Zombie','Heal','Bone Breaker']],['💧','Liquids',['Water','Lava','Acid','Slime','Alien Goop']],['💣','Bombs',['Grenade','Dynamite','Sticky','Spike','Nuke','C4']],['🚗','Vehicles',['Car','Helicopter','Truck','Boat','Submarine','Tank','Airplane','Rocket Ship']],['🐒','Animals',['Monkey','Bull','Whale','Shark','Kraken','T-Rex']],['🌪','Disasters',['Tornado','Earthquake','Lightning','Volcano']]];
const GUN={Pistol:{c:40,d:18,v:16},Shotgun:{c:80,d:9,v:14},Rocket:{c:150,d:0,v:8},Rifle:{c:16,d:26,v:24},Laser:{c:60,d:35,v:0},Minigun:{c:3,d:7,v:22},Flamethrower:{c:4,d:2,v:9}};
const MEL={Knife:{r:30,d:12,c:22},Sword:{r:48,d:26,c:34},Axe:{r:42,d:36,c:50},Sickle:{r:36,d:20,c:28},Staff:{r:50,d:4,c:40}};
const BMB={Grenade:{f:150,R:130,d:90},Dynamite:{f:210,R:180,d:130},Sticky:{f:180,R:130,d:90},Spike:{f:150,R:70,d:30},Nuke:{f:260,R:800,d:500}};
let SB=[],NK=[],RAD=[],rf=1,gz=null,dis=null;const SD={Block:[60,60],Ramp:[120,60],Beam:[140,14]};
const WL=-200,MAPS=[{n:'Grass',sky:['#6fb4e8','#cfe9f7'],gr:'#6b4a2e',top:'#4a9a3a',tree:1,tc:'#2f7a2f'},{n:'Desert',sky:['#f6c477','#fde9b8'],gr:'#d9b26a',top:'#e8c880',tree:3},{n:'Snow',sky:['#9db8d6','#e8f1fa'],gr:'#dfe8f2',top:'#fff',tree:2,tc:'#2d5a3d'},{n:'Night',sky:['#0b1030','#2a2f6a'],gr:'#2d2418',top:'#1e4a2a',tree:1,tc:'#1a3a22'},{n:'City',city:1,sky:['#8fa6bd','#dde4ea'],gr:'#44464e',top:'#8c929c',tree:0},{n:'Ocean',w:1,sky:['#7fc8ee','#d8f0fa'],gr:'#c9b27a',top:'#d8c58a'}];
let mapI=0,MP=MAPS[0],wthr='clear',AC=null,nv=0;
const VS={Car:{w:200,h:70,hp:400,sp:5},Helicopter:{w:170,h:80,hp:350,sp:4,a:[80,200,350]},Truck:{w:300,h:100,hp:700,sp:3.5},Boat:{w:260,h:80,hp:500,sp:3,sea:1},Submarine:{w:300,h:90,hp:700,sp:2.5,sea:1,a:[40,90,150]},Tank:{w:260,h:90,hp:1500,sp:2},Airplane:{w:300,h:80,hp:400,sp:7,a:[150,350,600]}};
const AN={Monkey:{hp:60,sc:.75,ws:.45,cs:.8},Bull:{hp:300,sc:1.8,ws:.4,cs:.9,rng:75,c:50,d:35,sight:600},Whale:{hp:2500,sc:4.5,ws:.6,cs:.6,sea:1,alt:60},Shark:{hp:400,sc:2.2,ws:.9,cs:1.15,sea:1,alt:90,rng:90,c:40,d:25,sight:1500},Kraken:{hp:4000,sc:5,ws:.5,cs:.8,sea:1,alt:0,rng:230,c:30,d:20,sight:900}};
function snd(f,d=.1,ty='square',v=.05,sl=0){if(!AC||nv>10)return;try{const o=AC.createOscillator(),g=AC.createGain(),t=AC.currentTime;nv++;o.onended=()=>nv--;o.type=ty;o.frequency.setValueAtTime(f,t);if(sl)o.frequency.exponentialRampToValueAtTime(Math.max(20,f*sl),t+d);g.gain.setValueAtTime(v,t);g.gain.exponentialRampToValueAtTime(.001,t+d);o.connect(g);g.connect(AC.destination);o.start(t);o.stop(t+d)}catch(e){nv--}}
const LN={friendly:['Hi there!','Lovely day, huh?','Wanna hang out?'],shy:['Um... hi.','...sorry.'],jokester:['Knock knock!',"I'm on a seafood diet!",'Ha! Gotcha!'],grumpy:['You look stupid.','Get lost, idiot!','Ugly face, pal.'],rude:['Move it, loser!','You smell awful.','Nobody likes you.']};
const mkp=(x,y,r)=>({x,y,px:x,py:y,r});
function ent(k,t,pts,cn){const e={k,t,p:pts,c:cn.map(([a,b])=>[a,b,hy(pts[a].x-pts[b].x,pts[a].y-pts[b].y)]),s:1,sc:1,al:1,hp:100,mh:100,cu:{},id:++uid};E.push(e);return e}
const rm=e=>{const i=E.indexOf(e);if(i>=0)E.splice(i,1);e.rm=1};
const OF=[[0,-48],[0,-30],[0,0],[-10,-24],[-12,-8],[10,-24],[12,-8],[-5,16],[-6,34],[5,16],[6,34]];
function person(t,x,y){const sc=AN[t]?AN[t].sc:t=='Anti Monster'?3:t=='Titan'?8:t=='Digger'?1.5:t=='Necromancer'?1.3:t=='Fat Ragdoll'?1.6:t=='Monster'?1.7:t=='Shadow'?1.9:t=='Robot'?1.2:t=='Skinwalker'?1.15:t=='Still Life'?1.35:1,e=ent('h',t,OF.map(o=>mkp(x+o[0]*sc,y+o[1]*sc,5*sc)),[[0,1],[1,2],[1,3],[3,4],[1,5],[5,6],[2,7],[7,8],[2,9],[9,10]]);
 const m=AN[t]?AN[t].hp:t=='Ukrainian'?140:t=='Necromancer'?700:t=='Skeleton'?70:t=='Skinwalker'?500:t=='Still Life'?600:t=='Anti Monster'?1500:t=='Titan'?6000:t=='Digger'?900:t=='Fat Ragdoll'?300:t=='Monster'?500:t=='Shadow'?300:t=='Robot'?400:100;Object.assign(e,{sc,n:t=='Human'?pk(['friendly','grumpy','shy','jokester','rude']):t.toLowerCase(),col:pk(['#c33','#38c','#3a5','#c80','#85c','#2aa']),hair:pk(['#222','#732','#ca4','#a33']),hp:m,mh:m,ph:R()*6,f:1,tk:rr(60,300),wd:rr(100,500),wk:0,sp:0,bw:rr(900,2000),bt:0,dir:0,bites:0,aim:0,sw:0,stun:0,eat:0,bc:0,pz:0,cd:0,sb:0,us:0,ut:0});if(t=='Skinwalker'){e.sc0=sc;e.c0=e.c.map(c=>c.slice());e.fm=0;e.sps=1.75;e.sd=18;e.scd=30;e.sr=48;e.xp=0;e.lk=0}if(t=='Soldier'){e.vest=1;e.wep={t:pk(Object.keys(GUN)),cd:rr(20,60)}}if(t=='Mafia'){e.wep={t:'Pistol',cd:30};e.loot=0;e.ms='seek';e.mc=0;e.sh=0}return e}
function animal(n,x){const e=person(n,x,-34*AN[n].sc-8);e.an=1;e.acd=0;e.ch=0;return e}
function item(n,x,y,L=24,r=5){const e=ent('i',n,[mkp(x-L/2,y,r),mkp(x+L/2,y,r)],[[0,1]]);e.hp=1e9;return e}
function near(x,y,r,f){let b=null,bd=r;for(const e of E)if(f(e))for(const p of e.p){const d=hy(p.x-x,p.y-y);if(d<bd){bd=d;b=e}}return b}
function giveItem(h,n){if(GUN[n]||MEL[n]){if(h.t=='Monster'||h.t=='Shadow'||h.t=='Ukrainian'||h.t=='Skinwalker')return 0;h.wep={t:n,cd:30};return 1}
 if(n=='Immortal'){h.imm=1;h.hp=h.mh;return 1}
 if(n=='Heal'){if(!h.al)return 0;h.hp=h.mh;h.burn=0;h.stun=0;HEALT=fr;say(h,pk(['💚 Feeling better!','All healed!','Wow, I feel great!']));snd(700,.2,'sine',.06,1.5);for(let i=0;i<14;i++)G.push({x:h.p[1].x+rr(-14,14),y:h.p[1].y+rr(-30,20),vx:rr(-1,1),vy:rr(-2,-.5),l:40,k:'f',r:5,c:'#5f8'});return 1}
 if(n=='Zombie'){if(h.z||h.t=='Monster'||h.t=='Skinwalker')return 0;zomb(h);return 1}return 0}
function spawn(sl,i,x,y){snd(600,.05,'sine',.04,1.5);const n=S[sl][2][i];if(st.build){x=Math.round(x/20)*20;y=Math.round(y/20)*20}y=Math.min(y,spFl(x,y));
 if(sl==0){if(n=='Titan')Z.push({t:'Beast',x,w:2400,h:1500,hp:6000,mh:6000,in:[],c:'#000',d:1,cd:0,a:0,cdw:0,s:20,ph:0,tt:0,tg:null});else person(n,x,y-(n=='Shadow'?85:40))}
 else if(sl==1||sl==2||sl==4){const h=near(x,y,50,o=>o.k=='h'&&o.al);if(!(h&&giveItem(h,n)))item(n,x,y,MEL[n]?MEL[n].r+6:26)}
 else if(sl==3&&SD[n]){rf=-rf;sbSnap(SB[SB.push({t:n,x,y:Math.min(y,-SD[n][1]/2),w:SD[n][0],h:SD[n][1],d:rf})-1])}
 else if(sl==3){let e;if(n=='Plank'){e=ent('o',n,[mkp(x-45,y,6),mkp(x+45,y,6)],[[0,1]])}else{e=ent('o',n,[mkp(x,y,({Crate:17,Barrel:16,Chair:22})[n]||14)],[]);if(n=='Ball')e.bn=1;if(n=='Radio')e.ch=1}e.hp=1e9}
 else if(sl==5)for(let j=0;j<20;j++)L.push({x:x+rr(-10,10),y:y+rr(-10,10),vx:rr(-2,2),vy:rr(-2,1),t:n,l:700});
 else if(sl==8)animal(n,x);
 else if(sl>6)mkZ(n,x);
 else{const e=item(n,x,y,n=='Nuke'?42:22,n=='Nuke'?10:6);if(n=='C4')e.c4=1;else{e.b=1;e.fuse=BMB[n].f}}}
/* gore */
function blood(x,y,n,vx=0,vy=0){for(let i=0;i<n;i++)G.push({x,y,vx:vx+rr(-2.5,2.5),vy:vy+rr(-4,.5),l:rr(250,550),c:pk(['#b00','#900','#c11']),r:rr(1.2,3),k:'b'})}
function organs(x,y,n,vx=0,vy=0){for(let i=0;i<n;i++)G.push({x,y,vx:vx+rr(-3,3),vy:vy+rr(-5,-1),l:900,c:pk(['#d46','#a23','#e88','#913']),r:rr(3,6),k:'o'});blood(x,y,n*3,vx,vy)}
function eyes(e){e.eg=1;const h=e.p[0];for(const d of[-1,1])G.push({x:h.x+d*3,y:h.y,vx:d*rr(1,3),vy:rr(-4,-1),l:900,k:'e',r:3.5,c:'#fff'})}
function cutk(e,key){if(e.cu[key])return;snd(180,.15,'square',.07,.5);const[a,b]=key.split('-').map(Number);e.c=e.c.filter(c=>!(c[0]==a&&c[1]==b));e.cu[key]=1;const p=e.p[b];blood(p.x,p.y,18);organs(p.x,p.y,2);if(key=='3-4'||key=='5-6')e.wep=0}
function cut(e){if(e.k!='h'||e.imm)return;const ks=['2-7','7-8','2-9','9-10','1-3','3-4','1-5','5-6','0-1'].filter(k=>!e.cu[k]);if(ks.length)cutk(e,pk(ks))}
function dmg(e,a){if(e.imm&&a>0)return;e.hp=Math.min(e.mh,e.hp-a);if(e.hp<=0&&e.al)die(e)}
function die(e){e.al=0;e.foe=0;if(R()<.35&&!e.eg)eyes(e)}
function hurt(e,a,p,fx=0,fy=0){if(e.k!='h'||e.imm||a<=0)return;e.hp-=a;if(a>=8)snd(120,.08,'triangle',.05,.5);const q=p||e.p[1];blood(q.x,q.y,Math.min(14,2+a/3|0),fx,fy);
 if(a>=15&&e.t!='Shadow')e.stun=Math.max(e.stun,a>25?70:35);
 if(a>=16&&q===e.p[0]&&!e.eg&&R()<.5)eyes(e);
 if(a>=22&&R()<.25&&e.t!='Monster')cut(e);
 if(a>=12&&R()<.3)organs(q.x,q.y,1+(a/12|0),fx,fy);
 if(e.hp<=0&&e.al)die(e);
 if(e.hp<-60&&!e.gib){e.gib=1;organs(e.p[1].x,e.p[1].y,10);blood(e.p[1].x,e.p[1].y,30)}}
function zomb(e){if(e.t=='Skinwalker')return;e.role=0;e.job=0;e.vest=0;e.z=1;e.team=0;e.n='zombie';e.wep=0;e.foe=0;e.hp=Math.max(e.hp,60);e.mh=Math.max(e.mh,100);say(e,'Braaains...')}
function compress(e){if(e.k=='h'&&!e.imm&&!e.comp&&e.al)e.comp=1}
function burst(e){const h=e.p[2];rm(e);organs(h.x,h.y,28,0,-3);blood(h.x,h.y,90,0,-3);ex(h.x,h.y,90,0)}
function ex(x,y,Rd,d){const big=Rd>400;if(T3.on){T3.exz=T3.exz0!=null?T3.exz0:T3.exzFor(x,y);T3.exz0=null}if(!MP.w&&Rd>=70&&y>-hgt(x)-Rd*.6){CR.push({x,r:Rd*.9,d:Math.min(Rd*.35,130)});if(CR.length>60)CR.shift()}snd(90,Math.min(1.2,Rd/200+.2),'sawtooth',.1,.25);shake=Math.max(shake,Rd/8);
 for(const e of[...E]){let bd=1e9;for(const p of e.p){const dx=p.x-x,dy=p.y-y,dd=T3.on?(hy(dx,dy,(e.ez||0)-T3.exz)||1):(hy(dx,dy)||1);bd=Math.min(bd,dd);if(dd<Rd){if(T3.on)e.evz=(e.evz||0)+((e.ez||0)-T3.exz)/dd*(1-dd/Rd)*(big?5:2.5);const f=(1-dd/Rd)*(big?60:22);p.x+=dx/dd*f;p.y+=dy/dd*f-(big?0:2)}}
  if(bd<Rd&&e.k=='h'&&d&&!e.imm&&!e.in){hurt(e,d*(1-bd/Rd),e.p[2]);if(bd<Rd*.5){cut(e);cut(e);e.stun=90;organs(e.p[2].x,e.p[2].y,5)}}
  if(e.b&&(!e.arm||e.fuse>4)&&bd<Rd){e.arm=1;e.fuse=4}}
 for(const z of Z){const q=hy(z.x-x,-z.h/2-y)-z.w/2;if(q<Rd&&d)z.hp-=d*(1-Math.max(0,q)/Rd)*2}
 for(let i=0;i<Math.min(Rd,160);i++)G.push({x:x+rr(-Rd/4,Rd/4),y:y+rr(-Rd/4,Rd/4),vx:rr(-6,6),vy:rr(-8,2),l:rr(20,60),k:'f',r:rr(4,10),c:pk(['#fa0','#f60','#ff4','#555'])})}
function boom(e){const q=e.p[0],b=BMB[e.t];T3.exz0=e.ez;rm(e);ex(q.x,q.y,b.R,b.d);
 if(e.t=='Spike')for(let i=0;i<18;i++){const a=i/18*6.28;B.push({x:q.x,y:q.y-6,vx:Math.cos(a)*10,vy:Math.sin(a)*10,l:50,d:25,sp:1})}
 if(e.t=='Nuke'){flash=2;shake=40;NK.push({x:q.x,t:0});RAD.push({x:q.x,r:b.R,t0:fr,life:Math.round(50*SPM/60)});snd(40,2.5,'sawtooth',.3,.2)}
 if(e.loop){const n=item(e.t,q.x,Math.min(q.y,-14),e.t=='Nuke'?42:22,e.t=='Nuke'?10:6);n.b=1;n.fuse=b.f;n.arm=1;n.loop=1}}
/* weapons */
function shoot(e){const w=e.wep,h=e.p[6],a=e.aim;fire(e,w.t,h.x+Math.cos(a)*24,h.y+Math.sin(a)*24,a)}
function fire(e,t,ox,oy,a){const g=GUN[t],w={t};snd(t=='Minigun'?500:t=='Shotgun'?120:t=='Rocket'?90:t=='Flamethrower'?150:260,.08,t=='Laser'||t=='Flamethrower'?'sawtooth':'square',.04,.3);
 if(w.t=='Laser'){ray(e,ox,oy,a);return}
 const n=w.t=='Shotgun'?6:1;
 for(let i=0;i<n;i++){const aa=a+rr(-1,1)*(n>1?.18:w.t=='Minigun'?.08:w.t=='Flamethrower'?.15:.02);B.push({x:ox,y:oy,vx:Math.cos(aa)*g.v,vy:Math.sin(aa)*g.v,l:w.t=='Shotgun'?35:w.t=='Flamethrower'?22:90,d:g.d*(e.t=='Robot'?5:1),o:e,r:w.t=='Rocket',fl:w.t=='Flamethrower'})}
 for(let i=0;i<4;i++)G.push({x:ox,y:oy,vx:Math.cos(a)*rr(2,6),vy:Math.sin(a)*rr(2,6)-1,l:10,k:'f',r:3,c:'#fd4'});e.p[1].x-=Math.cos(a)*3}
function ray(e,x,y,a){const x0=x,y0=y;for(let i=0;i<150;i++){x+=Math.cos(a)*6;y+=Math.sin(a)*6;if(y>-hgt(x))break;let hit=0;
 for(const o of E){if(o===e||!zReach(e,o,1.15))continue;for(const p of o.p)if(hy(p.x-x,p.y-y)<p.r*HB(o)+4){hurt(o,35*(e.t=='Robot'?5:1),p,Math.cos(a)*3,Math.sin(a)*3);if(o.k=='h'&&R()<.5)cut(o);p.x+=Math.cos(a)*5;hit=1;break}if(hit)break}if(!hit)for(const z of Z)if(z.t=='Beast'&&Math.abs(x-z.x)<z.w/2&&y>-z.h){z.hp-=70;hit=1;break}if(hit)break}
 BM.push({a:x0,b:y0,c:x,d:y,l:8});for(let i=0;i<6;i++)G.push({x,y,vx:rr(-3,3),vy:rr(-3,3),l:14,k:'f',r:3,c:'#0cf'})}
function hit(e){const f=e.sf;if(!f||!E.includes(f))return;const w=e.wep,m=w?MEL[w.t]:{r:30,d:5},h=e.p[2],t=f.p[1];if(hy(t.x-h.x,t.y-h.y)>(m.r+35)*RK(e))return;if(!zReach(e,f,1.25))return;
 if(w&&w.t=='Staff')compress(f);else{hurt(f,m.d*(e.t=='Monster'?2:e.t=='Robot'?5:1),f.p[1],e.f*2,-1);if(w&&((w.t=='Sword'||w.t=='Axe')&&R()<.3||w.t=='Katana'&&R()<.6))cut(f)}t.x+=e.f*4}
function bite(e,t){if(t.imm||!zReach(e,t,1.3))return;t.bites++;hurt(t,5,t.p[1]);say(t,'Aaargh!');if(t.bites>=3&&t.al)zomb(t)}
function rip(e,t){if(t.imm||!t.al)return;const a=t.p[1],b=t.p[2];cutk(t,'1-2');a.y-=10;b.y+=4;blood(a.x,a.y,40,0,-3);organs(a.x,a.y,8);t.hp=0;die(t);say(t,'NOOO!');e.eat=130;e.vic=t}
/* AI */

/* skinwalker */
const SWM=['I can hear your heartbeat.','Why are you running?','Hello? Hello? Hello?','Come closer. I look just like you.','That was a nice voice.',"Don't turn around.","I'm right behind you.",'Is this what you sound like?'];
const SKGT=330;
function skRelease(e,v){e.grab=0;if(v&&!v.al&&!v.rm&&!v.flayed){e.lk=v;e.lkt=fr}}
function skGrip(e,v){const h=e.p[2],q=e.p[6],hd=v.p[1];e.dir=0;e.run=0;e.f=sg(v.p[2].x-h.x)||e.f;e.aim=e.f>0?0:Math.PI;
 v.stun=Math.max(v.stun,8);v.foe=0;v.go=0;v.dir=0;hd.x=hd.px=q.x+e.f*6;hd.y=hd.py=q.y-4;e.gt++;
 if(e.gt%30==1){e.sw=14;snd(rr(70,130),.15,'sawtooth',.06,.5)}
 if(e.gt%7==0){snd(rr(200,420),.07,'sawtooth',.05,.5);blood(hd.x,hd.y+8,2);G.push({x:hd.x+rr(-12,12),y:hd.y+rr(0,30),vx:rr(-2,2),vy:rr(-3,-1),l:90,k:'o',r:rr(3,5),c:'#f0c6a0'})}
 if(e.gt%55==0)say(v,pk(['AAAAGH!','Stop... please!','Make it stop!','HELP!']));
 if(e.gt==SKGT>>1&&v.k=='h'&&!v.an)v.ov=Object.assign({},v.ov,{sk:'#c8404a'});
 if(!v.imm)dmg(v,v.mh/SKGT+.01);
 if(e.gt>=SKGT){if(v.al&&!v.imm)dmg(v,1e9);skRelease(e,v)}}
function skAI(e){const h=e.p[2];if(e.xp>0)e.xp--;if(e.cd>0)e.cd--;
 if(e.grab){const v=e.grab;if(!E.includes(v)||v.rm||!e.al||e.stun>0||v.in||(v.al&&v.stun>0&&false)){skRelease(e,v);}else if(!v.al){skRelease(e,v)}else{skGrip(e,v);return}}
 if(e.sw==7&&e.sf&&E.includes(e.sf)&&e.sf.al){const t=e.sf,q=t.p[1];if(hy(q.x-h.x,q.y-h.y)<(e.sr+40)*RK(e)&&zReach(e,t,1.25)){hurt(t,e.sd,q,e.f*4,-2);t.stun=Math.max(t.stun,e.fm=='Bull'?60:25);if(e.fm=='Bull')for(const o of t.p){o.px-=e.f*10;o.py+=8}else q.x+=e.f*5;if(R()<.18)cut(t);e.lk=t;e.lkt=fr;e.xp=300;shake=Math.max(shake,e.fm=='Monster'?4:2);snd(130,.08,'sawtooth',.06,.5);say(t,pk(['Ow!','Aaagh!','Stop!']))}}
 const v=e.lk;if(v){if(!v.al&&!v.rm&&!v.flayed&&fr-e.lkt<300){e.lk=0;e.eat=110;e.vic=v;say(e,'...');return}if(v.rm||fr-e.lkt>=300)e.lk=0}
 const t=find(e,o=>o.t!='Skinwalker'&&o.t!='Anti Monster'&&!E.some(s=>s.grab===o),1600);
 if(t){const dx=t.p[2].x-h.x;e.f=sg(dx)||e.f;e.dir=Math.abs(dx)>e.sr*RK(e)*.7?e.f:0;e.aim=e.f>0?0:Math.PI;
  if(Math.abs(dx)<e.sr*RK(e)&&Math.abs(t.p[2].y-h.y)<100*RK(e)&&zReach(e,t)&&e.cd<=0&&!e.sw){e.grab=t;e.gt=0;e.dir=0;e.cd=e.scd;say(e,pk(SWM));say(t,'😱 Aaah!');shake=Math.max(shake,3)}}
 else{wander(e);e.aim=e.f>0?0:Math.PI}
 if(R()<.003)say(e,pk(e.fm?SWM:['...','Hungry.','Who will I be next?']))}
function flay(v){v.flayed=1;if(v.k=='h'&&!v.an){v.ov={sk:'#a8242a',sh:'#8a1c20',pn:'#7a1a1d'};v.hair='#5a0d10'}const q=v.p[1];blood(q.x,q.y,50);organs(q.x,q.y,3);for(let i=0;i<14;i++)G.push({x:q.x+rr(-20,20),y:q.y+rr(-30,20),vx:rr(-4,4),vy:rr(-5,-1),l:rr(150,300),k:'o',r:rr(3,6),c:'#f0c6a0'})}
function skMorph(e,v){const tp=v.t;if(!tp||tp=='Whale'||tp=='Shark'||tp=='Kraken'||tp=='Skinwalker'){e.hp=Math.min(e.mh,e.hp+80);return}
 const A=AN[tp],tg=A?A.sc:tp=='Monster'?1.7:tp=='Shadow'?1.9:tp=='Robot'?1.2:1,hx=e.p[2].x,fy=Math.max(e.p[8].y,e.p[10].y);
 e.p.forEach((q,i)=>{q.x=q.px=hx+OF[i][0]*tg;q.y=q.py=fy+(OF[i][1]-34)*tg;q.r=5*tg});
 e.c=e.c0.map(c=>[c[0],c[1],c[2]*tg/e.sc0]);e.cu={};e.sc=tg;e.fm=tp;e.n=v.n||tp.toLowerCase();e.col=v.col||e.col;e.hair=v.hair||e.hair;e.eg=0;e.stun=0;e.wep=0;
 e.mh=Math.max(500,Math.round((v.mh||100)*1.5));e.hp=e.mh;
 e.sd=A?(A.d||10):tp=='Monster'?30:14;e.scd=A?(A.c||24):tp=='Monster'?36:26;e.sr=A?(A.rng||44):tp=='Monster'?58:40;e.sps=1.75;
 blood(hx,fy-30*tg,40);organs(hx,fy-30*tg,5);snd(90,.4,'sawtooth',.1,.4);shake=Math.max(shake,5);say(e,pk(SWM))}

/* team roles */
function builderAI(e,T,h){
 const en=find(e,o=>o.team&&o.team!=e.team,520);
 if(en){e.fgt=1;const dx=en.p[2].x-h.x;e.dir=-sg(dx)||sg(T.bx-h.x);e.f=e.dir||e.f;e.aim=e.f>0?0:Math.PI;if(R()<.01)say(e,pk(['Help!','Soldiers, protect me!','Enemy!']));return}
 const j=e.job;
 if(j&&!j.wp){if(WNEED&&!e.team&&(e.wood||0)<=0){e.dir=0;e.f=T.ed||e.f;e.aim=e.f>0?0:Math.PI;if(R()<.004)say(e,"🪵 No wood! I can't build.");return}if(WNEED&&!e.team)e.wood--;j.wp=1}
 if(j){const dx=j.x-h.x;if(Math.abs(dx)>30){e.dir=sg(dx);e.f=e.dir}else{e.dir=0;e.f=T.ed;
   if(--j.t%28==0){e.sw=14;snd(300+rr(0,80),.05,'square',.04,.4);G.push({x:h.x+e.f*30,y:h.y+22,vx:rr(-1.5,1.5),vy:rr(-3,-.5),l:20,k:'f',r:4,c:'#fb4'})}
   if(j.t<=0){e.job=0;if(j.k=='F')tBuild(e.team,'Fort',0,j.x);else if(j.k=='C')tBuild(e.team,'Cannon',j.i,j.x);else tPlane(e.team);say(e,pk(['Done!','Built it!','Another one!']))}}
  e.aim=e.f>0?0:Math.PI;return}
 const dx=T.bx+(e.sl||0)-h.x;if(Math.abs(dx)>40){e.dir=sg(dx);e.f=e.dir;if(Math.abs(dx)>150)e.run=1}else{e.dir=0;e.f=T.ed}e.aim=e.f>0?0:Math.PI}
function raid(e,h){const og=e.team==1?2:1,z=Z.filter(q=>q.tm==og&&q.hp>0&&(q.t=='Fort'||q.t=='Cannon')).sort((a,b)=>Math.abs(a.x-h.x)-Math.abs(b.x-h.x))[0];if(!z)return false;
 const w=e.wep,gun=w&&GUN[w.t],m=w&&MEL[w.t],dx=z.x-h.x,d=Math.abs(dx)-z.w/2,rg=gun?(w.t=='Shotgun'?260:w.t=='Flamethrower'?200:420):(m?m.r*.8+8:26);
 e.f=sg(dx)||1;if(d<700)e.fgt=1;
 e.aim=Math.atan2(-hgt(z.x)-z.h*.4-e.p[6].y,e.f*Math.max(60,Math.abs(dx)));
 if(d>rg){e.dir=e.f;return true}
 e.dir=0;
 if(gun){if(--w.cd<=0){shoot(e);w.cd=gun.c+rr(0,gun.c>5?15:2);z.hp-=w.t=='Rocket'?120:Math.max(gun.d,6)*2*(w.t=='Shotgun'?6:1);crumble(z)}}
 else if(m){if(w.cd>0)w.cd--;if(w.cd<=0&&!e.sw){e.sw=14;w.cd=m.c;z.hp-=Math.max(m.d*2,30);crumble(z);snd(140,.08,'square',.06,.5)}}
 else if(e.cd--<=0&&!e.sw){e.sw=14;e.cd=25;z.hp-=10;crumble(z)}
 return true}
function say(e,t){e.sy=t;e.sb=170}
/* 3D fix: in 3D mode an attack also needs depth contact. zReach(a,b,k): true when the two bodies are within (k x normal) depth reach. */
function zReach(a,b,k){if(!T3.on||!a||!b||a.ez==null||b.ez==null)return true;return Math.abs(a.ez-b.ez)<=(T3.zt?T3.zt(a,b):70)*(k||1)}
function zReachZ(z,t){if(!T3.on||!z||!t||t.ez==null)return true;const dz=Math.max(46,Math.min((z.w||0)*.4,150));return Math.abs((z.ez||0)-t.ez)<=40+dz/2+14*((t.sc||1)*HB(t))}
function find(e,f,m){let b=null,bd=m;for(const o of E)if(o!==e&&o.k=='h'&&o.al&&!o.in&&f(o)){let d=Math.abs(o.p[2].x-e.p[2].x)+Math.abs(o.p[2].y-e.p[2].y)*.5;if(T3.on)d+=Math.abs((o.ez||0)-(e.ez||0))*.7;if(d<bd){bd=d;b=o}}if(T3.on&&e&&b)e._ft=b;return b}
const foeOf=o=>o.z||o.t=='Necromancer'||o.t=='Skeleton'||o.t=='Monster'||o.t=='Titan'||o.t=='Digger'||o.t=='Still Life'||(o.an&&AN[o.t].rng)||(o.t=='Skinwalker'&&(o.xp>0||!o.fm||o.fm=='Monster'||(AN[o.fm]&&AN[o.fm].rng)));
function wander(e){if(--e.wd<=0){if(e.wk){e.wk=0;e.wd=e.an?rr(250,800):rr(150,500)}else{e.wk=1;e.wd=e.an?rr(50,160):rr(1170,1755);e.wdr=pk([-1,1])}}e.dir=e.wk?e.wdr:0;if(Math.abs(e.p[2].x)>LIM())e.dir=-sg(e.p[2].x);if(e.dir)e.f=e.dir}
function talk(e,h){if(--e.tk>0||e.t!='Human')return;e.tk=rr(250,600);const o=find(e,q=>!foeOf(q)&&q.t=='Human',140);if(!o)return;
 const rude=e.n=='grumpy'||e.n=='rude'||R()<.06;say(e,pk(rude?(R()<.5?LN.grumpy:LN.rude):(LN[e.n]||LN.friendly)));e.pz=120;o.pz=140;e.f=sg(o.p[2].x-h.x)||1;o.f=-e.f;
 if(rude){if(R()<.1){e.foe=o;o.foe=e;e.ft=o.ft=900;o.rp={t:50,x:'Oh yeah?! Fight me!'}}else o.rp={t:50,x:pk(["Hey, that's rude!",'Wow. Rude.','Whatever...'])}}
 else o.rp={t:60,x:pk(['Ha, same!','Nice talking!','Oh, hello.'])}}
function ai(e){const h=e.p[2];e.dir=0;e.fgt=0;e.run=0;if(e.sw>0)e.sw--;if(e.slm&&(!e.al||e.stun>0||e.comp))e.slm=0;if(!e.al||e.stun>0||e.comp)return;
 if(e.burn>0){e.burn--;dmg(e,.2);G.push({x:h.x+rr(-8,8),y:h.y+rr(-30,10),vx:0,vy:-1,l:20,k:'f',r:5,c:pk(['#f80','#fc2'])})}
 if(e.eat>0){if(e.t=='Skinwalker'&&e.eat%8==0){snd(rr(60,150),.12,'sawtooth',.07,.5);blood(e.p[1].x,e.p[1].y,6);if(e.vic&&!e.vic.rm)G.push({x:e.vic.p[1].x+rr(-12,12),y:e.vic.p[1].y+rr(-14,10),vx:rr(-2,2),vy:rr(-3,-1),l:90,k:'o',r:rr(3,5),c:'#f0c6a0'})}if(--e.eat==0&&e.vic){const v=e.vic;if(!v.rm){flay(v)}e.hp=Math.min(e.mh,e.hp+60);e.vic=0;if(e.t=='Skinwalker')skMorph(e,v)}return}
 if(e.rp&&--e.rp.t<=0){say(e,e.rp.x);e.rp=0}
 if(e.str>0){const t=e.tg;if(!t||t.rm||!t.al){e.str=0}else{e.dir=0;e.str--;const c=t.p[1];t.stun=6;for(const q of t.p){q.x+=rr(-2.5,2.5);q.y+=rr(-2,2)}e.p[2].x+=Math.sin(e.str*.7)*1.6;e.p[0].y+=Math.sin(e.str*.9)*1.2;if(e.str%10==0){blood(c.x,c.y,5);say(t,pk(['Help!','Let go!','Aaah!','Stop!']))}if(e.str==0)rip(e,t);return}}
 if(e.pz>0){e.pz--;return}
 if(e.t=='Skinwalker'){skAI(e);return}
 if(e.an){const V=Object.assign({},AN[e.t]),s=e.sc*e.s;if(V.rng){V.rng*=RK(e);V.sight*=RK(e)}e.ch=0;if(e.acd>0)e.acd--;const wet=V.sea&&MP.w;if(wet&&(e.ty==null||fr%240==e.id%240))e.ty=-(V.alt+rr(0,70))-34*s;
  if(e.t=='Whale'){e.wt=(e.wt||0)+1;if(e.wt>2340){e.wt=0;e.sp2=50;snd(300,.9,'sawtooth',.06,.4)}if(e.sp2>0){e.sp2--;for(let i=0;i<3;i++)L.push({x:e.p[0].x+e.f*30*s+rr(-6,6),y:e.p[0].y-12*s,vx:rr(-1,1),vy:rr(-10,-6),t:'Water',l:200})}}
  if(e.t=='Kraken')for(const z of Z)if(z.v&&Math.abs(z.x-h.x)<350)z.hp-=1.5;
  if(e.t=='Monkey'&&!e.wep){const o=find(e,q=>q.wep&&!q.an&&q.t!='Shadow',350);if(o){const dx=o.p[2].x-h.x;e.dir=sg(dx);e.f=e.dir||e.f;e.ch=1;if(Math.abs(dx)<40){e.wep={t:o.wep.t,cd:30};o.wep=0;say(e,'🐒 Mine!');snd(900,.25,'triangle',.06,.7)}return}}
  const T=V.rng?find(e,o=>!foeOf(o)&&!o.an&&o.t!='Shadow',V.sight):null;
  if(T){const dx=T.p[2].x-h.x,dy=T.p[2].y-h.y;if(wet)e.ty=Math.min(-20*s,Math.max(WL-40,T.p[2].y));e.f=sg(dx)||e.f;e.ch=1;e.dir=Math.abs(dx)>V.rng*.8?e.f:0;e.aim=e.f>0?0:Math.PI;
   if(Math.abs(dx)<V.rng&&Math.abs(dy)<V.rng+60*s*.3&&zReach(e,T)&&e.acd<=0){e.acd=V.c;e.sw=14;hurt(T,V.d,T.p[1],e.f*5,-5);if(e.t=='Bull'){T.stun=Math.max(T.stun,60);for(const q of T.p){q.px-=e.f*10;q.py+=8}snd(70,.3,'sawtooth',.12,.4)}if(e.t=='Kraken')shake=Math.max(shake,5)}}
  else{wander(e);e.aim=e.f>0?0:Math.PI;if(R()<.004){say(e,pk(LNA[e.t]));snd(e.t=='Monkey'?900:e.t=='Bull'?110:e.t=='Whale'?200:e.t=='Shark'?150:70,.25,'triangle',.06,.7)}}
  return}
 if(e.t=='Monster'||e.t=='Titan'||e.t=='Digger'||e.z){const t=find(e,o=>!foeOf(o)&&o.t!='Anti Monster',2000);if(t){const dx=t.p[2].x-h.x;e.dir=sg(dx);e.f=e.dir||e.f;
   if(Math.abs(dx)<(e.z?36:58)*RK(e)*(e.t=='Titan'?6:1)&&Math.abs(t.p[2].y-h.y)<80*RK(e)*(e.t=='Titan'?8:1)&&zReach(e,t)){e.dir=0;if(e.z){if(--e.bc<=0){e.bc=70;bite(e,t)}}else if(!t.imm){e.str=90;e.tg=t}}}else smash(e);return}
 if(e.t=='Kidnapper'){
  if(e.kd>0){const t=e.tg;if(!t||t.rm||t.in)e.kd=0;else{t.stun=6;e.ic=20;const c=t.p[1];
   if(e.kd==1){if(Math.abs(h.x)>5700)e.kdr=-sg(h.x);e.dir=e.kdr;e.f=e.dir;c.x+=(h.x+e.f*14-c.x)*.3;c.y+=(h.y-40-c.y)*.3;if(--e.kw<=0){if(!watched(e,t)){e.kd=2;e.kt=225;say(e,'Now the fun part...')}else if(++e.kr>3){e.kd=0;e.tg=0;t.stun=40;e.cd=600;say(e,'Too many people...')}else{e.kw=390;e.kdr=sg(lonely(e,t)-h.x)||e.kdr}}}
   else{e.dir=0;c.x+=(h.x+e.f*20-c.x)*.3;c.y+=(h.y-10-c.y)*.3;e.kt--;if(e.kt>0&&e.kt%45==0){const k=['2-7','2-9','1-3','1-5'].filter(k=>!t.cu[k]).sort(()=>R()-.5)[0];if(k){cutk(t,k);t.hp=Math.max(t.hp,30);say(t,pk(['AAAH!','STOP!','NOOO!']));shake=Math.max(shake,4);e.sw=12}}if(e.kt<=0){t.hp=Math.max(t.hp,1);dmg(t,t.hp+1);e.kd=0;e.tg=0;e.cd=1800}}
   return}}
  if(e.cd>0)e.cd--;const hs=E.filter(o=>o.k=='h'&&o.al&&!o.in&&o.t=='Human'&&!o.z);
  if(e.cd<=0&&hs.length){if(!e.ct||!hs.includes(e.ct))e.ct=pk(hs);const t=e.ct,dx=t.p[2].x-h.x;e.dir=sg(dx);e.f=e.dir||e.f;if(Math.abs(dx)<45*RK(e)&&Math.abs(t.p[2].y-h.y)<90*RK(e)&&zReach(e,t)){e.kd=1;e.kr=0;e.tg=t;e.kx=lonely(e,t);e.kw=390;e.kdr=sg(e.kx-h.x)||pk([-1,1]);e.ct=0;say(e,'Come with me...')}}else wander(e);
  return}
 if(e.t=='Ukrainian'){
  if(e.us==2){/* run away after the punch */
   e.dir=Math.abs(h.x)>5800?-sg(h.x):e.fd;e.f=e.dir||e.f;if(--e.ut<=0){e.us=0;e.ut=0;say(e,'Ще раз!')}return}
  if(e.us==1){/* mid-punch */
   if(e.sw==7&&e.sf&&E.includes(e.sf)&&e.sf.al){const t=e.sf,q=t.p[1];if(hy(q.x-h.x,q.y-h.y)<70*RK(e)&&zReach(e,t,1.25)){hurt(t,16,q,e.f*5,-3);t.stun=Math.max(t.stun,40);t.p[1].x+=e.f*8;shake=Math.max(shake,3);snd(110,.1,'square',.08,.5)}}
   if(e.sw<=0){e.us=2;e.ut=rr(150,260);e.fd=-e.f||1;say(e,pk(['Геть!','Ха!','Тікаю!']))}return}
  const t=find(e,o=>!foeOf(o)&&o.t!='Ukrainian'&&o.t!='Shadow',1800);
  if(t){const dx=t.p[2].x-h.x;e.dir=sg(dx);e.f=e.dir||e.f;e.aim=e.f>0?0:Math.PI;
   if(Math.abs(dx)<28*RK(e)&&Math.abs(t.p[2].y-h.y)<70*RK(e)&&zReach(e,t)){e.dir=0;e.sw=14;e.sf=t;e.us=1;say(e,pk(['Ах ти ж!','Ну все!','Бережись!','Я злий!']))}}
  else{wander(e);if(R()<.004)say(e,pk(['Грр...','Я розлючений!']))}
  return}
 if(e.t=='Shadow'){
  if(e.slm>0){const t=e.tg;if(!t||t.rm||t.in){e.slm=0;e.tg=0}else{
   const s=e.sc,c=t.p[1],pl=(q,x,y,k,d)=>{const ox=q.x,oy=q.y;q.x+=(x-q.x)*k;q.y+=(y-q.y)*k;if(d){q.px=q.x-(q.x-ox)*d;q.py=q.y-(q.y-oy)*d}};
   e.dir=0;t.stun=6;e.ic=25;
   if(e.sph>14)pl(c,h.x+e.f*10*s,h.y-72*s,.22,.4);else pl(c,h.x+e.f*45*s,-12,.55,0);
   if(e.sph==8){hurt(t,Math.max(40,t.mh*.34),c,e.f*2,-5);shake=Math.max(shake,8);snd(60,.3,'sawtooth',.15,.4);for(let i=0;i<8;i++)G.push({x:c.x+rr(-15,15),y:-2,vx:rr(-3,3),vy:rr(-3,-.5),l:30,k:'f',r:6,c:'#a98'});say(t,pk(['Ow!','Aaagh!','Stop!']))}
   if(--e.sph<=0){if(--e.slm>0)e.sph=46;else{t.stun=45;for(const q of t.p){q.px-=e.f*7;q.py+=5}e.slm=0;e.tg=0;e.cd=50}}
   return}}
  const t=find(e,o=>o.t!='Shadow',2500);
  if(t){const dx=t.p[2].x-h.x;e.dir=sg(dx);e.f=e.dir||e.f;
   if(Math.abs(dx)<50*RK(e)&&Math.abs(t.p[2].y-h.y)<120*RK(e)){e.dir=0;if(--e.cd<=0){e.slm=3;e.sph=46;e.tg=t}}}
  else wander(e);return}
 if(e.t=='Doctor'){const t=find(e,o=>!foeOf(o)&&o.hp<o.mh,900);if(t){const dx=t.p[2].x-h.x;e.dir=sg(dx);e.f=e.dir||e.f;
   if(Math.abs(dx)<45*RK(e)){e.dir=0;dmg(t,-.7);if(fr%4==0)G.push({x:t.p[1].x+rr(-8,8),y:t.p[1].y+rr(-10,10),vx:0,vy:-1,l:25,k:'f',r:3,c:'#4f6'})}}else wander(e);return}
 if(e.t=='Builder'&&!e.bsd&&(e.hp<e.mh*.6||find(e,foeOf,300))){e.bsd=1;}
 if(e.t=='Builder'&&(e.bk=='Base'&&e.bt>0||!e.foe&&!find(e,foeOf,250))){if(e.bt>0){e.bt--;e.dir=0;if(e.bt%30==0){e.sw=14;snd(rr(200,280),.06,'square',.05,.4)}if(e.bt==0)build(e);return}if(!e.go&&(!WNEED||e.team||(e.wood||0)>0||(R()<.004&&say(e,"🪵 I need wood to build!"),0))&&--e.bw<=0){if(WNEED&&!e.team)e.wood--;e.bw=rr(2400,4800);e.bk=pk(['Neighborhood','City','Car','Robot','Sentry','Hospital','Police'].filter(bOK));e.bt=e.bt0=BTT(e.bk);say(e,'Building a '+e.bk+'!')}}
 if(e.go&&!e.foe){const z=e.go;if(z.hp<=0)e.go=0;else{const dx=z.x-h.x;e.dir=sg(dx);e.f=e.dir||e.f;e.aim=e.f>0?0:Math.PI;if(Math.abs(dx)<18)enter(e,z);return}}
 const TT=e.team&&TMon?TM[e.team]:null;
 if(e.role=='b'&&TT){builderAI(e,TT,h);return}
 if(TT&&TT.ph<3&&!(e.foe&&e.foe.al)&&!find(e,o=>o.team&&o.team!=e.team,350)){const dx=TT.bx+(e.sl||0)-h.x;if(Math.abs(dx)>30){e.dir=sg(dx);e.f=e.dir}else{e.dir=0;e.f=TT.ed;if(TT.ph==1&&(fr+e.id)%45==0){e.sw=12;G.push({x:h.x+e.f*30,y:h.y+20,vx:rr(-1,1),vy:rr(-2,0),l:20,k:'f',r:5,c:'#bbb'})}}e.aim=e.f>0?0:Math.PI;return}
 let f=e.foe&&e.foe.al?e.foe:null;if(e.foe&&!f)e.foe=0;if(e.ft>0&&--e.ft==0)e.foe=0;
 const w=e.wep,gun=w&&GUN[w.t];if(!f&&e.team&&!e.hold)f=find(e,o=>o.team&&o.team!=e.team,1200);if(!f)f=find(e,foeOf,gun?650:260);if(f&&e.t=='Human')e.fgt=1;if(f&&T3.on)e._ft=f;
 if(!f&&gun){const rg=w.t=='Laser'?900:GUN[w.t].v*(w.t=='Shotgun'?35:90),T=Z.find(z=>z.t=='Beast'&&z.hp>0&&Math.abs(z.x-h.x)-z.w/2<rg*.85);
  if(T){const dx=T.x-h.x;e.f=sg(dx)||1;e.dir=0;e.aim=Math.atan2(-T.h*.35-e.p[6].y,e.f*Math.max(100,Math.abs(dx)-600));w.cd--;if(w.cd<=0){shoot(e);w.cd=gun.c+rr(0,gun.c>5?15:2)}return}}
 if(!f&&gun&&w.t!='Laser'){const P=PN.find(q=>q.hp>0&&q.tm!=e.team&&Math.abs(q.x-h.x)<(w.t=='Shotgun'?800:1800)&&q.y<h.y-60);if(P){const dx=P.x-h.x;e.f=sg(dx)||1;e.dir=0;e.aim=Math.atan2(P.y-e.p[6].y,P.x+P.vx*Math.min(70,Math.abs(dx)/12)-e.p[6].x);e.aim=Math.atan2(P.y-.005*Math.pow(Math.abs(dx)/GUN[w.t].v,2)-e.p[6].y,P.x+P.vx*Math.min(70,Math.abs(dx)/12)-e.p[6].x);w.cd--;if(w.cd<=0){shoot(e);for(let i=B.length-1;i>=0&&B[i].o===e;i--)B[i].l=Math.max(B[i].l,w.t=='Shotgun'?70:220);w.cd=gun.c+rr(0,gun.c>5?15:2)}return}}
 if(e.sw==7&&e.sf)hit(e);
 if(f){const t=f.p[1],dx=t.x-h.x,d=Math.abs(dx);e.f=sg(dx)||1;if((e.t=='Soldier'||e.role=='s')&&d>150&&d<520&&(e.gc=(e.gc||0)-1)<=0&&zReach(e,f,3)){e.gc=rr(300,600);const g=item('Grenade',h.x,h.y-40,22,6);g.b=1;g.fuse=BMB.Grenade.f;g.arm=1;for(const q of g.p){q.px=q.x-e.f*Math.min(9,d/45+3);q.py=q.y+8}say(e,'Grenade!');snd(300,.15,'sine',.06,.5)}e.aim=Math.atan2(t.y-e.p[6].y,dx);if(w)w.cd--;
  if(gun){if(d>380)e.dir=e.f;else if(d<160)e.dir=-e.f;if(w.cd<=0&&d<720&&zReach(e,f,1.1)){shoot(e);w.cd=gun.c+rr(0,gun.c>5?15:2)}}
  else if(w){const m=MEL[w.t];if(d>m.r*.8*RK(e))e.dir=e.f;else if(w.cd<=0&&!e.sw&&zReach(e,f,.9)){e.sw=14;e.sf=f;w.cd=m.c}}
  else if(!foeOf(f)){if(d>26*RK(e))e.dir=e.f;else if(zReach(e,f,.8)&&e.cd--<=0&&!e.sw){e.sw=14;e.sf=f;e.cd=25}}
  else{e.dir=-e.f;if(R()<.03)visit(e)}}
 else if(TT&&TT.ph==3){if(e.role=='s'&&raid(e,h))return;const dx=TT.ex-h.x;e.dir=Math.abs(dx)>220?sg(dx):0;e.f=e.dir||e.f;e.aim=e.f>0?0:Math.PI}
 else{wander(e);if(R()<.0012&&!isWorker(e))visit(e);e.aim=e.f>0?0:Math.PI;talk(e,h)}}
function surf(x,e){let v=hgt(x);for(const b of SB){const x0=b.x-b.w/2,x1=b.x+b.w/2;if(x<x0||x>x1)continue;const top=b.t=='Ramp'?-(b.y+b.h/2-b.h*(b.d>0?(x-x0)/b.w:1-(x-x0)/b.w)):-(b.y-b.h/2);if(-(b.y+b.h/2)<v+40&&top>v)v=top}
 for(const o of E)if(o!==e&&o.k=='h'&&!o.al)for(const q of o.p)if(Math.abs(q.x-x)<q.r){const top=-q.y+q.r;if(top>v&&top<v+130)v=top}return v}
function bal(e){if(Array.isArray(e.pl))e.pl=null;if(e.stun>0||e.comp){e.fpl=null;return}const sea=e.an&&AN[e.t].sea&&MP.w;const p=e.p,s=e.sc*e.s,hp=p[2],fy=Math.max(p[8].y,p[10].y),gnd=fy>(e.gl||0)-p[8].r-3,sw=sea&&e.al;
 if(sw)hp.y+=((e.ty!=null?e.ty:-AN[e.t].alt-34*s)-hp.y)*.08;else if(gnd)hp.y+=(fy-34*s+((!e.an&&e.t!='Skinwalker'&&Math.abs(e.sp)>.05)?(1-Math.abs(Math.cos(e.ph)))*2.6*s:0)-hp.y)*.14;
 {const d1=(hp.x-p[1].x)*.2;p[1].x+=d1;p[1].px+=d1;p[1].y+=(hp.y-30*s-p[1].y)*.2;const d0=(p[1].x-p[0].x)*.2;p[0].x+=d0;p[0].px+=d0;p[0].y+=(p[1].y-18*s-p[0].y)*.2}
 if(!(gnd&&!e.dir&&STICK&&!(gd2&&gd2.e===e)))e.fpl=null;
 if(gnd||sw){e.sp+=(2.8*cm(e).s*e.dir*(e.an?(e.ch?AN[e.t].cs:AN[e.t].ws):e.t=='Monster'?.45:e.t==AM?.55:e.t==FAT?.025:e.t=='Shadow'&&!e.z?.85:e.t=='Kidnapper'?.5:e.t=='Ukrainian'?(e.us==2?.85:.5):e.t=='Skinwalker'?e.sps:e.team&&TMon&&TM[e.team]&&TM[e.team].ph==0?.95:e.fgt?1.4:e.run||e.job?.95:.35)-e.sp)*.1;if(STICK&&!e.dir&&e.al&&!e.an&&!e.jy&&!(gd2&&gd2.e===e))e.sp*=.65;const v=e.sp;hp.x+=v;hp.px+=v;if(!sw&&(!e.cu||!Object.keys(e.cu).length))for(const q of p)if(q!==hp){q.x+=v;q.px+=v}
  if(!sw&&e.dir&&e.al){const sh=surf(hp.x,e),sa=surf(hp.x+e.dir*14*s,e),fh=-(fy+p[8].r);if(sa-sh>6*s&&sa-sh<110*s&&fh<sa-2){for(const q of p){q.y-=2.4;q.py-=2.4;q.x+=e.dir*.9;q.px+=e.dir*.9}}}if(sw)for(const q of p)if(q!==hp){q.x+=v*.6;q.px+=v*.6}const GA=(14+Math.min(6,Math.max(0,Math.abs(v)-1)*3))*(e.t=='Stickman'?1.7:1);e.ph+=Math.abs(v)*1.56/(GA*(e.t=='Shadow'?e.sc:s));for(const q of p){const lm=Math.max(Math.max(1,cm(e).s)*(e.t=='Skinwalker'?2.6:1.2),Math.abs(e.sp)*1.3),vx=q.x-q.px;if(Math.abs(vx)>lm)q.px=q.x-Math.sign(vx)*lm}const lf=p[8],rf=p[10],c=Math.cos(e.ph),sn=Math.sin(e.ph),
  mv=Math.abs(e.sp)>.05,tx=mv?[hp.x+sn*GA*s*sg(e.sp),hp.x-sn*GA*s*sg(e.sp)]:[hp.x-7*s,hp.x+7*s];{const dl=(tx[0]-lf.x)*.4,dr=(tx[1]-rf.x)*.4;lf.x+=dl;lf.px+=dl;rf.x+=dr;rf.px+=dr}if(mv&&!e.an&&e.t!='Skinwalker'){const kk=Math.min(1,Math.abs(e.sp)*.55),LF=(5.5+6*kk)*Math.min(s,2)*(e.t=='Stickman'?1.3:1),dd=sg(e.sp),kn=[p[7],p[9]];[[lf,c,0],[rf,-c,1]].forEach(([ft,cc,ix])=>{const a=Math.max(0,cc),ty=(e.gl||0)-ft.r-Math.pow(a,.75)*LF;if(a>0&&ft.y>ty){ft.y+=(ty-ft.y)*.55;ft.py=ft.y}const k=kn[ix],mx=(hp.x+ft.x)/2,my=(hp.y+ft.y)/2,kx=mx+dd*(2.5+9*a)*s,ky=my-a*5*s;k.x+=(kx-k.x)*.3;k.y+=(ky-k.y)*.3})}else if(mv){const lift=((e.t=='Stickman'?4.4:2.2)+Math.min(1,Math.abs(e.sp)*.5))*Math.min(s,2);lf.y-=Math.max(0,c)*lift;rf.y-=Math.max(0,-c)*lift}else if(STICK&&!e.dir&&!e.an&&!e.jy&&!sw&&!MP.w&&!(gd2&&gd2.e===e)){let pl=e.fpl;if(pl&&(Math.abs(pl[0]-hp.x)>32*s||Math.abs(pl[1]-hp.x)>32*s))pl=e.fpl=null;if(pl){lf.x=pl[0];lf.px=pl[0];rf.x=pl[1];rf.px=pl[1]}else if(Math.abs(lf.x-tx[0])<3&&Math.abs(rf.x-tx[1])<3)e.fpl=[lf.x,rf.x]}}
 const w=e.wep,lh=p[4],rh=p[6],ch=p[1],pull=(q,x,y,k)=>{q.x+=(x-q.x)*k;q.y+=(y-q.y)*k};
 if(w){const a=e.aim,ex=18*s+(e.sw>0?10*s:0);pull(rh,ch.x+Math.cos(a)*ex,ch.y+Math.sin(a)*ex,.4);pull(lh,ch.x+Math.cos(a)*10*s,ch.y+Math.sin(a)*10*s+4,.2)}
 else if((e.str>0||e.slm>0||e.kd>0||e.ag>0)&&e.tg){pull(lh,e.tg.p[1].x-4,e.tg.p[1].y,.4);pull(rh,e.tg.p[1].x+4,e.tg.p[1].y,.4)}
 else if(e.z||e.t=='Monster'||e.t==AM){pull(lh,ch.x+e.f*20*s,ch.y+4*s,.12);pull(rh,ch.x+e.f*(e.sw>0?30:20)*s,ch.y+2*s,.2)}
 else{const mvn=Math.abs(e.sp)>.05&&e.dir,dd=mvn?sg(e.sp):1,am=(e.t=='Stickman'?3.5:11)*s*(mvn?1:.2),sn_=Math.sin(e.ph),sw=sn_*am*dd,lr=mvn?Math.max(0,-sn_)*5*s:0,rr_=mvn?Math.max(0,sn_)*5*s:0;pull(lh,ch.x-sw-3*s,ch.y+18*s-lr,mvn?.2:.1);pull(rh,e.sw>0?ch.x+e.f*28*s:ch.x+sw+3*s,ch.y+(e.sw>0?4:18)*s-(e.sw>0?0:rr_),e.sw>0?.4:mvn?.2:.1)}}
/* city, vehicles, robots */
function visit(e){let b=null,bd=2500;for(const z of Z)if(!z.pc&&!z.mfp&&(z.t=='House'||z.t=='Tower'||z.t=='Car'||z.v)&&z.in.length<(z.v?2:z.t=='Car'?10:40)){const d=Math.abs(z.x-e.p[2].x);if(d<bd){bd=d;b=z}}if(b)e.go=b}
function enter(e,z){e.in=z;z.in.push(e);e.it=z.v?rr(900,2400):rr(300,900);e.go=0;e.dir=0}
function place(e,x,y){e.p.forEach((q,i)=>{q.x=q.px=x+OF[i][0]*e.sc;q.y=q.py=y+OF[i][1]*e.sc})}
function exitZ(e){const z=e.in;if(z.t=='House'&&e.t!='Monster'&&!e.z){const pt=z.pt||(z.pt=[]);if(pt.length<8){pt.push({c:e.col,h:e.hair,x:rr(-28,28),y:rr(25,Math.min(58,z.h/10-12))});say(e,'🎨 Portrait done!');snd(880,.2,'sine',.05,1.3)}}z.in=z.in.filter(q=>q!==e);e.in=0;e.go=0;place(e,z.x+rr(-40,40),-36*e.sc);e.stun=0}
function crumble(b){for(let i=0;i<5;i++)G.push({x:b.x+rr(-b.w/2,b.w/2),y:-rr(0,b.h),vx:rr(-2,2),vy:rr(-3,0),l:rr(100,300),k:'o',r:rr(2,4),c:pk(['#765','#987','#654'])});G.push({x:b.x+rr(-b.w/2,b.w/2),y:-rr(0,b.h),vx:0,vy:-1,l:40,k:'f',r:10,c:'#999'});shake=Math.max(shake,3)}
function smash(e){if(e.z){wander(e);return}let b=null,bd=2500;for(const z of Z){if(z.t=='Beast')continue;const d=Math.abs(z.x-e.p[2].x);if(d<bd){bd=d;b=z}}if(!b){wander(e);return}const dx=b.x-e.p[2].x;e.dir=sg(dx);e.f=e.dir||e.f;if(Math.abs(dx)<b.w/2+45){e.dir=0;b.hp-=4;if(fr%12==0){e.sw=12;crumble(b)}}}
function build(e){if(!bOK(e.bk)){say(e,'We already have enough '+e.bk+'s!');return}const h=e.p[2],f=e.f,k=e.bk,x=h.x+f*(k=='Neighborhood'||k=='City'?900:k=='Car'?600:140),add=(t,x,w,hh,hp,c)=>{Z.push({t,x,w,h:hh,hp,mh:hp,in:[],c,d:f,cd:0,a:0,cdw:0,pad:PADT.includes(t)?hill(x):null,s:['Robot','Sentry','Car','Hospital','Police','Base'].includes(t)?1:10});if(Z.length>(MP.city?600:40))Z.shift()};
 {const n=k=='Neighborhood'?3:k=='City'?4:1,st2=k=='Neighborhood'?1050:k=='City'?800:0,wm=k=='Neighborhood'?800:k=='City'?620:k=='Car'?120:k=='Hospital'||k=='Police'?260:k=='Base'?280:40,x1=x+f*(n-1)*st2,lo=Math.min(x,x1)-wm/2-40,hi=Math.max(x,x1)+wm/2+40;if(!['Car','Robot','Sentry','Hospital','Police'].includes(k)&&Z.some(z=>z.t!='Beast'&&z.t!='Hospital'&&z.t!='Police'&&!z.v&&!z.an&&z.x+z.w/2>lo&&z.x-z.w/2<hi)){say(e,'No room to build here!');return}}
 for(let i=0;i<20;i++)G.push({x:x+rr(-30,30),y:-rr(0,20),vx:rr(-1,1),vy:rr(-2,0),l:40,k:'f',r:8,c:'#aaa'});
 if(k=='Neighborhood')for(let i=0;i<3;i++)add('House',x+f*i*1050,800,660+(rr(0,240)|0),1000,pk(['#e8c47a','#9ac','#d99','#aca']));
 else if(k=='City')for(let i=0;i<4;i++)add('Tower',x+f*i*800,620,1500+(rr(0,1100)|0),2000,pk(['#789','#678','#89a','#667']));
 else add(k,x,k=='Car'?120:k=='Hospital'?240:k=='Police'?220:k=='Base'?260:k=='Robot'?30:26,k=='Car'?56:k=='Hospital'?130:k=='Police'?110:k=='Base'?120:k=='Robot'?58:40,k=='Car'?600:k=='Hospital'||k=='Police'?1500:k=='Base'?2000:k=='Robot'?150:100,pk(['#c33','#37c','#3a5','#c90']))}
function sp_(e,p,y,top){const vx=p.x-p.px,vy=p.y-p.py;p.y=y;p.py=y+(e.bnc!=null?vy*e.bnc:(e.bn?vy*.65:0));const fc=e.frc!=null?e.frc:typeof e.fri=='number'?e.fri:null;p.px=fc!=null?(Math.abs(vx)<.3*Math.max(0,fc)?p.x:p.x-vx*(1-fc*.9)):e.bn?p.x-vx*.995:Math.abs(vx)<.3?p.x:p.x-vx*.55;if(e.k=='h'&&(p===e.p[8]||p===e.p[10]))e.gl=Math.min(e.gl||0,top)}
function sweepB(e,p,b){if(b.t=='Ramp')return false;if(T3.on&&Math.abs((e.ez||0)-(b.ez||0))>(b.dz||100)/2+6)return false;
 const r=p.r,dx=p.x-p.px,dy=p.y-p.py,sp2=dx*dx+dy*dy;if(sp2<r*r*.25||sp2>4e4)return false;
 const x0=b.x-b.w/2-r,x1=b.x+b.w/2+r,y0=b.y-b.h/2-r,y1=b.y+b.h/2+r,ox=p.px,oy=p.py;
 if(ox>x0&&ox<x1&&oy>y0&&oy<y1)return false;
 let t0=0,t1=1,nx=0,ny=0;
 if(dx==0){if(ox<=x0||ox>=x1)return false}else{let a=(x0-ox)/dx,c=(x1-ox)/dx,s=-1;if(a>c){const w=a;a=c;c=w;s=1}if(a>t0){t0=a;nx=s;ny=0}if(c<t1)t1=c;if(t0>t1)return false}
 if(dy==0){if(oy<=y0||oy>=y1)return false}else{let a=(y0-oy)/dy,c=(y1-oy)/dy,s=-1;if(a>c){const w=a;a=c;c=w;s=1}if(a>t0){t0=a;nx=0;ny=s}if(c<t1)t1=c;if(t0>t1)return false}
 if(t0<=0||t0>=1||(!nx&&!ny))return false;
 if(ny<0){sp_(e,p,b.y-b.h/2-r,b.y-b.h/2);return true}
 if(ny>0){p.y=y1;p.py=p.y;return true}
 p.x=nx<0?x0:x1;p.px=p.x;return true}
function solid(e,p){const r=p.r;
 for(const b of SB){if(sweepB(e,p,b))continue;const x0=b.x-b.w/2,x1=b.x+b.w/2;if(p.x<x0-r||p.x>x1+r||(T3.on&&Math.abs((e.ez||0)-(b.ez||0))>(b.dz||100)/2+6))continue;
  if(b.t=='Ramp'){if(p.x<x0||p.x>x1)continue;const u=(p.x-x0)/b.w,top=b.y+b.h/2-b.h*(b.d>0?u:1-u);if(p.y+r>top&&p.y<b.y+b.h/2)sp_(e,p,top-r,top)}
  else{const y0=b.y-b.h/2,y1=b.y+b.h/2;if(p.y+r<y0||p.y-r>y1)continue;const a=[p.x+r-x0,x1-(p.x-r),p.y+r-y0,y1-(p.y-r)],m=Math.min(...a);
   if(m==a[2])sp_(e,p,y0-r,y0);else if(m==a[3]){const vy=p.y-p.py;p.y=y1+r;p.py=p.y+Math.min(0,vy*.2)}else if(m==a[0]){const vx=p.x-p.px;p.x=x0-r;p.px=p.x-vx*.25}else{const vx=p.x-p.px;p.x=x1+r;p.px=p.x-vx*.25}}}
 if(e.k=='h'&&e.al&&(p===e.p[8]||p===e.p[10]))for(const o of E)if(o!==e&&o.k=='h'&&!o.al&&!o.in)for(const q of o.p){const top=q.y-q.r;if(Math.abs(p.x-q.x)<q.r+2&&p.y+r>top&&p.y+r<top+Math.max(30,q.r*4)&&p.y>=p.py-2)sp_(e,p,top-r,top)}
 for(const z of Z)if((z.v||z.an)&&!z.pc){const top=-(z.alt||0)-z.h;if(Math.abs(p.x-z.x)<z.w/2&&p.y+r>top&&p.y+r<top+30&&p.y>=p.py-2)sp_(e,p,top-r,top)}}
function drawB(b){const x=sx(b.x),y=sy(b.y),w=b.w*cam.z,h=b.h*cam.z;X.lineWidth=2*cam.z;X.strokeStyle='#333';
 if(b.t=='Ramp'){X.fillStyle='#8f8f9c';X.beginPath();X.moveTo(x-w/2,y+h/2);X.lineTo(x+w/2,y+h/2);X.lineTo(b.d>0?x+w/2:x-w/2,y-h/2);X.closePath();X.fill();X.stroke()}
 else{X.fillStyle=b.t=='Beam'?'#b98a55':'#a0a0ac';X.fillRect(x-w/2,y-h/2,w,h);X.strokeRect(x-w/2,y-h/2,w,h);if(b.t=='Block'){X.beginPath();X.moveTo(x-w/2,y);X.lineTo(x+w/2,y);X.moveTo(x,y-h/2);X.lineTo(x,y);X.stroke()}}}
const LNA={Monkey:['Ooh ooh!','🍌?','Eek!'],Bull:['Moo!','Hmph.','Nice day.'],Whale:['Whooo~','🎵 La la'],Shark:['Dun dun...','Hungry...'],Kraken:['RAWR!','Hello?']};
function sayZ(z,t){z.sy=t;z.sb=140;snd(z.t=='Monkey'?900:z.t=='Bull'?110:z.t=='Whale'?200:z.t=='Shark'?150:70,.25,'triangle',.06,.7)}
const KU=80,KD=5*KU; /* 1 unit = about one person tall (80px), so 5 units = 400px */
function watched(e,t){const h=e.p[2];for(const o of E)if(o.k=='h'&&o.al&&!o.in&&o!==e&&o!==t&&hy(o.p[2].x-h.x,o.p[2].y-h.y)<KD)return 1;return 0}
const PADT=['House','Tower','Hospital','Police','Base','Sentry','Fort','Cannon'];
let CR=[];function hill(x){let v=hill0(x)+tdh(x);if(!MP.w)for(const c of CR){const d=Math.abs(x-c.x);if(d<c.r){const u=d/c.r;v-=c.d*(1-u*u)*(1-u*u)}}return v}
function hill0(x){if(MP.w||MP.city)return 0;x-=(TX||0);const a=Math.abs(x),m=Math.max(0,Math.min(1,(a-150)/600)),sm=m*m*(3-2*m);return sm*Math.max(0,55*Math.sin(x/760+1)+40*Math.sin(x/330+2)+18*Math.sin(x/140+.5)+35)}
let PADC=null,PADL=-1;function padRefresh(){PADC=Z.filter(z=>z.pad!=null&&!z.ml);PADL=Z.length}
function hgt(x){let v=hill(x);if(MP.w)return 0;for(const z of(PADC&&PADL===Z.length?PADC:Z))if(z.pad!=null&&!z.ml){const d=Math.abs(x-z.x)-z.w/2-15;if(d<200){const w=d<=0?1:1-d/200,q=w*w*(3-2*w);v+=(z.pad-v)*q}}return HR?v:tunH(x,v)}
function zb(z){return z.pad!=null?z.pad:(z.t=='Beast'||z.v||z.an)?0:hgt(z.x)}
const TS={forts:2,cannons:3,rate:1};
function mkRole(e,r){e.role=r;e.job=0;if(r=='b'){e.wep=0;e.vest=0;e.mh=e.hp=100}else{e.vest=1;e.mh=e.hp=130}}
let TMon=0,TM={},PN=[];const PL=['Plan: cannons first, then charge!','We flank them from the hills!','Stay behind the fort!','Wait for my signal...','Their fort is weak, aim low!'];
function startTeams(hs){if(!hs.length)return;let cx=0;hs.forEach(e=>cx+=e.p[2].x);cx/=hs.length;const c1=Math.max(-5000,Math.min(5000,cx-2300)),c2=Math.max(-5000,Math.min(5000,cx+2300));
 const mkT=(bx,ed,ex)=>({ph:0,t:0,bx,ed,ex,f0:fr,nf:0,nc:0,rdy:{F:fr+380/TS.rate,C:fr+520/TS.rate,P:fr+700/TS.rate}});TM={1:mkT(c1,1,c2),2:mkT(c2,-1,c1)};TMon=1;for(const k of[1,2]){const ms=hs.filter(e=>e.team==k),nb=Math.max(1,Math.round(ms.length/2.7));ms.forEach((e,i)=>{mkRole(e,i<nb?'b':'s');if(i<nb){const nx=TM[k].bx+rr(-120,120),dx=nx-e.p[2].x,dy=-hgt(nx)-60-e.p[2].y;for(const q of e.p){q.x+=dx;q.px+=dx;q.y+=dy;q.py+=dy}for(let j=0;j<12;j++)G.push({x:nx+rr(-15,15),y:-hgt(nx)-rr(0,20),vx:rr(-1.5,1.5),vy:rr(-2,0),l:30,k:'f',r:6,c:'#bbb'})}})}hs.forEach(e=>{e.sl=rr(-150,150);e.sf=0;say(e,e.role=='b'?'Builders, set up camp!':'Soldiers, set up camp!')})}
function tSpot(k,kind,i){const T=TM[k],ed=T.ed,F=kind=='Fort';return Math.max(-5800,Math.min(5800,F?T.bx+ed*300+(T.nf%2?1:-1)*Math.ceil(T.nf++/2)*330:T.bx+ed*(i<2?(i?-70:80):rr(-220,420))))}
function tBuild(k,kind,i,xo){const T=TM[k],ed=T.ed,F=kind=='Fort',x=xo!=null?xo:tSpot(k,kind,i),w=F?280:90,hp=F?1400:500;
 for(let j=0;j<20;j++)G.push({x:x+rr(-w/2,w/2),y:-hgt(x)-rr(0,20),vx:rr(-1,1),vy:rr(-2,0),l:40,k:'f',r:8,c:'#aaa'});snd(200,.2,'square',.07,.5);
 Z.push({t:kind,x,w,h:F?130:60,hp,mh:hp,in:[],c:k==1?'#d22':'#25d',d:ed,cd:rr(100,200),a:0,cdw:0,s:1,tm:k,pad:hill(x),ca:ed>0?-.78:Math.PI+.78});
 if(F){const ws=[...Object.keys(GUN),...Object.keys(MEL)];for(let i=0;i<3;i++){const m=person('Soldier',x+(i-1)*55,-hill(x)-60);m.team=k;m.sl=rr(-150,150);m.sf=0;m.foe=0;m.pz=0;m.wep={t:pk(ws),cd:rr(20,60)};mkRole(m,'s');say(m,i?'Defending the fort!':'Reporting for duty!')}}}
function tPlane(k){const T=TM[k];for(let i=0;i<3;i++){const x=T.bx+T.ed*(300+i*150);PN.push({tm:k,x,y:-hgt(x)-30-i*14,vx:0,vy:0,hp:70,mh:70,d:T.ed,bc:0,gc:0,rot:0})}snd(300,.4,'sawtooth',.06,1.6)}
function bail(q){for(let i=0;i<3;i++){const m=person('Human',q.x+(i-1)*26,q.y-i*8);m.team=q.tm;m.para=1;m.pd=q.d*.5;m.foe=0;m.pz=0;m.sl=0;m.sf=0;m.wep={t:'Pistol',cd:30};mkRole(m,'s');say(m,i?'Jumping!':'Bailing out!')}}
function planeStep(){if(st.build)return;for(const p of PN){
 if(p.hp<=0){p.vy+=.22;p.x+=p.vx;p.y+=p.vy;p.rot+=.06*p.d;if(fr%2)G.push({x:p.x,y:p.y,vx:rr(-1,1),vy:-1,l:25,k:'f',r:6,c:pk(['#333','#f80','#777'])});if(p.y>-hgt(p.x)-8){ex(p.x,p.y,150,80);p.rm=1}continue}
 if(p.fire){p.vx+=(p.d*2-p.vx)*.02;p.x+=p.vx;p.y+=1.5;p.rot=.25*p.d;for(let i=0;i<2;i++)G.push({x:p.x-p.d*30,y:p.y+rr(-6,6),vx:rr(-1,1),vy:rr(-2,0),l:30,k:'f',r:rr(5,10),c:pk(['#f80','#fc2','#f40','#444'])});if(p.y>-hgt(p.x)-8){ex(p.x,p.y,170,90);p.rm=1}continue}
 const T=TM[p.tm],og=p.tm==1?2:1,arm=!T||T.ph>=3,tg=arm?Z.filter(z=>z.tm==og&&z.hp>0&&(z.t=='Fort'||z.t=='Cannon')).sort((a,b)=>Math.abs(a.x-p.x)-Math.abs(b.x-p.x))[0]:null,tx=arm?(tg?tg.x:TM[og]?TM[og].bx:0):(T?T.bx+T.ed*300:p.x),dx=tx-p.x;
 if(Math.abs(dx)>900)p.d=sg(dx)||p.d;p.vx+=(p.d*6-p.vx)*.04;p.x+=p.vx;const ty=-hgt(p.x)-380;p.vy=(ty-p.y)*.03;p.y+=p.vy;p.rot=p.vy*.04*p.d;
 if(fr%3==0)G.push({x:p.x-p.d*40,y:p.y,vx:0,vy:0,l:12,k:'f',r:3,c:'#ccc'});
 p.bc--;if(tg&&Math.abs(dx)<130&&p.bc<=0){p.bc=12;B.push({x:p.x,y:p.y+14,vx:p.vx*.8,vy:1,l:400,d:60,cb:1,r:1,tm:p.tm});snd(220,.3,'sine',.07,.3)}
 p.gc--;const t=arm?find({p:[,,{x:p.x,y:p.y}]},o=>o.team&&o.team!=p.tm,600):null;if(t&&p.gc<=0){const a=Math.atan2(t.p[1].y-p.y,t.p[1].x-p.x)+rr(-.05,.05);p.gc=10;B.push({x:p.x,y:p.y+8,vx:Math.cos(a)*12,vy:Math.sin(a)*12,l:60,d:9,tm:p.tm});snd(400,.04,'square',.03,.5)}}
 PN=PN.filter(p=>!p.rm)}
function drawPl(p){const k=cam.z,c=p.tm==1?'#d22':'#25d';X.save();X.translate(sx(p.x),sy(p.y));X.scale(k*p.d,k);X.rotate(p.rot||0);
 X.fillStyle=c;X.beginPath();X.ellipse(0,0,44,9,0,0,7);X.fill();X.fillStyle='#e8e8ee';X.beginPath();X.moveTo(-36,-4);X.lineTo(-52,-26);X.lineTo(-28,-4);X.fill();X.fillRect(-52,-3,22,5);
 X.fillStyle='#bdf';X.beginPath();X.ellipse(12,-6,10,5,0,0,7);X.fill();X.fillStyle='#778';X.beginPath();X.moveTo(-8,3);X.lineTo(14,3);X.lineTo(-14,20);X.lineTo(-24,20);X.fill();
 X.fillStyle='#333';X.fillRect(42,-2,4,4);X.fillRect(44,-14*Math.abs(Math.cos(fr)),2,28*Math.abs(Math.cos(fr)));
 if(p.hp<p.mh){X.scale(p.d,1);X.fillStyle='#400';X.fillRect(-20,-34,40,4);X.fillStyle='#3d3';X.fillRect(-20,-34,40*Math.max(0,p.hp/p.mh),4)}X.restore()}
function teamStep(){if(!TMon||st.build)return;
 for(const k of[1,2]){const T=TM[k],ms=E.filter(e=>e.k=='h'&&e.al&&e.team==k&&!e.in);if(!ms.length)continue;T.t++;const el=fr-T.f0;
  if(T.ph<3){const ph=el<350?0:1;if(ph!=T.ph){T.ph=ph;say(pk(ms),'Build a fort!')}if(el>=1170){T.ph=3;say(pk(ms),'ATTACK!')}}
  if(T.ph<4){const bs=ms.filter(e=>e.role=='b');if(!bs.length){if((T.nob=(T.nob||0)+1)>600){const sd=ms.find(e=>e.role=='s');if(sd){mkRole(sd,'b');say(sd,'I will build!')}T.nob=0}}else T.nob=0;const idle=()=>bs.find(e=>!e.job&&e.stun<=0),
   mk=(kd,fn)=>{if(fr>=T.rdy[kd]&&fn())T.rdy[kd]=fr+2340/TS.rate},
   cn=(t,kd)=>Z.filter(z=>z.tm==k&&z.t==t&&z.hp>0).length+bs.filter(e=>e.job&&e.job.k==kd).length,
   give=(kd,x,i)=>{const b=idle();if(!b)return false;b.job={k:kd,x,i,t:150};say(b,pk(['On it!','Building!','I will build it.']));return true};
   mk('F',()=>cn('Fort','F')>=TS.forts||(idle()&&give('F',tSpot(k,'Fort'))));
   mk('C',()=>cn('Cannon','C')>=TS.cannons||(idle()&&give('C',tSpot(k,'Cannon',T.nc),T.nc++)));
   mk('P',()=>idle()?give('P',T.bx+T.ed*300):false)}
  if(T.ph==3&&!E.some(o=>o.k=='h'&&o.al&&o.team&&o.team!=k)){T.ph=4;say(pk(ms),'We won!')}}}
/* radio */
const CHN=['Off','ASMR Tapping','News','Talk Show'];
const RD={r:null,ch:0,nx:0,cap:'',busy:0,tok:0,q:[],last:'',lastT:null,tts:0,intro:1,burst:0};
const TALK=[
['Maya, I need to know. Is a hot dog a sandwich?',"Rick, no. It's a hot dog. We have been over this.","But it's meat inside bread!","By that logic a taco is a sandwich, and I refuse to live in that world.",'The phones are going to light up after this one.'],
['Why does the dryer eat exactly one sock every single time?',"I think there's a tiny sock kingdom behind the lint trap.","That is the most believable theory I have heard all week.",'They hold elections and everything.'],
['Ten minute nap today. I woke up completely convinced it was Thursday.','What day was it?','Tuesday. I missed two whole days in my head.',"Rick, that's called being a morning person."],
['Quick poll. Pineapple on pizza, yes or no?',"Yes, and I'm not sorry.",'Maya, you are a danger to this show.','Sweet and salty is a classic combo, Rick.',"Fine. But only one slice, and I'm not telling my mother."],
['I saw a guy carrying a rocket launcher into the grocery store today.','Was he in the express lane?','He had way more than ten items.',"Then I'm calling the manager."],
['That cloud over the studio looks exactly like a duck.',"Rick, that's a cloud shaped like a slightly bigger cloud.","No, look, it has a beak!",'Okay, now I see a very confused duck.'],
['Do you think pigeons are secretly government drones?',"I think pigeons are just pigeons, Rick.",'Then why do they all walk like they have a mission?','Because they want your fries.'],
['My coffee was too hot, so I waited. Then it was too cold.','There is no middle, Rick. There is only a three second window.','Nobody ever tells you about the window.',"It's the secret of the universe."],
['I got a haircut yesterday and nobody noticed.','Rick, I noticed.','You did?','Yes. It looks exactly the same as before.'],
['Is it weird that I talk to my houseplant?','Not at all. Does it answer back?',"Only when I forget to water it. It gets very quiet.",'That is the passive aggressive kind of plant.'],
['Why do we park in a driveway and drive on a parkway?',"Maya, that's a question for a smarter show.",'Then why am I asking you?','Because the other show cancelled.']];
function stopTTS(){try{if(window.speechSynthesis)speechSynthesis.cancel()}catch(_){}}
function radioNext(e){e.ch=(e.ch+1)%4;e.lb=120;stopTTS();snd(500,.18,'sawtooth',.05,2.5);if(e.ch>1){try{if(window.speechSynthesis&&window.SpeechSynthesisUtterance){const u=new SpeechSynthesisUtterance(' ');u.volume=0;speechSynthesis.speak(u)}}catch(_){}}}
function tapSnd(){if(!AC||nv>10)return;try{const n=Math.floor(AC.sampleRate*.04),b=AC.createBuffer(1,n,AC.sampleRate),d=b.getChannelData(0);for(let i=0;i<n;i++)d[i]=(R()*2-1)*Math.pow(1-i/n,3);const s=AC.createBufferSource(),f=AC.createBiquadFilter(),g=AC.createGain();nv++;s.onended=()=>nv--;s.buffer=b;f.type='bandpass';f.frequency.value=rr(1200,4500);f.Q.value=2;g.gain.value=rr(.3,.6);s.connect(f);f.connect(g);let o=g;if(AC.createStereoPanner){const pn=AC.createStereoPanner();pn.pan.value=rr(-.8,.8);g.connect(pn);o=pn}o.connect(AC.destination);s.start()}catch(_){nv--}}
function rdSpeak(txt,cap,pitch,vi){RD.cap=cap;RD.busy=1;const tk=++RD.tok;RD.nx=txt.length*4+90;RD.tts=0;
 try{if(RVON&&window.speechSynthesis&&window.SpeechSynthesisUtterance){const u=new SpeechSynthesisUtterance(txt);u.pitch=pitch;u.rate=1.05;const pv=pickVoice(vi,pitch);if(pv)u.voice=pv;u.onend=u.onerror=()=>{if(RD.tok==tk){RD.busy=0;RD.nx=Math.min(RD.nx,45)}};speechSynthesis.speak(u);RD.tts=1}}catch(_){RD.tts=0}}
let RDD={};
const RCL={wx:'The bad weather has passed.',dis:'The storm warning has been lifted.',mon:'The monsters are gone.',sh:'The shadow giant is gone.',sk:'The skinwalker has been eliminated.',sl:'The Still Life is gone.',kid:'The kidnapper has been caught.',zom:'The zombies are gone.',ti:'The titan has been defeated.',nuke:'The nuclear threat is over.',rad:'The blast zone is now safe to enter.',heist:'The robbery is over and the gang has left the building.',maf:'The gang has been wiped out.',bomb:'The bombs have been defused.',tr:'The T-Rex has been taken down.',saw:'The saw car has been taken out of action.',mdz:'The disasters on the Moon have ended.',tf:'The fight between the red and blue teams is over.'};
function radioClear(){for(const e of E)if(e.rh){e.rh=0;if(e.in&&e.it>1e8)e.it=rr(20,220);say(e,pk(['😮‍💨 All clear!','Finally, it\'s safe!','Back outside we go!']))}}
function newsLine(){const hs=E.filter(e=>e.k=='h'),al=hs.filter(e=>e.al),cnt=t=>al.filter(e=>e.t==t&&!e.z).length,H=[];
 {const DG={wx:wthr!='clear',dis:!!dis,mon:cnt('Monster')>0,sh:cnt('Shadow')>0,sk:cnt('Skinwalker')>0,sl:cnt('Still Life')>0,kid:al.some(e=>e.t=='Kidnapper'&&!e.arr),zom:al.some(e=>e.z),ti:Z.some(z=>z.t=='Beast'&&z.hp>0),nuke:NK.length>0,rad:RAD.length>0,maf:cnt('Mafia')>0,heist:!!(MF.heist&&MF.heist.on),bomb:E.some(e=>e.b&&e.arm),tr:cnt('T-Rex')>0,saw:Z.some(z=>z.t=='Saw Car'&&z.hp>0),mdz:MD.length>0,tf:al.some(e=>e.fw)},gone=Object.keys(RDD).filter(k=>RDD[k]&&!DG[k]);RDD=DG;
  if(gone.length){const any=Object.values(DG).some(Boolean),l=gone.map(k=>RCL[k]).join(' ')+(any?'':' ALL CLEAR! It is now safe to go back outside.');if(!any)radioClear();RD.last=l;return l}}
 const WT={clear:'skies are clear and sunny',rain:'rain is falling across the region, so bring an umbrella',snow:'snow is falling and the roads are slippery',fog:'thick fog is covering the area and visibility is very low',storm:'a thunderstorm is rolling in and lightning strikes have been reported'};
 H.push('Weather update for the '+MP.n+' region: '+WT[wthr]+'.');
 if(dis){const w=dis.x>cam.x+300?'to the east':dis.x<cam.x-300?'to the west':'right overhead';const t=dis.t=='tornado'?'BREAKING NEWS! A tornado is on the ground '+w+' and moving fast. Take cover immediately!':dis.t=='wind'?'A severe wind warning is in effect. Hold on to your hats.':'A blizzard warning is in effect. Stay inside and stay warm.';H.push(t,t)}
 const mc=cnt('Monster');if(mc)H.push('Authorities warn that '+(mc>1?mc+' tall monsters are':'a tall monster is')+' on the loose. Stay indoors and lock your doors!','Monster sightings continue. Police say do not try to reason with them.');
 if(cnt('Shadow'))H.push('Witnesses describe a shadowy giant slamming people into the ground. Police urge everyone to keep their distance.');
 if(Z.some(z=>z.t=='Beast'&&z.hp>0))H.push('BREAKING NEWS! A titan taller than any building is stomping across the countryside. Run!');
 const zc=al.filter(e=>e.z).length;if(zc)H.push('Health officials confirm '+zc+' infected '+(zc>1?'people':'person')+'. Do not let them bite you.');
 if(cnt('Kidnapper')){H.push('Police are searching for a masked kidnapper. Do not walk alone.');if(al.some(e=>e.t=='Kidnapper'&&e.kd>0))H.push('Breaking: a masked kidnapper is on the move with a victim!')}
 if(cnt('Ukrainian'))H.push('Witnesses report a very angry man in a blue shirt and yellow pants who punches strangers and then runs away.');
 if(cnt('Still Life'))H.push('Reports of a pale, faceless figure that appears out of nowhere the moment someone is alone. Officials warn: stay in groups and never wander off by yourself.','The Still Life sees everyone, everywhere. Stay close to other people.');
 if(hs.some(e=>e.al&&e.lab))H.push('Emergency services report an ambulance rushing an expectant mother to the hospital.');
 if(cnt('Skinwalker'))H.push('Locals report a creature that wears the skin of whatever it kills. If someone you know is acting strange, do not trust them.');
 if(cnt('Fat Ragdoll'))H.push('Seismologists are baffled: a very large, slow-moving person is walking around and every single footstep shakes the ground.','Residents report a small earthquake with every step of a heavy walker. Buildings nearby are taking damage, so hold on to your furniture.');
 if(cnt('T-Rex')){H.push('BREAKING NEWS! A living T-Rex is on the loose! It bites people, shakes them around in its jaws and throws them across the landscape. Stay indoors!','Wildlife officials confirm a dinosaur in the area. Keep your distance and do not try to feed it.');if(al.some(e=>e.t=='T-Rex'&&e.trs>0))H.push('Witnesses say the T-Rex is shaking someone around in its jaws right now!')}
 if(L.some(q=>q.t=='Slime'))H.push('Residents report sticky purple slime oozing across the ground. Anything that touches it slows to a crawl.');
 {const c4n=E.filter(e=>e.c4&&!e.rm).length;if(c4n)H.push('Police report '+c4n+' C4 charge'+(c4n>1?'s':'')+' planted in the area. Anyone holding the remote can set them all off at once.','Bomb squads warn that the planted C4 can be detonated by remote at any moment.')}
 {let tn=0,tc=0;if(typeof TUF!='undefined'){for(let i=0;i<=3000;i++){if(TUF[i]===TUF[i])tn++;if(Math.abs(TDA[i])>6)tc++}}
  if(tn)H.push('Engineers report a tunnel about '+(tn*20)+' units long cut sideways through the hills. Crews say the roof is holding.',tn>60?'Commuters are calling the new tunnel network the longest shortcut in the region.':'A new tunnel has opened under the hills. Mind your head.');
  if(tc>20)H.push('Geologists report that hills have been raised, lowered and carved up across the region. The landscape no longer matches the maps.');
  if(CR.length>3)H.push('Survey crews count '+CR.length+' craters in the ground after the recent explosions.');
  for(const x of RX)if(fr<x.u)H.push(x.t)}
 if(fr-HEALT<4*SPM)H.push('Medics report a mystery syringe that instantly heals injuries. Doctors are impressed.');
 const sc=cnt('Soldier');if(sc)H.push('Soldiers are patrolling the area. The army asks everyone to remain calm.');
 if(cnt('Doctor'))H.push('Doctors are on the scene and are healing anyone who needs it.');
 {const lj=cnt('Lumberjack'),bl=al.filter(e=>(e.t=='Builder'||e.role=='b')&&!e.z),nw=WNEED?bl.filter(e=>!e.team&&!(e.wood>0)).length:0;
  if(lj)H.push('Lumberjacks are felling trees across the region and hauling the wood to the builders.');
  if(bl.length&&nw)H.push('Construction crews report a wood shortage: '+nw+' builder'+(nw>1?'s have':' has')+' no wood and cannot build anything.',lj?'Builders are waiting for the lumberjacks to bring more wood.':'Builders are calling for a lumberjack. No wood, no buildings.');
  if(Z.some(z=>z.t=='Saw Car'&&z.hp>0))H.push('Police warn of a saw car on the loose. It shreds anything in front of it, so stay clear of the blade!');
  if(MD.length)H.push('Astronomers report a natural disaster on the Moon: '+MD.map(d=>({tornado:'a tornado',quake:'moonquakes',bolt:'lightning strikes',volcano:'a volcanic eruption'})[d.t]).join(' and ')+'.');
  if(MC.length)H.push('Telescopes show '+MC.length+' fresh crater'+(MC.length>1?'s':'')+' on the surface of the Moon.');
  const mb=Z.filter(z=>z.ml&&(z.t=='House'||z.t=='Tower'||z.t=='Sentry')).length;if(mb)H.push('Moon base update: '+mb+' building'+(mb>1?'s have':' has')+' been set up on the Moon.');
  if(E.some(e=>e.wep&&e.wep.t=='Katana'||e.t=='Katana'))H.push('Witnesses report someone swinging a katana. Keep your distance.')}
 {const mr=al.filter(e=>e.mt&&e.team==1&&!e.z).length,mb=al.filter(e=>e.mt&&e.team==2&&!e.z).length,fw=al.filter(e=>e.fw),a=fw.filter(e=>e.team==1).length,b=fw.filter(e=>e.team==2).length;
  if(fw.length)H.push('BREAKING: the red team and the blue team are fighting! '+a+' red and '+b+' blue fighters are still standing.',a>b?'The red team is winning the fight.':b>a?'The blue team is winning the fight.':'The red and blue teams are evenly matched.');
  else if(mr||mb)H.push('Two sides are forming: '+mr+' on the red team and '+mb+' on the blue team. Tension is rising.')}
 if(cnt('Builder')||Z.some(z=>z.t=='House'||z.t=='Tower'))H.push('The construction boom continues with '+Z.filter(z=>z.t=='House'||z.t=='Tower').length+' buildings in the region.');
 if(cnt('Robot'))H.push('Robots have been spotted walking among us. Experts say do not panic.');
 if(TMon){const a1=al.filter(e=>e.team==1).length,a2=al.filter(e=>e.team==2).length,ph=['Both sides are pulling back.','Both sides are building forts and cannons.','Sources say both sides are planning an attack.','Heavy fighting has been reported.','One side has won the battle.'][Math.min(4,TM[1]?TM[1].ph:0)];H.push('The standoff between the red and blue teams continues, with '+a1+' red and '+a2+' blue fighters left. '+ph,'The war between the red and blue teams is escalating. '+ph)}
 if(Z.some(z=>z.t=='Cannon'&&z.hp>0))H.push('Cannon fire has been heard in the distance.');
 if(NK.length)H.push('BREAKING NEWS! A massive nuclear explosion has been reported. A mushroom cloud is rising over the horizon!','BREAKING NEWS! A nuclear blast has shaken the region. Experts urge everyone to stay calm.');
 else if(E.some(e=>e.t=='Nuke'&&e.arm))H.push('Reports of an armed nuke sitting out in the open. Please do not touch it.');
 if(E.some(e=>e.b&&e.arm))H.push('Explosives have been armed in the area. Bomb squads are on the way.');
 if(RAD.length){const r=RAD[RAD.length-1],left=Math.max(1,Math.ceil((r.life-(fr-r.t0))/(SPM/60))),w=r.x>cam.x+300?'to the east':r.x<cam.x-300?'to the west':'right overhead';H.push('BREAKING NEWS! Dangerous radiation is lingering over the blast zone '+w+'. Officials say it will fade in about '+left+' seconds. Stay out of the area!','Radiation warning: the blast zone is off limits for another '+left+' seconds. Anyone caught outside in it is taking damage.','Officials say that staying indoors protects you from the radiation. Do not go near the blast zone.')}
 if(MF.plane&&Z.includes(MF.plane)){H.push('Police report that the mafia has bought a plane and is flying weed deliveries to customers.');if(MF.dl&&(MF.dl.st=='fly'||MF.dl.st=='home'))H.push('A mafia plane is in the air right now on a weed run!')}
 const mfc=cnt('Mafia');if(mfc){H.push('Police warn that the mafia is out collecting protection money. Pay up, or else.','Word on the street: people who refuse to pay the mafia get shot.');if(al.some(o=>hasJob(o)&&o.t!='Police'))H.push('The mafia is charging people with jobs extra, since workers earn $50 a minute.');if(MF.paid)H.push('The mafia has collected $'+MF.cash+' in protection money so far, from '+MF.paid+(MF.paid>1?' payments.':' payment.'));if(MF.wallet>=150&&mfc<5)H.push('The mafia has enough cash to bribe people into joining. Anyone who refuses gets shot.');if(mfc>1)H.push('The mafia now has '+mfc+' members, and they share one wallet.');if(MF.heist&&MF.heist.on)H.push('BREAKING NEWS! The mafia is robbing a '+(MF.heist.z.t=='Jobs'?'job center':MF.heist.z.t.toLowerCase())+' right now! Stay away!');if(al.some(o=>hasJob(o)))H.push('Economy report: working people earn $50 a minute. The mafia is watching their wallets.');if(MF.rob)H.push('The mafia gang has robbed '+MF.rob+(MF.rob>1?' buildings':' building')+' and stolen $'+MF.stolen+' so far.');if(MF.kills)H.push('Shocking news: the mafia has shot '+MF.kills+(MF.kills>1?' people':' person')+' who refused to pay.');if(al.some(e=>e.t=='Mafia'&&e.ms=='demand'))H.push('Witnesses say a man in a black suit and hat is demanding cash from a stranger right now.');if(al.some(e=>e.t=='Mafia'&&e.ms=='shoot'))H.push('BREAKING NEWS! Shots fired! The mafia is gunning down someone who refused to pay!','Gunfire has been reported. The mafia is shooting at a person who would not hand over their money.')}
 const dd=hs.filter(e=>!e.al).length;if(dd)H.push('Police say '+dd+(dd>1?' people have':' person has')+' been found dead today.');
 if(al.length)H.push('The local population currently stands at '+al.length+' residents.');
 const vc=Z.filter(z=>z.v).length;if(vc)H.push('Traffic report: there '+(vc>1?'are '+vc+' vehicles':'is 1 vehicle')+' on the road.');
 if(L.length>30)H.push('Crews are cleaning up a large '+L[0].t.toLowerCase()+' spill.');
 if(st.g<.15)H.push('Scientists are baffled as gravity weakens. Residents report floating.');else if(st.g>.9)H.push('Gravity is unusually strong today. Everyone feels heavy.');
 if(MP.w)H.push('Sea levels are high and the ocean is calm.');
 if(H.length<3)H.push('In other news, nothing is happening, which experts find suspicious.','That is all for now. Stay safe out there.');
 const pool=H.filter(h=>h!==RD.last),l=pk(pool.length?pool:H);RD.last=l;return l}
function radioStep(){let r=null,bd=1e9;const rng=(W/2)/cam.z+500;
 for(const e of E)if(e.t=='Radio'){if(e.lb>0)e.lb--;if(e.ch>0&&!e.rm){const d=Math.abs(e.p[0].x-cam.x);if(d<rng&&d<bd){bd=d;r=e}}}
 if(r!==RD.r||(r&&r.ch!==RD.ch)){if(RD.r||r)stopTTS();RD.r=r;RD.ch=r?r.ch:0;RD.nx=20;RD.cap='';RD.q=[];RD.busy=0;RD.tok++;RD.intro=1;RD.burst=0}
 if(!r)return;
 if(RD.ch==1){if(--RD.nx<=0){tapSnd();if(--RD.burst>0){RD.cap=pk(['*tap tap tap*','*tk tk tk*','*tippy tap*','*scritch scritch*','*tap tap*']);RD.nx=rr(4,8)}else{RD.cap='';RD.nx=rr(35,80);RD.burst=Math.ceil(rr(3,7))}}}
 else if(RD.ch==2){if(--RD.nx<=0){let l=newsLine();const t=RD.intro?'This is Ava Lane with Channel Two news. '+l:l;RD.intro=0;rdSpeak(t,'📰 Ava Lane: '+l,1.15,0)}}
 else if(RD.ch==3){if(--RD.nx<=0){if(!RD.q.length){let tp;do tp=pk(TALK);while(tp===RD.lastT);RD.lastT=tp;RD.q=tp.map((t,i)=>({w:i%2?'Maya':'Rick',t}));if(RD.intro){RD.q.unshift({w:'Rick',t:'Welcome back to the Rick and Maya Show!'},{w:'Maya',t:'Good to be here, Rick.'});RD.intro=0}}
   const l=RD.q.shift();rdSpeak(l.t,l.w+': '+l.t,l.w=='Rick'?.7:1.4,l.w=='Rick'?0:1);if(!RD.q.length)RD.nx+=80}}
 if(RD.ch>1&&RD.busy&&!RD.tts&&fr%5==0)snd(rr(180,320)+(RD.cap[0]=='M'?220:0),.05,'triangle',.03)}
function rbub(e,txt){const f=12*Math.min(1.3,Math.max(.8,cam.z));X.font=f+'px system-ui';X.textAlign='center';const mw=Math.min(240,W-30),ls=[];let c='';for(const w of txt.split(' ')){if(c&&X.measureText(c+' '+w).width>mw){ls.push(c);c=w}else c=c?c+' '+w:w}ls.push(c);
 const lh=f*1.25,bw=Math.min(mw,Math.max(...ls.map(l=>X.measureText(l).width)))+14,bh=ls.length*lh+8;let x=sx(e.p[0].x),y=sy(e.p[0].y)-42*cam.z-bh;x=Math.max(bw/2+4,Math.min(W-bw/2-4,x));y=Math.max(70,y);
 X.fillStyle='#fff';X.strokeStyle='#333';X.lineWidth=1;X.beginPath();X.roundRect(x-bw/2,y,bw,bh,8);X.fill();X.stroke();X.fillStyle='#111';ls.forEach((l,i)=>X.fillText(l,x,y+4+lh*(i+.8)))}
function lonely(e,t){let b=0,bs=-1;for(let x=-5000;x<=5000;x+=250){let m=1e9;for(const o of E)if(o!==e&&o!==t&&o.k=='h'&&o.al)m=Math.min(m,Math.abs(o.p[2].x-x));if(m>bs){bs=m;b=x}}return b}
function mkZ(n,x){const v=!!VS[n],V=v?VS[n]:AN[n],z={t:n,v:v?1:0,an:v?0:1,x,w:V.w,h:V.h,hp:V.hp,mh:V.hp,in:[],c:pk(['#c33','#37c','#3a5','#c90','#778']),d:1,cd:0,a:0,cdw:0,s:1,ph:0,tt:0,tg:null,alt:0,ta:0};Z.push(z);
 if(v){const h=near(x,-30,700,o=>o.k=='h'&&o.al&&!o.in&&!o.z&&!o.an&&o.t!='Monster'&&o.t!='Shadow');if(h)h.go=z}}
function stepV(z){if(z.drag||z.mfp)return;const V=z.v?VS[z.t]:AN[z.t],ok=!V.sea||MP.w,fnd=(f,m)=>find({p:[,,{x:z.x,y:-30}]},f,m);z.ph+=.1;z.cdw--;if(z.sb>0)z.sb--;
 if(z.t=='Whale'){z.wt=(z.wt||0)+1;if(z.wt>2340){z.wt=0;z.sp2=50;snd(300,.9,'sawtooth',.06,.4)}if(z.sp2>0){z.sp2--;for(let i=0;i<3;i++)L.push({x:z.x+z.d*170+rr(-6,6),y:-(z.alt||0)-z.h,vx:rr(-1,1),vy:rr(-10,-6),t:'Water',l:200})}}
 if(z.v){let ta=0;if(z.in.length){if(z.cdw<=0){z.cdw=rr(100,300);z.d=pk([-1,1]);z.ta=V.a?pk(V.a):0}if(ok)z.x+=z.d*V.sp;ta=z.ta}
  if(z.t=='Boat')ta=MP.w?-WL:0;if(z.t=='Submarine')ta=MP.w?z.ta:0;
  z.alt+=(ta-z.alt)*.02;if(!V.sea&&!MP.w){const g0=hgt(z.x);z.alt=(z.t=='Car'||z.t=='Truck'||z.t=='Tank'||z.t=='Tesla Roadster')?g0:Math.max(z.alt,g0)}if(Math.abs(z.x)>LIM())z.d=-sg(z.x);
  if(z.t=='Tank'&&z.in.length){z.cd--;const t=fnd(foeOf,800);if(t&&z.cd<=0){const dx=t.p[1].x-z.x,a=Math.atan2(t.p[1].y+60,dx);z.d=sg(dx)||z.d;B.push({x:z.x,y:-60,vx:Math.cos(a)*14,vy:Math.sin(a)*14,l:60,d:0,o:z,fz:1,r:1});z.cd=50;snd(110,.2,'sawtooth',.1,.4)}}}
 else{if(z.ct){const t=z.ct,c=t.p[1];if(t.rm||t.in||--z.cp<=0){if(!t.rm){hurt(t,55,c,z.d*4,-4);shake=Math.max(shake,6);snd(70,.3,'sawtooth',.12,.4)}z.ct=0;z.cd=90;return}t.stun=6;const up=z.cp>25;c.x+=(z.x+z.d*60-c.x)*.3;c.y+=((up?-(z.alt||0)-z.h-15:-8)-c.y)*(up?.3:.6);z.x+=z.d*V.sp*.4;return}
  if(z.t=='Monkey'&&!z.wp){const h=fnd(o=>o.wep&&o.t!='Shadow',350);if(h){const dx=h.p[2].x-z.x;z.d=sg(dx)||z.d;z.x+=z.d*V.sp*1.5;if(Math.abs(dx)<40){z.wp=h.wep.t;h.wep=0;sayZ(z,'🐒 Mine!')}return}}
  const T=V.r?fnd(o=>!foeOf(o)&&o.t!='Shadow',V.sight):null;
  if(V.sea){if(!ok){z.alt=0;return}z.alt+=((z.t=='Kraken'?0:z.t=='Whale'?40:-WL-60)-z.alt)*.03}
  else z.alt=z.t=='Monkey'&&z.tt?Math.abs(Math.sin(z.ph))*25:0;
  if(T){const dx=T.p[2].x-z.x;z.d=sg(dx)||z.d;if(Math.abs(dx)>V.r*.8)z.x+=z.d*V.sp;if(Math.abs(dx)<V.r&&zReachZ(z,T)&&--z.cd<=0){z.cd=V.c;if(z.t=='Bull'){z.ct=T;z.cp=90}else hurt(T,V.d,T.p[1],z.d*5,-5);if(z.t=='Kraken')shake=Math.max(shake,5)}}
  else{if(z.cdw<=0){z.cdw=rr(100,300);z.d=pk([-1,1]);z.tt=R()<.7?1:0}if(z.tt)z.x+=z.d*V.sp*.6;if(R()<.004)sayZ(z,pk(LNA[z.t]))}
  if(z.t=='Kraken')for(const o of Z)if(o.v&&Math.abs(o.x-z.x)<350)o.hp-=1.5;
  if(Math.abs(z.x)>LIM())z.d=-sg(z.x)}}
function wreck(z){const i=Z.indexOf(z);if(i>=0)Z.splice(i,1);for(let i=0;i<(z.s>1?150:40);i++)G.push({x:z.x+rr(-z.w/2,z.w/2),y:-rr(0,z.h),vx:rr(-4,4),vy:rr(-6,0),l:rr(200,500),k:'o',r:rr(2,5)*Math.sqrt(z.s||1),c:pk(['#765','#987','#654','#aaa'])});for(let i=0;i<30;i++)G.push({x:z.x+rr(-z.w/2,z.w/2),y:-rr(0,z.h),vx:rr(-2,2),vy:rr(-3,0),l:rr(30,70),k:'f',r:rr(8,16)*(z.s||1)*.6,c:'#999'});shake=Math.max(shake,10);
 for(const e of z.in){e.in=0;e.go=0;place(e,z.x+rr(-30,30),-36*e.sc);hurt(e,rr(10,40),e.p[1],rr(-3,3),-4)}z.in=[]}
function stepZ(){if(st.build)return;for(const z of[...Z]){if(z.hp<=0){wreck(z);continue}if(z.v||z.an){stepV(z);continue}
 if(z.t=='Car'){if(z.in.length){if(--z.cdw<=0){z.cdw=rr(120,300);z.d=pk([-1,1])}z.x+=z.d*5;if(Math.abs(z.x)>LIM())z.d=-sg(z.x)}}
 else if(z.t=='Beast'){let T=z.tg;if(!T||T.rm||T.hp<=0||(T.k=='h'&&(!T.al||T.in))||--z.tt<=0){z.tt=rr(300,700);z.tg=T=null;const bl=Z.filter(q=>q!==z&&q.t!='Beast'),ps=E.filter(e=>e.k=='h'&&e.al&&!e.in&&!e.z),pool=R()<.75?(bl.length?bl:ps):(ps.length?ps:bl);if(pool.length)z.tg=T=pk(pool)}
  if(T){const per=T.k=='h',dx=(per?T.p[2].x:T.x)-z.x,reach=1250+(per?0:T.w/2);z.d=sg(dx)||1;
   if(Math.abs(dx)>reach){z.x+=z.d*3;z.ph+=.05;if(fr%30==0)shake=Math.max(shake,4)}
   else{z.ph+=.01;if(per){if(--z.cd<=0){z.cd=40;hurt(T,300,T.p[1],z.d*6,-6)}}else{T.hp-=16;if(fr%6==0)crumble(T)}}}}
 else if(z.t=='Base'){if(--z.cdw<=0){z.cdw=2340;if(E.filter(o=>o.t=='Soldier'&&o.al).length<30)for(let i=0;i<2;i++){const m=person('Soldier',z.x+(i?70:-70),-60);say(m,'Reporting!')}}}
 else if(z.t=='Cannon'){z.cd--;const t=TM[z.tm]&&TM[z.tm].ph>=3?find({p:[,,{x:z.x,y:-30}]},o=>o.team&&o.team!=z.tm,2300):null;
  if(t){const dx=t.p[2].x-z.x;z.d=sg(dx)||1;z.ca=z.d>0?-.78:Math.PI+.78;
   if(z.cd<=0){z.cd=rr(230,330);const v=Math.min(17,Math.sqrt(Math.max(200,Math.abs(dx))*.1)*rr(.95,1.06)),bx=z.x+z.d*40,by=-zb(z)-70;B.push({x:bx,y:by,vx:z.d*v*.7071,vy:-v*.7071,l:600,d:55,cb:1,r:1,tm:z.tm});snd(70,.35,'sawtooth',.14,.4);shake=Math.max(shake,4);for(let i=0;i<10;i++)G.push({x:bx,y:by,vx:z.d*rr(1,5),vy:rr(-3,1),l:25,k:'f',r:rr(5,9),c:pk(['#fa0','#999','#ccc'])})}}}
 else if(z.t=='Sentry'||z.t=='Robot'){const sn=z.t=='Sentry',t=find({p:[,,{x:z.x,y:-30}]},foeOf,sn?650:600);z.cd--;
  if(t){const dx=t.p[1].x-z.x,my=sn?-34:-44;z.a=Math.atan2(t.p[1].y-my,dx);z.d=sg(dx)||1;if(!sn&&Math.abs(dx)>200)z.x+=z.d*.7;
   if(!sn&&Math.abs(dx)<40&&zReachZ(z,t)){if(z.cd<=0){hurt(t,16,t.p[1],z.d*3,-2);z.cd=25}}
   else if(z.cd<=0){const a=z.a;B.push({x:z.x,y:my,vx:Math.cos(a)*15,vy:Math.sin(a)*15,l:50,d:sn?14:10,o:z,fz:1});z.cd=sn?16:24}}}}}
function drawV(z){const x=sx(z.x),y=sy(-(z.alt||0)),k=cam.z,t=z.t,c=z.c,ph=z.ph;X.save();X.translate(x,y);X.scale(k*(z.d||1),k);
 const r=(a,b,w,h,col)=>{X.fillStyle=col;X.fillRect(a,b,w,h)},ci=(a,b,rd,col)=>{X.fillStyle=col;X.beginPath();X.arc(a,b,rd,0,7);X.fill()},el=(a,b,rx,ry,col)=>{X.fillStyle=col;X.beginPath();X.ellipse(a,b,rx,ry,0,0,7);X.fill()},pg=(col,...q)=>{X.fillStyle=col;X.beginPath();X.moveTo(q[0],q[1]);for(let i=2;i<q.length;i+=2)X.lineTo(q[i],q[i+1]);X.fill()},hd=(a,b)=>{if(z.in.length)ci(a,b,8,'#f0c6a0')};
 switch(t){
 case'Rocket Ship':{const a=z.rg||0;X.save();X.translate(0,-100);X.rotate(a);X.translate(0,100);if(z.fl>0){const fl=(40+((fr*7)%25)+z.fl*60);pg('#ff8a1a',-13,-8,13,-8,0,-8+fl);pg('#fff2a0',-7,-8,7,-8,0,-8+fl*.6)}pg(c,-22,-60,-46,-6,-22,-18);pg(c,22,-60,46,-6,22,-18);r(-22,-168,44,152,'#e8e8ee');pg(c,-22,-168,22,-168,0,-205);r(-22,-84,44,9,c);r(-12,-16,24,10,'#555');ci(0,-128,12,'#345');ci(0,-128,9,'#8cf');hd(0,-128);X.restore();break}
 case'Saw Car':r(-100,-30,200,24,c);r(-45,-58,90,30,c);hd(0,-44);r(-38,-54,76,22,'#bdf9');ci(-60,-12,15,'#222');ci(60,-12,15,'#222');ci(-60,-12,6,'#999');ci(60,-12,6,'#999');r(-100,-14,200,3,'#222');r(100,-24,16,8,'#666');X.save();X.translate(124,-28);X.rotate(fr*.6);ci(0,0,24,'#cfd5dc');for(let i=0;i<10;i++){X.rotate(.628);pg('#eee',-4,-22,4,-22,0,-33)}ci(0,0,6,'#555');X.restore();ci(-100,-22,4,'#f44');break;
 case'Car':r(-100,-30,200,24,c);r(-45,-58,90,30,c);hd(0,-44);r(-38,-54,76,22,'#bdf9');ci(-60,-12,15,'#222');ci(60,-12,15,'#222');ci(100,-22,5,'#ff8');ci(-60,-12,6,'#999');ci(60,-12,6,'#999');r(-100,-14,200,3,'#222');r(-2,-52,3,22,'#789');ci(-100,-22,4,'#f44');break;
 case'Truck':r(-140,-36,280,26,c);r(-140,-100,180,64,'#ddd');r(50,-76,90,40,c);hd(110,-58);r(95,-70,38,24,'#bdf9');for(const a of[-100,-50,90])ci(a,-12,17,'#222');for(const a of[-100,-50,90])ci(a,-12,7,'#999');r(-135,-96,170,4,'#bbb');r(-135,-60,170,3,'#bbb');ci(138,-22,4,'#ff8');break;
 case'Helicopter':{el(0,-45,70,28,c);r(-130,-52,70,8,c);r(-135,-75,6,35,c);hd(25,-48);const rw=Math.abs(Math.cos(fr*.8))*110;r(-rw,-78,2*rw,4,'#333');r(-3,-78,6,12,'#555');r(-50,-8,100,4,'#333');break}
 case'Boat':pg(c,-130,-30,130,-30,100,0,-100,0);r(-40,-62,70,32,'#eee');r(-30,-56,20,14,'#bdf');r(5,-56,20,14,'#bdf');r(-120,-42,200,3,'#ddd');r(40,-110,4,50,'#aaa');pg('#e44',44,-110,44,-90,80,-100);break;
 case'Submarine':el(0,-45,150,45,c);r(-20,-110,50,45,c);r(15,-125,4,20,'#333');ci(60,-45,10,'#bdf');ci(0,-45,10,'#bdf');r(-160,-52,8,14,'#333');break;
 case'Tank':r(-120,-30,240,30,'#333');for(let i=-100;i<=100;i+=40)ci(i,-15,11,'#666');r(-100,-52,200,24,c);r(-45,-80,90,30,c);r(45,-70,110,10,'#333');r(150,-73,10,16,'#222');ci(0,-82,8,'#555');r(-100,-40,200,4,'#222');break;
 case'Airplane':{el(0,-40,150,22,c);r(-30,-34,70,8,'#ddd');r(-150,-84,14,44,c);r(-165,-48,40,6,'#ddd');r(80,-50,30,12,'#bdf');hd(95,-46);ci(-40,-4,6,'#222');ci(40,-4,6,'#222');const pw=60*Math.abs(Math.cos(fr));r(150,-40-pw/2,4,pw,'#999');break}
 case'Monkey':X.strokeStyle='#8a5a2a';X.lineWidth=4;X.beginPath();X.arc(-14,-18,10,Math.PI*.6,Math.PI*1.9);X.stroke();el(0,-22,12,16,'#8a5a2a');ci(0,-44,11,'#8a5a2a');ci(0,-42,6,'#e9c9a0');ci(-4,-46,1.5,'#000');ci(4,-46,1.5,'#000');r(-8,-8,5,8,'#8a5a2a');r(3,-8,5,8,'#8a5a2a');if(z.wp)r(8,-26,18,4,'#444');break;
 case'Bull':el(0,-45,60,32,'#4a2a1a');el(60,-52,24,18,'#5a3220');X.strokeStyle='#eee';X.lineWidth=5;X.beginPath();X.moveTo(55,-68);X.lineTo(48,-90);X.moveTo(70,-68);X.lineTo(80,-88);X.stroke();r(-45,-20,10,20,'#3a1e12');r(35,-20,10,20,'#3a1e12');ci(68,-55,3,'#f33');ci(80,-48,2,'#111');pg('#3a1e12',48,-66,38,-74,50,-58);r(-62,-52,3,30,'#3a1e12');break;
 case'Whale':el(0,-70,250,70,'#456');el(20,-45,200,35,'#bcd');pg('#456',-230,-70,-290,-130,-270,-70,-290,-20);ci(180,-85,5,'#fff');pg('#345',20,-45,-20,-5,60,-30);X.strokeStyle='#234';X.lineWidth=3;X.beginPath();X.arc(200,-60,40,.2,1.2);X.stroke();break;
 case'Shark':el(0,-25,85,25,'#778');pg('#667',-5,-46,20,-46,-12,-85);pg('#667',-85,-25,-125,-55,-125,5);ci(55,-30,3,'#000');r(40,-18,35,2,'#fff');for(let i=0;i<3;i++)r(30+i*6,-32,2,10,'#556');pg('#667',0,-12,-25,10,15,-8);break;
 case'Kraken':for(let i=-3;i<=3;i++){const x1=i*60+Math.sin(ph+i)*40,x2=i*80+Math.sin(ph*1.3+i)*50;X.lineCap='round';X.strokeStyle='#6a2260';X.lineWidth=26;X.beginPath();X.moveTo(i*45,-140);X.quadraticCurveTo(x1,-70,x2,0);X.stroke();X.lineWidth=14;X.strokeStyle='#8a3a7a';X.stroke();for(let u=.15;u<1;u+=.17){const a=(1-u)*(1-u),b=2*u*(1-u),d=u*u;ci(a*i*45+b*x1+d*x2,-140*a-70*b,4*(1-u*.5),'#e8b6dd')}}
  for(let i=-2;i<=2;i++)pg('#4a1648',i*40-12,-355+Math.abs(i)*20,i*40,-400+Math.abs(i)*30,i*40+12,-355+Math.abs(i)*20);
  el(0,-250,150,130,'#7a2a6a');el(0,-235,120,95,'#8f3a80');for(const[a,b,c]of[[-70,-300,9],[60,-310,7],[20,-330,6],[-30,-215,8],[85,-250,6]])ci(a,b,c,'#5e1c52');
  ci(-52,-262,22,'#fd3');ci(52,-262,22,'#fd3');r(-55,-282,6,40,'#000');r(49,-282,6,40,'#000');pg('#222',-22,-195,22,-195,0,-158);X.strokeStyle='#300';X.lineWidth=4;X.beginPath();X.arc(0,-205,40,.3,2.8);X.stroke();break}
 X.restore();if(z.sb>0){const by=y-(z.h+30)*k;const bf=Math.min(1.3,k);if(bf>=.1){X.font=12*bf+'px system-ui';X.textAlign='center';const bw=X.measureText(z.sy).width+12*bf;X.fillStyle='#fff';X.strokeStyle='#333';X.lineWidth=Math.max(.5,bf);X.beginPath();X.roundRect(x-bw/2,by-16*bf,bw,20*bf,8*bf);X.fill();X.stroke();X.fillStyle='#111';X.fillText(z.sy,x,by-2*bf)}}if(z.hp<z.mh){const bw=40*k,by=y-(z.h+14)*k;X.fillStyle='#400';X.fillRect(x-bw/2,by,bw,3*k);X.fillStyle='#3d3';X.fillRect(x-bw/2,by,bw*Math.max(0,z.hp/z.mh),3*k)}}
function drawTrees(gy){if(!MP.tree)return;const u=cam.z,hs=i=>Math.abs(Math.sin(i*12.9898)*43758.5453)%1;
 for(let i=Math.floor(wx(0)/240)-2;i<=Math.ceil(wx(W)/240)+2;i++){const h=hs(i);if(h<.25||FT[i]>fr)continue;const bx=sx(i*240+h*100),gy=sy(-hgt(i*240+h*100)),t=(110+h*110)*u,tw=10*u;
  if(MP.tree==3){X.fillStyle='#3a7a3a';X.fillRect(bx-tw/2,gy-t*.8,tw,t*.8);X.fillRect(bx-tw*2,gy-t*.5,tw*2,tw*.8);X.fillRect(bx-tw*2,gy-t*.5-tw*2,tw*.8,tw*2.6);X.fillRect(bx+tw/2,gy-t*.6,tw*1.8,tw*.8);X.fillRect(bx+tw*1.5,gy-t*.6-tw*2,tw*.8,tw*2.6)}
  else{X.fillStyle='#5a3a1e';X.fillRect(bx-tw/2,gy-t*.45,tw,t*.45);X.fillStyle=MP.tc;X.beginPath();if(MP.tree==2){X.moveTo(bx-t*.25,gy-t*.3);X.lineTo(bx,gy-t*1.05);X.lineTo(bx+t*.25,gy-t*.3)}else X.arc(bx,gy-t*.65,t*.35,0,7);X.fill()}}}
function drawZ(Z0){if(Z0.v||Z0.an){drawV(Z0);return}const s0=Z0.s||1,z=Object.assign({},Z0,{w:Z0.w/s0,h:Z0.h/s0}),k=cam.z*s0,x=sx(z.x),y=sy(-zb(Z0)),w=z.w*k,h=z.h*k,f=z.d||1,r=(a,b,c,d,col)=>{X.fillStyle=col;X.fillRect(x+a*k,y+b*k,c*k,d*k)},ci=(a,b,rd,col)=>{X.fillStyle=col;X.beginPath();X.arc(x+a*k,y+b*k,rd*k,0,7);X.fill()};
 if(z.t=='House'){r(-z.w/2,-z.h,z.w,z.h,z.c);X.fillStyle='#833';X.beginPath();X.moveTo(x-w/2-6*k,y-h);X.lineTo(x,y-h-28*k);X.lineTo(x+w/2+6*k,y-h);X.fill();r(-7,-26,14,26,'#432');r(-z.w/2+8,-z.h+14,14,14,'#fe8');r(z.w/2-22,-z.h+14,14,14,'#fe8');for(const q of z.pt||[]){r(q.x-3,-q.y-4,6,8,'#6b4a22');r(q.x-2.4,-q.y-3.4,4.8,6.8,'#eee');ci(q.x,-q.y-.6,1.6,'#f0c6a0');r(q.x-1.6,-q.y-2.6,3.2,1,q.h);r(q.x-2,-q.y+1,4,2,q.c)}}
 else if(z.t=='Tower'){r(-z.w/2,-z.h,z.w,z.h,z.c);for(let q=20;q<z.h-10;q+=22)for(let c=-1;c<=1;c+=2)if(((q*7+c*3+(z.x|0))%3+3)%3)r(c*14-5,-z.h+q,10,10,'#fe8');r(-6,-20,12,20,'#322')}
 else if(z.t=='Car'){r(-z.w/2,-18,z.w,14,z.c);r(-z.w*.28,-z.h,z.w*.56,z.h-18,z.c);r(-z.w*.22,-z.h+4,z.w*.44,z.h-26,'#bdf');z.in.forEach((q,i)=>ci(-z.w*.12+i*9,-z.h+12,4,'#f0c6a0'));ci(-z.w*.28,-4,7,'#222');ci(z.w*.28,-4,7,'#222');ci(f*z.w/2,-12,3,'#ff8')}
 else if(z.t=='Robot'){const b=Math.sin(fr*.2)*2;r(-9,-14,6,14,'#667');r(3,-14,6,14,'#667');r(-12,-40+b,24,28,'#99a');r(-8,-54+b,16,14,'#bbc');ci(f*3,-47+b,3,'#f22');r(f>0?8:-26,-34+b,18,5,'#445')}
 else if(z.t=='Beast'){const ph=z.ph||0,bob=Math.sin(ph*2)*1.5;X.fillStyle='#050505';X.strokeStyle='#050505';X.lineCap='round';X.lineWidth=8*k;
 [[-44,0],[-20,1],[20,2],[44,3]].forEach(([ox,i])=>{const a=ph+i*1.57,lx=ox+Math.sin(a)*9,ly=-Math.max(0,Math.cos(a))*7;X.beginPath();X.moveTo(x+ox*k,y-38*k);X.lineTo(x+(ox+Math.sin(a)*4)*k,y-20*k);X.lineTo(x+lx*k,y+ly*k);X.stroke()});
 X.beginPath();X.ellipse(x,y+(-50+bob)*k,58*k,24*k,0,0,7);X.fill();
 for(let i=-2;i<=2;i++){X.beginPath();X.moveTo(x+(i*18-6)*k,y+(-70+bob)*k);X.lineTo(x+i*18*k,y+(-82+bob)*k);X.lineTo(x+(i*18+6)*k,y+(-70+bob)*k);X.fill()}
 X.lineWidth=14*k;X.beginPath();X.moveTo(x+f*40*k,y+(-55+bob)*k);X.lineTo(x+f*66*k,y+(-60+bob)*k);X.stroke();
 X.beginPath();X.ellipse(x+f*74*k,y+(-60+bob)*k,15*k,11*k,0,0,7);X.fill();
 X.beginPath();X.moveTo(x+f*68*k,y+(-68+bob)*k);X.lineTo(x+f*64*k,y+(-82+bob)*k);X.lineTo(x+f*74*k,y+(-69+bob)*k);X.fill();
 X.fillStyle='#f22';X.beginPath();X.arc(x+f*80*k,y+(-63+bob)*k,2.5*k,0,7);X.fill();X.beginPath();X.arc(x+f*72*k,y+(-63+bob)*k,2.5*k,0,7);X.fill()}
 else if(z.t=='Fort'){const w2=z.w/2;r(-w2,-90,z.w,90,'#8d8d97');r(-w2,-90,z.w,6,'#6f6f79');for(let i=0;i<7;i++)r(-w2+i*(z.w-26)/6,-108,26,18,'#8d8d97');r(-w2-14,-z.h,44,z.h,'#7b7b85');r(w2-30,-z.h,44,z.h,'#7b7b85');for(const q of[-w2-14,w2-30])for(let i=0;i<3;i++)r(q+i*16,-z.h-14,12,14,'#7b7b85');r(-20,-50,40,50,'#432');r(-20,-50,40,6,'#654');for(let i=0;i<4;i++)r(-w2+30+i*60,-70,8,26,'#333');r(w2-6,-z.h-46,3,34,'#ccc');r(w2-3,-z.h-46,24,14,z.c)}
 else if(z.t=='Cannon'){X.save();X.translate(x,y-38*k);X.rotate(z.ca||-.78);X.fillStyle='#2a2a2e';X.fillRect(-6*k,-9*k,56*k,18*k);X.fillStyle='#111';X.fillRect(44*k,-11*k,10*k,22*k);X.restore();r(-38,-24,76,14,'#5a3d22');ci(-22,-12,16,'#4a2e18');ci(22,-12,16,'#4a2e18');ci(-22,-12,6,'#999');ci(22,-12,6,'#999');r(-10,-30,20,6,z.c)}
 else if(z.t=='Base'){r(-z.w/2,-z.h,z.w,z.h,'#6a6a70');r(-z.w/2,-z.h-10,z.w,12,'#555');r(-z.w/2+25,-z.h+30,40,10,'#111');r(z.w/2-65,-z.h+30,40,10,'#111');r(-18,-50,36,50,'#333');r(-z.w/2-8,-14,34,14,'#a97');r(z.w/2-26,-14,34,14,'#a97');if(z.t=='Base'){r(-2,-z.h-70,3,60,'#bbb');r(1,-z.h-70,28,16,'#c33')}}
 else{r(-12,-10,24,10,'#555');ci(0,-24,10,'#889');X.save();X.translate(x,y-34*k);X.rotate(z.a);X.fillStyle='#333';X.fillRect(0,-3*k,24*k,6*k);X.restore()}
 if(z.hp<z.mh){r(-14,-z.h-10,28,3,'#400');r(-14,-z.h-10,28*Math.max(0,z.hp/z.mh),3,'#3d3')}}
/* simulation */
function step(){fr++;teamStep();planeStep();radioStep();const g=st.g;for(const n of NK)n.t++;NK=NK.filter(n=>n.t<300);
 if(dis){if(--dis.l<=0)dis=null;else{if(dis.t=='tornado'){if(dis.tx==null||--dis.wt<=0||Math.abs(dis.x-dis.tx)<40){dis.wt=rr(120,420);const ps=E.filter(o=>o.k=='h'&&o.al&&!o.in);dis.tx=R()<.4&&ps.length?pk(ps).p[2].x+rr(-200,200):dis.x+rr(-1800,1800);dis.tx=Math.max(-5500,Math.min(5500,dis.tx));dis.sp=rr(1,4.5)}dis.v+=(sg(dis.tx-dis.x)*dis.sp-dis.v)*.03;dis.x+=dis.v;if(Math.abs(dis.x)>5500){dis.x=sg(dis.x)*5500;dis.v=-dis.v*.5;dis.tx=null}if(fr%90==0)snd(70,1,'sawtooth',.08,.8)}
  for(const e of E)if(!e.in)for(const p of e.p){if(dis.t=='tornado'){const dx=dis.x-p.x;if(Math.abs(dx)<320&&p.y>-1200){p.x+=dx*.02+sg(dx)*.4;p.y-=1+(p.r<8?.4:0)}}else if(p.y>SP0)p.x+=dis.w}}}
 if(MP.w){for(const e of E)if(e.k=='h'&&e.t=='Robot'&&e.al&&e.p[2].y>WL-40){dmg(e,.6);if(fr%4==0)G.push({x:e.p[2].x,y:e.p[2].y,vx:rr(-2,2),vy:-2,l:15,k:'f',r:3,c:'#4cf'})}for(const z of Z)if(z.t=='Robot')z.hp-=.5}if(wthr=='storm'&&fr%240==0&&R()<.8){const c=[...E.filter(e=>e.k=='h'&&e.al&&!e.in),...Z.filter(z=>z.an||z.v)],t=c.length&&R()<.35?pk(c):null,lx=t?(t.p?t.p[2].x:t.x):cam.x+rr(-W/2,W/2)/cam.z,ly=t?(t.p?t.p[2].y:-(t.alt||0)-t.h/2):-5;let px=lx+rr(-40,40),py=-1500;
  for(let i=1;i<=6;i++){const nx=i==6?lx:lx+rr(-50,50),ny=-1500+(ly+1500)*i/6;BM.push({a:px,b:py,c:nx,d:ny,l:10});px=nx;py=ny}ex(lx,ly,90,80);flash=.7;setTimeout(()=>snd(50,1.2,'sawtooth',.2,.3),350)}
 for(const e of[...E]){if(e.rm)continue;
  if(e.k=='h'){if(e.in){if(--e.it<=0)exitZ(e);else place(e,e.in.x,-(e.in.alt||0)-36*e.sc);continue}if(e.stun>0)e.stun--;if(e.ic>0)e.ic--;if(e.sb>0)e.sb--;if(!st.build)ai(e);if(e.comp){e.s-=.007;if(e.s<.36){burst(e);continue}}}
  else if(e.b){if(e.t=='Sticky'&&!e.sk)for(const o of E)if(o.k=='h'&&!e.sk)for(let i=0;i<o.p.length;i++)if(hy(o.p[i].x-e.p[0].x,o.p[i].y-e.p[0].y)<12){e.sk={o,i};break}
   if(e.sk){const q=e.sk.o.p[e.sk.i];for(const p of e.p){p.x=q.x;p.y=q.y;p.px=q.x;p.py=q.y}}
   if(e.arm&&!st.build&&--e.fuse<=0){boom(e);continue}}
  else if(e.k=='i'&&GUN[e.t]){if(e.cdn>0)e.cdn--;if((e.auto||e.once)&&!(e.cdn>0)&&!st.build){const a=Math.atan2(e.p[1].y-e.p[0].y,e.p[1].x-e.p[0].x);fire(e,e.t,e.p[0].x+Math.cos(a)*30,e.p[0].y+Math.sin(a)*30,a);e.cdn=GUN[e.t].c;e.once=0}}
  else if(e.k=='i'&&MEL[e.t]){const t=e.p[1],sp=hy(t.x-t.px,t.y-t.py);if(e.cd>0)e.cd--;else for(const o of E)if(o.k=='h'&&o.al&&!st.build)for(const p of o.p)if(hy(p.x-t.x,p.y-t.y)<p.r*HB(o)+8&&(!T3.on||Math.abs((o.ez||0)-(e.ez||0))<T3.zt(o,e))){if(e.t=='Staff')compress(o);else if(sp>4){hurt(o,MEL[e.t].d*Math.min(2,sp/6),p,t.x-t.px,t.y-t.py);e.cd=25}break}}}
 for(const e of E)if(e.para){const h=e.p[2];if(e.al&&h.y<-hgt(h.x)-60){for(const q of e.p){if(q.y-q.py>1.1)q.py=q.y-1.1;q.x+=e.pd*.15;q.px+=e.pd*.15}}else e.para=0}
 for(const e of E){if(e.in||e.bur)continue;for(const p of e.p){const dg=p.y<SP0?spDrag(p):.997,vx=(p.x-p.px)*dg,vy=(p.y-p.py)*dg;p.px=p.x;p.py=p.y;const sw=MP.w&&p.y>WL;p.x+=vx*(sw?.95:1);p.y+=sw?vy*.92-g*.45:vy+g*(e.wt||1)}if(e.k=='h'&&e.al)bal(e)}
 if(gd2){if(T3.on&&gd2.e){gd2.e.ez=Math.max(-1e5,Math.min(1e5,(gd2.e.ez||0)+(T3.uz-(gd2.e.ez||0))*.35));gd2.e.evz=0}const p=gd2.p,ox=p.x,oy=p.y;{const gw=.35/Math.sqrt((gd2.e&&gd2.e.wt)||1);p.x+=(mx-p.x)*gw;p.y+=(my-p.y)*gw}p.px=p.x-(p.x-ox)*.5;p.py=p.y-(p.y-oy)*.5}
 for(const e of E)e.gl=e.k=='h'&&!MP.w?(()=>{const h=e.p[2],tu=tun(h.x);return tu&&h.y>-tu[1]?-tu[0]:-hgt(h.x)})():0;
 for(const z of Z)if((z.v||z.an)&&!z.pc){z.dx=z.x-(z.lx??z.x);z.lx=z.x;if(z.dx)for(const e of E)if(!e.in&&e.p.some(q=>Math.abs(q.x-z.x)<z.w/2&&Math.abs(q.y+q.r+z.alt+z.h)<8))for(const q of e.p){q.x+=z.dx;q.px+=z.dx}}
 const ES=E.length>24?E.slice().sort((a,b)=>a.p[0].x-b.p[0].x):E,ITN=E.length>200?6:E.length>100?8:E.length>50?10:12;
 for(let it=0;it<ITN;it++){
  /* soft distance constraints (Melon-like springy limbs) */
  for(const e of E){if(e.bur)continue;if(e.jm&&e.jy&&window.JMFIX)window.JMFIX(e);if(e.jt>0)e.jt--;if(!(e.jy&&e.jr))for(const[a0,b0,l]of e.c){const a=e.p[a0],b=e.p[b0],dx=b.x-a.x,dy=b.y-a.y,d=hy(dx,dy)||.001,rest=l*e.s,stiff=e.jy?(e.jks||.05):e.jt>0?.06:.42,f=(d-rest)/d*stiff*.5;a.x+=dx*f;a.y+=dy*f;b.x-=dx*f;b.y-=dy*f}
   if(e.jy&&e.jr){const P=e.p,n=P.length,R=e.jr;if(n===R.length&&n>1){let cx=0,cy=0;for(const q of P){cx+=q.x;cy+=q.y}cx/=n;cy/=n;let a=0,b=0,c=0,d=0;for(let i=0;i<n;i++){const qx=R[i][0],qy=R[i][1],px=P[i].x-cx,py=P[i].y-cy;a+=px*qx;b+=px*qy;c+=py*qx;d+=py*qy}const s=e.s||1,Q=e.jqi;let fa=1,fb=0,fc=0,fd=1,ok=0;if(Q){fa=(a*Q[0]+b*Q[1])/s;fb=(a*Q[1]+b*Q[2])/s;fc=(c*Q[0]+d*Q[1])/s;fd=(c*Q[1]+d*Q[2])/s;const det=fa*fd-fb*fc;if(det>.08){const g=Math.pow(det,-.5);fa*=g;fb*=g;fc*=g;fd*=g;ok=1}}if(ok){const E=(fa+fd)/2,F2=(fa-fd)/2,G=(fc+fb)/2,H=(fc-fb)/2,Q1=Math.hypot(E,H),R1=Math.hypot(F2,G);let s1=Q1+R1,s2=Q1-R1;if(s1>2.6||s2<.35||s2>2.6||s1<.35){const a1=Math.atan2(G,F2),a2=Math.atan2(H,E),b1=(a2-a1)/2,b2=(a2+a1)/2;s1=Math.max(.35,Math.min(2.6,s1));s2=Math.max(.35,Math.min(2.6,s2));const nq=(s1+s2)/2,nr=(s1-s2)/2;fa=nq*Math.cos(a2)+nr*Math.cos(a1);fd=nq*Math.cos(a2)-nr*Math.cos(a1);fb=-nq*Math.sin(a2)+nr*Math.sin(a1);fc=nq*Math.sin(a2)+nr*Math.sin(a1)}}
const an=Math.atan2(ok?fc-fb:c-b,ok?fa+fd:a+d),co=Math.cos(an),si=Math.sin(an);if(ok){const kr=e.jk||.006;fa+=(co-fa)*kr;fb+=(-si-fb)*kr;fc+=(si-fc)*kr;fd+=(co-fd)*kr}else{fa=co;fb=-si;fc=si;fd=co}for(let i=0;i<n;i++){const qx=R[i][0],qy=R[i][1];P[i].x=cx+s*(fa*qx+fb*qy);P[i].y=cy+s*(fc*qx+fd*qy)}if(it==ITN-1){let vx=0,vy=0;for(const q of P){vx+=q.x-q.px;vy+=q.y-q.py}vx/=n;vy/=n;for(const q of P){const rx=q.x-q.px-vx,ry=q.y-q.py-vy;q.px=q.x-vx-rx*.9;q.py=q.y-vy-ry*.9}}}}
   for(const p of e.p){let g0=MP.w?1e9:-hgt(p.x),tin=0;if(!MP.w&&TUF){const tu=tun(p.x);if(tu){const gap=tu[1]-tu[0],need=p.r*2,ce=-tu[1],fl=-tu[0];/* anywhere in the cavity (and slightly outside), treat as in-tunnel */if(need<gap+8&&p.y>ce-need&&p.y<fl+p.r+6){tin=1;g0=fl;if(p.y-p.r<ce){p.y=ce+p.r;if(p.y<p.py)p.py=p.y}}}}if(p.y+p.r>g0){if(!tin&&TUF&&!MP.w&&twall(p))continue;const vy=p.y-p.py,vx=p.x-p.px;p.y=g0-p.r;if(it==0){p.py=p.y+(e.bnc!=null?vy*e.bnc:(e.bn?vy*.65:0));if(!tin)p.px+=Math.max(-1.2,Math.min(1.2,(hgt(p.x+3)-hgt(p.x-3))/6))*g*.6;if(e.k=='h'&&!e.jy&&vy>10&&!(e.ic>0)&&!e.in&&!((e.zm||1)>1)&&e.t!='Stickman'){e.ic=20;hurt(e,(vy-9)*3,p,0,0)}}const vxG=p.x-p.px;const fc=e.frc!=null?e.frc:typeof e.fri=='number'?e.fri:null;p.px=fc!=null?(Math.abs(vxG)<.3*Math.max(0,fc)?p.x:p.x-vxG*(1-fc*.9)):e.bn?p.x-vxG*.995:Math.abs(vxG)<.3?p.x:p.x-vxG*.55}}}
  for(const e of E)if(!e.in&&!e.bur)for(const p of e.p)solid(e,p);boxCol();moonCol();
  /* inter-body collisions every other iter — stronger separation + restitution */
  if(it%2==0||E.length<=24)for(let i=0;i<ES.length;i++){const A=ES[i];for(let j=i+1;j<ES.length;j++){const Q=ES[j];if(ES!==E&&Q.p[0].x-A.p[0].x>340)break;if(Math.abs(A.p[0].x-Q.p[0].x)>280||(T3.on&&Math.abs((A.ez||0)-(Q.ez||0))>T3.zt(A,Q))||A.sk||Q.sk||A.in||Q.in||(!RCOL&&A.k=='h'&&Q.k=='h')||(A.bx&&(Q.bx||Q.cc||Q.t=='Plank'))||(Q.bx&&(A.bx||A.cc||A.t=='Plank'))||(A.k=='h'&&Q.t=='Chair')||(Q.k=='h'&&A.t=='Chair'))continue;
   const invA=(A.jy?2:1)/((A.wt||1)*(A.sc||1)),invB=(Q.jy?2:1)/((Q.wt||1)*(Q.sc||1)),invS=invA+invB||1;
   for(const a of A.p)for(const b of Q.p){const dx=b.x-a.x,dy=b.y-a.y,m=a.r+b.r;if(Math.abs(dx)>=m||Math.abs(dy)>=m)continue;const d=hy(dx,dy)||.01;if(d>=m)continue;if(A.jy&&!Q.jy)Q.jt=400;else if(Q.jy&&!A.jy)A.jt=400;const nx=dx/d,ny=dy/d,ov=Math.min(m-d,12),corr=ov*.55/invS;if(window.IMPACT)IMPACT(A,a,Q,b,nx,ny);a.x-=nx*corr*invA;a.y-=ny*corr*invA;b.x+=nx*corr*invB;b.y+=ny*corr*invB;
    const vax=a.x-a.px,vay=a.y-a.py,vbx=b.x-b.px,vby=b.y-b.py,rvn=(vax-vbx)*nx+(vay-vby)*ny;if(rvn<0){const rest=-rvn<1.5?0:(A.k=='h'&&Q.k=='h'?.32:.42),j=-(1+rest)*rvn/invS;a.px-=nx*j*invA;a.py-=ny*j*invA;b.px+=nx*j*invB;b.py+=ny*j*invB;/* light tangential friction */
     const vtx=(vax-vbx)-rvn*nx,vty=(vay-vby)-rvn*ny,jt=Math.min(.35,Math.hypot(vtx,vty)*.25);if(jt>1e-4){const tx=vtx/Math.hypot(vtx,vty)||0,ty=vty/Math.hypot(vtx,vty)||0;a.px+=tx*jt*invA;a.py+=ty*jt*invA;b.px-=tx*jt*invB;b.py-=ty*jt*invB}}}}}}
 for(const b of B){b.x+=b.vx;b.y+=b.vy;if(b.fl)G.push({x:b.x,y:b.y,vx:rr(-1,1),vy:-1,l:15,k:'f',r:6,c:pk(['#f80','#fc2','#f40'])});if(b.r){b.vy+=.03;if(fr%2)G.push({x:b.x,y:b.y,vx:0,vy:0,l:14,k:'f',r:4,c:'#fa4'})}else b.vy+=.01;if(b.cb)b.vy+=.07;b.l--;let h=b.y>-hgt(b.x);
  if(!h)for(const e of E){if(e===b.o||e.in||(b.o&&b.o.t=='Mafia'&&e.t=='Mafia')||(b.fz&&e.k=='h'&&!foeOf(e))||(b.tm&&e.team==b.tm))continue;for(const p of e.p)if(Math.abs(p.x-b.x)<p.r*HB(e)+5&&Math.abs(p.y-b.y)<p.r*HB(e)+5&&(!T3.on||Math.abs((e.ez||0)-T3.bz(b))<T3.zt(e,e)+10)){if(e.vest&&(p===e.p[1]||p===e.p[2])){for(let i=0;i<5;i++)G.push({x:b.x,y:b.y,vx:rr(-3,3),vy:rr(-3,1),l:12,k:'f',r:2.5,c:'#ffd'});p.x+=b.vx*.1}else{hurt(e,b.d,p,b.vx*.15,b.vy*.15);if(b.fl&&!e.imm)e.burn=240}p.x+=b.vx*.4;p.y+=b.vy*.4;h=1;break}if(h)break}
  if(!h&&!b.fz)for(const z of Z)if((!b.o||z.t=='Beast'||z.an)&&!(b.tm&&z.tm==b.tm)&&Math.abs(b.x-z.x)<z.w/2&&b.y>-z.h-zb(z)&&b.y<-zb(z)){z.hp-=z.t=='Beast'?(b.r?140:b.d*2):z.an?b.d:b.d*.5;if(z.t=='Beast')G.push({x:b.x,y:b.y,vx:rr(-2,2),vy:rr(-2,2),l:10,k:'f',r:3,c:'#ffd'});h=1;break}
  if(!h&&!b.fz){const bt=b.tm||(b.o&&b.o.team)||0;for(const q of PN)if(q.hp>0&&bt!==q.tm&&Math.abs(b.x-q.x)<46&&Math.abs(b.y-q.y)<28){q.hp-=b.r?60:b.d;if(!q.fire&&q.hp>0&&R()<.3){q.fire=1;bail(q)}h=1;snd(500,.05,'square',.04,.5);for(let i=0;i<3;i++)G.push({x:b.x,y:b.y,vx:rr(-2,2),vy:rr(-2,1),l:10,k:'f',r:3,c:'#ffd'});break}}
  if(h||b.l<=0){b.dead=1;if(b.r){T3.exz0=T3.on?T3.bz(b):null;ex(b.x,b.y,b.cb?150:120,b.cb?90:70)}}}
 B=B.filter(b=>!b.dead);stepZ();for(const b of BM)b.l--;BM=BM.filter(b=>b.l>0);
 if(pour){for(let i=0;i<2;i++)L.push({x:mx+rr(-6,6),y:my,vx:rr(-1,1),vy:rr(0,2),t:S[5][2][sel[1]],l:700});if(L.length>3500)L.splice(0,L.length-3500)}
 const LH=L.length?E.filter(e=>e.k=='h').map(e=>{let a=1e9,b=-1e9,m=0;for(const p of e.p){if(p.x<a)a=p.x;if(p.x>b)b=p.x;if(p.r>m)m=p.r}return{e,a:a-m-4,b:b+m+4}}):[];
 for(const q of L){q.vy+=g*.8;q.x+=q.vx;q.y+=q.vy;{const g0=pgy(q);if(q.y>g0){q.y=g0;q.vy=0;q.vx=q.vx*.6+rr(-.4,.4)}}
  if((q.l+fr)%2==0)for(const h of LH){if(q.x<h.a||q.x>h.b)continue;const e=h.e;for(const p of e.p)if(Math.abs(p.x-q.x)<p.r+4&&Math.abs(p.y-q.y)<p.r+5){if(q.t=='Lava'){dmg(e,1);if(!e.imm)e.burn=240}else if(q.t=='Acid'){dmg(e,.8);if(R()<.1)blood(p.x,p.y,1)}else if(q.t!='Slime'&&q.t!='Alien Goop')e.burn=0;break}}}
 L=L.filter(q=>q.l>0);
 for(const q of G){q.x+=q.vx;q.y+=q.vy;if(q.k=='f'){q.vy-=.12;q.r*=.97}else q.vy+=g*.7;
  if(q.k!='f'&&q.y>pgy(q)){q.y=pgy(q);q.vy*=-.25;q.vx*=.5;if(q.k=='b'){q.vy=0;q.vx=0;q.l-=6}}q.l--}
 G=G.filter(q=>q.l>0);if(G.length>1800)G.splice(0,G.length-1800)}
/* drawing */
function ln(a,b,w,c){X.strokeStyle=c;X.lineWidth=w*cam.z;X.lineCap='round';X.beginPath();X.moveTo(sx(a.x),sy(a.y));X.lineTo(sx(b.x),sy(b.y));X.stroke()}
function dot(a,r,c){X.fillStyle=c;X.beginPath();X.arc(sx(a.x),sy(a.y),r*cam.z,0,7);X.fill()}
function dw(t,x,y,a,fl,sc,fz){X.save();X.translate(sx(x),sy(y));X.rotate(a);X.scale(cam.z*sc,cam.z*sc*fl);
 const r=(x,y,w,h,c)=>{X.fillStyle=c;X.fillRect(x,y,w,h)},c=(x,y,rd,col)=>{X.fillStyle=col;X.beginPath();X.arc(x,y,rd,0,7);X.fill()};
 switch(t){
 case'Pistol':r(0,-3,8,10,'#444');r(0,-4,20,6,'#888');break;
 case'Shotgun':r(-6,-3,12,6,'#6a4a2a');r(6,-3,32,4,'#666');r(6,1,28,2,'#999');break;
 case'Rocket':r(-6,-6,34,12,'#5a6b3a');X.fillStyle='#c33';X.beginPath();X.moveTo(28,-6);X.lineTo(42,0);X.lineTo(28,6);X.fill();r(-10,-3,5,6,'#fa3');break;
 case'Rifle':r(-8,-3,14,7,'#6a4a2a');r(6,-3,34,4,'#333');r(14,1,8,6,'#222');break;
 case'Laser':r(0,-4,26,9,'#dde');r(26,-2,9,5,'#0cf');r(4,-6,10,3,'#0af');break;
 case'Flamethrower':r(-8,-3,14,7,'#a33');r(6,-2,30,5,'#555');r(-4,4,10,10,'#c44');c(38,0,3,'#fa3');break;
 case'Minigun':r(-8,-4,14,9,'#555');r(-4,5,10,8,'#464');r(6,-5,38,3,'#777');r(6,-1,38,3,'#777');r(6,3,38,3,'#777');r(36,-6,4,13,'#333');break;
 case'Knife':r(-6,-2,8,4,'#432');r(2,-2,22,4,'#ccd');break;
 case'Sword':r(-8,-2,10,4,'#432');r(2,-6,3,12,'#da4');r(5,-2,44,4,'#dde');break;
 case'Katana':r(-9,-1.8,12,3.6,'#222');r(2,-5,3,10,'#d4a020');r(5,-1.6,48,2.2,'#e9eef3');r(5,.4,48,.8,'#8a97a4');r(53,-1.2,4,1.2,'#e9eef3');break;
 case'Axe':r(-6,-1.5,48,3,'#6a4a2a');r(32,-10,9,20,'#999');break;
 case'Sickle':r(-6,-1.5,24,3,'#6a4a2a');X.strokeStyle='#ccd';X.lineWidth=3;X.beginPath();X.arc(18,-12,12,Math.PI*.5,Math.PI*1.7);X.stroke();break;
 case'Staff':r(-8,-2,52,4,'#555');c(46,0,7,'#b4f');c(46,0,3,'#fff');break;
 case'Immortal':case'Zombie':case'Heal':case'Bone Breaker':case'Sleep':case'Poison':case'Fire Proof':case'Mega Health':case'Cleanse':r(-8,-3,2,6,'#aaa');r(-6,-1,6,2,'#aaa');r(0,-3,16,6,'#dfe');r(1,-2,12,4,t=='Zombie'?'#6f3':t=='Heal'?'#f48':t=='Bone Breaker'?'#9ad':(SYX[t]||'#fd2'));r(16,-.5,10,1,'#ccc');break;
 case'Grenade':c(6,0,7,'#4a6a2a');r(5,-11,3,5,'#555');break;
 case'Dynamite':r(0,-5,6,16,'#c22');r(7,-5,6,16,'#c22');r(14,-5,6,16,'#c22');r(0,2,20,3,'#eee');r(10,-9,1,5,'#fa3');break;
 case'Sticky':c(6,0,7,'#58a');c(3,3,3,'#9cf');break;
 case'Spike':c(6,0,6,'#777');for(let i=0;i<8;i++){X.save();X.translate(6,0);X.rotate(i*.785);r(5,-1,7,2,'#bbb');X.restore()}break;
 case'C4':r(0,-7,26,14,'#cfc7a3');r(0,-7,26,3,'#a9a283');r(5,-7,3,14,'#333');r(18,-7,3,14,'#333');c(13,1,2.4,fr%50<25?'#f22':'#611');break;
 case'Weed':r(0,-5,14,10,'#2e7d32');r(0,-5,14,3,'#e8e8e8');c(7,1,3,'#7cff6a');break;
 case'Nuke':r(0,-9,40,18,'#cc3');r(0,-3,40,6,'#222');c(20,0,5,'#222');c(20,0,2,'#cc3');break}
 if(fz&&fz%24<8)c(8,-14,3,'#f33');X.restore()}
function drawO(e){const a=e.p[0],b=e.p[1];
 if(e.k=='o'){if(e.t=='Plank'){ln(a,b,9,'#a77b4a');ln(a,b,5,'#c9955a')}else{const x=sx(a.x),y=sy(a.y),r=a.r*cam.z;
  if(e.t=='Crate'){X.fillStyle='#b8864b';X.fillRect(x-r,y-r,2*r,2*r);X.strokeStyle='#6b4a22';X.lineWidth=2*cam.z;X.strokeRect(x-r,y-r,2*r,2*r);X.beginPath();X.moveTo(x-r,y-r);X.lineTo(x+r,y+r);X.moveTo(x+r,y-r);X.lineTo(x-r,y+r);X.stroke()}
  else if(e.t=='Ball'){X.fillStyle='#e33';X.beginPath();X.arc(x,y,r,0,7);X.fill();X.fillStyle='#fff';X.beginPath();X.arc(x-r*.3,y-r*.3,r*.3,0,7);X.fill()}
  else if(e.t=='Radio'){const u=cam.z,on=e.ch>0;
   if(on&&RD.r===e){X.strokeStyle='rgba(255,255,255,.55)';X.lineWidth=1.5*u;for(let i=0;i<3;i++){const q=((fr*.4+i*7)%21);X.globalAlpha=1-q/21;X.beginPath();X.arc(x+12*u,y-26*u,(4+q)*u,Math.PI*1.15,Math.PI*1.85);X.stroke()}X.globalAlpha=1}
   X.strokeStyle='#bbb';X.lineWidth=1.5*u;X.beginPath();X.moveTo(x+14*u,y-13*u);X.lineTo(x+21*u,y-28*u);X.stroke();
   X.fillStyle='#7a4a24';X.fillRect(x-20*u,y-13*u,40*u,26*u);X.strokeStyle='#3a220f';X.lineWidth=2*u;X.strokeRect(x-20*u,y-13*u,40*u,26*u);
   X.fillStyle='#222';X.beginPath();X.arc(x-8*u,y+1*u,9*u,0,7);X.fill();X.strokeStyle='#777';X.lineWidth=u;for(let i=-1;i<=1;i++){X.beginPath();X.moveTo(x-14*u,y+1*u+i*4*u);X.lineTo(x-2*u,y+1*u+i*4*u);X.stroke()}
   X.fillStyle=on?'#6f6':'#533';X.fillRect(x+4*u,y-9*u,14*u,7*u);X.fillStyle=on?'#131':'#c99';X.font='bold '+Math.max(6,6*u)+'px system-ui';X.textAlign='center';X.fillText(on?'CH'+e.ch:'OFF',x+11*u,y-3.5*u);
   X.fillStyle='#ddd';X.beginPath();X.arc(x+11*u,y+6*u,4*u,0,7);X.fill();X.strokeStyle='#555';X.beginPath();X.moveTo(x+11*u,y+6*u);X.lineTo(x+13*u,y+3.5*u);X.stroke()}
  else{X.fillStyle='#9a5a2a';X.fillRect(x-r,y-r*1.3,2*r,2.6*r);X.fillStyle='#444';X.fillRect(x-r,y-r*.6,2*r,r*.25);X.fillRect(x-r,y+r*.4,2*r,r*.25)}}}
 else{dw(e.t,a.x,a.y,Math.atan2(b.y-a.y,b.x-a.x),1,1,e.arm?e.fuse:0);if(e.auto||e.loop)dot(a,3,'#3f3')}}
const ANS={Monkey:['#8a5a2a','#8a5a2a','#6e4520'],Bull:['#5a3220','#4a2a1a','#3a1e12'],Whale:['#567','#456','#345'],Shark:['#889','#778','#667'],Kraken:['#8f3a80','#7a2a6a','#5e1c52']};
function drawAnimal(e,s){const p=e.p,z=cam.z,f=e.f,t=e.t,al=e.al,k=(a,b)=>!e.cu[a+'-'+b],S=q=>[sx(q.x),sy(q.y)],o=(q,x,y)=>({x:q.x+x*s,y:q.y+y*s}),hd=p[0],hp=p[2],mid={x:(p[1].x+hp.x)/2,y:(p[1].y+hp.y)/2},
 tp=(a,b,w1,w2,c)=>{const[x1,y1]=S(a),[x2,y2]=S(b),d=hy(x2-x1,y2-y1)||1,nx=-(y2-y1)/d,ny=(x2-x1)/d,r1=w1*s*z/2,r2=w2*s*z/2;X.fillStyle=c;X.beginPath();X.moveTo(x1+nx*r1,y1+ny*r1);X.lineTo(x2+nx*r2,y2+ny*r2);X.lineTo(x2-nx*r2,y2-ny*r2);X.lineTo(x1-nx*r1,y1-ny*r1);X.fill();for(const[x,y,r]of[[x1,y1,r1],[x2,y2,r2]]){X.beginPath();X.arc(x,y,r,0,7);X.fill()}},
 el=(q,rx,ry,rot,c)=>{const[x,y]=S(q);X.fillStyle=c;X.beginPath();X.ellipse(x,y,rx*s*z,ry*s*z,rot,0,7);X.fill()},
 pg=(c,...q)=>{X.fillStyle=c;X.beginPath();q.forEach((v,i)=>{const[x,y]=S(v);i?X.lineTo(x,y):X.moveTo(x,y)});X.fill()},
 eye=(q,r,c,sl)=>{const[x,y]=S(q),R=r*s*z;if(!al){X.strokeStyle='#111';X.lineWidth=1.3*z;X.beginPath();X.moveTo(x-R*.7,y-R*.7);X.lineTo(x+R*.7,y+R*.7);X.moveTo(x+R*.7,y-R*.7);X.lineTo(x-R*.7,y+R*.7);X.stroke()}else if(e.eg){X.fillStyle='#600';X.beginPath();X.arc(x,y,R,0,7);X.fill()}else{X.fillStyle=c;X.beginPath();X.arc(x,y,R,0,7);X.fill();X.fillStyle='#111';X.beginPath();if(sl)X.ellipse(x+f*z,y,R*.28,R*.9,0,0,7);else X.arc(x+f*R*.25,y,R*.5,0,7);X.fill()}},
 leg=(a,b,w1,w2,c)=>{if(k(2,a))tp(hp,p[a],w1,w1*.85,c);if(k(a,b))tp(p[a],p[b],w1*.85,w2,c)},
 arm=(a,b,w1,w2,c)=>{if(k(1,a))tp(p[1],p[a],w1,w1*.85,c);if(k(a,b))tp(p[a],p[b],w1*.85,w2,c)},
 sk=(a,b,n,c,r)=>{for(let i=1;i<=n;i++){const u=i/(n+1),q={x:a.x+(b.x-a.x)*u,y:a.y+(b.y-a.y)*u};const[x,y]=S(q);X.fillStyle=c;X.beginPath();X.arc(x,y,r*s*z*(1.1-u*.6),0,7);X.fill()}},
 tor=(rx,ry,c)=>el(mid,rx,ry,Math.atan2(hp.y-p[1].y,hp.x-p[1].x)-Math.PI/2,c),
 ok1=k(1,2),W=Math.sin(fr*.08+e.id)*(al?1:.2);
 if(e.imm){X.fillStyle='rgba(255,215,0,.25)';X.beginPath();X.arc(sx(p[1].x),sy(p[1].y+10*s),44*s*z,0,7);X.fill()}
 if(t=='Bull'){const C='#4a2a1a',D='#2a140c';
  tp(hp,o(hp,-f*14,12),3,1.6,D);el(o(hp,-f*15,14),2.5,4,0,'#6a3a22');
  for(const[a,b]of[[7,8],[9,10]]){leg(a,b,10,8,'#3a1e12');if(k(a,b))el(o(p[b],f*1.5,2),6,3.5,0,'#0c0805')}
  if(ok1){tor(15,20,C);el(o(mid,f*4,2),9,15,0,'#6a4630');el(o(p[1],-f*3,-3),13,9,0,C)}
  for(const[a,b]of[[3,4],[5,6]]){arm(a,b,9,7,C);if(k(a,b))el(p[b],5,5,0,D)}
  if(k(0,1)){const H=(x,y)=>o(hd,x,y);X.strokeStyle='#f1ead8';X.lineCap='round';X.lineWidth=3.4*s*z;X.beginPath();for(const d of[-1,1]){const[x1,y1]=S(H(d*8,-5)),[x2,y2]=S(H(d*18,-8)),[x3,y3]=S(H(d*14,-21));X.moveTo(x1,y1);X.quadraticCurveTo(x2,y2,x3,y3)}X.stroke();
   for(const d of[-1,1])el(H(d*12,-1),5,3,d*.3,'#3a1e12');el(hd,11,11,0,'#5a3220');el(H(0,-8),5,3,0,'#7a4a30');
   el(H(f*2,6),8,6.5,0,'#c99a8a');for(const d of[-1,1]){el(H(f*2+d*3,6),1.4,2,0,'#3a1a1a');eye(H(d*5+f*2,-3),2.4,'#fff')}
   X.strokeStyle='#d4a62a';X.lineWidth=1.6*s*z;X.beginPath();const[nx,ny]=S(H(f*2,10));X.arc(nx,ny,2.6*s*z,0,Math.PI);X.stroke()}}
 else if(t=='Shark'){const G='#7a8794',F='#5e6a76';
  if(ok1)pg(F,o(p[1],-f*3,-4),o(p[1],-f*5,-30),o(p[1],-f*16,6));
  for(const[a,b]of[[7,8],[9,10]]){leg(a,b,8,5,G);if(k(a,b)){const q=p[b];pg(F,q,o(q,-f*12,-16),o(q,-f*7,-2),o(q,-f*12,14))}}
  if(ok1){tor(13,20,G);el(o(mid,f*4,1),7,16,0,'#eef3f6');for(let i=0;i<3;i++){const g=o(p[1],-8,3+i*3);ln(g,o(g,3,2),1,'#4a5560');ln(o(p[1],8,3+i*3),o(p[1],5,5+i*3),1,'#4a5560')}}
  for(const[a,b]of[[3,4],[5,6]])if(k(1,a)){tp(p[1],p[a],9,6,F);if(k(a,b)){tp(p[a],p[b],6,1.5,F);pg(F,p[a],o(p[b],-f*7,4),o(p[a],0,8))}}
  if(k(0,1)){const H=(x,y)=>o(hd,x,y);pg(F,H(-4,-8),H(4,-8),H(-f*4,-27));el(hd,12,10,0,G);el(H(f,5),11,5,0,'#eef3f6');
   X.strokeStyle='#311';X.lineWidth=1.6*s*z;X.beginPath();let[mx0,my0]=S(H(-10+f,4));X.moveTo(mx0,my0);let[mx1,my1]=S(H(10+f,4));X.lineTo(mx1,my1);X.stroke();
   if(al)for(let i=0;i<7;i++){const x=-9+i*3+f;pg('#fff',H(x,4),H(x+2.4,4),H(x+1.2,7.5))}
   for(const d of[-1,1]){eye(H(d*6+f*2,-3),1.6,'#111');ln(H(d*12,-1),H(d*10,2),1,'#4a5560');ln(H(d*12,2),H(d*10,5),1,'#4a5560')}}}
 else if(t=='Whale'){const B='#4a6178',D='#34495e',L='#d3e3ec';
  for(const[a,b]of[[7,8],[9,10]]){leg(a,b,14,10,D);if(k(a,b)){const q=p[b];el(o(q,-f*4,1),13,4,f*.25,'#2c3e50');el(o(q,f*6,2),5,3.5,0,'#2c3e50')}}
  if(ok1){tor(19,23,B);el(o(mid,f*5,1),11,19,0,L);for(let i=0;i<4;i++)ln(o(mid,f*5-7,-12+i*7),o(mid,f*5+7,-12+i*7),1.2,'#a9bfcc')}
  for(const[a,b]of[[3,4],[5,6]]){arm(a,b,13,8,D);if(k(a,b))el(o(p[b],0,3),6,9,0,'#2c3e50')}
  if(k(0,1)){const H=(x,y)=>o(hd,x,y);el(hd,16,13,0,B);el(H(f*2,6),14,6.5,0,L);
   X.strokeStyle='#27394a';X.lineWidth=1.8*s*z;X.beginPath();const[cx,cy]=S(H(f*2,2));X.arc(cx,cy,9*s*z,.25,Math.PI-.25);X.stroke();
   for(const d of[-1,1])eye(H(d*10+f*2,-1),1.8,'#fff');for(const d of[-1,1])el(H(d*2,-13),1.6,.8,0,'#1e2c38');
   for(const[x,y]of[[-9,-8],[8,-9],[11,3]])el(H(x,y),1.4,1.4,0,'#9fb4c2')}}
 else if(t=='Kraken'){const B='#7a2a6a',T='#6a2260',L='#a04a90',P='#e8b6dd';
  for(let i=0;i<4;i++){let q=hp,c=0;const d=(i-1.5)*8;for(let j=1;j<=5;j++){const n={x:hp.x+(d*(1+j*.35)+Math.sin(fr*.07+i*1.7+j*.9)*j*4*W)*s,y:hp.y+(5+j*9)*s};tp(q,n,10-j*1.6,10-(j+1)*1.6,T);q=n}sk(hp,q,3,P,1.4)}
  for(const[a,b]of[[7,8],[9,10]]){leg(a,b,11,3,T);if(k(a,b)){sk(p[a],p[b],3,P,1.7);const q=p[b];tp(q,o(q,f*5+W*2,4),3,1.2,T);tp(o(q,f*5+W*2,4),o(q,f*3,8),1.2,.5,T)}}
  if(ok1){tor(15,20,B);el(o(mid,f*3,2),9,15,0,L);sk(p[1],hp,3,P,1.5)}
  for(const[a,b]of[[3,4],[5,6]]){arm(a,b,11,3,T);if(k(a,b)){sk(p[1],p[a],2,P,1.8);sk(p[a],p[b],3,P,1.6);tp(p[b],o(p[b],f*4,-3+W*2),3,1,T)}}
  if(k(0,1)){const H=(x,y)=>o(hd,x,y),u={x:hd.x-p[1].x,y:hd.y-p[1].y},ul=hy(u.x,u.y)||1,mc={x:hd.x+u.x/ul*12*s,y:hd.y+u.y/ul*12*s};
   el(mc,17,26,Math.atan2(u.y,u.x)+Math.PI/2,B);el(o(mc,f*2,3),11,19,Math.atan2(u.y,u.x)+Math.PI/2,L);
   for(const[x,y,r]of[[-8,-8,2.4],[6,-16,1.8],[0,-24,2.2],[9,-6,1.6],[-5,-18,1.5]])el(o(mc,x,y),r,r,0,'#5e1c52');
   el(hd,14,11,0,B);for(const d of[-1,1]){el(H(d*6+f*2,0),6.5,5.5,0,'#2b0d28');eye(H(d*6+f*2,0),5,'#fd3',1)}
   pg('#2a0f26',H(-4+f,7),H(4+f,7),H(f,13));ln(H(-5+f,7),H(5+f,7),1.2,'#e8b6dd')}}
 else if(t=='Monkey'){const C='#8a5a2a',D='#6e4520',F='#e9c9a0',H=(x,y)=>o(hd,x,y);
  tp(hp,o(hp,-f*14,8),4,2.5,D);tp(o(hp,-f*14,8),o(hp,-f*20,-12),2.5,2,D);
  for(const[a,b]of[[7,8],[9,10]]){leg(a,b,6,4.5,C);if(k(a,b))el(o(p[b],f*1.5,2),4.5,2.5,0,D)}
  if(ok1){tor(8,13,C);el(o(mid,f*2,1),5,9,0,F)}
  for(const[a,b]of[[3,4],[5,6]]){arm(a,b,5,3.8,C);if(k(a,b))el(p[b],3.2,3.2,0,D)}
  if(k(0,1)){for(const d of[-1,1]){el(H(d*10,0),4.5,4.5,0,C);el(H(d*10,0),2.2,2.2,0,F)}el(hd,10,9,0,C);el(H(f*2,2),7,6,0,F);for(const d of[-1,1])eye(H(d*3.5+f*2,-1),1.6,'#111');el(H(f*3,5),2,1.2,0,D)}}
 if(al&&e.hp<e.mh){const w=22*z,x=sx(hd.x),y=sy(hd.y)-(t=='Kraken'?44:t=='Whale'||t=='Shark'?30:24)*s*z;X.fillStyle='#400';X.fillRect(x-w/2,y,w,3*z);X.fillStyle='#3d3';X.fillRect(x-w/2,y,w*Math.max(0,e.hp/e.mh),3*z)}
 if(e.wep&&k(5,6)){const h=p[6],fl=Math.cos(e.aim)<0?-1:1,ml=MEL[e.wep.t];let a=al&&!e.stun?e.aim+(e.sw>0&&ml?(-.9+(14-e.sw)/14*1.8)*fl:0):Math.atan2(p[6].y-p[5].y,p[6].x-p[5].x);dw(e.wep.t,h.x,h.y,a,al&&!e.stun?fl:1,e.sc,0)}}
function drawP(e){if(e.t=='Skinwalker'){drawSW(e);return}let p=e.p,s=e.sc*e.s*(e.t=='Shadow'?.42:1),z=cam.z,sk=ANS[e.t]?ANS[e.t][0]:e.z?'#86b36f':e.t=='Monster'?'#5a9a40':e.t=='Shadow'?'#0d0d12':e.t=='Robot'?'#aab':'#f0c6a0',sh=ANS[e.t]?ANS[e.t][1]:e.team?(e.team==1?'#d22':'#25d'):e.t=='Doctor'?'#f4f4f4':e.t=='Builder'?'#f80':e.t=='Soldier'?'#5a6b3a':e.t=='Kidnapper'?'#2a2226':e.t=='Shadow'?'#08080c':e.t=='Robot'?'#889':e.t=='Monster'?'#3d7030':e.t=='Ukrainian'?'#1f63d1':e.col,pn=ANS[e.t]?ANS[e.t][2]:e.t=='Monster'?'#2d4a24':e.t=='Soldier'?'#3a4a2e':e.t=='Kidnapper'?'#16121a':e.t=='Shadow'?'#08080c':e.t=='Robot'?'#667':e.t=='Ukrainian'?'#ffd500':'#345',k=(a,b)=>!e.cu[a+'-'+b];
 if(e.ov){sk=e.ov.sk||sk;sh=e.ov.sh||sh;pn=e.ov.pn||pn}
 if(e.imm){X.fillStyle='rgba(255,215,0,.25)';X.beginPath();X.arc(sx(p[1].x),sy(p[1].y+10*s),44*s*z,0,7);X.fill()}
 if(e.comp){X.fillStyle='rgba(255,0,0,'+(1-e.s)*.5+')';X.beginPath();X.arc(sx(p[1].x),sy(p[1].y+10*s),30*z,0,7);X.fill()}
 if(e.para&&e.al){const cx=sx(p[0].x),cy=sy(p[0].y)-62*z,c=e.team==1?'#d22':e.team==2?'#25d':'#eee';X.strokeStyle='#ddd';X.lineWidth=z;X.beginPath();for(const d of[-1,1]){X.moveTo(cx+d*34*z,cy);X.lineTo(sx(p[1].x),sy(p[1].y))}X.stroke();X.fillStyle=c;X.beginPath();X.arc(cx,cy,34*z,Math.PI,0);X.fill();X.strokeStyle='#fff8';X.beginPath();X.moveTo(cx,cy-34*z);X.lineTo(cx,cy);X.stroke()}
 if(ANS[e.t]){drawAnimal(e,s);return}
 for(const[a,b]of[[7,8],[9,10]]){if(k(2,a))ln(p[2],p[a],6*s,pn);if(k(a,b)){ln(p[a],p[b],5*s,pn);dot(p[b],3.5*s,'#222')}}
 if(k(1,2))ln(p[1],p[2],12*s,sh);else{dot(p[1],6*s,'#a11');dot(p[2],6*s,'#a11')}
 if(e.t=='Doctor'&&k(1,2)){const c=p[1],m={x:(p[1].x+p[2].x)/2,y:(p[1].y+p[2].y)/2};ln({x:m.x-3*s,y:m.y},{x:m.x+3*s,y:m.y},2*s,'#d22');ln({x:m.x,y:m.y-3*s},{x:m.x,y:m.y+3*s},2*s,'#d22')}
 if(e.vest&&k(1,2)){ln(p[1],p[2],15*s,'#2b3a2b');ln(p[1],p[2],8*s,'#3d4f3d');const m={x:(p[1].x+p[2].x)/2,y:(p[1].y+p[2].y)/2};ln({x:m.x-6*s,y:m.y},{x:m.x+6*s,y:m.y},1.5*s,'#1a241a')}
 if(k(1,2)&&e.t!='Monster')ln({x:p[2].x-5*s,y:p[2].y-2*s},{x:p[2].x+5*s,y:p[2].y-2*s},2.2*s,'#2a1a0e');
 for(const[a,b]of[[3,4],[5,6]]){if(k(1,a))ln(p[1],p[a],5*s,sh);if(k(a,b)){ln(p[a],p[b],4.5*s,sk);dot(p[b],3*s,sk)}}
 if(k(0,1))ln(p[0],p[1],4*s,sk);
 const hd=p[0],hx=sx(hd.x),hyy=sy(hd.y),r=9*s*z;X.fillStyle=sk;X.beginPath();X.arc(hx,hyy,r,0,7);X.fill();
 if(e.t=='Human'||e.t=='Doctor'||e.t=='Ukrainian'){X.fillStyle=e.hair;X.beginPath();X.arc(hx,hyy,r,Math.PI*1.05,Math.PI*1.95);X.fill()}
 if(e.t=='Soldier'||e.t=='Kidnapper'||e.role=='s'){X.fillStyle=e.t=='Kidnapper'?'#111':'#4a5d3a';X.beginPath();X.arc(hx,hyy-r*.1,r*1.1,Math.PI,2*Math.PI);X.fill();X.fillRect(hx-r*1.2,hyy-r*.15,r*2.4,r*.25)}
 if(e.t=='Builder'||e.role=='b'){X.fillStyle='#fd0';X.beginPath();X.arc(hx,hyy-r*.1,r*1.1,Math.PI,2*Math.PI);X.fill();X.fillRect(hx-r*1.3,hyy-r*.15,r*2.6,r*.25)}
 const ox=e.f*2*s*z;
 for(const d of[-1,1]){const ex=hx+d*3.5*s*z+ox,ey=hyy-s*z;
  if(e.eg){X.fillStyle='#600';X.beginPath();X.arc(ex,ey,2.4*s*z,0,7);X.fill()}
  else if(!e.al){X.strokeStyle='#222';X.lineWidth=z;X.beginPath();X.moveTo(ex-2*z,ey-2*z);X.lineTo(ex+2*z,ey+2*z);X.moveTo(ex+2*z,ey-2*z);X.lineTo(ex-2*z,ey+2*z);X.stroke()}
  else{X.fillStyle=e.t=='Still Life'?'#000':e.t=='Kraken'?'#fd3':e.t=='Monster'||e.t=='Robot'?'#f22':e.z?'#ddc':'#fff';X.beginPath();X.arc(ex,ey,2.6*s*z,0,7);X.fill();X.fillStyle='#111';X.beginPath();X.arc(ex+e.f*z,ey,1.2*s*z,0,7);X.fill()}}
 X.strokeStyle=e.t=='Monster'?'#fff':'#722';X.lineWidth=1.5*z;X.beginPath();
 if(e.t=='Monster'){for(let i=-3;i<=3;i++){X.moveTo(hx+i*1.8*s*z+ox,hyy+3*s*z);X.lineTo(hx+(i+.5)*1.8*s*z+ox,hyy+6*s*z)}}else if(e.al&&e.t!='Shadow'&&e.t!='Still Life'){const md=e.t=='Ukrainian'?'a':e.stun>0||e.hp<e.mh*.4?'s':e.foe||e.sw>0||e.n=='grumpy'||e.n=='rude'?'a':e.n=='shy'?'f':'h';
  if(md=='h'){X.moveTo(hx-3.5*s*z+ox,hyy+3*s*z);X.quadraticCurveTo(hx+ox,hyy+7*s*z,hx+3.5*s*z+ox,hyy+3*s*z)}else if(md=='s'){X.arc(hx+ox,hyy+5.5*s*z,2*s*z,0,7)}else if(md=='f'){X.moveTo(hx-3*s*z+ox,hyy+6.5*s*z);X.quadraticCurveTo(hx+ox,hyy+3.5*s*z,hx+3*s*z+ox,hyy+6.5*s*z)}else{X.moveTo(hx-3*s*z+ox,hyy+5*s*z);X.lineTo(hx+3*s*z+ox,hyy+5*s*z)}
  X.stroke();if(md=='a'||md=='s'){X.beginPath();for(const d of[-1,1]){X.moveTo(hx+d*6*s*z+ox,hyy-(md=='a'?6:5)*s*z);X.lineTo(hx+d*1.5*s*z+ox,hyy-(md=='a'?3:7.5)*s*z)}}}
 else{X.moveTo(hx-3*s*z+ox,hyy+4*s*z);X.lineTo(hx+3*s*z+ox,hyy+(e.al?4:5.5)*s*z)}X.stroke();
 if(e.al&&e.rec){X.font='bold '+(11*z)+'px system-ui';X.textAlign='center';X.fillStyle='#d22';X.fillText('⛓ Record x'+e.rec,hx,hyy-r-(e.hp<e.mh?14:6)*z)}
 if(e.al&&e.hp<e.mh){const w=22*z,y=hyy-r-8*z;X.fillStyle='#400';X.fillRect(hx-w/2,y,w,3*z);X.fillStyle='#3d3';X.fillRect(hx-w/2,y,w*Math.max(0,e.hp/e.mh),3*z)}
 if((e.t=='Human'||e.t=='Soldier'||e.t=='Ukrainian')&&!e.z&&e.al){const em={ukrainian:'😡',friendly:'😊',grumpy:'😠',shy:'😳',jokester:'🤪',rude:'😈'}[e.n]||(e.t=='Soldier'?'🪖':''),lb=e.role=='b'?'👷 builder':e.role=='s'?'🪖 soldier':em+' '+e.n;if(z>.12){X.font=10*z+'px system-ui';X.textAlign='center';X.lineWidth=Math.min(3,3*z);X.strokeStyle='#fff';X.strokeText(lb,hx,hyy-r-14*z);X.fillStyle='#222';X.fillText(lb,hx,hyy-r-14*z)}}
 if(e.wep&&k(5,6)){const h=p[6],fl=Math.cos(e.aim)<0?-1:1,ml=MEL[e.wep.t];let a=e.al&&!e.stun?e.aim+(e.sw>0&&ml?(-.9+(14-e.sw)/14*1.8)*fl:0):Math.atan2(p[6].y-p[5].y,p[6].x-p[5].x);dw(e.wep.t,h.x,h.y,a,e.al&&!e.stun?fl:1,e.sc,0)}}

const SWH=['Human','Doctor','Builder','Soldier','Kidnapper','Ukrainian'];
function swBody(e,fm){const ot=e.t;e.t=fm||'Robot';e.ov=fm?(SWH.includes(fm)?{sk:'#d9cdb9'}:0):{sk:'#3a3a42',sh:'#212127',pn:'#15151a'};drawP(e);e.t=ot;e.ov=0}
function swFace(e,fm,g){const z=cam.z,s=e.sc*e.s*(fm=='Shadow'?.42:1),hd=e.p[0],hx=sx(hd.x),hyy=sy(hd.y),f=e.f,A=fm&&AN[fm],bull=fm=='Bull',
 es=(A?(bull?8:5.5):3.6)*s*z,er=(A?(bull?3.8:3.4):3.2)*s*z,ey=hyy-(A?2:1)*s*z,mw=(A?(bull?15:11):10.5)*s*z,my=hyy+(A?6:4.6)*s*z,ox=f*2*s*z,
 el=(x,y,a,b,c)=>{X.fillStyle=c;X.beginPath();X.ellipse(x,y,Math.max(.3,a),Math.max(.3,b),0,0,7);X.fill()};
 if(!fm){X.strokeStyle='#d6cdb4';X.lineWidth=1.7*z;X.lineCap='round';X.beginPath();
  for(const d of[-1,1]){const b=(a,c)=>[hx+d*a*s*z,hyy-c*s*z],P=[b(3,7),b(7,17),b(6,27)];X.moveTo(...P[0]);X.lineTo(...P[1]);X.lineTo(...P[2]);X.moveTo(...P[1]);X.lineTo(...b(14,21));X.moveTo(...P[2]);X.lineTo(...b(11,33));X.moveTo(...P[2]);X.lineTo(...b(1,32))}
  X.stroke();X.lineCap='butt'}
 for(const d of[-1,1]){const x=hx+d*es+ox;
  if(g){el(x,ey,er,er*1.45,'#fff');el(x,ey,.9*s*z,.9*s*z,'#000')}
  else{el(x,ey,er,er*1.45,'#050505');el(x+f*1.3*s*z+rr(-.4,.4)*z,ey-.6*s*z,.8*s*z,.8*s*z,fm?'#eee':'#e33')}}
 const jaw=e.sb>0?Math.abs(Math.sin(fr*.45))*2.6:0,n=fm?11:13,c=(5+jaw)*s*z;
 X.strokeStyle='#1a0505';X.lineWidth=1.5*z;X.beginPath();X.moveTo(hx-mw+ox,my);X.quadraticCurveTo(hx+ox,my+c*2,hx+mw+ox,my);X.stroke();
 X.strokeStyle=fm?'#ece8da':'#d8d2b8';X.lineWidth=.9*z;X.beginPath();
 for(let i=0;i<=n;i++){const u=i/n,x=hx-mw+2*mw*u+ox,y=my+2*u*(1-u)*c*2;X.moveTo(x,y);X.lineTo(x,y+(1.6+jaw*.35)*s*z*(fm?1:1.5))}
 X.stroke();
 if(fm&&!A){const p1=e.p[1],X0=sx(p1.x+(hd.x-p1.x)*.58),Y0=sy(p1.y+(hd.y-p1.y)*.58);X.strokeStyle='#3a1414';X.lineWidth=z;X.beginPath();X.moveTo(X0-5*s*z,Y0);X.lineTo(X0+5*s*z,Y0);for(let i=-2;i<=2;i++){X.moveTo(X0+i*2.2*s*z,Y0-1.8*s*z);X.lineTo(X0+i*2.2*s*z,Y0+1.8*s*z)}X.stroke()}}
function drawSW(e){const p=e.p,z=cam.z,s=e.sc*e.s,al=e.al,fm=al?e.fm:0,tr=al&&e.eat>0,ph=fr*.09+e.id*7,g=al&&((fr+e.id*29)%170<5||(tr&&fr%2==0)),
 fx=sx(p[2].x),fy=sy(Math.max(p[8].y,p[10].y)+4*s),
 kx=al?Math.sin(ph)*.03+(g?(R()-.5)*(tr?.9:.4):0):0,ky=al?(fm?1.07:1.1)+Math.sin(ph*.7)*.015+(g?R()*.2:0):1,kw=al?(fm?.93:.9)-(g?R()*.1:0):1,
 jt=al&&fm&&fr%11<2?rr(-1.3,1.3)*z:0;
 X.save();X.translate(fx+jt,fy);X.transform(kw,0,kx,ky,0,0);X.translate(-fx,-fy);
 if(al&&(g||(fm&&fr%113<8))){X.globalAlpha=.35;X.translate(7*z,0);swBody(e,0);X.translate(-7*z,0);X.globalAlpha=1}
 swBody(e,fm);if(al)swFace(e,fm,g);X.restore()}
function draw(){X.setTransform(1,0,0,1,0,0);if(T3.on)X.clearRect(0,0,W,H);
 if(!T3.on){const gr=X.createLinearGradient(0,0,0,H);gr.addColorStop(0,MP.sky[0]);gr.addColorStop(1,MP.sky[1]);X.fillStyle=gr;X.fillRect(0,0,W,H);spaceBG();X.globalAlpha=1-SPK();X.fillStyle=mapI==3?'#eef':'#fff8c0';X.beginPath();X.arc(W-70,90,26,0,7);X.fill();X.fillStyle=mapI==3?'rgba(255,255,255,.15)':'rgba(255,255,255,.75)';for(let i=0;i<6;i++){const cx=((i*340+fr*.12*(1+i%3))%(W+300))-150,cy=50+(i*47)%150;for(const[a,b,c]of[[0,0,26],[24,-8,20],[-24,-4,18],[44,2,16]]){X.beginPath();X.arc(cx+a,cy+b,c,0,7);X.fill()}}}
 X.globalAlpha=1;if(shake>.5){X.translate(rr(-shake,shake),rr(-shake,shake));shake*=.92}
 const gy=sy(0);if(!MP.w&&!T3.on){
  for(const[f,al,h0,a1,a2,sh]of[[.3,.3,110,50,30,0],[.55,.5,60,35,20,2]]){X.globalAlpha=al;X.fillStyle=MP.top;X.beginPath();X.moveTo(-10,gy+5);for(let q=-10;q<=W+10;q+=12){const u=(q-W/2)/cam.z+cam.x*f;X.lineTo(q,gy-(h0+a1*Math.sin(u/520+sh)+a2*Math.sin(u/190+sh*2))*cam.z*.8)}X.lineTo(W+10,gy+5);X.fill()}X.globalAlpha=1;
  D3b();const pts=[];for(let q=-10;q<=W+10;q+=10)pts.push([q,sy(-hgt(wx(q)))]);
  X.fillStyle=MP.gr;X.beginPath();X.moveTo(-10,H+10);for(const[a,b]of pts)X.lineTo(a,b);X.lineTo(W+10,H+10);X.closePath();X.fill();
  X.strokeStyle=MP.top;X.lineWidth=Math.max(3,8*cam.z);X.lineJoin='round';X.beginPath();pts.forEach(([a,b],i)=>i?X.lineTo(a,b):X.moveTo(a,b));X.stroke();drawTun()}
 if(st.build&&!T3.on){X.strokeStyle='rgba(0,0,0,.15)';X.lineWidth=1;X.beginPath();const t=20*cam.z;for(let x=sx(Math.floor(wx(0)/20)*20);x<W;x+=t){X.moveTo(x,0);X.lineTo(x,H)}for(let y=sy(Math.floor(wy(0)/20)*20);y<H;y+=t){X.moveTo(0,y);X.lineTo(W,y)}X.stroke()}
 if(!T3.on){D3b();drawTrees(gy);for(const b of SB)drawB(b);for(const z of Z)drawZ(z);for(const e of E)if(e.k!='h')drawO(e);for(const e of E)if(e.k=='h'&&!e.in)drawP(e);for(const q of PN)drawPl(q);
 for(const q of G){const x=sx(q.x),y=sy(q.y),r=Math.max(.5,q.r*cam.z);if(x<-40||x>W+40||y<-40||y>H+40)continue;X.globalAlpha=Math.min(1,q.l/40);X.fillStyle=q.c;X.beginPath();
  if(q.k=='e'){X.arc(x,y,r,0,7);X.fill();X.fillStyle='#38a';X.beginPath();X.arc(x,y,r*.5,0,7);X.fill()}else if(q.k=='o'){X.ellipse(x,y,r,r*.7,q.l,0,7);X.fill()}else{X.arc(x,y,r,0,7);X.fill()}}X.globalAlpha=1;
 for(const q of L){{const _x=sx(q.x),_y=sy(q.y);if(_x<-20||_x>W+20||_y<-20||_y>H+20)continue}X.fillStyle=q.t=='Water'?'#3af':q.t=='Lava'?'#f50':q.t=='Slime'?(q.hc?'#e8a317':'#b05cff'):q.t=='Alien Goop'?'#18e8b8':q.t=='Portal Juice'?'#c4f':(LQX[q.t]||'#7f2');X.beginPath();X.arc(sx(q.x),sy(q.y),3.2*cam.z,0,7);X.fill()}
 for(const b of B){if(b.sp){X.fillStyle='#ccc';X.beginPath();X.arc(sx(b.x),sy(b.y),3*cam.z,0,7);X.fill()}else if(b.cb){X.fillStyle='#222';X.beginPath();X.arc(sx(b.x),sy(b.y),6*cam.z,0,7);X.fill()}else ln({x:b.x,y:b.y},{x:b.x-b.vx*.8,y:b.y-b.vy*.8},b.r?5:2,b.r?'#c33':'#fd4')}
 for(const b of BM){ln({x:b.a,y:b.b},{x:b.c,y:b.d},4,'#0cf');ln({x:b.a,y:b.b},{x:b.c,y:b.d},1.5,'#fff')}}
 D3e();X.font=12*Math.min(1.3,Math.max(.8,cam.z))+'px system-ui';X.textAlign='center';
 {const _f0=X.font,bf=Math.min(1.3,cam.z);if(bf>=.1){X.font=12*bf+'px system-ui';for(const e of E)if(e.k=='h'&&e.sb>0&&!e.in&&!T3.on){const x=sx(e.p[0].x),y=sy(e.p[0].y)-46*cam.z,w=X.measureText(e.sy).width+12*bf;X.fillStyle='#fff';X.strokeStyle='#333';X.lineWidth=Math.max(.5,bf);X.beginPath();X.roundRect(x-w/2,y-16*bf,w,20*bf,8*bf);X.fill();X.stroke();X.fillStyle='#111';X.fillText(e.sy,x,y-2*bf)}}X.font=_f0}
 for(const e of E)if(e.t=='Radio'&&!T3.on){if(e.lb>0)rbub(e,'📻 Channel '+e.ch+': '+CHN[e.ch]);else if(e===RD.r&&RD.cap)rbub(e,RD.cap)}
 for(const n of NK){const t=n.t,x=sx(n.x),k=cam.z,a=Math.max(0,1-t/300),sh=Math.min(t*6,700),cr=Math.min(60+t*1.6,260);
  X.strokeStyle='rgba(255,230,160,'+a+')';X.lineWidth=14*k;X.beginPath();X.ellipse(x,sy(0),t*16*k,t*2.4*k,0,0,7);X.stroke();
  X.globalAlpha=a;X.fillStyle='#5a3c28';X.fillRect(x-(30+t*.1)*k,sy(-sh),(60+t*.2)*k,sh*k);
  for(const[dx,dy,c]of[[0,0,'#e94'],[-.8,.4,'#b62'],[.8,.4,'#b62'],[0,-.45,'#fc7']]){X.fillStyle=c;X.beginPath();X.arc(x+dx*cr*k,sy(-sh)+dy*cr*k,cr*.7*k,0,7);X.fill()}X.globalAlpha=1}
 if(MP.w&&!T3.on){const w0=sy(WL),wg=X.createLinearGradient(0,w0,0,H);wg.addColorStop(0,'rgba(40,150,230,.55)');wg.addColorStop(1,'rgba(10,50,120,.8)');X.fillStyle=wg;X.fillRect(-60,w0,W+120,H);X.fillStyle='#d8f4ff';X.fillRect(-60,w0,W+120,3*cam.z)}
 if(dis){if(dis.t=='tornado'){for(let i=0;i<14;i++){X.fillStyle='rgba(70,70,80,'+(.55-i*.03)+')';X.beginPath();X.ellipse(sx(dis.x+Math.sin(fr*.12+i*.6)*i*4-dis.v*i*3),sy(-i*70),(14+i*13)*cam.z,16*cam.z,0,0,7);X.fill()}}
  else if(SPK()<.5){X.strokeStyle=dis.t=='blizzard'?'rgba(255,255,255,.7)':'rgba(200,210,230,.5)';X.lineWidth=2;X.beginPath();for(let i=0;i<(dis.t=='blizzard'?160:60);i++){const a=((i*131+fr*20*(dis.w>0?1:-1))%W+W)%W,b=(i*71)%H;X.moveTo(a,b);X.lineTo(a-dis.w*60,b)}X.stroke();if(dis.t=='blizzard'){X.fillStyle='rgba(235,240,250,.4)';X.fillRect(0,0,W,H)}}
  X.fillStyle='#fff';X.font='bold 16px system-ui';X.textAlign='center';if(dis.t=='tornado'||SPK()<.5)X.fillText({tornado:'🌪 TORNADO!',wind:'💨 STRONG WINDS',blizzard:'🌨 BLIZZARD'}[dis.t],W/2,100)}
 if(SPK()<.5&&(wthr=='rain'||wthr=='storm')){X.fillStyle='rgba(30,40,60,.25)';X.fillRect(0,0,W,H);X.strokeStyle='rgba(180,200,255,.6)';X.lineWidth=1;X.beginPath();for(let i=0;i<150;i++){const a=(i*97+fr*13)%W,b=(i*53+fr*17)%H;X.moveTo(a,b);X.lineTo(a-3,b+12)}X.stroke()}
 if(SPK()<.5&&wthr=='snow'){X.fillStyle='#fff';for(let i=0;i<120;i++){X.beginPath();X.arc((i*89+fr*.5*(i%3))%W,(i*47+fr*(1+i%3))%H,2,0,7);X.fill()}}
 if(SPK()<.5&&wthr=='fog'){X.fillStyle='rgba(220,225,230,.45)';X.fillRect(0,0,W,H)}
 if(flash>.02){X.setTransform(1,0,0,1,0,0);X.fillStyle='rgba(255,255,240,'+Math.min(1,flash)+')';X.fillRect(0,0,W,H);flash*=.94}
 if(st.pause){X.setTransform(1,0,0,1,0,0);X.fillStyle='rgba(0,0,0,.5)';X.font='bold 28px system-ui';X.textAlign='center';X.fillText('⏸ PAUSED',W/2,H/2)}}
/* input */
let gd2=null,pan=null,gest=null,lt={};const ptr=new Map(),K={};
function zoomAt(cx,cy,f){if(T3.on){cam.z=Math.max(cam.y<-3500?.0015:.03,Math.min(4,cam.z*f));return}const bx=wx(cx),by=wy(cy);cam.z=Math.max(cam.y<-3500?.0015:.03,Math.min(4,cam.z*f));cam.x=bx-(cx-W/2)/cam.z;cam.y=by-(cy-H/2)/cam.z}
function grab(x,y){if(T3.on)return T3.grab();let b=null,bd=24/cam.z;for(const e of E)for(const p of e.p){const d=hy(p.x-x,p.y-y);if(d<bd){bd=d;b={e,p}}}return b}
C.addEventListener('contextmenu',e=>e.preventDefault());
C.addEventListener('wheel',e=>{e.preventDefault();zoomAt(e.clientX,e.clientY,e.deltaY<0?1.1:.91)},{passive:false});
C.addEventListener('pointerdown',e=>{C.setPointerCapture(e.pointerId);ptr.set(e.pointerId,{x:e.clientX,y:e.clientY});mx=wx(e.clientX);my=wy(e.clientY);
 if(ptr.size==2){gd2=null;pour=0;pan=null;const[a,b]=[...ptr.values()];gest={d:hy(a.x-b.x,a.y-b.y)||1,x:(a.x+b.x)/2,y:(a.y+b.y)/2,a:Math.atan2(b.y-a.y,b.x-a.x)};return}
 $('mn').style.display='none';const g=e.button==0&&grab(mx,my);if(g){if(g.e.k=='i'&&(GUN[g.e.t]||g.e.b||g.e.c4)){const n=Date.now();if(lt.e===g.e&&n-lt.t<400){if(g.e.c4)c4Remote(e.clientX,e.clientY,g.e);else menu(g.e,e.clientX,e.clientY);lt={};return}lt={e:g.e,t:n}}if(g.e.t=='Radio'||g.e.t=='Evil Radio'){const n=Date.now();if(lt.e===g.e&&n-lt.t<400){radioNext(g.e);lt={};return}lt={e:g.e,t:n}}gd2=g;g.x0=g.p.x;g.y0=g.p.y;return}
 const zg=e.button==0&&Z.find(z=>(z.v||z.an)&&Math.abs(mx-z.x)<z.w/2&&-my>(z.alt||0)&&-my<(z.alt||0)+z.h);if(zg){zg.drag=1;gz={z:zg,ox:mx-zg.x,oa:-my-zg.alt};return}
 if(sel[0]==5&&e.button==0){pour=1;return}
 pan={x:e.clientX,y:e.clientY,t:Date.now(),m:0,b:e.button}});
C.addEventListener('pointermove',e=>{const o=ptr.get(e.pointerId);if(!o)return;o.x=e.clientX;o.y=e.clientY;
 if(gest&&ptr.size==2){const[a,b]=[...ptr.values()],d=hy(a.x-b.x,a.y-b.y)||1,cx=(a.x+b.x)/2,cy=(a.y+b.y)/2;zoomAt(cx,cy,d/gest.d);const ga=Math.atan2(b.y-a.y,b.x-a.x);if(T3.on){let da=ga-(gest.a==null?ga:gest.a);if(da>Math.PI)da-=2*Math.PI;if(da<-Math.PI)da+=2*Math.PI;T3.yaw+=da;T3.pan(cx-gest.x,cy-gest.y,0);T3.sync()}else{cam.x-=(cx-gest.x)/cam.z;cam.y-=(cy-gest.y)/cam.z}gest={d,x:cx,y:cy,a:ga};return}
 mx=wx(e.clientX);my=wy(e.clientY);
 if(gz){gz.z.x=mx-gz.ox;gz.z.alt=Math.max(0,-my-gz.oa);if(T3.on)gz.z.ez=Math.max(-1e5,Math.min(1e5,(gz.z.ez||0)+(T3.uz-(gz.z.ez||0))*.35))}
 if(pan){const dx=e.clientX-pan.x,dy=e.clientY-pan.y;pan.m+=Math.abs(dx)+Math.abs(dy);if(T3.on)T3.pan(dx,dy,pan.b);else{cam.x-=dx/cam.z;cam.y-=dy/cam.z}pan.x=e.clientX;pan.y=e.clientY}});
function up(e,ok){ptr.delete(e.pointerId);if(gz){gz.z.drag=0;gz=null}if(ptr.size<2)gest=null;
 if(gd2){const d=gd2;gd2=null;if(d.e.k=='i'){const n=d.e.t,h=near(d.p.x,d.p.y,50,o=>o.k=='h'&&o.al);if(h&&hy(d.p.x-d.x0,d.p.y-d.y0)>15&&giveItem(h,n))rm(d.e)}}
 if(ok&&pan&&pan.m<8&&pan.b==0&&Date.now()-pan.t<500){T3.gnd=1;const _gx=wx(e.clientX),_gy=wy(e.clientY);T3.gnd=0;spawnTap(sel[0],sel[1],_gx,_gy)}
 pan=null;pour=0}
C.addEventListener('pointerup',e=>up(e,1));C.addEventListener('pointercancel',e=>up(e,0));
onkeydown=e=>{K[e.key]=1;if(e.key==' '){bP.click();e.preventDefault()}};onkeyup=e=>K[e.key]=0;
/* UI */
const bt=(txt,fn)=>{const b=document.createElement('button');b.textContent=txt;b.onclick=fn;$('top').append(b);return b};
const bP=bt('⏸ Pause',()=>{st.pause^=1;bP.classList.toggle('on',st.pause)});
const bS=bt('🐢 Slow-mo',()=>{st.slow^=1;bS.classList.toggle('on',st.slow)});
const bB=bt('🔨 Build',()=>{st.build^=1;bB.classList.toggle('on',st.build)});
bt('🗑 Clear',()=>{E=[];G=[];B=[];L=[];BM=[];Z=[];SB=[];NK=[];RAD=[];MF.heist=null;MF.busy=null;TMon=0;TM={};PN=[];CR=[];ljClear();typeof dsClear=='function'&&dsClear();typeof clearAllExtra=='function'&&clearAllExtra()});
bt('⚔ Teams',()=>{const hs=E.filter(e=>e.k=='h'&&e.al&&e.t=='Human'&&!e.z).sort(()=>R()-.5),ws=[...Object.keys(GUN),...Object.keys(MEL)];hs.forEach((e,i)=>{e.team=i%2+1;e.wep={t:pk(ws),cd:rr(20,60)};e.foe=0;e.pz=0;e.stun=0;say(e,e.team==1?'Red team!':'Blue team!')});startTeams(hs)});

const tsP=document.createElement('div');tsP.style.cssText='position:fixed;z-index:4;left:4px;display:none;flex-direction:column;gap:6px;background:var(--pn);color:var(--fg);padding:8px;border:1px solid var(--bd);border-radius:8px;font:12px system-ui';document.body.append(tsP);
const mkS=(lab,key,min,max,step,fmt)=>{const l=document.createElement('label'),sp=document.createElement('span'),i=document.createElement('input');l.style.cssText='display:flex;align-items:center;gap:8px;justify-content:space-between';i.type='range';i.min=min;i.max=max;i.step=step;i.value=TS[key];const ud=()=>sp.textContent=lab+': '+fmt(TS[key]);i.oninput=()=>{TS[key]=+i.value;ud();if(key=='rate')for(const k in TM)for(const d in TM[k].rdy)TM[k].rdy[d]=Math.min(TM[k].rdy[d],fr+2340/TS.rate)};ud();l.append(sp,i);tsP.append(l)};
mkS('Max forts per team','forts',0,100,1,v=>v);mkS('Max cannons per team','cannons',0,100,1,v=>v);mkS('Build speed','rate',.25,100,.25,v=>v+'x');
const bTS=bt('⚙ Team settings',()=>{const o=tsP.style.display=='none';tsP.style.display=o?'flex':'none';bTS.classList.toggle('on',o);tsP.style.top=($('top').getBoundingClientRect().bottom+4)+'px'});
const WI={clear:'☀ Clear',rain:'🌧 Rain',snow:'❄ Snow',fog:'🌫 Fog',storm:'⛈ Storm'},bW=bt(WI.clear,()=>setW(pk(Object.keys(WI).filter(k=>k!=wthr))));
function setW(w){wthr=w;bW.textContent=WI[w];dis=null;const dt={rain:'tornado',storm:'wind',snow:'blizzard'}[w];if(dt&&R()<PCH.dis/100){dis={t:dt,l:2400,x:cam.x+rr(-600,600),v:R()<.5?-1.2:1.2,w:(R()<.5?-1:1)*(dt=='wind'?.6:.35)};snd(70,1.5,'sawtooth',.1,.7)}}
setInterval(()=>setW(window.autoWx?window.autoWx():(R()<PCH.wx/100?pk(['rain','snow','fog','storm']):'clear')),120000);
const bMap=bt('🗺 '+MP.n,function(){mapI=(mapI+1)%MAPS.length;MP=MAPS[mapI];this.textContent='🗺 '+MP.n});var bMapIc='🗺';
bt('＋',()=>zoomAt(W/2,H/2,1.25));bt('－',()=>zoomAt(W/2,H/2,.8));
const gl=document.createElement('label');gl.textContent='Gravity ';const gs=document.createElement('input');gs.type='range';gs.min=-.2;gs.max=1.2;gs.step=.02;gs.value=.4;gs.oninput=()=>st.g=+gs.value;gl.append(gs);$('top').append(gl);
function menu(e,x,y){const m=$('mn'),bd=e.b,on=bd?e.loop:e.auto;m.innerHTML='';m.style.display='flex';m.style.left=Math.max(4,Math.min(x,innerWidth-150))+'px';m.style.top=Math.max(70,y-80)+'px';
 const b1=document.createElement('button'),b2=document.createElement('button');
 b1.textContent='🔁 Toggle '+(on?'OFF':'ON');b1.onclick=()=>{if(bd){e.loop=on?0:1;if(e.loop)e.arm=1}else e.auto=on?0:1;m.style.display='none'};
 b2.textContent='▶ Activate (once)';b2.onclick=()=>{if(bd)e.arm=1;else e.once=1;m.style.display='none'};m.append(b1,b2)}
function ui(){$('sl').innerHTML='';S.forEach((s,i)=>{const b=document.createElement('button');b.textContent=(i+1)+s[0];b.title=s[1];if(sel[0]==i)b.className='on';b.onclick=()=>{sel=[i,0];ui()};$('sl').append(b)});
 $('cl').innerHTML='';S[sel[0]][2].forEach((n,j)=>{const b=document.createElement('button'),lb=n=='Staff'?'Compress Staff':n;b.textContent=lb;if(sel[1]==j)b.className='on';
  b.onpointerdown=ev=>{sel[1]=j;[...$('cl').children].forEach((c,k)=>c.className=k==j?'on':'');gd={t:lb,s:sel[0],i:j,x:ev.clientX,y:ev.clientY,sx:ev.clientX,sy:ev.clientY,m:0}};$('cl').append(b)})}
addEventListener('pointermove',e=>{if(!gd)return;gd.x=e.clientX;gd.y=e.clientY;gd.m=hy(gd.x-gd.sx,gd.y-gd.sy);const g=$('gh');if(gd.m>14){g.style.display='block';g.textContent=gd.t;g.style.left=gd.x+10+'px';g.style.top=gd.y-30+'px'}});
addEventListener('pointerup',e=>{if(!gd)return;$('gh').style.display='none';if(gd.m>14&&e.clientY<$('bot').getBoundingClientRect().top&&e.clientY>$('top').getBoundingClientRect().bottom){T3.gnd=1;const _gx=wx(e.clientX),_gy=wy(e.clientY);T3.gnd=0;spawnTap(gd.s,gd.i,_gx,_gy)}gd=null});
addEventListener('pointerdown',()=>{if(!AC){try{AC=new(window.AudioContext||window.webkitAudioContext)()}catch(e){}}if(AC&&AC.state=='suspended')AC.resume()});
ui();
['Human','Human','Human'].forEach((t,i)=>person(t,-220+i*120,-60));person('Doctor',200,-60);
/* ===== ADD-ON: settings, genders, hospitals, police, benders, speed ===== */
const LIM=()=>MP&&MP.city?1e9:Math.max(5000,LOADR),SPM=2340,EB='Element Bender',AM='Anti Monster',FAT='Fat Ragdoll',TR='T-Rex',HUM=e=>e.k=='h'&&e.al&&!e.in&&!e.an;
const BTT=k=>k=='Base'?5*SPM:k=='Hospital'||k=='Police'?SPM/2:k=='City'?SPM*.3:k=='Neighborhood'?SPM*.25:SPM*.1;
let FLAT=0,WXON=1,DNON=1,NOSHK=0,NOTD=0,NOCH=0,RCOL=1,STICK=1,LB=null,LT=0,CALL={},FX=[],TN=[],TSU=[],TAP=0,IB=null,LOADR=8000;
const pre=e=>{e.dir=0;e.fgt=0;e.run=0;if(e.sw>0)e.sw--;return e.al&&!(e.stun>0)&&!e.comp};
const isFight=o=>o.k=='h'&&o.t=='Human'&&!o.team&&!o.z&&!o.arr&&o.foe&&o.foe.al&&o.foe.t=='Human';
const MON=o=>o.al&&!o.in&&(o.t=='Monster'||o.t=='Necromancer'||o.t=='Skeleton'||o.t=='Shadow'||o.t=='Skinwalker'||o.t=='Still Life'||o.t=='Titan'||o.t=='Digger'||o.z);
/* ground / weather / day-night */
const _h0=hill0;hill0=x=>FLAT?0:_h0(x);
const _sw=setW;setW=w=>_sw(WXON?w:'clear');
function fixGround(){for(const z of Z)if(z.pad!=null)z.pad=hill(z.x);if(!MP.w)for(const e of E)for(const q of e.p){const tu=tun(q.x);if(tu&&q.y>-tu[1])continue;const g=-hgt(q.x)-q.r;if(q.y>g){q.y=q.py=g}}}
const stP=document.createElement('div');stP.style.cssText=tsP.style.cssText;document.body.append(stP);
const mkT=(lab,get,fn)=>{const b=document.createElement('button'),u=()=>b.textContent=lab(get());TUPD.push(u);b.onclick=()=>{fn();u()};u();stP.append(b)};
mkT(v=>'⛰ Ground: '+(v?'Flat':'Hills'),()=>FLAT,()=>{FLAT^=1;fixGround()});
mkT(v=>'🌦 Weather: '+(v?'On':'Off'),()=>WXON,()=>{WXON^=1;if(!WXON)setW('clear')});
mkT(v=>'🌙 Day/Night: '+(v?'On':'Off'),()=>DNON,()=>{DNON^=1});
mkT(v=>'📳 Screen shake: '+(v?'Off':'On'),()=>NOSHK,()=>{NOSHK^=1});
mkT(v=>'⛏ Terrain destruction: '+(v?'Off':'On'),()=>NOTD,()=>{NOTD^=1;if(NOTD)CR.length=0});
mkT(v=>'💬 Chat bubbles: '+(v?'Off':'On'),()=>NOCH,()=>{NOCH^=1});
mkT(v=>'🧍 Ragdoll collision: '+(v?'On':'Off'),()=>RCOL,()=>{RCOL^=1});
const _say=say;say=(e,t)=>{if(!NOCH)_say(e,t)};const _sz=sayZ;sayZ=(z,t)=>{if(!NOCH)_sz(z,t)};const _rb=rbub;rbub=(e,t)=>{if(!NOCH)_rb(e,t)};
{const h=document.createElement('div');h.textContent='Team settings';h.style.cssText='font-weight:bold;opacity:.8;margin-top:4px';stP.append(h);for(const l of[...tsP.children])stP.append(l);bTS.remove()}
const bSet=bt('⚙ Settings',()=>{const o=stP.style.display=='none';stP.style.display=o?'flex':'none';bSet.classList.toggle('on',o);stP.style.top=($('top').getBoundingClientRect().bottom+4)+'px'});
const uiShow=document.createElement('button');uiShow.textContent='👁 Show UI';uiShow.style.cssText='position:fixed;bottom:calc(env(safe-area-inset-bottom,0px) + 6px);right:6px;z-index:7;display:none;opacity:.65;padding:6px 10px';document.body.append(uiShow);
function hideUI(h){for(const el of[$('top'),$('bot'),tsP,stP,$('mn'),plP])el.style.display=h?'none':(el===$('bot')||el===$('top')?'flex':el.style.display);if(!h){tsP.style.display='none';stP.style.display='none';bTS.classList.remove('on');bSet.classList.remove('on')}uiShow.style.display=h?'block':'none'}
uiShow.onclick=()=>hideUI(0);{const hb=document.createElement('div');hb.style.cssText='display:flex;justify-content:flex-end';const b=document.createElement('button');b.textContent='🙈 Hide UI';b.onclick=()=>hideUI(1);hb.append(b);$('bot').append(hb)}addEventListener('keydown',e=>{if(e.key=='h')hideUI($('top').style.display!='none')});
const SPD=[1,2,4,8,16,32,64,100];let si=0;const bF=bt('⏩ Speed x1',()=>{si=(si+1)%SPD.length;st.fast=SPD[si];bF.textContent='⏩ Speed x'+SPD[si];bF.classList.toggle('on',si>0)});
/* step hook */
const _step=step;step=function(){_step();if(NOSHK)shake=0;if(!st.build)xstep()};
function xstep(){carStep();xmStep();if(NOTD&&CR.length)CR.length=0;if(Z.some(z=>z.t=='Base'))Z=Z.filter(z=>z.t!='Base');if(fr%30==0)Z.sort((a,b)=>((a.t=='Hospital'||a.t=='Police')?1:0)-((b.t=='Hospital'||b.t=='Police')?1:0));for(const e of E)if(e.k=='h'){if(e.t=='Human'&&!e.g)e.g=R()<.5?'m':'f';if(e.t=='Still Life'&&!e.ov){e.ov={sk:'#d7d4cc',sh:'#c9c5bb',pn:'#b9b5aa'};e.hair='#d7d4cc'}if(e.t==EB&&!e.ov){e.ov={sh:'#7b2fbf',pn:'#2a1a4a'};e.hp=e.mh=160}if(e.t=='Mafia'&&!e.ov){e.ov={sh:'#17171d',pn:'#17171d'};e.hair='#111'}if(e.t==AM&&!e.ov){e.ov={sk:'#8fd0ff',sh:'#1b5fd0',pn:'#0e2a5a'};e.hair='#fff'}if(e.t==FAT&&!e.ov){e.ov={sh:'#d8a23a',pn:'#35507a'}}}
 if(fr%300==0)romance(0);if(fr%1170==0)romance(1);couples();pregnancy();ambulance();rhStep();sirens();police();fx();radStep();payStep()}
/* dating */
function romance(d){for(const b of E.filter(e=>HUM(e)&&e.t=='Human'&&!isWorker(e)&&!e.z&&!e.team&&!e.baby&&e.g=='m')){
 if(!b.pt){if(!d)continue;const g=find(b,o=>o.g=='f'&&!o.pt&&!isWorker(o)&&!o.baby&&o.t=='Human'&&!o.z&&!o.team&&!o.foe,300);if(g&&R()<PCH.date/100){b.pt=g;g.pt=b;say(b,'💘 Want to date?');say(g,'❤ Yes!')}}
 else if(!d&&R()<PCH.brk/100&&!b.pt.preg&&!b.pt.lab){const g=b.pt;say(b,'💢 We need to talk...');say(g,'💔 We\'re over!');b.pt=g.pt=0}}}
function couples(){for(const b of E)if(b.k=='h'&&b.pt){const g=b.pt;if(!g.al||g.rm||!b.al||b.rm||g.pt!==b){b.pt=0;continue}
 if(b.g=='m'&&!b.in&&!g.in&&!isWorker(b)&&!isWorker(g)){if(hy(b.p[2].x-g.p[2].x,b.p[2].y-g.p[2].y)>140)place(g,b.p[2].x-(b.f||1)*34*g.sc,b.p[2].y);const h=b.p[6],j=g.p[4];j.x=j.px=h.x;j.y=j.py=h.y}}}
/* pregnancy, hospital, babies */
function toHospital(e){const hs=Z.filter(z=>z.t=='Hospital'&&z.hp>0).sort((a,b)=>Math.abs(a.x-e.p[2].x)-Math.abs(b.x-e.p[2].x))[0];if(hs)e.go=hs;else if(fr%400==0)say(e,'😣 I need a hospital!')}
function shrink(b){const h=b.p[2];for(const q of b.p){q.x=h.x+(q.x-h.x)*.5;q.y=h.y+(q.y-h.y)*.5;q.px=q.x;q.py=q.y;q.r*=.5}for(const c of b.c)c[2]*=.5;b.sc=.5}
function grow(b){const h=b.p[2],a=person('Human',h.x,h.y-40);a.g=b.g;a.col=b.col;a.hair=b.hair;a.mom=b.mom;a.dad=b.dad;a.sch=b.sch;a.edu=b.days||0;a.noSch=b.sch===0?1:0;rm(b);say(a,'🎉 All grown up!');for(let i=0;i<12;i++)G.push({x:h.x+rr(-20,20),y:h.y-rr(0,50),vx:rr(-1,1),vy:rr(-2,0),l:30,k:'f',r:6,c:'#fd8'})}
function pregnancy(){for(const g of[...E]){if(g.k!='h'||!g.al)continue;if(g.preg&&!g.lab&&fr-g.preg>=2*SPM){g.lab=1;say(g,'😫 It\'s time! Hospital!');g.ambT=fr+Math.round(5*SPM/60);if(g.pt&&g.pt.al)say(g.pt,'📞 Calling an ambulance...')}if(g.baby&&fr-g.born>=10*SPM)grow(g)}}
const _en=enter;enter=function(e,z){_en(e,z);const p=e.pt,had=p&&p.in===z;if(p&&p.al&&!p.rm&&!p.in&&!isWorker(e)&&!isWorker(p)&&e.pt===p&&p.pt===e&&!z.v&&z.t!='Police'&&z.t!='Fort'&&z.t!='Base'&&!e.jail&&!p.foe&&!p.baby&&!e.baby)enter(p,z);if(p&&p.in===z){e.it=p.it;if(had&&(z.t=='House'||z.t=='Tower')){const g=e.g=='f'?e:p;if(g.g=='f'&&!g.preg&&!g.lab&&g.pgR!==fr&&(g.pgR=fr,1)&&R()<PCH.preg/100){g.preg=fr;say(g,'💕 🤰')}}}if(z.t=='Hospital'&&e.lab)e.it=700;if(e.rh>fr&&!e.lab&&z.t!='Hospital')e.it=1e9};
const _ex=exitZ;exitZ=function(e){const z=e.in;_ex(e);if(!z)return;if(z.t=='Police'){e.arr=0;if(e.jail){e.jail=0;e.rec=(e.rec||0)+1;say(e,'⛓ Released... record #'+e.rec)}}if(z.pc)place(e,z.x+rr(-50,50),-hgt(z.x)-40*e.sc);if(z.t=='Hospital'&&e.lab){e.lab=0;e.preg=0;const h=e.p[2],b=person('Human',h.x+e.f*25,h.y-10);b.g=R()<.5?'m':'f';b.baby=1;b.born=fr;b.mom=e;b.dad=e.pt||null;b.sch=R()<PCH.sch/100?1:0;b.hp=b.mh=40;shrink(b);say(e,'👶 It\'s a '+(b.g=='m'?'boy':'girl')+'!');snd(900,.3,'sine',.07,1.5)}};
/* AI hook */
const _ai=ai;ai=function(e){
 if(e.t=='Police'||e.t=='BombSquad'){copAI(e);return}
 if(e.t=='Paramedic'){if(pre(e))wander(e);return}
 if(e.t=='Still Life'){slAI(e);return}
 if(e.t=='Mafia'&&!e.z){mafiaAI(e);return}
 if(e.t==EB&&benderAI(e))return;
 if(e.t==AM){amAI(e);return}
 if(e.t==TR&&!e.z){trAI(e);return}
 _ai(e);if(!e.al||e.in||e.stun>0||e.comp)return;
 if(e.baby){e.foe=0;const m=e.mom;if(m&&m.al&&!m.rm&&!m.in&&!e.go){const dx=m.p[2].x-e.p[2].x;if(Math.abs(dx)>90){e.dir=sg(dx);e.f=e.dir}}}
 if(e.t=='Human'&&!e.z&&!e.team&&!e.foe&&!e.go&&!e.lab&&!e.sos&&!e.arr&&!e.baby){const cr=find(e,o=>o.rec>0&&o!==e&&o.t=='Human',380);
  if(cr){const dx=e.p[2].x-cr.p[2].x;if(Math.abs(dx)<300){e.dir=sg(dx)||1;e.f=e.dir;e.run=Math.abs(dx)<140?1:0}
   if(!(e.gos>fr)){e.gos=fr+900;say(e,pk(['😨 He has a criminal record!','👀 '+cr.rec+' prior arrest'+(cr.rec>1?'s':'')+'... stay away','🚫 Ex-con! Keep your distance','🗣 Careful, she/he\'s been in jail']).replace('she/he','they'))}}}
 if(e.sos&&e.amb){if(!e.in){e.dir=0;e.run=0;e.go=0;e.foe=0}}
 else if(e.lab&&e.amb){if(!e.in){e.dir=0;e.run=0;e.go=0}}else if(e.lab&&(!e.go||e.go.t!='Hospital'))toHospital(e);
 const p=e.pt;if(p&&p.al&&!e.foe&&!e.team&&!e.go){
  if(p.in)e.go=p.in;
  else if(e.g=='f'&&!e.lab){const dx=p.p[2].x-e.p[2].x;if(Math.abs(dx)>40){e.dir=sg(dx);e.run=Math.abs(dx)>200?1:0}else e.dir=p.dir||0;if(e.dir)e.f=e.dir}
  else if(e.g=='m'&&p.lab&&p.go)e.go=p.go}};

/* build limits: 1 neighborhood, 1 city, 2 hospitals, 2 police stations */
function bOK(k){const n=t=>Z.filter(z=>z.t==t&&z.hp>0&&!z.rm).length;return k=='Neighborhood'?n('House')==0:k=='City'?n('Tower')==0:k=='Hospital'||k=='Police'?n(k)<2:true}
/* ambulance: boyfriend calls it when she goes into labor */
const nearHosp=x=>Z.filter(z=>z.t=='Hospital'&&z.hp>0&&!z.rm).sort((a,b)=>Math.abs(a.x-x)-Math.abs(b.x-x))[0];
function callAmb(g){const b=g.pt;if(!b||!b.al||b.rm||b.g!='m')return;const tx=g.in?g.in.x:g.p[2].x,hs=nearHosp(tx);
 if(!hs){say(b,'📞 No hospital around!');return}
 const m=person('Paramedic',hs.x+rr(-60,60),-hgt(hs.x)-60);m.ov={sh:'#f4f4f4',pn:'#2a6a9a'};m.hp=m.mh=100;
 drive(m,tx);const c=Z[Z.length-1];g.amb={c,s:0,m};say(b,'📞 Ambulance! She\'s in labor!');say(m,'🚑 On my way!');snd(600,.3,'square',.05,1.2)}
/* police and bomb squad only stay for 30 seconds (39 steps per second) */
const COPLIFE=30*39;
function copLife(){for(const e of[...E]){if(e.k!='h'||e.rm||(e.t!='Police'&&e.t!='BombSquad'))continue;if(e.life==null){e.life=fr;continue}if(fr-e.life<COPLIFE)continue;
  const p=e.p[2];for(let i=0;i<8;i++)G.push({x:p.x+rr(-12,12),y:p.y-rr(0,40),vx:rr(-1,1),vy:rr(-1.5,0),l:25,k:'f',r:5,c:'#9ab'});
  if(e.in&&e.in.pc&&e.in.dr===e)delZone(e.in);delEnt(e)}}
function ambulance(){diggers();copLife();cityTick();sos();for(const g of E){const a=g.amb;if(!a)continue;const c=a.c,b=g.pt;
 if(!g.al||g.rm||!(g.lab||g.sos)||!Z.includes(c)){g.amb=0;continue}
 if(c.dr&&c.dr.in===c)c.dr.it=1e9;
 if(a.s==0){c.dest=g.in?g.in.x:g.p[2].x;if(!c.park)continue;
  if(Math.abs(c.x-c.dest)>=400){c.park=0;continue}
  const bo=g.lab&&b&&b.al&&!b.rm&&b.g=='m'&&(b.in||Math.abs(b.p[2].x-c.x)<600);
  for(const o of bo?[g,b]:[g]){if(o.in&&o.in!==c)exitZ(o);enter(o,c);o.it=1e9}
  const h=nearHosp(c.x);if(!h){for(const o of[...c.in])if(o!==c.dr)exitZ(o);g.amb=0;continue}
  a.s=1;a.h=h;c.dest=h.x;c.park=0;if(bo)say(b,'🚑 Hold on, we\'re going!');say(g,g.sos?'🩹 Thank you...':'😫 Hurry!')}
 else if(c.park){const h=Z.includes(a.h)&&a.h.hp>0?a.h:nearHosp(c.x),d=c.dr;
  for(const o of[...c.in])if(o!==d){c.in=c.in.filter(q=>q!==o);o.in=0;if(h)enter(o,h);else place(o,c.x,-hgt(c.x)-40*o.sc)}
  if(d){c.in=c.in.filter(q=>q!==d);d.in=0;rm(d)}
  g.amb=0;if(h)say(g,'🏥 We made it!')}}}

/* hurt humans (<20% health) call an ambulance themselves; hospitals heal patients */
const SOSOK=['Human','Soldier','Builder','Doctor'];
function sos(){for(const g of E)if(g.ambT&&fr>=g.ambT){g.ambT=0;if(g.al&&g.lab&&!g.amb)callAmb(g)}
 for(const e of E){if(e.k!='h'||e.rm)continue;
  if(e.in&&e.in.t=='Hospital'&&e.al){e.hp=Math.min(e.mh,e.hp+e.mh/300);if(e.hp>=e.mh*.2)e.sos=0;continue}
  if(!SOSOK.includes(e.t)||e.z||e.baby&&0)continue;
  if(!e.al){e.sos=0;e.sosT=0;continue}
  if(e.hp>=e.mh*.2)e.sosT=0;
  if(e.sos&&!e.amb){if(e.in&&e.in.t=='Hospital')continue;if(!(e.in&&e.in.pc)){e.sos=0;e.sosCd=fr+600}}
  if((fr%20&&!(e.sosT>0))||e.sos||e.amb||e.lab||e.hp>=e.mh*.2||fr<(e.sosCd||0))continue;
  if(!e.sosT){e.sosT=fr+Math.round(5*SPM/60);say(e,'📞 Calling an ambulance...');continue}if(fr<e.sosT)continue;e.sosT=0;
  const tx=e.in?e.in.x:e.p[2].x,hs=nearHosp(tx);
  if(!hs){say(e,'📞 No hospital around!');e.sosCd=fr+900;continue}
  const m=person('Paramedic',hs.x+rr(-60,60),-hgt(hs.x)-60);m.ov={sh:'#f4f4f4',pn:'#2a6a9a'};m.hp=m.mh=100;
  drive(m,tx);const c=Z[Z.length-1];e.amb={c,s:0,m};e.sos=1;e.foe=0;
  say(e,'📞 Ambulance! I\'m badly hurt!');say(m,'🚑 On my way!');snd(600,.3,'square',.05,1.2)}}

/* CITY map: skyline, hospitals, police stations, job buildings */
const JOBS={b:{n:'CONSTRUCTION CO.',ic:'👷',c:'#e0a800',t:'Builder',lab:'Builder',max:14},s:{n:'ARMY RECRUITING',ic:'🪖',c:'#5a6b45',t:'Soldier',lab:'Soldier',max:14},p:{n:'POLICE ACADEMY',ic:'👮',c:'#3a58a8',t:'Police',lab:'Police Officer',max:8},f:{n:'FIRE DEPARTMENT',ic:'🧑‍🚒',c:'#c0392b',t:'Human',jr:'F',ov:{sh:'#c0392b',pn:'#3a2a1a'},lab:'Firefighter',max:10},d:{n:'MEDICAL CENTER',ic:'🩺',c:'#1f9d9d',t:'Doctor',lab:'Doctor',max:10},h:{n:'HOTLINE SUPPORT',ic:'🎧',c:'#7a4bd1',t:'Human',jr:'H',ov:{sh:'#7a4bd1',pn:'#333'},lab:'Hotline Operator',max:10}};
let cityMap=0;
function zadd(o){o.in=[];o.hp=o.mh=o.hp;o.d=1;o.cd=0;o.a=0;o.cdw=0;o.city=1;o.pad=hill(o.x);Z.push(o);return o}
const CH=4000,CHK={};
function mk32(a){return()=>{a|=0;a=a+0x6D2B79F5|0;let t=Math.imul(a^a>>>15,1|a);t=t+Math.imul(t^t>>>7,61|t)^t;return((t^t>>>14)>>>0)/4294967296}}
function genChunk(c){CHK[c]=1;const q=mk32(c*7919+101),r2=(a,b)=>a+q()*(b-a),x0=c*CH,keep=[],add=(t,x,o)=>{keep.push(x);zadd(Object.assign({t,x,s:1,ck:c},o))},H=x=>add('Hospital',x,{w:240,h:130,hp:1500,c:'#c33'}),P=x=>add('Police',x,{w:220,h:110,hp:1500,c:'#c33'}),J=(x,k)=>add('Jobs',x,{jk:k,w:200,h:120,hp:2500,c:JOBS[k].c}),SC=x=>add('School',x,{w:280,h:150,hp:2000,c:'#b5651d',ic:'🏫'});
 const free=()=>{for(let i=0;i<20;i++){const x=x0+r2(-1700,1700);if(!keep.some(k=>Math.abs(k-x)<450))return x}return null};
 if(c==0){J(-1200,'p');J(0,'b');J(1200,'s');H(-1750);P(1750);SC(-600);add('Shop',600,{w:240,h:110,hp:1500,c:'#2f8f6b'})}
 else{if(q()<.2){const x=free();if(x!=null)H(x)}if(q()<.25){const x=free();if(x!=null)P(x)}if(q()<.3){const x=free();if(x!=null)J(x,['b','s','p','f','d','h'][q()*6|0])}if(q()<.25){const x=free();if(x!=null)SC(x)}}
 if(c==1){J(x0-1200,'f');J(x0,'d');J(x0+1200,'h');add('Shop',x0-600,{w:240,h:110,hp:1500,c:'#2f8f6b'});add('Cinema',x0+600,{w:260,h:140,hp:1800,c:'#6a3d8f'})}
 if(c==-1){add('Fire Station',x0,{w:280,h:140,hp:2200,c:'#b02a2a'});add('Shop',x0+700,{w:240,h:110,hp:1500,c:'#2f8f6b'})}
 for(let x=x0-1900;x<x0+2000;x+=400){const xx=x+r2(-25,25);if(keep.some(k=>Math.abs(k-xx)<310))continue;
  zadd({t:'Tower',x:xx,w:r2(250,330),h:900+(r2(0,1500)|0),hp:2000,c:['#789','#678','#89a','#667','#7a8a96','#8a7a78'][q()*6|0],s:10,ck:c})}
 Z.sort((a,b)=>(a.t=='Tower'?0:1)-(b.t=='Tower'?0:1))}
function cityTick(){if(!!MP.city!=!!cityMap){cityMap=MP.city?1:0;if(!cityMap){for(const z of[...Z])if(z.city)delZone(z);for(const k in CHK)delete CHK[k];fixGround()}}
 if(!cityMap)return;const c0=Math.round(cam.x/CH),RC=Math.max(2,Math.ceil(LOADR/CH));let gen=0;
 const GB=Math.max(30,Math.min(120,RC));for(let d=0;d<=RC&&gen<GB;d++)for(const c of(d?[c0-d,c0+d]:[c0]))if(!CHK[c]&&gen<GB){genChunk(c);gen++}
 if(gen)fixGround();
 if(fr%60==0){for(const k in CHK)if(Math.abs(k-c0)>RC+1){delete CHK[k];for(const z of[...Z])if(z.city&&z.ck==+k)delZone(z)}
  /* endless crowd: keep humans around the camera, drop far ones */
  const hs=E.filter(e=>e.k=='h'&&e.al&&!e.rm),SR=Math.max(4500,Math.min(LOADR,2e6)),CAP=Math.min(500,Math.max(300,LOADR/40|0)),WANT=Math.min(CAP-20,Math.max(18,Math.round(18*Math.sqrt(SR/4500)))),near=hs.filter(e=>e.t=='Human'&&!e.in&&Math.abs(e.p[2].x-cam.x)<SR).length;
  for(const e of hs){if(e.go&&!Z.includes(e.go))e.go=0;if(e.st&&!Z.includes(e.st))e.st=0;if(e.in&&!Z.includes(e.in)&&e.in.city){e.in=0;place(e,e.p[2].x,-hgt(e.p[2].x)-40*e.sc)}}/* units are never unloaded; just forget buildings that unloaded */
  if(hs.length<CAP)for(let i=Math.min(SR>9000?40:4,WANT-near);i>0;i--){const x=cam.x+rr(-SR,SR),h=person('Human',x,-hgt(x)-60);if(R()<.2)say(h,pk(['🏙 Big city!','😊 Nice day','🚶 Late for work']))}}}
/* hiring: humans apply at job buildings */
function hire(e,z){if(e.noSch){say(e,'📚 I skipped school, so nobody will hire me');return}const J=JOBS[z.jk],h=e.p[2];
 if(z.jk=='p'&&e.rec){say(e,'❌ Rejected: criminal record');return}
 if(E.filter(o=>o.al&&!o.rm&&o.t==J.t&&o.hired&&(o.jr||'')==(J.jr||'')).length>=J.max){say(e,'😕 No openings right now');return}
 const n=person(J.t,h.x,h.y-30);n.col=e.col;n.hair=e.hair;n.g=e.g;n.rec=e.rec;n.hired=1;if(J.jr){n.jr=J.jr;n.ov=J.ov}
 if(J.t=='Police'){const st=Z.filter(q=>q.t=='Police'&&q.hp>0).sort((a,b)=>Math.abs(a.x-h.x)-Math.abs(b.x-h.x))[0];if(st)n.st=st;n.ov={sh:'#1d3f9a',pn:'#1c2a4a'};n.hp=n.mh=150}
 rm(e);say(n,'🎉 Hired as a '+J.lab+'!');snd(780,.25,'sine',.06,1.4);for(let i=0;i<10;i++)G.push({x:h.x+rr(-15,15),y:h.y-rr(0,50),vx:rr(-1,1),vy:rr(-2,0),l:30,k:'f',r:5,c:'#fd8'})}
const _exJ=exitZ;exitZ=function(e){const z=e.in;_exJ(e);if(z&&z.t=='Jobs'&&e.t=='Human'&&!e.z&&e.al&&!e.rm)hire(e,z)};
function applyJob(e){if(e.noSch||e.apc>fr||e.go||e.in)return;e.apc=fr+rr(1200,3200);if(R()<.45)return;
 const js=Z.filter(z=>z.t=='Jobs'&&z.hp>0&&!z.fire&&Math.abs(z.x-e.p[2].x)<4000).sort(()=>R()-.5);const z=js[0];if(!z)return;e.go=z;say(e,'📋 Applying for a job as a '+JOBS[z.jk].lab.toLowerCase()+'!')}
const _aiJ=ai;ai=function(e){_aiJ(e);if(e.k=='h'&&e.t=='Human'&&e.al&&!e.z&&!e.team&&!e.foe&&!e.lab&&!e.sos&&!e.arr&&!e.baby&&!e.hired&&e.stun<=0&&!e.comp)applyJob(e)};
const _dzJ=drawZ;drawZ=function(Z0){if(Z0.t!='Jobs'){_dzJ(Z0);return}
 const k=cam.z,x=sx(Z0.x),y=sy(-zb(Z0)),w=Z0.w,h=Z0.h,r=(a,b,c,d,col)=>{X.fillStyle=col;X.fillRect(x+a*k,y+b*k,c*k,d*k)};
 r(-w/2,-h,w,h,'#e9e6dc');r(-w/2-6,-h-10,w+12,14,Z0.c);r(-18,-48,36,48,'#456');
 for(let i=0;i<2;i++){r(-w/2+16+i*(w-70),-h+34,34,26,'#bde')}
 X.textAlign='center';X.fillStyle='#fff';X.font=Math.max(10,22*k)+'px system-ui';X.fillText(JOBS[Z0.jk].ic,x,y-(h+14)*k);
 X.fillStyle='#223';X.font='bold '+Math.max(7,9.5*k)+'px system-ui';X.fillText(JOBS[Z0.jk].n,x,y-(h-18)*k);
 X.font=Math.max(7,9*k)+'px system-ui';X.fillStyle='#a22';X.fillText('NOW HIRING',x,y-(h-62)*k)};
const _dIJ=drawIn;drawIn=function(){_dIJ();if(IB&&IB.t=='Jobs'){const c=ic.getContext('2d');c.fillStyle='#fff';c.fillRect(220,30,200,60);c.fillStyle='#223';c.textAlign='center';c.font='bold 16px system-ui';c.fillText(JOBS[IB.jk].ic+' '+JOBS[IB.jk].n,320,56);c.font='13px system-ui';c.fillText('Hiring: '+JOBS[IB.jk].lab,320,78);itx.textContent='💼 '+JOBS[IB.jk].n+' — '+(IB.in.length?IB.in.length+' applying':'nobody inside')}};

/* DIGGER: a monster that burrows, then drags humans, monsters and animals under the ground */
function mkDigger(x){const z={t:'Digger',x,w:140,h:70,hp:900,mh:900,in:[],c:'#6b4a2e',d:1,cd:0,a:0,cdw:0,s:1,ph:0,md:'hunt',sk:0,tg:null,tt:0,idle:0,eat:0};Z.push(z);snd(70,.5,'sawtooth',.08,.5);for(let i=0;i<14;i++)G.push({x:x+rr(-40,40),y:-hgt(x)-rr(0,10),vx:rr(-2,2),vy:rr(-4,-1),l:40,k:'o',r:rr(2,5),c:pk(['#5a3d22','#7a5a38','#4a2e18'])});return z}
function dirt(x,n,sp){const y=-hgt(x);for(let i=0;i<n;i++)G.push({x:x+rr(-24,24),y:y-2,vx:rr(-sp,sp),vy:-rr(1,sp*1.8),l:rr(20,45),k:'o',r:rr(1.5,4),c:pk(['#5a3d22','#7a5a38','#4a2e18','#6b4a2e'])})}
function dgTarget(z){let b=null,bd=2800;for(const e of E){if(e.k!='h'||!e.al||e.rm||e.in||e.bur||e.imm)continue;const d=Math.abs(e.p[2].x-z.x);if(d<bd){bd=d;b=e}}return b}
function diggers(){
 for(const e of E)if(e.bur&&e.t!='Digger'&&!Z.some(z=>z.t=='Digger'&&z.tg===e)){e.bur=0;e.sink=0;e.stun=60;place(e,e.p[2].x,-hgt(e.p[2].x)-40*e.sc)}
 if(st.build)return;
 for(const z of Z){if(z.t!='Digger')continue;z.ph++;const gy=hgt(z.x);
  /* a monster can haul a buried Digger out of the ground */
  if(z.md=='out'){z.out++;z.sk=0;z.h=70;z.lift=Math.sin(Math.min(1,z.out/40)*Math.PI)*110;for(const m of E)if(MON(m)&&!m.bur&&Math.abs(m.p[2].x-z.x)<110&&Math.abs(m.p[2].y+gy)<160){if(z.out%12==0){m.sw=12;dirt(z.x,2,2)}}if(z.out>=200){z.md='hunt';z.lift=0;z.tg=null}continue}
  if(z.sk>=.5){const m=E.find(o=>MON(o)&&!o.bur&&!(o===z.tg&&z.md=='grab')&&Math.abs(o.p[2].x-z.x)<70&&Math.abs(o.p[2].y+gy)<150);
   if(m){z.pull=(z.pull||0)+1;m.pul=fr+3;m.f=sg(z.x-m.p[2].x)||m.f;if(z.pull==1)say(m,pk(['💪 Got you!','GRAAH!','Pulling it out!']));if(z.pull%15==0){m.sw=12;dirt(z.x,4,3);shake=Math.max(shake,3)}
    if(z.pull>=30){z.pull=0;if(z.md=='grab'&&z.tg){const t=z.tg;t.bur=0;t.sink=0;t.stun=90;place(t,z.x+rr(-40,40),-gy-40*t.sc);z.tg=null}z.md='out';z.out=0;z.hp-=120;dirt(z.x,24,5);shake=Math.max(shake,8);snd(90,.5,'sawtooth',.1,.5);continue}}
   else z.pull=0}else z.pull=0;
  if(z.tg&&(z.tg.rm||z.tg.in||(!z.tg.al&&!z.tg.bur)))z.tg=null;
  if(z.md=='hunt'){z.sk=Math.max(0,z.sk-.04);z.h=70;if(!z.tg&&z.ph%30==0)z.tg=dgTarget(z);
   if(z.tg){const dx=z.tg.p[2].x-z.x;z.d=sg(dx)||1;z.x+=z.d*1.5;if(Math.abs(dx)<420){z.md='dig';snd(80,.3,'sawtooth',.07,.4)}}
   else{if(z.ph%240==0)z.d=pk([-1,1]);z.x+=z.d*.5;if(Math.abs(z.x)>LIM())z.d=-sg(z.x)}}
  else if(z.md=='dig'){z.sk=Math.min(1,z.sk+.025);z.x+=z.d*.6;if(z.ph%3==0)dirt(z.x,3,2.5);shake=Math.max(shake,1.5);if(z.sk>=1){z.md='under';z.idle=0}}
  else if(z.md=='under'){z.sk=1;z.h=18;if(!z.tg&&z.ph%20==0)z.tg=dgTarget(z);
   if(!z.tg){if(++z.idle>150){z.md='hunt';z.idle=0}z.x+=z.d*.8;continue}
   z.idle=0;const t=z.tg,dx=t.p[2].x-z.x;z.d=sg(dx)||z.d;z.x+=z.d*Math.min(4.5,Math.abs(dx));if(z.ph%3==0)dirt(z.x,2,2);if(z.ph%25==0)snd(rr(50,80),.2,'sawtooth',.05,.4);
   if(Math.abs(dx)<26&&(-gy-t.p[2].y)<130){z.md='grab';t.bur=1;t.sink=0;t.foe=0;t.go=0;say(t,pk(['AAAH!','HELP!','NOOO!']));snd(70,.5,'sawtooth',.1,.3)}}
  else if(z.md=='grab'){const t=z.tg;if(!t||t.rm){z.md='under';z.tg=null;continue}
   t.stun=3;t.dir=0;t.sink+=2.4;for(const p of t.p){p.x+=(z.x-p.x)*.07;p.y+=2.4;p.px=p.x;p.py=p.y}
   if(z.ph%2==0)dirt(z.x,3,3);shake=Math.max(shake,2);
   if(t.sink>=135){dirt(z.x,16,4);snd(60,.4,'sawtooth',.09,.3);z.hp=Math.min(z.mh,z.hp+80);z.eat++;delEnt(t);z.tg=null;z.md='under'}}}}
const _dpB=drawP;drawP=function(e){if(!e.bur){_dpB(e);return}X.save();X.beginPath();X.moveTo(0,-4000);for(let q=0;q<=W+16;q+=16)X.lineTo(q,sy(-hgt(wx(q))));X.lineTo(W+16,-4000);X.closePath();X.clip();_dpB(e);X.restore()};
const _dzD=drawZ;drawZ=function(Z0){if(Z0.t!='Digger'){_dzD(Z0);return}
 const k=cam.z,x=sx(Z0.x),gy=sy(-zb(Z0)),sk=Z0.sk,f=Z0.d||1,ph=Z0.ph;
 if(sk>.25){X.fillStyle='#160c06';X.beginPath();X.ellipse(x,gy,(24+sk*40)*k,(4+sk*6)*k,0,0,7);X.fill()}
 if(sk<.98){X.save();X.beginPath();X.rect(x-400*k,gy-600*k,800*k,600*k);X.clip();
  X.translate(x,gy+sk*88*k-(Z0.lift||0)*k+Math.sin(ph*.6)*(sk>0&&sk<1?2:0)*k);X.scale(f*k,k);
  const el=(a,b,rx,ry,c)=>{X.fillStyle=c;X.beginPath();X.ellipse(a,b,rx,ry,0,0,7);X.fill()};
  for(const a of[-30,-10,10,30]){X.fillStyle='#3a2616';X.beginPath();X.moveTo(a-8,-56);X.lineTo(a,-76);X.lineTo(a+8,-56);X.fill()}
  el(-6,-34,52,32,'#6b4a2e');el(-2,-24,40,20,'#8a6a46');
  X.fillStyle='#b9b2a8';X.beginPath();X.moveTo(42,-52);X.lineTo(94,-34);X.lineTo(42,-16);X.fill();X.strokeStyle='#777';X.lineWidth=2;for(let i=0;i<3;i++){X.beginPath();X.moveTo(50+i*12,-46+i*4);X.lineTo(50+i*12,-22-i*4);X.stroke()}
  el(30,-50,7,7,'#fff');el(32,-50,3,3,'#d11');
  X.save();X.translate(18,-18);X.rotate(Math.sin(ph*.3)*.35);X.fillStyle='#4b3220';X.fillRect(0,-6,38,12);X.fillStyle='#e8e2d4';for(let i=-1;i<=1;i++){X.beginPath();X.moveTo(38,i*6-3);X.lineTo(56,i*6+1);X.lineTo(38,i*6+4);X.fill()}X.restore();
  el(-28,-4,12,6,'#3a2616');el(14,-4,12,6,'#3a2616');
  X.restore()}
 if(Z0.md=='out'&&Z0.out>35){X.font=Math.max(10,22*k)+'px system-ui';X.textAlign='center';X.fillStyle='#000';X.fillText('💫',x+Math.sin(ph*.2)*14*k,gy-98*k)}
 if(sk>.4){X.fillStyle='#7a5a38';X.beginPath();X.ellipse(x,gy,(30+sk*10)*k,(8+Math.sin(ph*.4)*2)*k,0,Math.PI,2*Math.PI);X.fill();X.strokeStyle='#3a2616';X.lineWidth=Math.max(1,2*k);X.beginPath();X.moveTo(x-34*k,gy);X.lineTo(x-20*k,gy-4*k);X.moveTo(x+36*k,gy);X.lineTo(x+22*k,gy-5*k);X.stroke()}
 if(Z0.md=='grab'&&Z0.tg&&Z0.tg.p){const t=Z0.tg;X.lineCap='round';for(const[a,q]of[[-14,t.p[8]],[14,t.p[10]],[0,t.p[2]]]){const qx=sx(q.x),qy=sy(q.y);X.strokeStyle='#4b3220';X.lineWidth=Math.max(2,9*k);X.beginPath();X.moveTo(x+a*k,gy);X.quadraticCurveTo(x+a*2*k,(gy+qy)/2,qx,qy);X.stroke();X.fillStyle='#e8e2d4';X.beginPath();X.arc(qx,qy,Math.max(2,4*k),0,7);X.fill()}}
 if(Z0.hp<Z0.mh&&sk<.9){const bw=50*k,by=gy-(Z0.h+22)*k;X.fillStyle='#400';X.fillRect(x-bw/2,by,bw,4*k);X.fillStyle='#3d3';X.fillRect(x-bw/2,by,bw*Math.max(0,Z0.hp/Z0.mh),4*k)}};
const _spDg=spawn;spawn=function(sl,i,x,y){if(!DEL&&sl==0&&S[0][2][i]=='Digger'){snd(600,.05,'sine',.04,1.5);mkDigger(x);return}return _spDg.apply(this,arguments)};
const _aiPu=ai;ai=function(e){_aiPu(e);if(e.k!='h'||!MON(e)||e.bur||e.stun>0||e.comp)return;if(e.pul>fr){e.dir=0;e.fgt=0;return}
 if(e.foe)return;const z=Z.find(q=>q.t=='Digger'&&q.sk>=.5&&Math.abs(q.x-e.p[2].x)<450);if(z){const dx=z.x-e.p[2].x;e.dir=Math.abs(dx)>50?sg(dx):0;e.f=sg(dx)||e.f}};
const _aiDg=ai;ai=function(e){_aiDg(e);if(e.k!='h'||!e.al||e.in||e.bur||e.stun>0||e.comp||e.foe||MON(e))return;const z=Z.find(q=>q.t=='Digger'&&Math.abs(q.x-e.p[2].x)<420);if(z){e.dir=sg(e.p[2].x-z.x)||1;e.f=e.dir;e.run=1;if(!(e.fl>fr)){e.fl=fr+400;say(e,pk(['😱 Something is digging!','🏃 Run!','The ground is moving!']))}}};

/* delete mode + delete-all buttons */
let DEL=0,DELP=0;
function delEnt(e){snd(rr(300,520),.07,'triangle',.05,.3);if(e.in){const z=e.in;if(z.in)z.in=z.in.filter(q=>q!==e);e.in=0}for(const o of E)if(o.grab===e)o.grab=0;rm(e)}
function delZone(z){snd(90,.35,'sawtooth',.08,.3);for(const o of[...(z.in||[])]){o.in=0;if(o.p)place(o,z.x,-hgt(z.x)-40*(o.sc||1))}z.in=[];Z=Z.filter(q=>q!==z)}
function delAt(x,y){const r=Math.max(26,26/cam.z);
 for(const e of[...E])if(e.p&&e.p.some(p=>hy(p.x-x,p.y-y)<r))delEnt(e);
 for(const z of[...Z]){const b=(z.v||z.an)?(z.alt||0):zb(z);if(Math.abs(x-z.x)<z.w/2+r*.3&&-y>b-r&&-y<b+z.h+r*.3)delZone(z)}
 SB=SB.filter(b=>!(Math.abs(x-b.x)<b.w/2+r*.5&&Math.abs(y-b.y)<b.h/2+r*.5));
 PN=PN.filter(q=>!(Math.abs(q.x-x)<50&&Math.abs(q.y-y)<40));
 L=L.filter(l=>hy(l.x-x,l.y-y)>r*1.5)}
C.addEventListener('pointerdown',e=>{if(!DEL||e.button!=0)return;e.stopImmediatePropagation();e.preventDefault();DELP=1;delAt(wx(e.clientX),wy(e.clientY))},true);
C.addEventListener('pointermove',e=>{if(!DEL||!DELP)return;e.stopImmediatePropagation();delAt(wx(e.clientX),wy(e.clientY))},true);
addEventListener('pointerup',()=>DELP=0);addEventListener('pointercancel',()=>DELP=0);
const _grD=grab;grab=(x,y)=>DEL?null:_grD(x,y);
const _spD=spawn;spawn=function(...a){if(DEL)return;return _spD.apply(this,a)};
const bDel=bt('🧽 Delete mode: Off',()=>{DEL^=1;DELP=0;bDel.textContent='🧽 Delete mode: '+(DEL?'On':'Off');bDel.classList.toggle('on',!!DEL);C.style.cursor=DEL?'crosshair':''});
{const hd=document.createElement('div');hd.textContent='Delete all';hd.style.cssText='font-weight:bold;opacity:.8;margin-top:4px';stP.append(hd);
 const dE=f=>{for(const e of[...E])if(e.k=='h'&&f(e))delEnt(e)},dZ=f=>{for(const z of[...Z])if(f(z))delZone(z)},BLD=['House','Tower','Hospital','Police','Base','Fort','Cannon','Sentry'];
 for(const[lab,fn]of[['👷 Delete all builders',()=>dE(e=>e.t=='Builder'||e.role=='b')],
  ['👹 Delete all monsters',()=>{dE(e=>e.t=='Monster'||e.t=='Shadow'||e.t=='Skinwalker'||e.t=='Titan'||e.t=='Digger'||e.z);dZ(z=>z.t=='Beast'||z.t=='Digger')}],
  ['🏠 Delete all buildings',()=>dZ(z=>BLD.includes(z.t))],
  ['🐾 Delete all animals',()=>{dE(e=>e.an);dZ(z=>z.an)}]]){const b=document.createElement('button');b.textContent=lab;b.onclick=fn;stP.append(b)}}

/* still life: only acts when someone is alone (no other person nearby), then moves 50x walking speed */
const SLISO=800,SLSPD=.35*50;
const seenNow=e=>{const q=e.p[1],x=sx(q.x),y=sy(q.y);return x>-20&&x<W+20&&y>-20&&y<H+20};
function slPick(e){const h=e.p[2],P=E.filter(o=>o.k=='h'&&o.al&&!o.in&&o.t!='Still Life');let t=null,bd=Infinity;
 for(const o of P){if(o.imm)continue;const x=o.p[2].x,y=o.p[2].y,d=Math.abs(x-h.x);if(d>=bd)continue;
  if(P.some(q=>q!==o&&!q.an&&Math.abs(q.p[2].x-x)<SLISO&&Math.abs(q.p[2].y-y)<600))continue;bd=d;t=o}
 return t}
function slScream(e){const hd=e.p[0],k=e.scr,s=e.sc*e.s;
 if(k%3==0)blood(hd.x+e.f*7*s,hd.y+3*s,10,e.f*4,-3);
 if(k%12==0)organs(hd.x+e.f*6*s,hd.y+4*s,2,e.f*3,-3);
 if(k==109&&seenNow(e))humanScream();
 if(!NOSHK)shake=Math.max(shake,2.5);
 hd.x+=rr(-1.2,1.2);hd.y+=rr(-1.2,1.2)}
function slAI(e){if(!pre(e))return;const h=e.p[2];
 if(e.scr>0){e.scr--;const t0=e.slt;if(t0&&!t0.rm)e.f=sg(t0.p[2].x-h.x)||e.f;e.sp=0;for(const q of e.p)q.px=q.x;slScream(e);return}
 {const had=e.slt;if(!e.slt||e.slt.rm||!e.slt.al||e.slt.in||fr%8==(e.id||0)%8)e.slt=slPick(e);if(!had&&e.slt&&seenNow(e)){snd(1800,.7,'sine',.05,.2);setTimeout(()=>snd(1700,.7,'sine',.05,.2),90)}if(!had&&e.slt&&!(e.scc>fr)){e.scr=110;e.scc=fr+800;say(e,'🩸 AAAAAAAAAAAH!')}}
 const t=e.slt;
 if(!t){e.sp=0;for(const q of e.p)q.px=q.x;return}
 const dx=t.p[2].x-h.x;e.f=sg(dx)||e.f;e.fgt=1;e.dir=sg(dx);
 const v=sg(dx)*Math.min(SLSPD,Math.max(0,Math.abs(dx)-40));for(const q of e.p){q.x+=v;q.px+=v}
 if(Math.abs(dx)<=44&&Math.abs(t.p[2].y-h.y)<110){const a=t.p[0];cutk(t,'0-1');blood(a.x,a.y,25,0,-2);t.hp=0;die(t);say(t,'...');snd(80,.3,'sawtooth',.08,.4);shake=Math.max(shake,4);e.slt=0}}
function rhStep(){for(const e of E)if(e.rh&&fr>e.rh){e.rh=0;if(e.in&&e.it>1e8)e.it=1}}
/* extra sound effects */
const sfxOn=e=>!e||!e.p||seenNow(e);
const SFXS=[
 [/💘/,()=>{snd(660,.12,'sine',.05,1.3);setTimeout(()=>snd(880,.18,'sine',.05,1.2),120)}],
 [/💔/,()=>{snd(440,.25,'sine',.05,.6);setTimeout(()=>snd(330,.35,'sine',.05,.5),200)}],
 [/🤰/,()=>{snd(784,.2,'sine',.04,1.2);setTimeout(()=>snd(988,.25,'sine',.04,1.2),150)}],
 [/📞/,()=>{for(let i=0;i<3;i++)setTimeout(()=>snd(1400,.08,'square',.03,1),i*130)}],
 [/🚑|🚔/,()=>{snd(740,.2,'sine',.04);setTimeout(()=>snd(990,.2,'sine',.04),200)}],
 [/🏥/,()=>{snd(880,.15,'sine',.05,1.1);setTimeout(()=>snd(1175,.25,'sine',.05,1.1),160)}],
 [/🎉/,()=>{[523,659,784,1046].forEach((f,i)=>setTimeout(()=>snd(f,.15,'triangle',.05,1.05),i*90))}],
 [/👶/,()=>{snd(1100,.25,'triangle',.05,.6);setTimeout(()=>snd(1000,.3,'triangle',.05,.6),280)}],
 [/😫|😣/,()=>snd(160,.4,'sawtooth',.05,.7)],
 [/😱|AAAAGH|HELP!|Aaagh|NOOO|Make it stop/,()=>snd(rr(700,1100),.35,'sawtooth',.04,.6)],
 [/Braaains/,()=>snd(100,.6,'sawtooth',.07,.6)],
 [/Building a/,()=>{for(let i=0;i<3;i++)setTimeout(()=>snd(240,.05,'square',.04,.4),i*110)}]];
const _say3=say;say=(e,t)=>{try{if(typeof t=='string'&&sfxOn(e))for(const[re,fn]of SFXS)if(re.test(t)){fn();break}}catch(_){}_say3(e,t)};
function sirens(){if(fr%20)return;for(const c of Z)if(c.pc&&!c.park&&c.dr&&(c.dr.t=='Police'||c.dr.t=='Paramedic'||c.dr.t=='BombSquad')){const x=sx(c.x);if(x>-200&&x<W+200)snd(fr%40?740:990,.2,'sine',.03)}}
const _bdS=build;build=function(e){const n=Z.length;_bdS(e);if(Z.length!=n||Z.length==40){snd(120,.3,'sawtooth',.1,.5);setTimeout(()=>snd(660,.15,'sine',.05,1.2),150)}};
document.addEventListener('click',e=>{if(e.target.closest&&e.target.closest('button'))snd(520,.04,'square',.03,.8)});
/* police + bomb squad */
function police(){for(const z of Z)if(z.t=='Police'&&z.hp>0&&(!z.init||--z.cdw<=0)){z.cdw=SPM;z.init=1;
  const n=t=>E.filter(o=>o.al&&o.st===z&&o.t==t).length,mk=(t,col,s)=>{const m=person(t,z.x+rr(-60,60),-hgt(z.x)-60);m.st=z;m.ov={sh:col,pn:'#1c2a4a'};m.hp=m.mh=t=='Police'?150:120;say(m,s);if(t=='BombSquad'){enter(m,z);m.it=1e9}};
  if(n('Police')<2)mk('Police','#1d3f9a','On duty!');if(n('BombSquad')<1)mk('BombSquad','#d97a00','Bomb squad ready!')}
 if(!Z.some(z=>z.t=='Police'&&z.hp>0)){CALL={};return}if(CALL.b&&!CALL.b.rm)for(const z of Z)if(z.t=='Police'&&z===resp(CALL.b))for(const o of z.in)if(o.t=='BombSquad'&&o.it>1)o.it=1;if(fr%20)return;
 for(const e of E)if(HUM(e)&&e.t=='Human'&&!e.z&&!e.foe&&!e.fgt&&!isFight(e)&&!(e.cl>fr)){
  const f=find(e,isFight,800);if(f){CALL.t=f;e.cl=fr+600;say(e,'📞 Police! A fight!');break}
  const k=find(e,o=>o.t=='Kidnapper'&&!o.arr,500);if(k){CALL.t=k;e.cl=fr+600;say(e,'📞 Police! Kidnapper!');break}
  const b=E.find(o=>o.b&&!o.rm&&(o.arm||!o.safe)&&Math.abs(o.p[0].x-e.p[2].x)<700);if(b){CALL.b=b;e.cl=fr+600;say(e,'📞 Bomb squad! A bomb!');break}}}
function arrest(c,t){const hs=[t];if(t.foe&&t.foe.al&&t.foe.t=='Human')hs.push(t.foe);
 const s=Z.filter(z=>z.t=='Police'&&z.hp>0).sort((a,b)=>Math.abs(a.x-t.p[2].x)-Math.abs(b.x-t.p[2].x))[0];say(c,'🚔 You\'re under arrest!');
 for(const o of hs){o.arr=1;o.foe=0;o.ft=0;o.wep=0;if(o.kd>0){if(o.tg)o.tg.stun=0;o.kd=0;o.tg=0}say(o,'😳 I surrender!');
  if(s&&!o.in){enter(o,s);o.it=o.t=='Kidnapper'?1e9:5*SPM;o.jail=1}else o.stun=300}
 if(hs.includes(CALL.t))CALL.t=null}
function drive(e,x){const h=e.p[2],c={t:'Car',v:1,an:0,x:h.x,w:200,h:70,hp:400,mh:400,in:[],c:e.t=='Police'?'#1d3f9a':e.t=='Paramedic'?'#f4f4f4':'#e87a00',d:sg(x-h.x)||1,cd:0,a:0,cdw:0,s:1,ph:0,tt:0,tg:null,alt:hgt(h.x),ta:0,drag:1,pc:1,dest:x,dr:e,born:fr};Z.push(c);enter(e,c);e.it=1e9;e.cdr=fr+1500;snd(200,.4,'sawtooth',.06,.6)}
function carStep(){for(const c of[...Z])if(c.pc){const d=c.dr;
 if(!c.park){if(!d||!d.al||d.rm||d.in!==c){c.park=1;c.pk=fr}else{const dx=c.dest-c.x;c.d=sg(dx)||c.d;if(Math.abs(dx)<220){c.park=1;c.pk=fr;d.it=1}else c.x+=c.d*7}}
 c.alt=hgt(c.x);c.drag=1;
 if(c.park&&fr-c.pk>SPM){for(const o of c.in){o.in=0;place(o,c.x,-hgt(c.x)-40*o.sc)}c.in=[];const i=Z.indexOf(c);if(i>=0)Z.splice(i,1)}}}
/* only one police station answers each call: the nearest one */
function resp(t){if(!t.rs||t.rs.hp<=0||!Z.includes(t.rs)){const x=(t.p[2]||t.p[0]).x;t.rs=Z.filter(z=>z.t=='Police'&&z.hp>0).sort((a,b)=>Math.abs(a.x-x)-Math.abs(b.x-x))[0]||null}return t.rs}
function copAI(e){const h=e.p[2];if(!pre(e))return;const ok=o=>!e.st||resp(o)===e.st;
 if(e.t=='BombSquad'){const b=(CALL.b&&!CALL.b.rm&&(CALL.b.arm||!CALL.b.safe)&&ok(CALL.b))?CALL.b:E.find(o=>o.b&&!o.rm&&(o.arm||!o.safe)&&Math.abs(o.p[0].x-h.x)<700&&ok(o));
  if(b){const dx=b.p[0].x-h.x;if(Math.abs(dx)>600&&!(e.cdr>fr)){drive(e,b.p[0].x);return}e.dir=Math.abs(dx)>28?sg(dx):0;e.f=sg(dx)||e.f;e.fgt=1;if(Math.abs(dx)<34&&Math.abs(b.p[0].y-h.y)<120){b.arm=0;b.loop=0;b.safe=1;b.fuse=9999;rm(b);e.sw=14;say(e,'✂ Bomb defused!');snd(700,.2,'sine',.07,1.4);if(CALL.b===b)CALL.b=null}return}}
 else{const C=CALL.t,t=C&&C.al&&!C.rm&&!C.in&&!C.arr&&(C.t=='Kidnapper'||isFight(C))&&ok(C)?C:find(e,o=>!o.arr&&(o.t=='Kidnapper'||isFight(o))&&ok(o),700);
  if(t){const dx=t.p[2].x-h.x;if(Math.abs(dx)>600&&!(e.cdr>fr)){drive(e,t.p[2].x);return}e.dir=Math.abs(dx)>34?sg(dx):0;e.f=sg(dx)||e.f;e.fgt=1;if(Math.abs(dx)<=44&&Math.abs(t.p[2].y-h.y)<120){arrest(e,t);e.sw=14}return}}
 if(e.t=='BombSquad'&&e.st&&!e.st.rm&&e.st.hp>0){const dx=e.st.x-h.x;if(Math.abs(dx)<30){enter(e,e.st);e.it=1e9;return}e.dir=sg(dx);e.f=e.dir;return}
 wander(e);if(e.st&&!e.st.rm&&Math.abs(e.st.x-h.x)>900){e.dir=sg(e.st.x-h.x);e.f=e.dir}}
/* fat ragdoll, t-rex, slime, c4, heal */
let HEALT=-1e9;
AN['T-Rex']={hp:2000,sc:3.4,ws:.45,cs:1.1,rng:150,c:60,d:30,sight:1500};ANS['T-Rex']=['#4f8a3a','#3f7a2f','#2f5f22'];LNA['T-Rex']=['ROOOAAR!','🦖','GRAAAH!'];BMB.C4={f:0,R:170,d:130};
function stomp(e){const x=e.p[2].x,gy=-hgt(x);shake=Math.max(shake,14);snd(55,.4,'sawtooth',.14,.4);snd(110,.2,'square',.08,.5);
 for(let i=0;i<14;i++)G.push({x:x+rr(-70,70),y:gy-rr(0,6),vx:rr(-3,3),vy:rr(-6,-2),l:50,k:'o',r:rr(3,6),c:pk(['#765','#987','#654'])});G.push({x:x,y:gy-6,vx:0,vy:-1,l:40,k:'f',r:14,c:'#999'});
 for(const o of E){if(o===e||o.in||o.rm||!o.p||!o.p.length||o.sc>=2.5)continue;const d=Math.abs(o.p[0].x-x);if(d>750)continue;const f=1-d/750;
  if(o.k=='h'){if(!o.al)continue;o.stun=Math.max(o.stun,Math.round(30*f));dmg(o,1.5*f);for(const p of o.p)p.y-=7*f}else for(const p of o.p)p.y-=6*f}
 for(const z of Z){if(z.v||z.an||z.t=='Beast')continue;if(Math.abs(z.x-x)<z.w/2+350){z.hp-=3;if(R()<.35)crumble(z)}}}
function slimeStep(){let SL=null;for(const q of L)if(q.t=='Slime'){(SL||(SL=new Set())).add(((q.x/14|0)+500)*2000+((q.y/14|0)+500))}if(!SL)return;
 for(const e of E){if(e.in||e.rm||!e.p)continue;let hit=0;for(const p of e.p){const cx=(p.x/14|0)+500,cy=(p.y/14|0)+500;for(let a=-1;a<=1&&!hit;a++)for(let b=-1;b<=1;b++)if(SL.has((cx+a)*2000+cy+b)){hit=1;break}if(hit)break}
  if(!hit)continue;for(const p of e.p){p.px=p.x-(p.x-p.px)*.6;p.py=p.y-(p.y-p.py)*.6}
  if(e.k=='h'){e.sp*=.8;if(R()<.15){const p=pk(e.p);G.push({x:p.x,y:p.y,vx:0,vy:.5,l:90,k:'b',r:rr(1.5,3),c:'#b05cff'})}}}}
function xmStep(){slimeStep();mfPlaneStep();mfMisc();
 for(const e of E)if(e.k=='h'&&e.t==FAT&&e.al&&!e.in){const h=e.p[2],gnd=Math.max(e.p[8].y,e.p[10].y)+e.p[8].r>=-hgt(h.x)-10;
  if(e.dir&&gnd&&!(e.stun>0)){e.fst=(e.fst||0)+1;if(e.fst>=45){e.fst=0;stomp(e)}}else if(!e.dir)e.fst=Math.min(e.fst||0,20)}}
/* c4 remote */
function c4All(){const cs=E.filter(o=>o.k=='i'&&o.c4&&!o.rm);if(!cs.length){snd(200,.1,'square',.05,.8);return}snd(1200,.05,'square',.06,.7);
 const pos=cs.map(o=>({x:o.p[0].x,y:o.p[0].y}));for(const o of cs)rm(o);for(const q of pos)ex(q.x,q.y,BMB.C4.R,BMB.C4.d)}
const RMT=document.createElement('div');RMT.style.cssText='position:fixed;z-index:22;display:none;flex-direction:column;align-items:center;gap:6px;background:#1c1f26;color:#fff;border:2px solid #555;border-radius:14px;padding:10px 12px;font:13px system-ui;box-shadow:0 6px 20px #000a;touch-action:auto';
const rmT=document.createElement('div'),rmB=document.createElement('button'),rmX=document.createElement('button');
rmT.style.cssText='font-weight:bold';rmB.textContent='💥 DETONATE ALL';rmB.style.cssText='background:#d11;color:#fff;font:bold 15px system-ui;border:3px solid #600;border-radius:50%;width:96px;height:96px;line-height:1.15;padding:4px;touch-action:manipulation';
rmX.textContent='✖ Close';rmX.style.cssText='padding:4px 10px';
rmB.onclick=()=>{c4All();RMT.style.display='none'};rmX.onclick=()=>{RMT.style.display='none'};RMT.append(rmT,rmB,rmX);document.body.append(RMT);
const rmUp=()=>{const n=E.filter(o=>o.k=='i'&&o.c4&&!o.rm).length;rmT.textContent='📟 C4 Remote · '+n+' placed'};
function c4Remote(x,y){rmUp();RMT.style.display='flex';RMT.style.left=Math.max(4,Math.min(x-70,innerWidth-170))+'px';RMT.style.top=Math.max(70,Math.min(y-190,innerHeight-230))+'px'}
setInterval(()=>{if(RMT.style.display!='none')rmUp()},300);
/* fat ragdoll belly and t-rex head/tail */
const _dPx=drawP;drawP=function(e){
 if(e.t==TR&&e.al&&e.p&&!e.in){drawTRex(e);return}
 if(e.p&&!e.in&&(e.t==FAT||e.t==TR)){const z=cam.z,p=e.p,f=e.f||1;
  if(e.t==FAT){const a=p[1],b=p[2],cx=sx((a.x+b.x)/2),cy=sy((a.y+b.y)/2+2*e.sc),rx=15*e.sc*z,ry=17*e.sc*z;X.fillStyle=(e.ov&&e.ov.sh)||'#d8a23a';X.strokeStyle='#333';X.lineWidth=1.5*z;X.beginPath();X.ellipse(cx,cy,rx,ry,0,0,7);X.fill();X.stroke()}
  else{const hx=sx(p[2].x),hy=sy(p[2].y),Rr=p[0].r*z;X.save();X.strokeStyle='#4f8a3a';X.lineCap='round';X.lineWidth=Rr*1.5;X.beginPath();X.moveTo(hx,hy);X.quadraticCurveTo(hx-f*Rr*3,hy+Rr*.2+Math.sin(fr*.1)*Rr*.3,hx-f*Rr*6,hy-Rr*.6);X.stroke();X.restore()}}
 _dPx(e);
 if(e.t==TR&&e.p&&!e.in){const z=cam.z,f=e.f||1,Rr=e.p[0].r*z,hx=sx(e.p[0].x),hy=sy(e.p[0].y),open=e.trs>0?Rr*.55*(.5+.5*Math.sin(fr*.8)):Rr*.12,x0=f>0?hx:hx-2.6*Rr;
  X.save();X.fillStyle='#3a6e2b';X.beginPath();X.roundRect(x0,hy+.45*Rr+open*.4,2.5*Rr,.5*Rr,Rr*.2);X.fill();
  X.fillStyle='#4f8a3a';X.beginPath();X.roundRect(x0,hy-.55*Rr,2.6*Rr,1*Rr,Rr*.3);X.fill();
  X.fillStyle='#fff';for(let i=0;i<4;i++){const tx=hx+f*(.7*Rr+i*.5*Rr);X.beginPath();X.moveTo(tx-.12*Rr,hy+.45*Rr);X.lineTo(tx+.12*Rr,hy+.45*Rr);X.lineTo(tx,hy+.45*Rr+.3*Rr+open*.3);X.fill()}X.restore()}};
function drawTRex(e){const z=cam.z,p=e.p,f=e.f||1,k=z*e.sc*(e.s||1)*.9,hx=sx(p[2].x),hy=sy(p[2].y),gy=sy(Math.max(p[8].y,p[10].y)+p[8].r),L=Math.max(24,Math.min(70,(gy-hy)/k)),
 mv=Math.min(1,Math.abs(e.sp||0)/.25),ph=e.ph||0,open=e.trs>0?.28+.22*Math.sin(fr*.8):(e.stun>0?.4:.07),SK='#4f8a3a',DK='#3a6e2b',BL='#cfdc8e',OL='#1d3512',WH='#f4f1e6';
 X.save();X.translate(hx,hy);X.scale(f*k,k);X.lineJoin='round';X.lineCap='round';
 const cap=(ax,ay,bx,by,w,c)=>{X.strokeStyle=OL;X.lineWidth=w+1.8;X.beginPath();X.moveTo(ax,ay);X.lineTo(bx,by);X.stroke();X.strokeStyle=c;X.lineWidth=w;X.beginPath();X.moveTo(ax,ay);X.lineTo(bx,by);X.stroke()};
 const leg=(jx,phs,c)=>{const fx=jx+10*mv*Math.sin(phs),fy=L-Math.max(0,Math.cos(phs))*8*mv,kx=jx+(fx-jx)*.5+9,ky=fy*.5-2;cap(jx,0,kx,ky,13,c);cap(kx,ky,fx-2,fy-3,8,c);cap(fx-2,fy-3,fx+10,fy,5.5,c);X.fillStyle=WH;for(const d of[-3,0,3]){X.beginPath();X.arc(fx+12,fy-1+d*.5,1.1,0,7);X.fill()}};
 const sw=Math.sin(fr*.07)*2+Math.sin(ph)*2*mv;
 X.fillStyle=SK;X.strokeStyle=OL;X.lineWidth=.9;X.beginPath();X.moveTo(-12,-23);X.quadraticCurveTo(-42,-20+sw,-70,-19+sw*1.6);X.quadraticCurveTo(-42,-6+sw*.6,-12,-3);X.closePath();X.fill();X.stroke();
 leg(-5,ph+Math.PI,DK);
 X.fillStyle=SK;X.beginPath();X.ellipse(6,-11,27,16,-.12,0,7);X.fill();
 X.fillStyle=BL;X.beginPath();X.ellipse(9,-5,22,9,-.12,0,7);X.fill();
 X.strokeStyle=OL;X.lineWidth=.9;X.beginPath();X.ellipse(6,-11,27,16,-.12,0,7);X.stroke();
 leg(3,ph,SK);
 cap(21,-9,28,-2,3.4,SK);X.fillStyle=WH;X.beginPath();X.arc(29,-1,1.2,0,7);X.arc(27,0,1.2,0,7);X.fill();
 cap(24,-19,35,-33,15,SK);
 X.fillStyle=SK;X.strokeStyle=OL;X.lineWidth=.9;X.beginPath();X.moveTo(27,-39);X.lineTo(41,-44);X.quadraticCurveTo(58,-40,67,-31);X.lineTo(67,-26);X.lineTo(37,-22);X.lineTo(29,-27);X.closePath();X.fill();X.stroke();
 X.save();X.translate(36,-23);X.rotate(open);X.fillStyle=DK;X.beginPath();X.moveTo(0,0);X.lineTo(31,1);X.lineTo(31,5);X.lineTo(5,8);X.closePath();X.fill();X.stroke();X.fillStyle='#fff';for(let i=0;i<4;i++){const x=9+i*6;X.beginPath();X.moveTo(x,.8);X.lineTo(x+2.2,.9);X.lineTo(x+1.1,-3.2);X.closePath();X.fill()}X.restore();
 X.fillStyle='#fff';for(let i=0;i<5;i++){const x=40+i*5.2,y=-22.5-(x-37)*.1;X.beginPath();X.moveTo(x,y);X.lineTo(x+2.4,y-.2);X.lineTo(x+1.2,y+4);X.closePath();X.fill()}
 X.fillStyle='#ffd23a';X.beginPath();X.arc(47,-36,2.7,0,7);X.fill();X.fillStyle='#111';X.beginPath();X.arc(47.8,-36,1.1,0,7);X.fill();X.strokeStyle=OL;X.lineWidth=1.5;X.beginPath();X.moveTo(42,-40.5);X.lineTo(51,-38.2);X.stroke();
 X.fillStyle=OL;X.beginPath();X.arc(63,-32,.9,0,7);X.fill();
 X.restore();
 if(e.hp<e.mh){const w=60*z,x=hx+f*32*k,y=hy-56*k;X.fillStyle='#400';X.fillRect(x-w/2,y,w,4*z);X.fillStyle='#3d3';X.fillRect(x-w/2,y,w*Math.max(0,e.hp/e.mh),4*z)}}
/* t-rex */
function trAI(e){const h=e.p[2];if(!pre(e))return;e.ch=0;if(e.acd>0)e.acd--;
 if(e.trs>0){const t=e.tg;if(!t||t.rm||t.in){e.trs=0;e.tg=0;e.acd=120;return}
  e.dir=0;e.ch=1;e.trs--;const c=90-e.trs,A=e.sc*10,k0=e.sc*.9,mx=h.x+e.f*52*k0+Math.sin(c*.8)*A*1.2,my=h.y-24*k0+Math.cos(c*1.1)*A*.9-A*.4,q=t.p[1];
  q.x=q.px=mx;q.y=q.py=my;if(t.al){t.stun=Math.max(t.stun,8);t.foe=0;t.go=0;t.dir=0}
  h.x+=Math.sin(c*.8)*1.5;shake=Math.max(shake,5);
  if(c%12==6){if(t.al){hurt(t,9,q,e.f*3,-2);say(t,pk(['AAAGH!','Put me down!','HELP!','NOOO!']))}blood(q.x,q.y,10,e.f*2,-2);snd(rr(80,140),.1,'sawtooth',.07,.5)}
  if(e.trs==0){const vx=e.f*20+rr(-3,3),vy=-16;for(const p of t.p){p.px=p.x-vx;p.py=p.y-vy}if(t.al){hurt(t,20,q,e.f*4,-4);t.stun=Math.max(t.stun,70);say(t,'AAAAAAH!')}e.sw=14;e.tg=0;e.acd=150;snd(70,.5,'sawtooth',.12,.4);shake=Math.max(shake,8)}
  return}
 const T=find(e,o=>!foeOf(o)&&o.t!=TR&&o.t!=AM&&!(AN[o.t]&&AN[o.t].sea)&&!E.some(s=>s.t==TR&&s.trs>0&&s.tg===o),AN[TR].sight*RK(e));
 if(T){const dx=T.p[2].x-h.x,dy=T.p[2].y-h.y,rc=e.sc*38;e.f=sg(dx)||e.f;e.aim=e.f>0?0:Math.PI;e.ch=1;e.dir=Math.abs(dx)>rc*.7?e.f:0;
  if(Math.abs(dx)<rc&&Math.abs(dy)<e.sc*80&&zReach(e,T,1.5)&&e.acd<=0){e.trs=90;e.tg=T;e.dir=0;hurt(T,35,T.p[1],e.f*4,-3);blood(T.p[1].x,T.p[1].y,30);snd(70,.3,'sawtooth',.12,.4);say(T,'AAAGH!');say(e,'🦖 ROOOAAR!');shake=Math.max(shake,8)}}
 else{wander(e);e.aim=e.f>0?0:Math.PI;if(R()<.004){say(e,pk(LNA[TR]));snd(70,.6,'sawtooth',.1,.5)}}}
/* anti monster */
function amRip(e,t){if(t.imm||!t.al)return;const a=t.p[1],b=t.p[2];cutk(t,'1-2');a.y-=10;b.y+=4;blood(a.x,a.y,60,0,-3);organs(a.x,a.y,10);t.hp=0;die(t);say(t,'NOOO!');say(e,pk(['💥 Torn in half!','No more monsters.','Rest in pieces.']));shake=Math.max(shake,6);snd(90,.3,'sawtooth',.1,.4)}
function amAI(e){const h=e.p[2];if(!pre(e))return;
 if(e.ag>0){const t=e.tg;if(!t||t.rm||!t.al||t.in||!E.includes(t)){e.ag=0;e.tg=0;return}
  e.dir=0;e.f=sg(t.p[2].x-h.x)||e.f;e.aim=e.f>0?0:Math.PI;e.ag--;
  t.stun=Math.max(t.stun,8);t.foe=0;t.go=0;t.dir=0;
  const hd=t.p[1],q=e.p[6];hd.x=hd.px=q.x+e.f*6;hd.y=hd.py=q.y-4;
  h.x+=Math.sin(e.ag*.7)*1.6;e.p[0].y+=Math.sin(e.ag*.9)*1.2;
  if(e.ag==100||e.ag==70||e.ag==40){e.sw=14;hurt(t,70,hd,e.f*6,-3);blood(hd.x,hd.y,14,e.f*3,-2);shake=Math.max(shake,4);snd(110,.1,'square',.09,.5);if(t.al)say(t,pk(['AAARGH!','Stop!','Nooo!']))}
  if(e.ag==0){amRip(e,t);e.tg=0}
  return}
 const T=find(e,o=>MON(o)&&o.t!=AM&&!o.imm&&!E.some(s=>s.t==AM&&s!==e&&s.ag>0&&s.tg===o),2600);
 if(T){const dx=T.p[2].x-h.x,dy=T.p[2].y-h.y,rc=90*RK(e);e.f=sg(dx)||e.f;e.aim=e.f>0?0:Math.PI;e.dir=Math.abs(dx)>rc*.6?e.f:0;
  if(Math.abs(dx)<rc&&Math.abs(dy)<220*RK(e)){e.ag=150;e.tg=T;e.dir=0;say(e,pk(['🛡 Got you!','Monsters die today.','Come here, beast.']));say(T,'😱');shake=Math.max(shake,3)}}
 else{wander(e);e.aim=e.f>0?0:Math.PI;if(R()<.003)say(e,pk(['🛡 I hunt monsters.','Where are they?','Stay behind me.']))}}
/* element bender */
function benderAI(e){const h=e.p[2];if(!pre(e))return 1;const t=find(e,MON,1500),T=t?null:Z.find(z=>z.t=='Beast'&&z.hp>0&&Math.abs(z.x-h.x)<2500);if(!t&&!T)return 0;
 const tx=t?t.p[2].x:T.x,dx=tx-h.x,d=Math.abs(dx);e.f=sg(dx)||e.f;e.aim=e.f>0?0:Math.PI;if(d>650)e.dir=e.f;else if(d<260)e.dir=-e.f;
 if(--e.bc<=0&&d<900){const k=pk(['fire','tornado','quake','tsunami']);e.bc=rr(150,260);e.sw=16;
  if(k=='fire')FX.push({k,o:e,l:100,d:e.f});if(k=='quake')FX.push({k,x:tx,l:90});if(k=='tornado')TN.push({x:tx+rr(-200,200),l:420,v:0,tg:t,T});if(k=='tsunami')TSU.push({x:h.x+e.f*120,d:e.f,l:240});
  say(e,{fire:'🔥 Fire!',tornado:'🌪 Tornado!',quake:'🌍 Earthquake!',tsunami:'🌊 Tsunami!'}[k]);snd(120,.5,'sawtooth',.08,.5)}
 return 1}
function fx(){for(const f of FX){f.l--;
  if(f.k=='fire'){const o=f.o;if(!o.al||o.rm||o.in){f.l=0;continue}const q=o.p[6];for(let i=0;i<3;i++)G.push({x:q.x+f.d*rr(0,20),y:q.y+rr(-6,6),vx:f.d*rr(5,11),vy:rr(-1.2,.8),l:rr(25,40),k:'f',r:rr(6,12),c:pk(['#f80','#fc2','#f40'])});
   for(const m of E)if(MON(m)){const dx=(m.p[2].x-q.x)*f.d;if(dx>0&&dx<420&&Math.abs(m.p[2].y-q.y)<160){dmg(m,.9);m.burn=Math.max(m.burn||0,90)}}
   for(const z of Z)if(z.t=='Beast'&&z.hp>0&&(z.x-q.x)*f.d>0&&Math.abs(z.x-q.x)<1500)z.hp-=3}
  else{shake=Math.max(shake,10);if(f.l%6==0)for(let i=0;i<4;i++)G.push({x:f.x+rr(-500,500),y:-hgt(f.x)-rr(0,10),vx:rr(-2,2),vy:rr(-5,-2),l:50,k:'o',r:rr(3,6),c:'#765'});
   for(const m of E)if(MON(m)&&Math.abs(m.p[2].x-f.x)<900){m.stun=Math.max(m.stun,8);dmg(m,.45);for(const q of m.p)q.y-=.3}
   for(const z of Z)if(z.t=='Beast'&&z.hp>0&&Math.abs(z.x-f.x)<2000)z.hp-=2}}
 FX=FX.filter(f=>f.l>0);
 for(const w of TN){w.l--;const tg=w.tg&&w.tg.al&&!w.tg.rm?w.tg.p[2].x:w.T&&w.T.hp>0?w.T.x:w.x;w.v+=(sg(tg-w.x)*2.2-w.v)*.05;w.x+=w.v;
  for(const m of E)if(MON(m)){const dx=w.x-m.p[2].x;if(Math.abs(dx)<300){for(const q of m.p){q.x+=dx*.03;q.y-=1.6}dmg(m,.5)}}
  if(w.T&&w.T.hp>0&&Math.abs(w.T.x-w.x)<900)w.T.hp-=2.5;if(w.l%60==0)snd(70,.8,'sawtooth',.06,.8)}
 TN=TN.filter(w=>w.l>0);
 for(const w of TSU){w.l--;w.x+=w.d*9;for(const m of E)if(MON(m)&&Math.abs(m.p[2].x-w.x)<170){for(const q of m.p){q.x+=w.d*7;q.y-=.8}dmg(m,.7);m.stun=Math.max(m.stun,6)}
  for(const z of Z)if(z.t=='Beast'&&z.hp>0&&Math.abs(z.x-w.x)<900)z.hp-=2}
 TSU=TSU.filter(w=>w.l>0)}
/* radio reactions */
const _rd=rdSpeak;rdSpeak=function(txt,cap,pi,vi){_rd(txt,cap,pi,vi);if(cap.startsWith('📰')&&RD.r)react(txt,RD.r)};
function react(txt,r){const T=txt.toLowerCase();if(!/still life|tornado|cover|monster|shadow|titan|infected|kidnapper|nuclear|nuke|explosives|blizzard|thunderstorm|wind warning|creature|armed|umbrella|slippery|fog|radiation|mafia|shots fired/.test(T))return;
 const m=/radiation/.test(T)?'Radio says radiation! Stay away from the blast zone!':/mafia|shots fired/.test(T)?'Radio says the mafia is out there! Hiding!':/still life/.test(T)?'Radio says stay in a group! Never be alone!':/kidnapper|alone/.test(T)?'Radio says stay safe, kidnapper!':/umbrella|slippery|fog/.test(T)?'Radio says be careful out here...':'The radio warned of danger! Hiding!';
 for(const e of E)if(HUM(e)&&e.t=='Human'&&!e.z&&!e.foe&&!e.team&&Math.abs(e.p[2].x-r.p[0].x)<2600&&R()<.8){say(e,m);visit(e);e.rh=fr+2*SPM}}
/* hospital + police drawing */
const _dz=drawZ;drawZ=function(Z0){if(Z0.t!='Hospital'&&Z0.t!='Police'){_dz(Z0);return}
 const k=cam.z,x=sx(Z0.x),y=sy(-zb(Z0)),w=Z0.w,h=Z0.h,H=Z0.t=='Hospital',r=(a,b,c,d,col)=>{X.fillStyle=col;X.fillRect(x+a*k,y+b*k,c*k,d*k)};
 r(-w/2,-h,w,h,H?'#f2f5f7':'#7d8fb8');r(-w/2-6,-h-10,w+12,12,H?'#c9d3d9':'#4a5c8a');r(-18,-48,36,48,'#456');
 for(let i=0;i<3;i++)r(-w/2+14+i*((w-70)/2),-h+30,22,24,'#bde');
 if(H){r(-4,-h+4,8,22,'#d22');r(-11,-h+11,22,8,'#d22')}else{r(-w/2,-h+62,w,7,'#fff');r(-8,-h-22,16,12,fr%30<15?'#e22':'#25f')}
 X.fillStyle='#223';X.font='bold '+Math.max(8,11*k)+'px system-ui';X.textAlign='center';X.fillText(H?'HOSPITAL':'POLICE',x,y-(h-52)*k)};
/* overlay drawing */
const _dr=draw;draw=function(){if(NOSHK)shake=0;_dr();D3e();xdraw()};
function ghost(e){const k=e.bk,pr=1-e.bt/(e.bt0||1),h=e.p[2],f=e.f||1,z=cam.z,
 D={Neighborhood:[3,800,740,1050],City:[4,620,1800,800],Car:[1,120,56,0],Robot:[1,30,58,0],Sentry:[1,26,40,0],Hospital:[1,240,130,0],Police:[1,220,110,0],Base:[1,260,120,0]}[k];if(!D)return;
 const x0=h.x+f*(k=='Neighborhood'||k=='City'?900:k=='Car'?600:140);
 for(let i=0;i<D[0];i++){const x=x0+f*i*D[3],b=-hgt(x),L=sx(x-D[1]/2),W2=D[1]*z,Ht=D[2]*pr*z,B=sy(b);
  X.setLineDash([8,6]);X.strokeStyle='#8a6a3a';X.lineWidth=Math.max(1,2*z);X.strokeRect(L,B-D[2]*z,W2,D[2]*z);X.setLineDash([]);
  X.fillStyle='rgba(225,170,70,.4)';X.fillRect(L,B-Ht,W2,Ht);X.strokeStyle='#c8892a';X.strokeRect(L,B-Ht,W2,Ht);
  X.beginPath();for(let q=0;q<Ht;q+=40*z){X.moveTo(L,B-q);X.lineTo(L+W2,B-q-20*z)}X.stroke()}
 X.fillStyle='#fff';X.strokeStyle='#000';X.lineWidth=3;X.font='bold 13px system-ui';X.textAlign='center';const t='🔨 '+k+' '+(pr*100|0)+'%',ty=sy(-hgt(x0)-D[2])-8;X.strokeText(t,sx(x0),ty);X.fillText(t,sx(x0),ty)}
function xdraw(){const z=cam.z;radDraw();dragDraw();
 for(const c of Z)if(c.pc&&!c.park){const x=sx(c.x),y=sy(-(c.alt||0)-62),a=fr%20<10;X.fillStyle=a?'#e22':'#25f';X.fillRect(x-14*z,y,12*z,6*z);X.fillStyle=a?'#25f':'#e22';X.fillRect(x+2*z,y,12*z,6*z)}
 for(const e of E)if(e.t=='Builder'&&e.al&&!e.in&&e.bt>0&&e.bk)ghost(e);
 for(const e of E){if(e.k!='h'||e.in||!e.al)continue;const s=e.sc*e.s,hd=e.p[0],hx=sx(hd.x),hy_=sy(hd.y),r=9*s*z;
  if(e.t=='Human'){if(e.g=='f'){X.strokeStyle=e.hair||'#732';X.lineWidth=3*s*z;X.beginPath();X.moveTo(hx-r*.8,hy_);X.lineTo(hx-r*.95,hy_+r*2.1);X.moveTo(hx+r*.8,hy_);X.lineTo(hx+r*.95,hy_+r*2.1);X.stroke();X.fillStyle='#f5a';X.beginPath();X.ellipse(hx+r*.6,hy_-r*.9,r*.5,r*.35,.4,0,7);X.fill()}
   if(e.preg){const a=e.p[1],b=e.p[2];X.fillStyle='#f0c6a0';X.beginPath();X.arc((a.x+b.x)/2*0+sx((a.x+b.x)/2)+(e.f||1)*5*s*z,sy((a.y+b.y)/2+4*s),6*s*z,0,7);X.fill()}
   if(e.pt&&e.g=='m'&&e.pt.al&&!e.pt.in){const g=e.pt,d=hy(hd.x-g.p[0].x,hd.y-g.p[0].y);{const h1=e.p[6],h2=g.p[4];X.strokeStyle='#f0c6a0';X.lineWidth=3*z;X.beginPath();X.moveTo(sx(h1.x),sy(h1.y));X.lineTo(sx(h2.x),sy(h2.y));X.stroke();X.font=14*z+'px system-ui';X.textAlign='center';X.fillText('💕',(hx+sx(g.p[0].x))/2,hy_-24*z-Math.sin(fr*.1)*3*z)}}}
  else if(e.t=='Police'||e.t=='BombSquad'){X.fillStyle=e.t=='Police'?'#1d3f9a':'#e87a00';X.beginPath();X.arc(hx,hy_-r*.1,r*1.1,Math.PI,2*Math.PI);X.fill();X.fillRect(hx-r*1.2,hy_-r*.15,r*2.4,r*.25)}
  else if(e.t=='Mafia'&&!e.z){X.fillStyle='#111';X.fillRect(hx-r*1.6,hy_-r*.62,r*3.2,r*.3);X.fillRect(hx-r*.95,hy_-r*1.55,r*1.9,r*1);X.fillStyle='#b22';X.fillRect(hx-r*.95,hy_-r*.95,r*1.9,r*.22);X.font='bold '+(11*z)+'px system-ui';X.textAlign='center';X.lineWidth=3;X.strokeStyle='#fff';const lb='🕴 mafia $'+(MF.wallet|0);X.strokeText(lb,hx,hy_-r*1.7-4*z);X.fillStyle='#222';X.fillText(lb,hx,hy_-r*1.7-4*z)}
  else if(e.t==EB){X.strokeStyle='rgba(160,90,255,.5)';X.lineWidth=3*z;X.beginPath();X.arc(sx(e.p[1].x),sy(e.p[1].y+10*s),(30+Math.sin(fr*.2)*4)*s*z,0,7);X.stroke()}}
 for(const w of TN)for(let i=0;i<14;i++){X.fillStyle='rgba(70,70,80,'+(.55-i*.03)+')';X.beginPath();X.ellipse(sx(w.x+Math.sin(fr*.12+i*.6)*i*4),sy(-hgt(w.x)-i*70),(14+i*13)*z,16*z,0,0,7);X.fill()}
 for(const w of TSU){const x=sx(w.x),y=sy(-hgt(w.x)),d=w.d;X.fillStyle='rgba(40,150,230,.8)';X.beginPath();X.moveTo(x-d*200*z,y);X.quadraticCurveTo(x-d*60*z,y-80*z,x+d*40*z,y-280*z);X.quadraticCurveTo(x+d*170*z,y-250*z,x+d*130*z,y-150*z);X.lineTo(x+d*190*z,y);X.closePath();X.fill();X.fillStyle='#fff';for(let i=0;i<5;i++){X.beginPath();X.arc(x+d*(40+i*22)*z,y-(270-i*28)*z,9*z,0,7);X.fill()}}
 if(DNON&&mapI!=3){const p=Math.sin(fr/9600*6.2832),dk=Math.max(0,Math.min(1,-p*1.6))*.6;if(dk>.01){X.setTransform(1,0,0,1,0,0);X.fillStyle='rgba(8,12,45,'+dk+')';X.fillRect(0,0,W,H);X.fillStyle='rgba(255,255,255,'+dk*1.2+')';for(let i=0;i<50;i++)X.fillRect((i*137)%W,(i*71)%(H*.5),2,2)}}}

/* ===== ADD-ON: REAL 3D MODE (WebGL scene, depth axis for every body, z-aware fighting) ===== */
function D3b(){}function D3e(){}
(function(){
const ZD=1e5,ZS=1500;
Object.assign(T3,{on:0,orb:0,yaw:0,pitch:.3,fz:0,pd:0,uz:0,sz:0,exz:0,exz0:null,cx:-1e9,cy:-1e9});
const CC=new Map();
function rgb(c){let v=CC.get(c);if(v)return v;let r=200,g=200,b=200;if(typeof c=='string'){if(c[0]=='#'){if(c.length==4){r=parseInt(c[1]+c[1],16);g=parseInt(c[2]+c[2],16);b=parseInt(c[3]+c[3],16)}else{r=parseInt(c.slice(1,3),16);g=parseInt(c.slice(3,5),16);b=parseInt(c.slice(5,7),16)}}else{const m=c.match(/[\d.]+/g);if(m&&m.length>2){r=+m[0];g=+m[1];b=+m[2]}}}
 if(!(r>=0))r=200;if(!(g>=0))g=200;if(!(b>=0))b=200;v=[r,g,b];CC.set(c,v);return v}
const dk=(c,f)=>[c[0]*f,c[1]*f,c[2]*f];
function Mesh(n){return{n:0,max:n,P:new Float32Array(n*3),N:new Int8Array(n*4),C:new Uint8Array(n*4)}}
let M=null,MO=null,MA=null;
function vt(x,y,z,nx,ny,nz,c,a){const i=M.n++;let o=i*3;M.P[o]=x;M.P[o+1]=y;M.P[o+2]=z;o=i*4;M.N[o]=nx*127;M.N[o+1]=ny*127;M.N[o+2]=nz*127;M.C[o]=c[0];M.C[o+1]=c[1];M.C[o+2]=c[2];M.C[o+3]=a}
function tri(ax,ay,az,bx,by,bz,cx,cy,cz,nx,ny,nz,c,a){if(M.n+3>M.max)return;vt(ax,ay,az,nx,ny,nz,c,a);vt(bx,by,bz,nx,ny,nz,c,a);vt(cx,cy,cz,nx,ny,nz,c,a)}
function quad(ax,ay,az,bx,by,bz,cx,cy,cz,dx,dy,dz,nx,ny,nz,c,a){tri(ax,ay,az,bx,by,bz,cx,cy,cz,nx,ny,nz,c,a);tri(ax,ay,az,cx,cy,cz,dx,dy,dz,nx,ny,nz,c,a)}
function box(cx,cy,cz,hx,hy,hz,rz,c,a){if(M.n+36>M.max)return;if(a==null)a=255;const co=Math.cos(rz),si=Math.sin(rz);
 const ax=cx-hx*co+hy*si,ay=cy-hx*si-hy*co,bx=cx+hx*co+hy*si,by=cy+hx*si-hy*co,dx=cx+hx*co-hy*si,dy=cy+hx*si+hy*co,ex=cx-hx*co-hy*si,ey=cy-hx*si+hy*co,z0=cz-hz,z1=cz+hz;
 quad(ax,ay,z0,bx,by,z0,dx,dy,z0,ex,ey,z0,0,0,-1,c,a);quad(ax,ay,z1,bx,by,z1,dx,dy,z1,ex,ey,z1,0,0,1,c,a);
 quad(ax,ay,z0,bx,by,z0,bx,by,z1,ax,ay,z1,si,-co,0,c,a);quad(ex,ey,z0,dx,dy,z0,dx,dy,z1,ex,ey,z1,-si,co,0,c,a);
 quad(ax,ay,z0,ex,ey,z0,ex,ey,z1,ax,ay,z1,-co,-si,0,c,a);quad(bx,by,z0,dx,dy,z0,dx,dy,z1,bx,by,z1,co,si,0,c,a)}
const SPH=[];function mkSph(sl,st){const a=[],P=(i,j)=>{const th=i/sl*Math.PI*2,ph=j/st*Math.PI;return[Math.sin(ph)*Math.cos(th),Math.cos(ph),Math.sin(ph)*Math.sin(th)]};
 for(let j=0;j<st;j++)for(let i=0;i<sl;i++){const p00=P(i,j),p10=P(i+1,j),p01=P(i,j+1),p11=P(i+1,j+1);if(j>0)a.push(...p00,...p10,...p11);if(j<st-1)a.push(...p00,...p11,...p01)}return new Float32Array(a)}
SPH[0]=mkSph(10,7);SPH[1]=mkSph(7,5);SPH[2]=mkSph(5,4);
function sph(cx,cy,cz,rx,ry,rz,c,a,lod){const u=SPH[lod||0],n=u.length/3;if(M.n+n>M.max)return;if(a==null)a=255;for(let i=0;i<u.length;i+=3)vt(cx+u[i]*rx,cy+u[i+1]*ry,cz+u[i+2]*rz,u[i],u[i+1],u[i+2],c,a)}
function cyl(ax,ay,az,bx,by,bz,r0,r1,c,a,seg){seg=seg||8;if(M.n+seg*6>M.max)return;if(a==null)a=255;
 let dx=bx-ax,dy=by-ay,dz=bz-az;const L=Math.hypot(dx,dy,dz)||1e-6;dx/=L;dy/=L;dz/=L;let ux,uy,uz;
 if(Math.abs(dy)<.9){ux=-dz;uy=0;uz=dx}else{ux=0;uy=dz;uz=-dy}const ul=Math.hypot(ux,uy,uz)||1;ux/=ul;uy/=ul;uz/=ul;
 const vx=dy*uz-dz*uy,vy=dz*ux-dx*uz,vz=dx*uy-dy*ux;
 for(let k=0;k<seg;k++){const p0=k/seg*6.2832,p1=(k+1)/seg*6.2832,c0=Math.cos(p0),s0=Math.sin(p0),c1=Math.cos(p1),s1=Math.sin(p1);
  const n0x=ux*c0+vx*s0,n0y=uy*c0+vy*s0,n0z=uz*c0+vz*s0,n1x=ux*c1+vx*s1,n1y=uy*c1+vy*s1,n1z=uz*c1+vz*s1;
  const A0x=ax+n0x*r0,A0y=ay+n0y*r0,A0z=az+n0z*r0,A1x=ax+n1x*r0,A1y=ay+n1y*r0,A1z=az+n1z*r0,B0x=bx+n0x*r1,B0y=by+n0y*r1,B0z=bz+n0z*r1,B1x=bx+n1x*r1,B1y=by+n1y*r1,B1z=bz+n1z*r1;
  vt(A0x,A0y,A0z,n0x,n0y,n0z,c,a);vt(A1x,A1y,A1z,n1x,n1y,n1z,c,a);vt(B1x,B1y,B1z,n1x,n1y,n1z,c,a);
  vt(A0x,A0y,A0z,n0x,n0y,n0z,c,a);vt(B1x,B1y,B1z,n1x,n1y,n1z,c,a);vt(B0x,B0y,B0z,n0x,n0y,n0z,c,a)}}
function disk(cx,cy,cz,rx,rz,c,a,seg){seg=seg||10;if(M.n+seg*3>M.max)return;for(let k=0;k<seg;k++){const p0=k/seg*6.2832,p1=(k+1)/seg*6.2832;tri(cx,cy,cz,cx+Math.cos(p0)*rx,cy,cz+Math.sin(p0)*rz,cx+Math.cos(p1)*rx,cy,cz+Math.sin(p1)*rz,0,1,0,c,a)}}
function prism(x0,x1,yb,yt,xt,z0,z1,c){ // triangle in xy: (x0,yb),(x1,yb),(xt,yt), extruded z
 tri(x0,yb,z0,x1,yb,z0,xt,yt,z0,0,0,-1,c,255);tri(x0,yb,z1,x1,yb,z1,xt,yt,z1,0,0,1,c,255);
 quad(x0,yb,z0,x1,yb,z0,x1,yb,z1,x0,yb,z1,0,-1,0,c,255);
 const sx_=xt==x1?x0:x1,sl=Math.hypot(yt-yb,xt-sx_)||1,nx=(yt-yb)/sl*(xt==x1?-1:1),ny=Math.abs(xt-sx_)/sl;
 quad(sx_,yb,z0,xt,yt,z0,xt,yt,z1,sx_,yb,z1,nx,ny,0,c,255);
 quad(xt,yb,z0,xt,yt,z0,xt,yt,z1,xt,yb,z1,xt==x1?1:-1,0,0,c,255)}
// camera
const CM={};
const FP={pc:null,ya:0,off:0,po:0};
function fpv(){if(!T3.on||!PC||!PC.p||!PC.al||PC.in||!PC.p[0]){FP.pc=null;return null}
 if(FP.pc!==PC){FP.pc=PC;FP.off=0;FP.po=0;FP.ya=PC.f<0?Math.PI/2:-Math.PI/2}
 const tg=(PC.f<0?Math.PI/2:-Math.PI/2)+FP.off;let d=tg-FP.ya;d=Math.atan2(Math.sin(d),Math.cos(d));FP.ya+=d*.12;
 const h=PC.p[0];return{x:h.x+(PC.f<0?-8:8),y:-h.y,z:PC.ez||0,yw:FP.ya,pt:Math.max(-1.2,Math.min(1.2,FP.po))}}
function cam3(){const FV=fpv(),f=H*.85,d0=f/cam.z,yw=FV?FV.yw:T3.yaw,pt=FV?FV.pt:T3.pitch,cp=Math.cos(pt),sp=Math.sin(pt),cy_=Math.cos(yw),sy_=Math.sin(yw);
 const Fx=FV?FV.x:cam.x,Fy=FV?FV.y:-cam.y,Fz=FV?FV.z:T3.fz,dx=-sy_*cp,dy=-sp,dz=cy_*cp,rl=Math.hypot(dz,dx)||1,rx=dz/rl,rz=-dx/rl;
 const ux=dy*rz,uy=dz*rx-dx*rz,uz=-dy*rx;
 Object.assign(CM,{f,d0,dx,dy,dz,rx,ry:0,rz,ux,uy,uz,Cx:FV?Fx:Fx-dx*d0,Cy:FV?Fy:Fy-dy*d0,Cz:FV?Fz:Fz-dz*d0,near:FV?3:Math.max(4,d0*.03),far:Math.max(9000,d0*30)+5000});return CM}
function proj(x,y,z){const P=-y,rx=x-CM.Cx,ry=P-CM.Cy,rz=z-CM.Cz,zc=rx*CM.dx+ry*CM.dy+rz*CM.dz;if(zc<1)return null;
 const xc=rx*CM.rx+rz*CM.rz,yc=rx*CM.ux+ry*CM.uy+rz*CM.uz;return[W/2+xc/zc*CM.f,H/2-yc/zc*CM.f,CM.f/zc,zc]}
T3.proj=proj;
T3.unp=function(px,py){if(!CM.f)cam3();const k=px-W/2,l=H/2-py,f=CM.f,
 rx_=CM.dx+CM.rx*k/f+CM.ux*l/f,ry_=CM.dy+CM.uy*l/f,rz_=CM.dz+CM.rz*k/f+CM.uz*l/f;
 let t=T3.pd||CM.d0,hit=0;
 /* tap-to-spawn fix: when placing, shoot the ray at the ground (or water surface) instead of a camera-facing plane */
 if(T3.gnd&&!T3.pd&&ry_<-1e-5){const G=x=>MP.w?-WL:hgt(x),F=q=>CM.Cy+ry_*q-G(CM.Cx+rx_*q);
  let a=CM.near,fa=F(a);
  if(fa>0){let st=Math.max(4,CM.d0*.01),b=a,fb=fa,fd=0;
   for(let i=0;i<500&&b<CM.far;i++){a=b;fa=fb;b=a+st;st*=1.03;fb=F(b);if(fb<=0){fd=1;break}}
   if(fd){for(let i=0;i<24;i++){const m=(a+b)/2;if(F(m)>0)a=m;else b=m}t=(a+b)/2;hit=1}}}
 const X_=CM.Cx+rx_*t,Y_=CM.Cy+ry_*t+(hit?6:0),Z_=CM.Cz+rz_*t,zc=Math.max(-ZD,Math.min(ZD,Z_));
 if(T3.gnd){T3.gt=Date.now();T3.uz=zc;T3.sz=zc}else if(!(Date.now()-(T3.gt||0)<300)){T3.uz=zc;T3.sz=zc}
 return{x:X_,y:-Y_,z:Z_}};
T3.grab=function(){if(!CM.f)cam3();let b=null,bd=1e9;
 for(const e of E){if(e.rm||e.in)continue;for(const p of e.p){const q=proj(p.x,p.y,e.ez||0);if(!q)continue;const d=Math.hypot(q[0]-T3.cx,q[1]-T3.cy),thr=Math.max(22,(p.r*HB(e)*(e.sc||1)+14)*q[2]),sc_=d/thr+q[3]/CM.far*.8;if(d<thr&&sc_<bd){bd=sc_;b={e,p,zc:q[3]}}}}
 if(b)T3.pd=b.zc;return b};
T3.pan=function(dx,dy,b){if(fpv()){FP.off-=dx*.008;FP.po+=dy*.006;return}if(T3.orb||b==2){T3.yaw-=dx*.008;T3.pitch=Math.max(-.1,Math.min(1.5,T3.pitch+dy*.006));T3.sync();return}
 const k=1/cam.z;cam.x+=k*(-CM.rx*dx+CM.ux*dy);cam.y-=k*(CM.uy*dy);T3.fz=Math.max(-ZD,Math.min(ZD,T3.fz+k*(-CM.rz*dx+CM.uz*dy)))};
T3.zt=(a,b)=>40+14*((a.sc||1)*HB(a)+(b.sc||1)*HB(b));
T3.bz=b=>b.ez!=null?b.ez:(b.o&&b.o.ez!=null?b.o.ez:T3.sz);
T3.zNear=function(x,y){let bd=100,r=null;for(const e of E){if(e.ez==null||e.rm)continue;if(Math.abs(e.ez-T3.sz)>140)continue;const p=e.p[0],d=Math.hypot(p.x-x,p.y-y);if(d<bd){bd=d;r=e.ez}}return r==null?T3.sz:r};
T3.exzFor=function(x,y){let bd=80,r=null;for(const e of E){if(e.ez==null)continue;const p=e.p[0],d=Math.hypot(p.x-x,p.y-y);if(d<bd){bd=d;r=e.ez}}return r==null?T3.sz:r};
// ---- z dynamics ----
const cl=(v,a,b)=>Math.max(a,Math.min(b,v)),snap=v=>st.build?Math.round(v/20)*20:v;
T3.pre=function(){
 for(const e of E){if(e.rm)continue;if(e.ez==null){e.ez=cl(snap(T3.zNear(e.p[0].x,e.p[0].y)),-ZD,ZD);e.evz=0;e.zh=e.ez}}
 for(const z of Z)if(z.ez==null)z.ez=cl(snap(T3.sz),-ZD,ZD);
 for(const b of SB)if(b.ez==null){b.ez=cl(snap(T3.sz),-ZD,ZD);b.dz=100}
 for(const q of PN)if(q.ez==null)q.ez=0;
 if(st.build)return;
 const hs=[];
 for(const e of E){if(e.rm||e.in)continue;const drag=gd2&&gd2.e===e;
  if(e.k=='h'&&e.al&&!e.comp&&!(e.stun>0)&&!drag){let tz,sp;const t=e._ft;
   if(t&&!t.rm&&t.al&&t.ez!=null){tz=t.ez;sp=3.5}else{if(e.zw==null||--e.zw<=0){e.zw=120+R()*300|0;e.zh=e.ez;e.zt=e.zh+rr(-1500,1500)}tz=e.zt;sp=1}
   e._ft=null;const vd=cl((tz-e.ez)*.04,-sp,sp);e.evz+=(vd-e.evz)*.15;hs.push(e)}
  else{e.evz*=.9;e._ft=null}
  if(!drag){e.ez=cl(e.ez+e.evz,-ZD,ZD)}}
 hs.sort((a,b)=>a.p[2].x-b.p[2].x);
 for(let i=0;i<hs.length;i++){const a=hs[i];for(let j=i+1;j<hs.length;j++){const b=hs[j];if(b.p[2].x-a.p[2].x>30)break;const dz=b.ez-a.ez,ad=Math.abs(dz);if(ad<22){const s=(22-ad)*.03*(dz>0?1:dz<0?-1:(R()<.5?1:-1));a.evz-=s;b.evz+=s}}}};
T3.post=function(){
 for(const b of B)if(b.ez==null)b.ez=T3.bz(b);
 for(const q of G)if(q.ez==null)q.ez=cl(T3.zNear(q.x,q.y)+rr(-14,14),-ZD,ZD);
 for(const q of L)if(q.ez==null)q.ez=cl(T3.sz+rr(-26,26),-ZD,ZD)};
// ---- GL ----
let gl=null,cv=null,prog=null,bufs=null,loc={},lastSky='';
function matrix(nn,ff){const a=CM.f/(W/2),b=CM.f/(H/2),n=nn||CM.near,fa=ff||CM.far,k=(fa+n)/(fa-n),q=-2*fa*n/(fa-n),{Cx,Cy,Cz}=CM;
 const dC=CM.dx*Cx+CM.dy*Cy+CM.dz*Cz,rC=CM.rx*Cx+CM.rz*Cz,uC=CM.ux*Cx+CM.uy*Cy+CM.uz*Cz;
 const r=[[CM.rx*a,0,CM.rz*a,-rC*a],[CM.ux*b,CM.uy*b,CM.uz*b,-uC*b],[CM.dx*k,CM.dy*k,CM.dz*k,-dC*k+q],[CM.dx,CM.dy,CM.dz,-dC]],m=new Float32Array(16);
 for(let i=0;i<4;i++)for(let j=0;j<4;j++)m[j*4+i]=r[i][j];return m}
// ---- scene builders ----
const hsh=i=>Math.abs(Math.sin(i*12.9898)*43758.5453)%1;
function bb(x,y,z,r,c,a){if(M.n+6>M.max)return;const rx=CM.rx*r,rz=CM.rz*r,ux=CM.ux*r,uy=CM.uy*r,uz=CM.uz*r;
 quad(x-rx-ux,y-uy,z-rz-uz,x+rx-ux,y-uy,z+rz-uz,x+rx+ux,y+uy,z+rz+uz,x-rx+ux,y+uy,z-rz+uz,-CM.dx,-CM.dy,-CM.dz,c,a)}
function clouds(){M=MA;for(let i=0;i<9;i++){const x=cam.x+(((i*977+fr*.15*(1+i%3))%9000)-4500)*Math.max(1,CM.d0/900),z=T3.fz-1800+i*400+(i%3)*300,y=900+((i*131)%700),s=Math.max(1,CM.d0/900);
  for(const[a,b,c]of[[0,0,70],[60,-10,50],[-60,-6,46],[110,4,40]])sph(x+a*s,y+b*s,z,c*s,c*s*.5,c*s*.8,[255,255,255],mapI==3?40:Math.round(150*(1-(T3.dkn||0)*1.3)),2)}
 const sd=CM.far*.7,sx0=CM.Cx+.4*sd,sy0=CM.Cy+.55*sd,sz0=CM.Cz+.6*sd;if(SPK()<.6){if((T3.dkn||0)>.25||mapI==3)bb(CM.Cx-.35*sd,CM.Cy+.6*sd,CM.Cz+.55*sd,sd*.035,[235,238,250],255);else bb(sx0,sy0,sz0,sd*.05,rgb('#fff8c0'),255)}M=MO}

const SK_={Human:'#f0c6a0'};
function human(e){const p=e.p,s=e.sc*e.s*(e.t=='Shadow'?.42:1),z=e.ez||0,lod=CM.d0>3500?2:CM.d0>1400?1:0;
 let sk=ANS[e.t]?ANS[e.t][0]:e.z?'#86b36f':e.t=='Monster'?'#5a9a40':e.t=='Shadow'?'#0d0d12':e.t=='Robot'?'#aab':'#f0c6a0',
 sh=ANS[e.t]?ANS[e.t][1]:e.team?(e.team==1?'#d22':'#25d'):e.t=='Doctor'?'#f4f4f4':e.t=='Builder'?'#f80':e.t=='Soldier'?'#5a6b3a':e.t=='Kidnapper'?'#2a2226':e.t=='Shadow'?'#08080c':e.t=='Robot'?'#889':e.t=='Monster'?'#3d7030':e.t=='Ukrainian'?'#1f63d1':(e.col||'#3a7bd5'),
 pn=ANS[e.t]?ANS[e.t][2]:e.t=='Monster'?'#2d4a24':e.t=='Soldier'?'#3a4a2e':e.t=='Kidnapper'?'#16121a':e.t=='Shadow'?'#08080c':e.t=='Robot'?'#667':e.t=='Ukrainian'?'#ffd500':'#345';
 if(e.ov){sk=e.ov.sk||sk;sh=e.ov.sh||sh;pn=e.ov.pn||pn}
 const cs=rgb(sk),cT=rgb(sh),cP=rgb(pn),zo=[0,0,0,-4,-4,4,4,-3,-3,3,3];
 const P=i=>[p[i].x,-p[i].y,z+zo[i]*s];
 const off=e.al?1:.75,sg_=(a,b,r,c)=>{if(e.cu[a+'-'+b])return;const A=P(a),B=P(b);cyl(A[0],A[1],A[2],B[0],B[1],B[2],r*s,r*s,c,255,lod==2?4:6);sph(B[0],B[1],B[2],r*s,r*s,r*s,c,255,2)};
 const A0=p[2],hip=P(2);
 // torso
 const n1=P(1),h2=P(2);cyl(n1[0],n1[1],n1[2],h2[0],h2[1],h2[2],6.5*s,5.6*s,cT,255,lod==2?5:8);sph(h2[0],h2[1],h2[2],5.8*s,5.8*s,5.8*s,cP,255,lod);sph(n1[0],n1[1],n1[2],6.6*s,5*s,5.6*s,cT,255,lod);
 sg_(1,3,3.4,cT);sg_(3,4,2.8,cs);sg_(1,5,3.4,cT);sg_(5,6,2.8,cs);
 sg_(2,7,4.2,cP);sg_(7,8,3.6,cP);sg_(2,9,4.2,cP);sg_(9,10,3.6,cP);
 const sh8=P(8),sh10=P(10);sph(sh8[0]+2*s*(e.f||1),sh8[1],sh8[2],4*s,2.6*s,3.4*s,[30,30,36],255,2);sph(sh10[0]+2*s*(e.f||1),sh10[1],sh10[2],4*s,2.6*s,3.4*s,[30,30,36],255,2);
 // head
 if(!e.cu['0-1']){const hd=P(0),hr=8.4*s,f=e.f||(e.dir||1);sph(hd[0],hd[1]-1*s,hd[2],hr,hr*1.05,hr,cs,255,lod);
  if(e.al){sph(hd[0]+f*hr*.6,hd[1]+1.5*s,hd[2]-hr*.38,1.5*s,1.5*s,1.5*s,[20,20,20],255,2);sph(hd[0]+f*hr*.6,hd[1]+1.5*s,hd[2]+hr*.38,1.5*s,1.5*s,1.5*s,[20,20,20],255,2)}
  else{sph(hd[0]+f*hr*.6,hd[1]+1.5*s,hd[2]-hr*.38,1.6*s,.5*s,1.6*s,[160,20,20],255,2)}
  if(e.t=='Soldier')sph(hd[0],hd[1]+3*s,hd[2],hr*1.1,hr*.7,hr*1.1,[70,86,50],255,2);else if(e.t=='Builder')sph(hd[0],hd[1]+4*s,hd[2],hr*1.05,hr*.6,hr*1.05,[255,190,0],255,2)}
 // weapon
 const w=e.wep;if(w&&w.t){const h=P(6),a=typeof e.aim=='number'?e.aim:(e.f>0?0:Math.PI),len=(GUN[w.t]?30:MEL[w.t]?MEL[w.t].r:26)*s,col=GUN[w.t]?[55,55,60]:[205,208,215];
  const ex=h[0]+Math.cos(a)*len,ey=h[1]-Math.sin(a)*len;cyl(h[0],h[1],h[2],ex,ey,h[2],2*s,GUN[w.t]?2*s:1.2*s,col,255,5)}
 if(e.hp>0&&e.al&&CM.d0<2600)shadow(p[2].x,z,16*s,9*s)}
function animal(e){human(e)}
function objE(e){const p=e.p,z=e.ez||0,a=p[0],b=p[1]||p[0],t=e.t;
 if(e.k=='i'){const L=Math.hypot(b.x-a.x,b.y-a.y),mx=(a.x+b.x)/2,my=-(a.y+b.y)/2,ang=Math.atan2(-(b.y-a.y),b.x-a.x);
  if(GUN[t]){box(mx,my,z,L/2+3,3.2,3.4,ang,[60,60,66]);box(a.x-0,-a.y,z,5,5,3,ang,[100,70,40])}
  else if(MEL[t])box(mx,my,z,L/2+3,2.6,1.6,ang,t=='Staff'?[110,110,120]:[205,210,220]);
  else if(t=='Grenade')sph(a.x,-a.y,z,7,7,7,[74,106,42],255,1);
  else if(t=='Dynamite'){for(const o of[-6,0,6])cyl(a.x+o,-a.y-8,z,a.x+o,-a.y+8,z,3.2,3.2,[200,30,30],255,6)}
  else if(t=='Sticky')sph(a.x,-a.y,z,7,7,7,[88,136,170],255,1);
  else if(t=='Spike')sph(a.x,-a.y,z,6,6,6,[120,120,125],255,1);
  else if(t=='C4')box(mx,my,z,13,7,6,ang,[207,199,163]);
  else if(t=='Nuke')cyl(a.x,-a.y,z,b.x,-b.y,z,9,9,[205,205,60],255,8);
  else if(t=='Weed')box(mx,my,z,8,5,5,ang,[46,125,50]);
  else cyl(a.x,-a.y,z,b.x,-b.y,z,3,3,[200,230,210],255,6);
  if(CM.d0<2200)shadow(mx,z,L*.5+4,6);return}
 const r=a.r||14;
 if(t=='Plank'){const L=Math.hypot(b.x-a.x,b.y-a.y),ang=Math.atan2(-(b.y-a.y),b.x-a.x);box((a.x+b.x)/2,-(a.y+b.y)/2,z,L/2+4,5,22,ang,[185,138,85])}
 else if(t=='Crate')box(a.x,-a.y,z,r,r,r,-(a.rot||0),[160,112,58]);
 else if(t=='Barrel')cyl(a.x,-a.y-r,z,a.x,-a.y+r,z,r*.9,r*.9,[120,70,40],255,9);
 else if(t=='Ball')sph(a.x,-a.y,z,r,r,r,[230,80,60],255,0);
 else if(t=='Chair'){box(a.x,-a.y,z,r*.7,r*.45,r*.7,0,[140,90,50]);box(a.x-r*.5,-a.y+r*.8,z,r*.2,r*.7,r*.7,0,[140,90,50])}
 else if(t=='Radio'||t=='Evil Radio')box(a.x,-a.y,z,r*1.1,r*.8,r*.5,0,t=='Radio'?[200,200,210]:[110,20,30]);
 else{if(p.length>1)for(let i=1;i<p.length;i++)cyl(p[i-1].x,-p[i-1].y,z,p[i].x,-p[i].y,z,p[i].r*.8,p[i].r*.8,[170,170,180],255,6);for(const q of p)sph(q.x,-q.y,z,q.r,q.r,q.r,[170,170,180],255,1)}
 if(CM.d0<2200)shadow(a.x,z,r*1.2,r)}
function zEnt(zz){const t=zz.t,x=zz.x,w=zz.w,h=zz.h,z=zz.ez||0,d=zz.d||1,c=rgb(zz.c||'#999'),dz=Math.max(46,Math.min(w*.4,150));
 if(t=='Beast'){const s=zz.s||20,bk=[12,12,16],y0=0;sph(x,y0+h*.78,z,w*.12,w*.12,w*.12,bk,255,1);cyl(x,y0+h*.35,z,x,y0+h*.7,z,w*.1,w*.13,bk,255,8);for(const o of[-1,1]){cyl(x+o*w*.09,y0,z,x+o*w*.09,y0+h*.36,z,w*.045,w*.05,bk,255,6);cyl(x+o*w*.14,y0+h*.66,z,x+o*w*.28,y0+h*.3,z+o*w*.04,w*.04,w*.035,bk,255,6)}return}
 if(zz.v||zz.an){const by=(zz.alt||0);
  if(zz.an){const cs=rgb(ANS[t]?ANS[t][0]:'#778');sph(x,by+h*.5,z,w*.5,h*.45,dz*.5,cs,255,1);sph(x+d*w*.42,by+h*.62,z,h*.3,h*.3,h*.3,cs,255,1);cyl(x-d*w*.4,by+h*.5,z,x-d*w*.62,by+h*.35,z,h*.12,h*.02,cs,255,6);if(t!='Whale'&&t!='Shark'&&t!='Kraken')for(const o of[-.3,.3])for(const q of[-1,1])cyl(x+o*w,by,z+q*dz*.25,x+o*w,by+h*.3,z+q*dz*.25,h*.07,h*.07,cs,255,5);shadow(x,z,w*.5,dz*.5);return}
  const wh=(wx_,r_)=>{for(const q of[-1,1]){cyl(x+wx_,by+r_,z+q*dz*.5,x+wx_,by+r_,z+q*(dz*.5+8),r_,r_,[28,28,32],255,8)}};
  if(t=='Car'){box(x,by+h*.4,z,w/2,h*.22,dz*.5,0,c);box(x-d*w*.05,by+h*.78,z,w*.28,h*.2,dz*.45,0,dk(c,.8));wh(-w*.3,h*.22);wh(w*.3,h*.22)}
  else if(t=='Truck'){box(x+d*w*.32,by+h*.55,z,w*.17,h*.35,dz*.5,0,c);box(x-d*w*.12,by+h*.6,z,w*.36,h*.4,dz*.5,0,[200,200,205]);wh(-w*.35,h*.18);wh(-w*.1,h*.18);wh(w*.32,h*.18)}
  else if(t=='Tank'){for(const q of[-1,1])box(x,by+h*.2,z+q*dz*.5,w*.5,h*.2,6,0,[50,52,50]);box(x,by+h*.45,z,w*.44,h*.22,dz*.42,0,c);box(x,by+h*.72,z,w*.2,h*.14,dz*.28,0,dk(c,.85));cyl(x,by+h*.74,z,x+d*w*.55,by+h*.78,z,3.5,3.5,[60,64,60],255,6)}
  else if(t=='Boat'){box(x,by+h*.3,z,w/2,h*.28,dz*.4,0,c);prism(x+d*w*.5-d*w*.1,x+d*w*.5+d*w*.12,by+h*.02,by+h*.58,x+d*w*.5-d*w*.1,z-dz*.4,z+dz*.4,c);box(x-d*w*.1,by+h*.8,z,w*.14,h*.2,dz*.28,0,[230,230,235])}
  else if(t=='Helicopter'){sph(x,by+h*.45,z,w*.25,h*.3,dz*.3,c,255,1);cyl(x-d*w*.2,by+h*.5,z,x-d*w*.5,by+h*.6,z,6,2,c,255,6);const a=fr*.9;box(x,by+h*.85,z,w*.45,1.2,3,0,[60,60,66]);box(x,by+h*.85,z,3,1.2,w*.45,0,[60,60,66]);cyl(x,by+h*.7,z,x,by+h*.85,z,3,3,[60,60,66],255,5)}
  else if(t=='Airplane'){cyl(x-w*.45,by+h*.5,z,x+w*.45,by+h*.5,z,h*.18,h*.12,c,255,8);box(x,by+h*.5,z,w*.1,2.5,dz*1.4,0,dk(c,.9));box(x-d*w*.42,by+h*.78,z,w*.06,h*.22,2,0,dk(c,.9))}
  else if(t=='Submarine'){cyl(x-w*.45,by+h*.45,z,x+w*.45,by+h*.45,z,h*.38,h*.38,c,255,10);sph(x-w*.45,by+h*.45,z,h*.38,h*.38,h*.38,c,255,1);sph(x+w*.45,by+h*.45,z,h*.38,h*.38,h*.38,c,255,1);box(x,by+h*.9,z,w*.08,h*.18,dz*.12,0,dk(c,.8))}
  else box(x,by+h/2,z,w/2,h/2,dz*.5,0,c);
  shadow(x,z,w*.5,dz*.5);return}
 if(t=='Digger'){box(x,h*.4,z,w/2,h*.3,dz*.5,0,[220,170,30]);cyl(x+d*w*.5,h*.4,z,x+d*w*.85,h*.4,z,h*.28,0,[160,160,170],255,8);return}
 if(t=='Cannon'){const by=zb(zz);box(x,by+h*.25,z,w*.4,h*.25,dz*.4,0,[90,61,40]);const a=zz.ca||-.78;cyl(x,by+h*.6,z,x+Math.cos(a)*w*.7,by+h*.6-Math.sin(a)*w*.7,z,6,6,[42,42,46],255,7);return}
 // generic building
 const by=zb(zz),bd=Math.max(60,Math.min(w*.8,260));
 box(x,by+h/2,z,w/2,h/2,bd/2,0,c);
 prism(x-w/2-6,x+w/2+6,by+h,by+h+Math.min(h*.35,90),x,z-bd/2-6,z+bd/2+6,dk(c,.6));
 box(x,by+h*.2,z-bd/2-1,w*.07,h*.2,1,0,[60,40,30]);for(const o of[-.28,.28])box(x+o*w,by+h*.62,z-bd/2-1,w*.06,h*.1,1,0,[170,215,240]);
 shadow(x,z,w*.6,bd*.6)}
function build(){
 MO.n=0;MA.n=0;M=MO;earthLayer();slabs();
 const mx0=cam.x-Math.max(CM.d0*2.6,earthR()),mx1=cam.x+Math.max(CM.d0*2.6,earthR()),vis=x=>x>mx0&&x<mx1;
 for(const b of SB){if(!vis(b.x))continue;const z=b.ez||0,dz=(b.dz||100)/2;
  if(b.t=='Ramp')prism(b.x-b.w/2,b.x+b.w/2,-(b.y+b.h/2),-(b.y-b.h/2),b.d>0?b.x+b.w/2:b.x-b.w/2,z-dz,z+dz,[143,143,156]);
  else box(b.x,-b.y,z,b.w/2,b.h/2,b.t=='Beam'?dz*.5:dz,0,b.t=='Beam'?[185,138,85]:[160,160,172]);
  shadow(b.x,z,b.w*.55,dz*.9,b.y+b.h/2)}
 for(const zz of Z)if(vis(zz.x)){CY=-(zz.alt||0)-zz.h/2;if(!zX(zz))zEnt(zz)}
 for(const e of E){if(e.rm||e.in||!e.p||!e.p[0]||!vis(e.p[0].x))continue;CY=e.p[0].y;if(e.k=='h'){human(e);humanX(e)}else if(!objX(e))objE(e)}
 for(const q of PN){if(!vis(q.x))continue;const c=q.tm==1?[210,40,40]:[40,80,210],z=q.ez||0;cyl(q.x-18,-q.y,z,q.x+18,-q.y,z,5,4,c,255,6);box(q.x,-q.y,z,7,1.5,22,q.rot||0,dk(c,.8))}
 for(const q of G){if(!vis(q.x))continue;const z=q.ez||0,r=Math.max(.8,q.r),c=rgb(q.c||'#a00');
  if(q.k=='o'){sph(q.x,-q.y,z,r,r*.7,r,c,255,2)}else if(q.k=='e'){sph(q.x,-q.y,z,r,r,r,[255,255,255],255,2)}else{const S=M;M=MA;bb(q.x,-q.y,z,r,c,Math.min(1,q.l/40)*(q.k=='f'?210:255));M=S}}
 for(const q of L){if(!vis(q.x))continue;const c=rgb(q.t=='Water'?'#3af':q.t=='Lava'?'#f50':q.t=='Slime'?(q.hc?'#e8a317':'#b05cff'):q.t=='Alien Goop'?'#18e8b8':q.t=='Portal Juice'?'#c4f':(LQX[q.t]||'#7f2')),S=M;M=MA;bb(q.x,-q.y,q.ez||0,3.4,c,220);M=S}
 for(const b of B){if(!vis(b.x))continue;const z=b.ez!=null?b.ez:T3.bz(b);if(b.sp)sph(b.x,-b.y,z,2.5,2.5,2.5,[210,210,210],255,2);else if(b.cb)sph(b.x,-b.y,z,6,6,6,[34,34,34],255,1);else cyl(b.x,-b.y,z,b.x-b.vx*.8,-(b.y-b.vy*.8),z,b.r?3:1.3,b.r?3:1.3,b.r?[204,50,50]:[255,220,70],255,5)}
 for(const b of BM)cyl(b.a,-b.b,T3.sz,b.c,-b.d,T3.sz,2.6,2.6,[120,230,255],255,5);M=MO;fx3d();M=MO;weather3d();M=MO}
let skyKey='';
// ===== 3D v2: shaders (fog computed per-vertex in highp so phones don't overflow), static buffers, context-loss recovery =====
const VS_SRC='attribute vec3 aP;attribute vec4 aN;attribute vec4 aC;uniform mat4 uM;uniform vec3 uCam;uniform vec3 uOff;uniform float uSc;uniform vec2 uRot;uniform vec2 uFD;varying vec3 vN;varying vec4 vC;varying float vF;varying vec3 vV;void main(){vec3 p=vec3(aP.x*uRot.x+aP.z*uRot.y,aP.y,-aP.x*uRot.y+aP.z*uRot.x);vec3 n=vec3(aN.x*uRot.x+aN.z*uRot.y,aN.y,-aN.x*uRot.y+aN.z*uRot.x);vec3 w=p*uSc+uOff;gl_Position=uM*vec4(w,1.);vN=n;vC=aC;vec3 dv=uCam-w;float dl=max(length(dv),1e-3);vV=dv/dl;vF=smoothstep(uFD.x,uFD.y,dl);}';
const FS_SRC='precision mediump float;varying vec3 vN;varying vec4 vC;varying float vF;varying vec3 vV;uniform vec3 uL;uniform vec3 uFog;uniform float uAmb;uniform float uEm;uniform vec4 uRim;uniform float uLd;void main(){vec3 n=normalize(vN);float d=max(dot(n,uL),0.);float h=.5+.5*n.y;vec3 col=vC.rgb*(uAmb*(.6+.4*h)+.62*d);float rm=1.-max(dot(n,normalize(vV)),0.);col=mix(col,vC.rgb,uEm);col*=1.-uLd*rm*rm;col+=uRim.rgb*uRim.a*rm*rm*rm*(.35+.65*d);col=mix(col,uFog,vF);gl_FragColor=vec4(col*vC.a,vC.a);}';
let MS=null;
function glInit(){cv=document.createElement('canvas');cv.style.cssText='position:fixed;inset:0;width:100%;height:100%;pointer-events:none;display:none';document.body.insertBefore(cv,C);
 gl=cv.getContext('webgl',{alpha:true,antialias:true,premultipliedAlpha:true});if(!gl){cv.remove();cv=null;return false}
 cv.addEventListener('webglcontextlost',e=>{e.preventDefault();gl=null;PBUF.clear();RBUF.clear();SBUF=null;try{cv.remove()}catch(_){}cv=null},false);
 const sh=(t,s)=>{const o=gl.createShader(t);gl.shaderSource(o,s);gl.compileShader(o);if(!gl.getShaderParameter(o,gl.COMPILE_STATUS))console.warn(gl.getShaderInfoLog(o));return o};
 prog=gl.createProgram();gl.attachShader(prog,sh(gl.VERTEX_SHADER,VS_SRC));gl.attachShader(prog,sh(gl.FRAGMENT_SHADER,FS_SRC));
 gl.linkProgram(prog);gl.useProgram(prog);
 for(const n of['uM','uCam','uL','uFog','uFD','uAmb','uOff','uSc','uRot','uEm','uRim','uLd'])loc[n]=gl.getUniformLocation(prog,n);
 for(const n of['aP','aN','aC'])loc[n]=gl.getAttribLocation(prog,n);
 bufs=[gl.createBuffer(),gl.createBuffer(),gl.createBuffer()];
 if(!MO){MO=Mesh(600000);MA=Mesh(230000);MS=Mesh(70000)}return true}
function drawMesh(m){if(!m.n)return;
 gl.bindBuffer(gl.ARRAY_BUFFER,bufs[0]);gl.bufferData(gl.ARRAY_BUFFER,m.P.subarray(0,m.n*3),gl.DYNAMIC_DRAW);gl.enableVertexAttribArray(loc.aP);gl.vertexAttribPointer(loc.aP,3,gl.FLOAT,false,0,0);
 gl.bindBuffer(gl.ARRAY_BUFFER,bufs[1]);gl.bufferData(gl.ARRAY_BUFFER,m.N.subarray(0,m.n*4),gl.DYNAMIC_DRAW);gl.enableVertexAttribArray(loc.aN);gl.vertexAttribPointer(loc.aN,4,gl.BYTE,true,0,0);
 gl.bindBuffer(gl.ARRAY_BUFFER,bufs[2]);gl.bufferData(gl.ARRAY_BUFFER,m.C.subarray(0,m.n*4),gl.DYNAMIC_DRAW);gl.enableVertexAttribArray(loc.aC);gl.vertexAttribPointer(loc.aC,4,gl.UNSIGNED_BYTE,true,0,0);
 gl.drawArrays(gl.TRIANGLES,0,m.n)}
function mkBuf(arr){const b=gl.createBuffer();gl.bindBuffer(gl.ARRAY_BUFFER,b);gl.bufferData(gl.ARRAY_BUFFER,arr,gl.STATIC_DRAW);return b}
function drawStatic(P,N,Cc,n){gl.bindBuffer(gl.ARRAY_BUFFER,P);gl.enableVertexAttribArray(loc.aP);gl.vertexAttribPointer(loc.aP,3,gl.FLOAT,false,0,0);
 gl.bindBuffer(gl.ARRAY_BUFFER,N);gl.enableVertexAttribArray(loc.aN);gl.vertexAttribPointer(loc.aN,4,gl.BYTE,true,0,0);
 gl.bindBuffer(gl.ARRAY_BUFFER,Cc);gl.enableVertexAttribArray(loc.aC);gl.vertexAttribPointer(loc.aC,4,gl.UNSIGNED_BYTE,true,0,0);gl.drawArrays(gl.TRIANGLES,0,n)}
function resetU(){gl.uniform3f(loc.uOff,0,0,0);gl.uniform1f(loc.uSc,1);gl.uniform2f(loc.uRot,1,0);gl.uniform1f(loc.uEm,0);gl.uniform4f(loc.uRim,0,0,0,0);gl.uniform1f(loc.uLd,0)}

// ===== SPACE: stars, nebulae, Moon, Sun and the 7 planets as real lit spheres =====
const lerp=(a,b,t)=>a+(b-a)*t,sst=(a,b,x)=>{const t=Math.max(0,Math.min(1,(x-a)/(b-a)));return t*t*(3-2*t)};
const mixc=(a,b,t)=>[a[0]+(b[0]-a[0])*t,a[1]+(b[1]-a[1])*t,a[2]+(b[2]-a[2])*t];
function h3(x,y,z){const s=Math.sin(x*127.1+y*311.7+z*74.7)*43758.5453;return s-Math.floor(s)}
function vnz(x,y,z){const ix=Math.floor(x),iy=Math.floor(y),iz=Math.floor(z),fx=x-ix,fy=y-iy,fz=z-iz,u=fx*fx*(3-2*fx),v=fy*fy*(3-2*fy),w=fz*fz*(3-2*fz);
 const a=lerp(lerp(h3(ix,iy,iz),h3(ix+1,iy,iz),u),lerp(h3(ix,iy+1,iz),h3(ix+1,iy+1,iz),u),v),b=lerp(lerp(h3(ix,iy,iz+1),h3(ix+1,iy,iz+1),u),lerp(h3(ix,iy+1,iz+1),h3(ix+1,iy+1,iz+1),u),v);return lerp(a,b,w)}
function fbm(x,y,z,o){let s=0,a=.5,f=1,t=0;for(let i=0;i<o;i++){s+=a*vnz(x*f+i*17.3,y*f+i*5.1,z*f+i*9.7);t+=a;a*=.5;f*=2.03}return s/t}
function mkCraters(n,seed,rmin,rmax){const a=[];let s=seed;const rnd=()=>(s=(s*16807)%2147483647)/2147483647;for(let i=0;i<n;i++){const u=rnd()*2-1,t=rnd()*6.2832,q=Math.sqrt(1-u*u);a.push([q*Math.cos(t),u,q*Math.sin(t),rmin+(rmax-rmin)*Math.pow(rnd(),2.4)])}return a}
function craterK(p,cs){let k=1;for(const c of cs){const dx=p[0]-c[0],dy=p[1]-c[1],dz=p[2]-c[2],d2=dx*dx+dy*dy+dz*dz,r=c[3];if(d2>r*r*1.7)continue;const d=Math.sqrt(d2)/r;if(d<.82)k*=.78+.22*d*d;else if(d<1.22)k*=1+.26*(1-Math.abs(d-1)/.22)}return k}
const CRM=mkCraters(110,7,.02,.17),CRH=mkCraters(150,11,.02,.15),CRR=mkCraters(46,3,.03,.15);
const PST={Moon:{spin:.0003,rim:[0,0,0,0]},Mercury:{spin:.0005,rim:[0,0,0,0]},Venus:{spin:-.0002,rim:[255,215,140,.9],atm:[255,205,120,.5]},Mars:{spin:.001,rim:[255,160,110,.4],atm:[255,150,100,.25]},Jupiter:{spin:.004,rim:[255,225,190,.3],atm:[255,220,170,.16]},Saturn:{spin:.0035,rim:[255,235,190,.3],atm:[255,225,170,.14]},Uranus:{spin:.002,rim:[140,235,245,.85],atm:[140,235,245,.35],ring:{tilt:.3,rot:1.4}},Neptune:{spin:.0025,rim:[100,150,255,.95],atm:[90,140,255,.4]},Sun:{spin:.0006,rim:[0,0,0,0]}};
PST.Saturn.ring={tilt:.42,rot:-.2};
function bandCol(b,t){const n=b.bd.length,i=Math.floor(t),f=t-i,A=rgb(b.bd[((i%n)+n)%n]),B=rgb(b.bd[(((i+1)%n)+n)%n]);return mixc(A,B,sst(.3,.7,f))}
function texFn(b){const n=b.n,c0=rgb(b.c[0]),c1=rgb(b.c[1]),c2=rgb(b.c[2]);
 if(n=='Moon')return p=>{const t=fbm(p[0]*3,p[1]*3,p[2]*3,5),m=fbm(p[0]*1.5+4,p[1]*1.5,p[2]*1.5,4);let c=mixc([150,150,146],[225,225,218],t);c=mixc(c,[88,90,100],sst(.52,.38,m)*.85);const k=craterK(p,CRM);return[c[0]*k,c[1]*k,c[2]*k]};
 if(n=='Mercury')return p=>{const t=fbm(p[0]*4,p[1]*4,p[2]*4,5);let c=mixc(c2,c0,.25+t*.8);const k=craterK(p,CRH);return[c[0]*k,c[1]*k,c[2]*k]};
 if(n=='Venus')return p=>{const sw=fbm(p[0]*2.2,p[1]*4.5,p[2]*2.2,4),t=Math.sin(p[1]*8+sw*6)*.5+.5;let c=mixc(mixc(c1,c2,.25+sw*.5),c0,t*.7);const f=fbm(p[0]*9,p[1]*9,p[2]*9,2);return[c[0]*(.9+f*.2),c[1]*(.9+f*.2),c[2]*(.9+f*.2)]};
 if(n=='Mars')return p=>{const t=fbm(p[0]*3.2,p[1]*3.2,p[2]*3.2,5),m=fbm(p[0]*2+1,p[1]*2,p[2]*2,4);let c=mixc(c1,c0,t);c=mixc(c,c2,sst(.52,.72,m)*.8);const cap=sst(.86,.93,Math.abs(p[1])+fbm(p[0]*6,p[1]*6,p[2]*6,2)*.06);c=mixc(c,[248,248,252],cap);const k=craterK(p,CRR);return[c[0]*k,c[1]*k,c[2]*k]};
 if(n=='Jupiter'||n=='Saturn')return p=>{const lat=Math.asin(p[1]),lon=Math.atan2(p[2],p[0]),tb=fbm(p[0]*2.6,p[1]*2.2,p[2]*2.6,4),tt=lat*(n=='Jupiter'?6.8:5.2)+(tb-.5)*(n=='Jupiter'?1.7:.9);let c=bandCol(b,tt);const st=fbm(p[0]*8,p[1]*46,p[2]*8,2);c=[c[0]*(.88+st*.24),c[1]*(.88+st*.24),c[2]*(.88+st*.24)];
  if(b.spot){const[sc,u,v,w,h]=b.spot,la=-v,lo=u*1.4+.4,dl=(lat-la)/(h*1.3),dn=Math.atan2(Math.sin(lon-lo),Math.cos(lon-lo))*Math.cos(lat)/(w*1.3),r2=dl*dl+dn*dn;if(r2<1){const k=1-r2;c=mixc(c,mixc(rgb(sc),[255,190,150],(1-k)*.5),sst(0,.45,k)*.9)}}
  if(n=='Saturn'){const h=1-Math.abs(p[1])*.18;c=[c[0]*h,c[1]*h,c[2]*h]}return c};
 if(n=='Uranus')return p=>{const t=Math.sin(p[1]*13+fbm(p[0]*2,p[1]*2,p[2]*2,3)*3)*.5+.5,c=mixc(rgb(b.bd[0]),rgb(b.bd[1]),t*.7);const f=.92+fbm(p[0]*3,p[1]*6,p[2]*3,3)*.14,pol=sst(.2,.95,p[1])*.12;return[c[0]*f+pol*40,c[1]*f+pol*40,c[2]*f+pol*40]};
 if(n=='Neptune')return p=>{const lat=Math.asin(p[1]),lon=Math.atan2(p[2],p[0]);let c=mixc(rgb(b.bd[0]),rgb(b.bd[1]),fbm(p[0]*2.4,p[1]*5,p[2]*2.4,4));
  const cir=fbm(p[0]*3,p[1]*16,p[2]*3,3);c=mixc(c,[225,235,255],sst(.66,.8,cir)*.55);
  if(b.spot){const[sc,u,v,w,h]=b.spot,la=-v-.3,lo=u*2+.6,dl=(lat-la)/(h*1.1),dn=Math.atan2(Math.sin(lon-lo),Math.cos(lon-lo))*Math.cos(lat)/(w*1.1),r2=dl*dl+dn*dn;if(r2<1)c=mixc(c,rgb(sc),sst(0,.5,1-r2)*.85)}return c};
 if(n=='Sun')return p=>{const g=fbm(p[0]*5,p[1]*5,p[2]*5,5),g2=fbm(p[0]*16,p[1]*16,p[2]*16,3);let c=mixc(c2,c1,Math.min(1,g*1.3));c=mixc(c,c0,sst(.5,.85,g*.6+g2*.55)*.8);const sp=fbm(p[0]*2.4+9,p[1]*2.4,p[2]*2.4,3);c=mixc(c,[110,32,0],sst(.66,.74,sp)*.8*(1-Math.abs(p[1])));return c};
 return p=>c1}
let SG=null,PBUF=new Map(),RBUF=new Map(),SBUF=null;const BODIES=[];
function sphereGeo(){if(SG)return SG;const LO=72,LA=48,P=[],I=[],W1=LO+1;
 const pt=(i,j)=>{const th=i/LO*6.2832,ph=j/LA*Math.PI;return[Math.sin(ph)*Math.cos(th),Math.cos(ph),Math.sin(ph)*Math.sin(th)]};
 for(let j=0;j<LA;j++)for(let i=0;i<LO;i++){const a=pt(i,j),b=pt(i+1,j),c=pt(i+1,j+1),d=pt(i,j+1),ia=j*W1+i,ib=j*W1+i+1,ic=(j+1)*W1+i+1,id=(j+1)*W1+i;
  if(j>0){P.push(...a,...b,...c);I.push(ia,ib,ic)}if(j<LA-1){P.push(...a,...c,...d);I.push(ia,ic,id)}}
 const n=P.length/3,N=new Int8Array(n*4);for(let i=0;i<n;i++){N[i*4]=P[i*3]*127;N[i*4+1]=P[i*3+1]*127;N[i*4+2]=P[i*3+2]*127}
 SG={n,P:new Float32Array(P),N,I,LO,LA};return SG}
function planetBuf(o){let r=PBUF.get(o.name);if(r)return r;const g=sphereGeo(),b=o.b,fn=texFn(b),W1=g.LO+1,grid=new Uint8Array((g.LO+1)*(g.LA+1)*3);
 for(let j=0;j<=g.LA;j++)for(let i=0;i<=g.LO;i++){const th=i/g.LO*6.2832,ph=j/g.LA*Math.PI,p=[Math.sin(ph)*Math.cos(th),Math.cos(ph),Math.sin(ph)*Math.sin(th)],c=fn(p),k=(j*W1+i)*3;grid[k]=Math.max(0,Math.min(255,c[0]));grid[k+1]=Math.max(0,Math.min(255,c[1]));grid[k+2]=Math.max(0,Math.min(255,c[2]))}
 const C4=new Uint8Array(g.n*4);for(let v=0;v<g.n;v++){const k=g.I[v]*3;C4[v*4]=grid[k];C4[v*4+1]=grid[k+1];C4[v*4+2]=grid[k+2];C4[v*4+3]=255}
 if(!SBUF)SBUF={P:mkBuf(g.P),N:mkBuf(g.N)};r={C:mkBuf(C4)};PBUF.set(o.name,r);return r}
function ringBuf(o){let r=RBUF.get(o.name);if(r)return r;const b=o.b,cf=PST[o.name].ring,P=[],N=[],Cc=[],seg=96,ct=Math.cos(cf.tilt),st=Math.sin(cf.tilt),cr=Math.cos(cf.rot),sr=Math.sin(cf.rot);
 const tf=(x,y,z)=>{const y1=y*ct-z*st,z1=y*st+z*ct,x2=x*cr-y1*sr,y2=x*sr+y1*cr;return[x2,y2,z1]};
 for(const[a0,a1,col]of b.rg.b){const m=col.match(/[\d.]+/g).map(Number),al=Math.round((m[3]==null?1:m[3])*255);
  for(let k=0;k<seg;k++){const p0=k/seg*6.2832,p1=(k+1)/seg*6.2832,q=[tf(Math.cos(p0)*a0,0,Math.sin(p0)*a0),tf(Math.cos(p1)*a0,0,Math.sin(p1)*a0),tf(Math.cos(p1)*a1,0,Math.sin(p1)*a1),tf(Math.cos(p0)*a1,0,Math.sin(p0)*a1)];
   for(const i of[0,1,2,0,2,3]){P.push(...q[i]);N.push(0,127,0,0);Cc.push(m[0],m[1],m[2],al)}}}
 r={n:P.length/3,P:mkBuf(new Float32Array(P)),N:mkBuf(new Int8Array(N)),C:mkBuf(new Uint8Array(Cc))};RBUF.set(o.name,r);return r}
function bodiesList(){if(!BODIES.length){const m=BD[1];BODIES.push({b:Object.assign({},m,{n:'Moon',c:['#bdbdb5','#9a9a94','#5e5e5a'],gs:.165}),cx:m.x,cy:-m.y,cz:0,R:m.R,name:'Moon',pb:m});for(const b of PLN)BODIES.push({b,cx:b.x,cy:-b.y,cz:0,R:b.R,name:b.n,pb:b})}return BODIES}
// deterministic star field + Milky Way band
const STARS=(()=>{const a=[];let s=12345;const rnd=()=>(s=(s*16807)%2147483647)/2147483647;
 for(let i=0;i<2000;i++){const u=rnd()*2-1,t=rnd()*6.2832,q=Math.sqrt(1-u*u),tn=rnd();a.push({x:q*Math.cos(t),y:u,z:q*Math.sin(t),r:.0005+rnd()*rnd()*.0017,ph:rnd()*6.28,c:tn<.14?[170,200,255]:tn<.28?[255,226,170]:tn<.36?[255,180,150]:[255,255,255],mw:0})}
 const nx=.3,ny=.8,nz=.52,nl=Math.hypot(nx,ny,nz);
 for(let i=0;i<1600;i++){let x,y,z,g=0;do{const u=rnd()*2-1,t=rnd()*6.2832,q=Math.sqrt(1-u*u);x=q*Math.cos(t);y=u;z=q*Math.sin(t)}while(Math.abs((x*nx+y*ny+z*nz)/nl)>.05+.17*rnd()*rnd()&&++g<80);a.push({x,y,z,r:.0004+rnd()*.0008,ph:rnd()*6.28,c:rnd()<.5?[200,210,255]:[255,235,210],mw:1})}
 return a})();
const NEB=[[.5,.25,-.8,[110,70,200],.34],[-.7,.4,.6,[60,120,210],.3],[.1,-.6,.8,[200,80,130],.26],[-.3,.5,-.7,[70,180,170],.22]];
function glow(x,y,z,r0,r1,c,a0,a1,seg){seg=seg||40;if(M.n+seg*6>M.max)return;const rx=CM.rx,rz=CM.rz,ux=CM.ux,uy=CM.uy,uz=CM.uz,nx=-CM.dx,ny=-CM.dy,nz=-CM.dz;
 for(let k=0;k<seg;k++){const p0=k/seg*6.2832,p1=(k+1)/seg*6.2832,c0=Math.cos(p0),s0=Math.sin(p0),c1=Math.cos(p1),s1=Math.sin(p1);
  const ax=rx*c0+ux*s0,ay=uy*s0,az=rz*c0+uz*s0,bx=rx*c1+ux*s1,by=uy*s1,bz=rz*c1+uz*s1;
  vt(x+ax*r0,y+ay*r0,z+az*r0,nx,ny,nz,c,a0);vt(x+bx*r0,y+by*r0,z+bz*r0,nx,ny,nz,c,a0);vt(x+bx*r1,y+by*r1,z+bz*r1,nx,ny,nz,c,a1);
  vt(x+ax*r0,y+ay*r0,z+az*r0,nx,ny,nz,c,a0);vt(x+bx*r1,y+by*r1,z+bz*r1,nx,ny,nz,c,a1);vt(x+ax*r1,y+ay*r1,z+az*r1,nx,ny,nz,c,a1)}}
let spaceMax=0;
function spacePass(sa,spk){const C_=[CM.Cx,CM.Cy,CM.Cz],bl=bodiesList();let dmin=1e12;
 for(const o of bl){const d=Math.hypot(C_[0]-o.cx,C_[1]-o.cy,C_[2]-o.cz)-o.R;if(d<dmin)dmin=d}
 const nr=Math.max(.6,Math.min(2500,dmin*.08)),fa=1.2e8;
 gl.useProgram(prog);resetU();gl.uniformMatrix4fv(loc.uM,false,matrix(nr,fa));gl.uniform3f(loc.uCam,C_[0],C_[1],C_[2]);gl.uniform2f(loc.uFD,1e13,2e13);gl.uniform1f(loc.uAmb,1);
 gl.disable(gl.DEPTH_TEST);gl.enable(gl.BLEND);gl.blendFunc(gl.ONE,gl.ONE_MINUS_SRC_ALPHA);gl.depthMask(false);
 // stars + nebulae (always behind everything)
 M=MS;MS.n=0;const D=6e6;
 for(const q of NEB){glow(C_[0]+q[0]*D,C_[1]+q[1]*D,C_[2]+q[2]*D,0,D*(.5+q[4]),q[3],Math.round(q[4]*110*sa),0,24)}
 for(const s of STARS){const tw=s.mw?.55:(.62+.38*Math.sin(fr*.045+s.ph)),a=Math.round(255*sa*tw);if(a<4)continue;bb(C_[0]+s.x*D,C_[1]+s.y*D,C_[2]+s.z*D,s.r*D,s.c,a)}
 gl.uniform1f(loc.uEm,1);drawMesh(MS);gl.uniform1f(loc.uEm,0);
 if(spk>.02){
  gl.enable(gl.DEPTH_TEST);gl.depthFunc(gl.LEQUAL);gl.disable(gl.BLEND);gl.depthMask(true);gl.uniform1f(loc.uAmb,.26);
  const bv=[CM.dx,CM.dy,CM.dz],vis=[];
  for(const o of bl){const dx=o.cx-C_[0],dy=o.cy-C_[1],dz=o.cz-C_[2];if(dx*bv[0]+dy*bv[1]+dz*bv[2]<-o.R*1.2)continue;vis.push(o);
   const st=PST[o.name]||PST.Moon,pb=planetBuf(o);gl.uniform3f(loc.uOff,o.cx,o.cy,o.cz);gl.uniform1f(loc.uSc,o.R);const ang=fr*st.spin;gl.uniform2f(loc.uRot,Math.cos(ang),Math.sin(ang));
   gl.uniform1f(loc.uEm,o.b.sun?1:0);gl.uniform4f(loc.uRim,st.rim[0]/255,st.rim[1]/255,st.rim[2]/255,st.rim[3]);gl.uniform1f(loc.uLd,o.b.sun?.5:0);
   drawStatic(SBUF.P,SBUF.N,pb.C,SG.n)}
  resetU();gl.uniform1f(loc.uAmb,.26);
  // translucent layers: rings, atmosphere halos, solar corona
  gl.enable(gl.BLEND);gl.blendFunc(gl.ONE,gl.ONE_MINUS_SRC_ALPHA);gl.depthMask(false);
  gl.uniform1f(loc.uEm,.9);
  for(const o of vis){const st=PST[o.name];if(!st||!st.ring||!o.b.rg)continue;const rb=ringBuf(o);gl.uniform3f(loc.uOff,o.cx,o.cy,o.cz);gl.uniform1f(loc.uSc,o.R);drawStatic(rb.P,rb.N,rb.C,rb.n)}
  resetU();gl.uniform1f(loc.uEm,1);M=MS;MS.n=0;
  for(const o of vis){const st=PST[o.name]||{},R=o.R;
   if(o.b.sun){const t=fr*.004;glow(o.cx,o.cy,o.cz,R*.97,R*1.5,[255,150,40],200,0,64);glow(o.cx,o.cy,o.cz,R*.97,R*2.6,[255,110,20],55,0,64);glow(o.cx,o.cy,o.cz,R*.97,R*3.6,[255,90,10],12,0,48);
    for(let k=0;k<14;k++){const a=k/14*6.2832+t*(k%2?1:-1),l=R*(1.7+.7*Math.sin(k*3.1+fr*.01)),w=.13+.05*(k%3);const cx_=Math.cos(a),sy_=Math.sin(a),px=CM.rx*cx_+CM.ux*sy_,py=CM.uy*sy_,pz=CM.rz*cx_+CM.uz*sy_,qx=-CM.rx*sy_+CM.ux*cx_,qy=CM.uy*cx_,qz=-CM.rz*sy_+CM.uz*cx_;
     const ax=o.cx+px*R,ay=o.cy+py*R,az=o.cz+pz*R,tx=o.cx+px*l,ty=o.cy+py*l,tz=o.cz+pz*l,col=[255,190,80];
     vt(ax-qx*R*w,ay-qy*R*w,az-qz*R*w,0,0,1,col,150);vt(ax+qx*R*w,ay+qy*R*w,az+qz*R*w,0,0,1,col,150);vt(tx,ty,tz,0,0,1,col,0)}}
   else if(st.atm){const c=[st.atm[0],st.atm[1],st.atm[2]];glow(o.cx,o.cy,o.cz,R*.992,R*1.1,c,Math.round(st.atm[3]*255),0,72)}}
  drawMesh(MS);resetU()}
 M=MO;gl.depthMask(true);gl.disable(gl.BLEND)}
// planet world positions for labels
T3.labels=function(){const out=[];if(SPK()<=.02)return out;for(const o of bodiesList()){if(o.name=='Moon')continue;const q=proj(o.cx,o.cy,o.cz);if(!q)continue;const r=o.R*q[2];if(r>H*.45||q[0]<-r||q[0]>W+r||q[1]<-r||q[1]>H+r)continue;out.push({o,x:q[0],y:q[1]+r*(o.b.sun?1.3:1)+16,r})}return out};

// ===== 3D v2: ground-aware shadows (also fixes the old sign bug that mirrored shadows on hills) =====
let CY=0;
function gnd(x,y){let bb_=null,bd=1e18;
 if(y<-2600){for(const o of bodiesList()){const dx=x-o.pb.x,dy=y-o.pb.y,d=Math.hypot(dx,dy);if(d<o.R*1.6+300&&d<bd){bd=d;bb_=o.pb}}if(!bb_)return null}
 if(!bb_){const g0=hgt(x),s=(hgt(x+6)-hgt(x-6))/12,l=Math.hypot(s,1);return[x,g0,-s/l,1/l]}
 const a=Math.atan2(y-bb_.y,x-bb_.x),r=bsf(bb_,a);return[bb_.x+Math.cos(a)*r,-(bb_.y+Math.sin(a)*r),Math.cos(a),-Math.sin(a)]}
function shadow(x,z,r,rz,y2){const g=gnd(x,y2==null?CY:y2);if(!g)return;const S=M;M=MA;const seg=10,col=[0,0,0],tx=g[3],ty=-g[2],nx=g[2],ny=g[3],px=g[0]+nx*1.4,py=g[1]+ny*1.4,rr_=rz||r*.7;
 if(M.n+seg*3<=M.max)for(let k=0;k<seg;k++){const p0=k/seg*6.2832,p1=(k+1)/seg*6.2832;tri(px,py,z,px+tx*Math.cos(p0)*r,py+ty*Math.cos(p0)*r,z+Math.sin(p0)*rr_,px+tx*Math.cos(p1)*r,py+ty*Math.cos(p1)*r,z+Math.sin(p1)*rr_,nx,ny,0,col,70)}M=S}
// ===== planet / Moon surface slabs: the playable terrain (with craters, digging and tunnels) on every world =====
function slab(b,cols){const R=b.R,d0=CM.d0,a0=Math.atan2(cam.y-b.y,cam.x-b.x),span=Math.min(Math.PI,(d0*1.9+900)/R+.015),stepL=Math.max(14,Math.min(500,d0/38)),n=Math.max(10,Math.min(420,Math.ceil(span*2*R/stepL)));
 const top=rgb(cols[1]),rim=rgb(cols[0]),rock=rgb(cols[2]),cen=[rock[0]*.5,rock[1]*.5,rock[2]*.5],topdk=[top[0]*.74,top[1]*.74,top[2]*.74],X0=b.x,Y0=-b.y;
 const zr=Math.max(ZS,d0*2.5+500),sw=Math.max(300,Math.round(zr/3/100)*100),zs0=Math.floor((T3.fz-zr)/sw)*sw,nk=Math.ceil(2*zr/sw)+1,zE=zs0+nk*sw;
 let pa=a0-span,pr=bsf(b,pa),px=X0+Math.cos(pa)*pr,py=Y0-Math.sin(pa)*pr,pix=X0+Math.cos(pa)*(pr-26),piy=Y0-Math.sin(pa)*(pr-26);
 for(let i=1;i<=n;i++){if(M.n+nk*6+40>M.max)return;
  const a=a0-span+2*span*i/n,r=bsf(b,a),qx=X0+Math.cos(a)*r,qy=Y0-Math.sin(a)*r,qix=X0+Math.cos(a)*(r-26),qiy=Y0-Math.sin(a)*(r-26),am=(a+pa)/2,nx=Math.cos(am),ny=-Math.sin(am),cell=Math.floor(a*R/120),zi0=Math.round(zs0/sw);
  for(let k=0;k<nk;k++){const za=zs0+k*sw,zb_=za+sw,ci=cell+k+zi0,vv=(ci&1)?1:.92,nv=.86+.2*h3(cell,k+zi0,1)+.08*h3(cell>>2,(k+zi0)>>1,5),c=[top[0]*vv*nv,top[1]*vv*nv,top[2]*vv*nv];quad(px,py,za,qx,qy,za,qx,qy,zb_,px,py,zb_,nx,ny,0,c,255)}
  for(const zz of[zs0,zE]){const nz=zz<zE?-1:1;
   quad(px,py,zz,qx,qy,zz,qix,qiy,zz,pix,piy,zz,0,0,nz,topdk,255);
   vt(pix,piy,zz,0,0,nz,rim,255);vt(qix,qiy,zz,0,0,nz,rim,255);vt(X0,Y0,zz,0,0,nz,cen,255)}
  pa=a;pr=r;px=qx;py=qy;pix=qix;piy=qiy}}
function slabs(){const d0=CM.d0;for(const o of bodiesList()){const R=o.R;if(d0>Math.max(1.2*R,1600))continue;const b=o.pb;if(Math.hypot(cam.x-b.x,cam.y-b.y)>R+d0*2.8+3500)continue;slab(b,o.b.c)}}
function earthR(){return Math.min(60000,Math.max(2600,CM.d0*5+1800))}
function earthLayer(){const alt=-cam.y;T3.earthOn=0;if(alt>4500+CM.d0*2)return;T3.earthOn=1;terrain();trees();scatter();clouds();skyline()}
// ===== infinite ground: camera-following terrain with a fine inner area and a coarse outer area; fog hides the far edge =====
function terrain(){const R2=earthR(),R1=Math.max(1400,Math.min(R2,CM.d0*2.4)),fx=cam.x,fz=T3.fz,top=rgb(MP.top||'#4a9a3a'),s1=Math.max(10,Math.min(400,Math.round(R1/110/10)*10)),s2=Math.max(s1,Math.round(R2/70/10)*10),zc1=Math.max(90,s1*8),zc2=Math.max(zc1,s2*4);
 const ix0=Math.floor((fx-R1)/s1)*s1,ix1=fx+R1,iz0=Math.floor((fz-R1)/zc1)*zc1,iz1=fz+R1;
 const layer=(R,st,zc,inner)=>{const x0=Math.floor((fx-R)/st)*st,x1=fx+R,z0=Math.floor((fz-R)/zc)*zc,z1=fz+R,lo=inner?0:-2;
  for(let xa=x0;xa<x1;xa+=st){const xb=xa+st,ya=(MP.w?0:hgt(xa))+lo,yb=(MP.w?0:hgt(xb))+lo,sl=Math.hypot(yb-ya,st)||1,nx=-(yb-ya)/sl,ny=st/sl,xi=Math.floor(xa/st);
   for(let za=z0;za<z1;za+=zc){const zb_=za+zc;if(!inner&&xa>=ix0&&xb<=ix1&&za>=iz0&&zb_<=iz1)continue;if(M.n+6>M.max)return;
    const zi=Math.floor(za/zc),v=((xi+zi)&1)?1:(inner?.93:.96),nv=.97+.06*hsh(xi*7.1+zi*3.3),c=[top[0]*v*nv,top[1]*v*nv,top[2]*v*nv];
    quad(xa,ya,za,xb,yb,za,xb,yb,zb_,xa,ya,zb_,nx,ny,0,c,255)}}};
 layer(R2,s2,zc2,0);layer(R1,s1,zc1,1);if(MP.w)water(R2)}
function trees(){if(!MP.tree)return;const tc=rgb(MP.tc||'#2f7a2f'),R=Math.max(1400,Math.min(9000,CM.d0*2)),zc=1500;
 for(let i=Math.floor((T3.fz-R)/zc);i<=Math.ceil((T3.fz+R)/zc);i++)for(let k=Math.floor((cam.x-R)/110);k<=Math.ceil((cam.x+R)/110);k++){const h=hsh(k*1.13+i*57.7);if(h<.74||FT[k]>fr)continue;
  const x=k*110+hsh(k+i*9.3+.3)*70,z=i*zc+hsh(k*.7+i*3.1+.7)*zc,y=hgt(x),s=.7+hsh(k+i*5.5+1.9)*.9,t=(110+h*110)*s;if(M.n+300>M.max)return;
  if(MP.tree==3){const g=[58,122,58];cyl(x,y,z,x,y+t*.8,z,5,5,g,255,6);sph(x,y+t*.8,z,5,5,5,g,255,2);cyl(x,y+t*.45,z,x-t*.22,y+t*.45,z,3.5,3.5,g,255,5);cyl(x-t*.22,y+t*.45,z,x-t*.22,y+t*.7,z,3.5,3.5,g,255,5);cyl(x,y+t*.55,z,x+t*.2,y+t*.55,z,3.5,3.5,g,255,5);cyl(x+t*.2,y+t*.55,z,x+t*.2,y+t*.78,z,3.5,3.5,g,255,5)}
  else{cyl(x,y,z,x,y+t*.45,z,5,4,[90,58,30],255,6);if(MP.tree==2){cyl(x,y+t*.25,z,x,y+t*.7,z,t*.26,t*.06,tc,255,7);cyl(x,y+t*.55,z,x,y+t*1.05,z,t*.18,0,tc,255,7)}else sph(x,y+t*.7,z,t*.34,t*.34,t*.34,tc,255,1)}}}
function scatter(){if(CM.d0>4200||MP.city)return;const R=Math.min(4200,Math.max(1400,CM.d0*2)),zc=600;
 for(let j=Math.floor((T3.fz-R)/zc);j<=Math.ceil((T3.fz+R)/zc);j++)for(let i=Math.floor((cam.x-R)/34);i<=Math.ceil((cam.x+R)/34);i++){const h=hsh(i*1.7+.31+j*13.7);if(h>.1)continue;const x=i*34+hsh(i+.4+j)*30,z=j*zc+hsh(i+.9+j*2.2)*zc,y=hgt(x),t=hsh(i*3.3+.2+j);if(M.n+200>M.max)return;
  if(t<.34){const r=4+hsh(i+.5)*9,g=MP.n=='Snow'?[168,174,184]:MP.n=='Desert'?[170,130,90]:[122,122,126];sph(x,y+r*.3,z,r*1.2,r*.8,r,g,255,2);if(MP.n=='Snow')sph(x,y+r*.75,z,r*.9,r*.3,r*.75,[245,248,255],255,2)}
  else if(t<.62&&MP.tree!=3){const r=7+hsh(i+.7)*8,g=MP.n=='Snow'?[210,226,232]:rgb(MP.tc||'#2f7a2f');sph(x,y+r*.55,z,r,r*.75,r,[g[0]*.9,g[1]*1.05,g[2]*.9],255,2)}
  else if(MP.tree!=2&&MP.n!='Snow'){const col=[[255,90,120],[255,220,80],[190,110,255],[255,255,255]][Math.floor(hsh(i+1.1)*4)],ht=8+hsh(i+.2)*8;cyl(x,y,z,x,y+ht,z,.7,.7,[60,140,60],255,4);sph(x,y+ht,z,3.4,2.4,3.4,col,255,2)}
  else if(MP.tree==3){cyl(x,y,z,x+3,y+7,z,1,1,[110,130,60],255,3)}}}
// mountains (or city skyline) scattered in every direction around the camera, so the world has no edge
function skyline(){const R2=earthR(),cs=Math.max(1500,R2*.22),sc=Math.max(1,R2/6500),fx=cam.x,fz=T3.fz;if(MP.w||!MP.city)return;
 for(let i=Math.floor((fx-R2)/cs);i<=Math.ceil((fx+R2)/cs);i++)for(let j=Math.floor((fz-R2)/cs);j<=Math.ceil((fz+R2)/cs);j++){
  const h=hsh(i*3.7+j*11.3+.2);if(h<.45)continue;const x=i*cs+hsh(i+j*5.1)*cs*.8,z=j*cs+hsh(j+i*7.7)*cs*.8,d=Math.hypot(x-fx,z-fz);if(d<R2*.5||d>R2*.97)continue;if(M.n+320>M.max)return;const y=hgt(x)-20;
  if(MP.city){const bh=(300+h*1500)*Math.min(sc,3),bw=(140+hsh(i+j)*200)*Math.min(sc,3),g=60+hsh(i*2+j)*70;box(x,y+bh/2,z,bw,bh/2,bw,0,[g,g+8,g+22],255);for(let w=1;w<bh/90;w++)if(hsh(i+j+w*.37)>.4)quad(x-bw*.6,y+w*90,z-bw-1,x+bw*.6,y+w*90,z-bw-1,x+bw*.6,y+w*90+30,z-bw-1,x-bw*.6,y+w*90+30,z-bw-1,0,0,-1,[250,230,150],255)}
  else{const mh=(600+h*1500)*sc,mr=mh*(.8+hsh(i+j*.3)*.5),mc=MP.n=='Desert'?[176,128,86]:MP.n=='Snow'?[188,204,224]:mapI==3?[44,50,78]:[96,112,134];cyl(x,y,z,x,y+mh,z,mr,0,mc,255,7);
   if(mh>1400*sc&&MP.n!='Desert')cyl(x,y+mh*.7,z,x,y+mh,z,mr*.3,0,mapI==3?[150,160,200]:[246,249,255],255,7)}}}
function water(R){const S=M;M=MA;const wc=[40,150,230],w0=-WL,st=Math.max(40,Math.round(R/90/10)*10),x0=Math.floor((cam.x-R)/st)*st,x1=cam.x+R,bs=12,fz=T3.fz,y_=(x,z)=>w0+Math.sin(x*.012+fr*.05+z*.004)*4+Math.sin(x*.031-fr*.07+z*.01)*2;
 for(let xa=x0;xa<x1;xa+=st){const xb=xa+st;for(let k=0;k<bs;k++){if(M.n+12>M.max)break;const za=fz-R+k*2*R/bs,zb_=za+2*R/bs;quad(xa,y_(xa,za),za,xb,y_(xb,za),za,xb,y_(xb,zb_),zb_,xa,y_(xa,zb_),zb_,0,1,0,wc,112)}}
 box(cam.x,w0/2-4,fz,R,w0/2-4,R,0,wc,70);M=S}
// ===== weather =====
function weather3d(){if(SPK()>.5||!wthr||wthr=='clear'||wthr=='fog')return;const ext=Math.max(500,Math.min(2600,CM.d0*.9)),F=[cam.x,-cam.y,T3.fz],sc=Math.max(1,CM.d0/900),S=M;M=MA;
 if(wthr=='rain'||wthr=='storm'){const n=wthr=='storm'?340:230;for(let i=0;i<n;i++){const x=F[0]+(hsh(i*1.37)*2-1)*ext*1.3,z=F[2]+(hsh(i*2.11)*2-1)*ext*1.1,y=F[1]+ext*.9-((fr*(18+i%7)+hsh(i)*3000)%(ext*1.6));cyl(x,y,z,x-6*sc,y-30*sc,z,.7*sc,.4*sc,[175,198,255],150,3)}}
 else if(wthr=='snow'){for(let i=0;i<300;i++){const x=F[0]+(hsh(i*1.37)*2-1)*ext*1.3+Math.sin(fr*.03+i)*14,z=F[2]+(hsh(i*2.11)*2-1)*ext*1.1,y=F[1]+ext*.9-((fr*(2+i%3)+hsh(i)*3000)%(ext*1.6));bb(x,y,z,2.4*sc,[255,255,255],225)}}
 M=S}
// ===== 3D versions of effects that used to be 2D-only (tornado, tsunami, meteors, UFOs, worms, ropes, radiation, waypoints) =====
const hzOf=h=>h.fix?(h.ez!=null?h.ez:T3.sz):h.p?(h.e.ez||0):h.m?0:(h.z.ez||0);
function funnel(x,y0,z,al,sc){const S=M;M=MA;let px=x,py=y0;
 for(let i=0;i<14;i++){const nx=x+Math.sin(fr*.12+(i+1)*.55)*(i+1)*4*sc,ny=y0+(i+1)*70*sc,r0=(14+i*13)*sc,r1=(14+(i+1)*13)*sc,g=92+i*4;cyl(px,py,z,nx,ny,z,r0,r1,[g,g,g+10],Math.max(26,Math.round(170*al-i*9)),10);px=nx;py=ny}
 for(let j=0;j<16;j++){const t=fr*.16+j*.9,hh=((j*53+fr*3)%900)*sc,rad=(18+hh*.2)*sc;sph(x+Math.cos(t)*rad,y0+hh,z+Math.sin(t)*rad,5*sc,3*sc,5*sc,[88,66,44],255,2)}M=S}
function wave3(w){const x=w.x,d=w.d,y0=hgt(x),q=(a,b,c,t)=>[lerp(lerp(a[0],b[0],t),lerp(b[0],c[0],t),t),lerp(lerp(a[1],b[1],t),lerp(b[1],c[1],t),t)],A=[x-d*200,y0],B=[x-d*60,y0+80],Cc=[x+d*40,y0+280],D_=[x+d*170,y0+250],E_=[x+d*130,y0+150],F=[x+d*190,y0],pts=[];
 for(let i=0;i<=8;i++)pts.push(q(A,B,Cc,i/8));for(let i=1;i<=6;i++)pts.push(q(Cc,D_,E_,i/6));pts.push(F);const S=M;M=MA;const bs=8;
 for(let i=0;i<pts.length-1;i++){const p=pts[i],n=pts[i+1],dx=n[0]-p[0],dy=n[1]-p[1],l=Math.hypot(dx,dy)||1,nx=-dy/l*d,ny=dx/l*d,k0=i/pts.length,c=[40+k0*60,150+k0*70,230];
  for(let k=0;k<bs;k++){const za=fz0-ZW+k*2*ZW/bs,zb_=za+2*ZW/bs;quad(p[0],p[1],za,n[0],n[1],za,n[0],n[1],zb_,p[0],p[1],zb_,nx,ny,0,c,205)}}
 for(let k=0;k<12;k++){const z=T3.fz-4000+(k+.5)*8000/12;sph(Cc[0],Cc[1]+8,z,22,14,22,[255,255,255],235,2)}M=S}
function met3(m){if(m.ez==null)m.ez=T3.sz;const z=m.ez,x=m.x,y=-m.y,v=Math.hypot(m.vx,m.vy)||1,ux=m.vx/v,uy=-m.vy/v,r=m.r,S=M;M=MA;
 for(let k=1;k<=12;k++){const t=k/12,c=t<.35?[255,190,60]:t<.7?[255,100,20]:[90,60,50];bb(x-ux*r*k*1.1,y-uy*r*k*1.1,z,r*(1.15-t*.8),c,Math.round(210*(1-t)))}
 sph(x,y,z,r*2.1,r*2.1,r*2.1,[255,150,50],70,2);M=S;
 sph(x,y,z,r*.95,r*.82,r*.9,[84,68,58],255,1);sph(x+r*.5,y+r*.2,z+r*.3,r*.5,r*.45,r*.5,[70,56,48],255,2);sph(x-r*.4,y-r*.3,z-r*.4,r*.42,r*.4,r*.42,[96,78,66],255,2);sph(x+ux*r*.35,y+uy*r*.35,z-r*.2,r*.32,r*.32,r*.32,[255,122,26],255,2)}
function ufo3(u){const x=u.x,y=-u.y,z=u.ez||0;sph(x,y,z,46,9,46,[154,164,178],255,1);sph(x,y-1,z,48,3,48,[110,118,130],255,2);
 const S=M;M=MA;sph(x,y+4,z,26,14,26,[110,224,255],190,1);if(u.sh>0)cyl(x,y-6,z,x,y-320,z,6,34,[255,70,70],80,8);M=S;
 for(let k=0;k<8;k++){const a=fr*.06+k*.785,c=u.sh>0?[255,70,70]:((fr>>3)+k)%3?[255,255,70]:[80,255,80];sph(x+Math.cos(a)*36,y-2,z+Math.sin(a)*36,3.4,3.4,3.4,c,255,2)}}
function worm3(w){const n=w.pts.length;for(let j=n-1;j>=0;j--){const p=w.pts[j],r=150+270*(1-j/n),c=j%2?[123,58,156]:[149,82,184];sph(p.x,-p.y,0,r,r,r,c,255,1)}
 const h=w.pts[0],r=420,ca=Math.cos(w.a),sa=Math.sin(w.a),mx=h.x+ca*r*.45,my=-(h.y+sa*r*.45);sph(mx,my,0,r*.62,r*.62,r*.62,[42,10,28],255,1);
 for(let k=0;k<10;k++){const a=w.a-1.2+k*.27+.1,tx=h.x+ca*r*.45+Math.cos(a)*r*.6,ty=-(h.y+sa*r*.45+Math.sin(a)*r*.6),bx_=h.x+ca*r*.45+Math.cos(a)*r*.38,by_=-(h.y+sa*r*.45+Math.sin(a)*r*.38);cyl(tx,ty,0,bx_,by_,0,r*.05,0,[255,255,255],255,5)}
 for(const s of[-1,1])sph(h.x-sa*s*r*.6-ca*r*.1,-(h.y+ca*s*r*.6-sa*r*.1),s*r*.35,r*.14,r*.14,r*.14,[255,255,70],255,2)}
function rope3(){for(const r of RP){const a=hxy(r.a),b=hxy(r.b),za=hzOf(r.a),zb_=hzOf(r.b),d=Math.hypot(a.x-b.x,a.y-b.y),sag=Math.max(0,r.len-d)*.6+4,cx=(a.x+b.x)/2,cy=(a.y+b.y)/2+sag;let px=a.x,py=a.y,pz=za;
  for(let i=1;i<=10;i++){const t=i/10,u=1-t,qx=u*u*a.x+2*u*t*cx+t*t*b.x,qy=u*u*a.y+2*u*t*cy+t*t*b.y,qz=lerp(za,zb_,t);cyl(px,-py,pz,qx,-qy,qz,1.7,1.7,[168,116,58],255,5);px=qx;py=qy;pz=qz}}
 if(RA){const a=hxy(RA);sph(a.x,-a.y,hzOf(RA),7,7,7,[255,204,51],255,1)}}
function fx3d(){
 for(const w of TN){if(w.ez==null)w.ez=(w.tg&&w.tg.ez!=null)?w.tg.ez:T3.sz;funnel(w.x,hgt(w.x),w.ez,Math.min(1,w.l/60),1)}
 for(const w of TSU)wave3(w);
 for(const m of MET)met3(m);
 for(const m of PMT)met3(m);
 for(const d of PDS){const top=-pTop(d.b,d.x);if(d.t=='tornado'){if(d.ez==null)d.ez=T3.sz;funnel(d.x,top,d.ez,Math.min(1,d.l/90,(d.m-d.l)/60),1)}
  else if(d.t=='volcano'){if(d.ez==null)d.ez=T3.sz;cyl(d.x,top-6,d.ez,d.x,top+150,d.ez,200,40,[74,71,66],255,9);const S=M;M=MA;sph(d.x,top+150,d.ez,44,10,44,[255,102,0],230,2);bb(d.x,top+170,d.ez,60+Math.sin(fr*.2)*10,[255,140,40],150);M=S}}
 for(const u of UF)ufo3(u);
 for(const s of US){const S=M;M=MA;sph(s.x,-s.y,T3.sz,7,7,7,[120,255,170],230,2);cyl(s.x,-s.y,T3.sz,s.x-s.vx*2,-(s.y-s.vy*2),T3.sz,3,.5,[120,255,170],160,4);M=S}
 for(const w of SW)worm3(w);
 rope3();
 for(const r of RAD){const el=fr-r.t0,left=Math.max(0,r.life-el),al=Math.min(1,left/200)*Math.min(1,el/30),pul=.75+.25*Math.sin(fr*.08),gh=Math.min(420,r.r*.55),S=M;M=MA;
  const g0=hgt(r.x),n=14;for(let i=0;i<n;i++){const xa=r.x-r.r+i*2*r.r/n,xb=xa+2*r.r/n;quad(xa,hgt(xa),T3.fz-4000,xb,hgt(xb),T3.fz-4000,xb,hgt(xb)+gh*(.7+.3*Math.sin(xb/90+fr*.05)),T3.fz-4000,xa,hgt(xa)+gh*(.7+.3*Math.sin(xa/90+fr*.05)),T3.fz-4000,0,0,-1,[150,255,60],Math.round(150*al*pul));
   quad(xa,hgt(xa),T3.fz+4000,xb,hgt(xb),T3.fz+4000,xb,hgt(xb)+gh*.8,T3.fz+4000,xa,hgt(xa)+gh*.8,T3.fz+4000,0,0,1,[150,255,60],Math.round(90*al*pul))}
  for(const ex of[r.x-r.r,r.x+r.r])cyl(ex,hgt(ex),0,ex,hgt(ex)+120,0,3,3,[255,220,0],Math.round(220*al),5);M=S}
 for(const w of WPT){const g=hgt(w.x);cyl(w.x,g,T3.sz,w.x,g+40,T3.sz,1.4,1.4,[210,210,210],255,4);sph(w.x,g+44,T3.sz,5,5,5,[230,40,40],255,1)}
 if(DRG&&gd2&&gd2.e&&!gd2.e.rm){const S=M;M=MA;sph(gd2.p.x,-gd2.p.y,gd2.e.ez||0,15,15,15,[255,221,0],110,1);M=S}}

// ===== 3D v2: richer characters, weapons, props, vehicles, animals, buildings =====
const ZO=[0,0,0,-4,-4,4,4,-3,-3,3,3],HAIR=[[58,40,26],[107,74,42],[201,164,90],[34,34,34],[138,58,26],[90,60,40]];
function wpn(t,ox,oy,oz,ang,len,s){const c=Math.cos(ang),sn=Math.sin(ang),U=(u,v)=>[ox+u*c-v*sn,oy+u*sn+v*c],L=len;
 const bx=(u0,u1,v,hh,hz,col,da)=>{const a=U((u0+u1)/2*L,v*s);box(a[0],a[1],oz,(u1-u0)/2*L,hh*s,hz*s,ang+(da||0),col)},
  cy_=(u0,u1,v,r,col,z0,sg)=>{const a=U(u0*L,v*s),b=U(u1*L,v*s);cyl(a[0],a[1],oz+(z0||0)*s,b[0],b[1],oz+(z0||0)*s,r*s,r*s,col,255,sg||6)},
  sp_=(u,v,r,col)=>{const a=U(u*L,v*s);sph(a[0],a[1],oz,r*s,r*s,r*s,col,255,1)},dkc=[40,40,46],wd=[140,90,50],mt=[95,100,110];
 switch(t){
 case'Pistol':bx(0,1,1.6,2.4,2,[70,72,80]);bx(0,.7,-.6,1.5,1.7,dkc);bx(.04,.3,-5,4.2,1.8,[90,62,36],-.22);cy_(.98,1.04,1.6,1,[20,20,24],0,5);break;
 case'Shotgun':cy_(.08,1,1.8,1.5,dkc,1.2);cy_(.08,1,1.8,1.5,dkc,-1.2);bx(.45,.72,-.6,1.4,2.2,wd);bx(-.32,.08,-1.6,3.2,2,wd,-.1);bx(0,.18,0,2.2,2.2,mt);break;
 case'Rocket':cy_(-.25,1,0,4.2,[72,88,62],0,9);cy_(-.32,-.25,0,5.6,dkc,0,9);cy_(1,1.28,0,4.2,[215,60,40],0,9);bx(.3,.4,5,1.2,1,dkc);bx(.2,.32,-5,4,1.6,wd);break;
 case'Rifle':bx(0,.78,0,2.2,2,[60,62,70]);cy_(.78,1.15,.4,1.1,dkc);cy_(.2,.56,4.2,1.7,[40,44,52],0,8);sp_(.2,4.2,1.8,[90,190,255]);bx(-.3,.02,-1.4,3,1.8,wd,-.12);bx(.3,.4,-5.2,3.2,1.5,dkc,.2);break;
 case'Laser':bx(0,.9,0,2.8,2.4,[122,150,192]);bx(.2,.8,3.2,.8,1.6,[60,230,255]);sp_(1,0,3.4,[110,240,255]);bx(-.12,.1,-2,3,1.8,[70,76,96]);break;
 case'Minigun':{cy_(0,.4,0,3.8,[70,72,80],0,9);for(let k=0;k<6;k++){const a=fr*.35+k*1.0472,v=Math.cos(a)*2.3,zo=Math.sin(a)*2.3;cy_(.38,1,v,.9,[48,48,54],zo,5)}bx(.05,.3,-5.6,2.4,2.4,[80,90,60]);break}
 case'Flamethrower':cy_(-.12,.45,5,3.2,[190,70,50],1.8,8);cy_(-.12,.45,5,3.2,[190,70,50],-1.8,8);cy_(.45,1,0,1.5,dkc);sp_(1.03,0,2.4,[255,160,40]);bx(0,.4,-1,2.2,2.2,mt);break;
 case'Knife':cy_(.3,1,0,1.3,[220,224,232],0,4);cy_(0,.3,0,1.7,[60,40,28]);bx(.28,.33,0,3.2,1,[150,150,160]);break;
 case'Sword':case'Katana':cy_(.22,.96,0,2.1,[222,226,236],0,4);cy_(.9,1.02,0,.5,[222,226,236],0,4);bx(.17,.23,0,6,1.4,[212,170,60]);cy_(0,.17,0,1.7,[90,56,34]);sp_(-.01,0,2.4,[212,170,60]);break;
 case'Axe':cy_(0,1,0,1.6,wd);bx(.74,.96,5,6.4,1.4,[170,174,184]);bx(.9,.98,5,6.4,1.5,[230,232,240]);sp_(.76,-3.5,2,mt);break;
 case'Sickle':{cy_(0,.55,0,1.5,wd);let px=.55*L,py=0,a=0;for(let k=0;k<5;k++){a+=.5;const nx=px+Math.cos(a)*.11*L,ny=py+Math.sin(a)*.11*L,p0=U(px,py),p1=U(nx,ny);cyl(p0[0],p0[1],oz,p1[0],p1[1],oz,1.6*s,.8*s,[200,204,214],255,4);px=nx;py=ny}break}
 case'Staff':cy_(-.1,1,0,1.6,wd);sp_(1.02,0,3.8,[120,200,255]);{const S=M;M=MA;sp_(1.02,0,6.6,[120,200,255]);M=S}cy_(.9,.95,0,2.6,[212,170,60],0,6);break;
 default:return 0}return 1}
function humanX(e){const p=e.p,s=e.sc*e.s*(e.t=='Shadow'?.42:1),z=e.ez||0,lod=CM.d0>3500?2:CM.d0>1400?1:0;if(lod==2||!p[0])return;
 const P=i=>[p[i].x,-p[i].y,z+ZO[i]*s],hd=P(0),hr=8.4*s,f=e.f||(e.dir||1),t=e.t,al=e.al,hk=!e.cu['0-1'];
 const hid=(e.id||e.uid||(p[0].x|0))*1,hc=e.hair?rgb(e.hair):HAIR[Math.abs(hid)%HAIR.length];
 if(hk&&al&&t!='Shadow'){for(const q of[-1,1]){sph(hd[0]+f*hr*.55,hd[1]+1.5*s,hd[2]+q*hr*.38,2.3*s,2.3*s,2*s,[245,245,245],255,2);sph(hd[0]+f*hr*.78,hd[1]+1.4*s,hd[2]+q*hr*.38,1.1*s,1.1*s,1.1*s,[20,20,24],255,2);box(hd[0]+f*hr*.7,hd[1]+4.4*s,hd[2]+q*hr*.38,.8*s,.4*s,1.8*s,.2*q*f,[60,40,30])}
  sph(hd[0]+f*hr*.97,hd[1]-.6*s,hd[2],1.3*s,1.2*s,1.2*s,[225,175,140],255,2);box(hd[0]+f*hr*.88,hd[1]-3.6*s,hd[2],.5*s,.5*s,2.4*s,0,(e.hp<(e.mh||100)*.35)?[110,30,30]:[140,50,50])}
 if(hk&&t=='Human'&&!e.z){sph(hd[0]-f*hr*.1,hd[1]+hr*.38,hd[2],hr*1.04,hr*.78,hr*1.04,hc,255,1);
  if(e.g=='f'){for(const q of[-1,1])cyl(hd[0]-f*hr*.5,hd[1],hd[2]+q*hr*.8,hd[0]-f*hr*.7,hd[1]-hr*2.4,hd[2]+q*hr*.75,1.8*s,1.2*s,hc,255,5);cyl(hd[0]-f*hr*.9,hd[1]+hr*.3,hd[2],hd[0]-f*hr*1.05,hd[1]-hr*2.6,hd[2],2.6*s,1.6*s,hc,255,5);sph(hd[0]+f*hr*.1,hd[1]+hr*.95,hd[2]+hr*.5,2.8*s,1.8*s,2.2*s,[255,85,170],255,2)}}
 if(hk){if(t=='Police'){sph(hd[0],hd[1]+hr*.55,hd[2],hr*1.1,hr*.62,hr*1.1,[29,63,154],255,1);box(hd[0]+f*hr*.9,hd[1]+hr*.42,hd[2],hr*.5,.5*s,hr*.9,0,[20,36,90]);sph(hd[0]+f*hr*.95,hd[1]+hr*.8,hd[2],1.4*s,1.4*s,1.4*s,[255,210,60],255,2)}
  else if(t=='BombSquad'){sph(hd[0],hd[1]+hr*.3,hd[2],hr*1.25,hr*1,hr*1.25,[232,122,0],255,1);box(hd[0]+f*hr*.9,hd[1]+1.5*s,hd[2],.8*s,2.6*s,hr*.9,0,[30,40,50])}
  else if(t=='Mafia'&&!e.z){cyl(hd[0],hd[1]+hr*.45,hd[2],hd[0],hd[1]+hr*.5,hd[2],hr*1.6,hr*1.6,[17,17,17],255,10);cyl(hd[0],hd[1]+hr*.5,hd[2],hd[0],hd[1]+hr*1.35,hd[2],hr*.95,hr*.8,[17,17,17],255,9);cyl(hd[0],hd[1]+hr*.52,hd[2],hd[0],hd[1]+hr*.82,hd[2],hr*.98,hr*.96,[178,34,34],255,9)}
  else if(t=='Robot'){cyl(hd[0],hd[1]+hr*.9,hd[2],hd[0],hd[1]+hr*1.9,hd[2],.8*s,.8*s,[150,150,160],255,4);sph(hd[0],hd[1]+hr*1.95,hd[2],2*s,2*s,2*s,[255,50,50],255,2);box(hd[0]+f*hr*.7,hd[1]+1.2*s,hd[2],1.2*s,2*s,hr*.85,0,[70,230,255])}
  else if(t=='Monster'||t=='Anti Monster'){for(const q of[-1,1])cyl(hd[0],hd[1]+hr*.7,hd[2]+q*hr*.55,hd[0],hd[1]+hr*1.9,hd[2]+q*hr*.95,2.2*s,0,[230,225,200],255,6)}
  else if(t=='Krampus'){const c1=P(1),h2=P(2),n=Math.min(e.ks||0,12),sw=e.sw>0;
   for(const q of[-1,1]){cyl(hd[0],hd[1]+hr*.6,hd[2]+q*hr*.5,hd[0],hd[1]+hr*2.2,hd[2]+q*hr*1.1,2.6*s,0,[233,226,201],255,6);
    sph(hd[0]+f*hr*.86,hd[1]+1.2*s,hd[2]+q*hr*.4,1.5*s,1.5*s,1.5*s,[255,40,20],255,2);
    cyl(hd[0]+f*hr*.98,hd[1]-2.4*s,hd[2]+q*hr*.28,hd[0]+f*hr*1.0,hd[1]-5.2*s,hd[2]+q*hr*.28,.8*s,0,[255,255,240],255,4)}
   cyl(hd[0]+f*hr*.7,hd[1]-hr*.5,hd[2],hd[0]+f*hr*.45,hd[1]-hr*2.4,hd[2],3.2*s,.4*s,[18,10,7],255,6);
   for(let k=0;k<7;k++){const a=k*.8976;sph(c1[0]+Math.cos(a)*hr*.95,c1[1]+hr*.1,c1[2]+Math.sin(a)*hr*.95,3.2*s,2.6*s,3.2*s,[42,28,20],255,1)}
   for(const i of[8,10]){const q=P(i);sph(q[0]+f*1.6*s,q[1]-1.2*s,q[2],3.8*s,2.6*s,3*s,[14,9,9],255,1)}
   for(let k=0;k<7;k++)sph(h2[0]-f*3*s+Math.sin(fr*.15+k)*s,h2[1]-k*3*s,h2[2]+5*s,1.3*s,1.3*s,1.3*s,[150,150,162],255,1);
   const hn=P(6);for(let k=-2;k<=2;k++)cyl(hn[0],hn[1],hn[2],hn[0]+f*(11-Math.abs(k))*s,hn[1]+(sw?-6:9)*s,hn[2]+k*2*s,.5*s,.2*s,[107,74,40],255,3);
   sph(c1[0]-f*hr*1.5,c1[1]-hr*.5,c1[2],hr*(1.1+n*.06),hr*(1.4+n*.07),hr*(1.1+n*.06),[138,106,58],255,1)}
  else if(t=='Doctor'){sph(hd[0]+f*hr*.3,hd[1]+hr*.72,hd[2]+hr*.2,3*s,.9*s,3*s,[210,230,240],255,2)}
  else if(t=='Kidnapper'){box(hd[0]+f*hr*.45,hd[1]-hr*.1,hd[2],hr*.55,hr*.55,hr*.95,0,[20,16,20])}
  else if(t=='T-Rex'){box(hd[0]+f*hr*1.4,hd[1]-hr*.35,hd[2],hr*1.1,hr*.38,hr*.55,0,[63,122,47]);box(hd[0]+f*hr*1.2,hd[1]-hr*.95,hd[2],hr*.9,hr*.16,hr*.45,0,[85,150,60]);for(let k=0;k<5;k++)cyl(hd[0]+f*(hr*.7+k*hr*.5),hd[1]-hr*.7,hd[2]+(k%2?1:-1)*hr*.35,hd[0]+f*(hr*.7+k*hr*.5),hd[1]-hr*1,hd[2]+(k%2?1:-1)*hr*.35,.5*s,0,[250,250,240],255,3);
   const hp_=P(2);let tx=hp_[0],ty=hp_[1];for(let k=1;k<=6;k++){const nx=hp_[0]-f*k*s*7,ny=hp_[1]-k*s*1.5+Math.sin(fr*.08+k)*s;cyl(tx,ty,hp_[2],nx,ny,hp_[2],(8-k)*s,(7-k)*s,[55,112,40],255,6);tx=nx;ty=ny}for(let k=0;k<4;k++)cyl(hp_[0]-f*k*s*3,hp_[1]+s*8+k*s*2,hp_[2],hp_[0]-f*k*s*3,hp_[1]+s*13+k*s*2,hp_[2],0,1.8*s,[40,90,30],255,4)}}
 if(e.preg){const a=P(1),b=P(2);sph((a[0]+b[0])/2+f*5*s,(a[1]+b[1])/2-4*s,a[2],5.6*s,5.6*s,5.6*s,rgb(e.col||'#3a7bd5'),255,1)}
 if(e.alien){for(const d of[-1,1]){cyl(hd[0]+d*3*s,hd[1]+hr*.9,hd[2],hd[0]+d*8*s,hd[1]+hr*1.9,hd[2],.6*s,.6*s,[102,255,102],255,4);sph(hd[0]+d*8*s,hd[1]+hr*1.9,hd[2],2*s,2*s,2*s,[102,255,102],255,2)}}
 if(e.fly&&al){const c=P(1),w=Math.sin(fr*.4)*8,S=M;M=MA;for(const d of[-1,1])for(const q of[-1,1]){tri(c[0],c[1],c[2]-q*3*s,c[0]+d*30*s*(e.sc||1),c[1]+(14*(e.sc||1)+w)*s*.3+8,c[2]-q*12*s,c[0]+d*22*s*(e.sc||1),c[1]-8*s,c[2]-q*10*s,0,0,-1,[255,255,255],215)}M=S}
 if(e.fz){const S=M;M=MA;for(let i=0;i<p.length;i++){const q=P(i);sph(q[0],q[1],q[2],(p[i].r+3)*s*.9,(p[i].r+3)*s*.9,(p[i].r+3)*s*.9,[140,238,255],110,2)}cyl(hd[0],hd[1]+hr,hd[2],hd[0],hd[1]+hr*2.4,hd[2],2*s,0,[200,245,255],200,5);M=S}
 if(t==EB&&al){const m=P(1),S=M;M=MA;for(let k=0;k<14;k++){const a=fr*.2+k*.449;sph(m[0]+Math.cos(a)*(30+Math.sin(fr*.2)*4)*s,m[1]+10*s+Math.sin(a*2)*5*s,m[2]+Math.sin(a)*(30)*s,2.6*s,2.6*s,2.6*s,[170,100,255],190,2)}M=S}
 if(t=='Doctor'){const c=P(1);box(c[0]+f*6.4*s,c[1]-4*s,c[2],.5*s,3*s,.8*s,0,[220,40,40]);box(c[0]+f*6.4*s,c[1]-4*s,c[2],.5*s,.9*s,2.6*s,0,[220,40,40])}
 const w=e.wep;if(w&&w.t&&(GUN[w.t]||MEL[w.t])){const h=P(6),a=typeof e.aim=='number'?e.aim:(e.f>0?0:Math.PI),len=(GUN[w.t]?30:MEL[w.t].r)*s;wpn(w.t,h[0],h[1],h[2],-a,len,s)}}
function objX(e){const p=e.p,z=e.ez||0,a=p[0],b=p[1]||p[0],t=e.t;
 if(e.k=='i'){const L=Math.hypot(b.x-a.x,b.y-a.y)||1,ang=Math.atan2(-(b.y-a.y),b.x-a.x),mx=(a.x+b.x)/2,my=-(a.y+b.y)/2;
  if(GUN[t]||MEL[t]){wpn(t,a.x,-a.y,z,ang,L,1);if(CM.d0<2200)shadow(mx,z,L*.5+4,6);return 1}
  const cl_={Immortal:[255,215,70],Zombie:[110,230,90],Heal:[255,110,150],'Bone Breaker':[235,225,200]}[t];
  if(cl_){const c=Math.cos(ang),sn=Math.sin(ang);cyl(a.x,-a.y,z,b.x,-b.y,z,3.4,3.4,[210,236,246],255,7);cyl(a.x+c*3,-a.y+sn*3,z,b.x-c*3,-b.y-sn*3,z,2.6,2.6,cl_,255,7);cyl(b.x,-b.y,z,b.x+c*10,-b.y+sn*10,z,.5,.2,[210,210,220],255,4);cyl(a.x-c*4,-a.y-sn*4,z,a.x,-a.y,z,1,1,[220,220,230],255,5);box(a.x-c*5,-a.y-sn*5,z,1,5,1,ang,[220,220,230]);return 1}
  if(t=='Dynamite'){for(const o of[-6,0,6])cyl(a.x+o,-a.y-8,z,a.x+o,-a.y+8,z,3.2,3.2,[200,30,30],255,6);box(a.x,-a.y,z,9,1.2,3.4,0,[230,230,220]);cyl(a.x,-a.y+8,z,a.x+3,-a.y+14,z,.5,.5,[60,40,20],255,3);const S=M;M=MA;sph(a.x+3,-a.y+14,z,2.6,2.6,2.6,[255,200,60],240,2);M=S;return 0}
  if(t=='Spike'){sph(a.x,-a.y,z,6,6,6,[120,120,125],255,1);for(let k=0;k<8;k++){const th=k*.785,ph=k%2?.6:1.2;cyl(a.x,-a.y,z,a.x+Math.cos(th)*Math.sin(ph)*11,-a.y+Math.cos(ph)*11,z+Math.sin(th)*Math.sin(ph)*11,1.4,0,[200,200,205],255,4)}return 1}
  if(t=='C4'){box(mx,my,z,13,7,6,ang,[207,199,163]);box(mx,my+7.2,z,3,.8,1.4,ang,[40,40,40]);sph(mx+8,my+7.6,z,1.3,1.3,1.3,(fr>>4)&1?[255,30,30]:[90,0,0],255,2);return 1}
  if(t=='Nuke'){const c=Math.cos(ang),sn=Math.sin(ang);cyl(a.x,-a.y,z,b.x,-b.y,z,9,9,[205,205,60],255,10);cyl(b.x,-b.y,z,b.x+c*14,-b.y+sn*14,z,9,0,[190,60,50],255,10);for(const q of[-1,1])box(a.x,-a.y+q*8,z,6,1.5,10,ang,[100,100,110]);box(mx,my,z,3,9.2,9.2,ang,[30,30,30]);return 0}
  if(t=='Grenade'){sph(a.x,-a.y,z,7,7,7,[74,106,42],255,1);cyl(a.x,-a.y+6,z,a.x,-a.y+10,z,2,2,[150,150,150],255,5);box(a.x+3,-a.y+9,z,3,.6,1,0,[190,190,190]);return 0}
  return 0}
 const r=a.r||14;
 if(t=='Crate'){const rt=-(a.rot||0);box(a.x,-a.y,z,r,r,r,rt,[160,112,58]);const c=Math.cos(rt),sn=Math.sin(rt),P_=(u,v)=>[a.x+u*c-v*sn,-a.y+u*sn+v*c];for(const[u,v]of[[1,1],[-1,1],[1,-1],[-1,-1]]){const q=P_(u*r,v*r);box(q[0],q[1],z,2.4,2.4,r+.6,rt,[110,74,34])}
  for(const zz of[-1,1]){box(a.x,-a.y,z+zz*(r+.3),r,r,.5,rt,[130,90,44]);for(const d of[-.785,.785]){box(a.x,-a.y,z+zz*(r+.6),r*1.35,2,.5,rt+d,[120,82,40])}}shadow(a.x,z,r*1.2,r,a.y);return 1}
 if(t=='Barrel'){const rt=0;cyl(a.x,-a.y-r,z,a.x,-a.y+r,z,r*.9,r*.9,[120,70,40],255,12);for(const h of[-.62,0,.62])cyl(a.x,-a.y+h*r-1.4,z,a.x,-a.y+h*r+1.4,z,r*.95,r*.95,[70,72,80],255,12);cyl(a.x,-a.y+r,z,a.x,-a.y+r+1,z,r*.84,r*.84,[150,100,60],255,12);shadow(a.x,z,r*1.2,r,a.y);return 1}
 if(t=='Ball'){sph(a.x,-a.y,z,r,r,r,[230,80,60],255,0);const rt=a.rot||0;for(let k=0;k<5;k++){const th=rt+k*1.2566;sph(a.x+Math.cos(th)*r*.78,-a.y+Math.sin(th)*r*.78,z+r*.4,r*.28,r*.28,r*.14,[255,255,255],255,2)}shadow(a.x,z,r*1.2,r,a.y);return 1}
 if(t=='Chair'){box(a.x,-a.y,z,r*.7,r*.12,r*.7,0,[140,90,50]);for(const[u,v]of[[1,1],[-1,1],[1,-1],[-1,-1]])cyl(a.x+u*r*.55,-a.y,z+v*r*.55,a.x+u*r*.55,-a.y-r*.9,z+v*r*.55,1.2,1.2,[110,70,38],255,4);box(a.x-r*.6,-a.y+r*.8,z,r*.1,r*.7,r*.7,0,[140,90,50]);for(const k of[-.4,0,.4])box(a.x-r*.6,-a.y+r*.9,z+k*r,r*.12,r*.55,r*.12,0,[110,70,38]);shadow(a.x,z,r*1.2,r,a.y);return 1}
 if(t=='Radio'||t=='Evil Radio'){const ev=t!='Radio',c=ev?[110,20,30]:[200,200,210];box(a.x,-a.y,z,r*1.1,r*.8,r*.5,0,c);cyl(a.x+r*.6,-a.y+r*.8,z,a.x+r*1.1,-a.y+r*2.2,z,.5,.5,[150,150,150],255,4);for(const q of[-.4,.4])sph(a.x+q*r,-a.y,z-r*.5,r*.32,r*.32,r*.1,[50,50,56],255,2);sph(a.x+r*.2,-a.y+r*.45,z-r*.52,r*.14,r*.14,r*.1,ev?[255,40,40]:[255,200,60],255,2);shadow(a.x,z,r*1.2,r,a.y);return 1}
 if(t=='Plank'){const L=Math.hypot(b.x-a.x,b.y-a.y),ang=Math.atan2(-(b.y-a.y),b.x-a.x),mx=(a.x+b.x)/2,my=-(a.y+b.y)/2;box(mx,my,z,L/2+4,5,22,ang,[185,138,85]);for(const q of[-.5,.5]){const u=L*q;sph(mx+u*Math.cos(ang),my+u*Math.sin(ang),z-22,1.4,1.4,.8,[110,110,116],255,2)}for(const k of[-.2,.15])box(mx,my+k,z-22.2,L/2,.4,.2,ang,[150,105,60]);shadow(mx,z,L*.5+4,20,a.y);return 1}
 return 0}
function zX(zz){const t=zz.t,x=zz.x,w=zz.w,h=zz.h,z=zz.ez||0,d=zz.d||1,c=rgb(zz.c||'#999'),dz=Math.max(46,Math.min(w*.4,150)),by=zz.alt||0,hz_=dz*.5;
 if(t=='Rocket Ship'){const A=zz.rg||0,ca=Math.cos(A),sa=Math.sin(A),cx=x,cy=by+h*.5;const R_=(u,v)=>[cx+u*ca-v*sa,cy+u*sa+v*ca];
  const p0=R_(0,-h*.42),p1=R_(0,h*.3),p2=R_(0,h*.48);cyl(p0[0],p0[1],z,p1[0],p1[1],z,w*.32,w*.32,[232,232,238],255,12);cyl(p1[0],p1[1],z,p2[0],p2[1],z,w*.32,0,c,255,12);
  const b0=R_(0,-h*.1),b1=R_(0,-h*.02);cyl(b0[0],b0[1],z,b1[0],b1[1],z,w*.325,w*.325,c,255,12);
  for(const q of[-1,0,1]){const f0=R_(q*w*.28,-h*.42),f1=R_(q*w*.7,-h*.55),f2=R_(q*w*.28,-h*.2),zq=q==0?w*.3:0,z2=q==0?-1:1;tri(f0[0],f0[1],z+zq,f1[0],f1[1],z+zq,f2[0],f2[1],z+zq,0,0,1,c,255);if(q==0){tri(f0[0],f0[1],z-w*.3,f1[0],f1[1],z-w*.3,f2[0],f2[1],z-w*.3,0,0,-1,c,255)}}
  const wn=R_(0,h*.12);sph(wn[0],wn[1],z-w*.28,w*.15,w*.15,w*.08,[60,90,120],255,1);sph(wn[0],wn[1],z-w*.33,w*.11,w*.11,w*.05,[140,200,255],255,1);const nz=R_(0,-h*.44);cyl(nz[0],nz[1],z,nz[0],nz[1]-0,z,w*.2,w*.2,[80,80,86],255,8);
  if(zz.fl>0){const S=M,fl=(40+((fr*7)%25)+zz.fl*60)*1.3,e0=R_(0,-h*.44),e1=R_(0,-h*.44-fl);M=MA;cyl(e0[0],e0[1],z,e1[0],e1[1],z,w*.24,0,[255,138,26],230,8);cyl(e0[0],e0[1],z,R_(0,-h*.44-fl*.6)[0],R_(0,-h*.44-fl*.6)[1],z,w*.14,0,[255,242,160],240,8);M=S}
  shadow(x,z,w*.5,w*.5,-by-h/2);return 1}
 if(zz.v&&(t=='Car'||t=='Truck'||t=='Tank'||t=='Boat'||t=='Helicopter'||t=='Airplane'||t=='Submarine')){
  const whl=(wx_,r_,n)=>{for(const q of[-1,1]){const zq=z+q*(dz*.5+4);cyl(x+wx_,by+r_,zq-q*5,x+wx_,by+r_,zq+q*5,r_,r_,[28,28,32],255,10);cyl(x+wx_,by+r_,zq+q*5.2,x+wx_,by+r_,zq+q*5.5,r_*.55,r_*.55,[190,194,200],255,8)}},gl_=[150,205,235];
  if(t=='Car'){box(x,by+h*.32,z,w/2,h*.17,dz*.5,0,c);box(x-d*w*.05,by+h*.64,z,w*.26,h*.17,dz*.44,0,dk(c,.82));for(const q of[-1,1]){box(x-d*w*.05,by+h*.66,z+q*dz*.445,w*.21,h*.11,.7,0,gl_)}box(x+d*w*.2,by+h*.62,z,1,h*.12,dz*.38,0,gl_);box(x-d*w*.3,by+h*.62,z,1,h*.12,dz*.38,0,gl_);
   for(const q of[-1,1]){sph(x+d*w*.5,by+h*.36,z+q*dz*.34,4.5,4.5,3,[255,245,170],255,2);sph(x-d*w*.5,by+h*.36,z+q*dz*.34,3.5,3.5,2.5,[220,30,30],255,2)}box(x+d*w*.51,by+h*.2,z,2.6,2.6,dz*.52,0,[60,60,66]);box(x-d*w*.51,by+h*.2,z,2.6,2.6,dz*.52,0,[60,60,66]);whl(-w*.3,h*.22);whl(w*.3,h*.22);shadow(x,z,w*.5,dz*.5,-by-h/2);return 1}
  if(t=='Truck'){box(x+d*w*.32,by+h*.55,z,w*.17,h*.35,dz*.5,0,c);box(x+d*w*.4,by+h*.72,z,w*.09,h*.14,dz*.48,0,gl_);box(x-d*w*.12,by+h*.6,z,w*.36,h*.4,dz*.5,0,[205,205,210]);for(const k of[-.3,0,.3])box(x-d*w*.12+k*w*.3,by+h*.6,z+dz*.5+.5,1,h*.38,.5,0,[160,160,166]);cyl(x+d*w*.2,by+h*.9,z+dz*.3,x+d*w*.2,by+h*1.25,z+dz*.3,3,3,[80,80,86],255,6);
   for(const q of[-1,1])sph(x+d*w*.5,by+h*.4,z+q*dz*.32,4,4,3,[255,245,170],255,2);for(const o of[-.35,-.1,.32])whl(o*w,h*.18);shadow(x,z,w*.5,dz*.5,-by-h/2);return 1}
  if(t=='Tank'){for(const q of[-1,1]){box(x,by+h*.2,z+q*dz*.5,w*.5,h*.2,7,0,[50,52,50]);for(let k=-3;k<=3;k++)cyl(x+k*w*.14,by+h*.2,z+q*(dz*.5+7),x+k*w*.14,by+h*.2,z+q*(dz*.5+9),h*.17,h*.17,[70,74,70],255,8)}box(x,by+h*.45,z,w*.44,h*.22,dz*.42,0,c);box(x,by+h*.72,z,w*.2,h*.14,dz*.28,0,dk(c,.85));sph(x-d*w*.05,by+h*.9,z,7,5,7,[60,64,60],255,2);cyl(x,by+h*.74,z,x+d*w*.55,by+h*.78,z,3.5,3.5,[60,64,60],255,7);cyl(x+d*w*.55,by+h*.78,z,x+d*w*.62,by+h*.78,z,5,5,[50,54,50],255,7);shadow(x,z,w*.5,dz*.5,-by-h/2);return 1}
  if(t=='Boat'){box(x,by+h*.3,z,w/2,h*.28,dz*.4,0,c);prism(x+d*w*.5-d*w*.1,x+d*w*.5+d*w*.12,by+h*.02,by+h*.58,x+d*w*.5-d*w*.1,z-dz*.4,z+dz*.4,c);box(x-d*w*.1,by+h*.8,z,w*.14,h*.2,dz*.28,0,[230,230,235]);for(const k of[-1,0,1])box(x-d*w*.1+k*w*.08,by+h*.84,z-dz*.285,w*.03,h*.07,.6,0,gl_);cyl(x+d*w*.1,by+h*.58,z,x+d*w*.1,by+h*1.5,z,1.6,1.6,[120,90,60],255,5);box(x+d*w*.1+d*w*.08,by+h*1.1,z,w*.09,h*.25,.6,0,[240,240,240]);return 1}
  if(t=='Helicopter'){sph(x,by+h*.45,z,w*.25,h*.3,dz*.3,c,255,1);sph(x+d*w*.15,by+h*.5,z,w*.1,h*.2,dz*.25,[150,205,235],255,1);cyl(x-d*w*.2,by+h*.5,z,x-d*w*.5,by+h*.6,z,6,2,c,255,6);box(x-d*w*.5,by+h*.8,z,1.5,h*.2,1,0,dk(c,.8));for(const q of[-1,1]){cyl(x-w*.2,by+h*.08,z+q*dz*.25,x+w*.2,by+h*.08,z+q*dz*.25,1.6,1.6,[60,60,66],255,4);cyl(x,by+h*.22,z+q*dz*.25,x,by+h*.08,z+q*dz*.25,1.2,1.2,[60,60,66],255,4)}
   cyl(x,by+h*.7,z,x,by+h*.85,z,3,3,[60,60,66],255,5);const A=fr*.9,S=M;M=MA;disk(x,by+h*.86,z,w*.45,w*.45,[60,60,66],70,16);M=S;for(let k=0;k<3;k++){const a=A+k*2.094;box(x+Math.cos(a)*w*.22,by+h*.86,z+Math.sin(a)*w*.22,w*.22,1,3,-a,[70,70,76])}shadow(x,z,w*.4,dz*.3,-by-h/2);return 1}
  if(t=='Airplane'){cyl(x-w*.45,by+h*.5,z,x+w*.45,by+h*.5,z,h*.18,h*.12,c,255,10);sph(x+d*w*.45,by+h*.5,z,h*.12,h*.12,h*.12,c,255,1);sph(x+d*w*.25,by+h*.62,z,w*.07,h*.1,h*.1,[150,205,235],255,1);box(x,by+h*.5,z,w*.1,2.5,dz*1.4,0,dk(c,.9));box(x-d*w*.42,by+h*.78,z,w*.06,h*.22,2,0,dk(c,.9));box(x-d*w*.42,by+h*.55,z,w*.05,1.5,dz*.55,0,dk(c,.9));
   const A=fr*.9;for(const q of[-1,1])cyl(x+d*w*.1,by+h*.46,z+q*dz*.8,x+d*w*.2,by+h*.46,z+q*dz*.8,3.2,3.2,[90,90,96],255,6);box(x+d*w*.46,by+h*.5,z+Math.sin(A)*h*.15,1,h*.02,h*.17,0,[40,40,44]);shadow(x,z,w*.5,dz*.5,-by-h/2);return 1}
  if(t=='Submarine'){cyl(x-w*.45,by+h*.45,z,x+w*.45,by+h*.45,z,h*.38,h*.38,c,255,12);sph(x-w*.45,by+h*.45,z,h*.38,h*.38,h*.38,c,255,1);sph(x+w*.45,by+h*.45,z,h*.38,h*.38,h*.38,c,255,1);box(x,by+h*.9,z,w*.08,h*.18,dz*.12,0,dk(c,.8));cyl(x+d*w*.03,by+h*1.05,z,x+d*w*.03,by+h*1.3,z,1.4,1.4,[70,70,76],255,4);cyl(x+d*w*.03,by+h*1.3,z,x+d*w*.09,by+h*1.3,z,1.4,1.4,[70,70,76],255,4);for(const k of[-.25,0,.25])sph(x+k*w,by+h*.5,z-h*.37,3,3,2,[140,200,255],255,2);box(x-d*w*.5,by+h*.45,z,1.5,h*.3,1.5,0,dk(c,.8));box(x-d*w*.5,by+h*.45,z,1.5,1.5,h*.3,0,dk(c,.8));return 1}}
 if(zz.an){const by2=by,bd=ANS[t]?rgb(ANS[t][0]):[120,120,130],bd2=ANS[t]?rgb(ANS[t][1]):bd,ey=[250,250,250],pup=[15,15,15],bl_=[0,0,0];
  if(t=='Whale'){sph(x,by2+h*.5,z,w*.5,h*.42,dz*.5,bd,255,1);sph(x,by2+h*.3,z,w*.46,h*.26,dz*.46,[225,230,238],255,1);sph(x+d*w*.38,by2+h*.56,z,h*.34,h*.3,h*.34,bd,255,1);cyl(x-d*w*.4,by2+h*.5,z,x-d*w*.66,by2+h*.62,z,h*.15,h*.05,bd2,255,7);for(const q of[-1,1]){box(x-d*w*.68,by2+h*.66,z+q*h*.28,h*.04,h*.04,h*.3,.4*q,bd2);box(x+d*w*.15,by2+h*.25,z+q*dz*.5,w*.08,h*.02,h*.12,.5*q,bd2)}for(const q of[-1,1]){sph(x+d*w*.5,by2+h*.62,z+q*h*.28,h*.05,h*.05,h*.05,ey,255,2);sph(x+d*w*.52,by2+h*.62,z+q*h*.28,h*.025,h*.025,h*.025,pup,255,2)}box(x+d*w*.55,by2+h*.5,z,h*.04,h*.01,h*.3,0,[50,50,58]);if((fr%140)<40){const S=M;M=MA;cyl(x+d*w*.2,by2+h*.9,z,x+d*w*.2,by2+h*1.5,z,2,9,[200,230,255],150,6);M=S}shadow(x,z,w*.5,dz*.5,-by2-h/2);return 1}
  if(t=='Shark'){sph(x,by2+h*.5,z,w*.5,h*.4,dz*.4,bd,255,1);sph(x,by2+h*.34,z,w*.46,h*.22,dz*.36,[225,228,235],255,1);sph(x+d*w*.42,by2+h*.5,z,h*.28,h*.24,dz*.25,bd,255,1);cyl(x,by2+h*.8,z,x-d*w*.18,by2+h*1.25,z,h*.13,0,bd2,255,5);cyl(x-d*w*.45,by2+h*.5,z,x-d*w*.66,by2+h*.95,z,h*.1,0,bd2,255,5);cyl(x-d*w*.45,by2+h*.5,z,x-d*w*.66,by2+h*.12,z,h*.1,0,bd2,255,5);for(const q of[-1,1]){cyl(x+d*w*.1,by2+h*.38,z+q*dz*.3,x-d*w*.05,by2+h*.12,z+q*dz*.55,h*.08,0,bd2,255,5);sph(x+d*w*.58,by2+h*.56,z+q*dz*.18,h*.05,h*.05,h*.05,bl_,255,2)}for(let k=-3;k<=3;k++)cyl(x+d*w*.62,by2+h*.42,z+k*dz*.06,x+d*w*.62,by2+h*.34,z+k*dz*.06,.7,0,[255,255,255],255,3);shadow(x,z,w*.5,dz*.4,-by2-h/2);return 1}
  if(t=='Kraken'){sph(x,by2+h*.62,z,w*.3,h*.38,dz*.3,bd,255,1);sph(x+d*w*.1,by2+h*.5,z,w*.22,h*.22,dz*.25,bd2,255,1);for(const q of[-1,1]){sph(x+d*w*.3,by2+h*.58,z+q*dz*.14,h*.07,h*.07,h*.07,[255,230,90],255,2);sph(x+d*w*.33,by2+h*.58,z+q*dz*.14,h*.035,h*.035,h*.035,bl_,255,2)}
   for(let k=0;k<8;k++){const a=k/8*6.2832,bz=Math.sin(a)*dz*.22,bxx=Math.cos(a)*w*.18;let px=x+bxx,py=by2+h*.4,pz=z+bz;for(let j=1;j<=6;j++){const sw=Math.sin(fr*.06+k+j*.7)*h*.12,nx=px+Math.cos(a)*w*.06+sw,ny=py-h*.1*(j>3?-.3:1)-(j>4?h*.04:0),nz=pz+Math.sin(a)*dz*.1;cyl(px,py,pz,nx,Math.max(by2,ny),nz,(7-j)*h*.016,(6-j)*h*.016,bd2,255,5);px=nx;py=Math.max(by2,ny);pz=nz}}
   shadow(x,z,w*.5,dz*.5,-by2-h/2);return 1}
  if(t=='Bull'){const o=d;sph(x,by2+h*.55,z,w*.5,h*.34,dz*.42,bd,255,1);sph(x+o*w*.28,by2+h*.72,z,w*.18,h*.22,dz*.3,dk(bd,.9),255,1);sph(x+o*w*.5,by2+h*.6,z,h*.22,h*.2,h*.2,bd,255,1);sph(x+o*w*.62,by2+h*.52,z,h*.1,h*.09,h*.11,[200,150,140],255,2);for(const q of[-1,1]){cyl(x+o*w*.5,by2+h*.75,z+q*h*.15,x+o*w*.55,by2+h*.98,z+q*h*.32,h*.045,0,[240,235,215],255,5);sph(x+o*w*.55,by2+h*.62,z+q*h*.13,h*.03,h*.03,h*.03,bl_,255,2);for(const e2 of[-1,1])cyl(x+e2*w*.3,by2+h*.2,z+q*dz*.25,x+e2*w*.3,by2,z+q*dz*.25,h*.06,h*.05,bd2,255,5),cyl(x+e2*w*.3,by2+h*.5,z+q*dz*.25,x+e2*w*.3,by2+h*.2,z+q*dz*.25,h*.08,h*.06,bd,255,5)}cyl(x-o*w*.48,by2+h*.6,z,x-o*w*.6,by2+h*.25,z,h*.03,h*.02,bd2,255,4);sph(x-o*w*.6,by2+h*.22,z,h*.06,h*.07,h*.06,[20,12,8],255,2);shadow(x,z,w*.5,dz*.45,-by2-h/2);return 1}
  if(t=='Monkey'){const o=d;sph(x,by2+h*.5,z,w*.28,h*.3,dz*.3,bd,255,1);sph(x+o*w*.1,by2+h*.82,z,h*.2,h*.2,h*.2,bd,255,1);sph(x+o*w*.16,by2+h*.78,z,h*.12,h*.1,h*.14,[230,190,150],255,2);for(const q of[-1,1]){sph(x+o*w*.2,by2+h*.86,z+q*h*.08,h*.035,h*.035,h*.035,bl_,255,2);sph(x+o*w*.1,by2+h*.82,z+q*h*.22,h*.07,h*.07,h*.04,[230,190,150],255,2);cyl(x+o*w*.1,by2+h*.62,z+q*dz*.15,x+o*w*.4,by2+h*.38,z+q*dz*.3,h*.05,h*.04,bd2,255,5);cyl(x-o*w*.1,by2+h*.28,z+q*dz*.12,x-o*w*.1,by2,z+q*dz*.12,h*.06,h*.05,bd2,255,5)}let px=x-o*w*.25,py=by2+h*.45;for(let k=1;k<=6;k++){const nx=px-o*w*.07,ny=py+(k<4?-h*.04:h*.08);cyl(px,py,z,nx,ny,z,h*.035,h*.03,bd2,255,4);px=nx;py=ny}shadow(x,z,w*.4,dz*.3,-by2-h/2);return 1}}
 if(t=='House'){const bd=Math.max(60,Math.min(w*.8,260));box(x,by+h/2,z,w/2,h/2,bd/2,0,c);prism(x-w/2-6,x+w/2+6,by+h,by+h+Math.min(h*.45,70),x,z-bd/2-6,z+bd/2+6,[140,50,50]);box(x+w*.25,by+h+h*.35,z,5,h*.2,5,0,[110,70,60]);box(x,by+h*.28,z-bd/2-1,w*.07,h*.28,1,0,[70,46,34]);sph(x+w*.04,by+h*.3,z-bd/2-2,1.3,1.3,1,[230,200,80],255,2);for(const o of[-.3,.3])for(const sz of[-1,1]){box(x+o*w,by+h*.62,z+sz*(bd/2+1),w*.07,h*.1,1,0,[255,240,140]);box(x+o*w,by+h*.62,z+sz*(bd/2+1.4),w*.09,h*.12,.4,0,[240,240,235])}shadow(x,z,w*.6,bd*.6,-by-h/2);return 1}
 if(t=='Tower'){const bd=Math.max(60,Math.min(w*.8,260));box(x,by+h/2,z,w/2,h/2,bd/2,0,c);const nt=T3.dkn>.2||mapI==3;for(let q=30;q<h-30;q+=44)for(let k=-1;k<=1;k++)for(const sz of[-1,1])if(((q*7+k*3+(x|0))%3+3)%3){const lit=nt&&((q*3+k)&1);quad(x+k*w*.26-9,by+q,z+sz*(bd/2+.8),x+k*w*.26+9,by+q,z+sz*(bd/2+.8),x+k*w*.26+9,by+q+20,z+sz*(bd/2+.8),x+k*w*.26-9,by+q+20,z+sz*(bd/2+.8),0,0,sz,lit?[255,235,130]:[150,190,220],255)}box(x,by+h+6,z,w/2+3,6,bd/2+3,0,dk(c,.7));cyl(x,by+h+12,z,x,by+h+60,z,1.5,1.5,[180,180,190],255,4);sph(x,by+h+60,z,3,3,3,(fr>>4)&1?[255,40,40]:[90,0,0],255,2);box(x,by+14,z-bd/2-1,10,14,1,0,[50,34,30]);shadow(x,z,w*.6,bd*.6,-by-h/2);return 1}
 return 0}

T3.frame=function(){
 if(!T3.on){if(cv)cv.style.display='none';return}
 if(!gl&&!glInit()){T3.on=0;T3.btn&&T3.btn.classList.remove('on');T3.row.style.display='none';try{toast('WebGL is not available, so 3D mode is off')}catch(e){}return}
 if(gl.isContextLost&&gl.isContextLost())return;
 if(K.q)T3.yaw+=.02;if(K.e)T3.yaw-=.02;
 cv.style.display='block';const dp=Math.min(devicePixelRatio||1,1.5),cw=Math.round(W*dp),ch=Math.round(H*dp);if(cv.width!=cw||cv.height!=ch){cv.width=cw;cv.height=ch}
 const sp=SPK(),ph=Math.sin(fr/9600*6.2832),dkn=(typeof DNON!='undefined'&&DNON&&mapI!=3)?Math.max(0,Math.min(1,-ph*1.6))*.6:0;T3.dkn=dkn;
 const wm=wthr=='storm'?.55:wthr=='rain'?.78:1,s0=rgb(MP.sky[0]),s1=rgb(MP.sky[1]),dm=(1-sp)*(1-dkn*1.2)*(sp>.5?1:wm),m=c=>'rgb('+(c[0]*dm|0)+','+(c[1]*dm|0)+','+(c[2]*dm|0)+')',key=m(s0)+m(s1);
 if(key!=skyKey){skyKey=key;cv.style.background='linear-gradient('+m(s0)+','+m(s1)+')'}
 cam3();build();
 gl.viewport(0,0,cv.width,cv.height);gl.clearColor(0,0,0,0);gl.clear(gl.COLOR_BUFFER_BIT|gl.DEPTH_BUFFER_BIT);
 const sa=Math.min(1,Math.max(sp,dkn*1.6,mapI==3?.9:0));
 if(sa>.02){spacePass(sa,sp);gl.clear(gl.DEPTH_BUFFER_BIT)}
 gl.useProgram(prog);resetU();gl.uniformMatrix4fv(loc.uM,false,matrix());gl.uniform3f(loc.uCam,CM.Cx,CM.Cy,CM.Cz);
 const l=Math.hypot(.4,.8,-.45);gl.uniform3f(loc.uL,-.4/l,.8/l,-.45/l);const fc=dk(s1,dm);gl.uniform3f(loc.uFog,fc[0]/255,fc[1]/255,fc[2]/255);
 let f0=CM.d0*2.5+1800,f1=CM.d0*20+11000;if(wthr=='fog'&&sp<.5){f0=CM.d0*.15+150;f1=CM.d0*1.6+2200}if(T3.earthOn&&!(wthr=='fog'&&sp<.5)){const R2=earthR();f0=R2*.5;f1=R2*.97}gl.uniform2f(loc.uFD,f0,f1);
 gl.uniform1f(loc.uAmb,(mapI==3?.55:.78)*(1-dkn*.55)*(sp>.5?1:wthr=='storm'?.8:wthr=='rain'?.9:1)+(typeof flash!='undefined'?Math.min(.4,flash*.3):0));
 gl.enable(gl.DEPTH_TEST);gl.depthFunc(gl.LEQUAL);gl.disable(gl.BLEND);gl.depthMask(true);drawMesh(MO);
 gl.enable(gl.BLEND);gl.blendFunc(gl.ONE,gl.ONE_MINUS_SRC_ALPHA);gl.depthMask(false);gl.enable(gl.POLYGON_OFFSET_FILL);gl.polygonOffset(-2,-2);drawMesh(MA);gl.disable(gl.POLYGON_OFFSET_FILL);gl.depthMask(true);
 T3.over()};

T3.over=function(){X.save();X.setTransform(1,0,0,1,0,0);X.font='12px system-ui';X.textAlign='center';
 for(const e of E){if(e.k!='h'||e.rm||e.in||!e.p||!e.p[0])continue;const q=proj(e.p[0].x,e.p[0].y,e.ez||0);if(!q)continue;const sc=Math.max(.5,Math.min(2,q[2]));
  if(typeof HBAR!='undefined'&&HBAR&&e.al&&e.mh<9e4){const w=Math.max(16,34*(e.sc||1)*q[2]),x=q[0],y=q[1]-Math.max(10,26*(e.sc||1)*q[2]),r=Math.max(0,Math.min(1,e.hp/e.mh));X.fillStyle='rgba(0,0,0,.6)';X.fillRect(x-w/2-1,y-1,w+2,6);X.fillStyle=r>.5?'#4c4':r>.25?'#ec3':'#e33';X.fillRect(x-w/2,y,w*r,4)}
  if(e.sb>0&&e.sy){const x=q[0],y=q[1]-46*sc,w=X.measureText(e.sy).width+12;X.fillStyle='#fff';X.strokeStyle='#333';X.lineWidth=1;X.beginPath();X.roundRect(x-w/2,y-16,w,20,8);X.fill();X.stroke();X.fillStyle='#111';X.fillText(e.sy,x,y-2)}}
 for(const z of Z){if(!(z.sb>0)||!z.sy)continue;const q=proj(z.x,-((z.alt||0)+z.h+30),z.ez||0);if(!q)continue;const w=X.measureText(z.sy).width+12;X.fillStyle='#fff';X.strokeStyle='#333';X.beginPath();X.roundRect(q[0]-w/2,q[1]-16,w,20,8);X.fill();X.stroke();X.fillStyle='#111';X.fillText(z.sy,q[0],q[1]-2)}
 X.restore()};
{const o0=T3.over;T3.over=function(){o0();X.save();X.setTransform(1,0,0,1,0,0);X.textAlign='center';X.font='bold 13px system-ui';X.lineWidth=3;X.strokeStyle='rgba(0,0,0,.6)';X.fillStyle='#fff';
 for(const q of T3.labels()){const t=q.o.b.ic+' '+q.o.name+' · '+(q.o.b.gs||0).toFixed(2)+' g';X.strokeText(t,q.x,q.y);X.fillText(t,q.x,q.y)}
 for(const w of WPT){const q=proj(w.x,-hgt(w.x)-50,T3.sz);if(!q)continue;const t='📍 '+w.n;X.strokeText(t,q[0],q[1]);X.fillText(t,q[0],q[1])}
 for(const e of E){if(e.k!='h'||e.rm||e.in||!e.al||e.t!='Mafia'||e.z||!e.p[0])continue;const q=proj(e.p[0].x,e.p[0].y,e.ez||0);if(!q)continue;const t='🕴 mafia $'+(typeof MF!='undefined'?MF.wallet|0:0);X.strokeText(t,q[0],q[1]-30*q[2]-6);X.fillText(t,q[0],q[1]-30*q[2]-6)}
 X.restore()}}
// ---- UI ----
T3.row=document.createElement('div');T3.row.className='lane';T3.row.style.display='none';T3.row.style.flexWrap='wrap';T3.row.style.overflow='visible';
const mkS=(lab,mn,mx,stp,get,set)=>{const l=document.createElement('label');l.textContent=lab+' ';const i=document.createElement('input');i.type='range';i.min=mn;i.max=mx;i.step=stp;i.value=get();i.oninput=()=>set(+i.value);l.append(i);l.style.whiteSpace='nowrap';T3.row.append(l);return i};
const sY=mkS('Yaw',-180,180,1,()=>T3.yaw*57.3,v=>T3.yaw=v/57.3),sP=mkS('Pitch',-5,85,1,()=>T3.pitch*57.3,v=>T3.pitch=v/57.3),sD=mkS('Depth',-4000,4000,10,()=>T3.fz,v=>T3.fz=v);
const bO=document.createElement('button');bO.textContent='🎥 Orbit';bO.onclick=()=>{T3.orb^=1;bO.classList.toggle('on',T3.orb)};
const bR=document.createElement('button');bR.textContent='↺ View';bR.onclick=()=>{T3.yaw=0;T3.pitch=.3;T3.fz=0;T3.sync()};
T3.row.prepend(bR);T3.row.prepend(bO);$('top').append(T3.row);
T3.sync=()=>{T3.yaw=Math.atan2(Math.sin(T3.yaw),Math.cos(T3.yaw));sY.value=T3.yaw*57.3;sP.value=T3.pitch*57.3;sD.value=T3.fz};
T3.btn=bt('🧊 3D',()=>{T3.on^=1;T3.btn.classList.toggle('on',T3.on);T3.row.style.display=T3.on?'':'none';if(T3.on){T3.sync();try{toast('3D: twist with two fingers, or use 🎥 Orbit / sliders to rotate')}catch(e){}}});
for(const ev of['pointerdown','pointermove','pointerup','pointercancel'])addEventListener(ev,e=>{T3.cx=e.clientX;T3.cy=e.clientY;if(ev=='pointerup'||ev=='pointercancel')setTimeout(()=>T3.pd=0,0)},true);
})();

/* ===== ADD-ON: creature multipliers (speed / strength / size), separate for animals, humans, monsters ===== */
const CM={a:{s:1,t:1,z:1},h:{s:1,t:1,z:1},m:{s:1,t:1,z:1}};let CURA=null;
const RK=e=>e.zm||1,HB=e=>Math.min(3,1+.25*Math.max(0,(e.zm||1)-1));
const cat=e=>e.an?'a':(e.t=='Monster'||e.t=='Anti Monster'||e.t=='Shadow'||e.t=='Skinwalker'||e.t=='Still Life'||e.z)?'m':'h',cm=e=>CM[cat(e)];
const _aiM=ai;ai=function(e){const n0=B.length,m=cm(e).t;CURA=e;try{_aiM(e)}finally{CURA=null}if(m!=1&&B.length>n0)for(let i=n0;i<B.length;i++){const b=B[i];if(b&&b.d>0&&!b.ss){b.d*=m;b.ss=1}}};
const _hM=hurt;hurt=function(e,a,p,fx,fy){if(CURA&&CURA!==e&&a>0)a*=cm(CURA).t;return _hM(e,a,p,fx,fy)};
function szStep(){for(const e of E){if(e.k!='h')continue;const T=cm(e).z;let z0=e.zm==null?1:e.zm;if(e.zsc!=null&&Math.abs(e.sc-e.zsc)>1e-9)z0=1;
 if(Math.abs(z0-T)<1e-6){e.zm=T;e.zsc=e.sc;continue}
 const r=T/z0,p=e.p,px=p[2].x,py=Math.max(p[8].y,p[10].y);
 for(const q of p){q.x=px+(q.x-px)*r;q.y=py+(q.y-py)*r;q.px=px+(q.px-px)*r;q.py=py+(q.py-py)*r;q.r*=r}
 for(const c of e.c)c[2]*=r;e.sc*=r;e.zm=T;e.zsc=e.sc}}
const _stM=step;step=function(){_stM();szStep()};
{stP.style.maxHeight='70vh';stP.style.overflowY='auto';stP.style.touchAction='pan-y';
 const ups=[],mk=(lab,o,k,min,max,step)=>{const l=document.createElement('label'),sp=document.createElement('span'),i=document.createElement('input');l.style.cssText='display:flex;align-items:center;gap:8px;justify-content:space-between';i.type='range';i.min=min;i.max=max;i.step=step;const u=()=>{i.value=o[k];sp.textContent=lab+' ×'+(+o[k]).toFixed(2).replace(/\.?0+$/,'')};i.oninput=()=>{o[k]=+i.value;u()};u();ups.push(u);l.append(sp,i);stP.append(l)};
 for(const[key,name]of[['h','🧍 Humans'],['a','🐾 Animals'],['m','👹 Monsters']]){const h=document.createElement('div');h.textContent=name;h.style.cssText='font-weight:bold;opacity:.8;margin-top:4px';stP.append(h);
  mk('🏃 Speed',CM[key],'s',.1,5,.1);mk('💪 Strength (damage dealt)',CM[key],'t',.1,10,.1);mk('📏 Size',CM[key],'z',.25,key=='h'?25:4,.05)}
 const rb=document.createElement('button');rb.textContent='↩ Reset all creature multipliers';rb.onclick=()=>{for(const k in CM)CM[k].s=CM[k].t=CM[k].z=1;ups.forEach(f=>f())};stP.append(rb)}

/* ===== ADD-ON: human-sounding scream (formant-filtered, dissonant, raspy) ===== */
function humanScream(){if(!AC||nv>8)return;try{const t=AC.currentTime,d=2.1;nv++;
 const out=AC.createGain();out.gain.setValueAtTime(0,t);out.gain.linearRampToValueAtTime(.2,t+.05);out.gain.setValueAtTime(.2,t+d*.65);out.gain.exponentialRampToValueAtTime(.001,t+d);
 const ws=AC.createWaveShaper(),cv=new Float32Array(256);for(let i=0;i<256;i++)cv[i]=Math.tanh((i/128-1)*3.5);ws.curve=cv;
 const mix=AC.createGain();for(const[fq,g]of[[820,1],[1300,.7],[2700,.45],[3400,.25]]){const bp=AC.createBiquadFilter();bp.type='bandpass';bp.frequency.value=fq;bp.Q.value=5;const gg=AC.createGain();gg.gain.value=g;ws.connect(bp);bp.connect(gg);gg.connect(mix)}
 mix.connect(out);out.connect(AC.destination);
 const src=AC.createGain();src.gain.value=.45;src.connect(ws);let last=null;
 const mk=(f0,f1,det)=>{const o=AC.createOscillator();o.type='sawtooth';o.frequency.setValueAtTime(f0,t);o.frequency.exponentialRampToValueAtTime(f1,t+.3);o.frequency.linearRampToValueAtTime(f1*1.06,t+d*.55);o.frequency.exponentialRampToValueAtTime(f1*.62,t+d);o.detune.value=det;
  const l=AC.createOscillator(),lg=AC.createGain();l.frequency.value=6.2;lg.gain.value=f1*.035;l.connect(lg);lg.connect(o.frequency);
  const j=AC.createOscillator(),jg=AC.createGain();j.type='square';j.frequency.value=31;jg.gain.value=f1*.025;j.connect(jg);jg.connect(o.frequency);
  o.connect(src);for(const n of[o,l,j]){n.start(t);n.stop(t+d)}last=o};
 mk(430,1250,0);mk(430*1.414,1250*1.414,22);mk(215,625,-10);
 const nb=AC.createBuffer(1,AC.sampleRate*d|0,AC.sampleRate),nd=nb.getChannelData(0);for(let i=0;i<nd.length;i++)nd[i]=Math.random()*2-1;
 const ns=AC.createBufferSource();ns.buffer=nb;const nf=AC.createBiquadFilter();nf.type='bandpass';nf.frequency.value=2300;nf.Q.value=.7;const ng=AC.createGain();ng.gain.setValueAtTime(.4,t);ng.gain.linearRampToValueAtTime(.12,t+d);ns.connect(nf);nf.connect(ng);ng.connect(ws);ns.start(t);
 last.onended=()=>nv--}catch(e){nv--}}

/* ===== ADD-ON: Logs (mechanics reference) ===== */
const LOGS=[
['🎮 Controls & interface',[
'Tap or click empty ground to spawn the selected item. Pick a category in the bottom row, then an item, or drag an item button straight onto the world.',
'Drag any ragdoll body part or object to grab and throw it. Drop a gun, melee weapon or syringe onto a living person to hand it to them.',
'Drag vehicles to move or lift them. Drag empty ground to pan; pinch, mouse wheel, ＋/－ or the + / - keys to zoom; WASD or arrow keys move the camera.',
'Space pauses. H hides or shows the UI. Top bar: Pause, Slow-mo, Build, Clear, Teams, Weather (cycles), Map (cycles), Gravity slider, Speed x1/x2/x4/x8/x16/x32/x64/x100 (at the highest speeds a slow device simply runs as fast as it can), Delete mode, 3D, Drag mode, Red team, Blue team, Start fight, Hide UI, Settings, Terrain, Reset map, Saves.',
'Double-tap a gun or bomb for a menu: toggle auto-fire or looping, or activate once. Double-tap a Radio to change channel. Double-tap a C4 to bring up its remote. Double-tap a building to go inside and see who is in it.',
'Build mode snaps spawns to a 20 px grid and lets you place Blocks, Ramps and Beams as solid structures. 🗑 Clear wipes everything.',
'Follow, Drive and Control: double-tap any ragdoll or vehicle for a menu. Follow keeps the camera on it (ragdolls even into buildings); drag the ground to stop. Control (people) and Drive (vehicles) show on-screen buttons: ◀ ▶ move, ⬆ jump or climb, ⬇ descend, ⚔ attack or fire (tanks), ✖ exit. Keyboard: arrows or WASD, F or Enter to attack.',
'Money: anyone with a job (builders, soldiers, doctors, police, paramedics, bomb squad, including people hired on the City map) earns $50 per minute of game time into their wallet.',
'Drag mode: tap the ✋ Drag mode button. Taps stop spawning items. Drag any person, animal, item or vehicle to move the whole body gently (no fall damage while held), and drag houses, towers and other buildings, or solid Blocks, Ramps and Beams, to move them. Drag empty ground to pan. Turning it on turns Delete mode off.',
'Delete mode: tap the 🧽 Delete mode button, then tap or drag over anything to delete it. Settings has buttons to delete all builders, monsters, buildings or animals.']],
['⚙ Settings',[
'Ground: flat or hills. Weather on/off. Day/Night on/off. Screen shake on/off. Terrain destruction on/off. Chat bubbles on/off. Ragdoll collision on/off (on by default): when off, ragdolls pass through each other instead of bumping and pushing.',
'Team settings: max forts per team (0–100), max cannons per team (0–100), build speed (0.25x–100x).',
'Creatures: separate Speed, Strength (damage dealt) and Size sliders for Humans, Animals and Monsters. Sized-up creatures take no fall damage and get a bigger hitbox and attack reach.',
'3D button: real 3D. Every body has a depth, the world is a true perspective scene. Twist two fingers (or Q/E, the Yaw/Pitch/Depth sliders, or 🎥 Orbit) to turn the camera. Taps place things on the view plane. Bullets, blows and blasts only hit what is at the same depth, and fighters walk around to line up. Logs: this list.']],
['👤 People',[
'Lumberjack: carries an axe, chops down the nearest tree (it falls and regrows later) and carries 4 wood per tree to the nearest Builder. Builders need 1 wood to start any build, including team forts, cannons and planes, so with no wood they cannot build anything. Wood carried shows as a 🪵 count over the head. Trees only exist on maps that have them.',
'Human: random personality (friendly, shy, jokester, grumpy, rude) and gender. Talks, wanders, visits buildings, dates, fights and can be armed.',
'Doctor: heals hurt people nearby. Builder: builds neighborhoods, cities, cars, robots, sentries, hospitals, police stations and military bases, with a visible construction ghost and progress %.',
'Soldier: wears a vest that blocks shots to the torso and carries a random gun. Robot: melee hits do 5x damage. Ukrainian: punches, stuns, then runs away.',
'Kidnapper: picks a lonely human, drags them to a spot nobody can see, then tortures and kills them. Gives up if watched. Police can arrest it.',
'Monster: hunts anything, grabs, shakes and rips victims apart, then eats. Melee does 2x. Zombie: bites; three bites turn a victim into a zombie.',
'Shadow: giant that slams targets for huge damage. Still Life: chases the nearest isolated person, lets out a bloody scream first, then sprints and decapitates.',
'Skinwalker: very fast, grabs a victim, flays them, eats, then transforms into the victim’s form and heals. Has extra health.',
'Element Bender: only attacks monsters and Titans, using fire, tornado, earthquake and tsunami.',
'Anti Monster: a blue giant 3 times as tall as a human (1500 HP) that hunts monsters, shadows, skinwalkers, Still Life and zombies. It grabs one in its hand, punches it three times, then rips it in half if it is still alive. Monsters, zombies and skinwalkers ignore it.',
'Fat Ragdoll: a heavy ragdoll (300 HP, 1.6x size) that walks extremely slowly, but every step it takes shakes the camera, kicks up dust, makes nearby people and props hop, briefly stuns people and slowly damages buildings. It never moves while standing still, so it only quakes when it walks.',
'Digger: a burrowing monster (900 HP). It hunts the nearest human, monster or animal, digs into the ground, tunnels underneath, then drags the victim down into a hole and heals. Any monster can pull a buried Digger out: it gets thrown out of the ground, loses 120 HP, is stunned for about 5 seconds and releases its victim. Humans and animals run from it.',
'Mafia: a gunman in a black suit and hat with a pistol. Every human, doctor, builder and soldier carries a random wallet ($5 to $70, or $40 to $150 for people with a job). The mafia walks up to the nearest one and demands $10 to $40 in protection money. Friendly and shy people usually pay, grumpy and rude ones usually refuse. Someone who refuses, or is too broke, gets shot at while running away, and the mafia takes their wallet if they die. People with a job (builders, soldiers, doctors, police) are charged more: $25 to $100. A person is only shaken down once every 3 minutes. All mafia share one wallet, shown above each of them. When the wallet reaches $150, one member offers a $150 bribe to join the gang: rude and grumpy people usually accept and become mafia, friendly and shy ones usually refuse, and anyone who refuses is shot. Max 5 members. With 3 or more members the gang robs houses, towers, hospitals and job buildings together, firing shots in the air for a few seconds while people nearby run, then adds the loot to the wallet. A building is only robbed once every 3 minutes. A member below 40% health spends $20 from the wallet to heal back to full. When the wallet reaches $1500 the gang spends all of it on an airplane. With a plane, people phone in weed orders for $10 to $100, the mafia accepts the better-paying ones, a member flies over, lands near the customer, hands over the weed and collects the money.',
'Titan: a huge 6000 HP beast. Police, Bomb Squad and Paramedics appear from police stations and hospitals. Babies are born in the pregnancy system.']],
['🔫 Weapons, items & props',[
'Guns: Pistol, Shotgun, Rocket, Rifle, Laser, Minigun, Flamethrower (sets targets on fire). Armed people keep distance and shoot from far away.',
'Melee: Knife, Sword, Katana (fast, long reach, often severs limbs), Axe, Sickle (swords, katanas and axes can sever limbs) and Staff (Compress Staff crushes people).',
'Props: Crate, Ball (bouncy), Plank, Barrel, Block, Ramp, Beam, Chair (ragdolls walk over and sit in it, or sit when dropped onto it). Crates, barrels, radios and chairs stack on each other and on planks without sliding off. Radio plays three channels: ASMR Tapping, News and Talk Show. News reports the weather, threats, the mafia (shakedowns, shootings, bribes, gang size, robberies and the total stolen), the radiation countdown, worker pay, the T-Rex, earthquakes from the Fat Ragdoll, slime, planted C4, healing syringes and all-clears, and people react. When every danger is gone it announces that it is safe to go outside, and people who were hiding come out.',
'Syringes: Immortal (invulnerable, fully healed), Zombie (turns a person into a zombie) Heal (pink: instantly restores a person to full health, puts out fire and clears a stun, and mends broken bones) and Bone Breaker (breaks every bone: the person crumples and can never move or stand up until healed).',
'Liquids: Water, Lava, Acid, Slime and Alien Goop (teal goo that launches itself at nearby ragdolls, sticks to them and pulls them down to the ground). Select one and hold to pour. Slime is sticky purple goo: any ragdoll or prop touching it is slowed to a crawl for as long as it stays in the slime, and it does not put out fire.',
'Bombs: Grenade, Dynamite, Sticky, Spike, Nuke, each with a fuse and blast radius. The Nuke has a huge radius with flash and mushroom cloud, and leaves radiation behind for 50 seconds. Explosions throw bodies, cut limbs and leave craters.',
'C4: a charge with no fuse that just sits where you put it. Double-tap any C4 and a remote pops up with a big red DETONATE ALL button that blows up every C4 you have placed at the same time. The remote shows how many are placed.',
'Radiation: after a Nuke goes off, radiation stays over the blast area (800 units each side) for exactly 50 seconds. A green glow, ☢ markers and a countdown show the zone. Anyone outside a building who stays in it takes damage, strongest at the start and fading to half by the end. People run out of the zone and avoid it, and people inside buildings are safe. Robots, Shadows and Still Life are immune. The radio news reports it and announces when the zone is safe.']],
['🚗 Vehicles & animals',[
'Saw Car: a car with a spinning saw on the front. Anything that touches the blade is shredded into pieces and flung away. Drive it yourself with the double-tap menu.',
'Vehicles: Car, Helicopter, Truck, Boat, Submarine, Tank, Airplane, Rocket Ship (people climb in, it counts down, blasts off and flies them to the Moon, lands, drops them off and flies back when new passengers board). People hop in and ride. Tanks fire at enemies. Boats and subs need the Ocean map. Helicopters, subs and planes change altitude.',
'Animals: Monkey (steals weapons), Bull (charges and stuns), Whale (spouts water), Shark (fast, hunts), Kraken (damages vehicles), T-Rex (2000 HP predator, 3.4x human size: it bites a person, shakes them around in its jaws for 90 frames, then throws them far; people and soldiers treat it as a threat). Sea animals only work on the Ocean map.']],
['🌍 World & weather',[
'Moon: drop vehicles, disasters and buildings (new Buildings slot: House, Tower, Hospital, Police, Sentry) onto the Moon and they appear on its surface. Hospitals and police stations only work on Earth. Moon disasters: tornado, earthquake, lightning, volcano. Explosions on the Moon leave craters that ragdolls and vehicles sink into; a Nuke leaves a huge one. Craters stay until Clear.',
'Maps: Grass, Desert, Snow, Night, City, Ocean. Gravity slider from -0.2 to 1.2.',
'Weather: clear, rain, snow, fog, storm. It changes by itself every 2 minutes or when you press the weather button. Rain can spawn a tornado, storms strong winds and snow a blizzard.',
'Day/night cycle darkens the sky with stars (not on the Night map). Explosions leave craters in the ground.','Space: go above about 3500 units (drag a ragdoll up, or fly a Rocket Ship) and gravity fades to zero while the sky turns to stars. The Moon floats far above at the top: use the 🌙 Moon button to jump there. Inside its pull radius it drags ragdolls toward it, and on its surface gravity is only about 17% of Earth.','Disasters (slot 10): Tornado (wanders, lifts and flings everything), Earthquake (shakes the ground, topples people, cracks buildings), Lightning (a volley of strikes around where you tap) and Volcano (a mountain rises and fires lava and giant rocks everywhere).']],
['🏘 Society',[
'Dating: nearby boy and girl may start dating (5% chance), walk holding hands, and may argue and break up (0.5%). When one partner goes into a building, the other goes in too and they come out together.',
'Houses: people visit houses, towers, cars and vehicles, and paint portraits that hang inside houses. 10% pregnancy chance per house visit, labor after 2 minutes, ambulance takes her to a hospital, the baby grows into an adult in 10 minutes.',
'Police stations spawn 2 police and 1 bomb squad each. Humans call police on fights and kidnappers; police drive over and arrest. Bomb squad defuses armed bombs. Radio news announces threats, mafia activity, radiation and robberies, and when they end. It also reports terrain changes: tunnels, reshaped hills, craters, map resets and loaded saves. The Talk Show now has new topics about tunnels and saving the game.',
'Police dispatch: only the nearest police station answers a call (fights, kidnappers, bombs). If it is destroyed the next nearest takes over. Police and bomb squad are removed 30 seconds after they appear.',
'Arrests and records: an arrested person serves 5 minutes in the police station (kidnappers are held for good). On release they get a criminal record (shown as a red tag, +1 per arrest). Other humans see it, say so, and keep their distance.',
'Ambulance on demand: a Human, Soldier, Builder or Doctor below 20% health takes 5 seconds to call an ambulance (the call is cancelled if they heal above 20% first). The same 5-second delay applies when a boyfriend calls for his girlfriend in labor. A paramedic drives out from the nearest hospital, picks them up and takes them in. Anyone inside a hospital heals back to full. Police cars, squad cars and ambulances drive straight through people: they never hurt, push or carry them.']],
['🏙 City map',[
'City map: flat streets with towers, hospitals, police stations and job buildings. It is endless in both directions, built in 4000-unit sections around the camera; far sections unload and rebuild when you return (destroyed buildings come back).',
'Few services: the start area has 1 hospital, 1 police station and 3 job buildings. Other sections have about a 20% chance of a hospital, 25% of a police station and 30% of a job building.',
'Endless crowd: new humans keep appearing near the camera (about 18 nearby, up to 300 total). Units are never removed for being far away; only buildings unload. Anyone heading to or inside an unloaded building is put back on the street.',
'Jobs: Construction Co. hires Builders, Army Recruiting hires Soldiers and Police Academy hires Police Officers. Free humans walk in to apply, interview, then come out in the new role. Caps: 14 builders, 14 soldiers, 8 police. Everyone with a job earns $50 per minute, which makes them a bigger target for the mafia. The Police Academy rejects anyone with a criminal record.']],
['⚔ Teams & war',[
'Red team, Blue team and Start fight (top bar): turn on Red team or Blue team, then touch or drag over any ragdoll to put it on that team (it turns that color). The two buttons switch each other off, and turning on Delete or Drag mode switches them off. Teamed ragdolls stay calm and do not fight until you press Start fight. Then both teams hunt each other, however far apart, until one side is wiped out. Ragdolls you team during a fight join in at once. You need at least one ragdoll on each team to start. Weapons are up to you: give them guns or melee weapons first, or they punch.',
'The Teams button splits humans into Red and Blue with random weapons. Builders set up camp, build forts and cannons, then soldiers raid the enemy. Only soldiers leave forts.',
'Planes bomb enemy forts and cannons. Forts and cannons are capped per team by the Team settings sliders. Construction speed follows the build speed slider.']],
['💥 Damage & gore',[
'Hits cause blood, stun, eye pops and sometimes severed limbs. Big falls hurt (unless sized up). Fire burns over time. Explosions cut limbs and stun.',
'Immortal people ignore damage. Dead bodies stay and can be thrown, burned or blown up.']]];
LOGS.push(['⛰ Terrain, tunnels, reset & saves',[
'Terrain button cycles: Off, Up, Down, Left, Right, Carve sideways, Tunnel sideways. Hold and drag on the map to use the current tool. Up and Down raise or lower the ground under the pointer. Left and Right slide the whole landscape sideways.',
'Carve sideways cuts the ground down to the height of your pointer as you drag, slicing the tops off hills. It also damages buildings and removes blocks in the way.',
'Tunnel sideways bores a real tunnel about 150 units tall at the pointer height and leaves the ground above it. Start the drag in the open at ground level so the tunnel has an entrance, then drag sideways into the hill. Moving the pointer up or down while dragging slopes the tunnel gradually. Where the hill is too low to leave a roof, the tunnel is simply cut open from the top.',
'Inside a tunnel, people and animals up to about 1.3x normal size can walk, jump (they bump their heads on the ceiling) and stand on the hill above without falling in. Bigger monsters, vehicles and bullets treat the surface as the ground. Craters, Up and Down all work with tunnels. Tunnels do not work on the Ocean map.',
'Reset map restores the original hills and removes craters, tunnels, moon craters and fallen trees, and it also resets the terrain and tunnels on the Moon and every planet. Anything standing on the ground is lifted back onto the surface. It keeps the selected map, weather, ragdolls, buildings and objects. Tap it twice to confirm.',
'Saves opens 6 save slots. Save stores the whole world: terrain, tunnels and craters, every ragdoll, vehicle, animal, building, prop, weapon, bomb and liquid, teams and forts, the radio, money and mafia state, weather, map, camera and settings. Load restores it exactly. Delete empties a slot. Tap Save on a used slot twice to overwrite it, and tap Load twice to confirm.',
'Saves are kept in this browser on this device (IndexedDB, with localStorage as a fallback). Clearing site data or switching browsers removes them.']]);
const LGP=document.createElement('div');LGP.style.cssText='position:fixed;inset:0;z-index:22;display:none;flex-direction:column;background:var(--pn);color:var(--fg);padding:calc(env(safe-area-inset-top,0px) + 8px) 8px calc(env(safe-area-inset-bottom,0px) + 8px);box-sizing:border-box;font:13px/1.45 system-ui;touch-action:auto';
function buildLogs(){LGP.textContent='';const hd=document.createElement('div');hd.style.cssText='display:flex;gap:6px;align-items:center;margin-bottom:6px';const ti=document.createElement('b');ti.textContent='📜 Logs: every mechanic';ti.style.flex='1';const q=document.createElement('input');q.type='search';q.placeholder='Search…';q.style.cssText='flex:1;min-width:0;padding:6px;border:1px solid var(--bd);border-radius:6px;background:transparent;color:var(--fg);font:inherit';const cb=document.createElement('button');cb.textContent='✖ Close';cb.onclick=()=>LGP.style.display='none';hd.append(ti,q,cb);
 const bd=document.createElement('div');bd.style.cssText='overflow-y:auto;flex:1;touch-action:pan-y;-webkit-overflow-scrolling:touch';
 const rows=[];for(const[name,items]of LOGS){const d=document.createElement('details');d.open=true;const sm=document.createElement('summary');sm.textContent=name;sm.style.cssText='font-weight:bold;padding:6px 0;cursor:pointer';d.append(sm);const li=[];for(const t of items){const p=document.createElement('div');p.textContent=t;p.style.cssText='padding:4px 0 4px 10px;border-left:2px solid var(--bd);margin:4px 0';d.append(p);li.push([p,t.toLowerCase()])}rows.push([d,li]);bd.append(d)}
 q.oninput=()=>{const v=q.value.trim().toLowerCase();for(const[d,li]of rows){let n=0;for(const[p,t]of li){const m=!v||t.includes(v);p.style.display=m?'':'none';if(m)n++}d.style.display=n?'':'none';if(v&&n)d.open=true}};
 LGP.append(hd,bd)}document.body.append(LGP);buildLogs();
{const lb=document.createElement('button');lb.textContent='📜 Logs';lb.onclick=()=>{buildLogs();const c=getComputedStyle(document.documentElement).getPropertyValue('--pn').trim();LGP.style.background=c.length==5?c.slice(0,4):c.slice(0,7);LGP.style.display='flex';stP.style.display='none';bSet.classList.remove('on')};stP.append(lb)}
/* tap a building to go inside */
const _sp=spawn;spawn=function(sl,i,x,y){if(TAP&&!st.build){const b=Z.find(q=>!q.v&&!q.an&&!['Beast','Cannon','Robot','Sentry','Car'].includes(q.t)&&Math.abs(x-q.x)<q.w/2&&-y>zb(q)-6&&-y<zb(q)+q.h);if(b){const n=Date.now();if(LB===b&&n-LT<450){LB=null;IB=b;IV.style.display='flex';drawIn();return}LB=b;LT=n}else LB=null}_sp(sl,i,x,y)};
C.addEventListener('pointerdown',()=>{TAP=1},true);addEventListener('pointerup',()=>setTimeout(()=>TAP=0),true);
const IV=document.createElement('div');IV.style.cssText='position:fixed;inset:0;z-index:20;display:none;background:#000b;flex-direction:column;align-items:center;justify-content:center;gap:8px;color:#fff;font:14px system-ui;touch-action:auto';
const ic=document.createElement('canvas');ic.width=640;ic.height=360;ic.style.cssText='width:min(96vw,640px);border-radius:8px';
const itx=document.createElement('div'),ixb=document.createElement('button');ixb.textContent='🚪 Exit building';ixb.onclick=()=>{IB=null;IV.style.display='none'};IV.append(itx,ic,ixb);document.body.append(IV);
const ix2=document.createElement('button');ix2.textContent='✖ Exit';ix2.style.cssText='position:fixed;top:calc(env(safe-area-inset-top,0px) + 8px);right:8px;z-index:21;padding:10px 16px;font-size:16px;background:#d33;color:#fff;border:0;border-radius:8px';ix2.onclick=ixb.onclick;IV.append(ix2);IV.onclick=ev=>{if(ev.target===IV)ixb.onclick()};
setInterval(()=>{if(IB)drawIn()},120);
function drawIn(){const z=IB;if(!z||z.hp<=0||!Z.includes(z)){IB=null;IV.style.display='none';return}const c=ic.getContext('2d'),t=z.t;
 c.fillStyle={House:'#eadcc0',Tower:'#d5dbe2',Hospital:'#eef6f8',Police:'#cdd6ea',Base:'#868c70',Fort:'#9a9aa4'}[t]||'#ddd';c.fillRect(0,0,640,360);c.fillStyle='#8a6a48';c.fillRect(0,300,640,60);
 if(t=='Hospital'){for(let i=0;i<3;i++){c.fillStyle='#fff';c.fillRect(60+i*190,262,120,22);c.fillStyle='#9bd';c.fillRect(60+i*190,284,8,16);c.fillRect(172+i*190,284,8,16)}c.fillStyle='#d22';c.fillRect(300,40,40,12);c.fillRect(314,26,12,40)}
 else if(t=='Police'){c.fillStyle='#333';for(let i=0;i<8;i++)c.fillRect(470+i*20,120,4,180);c.fillRect(470,120,140,6);c.fillStyle='#6a4a2a';c.fillRect(60,262,150,38)}
 else if(t=='House'){c.fillStyle='#a44';c.fillRect(50,262,170,38);c.fillStyle='#38a';c.fillRect(480,200,100,6);c.fillRect(490,206,80,60);c.fillStyle='#bde';c.fillRect(300,60,100,80)}
 else{c.fillStyle='#bbb';c.fillRect(260,262,120,10)}
 const ps=z.in.filter(e=>e.k=='h'),n=ps.length;c.textAlign='center';c.font='16px system-ui';
 ps.forEach((e,i)=>{const row=i>7?1:0,cnt=Math.min(8,n-row*8),x=60+(i%8)*(520/Math.max(cnt,1))+20,y=(t=='Police'&&e.arr?300:300)-row*70;
  c.fillStyle=(e.ov&&e.ov.sh)||e.col||'#38c';c.fillRect(x-9,y-50,18,32);c.fillStyle='#f0c6a0';c.beginPath();c.arc(x,y-60,10,0,7);c.fill();c.fillStyle='#345';c.fillRect(x-8,y-18,6,18);c.fillRect(x+2,y-18,6,18);
  if(e.g=='f'){c.fillStyle='#f5a';c.fillRect(x+4,y-72,8,6)}
  c.fillStyle='#000';c.fillText((e.g=='m'?'♂':e.g=='f'?'♀':'')+(e.pt?'❤':'')+(e.preg?'🤰':'')+(e.lab?'😣':'')+(e.t=='Police'?'👮':e.t=='BombSquad'?'💣':'')+(e.arr?'⛓':'')+(e.rec?'📋'+e.rec:'')+(e.baby?'👶':''),x,y-82);c.font='11px system-ui';c.fillText(e.t,x,y+16);c.font='16px system-ui'});
 itx.textContent=({House:'🏠 House',Tower:'🏢 Tower',Hospital:'🏥 Hospital',Police:'🚔 Police station',Base:'🪖 Military base',Fort:'🏰 Fort'}[t]||t)+' — '+(n?n+' inside':'nobody inside')}
/* ===== ADD-ON: Mafia, radiation, drag mode ===== */
const MF={paid:0,cash:0,kills:0,wallet:0,joined:0,rob:0,stolen:0,next:0,busy:null,heist:null,rnf:0},MFT=['Human','Doctor','Builder','Soldier'];
const mfV=o=>o.k=='h'&&o.al&&!o.in&&!o.rm&&!o.an&&!o.z&&!o.arr&&!o.baby&&!o.team&&!o.lab&&MFT.includes(o.t)&&!(o.taxed>fr);
const hasJob=o=>!!(o.hired||o.role||['Builder','Soldier','Doctor','Police','BombSquad','Paramedic'].includes(o.t));
const isWorker=o=>!!o&&(hasJob(o)||!!o.jr||!!o.job);
const cashOf=o=>{if(o.cash==null)o.cash=0;return o.cash};
function payStep(){}
const MFC={friendly:.85,shy:.95,jokester:.6,grumpy:.3,rude:.15,soldier:.4};
const mfN=()=>E.filter(o=>o.t=='Mafia'&&o.al&&!o.rm&&!o.z).length;
const mfR=o=>o.k=='h'&&o.al&&!o.in&&!o.rm&&!o.an&&!o.z&&!o.arr&&!o.baby&&!o.team&&!o.lab&&MFT.includes(o.t);
const MFJ={friendly:.3,shy:.25,jokester:.6,grumpy:.65,rude:.8,soldier:.4};
const ROB={House:[40,120],Tower:[150,350],Hospital:[100,250],Jobs:[100,250]};
function mfJoin(t){t.t='Mafia';t.n='mafia';t.role=0;t.job=0;t.vest=0;t.hired=0;t.team=0;t.foe=0;t.go=0;t.mfrz=0;t.mfl=0;t.wep=(t.cu['5-6']||t.cu['3-4'])?0:{t:'Pistol',cd:30};t.ov={sh:'#17171d',pn:'#17171d'};t.hair='#111';t.ms='seek';t.mc=fr+150;t.mt=0;t.sh=0;MF.joined++;say(t,'🕴 I am in.');snd(600,.3,'sine',.06,1.3);for(let i=0;i<8;i++)G.push({x:t.p[1].x,y:t.p[1].y,vx:rr(-2,2),vy:rr(-3,-1),l:30,k:'f',r:5,c:'#333'})}
const mfDone=e=>{e.isRec=0;e.rec=0;if(MF.busy===e)MF.busy=null};
function mafiaAI(e){
 if(!pre(e))return;const h=e.p[2];
 if(e.burn>0){e.burn--;dmg(e,.2);G.push({x:h.x+rr(-8,8),y:h.y+rr(-30,10),vx:0,vy:-1,l:20,k:'f',r:5,c:pk(['#f80','#fc2'])})}
 if(!e.al)return;
 if(!e.wep&&!e.cu['5-6']&&!e.cu['3-4'])e.wep={t:'Pistol',cd:30};
 if(e.ms==null){e.ms='seek';e.mc=0;e.sh=0}
 e.aim=e.f>0?0:Math.PI;
 if(e.hp<e.mh*.4&&MF.wallet>=20&&!(e.mhl>fr)){MF.wallet-=20;e.hp=e.mh;e.burn=0;e.mhl=fr+90;say(e,'💊 Patched up for $20.');snd(700,.2,'sine',.06,1.5);for(let i=0;i<10;i++)G.push({x:e.p[1].x+rr(-12,12),y:e.p[1].y+rr(-30,20),vx:rr(-1,1),vy:rr(-2,-.5),l:40,k:'f',r:5,c:'#5f8'})}
 if(e.ms=='deliver'){mfDel(e);return}
 const n=mfN();
 if(MF.busy&&(!MF.busy.al||MF.busy.rm||MF.busy.t!='Mafia'))MF.busy=null;
 if(MF.heist&&(n<3||!Z.includes(MF.heist.z)||MF.heist.z.hp<=0))MF.heist=null;
 if(!MF.heist&&n>=3&&fr>=MF.next&&e.ms=='seek'&&!MF.busy&&(MF.wallet<150||n>=5||MF.rnf>fr)){
  const z=Z.filter(q=>ROB[q.t]&&q.hp>0&&!q.v&&!q.an&&!(q.rb>fr)&&Math.abs(q.x-h.x)<3500).sort((a,b)=>Math.abs(a.x-h.x)-Math.abs(b.x-h.x))[0];
  if(z){MF.heist={z,on:0,t:0,who:null};say(e,'🕴 Boys, we are robbing that '+(z.t=='Jobs'?'job center':z.t.toLowerCase())+'.')}else MF.next=fr+600}
 if(MF.heist&&(e.ms=='seek'||e.ms=='cool'))e.ms='heist';else if(e.ms=='heist'&&!MF.heist){e.ms='seek';e.mt=0}
 if(e.ms=='heist'){const H=MF.heist,z=H.z,tx=z.x+((e.id%5)-2)*34,dx=tx-h.x;
  if(Math.abs(dx)>25){e.dir=sg(dx);e.f=e.dir;e.run=1;return}
  e.f=sg(z.x-h.x)||e.f;e.dir=0;
  if(!H.on){H.on=1;H.t=0;for(const p of(z.in||[]))say(p,'😱 Robbery!');for(const o of E)if(mfR(o)&&Math.abs(o.p[2].x-z.x)<500){o.mfl=fr+150;o.mfx=z.x;say(o,pk(['Robbery!','Run!']))}say(e,'🔫 Everybody down! This is a robbery!')}
  if(!H.who||!H.who.al||H.who.t!='Mafia')H.who=e;
  if(H.who===e){H.t++;e.aim=e.f>0?-1.1:-Math.PI+1.1;if(--e.wep.cd<=0){shoot(e);e.wep.cd=40}
   if(H.t>=240){const R_=ROB[z.t],loot=Math.round(rr(R_[0],R_[1])/5)*5;MF.wallet+=loot;MF.rob++;MF.stolen+=loot;z.rb=fr+3*SPM;
    for(let i=0;i<12;i++)G.push({x:z.x+rr(-z.w/2,z.w/2),y:-zb(z)-rr(10,z.h),vx:rr(-2,2),vy:rr(-4,-2),l:50,k:'o',r:3,c:'#fd0'});
    say(e,'💰 Robbed the '+(z.t=='Jobs'?'job center':z.t.toLowerCase())+': $'+loot+'!');snd(1300,.2,'square',.05,1.5);
    MF.heist=null;MF.next=fr+rr(900,1800);e.ms='cool';e.mc=fr+rr(120,240)}}
  return}
 if(e.ms=='cool'){if(fr<e.mc){wander(e);return}e.ms='seek';e.mt=0}
 let t=e.mt;
 if(e.ms=='seek'){
  if(!t||!(e.rec?mfR(t):mfV(t))){mfDone(e);t=e.mt=0;
   if(MF.wallet>=150&&n<5&&!MF.busy){e.rec=1;MF.busy=e}
   t=e.mt=find(e,e.rec?mfR:mfV,2200);
   if(!t){if(e.rec)MF.rnf=fr+1500;mfDone(e);wander(e);return}}
  const dx=t.p[2].x-h.x,dy=t.p[2].y-h.y;e.f=sg(dx)||e.f;
  if(Math.abs(dx)>80||Math.abs(dy)>120){e.dir=sg(dx);e.run=Math.abs(dx)>350?1:0;return}
  const cash=cashOf(t);let dem,job=0;
  if(e.rec){dem=150;e.isRec=1;t.mpay=R()<(MFJ[t.n]??.5);t.mbroke=0;say(e,'💼 Join the mafia! Here is $150. Refuse and you are dead.')}
  else{job=hasJob(t);dem=Math.round((job?rr(25,100):rr(10,40))/5)*5;t.mpay=cash>=dem&&R()<(MFC[t.n]??.6);t.mbroke=cash<dem;say(e,'💼 Pay up! $'+dem+(job?'. I hear you have a job.':' protection money.'))}
  e.dem=dem;e.ms='demand';e.mu=fr+75;t.mfrz=fr+110;t.mfx=h.x;t.go=0;t.taxed=fr+3*SPM;
  t.f=sg(h.x-t.p[2].x)||1;say(t,pk(['Uh oh...','Wait, what?!','Oh no, the mafia...']));snd(160,.25,'sawtooth',.06,.6);return}
 if(e.ms=='demand'){
  if(!t||!mfV0(t)){mfDone(e);e.ms='seek';e.mt=0;return}
  const dx=t.p[2].x-h.x;e.f=sg(dx)||e.f;e.dir=0;e.aim=Math.atan2(t.p[1].y-e.p[6].y,t.p[1].x-e.p[6].x);
  if(fr<e.mu)return;
  const dem=e.dem;t.mfrz=0;
  if(t.mpay&&e.isRec){
   if(MF.wallet>=150&&mfN()<5){MF.wallet-=150;say(e,'Welcome to the family.');mfJoin(t)}else say(e,'Never mind...');
   mfDone(e);e.ms='cool';e.mc=fr+rr(120,260);e.mt=0;return}
  if(t.mpay){t.cash-=dem;MF.wallet+=dem;MF.paid++;MF.cash+=dem;
   for(let i=0;i<7;i++)G.push({x:t.p[1].x,y:t.p[1].y,vx:(h.x-t.p[1].x)*.03+rr(-1,1),vy:rr(-4,-2),l:45,k:'o',r:3,c:'#fd0'});
   snd(1300,.12,'square',.05,1.5);say(t,pk(['Fine, take it.','Here you go...','Just leave me alone.']));say(e,pk(['Pleasure doing business.','Smart choice.']));
   e.ms='cool';e.mc=fr+rr(120,260);e.mt=0;return}
  say(t,e.isRec?pk(['Never!','I am no criminal!','Get lost!']):t.mbroke?'I am broke!':pk(['No way!','Get lost!','I am not paying!']));say(e,'Wrong answer.');
  e.isRec=0;t.mfl=fr+260;t.mfx=h.x;e.ms='shoot';e.sh=0;e.mu=fr+700;e.wep.cd=10;return}
 if(e.ms=='shoot'){
  if(!t||t.rm||fr>e.mu||e.sh>=18){mfDone(e);say(e,'Next time...');e.ms='cool';e.mc=fr+rr(120,260);e.mt=0;return}
  if(!t.al||t.in){
   if(!t.al&&!t.mfk){t.mfk=1;MF.kills++;const c=cashOf(t);MF.wallet+=c;MF.cash+=c;t.cash=0;say(e,'💀 That is what happens.')}
   mfDone(e);e.ms='cool';e.mc=fr+rr(150,300);e.mt=0;return}
  const q=t.p[1],dx=q.x-h.x,d=hy(dx,q.y-h.y);e.f=sg(dx)||e.f;
  if(d>420){e.dir=sg(dx);e.run=1}
  const T=d/GUN.Pistol.v,ax=q.x+(q.x-q.px)*T,ay=q.y+(q.y-q.py)*T;
  e.aim=Math.atan2(ay-e.p[6].y,ax-e.p[6].x);
  if(--e.wep.cd<=0&&d<700){shoot(e);e.sh++;e.wep.cd=24+rr(0,6)}
  return}
 e.ms='seek'}
const mfV0=o=>o.k=='h'&&o.al&&!o.in&&!o.rm;
/* mafia plane and weed deliveries */
function mfExit(e,z){const i=z.in.indexOf(e);if(i>=0)z.in.splice(i,1);e.in=0;e.it=0;place(e,z.x+z.d*(z.w/2+30),-hgt(z.x)-40*e.sc)}
function mfAbort(){const D=MF.dl,z=MF.plane;MF.dl=null;MF.callAt=fr+rr(900,1800);if(!D)return;const p=D.p;if(p&&z&&p.in===z)mfExit(p,z);if(p&&p.al&&!p.rm&&p.t=='Mafia'){p.ms='cool';p.mc=fr+120}}
function mfFly(z,lx){const dx=lx-z.x,ad=Math.abs(dx),g=hgt(z.x);z.d=sg(dx)||z.d;z.x+=sg(dx)*Math.min(7,ad);const ta=g+Math.min(450,Math.max(0,ad-80)*.5);z.alt+=Math.max(-4,Math.min(5,ta-z.alt));z.alt=Math.max(z.alt,g);return ad<20&&z.alt<=g+3}
function mfCall(){const z=MF.plane,m=E.filter(o=>o.t=='Mafia'&&o.al&&!o.rm&&!o.in&&!o.z&&!MF.heist&&!MF.busy&&(o.ms=='seek'||o.ms=='cool')).sort((a,b)=>Math.abs(a.p[2].x-z.x)-Math.abs(b.p[2].x-z.x))[0],pool=E.filter(o=>mfR(o)&&Math.abs(o.p[2].x-z.x)<6000&&!(o.mfw>fr));
 if(!m||!pool.length){MF.callAt=fr+600;return}
 const t=pk(pool),offer=Math.round(rr(10,100)/5)*5;t.mfw=fr+SPM;say(t,'📞 Yo! I need some weed. $'+offer+' for a delivery?');snd(900,.1,'sine',.05,1.2);
 if(R()>.3+offer/140){say(m,pk(['Not worth my time.','Too cheap.','Pass.']));MF.callAt=fr+rr(900,1800);return}
 say(m,'🕴 Deal. $'+offer+' for the weed.');m.ms='deliver';MF.dl={p:m,who:t,offer,st:'toplane',t0:fr,dir:1}}
function mfPlaneStep(){let z=MF.plane;if(z&&(!Z.includes(z)||z.hp<=0)){MF.plane=null;if(MF.dl)mfAbort();z=null}
 if(!z){if(MF.wallet>=1500){const m=E.find(o=>o.t=='Mafia'&&o.al&&!o.rm&&!o.in&&!o.z);if(m){const amt=MF.wallet,x=m.p[2].x+m.f*260;MF.wallet=0;mkZ('Airplane',x);const pz=Z[Z.length-1];pz.mfp=1;pz.c='#202028';pz.alt=hgt(x);pz.d=m.f||1;for(const o of E)if(o.go===pz)o.go=0;MF.plane=pz;MF.home=x;MF.callAt=fr+rr(600,1200);say(m,'✈ We just bought a plane for $'+amt+'!');snd(500,.4,'sawtooth',.06,.8)}}return}
 const D=MF.dl;if(!D){z.alt=Math.max(hgt(z.x),z.alt-4);if(fr>=MF.callAt&&mfN()>0)mfCall();return}
 const p=D.p,t=D.who;if(!p.al||p.rm||p.t!='Mafia'||fr-D.t0>5*SPM){mfAbort();return}
 const gone=!t||!t.al||t.rm||t.in;
 if(D.st=='toplane'){if(gone)mfAbort();return}
 if(D.st=='fly'){if(gone){D.st='home';return}if(mfFly(z,t.p[2].x-D.dir*300)){D.st='give';mfExit(p,z)}return}
 if(D.st=='give'){if(gone)D.st='back';return}
 if(D.st=='home'&&mfFly(z,MF.home)){mfExit(p,z);p.ms='cool';p.mc=fr+rr(120,240);MF.dl=null;MF.callAt=fr+rr(1200,2400)}}
function mfDel(e){const D=MF.dl,P=MF.plane,h=e.p[2];if(!D||D.p!==e||!P){e.ms='cool';e.mc=fr+60;return}
 if(D.st=='toplane'){const dx=P.x-h.x;if(Math.abs(dx)>80){e.dir=sg(dx);e.f=e.dir;e.run=1;return}if(P.alt>hgt(P.x)+6)return;enter(e,P);e.it=1e9;D.dir=sg(D.who.p[2].x-P.x)||1;D.st='fly';say(e,'✈ Taking off for the delivery!');snd(300,.5,'sawtooth',.05,.7);return}
 if(D.st=='give'){const t=D.who;if(!t||!t.al||t.rm||t.in){D.st='back';return}const dx=t.p[2].x-h.x;e.f=sg(dx)||e.f;if(Math.abs(dx)>50){e.dir=sg(dx);e.run=1;return}
  const w=item('Weed',t.p[2].x+e.f*22,t.p[2].y-24,14,10);w.dieAt=fr+240;say(e,pk(['🌿 Here is your weed.','Delivery for you.']));say(t,pk(['🌿 Thanks man!','Finally! Here is $'+D.offer+'.']));
  t.cash=Math.max(0,cashOf(t)-D.offer);MF.wallet+=D.offer;MF.cash+=D.offer;MF.weed=(MF.weed||0)+1;t.smk=fr+400;t.mfw=fr+3*SPM;
  for(let i=0;i<7;i++)G.push({x:t.p[1].x,y:t.p[1].y,vx:(h.x-t.p[1].x)*.03+rr(-1,1),vy:rr(-4,-2),l:45,k:'o',r:3,c:'#fd0'});snd(1300,.12,'square',.05,1.5);D.st='back';return}
 if(D.st=='back'){const dx=P.x-h.x;if(Math.abs(dx)>80){e.dir=sg(dx);e.f=e.dir;e.run=1;return}enter(e,P);e.it=1e9;D.st='home';say(e,'✈ Heading home.')}}
function mfMisc(){for(const o of E){if(o.dieAt&&fr>o.dieAt&&!o.rm)rm(o);if(o.smk>fr&&fr%8==0&&o.al&&!o.in&&o.p)G.push({x:o.p[0].x+(o.f||1)*6,y:o.p[0].y,vx:rr(-.3,.3),vy:-1,l:50,k:'f',r:4,c:'#9a9'})}}
/* people who meet the mafia, and people near radiation */
const RADX=['Robot','Still Life','Shadow'];
function victimAI(e){
 if(e.k!='h'||!e.al||e.in||e.rm||e.stun>0||e.comp)return;
 if(e.mfrz>fr){e.dir=0;e.run=0;e.fgt=0;e.go=0;return}
 if(e.mfl>fr&&e.mfx!=null){const dx=e.p[2].x-e.mfx;e.dir=sg(dx)||1;e.f=e.dir;e.run=1;return}
 if(RAD.length&&!RADX.includes(e.t)&&!e.imm&&!(MON(e)&&e.t=='Monster')){
  for(const r of RAD){const d=e.p[2].x-r.x;
   if(Math.abs(d)<r.r+120){e.dir=sg(d)||(e.id%2?1:-1);e.f=e.dir;e.run=Math.abs(d)<r.r?1:0;e.go=0;return}}}}
const _aiRM=ai;ai=function(e){_aiRM(e);victimAI(e)};
/* radiation: stays over a nuke blast for 50 seconds of game time */
function radStep(){
 if(!RAD.length)return;
 for(const r of RAD){const el=fr-r.t0,k=1-.5*el/r.life,rate=.09*k;
  if(fr%3==0)for(let i=0;i<2;i++){const x=r.x+rr(-r.r,r.r);G.push({x,y:-hgt(x)-rr(0,40),vx:rr(-.3,.3),vy:-rr(.2,.8),l:rr(40,90),k:'f',r:rr(3,6),c:pk(['#9f3','#7e2','#cf5'])})}
  for(const e of E){
   if(e.k!='h'||!e.al||e.in||e.rm||e.imm||RADX.includes(e.t))continue;
   const h=e.p[2];if(Math.abs(h.x-r.x)>=r.r||h.y<-700)continue;
   dmg(e,rate);e.radT=fr;
   if((fr+e.id)%110==0){G.push({x:h.x+rr(-10,10),y:h.y-30,vx:rr(-1,1),vy:-1.5,l:40,k:'f',r:5,c:'#9f3'});if(!e.an&&e.t!='Monster'&&R()<.5)say(e,pk(['☢ I feel sick...','Radiation! Get out!','My skin is burning...']))}}}
 RAD=RAD.filter(r=>fr-r.t0<r.life)}
function radDraw(){
 if(!RAD.length)return;const z=cam.z;
 for(const r of RAD){const el=fr-r.t0,left=Math.max(0,r.life-el),al=Math.min(1,left/200)*Math.min(1,el/30),pul=.75+.25*Math.sin(fr*.08),gh=Math.min(420,r.r*.55)*z;
  if(sx(r.x+r.r)<-60||sx(r.x-r.r)>W+60)continue;
  X.save();X.beginPath();let f=1;
  for(let q=r.x-r.r;q<=r.x+r.r;q+=25){const a=sx(q),b=sy(-hgt(q));f?X.moveTo(a,b):X.lineTo(a,b);f=0}
  for(let q=r.x+r.r;q>=r.x-r.r;q-=25)X.lineTo(sx(q),sy(-hgt(q))-gh*(.7+.3*Math.sin(q/90+fr*.05)));
  X.closePath();const y0=sy(-hgt(r.x)),g=X.createLinearGradient(0,y0,0,y0-gh);g.addColorStop(0,'rgba(150,255,60,'+(.62*al*pul)+')');g.addColorStop(1,'rgba(150,255,60,0)');X.fillStyle=g;X.fill();X.restore();
  for(const ex of[r.x-r.r,r.x+r.r]){const a=sx(ex),b=sy(-hgt(ex));X.strokeStyle='rgba(255,220,0,'+.8*al+')';X.lineWidth=Math.max(1.5,3*z);X.setLineDash([10*z,8*z]);X.beginPath();X.moveTo(a,b);X.lineTo(a,b-120*z);X.stroke();X.setLineDash([]);X.font=Math.max(14,26*z)+'px system-ui';X.textAlign='center';X.fillStyle='rgba(255,220,0,'+al+')';X.fillText('☢',a,b-128*z)}
  const lx=Math.max(100,Math.min(W-100,sx(r.x))),ly=Math.max(130,y0-gh-10);X.font='bold 15px system-ui';X.textAlign='center';X.lineWidth=4;X.strokeStyle='rgba(0,0,0,'+.7*al+')';const tx='☢ RADIATION '+Math.ceil(left/(SPM/60))+'s';X.strokeText(tx,lx,ly);X.fillStyle='rgba(190,255,80,'+al+')';X.fillText(tx,lx,ly)}
 for(const e of E)if(e.radT&&fr-e.radT<25&&e.al&&!e.in){X.font=(14*z)+'px system-ui';X.textAlign='center';X.fillStyle='#9f3';X.fillText('☢',sx(e.p[0].x)+10*z,sy(e.p[0].y)-16*z)}}
/* drag mode */
let DRG=0,DZ=null;
const _grDr=grab;grab=(x,y)=>{if(!DRG)return _grDr(x,y);let b=null,bd=46/cam.z;for(const e of E)for(const p of e.p){const d=hy(p.x-x,p.y-y);if(d<bd){bd=d;b={e,p}}}return b};
const _spDr=spawn;spawn=function(){if(DRG)return;return _spDr.apply(this,arguments)};
C.addEventListener('pointerdown',e=>{if(!DRG||e.button!=0||ptr.size>0)return;const x=wx(e.clientX),y=wy(e.clientY);
 if(grab(x,y))return;
 if(Z.some(z=>(z.v||z.an)&&Math.abs(x-z.x)<z.w/2&&-y>(z.alt||0)&&-y<(z.alt||0)+z.h))return;
 let hit=null;
 for(const z of Z)if(!z.v&&!z.an&&z.t!='Beast'&&Math.abs(x-z.x)<z.w/2&&-y>zb(z)-6&&-y<zb(z)+z.h){hit={z,ox:x-z.x};break}
 if(!hit)for(const b of SB)if(Math.abs(x-b.x)<b.w/2&&Math.abs(y-b.y)<b.h/2){hit={b,ox:x-b.x,oy:y-b.y};break}
 if(!hit)return;
 e.stopImmediatePropagation();e.preventDefault();try{C.setPointerCapture(e.pointerId)}catch(_){}DZ=hit;DZ.id=e.pointerId;snd(500,.05,'sine',.04,1.3)},true);
C.addEventListener('pointermove',e=>{if(!DZ||e.pointerId!==DZ.id)return;const x=wx(e.clientX),y=wy(e.clientY);
 if(DZ.z){const z=DZ.z;z.x=Math.max(-LIM(),Math.min(LIM(),x-DZ.ox));if(z.pad!=null)z.pad=hill(z.x)}
 else{const b=DZ.b;b.x=x-DZ.ox;b.y=Math.min(y-DZ.oy,-b.h/2)}},true);
addEventListener('pointerup',()=>{DZ=null});addEventListener('pointercancel',()=>{DZ=null});
function dragBody(){const d=gd2;if(!d||!d.e||d.e.rm||d.e.in)return;const e=d.e,p=d.p,dx=p.x-(d.lx==null?p.x:d.lx),dy=p.y-(d.ly==null?p.y:d.ly);d.lx=p.x;d.ly=p.y;
 for(const q of e.p){if(q===p)continue;q.x+=dx*.7;q.y+=dy*.7;q.px+=dx*.7;q.py+=dy*.7}
 if(e.k=='h'){e.stun=Math.max(e.stun||0,12);e.ic=Math.max(e.ic||0,40)}}
const _stepDr=step;step=function(){_stepDr();if(DRG&&gd2)dragBody()};
function dragDraw(){if(!DRG)return;const z=cam.z;
 if(gd2){const p=gd2.p;X.strokeStyle='#fd0';X.lineWidth=3;X.beginPath();X.arc(sx(p.x),sy(p.y),Math.max(12,16*z),0,7);X.stroke()}
 if(DZ){const o=DZ.z?{x:DZ.z.x,w:DZ.z.w,t:zb(DZ.z)+DZ.z.h,b:zb(DZ.z)}:{x:DZ.b.x,w:DZ.b.w,t:-(DZ.b.y-DZ.b.h/2),b:-(DZ.b.y+DZ.b.h/2)};X.strokeStyle='#fd0';X.lineWidth=3;X.setLineDash([8,6]);X.strokeRect(sx(o.x-o.w/2),sy(-o.t),o.w*z,(o.t-o.b)*z);X.setLineDash([])}
 X.save();X.setTransform(1,0,0,1,0,0);const ty=$('top').getBoundingClientRect().bottom+6,t='✋ Drag mode: drag anything';X.font='bold 13px system-ui';X.textAlign='center';const w=X.measureText(t).width+20;X.fillStyle='rgba(0,0,0,.55)';X.fillRect(W/2-w/2,ty,w,24);X.fillStyle='#fff';X.fillText(t,W/2,ty+17);X.restore()}
const bDrag=bt('✋ Drag mode: Off',()=>{DRG^=1;if(DRG&&DEL)bDel.click();DZ=null;bDrag.textContent='✋ Drag mode: '+(DRG?'On':'Off');bDrag.classList.toggle('on',!!DRG);C.style.cursor=DRG?'grab':''});
{const _bdc=bDel.onclick;bDel.onclick=function(){if(!DEL&&DRG)bDrag.click();return _bdc.apply(this,arguments)}}

/* follow camera: double-tap a ragdoll */
let FOL=null,FLT={};
C.addEventListener('pointerdown',e=>{if(e.button!=0||ptr.size>0)return;const px=wx(e.clientX),py=wy(e.clientY),g=grab(px,py),n=Date.now();if(!g){const vz=Z.find(z=>z.v&&Math.abs(px-z.x)<z.w/2&&-py>(z.alt||0)&&-py<(z.alt||0)+z.h);if(vz){if(FLT.e===vz&&n-FLT.t<400){fmenu(vz,e.clientX,e.clientY);FLT={}}else FLT={e:vz,t:n};return}}
 if(!g||g.e.k!='h'||g.e.rm){FLT={};return}
 if(FLT.e===g.e&&n-FLT.t<400){fmenu(g.e,e.clientX,e.clientY);FLT={}}else FLT={e:g.e,t:n}},true);
const _drF=draw;draw=function(){
 if(FOL){if(FOL.rm||!(FOL.p?E.includes(FOL):Z.includes(FOL))||(pan&&pan.m>8)||K.ArrowLeft||K.ArrowRight||K.ArrowUp||K.ArrowDown||K.a||K.d||K.w||K.s)FOL=null;
  else{const h=FOL.p?FOL.p[2]:{x:FOL.x,y:-(FOL.alt||0)-FOL.h/2};cam.x+=(h.x-cam.x)*.12;cam.y+=(h.y-40-cam.y)*.12}}
 _drF();
 if(FOL){X.save();X.setTransform(1,0,0,1,0,0);const ty=$('top').getBoundingClientRect().bottom+(DRG?36:6),t='🎥 Following · double-tap again to stop';X.font='bold 13px system-ui';X.textAlign='center';const w=X.measureText(t).width+20;X.fillStyle='rgba(0,0,0,.55)';X.fillRect(W/2-w/2,ty,w,24);X.fillStyle='#fff';X.fillText(t,W/2,ty+17);X.restore()}};

/* ===== ADD-ON 2: disasters, alien goop, bone breaker, stacking props, chairs ===== */
let DS=[],RKS=[];
const dsClear=()=>{DS=[];RKS=[]};

/* ---------- stacking props (box physics) ---------- */
const BX={Crate:[17,17,1],Barrel:[14,16,1.2],Radio:[20,13,1],Chair:[15,22,.8]};
function tagE(e){
 if(e.k!='o'){e.bx=0;return}
 const d=BX[e.t];
 if(d){e.bx=1;e.hw=d[0];e.hh=Math.min(d[1],e.p[0].r);e.m=d[2]}
 else{e.bx=0;if(e.t=='Ball'||e.t=='Rock'||CCP[e.t]){e.cc=1;e.m=e.t=='Rock'?Math.pow(e.p[0].r/14,2):CCP[e.t]||.8}else e.m=1}
 if(e.t=='Chair'&&e.fd==null)e.fd=R()<.5?1:-1}
const gndB=q=>!MP.w&&q.y+q.r>=-hgt(q.x)-.8;
function boxCirc(A,O){
 const a=A.p[0],P=O.p,n=O.t=='Plank'?6:1,r=P[0].r;
 for(let i=0;i<n;i++){
  const t=n>1?i/(n-1):0,x=n>1?P[0].x+(P[1].x-P[0].x)*t:P[0].x,y=n>1?P[0].y+(P[1].y-P[0].y)*t:P[0].y;
  if(Math.abs(x-a.x)>A.hw+r+2||Math.abs(y-a.y)>A.hh+r+2)continue;
  const dx=x-a.x,dy=y-a.y,nx=Math.max(-A.hw,Math.min(A.hw,dx)),ny=Math.max(-A.hh,Math.min(A.hh,dy)),ex=dx-nx,ey=dy-ny,d=hy(ex,ey);
  if(d>=r)continue;
  let px,py;
  if(d>.001){const k=(r-d)/d;px=ex*k;py=ey*k}
  else{const ox=A.hw-Math.abs(dx),oy=A.hh-Math.abs(dy);if(oy<ox){px=0;py=(dy>0?1:-1)*(oy+r)}else{px=(dx>0?1:-1)*(ox+r);py=0}}
  const mt=A.m+O.m,wo=A.m/mt,wa=O.m/mt;
  if(n>1){const k=1/((1-t)*(1-t)+t*t);P[0].x+=px*wo*(1-t)*k;P[0].y+=py*wo*(1-t)*k;P[1].x+=px*wo*t*k;P[1].y+=py*wo*t*k}
  else{P[0].x+=px*wo;P[0].y+=py*wo}
  a.x-=px*wa;a.y-=py*wa;
  if((O.t=='Plank'||O.t=='Rock')&&Math.abs(py)>Math.abs(px)){
   let vo=0;for(const q of P)vo+=q.x-q.px;vo/=P.length;
   const dv=(vo-(a.x-a.px))*.3;for(const q of P)q.px+=dv*wo;a.px-=dv*wa}}}
function boxCol(){
 let bs=null,os=null;
 for(const e of E){if(e.bx==null)tagE(e);if(e.in||e.rm)continue;if(e.bx)(bs||(bs=[])).push(e);else if(e.cc||e.t=='Plank')(os||(os=[])).push(e)}
 if(!bs)return;
 for(let i=0;i<bs.length;i++){
  const A=bs[i],a=A.p[0];
  for(let j=i+1;j<bs.length;j++){
   const B=bs[j],b=B.p[0],dx=b.x-a.x,dy=b.y-a.y,ox=A.hw+B.hw-Math.abs(dx),oy=A.hh+B.hh-Math.abs(dy);
   if(ox<=0||oy<=0)continue;
   const mt=A.m+B.m;
   if(oy<=ox){
    const aUp=a.y<b.y,U=aUp?A:B,Lw=aUp?B:A,u=U.p[0],l=Lw.p[0];
    let wu=Lw.m/mt,wl=U.m/mt;if(gndB(l)){wu=1;wl=0}
    const oc=Math.min(oy,6);u.y-=oc*wu;l.y+=oc*wl;
    const dv=((u.x-u.px)-(l.x-l.px))*.45;u.px+=dv*wu;l.px-=dv*wl}
   else{const s=dx>0?1:-1,wa=B.m/mt,wb=A.m/mt;const xc=Math.min(ox,6);a.x-=s*xc*wa;b.x+=s*xc*wb}}
  if(os)for(const O of os)boxCirc(A,O)}
 for(const A of bs){const q=A.p[0];if(!MP.w){const g0=pgy(q);if(q.y+q.r>g0)q.y=g0-q.r}}}

/* ---------- alien goop ---------- */
function goopStep(){
 let GP=null;
 for(const q of L)if(q.t=='Alien Goop')(GP||(GP=[])).push(q);
 if(!GP){return}
 const hs=E.filter(e=>e.k=='h'&&e.al&&!e.in&&!e.rm);
 for(const e of hs)e.gpn=0;
 for(const q of GP){
  if(q.at){const e=q.at.e;if(!e||e.rm||!e.al||!E.includes(e))q.at=0;else{const p=q.at.p;q.x=p.x+q.ox;q.y=p.y+q.oy;q.vx=0;q.vy=0;e.gpn=(e.gpn||0)+1;continue}}
  if(!q.tg||!q.tg.al||q.tg.rm||(q.tk=(q.tk||0)-1)<=0){
   q.tk=15;let b=null,bd=700;
   for(const e of hs){if((e.gpn||0)>=16)continue;const d=hy(e.p[2].x-q.x,e.p[2].y-q.y);if(d<bd){bd=d;b=e}}
   if(b&&b!==q.tg){q.tg=b;q.ti=R()*b.p.length|0;if(!q.lc){q.lc=1;const t=b.p[q.ti],d=hy(t.x-q.x,t.y-q.y)||1;q.vx=(t.x-q.x)/d*9;q.vy=(t.y-q.y)/d*9-3}}
   else if(!b)q.tg=null}
  if(q.tg){
   const t=q.tg.p[q.ti],dx=t.x-q.x,dy=t.y-q.y,d=hy(dx,dy)||1;
   q.vx+=dx/d*1.1;q.vy+=dy/d*1.1-st.g*.8;
   const sp=hy(q.vx,q.vy);if(sp>13){q.vx*=13/sp;q.vy*=13/sp}
   if(d<t.r+6&&(q.tg.gpn||0)<18){q.at={e:q.tg,p:t};q.ox=Math.max(-5,Math.min(5,q.x-t.x));q.oy=Math.max(-5,Math.min(5,q.y-t.y));q.l=Math.max(q.l,260);q.tg.gpn=(q.tg.gpn||0)+1}}}
 for(const e of hs){
  const n=e.gpn||0;if(!n)continue;
  const pull=Math.min(3.4,.5+n*.2);
  for(const p of e.p)if(!MP.w||p.y<60)p.y+=pull;
  e.sp*=.7;
  if(n>=3)e.stun=Math.max(e.stun,6);
  if(R()<.02)G.push({x:e.p[1].x+rr(-8,8),y:e.p[1].y+rr(-8,12),vx:0,vy:.6,l:60,k:'b',r:rr(1.5,3),c:'#18e8b8'})}}

/* ---------- bone breaker syringe ---------- */
function breakBones(h){
 h.bb=1;h.bbo={};
 for(const c of h.c){h.bbo[c[0]+'-'+c[1]]=c[2];c[2]*=rr(.62,.86)}
 h.wep=0;h.go=0;h.foe=0;h.sp=0;h.dir=0;h.stun=Math.max(h.stun,60);if(h.sit)standUp(h);h.cs=0;
 for(const q of h.p){q.x+=rr(-4,4);q.y-=rr(0,3);for(let i=0;i<2;i++)G.push({x:q.x,y:q.y,vx:rr(-2.5,2.5),vy:rr(-3.5,-.5),l:rr(200,400),k:'o',r:rr(2,3.5),c:'#f3efdc'})}
 blood(h.p[1].x,h.p[1].y,12);
 snd(320,.08,'square',.09,.3);snd(240,.1,'square',.09,.3);snd(180,.12,'triangle',.09,.4);
 say(h,pk(['AAAAH!! My bones!','CRACK... I cannot move!','Ow ow ow...!']))}
function fixBones(h){
 if(!h.bb)return;h.bb=0;
 if(h.bbo)for(const c of h.c){const o=h.bbo[c[0]+'-'+c[1]];if(o!=null)c[2]=o}
 h.bbo=0}
const _giB=giveItem;
giveItem=function(h,n){
 if(n=='Bone Breaker'){if(!h.al||h.bb||h.in)return 0;breakBones(h);return 1}
 if(n=='Heal'&&h.bb){const r=_giB(h,n);if(r)fixBones(h);return r}
 return _giB(h,n)};

/* ---------- chairs ---------- */
const SITT=['Human','Doctor','Builder','Soldier','Robot','Kidnapper','Ukrainian'];
const canSit=e=>e.k=='h'&&e.al&&!e.in&&!e.an&&SITT.includes(e.t)&&!e.z&&!e.bb&&!e.comp&&!e.team&&!e.arr&&e.sc*e.s<=1.35&&!(e.burn>0);
const freeChair=c=>!(c.occ&&c.occ.sit===c&&E.includes(c.occ));
function sitDown(e,c){e.sit=c;c.occ=e;e.cs=0;e.f=c.fd;e.sh0=e.hp;e.sdur=rr(500,1800);e.sp=0;e.dir=0;say(e,pk(['Ahh, comfy.','Nice chair!','*sits down*','Finally, a seat.']))}
function standUp(e){const c=e.sit;e.sit=0;if(c&&c.occ===e)c.occ=0;e.cs=0;e.sct=fr+rr(400,1200);for(const q of e.p){q.y-=5;q.py=q.y}}
function poseSit(e){
 const c=e.sit.p[0],f=e.sit.fd,s=e.sc*e.s,p=e.p,hx=c.x-f*3,hy2=c.y-2*s,nx=hx,ny=hy2-30*s;
 const set=(i,x,y)=>{const q=p[i];q.x=x;q.y=y;q.px=x;q.py=y};
 e.f=f;
 set(2,hx,hy2);set(1,nx,ny);set(0,hx,hy2-48*s);
 set(3,nx+f*4*s,ny+10.5*s);set(4,nx+f*17*s,ny+20*s);
 set(5,nx-f*2*s,ny+11.5*s);set(6,nx+f*6*s,ny+25.5*s);
 set(7,hx+f*16.5*s,hy2-1*s);set(8,hx+f*18.5*s,hy2+16.9*s);
 set(9,hx+f*16.7*s,hy2+.5*s);set(10,hx+f*19.7*s,hy2+18.3*s)}
function chairSeek(e){
 if(!canSit(e))return;
 const h=e.p[2];
 if(e.cs){
  const c=e.cs,cp=c.p[0];
  if(!E.includes(c)||!freeChair(c)||e.foe||e.stun>0||++e.cst>1500||e.wep){e.cs=0;return}
  const dx=cp.x-h.x;e.dir=Math.abs(dx)>9?sg(dx):0;if(e.dir)e.f=e.dir;
  if(Math.abs(dx)<=9&&Math.abs(h.y-(cp.y-12))<45&&Math.abs(e.sp)<1.3)sitDown(e,c);
  return}
 if(fr<(e.sct||0)||e.foe||e.wep||e.role||e.job||isWorker(e)||e.pz>0||e.stun>0||R()>.003)return;
 let b=null,bd=500;
 for(const c of E)if(c.t=='Chair'&&!c.rm&&freeChair(c)){const d=Math.abs(c.p[0].x-h.x);if(d<bd&&Math.abs(c.p[0].y-h.y)<90){bd=d;b=c}}
 if(b){e.cs=b;e.cst=0}}
const _aiC=ai;
ai=function(e){
 if(e.k=='h'&&e.al){
  if(e.bb){e.stun=Math.max(e.stun,30);e.dir=0;e.sp=0;if(e.sit)standUp(e);return}
  if(e.sit){
   const c=e.sit;
   if(e.stun>2||e.hp<e.sh0-.5||!E.includes(c)||c.rm||e.in||e.z||e.burn>0||e.foe||--e.sdur<=0||(gd2&&gd2.e===e)||Object.keys(e.cu).length)standUp(e);
   else{if(e.hp>e.sh0)e.sh0=e.hp;e.stun=Math.max(e.stun,2);e.dir=0;return}}}
 _aiC(e);
 if(e.k=='h'&&e.al&&!e.sit)chairSeek(e)};
function chairStep(){
 let any=false;
 for(const c of E)if(c.t=='Chair'&&!c.rm){any=true;break}
 for(const e of E)if(e.sit){if(!E.includes(e.sit)||e.rm||!e.al||e.bb)standUp(e);else poseSit(e)}
 if(!any)return;
 for(const c of E){
  if(c.t!='Chair'||c.rm||!freeChair(c))continue;
  const cp=c.p[0];
  for(const e of E){
   if(e.sit||e.cs&&e.cs!==c||!canSit(e)||e.wep||(gd2&&gd2.e===e))continue;
   const h=e.p[2];
   if(h.y-h.py>1.2&&Math.abs(h.x-cp.x)<18&&h.y>cp.y-44&&h.y<cp.y+8){sitDown(e,c);break}}}}

/* ---------- disasters ---------- */
function mkRock(x,y,vx,vy,r){
 const e=ent('o','Rock',[mkp(x,y,r)],[]);e.hp=1e9;e.bx=0;e.cc=1;e.m=Math.pow(r/14,2);
 const p=e.p[0];p.px=x-vx;p.py=y-vy;RKS.push(e);
 while(RKS.length>26){const o=RKS.shift();if(E.includes(o))rm(o)}
 return e}
function strike(d){
 let lx,ly,tg=null;
 if(d.n==0){lx=d.x;ly=-hgt(lx)-4}
 else{
  const ps=E.filter(o=>o.k=='h'&&o.al&&!o.in&&Math.abs(o.p[2].x-d.x)<1200);
  if(ps.length&&R()<.45){tg=pk(ps);lx=tg.p[2].x+rr(-20,20);ly=-hgt(lx)-4}
  else{lx=d.x+rr(-700,700);ly=-hgt(lx)-4}}
 const top=Math.min(-1300,wy(0)-250);let px=lx+rr(-40,40),py=top;
 for(let i=1;i<=7;i++){const nx=i==7?lx:lx+rr(-55,55),ny=top+(ly-top)*i/7;BM.push({a:px,b:py,c:nx,d:ny,l:12});px=nx;py=ny}
 ex(lx,ly,110,100);flash=Math.max(flash,.8);shake=Math.max(shake,12);
 for(const e of E)if(e.k=='h'&&e.al&&!e.in&&!e.imm&&hy(e.p[2].x-lx,e.p[2].y-ly)<130)e.burn=240;
 for(let i=0;i<14;i++)G.push({x:lx+rr(-20,20),y:ly-rr(0,20),vx:rr(-1.5,1.5),vy:-rr(1,4),l:rr(40,80),k:'f',r:rr(6,12),c:pk(['#555','#777','#fc2'])});
 setTimeout(()=>snd(50,1.2,'sawtooth',.2,.3),250)}
function dsAdd(i,x){
 if(i==0){DS.push({t:'tornado',x,v:0,l:1500,m:1500,tx:null,wt:0,sp:2});snd(70,1.5,'sawtooth',.1,.7)}
 else if(i==1){DS.push({t:'quake',x,l:520,m:520});snd(45,1.5,'sawtooth',.2,.5)}
 else if(i==2){DS.push({t:'bolt',x,l:240,m:240,n:0,cd:0})}
 else{
  const gs=[-340,-170,0,170,340].map(o=>hgt(x+o)),yb=-Math.min(...gs)+30;
  const sb=[{t:'Ramp',x:x-185,y:0,w:310,h:1,d:1,hid:1},{t:'Ramp',x:x+185,y:0,w:310,h:1,d:-1,hid:1},{t:'Block',x:x,y:0,w:60,h:1,d:1,hid:1}];
  for(const b of sb)SB.push(b);
  DS.push({t:'volcano',x,l:1300,m:1300,g0:hgt(x),yb,sb,Hp:0,H:420});snd(40,2,'sawtooth',.2,.4)}}
function volGeom(d,Hp){
 const pk2=-d.g0-Hp,h=d.yb-pk2;d.peak=pk2;
 for(const b of d.sb){b.h=Math.max(1,h);b.y=d.yb-b.h/2}}
function dsStep(){
 if(st.build)return;
 goopStep();chairStep();
 if(RKS.length){
  RKS=RKS.filter(e=>E.includes(e));
  const hs=E.filter(e=>e.k=='h'&&!e.in);
  for(const h of hs)if(h.rkc>0)h.rkc--;
  for(const e of RKS){
   const p=e.p[0],sp=hy(p.x-p.px,p.y-p.py);if(sp<5)continue;
   for(const h of hs){if(h.rkc>0||Math.abs(h.p[2].x-p.x)>p.r+120)continue;
    for(const q of h.p)if(hy(q.x-p.x,q.y-p.y)<p.r+q.r+3){
     hurt(h,Math.min(70,sp*2.4*(p.r/14)),q,(p.x-p.px)*.4,(p.y-p.py)*.4);h.rkc=15;
     for(const w of h.p){w.x+=(p.x-p.px)*.25;w.y+=(p.y-p.py)*.2}break}}
   if(sp>9)for(const z of Z)if(z.t!='Beast'&&!z.v&&!z.an&&Math.abs(p.x-z.x)<z.w/2&&-p.y<z.h+zb(z)&&-p.y>zb(z)-20)z.hp-=sp*2}}
 for(const d of DS){
  d.l--;const age=d.m-d.l;
  if(d.t=='tornado'){
   const str=Math.min(1,age/60,d.l/90);
   if(d.tx==null||--d.wt<=0||Math.abs(d.x-d.tx)<40){d.wt=rr(120,420);const ps=E.filter(o=>o.k=='h'&&o.al&&!o.in);d.tx=R()<.5&&ps.length?pk(ps).p[2].x+rr(-200,200):d.x+rr(-1800,1800);d.tx=Math.max(-LIM()+300,Math.min(LIM()-300,d.tx));d.sp=rr(1,4)}
   d.v+=(sg(d.tx-d.x)*d.sp-d.v)*.03;d.x+=d.v;
   for(const e of E){if(e.in)continue;
    for(const p of e.p){const dx=d.x-p.x;if(Math.abs(dx)<360&&p.y>-1700){
     p.x+=(dx*.025+sg(dx)*.5+Math.sin(fr*.2+p.y*.01)*2.2)*str;
     p.y-=(1.4+(p.r<8?.5:0)+Math.max(0,1-Math.abs(dx)/360)*1.6)*str}}
    if(e.k=='h'&&e.al&&Math.abs(e.p[2].x-d.x)<260){e.stun=Math.max(e.stun,20);if(Math.abs(e.p[2].x-d.x)<160)dmg(e,.12*str)}}
   for(const z of Z)if(z.t!='Beast'&&!z.v&&!z.an&&Math.abs(z.x-d.x)<z.w/2+120)z.hp-=1.2*str;
   if(fr%3==0)G.push({x:d.x+rr(-60,60),y:-hgt(d.x)-4,vx:rr(-3,3),vy:-rr(2,6),l:40,k:'f',r:rr(6,12),c:'#998'});
   if(fr%90==0)snd(70,1,'sawtooth',.08,.8)}
  else if(d.t=='quake'){
   const str=Math.min(1,age/30,d.l/60);
   shake=Math.max(shake,14*str);
   for(const e of E){if(e.in||Math.abs(e.p[0].x-d.x)>1800)continue;
    for(const p of e.p){if(p.y+p.r>-hgt(p.x)-8){p.y-=rr(0,3.4)*str;p.x+=rr(-2.4,2.4)*str}}
    if(e.k=='h'&&e.al){e.stun=Math.max(e.stun,14);if(fr%20==0)dmg(e,1.2)}}
   for(const z of Z)if(z.t!='Beast'&&!z.v&&!z.an&&Math.abs(z.x-d.x)<1800)z.hp-=1.5*str;
   if(fr%3==0){const dx=d.x+rr(-900,900);G.push({x:dx,y:-hgt(dx)-2,vx:rr(-1,1),vy:-rr(1,4),l:60,k:'f',r:rr(6,14),c:'#a98'})}
   if(fr%60==0&&!MP.w){CR.push({x:d.x+rr(-700,700),r:rr(50,90),d:rr(12,26)});if(CR.length>60)CR.shift()}
   if(fr%25==0)snd(40,.3,'sawtooth',.12,.5)}
  else if(d.t=='bolt'){
   if(d.n<7&&--d.cd<=0){strike(d);d.n++;d.cd=d.n==1?18:rr(10,26)}}
  else if(d.t=='volcano'){
   if(d.sb.some(b=>!SB.includes(b))){d.l=0;continue}
   let Hp=d.H;
   if(age<140)Hp=d.H*Math.pow(age/140,1.5);else if(age>=1000)Hp=d.H*Math.max(0,1-(age-1000)/140);
   d.Hp=Hp;volGeom(d,Hp);
   const cx=d.x,cy=d.peak-8;
   if(age<140){shake=Math.max(shake,8);if(fr%4==0)G.push({x:d.x+rr(-300,300),y:-hgt(d.x)-4,vx:rr(-1,1),vy:-rr(1,3),l:50,k:'f',r:rr(6,12),c:'#876'})}
   else if(age<1000){
    shake=Math.max(shake,6);
    if(age%2==0)for(let k=0;k<3;k++)L.push({x:cx+rr(-14,14),y:cy,vx:rr(-12,12),vy:-rr(14,32),t:'Lava',l:480});
    if(L.length>1000)L.splice(0,L.length-1000);
    if(age%22==0){const r=R()<.25?rr(24,32):rr(10,22);mkRock(cx+rr(-12,12),cy-r,rr(-15,15),-rr(22,38),r);snd(60,.3,'sawtooth',.1,.5)}
    for(let k=0;k<2;k++)G.push({x:cx+rr(-20,20),y:cy,vx:rr(-1.5,1.5),vy:-rr(2,6),l:rr(40,90),k:'f',r:rr(10,22),c:pk(['#444','#555','#777','#f60'])});
    if(age%240==0)flash=Math.max(flash,.35)}}
  if(d.l<=0)d.done=1}
 for(const d of DS)if(d.done&&d.t=='volcano')SB=SB.filter(b=>!d.sb.includes(b));
 DS=DS.filter(d=>!d.done)}
const _stDS=step;step=function(){_stDS();dsStep()};

/* ---------- spawning the disaster slot ---------- */
const _spX=spawn;
spawn=function(sl,i,x,y){
 if(sl==9){if(DRG||DEL)return;snd(600,.05,'sine',.04,1.5);dsAdd(i,x);return}
 return _spX.apply(this,arguments)};

/* ---------- drawing ---------- */
const _dBh=drawB;drawB=function(b){if(b.hid)return;_dBh(b)};
const _dTrD=drawTrees;
drawTrees=function(gy){
 _dTrD(gy);
 for(const d of DS){
  if(d.t=='tornado'){
   const a=Math.min(1,(d.m-d.l)/60,d.l/90),gh=-hgt(d.x);
   for(let i=0;i<22;i++){X.fillStyle='rgba(75,75,88,'+Math.max(0,.5*a-i*.015)+')';X.beginPath();X.ellipse(sx(d.x+Math.sin(fr*.12+i*.55)*i*4-d.v*i*4),sy(gh-i*65),(16+i*12)*cam.z,18*cam.z,0,0,7);X.fill()}
   X.fillStyle='#432';
   for(let i=0;i<16;i++){const ang=fr*.15+i*2.1,h=(i*83+fr*3)%1300,rad=30+h*.18;X.fillRect(sx(d.x+Math.cos(ang)*rad),sy(gh-h),4*cam.z,4*cam.z)}}
  else if(d.t=='volcano'&&d.peak!=null){
   const age=d.m-d.l,er=age>=140&&age<1000,z=cam.z,pkY=d.peak,x=d.x;
   X.fillStyle='#4d3b30';X.strokeStyle='#2a1e18';X.lineWidth=3*z;X.lineJoin='round';
   X.beginPath();X.moveTo(sx(x-345),sy(d.yb+30));X.lineTo(sx(x-30),sy(pkY));X.lineTo(sx(x+30),sy(pkY));X.lineTo(sx(x+345),sy(d.yb+30));X.closePath();X.fill();X.stroke();
   X.fillStyle='#3a2c24';X.beginPath();X.moveTo(sx(x+30),sy(pkY));X.lineTo(sx(x+345),sy(d.yb+30));X.lineTo(sx(x+120),sy(d.yb+30));X.closePath();X.fill();
   X.fillStyle=er?'#ff6a1a':'#222';X.fillRect(sx(x-30),sy(pkY)-3*z,60*z,6*z);
   if(er){X.strokeStyle='#ff5a14';X.lineWidth=5*z;X.lineCap='round';
    for(const s of[-1,1]){const l=(60+Math.sin(fr*.05+s)*40+((age*1.3)%120))*Math.min(1,(d.yb-pkY)/300);X.beginPath();X.moveTo(sx(x+s*26),sy(pkY));X.lineTo(sx(x+s*(26+l*.25)),sy(pkY+l));X.stroke()}
    X.fillStyle='rgba(255,120,30,.25)';X.beginPath();X.arc(sx(x),sy(pkY-10),(70+Math.sin(fr*.3)*8)*z,0,7);X.fill()}}}};
const _drDS=draw;
draw=function(){
 _drDS();
 const lb=[];
 for(const d of DS){
  if(d.t=='tornado'&&!lb.includes('🌪 TORNADO!'))lb.push('🌪 TORNADO!');
  else if(d.t=='quake'&&!lb.includes('🌍 EARTHQUAKE!'))lb.push('🌍 EARTHQUAKE!');
  else if(d.t=='volcano'&&d.m-d.l>=140&&!lb.includes('🌋 VOLCANO ERUPTING!'))lb.push('🌋 VOLCANO ERUPTING!')}
 if(!lb.length)return;
 X.save();X.setTransform(1,0,0,1,0,0);X.font='bold 16px system-ui';X.textAlign='center';X.lineWidth=4;X.strokeStyle='rgba(0,0,0,.55)';X.fillStyle='#fff';
 const ty0=$('top').getBoundingClientRect().bottom+20;lb.forEach((t,i)=>{X.strokeText(t,W/2,ty0+i*22);X.fillText(t,W/2,ty0+i*22)});X.restore()};
const _dOd=drawO;
drawO=function(e){
 if(e.k=='o'&&(e.t=='Chair'||e.t=='Rock'||e.t=='Barrel')){
  const a=e.p[0],x=sx(a.x),y=sy(a.y),z=cam.z;
  if(e.t=='Chair'){
   if(e.fd==null)e.fd=R()<.5?1:-1;
   const f=e.fd,bx=f>0?x-15*z:x+11*z;
   X.fillStyle='#6b4423';X.fillRect(x-14*z,y+5*z,4*z,17*z);X.fillRect(x+10*z,y+5*z,4*z,17*z);
   X.fillStyle='#8a5a2b';X.fillRect(bx,y-22*z,4*z,24*z);X.fillRect(bx-(f>0?0:0),y-20*z,4*z,3*z);
   X.fillRect(x-15*z,y,30*z,5*z);
   X.fillStyle='#c0392b';X.fillRect(x-13*z,y-3*z,26*z,4*z);
   X.strokeStyle='#3a220f';X.lineWidth=1.5*z;X.strokeRect(x-15*z,y,30*z,5*z);X.strokeRect(bx,y-22*z,4*z,24*z);return}
  if(e.t=='Barrel'){
   const r=a.r*z;X.fillStyle='#9a5a2a';X.fillRect(x-.88*r,y-r,1.76*r,2*r);
   X.fillStyle='#444';X.fillRect(x-.88*r,y-.6*r,1.76*r,.22*r);X.fillRect(x-.88*r,y+.38*r,1.76*r,.22*r);
   X.strokeStyle='#3a220f';X.lineWidth=2*z;X.strokeRect(x-.88*r,y-r,1.76*r,2*r);return}
  const r=a.r*z;X.fillStyle='#7d7a75';X.strokeStyle='#3b3935';X.lineWidth=2*z;X.beginPath();
  for(let i=0;i<9;i++){const an=i/9*6.2832,rd=r*(.84+.16*Math.sin(e.id*3.1+i*2.3));X.lineTo(x+Math.cos(an)*rd,y+Math.sin(an)*rd)}
  X.closePath();X.fill();X.stroke();X.fillStyle='rgba(255,255,255,.14)';X.beginPath();X.arc(x-r*.3,y-r*.3,r*.3,0,7);X.fill();return}
 _dOd(e)};
const _dpBB=drawP;
drawP=function(e){
 _dpBB(e);
 if(e.bb&&e.al&&!e.in){X.save();X.font=(14*cam.z)+'px system-ui';X.textAlign='center';X.fillText('🦴💥',sx(e.p[0].x),sy(e.p[0].y)-24*cam.z);X.restore()}};

/* ===== ADD-ON 3: outer space, the moon, rocket ship ===== */
var MDF={};function mdfx(x){const s=(x-MX)/20,k=Math.floor(s),u=s-k;return(MDF[k]||0)*(1-u)+(MDF[k+1]||0)*u}
const MX=0,MR=900,MY=-9800,MRI=3000,SP0=-3500,SP1=-5000;
const MC=[],mcd=x=>{let s=0;for(const c of MC){const d=Math.abs(x-c.x);if(d<c.r){const u=d/c.r;s+=c.d*(1-u*u)*(1-u*u)}}return s},moonTop=x=>MY-Math.sqrt(Math.max(0,MR*MR-(x-MX)*(x-MX)))+mcd(x)-mdfx(x);
const SPK=()=>Math.max(0,Math.min(1,(-cam.y-1800)/3000));
VS['Rocket Ship']={w:70,h:200,hp:800,sp:0};
let _mfr=-1;
function moonCol(){
 const fric=_mfr!==fr;_mfr=fr;
 for(const e of E){
  if(e.in||e.bur)continue;
  for(const p of e.p){
   const dx=p.x-MX,dy=p.y-MY;
   if(dx>MR+p.r+4||dx<-MR-p.r-4||dy>MR+p.r+4||dy<-MR-p.r-4)continue;
   const d=hy(dx,dy)||.01,Rm=mrt(p);
   if(d<Rm+p.r){
    const nx=dx/d,ny=dy/d;
    p.x=MX+nx*(Rm+p.r);p.y=MY+ny*(Rm+p.r);
    if(fric){const vx=p.x-p.px,vy=p.y-p.py,vn=vx*nx+vy*ny,tx=vx-vn*nx,ty=vy-vn*ny,k=hy(tx,ty)<.3?0:.55;p.px=p.x-tx*k;p.py=p.y-ty*k}}}}}
function spaceStep(){
 if(st.build)return;
 const g=st.g,mg=g*.165;
 for(const e of E){
  if(e.in||e.bur)continue;
  for(const p of e.p){
   if(p.y<SP0)p.y-=g*Math.min(1,(SP0-p.y)/(SP0-SP1));
   const dx=MX-p.x,dy=MY-p.y;
   if(Math.abs(dx)<MRI&&Math.abs(dy)<MRI){
    const d=hy(dx,dy);
    if(d<MRI&&d>MR*.5){const t=Math.max(0,(d-MR)/(MRI-MR)),a=mg*(.6+.4*(1-t));p.x+=dx/d*a;p.y+=dy/d*a}}}
  if(e.k=='h'&&e.al){
   const h=e.p[2];
   if(Math.abs(h.x-MX)<MR*.98){const ty=moonTop(h.x);if(h.y>ty-260&&h.y<ty+60)e.gl=ty}}}
 for(const z of Z)if(z.t=='Rocket Ship')rocketStep(z)}
const _stSP=step;step=function(){_stSP();spaceStep()};

/* rocket ship: states rs 0 idle, 1 countdown, 2 flying */
function rocketStep(z){
 if(z.rs==null){z.rs=0;z.ra=z.alt||hgt(z.x);z.rl=0;z.rw=0;z.rg=0;z.rsp=0;z.rc=0;z.hx=z.x;z.fl=0}
 z.d=1;
 if(z.drag||z.mfp){z.ra=z.alt;z.rs=0;z.rsp=0;z.fl=0;z.rl=(Math.abs(z.x-MX)<MR&&z.ra>-moonTop(z.x)-300)?1:0;return}
 const n=z.in.length;
 if(z.rs==2||z.rs==1)for(const e of z.in)e.it=Math.max(e.it,200);
 if(z.rs==0){
  z.fl=0;z.rsp=0;z.rg+=(0-z.rg)*.1;
  if(z.rl){z.ra=-moonTop(z.x)}
  else if(z.ra<-SP0-200)z.ra=Math.max(hgt(z.x),z.ra-6);
  if(n&&fr>=z.rw){z.rs=1;z.rc=150;snd(120,1.2,'sawtooth',.1,.4)}}
 else if(z.rs==1){
  z.rc--;z.fl=.4+R()*.4;shake=Math.max(shake,3+(150-z.rc)/25);
  if(fr%3==0)G.push({x:z.x+rr(-30,30),y:-z.ra+rr(-6,0),vx:rr(-3,3),vy:-rr(0,2),l:40,k:'f',r:rr(8,16),c:pk(['#aaa','#ccc','#f90'])});
  if(!n){z.rs=0;z.fl=0}
  else if(z.rc<=0){z.rs=2;z.rsp=1;if(!z.rl)z.hx=z.x;snd(60,2.5,'sawtooth',.2,.5)}}
 else{
  const toMoon=!z.rl,tx=toMoon?MX:z.hx,ta=toMoon?-moonTop(MX):hgt(z.hx);
  const base=z.rl?-moonTop(z.x):hgt(z.x),low=Math.abs(z.ra-base)<(z.rl?400:2000)&&Math.abs(z.x-tx)>300&&hy(z.x-tx,z.ra-ta)>2500;
  let dx=tx-z.x,da=ta-z.ra;const dist=hy(dx,da)||.01;
  let ux=dx/dist,uy=da/dist;
  if(low&&da>0){ux=0;uy=1}else if(low&&z.rl){ux=0;uy=1}
  let sp=Math.min(34,z.rsp+.7);sp=Math.min(sp,2.5+dist*.05);z.rsp=sp;
  z.x+=ux*sp;z.ra+=uy*sp;
  const want=dist<1200?0:Math.atan2(ux,uy);let df=want-z.rg;while(df>Math.PI)df-=6.2832;while(df<-Math.PI)df+=6.2832;z.rg+=df*.06;
  z.fl=sp>3?.7+R()*.3:.3;shake=Math.max(shake,sp>10?2:0);
  if(fr%2==0)G.push({x:z.x-Math.sin(z.rg)*100+rr(-8,8),y:-z.ra+Math.cos(z.rg)*100,vx:rr(-1,1),vy:rr(-1,1),l:30,k:'f',r:rr(6,12),c:pk(['#fa0','#fd4','#888'])});
  for(const e of z.in)e.it=Math.max(e.it,200);
  if(dist<8){
   z.x=tx;z.ra=ta;z.rs=0;z.rl=toMoon?1:0;z.rw=fr+500;z.fl=0;z.rsp=0;z.rg=0;
   for(const e of [...z.in]){exitZ(e);const xx=z.x+rr(-60,60);place(e,xx,(toMoon?moonTop(xx):-hgt(xx))-40*e.sc);say(e,toMoon?pk(['One small step!','The moon!','So light up here!']):pk(['Home sweet home!','Gravity again, ugh.']))}
   snd(90,.8,'sawtooth',.1,.3)}}
 z.alt=z.ra}
const _enR=enter;
enter=function(e,z){
 if(z.t=='Rocket Ship'&&(Math.abs(e.p[2].y+(z.ra!=null?z.ra:z.alt)+40)>260||z.rs==2||fr<(z.rw||0))){e.go=0;return}
 _enR(e,z)};
const _viR=visit;
visit=function(e){_viR(e);if(e.go&&e.go.t=='Rocket Ship'&&Math.abs(e.p[2].y+(e.go.ra!=null?e.go.ra:e.go.alt)+40)>260)e.go=0};
const _wrR=wreck;
wreck=function(z){
 if(z.t=='Rocket Ship'&&z.ra>300){const ps=[...z.in];z.in=[];for(const e of ps){e.in=0;e.go=0;place(e,z.x+rr(-30,30),-z.ra-36*e.sc);hurt(e,rr(10,40),e.p[1],rr(-3,3),-4)}}
 _wrR(z)};

/* space drawing */
function spaceBG(){
 const k=SPK(),mcx=sx(MX),mcy=sy(MY),mr=MR*cam.z;
 const mv=mcx+mr>0&&mcx-mr<W&&mcy+mr>0&&mcy-mr<H;
 if(k<=0&&!mv)return;
 X.save();X.setTransform(1,0,0,1,0,0);
 X.globalAlpha=k;X.fillStyle='#02030c';X.fillRect(0,0,W,H);
 X.fillStyle='#fff';
 for(let i=0;i<170;i++){
  const px=(((i*977.7-cam.x*.03*(1+i%3))%W)+W)%W,py=(((i*613.3-cam.y*.03*(1+i%3))%H)+H)%H;
  X.globalAlpha=k*(.45+.55*Math.sin(fr*.04+i*1.7)*Math.sin(fr*.04+i*1.7));
  X.fillRect(px,py,1+(i%5==0?1:0),1+(i%5==0?1:0))}
 X.globalAlpha=1;
 if(mv){
  const gr=X.createRadialGradient(mcx-mr*.3,mcy-mr*.3,mr*.1,mcx,mcy,mr);gr.addColorStop(0,'#f1f1ea');gr.addColorStop(1,'#a9a9a2');
  X.fillStyle='rgba(200,210,255,.12)';X.beginPath();X.arc(mcx,mcy,mr*1.06,0,7);X.fill();
  X.fillStyle=gr;X.beginPath();X.arc(mcx,mcy,mr,0,7);X.fill();
  X.fillStyle='rgba(60,60,55,.2)';
  for(const[a,b,c]of[[-.3,-.35,.18],[.35,-.1,.14],[0,.35,.2],[-.5,.15,.1],[.2,-.6,.09],[.6,.4,.12],[-.15,0,.07],[.5,-.45,.08],[-.6,-.3,.07]]){X.beginPath();X.arc(mcx+a*mr,mcy+b*mr,c*mr,0,7);X.fill()}}
 X.restore()}
const _drSP=draw;
draw=function(){
 _drSP();
 const k=SPK(),alt=Math.round(Math.max(0,-cam.y)),ty=$('top').getBoundingClientRect().bottom;
 if(k<.05)return;
 X.save();X.setTransform(1,0,0,1,0,0);X.font='bold 14px system-ui';X.textAlign='left';X.lineWidth=4;X.strokeStyle='rgba(0,0,0,.6)';X.fillStyle='#fff';
 const t1=(k>.9?'🌌 SPACE · no gravity · ':'🚀 ')+'altitude '+alt,dx=MX-cam.x,dy=MY-cam.y,d=Math.round(hy(dx,dy)),
  mvis=Math.abs(dx*cam.z)<W/2+MR*cam.z&&Math.abs(dy*cam.z)<H/2+MR*cam.z,
  arrow=Math.abs(dx)>Math.abs(dy)?(dx>0?'→':'←'):(dy>0?'↓':'↑');
 X.strokeText(t1,8,ty+18);X.fillText(t1,8,ty+18);
 if(!mvis){const t2='🌙 Moon '+arrow+' '+d;X.strokeText(t2,8,ty+38);X.fillText(t2,8,ty+38)}
 X.restore()};
bt('🌙 Moon',()=>{cam.x=MX;cam.y=moonTop(MX)-200;cam.z=1});
bt('🌍 Earth',()=>{cam.x=0;cam.y=-150;cam.z=1});

/* ===== ADD-ON: katana, lumberjack + wood, saw car, moon building/vehicles/disasters/craters, follow-or-drive/control menu ===== */
S[2][2].push('Katana');S[0][2].push('Lumberjack');S[7][2].push('Saw Car');S.push(['🏠','Buildings',['House','Tower','Hospital','Police','Sentry']]);
MEL.Katana={r:54,d:32,c:26};VS['Saw Car']={w:250,h:70,hp:700,sp:5.5};
const FT={},FALL=[],TO={t:'',u:0},PK={},KB={},KM={ArrowLeft:'L',a:'L',ArrowRight:'R',d:'R',ArrowUp:'U',w:'U',' ':'U',ArrowDown:'D',s:'D',f:'A',Enter:'A',e:'A'};let MD=[],PC=null;
const inp=k=>PK[k]||KB[k],toast=t=>{TO.t=t;TO.u=Date.now()+2800};
const clmp=x=>Math.max(MX-MR*.8,Math.min(MX+MR*.8,x)),moonSpot=(x,y)=>Math.abs(x-MX)<MR*.85&&y<-5000&&hy(x-MX,y-MY)<MR+900;
const _mkZq=mkZ;mkZ=function(n,x){_mkZq(n,x);if(n=='Saw Car')Z[Z.length-1].c='#b22'};
/* --- lumberjack + wood --- */
const trX=i=>{const h=Math.abs(Math.sin(i*12.9898)*43758.5453)%1;return h<.25?null:i*240+h*100},trAlive=i=>trX(i)!=null&&!(FT[i]>fr);
function nearTree(x,rg){if(!MP.tree)return null;let b=null,bd=rg;for(let i=Math.floor((x-rg)/240)-1;i<=Math.ceil((x+rg)/240)+1;i++){if(!trAlive(i))continue;const d=Math.abs(trX(i)-x);if(d<bd){bd=d;b=i}}return b}
function fellTree(i,e){const h=Math.abs(Math.sin(i*12.9898)*43758.5453)%1,x=trX(i);FT[i]=fr+2700;FALL.push({x,y:-hgt(x),t:fr,d:e.f||1,th:110+h*110});snd(160,.5,'sawtooth',.08,.4);for(let k=0;k<14;k++)G.push({x:x+rr(-10,10),y:-hgt(x)-rr(0,80),vx:rr(-2,2),vy:rr(-3,0),l:rr(30,60),k:'f',r:rr(3,6),c:pk(['#8a5a2a','#a67a3a','#5a3a1e'])});e.carry=(e.carry||0)+4;say(e,pk(['Timber!','Tree down!','🪵 Got wood!']))}
const isB=o=>o.k=='h'&&o.al&&!o.in&&!o.z&&(o.t=='Builder'||o.role=='b');
function ljAI(e){
 if(!e.al||e.z||e.in||e.foe||e.go||e.sos||e.stun>0||e.comp||e.pz>0||e.fgt||e===PC)return;
 const h=e.p[2];if(h.y<-3000||!MP.tree)return;e.carry=e.carry||0;
 let bb=null,bd=1e9;for(const o of E)if(isB(o)){const d=Math.abs(o.p[2].x-h.x);if(d<bd){bd=d;bb=o}}
 if(bb&&(e.carry>=4||(e.carry>0&&nearTree(h.x,2400)==null))){const dx=bb.p[2].x-h.x;
  if(Math.abs(dx)>44){e.dir=sg(dx);e.f=e.dir;e.run=1;e.aim=e.f>0?0:Math.PI;return}
  bb.wood=(bb.wood||0)+e.carry;say(e,'🪵 Wood delivery!');say(bb,'Thanks! 🪵'+bb.wood);snd(520,.15,'sine',.06,1.4);e.carry=0;return}
 if(e.carry>=12)return;
 const ti=nearTree(h.x,2400);if(ti==null)return;
 const dx=trX(ti)-h.x;e.aim=dx>0?0:Math.PI;
 if(Math.abs(dx)>36){e.dir=sg(dx);e.f=e.dir;e.run=1;e.ljc=0;return}
 e.f=sg(dx)||e.f;e.dir=0;e.ljc=(e.ljc||0)+1;
 if(e.ljc%28==1){e.sw=14;snd(230+rr(0,60),.06,'square',.05,.4);for(let k=0;k<3;k++)G.push({x:h.x+e.f*34,y:h.y-8,vx:e.f*rr(.5,2),vy:rr(-3,-.5),l:24,k:'f',r:3,c:'#c9954a'})}
 if(e.ljc>=150){e.ljc=0;fellTree(ti,e)}}
/* --- player control (people + vehicles) --- */
function pcAI(e){const h=e.p[2];e.dir=0;e.fgt=0;e.run=0;if(e.sw>0)e.sw--;if(!e.al||e.stun>0||e.comp)return;
 const d=(inp('R')?1:0)-(inp('L')?1:0);if(d){e.dir=d;e.f=d;e.run=1}e.aim=e.f>0?0:Math.PI;
 const ft=e.p[8];
 if(inp('U')&&(e.jc||0)<=fr&&Math.abs(ft.y-ft.py)<2){e.jc=fr+40;for(const q of e.p)q.py=q.y+11;snd(420,.1,'sine',.04,1.6)}
 if(inp('A')&&(e.ac||0)<=fr){const w=e.wep;
  if(w&&GUN[w.t]){e.ac=fr+GUN[w.t].c;shoot(e)}
  else{e.ac=fr+(w&&MEL[w.t]?MEL[w.t].c:24);e.sw=14;snd(200,.08,'square',.05,.5);const m=w&&MEL[w.t]?MEL[w.t]:{r:30};let t=null,bd=1e9;
   for(const o of E)if(o!==e&&o.k=='h'&&!o.in&&!o.rm){const dx=(o.p[1].x-h.x)*e.f,dy=Math.abs(o.p[1].y-h.y);if(dx>-12&&dx<m.r+40&&dy<90&&dx<bd&&zReach(e,o,.9)){bd=dx;t=o}}
   if(t){e.sf=t;hit(e)}
   else if(e.t=='Lumberjack'){const ti=nearTree(h.x+e.f*30,60);if(ti!=null)fellTree(ti,e)}}}}
function pcV(z){const V=VS[z.t];if(!V){pcStop();return}z.ph+=.1;if(z.cd>0)z.cd--;
 const dir=(inp('R')?1:0)-(inp('L')?1:0),ok=!V.sea||MP.w;if(dir){z.d=dir;if(ok)z.x+=dir*V.sp*1.5}
 if(z.ml){if(Math.abs(z.x-MX)>MR*.8)z.x=MX+sg(z.x-MX)*MR*.8}else if(Math.abs(z.x)>LIM())z.x=sg(z.x)*LIM();
 const base=z.ml?-moonTop(z.x):hgt(z.x);
 if(['Car','Truck','Tank','Saw Car','Tesla Roadster'].includes(z.t))z.alt=base;else if(z.t=='Boat')z.alt=MP.w?-WL:0;else z.ta=z.alt=Math.max(base,z.alt+((inp('U')?1:0)-(inp('D')?1:0))*4);
 if(z.t=='Tank'&&inp('A')&&z.cd<=0){const a=z.d>0?-.25:-(Math.PI-.25);B.push({x:z.x,y:-(z.alt||0)-60,vx:Math.cos(a)*14,vy:Math.sin(a)*14,l:60,d:0,o:z,fz:1,r:1});z.cd=45;snd(110,.2,'sawtooth',.1,.4)}}
function mlV(z){if(z.drag||z.mfp)return;const b=-moonTop(z.x);z.alt=['Car','Truck','Tank','Saw Car','Tesla Roadster'].includes(z.t)?b:b+(z.ta||0)*.4;if(Math.abs(z.x-MX)>MR*.8){z.x=MX+sg(z.x-MX)*MR*.8;z.d=-sg(z.x-MX)}}
const sty=document.createElement('style');sty.textContent='#pd{position:fixed;left:0;right:0;display:none;justify-content:space-between;padding:0 8px;z-index:4;pointer-events:none}#pd .pg{display:flex;gap:6px;pointer-events:auto}#pd button{font-size:20px;padding:12px 16px;min-width:54px}#fm button{font-size:14px;padding:8px 12px}';document.head.append(sty);
const PD=document.createElement('div');PD.id='pd';PD.innerHTML='<div class="pg"><button data-k="L">◀</button><button data-k="R">▶</button></div><div class="pg"><button data-k="D">⬇</button><button data-k="U">⬆</button><button data-k="A">⚔</button><button data-x="1">✖</button></div>';document.body.append(PD);
PD.addEventListener('pointerdown',e=>{const b=e.target.closest('button');if(!b)return;e.preventDefault();e.stopPropagation();if(b.dataset.x){pcStop();return}PK[b.dataset.k]=1;try{b.setPointerCapture(e.pointerId)}catch(_){}});
const pdUp=e=>{const b=e.target.closest&&e.target.closest('button');if(b&&b.dataset.k)PK[b.dataset.k]=0};PD.addEventListener('pointerup',pdUp);PD.addEventListener('pointercancel',pdUp);
addEventListener('keydown',e=>{if(!PC)return;const m=KM[e.key];if(m){KB[m]=1;e.stopImmediatePropagation();e.preventDefault()}},true);
addEventListener('keyup',e=>{const m=KM[e.key];if(m)KB[m]=0},true);
function pcStart(t){pcStop();PC=t;FOL=null;const v=!t.p,fl=v&&['Helicopter','Airplane','Submarine'].includes(t.t);
 PD.querySelector('[data-k=U]').style.display=(!v||fl)?'':'none';PD.querySelector('[data-k=D]').style.display=(fl||(!v&&t.fly))?'':'none';PD.querySelector('[data-k=A]').style.display=(!v||t.t=='Tank')?'':'none';
 PD.querySelector('[data-k=A]').textContent=!v&&!(t.wep&&MEL[t.wep.t])&&!(t.wep&&GUN[t.wep.t])?'👊':(!v&&t.wep&&GUN[t.wep.t]?'🔫':v?'💥':'⚔');
 PD.style.display='flex';snd(800,.15,'sine',.06,1.5)}
function pcStop(){if(PC&&PC.p){PC.dir=0;PC.run=0}PC=null;PD.style.display='none';for(const k in PK)PK[k]=0}
const fm=document.createElement('div');fm.style.cssText='position:fixed;z-index:7;display:none;flex-direction:column;gap:4px;background:var(--pn);padding:4px;border-radius:8px;border:1px solid var(--bd)';document.body.append(fm);
addEventListener('pointerdown',e=>{if(!fm.contains(e.target))fm.style.display='none'},true);
function fmenu(t,x,y){fm.innerHTML='';const v=!t.p,add=(l,f)=>{const b=document.createElement('button');b.textContent=l;b.onclick=()=>{fm.style.display='none';f()};fm.append(b)};
 add(FOL===t?'⏹ Stop following':'🎥 Follow',()=>{pcStop();FOL=FOL===t?null:t;snd(FOL?900:500,.12,'sine',.05,1.4)});
 if(v){if(t.t!='Rocket Ship'&&t.hp>0)add('🚗 Drive',()=>pcStart(t))}else if(t.al&&!t.in&&!t.rm)add('🎮 Control',()=>pcStart(t));
 fm.style.display='flex';fm.style.left=Math.max(4,Math.min(innerWidth-130,x-50))+'px';fm.style.top=Math.max(4,Math.min(innerHeight-120,y-70))+'px'}
/* --- saw car --- */
function sawStep(z){if(z.drag)return;const fx=z.x+z.d*125,y0=-(z.alt||0)-28;let any=0;
 for(const e of E){if(e.k!='h'||e.rm||e.in||e.imm)continue;let hit=0;for(const p of e.p)if(Math.abs(p.x-fx)<40&&Math.abs(p.y-y0)<46){hit=1;break}
  if(!hit)continue;any=1;
  if(fr%3==0||!e.sawd){e.sawd=1;if(e.al)hurt(e,70,e.p[1],z.d*5,-3);const ks=['0-1','1-3','3-4','1-5','5-6','1-2','2-7','7-8','2-9','9-10'].filter(k=>!e.cu[k]);for(let n=0;n<2&&ks.length;n++)cutk(e,ks.splice(R()*ks.length|0,1)[0]);blood(fx,y0,14,z.d*5,-3);for(const p of e.p){p.px=p.x-z.d*rr(2,7);p.py=p.y+rr(1,7)}if(R()<.5)organs(fx,y0,2,z.d*4,-4)}}
 if(any){snd(rr(260,420),.07,'sawtooth',.06,.5);shake=Math.max(shake,3)}}
/* --- moon: buildings, disasters, craters --- */
function bldSpawn(i,x,y){const t=S[10][2][i],mn=moonSpot(x,y);
 if(mn&&(t=='Hospital'||t=='Police')){toast('🌙 Hospitals & police stations only work on Earth');snd(140,.2,'square',.05,.6);return}
 if(!mn&&(t=='Hospital'||t=='Police')&&!bOK(t)){toast('Max 2 '+t+'s allowed');snd(140,.2,'square',.05,.6);return}
 snd(600,.05,'sine',.04,1.5);
 let[w,hh,hp,s]={House:[800,660+(rr(0,240)|0),1000,10],Tower:[620,1500+(rr(0,1100)|0),2000,10],Hospital:[240,130,1500,1],Police:[220,110,1500,1],Sentry:[26,40,100,1]}[t];
 if(mn){w=Math.round(w*.5);hh=Math.round(hh*.6)}
 const px=mn?clmp(x):x,gy=mn?moonTop(px):-hgt(px);
 Z.push({t,x:px,w,h:hh,hp,mh:hp,in:[],c:pk(t=='House'?['#e8c47a','#9ac','#d99','#aca']:t=='Tower'?['#789','#678','#89a','#667']:['#c33','#37c','#3a5','#c90']),d:pk([-1,1]),cd:0,a:0,cdw:0,pad:mn?-gy:hill(px),s,ml:mn?1:0});
 if(!mn&&Z.length>(MP.city?600:40))Z.shift();
 for(let k=0;k<16;k++)G.push({x:px+rr(-w/2,w/2),y:gy-rr(0,20),vx:rr(-1,1),vy:rr(-2,0),l:40,k:'f',r:8,c:'#aaa'})}
function mdAdd(i,x){const t=['tornado','quake','bolt','volcano'][i]||'bolt';MD.push({t,x:clmp(x),v:0,l:t=='bolt'?240:t=='quake'?520:t=='tornado'?1500:1300});snd(t=='quake'?45:70,1.5,'sawtooth',.1,.6)}
function mdStep(){for(const d of MD){d.l--;const top=moonTop(d.x);
 if(d.t=='tornado'){if(fr%90==0)d.v=rr(-1.2,1.2);d.x+=d.v;if(Math.abs(d.x-MX)>MR*.8)d.v=-d.v;
  for(const e of E){if(e.in)continue;for(const p of e.p)if(Math.abs(p.x-d.x)<230&&p.y>top-1100&&p.y<top+50){p.py=p.y+2.5;p.px=p.x-(d.x-p.x)*.02+Math.sin(fr*.2+p.y*.01)*2}}}
 else if(d.t=='quake'){shake=Math.max(shake,5);if(fr%25==0)for(const e of E)if(!e.in)for(const p of e.p)if(p.y>top-70&&Math.abs(p.x-d.x)<900)p.py=p.y+rr(2,6);if(fr%70==0){MC.push({x:d.x+rr(-500,500),r:rr(40,80),d:rr(10,22)});if(MC.length>60)MC.shift()}}
 else if(d.t=='bolt'){if(d.l%60==0){const lx=d.x+rr(-500,500),ly=moonTop(lx)-4,tp=ly-1300;let px=lx+rr(-40,40),py=tp;for(let i=1;i<=7;i++){const nx=i==7?lx:lx+rr(-55,55),ny=tp+(ly-tp)*i/7;BM.push({a:px,b:py,c:nx,d:ny,l:12});px=nx;py=ny}ex(lx,ly,110,100);flash=Math.max(flash,.8)}}
 else{if(fr%2==0)G.push({x:d.x+rr(-25,25),y:top-rr(0,10)-150,vx:rr(-3,3),vy:-rr(5,13),l:rr(50,90),k:'f',r:rr(5,11),c:pk(['#f60','#fa0','#d30','#555'])});shake=Math.max(shake,2);for(const e of E)if(e.k=='h'&&e.al&&!e.in&&!e.imm&&Math.abs(e.p[2].x-d.x)<170&&e.p[2].y>top-200)e.burn=240;if(d.l==1){MC.push({x:d.x,r:220,d:45})}}}
 MD=MD.filter(d=>d.l>0)}
function drawMC(){if(!MC.length)return;X.save();X.setTransform(1,0,0,1,0,0);
 for(const c of MC){const x0=c.x-c.r,x1=c.x+c.r;if(sx(x1)<0||sx(x0)>W)continue;const N=14,old=x=>MY-Math.sqrt(Math.max(0,MR*MR-(x-MX)*(x-MX)));
  X.beginPath();for(let i=0;i<=N;i++){const x=x0+(x1-x0)*i/N;X.lineTo(sx(x),sy(old(x)-1))}for(let i=N;i>=0;i--){const x=x0+(x1-x0)*i/N;X.lineTo(sx(x),sy(moonTop(x)))}X.closePath();X.fillStyle='#02030c';X.fill();
  X.beginPath();for(let i=0;i<=N;i++){const x=x0+(x1-x0)*i/N;X.lineTo(sx(x),sy(moonTop(x)))}X.strokeStyle='rgba(70,70,64,.7)';X.lineWidth=2;X.stroke()}
 X.restore()}
function ljClear(){pcStop();FALL.length=0;MD=[];MC.length=0;for(const k in FT)delete FT[k]}
/* --- hooks --- */
const _exMq=ex;ex=function(...a){_exMq(...a);const[x,y,Rd]=a;if(Rd>=50&&!NOTD&&Math.abs(x-MX)<MR*.95){const dd=hy(x-MX,y-MY);if(dd<MR+Rd*.7&&dd>MR-Rd){MC.push({x,r:Rd*.9,d:Math.min(Rd*.35,150)});if(MC.length>60)MC.shift()}}};
const _sbMq=spaceBG;spaceBG=function(){_sbMq();drawMC()};
const _aiMq=ai;ai=function(e){if(e===PC&&PC.p){pcAI(e);return}_aiMq(e);if(e.t=='Lumberjack')ljAI(e)};
const _svMq=stepV;stepV=function(z){if(z===PC){pcV(z);return}_svMq(z);if(z.ml)mlV(z);else if(z.t=='Saw Car'&&!z.drag&&!z.mfp)z.alt=hgt(z.x)};
const _stMq=step;step=function(){_stMq();for(const z of Z)if(z.t=='Saw Car')sawStep(z);mdStep()};
const _vsMq=visit;visit=function(e){_vsMq(e);if(e.go&&e.go.in&&!!e.go.ml!==(e.p[2].y<-5000))e.go=0};
const _enMq=enter;enter=function(e,z){if(z.ml!=null&&!!z.ml!==(e.p[2].y<-5000)&&z.t!='Rocket Ship'){e.go=0;return}_enMq(e,z)};
const _spMq=spawn;spawn=function(sl,i,x,y){
 if(DEL||DRG)return;const n=S[sl][2][i];
 if(sl==0&&n=='Lumberjack'){snd(600,.05,'sine',.04,1.5);if(st.build){x=Math.round(x/20)*20;y=Math.round(y/20)*20}y=Math.min(y,-14);const e=person('Lumberjack',x,y-40);e.wep={t:'Axe',cd:30};e.col='#b33';e.carry=0;return}
 if(sl==10){bldSpawn(i,x,y);return}
 if(sl==9&&moonSpot(x,y)){snd(600,.05,'sine',.04,1.5);mdAdd(i,x);return}
 if(sl==7&&moonSpot(x,y)){snd(600,.05,'sine',.04,1.5);const px=clmp(x);mkZ(n,px);const z=Z[Z.length-1];z.alt=-moonTop(px);for(const e of E)if(e.go===z)e.go=0;
  if(n=='Rocket Ship')Object.assign(z,{rs:0,ra:z.alt,rl:1,rw:0,rg:0,rsp:0,rc:0,hx:px,fl:0});else z.ml=1;return}
 return _spMq.apply(this,arguments)};
const _drMq=draw;draw=function(){
 if(PC){const ok=PC.p?(E.includes(PC)&&PC.al&&!PC.in):Z.includes(PC);if(!ok)pcStop();else{const h=PC.p?PC.p[2]:{x:PC.x,y:-(PC.alt||0)-PC.h/2};cam.x+=(h.x-cam.x)*.12;cam.y+=(h.y-40-cam.y)*.12}}
 _drMq();
 X.save();X.setTransform(1,0,0,1,0,0);const k=cam.z;
 for(let i=FALL.length-1;i>=0;i--){const f=FALL[i],a=fr-f.t;if(a>110){FALL.splice(i,1);continue}const u=Math.min(1,a/35);X.save();X.globalAlpha=a>80?1-(a-80)/30:1;X.translate(sx(f.x),sy(f.y));X.rotate(u*u*1.45*f.d);X.fillStyle='#5a3a1e';X.fillRect(-5*k,-f.th*.45*k,10*k,f.th*.45*k);X.fillStyle=MP.tc||'#3a7a3a';X.beginPath();X.arc(0,-f.th*.65*k,f.th*.35*k,0,7);X.fill();X.restore()}
 for(const d of MD){const top=moonTop(d.x);
  if(d.t=='tornado'){const a=Math.min(1,d.l/90);for(let i=0;i<22;i++){X.fillStyle='rgba(120,120,135,'+Math.max(0,.5*a-i*.015)+')';X.beginPath();X.ellipse(sx(d.x+Math.sin(fr*.12+i*.55)*i*4),sy(top-i*65),(16+i*12)*k,18*k,0,0,7);X.fill()}}
  else if(d.t=='volcano'){X.fillStyle='#4a4742';X.beginPath();X.moveTo(sx(d.x-200),sy(moonTop(d.x-200)+10));X.lineTo(sx(d.x-40),sy(top-150));X.lineTo(sx(d.x+40),sy(top-150));X.lineTo(sx(d.x+200),sy(moonTop(d.x+200)+10));X.fill();X.fillStyle='#f60';X.beginPath();X.ellipse(sx(d.x),sy(top-150),40*k,8*k,0,0,7);X.fill()}}
 X.font='bold 12px system-ui';X.textAlign='center';X.lineWidth=3;
 for(const e of E){if(e.k!='h'||e.in||e.rm)continue;const lj=e.t=='Lumberjack',w=(lj?e.carry:e.wood)||0;if(!lj&&!w)continue;const p=e.p[0],r=5*e.sc*k;
  if(lj){X.fillStyle='#b22';X.beginPath();X.arc(sx(p.x),sy(p.y)-r*.2,r*1.15,Math.PI,2*Math.PI);X.fill();X.fillRect(sx(p.x)-r*1.15,sy(p.y)-r*.3,r*2.3,r*.45)}
  if(w>0&&(lj||e.t=='Builder'||e.role=='b')){const t='🪵'+w;X.strokeStyle='rgba(0,0,0,.6)';X.fillStyle='#fff';X.strokeText(t,sx(p.x),sy(p.y)-r*3.2);X.fillText(t,sx(p.x),sy(p.y)-r*3.2)}}
 const bnr=(t,o)=>{X.font='bold 13px system-ui';const w=X.measureText(t).width+20,ty=$('top').getBoundingClientRect().bottom+o;X.fillStyle='rgba(0,0,0,.55)';X.fillRect(W/2-w/2,ty,w,24);X.fillStyle='#fff';X.fillText(t,W/2,ty+17)};
 if(PC)bnr('🎮 '+(PC.p?'Controlling '+(PC.t||'ragdoll'):'Driving '+PC.t)+' · ✖ to exit',36);
 if(TO.u>Date.now())bnr(TO.t,66);
 X.restore();
 if(PC)PD.style.bottom='calc(env(safe-area-inset-bottom,0px) + '+($('bot').getBoundingClientRect().height+8)+'px)'};

/* ===== ADD-ON: manual red/blue team buttons + start fight ===== */
let PM=0,PP=0;
function setTeam(e,t){const on=E.some(o=>o.fw&&o.al);e.team=t;e.mt=1;e.foe=0;e.ft=0;e.hold=on?0:1;e.fw=on?1:0;say(e,t==1?'🔴 Red team!':'🔵 Blue team!');snd(t==1?520:420,.12,'sine',.05,1.4);for(let i=0;i<8;i++)G.push({x:e.p[1].x+rr(-12,12),y:e.p[1].y+rr(-30,10),vx:rr(-1.5,1.5),vy:rr(-2,-.5),l:30,k:'f',r:4,c:t==1?'#e22':'#37f'})}
function tagAt(x,y){const r=Math.max(26,26/cam.z);for(const e of E)if(e.k=='h'&&e.al&&!e.in&&!e.rm&&e.team!=PM&&e.p.some(p=>hy(p.x-x,p.y-y)<r))setTeam(e,PM)}
function startFight(){const T=E.filter(e=>e.k=='h'&&e.al&&!e.in&&!e.rm&&e.mt&&e.team);
 if(!T.some(e=>e.team==1)||!T.some(e=>e.team==2)){toast('Put at least one ragdoll on each team first');snd(140,.2,'square',.05,.6);return}
 for(const e of T){e.hold=0;e.fw=1;e.pz=0;e.stun=0;e.foe=0;e.ft=0;say(e,e.team==1?'🔴 Red team, attack!':'🔵 Blue team, attack!')}snd(150,.6,'sawtooth',.1,.5)}
const bRed=bt('🔴 Red team: Off',()=>setPM(PM==1?0:1)),bBlue=bt('🔵 Blue team: Off',()=>setPM(PM==2?0:2));bt('⚔ Start fight',startFight);
function setPM(m){PM=m;PP=0;if(m){if(DEL)bDel.click();if(DRG)bDrag.click()}
 for(const[b,n,l]of[[bRed,1,'🔴 Red team: '],[bBlue,2,'🔵 Blue team: ']]){b.textContent=l+(PM==n?'On':'Off');b.classList.toggle('on',PM==n)}C.style.cursor=PM?'crosshair':''}
for(const b of[bDel,bDrag]){const o=b.onclick;b.onclick=function(){if(PM&&!(b===bDel?DEL:DRG))setPM(0);return o.apply(this,arguments)}}
addEventListener('pointerdown',e=>{if(!PM||e.target!==C||e.button!=0)return;e.stopImmediatePropagation();e.preventDefault();PP=1;tagAt(wx(e.clientX),wy(e.clientY))},true);
addEventListener('pointermove',e=>{if(!PM||!PP||e.target!==C)return;e.stopImmediatePropagation();tagAt(wx(e.clientX),wy(e.clientY))},true);
addEventListener('pointerup',()=>PP=0);addEventListener('pointercancel',()=>PP=0);
const _grTq=grab;grab=(x,y)=>PM?null:_grTq(x,y);
const _spTq=spawn;spawn=function(...a){if(PM)return;return _spTq.apply(this,a)};
const _aiTq=ai;ai=function(e){if(e.fw&&e.k=='h'&&e.al&&!e.in){if(!(e.foe&&e.foe.al&&e.foe.team&&e.foe.team!=e.team)){const f=find(e,o=>o.fw&&o.team&&o.team!=e.team,1e9);e.foe=f||0;e.ft=0;if(!f)e.fw=0}}_aiTq(e)};

/* ===== ADD-ON: ragdoll Digger + Titan, forced team fights, terrain pusher, player abilities, more props ===== */
var TX=0,TDA=new Float32Array(3001),TUF=new Float32Array(3001).fill(NaN),TUC=new Float32Array(3001);
function tunH(x,v){if(!TUF)return v;const i=Math.round((x-(TX||0)+30000)/20);if(i<0||i>3000)return v;const f=TUF[i];if(f!==f)return v;return v>f&&v<=TUC[i]+3?f:v}
function rawH(x){HR=1;try{return hgt(x)}finally{HR=0}}
function tun(x){if(!TUF)return null;const i=Math.round((x-(TX||0)+30000)/20);if(i<0||i>3000)return null;const f=TUF[i];if(f!==f)return null;const c=TUC[i];return rawH(x)>c+3?[f,c]:null}
function pgy(q){const t=tun(q.x);return t&&q.y>-t[1]?-t[0]:-hgt(q.x)}
function drawTun(){if(MP.w||!TUF)return;const a=Math.max(0,Math.floor((wx(-20)-TX+30000)/20)),b=Math.min(3000,Math.ceil((wx(W+20)-TX+30000)/20)),ok=k=>TUF[k]===TUF[k]&&rawH(TX+k*20-30000)>TUC[k]+3,x=k=>sx(TX+k*20-30000);
 let i=a;while(i<=b){if(!ok(i)){i++;continue}let j=i;while(j<b&&ok(j+1))j++;
  X.fillStyle='#1b130b';X.beginPath();X.moveTo(x(i-.5),sy(-TUC[i]));for(let k=i;k<=j;k++)X.lineTo(x(k),sy(-TUC[k]));X.lineTo(x(j+.5),sy(-TUC[j]));X.lineTo(x(j+.5),sy(-TUF[j]));for(let k=j;k>=i;k--)X.lineTo(x(k),sy(-TUF[k]));X.lineTo(x(i-.5),sy(-TUF[i]));X.closePath();X.fill();
  X.strokeStyle='rgba(0,0,0,.45)';X.lineWidth=Math.max(2,5*cam.z);X.stroke();i=j+1}}
function tdh(x){if(!TDA)return 0;x-=(TX||0);const f=(x+30000)/20,i=Math.floor(f);if(i<0||i>=3000)return 0;const u=f-i;return TDA[i]*(1-u)+TDA[i+1]*u}
const NPR={'Tire':[18,'🛞',1],'Beach Ball':[20,'🏐',1],'Soccer Ball':[13,'⚽',1],'Bowling Ball':[14,'🎳',0],'Balloon':[16,'🎈',1],'Pumpkin':[16,'🎃',0],'TV':[42,'📺',0],'Piano':[26,'🎹',0],'Cone':[13,'🚧',0],'Gift':[14,'🎁',0],'Ice Cube':[14,'🧊',0],'Cactus':[16,'🌵',0]};
S[3][2].push(...Object.keys(NPR));
const _dOp=drawO;drawO=function(e){if(e.k=='o'&&NPR[e.t]){const a=e.p[0];if(e.t=='TV'&&window.TVT){window.TVT.draw(e,a,X,sx(a.x),sy(a.y),cam.z);return}X.font=Math.max(8,a.r*2.3*cam.z)+'px system-ui';X.textAlign='center';X.textBaseline='middle';X.fillStyle='#000';X.fillText(NPR[e.t][1],sx(a.x),sy(a.y));X.textBaseline='alphabetic';return}_dOp(e)};
const _stB=step;step=function(){_stB();for(const e of E)if(e.t=='Balloon'&&e.p)for(const p of e.p){if(p.y<SP0)continue;p.y-=st.g*1.9+.02;if(p.y-p.py<-2.5)p.py=p.y+2.5}};
/* terrain pusher */
const TRL=['Off','⬆ Up','⬇ Down','⬅ Left','➡ Right','⛏ Carve sideways','🚇 Tunnel sideways'];let TRM=0,TRP=0,TRX=0,TRY=0,TRPX=null,TRLV=null;
const bTr=bt('⛰ Terrain: Off',()=>{TRM=(TRM+1)%7;TRW=0;if(TRM&&PM)setPM(0);bTr.textContent='⛰ Terrain: '+TRL[TRM];bTr.classList.toggle('on',!!TRM);C.style.cursor=TRM?'crosshair':''});
addEventListener('pointerdown',e=>{if(!TRM||e.target!==C||e.button!=0)return;e.stopImmediatePropagation();e.preventDefault();TRP=1;TRX=wx(e.clientX);TRY=wy(e.clientY);TRPX=TRX;TRLV=null},true);
addEventListener('pointermove',e=>{if(!TRM||!TRP||e.target!==C)return;e.stopImmediatePropagation();TRX=wx(e.clientX);TRY=wy(e.clientY)},true);
addEventListener('pointerup',()=>{TRP=0;TRPX=null;TRLV=null});addEventListener('pointercancel',()=>{TRP=0;TRPX=null;TRLV=null});
setInterval(()=>{if(!TRM||!TRP||TRY<-3000)return;
 if(MP.w){if(!TRW){TRW=1;toast('The Ocean map has no ground to reshape')}return}
 if(TRM==6){/* tunnel sideways: bore a cavity at the pointer's height and leave the ground above it intact */
  if(MP.w){if(!TRW){TRW=1;toast('Tunnels need solid ground, not the Ocean map')}return}
  const T=-TRY,H0=TUNH;if(TRLV==null)TRLV=T;TRLV+=Math.max(-4,Math.min(4,T-TRLV));
  const a=TRPX==null?TRX:TRPX,b=TRX,n=Math.max(1,Math.ceil(Math.abs(b-a)/10)),fl=TRLV-H0/2,ce=fl+H0;let cut=0;
  for(let k=0;k<=n;k++){const x=a+(b-a)*k/n,c=Math.round((x-TX+30000)/20);for(let i=Math.max(0,c-1);i<=Math.min(3000,c+1);i++){
   if(rawH(TX+i*20-30000)<=fl+1)continue;TUF[i]=fl;TUC[i]=ce;cut++}}
  for(const q of Z)if(!q.v&&!q.an&&q.t!='Beast'&&q.pad==null&&Math.abs(q.x-TRX)<q.w/2+60&&TRLV>zb(q)&&TRLV<zb(q)+q.h){q.hp-=7;if(R()<.4)crumble(q)}
  SB=SB.filter(q=>!(Math.abs(q.x-TRX)<q.w/2+40&&Math.abs(q.y+TRLV)<q.h/2+80));
  if(cut>0){for(let k=0;k<2;k++)G.push({x:TRX+rr(-24,24),y:-TRLV+rr(-30,30),vx:rr(-2,2),vy:rr(-2,1),l:rr(20,40),k:'f',r:rr(1.5,4),c:pk(['#5a3d22','#7a5a38','#4a2e18'])});if(fr%20==0)snd(rr(60,90),.2,'sawtooth',.06,.4)}
  TRPX=b;return}
 if(TRM==5){/* carve sideways: cut terrain down to the pointer's height, sweeping along the drag */
  const lv=-TRY,a=TRPX==null?TRX:TRPX,b=TRX,n=Math.max(1,Math.ceil(Math.abs(b-a)/10));let cut=0;
  for(let k=0;k<=n;k++){const x=a+(b-a)*k/n,c=Math.round((x-TX+30000)/20);for(let i=Math.max(0,c-4);i<=Math.min(3000,c+4);i++){const wxp=TX+i*20-30000,ex=hgt(wxp)-lv;if(ex>1){TDA[i]-=ex;cut+=ex}}}
  for(const z of Z)if(!z.v&&!z.an&&z.t!='Beast'&&z.pad==null&&Math.min(a,b)-z.w/2<=Math.max(a,b)&&Math.abs(z.x-TRX)<z.w/2+60&&-TRY>zb(z)&&-TRY<zb(z)+z.h){z.hp-=7;if(R()<.4)crumble(z)}
  SB=SB.filter(q=>!(Math.abs(q.x-TRX)<q.w/2+40&&Math.abs(q.y-TRY)<q.h/2+40));
  if(cut>0){dirt(TRX,3,3.5);if(fr%20==0)snd(rr(60,90),.2,'sawtooth',.06,.4)}TRPX=b;return}
 if(TRM<3){const c=Math.round((TRX-TX+30000)/20),d=TRM==1?1:-1;for(let i=Math.max(0,c-10);i<=Math.min(3000,c+10);i++){const u=1-Math.abs(i-c)/11;TDA[i]=Math.max(-3000,Math.min(3000,TDA[i]+d*3.2*u))}}
 else{const d=TRM==3?-6:6;TX+=d;for(const c of CR)c.x+=d;for(const z of Z)if(z.pad!=null&&!z.ml)z.x+=d}},16);
const _grTr=grab;grab=(x,y)=>TRM?null:_grTr(x,y);
/* spawning: ragdoll Titan/Digger, hole fix, props */
const _spRg=spawn;spawn=function(sl,i,x,y){if(TRM)return;const n=S[sl][2][i];
 if(!DEL&&sl==0&&(n=='Titan'||n=='Digger')){snd(70,.6,'sawtooth',.1,.5);const e=person(n,x,-hgt(x)-60);e.ov=n=='Titan'?{sk:'#2a2a30',sh:'#1a1a1f',pn:'#0d0d10'}:{sk:'#8a6a46',sh:'#6b4a2e',pn:'#4a2e18'};place(e,x,-hgt(x)-39*e.sc);if(n=='Titan')shake=Math.max(shake,10);else dirt(x,14,3);return}
 const nE=E.length,r=_spRg.apply(this,arguments);
 if(E.length>nE){const e=E[E.length-1];if(sl==3&&e.t==n&&NPR[n]){e.p[0].r=NPR[n][0];if(NPR[n][2])e.bn=1}if(sl==8&&e.an&&e.p)place(e,x,-hgt(x)-36*e.sc)}
 return r};
/* Digger: burrows under the ground toward victims, then pops up and uses the monster grab-and-rip */
function digAI(e){const h=e.p[2],t=find(e,o=>!MON(o)&&!o.bur&&!o.in,2800);
 if(!t||e.str>0||e.sw>6){if(e.bur){e.bur=0;e.stun=0}return}
 const dx=t.p[2].x-h.x;
 if(Math.abs(dx)>260){if(!e.bur){e.bur=1;dirt(h.x,16,4);snd(80,.3,'sawtooth',.07,.4)}const nx=h.x+sg(dx)*3.4;place(e,nx,-hgt(nx)+70*e.sc);e.f=sg(dx);if(fr%3==0)dirt(h.x,2,2.5);shake=Math.max(shake,.8)}
 else if(e.bur){e.bur=0;dirt(h.x,20,5);snd(70,.4,'sawtooth',.09,.4);place(e,h.x,-hgt(h.x)-36*e.sc);e.stun=0;shake=Math.max(shake,6)}}
const _aiTD=ai;ai=function(e){if(e.k=='h'&&e.al){if(e.t=='Titan'){e.ic=9e5;e.stun=0;e.comp=0}if(e.t=='Digger'&&!e.in&&e!==PC)digAI(e)}
 _aiTD(e);
 if(e.t=='Titan'&&e.al&&!e.in){if(e.dir)e.run=1;
  if(fr%30==e.id%30){shake=Math.max(shake,5);const g=e.p[8];for(const o of E)if(o!==e&&o.k=='h'&&o.al&&!MON(o)&&!o.in&&Math.abs(o.p[2].x-g.x)<260&&o.p[2].y>g.y-300)hurt(o,30,o.p[2],0,-3)}}};
/* red vs blue: tagged opposing ragdolls are forced to fight, even without pressing Start fight and even if calm */
const _aiFF=ai;ai=function(e){
 const on=e.mt&&e.team&&e.k=='h'&&e.al&&e!==PC,en=on?find2(e):null;
 if(on&&en){if(e.in)exitZ(e);if(!e.fw){e.hold=0;e.fw=1}e.pz=0;e.stun=0;e.go=0;e.lab=0;e.sos=0}
 const t0=on&&en&&(e.t=='Doctor'||e.t=='Mafia')?e.t:0;if(t0)e.t='Human';try{_aiFF(e)}finally{if(t0)e.t=t0}
 if(!on||!en||e.in||e.bur||e.str>0||e.grab||e.eat>0||e.comp)return;
 const h=e.p[2],dx=en.p[2].x-h.x,d=Math.abs(dx),S0=e.ffs;
 if(fr%45==e.id%45){if(S0&&S0.t===en&&((d>S0.d-8&&d>200)||(d<=400&&en.hp>=S0.hp-.5)))e.ffo=fr+150;e.ffs={d,hp:en.hp,t:en}}
 if(!(e.ffo>fr))return;
 const w=e.wep,gun=w&&GUN[w.t],m=w&&MEL[w.t];e.foe=en;e.f=sg(dx)||1;e.fgt=1;if(T3.on)e._ft=en;e.aim=Math.atan2(en.p[1].y-e.p[6].y,dx);
 if(gun){e.dir=d>380?e.f:d<160?-e.f:0;if(w.cd>0)w.cd--;if(w.cd<=0&&d<720&&zReach(e,en,1.1)){shoot(e);w.cd=gun.c}}
 else{const r=(m?m.r*.8:30)*RK(e)*Math.max(1,e.sc);if(d>r)e.dir=e.f;else{e.dir=0;e.cd=(e.cd||0)-1;if(e.cd<=0&&!e.sw&&zReach(e,en,.85)){e.sw=14;e.sf=en;e.cd=m?m.c:25;if(m)hit(e);else hurt(en,6*Math.max(1,e.sc),en.p[1],e.f*2,-1)}}}};
function find2(e){return find(e,o=>o.mt&&o.team&&o.team!=e.team,1e9)||(E.find(o=>o!==e&&o.mt&&o.team&&o.team!=e.team&&o.k=='h'&&o.al&&o.in)||null)}
/* Digger dig button: bore sideways through hills, walls and blocks in a straight line */
function digSide(e){const h=e.p[2],f=e.f||1,fl=Math.max(e.p[8].y,e.p[10].y)+e.p[8].r,mv=f*3.4;if(!(e.dgn>fr))e.dgF=fl;e.dgn=fr+3;const hf=-e.dgF;e.dir=0;
 for(const p of e.p){p.x+=mv;p.px+=mv}
 for(let x=h.x-40;x<=h.x+f*110;x+=20){const ex=hgt(x)-hf;if(ex>1){const i=Math.round((x-TX+30000)/20);if(i>=0&&i<=3000)TDA[i]-=Math.min(ex,14)}}
 for(const z of Z)if(!z.v&&!z.an&&z.t!='Beast'&&Math.abs(z.x-h.x)<z.w/2+70&&h.y>-zb(z)-z.h-40&&h.y<-zb(z)+80){z.hp-=7;if(R()<.4)crumble(z)}
 SB=SB.filter(b=>!(Math.abs(b.x-h.x)<b.w/2+50&&Math.abs(b.y-h.y)<b.h/2+90));
 if(fr%2==0)dirt(h.x+f*40,3,3.5);if(fr%20==0)snd(rr(60,90),.2,'sawtooth',.06,.4);shake=Math.max(shake,1.2)}
/* player-controlled ragdolls can use their special ability with the attack button */
const _pcA=pcAI;pcAI=function(e){
 if(e.str>0){const t=e.tg;if(!t||t.rm||!t.al)e.str=0;else{e.dir=0;e.str--;const c=t.p[1];t.stun=6;for(const q of t.p){q.x+=rr(-2.5,2.5);q.y+=rr(-2,2)}if(e.str%10==0){blood(c.x,c.y,5);say(t,pk(['Help!','Let go!','Aaah!','Stop!']))}if(e.str==0)rip(e,t);return}}
 if(e.grab&&e.t=='Skinwalker'){const v=e.grab;if(!E.includes(v)||v.rm||!e.al||v.in||!v.al)skRelease(e,v);else{skGrip(e,v);return}}
 if(e.t=='Digger'&&e.al){const h0=e.p[2];
  if(e.bur){const d=(inp('R')?1:0)-(inp('L')?1:0);
   if(inp('U')||inp('A')){e.bur=0;e.dc=fr+30;dirt(h0.x,26,6);snd(70,.4,'sawtooth',.09,.4);shake=Math.max(shake,8);place(e,h0.x,-hgt(h0.x)-36*e.sc);for(const q of e.p)q.py=q.y+16;for(const o of E)if(o!==e&&o.k=='h'&&o.al&&!o.in&&!MON(o)&&Math.abs(o.p[2].x-h0.x)<220){o.stun=Math.max(o.stun,60);hurt(o,15,o.p[2],0,-4);for(const q of o.p)q.py+=14}return}
   const nx=h0.x+d*4.2;place(e,nx,-hgt(nx)+70*e.sc);if(d)e.f=d;if(fr%3==0)dirt(nx,2,2.5);shake=Math.max(shake,.6);return}
  if(inp('A')&&!E.some(o=>o!==e&&o.k=='h'&&o.al&&!o.in&&!MON(o)&&Math.abs(o.p[2].x-h0.x)<60*e.sc+30&&Math.abs(o.p[2].y-h0.y)<90*e.sc)){digSide(e);return}
  if(inp('D')&&(e.dc||0)<=fr){e.bur=1;e.dc=fr+30;dirt(h0.x,18,4);snd(80,.3,'sawtooth',.07,.4);place(e,h0.x,-hgt(h0.x)+70*e.sc);return}}
 _pcA(e);
 if(!e.al||e.stun>0||e.comp||!inp('A')||(e.ab||0)>fr||e.wep)return;
 const h=e.p[2],T=e.t,rg=60*e.sc+30,nr=f=>{let b=null,bd=1e9;for(const o of E)if(o!==e&&o.k=='h'&&o.al&&!o.in&&!o.rm&&f(o)){const dx=Math.abs(o.p[2].x-h.x);if(dx<rg&&Math.abs(o.p[2].y-h.y)<90*e.sc&&dx<bd){bd=dx;b=o}}return b};
 if(['Monster','Titan','Digger',AM].includes(T)){const t=nr(o=>!o.imm&&(T!=AM||MON(o)));if(t){e.ab=fr+130;e.str=90;e.tg=t;say(e,'RAAAH!')}}
 else if(T=='Skinwalker'){const t=nr(o=>o.t!='Skinwalker');if(t){e.grab=t;e.gt=0;e.ab=fr+SKGT;say(e,pk(SWM))}}
 else if(T==FAT){e.ab=fr+50;shake=Math.max(shake,12);snd(50,.4,'sawtooth',.1,.4);for(const o of E)if(o!==e&&o.k=='h'&&Math.abs(o.p[2].x-h.x)<700){o.stun=Math.max(o.stun,50);hurt(o,8,o.p[2],0,-4);for(const q of o.p)q.py+=8}}
 else if(T==EB){e.ab=fr+40;const k=e.bp=((e.bp||0)+1)%3;if(k==0){for(let j=0;j<6;j++)fire(e,'Flamethrower',h.x+e.f*30,h.y-10,e.aim)}else if(k==1){shake=Math.max(shake,15);snd(50,.5,'sawtooth',.1,.4);for(const o of E)if(o!==e&&o.k=='h'&&o.al&&Math.abs(o.p[2].x-h.x)<900){o.stun=Math.max(o.stun,60);hurt(o,20,o.p[2],0,-4)}}else ray(e,h.x,h.y-20,e.aim)}
 else if(T=='Doctor'){const t=nr(o=>o.hp<o.mh);if(t){t.hp=t.mh;e.ab=fr+60;say(t,'💚 Thanks, doc!');snd(700,.2,'sine',.06,1.5)}}
 else if(e.an){const t=nr(()=>1);if(t){e.ab=fr+40;hurt(t,22,t.p[1],e.f*3,-2);snd(110,.1,'sawtooth',.06,.5)}}};

ui();

(function loop(){requestAnimationFrame(loop);padRefresh();const v=10/cam.z;if(K.ArrowLeft||K.a)cam.x-=v;if(K.ArrowRight||K.d)cam.x+=v;if(K.ArrowUp||K.w)cam.y-=v;if(K.ArrowDown||K.s)cam.y+=v;if(K['+']||K['='])zoomAt(W/2,H/2,1.02);if(K['-'])zoomAt(W/2,H/2,.98);
 if(!st.pause){acc+=(st.slow?.2:.65)*(st.fast||1);const _t0=performance.now();while(acc>=1){step();acc--;if(performance.now()-_t0>28){acc=0;break}}}draw()})();
/* ===== ADD-ON: reset map, save slots (whole world), radio talk topics ===== */
TALK.push(
['Rick, did you hear about the tunnel under the hill?','I did, Maya. Somebody dug it sideways and left the whole hill on top.','That is either engineering or a very ambitious mole.','Either way, nobody is allowed to park in it.'],
['Quick question. If you save the game, do the little people remember it?','Rick, they do not even remember where they parked.','So I could save, load, and nobody would know?','Except the radio. The radio always knows.']);
function resetMap(){
 TDA.fill(0);TUF.fill(NaN);TUC.fill(0);TX=0;CR.length=0;MC.length=0;for(const k of Object.keys(FT))delete FT[k];
 TRLV=null;TRPX=null;TRPK=null;for(const o of[MDF,PDF,TBP])for(const k of Object.keys(o))delete o[k];fixGround();
 RX.push({t:'Officials announce the map has been restored to its original shape. All craters and tunnels are gone, on Earth, the Moon and every planet.',u:fr+2400});
 toast('🔄 Map reset');snd(300,.25,'sine',.06,.5)}
{let armT=0;const bR=bt('🔄 Reset map',()=>{if(!armT){bR.textContent='⚠ Tap again';armT=setTimeout(()=>{armT=0;bR.textContent='🔄 Reset map'},2500);return}clearTimeout(armT);armT=0;bR.textContent='🔄 Reset map';resetMap()})}

/* ---- whole-world save / load ---- */
const SV_SLOTS=6,SV_ARR=[['E',()=>E],['G',()=>G],['B',()=>B],['L',()=>L],['BM',()=>BM],['Z',()=>Z],['SB',()=>SB],['NK',()=>NK],['RAD',()=>RAD],['PN',()=>PN],['CR',()=>CR],['DS',()=>DS],['MD',()=>MD],['FX',()=>FX],['TN',()=>TN],['TSU',()=>TSU],['RKS',()=>RKS],['FALL',()=>FALL],['MC',()=>MC]],
SV_OBJ=[['st',()=>st],['cam',()=>cam],['MF',()=>MF],['TS',()=>TS],['TM',()=>TM],['RD',()=>RD],['RDD',()=>RDD],['CHK',()=>CHK],['FT',()=>FT],['FLT',()=>FLT],['CALL',()=>CALL],['CM',()=>CM]],
SV_TA=[['TDA',()=>TDA],['TUF',()=>TUF],['TUC',()=>TUC]],
SV_PR=[['fr',()=>fr,v=>{fr=v}],['uid',()=>uid,v=>{uid=v}],['flash',()=>flash,v=>{flash=v}],['shake',()=>shake,v=>{shake=v}],['mapI',()=>mapI,v=>{mapI=v}],['wthr',()=>wthr,v=>{wthr=v}],['cityMap',()=>cityMap,v=>{cityMap=v}],['FLAT',()=>FLAT,v=>{FLAT=v}],['WXON',()=>WXON,v=>{WXON=v}],['DNON',()=>DNON,v=>{DNON=v}],['NOSHK',()=>NOSHK,v=>{NOSHK=v}],['NOTD',()=>NOTD,v=>{NOTD=v}],['NOCH',()=>NOCH,v=>{NOCH=v}],['RCOL',()=>RCOL,v=>{RCOL=v}],['rf',()=>rf,v=>{rf=v}],['TMon',()=>TMon,v=>{TMon=v}],['HEALT',()=>HEALT,v=>{HEALT=v}],['TX',()=>TX,v=>{TX=v}],['PC',()=>PC,v=>{PC=v}],['FOL',()=>FOL,v=>{FOL=v}],['dis',()=>dis,v=>{dis=v}]];
function svB64(ta){const u=new Uint8Array(ta.buffer,ta.byteOffset,ta.byteLength);let s='';for(let i=0;i<u.length;i+=8192)s+=String.fromCharCode.apply(null,u.subarray(i,i+8192));return btoa(s)}
function svUnB64(b,Ctor){const s=atob(b),u=new Uint8Array(s.length);for(let i=0;i<s.length;i++)u[i]=s.charCodeAt(i);return new Ctor(u.buffer)}
const SV_TYPED={Float32Array,Float64Array,Int32Array,Uint8Array,Uint16Array,Int16Array,Uint32Array,Int8Array};
const svSkip=v=>v instanceof Node||v instanceof Window||(typeof HTMLCanvasElement!='undefined'&&v instanceof HTMLCanvasElement)||v instanceof CanvasRenderingContext2D||(typeof AudioContext!='undefined'&&v instanceof AudioContext)||(typeof AudioNode!='undefined'&&v instanceof AudioNode)||(typeof AudioBuffer!='undefined'&&v instanceof AudioBuffer);
function svEnc(stats){
 const ids=new Map(),recs=[],q=[];let qi=0;
 const ref=o=>{let i=ids.get(o);if(i==null){i=recs.length;ids.set(o,i);recs.push(null);q.push(o)}return{'#':i}};
 const val=v=>{const t=typeof v;
  if(v===null||t=='boolean'||t=='string')return v;
  if(t=='number')return Number.isFinite(v)?v:{'$':Number.isNaN(v)?'n':v>0?'i':'-i'};
  if(t=='function'){if(stats)stats.fn++;return undefined}
  if(t!='object')return undefined;
  if(svSkip(v)){if(stats)stats.dom++;return null}
  return ref(v)};
 const roots={};
 for(const[n,g]of[...SV_ARR,...SV_OBJ,...SV_TA])roots[n]=val(g());
 for(const[n,g]of SV_PR){const v=g();roots[n]=val(v===undefined?null:v)}
 while(qi<q.length){const o=q[qi++],id=ids.get(o);let r;
  if(Array.isArray(o))r={a:o.map(x=>{const y=val(x);return y===undefined?null:y})};
  else if(ArrayBuffer.isView(o)&&SV_TYPED[o.constructor.name])r={ta:o.constructor.name,b:svB64(o)};
  else if(o instanceof Map)r={m:[...o].map(([k,v])=>{const a=val(k),b=val(v);return[a===undefined?null:a,b===undefined?null:b]})};
  else if(o instanceof Set)r={s:[...o].map(x=>{const y=val(x);return y===undefined?null:y})};
  else if(o instanceof Date)r={d:+o};
  else{const ob={};for(const k of Object.keys(o)){const y=val(o[k]);if(y!==undefined)ob[k]=y}r={o:ob}}
  recs[id]=r}
 return{v:1,roots,r:recs}}
function svDec(d){
 const recs=d.r,sh=new Array(recs.length),live=new Set();
 for(const[n,g]of[...SV_ARR,...SV_OBJ]){const rt=d.roots[n];if(rt&&rt['#']!=null){const t=g();if(Array.isArray(t))t.length=0;else for(const k of Object.keys(t))delete t[k];sh[rt['#']]=t;live.add(rt['#'])}}
 for(const[n,g]of SV_TA){const rt=d.roots[n];if(rt&&rt['#']!=null){const t=g(),r=recs[rt['#']];if(r&&r.ta){t.set(svUnB64(r.b,SV_TYPED[r.ta]));sh[rt['#']]=t;live.add(rt['#'])}}}
 for(let i=0;i<recs.length;i++){if(sh[i])continue;const r=recs[i];sh[i]=r.a?[]:r.ta?svUnB64(r.b,SV_TYPED[r.ta]):r.m?new Map():r.s?new Set():r.d!=null?new Date(r.d):{}}
 const dv=v=>v&&typeof v=='object'?(v['#']!=null?sh[v['#']]:v['$']!=null?(v['$']=='n'?NaN:v['$']=='i'?Infinity:-Infinity):v):v;
 for(let i=0;i<recs.length;i++){const r=recs[i],t=sh[i];
  if(r.a){for(const x of r.a)t.push(dv(x))}
  else if(r.m){for(const[k,v]of r.m)t.set(dv(k),dv(v))}
  else if(r.s){for(const x of r.s)t.add(dv(x))}
  else if(r.o){for(const k in r.o)t[k]=dv(r.o[k])}}
 const fails=[];
 for(const[n,g,sv]of SV_PR){if(!(n in d.roots))continue;try{sv(dv(d.roots[n]))}catch(e){fails.push(n)}}
 return fails}
function svCounts(){return{people:E.filter(e=>e.k=='h'&&e.al&&!e.rm).length,things:E.filter(e=>e.k!='h').length,zones:Z.length,map:MP.n}}
function svThumb(){try{const c=document.createElement('canvas');c.width=192;c.height=108;c.getContext('2d').drawImage(C,0,0,192,108);return c.toDataURL('image/jpeg',.6)}catch(_){return''}}
/* storage: IndexedDB, then localStorage, then memory */
const SVMEM={};let SVDB=null;
function svOpen(){if(SVDB)return SVDB;return SVDB=new Promise((res,rej)=>{try{if(!window.indexedDB)return rej('no idb');const r=indexedDB.open('ragdollSandboxSaves',1);r.onupgradeneeded=()=>r.result.createObjectStore('slots',{keyPath:'slot'});r.onsuccess=()=>res(r.result);r.onerror=()=>rej(r.error);r.onblocked=()=>rej('blocked')}catch(e){rej(e)}})}
const svTx=(mode,fn)=>svOpen().then(db=>new Promise((res,rej)=>{const t=db.transaction('slots',mode),st=t.objectStore('slots'),rq=fn(st);t.oncomplete=()=>res(rq&&rq.result);t.onerror=t.onabort=()=>rej(t.error)}));
async function svAll(){const o={};try{const a=await svTx('readonly',s=>s.getAll());for(const r of a||[])o[r.slot]=r}catch(_){try{for(let i=1;i<=SV_SLOTS;i++){const v=localStorage.getItem('rds_slot_'+i);if(v)o[i]=JSON.parse(v)}}catch(__){}}for(const k in SVMEM)if(!o[k])o[k]=SVMEM[k];return o}
async function svPut(rec){try{await svTx('readwrite',s=>s.put(rec));return'idb'}catch(_){}try{localStorage.setItem('rds_slot_'+rec.slot,JSON.stringify(rec));return'ls'}catch(_){}SVMEM[rec.slot]=rec;return'mem'}
async function svDel(n){try{await svTx('readwrite',s=>s.delete(n))}catch(_){}try{localStorage.removeItem('rds_slot_'+n)}catch(_){}delete SVMEM[n]}
async function svSave(n){const stt={fn:0,dom:0},d=svEnc(stt),rec={slot:n,t:Date.now(),thumb:svThumb(),info:svCounts(),data:JSON.stringify(d)},w=await svPut(rec);
 RX.push({t:'Reporters confirm the whole world has been saved to slot '+n+'. Nothing will be forgotten, not even the tunnels.',u:fr+1800});
 toast('💾 Saved to slot '+n+(w=='mem'?' (this session only)':''));return rec}
function svApply(rec){const keep={pause:st.pause,slow:st.slow,build:st.build},d=JSON.parse(rec.data),fails=svDec(d);
 st.pause=keep.pause;st.slow=keep.slow;st.build=keep.build;
 MP=MAPS[mapI]||MAPS[0];gd=null;gd2=null;gz=null;pan=null;gest=null;DZ=null;CURA=null;LB=null;
 try{IB=null;IV.style.display='none'}catch(_){}try{$('mn').style.display='none'}catch(_){}
 try{stopTTS()}catch(_){}RD.busy=0;RD.tok++;RD.cap='';RD.nx=0;RD.tts=0;
 TRP=0;TRPX=null;TRLV=null;
 for(const e of E){if(e.rm)e.rm=0}
 for(const f of TUPD)try{f()}catch(_){}
 try{bMap.textContent=bMapIc+' '+MP.n}catch(_){}try{bW.textContent=WI[wthr]||WI.clear}catch(_){}try{gs.value=st.g}catch(_){}
 RX.push({t:'Radio listeners report the world snapped back to how it was. Some say it felt like a rewind.',u:fr+1800});
 toast('📂 Loaded');return fails}
/* panel */
const SVP=document.createElement('div');SVP.style.cssText='position:fixed;inset:0;z-index:23;display:none;flex-direction:column;background:var(--pn);color:var(--fg);padding:calc(env(safe-area-inset-top,0px) + 8px) 8px calc(env(safe-area-inset-bottom,0px) + 8px);box-sizing:border-box;font:13px/1.45 system-ui;touch-action:auto;backdrop-filter:blur(10px);-webkit-backdrop-filter:blur(10px)';
const SVB=document.createElement('div');SVB.style.cssText='overflow-y:auto;flex:1;touch-action:pan-y;-webkit-overflow-scrolling:touch;display:grid;grid-template-columns:repeat(auto-fill,minmax(250px,1fr));gap:8px;align-content:start';
{const hd=document.createElement('div');hd.style.cssText='display:flex;gap:6px;align-items:center;margin-bottom:8px';const ti=document.createElement('b');ti.textContent='💾 Save slots';ti.style.flex='1';const cb=document.createElement('button');cb.textContent='✖ Close';cb.onclick=()=>SVP.style.display='none';hd.append(ti,cb);SVP.append(hd,SVB);document.body.append(SVP)}
function svArm(b,label,fn){let t=0;const orig=b.textContent;b.onclick=()=>{if(!t){b.textContent=label;t=setTimeout(()=>{t=0;b.textContent=orig},2500);return}clearTimeout(t);t=0;b.textContent=orig;fn()}}
async function svRender(){const all=await svAll();SVB.innerHTML='';
 for(let n=1;n<=SV_SLOTS;n++){const r=all[n],c=document.createElement('div');c.style.cssText='border:1px solid var(--bd);border-radius:8px;padding:8px;display:flex;flex-direction:column;gap:6px';
  const h=document.createElement('b');h.textContent='Slot '+n;c.append(h);
  const im=document.createElement(r&&r.thumb?'img':'div');if(r&&r.thumb){im.src=r.thumb;im.style.cssText='width:100%;aspect-ratio:16/9;object-fit:cover;border-radius:6px;background:#0003'}else{im.textContent=r?'(no preview)':'Empty';im.style.cssText='width:100%;aspect-ratio:16/9;border-radius:6px;background:#0002;display:flex;align-items:center;justify-content:center;opacity:.7'}c.append(im);
  const m=document.createElement('div');m.style.opacity='.85';m.textContent=r?(r.info.people+' ragdolls · '+r.info.things+' objects · '+r.info.zones+' buildings/vehicles · '+r.info.map+' · '+new Date(r.t).toLocaleString([], {dateStyle:'medium',timeStyle:'short'})):'No save yet';c.append(m);
  const row=document.createElement('div');row.style.cssText='display:flex;gap:6px;flex-wrap:wrap';
  const bs=document.createElement('button');bs.textContent='💾 Save';const doSave=async()=>{try{await svSave(n)}catch(e){toast('Save failed: '+(e&&e.message||e))}svRender()};
  if(r)svArm(bs,'⚠ Overwrite?',doSave);else bs.onclick=doSave;row.append(bs);
  if(r){const bl=document.createElement('button');bl.textContent='📂 Load';svArm(bl,'⚠ Replace world?',()=>{try{const f=svApply(r);SVP.style.display='none';if(f&&f.length)console.warn('restore failed for',f)}catch(e){toast('Load failed: '+(e&&e.message||e));console.error(e)}});row.append(bl);
   const bd=document.createElement('button');bd.textContent='🗑 Delete';svArm(bd,'⚠ Delete?',async()=>{await svDel(n);svRender()});row.append(bd)}
  c.append(row);SVB.append(c)}}
bt('💾 Saves',()=>{SVP.style.display='flex';svRender()});


/* ===== ADD-ON: tunnel props, detailed stackable props, meteors, solar system, necromancer ===== */
const fmt=n=>Math.round(n).toLocaleString();
/* props can be placed inside tunnels; blocks snap onto tunnel floors and onto each other */
const spFl=(x,y)=>{const t=!MP.w&&TUF?tun(x):null;if(t){const fl=-t[0],ce=-t[1];/* y increases down: ceiling is smaller y, floor is larger y */if(y>=ce-40&&y<=fl+40)return fl-14}return -hgt(x)-14};
function sbSnap(b){if(b.t=='Ramp')return;const x0=b.x-b.w/2,x1=b.x+b.w/2,bo=b.y+b.h/2,c=[],tu=!MP.w&&TUF?tun(b.x):null;
 if(tu&&-b.y>tu[0]&&-b.y<tu[1])c.push(-tu[0]);
 for(const s of SB)if(s!==b&&s.t!='Ramp'&&s.x+s.w/2>x0&&s.x-s.w/2<x1)c.push(s.y-s.h/2);
 let m=null;for(const t of c)if(t-bo<45&&t-bo>-b.h*.6&&(m==null||Math.abs(t-bo)<Math.abs(m-bo)))m=t;
 if(m!=null)b.y=m-b.h/2}
/* every prop stacks: boxy ones use box physics, round ones use circle colliders */
const CCP={Tire:.6,'Beach Ball':.3,'Soccer Ball':.5,'Bowling Ball':3,Balloon:.1};
Object.assign(BX,{TV:[21,16,1.2],Piano:[28,24,3],Gift:[14,14,.7],'Ice Cube':[14,14,1],Pumpkin:[17,15,.9],Cactus:[11,16,.8],Cone:[10,13,.5]});
NPR.TV[0]=16;NPR.Piano[0]=24;NPR.Pumpkin[0]=15;
/* detailed prop art (drawn in world units around the prop centre) */
const DP=(()=>{
 const fR=(c,x,y,w,h)=>{X.fillStyle=c;X.fillRect(x,y,w,h)},sT=(c,w)=>{X.strokeStyle=c;X.lineWidth=w},
 ci=(c,x,y,r)=>{X.fillStyle=c;X.beginPath();X.arc(x,y,r,0,7);X.fill()},
 ln2=(a,b,c,d)=>{X.beginPath();X.moveTo(a,b);X.lineTo(c,d);X.stroke()},
 gr=(r,c0,c1)=>{const g=X.createRadialGradient(-r*.35,-r*.35,r*.1,0,0,r*1.05);g.addColorStop(0,c0);g.addColorStop(1,c1);return g},
 disc=(r,c0,c1)=>{X.fillStyle=gr(r,c0,c1);X.beginPath();X.arc(0,0,r,0,7);X.fill()},
 clipC=r=>{X.beginPath();X.arc(0,0,r,0,7);X.clip()},
 rrc=(x,y,w,h,r,c)=>{X.fillStyle=c;X.beginPath();X.roundRect(x,y,w,h,r);X.fill()},
 shine=r=>{X.fillStyle='rgba(255,255,255,.35)';X.beginPath();X.ellipse(-r*.35,-r*.4,r*.25,r*.14,-.6,0,7);X.fill()},
 spin=(a,r)=>X.rotate(a.x/r),
 shade=r=>{X.fillStyle=gr(r,'rgba(255,255,255,.3)','rgba(0,0,0,.22)');X.beginPath();X.arc(0,0,r,0,7);X.fill()};
 return{
 Crate(a,r){fR('#b8844a',-r,-r,2*r,2*r);sT('#8a5c2b',1);for(const k of[-.4,.4])ln2(k*r,-r,k*r,r);for(const[x,y,w,h]of[[-r,-r,2*r,4],[-r,r-4,2*r,4],[-r,-r,4,2*r],[r-4,-r,4,2*r]])fR('#8a5c2b',x,y,w,h);sT('#9c6c36',3);ln2(-r+4,-r+4,r-4,r-4);ln2(r-4,-r+4,-r+4,r-4);sT('#4f3216',1.5);X.strokeRect(-r,-r,2*r,2*r);for(const x of[-1,1])for(const y of[-1,1])ci('#d9d2c2',x*(r-2.4),y*(r-2.4),1.1)},
 Barrel(a,r){const w=.86*r;X.fillStyle='#a2622e';X.beginPath();X.moveTo(-w,-r);X.quadraticCurveTo(-w*1.22,0,-w,r);X.lineTo(w,r);X.quadraticCurveTo(w*1.22,0,w,-r);X.closePath();X.fill();sT('#6d3f18',1);for(const k of[-.5,-.17,.17,.5])ln2(k*w*1.15,-r,k*w*1.15,r);for(const y of[-.6,.55]){fR('#59616b',-w*1.17,y*r-2.5,w*2.34,5);fR('#9aa4ae',-w*1.17,y*r-2.5,w*2.34,1.5)}X.fillStyle='#c98f52';X.beginPath();X.ellipse(0,-r,w,r*.16,0,0,7);X.fill();sT('#5a3a18',1);X.stroke()},
 Ball(a,r){X.save();spin(a,r);clipC(r);X.fillStyle=gr(r,'#ff7b6b','#b81414');X.fillRect(-r,-r,2*r,2*r);X.fillStyle='#fff';X.beginPath();X.ellipse(0,0,r*.28,r,0,0,7);X.fill();fR('#1d5bd6',-r,-r*.12,2*r,r*.24);X.restore();shade(r);sT('#611',1.2);X.beginPath();X.arc(0,0,r,0,7);X.stroke();shine(r)},
 Plank(L){fR('#b98a55',-L/2,-6,L,12);sT('rgba(110,70,30,.6)',.9);for(const y of[-2.5,1,4]){X.beginPath();X.moveTo(-L/2+4,y);X.lineTo(-L*.1,y+.6);X.moveTo(L*.05,y-.4);X.lineTo(L/2-4,y);X.stroke()}fR('#a37540',-L/2,-6,5,12);fR('#a37540',L/2-5,-6,5,12);ci('#4a4a4a',-L/2+10,0,1.7);ci('#4a4a4a',L/2-10,0,1.7);fR('rgba(255,255,255,.2)',-L/2,-6,L,2);sT('#6b4520',1.4);X.strokeRect(-L/2,-6,L,12)},
 Tire(a,r){X.save();spin(a,r);ci('#161616',0,0,r);sT('#333',2);for(let i=0;i<14;i++){X.save();X.rotate(i/14*6.2832);ln2(r-4,0,r,0);X.restore()}sT('#2a2a2a',2);X.beginPath();X.arc(0,0,r*.72,0,7);X.stroke();ci('#b6bcc2',0,0,r*.5);ci('#7c838a',0,0,r*.38);for(let i=0;i<5;i++)ci('#d8dde2',Math.cos(i*1.2566)*r*.24,Math.sin(i*1.2566)*r*.24,1.5);ci('#444',0,0,r*.1);X.restore()},
 'Beach Ball'(a,r){X.save();spin(a,r);clipC(r);const c=['#e8403a','#fff','#2e7be6','#fff','#f5c518','#fff'];for(let i=0;i<6;i++){X.fillStyle=c[i];X.beginPath();X.moveTo(0,0);X.arc(0,0,r*1.2,i*1.0472,(i+1)*1.0472);X.fill()}X.restore();shade(r);sT('rgba(0,0,0,.35)',1);X.beginPath();X.arc(0,0,r,0,7);X.stroke();shine(r)},
 'Soccer Ball'(a,r){X.save();spin(a,r);disc(r,'#fff','#c9ccd0');clipC(r);const pent=(x,y,s,rot)=>{X.fillStyle='#1a1a1a';X.beginPath();for(let i=0;i<5;i++){const t=rot+i*1.2566;X.lineTo(x+Math.cos(t)*s,y+Math.sin(t)*s)}X.closePath();X.fill()};pent(0,0,r*.34,-1.57);sT('#555',1);for(let i=0;i<5;i++){const t=-1.57+i*1.2566;ln2(Math.cos(t)*r*.34,Math.sin(t)*r*.34,Math.cos(t)*r*.7,Math.sin(t)*r*.7);pent(Math.cos(t)*r*.98,Math.sin(t)*r*.98,r*.3,t+3.14)}X.restore();sT('#555',1);X.beginPath();X.arc(0,0,r,0,7);X.stroke();shine(r)},
 'Bowling Ball'(a,r){X.save();spin(a,r*2);disc(r,'#5b6bd6','#0c1140');ci('#04061a',-r*.2,-r*.45,r*.14);ci('#04061a',r*.12,-r*.5,r*.14);ci('#04061a',-r*.03,-r*.2,r*.12);X.restore();shine(r)},
 Balloon(a,r){X.fillStyle=gr(r,'#ff8a8a','#c4152b');X.beginPath();X.ellipse(0,-r*.1,r*.78,r*.95,0,0,7);X.fill();X.fillStyle='#b01226';X.beginPath();X.moveTo(0,r*.82);X.lineTo(-3,r*1.02);X.lineTo(3,r*1.02);X.fill();sT('#ccc',.9);X.beginPath();X.moveTo(0,r*1.02);X.bezierCurveTo(-6,r*1.5,6,r*1.9,0,r*2.4);X.stroke();X.fillStyle='rgba(255,255,255,.45)';X.beginPath();X.ellipse(-r*.3,-r*.5,r*.14,r*.26,.4,0,7);X.fill()},
 Pumpkin(a,r){for(const[x,w,c]of[[-.5,.55,'#d9620f'],[.5,.55,'#d9620f'],[0,.6,'#f07d1a']]){X.fillStyle=c;X.beginPath();X.ellipse(x*r,0,w*r,r*.9,0,0,7);X.fill()}sT('rgba(110,40,0,.55)',1);for(const x of[-.25,.25]){X.beginPath();X.ellipse(x*r*2,0,r*.18,r*.85,0,0,7);X.stroke()}fR('#4b6b2a',-2,-r-3,4,6);sT('#4b8a2a',1.3);X.beginPath();X.moveTo(2,-r);X.quadraticCurveTo(r*.6,-r-6,r*.5,-r+1);X.stroke()},
 TV(){const hw=21,hh=16;sT('#999',1.4);ln2(-3,-hh,-11,-hh-10);ln2(3,-hh,11,-hh-10);rrc(-hw,-hh,2*hw,2*hh,3,'#4a4036');rrc(-hw+2,-hh+2,2*hw-4,2*hh-4,2,'#2a241d');const g=X.createLinearGradient(0,-12,0,12);g.addColorStop(0,['#9fd4ee','#a7e0b0','#e6c9f0'][(fr>>3)%3]);g.addColorStop(1,'#2d5a76');X.fillStyle=g;X.beginPath();X.roundRect(-17,-12,26,24,3);X.fill();sT('rgba(0,0,0,.18)',.7);for(let y=-10;y<12;y+=3)ln2(-17,y,9,y);X.fillStyle='rgba(255,255,255,.3)';X.beginPath();X.moveTo(-15,-10);X.lineTo(-4,-10);X.lineTo(-15,0);X.fill();ci('#cfcfcf',15,-6,2.4);ci('#cfcfcf',15,2,2.4);sT('#111',.8);for(let y=7;y<12;y+=2)ln2(12,y,18,y)},
 Piano(){fR('#2b1d17',-28,-24,56,40);fR('#3a281f',-28,-24,56,6);fR('#1c130f',-24,-16,48,12);sT('#4a362a',1);X.strokeRect(-24,-16,48,12);fR('#e8e4d4',-22,-14,18,8);fR('#f4f1e8',-24,2,48,9);sT('#aaa',.7);for(let x=-24;x<=24;x+=4)ln2(x,2,x,11);for(const x of[-21,-17,-9,-5,-1,7,11,19,23])fR('#111',x-1.2,2,2.4,5.5);fR('#2b1d17',-28,11,56,13);fR('#3a281f',-26,13,52,3);for(const x of[-12,-3,8])fR('#caa44a',x,20,4,3);fR('#1c130f',-28,18,4,6);fR('#1c130f',24,18,4,6);sT('#000',1.3);X.strokeRect(-28,-24,56,48)},
 Cone(){fR('#1d1d1d',-10,9,20,4);X.fillStyle='#ff6a13';X.beginPath();X.moveTo(0,-13);X.lineTo(7,9);X.lineTo(-7,9);X.closePath();X.fill();const wd=y=>(y+13)/22*7;X.fillStyle='#fff';for(const[y0,y1]of[[-6,-2],[2,6]]){X.beginPath();X.moveTo(-wd(y0),y0);X.lineTo(wd(y0),y0);X.lineTo(wd(y1),y1);X.lineTo(-wd(y1),y1);X.closePath();X.fill()}X.fillStyle='rgba(255,255,255,.25)';X.beginPath();X.moveTo(-1,-12);X.lineTo(1,-12);X.lineTo(-1,8);X.lineTo(-4,8);X.fill();sT('#7a2f05',1);X.beginPath();X.moveTo(0,-13);X.lineTo(7,9);X.lineTo(-7,9);X.closePath();X.stroke()},
 Gift(a,r,e){const c=[['#d33','#ffd34a'],['#2f7be0','#fff'],['#2e9b4a','#ff9ac4']][e.id%3];fR(c[0],-14,-14,28,28);fR('rgba(0,0,0,.15)',-14,8,28,6);fR(c[1],-3,-14,6,28);fR(c[1],-14,-3,28,6);sT(c[1],2);X.beginPath();X.ellipse(-5,-17,5,3.5,-.5,0,7);X.ellipse(5,-17,5,3.5,.5,0,7);X.stroke();ci(c[1],0,-15,2.2);sT('rgba(0,0,0,.4)',1);X.strokeRect(-14,-14,28,28)},
 'Ice Cube'(){X.globalAlpha=.88;const g=X.createLinearGradient(-14,-14,14,14);g.addColorStop(0,'#eafaff');g.addColorStop(1,'#8fcdee');X.fillStyle=g;X.beginPath();X.roundRect(-14,-14,28,28,4);X.fill();X.globalAlpha=1;sT('rgba(255,255,255,.8)',1.3);X.beginPath();X.moveTo(-10,-10);X.lineTo(-10,4);X.moveTo(-10,-10);X.lineTo(4,-10);X.stroke();sT('rgba(70,150,200,.4)',.8);ln2(-8,10,2,2);ln2(2,-6,10,4);ci('rgba(255,255,255,.7)',6,8,1.5);ci('rgba(255,255,255,.6)',-4,-2,1.1);sT('#6db5da',1.3);X.beginPath();X.roundRect(-14,-14,28,28,4);X.stroke()},
 Cactus(){rrc(-8,8,16,8,1.5,'#b5653a');fR('#cc7a4a',-9.5,6,19,3);for(const[x,y,w,h]of[[-5,-14,10,22],[-12,-5,8,4],[-12,-11,4,10],[4,-9,8,4],[8,-15,4,10]])rrc(x,y,w,h,2.5,'#3f9440');sT('#2b6b2c',.8);ln2(-1.5,-13,-1.5,7);ln2(1.5,-13,1.5,7);sT('#e8f5d8',.7);for(const[x,y]of[[-5,-8],[5,-6],[-8,-8],[9,-12],[-5,0],[5,2]])ln2(x,y,x+(x<0?-2:2),y-1.5);ci('#ff6fa5',0,-15,2.4);ci('#ffd34a',0,-15,.9)}}})();
function drawProp(e){const a=e.p[0],f=DP[e.t];if(!f)return;const x=sx(a.x),y=sy(a.y);if(x<-150||x>W+150||y<-150||y>H+150)return;X.save();
 if(e.t=='Plank'){const b=e.p[1];X.translate(sx((a.x+b.x)/2),sy((a.y+b.y)/2));X.scale(cam.z,cam.z);X.rotate(Math.atan2(b.y-a.y,b.x-a.x));f(hy(b.x-a.x,b.y-a.y)+12)}
 else{X.translate(x,y);X.scale(cam.z,cam.z);f(a,a.r,e)}X.restore()}
const _dPr=drawO;drawO=function(e){if(e.k=='o'&&DP[e.t]){drawProp(e);return}_dPr(e)};
const _dBd=drawB;drawB=function(b){_dBd(b);const x=sx(b.x),y=sy(b.y),w=b.w*cam.z,h=b.h*cam.z,z=cam.z;X.save();X.lineWidth=Math.max(1,z);
 if(b.t=='Block'){X.strokeStyle='rgba(0,0,0,.28)';X.strokeRect(x-w/2+5*z,y-h/2+5*z,w-10*z,h-10*z);X.fillStyle='rgba(255,255,255,.18)';X.fillRect(x-w/2+2*z,y-h/2+2*z,w-4*z,5*z);for(const[i,j]of[[-1,-1],[1,-1],[-1,1],[1,1]]){X.fillStyle='#55555e';X.beginPath();X.arc(x+i*(w/2-9*z),y+j*(h/2-9*z),2.2*z,0,7);X.fill()}}
 else if(b.t=='Beam'){X.strokeStyle='rgba(90,55,20,.5)';for(const k of[-.22,.18]){X.beginPath();X.moveTo(x-w/2+8*z,y+k*h);X.lineTo(x+w/2-8*z,y+k*h);X.stroke()}for(const i of[-1,1]){X.fillStyle='#4a4a4a';X.beginPath();X.arc(x+i*(w/2-6*z),y,2*z,0,7);X.fill()}}
 else{const s=b.d>0?1:-1;X.setLineDash([8*z,8*z]);X.strokeStyle='#e8c030';X.lineWidth=4*z;X.beginPath();X.moveTo(x-s*w/2,y+h/2-2*z);X.lineTo(x+s*w/2,y-h/2+2*z);X.stroke();X.setLineDash([])}
 X.restore()};
/* ===== meteors: 5% chance every 30 seconds ===== */
let MET=[],METON=1;SV_ARR.push(['MET',()=>MET]);
function meteorDrop(x){const y0=Math.max(-4200,Math.min(wy(0)-260,-700)),vy=rr(10,14),vx=rr(-5,5),gy=MP.w?WL:-hgt(x),T=(gy-y0)/vy;
 MET.push({x:x-vx*T,y:y0,vx,vy,r:rr(14,32)*(R()<.12?2.2:1),a:0,w:rr(-.12,.12),id:++uid});
 snd(80,1.4,'sawtooth',.08,.4);RX.push({t:'Warning! Astronomers have spotted a meteor falling toward the Earth!',u:fr+1800})}
function metStep(){
 if(METON&&fr%1170==0&&R()<PCH.met/100)meteorDrop(Math.max(-LIM()+500,Math.min(LIM()-500,cam.x+rr(-1500,1500))));
 for(const m of MET){m.x+=m.vx;m.y+=m.vy;m.a+=m.w;
  if(fr%2==0)G.push({x:m.x-m.vx*2+rr(-m.r,m.r)*.4,y:m.y-m.vy*2,vx:rr(-1,1),vy:rr(-2,0),l:30,k:'f',r:m.r*rr(.4,.8),c:pk(['#f80','#fc2','#f40','#555'])});
  const gy=MP.w?WL:-hgt(m.x);let hit=m.y+m.r*.8>gy;
  if(!hit)for(const z of Z)if(z.t!='Beast'&&Math.abs(m.x-z.x)<z.w/2+m.r&&m.y+m.r>-(zb(z)+z.h)&&m.y<-zb(z)){hit=1;break}
  if(!hit)for(const e of E){if(e.in||e.k!='h')continue;for(const p of e.p)if(hy(p.x-m.x,p.y-m.y)<m.r+p.r){hit=1;break}if(hit)break}
  if(hit){m.dead=1;const iy=Math.min(m.y,gy);ex(m.x,iy,m.r*6+90,m.r*5);flash=Math.max(flash,.5);shake=Math.max(shake,20);
   if(MP.w)for(let i=0;i<40;i++)L.push({x:m.x+rr(-30,30),y:gy,vx:rr(-4,4),vy:rr(-14,-5),t:'Water',l:200});
   else{const rk=ent('o','Rock',[mkp(m.x,gy-m.r*.5,m.r*.6)],[]);rk.hp=1e9}
   RX.push({t:'Impact! A meteor has struck the ground and left a crater.',u:fr+1800})}}
 MET=MET.filter(m=>!m.dead)}
function drawMeteors(){for(const m of MET){const x=sx(m.x),y=sy(m.y),r=m.r*cam.z;if(x<-400||x>W+400||y<-400||y>H+400)continue;
 const L_=r*9,d=hy(m.vx,m.vy),tx=x-m.vx/d*L_,ty=y-m.vy/d*L_,g=X.createLinearGradient(x,y,tx,ty);g.addColorStop(0,'rgba(255,170,40,.9)');g.addColorStop(1,'rgba(255,80,0,0)');
 X.strokeStyle=g;X.lineWidth=r*1.6;X.lineCap='round';X.beginPath();X.moveTo(x,y);X.lineTo(tx,ty);X.stroke();
 const g2=X.createRadialGradient(x,y,r*.5,x,y,r*2.2);g2.addColorStop(0,'rgba(255,200,80,.8)');g2.addColorStop(1,'rgba(255,80,0,0)');X.fillStyle=g2;X.beginPath();X.arc(x,y,r*2.2,0,7);X.fill();
 X.save();X.translate(x,y);X.rotate(m.a);X.fillStyle='#4a3b32';X.strokeStyle='#241a14';X.lineWidth=2*cam.z;X.beginPath();for(let i=0;i<10;i++){const an=i/10*6.2832,rd=r*(.8+.2*Math.sin(m.id*3.7+i*2.1));X.lineTo(Math.cos(an)*rd,Math.sin(an)*rd)}X.closePath();X.fill();X.stroke();X.fillStyle='#ff7a1a';X.beginPath();X.arc(r*.35,-r*.2,r*.22,0,7);X.arc(-r*.3,r*.3,r*.15,0,7);X.fill();X.restore()}}
S[9][2].push('Meteor');
const _spMt=spawn;spawn=function(sl,i,x,y){if(sl==9&&S[9][2][i]=='Meteor'){if(!TRM&&!PM&&!DEL&&!DRG){snd(600,.05,'sine',.04,1.5);meteorDrop(x)}return}return _spMt.apply(this,arguments)};
mkT(v=>'☄ Meteors: '+(v?'On':'Off'),()=>METON,()=>{METON^=1});
/* ===== solar system: sizes are true to scale against the Moon (900), gravity is true surface gravity (Earth = 1) ===== */
const PLN=[
 {n:'Sun',ic:'☀️',R:360380,x:-1e6,y:-6e4,gs:27.9,lm:2,fl:1.4,sun:1,c:['#fffbd0','#ffd23a','#ff7a00']},
 {n:'Mercury',ic:'⚪',R:1264,x:-110000,y:-6e4,gs:.38,lm:4,fl:3,cr:1,c:['#cfcac3','#9a948c','#5e5953']},
 {n:'Venus',ic:'🟡',R:3135,x:-55000,y:-6e4,gs:.91,lm:4,fl:3,bd:['#f0d28e','#c99650'],c:['#f7e3ad','#d9a95a','#8a5a22']},
 {n:'Mars',ic:'🔴',R:1756,x:60000,y:-6e4,gs:.38,lm:4,fl:3,cr:1,cap:1,c:['#f09a6a','#b5502c','#5e2412']},
 {n:'Jupiter',ic:'🟠',R:36214,x:190000,y:-6e4,gs:2.53,lm:4,fl:3,bd:['#ead3ae','#b9794a','#f5e6cc','#8f5a36'],spot:['#b8442b',.3,.32,.2,.11],c:['#f2dfbf','#c99a6a','#6e4326']},
 {n:'Saturn',ic:'🪐',R:30165,x:340000,y:-6e4,gs:1.07,lm:4,fl:3,bd:['#ecd9a8','#cfae72','#f6ebc8'],rg:{rot:-.2,fl:.28,b:[[1.25,1.5,'rgba(140,120,90,.55)'],[1.5,1.95,'rgba(228,208,160,.9)'],[1.95,2.03,'rgba(0,0,0,.3)'],[2.03,2.3,'rgba(205,185,145,.8)']]},c:['#f5e6b8','#d6b878','#8a6d34']},
 {n:'Uranus',ic:'🔵',R:13138,x:475000,y:-6e4,gs:.89,lm:4,fl:3,bd:['#c4eef2','#a6dfe6'],rg:{rot:1.4,fl:.2,b:[[1.6,1.72,'rgba(200,230,240,.55)']]},c:['#dcf7f9','#9ad8de','#4f9aa6']},
 {n:'Neptune',ic:'🔷',R:12755,x:575000,y:-6e4,gs:1.14,lm:4,fl:3,bd:['#6b8fff','#4a70e8'],spot:['#1c2f86',-.2,.1,.2,.1],c:['#86a8ff','#3f64d8','#16246e']}];
function plStep(){const bye=[];
 for(const e of E){if(e.in||e.bur)continue;let hot=0;
  for(const p of e.p)for(const b of PLN){const dx=b.x-p.x,dy=b.y-p.y,lim=b.R*b.lm;if(Math.abs(dx)>lim||Math.abs(dy)>lim)continue;const d=hy(dx,dy)||.01;if(d>lim)continue;
   const a=st.g*b.gs*Math.pow(b.R/Math.max(d,b.R),2)*(d<b.R*b.fl?1:(lim-d)/(lim-b.R*b.fl));p.x+=dx/d*a;p.y+=dy/d*a;
   if(d<b.R+p.r){const nx=-dx/d,ny=-dy/d;p.x=b.x+nx*(b.R+p.r);p.y=b.y+ny*(b.R+p.r);const vx=p.x-p.px,vy=p.y-p.py,vn=vx*nx+vy*ny,tx=vx-vn*nx,ty=vy-vn*ny,k=hy(tx,ty)<.3?0:.55;p.px=p.x-tx*k;p.py=p.y-ty*k}
   if(b.sun&&d<b.R+p.r+40)hot=1}
  if(hot){if(e.k=='h'){if(e.al){e.burn=240;dmg(e,2)}}else bye.push(e);if(fr%4==0)G.push({x:e.p[0].x,y:e.p[0].y,vx:rr(-2,2),vy:rr(-3,0),l:30,k:'f',r:rr(4,8),c:pk(['#fa0','#ff4','#f60'])})}
  if(e.k=='h'&&e.al){const h=e.p[2];for(const b of PLN){const dx=h.x-b.x;if(Math.abs(dx)<b.R*.98){const ty=b.y-Math.sqrt(b.R*b.R-dx*dx);if(h.y>ty-260&&h.y<ty+60)e.gl=ty}}}}
 for(const e of bye)rm(e)}
function ring(b,cx,cy,r,front){const g=b.rg;X.save();X.translate(cx,cy);X.rotate(g.rot);for(const[a0,a1,c]of g.b){X.fillStyle=c;X.beginPath();const s=front?0:Math.PI,e2=front?Math.PI:2*Math.PI;X.ellipse(0,0,a1*r,a1*r*g.fl,0,s,e2);X.ellipse(0,0,a0*r,a0*r*g.fl,0,e2,s,true);X.closePath();X.fill()}X.restore()}
function planet(b,cx,cy,r){const sun=b.sun;if(b.rg)ring(b,cx,cy,r,0);
 if(sun){const g=X.createRadialGradient(cx,cy,r*.95,cx,cy,r*1.3);g.addColorStop(0,'rgba(255,170,40,.6)');g.addColorStop(1,'rgba(255,110,0,0)');X.fillStyle=g;X.beginPath();X.arc(cx,cy,r*1.3,0,7);X.fill()}
 X.save();clipB(b,cx,cy,r);
 const g=X.createRadialGradient(cx+(sun?0:-.4*r),cy+(sun?0:-.2*r),r*.05,cx,cy,r*1.05);g.addColorStop(0,b.c[0]);g.addColorStop(.55,b.c[1]);g.addColorStop(1,b.c[2]);X.fillStyle=g;X.fillRect(cx-r,cy-r,2*r,2*r);
 if(b.bd){const n=14;X.globalAlpha=.5;for(let i=0;i<n;i++){X.fillStyle=b.bd[i%b.bd.length];X.fillRect(cx-r,cy+(i/n*2-1)*r+Math.sin(i*2.3)*r*.03,2*r,r*1.1/n*2)}X.globalAlpha=1}
 if(b.spot){const[c,u,v,w,h]=b.spot;X.fillStyle=c;X.beginPath();X.ellipse(cx+u*r,cy+v*r,w*r,h*r,0,0,7);X.fill()}
 if(b.cr)for(let i=0;i<11;i++){const u=Math.sin(i*12.9+b.R)*.8,v=Math.sin(i*7.7+b.R*.3)*.8,s=.05+.07*Math.abs(Math.sin(i*3.3));if(u*u+v*v>.75)continue;X.fillStyle='rgba(0,0,0,.18)';X.beginPath();X.arc(cx+u*r,cy+v*r,s*r,0,7);X.fill();X.strokeStyle='rgba(255,255,255,.18)';X.lineWidth=Math.max(1,s*r*.15);X.stroke()}
 if(b.cap){X.fillStyle='rgba(255,255,255,.85)';X.beginPath();X.ellipse(cx,cy-r*.97,r*.32,r*.1,0,0,7);X.ellipse(cx,cy+r*.97,r*.25,r*.08,0,0,7);X.fill()}
 if(sun)for(let i=0;i<14;i++){const u=Math.sin(i*5.1)*.85,v=Math.sin(i*9.7)*.85;if(u*u+v*v>.8)continue;X.fillStyle=i%3?'rgba(255,255,200,.35)':'rgba(120,40,0,.45)';X.beginPath();X.arc(cx+u*r,cy+v*r,r*(.03+.03*(i%4)),0,7);X.fill()}
 X.restore();if(b.rg)ring(b,cx,cy,r,1)}
function drawPlanets(){X.save();X.setTransform(1,0,0,1,0,0);X.textAlign='center';X.font='bold 13px system-ui';X.lineWidth=3;X.strokeStyle='rgba(0,0,0,.6)';
 for(const b of PLN){const cx=sx(b.x),cy=sy(b.y),r=b.R*cam.z,e=b.rg?r*2.4:r*(b.sun?1.3:1);if(cx+e<0||cx-e>W||cy+e<0||cy-e>H)continue;
  if(r<1.5){X.fillStyle=b.c[1];X.fillRect(cx-1.5,cy-1.5,3,3)}else{planet(b,cx,cy,r);drawTunB(b)}
  if(r<H*.45){const t=b.ic+' '+b.n+' · '+b.gs.toFixed(2)+' g',ty=cy+r*(b.sun?1.3:1)+16;X.fillStyle='#fff';X.strokeText(t,cx,ty);X.fillText(t,cx,ty)}}
 X.restore()}
const _sBGp=spaceBG;spaceBG=function(){_sBGp();drawPlanets()};
function plHUD(){let n=null,bd=1e18;for(const b of PLN){const d=hy(cam.x-b.x,cam.y-b.y);if(d<b.R*b.lm&&d<bd){bd=d;n=b}}if(!n)return;
 X.save();X.setTransform(1,0,0,1,0,0);X.font='bold 14px system-ui';X.textAlign='left';X.lineWidth=4;X.strokeStyle='rgba(0,0,0,.6)';X.fillStyle='#fff';const t='🪐 '+n.n+' · gravity '+n.gs.toFixed(2)+' g at the surface · radius '+fmt(n.R),ty=$('top').getBoundingClientRect().bottom+58;X.strokeText(t,8,ty);X.fillText(t,8,ty);X.restore()}
const plP=document.createElement('div');plP.style.cssText=stP.style.cssText+';max-height:58vh;overflow-y:auto;touch-action:pan-y';document.body.append(plP);
{const row=(t,bs)=>{const d=document.createElement('div');d.style.cssText='display:flex;align-items:center;gap:6px;justify-content:space-between';const s=document.createElement('span');s.textContent=t;d.append(s);for(const[l,f]of bs){const b=document.createElement('button');b.textContent=l;b.onclick=()=>{f();plP.style.display='none';bPl.classList.remove('on')};d.append(b)}plP.append(d)};
 row('🌍 Earth · 1.00 g · radius 3,300 (home)',[['Go',()=>{cam.x=0;cam.y=-150;cam.z=1}]]);
 row('🌙 Moon · 0.165 g · radius 900',[['Go',()=>{cam.x=MX;cam.y=moonTop(MX)-200;cam.z=1}]]);
 for(const b of PLN)row(b.ic+' '+b.n+' · '+b.gs.toFixed(2)+' g · radius '+fmt(b.R),[['🔭 View',()=>{cam.x=b.x;cam.y=b.y;cam.z=Math.max(.0015,Math.min(1,H*.4/b.R,W*.45/(b.rg?2.4*b.R:b.R)))}],['📍 Surface',()=>{cam.x=b.x;cam.y=b.y-b.R-180;cam.z=1}]])}
const bPl=bt('🪐 Planets',()=>{const o=plP.style.display=='none';plP.style.display=o?'flex':'none';bPl.classList.toggle('on',o);plP.style.top=($('top').getBoundingClientRect().bottom+4)+'px'});
const _drPl=draw;draw=function(){if(cam.y>-3500&&cam.z<.03)cam.z=.03;_drPl();drawMeteors();plHUD()};
/* ===== necromancer + skeletons ===== */
S[0][2].push('Necromancer');
function necSummon(e){const h=e.p[2];if(E.filter(o=>o.own===e.id&&o.al&&!o.rm).length>=12){say(e,'My army is large enough...');return}
 say(e,pk(['Rise, my servants!','Arise from the dead!','The dead shall serve me!']));snd(70,.9,'sawtooth',.1,.5);shake=Math.max(shake,4);
 for(let i=0;i<5;i++){const x=h.x+(i-2)*60+rr(-12,12),y=h.y-30,m=person(i<3?'Skeleton':'Human',x,y);m.own=e.id;
  if(i<3){m.wep={t:pk(['Sword','Knife','Axe','Sickle']),cd:30};say(m,pk(['Rattle...','Bones!','For the master!']))}else zomb(m);
  for(let k=0;k<14;k++)G.push({x:x+rr(-20,20),y:y+rr(-20,40),vx:rr(-1.5,1.5),vy:rr(-3,-.5),l:50,k:'f',r:rr(4,8),c:pk(['#6f6','#3c6','#9fa'])})}
 RX.push({t:'Reporters warn that a necromancer has raised a skeleton and a zombie.',u:fr+1800})}
function necAI(e){const h=e.p[2],s=e.sc;if(e.cd>0)e.cd--;
 if(e.ritual>0){e.dir=0;for(const i of[4,6]){const q=e.p[i];q.x+=(h.x+(i==4?-1:1)*16*s-q.x)*.25;q.y+=(h.y-58*s-q.y)*.25}
  if(fr%3==0)G.push({x:h.x+rr(-40,40)*s,y:h.y+30*s,vx:0,vy:-rr(1,3),l:50,k:'f',r:rr(3,6),c:pk(['#6f6','#3c6','#b6f'])});
  if(--e.ritual==0)necSummon(e);return}
 const t=find(e,o=>!foeOf(o)&&o.t!='Anti Monster',1500);if(!t){wander(e);return}
 const dx=t.p[2].x-h.x,dy=Math.abs(t.p[2].y-h.y);e.f=sg(dx)||e.f;e.dir=Math.abs(dx)>80?sg(dx):0;
 if(Math.abs(dx)<110&&dy<110&&zReach(e,t)&&e.cd<=0){e.sw=14;e.cd=75;hurt(t,18,t.p[1],e.f*3,-3);t.stun=Math.max(t.stun,25);e.hp=Math.min(e.mh,e.hp+12);for(let i=0;i<10;i++)G.push({x:t.p[1].x,y:t.p[1].y,vx:(h.x-t.p[1].x)/30+rr(-1,1),vy:(h.y-t.p[1].y)/30+rr(-1,1),l:30,k:'f',r:rr(3,5),c:'#6f6'});snd(90,.2,'sawtooth',.07,.6)}}
function skelAI(e){const h=e.p[2];if(e.cd>0)e.cd--;
 if(e.sw==7&&e.sf&&e.sf.al&&hy(e.sf.p[1].x-h.x,e.sf.p[1].y-h.y)<70&&zReach(e,e.sf,1.25)){hurt(e.sf,14,e.sf.p[1],e.f*4,-2);snd(140,.08,'square',.06,.5)}
 const t=find(e,o=>!foeOf(o)&&o.t!='Anti Monster',1800);
 if(!t){const m=e.own&&E.find(o=>o.id==e.own&&o.al);if(m&&Math.abs(m.p[2].x-h.x)>220){e.dir=sg(m.p[2].x-h.x);e.f=e.dir}else wander(e);e.aim=e.f>0?0:Math.PI;return}
 const dx=t.p[2].x-h.x;e.f=sg(dx)||e.f;e.dir=sg(dx);e.run=Math.abs(dx)>120?1:0;e.aim=e.f>0?0:Math.PI;
 if(Math.abs(dx)<44&&Math.abs(t.p[2].y-h.y)<90&&e.cd<=0&&!e.sw){e.dir=0;e.sw=14;e.sf=t;e.cd=45}}
const _aiNc=ai;ai=function(e){if(e.k=='h'&&(e.t=='Necromancer'||e.t=='Skeleton')&&e!==PC){e.dir=0;e.fgt=0;e.run=0;if(e.sw>0)e.sw--;if(!e.al||e.stun>0||e.comp)return;if(e.burn>0){e.burn--;dmg(e,.2)}if(e.t=='Skeleton')skelAI(e);else necAI(e);return}_aiNc(e)};
function necStep(){for(const e of E)if(e.t=='Necromancer'&&e.al&&!e.in&&!e.rm){if(e.sm==null)e.sm=60;if(!(e.ritual>0)&&--e.sm<=0){e.sm=2340;e.ritual=80;snd(60,1,'sawtooth',.1,.6)}}}
const _dpNc=drawP;drawP=function(e){
 if(e.t=='Necromancer'&&!e.ov){e.ov={sk:'#c9d4bd',sh:'#2b1845',pn:'#1a0f2b'};e.hair='#111'}
 if(e.t=='Skeleton'&&!e.ov){e.ov={sk:'#e9e5d3',sh:'#dcd8c5',pn:'#d2ceba'};e.hair='#e9e5d3'}
 _dpNc(e);if(e.in||(e.t!='Necromancer'&&e.t!='Skeleton'))return;
 const p=e.p,k=e.sc*e.s,s=k*cam.z,f=e.f||1,S_=q=>[sx(q.x),sy(q.y)],[hx,hy2]=S_(p[0]),[tx,ty]=S_(p[1]),[px,py]=S_(p[2]);
 if(e.t=='Necromancer'){
  if(e.ritual>0){const gy=sy(Math.max(p[8].y,p[10].y)+6*k),r=(46+6*Math.sin(fr*.25))*s;X.strokeStyle='rgba(130,255,150,.85)';X.lineWidth=2*cam.z;X.beginPath();X.ellipse(px,gy,r,r*.22,0,0,7);X.stroke();X.beginPath();X.ellipse(px,gy,r*.6,r*.13,0,0,7);X.stroke();X.fillStyle='rgba(120,255,150,.12)';X.fill()}
  const fx=sx((p[8].x+p[10].x)/2),fy=sy(Math.max(p[8].y,p[10].y)+4*k);
  X.fillStyle='#2b1845';X.beginPath();X.moveTo(tx-7*s,ty-2*s);X.lineTo(tx+7*s,ty-2*s);X.lineTo(fx+17*s,fy);X.lineTo(fx-17*s,fy);X.closePath();X.fill();X.strokeStyle='#6b3fa0';X.lineWidth=1.5*s;X.stroke();
  X.fillStyle='#2b1845';X.beginPath();X.arc(hx,hy2,9*s,0,7);X.fill();X.fillStyle='#0b0614';X.beginPath();X.arc(hx+f*2*s,hy2+s,6*s,0,7);X.fill();
  if(e.al)for(const d of[-1,1]){const ex_=hx+f*3.5*s+d*2.4*s;X.fillStyle='rgba(120,255,140,.45)';X.beginPath();X.arc(ex_,hy2+s,3*s,0,7);X.fill();X.fillStyle='#8dff9a';X.beginPath();X.arc(ex_,hy2+s,1.3*s,0,7);X.fill()}
  const[rx,ry]=S_(p[6]);X.strokeStyle='#4a3322';X.lineWidth=2.2*s;X.beginPath();X.moveTo(rx,ry+34*s);X.lineTo(rx,ry-38*s);X.stroke();
  X.fillStyle='rgba(120,255,140,.35)';X.beginPath();X.arc(rx,ry-42*s,9*s,0,7);X.fill();X.fillStyle='#e8e4d0';X.beginPath();X.arc(rx,ry-42*s,4.6*s,0,7);X.fill();X.fillStyle='#111';for(const d of[-1,1]){X.beginPath();X.arc(rx+d*1.8*s,ry-43*s,s,0,7);X.fill()}}
 else{X.strokeStyle='#6d6a5e';X.lineWidth=1.3*s;for(const q of[.2,.45,.7]){const mx2=tx+(px-tx)*q,my2=ty+(py-ty)*q;X.beginPath();X.moveTo(mx2-4.5*s,my2);X.lineTo(mx2+4.5*s,my2);X.stroke()}X.beginPath();X.moveTo(tx,ty);X.lineTo(px,py);X.stroke();
  X.fillStyle='#16140f';for(const d of[-1,1]){X.beginPath();X.arc(hx+f*2*s+d*2.4*s,hy2-s*.5,1.6*s,0,7);X.fill()}X.fillRect(hx+f*2*s-.6*s,hy2+2*s,1.2*s,2.4*s)}};
const _stNx=step;step=function(){_stNx();if(!st.build){necStep();metStep();plStep()}};
LOGS.push(['🪐 Space, meteors, props & necromancer',[
'Hide UI now sits at the bottom of the bottom bar. When the UI is hidden, Show UI appears at the bottom right (H still toggles it).',
'Props have detailed art and all stack: crates, barrels, TVs, pianos, gifts, ice cubes, pumpkins, cacti and cones act as boxes, balls and tires rest on them, and blocks, beams and ramps snap onto each other. You can place props, guns and blocks inside a tunnel by tapping or dropping them in the tunnel.',
'Meteors: every 30 seconds there is a 5% chance one falls to Earth, leaving a crater and a rock. Settings has a Meteors on/off toggle, and the Disasters slot has a Meteor you can drop on demand.',
'Planets button: jump to Earth, the Moon, the Sun and all 7 other planets. Sizes are true to scale against the Moon (radius 900) and surface gravity is real (Mercury 0.38 g, Venus 0.91, Mars 0.38, Jupiter 2.53, Saturn 1.07, Uranus 0.89, Neptune 1.14, Sun 27.9). Distances are compressed so you can reach them. The Sun burns anything that touches it, and you can now zoom out much further in space.',
'Necromancer (People slot): a slow dark mage that drains nearby people and, every 60 seconds, raises 1 skeleton and 1 zombie (only one of each alive at a time). Skeletons carry blades and hunt people.']]);
/* ===== ADD-ON: planet terrain, freeze, rope, portal juice, fly, UFOs, aliens, waypoints, Player Ragdoll, rocket trips ===== */
var TUNH=150,NOCD=0,FZM=0,RPM=0,RA=null;
const PDF={},WPT=[],RP=[],UF=[],US=[],BD=[{n:'Earth',ic:'🌍',x:0,R:1e9,top:x=>-hgt(x)},{n:'Moon',ic:'🌙',x:MX,y:MY,R:MR,moon:1,top:x=>moonTop(x)}];
SV_OBJ.push(['PDF',()=>PDF],['MDF',()=>MDF]);SV_ARR.push(['WPT',()=>WPT]);
/* ---- planets stacked upward above the Moon, with terrain ---- */
{const ord=['Mercury','Venus','Mars','Jupiter','Saturn','Uranus','Neptune','Sun'];let top=MY-MR-4000,pr=0;
 for(const n of ord){const b=PLN.find(o=>o.n==n);b.lm=1.6;b.fl=1.15;const gap=pr?Math.max(5000,.65*(b.R+pr)):0,y=top-gap-b.R;b.x=MX;b.y=y;top=y-b.R;pr=b.R;if(!b.sun)BD.push(b)}}
const DFo=b=>PDF[b.n]||(PDF[b.n]={});
function bdf(b,a){const A=Math.min(60,b.R*.03),m1=Math.max(3,Math.round(b.R/330)),m2=Math.max(5,Math.round(b.R/121)),m3=Math.max(2,Math.round(b.R/1010)),s=a*b.R/20,k=Math.floor(s),u=s-k,d=DFo(b);
 return A*(.55*Math.sin(a*m1+b.R)+.25*Math.sin(a*m2+2)+.9*Math.sin(a*m3))+(d[k]||0)*(1-u)+(d[k+1]||0)*u}
const pTop=(b,x)=>{if(b.moon)return moonTop(x);const dx=Math.max(-b.R*.98,Math.min(b.R*.98,x-b.x)),a=Math.atan2(-Math.sqrt(b.R*b.R-dx*dx),dx);return b.y+bsf(b,a)*Math.sin(a)};
for(const b of BD)if(b.n!='Earth'&&b.n!='Moon')b.top=x=>pTop(b,x);
plStep=function(){const bye=[];
 for(const e of E){if(e.in||e.bur)continue;let hot=0;
  for(const p of e.p)for(const b of PLN){const dx=b.x-p.x,dy=b.y-p.y,lim=b.R*b.lm;if(Math.abs(dx)>lim||Math.abs(dy)>lim)continue;const d=hy(dx,dy)||.01;if(d>lim)continue;
   const Re=b.R+bdf(b,Math.atan2(-dy,-dx)),a=st.g*b.gs*Math.pow(b.R/Math.max(d,b.R),2)*(d<b.R*b.fl?1:(lim-d)/(lim-b.R*b.fl));p.x+=dx/d*a;p.y+=dy/d*a;
   if(d<Re+p.r){const nx=-dx/d,ny=-dy/d;p.x=b.x+nx*(Re+p.r);p.y=b.y+ny*(Re+p.r);const vx=p.x-p.px,vy=p.y-p.py,vn=vx*nx+vy*ny,tx=vx-vn*nx,ty=vy-vn*ny,k=hy(tx,ty)<.3?0:.55;p.px=p.x-tx*k;p.py=p.y-ty*k}
   if(b.sun&&d<Re+p.r+40)hot=1}
  if(hot){if(e.k=='h'){if(e.al){e.burn=240;dmg(e,2)}}else bye.push(e);if(fr%4==0)G.push({x:e.p[0].x,y:e.p[0].y,vx:rr(-2,2),vy:rr(-3,0),l:30,k:'f',r:rr(4,8),c:pk(['#fa0','#ff4','#f60'])})}
  if(e.k=='h'&&e.al){const h=e.p[2];for(const b of PLN){const dx=h.x-b.x;if(Math.abs(dx)<b.R*.98){const ty=pTop(b,h.x);if(h.y>ty-260&&h.y<ty+60)e.gl=ty}}}}
 for(const e of bye)rm(e)};
function wedge(b,cx,cy,r){const dc=hy(cam.x-b.x,cam.y-b.y);if(dc-b.R>2500||r<60)return 0;
 const a0=Math.atan2(cam.y-b.y,cam.x-b.x),sp=Math.min(Math.PI,Math.max(W,H)/cam.z/b.R*1.3+.03),n=Math.min(300,Math.max(24,Math.ceil(sp*2*r/14)));
 X.beginPath();for(let i=0;i<=n;i++){const a=a0-sp+2*sp*i/n,q=(b.R+bdf(b,a))*cam.z;X[i?'lineTo':'moveTo'](cx+Math.cos(a)*q,cy+Math.sin(a)*q)}
 X.strokeStyle=b.c[0];X.lineWidth=3;X.stroke();X.lineTo(cx,cy);X.closePath();X.fillStyle=b.c[1];X.fill();return 1}
function moonWedge(){if(hy(cam.x-MX,cam.y-MY)-MR>2500||MR*cam.z<60)return;const sp=Math.min(MR*.98,Math.max(W,H)/cam.z*.8),x0=Math.max(MX-MR*.98,cam.x-sp),x1=Math.min(MX+MR*.98,cam.x+sp);if(x1<=x0)return;
 X.save();X.setTransform(1,0,0,1,0,0);X.beginPath();X.moveTo(sx(x0),sy(MY));for(let x=x0;x<x1;x+=12/cam.z)X.lineTo(sx(x),sy(moonTop(x)));X.lineTo(sx(x1),sy(moonTop(x1)));X.lineTo(sx(x1),sy(MY));X.closePath();{const mcx=sx(MX),mcy=sy(MY),mr=MR*cam.z,gr=X.createRadialGradient(mcx-mr*.3,mcy-mr*.3,mr*.1,mcx,mcy,mr);gr.addColorStop(0,'#f1f1ea');gr.addColorStop(1,'#a9a9a2');X.fillStyle=gr}X.fill();X.restore();drawTunB(BD[1])}
const _sBG2=spaceBG;spaceBG=function(){_sBG2();moonWedge()};
/* terrain tool on the Moon and planets */
setInterval(()=>{if(!TRP)TRPK=null;if(!TRM||!TRP||TRY>-3000)return;
 if(TRM==3||TRM==4){if(!TRW){TRW=1;toast('Push left/right only works on Earth')}return}
 for(const b of TBALL){const dx=TRX-b.x,dy=TRY-b.y,d=hy(dx,dy);if(d>b.R+700||d<b.R*.3)continue;if(TRM==6){boreB(b,dx,dy,d);return}
  if(b.moon){if(Math.abs(dx)>MR)continue;const k=Math.round(dx/20);if(TRM<3){const dd=TRM==1?1:-1;for(let i=k-10;i<=k+10;i++){const u=1-Math.abs(i-k)/11;MDF[i]=Math.max(-3000,Math.min(3000,(MDF[i]||0)+dd*3.2*u))}}
   else{for(let i=k-4;i<=k+4;i++){const t=moonTop(i*20+MX),ex=TRY-t;if(ex>1)MDF[i]=(MDF[i]||0)-ex}}return}
  const a=Math.atan2(dy,dx),k=Math.round(a*b.R/20),D=DFo(b);
  if(TRM<3){const dd=TRM==1?1:-1;for(let i=k-10;i<=k+10;i++){const u=1-Math.abs(i-k)/11;D[i]=Math.max(-3000,Math.min(3000,(D[i]||0)+dd*3.2*u))}}
  else for(let i=k-4;i<=k+4;i++){const ex=b.R+bdf(b,i*20/b.R)-d;if(ex>1)D[i]=(D[i]||0)-ex}
  return}},16);
/* ---- spawn fix: ragdolls appear centred on the touched spot ---- */
const _spOW=spawn;spawn=function(sl,i,x,y){const nE=E.length,r=_spOW.apply(this,arguments),n=S[sl]&&S[sl][2][i];
 if(st.build){x=Math.round(x/20)*20;y=Math.round(y/20)*20}
 if((sl==0||sl==8)&&E.length>nE)for(let j=nE;j<E.length;j++){const e=E[j];if(e.k!='h'||!e.p||e.in)continue;const c=e.p[1],dx=x-c.x,dy=y-c.y;
  for(const q of e.p){q.x+=dx;q.px+=dx;q.y+=dy;q.py+=dy}
  if(y>-3500&&!MP.w){let lift=0;for(const q of e.p){const g=pgy(q);lift=Math.max(lift,q.y+q.r-g)}if(lift>0)for(const q of e.p){q.y-=lift;q.py-=lift}}
  if(n=='Player Ragdoll'){e.pl=1;e.hp=e.mh=50000;e.ov={sk:'#f0c6a0',sh:'#fc2',pn:'#a60'};say(e,'⭐ I can do anything!');pcStart(e)}}
 return r};
S[0][2].push('Player Ragdoll');S[4][2].push('Fly');S[5][2].push('Portal Juice');
/* ---- fly syringe ---- */
const _giF=giveItem;giveItem=function(h,n){if(n=='Fly'){if(!h.al||h.fly)return 0;h.fly=1;h.fvx=0;h.fvy=0;say(h,pk(['🕊 I can fly!','Wheee, I\'m flying!','Look, no gravity!']));snd(900,.3,'sine',.06,2);RX.push({t:'Reporters say a ragdoll has been seen flying after an injection.',u:fr+1800});return 1}return _giF(h,n)};
/* ---- main step add-ons ---- */
const _stX=step;step=function(){
 if(NOCD){for(const e of E){if(e.cd>0)e.cd=0;if(e.acd>0)e.acd=0;if(e.cdn>0)e.cdn=0;if(e.wep&&e.wep.cd>0)e.wep.cd=0;if(e.k=='h'){e.ac=0;e.jc=0;e.scc=0;e.mhl=0;e.dc=0;if(e.gc>20)e.gc=20;if(e.bc>25)e.bc=25;if(e.sm>30)e.sm=30}}for(const z of Z){if(z.cd>0)z.cd=0;if(z.t=='Whale'&&z.wt<2200)z.wt=2200}}
 _stX();
 for(const e of E){if(!e.fly||!e.al||e.in||e.rm||e.k!='h')continue;const h=e.p[2];let vx,vy;
  if(PC===e){vx=((inp('R')?1:0)-(inp('L')?1:0))*5;vy=((inp('D')?1:0)-(inp('U')?1:0))*5}
  else{if(fr%90==(e.id%90)){e.fvx=rr(-2.5,2.5);e.fh=rr(40,650);e.fo=rr(-400,400)}const ty=h.y>-3500?-hgt(h.x)-(e.fh||140):h.y+(e.fo||0);e.fvy=Math.max(-2.5,Math.min(2.5,(ty-h.y)*.03));vx=e.fvx||0;vy=e.fvy||0}
  for(const p of e.p){p.px=p.x-vx;p.py=p.y-(vy-st.g*(p.y<SP0?1-Math.min(1,(SP0-p.y)/(SP0-SP1)):1))}if(vx)e.f=sg(vx)}
 for(const e of E)if(e.fz){e.p.forEach((q,i)=>{if(e.fz[i]){q.x=q.px=e.fz[i][0];q.y=q.py=e.fz[i][1]}})}
 for(const z of Z)if(z.fz){z.x=z.fx;z.alt=z.fa}
 ropeStep();portalStep();ufoStep();alienStep()};
function hxy(h){if(h.fix)return h;if(h.p)return{x:h.p.x+(h.ox||0),y:h.p.y+(h.oy||0)};if(h.m)return{x:h.m.x+(h.ox||0),y:h.m.y+(h.oy||0)};return{x:h.z.x+(h.ox||0),y:-(h.z.alt||0)-h.z.h/2+(h.oy||0)}}
function hok(h){return h.fix||(h.p?!h.e.rm&&E.includes(h.e):h.m?(window.MECH||[]).includes(h.m):Z.includes(h.z))}
function hmv(h,dx,dy){if(h.fix)return;if(h.p){h.p.x+=dx;h.p.y+=dy;if(h.p2){h.p2.x+=dx*(h.w2||0);h.p2.y+=dy*(h.w2||0)}}else if(h.m){if(!h.m.fz){h.m.x+=dx;h.m.y+=dy;h.m.vy*=.6}}else{h.z.x+=dx;h.z.alt-=dy}}
function hfx(h){return h.fix||(h.m&&h.m.fz)}
function ropeStep(){for(let i=RP.length-1;i>=0;i--){const r=RP[i];if(!hok(r.a)||!hok(r.b)){RP.splice(i,1);continue}
 for(let k=0;k<2;k++){const a=hxy(r.a),b=hxy(r.b),dx=b.x-a.x,dy=b.y-a.y,d=hy(dx,dy);if(d<=r.len)break;const ex=(d-r.len)/d,wa=hfx(r.a)?0:1,wb=hfx(r.b)?0:1,tw=wa+wb;if(!tw)break;hmv(r.a,dx*ex*wa/tw,dy*ex*wa/tw);hmv(r.b,-dx*ex*wb/tw,-dy*ex*wb/tw)}}}
/* Rope/freeze pick: hit anywhere on a ragdoll limb, prop, machine or vehicle — not only joint centers */
function pickT(x,y){
  let best=null,bd=1e9;
  for(const e of E){if(e.rm||e.in)continue;const sc=e.sc||1;
    /* joints / particles */
    for(const p of e.p){const d=hy(p.x-x,p.y-y),rad=(p.r||5)*2.8*sc+18/cam.z;if(d<rad&&d<bd){bd=d;best={e:e,p:p,ox:x-p.x,oy:y-p.y,p2:null,w2:0}}}
    /* limb segments: allow attaching mid-arm / mid-leg */
    if(e.c)for(const c of e.c){const a=e.p[c[0]],b=e.p[c[1]];if(!a||!b)continue;const abx=b.x-a.x,aby=b.y-a.y,ab2=abx*abx+aby*aby||1;let t=((x-a.x)*abx+(y-a.y)*aby)/ab2;t=Math.max(0,Math.min(1,t));const px=a.x+abx*t,py=a.y+aby*t,d=hy(x-px,y-py),rad=10*sc+14/cam.z;if(d<rad&&d<bd){bd=d;const near=t<.5?a:b,far=t<.5?b:a,w=t<.5?t:1-t;best={e:e,p:near,ox:x-near.x,oy:y-near.y,p2:far,w2:w*.85}}}}
  if(best)return best;
  const mo=(window.MECH||[]).slice().reverse().find(o=>Math.abs(x-o.x)<o.w/2+10&&Math.abs(y-o.y)<o.h/2+10);if(mo)return{m:mo,ox:x-mo.x,oy:y-mo.y};
  const z=Z.find(z=>(z.v||z.an)&&Math.abs(x-z.x)<z.w/2+12&&-y>(z.alt||0)-12&&-y<(z.alt||0)+z.h+12);if(z){const cy=-(z.alt||0)-z.h/2;return{z:z,ox:x-z.x,oy:y-cy}}
  return null}

function setMode(m){const cur=FZM?1:RPM?2:0,n=cur==m?0:m;if(n){if(DEL)bDel.click();if(DRG)bDrag.click();if(PM)setPM(0);for(let i=0;TRM&&i<8;i++)bTr.click()}
 FZM=n==1;RPM=n==2;RA=null;bFz.textContent='🧊 Freeze: '+(FZM?'On':'Off');bFz.classList.toggle('on',FZM);bRp.textContent='🪢 Rope: '+(RPM?'On':'Off');bRp.classList.toggle('on',RPM);C.style.cursor=n?'crosshair':''}
const bFz=bt('🧊 Freeze: Off',()=>setMode(1)),bRp=bt('🪢 Rope: Off',()=>setMode(2));
addEventListener('pointerdown',e=>{if((!FZM&&!RPM)||e.target!==C||e.button!=0)return;e.stopImmediatePropagation();e.preventDefault();const x=wx(e.clientX),y=wy(e.clientY),t=pickT(x,y);
 if(FZM){if(!t)return;snd(700,.1,'sine',.05,1.3);if(t.e){const o=t.e;o.fz=o.fz?null:o.p.map(q=>[q.x,q.y])}else if(t.m){t.m.fz=t.m.fz?0:1;if(t.m.fz){t.m.vx=0;t.m.vy=0}}else{t.z.fz=t.z.fz?0:1;t.z.fx=t.z.x;t.z.fa=t.z.alt}return}
 const h=t?(t.p?{e:t.e,p:t.p,ox:t.ox||0,oy:t.oy||0,p2:t.p2||null,w2:t.w2||0}:t.m?{m:t.m,ox:t.ox||0,oy:t.oy||0}:{z:t.z,ox:t.ox||0,oy:t.oy||0}):{fix:1,x,y};
 if(!RA){RA=h;snd(600,.08,'sine',.05,1.4);return}
 if(RA.fix&&h.fix){toast('Rope needs at least one thing');RA=null;return}
 if(RA.p&&h.p&&RA.p===h.p&&Math.hypot((RA.ox||0)-(h.ox||0),(RA.oy||0)-(h.oy||0))<4){RA=null;return}if(RA.m&&h.m&&RA.m===h.m){RA=null;return}
 const a=hxy(RA),b=hxy(h);RP.push({a:RA,b:h,len:Math.max(20,hy(a.x-b.x,a.y-b.y))});RA=null;snd(300,.12,'triangle',.06,.8)},true);
/* ---- portal juice: two ponds 30+ units wide link to each other ---- */
function portals(){const P=L.filter(q=>q.t=='Portal Juice').sort((a,b)=>a.x-b.x),cs=[];for(const q of P){const c=cs[cs.length-1];if(c&&q.x-c.x1<12&&Math.abs(q.y-c.my)<30){c.x1=q.x;c.n++;c.my+=(q.y-c.my)/c.n;c.y0=Math.min(c.y0,q.y);c.y1=Math.max(c.y1,q.y)}else cs.push({x0:q.x,x1:q.x,n:1,my:q.y,y0:q.y,y1:q.y})}return cs.filter(c=>c.x1-c.x0>=30&&c.n>=8)}
function portalStep(){if(fr%3)return;const ps=portals();if(ps.length<2)return;
 const hit=(c,x,y)=>x>c.x0-4&&x<c.x1+4&&y>c.y0-14&&y<c.y1+6;
 const go=(i,mvf,x,y)=>{const a=ps[i],b=ps[(i+1)%ps.length],dx=(b.x0+b.x1)/2+(x-(a.x0+a.x1)/2)*0-x,dy=b.y0-34-y;mvf(dx,dy);for(let k=0;k<14;k++)G.push({x:x+rr(-10,10),y:y+rr(-14,10),vx:rr(-2,2),vy:rr(-3,0),l:30,k:'f',r:rr(3,6),c:'#c4f'});for(let k=0;k<14;k++)G.push({x:x+dx+rr(-10,10),y:y+dy+rr(-14,10),vx:rr(-2,2),vy:rr(-3,0),l:30,k:'f',r:rr(3,6),c:'#6ff'});snd(500,.3,'sine',.06,2);if(!portals.n){portals.n=1;RX.push({t:'Strange purple ponds are teleporting anything that falls in to another pond far away.',u:fr+1800})}};
 for(const e of E){if(e.in||e.bur||e.rm||(e.pcd||0)>fr)continue;for(let i=0;i<ps.length;i++){const p=e.p.find(q=>hit(ps[i],q.x,q.y));if(p){go(i,(dx,dy)=>{for(const q of e.p){q.x+=dx;q.px+=dx;q.y+=dy;q.py+=dy}},p.x,p.y);e.pcd=fr+90;break}}}
 for(const z of Z){if(!(z.v||z.an)||(z.pcd||0)>fr)continue;const y=-(z.alt||0)-z.h/2;for(let i=0;i<ps.length;i++)if(hit(ps[i],z.x,y)){go(i,(dx,dy)=>{z.x+=dx;z.alt-=dy},z.x,y);z.pcd=fr+90;break}}}
/* ---- aliens on Mars ---- */
function alienStep(){if(fr%300!=5)return;const m=PLN.find(b=>b.n=='Mars'),n=E.filter(e=>e.alien&&e.al&&!e.rm).length;if(n>=6)return;
 for(let i=n;i<6;i++){const x=m.x+rr(-260,260),e=person('Human',x,pTop(m,x)-40);e.alien=1;e.t='Alien';e.n='alien';e.ov={sk:'#6f6',sh:'#2a8',pn:'#165'};e.col='#2a8';say(e,pk(['Bleep bloop 👽','Take me to your leader','Greetings, Earthling']))}
 if(!alienStep.n){alienStep.n=1;RX.push({t:'Astronomers confirm little green aliens are walking around on the surface of Mars!',u:fr+1800})}}
/* ---- UFOs above 30,000 altitude ---- */
function ufoStep(){const alt=-cam.y;
 for(let i=UF.length-1;i>=0;i--)if(hy(UF[i].cx-cam.x,UF[i].cy-cam.y)>20000)UF.splice(i,1);if(alt<28000&&!UF.length){US.length=0;return}
 if(alt>30000&&UF.length<4&&fr%90==0){const cx=cam.x+rr(-5000,5000),cy=Math.min(cam.y+rr(-3500,3500),-30500);if(UF.every(o=>hy(o.cx-cx,o.cy-cy)>3500))UF.push({cx,cy,a:rr(0,6.28),hp:120,cd:rr(40,90),x:cx,y:cy,id:++uid,sh:0});if(!ufoStep.n&&UF.length){ufoStep.n=1;RX.push({t:'Pilots report unidentified flying objects circling high above 30,000 altitude and firing at anything they see.',u:fr+1800})}}
 for(const u of UF){u.a+=.014;u.x=u.cx+Math.cos(u.a)*650;u.y=u.cy+Math.sin(u.a*1.7)*240;if(u.sh>0)u.sh--;
  if(--u.cd<=0){let t=null,bd=2800;for(const e of E)if(e.k=='h'&&e.al&&!e.in&&!e.rm){const d=hy(e.p[1].x-u.x,e.p[1].y-u.y);if(d<bd){bd=d;t={x:e.p[1].x,y:e.p[1].y}}}
   for(const o of UF)if(o!==u){const d=hy(o.x-u.x,o.y-u.y);if(d<bd){bd=d;t={x:o.x,y:o.y}}}
   if(t){const d=hy(t.x-u.x,t.y-u.y)||1;US.push({x:u.x,y:u.y+14,vx:(t.x-u.x)/d*12,vy:(t.y-u.y)/d*12,l:260,f:u});u.sh=8;u.cd=rr(45,90);snd(900,.12,'sawtooth',.04,.4)}else u.cd=40}}
 for(const s of US){s.x+=s.vx;s.y+=s.vy;s.l--;
  for(const e of E)if(e.k=='h'&&e.al&&!e.in&&!e.rm&&s.l>0)for(const p of e.p)if(hy(p.x-s.x,p.y-s.y)<p.r+7){hurt(e,14,p,s.vx*.2,s.vy*.2);s.l=0;break}
  if(s.l>0)for(const u of UF)if(u!==s.f&&hy(u.x-s.x,u.y-s.y)<42){u.hp-=18;s.l=0;break}}
 for(const u of UF)if(u.hp<=0){ex(u.x,u.y,70,20);for(let k=0;k<20;k++)G.push({x:u.x+rr(-30,30),y:u.y+rr(-10,10),vx:rr(-3,3),vy:rr(-3,3),l:40,k:'f',r:rr(5,10),c:pk(['#fa0','#6f6','#aaa'])})}
 for(let i=UF.length-1;i>=0;i--)if(UF[i].hp<=0)UF.splice(i,1);for(let i=US.length-1;i>=0;i--)if(US[i].l<=0)US.splice(i,1)}
/* ---- drawing of everything new ---- */
const _drX=draw;draw=function(){_drX();X.save();X.setTransform(1,0,0,1,0,0);const z=cam.z;
 for(const e of E){if(e.rm||!e.p)continue;
  if(e.fz){X.globalAlpha=.4;X.fillStyle='#8ef';for(const q of e.p){X.beginPath();X.arc(sx(q.x),sy(q.y),(q.r+3)*z,0,7);X.fill()}X.globalAlpha=1;X.font=(14*z)+'px system-ui';X.textAlign='center';X.fillText('❄',sx(e.p[0].x),sy(e.p[0].y)-16*z)}
  if(e.fly&&e.al&&!e.in){const c=e.p[1],w=Math.sin(fr*.4)*8;X.fillStyle='rgba(255,255,255,.85)';for(const d of[-1,1]){X.beginPath();X.moveTo(sx(c.x),sy(c.y));X.lineTo(sx(c.x+d*30*(e.sc||1)),sy(c.y-14*(e.sc||1)-w));X.lineTo(sx(c.x+d*22*(e.sc||1)),sy(c.y+8*(e.sc||1)));X.fill()}}
  if(e.alien&&e.al&&!e.in){const h=e.p[0];X.strokeStyle='#6f6';X.lineWidth=Math.max(1,1.5*z);X.fillStyle='#6f6';for(const d of[-1,1]){X.beginPath();X.moveTo(sx(h.x+d*3),sy(h.y-5));X.lineTo(sx(h.x+d*8),sy(h.y-15));X.stroke();X.beginPath();X.arc(sx(h.x+d*8),sy(h.y-15),2*z,0,7);X.fill()}}}
 for(const e of Z)if(e.fz){X.font=(18*z)+'px system-ui';X.textAlign='center';X.fillText('🧊',sx(e.x),sy(-(e.alt||0)-e.h-8))}
 X.strokeStyle='#a8743a';X.lineWidth=Math.max(1.5,3*z);for(const r of RP){const a=hxy(r.a),b=hxy(r.b),d=hy(a.x-b.x,a.y-b.y),sag=Math.max(0,r.len-d)*.6+4;X.beginPath();X.moveTo(sx(a.x),sy(a.y));X.quadraticCurveTo(sx((a.x+b.x)/2),sy((a.y+b.y)/2+sag),sx(b.x),sy(b.y));X.stroke()}
 if(RA){const a=hxy(RA);X.fillStyle='#fc3';X.beginPath();X.arc(sx(a.x),sy(a.y),6*z+3,0,7);X.fill()}
 for(const w of WPT){const x=sx(w.x),y=sy(w.y);if(x<-40||x>W+40||y<-40||y>H+40)continue;X.fillStyle='#fff';X.strokeStyle='#000';X.lineWidth=3;X.font='bold 13px system-ui';X.textAlign='center';X.strokeText('📍 '+w.n,x,y);X.fillText('📍 '+w.n,x,y)}
 for(const u of UF){const x=sx(u.x),y=sy(u.y),k=z;X.fillStyle='#9aa4b2';X.beginPath();X.ellipse(x,y,44*k,13*k,0,0,7);X.fill();X.fillStyle='#6fe0ff';X.beginPath();X.ellipse(x,y-8*k,20*k,13*k,0,Math.PI,0);X.fill();X.fillStyle=u.sh>0?'#f44':(fr>>3)%2?'#ff4':'#4f4';for(const d of[-28,-10,10,28]){X.beginPath();X.arc(x+d*k,y+3*k,3*k,0,7);X.fill()}}
 X.strokeStyle='#f4a';X.lineWidth=Math.max(2,3*z);for(const s of US){X.beginPath();X.moveTo(sx(s.x),sy(s.y));X.lineTo(sx(s.x-s.vx*1.5),sy(s.y-s.vy*1.5));X.stroke()}
 if(RPM&&RA){X.font='bold 13px system-ui';X.fillStyle='#fff';X.strokeStyle='#000';X.lineWidth=3;X.textAlign='center';const t='Tap what to tie it to (or empty space to pin the rope)';X.strokeText(t,W/2,$('top').getBoundingClientRect().bottom+60);X.fillText(t,W/2,$('top').getBoundingClientRect().bottom+60)}
 pwP.style.display=PC&&PC.pl?'flex':'none';X.restore()};
/* ---- waypoints ---- */
try{for(const w of JSON.parse(localStorage.getItem('rdWP')||'[]'))WPT.push(w)}catch(_){}
const wpSave=()=>{try{localStorage.setItem('rdWP',JSON.stringify(WPT))}catch(_){}};
const wpP=document.createElement('div');wpP.style.cssText=stP.style.cssText+';max-height:58vh;overflow-y:auto;touch-action:pan-y';document.body.append(wpP);
function wpDraw(){wpP.innerHTML='';const mk=(t,f,p)=>{const b=document.createElement('button');b.textContent=t;b.onclick=f;(p||wpP).append(b);return b};
 mk('📍 Save waypoint here (camera view)',()=>{WPT.push({n:'Waypoint '+(WPT.length+1),x:cam.x,y:cam.y,z:cam.z});wpSave();wpDraw();toast('Waypoint saved')});
 WPT.forEach((w,i)=>{const d=document.createElement('div');d.style.cssText='display:flex;gap:6px;align-items:center;justify-content:space-between';const s=document.createElement('span');s.textContent='📍 '+w.n;d.append(s);
  mk('Go',()=>{FOL=null;cam.x=w.x;cam.y=w.y;cam.z=w.z},d);mk('✖',()=>{WPT.splice(i,1);wpSave();wpDraw()},d);wpP.append(d)})}
const bWp=bt('📍 Waypoints',()=>{const o=wpP.style.display=='none';if(o)wpDraw();wpP.style.display=o?'flex':'none';bWp.classList.toggle('on',o);wpP.style.top=($('top').getBoundingClientRect().bottom+4)+'px'});
/* ---- Player Ragdoll powers ---- */
const pwP=document.createElement('div');pwP.style.cssText='position:fixed;z-index:4;right:4px;top:120px;display:none;flex-direction:column;gap:4px;background:var(--pn);padding:6px;border:1px solid var(--bd);border-radius:8px;max-height:60vh;overflow-y:auto;touch-action:pan-y';document.body.append(pwP);
{const at=()=>{const h=PC.p[2],f=PC.f||1;return[h.x+f*110,h.y-30]},rnd=(sl)=>()=>{const[x,y]=at();spawn(sl,R()*S[sl][2].length|0,x,y)};
 const L2=[['✨ Use selected item',()=>{const[x,y]=at();spawn(sel[0],sel[1],x,y)}],['👥 Summon ragdoll',rnd(0)],['💧 Liquid',rnd(5)],['🏠 Building',rnd(10)],['💉 Syringe',()=>{const[x,y]=at();spawn(4,R()*S[4][2].length|0,PC.p[2].x,PC.p[2].y-20)}],['📦 Prop',rnd(3)],['🔫 Weapon',rnd(1)],['🚗 Vehicle',rnd(7)],['🌪 Disaster',()=>{const[x,y]=at();spawn(9,R()*S[9][2].length|0,x+300*(PC.f||1),y)}],
 ['⚔ Start war',()=>{const hs=E.filter(e=>e.k=='h'&&e.al&&!e.in&&!e.rm&&e.t=='Human'&&!e.z);hs.forEach((e,i)=>setTeam(e,i%2+1));startFight()}]];
 for(const[t,f]of L2){const b=document.createElement('button');b.textContent=t;b.onclick=()=>{if(PC&&PC.pl)f()};pwP.append(b)}}
/* ---- settings ---- */
mkT(v=>'⏱ Cooldowns: '+(v?'Disabled':'On'),()=>NOCD,()=>{NOCD^=1});
{const d=document.createElement('div');d.style.cssText='display:flex;gap:6px;align-items:center';const s=document.createElement('span'),i=document.createElement('input');i.type='range';i.min=60;i.max=800;i.step=10;i.value=TUNH;s.textContent='🚇 Tunnel size: '+TUNH;i.oninput=()=>{TUNH=+i.value;s.textContent='🚇 Tunnel size: '+TUNH};d.append(s,i);stP.append(d)}
/* ---- necromancer: one skeleton and one zombie at a time ---- */
necSummon=function(e){const h=e.p[2],al=f=>E.some(o=>o.own===e.id&&o.al&&!o.rm&&f(o)),hs=al(o=>o.t=='Skeleton'),hz=al(o=>o.z);
 if(hs&&hz){say(e,'My servants still live...');return}
 say(e,pk(['Rise, my servant!','Arise from the dead!','The dead shall serve me!']));snd(70,.9,'sawtooth',.1,.5);shake=Math.max(shake,4);
 for(const k of[0,1]){if(k==0&&hs)continue;if(k==1&&hz)continue;const x=h.x+(k?70:-70),y=h.y-30,m=person(k?'Human':'Skeleton',x,y);m.own=e.id;
  if(!k){m.wep={t:pk(['Sword','Knife','Axe','Sickle']),cd:30};say(m,pk(['Rattle...','Bones!','For the master!']))}else zomb(m);
  for(let q=0;q<14;q++)G.push({x:x+rr(-20,20),y:y+rr(-20,40),vx:rr(-1.5,1.5),vy:rr(-3,-.5),l:50,k:'f',r:rr(4,8),c:pk(['#6f6','#3c6','#9fa'])})}
 RX.push({t:'Reporters warn that a necromancer has raised a skeleton and a zombie.',u:fr+1800})};
/* ---- rocket: random planets (never the Sun) ---- */
const nearBd=z=>{const y=-(z.ra||0);for(let i=BD.length-1;i>0;i--){const b=BD[i];if(Math.abs(z.x-b.x)<b.R*.9&&Math.abs(y-b.top(z.x))<500)return i}return 0};
rocketStep=function(z){
 if(z.rs==null){z.rs=0;z.ra=z.alt||hgt(z.x);z.at=0;z.rw=0;z.rg=0;z.rsp=0;z.rc=0;z.hx=z.x;z.fl=0;z.dst=null}
 z.d=1;
 if(z.drag||z.mfp){z.ra=z.alt;z.rs=0;z.rsp=0;z.fl=0;z.at=nearBd(z);return}
 const n=z.in.length,bd=BD[z.at||0];
 if(z.rs==2||z.rs==1)for(const e of z.in)e.it=Math.max(e.it,200);
 if(z.rs==0){z.fl=0;z.rsp=0;z.rg+=(0-z.rg)*.1;
  if(z.at>0)z.ra=-bd.top(z.x);else if(z.ra<-SP0-200)z.ra=Math.max(hgt(z.x),z.ra-6);
  if(n&&fr>=z.rw){z.rs=1;z.rc=150;snd(120,1.2,'sawtooth',.1,.4)}}
 else if(z.rs==1){z.rc--;z.fl=.4+R()*.4;shake=Math.max(shake,3+(150-z.rc)/25);
  if(fr%3==0)G.push({x:z.x+rr(-30,30),y:-z.ra+rr(-6,0),vx:rr(-3,3),vy:-rr(0,2),l:40,k:'f',r:rr(8,16),c:pk(['#aaa','#ccc','#f90'])});
  if(!n){z.rs=0;z.fl=0}
  else if(z.rc<=0){z.rs=2;z.rsp=1;if(!z.at)z.hx=z.x;const o=BD.map((b,i)=>i).filter(i=>i!=z.at);z.dst=pk(o);const nm=BD[z.dst];for(const e of z.in)say(e,'🚀 Next stop: '+nm.ic+' '+nm.n+'!');RX.push({t:'A rocket ship has launched toward '+nm.n+'.',u:fr+1800});snd(60,2.5,'sawtooth',.2,.5)}}
 else{const di=z.dst==null?1:z.dst,dst=BD[di],tx=di==0?z.hx:dst.x,ta=di==0?hgt(tx):-dst.top(tx);
  const base=z.at>0?-bd.top(z.x):hgt(z.x),low=Math.abs(z.ra-base)<(z.at>0?400:2000)&&Math.abs(z.x-tx)>300&&hy(z.x-tx,z.ra-ta)>2500;
  let dx=tx-z.x,da=ta-z.ra;const dist=hy(dx,da)||.01;let ux=dx/dist,uy=da/dist;
  if(low&&da>0){ux=0;uy=1}else if(low&&z.at>0){ux=0;uy=1}
  let sp=Math.min(Math.max(34,dist*.02),z.rsp+.7+dist*.002);sp=Math.min(sp,2.5+dist*.05);z.rsp=sp;
  z.x+=ux*sp;z.ra+=uy*sp;
  const want=dist<1200?0:Math.atan2(ux,uy);let df=want-z.rg;while(df>Math.PI)df-=6.2832;while(df<-Math.PI)df+=6.2832;z.rg+=df*.06;
  z.fl=sp>3?.7+R()*.3:.3;shake=Math.max(shake,sp>10?2:0);
  if(fr%2==0)G.push({x:z.x-Math.sin(z.rg)*100+rr(-8,8),y:-z.ra+Math.cos(z.rg)*100,vx:rr(-1,1),vy:rr(-1,1),l:30,k:'f',r:rr(6,12),c:pk(['#fa0','#fd4','#888'])});
  for(const e of z.in)e.it=Math.max(e.it,200);
  if(dist<8){z.x=tx;z.ra=ta;z.rs=0;z.at=di;z.rw=fr+500;z.fl=0;z.rsp=0;z.rg=0;z.dst=null;
   for(const e of[...z.in]){exitZ(e);const xx=z.x+rr(-60,60);place(e,xx,dst.top(xx)-40*e.sc);say(e,di==0?pk(['Home sweet home!','Gravity again, ugh.']):pk(['One small step!','Welcome to '+dst.n+'!','So different up here!']))}
   snd(90,.8,'sawtooth',.1,.3)}}
 z.alt=z.ra};
/* ---- logs ---- */
LOGS.push(['🛸 Planets, rope, freeze, portals, UFOs & more',[
'Planets now stack straight up above the Moon (Mercury, Venus, Mars, Jupiter, Saturn, Uranus, Neptune, then the Sun at the very top). The Planets button still jumps to each one. The Moon, every planet and the Sun now have hills and craters like Earth.',
'Terrain tool on other worlds: Up, Down and Carve sideways work on the Moon, planets and the Sun. Push left/right and Tunnel sideways only work on Earth. Slopes no longer launch ragdolls and props that touch edited ground.',
'Freeze button: tap a ragdoll, prop or vehicle to freeze it in place (ice marker); tap again to thaw.',
'Rope button: tap one thing, then tap another to tie them together. If the second tap is empty space the rope pins to that spot. Ropes vanish when what they hold is removed.',
'Fly syringe (Syringes slot): the ragdoll grows wings and flies. Player-controlled flyers use ◀ ▶ ⬆ ⬇. Flyers can go down as well as up.',
'Portal Juice (Liquids slot): make two ponds each at least 30 units wide and anything that touches one pops out of the other. Liquids now stay until you press 🗑 Clear.',
'Settings: Cooldowns on/off (disabling removes weapon and every ragdoll ability cooldown) and a Tunnel size slider for Tunnel sideways.',
'Necromancer: raises only 1 skeleton and 1 zombie at a time, and only re-raises the one that died.',
'📍 Waypoints: save the camera view, jump back with Go, delete with ✖. Waypoints are stored in the browser and in save slots.',
'Aliens live on Mars (6 little green aliens near the top). Above 30,000 altitude UFOs circle and shoot ragdolls and each other until they explode.',
'Player Ragdoll (People slot): 50,000 HP, you control it right away and get a Powers menu: use the selected item, summon ragdolls, liquids, buildings, syringes, props, weapons, vehicles, disasters and start wars.',
'Rocket Ship now flies to a random world (Moon or any planet except the Sun, or back to Earth). Ragdolls and animals now spawn centred on the spot you touch, and Follow works underground.',
'Radio: reports now cover UFO sightings, Mars aliens, portal ponds, flying ragdolls, necromancers and rocket launches.']]);

/* ===== ADD-ON 2: tunnels through worlds, craters on every world, tunnel wall/ceiling fix, UFO fixes, space worms ===== */
const TBP={},TBALL=[BD[1],...PLN],SW=[];let TRPK=null;SV_OBJ.push(['TBP',()=>TBP]);
const surfR=(b,a)=>{if(b.moon){const x=MX+MR*Math.cos(a);return MR-mcd(x)+mdfx(x)}return b.R+bdf(b,a)};
const Rtun=(b,k,Re)=>{const T=TBP[b.n],t=T&&T[k];return t&&Re>t[0]&&Re<=t[1]+3?t[0]:Re};
const bsf=(b,a)=>Rtun(b,Math.round(a*b.R/20),surfR(b,a));
const tbl=(b,k)=>{const T=TBP[b.n],t=T&&T[k];return t&&surfR(b,k*20/b.R)>t[1]+3?t:null};
function boreB(b,dx,dy,d){const T=TBP[b.n]||(TBP[b.n]={});if(TRLV==null)TRLV=d;TRLV+=Math.max(-4,Math.min(4,d-TRLV));const f=TRLV-TUNH/2,c=f+TUNH,k=Math.round(Math.atan2(dy,dx)*b.R/20),kp=TRPK==null?k:TRPK,n=Math.abs(k-kp);let cut=0;
 for(let j=0;j<=n;j++){const kk=Math.round(kp+(k-kp)*(n?j/n:0));for(let i=kk-1;i<=kk+1;i++){if(surfR(b,i*20/b.R)<=f+1)continue;T[i]=[f,c];cut++}}
 TRPK=k;if(cut&&fr%20==0)snd(rr(60,90),.2,'sawtooth',.06,.4)}
/* wall of an Earth tunnel: push back into the tunnel instead of up through the hill */
function twall(p){const c0=Math.round((p.x-TX+30000)/20);for(let j=1;j<=3;j++)for(const s of[-1,1]){const i=c0+s*j;if(i<0||i>3000)continue;const x=TX+i*20-30000,t=tun(x);if(t&&p.r*2<t[1]-t[0]+8&&p.y>-t[1]-p.r*2&&p.y<-t[0]+p.r*2){p.x=x-s*(10-Math.min(p.r,9));p.px=p.x;return true}}return false}
/* Moon radius with tunnels */
function mrt(p){const base0=MR-mcd(p.x)+mdfx(p.x),T=TBP.Moon;if(!T)return base0;const M=BD[1],dx=p.x-MX,dy=p.y-MY,d=hy(dx,dy)||.01,k=Math.round(Math.atan2(dy,dx)*MR/20),base=Rtun(M,k,base0),t=tbl(M,k);
 if(t&&p.r*2<t[1]-t[0]){const mg=Math.min(p.r*2,(base0-t[1])*.45);if(d<t[1]+mg){if(d+p.r>t[1]){const q=t[1]-p.r;p.x=MX+dx/d*q;p.y=MY+dy/d*q;p.px=p.x;p.py=p.y}return t[0]}}
 else if(d<base0-1)for(let j=1;j<=3;j++)for(const s of[-1,1]){const t2=tbl(M,k+s*j);if(t2&&p.r*2<t2[1]-t2[0]&&d>t2[0]-p.r&&d<t2[1]+p.r){const ae=(k+s*j-.5*s)*20/MR+s*(p.r+1)/MR;p.x=MX+Math.cos(ae)*d;p.y=MY+Math.sin(ae)*d;p.px=p.x;p.py=p.y;return -1e9}}
 return base}
plStep=function(){const bye=[];
 for(const e of E){if(e.in||e.bur)continue;let hot=0;const big=e.k=='h'&&(e.sc||1)>1.3;
  for(const p of e.p)for(const b of PLN){const dx=b.x-p.x,dy=b.y-p.y,lim=b.R*b.lm;if(Math.abs(dx)>lim||Math.abs(dy)>lim)continue;const d=hy(dx,dy)||.01;if(d>lim)continue;
   const a2=Math.atan2(-dy,-dx),k=Math.round(a2*b.R/20),Re=Rtun(b,k,surfR(b,a2)),ac=st.g*b.gs*Math.pow(b.R/Math.max(d,b.R),2)*(d<b.R*b.fl?1:(lim-d)/(lim-b.R*b.fl));p.x+=dx/d*ac;p.y+=dy/d*ac;
   let Rg=Re;const t=big||!TBP[b.n]?null:tbl(b,k);
   if(t&&p.r*2<t[1]-t[0]){const mg=Math.min(p.r*2,(surfR(b,a2)-t[1])*.45);if(d<t[1]+mg){Rg=t[0];if(d+p.r>t[1]){const q=t[1]-p.r,nx=-dx/d,ny=-dy/d;p.x=b.x+nx*q;p.y=b.y+ny*q;p.px=p.x;p.py=p.y}}}
   else if(!big&&TBP[b.n]&&d<Re-1){let w=0;for(let j=1;j<=3&&!w;j++)for(const s of[-1,1]){const t2=tbl(b,k+s*j);if(t2&&p.r*2<t2[1]-t2[0]&&d>t2[0]-p.r&&d<t2[1]+p.r){const ae=(k+s*j-.5*s)*20/b.R+s*(p.r+1)/b.R;p.x=b.x+Math.cos(ae)*d;p.y=b.y+Math.sin(ae)*d;p.px=p.x;p.py=p.y;w=1;break}}if(w)continue}
   if(d<Rg+p.r){const nx=-dx/d,ny=-dy/d;p.x=b.x+nx*(Rg+p.r);p.y=b.y+ny*(Rg+p.r);const vx=p.x-p.px,vy=p.y-p.py,vn=vx*nx+vy*ny,tx=vx-vn*nx,ty=vy-vn*ny,kk=hy(tx,ty)<.3?0:.55;p.px=p.x-tx*kk;p.py=p.y-ty*kk}
   if(b.sun&&d<Re+p.r+40)hot=1}
  if(hot){if(e.k=='h'){if(e.al){e.burn=240;dmg(e,2)}}else bye.push(e);if(fr%4==0)G.push({x:e.p[0].x,y:e.p[0].y,vx:rr(-2,2),vy:rr(-3,0),l:30,k:'f',r:rr(4,8),c:pk(['#fa0','#ff4','#f60'])})}
  if(e.k=='h'&&e.al){const h=e.p[2];for(const b of PLN){const dx=h.x-b.x;if(Math.abs(dx)<b.R*.98){let ty=pTop(b,h.x);const a=Math.atan2(h.y-b.y,dx),t=big?null:tbl(b,Math.round(a*b.R/20));if(t&&hy(dx,h.y-b.y)<t[1])ty=b.y+t[0]*Math.sin(a);if(h.y>ty-260&&h.y<ty+60)e.gl=ty}}}}
 for(const e of bye)rm(e)};
/* craters from explosions on every planet and the Sun */
const _exP=ex;ex=function(x,y,Rd,d){const r=_exP.apply(this,arguments);
 if(Rd>=70&&!NOTD)for(const b of PLN){const dx=x-b.x,dy=y-b.y;if(Math.abs(dx)>b.R+Rd||Math.abs(dy)>b.R+Rd)continue;const dd=hy(dx,dy),a=Math.atan2(dy,dx),Re=b.R+bdf(b,a);if(dd>Re+Rd*.6||dd<Re-Rd*1.2)continue;
  const D=DFo(b),k=Math.round(a*b.R/20),w=Rd*.9,n=Math.ceil(w/20),dep=Math.min(Rd*.35,130);for(let i=-n;i<=n;i++){const u=Math.abs(i)*20/w;if(u<1)D[k+i]=Math.max(-3000,(D[k+i]||0)-dep*(1-u*u)*(1-u*u))}}
 return r};
/* planet clip + tunnel drawing */
function clipB(b,cx,cy,r){X.beginPath();const dc=hy(cam.x-b.x,cam.y-b.y);if(dc-b.R>2500||r<60){X.arc(cx,cy,r,0,7);X.clip();return}
 const a0=Math.atan2(cam.y-b.y,cam.x-b.x),sp=Math.min(Math.PI,Math.max(W,H)/cam.z/b.R*1.3+.03),pts=[],nm=a=>{while(a<-Math.PI)a+=2*Math.PI;while(a>=Math.PI)a-=2*Math.PI;return a};
 for(let i=0;i<360;i++)pts.push(-Math.PI+2*Math.PI*i/360);const n=Math.min(400,Math.max(12,Math.ceil(sp*2*r/14)));for(let i=0;i<=n;i++)pts.push(nm(a0-sp+2*sp*i/n));
 pts.sort((p,q)=>p-q);pts.forEach((a,i)=>{const q=bsf(b,a)*cam.z;X[i?'lineTo':'moveTo'](cx+Math.cos(a)*q,cy+Math.sin(a)*q)});X.closePath();X.clip()}
function drawTunB(b){if(!TBP[b.n]||hy(cam.x-b.x,cam.y-b.y)-b.R>2500)return;const a0=Math.atan2(cam.y-b.y,cam.x-b.x),sp=Math.min(Math.PI,Math.max(W,H)/cam.z/b.R*1.3+.03),k0=Math.floor((a0-sp)*b.R/20),k1=Math.ceil((a0+sp)*b.R/20),pt=(k,r)=>{const a=k*20/b.R;return[sx(b.x+Math.cos(a)*r),sy(b.y+Math.sin(a)*r)]};
 X.save();X.setTransform(1,0,0,1,0,0);X.fillStyle='#1b130b';let i=k0;
 while(i<=k1){if(!tbl(b,i)){i++;continue}let j=i;while(j<k1&&tbl(b,j+1))j++;
  X.beginPath();X.moveTo(...pt(i-.5,tbl(b,i)[1]));for(let k=i;k<=j;k++)X.lineTo(...pt(k,tbl(b,k)[1]));X.lineTo(...pt(j+.5,tbl(b,j)[1]));X.lineTo(...pt(j+.5,tbl(b,j)[0]));for(let k=j;k>=i;k--)X.lineTo(...pt(k,tbl(b,k)[0]));X.lineTo(...pt(i-.5,tbl(b,i)[0]));X.closePath();X.fill();i=j+1}
 X.restore()}
/* ---- space worms above 1,000,000 altitude ---- */
function wormStep(){const alt=-cam.y;
 if(alt>1e6&&fr%1800==0&&R()<PCH.wm/100&&SW.length<4){const x=cam.x+(R()<.5?-1:1)*rr(4000,9000),y=cam.y+rr(-4000,4000);
  if(SW.every(w=>hy(w.pts[0].x-x,w.pts[0].y-y)>20000)){const a=rr(0,6.28),pts=[];for(let i=0;i<26;i++)pts.push({x:x-Math.cos(a)*i*310,y:y-Math.sin(a)*i*310});SW.push({pts,a,t:rr(0,99),id:++uid});if(!wormStep.n){wormStep.n=1;RX.push({t:'Astronomers are alarmed: giant space worms have been spotted above one million altitude!',u:fr+1800})}}}
 for(let i=SW.length-1;i>=0;i--){const w=SW[i],hd=w.pts[0];if(hy(hd.x-cam.x,hd.y-cam.y)>60000){SW.splice(i,1);continue}
  if(!HELD.has(w)){w.t+=.02;w.a+=Math.sin(w.t)*.012;hd.x+=Math.cos(w.a)*7;hd.y+=Math.sin(w.a)*7}
  for(let j=1;j<w.pts.length;j++){const p=w.pts[j],q=w.pts[j-1],dx=p.x-q.x,dy=p.y-q.y,d=hy(dx,dy)||1;p.x=q.x+dx/d*310;p.y=q.y+dy/d*310}
  for(const e of E)if(e.k=='h'&&e.al&&!e.in&&!e.rm&&hy(e.p[1].x-hd.x,e.p[1].y-hd.y)<520)hurt(e,60,e.p[1],Math.cos(w.a)*6,Math.sin(w.a)*6)}}
const _stW=step;step=function(){_stW();wormStep()};
const _drW=draw;draw=function(){_drW();X.save();X.setTransform(1,0,0,1,0,0);const z=cam.z;
 for(const w of SW){const n=w.pts.length;for(let j=n-1;j>=0;j--){const p=w.pts[j],r=(150+270*(1-j/n))*z,x=sx(p.x),y=sy(p.y);if(x<-r||x>W+r||y<-r||y>H+r)continue;
   X.fillStyle=j%2?'#7b3a9c':'#9552b8';X.beginPath();X.arc(x,y,r,0,7);X.fill();X.strokeStyle='#4a1f63';X.lineWidth=Math.max(1,r*.08);X.stroke();X.fillStyle='rgba(255,255,255,.12)';X.beginPath();X.arc(x-r*.25,y-r*.3,r*.45,0,7);X.fill()}
  const h=w.pts[0],x=sx(h.x),y=sy(h.y),r=420*z,ca=Math.cos(w.a),sa=Math.sin(w.a);
  if(x>-r*2&&x<W+r*2&&y>-r*2&&y<H+r*2){X.fillStyle='#2a0a1c';X.beginPath();X.arc(x+ca*r*.45,y+sa*r*.45,r*.62,0,7);X.fill();X.fillStyle='#fff';for(let k=0;k<10;k++){const a=w.a-1.2+k*.27;X.beginPath();X.moveTo(x+ca*r*.45+Math.cos(a)*r*.62,y+sa*r*.45+Math.sin(a)*r*.62);X.lineTo(x+ca*r*.45+Math.cos(a)*r*.38,y+sa*r*.45+Math.sin(a)*r*.38);X.lineTo(x+ca*r*.45+Math.cos(a+.15)*r*.62,y+sa*r*.45+Math.sin(a+.15)*r*.62);X.fill()}
   for(const s of[-1,1]){X.fillStyle='#ff4';X.beginPath();X.arc(x-sa*s*r*.6-ca*r*.1,y+ca*s*r*.6-sa*r*.1,r*.14,0,7);X.fill()}}}
 X.restore()};
/* ---- lanes scroll together ---- */
LOGS.push(['🕳 Tunnels through worlds, worms & fixes',[
'Tunnel sideways now works on the Moon, every planet and the Sun: drag along the surface to bore a tunnel (size from the Tunnel size slider). People and small props walk through it; big monsters and vehicles treat the surface as ground.',
'Ragdolls and props no longer die or get thrown through the hill when they touch the wall or ceiling of a tunnel; they stop against it.',
'Explosions and meteors now leave craters on every planet and the Sun, not only on Earth and the Moon. The terrain tool also works on the Sun.',
'UFOs now stay where they spawn instead of following the camera, spawn far apart from each other, and shoot at ragdolls and UFOs within range.',
'Space worms: above 1,000,000 altitude, every 30 seconds there is a 15% chance a worm about 100 people long appears at least 20,000 units from any other. They bite ragdolls near their head. (The Sun fills part of that altitude, so worms show in front of it.)',
'The UI lanes scroll together, and planets keep their bands, craters and rings while showing edited terrain.']]);

/* ===== ADD-ON 3: Evil Radio, disasters on every world, UFO switch, true-size UFOs, Player Ragdoll placing menu ===== */
{
let UFON=1;try{UFON=localStorage.getItem('rdUFO')=='0'?0:1}catch(_){}
const PDS=[],PMT=[],PDT=['tornado','quake','bolt','volcano'];window.PDS=PDS;window.PMT=PMT;
const EVN=['Off','Tornados','Lightning','Earthquakes + song','Meteors','Volcanos'];
const EVL=[[],
 ['BREAKING NEWS! Tornados are touching down everywhere, on Earth, the Moon and every planet. Take cover now!','An evil radio is playing Channel 1 and tornados are spinning up across every world. Stay inside and take cover.'],
 ['BREAKING NEWS! A violent thunderstorm of lightning is striking everywhere, on Earth, the Moon and every planet. Take cover!','An evil radio is playing Channel 2 and lightning is hitting every world at once. Take cover and stay away from tall things.'],
 ['BREAKING NEWS! Earthquakes are shaking Earth, the Moon and every planet at once. Seismologists blame an evil radio on Channel 3. Take cover!','Ground is cracking on every world. Residents are told to take cover under a sturdy table.','An evil radio on Channel 3 is blasting a strange song while the ground shakes. Seismologists say it is not helping.'],
 ['BREAKING NEWS! Meteors are raining down on Earth, the Moon and every planet. Take cover and watch the sky!','An evil radio on Channel 4 is calling down meteors on every world. Astronomers say take cover immediately.'],
 ['BREAKING NEWS! Volcanos have erupted on Earth, the Moon and every planet at the same time. Take cover, the sky is full of ash!','An evil radio on Channel 5 is waking up volcanos everywhere. Lava is flying, so take cover.']];
NPR['Evil Radio']=[18,'😈',0];S[3][2].push('Evil Radio');

/* ---- quiet far-away disasters (no shake, flash or sound unless the camera is near) ---- */
let QUIET=0;const _sndQ=snd;snd=function(){if(QUIET)return;return _sndQ.apply(this,arguments)};
const quietly=(fn,isNear)=>function(){const s=shake,f=flash,q=QUIET,far=!isNear();if(far)QUIET=1;try{return fn.apply(this,arguments)}finally{QUIET=q;if(far){shake=s;flash=f}}};
/* ---- the Player Ragdoll is skipped by everything it can place ---- */
const plShield=fn=>function(){const ps=E.filter(e=>e.pl&&e.p&&!e.rm),o=ps.map(e=>e.in);for(const e of ps)e.in=1;try{return fn.apply(this,arguments)}finally{ps.forEach((e,i)=>{e.in=o[i]})}};
dsStep=plShield(quietly(dsStep,()=>cam.y>-4500));
mdStep=plShield(quietly(mdStep,()=>hy(cam.x-MX,cam.y-MY)<MR+3500));
metStep=plShield(quietly(metStep,()=>cam.y>-4500));
slimeStep=plShield(slimeStep);
const _exPL=ex;ex=function(){const ps=E.filter(e=>e.pl&&e.p&&!e.rm),sv=ps.map(e=>e.p.map(q=>[q.x,q.y,q.px,q.py])),r=_exPL.apply(this,arguments);
 ps.forEach((e,i)=>e.p.forEach((q,j)=>{const s=sv[i][j];if(s){q.x=s[0];q.y=s[1];q.px=s[2];q.py=s[3]}}));return r};

/* ---- disasters and meteors on the Moon, every planet and the Sun ---- */
function pCr(b,x,r,dp){if(b.moon){MC.push({x,r,d:dp});if(MC.length>60)MC.shift();return}
 const a=Math.atan2(pTop(b,x)-b.y,x-b.x),D=DFo(b),k=Math.round(a*b.R/20),n=Math.ceil(r/20);
 for(let i=-n;i<=n;i++){const u=Math.abs(i)*20/r;if(u<1)D[k+i]=Math.max(-3000,(D[k+i]||0)-dp*(1-u*u)*(1-u*u))}}
function pBoom(b,x,y,Rd,dm){const nr=hy(cam.x-x,cam.y-y)<5000;
 for(const e of[...E]){if(!e.p||e.rm||e.in)continue;let bd=1e9;
  for(const p of e.p){const dx=p.x-x,dy=p.y-y,dd=hy(dx,dy)||1;bd=Math.min(bd,dd);if(dd<Rd){const f=(1-dd/Rd)*22;p.x+=dx/dd*f;p.y+=dy/dd*f-2}}
  if(bd<Rd&&dm&&e.k=='h'&&e.al&&!e.imm)hurt(e,dm*(1-bd/Rd),e.p[2])}
 if(Rd>=60)pCr(b,x,Rd*.9,Math.min(Rd*.35,130));
 if(nr){shake=Math.max(shake,Rd/8);flash=Math.max(flash,.4);snd(90,Math.min(1.2,Rd/200+.2),'sawtooth',.1,.25);for(let i=0;i<14;i++)G.push({x,y:y-rr(0,10),vx:rr(-3,3),vy:-rr(1,5),l:rr(30,60),k:'f',r:rr(5,11),c:pk(['#f80','#fc2','#555'])})}}
function pAdd(b,i,x){x=Math.max(b.x-b.R*.8,Math.min(b.x+b.R*.8,x));const t=PDT[i],l=t=='bolt'?240:t=='quake'?520:t=='tornado'?1500:1300;
 PDS.push({b,t,x,v:0,l,m:l,id:++uid});if(PDS.length>90)PDS.shift();snd(t=='quake'?45:70,1.5,'sawtooth',.1,.6)}
function pmAdd(b,x){x=b.moon?clmp(x):Math.max(b.x-b.R*.8,Math.min(b.x+b.R*.8,x));const top=pTop(b,x),vy=rr(10,14),vx=rr(-5,5),y0=top-3500,T=(top-y0)/vy;
 PMT.push({b,x:x-vx*T,y:y0,vx,vy,r:rr(14,32)*(R()<.12?2.2:1),a:0,w:rr(-.12,.12),id:++uid});if(PMT.length>80)PMT.shift()}
function bodyAt(x,y){if(moonSpot(x,y))return BD[1];for(const b of PLN){const d=hy(x-b.x,y-b.y);if(d<b.R+4000&&d>b.R*.3&&Math.abs(x-b.x)<b.R*.98)return b}return null}
function pdStep(){
 for(const d of PDS){d.l--;const b=d.b,top=pTop(b,d.x),age=d.m-d.l,nr=hy(cam.x-d.x,cam.y-top)<5000;
  if(d.t=='tornado'){if(fr%90==0)d.v=rr(-1.2,1.2);d.x+=d.v;if(Math.abs(d.x-b.x)>b.R*.8)d.v=-d.v;const str=Math.min(1,age/60,d.l/90);
   for(const e of E){if(e.in||!e.p||e.rm)continue;const q=e.p[0];if(Math.abs(q.x-d.x)>420||Math.abs(q.y-top)>1300)continue;
    for(const p of e.p)if(Math.abs(p.x-d.x)<230&&p.y>top-1100&&p.y<top+50){p.py=p.y+2.5*str;p.px=p.x-(d.x-p.x)*.02*str+Math.sin(fr*.2+p.y*.01)*2*str}
    if(e.k=='h'&&e.al&&Math.abs(e.p[2].x-d.x)<200){e.stun=Math.max(e.stun||0,20);dmg(e,.1*str)}}
   if(nr&&fr%3==0)G.push({x:d.x+rr(-60,60),y:top-4,vx:rr(-3,3),vy:-rr(2,6),l:40,k:'f',r:rr(6,12),c:'#998'})}
  else if(d.t=='quake'){if(nr)shake=Math.max(shake,Math.min(1,age/30,d.l/60)*8);
   if(fr%25==0){for(const e of E){if(e.in||!e.p||e.rm)continue;const q=e.p[0];if(Math.abs(q.x-d.x)>1000||Math.abs(q.y-top)>500)continue;
     for(const p of e.p)if(p.y>top-70)p.py=p.y+rr(2,6);if(e.k=='h'&&e.al){e.stun=Math.max(e.stun||0,14);dmg(e,1)}}
    if(nr)snd(40,.3,'sawtooth',.12,.5)}
   if(fr%70==0)pCr(b,d.x+rr(-500,500),rr(40,80),rr(10,22))}
  else if(d.t=='bolt'){if(d.l%60==0){const lx=d.x+rr(-500,500),ly=pTop(b,lx)-4,tp=ly-1300;let px=lx+rr(-40,40),py=tp;
    for(let i=1;i<=7;i++){const nx=i==7?lx:lx+rr(-55,55),ny=tp+(ly-tp)*i/7;BM.push({a:px,b:py,c:nx,d:ny,l:12});px=nx;py=ny}
    pBoom(b,lx,ly,110,100);for(const e of E)if(e.k=='h'&&e.al&&!e.in&&!e.imm&&e.p&&hy(e.p[2].x-lx,e.p[2].y-ly)<130)e.burn=240}}
  else{if(nr){if(fr%2==0)G.push({x:d.x+rr(-25,25),y:top-rr(0,10)-150,vx:rr(-3,3),vy:-rr(5,13),l:rr(50,90),k:'f',r:rr(5,11),c:pk(['#f60','#fa0','#d30','#555'])});shake=Math.max(shake,2)}
   for(const e of E)if(e.k=='h'&&e.al&&!e.in&&!e.imm&&e.p&&Math.abs(e.p[2].x-d.x)<170&&Math.abs(e.p[2].y-top)<260)e.burn=240;
   if(d.l==1)pCr(b,d.x,220,45)}}
 for(let i=PDS.length-1;i>=0;i--)if(PDS[i].l<=0)PDS.splice(i,1)}
function pmStep(){
 for(const m of PMT){m.x+=m.vx;m.y+=m.vy;m.a+=m.w;const top=pTop(m.b,m.x),nr=hy(cam.x-m.x,cam.y-m.y)<5000;
  if(nr&&fr%2==0)G.push({x:m.x-m.vx*2+rr(-m.r,m.r)*.4,y:m.y-m.vy*2,vx:rr(-1,1),vy:rr(-2,0),l:30,k:'f',r:m.r*rr(.4,.8),c:pk(['#f80','#fc2','#f40','#555'])});
  let hit=m.y+m.r*.8>top;
  if(!hit)for(const e of E){if(e.in||e.k!='h'||!e.p)continue;for(const p of e.p)if(hy(p.x-m.x,p.y-m.y)<m.r+p.r){hit=1;break}if(hit)break}
  if(hit){m.dead=1;pBoom(m.b,m.x,Math.min(m.y,top),m.r*6+90,m.r*5)}}
 for(let i=PMT.length-1;i>=0;i--)if(PMT[i].dead)PMT.splice(i,1)}
{const _lj=ljClear;ljClear=function(){_lj();PDS.length=0;PMT.length=0}}

/* ---- Evil Radio: 5 channels, each one summons a disaster on every world ---- */
function evilBlast(n){const DI=[0,2,1,-1,3][n-1],rx=RX.length,xs=[-4800,-2400,0,2400,4800];
 if(cam.y>-4500)xs.push(Math.max(-LIM()+500,Math.min(LIM()-500,cam.x)));
 if(DS.length<60)for(const x of xs){if(n==4)meteorDrop(x);else dsAdd(DI,x)}
 for(const f of[-.5,0,.5]){const x=MX+f*MR;if(n==4)pmAdd(BD[1],x);else mdAdd(DI,x)}
 for(const b of PLN)for(const o of[-900,0,900]){const x=b.x+o+rr(-150,150);if(n==4)pmAdd(b,x);else pAdd(b,DI,x)}
 RX.length=Math.min(RX.length,rx);RX.push({t:pk(EVL[n]),u:fr+1800});snd(60,1.5,'sawtooth',.12,.5)}
function evilNext(e){e.ec=((e.ec|0)+1)%6;e.elb=150;snd(e.ec?90:300,.3,'sawtooth',.08,e.ec?.5:1.6);
 if(e.ec){e.et=e.ec==3?300:1200;evilBlast(e.ec)}else RX.push({t:'The evil radio has gone quiet. Residents are cautiously relieved.',u:fr+1200})}
{const _rn=radioNext;radioNext=function(e){if(e&&e.t=='Evil Radio'){evilNext(e);return}return _rn.apply(this,arguments)}}
function evStep(){for(const e of E){if(e.t!='Evil Radio'||e.rm)continue;if(e.elb>0)e.elb--;if(e.ec>0&&--e.et<=0){e.et=e.ec==3?300:1200;evilBlast(e.ec)}}}
{const _dO=drawO;drawO=function(e){if(!(e.k=='o'&&e.t=='Evil Radio'&&e.p&&e.p[0])){_dO(e);return}
 const a=e.p[0],u=cam.z,x=sx(a.x),y=sy(a.y),on=(e.ec|0)>0;X.save();
 if(on){X.strokeStyle='rgba(255,50,50,.75)';X.lineWidth=1.8*u;for(let i=0;i<3;i++){const q=(fr*.5+i*7)%21;X.globalAlpha=1-q/21;X.beginPath();X.arc(x+14*u,y-26*u,(4+q)*u,Math.PI*1.15,Math.PI*1.85);X.stroke()}X.globalAlpha=1}
 X.fillStyle='#b00';for(const s of[-1,1]){X.beginPath();X.moveTo(x+s*20*u,y-13*u);X.lineTo(x+s*15*u,y-28*u);X.lineTo(x+s*8*u,y-13*u);X.closePath();X.fill()}
 X.fillStyle='#1b0a10';X.fillRect(x-20*u,y-13*u,40*u,26*u);X.strokeStyle=on?'#f22':'#712';X.lineWidth=2*u;X.strokeRect(x-20*u,y-13*u,40*u,26*u);
 X.fillStyle='#000';X.beginPath();X.arc(x-8*u,y+1*u,9*u,0,7);X.fill();X.strokeStyle='#a22';X.lineWidth=u;for(let i=-1;i<=1;i++){X.beginPath();X.moveTo(x-14*u,y+1*u+i*4*u);X.lineTo(x-2*u,y+1*u+i*4*u);X.stroke()}
 X.fillStyle=on?'#f33':'#422';X.fillRect(x+4*u,y-9*u,14*u,7*u);X.fillStyle=on?'#200':'#c88';X.font='bold '+Math.max(6,6*u)+'px system-ui';X.textAlign='center';X.fillText(on?'CH'+e.ec:'OFF',x+11*u,y-3.5*u);
 X.fillStyle='#f44';X.beginPath();X.arc(x+8*u,y+7*u,2.2*u,0,7);X.arc(x+15*u,y+7*u,2.2*u,0,7);X.fill();X.restore()}}

/* ---- UFO switch (default: UFOs on) ---- */
{const _uf=ufoStep;ufoStep=function(){if(!UFON){if(UF.length||US.length){UF.length=0;US.length=0}return}return _uf.apply(this,arguments)}}
function setUFO(v){UFON=v?1:0;try{localStorage.setItem('rdUFO',v?'1':'0')}catch(_){}if(!v){UF.length=0;US.length=0}
 toast(v?'UFOs are back in space':'No more UFOs in space');RX.push({t:v?'Pilots report that unidentified flying objects are back in the sky above 30,000 altitude.':'Pilots report the skies above 30,000 altitude are clear of flying saucers.',u:fr+1800})}
mkT(v=>'🛸 UFOs in space: '+(v?'On':'Off'),()=>UFON,()=>setUFO(UFON?0:1));

/* ---- Player Ragdoll: pick anything from a menu and it places it for you ---- */
const pwS=document.createElement('div');pwS.style.cssText='position:fixed;z-index:4;right:132px;top:120px;display:none;flex-direction:column;gap:4px;background:var(--pn);padding:6px;border:1px solid var(--bd);border-radius:8px;max-height:60vh;overflow-y:auto;touch-action:pan-y';document.body.append(pwS);
let pwC=-1;
function plPlace(sl,i){if(!PC||!PC.pl||!PC.al||PC.in)return;const h=PC.p[2],f=PC.f||1,n=S[sl][2][i];PC.f=f;PC.sw=14;
 spawn(sl,i,h.x+f*(sl==9?420:110),h.y-30);say(PC,pk(['✨ '+n+'!','Behold: '+n+'!','Placing '+n+'...']))}
const pwB=(t,f,p)=>{const b=document.createElement('button');b.textContent=t;b.onclick=f;(p||pwP).append(b);return b};
function pwSub(sl){pwS.innerHTML='';const t=document.createElement('div');t.textContent=S[sl][0]+' '+S[sl][1];t.style.cssText='font:bold 12px system-ui;text-align:center';pwS.append(t);
 S[sl][2].forEach((n,i)=>{if(sl==0&&n=='Player Ragdoll')return;pwB(n,()=>plPlace(sl,i),pwS)})}
let AUTO=1;try{AUTO=localStorage.getItem('rdAuto')=='0'?0:1}catch(_){}
function autoPlace(e){const h=e.p[2],f=e.f||1;let sl,i,n;for(let t=0;t<10;t++){sl=R()*S.length|0;i=R()*S[sl][2].length|0;n=S[sl][2][i];if(!(sl==0&&n=='Player Ragdoll'))break}
 e.sw=14;spawn(sl,i,h.x+f*(sl==9?420:110)+rr(-60,60),h.y-30);say(e,pk(['✨ '+n+'!','Behold: '+n+'!','Placing '+n+'...']))}
const saveAuto=()=>{try{localStorage.setItem('rdAuto',AUTO?'1':'0')}catch(_){}};
pwP.innerHTML='';
const bAuto=pwB('🤖 Auto-place: '+(AUTO?'On':'Off'),()=>{AUTO^=1;saveAuto();bAuto.textContent='🤖 Auto-place: '+(AUTO?'On':'Off')});
pwB('✨ Use selected item',()=>{if(PC&&PC.pl&&PC.al){const h=PC.p[2],f=PC.f||1;PC.sw=14;spawn(sel[0],sel[1],h.x+f*110,h.y-30)}});
S.forEach((s,i)=>pwB(s[0]+' '+s[1],()=>{pwC=pwC==i?-1:i;if(pwC>=0){pwSub(i);pwS.style.right=(pwP.offsetWidth+10)+'px'}}));
pwB('⚔ Start war',()=>{if(PC&&PC.pl){const hs=E.filter(e=>e.k=='h'&&e.al&&!e.in&&!e.rm&&e.t=='Human'&&!e.z);hs.forEach((e,i)=>setTeam(e,i%2+1));startFight()}});

mkT(v=>'🤖 Player Ragdoll auto-place: '+(v?'On':'Off'),()=>AUTO,()=>{AUTO^=1;saveAuto();bAuto.textContent='🤖 Auto-place: '+(AUTO?'On':'Off')});
/* ---- spawning on planets, radio news ---- */
{const _sp=spawn;spawn=function(sl,i,x,y){
 if(!DEL&&!DRG&&sl==3&&S[3][2][i]=='Evil Radio')RX.push({t:'Reports are coming in of a sinister radio with five channels. Every channel summons a disaster. Do not touch the dial.',u:fr+1800});
 if(sl==9&&!TRM&&!PM&&!DEL&&!DRG){const b=bodyAt(x,y),n=S[9][2][i];
  if(b&&n=='Meteor'){snd(600,.05,'sine',.04,1.5);pmAdd(b,x);return}
  if(b&&!b.moon&&i<4){snd(600,.05,'sine',.04,1.5);pAdd(b,i,x);return}}
 return _sp.apply(this,arguments)}}
{const _nl=newsLine;newsLine=function(){const ev=E.filter(e=>e.t=='Evil Radio'&&e.ec>0&&!e.rm);let l=null;
 if(ev.length&&R()<.5)l=pk(EVL[pk(ev).ec]);
 else if(E.some(e=>e.pl&&e.al&&!e.rm)&&R()<.12)l=pk(['Witnesses report a glowing ragdoll that can place anything out of thin air, and nothing it makes can hurt it.','A mysterious ragdoll with fifty thousand health is placing disasters, liquids, weapons and whole creatures just by pointing. Do not stand next to it.']);
 if(l&&l!==RD.last){RD.last=l;return l}return _nl.apply(this,arguments)}}

/* ---- main step and draw ---- */
{const _st=step;step=function(){_st();for(const e of E)if(e.pl&&e.al&&!e.rm){e.imm=1;e.burn=0;if(e.stun>0)e.stun=0}
 if(!st.build){evStep();plShield(pdStep)();plShield(pmStep)();if(AUTO&&fr%150==0){const p=E.find(e=>e.pl&&e.al&&!e.rm&&!e.in);if(p)autoPlace(p)}}}}
{const _dr=draw;draw=function(){_dr();X.save();X.setTransform(1,0,0,1,0,0);const k=cam.z;
 for(const d of PDS){const top=pTop(d.b,d.x);if(hy(cam.x-d.x,cam.y-top)>9000)continue;
  if(d.t=='tornado'){const a=Math.min(1,d.l/90,(d.m-d.l)/60);for(let i=0;i<22;i++){X.fillStyle='rgba(120,120,135,'+Math.max(0,.5*a-i*.015)+')';X.beginPath();X.ellipse(sx(d.x+Math.sin(fr*.12+i*.55)*i*4),sy(top-i*65),(16+i*12)*k,18*k,0,0,7);X.fill()}}
  else if(d.t=='volcano'){X.fillStyle='#4a4742';X.beginPath();X.moveTo(sx(d.x-200),sy(pTop(d.b,d.x-200)+10));X.lineTo(sx(d.x-40),sy(top-150));X.lineTo(sx(d.x+40),sy(top-150));X.lineTo(sx(d.x+200),sy(pTop(d.b,d.x+200)+10));X.fill();X.fillStyle='#f60';X.beginPath();X.ellipse(sx(d.x),sy(top-150),40*k,8*k,0,0,7);X.fill()}}
 for(const m of PMT){const x=sx(m.x),y=sy(m.y),r=m.r*k;if(x<-400||x>W+400||y<-400||y>H+400)continue;const d=hy(m.vx,m.vy),L_=r*9,tx=x-m.vx/d*L_,ty=y-m.vy/d*L_,g=X.createLinearGradient(x,y,tx,ty);g.addColorStop(0,'rgba(255,170,40,.9)');g.addColorStop(1,'rgba(255,80,0,0)');
  X.strokeStyle=g;X.lineWidth=r*1.6;X.lineCap='round';X.beginPath();X.moveTo(x,y);X.lineTo(tx,ty);X.stroke();X.fillStyle='#4a3b32';X.strokeStyle='#241a14';X.lineWidth=2*k;X.beginPath();for(let i=0;i<10;i++){const an=i/10*6.2832+m.a,rd=r*(.8+.2*Math.sin(m.id*3.7+i*2.1));X.lineTo(x+Math.cos(an)*rd,y+Math.sin(an)*rd)}X.closePath();X.fill();X.stroke();X.fillStyle='#ff7a1a';X.beginPath();X.arc(x+r*.35,y-r*.2,r*.22,0,7);X.fill()}
 for(const e of E)if(e.t=='Evil Radio'&&e.elb>0&&!e.rm&&e.p&&e.p[0])rbub(e,'😈 Channel '+e.ec+': '+(e.ec?EVN[e.ec]:'OFF'));
 X.restore();pwS.style.display=PC&&PC.pl&&pwC>=0?'flex':'none'}}

LOGS.push(['😈 Evil radio, disasters on every world, UFO switch & Player Ragdoll menu',[
'Evil Radio (Props slot): double-tap it to change channel, the same way as the normal Radio. Off, then Channel 1 Tornados, 2 Lightning, 3 Earthquakes (plus a song), 4 Meteors, 5 Volcanos, then back to Off. Tuning to a channel immediately summons that disaster everywhere: across Earth, on the Moon, and on every planet and the Sun. While it stays on that channel it summons another wave every 20 seconds. Channel 3 is faster: a new earthquake wave every 5 seconds (each lasts about 9 seconds), so the ground never stops shaking.',
'Disasters now work on the Moon, every planet and the Sun. Tornados lift ragdolls and props, earthquakes shake and dent the ground, lightning bolts blast craters and set people on fire, meteors fall and leave craters, and volcanos erupt and burn anyone close. Dropping a disaster from the Disasters slot onto a planet now makes it appear on that planet instead of on Earth, and Meteor works on the Moon and planets too.',
'Disasters far from the camera no longer shake the screen, flash or play sounds, so you only feel the ones near you.',
'UFOs in space (Settings toggle): Off removes every UFO and stops new ones from showing up, On brings them back. Your choice is remembered. It used to be a top-bar button.',
'UFOs now stay the same size as the world when you zoom out, so they shrink with everything else instead of looking bigger.',
'Player Ragdoll Powers menu: tap a category (People, Guns, Melee, Props, Syringes, Liquids, Bombs, Vehicles, Animals, Disasters, Buildings) to open its full list, then tap any item and the Player Ragdoll places it in front of itself. You do not need to spawn it yourself. Disasters are placed a little further away. Use selected item and Start war are still there.',
'The Player Ragdoll is not affected by what it places: it takes no damage or burning, is never stunned, and is not lifted or pushed by its own tornados, earthquakes, meteors, lightning, volcanos, explosions or slime.',
'Player Ragdoll auto-place: on by default, the Player Ragdoll places something by itself every few seconds, picking a random item from any category (disasters, liquids, weapons, ragdolls, syringes, props, bombs, vehicles, animals, buildings) in front of itself, even while you are walking it around. Turn it off with the 🤖 Auto-place button in its Powers menu or in Settings.',
'Radio: the news now reports evil radio broadcasts on each channel, when an evil radio is placed, UFOs being turned on or off, and the Player Ragdoll placing things.']]);
}

/* ===== ADD-ON 4: settings toggles, music, space physics, space giant, black holes, city bar & drunks ===== */
const JRAD=(PLN.find(b=>b.n=='Jupiter')||{R:36214}).R,GCL=24180,GCR=[],BHL=[],HELD=new WeakSet();
try{if(localStorage.getItem('rdWood')=='0')WNEED=0}catch(_){}
SV_PR.push(['WNEED',()=>WNEED,v=>{WNEED=v?1:0}]);
{const _lj4=ljClear;ljClear=function(){_lj4();GCR.length=0;BHL.length=0}}

/* ---- space: no drag unless near a world, gravity-free ground flag ---- */
function spDrag(p){const dx=p.x-MX,dy=p.y-MY;if(Math.abs(dx)<MR+700&&Math.abs(dy)<MR+700&&hy(dx,dy)<MR+500)return .992;
 for(const b of PLN){const ex=b.x-p.x;if(Math.abs(ex)>b.R+700)continue;const ey=b.y-p.y;if(Math.abs(ey)>b.R+700)continue;if(hy(ex,ey)<b.R+500)return .992}return 1}
function spaceFix(){for(const e of E){if(e.k!='h'||e.in||!e.p||!e.gl)continue;const h=e.p[2];if(h.y>SP0)continue;if(spDrag(h)===1)e.gl=0}}

/* ---- settings ---- */
mkT(v=>'🪵 Do builders need wood to build? '+(v?'Yes':'No'),()=>WNEED,()=>{WNEED=WNEED?0:1;try{localStorage.setItem('rdWood',WNEED?'1':'0')}catch(_){}toast(WNEED?'Builders need wood again':'Builders no longer need wood')});
let MUSON=1;try{MUSON=localStorage.getItem('rdBGM')=='0'?0:1}catch(_){}
mkT(v=>'🎵 Background music: '+(v?'On':'Off'),()=>MUSON,()=>{MUSON=MUSON?0:1;try{localStorage.setItem('rdBGM',MUSON?'1':'0')}catch(_){}});

/* ---- background music (generated live, no file) ---- */
const MUS={g:null,t:0,s:0,last:-1},mtof=m=>440*Math.pow(2,(m-69)/12);
const MPG=[[45,[57,60,64]],[41,[53,57,60]],[48,[55,60,64]],[43,[55,59,62]]],MPS=[[38,[57,62,65]],[34,[53,58,62]],[41,[57,60,65]],[36,[55,60,64]]];
function musInit(){if(MUS.g||!AC)return;try{const g=AC.createGain();g.gain.value=0;const d=AC.createDelay(1.5);d.delayTime.value=.42;const fb=AC.createGain();fb.gain.value=.38;const lp=AC.createBiquadFilter();lp.type='lowpass';lp.frequency.value=2200;
 g.connect(AC.destination);g.connect(d);d.connect(lp);lp.connect(AC.destination);lp.connect(fb);fb.connect(d);MUS.g=g}catch(_){}}
function musNote(f,t,d,ty,v,at){const o=AC.createOscillator(),g=AC.createGain();o.type=ty;o.frequency.value=f;g.gain.setValueAtTime(0,t);g.gain.linearRampToValueAtTime(v,t+Math.min(at||.03,d*.4));g.gain.exponentialRampToValueAtTime(.0001,t+d);o.connect(g);g.connect(MUS.g);o.start(t);o.stop(t+d+.05)}
function musStep(t,sp){const bar=MUS.s>>3,s8=MUS.s&7,P=(sp?MPS:MPG)[bar&3];
 if(s8==0){musNote(mtof(P[0]),t,sp?3.2:2.2,'sine',.16);for(const n of P[1])musNote(mtof(n),t,sp?4:3,sp?'sine':'triangle',.045,sp?.8:.25)}
 if(s8==4&&!sp)musNote(mtof(P[0]),t,1.4,'sine',.12);
 if(sp){if(s8%2==0&&R()<.6)musNote(mtof(P[1][R()*3|0]+12),t,2,'sine',.05,.05)}
 else if(R()<.78){const n=P[1][(s8*3+(bar&1))%3]+(s8%4==3?12:0)+12;musNote(mtof(n),t,.5,'triangle',.05)}
 MUS.s++}
setInterval(()=>{if(!AC)return;musInit();if(!MUS.g)return;const now=AC.currentTime,tg=MUSON?(evaOn()?.1:.5):0;if(MUS.last!==tg){MUS.g.gain.setTargetAtTime(tg,now,.4);MUS.last=tg}
 if(!MUSON||AC.state!='running')return;if(MUS.t<now-.5)MUS.t=now+.1;const sp=SPK()>.6;while(MUS.t<now+.8){musStep(MUS.t,sp);MUS.t+=sp?.55:.395}},200);

/* ---- evil radio channel 3 plays the embedded song ---- */
let EVA=null;
function evAud(){if(EVA)return EVA;try{const b=window.EVIL3_B64;if(!b)return null;const bin=atob(b),u=new Uint8Array(bin.length);for(let i=0;i<bin.length;i++)u[i]=bin.charCodeAt(i);EVA=new Audio(URL.createObjectURL(new Blob([u],{type:'audio/mpeg'})));EVA.loop=true}catch(_){EVA=null}return EVA}
const evaOn=()=>!!EVA&&!EVA.paused;
setInterval(()=>{let bd=1e18;const rng=(W/2)/cam.z+500;for(const e of E)if(e.t=='Evil Radio'&&e.ec==3&&!e.rm&&e.p&&e.p[0]){const d=hy(e.p[0].x-cam.x,e.p[0].y-cam.y);if(d<rng&&d<bd)bd=d}
 const on=bd<1e17&&!st.pause;if(!on){if(EVA&&!EVA.paused)EVA.pause();return}
 const a=evAud();if(!a)return;a.volume=Math.max(.25,Math.min(1,1-.6*bd/rng));if(a.paused){const p=a.play();if(p&&p.catch)p.catch(()=>{})}},250);

/* ---- black holes (above 5,000,000 altitude) ---- */
function bhStep(){const alt=-cam.y;
 if(alt>5e6&&fr%3600==0&&R()<PCH.bh/100&&BHL.length<2){const a=rr(0,6.283),d=JRAD+rr(6000,18000),l=rr(4800,7200)|0;BHL.push({x:cam.x+Math.cos(a)*d,y:cam.y+Math.sin(a)*d,r:JRAD,l,m:l,id:++uid});snd(40,2,'sawtooth',.12,.3);
  RX.push({t:'Astronomers are in shock: a black hole as big as Jupiter has appeared above five million altitude and is swallowing everything near it.',u:fr+2400})}
 for(let i=BHL.length-1;i>=0;i--){const b=BHL[i];if(--b.l<=0){BHL.splice(i,1);RX.push({t:'The giant black hole has evaporated. Astronomers have no explanation.',u:fr+1200});continue}
  const RG=b.r*7,pull=(x,y)=>{const dx=b.x-x,dy=b.y-y,d=hy(dx,dy)||1;if(d>RG)return null;const k=.5*Math.pow(b.r/Math.max(d,b.r*.6),2)+.03;return[dx/d*k,dy/d*k,d]};
  if(hy(cam.x-b.x,cam.y-b.y)<b.r*4&&fr%90==0)snd(38,1.2,'sawtooth',.06,.5);
  for(const e of[...E]){if(e.rm||e.in||!e.p||e.pl)continue;const c=e.p[0],o=pull(c.x,c.y);if(!o)continue;if(o[2]<b.r*.92){if(PC===e)pcStop();rm(e);continue}for(const q of e.p){q.x+=o[0];q.y+=o[1]}}
  for(const z of[...Z]){if(!(z.v||z.an)||z.drag)continue;const o=pull(z.x,-(z.alt||0)-z.h/2);if(!o)continue;if(o[2]<b.r*.92){for(const q of[...(z.in||[])])rm(q);Z=Z.filter(q=>q!==z);continue}z.x+=o[0];z.alt-=o[1]}
  for(let j=UF.length-1;j>=0;j--){const u=UF[j],o=pull(u.x,u.y);if(!o)continue;if(o[2]<b.r*.92){UF.splice(j,1);continue}u.bx=(u.bx||0)+o[0];u.by=(u.by||0)+o[1];u.cx+=u.bx;u.cy+=u.by}
  for(let j=SW.length-1;j>=0;j--){const w=SW[j],o=pull(w.pts[0].x,w.pts[0].y);if(!o)continue;w.bx=(w.bx||0)+o[0]*.5;w.by=(w.by||0)+o[1]*.5;for(const p of w.pts){p.x+=w.bx;p.y+=w.by}w.pts=w.pts.filter(p=>hy(p.x-b.x,p.y-b.y)>b.r*.92);if(w.pts.length<3)SW.splice(j,1)}
  for(let j=GCR.length-1;j>=0;j--){const c=GCR[j],o=pull(c.x,c.y);if(!o)continue;if(o[2]<b.r*.6){crtRelease(c);GCR.splice(j,1);continue}c.x+=o[0]*3;c.y+=o[1]*3}}}
function drawBH(b){const x=sx(b.x),y=sy(b.y),r=b.r*cam.z,f=Math.min(1,b.l/120,(b.m-b.l)/120);if(x<-r*3||x>W+r*3||y<-r*3||y>H+r*3||r<.5)return;
 X.save();X.globalAlpha=Math.max(0,f);const g=X.createRadialGradient(x,y,r*.9,x,y,r*2.6);g.addColorStop(0,'rgba(255,170,60,.55)');g.addColorStop(.35,'rgba(150,60,200,.25)');g.addColorStop(1,'rgba(0,0,0,0)');X.fillStyle=g;X.beginPath();X.arc(x,y,r*2.6,0,7);X.fill();
 X.save();X.translate(x,y);X.rotate(-.35);for(let i=0;i<5;i++){const s=1.3+i*.24;X.strokeStyle='rgba(255,'+(200-i*30)+','+(110+i*25)+','+(.8-i*.13)+')';X.lineWidth=Math.max(1,r*.07*(1-i*.1));X.beginPath();X.ellipse(0,0,r*s,r*s*.2,0,0,7);X.stroke()}X.restore();
 X.fillStyle='#000';X.beginPath();X.arc(x,y,r,0,7);X.fill();X.strokeStyle='rgba(255,230,180,.85)';X.lineWidth=Math.max(1,r*.015);X.beginPath();X.arc(x,y,r*1.01,0,7);X.stroke();
 X.save();X.translate(x,y);X.rotate(-.35);X.strokeStyle='rgba(255,190,100,.9)';X.lineWidth=Math.max(1,r*.06);X.beginPath();X.ellipse(0,0,r*1.3,r*1.3*.2,0,0,Math.PI);X.stroke();X.restore();
 if(r>25){X.fillStyle='#fff';X.font='bold 13px system-ui';X.textAlign='center';X.fillText('⚫ BLACK HOLE',x,y-r*1.4-8)}X.restore()}

/* ---- the space swimmer: a human-shaped giant, 3x the length of a space worm ---- */
function cJ(c,u,v){const ca=Math.cos(c.la),sa=Math.sin(c.la);return{x:c.x+c.f*(u*ca-v*sa),y:c.y+u*sa+v*ca}}
function crtSpawn(){const a=rr(0,6.283),d=rr(25000,45000),x=cam.x+Math.cos(a)*d,y=cam.y+Math.sin(a)*d,ang=Math.atan2(cam.y-y,cam.x-x)+rr(-.8,.8);
 GCR.push({x,y,ang,la:0,f:Math.cos(ang)>=0?1:-1,ph:rr(0,6),st:0,tg:null,hold:null,ph2:0,ct:0,gh:0,cd:0,hd:[{x,y},{x,y}],id:++uid,wa:ang});
 snd(35,2.5,'sawtooth',.14,.3);RX.push({t:'BREAKING NEWS! A giant human-shaped creature, three times the size of a space worm, is swimming through space above ten million altitude. It is pitch black, ignores UFOs and space worms, and crushes anything else it finds in its hands!',u:fr+2400})}
function crtPick(c){const S=cJ(c,.3*GCL,0);let best=null,bd=150000;
 const cons=(k,o,x,y,ex)=>{if(HELD.has(o))return;const d=hy(x-S.x,y-S.y);if(d<bd){bd=d;best=Object.assign({k,o,x,y},ex||{})}};
 for(const e of E){if(e.rm||e.in||!e.p||e.bur||e.pl)continue;const q=e.p[1]||e.p[0];cons('e',e,q.x,q.y)}
 for(const z of Z)if((z.v||z.an)&&!z.drag&&(z.alt||0)>3000)cons('z',z,z.x,-(z.alt||0)-z.h/2);
 return best}
function holdAt(c,X0,Y0){const t=c.hold,o=t.o;
 if(t.k=='e'){const q=o.p[1]||o.p[0],dx=X0-q.x,dy=Y0-q.y;for(const p of o.p){p.x+=dx;p.y+=dy;p.px=p.x;p.py=p.y}if(o.k=='h'){o.stun=Math.max(o.stun||0,20);o.foe=0}}
 else if(t.k=='u'){o.x=X0;o.y=Y0;o.cd=60}
 else if(t.k=='w'){const p=o.pts[Math.min(t.i,o.pts.length-1)],dx=X0-p.x,dy=Y0-p.y;for(const q of o.pts){q.x+=dx;q.y+=dy}}
 else{o.x=X0;o.alt=-Y0-o.h/2;o.drag=1}}
function crtRelease(c){if(c.hold){const o=c.hold.o;HELD.delete(o);if(c.hold.k=='z')o.drag=0}c.hold=null;c.tg=null;c.st=0;c.ct=0}
function crtFinish(c,P){const t=c.hold,o=t.o;HELD.delete(o);
 if(t.k=='e'){if(o.k=='h'&&o.al){blood(P.x,P.y,40);organs(P.x,P.y,6)}if(PC===o)pcStop();rm(o)}
 else if(t.k=='u')o.hp=0;
 else if(t.k=='w'){const i=SW.indexOf(o);if(i>=0)SW.splice(i,1)}
 else{o.drag=0;o.hp=0}
 c.hold=null;c.tg=null;c.st=0;c.cd=60;c.ct=0;snd(70,.6,'sawtooth',.12,.4);
 if(!crtFinish.n){crtFinish.n=1;RX.push({t:'The giant swimmer in space has crushed its first catch in its bare hands. Astronomers are begging everyone to stay away from it.',u:fr+1800})}}
function crtStep(){const alt=-cam.y;
 if(alt>1e7&&fr%3600==0&&R()<PCH.sw/100&&GCR.length<2)crtSpawn();
 for(let i=GCR.length-1;i>=0;i--){const c=GCR[i];
  if(hy(c.x-cam.x,c.y-cam.y)>320000){crtRelease(c);GCR.splice(i,1);continue}
  c.ph+=.05;if(c.cd>0)c.cd--;
  if(c.st==0&&c.cd<=0&&fr%20==(c.id%20)){const S0=cJ(c,.3*GCL,0);c.tg=crtPick(c);if(c.tg&&hy(c.tg.x-S0.x,c.tg.y-S0.y)>1e9)c.tg=null}
  let tg=c.tg;
  if(tg){let ok=true;const o=tg.o;
   if(tg.k=='e')ok=!o.rm&&E.includes(o)&&!!o.p;else if(tg.k=='u')ok=UF.includes(o)&&o.hp>0;else if(tg.k=='w')ok=SW.includes(o)&&o.pts.length>2;else ok=Z.includes(o)&&o.hp>0;
   if(!ok){crtRelease(c);tg=null}
   else if(tg.k=='e'){const q=o.p[1]||o.p[0];tg.x=q.x;tg.y=q.y}else if(tg.k=='u'){tg.x=o.x;tg.y=o.y}else if(tg.k=='w'){const j=Math.min(tg.i,o.pts.length-1);tg.i=j;tg.x=o.pts[j].x;tg.y=o.pts[j].y}else{tg.x=o.x;tg.y=-(o.alt||0)-o.h/2}}
  let S=cJ(c,.3*GCL,0),want=c.wa,sp=6;
  if(tg&&c.st<2){const d=hy(tg.x-S.x,tg.y-S.y);want=Math.atan2(tg.y-c.y,tg.x-c.x);sp=d>6000?11:d>3000?3:.5;
   if(d<6000&&c.st==0){c.st=1;c.gh=hy(c.hd[0].x-tg.x,c.hd[0].y-tg.y)<=hy(c.hd[1].x-tg.x,c.hd[1].y-tg.y)?0:1}}
  else if(c.st==2){sp=1.5;want=c.ang}
  else{if(hy(c.x-cam.x,c.y-cam.y)>90000){c.wa=Math.atan2(cam.y-c.y,cam.x-c.x)}else c.wa+=rr(-.015,.015);want=c.wa}
  let da=want-c.ang;da=Math.atan2(Math.sin(da),Math.cos(da));c.ang+=Math.max(-.02,Math.min(.02,da));
  c.x+=Math.cos(c.ang)*sp;c.y+=Math.sin(c.ang)*sp;
  if(Math.abs(Math.cos(c.ang))>.3)c.f=Math.cos(c.ang)>0?1:-1;
  c.la+=(Math.max(-.8,Math.min(.8,Math.atan2(Math.sin(c.ang),Math.abs(Math.cos(c.ang)))))-c.la)*.05;
  S=cJ(c,.3*GCL,0);const reach=GCL*.31*.97;
  for(let h=0;h<2;h++){let t;const H=c.hd[h];
   if(c.st==0||(c.st==1&&h!=c.gh)){const th=c.ph*.9+h*Math.PI;t=cJ(c,(.3+.3*Math.cos(th))*GCL,.24*Math.sin(th)*GCL)}
   else if(c.st==1)t={x:tg.x,y:tg.y};
   else t=cJ(c,.6*GCL,(h?1:-1)*.045*GCL*(1-.6*Math.min(1,c.ct/110)));
   const dx=t.x-H.x,dy=t.y-H.y,d=hy(dx,dy)||1,m=Math.min(d,c.st==0?1500:700);H.x+=dx/d*m;H.y+=dy/d*m;
   const rx=H.x-S.x,ry=H.y-S.y,rd=hy(rx,ry);if(rd>reach){H.x=S.x+rx/rd*reach;H.y=S.y+ry/rd*reach}}
  if(c.st==1&&tg){const H=c.hd[c.gh];if(hy(H.x-tg.x,H.y-tg.y)<1500){c.st=2;c.ph2=0;c.ct=0;c.hold=tg;HELD.add(tg.o)}}
  if(c.st==2&&c.hold){const P=cJ(c,.6*GCL,0);
   if(c.ph2==0){const Hg=c.hd[c.gh];holdAt(c,Hg.x,Hg.y);if(hy(c.hd[0].x-P.x,c.hd[0].y-P.y)<2500&&hy(c.hd[1].x-P.x,c.hd[1].y-P.y)<2500)c.ph2=1}
   else{c.ct++;holdAt(c,P.x,P.y);
    if(hy(cam.x-P.x,cam.y-P.y)<120000)shake=Math.max(shake,2+c.ct/25);
    if(c.ct%10==0)snd(rr(50,110),.25,'sawtooth',.08,.5);
    const pr=Math.min(1800,10/Math.max(cam.z,.0015));
    if(c.ct%3==0)G.push({x:P.x+rr(-600,600),y:P.y+rr(-600,600),vx:rr(-4,4),vy:rr(-4,4),l:40,k:'f',r:pr*rr(.5,1),c:pk(['#fa0','#f44','#ff8','#b00'])});
    if(c.hold.k=='w'&&c.ct%8==0&&c.hold.o.pts.length>2)c.hold.o.pts.pop();
    if(c.ct>=110)crtFinish(c,P)}}
  if(hy(cam.x-c.x,cam.y-c.y)<100000&&fr%90==0)snd(45,1.2,'sawtooth',.06,.5)}}
function drawCrt(c){const z=cam.z,L=GCL,sc=(u,v)=>{const q=cJ(c,u*L,v*L);return[sx(q.x),sy(q.y)]},m=L*z*1.3,cx=sx(c.x),cy=sy(c.y);
 if(cx<-m||cx>W+m||cy<-m||cy>H+m)return;
 const SK='#000',DK='#000',OL='#000';
 const limb=(a,b,w,col)=>{X.lineCap='round';X.lineJoin='round';X.strokeStyle=OL;X.lineWidth=w+Math.max(2,w*.1);X.beginPath();X.moveTo(a[0],a[1]);X.lineTo(b[0],b[1]);X.stroke();X.strokeStyle=col;X.lineWidth=w;X.stroke()};
 const S=cJ(c,.3*L,0),Sp=[sx(S.x),sy(S.y)],l1=.155*L;
 const arm=(h,col)=>{const H=c.hd[h],dx=H.x-S.x,dy=H.y-S.y,d=Math.min(hy(dx,dy),2*l1*.999)||1,ux=dx/d,uy=dy/d,a=d/2,hh=Math.sqrt(Math.max(0,l1*l1-a*a));let nx=uy,ny=-ux;if(ny>0){nx=-nx;ny=-ny}
  const E1=[sx(S.x+ux*a+nx*hh),sy(S.y+uy*a+ny*hh)],Hp=[sx(H.x),sy(H.y)];limb(Sp,E1,.065*L*z,col);limb(E1,Hp,.055*L*z,col)};
 arm(1,DK);
 const Hp0=sc(.02,0);
 for(let i=0;i<2;i++){const s=Math.sin(c.ph*2+i*Math.PI),kn=sc(-.2,.03*s);limb(Hp0,kn,.075*L*z,i?DK:SK);limb(kn,sc(-.43,.075*Math.sin(c.ph*2+i*Math.PI-.7)),.055*L*z,i?DK:SK)}
 limb(sc(.32,0),Hp0,.125*L*z,SK);limb(sc(.05,0),sc(-.06,0),.13*L*z,'#000');
 arm(0,SK);
 for(let h=1;h>=0;h--){const H=c.hd[h],hp=[sx(H.x),sy(H.y)],r=.05*L*z;X.fillStyle=h?DK:SK;X.strokeStyle=OL;X.lineWidth=Math.max(1.5,r*.12);X.beginPath();X.arc(hp[0],hp[1],r,0,7);X.fill();X.stroke();
  if(c.st>0&&r>3){X.beginPath();for(let k=-1;k<=1;k++){X.moveTo(hp[0]-r*.5,hp[1]+k*r*.35);X.lineTo(hp[0]+r*.5,hp[1]+k*r*.35)}X.stroke()}}
 const hd=sc(.455,-.01),hr=.055*L*z;X.fillStyle=SK;X.strokeStyle=OL;X.lineWidth=Math.max(1.5,hr*.1);X.beginPath();X.arc(hd[0],hd[1],hr,0,7);X.fill();X.stroke();
 const ey=sc(.475,-.02);X.fillStyle='#000';X.beginPath();X.arc(ey[0],ey[1],hr*.22,0,7);X.fill();X.fillStyle='#000';X.beginPath();X.arc(ey[0]+c.f*hr*.06,ey[1],hr*.1,0,7);X.fill();
 const mo=sc(.49,.025);X.strokeStyle=OL;X.lineWidth=Math.max(1,hr*.06);X.beginPath();X.moveTo(mo[0],mo[1]);X.lineTo(mo[0]+c.f*hr*.4,mo[1]+hr*.04);X.stroke()}
{const _sb4=spaceBG;spaceBG=function(){_sb4();if(GCR.length){X.save();X.setTransform(1,0,0,1,0,0);for(const c of GCR)drawCrt(c);X.restore()}}}

/* ---- city bar, drunk people, swerving vehicles ---- */
{const _gcB=genChunk;genChunk=function(c){_gcB(c);const q=mk32(c*104729+55);if(!(c==0||q()<.35))return;
 let bx=c==0?-620:null;if(bx==null){for(let i=0;i<25&&bx==null;i++){const x=c*CH+(q()*3400-1700);if(!Z.some(z=>z.ck===c&&z.t!='Tower'&&Math.abs(z.x-x)<420))bx=x}}
 if(bx==null)return;Z=Z.filter(z=>!(z.ck===c&&z.t=='Tower'&&Math.abs(z.x-bx)<330));
 zadd({t:'Bar',x:bx,s:1,ck:c,w:230,h:120,hp:2200,c:'#7a3b2a'});Z.sort((a,b)=>(a.t=='Tower'?0:1)-(b.t=='Tower'?0:1))}}
{const _dzB=drawZ;drawZ=function(Z0){if(Z0.t!='Bar'){_dzB(Z0);return}
 const k=cam.z,x=sx(Z0.x),y=sy(-zb(Z0)),w=Z0.w,h=Z0.h,r=(a,b,c,d,col)=>{X.fillStyle=col;X.fillRect(x+a*k,y+b*k,c*k,d*k)};
 r(-w/2,-h,w,h,'#7a3b2a');r(-w/2-6,-h-10,w+12,14,'#3a1a12');
 for(let i=0;i<8;i++)r(-w/2+i*(w/8),-h+6,w/8,12,i%2?'#fff':'#c33');
 r(-w/2+14,-h+34,48,34,'#ffd77a');r(w/2-62,-h+34,48,34,'#ffd77a');r(-18,-52,36,52,'#3b2415');
 X.textAlign='center';X.font=Math.max(10,22*k)+'px system-ui';X.fillStyle='#fff';X.fillText('🍺',x,y-(h+14)*k);
 X.font='bold '+Math.max(8,13*k)+'px system-ui';X.fillStyle=(fr>>4)%7?'#ff4fa8':'#733';X.fillText('BAR',x,y-(h-32)*k)}}
{const _dIB=drawIn;drawIn=function(){const z=IB;if(!z||z.t!='Bar'||z.hp<=0||!Z.includes(z)){_dIB();return}
 const c=ic.getContext('2d');c.fillStyle='#2b1a12';c.fillRect(0,0,640,360);c.fillStyle='#4a2d1c';c.fillRect(0,300,640,60);c.fillStyle='#5a3a24';c.fillRect(0,64,640,10);
 for(let i=0;i<14;i++){c.fillStyle=['#3a9','#c93','#a33','#39c'][i%4];c.fillRect(30+i*44,34,12,30)}
 c.fillStyle='#6b4226';c.fillRect(40,252,560,48);c.fillStyle='#8a5a34';c.fillRect(30,244,580,12);
 const ps=z.in.filter(e=>e.k=='h'),n=ps.length;c.textAlign='center';
 ps.forEach((e,i)=>{const row=i>7?1:0,cnt=Math.min(8,n-row*8),x=60+(i%8)*(520/Math.max(cnt,1))+20,y=300-row*70;c.fillStyle=(e.ov&&e.ov.sh)||e.col||'#38c';c.fillRect(x-9,y-50,18,32);c.fillStyle='#f0c6a0';c.beginPath();c.arc(x,y-60,10,0,7);c.fill();c.fillStyle='#345';c.fillRect(x-8,y-18,6,18);c.fillRect(x+2,y-18,6,18);c.font='16px system-ui';c.fillText('🍺',x+16,y-34);c.font='11px system-ui';c.fillStyle='#fff';c.fillText(e.t,x,y+16)});
 itx.textContent='🍺 Bar — '+(n?n+' inside':'nobody inside')}}
{const _enB=enter;enter=function(e,z){_enB(e,z);if(z&&z.t=='Bar'&&e.in===z){if(!(e.it>1e8))e.it=rr(700,1600);say(e,'🍺 Cheers!')}}}
{const _exB=exitZ;exitZ=function(e){const z=e.in;_exB(e);if(z&&z.t=='Bar'&&e.k=='h'&&e.al&&!e.rm&&!e.an&&!e.baby)makeDrunk(e)}}
function makeDrunk(e){e.drn=(fr+rr(3600,7800))|0;e.dfi=R()<PCH.drk/100?1:0;e.dnx=fr+rr(60,240);say(e,pk(['🥴 Whoooa...','*hic* I\'m totally fine','One more for the road!']));
 if(!makeDrunk.n){makeDrunk.n=1;RX.push({t:'Police warn that people leaving the bar are very drunk: they stumble, fall over, start fights and swerve any vehicle they drive.',u:fr+1800})}}
function drunkAI(e){const h=e.p[2];
 if(!(e.stun>0)){const w=Math.sin(fr*.17+e.id*1.3)*1.2+Math.sin(fr*.071+e.id)*.7;e.p[0].x+=w;e.p[1].x+=w*.6}
 if(!e.foe&&!e.go){const n=Math.sin(fr*.03+e.id*2.1)+Math.sin(fr*.077+e.id);e.dir=n>.5?1:n<-.5?-1:0;if(e.dir)e.f=e.dir;e.run=0}
 if(!(e.stun>0)&&R()<.0035){e.stun=rr(50,120)|0;const k=rr(-4,4);for(const q of e.p)q.px-=k;say(e,pk(['🥴 *thud*','Whoa!','The floor attacked me!']))}
 else if(R()<.002)say(e,pk(['*hic*','I love you guys!','I\'m fine, I\'m fine...','Wheee 🍺']));
 if(e.dfi&&!e.foe&&(e.dnx||0)<=fr){e.dnx=fr+rr(240,600);const c=E.filter(o=>o!==e&&o.k=='h'&&o.al&&!o.in&&!o.rm&&!o.an&&!o.baby&&!o.z&&!o.arr&&Math.abs(o.p[2].x-h.x)<1400&&Math.abs(o.p[2].y-h.y)<400);
  if(c.length){const o=pk(c);e.foe=o;if(!o.foe)o.foe=e;e.ft=900;o.ft=900;say(e,pk(['You lookin\' at me?! 👊','Fight me!','I can take you all!']));say(o,pk(['Hey! Back off!','You\'re drunk!','Oh yeah? Bring it!']))}}}
{const _aiB=ai;ai=function(e){_aiB(e);if(e.k!='h'||!e.al||e.rm)return;
 if(e.drn>fr&&!e.in)drunkAI(e);
 else if(MP.city&&e.t=='Human'&&!e.z&&!e.team&&!e.foe&&!e.lab&&!e.sos&&!e.arr&&!e.baby&&!e.hired&&!e.go&&!e.in&&!e.comp&&!(e.stun>0)&&!(e.drn>fr)&&(e.bpc||0)<=fr){
  e.bpc=fr+rr(2400,6000);if(R()<.4){const bar=Z.filter(z=>z.t=='Bar'&&z.hp>0&&Math.abs(z.x-e.p[2].x)<4000).sort((p,q)=>Math.abs(p.x-e.p[2].x)-Math.abs(q.x-e.p[2].x))[0];if(bar){e.go=bar;say(e,'🍻 Heading to the bar!')}}}}}
function drunkStep(){for(const e of E){if(!e.drn||e.rm)continue;if(!e.al||e.drn<=fr){if(e.al&&e.drn<=fr&&!e.in)say(e,pk(['😵‍💫 Ugh... my head','I should stop drinking']));e.drn=0;e.dfi=0}}}
function swerveStep(){for(const z of Z){if(!z.v||z.hp<=0||z.drag||!z.in||!z.in.length||z.t=='Rocket Ship')continue;if(!z.in.some(o=>o.drn>fr))continue;const V=VS[z.t];if(!V||(V.sea&&!MP.w))continue;
 if(z.sx==null)z.sx=rr(0,6.28);z.x+=Math.sin(fr*.1+z.sx)*(V.sp||1)*1.8;if(PC!==z&&fr%20==((z.sx*3)|0)%20&&R()<.4)z.d=-(z.d||1);z.swv=fr}}
{const _dV4=drawV;drawV=function(z){if(!(z.swv>fr-3)){_dV4(z);return}const x=sx(z.x),y=sy(-(z.alt||0));X.save();X.translate(x,y);X.rotate(Math.sin(fr*.1+(z.sx||0))*.1);X.translate(-x,-y);_dV4(z);X.restore()}}

/* ---- main step / draw hooks ---- */
{const _st4=step;step=function(){_st4();if(!st.build){bhStep();crtStep();drunkStep();swerveStep();spaceFix()}
 if(PC){const d=PD.querySelector('[data-k=D]');if(d)d.style.display=((PC.p&&PC.fly)||(!PC.p&&['Helicopter','Airplane','Submarine'].includes(PC.t)))?'':'none'}}}
{const _dr4=draw;draw=function(){_dr4();X.save();X.setTransform(1,0,0,1,0,0);const z=cam.z;
 for(const b of BHL)drawBH(b);
 X.textAlign='center';
 for(const e of E)if(e.drn>fr&&!e.in&&!e.rm&&e.p&&e.al){const h=e.p[0];X.font=(14*z)+'px system-ui';X.fillText('🥴',sx(h.x),sy(h.y)-22*z*(e.sc||1))}
 for(const e of E)if(e.t=='Evil Radio'&&e.ec==3&&!e.rm&&e.p&&e.p[0]){const a=e.p[0],k=(fr%60)/60;X.font=(16*z)+'px system-ui';X.fillStyle='rgba(255,60,60,'+(1-k)+')';X.fillText('♪',sx(a.x+18)+Math.sin(fr*.1)*6*z,sy(a.y-30-k*50))}
 X.restore()}}

/* ---- radio news ---- */
{const _nl4=newsLine;newsLine=function(){let l=null;
 if(BHL.length&&R()<.35)l=pk(['A black hole as big as Jupiter is swallowing everything near it. Astronomers say do not fly closer.','Anything pulled past the edge of the giant black hole simply disappears. Pilots are told to stay away.','Astronomers say giant black holes are rare: only a '+(+PCH.bh.toFixed(2))+'% chance of one forming every minute above five million altitude.']);
 else if(GCR.length&&R()<.35)l=pk(['The pitch-black giant swimmer in space is still out there, grabbing ragdolls, props and vehicles and crushing them in its hands. It leaves UFOs and space worms alone.','A human-shaped creature three times the size of a space worm is swimming laps through space. Nobody wants to be in its way.','The giant swimmer in space is jet black and hard to spot against the stars. Oddly, it ignores UFOs and space worms completely.']);
 else if(E.some(e=>e.drn>fr&&!e.rm)&&R()<.3)l=pk(['Drunk people are stumbling out of the bar, falling over and picking fights. Police ask everyone to give them space.','Drivers leaving the bar are swerving all over the road. Stay off the street if you can.']);
 else if(Z.some(z=>z.t=='Bar')&&R()<.1)l=pk(['The city bar is open and busy tonight. Drink responsibly and do not drive.']);
 else if(!WNEED&&R()<.06)l=pk(['Builders say they no longer need wood to build. Lumberjacks are reportedly offended.']);
 if(l&&l!==RD.last){RD.last=l;return l}return _nl4.apply(this,arguments)}}

/* ---- logs ---- */
{const add=(name,t)=>{const c=LOGS.find(x=>x[0]==name);if(c)c[1].push(t)};
 add('⚙ Settings','Settings now also has: UFOs in space On/Off, Background music On/Off, and "Do builders need wood to build?" Yes/No. All three are remembered.');
 for(const c of LOGS)for(let i=0;i<c[1].length;i++)if(c[1][i].includes('Radio plays three channels'))c[1][i]+=' The news also reports black holes (rare, 10% chance each minute), the all-black space swimmer that ignores UFOs and space worms, drunk people leaving the bar and the no-wood setting. Evil Radio channel 3 plays a song.';
 LOGS.push(['🌌 Deep space, bar & music update',[
 'Background music: a calm generated tune plays while you play, and a slower, spacier one takes over in space. Turn it on or off in Settings. It gets quieter while the evil radio song is playing.',
 'Evil Radio channel 3 (Earthquakes) now shakes constantly and also plays a song while you are near it, with ♪ notes floating above the radio. Change channel or move away and it stops.',
 'Space momentum: above the atmosphere, ragdolls and props keep moving forever with no air drag, until they get near the Moon or a planet. Balloons no longer keep speeding up in space. Flying ragdolls controlled by the Fly syringe still hover on their own.',
 'No wind in space: wind and blizzards only push things and show wind streaks inside the atmosphere.',
 'No cooldown (Settings: Cooldowns) now removes the cooldown from every ragdoll ability: weapons, melee, the Player Ragdoll attack and jump, soldier grenades (capped at about three a second), necromancer rituals, bender spells, Mafia self-heal, the Still Life scream and whale spouts.',
 'Fly syringe: flyers can go down as well as up. When you control a flying ragdoll the ⬇ button shows. Ragdolls on their own wander up and down instead of only hovering near the ground.',
 'Black hole: above 5,000,000 altitude, every 60 seconds there is a 10% chance a black hole the size of Jupiter appears near the camera. It pulls in ragdolls, props, vehicles, UFOs, space worms and the space swimmer, and anything that touches it disappears. It fades away after 1 to 2 minutes. The Player Ragdoll is safe.',
 'Space swimmer: above 10,000,000 altitude, every 60 seconds there is a 20% chance a human-shaped giant spawns, three times the length of a space worm (about 24,000 units). It swims through space, is completely black, ignores UFOs and space worms, grabs ragdolls, props and vehicles, pulls them to its face and crushes them in both hands. Zoom out a long way to see it. It never grabs the Player Ragdoll.',
 'Builders and wood: the Settings button "Do builders need wood to build?" set to No lets builders build forts, cannons, planes and buildings without any wood.',
 'City bar: the City map has a Bar (a few of them as you travel). People walk in for a drink, and everyone who walks out is drunk for 1 to 2 minutes: they stagger, fall over now and then, and each has a 75% chance to start fights with random people nearby. A drunk person in a vehicle makes it swerve and tilt. Double-tap the bar to see who is inside.',
 'Logs fix: this list now rebuilds every time you open it, so newer entries always show.']])}

/* ===== ADD-ON 5: radio voices (built-in voice that works on every device, or device voices) ===== */
let RVON=1,RVM=3,DEVF=0,UNL=0;try{const v=localStorage.getItem('rdVoiceM2');RVM=v==null?3:+v}catch(_){}
const RVN=['Off','Built-in','Device voices','Auto'];
mkT(v=>'🗣 Radio voices: '+RVN[v],()=>RVM,()=>{RVM=[3,0,1,2][RVM];DEVF=0;try{localStorage.setItem('rdVoiceM2',RVM)}catch(_){}stopTTS();toast('Radio voices: '+RVN[RVM])});
function pickVoice(vi,pitch){try{const all=speechSynthesis.getVoices().filter(v=>/^en/i.test(v.lang));if(!all.length)return null;
 const F=/female|zira|samantha|susan|karen|victoria|moira|tessa|fiona|hazel|serena|allison|google us english/i,M=/\bmale\b|david|daniel|alex|mark|fred|george|james|oliver|rishi|aaron/i,
 ls=all.filter(v=>pitch<1?(M.test(v.name)&&!F.test(v.name)):(F.test(v.name)&&!(/\bmale\b/i.test(v.name))));
 return (ls.length?ls:all)[vi%(ls.length?ls.length:all.length)]}catch(_){return null}}
try{if(window.speechSynthesis)speechSynthesis.getVoices()}catch(_){}
addEventListener('pointerdown',()=>{if(RVM>=2)try{speechSynthesis.resume();if(!UNL){UNL=1;speechSynthesis.getVoices();const u=new SpeechSynthesisUtterance(' ');u.volume=0;speechSynthesis.speak(u)}}catch(_){}});
/* device voice: the phone's own speech engine (the most human-sounding option) */
function devSpeak(txt,pitch,vi,rate,cb,tk){let st=0,dn=0;const fail=()=>{if(dn)return;dn=1;try{speechSynthesis.cancel()}catch(_){}cb.fail&&cb.fail()},end=()=>{if(dn)return;dn=1;cb.end&&cb.end()};
 try{if(!window.speechSynthesis||!window.SpeechSynthesisUtterance){fail();return}
  const u=new SpeechSynthesisUtterance(txt);u.lang='en-US';u.pitch=pitch;u.rate=rate||1;u.volume=1;const v=pickVoice(vi,pitch);if(v){u.voice=v;u.lang=v.lang}
  u.onstart=()=>{st=1;DEVF=0;cb.start&&cb.start()};u.onend=end;u.onerror=()=>{st?end():fail()};
  setTimeout(()=>{try{speechSynthesis.speak(u)}catch(_){fail()}},90);
  setTimeout(()=>{if(!st)fail()},3000)}catch(_){fail()}}
mkT(()=>'🔊 Test the radio voice',()=>0,()=>{stopTTS();devSpeak('Hello! This is Ava Lane, testing the radio voice.',1.1,0,1,{start:()=>toast('Your device voice works'),fail:()=>toast('This device has no working speech voice. The radio will use the built-in voice.')})});

/* built-in voice: a little talking synthesizer (vowel formants + consonant hiss), different pitch per speaker */
const BAB={cur:null,to:null},VOW={a:[800,1200],e:[500,1800],i:[300,2300],o:[500,900],u:[350,800],y:[300,2200]};
function babStop(){if(BAB.to){clearTimeout(BAB.to);BAB.to=null}if(BAB.cur&&AC){const g=BAB.cur;BAB.cur=null;try{g.gain.cancelScheduledValues(AC.currentTime);g.gain.setTargetAtTime(0,AC.currentTime,.02);setTimeout(()=>{try{g.disconnect()}catch(_){}},300)}catch(_){}}}
function babble(txt,pitch,done,evil){if(!AC||AC.state=='closed'){setTimeout(done,txt.length*60);return}
 babStop();
 try{const m=AC.createGain();m.gain.value=evil?.55:.45;m.connect(AC.destination);BAB.cur=m;
  const base=Math.max(55,Math.min(300,135*pitch)),nb=AC.createBuffer(1,(AC.sampleRate*.1)|0,AC.sampleRate),nd=nb.getChannelData(0);for(let i=0;i<nd.length;i++)nd[i]=R()*2-1;
  const s=txt.toLowerCase(),q=/\?\s*$/.test(txt);let t=AC.currentTime+.05,tone=1;
  for(let i=0;i<s.length;i++){const ch=s[i],prog=i/s.length;
   if(/[.!?;:]/.test(ch)){t+=.22;tone=1;continue}if(ch==','){t+=.12;continue}if(ch==' '){t+=.05;if(R()<.35)tone=1+rr(-.1,.12);continue}
   const f0=base*tone*(q?1+prog*.25:1-prog*.12);
   if(VOW[ch]){const d=evil?.11:.075,o=AC.createOscillator(),g=AC.createGain(),b1=AC.createBiquadFilter(),b2=AC.createBiquadFilter(),g1=AC.createGain(),g2=AC.createGain(),k=evil?.8:1;
    o.type='sawtooth';o.frequency.setValueAtTime(f0,t);o.frequency.linearRampToValueAtTime(f0*(1+rr(-.05,.05)),t+d);
    b1.type='bandpass';b2.type='bandpass';b1.frequency.value=VOW[ch][0]*k;b2.frequency.value=VOW[ch][1]*k;b1.Q.value=6;b2.Q.value=6;g1.gain.value=1;g2.gain.value=.6;
    o.connect(b1);o.connect(b2);b1.connect(g1);b2.connect(g2);g1.connect(g);g2.connect(g);
    g.gain.setValueAtTime(0,t);g.gain.linearRampToValueAtTime(.9,t+.012);g.gain.linearRampToValueAtTime(.0001,t+d);g.connect(m);o.start(t);o.stop(t+d+.02);t+=d}
   else if(/[a-z]/.test(ch)){const d=.035,n=AC.createBufferSource(),f=AC.createBiquadFilter(),g=AC.createGain();n.buffer=nb;f.type='bandpass';f.frequency.value=/[sfzh]/.test(ch)?5500:/[tkpcxq]/.test(ch)?3000:1200;f.Q.value=1.5;
    n.connect(f);f.connect(g);g.gain.setValueAtTime(.35,t);g.gain.exponentialRampToValueAtTime(.001,t+d);g.connect(m);n.start(t,0,d);t+=d*.8}}
  BAB.to=setTimeout(()=>{BAB.to=null;done()},Math.max(200,(t-AC.currentTime)*1000))}
 catch(_){setTimeout(done,txt.length*60)}}
{const _sT=stopTTS;stopTTS=function(){_sT();babStop()}}
{rdSpeak=function(txt,cap,pitch,vi){
 RD.cap=cap;RD.busy=1;const tk=++RD.tok;
 if(RVM==0){RD.nx=txt.length*4+90;RD.tts=0;return}
 const fin=()=>{if(RD.tok==tk){RD.busy=0;RD.nx=Math.min(RD.nx,45)}};
 if(RVM==1||(RVM==3&&DEVF>=2)){RD.nx=txt.length*5+90;RD.tts=1;babble(txt,pitch,fin);return}
 RD.nx=txt.length*4+120;RD.tts=1;
 devSpeak(txt,pitch,vi,1.02,{end:fin,fail:()=>{if(RD.tok!=tk)return;DEVF++;if(RVM==3){RD.nx=txt.length*5+90;babble(txt,pitch,fin)}else{RD.tts=0;RD.nx=40}}},tk)}}

const EVNm=['Off','Tornados','Lightning','Earthquakes','Meteors','Volcanos'],
EVV=[0,['Tornados. Everywhere. Run.','The wind hungers.'],['Lightning. Hide, little ones.','The sky is angry tonight.'],['The ground is shaking.'],['Meteors. The sky is falling.','Look up. Then look away.'],['The mountains are waking up.','Lava. Lava. Lava.']];
function evTalk(e,tune){if(!RVM||!e.p||!e.p[0])return;if(hy(e.p[0].x-cam.x,e.p[0].y-cam.y)>(W/2)/cam.z+500)return;
 const n=e.ec|0;let t;if(!n)t='The evil radio goes quiet. For now.';else if(tune)t='Channel '+n+'. '+EVNm[n]+'. '+pk(EVV[n]);else if(n!=3)t=pk(EVV[n]);else return;
 stopTTS();RD.tok++;RD.busy=0;
 if(RVM==1||(RVM==3&&DEVF>=2)){babble(t,.4,()=>{},1);return}
 devSpeak(t,.1,0,.75,{fail:()=>{DEVF++;if(RVM==3)babble(t,.4,()=>{},1)}})}
{const _rn5=radioNext;radioNext=function(e){_rn5(e);if(e&&e.t=='Evil Radio'){e._pe=e.et;evTalk(e,true)}}}
{const _st5=step;step=function(){_st5();if(!st.build)for(const e of E){if(e.t!='Evil Radio'||e.rm)continue;if(e.ec>0&&e._pe!=null&&e.et>e._pe)evTalk(e,false);e._pe=e.et}}}
{const add=(name,t)=>{const c=LOGS.find(x=>x[0]==name);if(c)c[1].push(t)};
 add('🌌 Deep space, bar & music update','Radio voices: the radio reads every line out loud. Auto (default) uses your device\'s own speech voices, which sound the most human (a male voice for Rick, female voices for Ava and Maya, and a very deep slow one for the Evil Radio when your device has them), and switches to a built-in synthesized voice if your device cannot speak. The Evil Radio announces its channel when you tune it and says a creepy line with every disaster wave (channel 3 stays quiet so the song can play). Only radios near the camera talk. Voices come from your device, so they sound different on each one.');
 add('⚙ Settings','Radio voices: Auto, Device voices, Built-in or Off. Off keeps the captions and tapping sounds only. 🔊 Test the radio voice speaks a sample and tells you whether your device voice works.')}

{const T=$('top'),bs=Array.from(T.children),per=Math.ceil(bs.length/3);for(let i=0;i<3;i++){const l=document.createElement('div');l.className='lane';for(const b of bs.slice(i*per,(i+1)*per))l.append(b);T.append(l)}}
{const ls=Array.from(document.querySelectorAll('.lane'));let act=null;for(const l of ls){for(const ev of['pointerdown','touchstart','wheel'])l.addEventListener(ev,()=>{act=l},{passive:true});l.addEventListener('scroll',()=>{if(act!==l)return;for(const o of ls)if(o!==l&&Math.abs(o.scrollLeft-l.scrollLeft)>1)o.scrollLeft=l.scrollLeft})}}
ui();

/* ===== ADD-ON 5: spawn amount, health bars, photo button, Santa, Angel, Zombie Outbreak, Blessing, Mini Black Hole ===== */
let MUL=1,HBAR=0,_inMul=0;const _nw={};
const nws=(k,t)=>{if(!_nw[k]){_nw[k]=1;RX.push({t,u:fr+2000})}};
S[0][2].push('Santa','Angel');S[9][2].push('Zombie Outbreak','Blessing','Mini Black Hole');
const near5=(x,y,r,f)=>E.filter(e=>e.k=='h'&&e.al&&!e.rm&&!e.in&&!e.pl&&e.p&&e.p[2]&&hy(e.p[2].x-x,e.p[2].y-y)<r&&f(e));
const spark=(x,y,n,cols)=>{for(let k=0;k<n;k++)G.push({x:x+rr(-40,40),y:y+rr(-50,10),vx:rr(-2,2),vy:rr(-3,-.2),l:60,k:'f',r:5,c:pk(cols)})};
{const _sp=spawn;spawn=function(sl,i,x,y){const n=S[sl]&&S[sl][2][i],fy=Math.min(y,spFl(x,y));
 if(sl==9&&n=='Zombie Outbreak'){snd(80,1.2,'sawtooth',.1,.4);for(let k=0;k<4;k++)zomb(person('Human',x+rr(-60,60),fy-40));for(const h of near5(x,y,700,e=>!e.z&&e.t!='Skinwalker'))if(R()<.45)zomb(h);spark(x,y,40,['#3a3','#6c4','#251']);nws('zo','BREAKING NEWS! A zombie outbreak has begun! Stay inside and do not trust anyone who groans.');return}
 if(sl==9&&n=='Blessing'){snd(900,.8,'sine',.08,1.5);for(const h of near5(x,y,900,()=>true))giveItem(h,'Heal');spark(x,y,60,['#ff8','#fff','#fd2']);nws('bl','A warm golden light has healed everyone nearby. Doctors are calling it a miracle.');return}
 if(sl==9&&n=='Mini Black Hole'){BHL.push({x,y:y-70,r:70,l:1500,m:1500,id:++uid});snd(40,1.5,'sawtooth',.1,.3);nws('mb','A tiny black hole has popped up and is eating everything nearby. Stay back!');return}
 if(sl==0&&(n=='Santa'||n=='Angel')){const e=person(n,x,fy-40);e.n='friendly';e.hp=e.mh=n=='Angel'?250:200;if(n=='Santa'){e.ov={sk:'#f0c6a0',sh:'#d22',pn:'#d22'};e.hair='#fff'}else{e.ov={sk:'#fff',sh:'#fff',pn:'#eef'};e.hair='#fd2';giveItem(e,'Fly')}return}
 if(0&&MUL>1&&!_inMul&&[0,1,2,3,5,6,8].includes(sl)&&!/Player Ragdoll|Titan|Nuke/.test(n)){_inMul=1;try{for(let k=0;k<MUL;k++)_sp(sl,i,x+rr(-MUL*6,MUL*6),y-(sl==0||sl==8?0:k*4))}finally{_inMul=0}return}
 return _sp(sl,i,x,y)}}
{const _s5=step;step=function(){_s5();if(st.build)return;
 for(const e of E){if(e.k!='h'||!e.al||e.rm||e.in||(e.t!='Santa'&&e.t!='Angel'))continue;const h=e.p[2];
  if(e.t=='Santa'&&fr%240==e.id%240){const t=near5(h.x,h.y,600,o=>o!==e&&!o.z)[0];if(t&&giveItem(t,pk(['Heal','Heal','Pistol','Knife','Sword','Shotgun']))){say(e,pk(['Ho ho ho! 🎁','Merry Christmas! 🎅','A gift for you!']));spark(t.p[1].x,t.p[1].y,14,['#e22','#2c4','#fd2']);nws('sa','Santa has been spotted giving out gifts. Please be nice, he has a list.')}}
  if(e.t=='Angel'&&fr%120==e.id%120){const t=near5(h.x,h.y,500,o=>o!==e&&o.hp<o.mh*.9)[0];if(t){giveItem(t,'Heal');say(e,pk(['Be well 😇','Heaven sent!']));nws('an','Angels are flying around healing the wounded. Doctors are thrilled and a little jealous.')}}}}}
{const _dr=draw;draw=function(){_dr();if(!HBAR||T3.on)return;X.save();X.setTransform(1,0,0,1,0,0);
 for(const e of E){if(e.k!='h'||!e.al||e.rm||e.in||!e.p||!e.p[0]||e.mh>9e4)continue;const q=e.p[0],w=Math.max(16,34*(e.sc||1)*cam.z),x=sx(q.x),y=sy(q.y)-Math.max(10,26*(e.sc||1)*cam.z),r=Math.max(0,Math.min(1,e.hp/e.mh));
  if(x<-w||x>W+w||y<-20||y>H+20)continue;X.fillStyle='rgba(0,0,0,.6)';X.fillRect(x-w/2-1,y-1,w+2,6);X.fillStyle=r>.5?'#4c4':r>.25?'#ec3':'#e33';X.fillRect(x-w/2,y,w*r,4)}
 X.restore()}}
mkT(v=>'✖ Spawn amount: x'+v,()=>MUL,()=>{MUL=MUL==1?5:MUL==5?10:MUL==10?25:1});
mkT(v=>'❤ Health bars: '+(v?'On':'Off'),()=>HBAR,()=>{HBAR^=1});
bt('📸 Photo',()=>{draw();const a=document.createElement('a');a.download='ragdoll-sandbox.png';a.href=X.canvas.toDataURL('image/png');a.click();toast('📸 Photo saved')});
LOGS.push(['🎁 Spawn amount, health bars, photos, Santa, Angel & new disasters',[
'Settings: Spawn amount cycles x1, x5, x10 and x25. Each tap spawns that many people, animals, props, guns, liquids or bombs at once (Player Ragdoll, Titan, Nuke, vehicles, disasters and buildings always spawn one).',
'Settings: Health bars On/Off shows a green, yellow or red bar above every living ragdoll and animal. The top bar has a 📸 Photo button that saves the current screen as a PNG.',
'Santa (People): every 4 seconds he gives a nearby ragdoll a gift: a heal, a pistol, a knife, a sword or a shotgun.',
'Angel (People): flies, and every 2 seconds heals the nearest wounded ragdoll within about 500 units.',
'Zombie Outbreak (Disasters): 4 zombies appear and about 45% of the ragdolls within 700 units turn into zombies.',
'Blessing (Disasters): fully heals every ragdoll within 900 units.',
'Mini Black Hole (Disasters): a small black hole that lasts about 25 seconds and pulls in and deletes everything near it. The Player Ragdoll is safe.']]);


/* ===== ADD-ON 6: Wizard, Jester, Meteor Shower, Lightning Storm, Gift Rain, stats panel, heal everyone, remove zombies ===== */
let HUD6=0;const Q6=[];const ix6=(sl,n)=>S[sl][2].indexOf(n);
S[0][2].push('Wizard','Jester');S[9][2].push('Meteor Shower','Lightning Storm','Gift Rain');
{const _sp=spawn;spawn=function(sl,i,x,y){const n=S[sl]&&S[sl][2][i];
 if(sl==0&&(n=='Wizard'||n=='Jester')){const e=person(n,x,Math.min(y,spFl(x,y))-40);e.n='friendly';e.hp=e.mh=250;if(n=='Wizard'){e.ov={sk:'#f0c6a0',sh:'#63c',pn:'#63c'};e.hair='#ccc'}else{e.ov={sk:'#f0c6a0',sh:'#e3a',pn:'#3ae'};e.hair='#e33'}return}
 if(sl==9&&(n=='Meteor Shower'||n=='Lightning Storm'||n=='Gift Rain')){snd(120,1,'sawtooth',.08,.5);
  if(n=='Gift Rain'){nws('gr','Gifts are falling from the sky! Everyone is running outside to catch one.');for(let k=0;k<14;k++)Q6.push({t:fr+k*18,sl:[1,1,4,3][k%4],n:['Pistol','Shotgun','Heal','Crate'][k%4],x:x+rr(-500,500)})}
  else{const m=n=='Meteor Shower';nws(m?'ms':'ls',m?'Meteor shower warning! Rocks are raining down, so stay away from open ground.':'A huge lightning storm has started. Stay away from tall things and from anyone holding a metal sword.');for(let k=0;k<(m?8:10);k++)Q6.push({t:fr+k*(m?25:30),sl:9,n:m?'Meteor':'Lightning',x:x+rr(-600,600)})}
  return}
 return _sp(sl,i,x,y)}}
{const _s6=step;step=function(){_s6();if(st.build)return;
 for(let k=Q6.length-1;k>=0;k--){const q=Q6[k];if(fr>=q.t){Q6.splice(k,1);const i=ix6(q.sl,q.n);if(i>=0){try{spawn(q.sl,i,q.x,q.sl==9?-60:-700)}catch(_){}}}}
 for(const e of E){if(e.k!='h'||!e.al||e.rm||e.in||(e.t!='Wizard'&&e.t!='Jester'))continue;const h=e.p[2];
  if(e.t=='Wizard'&&fr%360==e.id%360){const t=near5(h.x,h.y,900,o=>o!==e&&(o.z||o.t=='Monster'||o.t=='Skinwalker'||o.t=='Shadow'||o.t=='Still Life')&&hy(o.p[2].x-h.x,o.p[2].y-h.y)>180)[0],i=ix6(9,'Lightning');
   if(t&&i>=0){say(e,pk(['Abracadabra! ⚡','Take this!','Begone, foul beast!']));spawn(9,i,t.p[2].x,-60);nws('wz','A wizard is zapping monsters and zombies with lightning. Villagers are asking him to please aim carefully.')}}
  if(e.t=='Jester'&&fr%300==e.id%300){const c=near5(h.x,h.y,400,o=>o!==e);if(c.length){say(e,pk(['Why did the ragdoll cross the road? To get ripped in half!','Knock knock! 🤡','I juggle bombs for a living!']));for(const o of c){say(o,pk(['Ha ha ha!','Good one! 😂','Ha! Do another!']));o.hp=Math.min(o.mh,o.hp+15)}nws('jt','A jester is making crowds laugh so hard they feel better. Scientists say laughter really is good medicine.')}}}
 if(fr%5400==0){const w=E.some(e=>e.t=='Wizard'&&e.al&&!e.rm),j=E.some(e=>e.t=='Jester'&&e.al&&!e.rm);if(w||j)RX.push({t:w&&(!j||R()<.5)?'The town wizard says his lightning only hits monsters. Mostly.':'The town jester is back with a brand new batch of terrible jokes.',u:fr+2000})}}}
{const _dr=draw;draw=function(){_dr();if(!HUD6)return;let a=0,z=0,an=0;for(const e of E){if(e.k!='h'||!e.al||e.rm)continue;if(e.an)an++;else if(e.z)z++;else a++}
 const y0=Math.round(H*.3);X.save();X.setTransform(1,0,0,1,0,0);X.font='bold 14px system-ui';X.textAlign='left';X.fillStyle='rgba(0,0,0,.55)';X.fillRect(8,y0,170,86);X.fillStyle='#fff';
 ['🧍 People alive: '+a,'🧟 Zombies: '+z,'🐾 Animals: '+an,'🚗 Vehicles: '+Z.length].forEach((t,i)=>X.fillText(t,16,y0+22+i*20));X.restore()}}
mkT(v=>'📊 Stats panel: '+(v?'On':'Off'),()=>HUD6,()=>{HUD6^=1});
mkT(()=>'💚 Heal everyone',()=>0,()=>{for(const e of E)if(e.k=='h'&&e.al&&!e.rm){e.hp=e.mh;e.burn=0;e.stun=0}toast('💚 Everyone healed')});
mkT(()=>'🧹 Remove zombies',()=>0,()=>{for(const e of[...E])if(e.k=='h'&&e.z&&!e.rm)rm(e);toast('🧹 Zombies removed')});
LOGS.push(['🧙 Wizard, Jester, storms, gift rain & stats panel',[
'Wizard (People): every 6 seconds he zaps the nearest monster, zombie, Skinwalker, Shadow or Still Life within about 900 units with lightning, as long as it is at least 180 units away from him.',
'Jester (People): every 5 seconds he tells a joke. Everyone within about 400 units laughs and heals 15 HP.',
'Meteor Shower (Disasters): 8 meteors fall over about 3 seconds across a 1,200 unit wide area. Lightning Storm: 10 lightning strikes over about 5 seconds across the same width.',
'Gift Rain (Disasters): 14 pistols, shotguns, heal syringes and crates drop from the sky over about 4 seconds.',
'Settings: Stats panel shows how many people, zombies, animals and vehicles there are. Heal everyone fully heals every living ragdoll. Remove zombies deletes all zombies.',
'Radio: the news now covers the wizard, the jester, storms, meteor showers, gift rain, and also Santa, Angels, zombie outbreaks, blessings and mini black holes.']]);

/* ===== ADD-ON 7: bar/building double-tap fix, living interiors, new items, trampoline, properties editor ===== */
(function(){
var LBE=[],LBZ=[],BS=S.findIndex(a=>a[1]=='Buildings'),EXC=['Beast','Cannon','Robot','Sentry','Car'];
/* ---- 1. double-tap a building (the first tap used to spawn a ragdoll that the second tap grabbed) ---- */
{const _s=spawn;spawn=function(sl,i,x,y){const nE=E.length,nZ=Z.length,t0=LT,r=_s.apply(this,arguments);if(LB&&LT!==t0){LBE=E.slice(nE);LBZ=Z.slice(nZ)}else{LBE=[];LBZ=[]}return r}}
C.addEventListener('pointerdown',e=>{if(e.button!=0||st.build||T3.on||DEL||DRG||!LB||Date.now()-LT>450)return;
 const x=wx(e.clientX),y=wy(e.clientY),b=Z.find(q=>!q.v&&!q.an&&!EXC.includes(q.t)&&Math.abs(x-q.x)<q.w/2&&-y>zb(q)-6&&-y<zb(q)+q.h);
 if(!b||b!==LB)return;const g=grab(x,y);if(g&&!LBE.includes(g.e))return;
 e.stopImmediatePropagation();e.preventDefault();
 for(const q of LBE)rm(q);for(const q of LBZ){const k=Z.indexOf(q);if(k>=0)Z.splice(k,1)}
 LBE=[];LBZ=[];LB=null;IB=b;IV.style.display='flex';drawIn()},true);
/* ---- 2. living building interiors ---- */
var ICO={Bar:'🍺',House:'🏠',Hospital:'🏥',Police:'🚓',Tower:'🏢',School:'🏫',Shop:'🛒',Cinema:'🎬',Gym:'🏋️','Fire Station':'🚒',Base:'🪖',Fort:'🏰'},
FUR={Bar:[[90,'🍺'],[210,'🍻'],[330,'🪑'],[470,'🎱']],House:[[110,'🛋️'],[300,'🍽️'],[520,'🛏️']],Hospital:[[100,'🛏️'],[300,'🛏️'],[500,'🩺']],Police:[[110,'🗄️'],[300,'☕'],[500,'🔒']],School:[[100,'📚'],[250,'📝'],[410,'✏️'],[540,'🎒']],Shop:[[100,'🛒'],[240,'🥫'],[380,'🍎'],[520,'💳']],Cinema:[[110,'🍿'],[300,'🎬'],[500,'🥤']],Gym:[[100,'🏋️'],[250,'🚴'],[420,'🥊'],[560,'🏃']],'Fire Station':[[110,'🚒'],[320,'🧯'],[520,'🪜']],Tower:[[150,'💼'],[330,'🖥️'],[500,'☕']]},
FD=[[150,'🪑'],[320,'📦'],[500,'🪑']],CHAT=['Nice day!','Seen the news?','Hey there!','No way!','Careful out there','Wanna hang out?','Heard a rumor...','Long day...'],
ACT=[['💬','Nice day!'],['👋','Hey!'],['🤝','Deal!'],['😂','Haha!'],['😠','Back off!'],['🤗','Aww'],['🎉','Party!'],['🥊','Fight me!']];
function simIn(){const z=IB;if(!z||!Z.includes(z))return;const ps=z.in.filter(e=>e.k=='h'&&!e.rm),fu=FUR[z.t]||FD;
 for(const e of ps){const s=e.iv||(e.iv={x:rr(60,580),y:rr(290,335),tx:rr(60,580),ty:rr(290,335),ph:rr(0,6),wt:rr(0,30),at:0,ac:'',bub:'',fu:'',fa:1});
  if(s.at>0){s.at--;if(!s.at){s.ac='';s.bub=''}}
  if(s.wt>0){s.wt--;continue}if(s.at>0)continue;
  const dx=s.tx-s.x,dy=s.ty-s.y,d=hy(dx,dy);
  if(d<4){s.wt=rr(15,70)|0;if(s.fu){s.ac=s.fu;s.at=rr(70,150)|0;s.fu=''}
   if(R()<.45){const f=pk(fu);s.tx=f[0]+rr(-14,14);s.ty=rr(300,335);s.fu=f[1]}else{s.tx=rr(50,590);s.ty=rr(290,338)}}
  else{s.x+=dx/d*1.2;s.y+=dy/d*.6;s.fa=dx>0?1:-1;s.ph+=.4}}
 for(let i=0;i<ps.length;i++)for(let j=i+1;j<ps.length;j++){const a=ps[i].iv,b=ps[j].iv;if(!a||!b||a.at>0||b.at>0)continue;
  if(Math.abs(a.x-b.x)<42&&Math.abs(a.y-b.y)<22&&R()<.06){const k=pk(ACT);a.ac=k[0];b.ac=pk(ACT)[0];a.at=b.at=rr(60,110)|0;a.bub=k[1];a.fa=b.x>a.x?1:-1;b.fa=-a.fa;
   if(k[0]=='😠'||k[0]=='🥊'){b.bub='Oh yeah?';a.x-=10;b.x+=10}else b.bub=pk(CHAT)}}}
{const _d=drawIn;drawIn=function(){const z=IB;if(!z||z.hp<=0||!Z.includes(z)){_d();return}
 const real=z.in;z.in=[];try{_d()}finally{z.in=real}
 const c=ic.getContext('2d'),ps=real.filter(e=>e.k=='h'&&!e.rm),fu=FUR[z.t]||FD;
 c.textAlign='center';c.textBaseline='alphabetic';c.font='30px system-ui';for(const f of fu)c.fillText(f[1],f[0],290);
 ps.slice().sort((a,b)=>(a.iv?a.iv.y:0)-(b.iv?b.iv.y:0)).forEach(e=>{const s=e.iv;if(!s)return;const k=.75+(s.y-280)/190,x=s.x,y=s.y,w=Math.sin(s.ph)*7*k,wk=s.at>0?0:1;
  c.lineCap='round';c.lineWidth=5*k;c.strokeStyle='#345';c.beginPath();c.moveTo(x,y-28*k);c.lineTo(x-w*wk-4*k,y);c.moveTo(x,y-28*k);c.lineTo(x+w*wk+4*k,y);c.stroke();
  c.strokeStyle=(e.ov&&e.ov.sh)||e.col||'#38c';c.lineWidth=11*k;c.beginPath();c.moveTo(x,y-30*k);c.lineTo(x,y-52*k);c.stroke();
  const a=s.at>0&&s.ac?-1:Math.sin(s.ph+3)*8*wk;c.lineWidth=4*k;c.strokeStyle='#f0c6a0';c.beginPath();c.moveTo(x,y-50*k);c.lineTo(x+s.fa*(8+Math.abs(a))*k,y-38*k+a*k);c.moveTo(x,y-50*k);c.lineTo(x-s.fa*8*k,y-38*k-a*k);c.stroke();
  c.fillStyle='#f0c6a0';c.beginPath();c.arc(x,y-62*k,9*k,0,7);c.fill();c.fillStyle=e.hair||'#432';c.beginPath();c.arc(x,y-65*k,9*k,Math.PI,0);c.fill();
  c.fillStyle='#fff';c.font=Math.round(10*k+2)+'px system-ui';c.fillText(e.t,x,y+12);
  if(s.at>0&&s.ac){c.font=Math.round(20*k)+'px system-ui';c.fillText(s.ac,x,y-78*k);if(s.bub){const t=s.bub;c.font='11px system-ui';const w2=c.measureText(t).width+10;c.fillStyle='#fffe';c.fillRect(x-w2/2,y-112*k,w2,16);c.fillStyle='#222';c.fillText(t,x,y-100*k)}}});
 itx.textContent=(ICO[z.t]||'🏢')+' '+z.t+' — '+(ps.length?ps.length+' inside':'nobody inside')}}
setInterval(()=>{if(IB&&IV.style.display!='none'){simIn();drawIn()}},50);
/* ---- 3. new items ---- */
var BLD={Bar:{w:230,h:120,hp:2200,c:'#7a3b2a'},School:{w:280,h:150,hp:2000,c:'#b5651d',ic:'🏫'},Shop:{w:240,h:110,hp:1500,c:'#2f8f6b',ic:'🛒'},Cinema:{w:260,h:140,hp:1800,c:'#6a3d8f',ic:'🎬'},Gym:{w:240,h:120,hp:1800,c:'#3a6ea5',ic:'🏋️'},'Fire Station':{w:280,h:140,hp:2200,c:'#b02a2a',ic:'🚒'}},
NV=['Bus','Motorbike','Fire Truck','Monster Truck'];
window.SYX={Sleep:'#58f',Poison:'#7b2','Fire Proof':'#f93','Mega Health':'#f0f',Cleanse:'#0fe'};
window.LQX={Oil:'#1a1a1a','Healing Water':'#ff8fb3','Ice Water':'#aef'};
Object.assign(VS,{Bus:{w:380,h:110,hp:900,sp:3},Motorbike:{w:110,h:60,hp:150,sp:7},'Fire Truck':{w:340,h:115,hp:800,sp:3.6},'Monster Truck':{w:300,h:160,hp:2600,sp:3}});
Object.assign(AN,{Wolf:{hp:250,sc:1.1,ws:.6,cs:1.1,rng:60,c:35,d:22,sight:900},Bear:{hp:700,sc:2.2,ws:.4,cs:.85,rng:80,c:55,d:45,sight:700},Gorilla:{hp:500,sc:1.6,ws:.5,cs:.95,rng:60,c:45,d:30,sight:700},Elephant:{hp:1800,sc:4,ws:.35,cs:.7,rng:110,c:70,d:60,sight:500},Dog:{hp:90,sc:.7,ws:.55,cs:.95},Cat:{hp:50,sc:.55,ws:.5,cs:.9}});
Object.assign(LNA,{Wolf:['Awoo!','Grr...'],Bear:['Roar!','Grrr'],Gorilla:['Hoo hoo!','Ooh ooh!'],Elephant:['Pwaaaa!','Toot!'],Dog:['Woof!','Bark!'],Cat:['Meow','Purr...']});
var AX={Wolf:'🐺',Bear:'🐻',Gorilla:'🦍',Elephant:'🐘',Dog:'🐕',Cat:'🐈'};
NPR.Trampoline=[16,'',0];
S[3][2].push('Trampoline');S[4][2].push('Sleep','Poison','Fire Proof','Mega Health','Cleanse');S[5][2].push('Oil','Honey','Healing Water','Ice Water');
S[7][2].push(...NV);S[8][2].push(...Object.keys(AX));if(BS>=0)S[BS][2].push(...Object.keys(BLD).filter(k=>!S[BS][2].includes(k)));
{const _g=giveItem;giveItem=function(h,n){
 if(n=='Sleep'){if(!h.al||h.in)return 0;h.stun=900;say(h,'💤 Zzz...');return 1}
 if(n=='Poison'){if(!h.al||h.in)return 0;h.poi=600;say(h,'🤢 I feel sick...');return 1}
 if(n=='Fire Proof'){if(!h.al)return 0;h.fpf=1;h.burn=0;say(h,'🧯 Fire cannot hurt me!');return 1}
 if(n=='Mega Health'){if(!h.al)return 0;h.mh*=3;h.hp=h.mh;say(h,'💪 I feel huge!');return 1}
 if(n=='Cleanse'){if(!h.al)return 0;h.burn=0;h.stun=0;h.poi=0;say(h,'✨ All clean');return 1}
 return _g.apply(this,arguments)}}
{const _s=spawn;spawn=function(sl,i,x,y){const n=S[sl]&&S[sl][2][i];
 if(sl==BS&&BLD[n]&&y>SP0&&!DEL&&!TRM&&!PM&&!DRG){snd(600,.05,'sine',.04,1.5);const b=BLD[n];zadd({t:n,x:st.build?Math.round(x/20)*20:x,s:1,w:b.w,h:b.h,hp:b.hp,c:b.c});RX.push({t:'Town news: a new '+n+' has opened. Residents are heading over to take a look.',u:fr+1800});return}
 const nL=L.length,r=_s.apply(this,arguments);if(sl==5&&n=='Honey')for(const q of L.slice(nL)){q.t='Slime';q.hc=1}return r}}
{const _o=drawO;drawO=function(e){if(e.k=='o'&&e.t=='Trampoline'&&e.p&&e.p[0]){const a=e.p[0],k=cam.z,x=sx(a.x),y=sy(a.y-14);X.fillStyle='#222';X.fillRect(x-76*k,y,5*k,32*k);X.fillRect(x+71*k,y,5*k,32*k);X.fillStyle='#999';for(let i=-3;i<=3;i++)X.fillRect(x+i*22*k-k,y+4*k,2*k,10*k);X.fillStyle='#2b6cd8';X.fillRect(x-82*k,y-4*k,164*k,8*k);X.fillStyle='#ffd24a';X.fillRect(x-82*k,y-4*k,164*k,2*k);return}_o(e)}}
{const _d=draw;draw=function(){_d();if(T3.on)return;X.textAlign='center';X.textBaseline='middle';for(const e of E){const q=0;if(!q||!e.an||e.rm||e.in||!e.p||!e.p[2])continue;const h=e.p[2],s=e.sc*e.s;X.globalAlpha=e.al?1:.45;X.font=Math.max(10,64*s*cam.z)+'px system-ui';X.fillStyle='#000';X.fillText(q,sx(h.x),sy(h.y-6*s))}X.globalAlpha=1;X.textBaseline='alphabetic'}}
{const _z=drawZ;drawZ=function(Z0){const B=BLD[Z0.t],V=Z0.v&&NV.includes(Z0.t);if(!V&&!(B&&Z0.t!='Bar')){_z(Z0);return}
 const k=cam.z,x=sx(Z0.x),w=Z0.w,h=Z0.h,y=sy(-(V?(Z0.alt||0):zb(Z0))),col=Z0.c||(B&&B.c)||'#c33',r=(a,b,c,d,cl)=>{X.fillStyle=cl;X.fillRect(x+a*k,y+b*k,c*k,d*k)};X.textAlign='center';
 if(V){const t=Z0.t,bike=t=='Motorbike',wr=t=='Monster Truck'?h*.3:h*.17;r(-w/2,-h*.7,w,h*.45,t=='Fire Truck'?'#c22':t=='Bus'?'#e8b800':col);
  if(!bike){for(let i=0;i<(t=='Bus'?6:3);i++)r(-w/2+w*.08+i*(w*(t=='Bus'?.15:.2)),-h*.62,w*.1,h*.2,'#bde');r(-w/2,-h*.28,w,h*.05,'#0006')}
  X.fillStyle='#111';for(const wx_ of bike?[-.32,.32]:[-.3,.3]){X.beginPath();X.arc(x+wx_*w*k,y-wr*k,wr*k,0,7);X.fill()}
  X.font=Math.max(10,h*.55*k)+'px system-ui';X.fillStyle='#000';X.fillText(t=='Bus'?'🚌':t=='Motorbike'?'🏍️':t=='Fire Truck'?'🚒':'🛻',x,y-(h*.78)*k);return}
 r(-w/2,-h,w,h,col);r(-w/2-6,-h-10,w+12,14,'#222');for(let i=0;i<8;i++)r(-w/2+i*(w/8),-h+6,w/8,10,i%2?'#fff':'#0004');
 r(-w/2+14,-h+34,44,32,'#ffd77a');r(w/2-58,-h+34,44,32,'#ffd77a');r(-17,-48,34,48,'#2b1a10');
 X.font=Math.max(10,26*k)+'px system-ui';X.fillStyle='#fff';X.fillText(B.ic||'🏢',x,y-(h+16)*k);X.font='bold '+Math.max(8,12*k)+'px system-ui';X.fillText(Z0.t.toUpperCase(),x,y-(h-28)*k)}}
{const _st=step;step=function(){_st();if(st.build)return;
 for(const e of E){if(e.k!='h'||e.rm||!e.p)continue;if(e.poi>0){e.poi--;if(fr%8==0&&e.al)dmg(e,2)}if(e.fpf&&e.burn)e.burn=0}
 for(const t of E){if(t.t!='Trampoline'||t.rm||!t.p||!t.p[0])continue;const a=t.p[0];a.px=a.x;a.py=a.y;let bn=0;
  for(const e of E){if(e===t||e.rm||!e.p||e.in)continue;for(const p of e.p){const vy=p.y-p.py;if(vy>-.6&&Math.abs(p.x-a.x)<84&&p.y>a.y-36&&p.y<a.y+4){p.py=p.y+Math.min(38,Math.max(0,vy)*1.5+22);bn=1}}}
  if(bn&&fr%6==0)snd(300,.15,'sine',.05,2)}
 if(fr%150==0)for(const z of Z){if(!BLD[z.t]||z.t=='Bar'&&!z.city||z.hp<=0||z.in.length>7)continue;const h=E.find(e=>e.k=='h'&&e.al&&!e.rm&&!e.in&&!e.an&&!e.go&&!e.pl&&e.p&&e.p[2]&&Math.abs(e.p[2].x-z.x)<2500&&R()<.3);if(h){h.go=z;say(h,'Heading to the '+z.t)}}
 if(fr%4)return;const kx=(x,y)=>((x/16|0)+4000)*9000+((y/16|0)+4000),H=new Set(),I=new Set(),O=[];
 for(const q of L){if(q.t=='Healing Water')H.add(kx(q.x,q.y));else if(q.t=='Ice Water')I.add(kx(q.x,q.y));else if(q.t=='Oil')O.push(q)}
 if(H.size||I.size)for(const e of E){if(e.k!='h'||e.rm||!e.p)continue;for(const p of e.p){const k=kx(p.x,p.y);if(H.has(k)){if(e.al){e.hp=Math.min(e.mh,e.hp+2);e.burn=0}break}if(I.has(k)){e.stun=Math.max(e.stun||0,45);e.burn=0;break}}}
 if(O.length){const F=new Set();for(const q of L)if(q.t=='Lava')F.add(kx(q.x,q.y));for(const e of E)if(e.burn>0&&e.p)for(const p of e.p)F.add(kx(p.x,p.y));
  if(F.size)for(const q of O){const a=(q.x/16|0)+4000,b=(q.y/16|0)+4000;let hit=0;for(let i=-1;i<2&&!hit;i++)for(let j=-1;j<2;j++)if(F.has((a+i)*9000+b+j)){hit=1;break}if(hit){q.t='Lava';q.l=Math.max(q.l||0,300)}}}}}
/* ---- 4. double-tap -> Properties editor ---- */
var PP=document.createElement('div');PP.style.cssText='position:fixed;z-index:26;display:none;flex-direction:column;gap:6px;min-width:220px;max-width:92vw;background:var(--pn);color:var(--fg);padding:10px;border:1px solid var(--bd);border-radius:10px;font:12px system-ui;left:50%;top:50%;transform:translate(-50%,-50%);touch-action:auto;box-shadow:0 8px 30px #0006';PP.style.maxHeight='65vh';PP.style.boxSizing='border-box';PP.className='tvs';document.body.append(PP);window.PPEL=PP;
C.addEventListener('pointerdown',()=>{PP.style.display='none'},true);
function propPanel(t){PP.innerHTML='';const h=!!t.p,bld=!h&&!t.v&&!t.an,mk=(tag,txt)=>{const o=document.createElement(tag);if(txt)o.textContent=txt;return o};
 PP.append(mk('b','⚙ '+(h?(t.an?'🐾 ':'👤 '):t.v?'🚗 ':'🏢 ')+t.t+' properties'));
 const row=(l,min,max,step,get,set)=>{const w=mk('label'),sp=mk('span'),i=mk('input');w.style.cssText='display:flex;gap:8px;align-items:center;justify-content:space-between';i.type='range';i.min=min;i.max=max;i.step=step;i.style.width='130px';i.value=get();const u=()=>sp.textContent=l+': '+(+i.value).toFixed(step<1?2:0);u();i.oninput=()=>{set(+i.value);u()};w.append(sp,i);PP.append(w)},
 btn=(l,f)=>{const b=mk('button',l);b.onclick=f;PP.append(b)},
 col=(l,get,set)=>{const w=mk('label'),i=mk('input');w.style.cssText='display:flex;gap:8px;align-items:center;justify-content:space-between';i.type='color';try{i.value=get()}catch(_){}i.oninput=()=>set(i.value);w.append(mk('span',l),i);PP.append(w)};
 if(h){row('Health',1,Math.max(3000,t.mh*2),1,()=>t.mh,v=>{t.mh=v;t.hp=v});row('Size',.3,25,.05,()=>t.s,v=>{t.s=v});
  col('Shirt colour',()=>(t.ov&&t.ov.sh&&t.ov.sh.length==7?t.ov.sh:'#3388cc'),v=>{t.ov=Object.assign({sk:'#f0c6a0',pn:'#334455'},t.ov||{},{sh:v})});
  btn('♾ Immortal: '+(t.imm?'On':'Off'),()=>{t.imm=t.imm?0:1;if(t.imm)t.hp=t.mh;propPanel(t)});btn('🪽 Give wings',()=>giveItem(t,'Fly'));btn('💖 Heal fully',()=>{t.hp=t.mh});btn('🗑 Delete',()=>{rm(t);PP.style.display='none'})}
 else{t.bw=t.bw||t.w;t.bh=t.bh||t.h;row('Health',1,Math.max(6000,t.mh*2),1,()=>t.mh,v=>{t.mh=v;t.hp=v});row('Size',.4,3,.05,()=>t.w/t.bw,v=>{window.SIZE(t,v*t.bw/t.w)});
  col('Colour',()=>(t.c&&t.c.length==7?t.c:'#cc3333'),v=>{t.c=v});btn('🔧 Repair',()=>{t.hp=t.mh});
  btn('🗑 Delete',()=>{const k=Z.indexOf(t);if(k>=0)Z.splice(k,1);if(IB===t){IB=null;IV.style.display='none'}PP.style.display='none'})}
 btn('✖ Close',()=>{PP.style.display='none'});PP.style.display='flex';if(window.PPE)window.PPE(t)}window.PPOPEN=propPanel;
{const _f=fmenu;fmenu=function(t,x,y){_f(t,x,y);const b=document.createElement('button');b.textContent='⚙ Properties';b.onclick=()=>{fm.style.display='none';propPanel(t)};fm.append(b)}}
{const pb=document.createElement('button');pb.textContent='⚙ Properties';pb.style.cssText='position:fixed;top:calc(env(safe-area-inset-top,0px) + 8px);left:8px;z-index:21;padding:10px 16px;font-size:16px;background:#456;color:#fff;border:0;border-radius:8px';pb.onclick=()=>{if(IB)propPanel(IB)};IV.append(pb)}
LOGS.push(['🛠 Bar fix, living buildings, new items & properties',[
'Bar fix: double-tapping the Bar (or any building) now goes inside every time. The first tap used to spawn a ragdoll on the spot and the second tap grabbed it. Now the second tap removes what the first tap dropped and opens the building.',
'Inside a building you now watch its people walk around, use the furniture (beds, shelves, bar drinks, popcorn...), chat, wave, shake hands, laugh, argue and square up to each other.',
'Double-tap a ragdoll, animal or vehicle and the menu has ⚙ Properties: health, size, shirt colour, immortal, wings, heal and delete. Inside a building tap ⚙ Properties at the top left for its health, size and colour.',
'New syringes: Sleep (knocked out for 15 seconds), Poison (slow damage), Fire Proof, Mega Health (3x max health) and Cleanse. New liquids: Oil (spreads fire from lava or burning people), Honey (sticky like slime), Healing Water and Ice Water (freezes people for a moment).',
'New animals: Wolf, Bear, Gorilla, Elephant, Dog and Cat. New vehicles: Bus, Motorbike, Fire Truck and Monster Truck. New buildings you can place: Bar, School, Shop, Cinema, Gym and Fire Station. Townspeople visit them on their own.',
'Trampoline (Props slot): anything that falls on it is launched back up. Stack ragdolls, balls and crates on it.']]);
})();

/* ===== ADD-ON 8: adjustable chances (Settings > Chances) ===== */
(function(){
const CD={bh:10,sw:20,wm:15,met:5,date:5,brk:.5,preg:10,drk:75,wx:50,dis:20,sch:50};
const CL=[
['🕳 Black hole spawn (every 60s above 5M altitude)','bh'],
['🌊 Space swimmer spawn (every 60s above 10M)','sw'],
['🪱 Space worm spawn (every 30s above 1M)','wm'],
['☄ Meteor falls (every 30s)','met'],
['💘 Dating (nearby boy and girl)','date'],
['💔 Couple breakup','brk'],
['🤰 Pregnancy (per house visit)','preg'],
['🥴 Drunk person starts fights','drk'],
['🌦 Bad weather (each 2 min change)','wx'],
['🌪 Weather disaster (when weather changes)','dis'],
['🏫 Kid goes to school (decided at birth)','sch']];
try{const s=JSON.parse(localStorage.getItem('rdChances')||'{}');for(const k in CD)if(typeof s[k]=='number'&&isFinite(s[k]))PCH[k]=Math.max(0,Math.min(100,s[k]))}catch(_){}
const sv=()=>{try{localStorage.setItem('rdChances',JSON.stringify(PCH))}catch(_){}};
const fm=v=>(+(+v).toFixed(2))+'%';
const box=document.createElement('div');box.style.cssText='display:none;flex-direction:column;gap:6px';
const ups=[];
for(const[lab,k]of CL){const l=document.createElement('label'),sp=document.createElement('span'),i=document.createElement('input');
 l.style.cssText='display:flex;flex-direction:column;gap:2px';i.type='range';i.min=0;i.max=100;i.step=.1;i.style.width='100%';
 const u=()=>{i.value=PCH[k];sp.textContent=lab+': '+fm(PCH[k])};
 i.oninput=()=>{PCH[k]=+i.value;sp.textContent=lab+': '+fm(PCH[k]);sv()};u();ups.push(u);l.append(sp,i);box.append(l)}
const rb=document.createElement('button');rb.textContent='↺ Reset all chances';rb.onclick=()=>{Object.assign(PCH,CD);ups.forEach(f=>f());sv();toast('Chances reset to default')};box.append(rb);
let open=0;
mkT(v=>'🎲 Chances '+(v?'▾':'▸'),()=>open,()=>{open^=1;box.style.display=open?'flex':'none'});
stP.append(box);
LOGS.push(['🎲 Adjustable chances',[
'Settings > 🎲 Chances opens sliders from 0% to 100% (steps of 0.1%) for: black hole spawn, space swimmer spawn, space worm spawn, meteors, dating, couple breakup, pregnancy per house visit, drunk people starting fights, bad weather, and weather disasters. Your values are remembered next time you open the game.',
'The timing stays the same (for example a black hole is still rolled once every 60 seconds above 5,000,000 altitude), only the chance of each roll changes. 0% turns it off and 100% makes it happen every roll.',
'Defaults: black hole 10%, space swimmer 20%, space worm 15%, meteor 5%, dating 5%, breakup 0.5%, pregnancy 10%, drunk fights 75%, bad weather 50%, weather disaster 20%, kid goes to school 50%. Other log entries list these default numbers. Reset all chances puts them back.']]);
})();

/* ===== ADD-ON 9: tap mode, bloodlines, 0.5s touch wait, school ===== */
(function(){
/* ---- 0.5 second touch wait after double-tapping a ragdoll or object; tap mode ---- */
let LK=0,LTAP={t:0,x:0,y:0},TP=null,TAPM=0;
try{localStorage.removeItem('rdTap')}catch(_){}
const zy=z=>z.v?(z.alt||0):zb(z);
const hitAt=(x,y)=>{try{if(grab(x,y))return 1;return !!Z.find(z=>Math.abs(x-z.x)<z.w/2&&-y>=zy(z)-6&&-y<=zy(z)+z.h+6)}catch(_){return 0}};
const tools=()=>{try{return !!(DEL||DRG||PM||TRM||FZM||RPM||st.build||st.pause)}catch(_){return 0}};
addEventListener('pointerdown',e=>{
 if(Date.now()<LK){e.stopImmediatePropagation();e.preventDefault();TP=null;return}
 if(e.target!==C)return;
 if(!e.isPrimary||e.button!=0){TP=null;return}
 const n=Date.now(),x=e.clientX,y=e.clientY;let h=0;try{h=hitAt(wx(x),wy(y))}catch(_){}
 if(h&&n-LTAP.t<400&&Math.hypot(x-LTAP.x,y-LTAP.y)<40){LK=n+500;LTAP={t:0,x:0,y:0};TP=null;return}
 LTAP=h?{t:n,x,y}:{t:0,x:0,y:0};
 TP=(TAPM&&!h&&!tools())?{id:e.pointerId,x,y,t:n}:null},true);
addEventListener('click',e=>{if(Date.now()<LK){e.stopImmediatePropagation();e.preventDefault()}},true);
addEventListener('pointerup',e=>{
 if(!TP||e.pointerId!==TP.id)return;const p=TP;TP=null;
 if(Date.now()>=LK&&Date.now()-p.t<450&&Math.hypot(e.clientX-p.x,e.clientY-p.y)<14&&!tools()){
  let x,y;T3.gnd=1;try{x=wx(e.clientX);y=wy(e.clientY)}finally{T3.gnd=0}
  spawnTap(sel[0],sel[1],x,y)}},true);
addEventListener('pointercancel',()=>{TP=null},true);


/* ---- bloodlines (double-tap a ragdoll > 🩸 Bloodline) ---- */
const bp=document.createElement('div');bp.style.cssText='position:fixed;z-index:23;left:50%;top:calc(env(safe-area-inset-top,0px) + 56px);transform:translateX(-50%);width:min(92vw,340px);max-height:70vh;overflow:auto;display:none;flex-direction:column;gap:4px;background:var(--pn);color:var(--fg);padding:10px;border:1px solid var(--bd);border-radius:10px;font:13px system-ui';document.body.append(bp);
addEventListener('pointerdown',e=>{if(!bp.contains(e.target))bp.style.display='none'},true);
const alive=o=>!!(o&&o.al&&!o.rm&&E.includes(o));
const lab=o=>{if(!o)return '❔ unknown';const g=o.g=='f'?'👩':o.g=='m'?'👨':'🧍',s=o.baby?(o.g=='f'?'girl':o.g=='m'?'boy':'kid'):'adult';
 return (o.baby?'👶':g)+' '+(o.t||'Human')+' #'+(o.id||'?')+' ('+s+')'+(o.baby&&o.sch!=null?(o.sch?' 🏫':' 🚫🏫'):o.noSch?' 🚫🏫':o.edu>0?' 🎓':'')+(alive(o)?'':' ☠ gone')};
const kidsOf=o=>E.filter(c=>c!==o&&(c.mom===o||c.dad===o));
function showBL(t){bp.innerHTML='';
 const add=(txt,css)=>{const d=document.createElement('div');d.textContent=txt;if(css)d.style.cssText=css;bp.append(d)},hd=txt=>add(txt,'font-weight:bold;opacity:.8;margin-top:6px');
 const m=t.mom,d=t.dad;
 add('🩸 Bloodline','font-size:16px;font-weight:bold');add(lab(t),'font-weight:bold');
 hd('Parents');add('Mother: '+(m?lab(m):'unknown'));add('Father: '+(d?lab(d):'unknown'));
 const gp=[];for(const p of[m,d])if(p)for(const q of[p.mom,p.dad])if(q)gp.push(q);
 if(gp.length){hd('Grandparents');gp.forEach(q=>add(lab(q)))}
 hd('Partner');add(t.pt?lab(t.pt):'none');
 const sib=E.filter(o=>o!==t&&((m&&o.mom===m)||(d&&o.dad===d)));
 if(sib.length){hd('Siblings');sib.forEach(o=>add(lab(o)))}
 const ch=kidsOf(t);hd('Children');if(ch.length)ch.forEach(o=>add(lab(o)));else add('none');
 const gc=[];for(const c of ch)for(const k of kidsOf(c))gc.push(k);
 if(gc.length){hd('Grandchildren');gc.forEach(o=>add(lab(o)))}
 if(!m&&!d&&!ch.length&&!t.pt)add('No known relatives yet. Families start when a couple has a baby.','opacity:.7;margin-top:6px');
 const x=document.createElement('button');x.textContent='Close';x.onclick=()=>{bp.style.display='none'};bp.append(x);bp.style.display='flex'}
{const _f=fmenu;fmenu=function(t,x,y){_f(t,x,y);if(t&&t.k=='h'&&t.p&&!t.an){const b=document.createElement('button');b.textContent='🩸 Bloodline';b.onclick=()=>{fm.style.display='none';showBL(t)};fm.append(b)}}}

/* ---- school: kids arrive in the morning and leave in the afternoon ---- */
let NDAY=-1,NOUT=-1;
{const _en=enter;enter=function(e,z){_en(e,z);if(e&&z&&z.t=='School'&&e.baby&&e.schGo){e.schIn=1;e.schGo=0;e.it=1e9}}}
{const _ex=exitZ;exitZ=function(e){const z=e&&e.in;_ex(e);if(e&&e.schIn&&z&&z.t=='School'){e.schIn=0;e.days=(e.days||0)+1;say(e,'🏠 School is over!')}}}
function schoolStep(){if(fr%20)return;const d=(fr%9600)/9600,day=(fr/9600)|0;
 for(const e of E){if(e.k!='h'||!e.baby||!e.al||e.rm)continue;
  if(e.sch===undefined)e.sch=R()<PCH.sch/100?1:0;
  if(!e.sch)continue;
  if(e.in){if(e.schIn){if(d>=.32){e.it=0;if(NOUT!==day){NOUT=day;RX.push({t:'School is out! Kids are heading home after a day of learning.',u:fr+1800})}}
    else{e.lrn=(e.lrn||0)+1;if(R()<.03)say(e,pk(['📚 I am learning!','✏️ 2 + 2 = 4','🔤 A, B, C...','🌍 Geography is fun!']))}}continue}
  if(e.schIn)e.schIn=0;
  if(d<.2&&e.schDay!==day&&!e.go&&!e.foe&&!e.lab&&!(e.stun>0)){const h=e.p[2],z=Z.filter(q=>q.t=='School'&&q.hp>0&&!q.v&&Math.abs(q.x-h.x)<6000).sort((a,b)=>Math.abs(a.x-h.x)-Math.abs(b.x-h.x))[0];e.schDay=day;
   if(z){e.go=z;e.schGo=1;say(e,'🎒 Off to school!');if(NDAY!==day){NDAY=day;RX.push({t:'Good morning! Kids are walking to school with their backpacks.',u:fr+1800})}}}}}
{const _p=pregnancy;pregnancy=function(){_p();schoolStep()}}

LOGS.push(['👆 Tap mode, bloodlines, touch wait & school',[
'Tap mode (Settings): pick an item in the bottom bar, then just tap the world to place it, with no dragging. Tapping a ragdoll, animal, vehicle or building still grabs or selects it instead of placing, and dragging the screen still pans. Switch it off to go back to dragging items from the bar. It is remembered next time.',
'Bloodlines: double-tap a ragdoll and press 🩸 Bloodline to see its mother, father, grandparents, partner, siblings, children and grandchildren. Families are tracked from babies born in the game, so people spawned from the bar start with no relatives until they have a baby. 🏫 means the kid goes to school, 🚫🏫 means they do not, 🎓 means an adult who finished school days.',
'Touch wait: after you double-tap a ragdoll or object, every tap is ignored for half a second (0.5 s) so the second tap cannot grab, drop or hit something by accident.',
'School: each baby has a 50% chance (changeable in Settings > Chances) of going to school, decided at birth. In the morning (the first fifth of each day) those kids walk to the nearest School building within about 6,000 units and go inside. In the afternoon they come out and learn nothing more until the next morning. You need a School (Buildings slot); the City map now has one in the start area and about a 25% chance of one in other sections.',
'No school, no job: a kid who did not go to school grows up unable to be hired at the job buildings. People who were spawned as adults are not affected.',
'Radio: the news mentions kids walking to school in the morning and school letting out.']]);
})();


/* ===== ADD-ON 9: tap mode, save settings, leg style, building fires, jobs & economy, hunger / boredom / friends ===== */
(function(){
const DAY=9600,KEY='rdSettings';
let TAPM=0,LEGA=0,NEEDS=1,SHOWB=1,lastDay=Math.floor(fr/DAY);
const NT=['Human','Doctor','Builder','Soldier','Police','Paramedic','BombSquad'];
const isP=e=>!!e&&e.k=='h'&&!!e.p&&!e.an&&!e.z&&!e.rm&&!e.baby&&NT.includes(e.t);
const gv=n=>{try{return !!eval(n)}catch(_){return false}};
const dist=(a,x)=>Math.abs(a.x-x);
const nearest=(list,x)=>list.sort((a,b)=>dist(a,x)-dist(b,x))[0];
const say2=(e,t)=>{if(e&&e.p)say(e,t)};
const msg=t=>{try{if(typeof toast=='function')toast(t)}catch(_){}};
const nw=e=>Math.round(cashOf(e)+(e.eq||0));
function ini(e){if(e.hun==null)e.hun=rr(55,100);if(e.bor==null)e.bor=rr(40,100);if(typeof e.fri=='number'){e.frc=e.fri;e.fri=0}if(!e.fri)e.fri=[];if(!e.tkc)e.tkc={};if(e.eq==null)e.eq=0;if(e.cash==null)e.cash=0}
const idle=e=>e.al&&!e.in&&!e.foe&&!e.go&&!e.lab&&!e.sos&&!e.arr&&!e.team&&!(e.stun>0)&&!e.comp&&!e.duty&&!e.pl&&!(e.cv&&e.cv.on);
const okB=z=>z&&z.hp>0&&!z.fire&&Z.includes(z);


/* ---------- city: gyms + no overlapping buildings ---------- */
function resolveChunk(c){const x0=c*CH,lim=1750,placed=[];
 for(const z of Z.filter(z=>z.ck===c&&z.city&&z.t!='Tower'&&z.w)){
  const ok=x=>placed.every(p=>Math.abs(p.x-x)>=(p.w+z.w)/2+40);
  if(!ok(z.x)){let nx=null;for(let d=20;d<=3500&&nx==null;d+=20)for(const sg_ of[1,-1]){const x=z.x+sg_*d;if(Math.abs(x-x0)<=lim&&ok(x)){nx=x;break}}
   if(nx==null){const i=Z.indexOf(z);if(i>=0)Z.splice(i,1);continue}z.x=nx;z.pad=hill(nx)}
  placed.push(z)}
 Z=Z.filter(t=>!(t.ck===c&&t.t=='Tower'&&placed.some(p=>Math.abs(p.x-t.x)<(p.w+t.w)/2+20)))}
{const _gc=genChunk;genChunk=function(c){_gc(c);const q=mk32(c*30011+7),gx=c==0?-300:c==1?300:c==-1?-600:(q()<.3?(q()*3000-1500):null);
 if(gx!=null)zadd({t:'Gym',x:c*CH+gx,s:1,ck:c,w:240,h:120,hp:1800,c:'#3a6ea5',ic:'🏋️'});
 resolveChunk(c);Z.sort((a,b)=>(a.t=='Tower'?0:1)-(b.t=='Tower'?0:1))}}

/* ---------- settings: save / load ---------- */
const getSet=()=>({FLAT,WXON,DNON,NOSHK,NOTD,NOCH,RCOL,STICK,LEGA,NEEDS,SHOWB,LOADR});
function loadSet(){try{const s=JSON.parse(localStorage.getItem(KEY)||'null');if(!s)return;
 if('FLAT'in s)FLAT=s.FLAT?1:0;if('WXON'in s)WXON=s.WXON?1:0;if('DNON'in s)DNON=s.DNON?1:0;if('NOSHK'in s)NOSHK=s.NOSHK?1:0;if('NOTD'in s)NOTD=s.NOTD?1:0;if('NOCH'in s)NOCH=s.NOCH?1:0;if('RCOL'in s)RCOL=s.RCOL?1:0;if('STICK'in s)STICK=s.STICK?1:0;
 if(typeof s.LOADR=='number'&&isFinite(s.LOADR))LOADR=Math.max(5000,Math.min(2e6,s.LOADR));if('LEGA'in s)LEGA=[1,2].includes(s.LEGA)?s.LEGA:0;if('NEEDS'in s)NEEDS=s.NEEDS?1:0;if('SHOWB'in s)SHOWB=s.SHOWB?1:0;
 if(FLAT)fixGround();if(!WXON)setW('clear');if(NOTD)CR.length=0;for(const f of TUPD)f()}catch(_){}}
loadSet();
function askSave(){const ov=document.createElement('div');ov.style.cssText='position:fixed;inset:0;z-index:40;display:flex;align-items:center;justify-content:center;background:#0008;touch-action:auto';
 const c=document.createElement('div');c.style.cssText='background:#1b2230;color:#eef4fa;border:1px solid #567;border-radius:12px;padding:16px;width:min(280px,86vw);text-align:center;font:14px system-ui,sans-serif;box-shadow:0 10px 40px #0007';
 const t=document.createElement('div');t.textContent='💾 Do you want to save your settings?';t.style.cssText='font-weight:bold;margin-bottom:6px';
 const s=document.createElement('div');s.textContent='They will be restored the next time you open the game.';s.style.cssText='font-size:12px;opacity:.8;margin-bottom:12px';
 const r=document.createElement('div');r.style.cssText='display:flex;gap:8px;justify-content:center';
 const yes=document.createElement('button'),no=document.createElement('button');yes.textContent='✅ Yes, save';no.textContent='❌ No';
 for(const b of[yes,no])b.style.cssText='padding:10px 14px;font:600 14px system-ui,sans-serif;touch-action:manipulation';
 const close=()=>ov.remove();no.onclick=close;
 yes.onclick=()=>{let ok=1;try{localStorage.setItem(KEY,JSON.stringify(getSet()))}catch(_){ok=0}t.textContent=ok?'✅ Settings saved!':'⚠ Could not save settings here';s.textContent=ok?'':'Storage is blocked in this browser.';r.remove();setTimeout(close,1200)};
 r.append(yes,no);c.append(t,s,r);ov.append(c);ov.onclick=e=>{if(e.target===ov)close()};document.body.append(ov)}
{const b=document.createElement('button');b.textContent='💾 Save settings';b.onclick=askSave;b.id='rdSaveBtn';stP.append(b)}
{const rb=document.createElement('button');rb.id='rdResetBtn';let armed=0,tm=0;const lab=()=>rb.textContent=armed?'\u26a0 Tap again to reset everything':'🔄 Reset settings';
 rb.onclick=()=>{if(!armed){armed=1;lab();tm=setTimeout(()=>{armed=0;lab()},3000);return}clearTimeout(tm);armed=0;
  FLAT=0;WXON=1;DNON=1;NOSHK=0;NOTD=0;NOCH=0;RCOL=1;STICK=1;LEGA=0;NEEDS=1;SHOWB=1;LOADR=8000;Object.assign(PCH,{bh:10,sw:20,wm:15,met:5,date:5,brk:.5,preg:10,drk:75,wx:50,dis:20,sch:50});
  try{localStorage.removeItem(KEY)}catch(_){}fixGround();for(const f of TUPD)f();rb.textContent='\u2705 Settings reset';setTimeout(lab,1500)};lab();stP.append(rb)}
mkT(v=>'🦶 Stick feet to ground when idle: '+(v?'On':'Off'),()=>STICK,()=>{STICK^=1});
mkT(v=>'🦵 Legs: '+(['Ragdoll','Animated','Wheel spin'][v]||'Ragdoll'),()=>LEGA,()=>{LEGA=(LEGA+1)%3});
mkT(v=>'🍔 Hunger, boredom & starving: '+(v?'On':'Off'),()=>NEEDS,()=>{NEEDS^=1});
mkT(v=>'📊 Bars & net worth labels: '+(v?'On':'Off'),()=>SHOWB,()=>{SHOWB^=1});
for(const f of TUPD)f();
{const w=document.createElement('div');w.style.cssText='display:flex;flex-direction:column;gap:2px;padding:2px 4px';const lb=document.createElement('div'),sl=document.createElement('input');
 sl.type='range';sl.min=0;sl.max=1000;sl.step=1;sl.style.width='170px';
 const fmt=v=>v>=1e6?(Math.round(v/1e5)/10)+' million':v.toLocaleString();
 const val=()=>5000*Math.pow(400,sl.value/1000);
 const show=()=>{lb.textContent='🌍 Load radius: '+fmt(LOADR)+' units'};
 sl.value=Math.round(Math.log(Math.max(5000,Math.min(2e6,LOADR))/5000)/Math.log(400)*1000);
 sl.oninput=()=>{LOADR=Math.max(5000,Math.min(2e6,Math.round(val()/100)*100));show()};
 TUPD.push(()=>{show();sl.value=Math.round(Math.log(Math.max(5000,Math.min(2e6,LOADR))/5000)/Math.log(400)*1000)});show();w.append(lb,sl);stP.append(w)}

/* ---------- tap mode (top bar): no placing, double-tap only ---------- */
const bTap=document.createElement('button');
function setTap(v){TAPM=v?1:0;bTap.textContent='👆 Tap mode: '+(TAPM?'On':'Off');bTap.classList.toggle('on',!!TAPM);if(TAPM){if(gv('DEL'))bDel.click();if(gv('DRG'))bDrag.click();if(gv('PM'))setPM(0);if(gv('FZM')||gv('RPM'))setMode(gv('FZM')?1:2)}}
bTap.onclick=()=>setTap(!TAPM);bTap.textContent='👆 Tap mode: Off';bP.after(bTap);
{const _sp=spawn;spawn=function(sl,i,x,y){
 if(!TAPM)return _sp.apply(this,arguments);
 const b=Z.find(q=>!q.v&&!q.an&&!['Beast','Cannon','Robot','Sentry','Car'].includes(q.t)&&Math.abs(x-q.x)<q.w/2&&-y>zb(q)-6&&-y<zb(q)+q.h);
 if(b){const n=Date.now();if(LB===b&&n-LT<450){LB=null;IB=b;IV.style.display='flex';drawIn();return}LB=b;LT=n}else LB=null}}
{const _st=step;step=function(){if(TAPM){gd2=null;pour=0;if(gz){gz.z.drag=0;gz=null}if(gv('DEL')||gv('DRG')||gv('PM')||gv('FZM')||gv('RPM'))setTap(0)}_st()}}

/* ---------- job buildings you can place anywhere ---------- */
const JP={'Builder Jobs':'b','Army Jobs':'s','Police Jobs':'p','Fire Dept Jobs':'f','Medical Jobs':'d','Hotline Support':'h'};
{const bi=S.findIndex(a=>a[1]=='Buildings');if(bi>=0)for(const k in JP)if(!S[bi][2].includes(k))S[bi][2].push(k);
 const _sp=spawn;spawn=function(sl,i,x,y){const n=S[sl]&&S[sl][2][i];
  if(sl==bi&&JP[n]&&y>SP0&&!gv('DEL')&&!gv('TRM')&&!gv('PM')&&!gv('DRG')){snd(600,.05,'sine',.04,1.5);const k=JP[n],o=zadd({t:'Jobs',jk:k,x:st.build?Math.round(x/20)*20:x,s:1,w:200,h:120,hp:2500,c:JOBS[k].c});o.city=0;RX.push({t:'Town news: a new '+JOBS[k].n.toLowerCase()+' office is now hiring.',u:fr+1800});return}
  return _sp.apply(this,arguments)}}

/* ---------- animated / ragdoll legs ---------- */
{const _dp=drawP;drawP=function(e){
 if(LEGA==2){/* wheel spin legs: spin around the hip like vehicle wheels */
  if(!e.al||e.an||e.k!='h'||e.stun>0||e.comp||e.in||e.sit||!e.p||e.p.length<11||!e.c||!e.c[6]||!e.c[7]||!e.dir||Math.abs(e.sp||0)<.05)return _dp(e);
  const p=e.p,hip=p[2],L1=e.c[6][2],L2=e.c[7][2],Rr=(L1+L2)*.85,sv=[7,8,9,10].map(i=>[p[i].x,p[i].y]);
  e.wa=(e.wa||0)+(e.sp||0)/Rr;
  try{for(let i=0;i<2;i++){const a=e.wa+i*Math.PI,fx=hip.x+Math.sin(a)*Rr,fy=hip.y+Math.cos(a)*Rr,t=L1/(L1+L2);
    p[7+i*2].x=hip.x+(fx-hip.x)*t;p[7+i*2].y=hip.y+(fy-hip.y)*t;p[8+i*2].x=fx;p[8+i*2].y=fy}
   _dp(e)}finally{for(let i=0;i<4;i++){p[7+i].x=sv[i][0];p[7+i].y=sv[i][1]}}return}
 if(LEGA!=1||!e.al||e.an||e.k!='h'||e.stun>0||e.comp||e.in||e.sit||e.t=='Skinwalker'||!e.p||e.p.length<11||!e.c||!e.c[6]||!e.c[7])return _dp(e);
 const p=e.p,hip=p[2],L1=e.c[6][2],L2=e.c[7][2],r=p[8].r,gl=e.gl||0,fyMax=Math.max(p[8].y,p[10].y);
 if(fyMax<gl-r-14||fyMax>gl+30)return _dp(e);
 const v=Math.abs(e.sp||0),mv=!!e.dir&&v>.05,k=mv?Math.min(1,.4+v*.45):0,dd=mv?sg(e.sp):(e.f||1),sc=Math.min(e.sc*e.s||1,2),
  sv=[7,8,9,10].map(i=>[p[i].x,p[i].y]),reach=L1+L2-.5;
 try{for(let i=0;i<2;i++){
   const ph=e.ph+i*Math.PI,sn=Math.sin(ph),cs=Math.cos(ph),sw=Math.max(0,cs),
    fx=mv?hip.x+dd*sn*(L1+L2)*.36*k*(i?1:1):hip.x+(i?7:-7)*sc,
    gy=Math.max(gl-r-18,Math.min(gl-r+4,-surf(fx,e)-r)),
    fy=gy-(mv?Math.pow(sw,.75)*(5+7*k)*sc:0);
   let dx=fx-hip.x,dy=fy-hip.y,d=Math.hypot(dx,dy)||1;if(d>reach){dx*=reach/d;dy*=reach/d;d=reach}
   const ux=dx/d,uy=dy/d,a=(d*d+L1*L1-L2*L2)/(2*d),h=Math.sqrt(Math.max(0,L1*L1-a*a)),sg2=dd||1;
   let px_=uy,py_=-ux;if(px_*sg2<0){px_=-px_;py_=-py_}
   p[7+i*2].x=hip.x+ux*a+px_*h;p[7+i*2].y=hip.y+uy*a+py_*h;p[8+i*2].x=hip.x+dx;p[8+i*2].y=hip.y+dy}
  _dp(e)}finally{for(let i=0;i<4;i++){p[7+i].x=sv[i][0];p[7+i].y=sv[i][1]}}}}

/* ---------- pay (every in-game day) and property (every 3 in-game days) ---------- */
const SAL={Soldier:120,Builder:100,Police:60,Doctor:100,Paramedic:80,BombSquad:80};
const sal=e=>e.jr=='F'?70:e.jr=='H'?55:(SAL[e.t]??(e.role=='s'?120:e.role=='b'?100:60));
function payDay(){RX.push({t:'Payday! Workers across town have just been paid for the day.',u:fr+1500});for(const e of E)if(e.k=='h'&&e.al&&!e.rm&&!e.an&&!e.z&&hasJob(e)){const s=sal(e);e.cash=cashOf(e)+s;if(!e.in&&R()<.4)say(e,'💵 Payday! +$'+s)}}
function propDay(d){for(const e of E){const h=e.hm;if(!h)continue;
 const rel=(m)=>{if(h.z.own)h.z.own=h.z.own.filter(o=>o!==e);e.hm=0;e.eq=0;if(m&&e.al)say(e,m)};
 if(!e.al||e.rm){rel();continue}
 if(!Z.includes(h.z)||h.z.hp<=0){rel('💥 My '+h.k.toLowerCase()+' was destroyed!');continue}
 if(d>=h.due){if(cashOf(e)>=h.price){e.cash-=h.price;e.eq=(e.eq||0)+h.price;h.due+=3;if(!e.in&&R()<.5)say(e,'🏠 Paid $'+h.price+' for my '+h.k.toLowerCase())}else rel('😢 I could not pay, lost my '+h.k.toLowerCase())}}}
function tryBuy(e){const c=cashOf(e);if(c<65)return;const want=(c>=115&&R()<.5)?'House':'Tower',cap=want=='House'?1:4,price=want=='House'?100:50,x=e.p[2].x;
 const zs=Z.filter(z=>z.t==want&&okB(z)&&!z.v&&(z.own||[]).filter(o=>!o.rm&&o.al).length<cap&&dist(z,x)<3500);const z=nearest(zs,x);if(!z)return;
 e.cash-=price;e.eq=price;(z.own||(z.own=[])).push(e);e.hm={z,k:want,price,due:Math.floor(fr/DAY)+3};say(e,want=='House'?'🏠 I bought a house! ($100 every 3 days)':'🏢 I bought a tower apartment! ($50 every 3 days)');snd(780,.2,'sine',.05,1.4)}

/* ---------- friends ---------- */
const CH1=['Nice weather!','How was your day?','Seen the news?','Wanna hang out?','Long day...','Heard a rumor...'],CH2=['Pretty good!','Ha, same here','No way!','Sounds fun','Tell me about it','Totally'];
function chat(e,o){if(isWorker(e)||isWorker(o))return;e.tkcd=o.tkcd=fr+rr(900,1500);ini(e);ini(o);e.bor=Math.min(100,e.bor+8);o.bor=Math.min(100,o.bor+8);
 const n=(e.tkc[o.id]||0)+1;e.tkc[o.id]=n;o.tkc[e.id]=n;window.startCvX(e,o);
 if(n>=4&&!e.fri.includes(o.id)&&e.fri.length<6&&o.fri.length<6){e.fri.push(o.id);o.fri.push(e.id);if(e.cv)e.cv.fr=1}}

/* ---------- building fires ---------- */
const FEX=['Beast','Cannon','Robot','Sentry','Car','Digger','Base'],INC=[],WP=[];SV_ARR.push(['INC',()=>INC]);
const isB=z=>!z.v&&!z.an&&z.w&&z.hp>0&&!z.pc&&!z.mfp&&!FEX.includes(z.t);
function ignite(z){z.fire={l:100,h0:z.hp,t:fr,called:0,disp:0,inc:null};
 for(const e of [...z.in])if(e.k=='h'){exitZ(e);say(e,'🔥 Fire! Run!')}
 RX.push({t:'Breaking news: a '+(z.t=='Jobs'?'job office':z.t.toLowerCase())+' has caught fire!',u:fr+1800});snd(300,.4,'sawtooth',.06,.5)}
function callers(z){return E.filter(e=>e.k=='h'&&e.al&&!e.rm&&!e.in&&!e.an&&!e.z&&e.p&&Math.abs(e.p[2].x-z.x)<900&&!MON(e))}
function mkFF(n){n.hired=1;n.jr='F';n.ov={sh:'#c0392b',pn:'#3a2a1a'};n.cash=n.cash||0}
function mkTruck(x,dest,drv){const c={t:'Fire Truck',v:1,an:0,x,w:340,h:115,hp:800,mh:800,in:[],c:'#c22',d:sg(dest-x)||1,cd:0,a:0,cdw:0,s:1,ph:0,tt:0,tg:null,alt:hgt(x),ta:0,drag:1,pc:1,dest,dr:drv,born:fr,ffT:1};Z.push(c);snd(500,.5,'square',.05,1.4);return c}
function dispatch(z){const s=nearest(Z.filter(q=>q.t=='Fire Station'&&okB(q)),z.x);
 if(!s){if(!z.fire.nost){z.fire.nost=1;for(const c of callers(z).slice(0,2))say(c,'😰 There is no fire station!')}z.fire.disp=fr+600;return}
 let crew=E.filter(e=>e.jr=='F'&&e.al&&!e.rm&&e.in===s&&!e.duty);
 while(crew.length<2){const n=person('Human',s.x,-hgt(s.x)-40);mkFF(n);n.st=s;enter(n,s);n.it=1e9;crew.push(n)}
 crew=crew.slice(0,3);const tr=mkTruck(s.x,z.x,crew[0]),inc={z,s,crew,tk:tr,ph:'go',t0:fr};
 for(const c of crew){exitZ(c);c.duty=inc;enter(c,tr);c.it=1e9;say(c,'🚒 To the fire!')}
 INC.push(inc);z.fire.inc=inc}
function purge(inc){const z=inc.z;for(const c of inc.crew){if(c.in){c.in.in=(c.in.in||[]).filter(o=>o!==c);c.in=0}c.duty=0;rm(c)}inc.crew=[];if(z&&z.fire){z.fire.inc=null;z.fire.disp=fr+300}endInc(inc)}
function endInc(inc){const i=INC.indexOf(inc);if(i>=0)INC.splice(i,1);for(const c of inc.crew){c.duty=0}if(inc.z&&inc.z.fire)inc.z.fire.inc=null;
 const k=Z.indexOf(inc.tk);if(k>=0){for(const o of inc.tk.in)o.in=0;inc.tk.in=[];Z.splice(k,1)}}
function fireStep(){
 if(fr%SPM==0&&!st.build)for(const z of Z)if(isB(z)&&!z.fire&&R()<.0001)ignite(z);
 for(const z of [...Z]){const f=z.fire;if(!f)continue;
  if(z.hp<=0||!Z.includes(z)){z.fire=null;if(f.inc)f.inc.z=null;continue}
  z.hp-=f.h0/(SPM*3);
  if(!f.called&&fr%60==0){const cs=callers(z);if(cs.length){for(const c of cs.slice(0,2))say(c,'📞 Fire! Calling the fire department!');f.called=fr;const ops=E.some(e=>e.jr=='H'&&e.al&&!e.rm);f.disp=fr+(ops?60:150)}}
  if(f.called&&!f.inc&&fr>=f.disp)dispatch(z)}
 for(const inc of [...INC]){if(fr-inc.t0>=Math.round(SPM/2)){purge(inc);continue}const z=inc.z,tr=inc.tk,crew=inc.crew=inc.crew.filter(c=>c.al&&!c.rm);
  const burning=z&&z.fire&&Z.includes(z);
  if(!crew.length){endInc(inc);continue}
  if(inc.ph=='go'){if(tr.park){for(const c of crew)if(c.in===tr)exitZ(c);inc.ph=burning?'fight':'back';if(!burning)startBack(inc)}else if(!burning){startBack(inc)}}
  else if(inc.ph=='fight'){tr.pk=fr;tr.park=1;if(!burning){startBack(inc);continue}
   let spr=0;for(const c of crew){if(c.in)continue;const h=c.p[2],dx=z.x-h.x;if(Math.abs(dx)>z.w/2+120)continue;spr++;
    if(fr%3==0){const q=c.p[4]||c.p[2];WP.push({x:q.x,y:q.y,vx:sg(dx)*rr(4,7),vy:rr(-5,-2),l:40})}}
   z.fire.l-=spr*.1;if(z.fire.l<=0){say(crew[0],'🧯 Fire is out!');RX.push({t:'Firefighters have put out the fire at the '+(z.t=='Jobs'?'job office':z.t.toLowerCase())+'.',u:fr+1800});z.fire=null;startBack(inc)}}
  else if(inc.ph=='wait'){tr.pk=fr;tr.park=1}
  else if(inc.ph=='back'){tr.pk=fr;if(tr.park&&!tr.ffGo){}
   if(tr.park&&inc.back){for(const c of crew){if(c.in===tr)exitZ(c);if(Z.includes(inc.s)&&inc.s.hp>0&&!inc.s.fire){enter(c,inc.s);c.it=1e9}}endInc(inc)}}}
 for(let i=WP.length-1;i>=0;i--){const w=WP[i];w.x+=w.vx;w.y+=w.vy;w.vy+=.35;if(--w.l<=0)WP.splice(i,1)}}
function startBack(inc){inc.ph='wait';inc.tk.pk=fr;return;const tr=inc.tk,drv=inc.crew.find(c=>c.al&&!c.rm);if(!drv){endInc(inc);return}
 for(const c of inc.crew){if(c.in!==tr){enter(c,tr);c.it=1e9}}
 inc.ph='back';inc.back=1;tr.dr=drv;tr.park=0;tr.dest=inc.s.x;tr.d=sg(inc.s.x-tr.x)||tr.d;tr.pk=fr}

/* ---------- hunger, boredom, friends, houses ---------- */
function buyFood(e,z){e.shp=0;const cost=pk([10,15]),c=cashOf(e);if(c>=cost||c>=10){const p=c>=cost?cost:10;e.cash=c-p;e.hun=100;e.hz=null;e.starve=0;say(e,'🛒 Bought groceries (-$'+p+')');e.it=rr(200,400)}else say(e,'💸 I cannot afford groceries')}
function watch(e,z){e.cin=0;if(cashOf(e)>=10){e.cash-=10;e.bor=100;say(e,'🎟 Ticket bought (-$10). Movie time!');e.it=rr(900,1500)}else say(e,'💸 I cannot afford a ticket')}
function decide(e){
 const x=e.p[2].x;
 if(e.hun<=0&&!e.shp&&idle(e)){const sh=nearest(Z.filter(z=>z.t=='Shop'&&okB(z)),x);
  if(!sh){if(!(e.nsc>fr)){e.nsc=fr+900;say(e,'🛒 There is no store!')}}
  else if(cashOf(e)>=10){e.shp=1;e.go=sh;say(e,'🍞 Hungry! Off to the store')}
  else if(!(e.nsc>fr)){e.nsc=fr+900;say(e,'😩 Hungry and broke...')}}
 else if(e.shp&&e.hun>0)e.shp=0;
 else if(e.shp&&!e.in&&!e.go&&!e.foe){const sh=nearest(Z.filter(z=>z.t=='Shop'&&okB(z)),x);if(sh&&e.al)e.go=sh;else e.shp=0}
 if(e.bor<=0&&!e.cin&&idle(e)&&!e.shp){
  const ci=cashOf(e)>=10?nearest(Z.filter(z=>z.t=='Cinema'&&okB(z)),x):null;
  const fr_=isWorker(e)?null:E.find(o=>e.fri.includes(o.id)&&isP(o)&&!isWorker(o)&&o.al&&idle(o)&&!o.ply&&!o.cin&&!o.shp);
  const opts=[];if(ci)opts.push('c');if(fr_)opts.push('f');
  if(opts.length){const o=pk(opts);if(o=='c'){e.cin=1;e.go=ci;say(e,'🎟 So bored... off to the cinema!')}else{e.ply={f:fr_,until:fr+1500};fr_.ply={f:e,until:fr+1500};say(e,'🥱 Bored! Let us play!');say(fr_,'😄 Sure!')}}
  else if(!(e.nbc>fr)){e.nbc=fr+900;say(e,'😐 So bored...')}}
 else if(e.cin&&e.bor>0)e.cin=0;
 else if(e.cin&&!e.in&&!e.go&&!e.foe){const ci=nearest(Z.filter(z=>z.t=='Cinema'&&okB(z)),x);if(ci)e.go=ci;else e.cin=0}
 if(idle(e)&&!isWorker(e)&&!e.soc&&!(e.tkcd>fr)){const o=nearest(E.filter(q=>q!==e&&isP(q)&&!isWorker(q)&&q.al&&!q.in&&idle(q)&&Math.abs(q.p[2].x-x)<500),x);
  if(o&&R()<.5){if(Math.abs(o.p[2].x-x)<140)chat(e,o);else{e.soc=o;e.socT=fr+700}}else e.tkcd=fr+rr(200,500)}
 if(!e.hm&&(e.id+(fr/20|0))%10==0&&cashOf(e)>=65&&idle(e))tryBuy(e)}
function needsStep(){if(!NEEDS)return;
 for(const e of E){if(!isP(e))continue;ini(e);if(!e.al)continue;
  e.hun=Math.max(0,e.hun-100/19200);e.bor=Math.max(0,e.bor-100/11000);
  if(e.hun<=0){if(e.hz==null)e.hz=fr;if(fr-e.hz>3*SPM){if(!e.starve){e.starve=1;say(e,'🥺 I am starving...')}dmg(e,e.mh/1750);if(fr%500==0&&e.al)say(e,'🥺 So hungry...')}}else{e.hz=null;e.starve=0}
  if((e.id+fr)%20==0&&e.p[2])decide(e)}}

/* ---------- wrappers ---------- */
{const _h=hurt;hurt=function(e,a,p,fx,fy){if(a>0){if(CURA&&CURA!==e&&CURA.gym)a*=1+.1*CURA.gym;if(e&&e.gym)a/=1+.04*e.gym}return _h(e,a,p,fx,fy)}}
function gymUp(e){if(!e||e.k!='h'||e.an||e.z||!e.p)return;const L=e.gym||0;if(L>=10){if(R()<.5)say(e,'💪 Max strength!');return}if(L==9)RX.push({t:'A resident has reached maximum strength at the gym. Nobody wants to arm wrestle them.',u:fr+1800});e.gym=L+1;e.mh+=10;e.hp=Math.min(e.mh,e.hp+10);say(e,'💪 Great workout! Strength level '+e.gym)}
{const _en=enter;enter=function(e,z){
 if(z&&z.fire&&!z.v&&!z.an&&e.k=='h'){e.go=0;e.shp=0;e.cin=0;return}
 _en(e,z);if(!e||!z||e.in!==z)return;
 if(z.t=='Gym')gymUp(e);if(e.shp&&z.t=='Shop')buyFood(e,z);else if(e.cin&&z.t=='Cinema')watch(e,z);
 if(e.jr=='F'&&z.t=='Fire Station'&&!e.duty)e.it=1e9;
 if(e.jr=='H'&&z.t=='Jobs'&&z.jk=='h'){e.it=1e9;say(e,'🎧 Hotline Support, how can I help?')}}}
{const _ai=ai;ai=function(e){_ai(e);if(e.duty&&!INC.includes(e.duty))e.duty=0;if(e.k!='h'||!e.al||e.in||e.rm||e.stun>0||e.comp)return;
 if(e.jr=='F'&&!e.duty&&!e.go&&!e.foe){const s=nearest(Z.filter(z=>z.t=='Fire Station'&&okB(z)),e.p[2].x);if(s)e.go=s}
 if(e.jr=='H'&&!e.go&&!e.foe){const s=nearest(Z.filter(z=>z.t=='Jobs'&&z.jk=='h'&&okB(z)),e.p[2].x);if(s)e.go=s}
 const h=e.p[2];
 if(e.duty&&e.duty.ph=='fight'&&e.duty.z){const z=e.duty.z,dx=z.x-h.x;e.go=0;if(Math.abs(dx)>z.w/2+110){e.dir=sg(dx);e.f=e.dir;e.run=1}else{e.dir=0;e.f=sg(dx)||e.f}return}
 if(!NEEDS||e.foe)return;
 if(isWorker(e)){e.ply=0;e.soc=0}
 if(e.ply){const f=e.ply.f;if(!f||!f.al||f.rm||f.in||isWorker(f)||fr>e.ply.until){e.ply=0}else{const dx=f.p[2].x-h.x;
  if(Math.abs(dx)>90){e.dir=sg(dx);e.f=e.dir;e.run=Math.abs(dx)>300?1:0}else{e.dir=0;e.f=sg(dx)||e.f;e.bor=Math.min(100,(e.bor||0)+100/500);if((fr+e.id)%90==0)say(e,pk(['⚽ Catch!','🎮 Your turn!','😄 Haha!','🏃 Tag!','🪁 Wheee!']));if(e.bor>=100){e.ply=0;say(e,'😊 That was fun!')}}}return}
 if(e.soc){const o=e.soc;if(!o.al||o.rm||o.in||isWorker(o)||fr>e.socT||e.go){e.soc=0}else{const dx=o.p[2].x-h.x;if(Math.abs(dx)>130){e.dir=sg(dx);e.f=e.dir}else{e.soc=0;chat(e,o)}}}}}
{const _st=step;step=function(){_st();if(st.build)return;const d=Math.floor(fr/DAY);
 if(d<lastDay)lastDay=d;else if(d>lastDay){for(let k=lastDay+1;k<=d;k++){payDay();propDay(k)}lastDay=d}
 fireStep();needsStep()}}
{const _fm=fmenu;fmenu=function(t,x,y){_fm(t,x,y);if(!isP(t))return;ini(t);const d=document.createElement('div');d.style.cssText='font:11px system-ui,sans-serif;padding:2px 4px;white-space:nowrap';
 const job=t.jr=='F'?'Firefighter':t.jr=='H'?'Hotline operator':hasJob(t)?t.t:'';
 d.innerHTML='💰 Net worth: $'+nw(t)+(t.eq?' (cash $'+Math.round(cashOf(t))+' + '+(t.hm?t.hm.k.toLowerCase():'property')+' $'+t.eq+')':'')+'<br>🍔 Hunger '+Math.round(t.hun)+'% · 🎮 Boredom '+Math.round(t.bor)+'%'+(t.gym?'<br>💪 Strength level '+t.gym+'/10':'')+'<br>👥 Friends: '+t.fri.filter(i=>E.some(o=>o.id==i&&!o.rm)).length+(job?'<br>💼 '+job+' ($'+sal(t)+'/day)':'');fm.prepend(d)}}
{const _dp=drawP;drawP=function(e){_dp(e);if(!e.jr||!e.al||e.in||!e.p||!e.p[0])return;const p=e.p[0],z=cam.z,r=5*e.sc*z,x=sx(p.x),y=sy(p.y);
 X.fillStyle=e.jr=='F'?'#fc0':'#333';X.beginPath();X.arc(x,y-r*.1,r*1.15,Math.PI,2*Math.PI);X.fill();X.fillRect(x-r*1.3,y-r*.15,r*2.6,r*.25);
 if(e.jr=='H'){X.strokeStyle='#7a4bd1';X.lineWidth=Math.max(1,r*.3);X.beginPath();X.moveTo(x+r*.9*(e.f||1),y);X.lineTo(x+r*1.1*(e.f||1),y+r*.8);X.stroke()}}}
{const _dr=draw;draw=function(){_dr();
 X.save();
 for(const z of Z){const f=z.fire;if(!f||!isB(z))continue;const k=cam.z,sc=Math.max(1,Math.min(4,(z.s||1)*.5)),n=Math.max(4,Math.min(24,Math.round(z.w/(40*sc)))),rows=Math.min(4,Math.ceil(z.h/150)),X0_=z.x-z.w/2,top=-(zb(z)+z.h);
  if(sx(z.x)<-400||sx(z.x)>W+400)continue;
  for(let j=0;j<rows;j++)for(let i=0;i<n;i++){const wx_=X0_+(i+.5)*z.w/n,wy_=top+j*z.h*.22+z.h*.1,fl=(14+(Math.sin(fr*.25+i*2.3+j)+1)*9)*sc*k;
   X.fillStyle='rgba(235,80,20,.85)';X.beginPath();X.ellipse(sx(wx_),sy(wy_),fl*.45,fl,0,0,7);X.fill();X.fillStyle='rgba(255,200,40,.9)';X.beginPath();X.ellipse(sx(wx_),sy(wy_)+fl*.2,fl*.25,fl*.55,0,0,7);X.fill()}
  X.fillStyle='rgba(60,60,60,.35)';for(let i=0;i<4;i++){X.beginPath();X.arc(sx(z.x+Math.sin(fr*.03+i)*30),sy(top-30-((fr*.8+i*40)%160)),(10+i*4)*k*sc,0,7);X.fill()}}
 X.fillStyle='rgba(110,180,255,.85)';for(const w of WP){X.beginPath();X.arc(sx(w.x),sy(w.y),2.2*cam.z+1,0,7);X.fill()}
 if(SHOWB&&NEEDS&&cam.z>.3){X.textAlign='center';for(const e of E){if(!isP(e)||!e.al||e.in||!e.p[8]||e.hun==null)continue;const x=sx(e.p[2].x),y=sy(Math.max(e.p[8].y,e.p[10].y))+16*cam.z;if(x<-50||x>W+50||y<-50||y>H+50)continue;
  const bw=34*cam.z+10,bh=3.5*cam.z+2;X.fillStyle='#0008';X.fillRect(x-bw/2-1,y-1,bw+2,bh*2+4);X.fillStyle=e.hun<20?'#e33':'#e8a33a';X.fillRect(x-bw/2,y,bw*e.hun/100,bh);X.fillStyle='#5aa0ff';X.fillRect(x-bw/2,y+bh+1,bw*e.bor/100,bh);
  X.font='bold '+(10*cam.z)+'px system-ui';X.lineWidth=3;X.strokeStyle='#000';X.fillStyle='#8f8';const t='$'+nw(e);X.strokeText(t,x,y+bh*2+11);X.fillText(t,x,y+bh*2+11)}}
 if(TAPM){const ty=$('top').getBoundingClientRect().bottom+6,t='👆 Tap mode: double-tap things (nothing is placed)';X.setTransform(1,0,0,1,0,0);X.font='bold 13px system-ui';X.textAlign='center';const w=X.measureText(t).width+20;X.fillStyle='rgba(0,0,0,.55)';X.fillRect(W/2-w/2,ty,w,24);X.fillStyle='#fff';X.fillText(t,W/2,ty+17)}
 X.restore()}}
SV_PR.push(['RDX9',()=>({lastDay,LEGA,NEEDS,SHOWB,LOADR}),v=>{if(!v||typeof v!='object')return;if(typeof v.lastDay=='number')lastDay=v.lastDay;if('LEGA'in v)LEGA=[1,2].includes(v.LEGA)?v.LEGA:0;if('NEEDS'in v)NEEDS=v.NEEDS?1:0;if('SHOWB'in v)SHOWB=v.SHOWB?1:0;if(typeof v.LOADR=='number'&&isFinite(v.LOADR))LOADR=Math.max(5000,Math.min(2e6,v.LOADR));for(const f of TUPD)f()}]);
window.RDX={resolveChunk,get TAPM(){return TAPM},setTap,ignite,dispatch,INC,nw,ini,isP,payDay,propDay,tryBuy,chat,sal,get lastDay(){return lastDay},set NEEDS(v){NEEDS=v},get LEGA(){return LEGA},set LEGA(v){LEGA=v},askSave,getSet,DAY};
})();

/* ===== ADD-ON 10: no double spawns, detailed animals & vehicles, physics / size / rotate panel ===== */
(function(){
/* ---------- 1. never spawn twice from one tap ---------- */
{let inUp=0,done=0;addEventListener('pointerup',()=>{inUp=1;done=0},true);addEventListener('pointerup',()=>{inUp=0});addEventListener('pointercancel',()=>{inUp=0},true);
 window.tapOnce=()=>{if(inUp){if(done)return 0;done=1}return 1};
 const _s=spawn;spawn=function(){if(!_inMul&&!tapOnce())return;return _s.apply(this,arguments)}}

/* ---------- 2. detailed animals ---------- */
const NA=['Dog','Cat','Bear','Wolf','Gorilla','Elephant'];
function animalArt(e,s){
 const p=e.p,z=cam.z,f=e.f||1,t=e.t,al=e.al,k=(a,b)=>!e.cu[a+'-'+b],S=q=>[sx(q.x),sy(q.y)],o=(q,x,y)=>({x:q.x+x*s,y:q.y+y*s}),hd=p[0],hp=p[2],mid={x:(p[1].x+hp.x)/2,y:(p[1].y+hp.y)/2},
 mv=Math.min(1,Math.abs(hp.x-(e.apx==null?hp.x:e.apx))/3);e.apx=hp.x;
 const tp=(a,b,w1,w2,c)=>{const[x1,y1]=S(a),[x2,y2]=S(b),d=hy(x2-x1,y2-y1)||1,nx=-(y2-y1)/d,ny=(x2-x1)/d,r1=w1*s*z/2,r2=w2*s*z/2;X.fillStyle=c;X.beginPath();X.moveTo(x1+nx*r1,y1+ny*r1);X.lineTo(x2+nx*r2,y2+ny*r2);X.lineTo(x2-nx*r2,y2-ny*r2);X.lineTo(x1-nx*r1,y1-ny*r1);X.fill();for(const[x,y,r]of[[x1,y1,r1],[x2,y2,r2]]){X.beginPath();X.arc(x,y,r,0,7);X.fill()}},
 el=(q,rx,ry,rot,c)=>{const[x,y]=S(q);X.fillStyle=c;X.beginPath();X.ellipse(x,y,Math.max(.3,rx*s*z),Math.max(.3,ry*s*z),rot,0,7);X.fill()},
 pg=(c,...q)=>{X.fillStyle=c;X.beginPath();q.forEach((v,i)=>{const[x,y]=S(v);i?X.lineTo(x,y):X.moveTo(x,y)});X.closePath();X.fill()},
 ln=(a,b,w,c)=>{const[x1,y1]=S(a),[x2,y2]=S(b);X.strokeStyle=c;X.lineWidth=Math.max(.6,w*s*z);X.lineCap='round';X.beginPath();X.moveTo(x1,y1);X.lineTo(x2,y2);X.stroke()},
 eye=(q,r,c,sl)=>{const[x,y]=S(q),R=r*s*z;if(!al){X.strokeStyle='#111';X.lineWidth=1.3*z;X.beginPath();X.moveTo(x-R*.7,y-R*.7);X.lineTo(x+R*.7,y+R*.7);X.moveTo(x+R*.7,y-R*.7);X.lineTo(x-R*.7,y+R*.7);X.stroke()}else{X.fillStyle=e.eg?'#c00':c;X.beginPath();X.arc(x,y,R,0,7);X.fill();X.fillStyle='#111';X.beginPath();if(sl)X.ellipse(x+f*z*.5,y,R*.28,R*.9,0,0,7);else X.arc(x+f*R*.25,y,R*.5,0,7);X.fill();X.fillStyle='#fff';X.beginPath();X.arc(x-R*.15,y-R*.3,R*.2,0,7);X.fill()}},
 leg=(a,b,w1,w2,c)=>{if(k(2,a))tp(hp,p[a],w1,w1*.85,c);if(k(a,b))tp(p[a],p[b],w1*.85,w2,c)},
 arm=(a,b,w1,w2,c)=>{if(k(1,a))tp(p[1],p[a],w1,w1*.85,c);if(k(a,b))tp(p[a],p[b],w1*.85,w2,c)},
 tor=(rx,ry,c)=>el(mid,rx,ry,Math.atan2(hp.y-p[1].y,hp.x-p[1].x)-Math.PI/2,c),
 H=(x,y)=>o(hd,x,y),ok1=k(1,2),wag=Math.sin(fr*(.12+mv*.25)+e.id)*(al?1:.1);
 const legs=(w1,w2,c,paw,pw,ph)=>{for(const[a,b]of[[7,8],[9,10]]){leg(a,b,w1,w2,c);if(k(a,b))el(o(p[b],f*2,2),pw,ph,0,paw)}},
  arms=(w1,w2,c,paw,pw)=>{for(const[a,b]of[[3,4],[5,6]]){arm(a,b,w1,w2,c);if(k(a,b))el(p[b],pw,pw,0,paw)}};
 if(t=='Dog'){const C='#c8924a',D='#6a4220',L='#f0dcb8';
  tp(hp,o(hp,-f*(12+wag*3),6-mv*3),4,2,C);tp(o(hp,-f*(12+wag*3),6-mv*3),o(hp,-f*(17+wag*6),-6-mv*4),2,3,L);
  legs(8,6,C,L,5,3);
  if(ok1){tor(11,15,C);el(o(mid,f*3,2),6.5,10,0,L);el(o(mid,-f*5,-2),4.5,5,0,D);el(o(p[1],f*1,3),9.5,3,0,'#d22');el(o(p[1],f*2,6),1.8,1.8,0,'#fc3')}
  arms(6,4.5,C,L,3.6);
  if(k(0,1)){for(const d of[-1,1])tp(H(d*8,-6),H(d*10+f*1,7),5,3.5,D);el(hd,11,10,0,C);el(H(-f*5,-3),4.5,4.5,0,D);el(H(f*7,4),7,5,0,'#ecd2a0');el(H(f*12.5,2),2.6,2.1,0,'#222');
   X.strokeStyle='#4a2a14';X.lineWidth=1.2*s*z;X.beginPath();let[a0,b0]=S(H(f*5,6.5));X.moveTo(a0,b0);let[a1,b1]=S(H(f*11,6));X.lineTo(a1,b1);X.stroke();
   if(al&&(mv>.3||(fr+e.id)%160<70))el(H(f*9,9),2.2,3.2+Math.sin(fr*.3)*.8,0,'#e8667a');
   eye(H(f*3,-2),2.3,'#fff');eye(H(f*8.5,-3),1.8,'#fff')}}
 else if(t=='Cat'){const C='#e8923a',D='#b8641c',L='#f8e6c8';
  let q=hp;for(let i=1;i<=4;i++){const n={x:hp.x+(-f*(5+i*5)+Math.sin(fr*.1+i*.8+e.id)*i*2.2*(al?1:.2))*s,y:hp.y+(4-i*7+(i>2?-2:0))*s};tp(q,n,5-i*.7,5-(i+1)*.7,i%2?D:C);q=n}
  legs(7,5,C,L,4.2,2.6);
  if(ok1){tor(10,14,C);el(o(mid,f*3,2),6,10,0,L);for(let i=0;i<3;i++)ln(o(mid,-f*9,-5+i*5),o(mid,-f*3,-4+i*5),1.3,D)}
  arms(5.5,4,C,L,3.2);
  if(k(0,1)){for(const d of[-1,1]){pg(C,H(d*9,-3),H(d*3,-9),H(d*6,-19));pg('#f4a6b4',H(d*7.2,-5),H(d*4.4,-8.5),H(d*6,-15))}
   el(hd,10.5,9.5,0,C);for(let i=0;i<3;i++)ln(H(-3+i*3,-8),H(-3+i*3,-4),1,D);el(H(f*3,5),5.5,4,0,L);
   pg('#e87a96',H(f*3-1.5,2.6),H(f*3+1.5,2.6),H(f*3,4.6));ln(H(f*3,4.6),H(f*3,6.6),.8,'#533');
   for(const d of[-1,1]){ln(H(f*4+d*3,5),H(f*4+d*14,2+d*0),.7,'#fff');ln(H(f*4+d*3,6),H(f*4+d*13,8),.7,'#fff')}
   eye(H(f*1+(-3.5),-1),2.4,'#8fdc4a',1);eye(H(f*1+3.5,-1),2.4,'#8fdc4a',1)}}
 else if(t=='Bear'){const C='#6b4423',D='#3f2813',L='#c9a37a';
  tp(hp,o(hp,-f*8,2),6,4,C);
  legs(13,10,C,D,8,5);for(const[a,b]of[[7,8],[9,10]])if(k(a,b))for(let i=-1;i<=1;i++)ln(o(p[b],f*7+i*0,i*3),o(p[b],f*9.5,i*3),.9,'#eee');
  if(ok1){tor(17,21,C);el(o(mid,f*4,2),11,15,0,L);el(o(p[1],-f*3,-4),14,9,0,C)}
  arms(11,9,C,D,6);for(const[a,b]of[[3,4],[5,6]])if(k(a,b))for(let i=-1;i<=1;i++)ln(o(p[b],f*2+i*2,4),o(p[b],f*3+i*2.6,8),1,'#eee');
  if(k(0,1)){for(const d of[-1,1]){el(H(d*9,-8),5,5,0,C);el(H(d*9,-8),2.6,2.6,0,L)}el(hd,12,11,0,C);el(H(f*2,4),7.5,6,0,L);el(H(f*3,1.6),3.2,2.2,0,'#111');ln(H(f*3,3.5),H(f*3,7),1,'#222');
   X.strokeStyle='#222';X.lineWidth=1.1*s*z;X.beginPath();const[mx,my]=S(H(f*3,7));X.arc(mx,my-1.5*s*z,3*s*z,.2,Math.PI-.2);X.stroke();eye(H(f*2-4.5,-3),1.9,'#fff');eye(H(f*2+4.5,-3),1.9,'#fff')}}
 else if(t=='Wolf'){const C='#7c828a',D='#4a4f55',L='#dfe3e6';
  tp(hp,o(hp,-f*10,6),6,6,C);tp(o(hp,-f*10,6),o(hp,-f*20,-2+wag*2),7,9,C);el(o(hp,-f*21,-2+wag*2),3.5,4,0,D);
  legs(9,6.5,C,D,5,3);
  if(ok1){tor(11,15,C);el(o(mid,f*4,1),6.5,10,0,L);el(o(p[1],f*2,3),12,6,0,L)}
  arms(7,5,C,D,3.6);
  if(k(0,1)){for(const d of[-1,1]){pg(C,H(d*9,-4),H(d*3,-9),H(d*6,-22));pg(D,H(d*7.4,-6),H(d*4.4,-10),H(d*6,-18))}
   el(hd,11,10,0,C);el(H(-f*3,-3),5,5,0,D);el(H(f*10,4),10,4.6,0,L);el(H(f*17,2.6),2.8,2.3,0,'#111');
   X.strokeStyle='#2a1a1a';X.lineWidth=1.2*s*z;X.beginPath();let[a0,b0]=S(H(f*6,6.4));X.moveTo(a0,b0);let[a1,b1]=S(H(f*18,6));X.lineTo(a1,b1);X.stroke();
   if(al)for(let i=0;i<3;i++){const x=f*(8+i*3.6);pg('#fff',H(x,6.3),H(x+1.8,6.3),H(x+.9,9))}
   eye(H(f*3.5,-2),2.1,'#ffd23a',1);eye(H(f*9,-1.5),1.6,'#ffd23a',1)}}
 else if(t=='Gorilla'){const C='#3a3a40',D='#25252a',F='#74675e',Sv='#8a8a96';
  legs(11,8,C,D,6.5,4);
  if(ok1){tor(19,22,C);el(o(mid,f*2,-2),12,14,0,F);el(o(p[1],-f*4,-2),14,10,0,Sv);el(o(p[1],f*5,5),6,5,0,D);el(o(p[1],f*5,5),2.4,2.4,0,F)}
  arms(14,11,C,D,8);for(const[a,b]of[[3,4],[5,6]])if(k(a,b))for(let i=-1;i<=1;i++)el(o(p[b],i*3,5),1.8,1.8,0,F);
  if(k(0,1)){for(const d of[-1,1])el(H(d*10,0),3,4,0,F);el(hd,11,10,0,D);el(H(f*1.5,-7),9,3.4,0,D);el(H(f*2.5,2),8,7,0,F);
   for(const d of[-1,1])el(H(f*5+d*1.4,2.4),1,1.4,0,'#111');ln(H(f*3,7.5),H(f*10,7.5),1.2,'#222');eye(H(f*1.5-3.5,-1.5),1.7,'#c9a05a');eye(H(f*1.5+4,-1.5),1.7,'#c9a05a')}}
 else if(t=='Elephant'){const C='#8c939c',D='#6d747c',L='#c9a0a0';
  tp(hp,o(hp,-f*10,8),4,2,D);el(o(hp,-f*11,10),2.6,3.6,0,D);
  legs(14,12,C,'#a8aeb6',9,5);for(const[a,b]of[[7,8],[9,10]])if(k(a,b))for(let i=-1;i<=1;i++)el(o(p[b],f*5+i*4,5),1.8,1.4,0,'#e6dccd');
  if(ok1){tor(19,23,C);for(let i=0;i<3;i++)ln(o(mid,-8,-10+i*8),o(mid,8,-9+i*8),.8,D);el(o(mid,f*3,3),9,14,0,'#9fa6ae')}
  arms(11,9,C,D,5);
  if(k(0,1)){el(H(-f*9,0),13,18,0,D);el(H(-f*10,1),9.5,14,0,L);el(hd,13,12,0,C);
   let q=H(f*10,6);for(let i=1;i<=5;i++){const n=o(hd,f*(11+i*2+Math.sin(fr*.07+i*.6+e.id)*i*.8)+(i>3?f*3:0),6+i*7);tp(q,n,11-i*1.5,11-(i+1)*1.5,C);q=n}
   for(let i=1;i<=3;i++)ln(o(hd,f*(10+i*1.5),6+i*5),o(hd,f*(14+i*1.5),6+i*5),.8,D);
   tp(H(f*7,9),H(f*14,13),3.4,1.3,'#f6eedc');tp(H(f*14,13),H(f*19,10),1.3,.7,'#f6eedc');
   eye(H(f*5,-2),2.2,'#fff');el(H(f*5,-5),3,1,0,D)}}
}
{const _da=drawAnimal;drawAnimal=function(e,s){if(NA.includes(e.t)&&e.p&&e.p[2])animalArt(e,s);_da(e,s)}}

/* ---------- 3. detailed vehicles ---------- */
const NVH=['Bus','Motorbike','Fire Truck','Monster Truck'];
const rrect=(x,y,w,h,r,c)=>{X.fillStyle=c;X.beginPath();if(X.roundRect)X.roundRect(x,y,w,h,r);else X.rect(x,y,w,h);X.fill()};
function wheel(cx,cy,r,spin,tire,hub,spokes,knob){X.fillStyle=tire;X.beginPath();X.arc(cx,cy,r,0,7);X.fill();
 if(knob){X.fillStyle='#000';for(let i=0;i<14;i++){const a=spin+i*Math.PI/7;X.beginPath();X.arc(cx+Math.cos(a)*r*.93,cy+Math.sin(a)*r*.93,r*.1,0,7);X.fill()}}
 X.fillStyle=hub;X.beginPath();X.arc(cx,cy,r*.58,0,7);X.fill();X.strokeStyle='#fff6';X.lineWidth=Math.max(1,r*.07);for(let i=0;i<spokes;i++){const a=spin+i*Math.PI*2/spokes;X.beginPath();X.moveTo(cx,cy);X.lineTo(cx+Math.cos(a)*r*.55,cy+Math.sin(a)*r*.55);X.stroke()}
 X.fillStyle='#333';X.beginPath();X.arc(cx,cy,r*.14,0,7);X.fill()}
function vehArt(z){const k=cam.z,x=sx(z.x),y=sy(-(z.alt||0));if(x<-500||x>W+500)return;const w=z.w,h=z.h,t=z.t,sp=z.x*(z.d||1);
 X.save();X.translate(x,y);X.scale(k*(z.d||1),k);X.lineJoin='round';
 const bob=Math.sin(z.x*.06)*(Math.abs((z.x-(z.apx==null?z.x:z.apx)))>.5?1.2:0);z.apx=z.x;
 if(t=='Bus'){const wr=h*.17,Y=-h*.95,bh=h*.72;
  rrect(-w/2,Y,w,bh,10,'#e8b800');rrect(-w/2,Y,w,bh*.18,8,'#f6d84a');rrect(-w/2,Y+bh*.62,w,bh*.1,0,'#111');rrect(-w/2,Y+bh*.72,w,bh*.28,6,'#c99a00');
  rrect(-w*.18,Y-8,w*.2,9,3,'#ccd');rrect(-w*.05,Y-12,w*.06,5,2,'#999');
  for(let i=0;i<6;i++){const wx_=-w/2+w*.05+i*w*.115;rrect(wx_,Y+bh*.16,w*.095,bh*.42,4,'#8fb8d8');rrect(wx_,Y+bh*.16,w*.095,bh*.1,3,'#fff5');const c=['#c97','#a64','#fcb','#765','#eca','#b86'][(i*7+((z.born||0)%5))%6];if((i*5+(z.born||0))%4){X.fillStyle=c;X.beginPath();X.arc(wx_+w*.047,Y+bh*.42,5,0,7);X.fill();rrect(wx_+w*.047-6,Y+bh*.5,12,10,3,'#4a6fa5')}}
  rrect(w/2-w*.2,Y+bh*.1,w*.18,bh*.52,5,'#7fb0d4');rrect(w/2-w*.2,Y+bh*.1,w*.18,bh*.12,4,'#fff5');
  rrect(w/2-w*.35,Y+bh*.12,w*.1,bh*.56,3,'#7fb0d4');X.fillStyle='#0004';X.fillRect(w/2-w*.305,Y+bh*.12,2,bh*.56);
  rrect(w/2-w*.2,Y-1,w*.18,10,3,'#111');X.fillStyle='#ffb000';X.font='bold 7px system-ui';X.textAlign='center';X.fillText('CITY',w/2-w*.11,Y+7);
  X.fillStyle='#111';X.font='bold 12px system-ui';X.fillText('BUS',-w*.1,Y+bh*.69);
  rrect(w/2-6,Y+bh*.6,8,8,2,'#fff7a8');rrect(-w/2-2,Y+bh*.55,5,9,2,'#d22');rrect(w/2-4,Y+bh*.9,8,bh*.12,2,'#888');rrect(-w/2-4,Y+bh*.9,8,bh*.12,2,'#888');
  rrect(w/2-4,Y+bh*.2,6,12,2,'#222');
  for(const wx_ of[-.3,.3]){const cx=wx_*w;X.fillStyle='#222';X.beginPath();X.arc(cx,-wr+bob,wr*1.25,Math.PI,0);X.fill();wheel(cx,-wr+bob,wr,sp/wr,'#161616','#bbb',6)}}
 else if(t=='Motorbike'){const wr=h*.3,rd=(z.in&&z.in.length)||(z.dr&&z.dr.in===z);
  const fx=w*.36,rx=-w*.36;
  X.fillStyle='rgba(255,240,150,.18)';X.beginPath();X.moveTo(fx+10,-h*.62+bob);X.lineTo(fx+90,-h*.9);X.lineTo(fx+90,-h*.15);X.closePath();X.fill();
  wheel(rx,-wr+bob,wr,sp/wr,'#141414','#9aa',8);wheel(fx,-wr+bob,wr,sp/wr,'#141414','#9aa',8);
  X.strokeStyle='#333';X.lineWidth=3.2;X.lineCap='round';X.beginPath();X.moveTo(fx,-wr+bob);X.lineTo(fx-6,-h*.72+bob);X.moveTo(fx-3,-h*.7+bob);X.lineTo(fx-w*.1,-h*.82+bob);X.stroke();
  X.strokeStyle='#c22';X.lineWidth=4.5;X.beginPath();X.moveTo(rx,-wr+bob);X.lineTo(-w*.05,-h*.55+bob);X.lineTo(w*.12,-h*.7+bob);X.stroke();
  X.beginPath();X.ellipse(w*.02,-h*.76+bob,w*.15,h*.11,-.1,0,7);X.fillStyle='#d22';X.fill();X.fillStyle='#fff5';X.beginPath();X.ellipse(w*.03,-h*.8+bob,w*.07,h*.03,-.1,0,7);X.fill();
  rrect(-w*.28,-h*.84+bob,w*.24,h*.1,4,'#111');
  X.fillStyle='#555';X.beginPath();X.ellipse(w*.0,-h*.42+bob,w*.1,h*.12,0,0,7);X.fill();X.fillStyle='#889';X.fillRect(-w*.04,-h*.5+bob,w*.07,h*.06);
  X.strokeStyle='#aab';X.lineWidth=2.6;X.beginPath();X.moveTo(-w*.05,-h*.36+bob);X.lineTo(rx-8,-h*.33+bob);X.stroke();X.fillStyle='#667';X.fillRect(rx-12,-h*.37+bob,6,5);
  X.strokeStyle='#222';X.lineWidth=2.4;X.beginPath();X.moveTo(fx-w*.1,-h*.82+bob);X.lineTo(fx-w*.04,-h*.95+bob);X.stroke();
  X.fillStyle='#fff7b0';X.beginPath();X.arc(fx+7,-h*.74+bob,5,0,7);X.fill();X.fillStyle='#e22';X.fillRect(rx-4,-h*.85+bob,4,5);
  if(rd){X.fillStyle='#2b4c8c';X.beginPath();X.ellipse(-w*.16,-h*1.05+bob,w*.09,h*.22,-.4,0,7);X.fill();
   X.strokeStyle='#2b4c8c';X.lineWidth=5;X.beginPath();X.moveTo(-w*.1,-h*1.1+bob);X.lineTo(fx-w*.1,-h*.88+bob);X.stroke();X.beginPath();X.moveTo(-w*.22,-h*.9+bob);X.lineTo(-w*.05,-h*.62+bob);X.lineTo(w*.02,-h*.4+bob);X.stroke();
   X.fillStyle='#e8c040';X.beginPath();X.arc(-w*.04,-h*1.3+bob,h*.15,0,7);X.fill();X.fillStyle='#223';X.beginPath();X.arc(-w*.0,-h*1.28+bob,h*.09,-.6,.7);X.fill()}}
 else if(t=='Fire Truck'){const wr=h*.17,Y=-h*.95,bh=h*.62,cabW=w*.28,fl=(fr>>3)&1,sir=!!z.ffT||(z.dr&&z.dr.al&&z.pc);
  rrect(-w/2,Y+bh*.1,w-cabW+6,bh*.9,6,'#c01818');rrect(-w/2,Y+bh*.45,w-cabW,bh*.1,0,'#fff');
  for(let i=0;i<3;i++){const cx=-w/2+10+i*(w-cabW-20)/3;rrect(cx,Y+bh*.58,(w-cabW-20)/3-6,bh*.36,3,'#9e1010');for(let j=1;j<5;j++){X.fillStyle='#0003';X.fillRect(cx+2,Y+bh*.58+j*bh*.07,(w-cabW-20)/3-10,1.2)}rrect(cx+(w-cabW-20)/6-8,Y+bh*.74,12,3,1,'#ccc')}
  rrect(-w/2+4,Y-3,w-cabW-8,6,2,'#999');X.strokeStyle='#bbb';X.lineWidth=3;X.beginPath();X.moveTo(-w/2+6,Y-12);X.lineTo(w/2-cabW-10,Y-12);X.moveTo(-w/2+6,Y-4);X.lineTo(w/2-cabW-10,Y-4);X.stroke();X.lineWidth=1.6;for(let i=0;i<14;i++){const lx=-w/2+10+i*(w-cabW-26)/13;X.beginPath();X.moveTo(lx,Y-12);X.lineTo(lx,Y-4);X.stroke()}
  X.fillStyle='#555';X.beginPath();X.arc(-w/2+16,Y+bh*.25,11,0,7);X.fill();X.strokeStyle='#999';X.lineWidth=2;X.beginPath();X.arc(-w/2+16,Y+bh*.25,6,0,7);X.stroke();
  rrect(w/2-cabW,Y-h*.06,cabW,bh*1.12,8,'#d41c1c');rrect(w/2-cabW,Y+bh*.52,cabW,bh*.1,0,'#fff');
  rrect(w/2-cabW*.9,Y+bh*.02,cabW*.62,bh*.46,5,'#9fd0ee');rrect(w/2-cabW*.9,Y+bh*.02,cabW*.62,bh*.1,4,'#fff6');rrect(w/2-cabW*.24,Y+bh*.1,cabW*.2,bh*.36,3,'#7fb4d8');
  rrect(w/2-cabW*.8,Y+bh*.7,cabW*.2,4,2,'#ccc');
  rrect(w/2-cabW*.55,Y-h*.14,cabW*.5,8,3,'#333');rrect(w/2-cabW*.5,Y-h*.14,cabW*.2,8,3,sir&&fl?'#ff3030':'#7a1010');rrect(w/2-cabW*.28,Y-h*.14,cabW*.2,8,3,sir&&!fl?'#3a6cff':'#10307a');
  if(sir){X.fillStyle=fl?'rgba(255,40,40,.25)':'rgba(60,110,255,.25)';X.beginPath();X.arc(w/2-cabW*.4,Y-h*.1,26,0,7);X.fill()}
  rrect(w/2-4,Y+bh*.6,9,bh*.5,2,'#ddd');rrect(w/2-1,Y+bh*.26,5,9,2,'#fff7a8');rrect(w/2-8,Y+bh*1.02,16,6,2,'#bbb');
  X.fillStyle='#fff';X.font='bold 10px system-ui';X.textAlign='center';X.fillText('FIRE DEPT',-w*.2,Y+bh*.4);X.font='bold 9px system-ui';X.fillText('No.7',w/2-cabW*.5,Y+bh*.68);
  for(const wx_ of[-.32,-.17,.32]){const cx=wx_*w;X.fillStyle='#222';X.beginPath();X.arc(cx,-wr+bob,wr*1.22,Math.PI,0);X.fill();wheel(cx,-wr+bob,wr,sp/wr,'#161616','#cfd3d8',8)}}
 else if(t=='Monster Truck'){const wr=h*.3,bY=-h*.9+bob*2,col=(z.c&&z.c.length==7)?z.c:'#2e9b3a';
  const ax=w*.3,wy=-wr;
  X.strokeStyle='#999';X.lineWidth=4;for(const cx of[-ax,ax]){X.beginPath();X.moveTo(cx,wy+bob);X.lineTo(cx,bY+h*.42);X.stroke();X.strokeStyle='#666';X.lineWidth=2;for(let i=0;i<5;i++){const yy=wy-6-i*((wy-bY-h*.42)*-.18);X.beginPath();X.moveTo(cx-7,yy+bob);X.lineTo(cx+7,yy-3+bob);X.stroke()}X.strokeStyle='#999';X.lineWidth=4}
  rrect(-w*.42,bY+h*.33,w*.84,h*.1,3,'#222');
  rrect(-w*.46,bY+h*.12,w*.92,h*.26,8,col);X.fillStyle='#ff8a00';X.beginPath();X.moveTo(-w*.44,bY+h*.34);X.quadraticCurveTo(-w*.2,bY+h*.12,w*.1,bY+h*.25);X.quadraticCurveTo(-w*.2,bY+h*.22,-w*.44,bY+h*.34);X.fill();X.fillStyle='#ffd23a';X.beginPath();X.moveTo(-w*.44,bY+h*.34);X.quadraticCurveTo(-w*.22,bY+h*.2,-w*.05,bY+h*.3);X.quadraticCurveTo(-w*.22,bY+h*.28,-w*.44,bY+h*.34);X.fill();
  rrect(-w*.1,bY-h*.1,w*.34,h*.26,8,col);rrect(-w*.06,bY-h*.06,w*.26,h*.16,5,'#1d2b36');rrect(-w*.06,bY-h*.06,w*.26,h*.04,3,'#fff4');
  X.strokeStyle='#ddd';X.lineWidth=2.6;X.beginPath();X.moveTo(-w*.09,bY-h*.1);X.lineTo(-w*.09,bY-h*.17);X.lineTo(w*.22,bY-h*.17);X.lineTo(w*.22,bY-h*.1);X.stroke();
  rrect(w*.24,bY+h*.04,w*.18,h*.12,4,col);rrect(w*.31,bY-h*.02,w*.07,h*.07,2,'#222');
  for(const dx of[-.08,.05]){rrect(w*(.3+dx),bY-h*.16,5,h*.18,2,'#bbb')}
  X.fillStyle='rgba(90,90,90,.35)';if(Math.abs(z.x-(z.apx2==null?z.x:z.apx2))>.5)for(let i=0;i<3;i++){X.beginPath();X.arc(w*.28-(fr*2+i*14)%40*(z.d>0?1:1),bY-h*.2-((fr+i*9)%30),3+i*2,0,7);X.fill()}z.apx2=z.x;
  rrect(w*.43,bY+h*.14,6,h*.18,2,'#fff7a8');rrect(-w*.48,bY+h*.16,4,h*.12,2,'#d22');rrect(w*.4,bY+h*.34,w*.08,h*.06,2,'#aaa');
  X.fillStyle='#fff';X.font='bold 12px system-ui';X.textAlign='center';X.fillText('88',-w*.25,bY+h*.3);
  for(const cx of[-ax,ax])wheel(cx,wy+bob,wr,sp/wr,'#141414','#d33',6,1)}
 X.restore()}
{const _dz=drawZ;drawZ=function(Z0){if(Z0&&Z0.v&&NVH.includes(Z0.t)&&!T3.on){vehArt(Z0);return}_dz(Z0)}}

/* ---------- 4. double-tap: bounciness / friction / weight, size up & down, rotate in pause ---------- */
const mk=(tag,txt)=>{const o=document.createElement(tag);if(txt)o.textContent=txt;return o};
const clampS=v=>Math.max(.15,Math.min(25,v));
function rotEnt(e,ang,base){const p=e.p;let cx=0,cy=0;const src=base||p.map(q=>[q.x,q.y]);for(const q of src){cx+=q[0];cy+=q[1]}cx/=src.length;cy/=src.length;const c=Math.cos(ang),s=Math.sin(ang);
 p.forEach((q,i)=>{const dx=src[i][0]-cx,dy=src[i][1]-cy;q.x=cx+dx*c-dy*s;q.y=cy+dx*s+dy*c;q.px=q.x;q.py=q.y})}
function extras(t){const f=document.createDocumentFragment(),put=n=>f.append(n);
 const row=(l,min,max,step,get,set)=>{const w=mk('label'),sp=mk('span'),i=mk('input');w.style.cssText='display:flex;gap:8px;align-items:center;justify-content:space-between';i.type='range';i.min=min;i.max=max;i.step=step;i.style.width='130px';i.value=get();const u=()=>sp.textContent=l+': '+(+i.value).toFixed(2);u();i.oninput=()=>{set(+i.value);u()};w.append(sp,i);put(w)};
 const btn=(l,fn)=>{const b=mk('button',l);b.onclick=fn;put(b);return b};
 const hd=mk('b','🔧 Physics, size & rotation');hd.style.marginTop='4px';put(hd);
 if(t.p){
  row('Bounciness',0,1.1,.01,()=>t.bnc!=null?t.bnc:(t.bn?0.65:0),v=>{t.bnc=v});
  row('Friction',0,1,.01,()=>t.frc!=null?t.frc:typeof t.fri=='number'?t.fri:(t.bn?0.05:0.5),v=>{t.frc=v});
  row('Weight',.2,5,.05,()=>t.wt||1,v=>{t.wt=v});
 }
 const sz=mk('div');sz.style.cssText='display:flex;gap:6px';const up=mk('button','⬆ Bigger'),dn=mk('button','⬇ Smaller');up.style.flex=dn.style.flex='1';
 const resize=m=>{window.SIZE(t,m);(t.p&&t.k!='h'?itemPanel:PPo)(t)};
 up.onclick=()=>resize(1.15);dn.onclick=()=>resize(1/1.15);sz.append(up,dn);put(sz);
 btn(t.jy?'🟣 Jelly: ON (tap to turn off)':'🟣 Turn into jelly',()=>{window.JELLY&&window.JELLY(t);(t.p&&t.k!='h'?itemPanel:PPo)(t)});
 if(t.jy&&t.jm)row('Jelly stiffness',.03,.4,.01,()=>t.jks||.16,v=>{t.jks=v});
 if(t.p){
  const paused=!!st.pause;
  if(!paused){const n=mk('div','⏸ Rotating works while the game is paused.');n.style.opacity='.8';put(n);btn('⏸ Pause now',()=>{try{bP.click()}catch(_){}setTimeout(()=>(t.p&&t.k!='h'?itemPanel:PPo)(t),50)})}
  else{let base=t.p.map(q=>[q.x,q.y]);const rw=mk('label'),sp=mk('span','Rotate: 0°'),i=mk('input');rw.style.cssText='display:flex;gap:8px;align-items:center;justify-content:space-between';i.type='range';i.min=-180;i.max=180;i.step=1;i.value=0;i.style.width='130px';
   i.oninput=()=>{sp.textContent='Rotate: '+i.value+'°';rotEnt(t,+i.value*Math.PI/180,base)};rw.append(sp,i);put(rw);
   const rb=mk('div');rb.style.cssText='display:flex;gap:6px';for(const[l,a]of[['↺ 15°',-15],['↻ 15°',15],['↕ 180°',180]]){const b=mk('button',l);b.style.flex='1';b.onclick=()=>{rotEnt(t,a*Math.PI/180);base=t.p.map(q=>[q.x,q.y]);i.value=0;sp.textContent='Rotate: 0°'};rb.append(b)}put(rb)}}
 return f}
const PPo=t=>window.PPOPEN&&window.PPOPEN(t);
function itemPanel(t){const P=window.PPEL;P.innerHTML='';P.append(mk('b','⚙ 📦 '+t.t+' properties'));P.append(extras(t));if(t.t=='TV'&&window.TVT)P.append(window.TVT.panel(t));
 const d=mk('button','🗑 Delete');d.onclick=()=>{rm(t);P.style.display='none'};const c=mk('button','✖ Close');c.onclick=()=>{P.style.display='none'};P.append(d,c);P.style.display='flex'}
window.PPE=t=>{const P=window.PPEL;if(t&&P&&P.lastChild)P.insertBefore(extras(t),P.lastChild)};
/* double-tap anything else (props, balls, crates, melee items...) opens the panel */
{let L2={e:null,t:0};C.addEventListener('pointerdown',e=>{if(e.button!=0||ptr.size>0)return;const px=wx(e.clientX),py=wy(e.clientY),g=grab(px,py),n=Date.now();
 if(!g||g.e.k=='h'||g.e.rm||g.e.b||g.e.c4||GUN[g.e.t]||g.e.t=='Radio'||g.e.t=='Evil Radio'){L2={e:null,t:0};return}
 if(L2.e===g.e&&n-L2.t<400){L2={e:null,t:0};itemPanel(g.e)}else L2={e:g.e,t:n}},true)}

window.RDX10={itemPanel,rotEnt,extras};
/* ---------- update log ---------- */
try{LOGS.push(['🔧 Physics, details & spawn fix',[
'Fixed: tapping the world could place two things at once. The old Tap mode in Settings placed an item and the normal tap placed it again. That old setting is gone (Tap mode is now the top-bar button that only allows double-taps), and only one item can be placed per tap.',
'Dog, Cat, Bear, Wolf, Gorilla and Elephant are now fully drawn animals (ears, snouts, tails, paws, trunk and tusks, wagging tails) instead of an emoji. Bus, Motorbike, Fire Truck and Monster Truck have detailed art too: spinning wheels, windows with passengers, a rider, a ladder, flashing lights and big tyres.',
'Double-tap anything (ragdoll, animal, vehicle, building, ball, crate...) > ⚙ Properties. Ragdolls, animals and props now have Bounciness, Friction and Weight sliders, ⬆ Bigger / ⬇ Smaller size buttons, and a Rotate slider with ↺ ↻ buttons while the game is paused.']])}catch(_){}
})();

/* ===== ADD-ON 11: radio news about the new systems + update logs ===== */
(function(){
const pl=(n,a,b)=>n==1?a:b;
function myNews(){const out=[],hs=E.filter(e=>e.k=='h'&&e.al&&!e.rm&&!e.an&&!e.z&&!e.baby&&!e.in||e.k=='h'&&e.al&&!e.rm&&e.in&&!e.an&&!e.z),T=t=>Z.filter(z=>z.t==t&&z.hp>0);
 const burning=Z.filter(z=>z.fire&&z.hp>0);
 if(burning.length){out.push('Fire alert: '+burning.length+' '+pl(burning.length,'building is','buildings are')+' on fire right now. Stay away from '+(burning.length>1?'them':'it')+' and call the fire department.');
  if(RDX.INC.length)out.push('Fire crews are on the scene. The fire department asks everyone to keep the road clear for fire trucks.')}
 const ff=E.filter(e=>e.jr=='F'&&e.al&&!e.rm).length;if(T('Fire Station').length&&!burning.length)out.push('The fire station reports a quiet day, with '+ff+' '+pl(ff,'firefighter','firefighters')+' on standby.');
 if(Z.some(z=>z.t=='Jobs'&&z.jk=='h'&&z.hp>0))out.push('Need help? The hotline support center is open and operators are answering calls.');
 if(Z.some(z=>z.t=='Jobs'&&z.hp>0))out.push('Job offices are hiring: builders, soldiers, police officers, doctors, firefighters and hotline operators. Every job pays once a day.');
 const need=hs.filter(e=>e.hun!=null);
 const starving=need.filter(e=>e.starve).length,hungry=need.filter(e=>e.hun<=0).length;
 if(starving)out.push('Health officials warn that '+starving+' '+pl(starving,'resident is','residents are')+' starving. Please share some food.');
 else if(hungry)out.push(hungry+' '+pl(hungry,'resident is','residents are')+' out of food and heading to the store.');
 if(need.length&&!T('Shop').length)out.push('There is no grocery store in town. Residents say they cannot buy food and it is getting serious.');
 const bored=need.filter(e=>e.bor<=0).length;if(bored)out.push(bored+' '+pl(bored,'resident says they are','residents say they are')+' bored out of their mind. '+(T('Cinema').length?'The cinema is selling tickets for $10.':'Friends and games are the cure.'));
 const rich=need.slice().sort((a,b)=>RDX.nw(b)-RDX.nw(a))[0];if(rich&&RDX.nw(rich)>0)out.push('Money report: the wealthiest resident in this area is worth $'+RDX.nw(rich)+'.');
 const fr_=need.filter(e=>e.fri&&e.fri.length).length;if(fr_)out.push(fr_+' '+pl(fr_,'resident has','residents have')+' made friends by talking to their neighbours. Keep chatting, everyone.');
 const owners=E.filter(e=>e.hm&&e.al&&!e.rm).length;if(owners)out.push(owners+' '+pl(owners,'resident is','residents are')+' paying off a house or a tower apartment every three days.');
 const g=T('Gym').length,top=hs.filter(e=>e.gym).sort((a,b)=>b.gym-a.gym)[0];if(g&&top)out.push('The gym is packed. The strongest regular is at strength level '+top.gym+' out of 10.');else if(g)out.push('Gym tip of the day: a workout makes you stronger and tougher.');
 return out}
{const _nl=newsLine;newsLine=function(){try{for(const t of myNews())RX.push({t,u:fr+2})}catch(_){}return _nl()}}
try{LOGS.push(
['💾 Saves, radio & update log',[
'Everything new is stored in your world saves now: ragdoll money, hunger, boredom, friends, houses and towers, strength, bounciness, friction, weight and size, fires and the fire crews that are on their way, the pay-day clock, and the legs, needs, bars and load-radius settings. Load a slot and it all continues where you left off.',
'The radio now reports fires and fire crews, pay-day, starving and hungry residents, bored residents, friendships, the richest resident, house and tower payments, strength at the gym, and open job offices (including the hotline). Save confirmations still come with a news line.']],
['🏙 City: gyms, no overlaps, load radius',[
'Gyms now appear in the City map. Walking into a gym gives a ragdoll +1 strength level (up to 10): +10 max health, more damage dealt, less damage taken.',
'Buildings in the City no longer overlap. After a chunk is made, anything that collides is moved to the nearest free spot, and towers behind buildings are removed.',
'Settings > Load radius: a slider from 5,000 to 2 million units. On the City map it is how far around you the City is built. On every other map it is how far the world extends left and right of the middle: ragdolls, vehicles and animals turn back at that edge, and meteors and dragged buildings stay inside it. Very large values can slow the game down.',
'The City now has shops, a cinema, a fire station and all six job offices, and you can place every job office from the Buildings list on any map.']],
['🔥 Fires & firefighters',[
'Every 60 seconds each building has a 0.01% chance of catching fire. People run out, nearby people call the fire department, and the nearest Fire Station sends firefighters in a fire truck. If no one is on duty, the station supplies two.',
'Firefighters and the fire truck disappear 30 seconds after they leave the station. If the fire is still burning, a new crew is sent. Hotline operators make the dispatch faster.']],
['💼 Jobs, money & needs',[
'Daily pay: Soldier $120, Builder $100, Police $60, Doctor $100, Firefighter $70, Hotline operator $55, Paramedic and Bomb squad $80. Everyone starts at $0. Net worth shows under each ragdoll and in the double-tap menu.',
'New job offices: Fire Department, Medical Center and Hotline Support. Ragdolls buy a house ($100) or tower apartment ($50) and pay it every 3 days, or lose it.',
'Hunger and boredom bars: at 0% hunger a ragdoll buys groceries ($10 or $15) and after 3 minutes at 0% they starve. At 0% boredom they buy a $10 cinema ticket or play with a friend. Friends are made by talking regularly.',
'Settings: ⚙ hunger/boredom on or off, bars and net worth labels, 🦵 Ragdoll, Animated or Wheel spin legs, 💾 Save settings (asks first). Top bar: 👆 Tap mode only allows double-taps.']]
)}catch(_){}
})();

/* ===== ADD-ON 10: save everything (ropes etc.), Radio lines log, building fire chance, animal skins ===== */
/* ---- 1. saves: ropes and every other world list ---- */
const SVNEW=['RP','UF','US','SW','BHL','GCR','RX','Q6','RLOG'];
const RLOG=[];
{const add=(n,f,o)=>{try{const v=f();if(v&&typeof v=='object')(o?SV_OBJ:SV_ARR).push([n,f])}catch(_){}};
 add('RP',()=>RP);add('UF',()=>UF);add('US',()=>US);add('SW',()=>SW);add('BHL',()=>BHL);add('GCR',()=>GCR);add('RX',()=>RX);add('Q6',()=>Q6);add('RLOG',()=>RLOG);add('NWD',()=>_nw,1)}
{const _d=svDec;svDec=function(d){const f=_d.apply(this,arguments);
 for(const[n,g]of SV_ARR){if(!SVNEW.includes(n))continue;const rt=d.roots[n];if(!(rt&&rt['#']!=null)){try{g().length=0}catch(_){}}}
 try{for(const g of GCR){const h=g&&g.hold;if(h&&typeof h=='object'){if(Array.isArray(h))h.forEach(o=>{if(o&&typeof o=='object')HELD.add(o)});else HELD.add(h)}}}catch(_){}
 return f}}

/* ---- 2. building fires: 0.01% chance per building every 60 seconds (done in fireStep) ---- */

/* ---- 3. animals that had no skin (drawn as plain ragdolls) ---- */
Object.assign(ANS,{Dog:['#c8924a','#c8924a','#6a4220'],Cat:['#e8923a','#e8923a','#b8641c'],Bear:['#6b4423','#6b4423','#3f2813'],Wolf:['#7c828a','#7c828a','#4a4f55'],Gorilla:['#3a3a40','#3a3a40','#25252a'],Elephant:['#8c939c','#8c939c','#6d747c']});

/* ---- 4. Radio lines: every line a radio says, with the reason ---- */
const RLEV='A one-off event just happened in the world (something was placed, triggered or ended), and the game queued this report. Event reports stay in the news for about 30 to 40 seconds.';
const RLGEN='General news: this line is in the pool of things that are true right now, and Channel 2 picked it at random.';
const NWR=[
[/map has been restored/,'You used Reset map, so the news reports the new map.'],
[/saved to slot/,'You saved the world to a save slot.'],
[/snapped back/,'You loaded a save slot.'],
[/meteor falling toward/,'A meteor was spawned (random chance, or dropped from the Disasters slot). This is the warning before it lands.'],
[/Impact! A meteor/,'A meteor just hit the ground and made a crater.'],
[/necromancer has raised/,'A Necromancer just raised a skeleton and a zombie.'],
[/flying after an injection/,'A ragdoll was given the flying injection.'],
[/purple ponds/,'Portal ponds appeared in the world.'],
[/little green aliens/,'Aliens appeared on the surface of Mars.'],
[/unidentified flying objects/,'UFOs started circling high above the world.'],
[/rocket ship has launched/,'A Rocket Ship just launched.'],
[/giant space worms have been spotted/,'A space worm appeared above one million altitude.'],
[/evil radio has gone quiet/,'An Evil Radio was switched off.'],
[/sinister radio with five channels/,'An Evil Radio was placed in the world.'],
[/black hole as big as Jupiter has appeared/,'A giant black hole formed in deep space.'],
[/giant black hole has evaporated/,'The giant black hole ran out of time and vanished.'],
[/giant human-shaped creature, three times/,'The giant black swimmer appeared in space.'],
[/crushed its first catch/,'The giant space swimmer crushed something for the first time.'],
[/people leaving the bar are very drunk/,'Someone left the bar drunk.'],
[/Town news: a new .* has opened/,'A new building opened in town.'],
[/office is now hiring/,'A new job office opened in town.'],
[/School is out/,'The school day ended (afternoon of the day cycle).'],
[/Kids are walking to school|Good morning! Kids/,'The school day started (morning of the day cycle).'],
[/Payday!/,'A new in-game day started, so every worker was paid.'],
[/has caught fire/,'A building caught fire. Each building has a 0.01% chance every 60 seconds.'],
[/put out the fire/,'Firefighters finished putting out a building fire.'],
[/maximum strength at the gym/,'A resident reached strength level 10 at the gym.'],
[/zombie outbreak has begun/,'A Zombie Outbreak was spawned from the Disasters slot.'],
[/golden light has healed/,'A blessing was spawned and healed everyone nearby.'],
[/tiny black hole has popped up/,'A mini black hole was spawned.'],
[/Santa has been spotted/,'Santa was spawned.'],
[/Angels are flying around/,'Angels were spawned.'],
[/Gifts are falling from the sky/,'A gift rain was spawned.'],
[/wizard is zapping/,'A Wizard is alive and zaps monsters every 6 seconds.'],
[/jester is making crowds/,'A Jester is alive.'],
[/^Weather update/,()=>'Weather report: the weather on this map is "'+wthr+'". The weather line is always in the news pool.'],
[/tornado is on the ground|severe wind warning|blizzard warning/,'A weather disaster (tornado, wind or blizzard) is happening right now. These lines are added twice so they are said more often.'],
[/tall monster|Monster sightings|on the loose\. Stay indoors/,'At least one Monster is alive.'],
[/shadowy giant/,'A Shadow is alive.'],
[/titan taller/,'A Titan is alive.'],
[/infected/,'At least one zombie (infected person) is alive.'],
[/on the move with a victim/,'A Kidnapper is carrying a victim right now.'],
[/kidnapper/i,'A Kidnapper is alive.'],
[/angry man in a blue shirt/,'A Ukrainian is alive.'],
[/pale, faceless|Still Life sees/,'A Still Life is alive.'],
[/expectant mother/,'A pregnant ragdoll is alive.'],
[/wears the skin/,'A Skinwalker is alive.'],
[/very large, slow-moving|small earthquake with every step/,'A Fat Ragdoll is alive.'],
[/shaking someone around in its jaws right now/,'A T-Rex is holding someone in its jaws right now.'],
[/T-Rex|dinosaur/,'A T-Rex is alive.'],
[/purple slime/,'Slime has been poured in the world.'],
[/C4/,'C4 charges are planted in the world.'],
[/tunnel/,'There are tunnels cut through the terrain.'],
[/hills have been raised/,'The terrain has been heavily reshaped.'],
[/craters in the ground/,'More than 3 craters exist from explosions.'],
[/mystery syringe/,'A Heal syringe was used in the last 4 minutes.'],
[/Soldiers are patrolling/,'A Soldier is alive.'],
[/Doctors are on the scene/,'A Doctor is alive.'],
[/Lumberjacks are felling/,'A Lumberjack is alive.'],
[/wood shortage|waiting for the lumberjacks|calling for a lumberjack/,'Builders are alive but some of them have no wood.'],
[/saw car/i,'A Saw Car exists.'],
[/natural disaster on the Moon|Telescopes show|Moon base update/,'There is a disaster, a crater or a building on the Moon.'],
[/katana/i,'Someone is holding or has placed a Katana.'],
[/red team and the blue team are fighting|winning the fight|evenly matched/,'Red and blue teams are fighting right now.'],
[/Two sides are forming/,'Red and blue teams exist but are not fighting yet.'],
[/construction boom/,'Builders, houses or towers exist.'],
[/Robots have been spotted/,'A Robot is alive.'],
[/standoff between the red|war between the red and blue|pulling back|building forts|planning an attack|Heavy fighting|won the battle/,'The red vs blue war (Teams) is on.'],
[/Cannon fire/,'A Cannon exists.'],
[/nuclear explosion|nuclear blast/,'A Nuke just exploded.'],
[/armed nuke/,'A Nuke is armed and lying around.'],
[/Explosives have been armed/,'A bomb is armed somewhere.'],
[/radiation/i,'A nuclear blast zone is still radioactive.'],
[/mafia has bought a plane|mafia plane/,'The mafia owns a plane.'],
[/demanding cash/,'A Mafia member is demanding money right now.'],
[/Shots fired|gunning down|Gunfire/,'A Mafia member is shooting someone who refused to pay.'],
[/robbing/,'The mafia is robbing a building right now.'],
[/robbed .* building|stolen/,'The mafia has robbed buildings.'],
[/has shot|shot .* who refused/,'The mafia has killed people who refused to pay.'],
[/bribe/,'The mafia wallet has at least $150.'],
[/members, and they share|now has .* members/,'There is more than one Mafia member.'],
[/collected \$/,'The mafia has collected protection money.'],
[/mafia|Economy report/i,'A Mafia member is alive.'],
[/found dead/,'Some ragdolls are dead.'],
[/local population/,'Living ragdolls exist, so the news reports the population.'],
[/Traffic report/,'There are vehicles in the world.'],
[/spill/,'More than 30 liquid drops are on the ground.'],
[/gravity weakens|Gravity is unusually/,()=>'The gravity slider is at '+(st.g<.15?'a very low':'a very high')+' value.'],
[/Sea levels/,'The map is the Ocean map.'],
[/nothing is happening|That is all for now/,'Fewer than 3 other things were true, so the news used a filler line.'],
[/glowing ragdoll|fifty thousand health/,'A Player Ragdoll exists.'],
[/black hole as big as Jupiter is|past the edge of the giant black hole|giant black holes are rare/,'A giant black hole exists in deep space.'],
[/pitch-black giant swimmer|human-shaped creature three times|giant swimmer in space is jet black/,'The giant space swimmer exists.'],
[/Drunk people are stumbling|Drivers leaving the bar/,'Someone who left the bar is still drunk.'],
[/city bar is open/,'A Bar exists in the world.'],
[/no longer need wood/,'The setting "builders need wood" is switched off.'],
[/Fire alert/,'At least one building is on fire right now.'],
[/Fire crews are on the scene/,'A fire crew is on its way or fighting a fire.'],
[/fire station reports a quiet day/,'A Fire Station exists and nothing is burning.'],
[/hotline support center/,'A Hotline Support job office exists.'],
[/Job offices are hiring/,'A job office exists.'],
[/starving/,'Some residents have no food and are starving.'],
[/out of food and heading/,'Some residents have run out of food.'],
[/no grocery store/,'Residents have hunger bars but there is no Shop in the world.'],
[/bored out of their mind/,'Some residents have a boredom bar at zero.'],
[/Money report|wealthiest/,'Residents have net worth, and this is the richest one.'],
[/made friends/,'Some residents have friends.'],
[/paying off a house/,'Some residents are paying off a house or tower.'],
[/gym is packed|Gym tip/,'A Gym exists.']
];
function newsWhy(l){
 try{
  for(const[k,v]of Object.entries(RCL))if(l.includes(v))return 'The radio had warned about this danger before. It is now gone ('+k+' cleared), so the news announces that it is over.';
  try{let hit=-1;EVL.forEach((a,i)=>{if(Array.isArray(a)&&a.includes(l))hit=i});if(hit>0)return 'An Evil Radio is on Channel '+hit+' ('+EVNm[hit]+'). While one is on, about half of all news lines are about it.'}catch(_){}
  for(const[re,w]of NWR)if(re.test(l))return typeof w=='function'?w(l):w;
  if(RX.some(x=>x.t===l))return RLEV;
 }catch(_){}
 return RLGEN}
function talkWhy(t){
 if(t=='Welcome back to the Rick and Maya Show!'||t=='Good to be here, Rick.')return 'Channel 3 was just tuned or came into range, so Rick and Maya open the show with a greeting.';
 const tp=TALK.find(a=>a.includes(t));
 return tp?'Channel 3 Talk Show: Rick and Maya are acting out a randomly picked script ("'+tp[0].slice(0,48)+(tp[0].length>48?'…':'')+'"). The lines play in order, then a new script is picked.':'Channel 3 Talk Show script line.'}
const rlAdd=(s,t,w)=>{RLOG.push({f:fr,s,t,w});if(RLOG.length>400)RLOG.splice(0,RLOG.length-400)};
{const _r=rdSpeak;rdSpeak=function(txt,cap,pitch,vi){
 try{if(typeof cap=='string'){if(cap.startsWith('📰')){const l=cap.replace(/^📰 Ava Lane: /,'');rlAdd('📰 Channel 2 News',l,newsWhy(l))}
  else if(/^(Rick|Maya): /.test(cap)){const t=cap.replace(/^(Rick|Maya): /,'');rlAdd('🎙 Channel 3 · '+cap.slice(0,4),t,talkWhy(t))}}}catch(_){}
 return _r.apply(this,arguments)}}
let EVC=null;
try{const _d=devSpeak;devSpeak=function(t){if(EVC&&EVC.t==null)EVC.t=t;return _d.apply(this,arguments)}}catch(_){}
try{const _b=babble;babble=function(t){if(EVC&&EVC.t==null)EVC.t=t;return _b.apply(this,arguments)}}catch(_){}
{const _e=evTalk;evTalk=function(e,tune){EVC={t:null};let r;
 try{r=_e.apply(this,arguments)}finally{const c=EVC;EVC=null;
  try{if(c&&c.t){const n=(e&&e.ec)|0;rlAdd('😈 Evil Radio',c.t,!n?'The Evil Radio was switched off, so it says goodbye.':tune?'Someone tuned the Evil Radio to Channel '+n+' ('+EVNm[n]+'), so it announces the channel.':'The Evil Radio on Channel '+n+' ('+EVNm[n]+') just summoned a new wave of that disaster everywhere, and it says a creepy line with every wave.')}}catch(_){}}
 return r}}
/* panel */
const RLCAT=[["news", "Weather update for the # region: #."], ["news", "Authorities warn that # on the loose. Stay indoors and lock your doors!"], ["news", "Monster sightings continue. Police say do not try to reason with them."], ["news", "Witnesses describe a shadowy giant slamming people into the ground. Police urge everyone to keep their distance."], ["news", "BREAKING NEWS! A titan taller than any building is stomping across the countryside. Run!"], ["news", "Health officials confirm # infected #. Do not let them bite you."], ["news", "Police are searching for a masked kidnapper. Do not walk alone."], ["news", "Breaking: a masked kidnapper is on the move with a victim!"], ["news", "Witnesses report a very angry man in a blue shirt and yellow pants who punches strangers and then runs away."], ["news", "Reports of a pale, faceless figure that appears out of nowhere the moment someone is alone. Officials warn: stay in groups and never wander off by yourself."], ["news", "The Still Life sees everyone, everywhere. Stay close to other people."], ["news", "Emergency services report an ambulance rushing an expectant mother to the hospital."], ["news", "Locals report a creature that wears the skin of whatever it kills. If someone you know is acting strange, do not trust them."], ["news", "Seismologists are baffled: a very large, slow-moving person is walking around and every single footstep shakes the ground."], ["news", "Residents report a small earthquake with every step of a heavy walker. Buildings nearby are taking damage, so hold on to your furniture."], ["news", "BREAKING NEWS! A living T-Rex is on the loose! It bites people, shakes them around in its jaws and throws them across the landscape. Stay indoors!"], ["news", "Wildlife officials confirm a dinosaur in the area. Keep your distance and do not try to feed it."], ["news", "Witnesses say the T-Rex is shaking someone around in its jaws right now!"], ["news", "Residents report sticky purple slime oozing across the ground. Anything that touches it slows to a crawl."], ["news", "Police report # C4 charge# planted in the area. Anyone holding the remote can set them all off at once."], ["news", "Bomb squads warn that the planted C4 can be detonated by remote at any moment."], ["news", "Engineers report a tunnel about # units long cut sideways through the hills. Crews say the roof is holding."], ["news", "Geologists report that hills have been raised, lowered and carved up across the region. The landscape no longer matches the maps."], ["news", "Survey crews count # craters in the ground after the recent explosions."], ["news", "Medics report a mystery syringe that instantly heals injuries. Doctors are impressed."], ["news", "Soldiers are patrolling the area. The army asks everyone to remain calm."], ["news", "Doctors are on the scene and are healing anyone who needs it."], ["news", "Lumberjacks are felling trees across the region and hauling the wood to the builders."], ["news", "Construction crews report a wood shortage: # builder# no wood and cannot build anything."], ["news", "Police warn of a saw car on the loose. It shreds anything in front of it, so stay clear of the blade!"], ["news", "Astronomers report a natural disaster on the Moon: #."], ["news", "Telescopes show # fresh crater# on the surface of the Moon."], ["news", "Moon base update: # building# been set up on the Moon."], ["news", "Witnesses report someone swinging a katana. Keep your distance."], ["news", "BREAKING: the red team and the blue team are fighting! # red and # blue fighters are still standing."], ["news", "Two sides are forming: # on the red team and # on the blue team. Tension is rising."], ["news", "The construction boom continues with # buildings in the region."], ["news", "Robots have been spotted walking among us. Experts say do not panic."], ["news", "The standoff between the red and blue teams continues, with # red and # blue fighters left. #"], ["news", "The war between the red and blue teams is escalating. #"], ["news", "Cannon fire has been heard in the distance."], ["news", "BREAKING NEWS! A massive nuclear explosion has been reported. A mushroom cloud is rising over the horizon!"], ["news", "BREAKING NEWS! A nuclear blast has shaken the region. Experts urge everyone to stay calm."], ["news", "Reports of an armed nuke sitting out in the open. Please do not touch it."], ["news", "Explosives have been armed in the area. Bomb squads are on the way."], ["news", "BREAKING NEWS! Dangerous radiation is lingering over the blast zone #. Officials say it will fade in about # seconds. Stay out of the area!"], ["news", "Radiation warning: the blast zone is off limits for another # seconds. Anyone caught outside in it is taking damage."], ["news", "Officials say that staying indoors protects you from the radiation. Do not go near the blast zone."], ["news", "Police report that the mafia has bought a plane and is flying weed deliveries to customers."], ["news", "A mafia plane is in the air right now on a weed run!"], ["news", "Police warn that the mafia is out collecting protection money. Pay up, or else."], ["news", "Word on the street: people who refuse to pay the mafia get shot."], ["news", "The mafia is charging people with jobs extra, since workers earn $50 a minute."], ["news", "The mafia has collected $# in protection money so far, from #"], ["news", "The mafia has enough cash to bribe people into joining. Anyone who refuses gets shot."], ["news", "The mafia now has # members, and they share one wallet."], ["news", "BREAKING NEWS! The mafia is robbing a # right now! Stay away!"], ["news", "Economy report: working people earn $50 a minute. The mafia is watching their wallets."], ["news", "The mafia gang has robbed # and stolen $# so far."], ["news", "Shocking news: the mafia has shot # who refused to pay."], ["news", "Witnesses say a man in a black suit and hat is demanding cash from a stranger right now."], ["news", "BREAKING NEWS! Shots fired! The mafia is gunning down someone who refused to pay!"], ["news", "Gunfire has been reported. The mafia is shooting at a person who would not hand over their money."], ["news", "Police say # been found dead today."], ["news", "The local population currently stands at # residents."], ["news", "Traffic report: there # on the road."], ["news", "Crews are cleaning up a large # spill."], ["news", "Scientists are baffled as gravity weakens. Residents report floating."], ["news", "Gravity is unusually strong today. Everyone feels heavy."], ["news", "Sea levels are high and the ocean is calm."], ["news", "In other news, nothing is happening, which experts find suspicious."], ["news", "That is all for now. Stay safe out there."], ["news", "Witnesses report a glowing ragdoll that can place anything out of thin air, and nothing it makes can hurt it."], ["news", "A mysterious ragdoll with fifty thousand health is placing disasters, liquids, weapons and whole creatures just by pointing. Do not stand next to it."], ["news", "A black hole as big as Jupiter is swallowing everything near it. Astronomers say do not fly closer."], ["news", "Anything pulled past the edge of the giant black hole simply disappears. Pilots are told to stay away."], ["news", "Astronomers say giant black holes are rare: only a #% chance of one forming every minute above five million altitude."], ["news", "The pitch-black giant swimmer in space is still out there, grabbing ragdolls, props and vehicles and crushing them in its hands. It leaves UFOs and space worms alone."], ["news", "A human-shaped creature three times the size of a space worm is swimming laps through space. Nobody wants to be in its way."], ["news", "The giant swimmer in space is jet black and hard to spot against the stars. Oddly, it ignores UFOs and space worms completely."], ["news", "Drunk people are stumbling out of the bar, falling over and picking fights. Police ask everyone to give them space."], ["news", "Drivers leaving the bar are swerving all over the road. Stay off the street if you can."], ["news", "The city bar is open and busy tonight. Drink responsibly and do not drive."], ["news", "Builders say they no longer need wood to build. Lumberjacks are reportedly offended."], ["news", "Fire alert: # on fire right now. Stay away from # and call the fire department."], ["news", "Fire crews are on the scene. The fire department asks everyone to keep the road clear for fire trucks."], ["news", "The fire station reports a quiet day, with # on standby."], ["news", "Need help? The hotline support center is open and operators are answering calls."], ["news", "Job offices are hiring: builders, soldiers, police officers, doctors, firefighters and hotline operators. Every job pays once a day."], ["news", "Health officials warn that # starving. Please share some food."], ["news", "# out of food and heading to the store."], ["news", "There is no grocery store in town. Residents say they cannot buy food and it is getting serious."], ["news", "# bored out of their mind. #"], ["news", "Money report: the wealthiest resident in this area is worth $#."], ["news", "# made friends by talking to their neighbours. Keep chatting, everyone."], ["news", "# paying off a house or a tower apartment every three days."], ["news", "The gym is packed. The strongest regular is at strength level # out of 10."], ["news", "Gym tip of the day: a workout makes you stronger and tougher."], ["event", "Officials announce the map has been restored to its original shape. All craters and tunnels are gone."], ["event", "Reporters confirm the whole world has been saved to slot #. Nothing will be forgotten, not even the tunnels."], ["event", "Radio listeners report the world snapped back to how it was. Some say it felt like a rewind."], ["event", "Warning! Astronomers have spotted a meteor falling toward the Earth!"], ["event", "Impact! A meteor has struck the ground and left a crater."], ["event", "Reporters warn that a necromancer has raised a skeleton and a zombie."], ["event", "Reporters say a ragdoll has been seen flying after an injection."], ["event", "Strange purple ponds are teleporting anything that falls in to another pond far away."], ["event", "Astronomers confirm little green aliens are walking around on the surface of Mars!"], ["event", "Pilots report unidentified flying objects circling high above 30,000 altitude and firing at anything they see."], ["event", "A rocket ship has launched toward #."], ["event", "Astronomers are alarmed: giant space worms have been spotted above one million altitude!"], ["event", "The evil radio has gone quiet. Residents are cautiously relieved."], ["event", "Reports are coming in of a sinister radio with five channels. Every channel summons a disaster. Do not touch the dial."], ["event", "Astronomers are in shock: a black hole as big as Jupiter has appeared above five million altitude and is swallowing everything near it."], ["event", "The giant black hole has evaporated. Astronomers have no explanation."], ["event", "BREAKING NEWS! A giant human-shaped creature, three times the size of a space worm, is swimming through space above ten million altitude. It is pitch black, ignores UFOs and space worms, and crushes anything else it finds in its hands!"], ["event", "The giant swimmer in space has crushed its first catch in its bare hands. Astronomers are begging everyone to stay away from it."], ["event", "Police warn that people leaving the bar are very drunk: they stumble, fall over, start fights and swerve any vehicle they drive."], ["event", "Town news: a new # has opened. Residents are heading over to take a look."], ["event", "School is out! Kids are heading home after a day of learning."], ["event", "Good morning! Kids are walking to school with their backpacks."], ["event", "Town news: a new # office is now hiring."], ["event", "Payday! Workers across town have just been paid for the day."], ["event", "Breaking news: a # has caught fire!"], ["event", "Firefighters have put out the fire at the #."], ["event", "A resident has reached maximum strength at the gym. Nobody wants to arm wrestle them."], ["event", "BREAKING NEWS! A zombie outbreak has begun! Stay inside and do not trust anyone who groans."], ["event", "A warm golden light has healed everyone nearby. Doctors are calling it a miracle."], ["event", "A tiny black hole has popped up and is eating everything nearby. Stay back!"], ["event", "Santa has been spotted giving out gifts. Please be nice, he has a list."], ["event", "Angels are flying around healing the wounded. Doctors are thrilled and a little jealous."], ["event", "Gifts are falling from the sky! Everyone is running outside to catch one."], ["event", "A wizard is zapping monsters and zombies with lightning. Villagers are asking him to please aim carefully."], ["event", "A jester is making crowds laugh so hard they feel better. Scientists say laughter really is good medicine."], ["news", "BREAKING NEWS! A tornado is on the ground to the east and moving fast. Take cover immediately!"], ["news", "A severe wind warning is in effect. Hold on to your hats."], ["news", "A blizzard warning is in effect. Stay inside and stay warm."]];
let RLV=0,RLB=null,RLT=0,RLQ='',RLS=null;
const rlTime=f=>{const s=Math.floor(f/39);return Math.floor(s/60)+':'+String(s%60).padStart(2,'0')};
const rlDisp=t=>t.replace(/#/g,'…');
const rlEl=(tag,css,txt)=>{const d=document.createElement(tag);if(css)d.style.cssText=css;if(txt!=null)d.textContent=txt;return d};
function rlEntry(meta,text,why){const d=rlEl('div','padding:6px 0 6px 10px;border-left:2px solid var(--bd);margin:6px 0');
 if(meta)d.append(rlEl('div','font-size:11px;opacity:.7',meta));
 d.append(rlEl('div','font-weight:bold;margin:2px 0','“'+rlDisp(text)+'”'),rlEl('div','opacity:.9','Why: '+why));return d}
function rlGroups(){
 const G=[],said=RLOG.map(r=>r.t);
 const cnt=t=>{if(t.indexOf('#')<0)return said.filter(x=>x===t||x.endsWith(t)).length;
  const re=new RegExp('^'+t.split('#').map(p=>p.replace(/[.*+?^${}()|[\]\\]/g,'\\$&')).join('.*')+'$');return said.filter(x=>re.test(x)).length};
 const mk=(t,w)=>({t,w,n:cnt(t)});
 G.push(['📰 Channel 2 News: lines about what is happening',RLCAT.filter(x=>x[0]=='news').map(x=>mk(x[1],newsWhy(x[1])))]);
 G.push(['📰 Channel 2 News: event reports',RLCAT.filter(x=>x[0]=='event').map(x=>mk(x[1],newsWhy(x[1])))]);
 try{G.push(['📰 Channel 2 News: all clear announcements',Object.entries(RCL).map(([k,v])=>mk(v,'The radio had warned about this danger before. It is now gone ('+k+' cleared), so the news announces that it is over. When nothing dangerous is left it also says it is safe to go outside.'))])}catch(_){}
 try{const ev=[];EVL.forEach((a,i)=>{if(Array.isArray(a))a.forEach(t=>ev.push(mk(t,newsWhy(t))))});G.push(['😈 Channel 2 News: Evil Radio reports',ev])}catch(_){}
 try{const ev=[mk('The evil radio goes quiet. For now.','The Evil Radio was switched off, so it says goodbye.')];
  for(let n=1;n<EVNm.length;n++){for(const t of EVV[n]){ev.push(mk('Channel '+n+'. '+EVNm[n]+'. '+t,'Someone tuned the Evil Radio to Channel '+n+' ('+EVNm[n]+'), so it announces the channel and adds a creepy line.'));if(n!=3)ev.push(mk(t,'The Evil Radio on Channel '+n+' ('+EVNm[n]+') just summoned a new wave of that disaster everywhere, and it says a creepy line with every wave.'))}}
  G.push(['😈 Evil Radio: what it says itself',ev])}catch(_){}
 try{G.push(['🎙 Channel 3 Talk Show: greeting',['Welcome back to the Rick and Maya Show!','Good to be here, Rick.'].map(t=>mk(t,talkWhy(t)))]);
  TALK.forEach((tp,i)=>G.push(['🎙 Channel 3 Talk Show: script '+(i+1),tp.map((t,k)=>mk((k%2?'Maya: ':'Rick: ')+t,talkWhy(t)))]))}catch(_){}
 G.push(['👂 Channel 1 ASMR Tapping',['*tap tap tap*','*tk tk tk*','*tippy tap*','*scritch scritch*','*tap tap*'].map(t=>mk(t,'Channel 1 is on: it plays short bursts of tapping sounds with a caption, then rests. It is not logged in "Said so far" because it has no spoken words.'))]);
 return G}
function rlFill(){if(!RLB)return;const keep=RLB.scrollTop;RLB.textContent='';
 if(RLT==0){
  if(!RLOG.length)RLB.append(rlEl('div','padding:10px;opacity:.8','No radio lines yet. Place a Radio (Props), double-tap it to tune Channel 2 (News) or Channel 3 (Talk Show), and keep it near the camera. Every line it says shows up here with the reason. Tap “Every line” to see all the lines a radio can say.'));
  else for(let i=RLOG.length-1;i>=0;i--){const r=RLOG[i];RLB.append(rlEntry(r.s+' · '+rlTime(r.f),r.t,r.w))}}
 else{const q=RLQ.trim().toLowerCase();let tot=0;
  for(const[g,items]of rlGroups()){const it=items.filter(x=>!q||rlDisp(x.t).toLowerCase().includes(q)||x.w.toLowerCase().includes(q));if(!it.length)continue;tot+=it.length;
   const d=document.createElement('details');d.open=!!q||RLS==null||RLS.has(g);d.ontoggle=()=>{if(!RLS)RLS=new Set();d.open?RLS.add(g):RLS.delete(g)};
   d.append(rlEl('summary','font-weight:bold;padding:6px 0;cursor:pointer',g+' ('+it.length+')'));
   for(const x of it)d.append(rlEntry(x.n?'✓ said '+x.n+(x.n>1?' times':' time'):'not said yet',x.t,x.w));RLB.append(d)}
  if(!tot)RLB.append(rlEl('div','padding:10px;opacity:.8','No lines match.'))}
 RLB.scrollTop=keep}
function showRL(){RLV=1;LGP.textContent='';
 const hd=rlEl('div','display:flex;gap:6px;align-items:center;flex-wrap:wrap;margin-bottom:6px');
 const bk=rlEl('button',null,'⬅ Logs');bk.onclick=()=>{RLV=0;buildLogs()};
 const ti=rlEl('b','flex:1','📻 Radio lines');
 const cl=rlEl('button',null,'🗑 Clear');cl.onclick=()=>{RLOG.length=0;rlFill()};
 const cb=rlEl('button',null,'✖ Close');cb.onclick=()=>{RLV=0;LGP.style.display='none'};
 hd.append(bk,ti,cl,cb);
 const tb=rlEl('div','display:flex;gap:6px;margin-bottom:6px;align-items:center;flex-wrap:wrap');
 const b0=rlEl('button',null,'🕘 Said so far'),b1=rlEl('button',null,'📚 Every line');
 const q=rlEl('input','flex:1;min-width:120px;padding:6px;border:1px solid var(--bd);border-radius:6px;background:transparent;color:var(--fg);font:inherit');q.type='search';q.placeholder='Search…';q.value=RLQ;
 const sync=()=>{b0.classList.toggle('on',RLT==0);b1.classList.toggle('on',RLT==1);b0.style.fontWeight=RLT==0?'bold':'';b1.style.fontWeight=RLT==1?'bold':'';q.style.display=RLT==1?'':'none';cl.style.display=RLT==0?'':'none'};
 b0.onclick=()=>{RLT=0;sync();rlFill()};b1.onclick=()=>{RLT=1;sync();rlFill()};q.oninput=()=>{RLQ=q.value;rlFill()};
 tb.append(b0,b1,q);
 const nt=rlEl('div','font-size:12px;opacity:.8;margin-bottom:6px','Said so far: every line the radios have said out loud, newest first, with why. Every line: all the lines a radio can say, each with the reason it says it. Channel 2 News picks one line at random from everything that is true in the world right now (never the same line twice in a row). Channel 3 plays a random scripted show. Evil Radios speak when tuned and on every disaster wave. Only radios near the camera talk.');
 RLB=rlEl('div','overflow-y:auto;flex:1;touch-action:pan-y;-webkit-overflow-scrolling:touch');
 LGP.append(hd,tb,nt,RLB);sync();rlFill()}
{const _bl=buildLogs;buildLogs=function(){RLV=0;_bl();try{const hd=LGP.firstChild,b=document.createElement('button');b.textContent='📻 Radio lines';b.onclick=showRL;hd.prepend(b);hd.style.flexWrap='wrap'}catch(_){}}}
buildLogs();
setInterval(()=>{if(RLV&&RLT==0&&LGP.style.display!='none')rlFill()},1500);
LOGS.push(['📻 Radio lines, full saves, fires & animal skins',[
'Logs now has a 📻 Radio lines button at the top. It lists every line a radio has said (Channel 2 News, Channel 3 Talk Show and the Evil Radio), newest first, with the reason the radio said it. The list keeps the last 400 lines, can be cleared, and is stored in save slots. The 📚 Every line tab lists every line a radio can say (news, events, all-clears, Evil Radio, Talk Show scripts and Channel 1) with the reason, whether it has been said yet, and a search box.',
'Saves now keep ropes too, plus UFOs and their shots, space worms, black holes, the giant space swimmer, queued news, scheduled gifts and the radio lines list. Loading an older save clears any of these that it did not contain.',
'Building fires: every building has a 0.01% chance of catching fire once every 60 seconds.',
'Animal skins: Dog, Cat, Bear, Wolf, Gorilla and Elephant now have their own skin colours instead of looking like plain ragdolls.']]);

/* ---- 5. Spawn amount now works for everything you tap in (people, animals, guns, props, syringes, liquids, bombs, vehicles, disasters, buildings, Titan, Nuke, Player Ragdoll) ---- */
let PTAP=0;
function spawnTap(sl,i,x,y){PTAP=1;try{return spawn(sl,i,x,y)}finally{PTAP=0}}
{const _sp=spawn;spawn=function(sl,i,x,y){
 if(PTAP&&MUL>1&&!_inMul){if(!tapOnce())return;const n=S[sl]&&S[sl][2][i]||'',sc=(typeof AN!='undefined'&&AN[n]?AN[n].sc:n=='Titan'?8:n=='Anti Monster'?3:1),
   gap=sl==7?380:sl==9?160:sl>=10?420:(sl==0||sl==8)?Math.max(14,30*sc):26,stack=(sl==0||sl==8||sl==7||sl==9||sl>=10)?0:4;
  _inMul=1;try{for(let k=0;k<MUL;k++)_sp(sl,i,x+(k-(MUL-1)/2)*gap+rr(-4,4),y-k*stack)}finally{_inMul=0}return}
 return _sp.apply(this,arguments)}}
LOGS.push(['✖ Spawn amount for everything',['Spawn amount (Settings) x5, x10 and x25 now works for every item you tap in: people (including Titan and Player Ragdoll), animals, guns, melee, props, syringes, liquids, bombs (including Nuke), vehicles, disasters and buildings. Big things are spread out so they do not overlap. Only your own taps multiply; things the game spawns by itself (wizard lightning, gift rain, Player Ragdoll auto-place) stay single.']]);

/* ===== ADD-ON 11: Tesla Roadster, emotions, real conversations, giant ragdolls, sliding door ===== */
(function(){
const SAFE=f=>{try{return f()}catch(_){return 0}};
/* ---------- Tesla Roadster ---------- */
S[7][2].push('Tesla Roadster');VS['Tesla Roadster']={w:210,h:58,hp:500,sp:8.5};
{const _mk=mkZ;mkZ=function(n,x){_mk(n,x);if(n=='Tesla Roadster'){const z=Z[Z.length-1];if(z&&z.t==n)z.c=pk(['#d4121c','#1c3fa8','#e9e9ef','#16161a','#9aa3ad'])}}}
{const _dv=drawV;drawV=function(z){if(z.t!='Tesla Roadster'){_dv(z);return}
 const x=sx(z.x),y=sy(-(z.alt||0)),k=cam.z,c=z.c||'#d4121c';X.save();X.translate(x,y);X.scale(k*(z.d||1),k);
 const pg=(col,...q)=>{X.fillStyle=col;X.beginPath();X.moveTo(q[0],q[1]);for(let i=2;i<q.length;i+=2)X.lineTo(q[i],q[i+1]);X.closePath();X.fill()},ci=(a,b,r,col)=>{X.fillStyle=col;X.beginPath();X.arc(a,b,r,0,7);X.fill()};
 /* body */
 X.fillStyle=c;X.beginPath();X.moveTo(-106,-13);X.lineTo(-107,-30);X.quadraticCurveTo(-98,-36,-70,-37);X.quadraticCurveTo(-30,-38,4,-37);X.lineTo(26,-54);X.lineTo(33,-53);X.lineTo(42,-38);X.quadraticCurveTo(80,-35,104,-25);X.quadraticCurveTo(110,-20,107,-13);X.closePath();X.fill();
 X.fillStyle='rgba(255,255,255,.22)';X.beginPath();X.moveTo(-100,-31);X.quadraticCurveTo(-60,-36,-20,-35);X.lineTo(36,-37);X.quadraticCurveTo(80,-33,102,-25);X.lineTo(98,-27);X.quadraticCurveTo(70,-32,36,-34);X.quadraticCurveTo(-30,-33,-100,-29);X.closePath();X.fill();
 pg('rgba(0,0,0,.28)',-106,-13,-107,-19,106,-17,107,-13);
 /* open cockpit, seats and driver */
 pg('#15151a',-62,-37,-6,-37,-4,-44,-58,-44);pg('#2a2a32',-50,-44,-34,-44,-34,-52,-50,-52);pg('#2a2a32',-22,-44,-6,-44,-6,-52,-22,-52);
 z.in.forEach((q,i)=>ci(-28+i*28,-56,8,'#f0c6a0'));
 /* windshield */
 pg('rgba(170,215,240,.8)',4,-37,26,-54,33,-53,18,-37);
 /* door line, handle, mirror */
 X.strokeStyle='rgba(0,0,0,.35)';X.lineWidth=1.2;X.beginPath();X.moveTo(-18,-36);X.lineTo(-20,-16);X.moveTo(40,-37);X.lineTo(44,-16);X.stroke();pg('#222',-8,-30,8,-30,8,-28,-8,-28);pg('#222',20,-54,26,-58,28,-55,23,-52);
 /* lights */
 pg('#fff6c8',92,-28,106,-26,104,-23,90,-25);pg('#ff2a2a',-107,-31,-103,-31,-103,-24,-107,-24);
 /* Tesla badge */
 X.fillStyle='#e8e8e8';X.fillRect(70,-33,9,1.6);X.fillRect(73.8,-33,1.6,6);
 /* wheels */
 for(const wx_ of[-66,68]){ci(wx_,-15,16,'#111');ci(wx_,-15,10,'#c9ced4');X.strokeStyle='#555';X.lineWidth=1.5;X.save();X.translate(wx_,-15);X.rotate(z.x*.06);for(let i=0;i<5;i++){X.rotate(1.2566);X.beginPath();X.moveTo(0,0);X.lineTo(9,0);X.stroke()}X.restore();ci(wx_,-15,2.5,'#333')}
 X.restore();
 if(z.sb>0){const by=y-(z.h+30)*k;const bf=Math.min(1.3,k);if(bf>=.1){X.font=12*bf+'px system-ui';X.textAlign='center';const bw=X.measureText(z.sy).width+12*bf;X.fillStyle='#fff';X.strokeStyle='#333';X.lineWidth=Math.max(.5,bf);X.beginPath();X.roundRect(x-bw/2,by-16*bf,bw,20*bf,8*bf);X.fill();X.stroke();X.fillStyle='#111';X.fillText(z.sy,x,by-2*bf)}}
 if(z.hp<z.mh){const bw=40*k,by=y-(z.h+14)*k;X.fillStyle='#400';X.fillRect(x-bw/2,by,bw,3*k);X.fillStyle='#3d3';X.fillRect(x-bw/2,by,bw*Math.max(0,z.hp/z.mh),3*k)}}}

/* ---------- emotions (every ragdoll has 1 or 2) ---------- */
const EMO={happy:'😊',sad:'😢',angry:'😠',scared:'😨',excited:'🤩',calm:'😌',bored:'😒',curious:'🤔'};
const EK=Object.keys(EMO),NOEM=['Monster','Anti Monster','Shadow','Robot','Skinwalker','Still Life','Necromancer','Digger','Skeleton','Stickman'];
const PERS={friendly:['happy','excited','calm','curious'],shy:['scared','calm','sad','curious'],jokester:['happy','excited','curious'],grumpy:['angry','bored','sad'],rude:['angry','bored','excited']};
const emOK=e=>e.k=='h'&&!e.an&&!e.z&&!e.rm&&!NOEM.includes(e.t);
const hasEm=(e,k)=>!!(e.em&&e.em.includes(k));
function setEm(e,k){if(!e.em)e.em=[];if(e.em.includes(k))return;e.em.push(k);if(e.em.length>2)e.em.shift()}
function initEm(e){const pool=PERS[e.n]||EK,a=pk(R()<.75?pool:EK);e.em=[a];if(R()<.5){let b=pk(R()<.6?pool:EK),t=0;while(b==a&&t++<8)b=pk(EK);if(b!=a)e.em.push(b)}}
window.EMOT={hasEm,setEm};

/* ---------- conversations that make sense ---------- */
const BYE=[['Well, I should get going.','Take care!'],['See you around!','Bye!'],['Catch you later.','Later! 👋'],['I have to run. Nice talking!','Same here, see you!']];
const TOP={
 weather:[['Nice weather today, isn\'t it?','It really is. Perfect for a walk.'],['Better than yesterday, anyway.','Agreed. I hope it stays like this.']],
 day:[['How is your day going?','Pretty good, just wandering around. You?'],['Same here. Nothing exciting yet.','Quiet days are underrated.']],
 food:[['I\'m getting hungry. Have you eaten?','Not yet. Let\'s find something soon.'],['Good idea. I could eat anything right now.','Me too, I\'m starving!']],
 news:[['Did you hear the news today?','No, what happened?'],['Something strange is going on out there.','That sounds worrying. Let\'s stay alert.']],
 joke:[['Want to hear a joke?','Go for it.'],['Why don\'t skeletons fight each other? They don\'t have the guts!','Ha! That is terrible. I love it.']],
 plans:[['What are you up to later?','Maybe just explore. You?'],['I might tag along, if that\'s okay.','Sure, the more the merrier.']],
 shirt:[['Nice shirt, by the way!','Thanks! Yours looks great too.'],['I\'ve had it for ages.','It suits you.']],
 builder:[['I\'m planning to build something soon.','Cool, what are you making?'],['Not sure yet. I\'ll know when I see the spot.','Let me know if you need a hand.']],
 doctor:[['Remember to look after yourself out there.','I will. Thanks, doc.'],['I\'ll patch you up if you ever need it.','That\'s comforting to know.']],
 soldier:[['Keep your eyes open, it\'s not always safe out here.','I will. Thanks for the warning.'],['I\'ll watch your back if anything happens.','Good to know someone has it.']],
 worry:[['Did you hear that noise? I\'m nervous.','Stay calm. I\'m right here.'],['Thanks... I feel safer with you around.','We\'ll look out for each other.']],
 comfort:[['I\'ve been feeling down today...','I\'m sorry to hear that. Want to talk about it?'],['Not really, just having you here helps.','Then I\'m staying right here.']],
 fight:[['You\'ve been in my way all day!','Me?! You bumped into me first!'],['Whatever. Just watch where you\'re going.','Fine. Maybe you should do the same.']],
 excited:[['I have a feeling today is going to be amazing!','What makes you so sure?'],['I don\'t know, I just feel lucky!','I hope you\'re right. I\'ll hold you to it!']],
 bored:[['I\'m so bored...','Same. There is nothing to do.'],['Want to do something fun?','Anything beats standing around.']]
};
function pickTopic(a,b){
 const em=(p,k)=>hasEm(p,k),rude=p=>p.n=='grumpy'||p.n=='rude';
 if((em(a,'angry')||em(b,'angry')||rude(a)&&rude(b))&&R()<.55)return['fight',em(a,'angry')||rude(a)?a:b];
 if((em(a,'sad')||em(b,'sad'))&&R()<.6)return['comfort',em(a,'sad')?a:b];
 if((em(a,'scared')||em(b,'scared'))&&R()<.6)return['worry',em(a,'scared')?a:b];
 if((em(a,'excited')||em(b,'excited'))&&R()<.45)return['excited',em(a,'excited')?a:b];
 if((em(a,'bored')||em(b,'bored'))&&R()<.45)return['bored',em(a,'bored')?a:b];
 if(R()<.3){const j={Builder:'builder',Doctor:'doctor',Soldier:'soldier'},t=j[a.t]||j[b.t];if(t)return[t,j[a.t]?a:b]}
 if(((a.hun!=null&&a.hun<30)||(b.hun!=null&&b.hun<30))&&R()<.6)return['food',a];
 if(hasEm(a,'happy')&&hasEm(b,'happy')&&R()<.4)return['joke',a];
 return[pk(['weather','day','news','plans','shirt','joke']),a]}
function startCv(e,o){
 if(!e||!o||e===o||isWorker(e)||isWorker(o)||(e.cv&&e.cv.on)||(o.cv&&o.cv.on))return;
 const[tp,lead]=pickTopic(e,o),A=lead,B=lead===e?o:e,ex=TOP[tp],lines=[];
 for(const[x,y]of ex){lines.push([A,x]);lines.push([B,y])}
 if(tp=='fight'&&R()<.5)lines.push([A,'Hmph.']);
 if(tp!='fight'&&R()<.85){const by=pk(BYE);lines.push([A,by[0]]);lines.push([B,by[1]])}
 let t=fr+40;const seq=[];for(const[p,x]of lines){seq.push({p,x,t});t+=95+Math.min(60,x.length*2)}
 const c={on:1,a:e,b:o,tp,seq,i:0,end:t+50,gath:fr+240,fr:0};e.cv=o.cv=c;
 e.f=sg(o.p[2].x-e.p[2].x)||e.f;o.f=-e.f;e.pz=0;o.pz=0}
function endCv(c){
 if(!c||!c.on)return;c.on=0;const a=c.a,b=c.b;if(a.cv===c)a.cv=null;if(b.cv===c)b.cv=null;
 if(!(c.i>=c.seq.length))return;
 if(c.tp=='fight'){setEm(a,'angry');setEm(b,pk(['angry','sad']));
  if(R()<.15&&a.al&&b.al&&!a.team&&!b.team){a.foe=b;b.foe=a;a.ft=b.ft=900;say(a,'Come on then! 👊');say(b,'Oh yeah?! Fight me!')}}
 else if(c.tp=='comfort'){setEm(b,'calm');setEm(a,'calm')}
 else if(c.tp=='worry'){setEm(a,'calm')}
 else if(c.tp=='joke'||c.tp=='excited'){setEm(a,'happy');setEm(b,'happy')}
 else if(R()<.4){setEm(a,'happy')}
 if(c.fr){say(a,'🤝 We are friends now!');say(b,'🤝 Friends!');setEm(a,'happy');setEm(b,'happy')}}
function cvHold(e,c){
 const p=c.a===e?c.b:c.a;
 if(!e.al||!p||!p.al||p.rm||e.rm||e.in||p.in||e.stun>0||p.stun>0||e.comp||p.comp||e.foe||p.foe||e.burn>0||p.burn>0||e.z||p.z||e.team||p.team||isWorker(e)||isWorker(p)||fr>c.end){endCv(c);return false}
 const dx=p.p[2].x-e.p[2].x;
 if(Math.abs(dx)>520||Math.abs(p.p[2].y-e.p[2].y)>260){endCv(c);return false}
 if((fr+e.id)%20==0&&find(e,foeOf,280)){say(e,pk(['Uh oh, we have company!','We should go!']));endCv(c);return false}
 e.dir=0;e.fgt=0;e.run=0;e.pz=0;e.f=sg(dx)||e.f;e.aim=e.f>0?0:Math.PI;
 const gap=Math.max(70,Math.abs(e.sc*e.s||1)*45+Math.abs(p.sc*p.s||1)*45);
 if(Math.abs(dx)>gap&&fr<c.gath)e.dir=sg(dx);
 if(c.a===e){while(c.i<c.seq.length&&fr>=c.seq[c.i].t){const q=c.seq[c.i++];if(q.p.al&&!q.p.in){say(q.p,q.x);if(!q.p.an)q.p.f=sg((q.p===e?p:e).p[2].x-q.p.p[2].x)||q.p.f}}}
 return true}
{const _ai=ai;ai=function(e){const c=e.cv;if(c&&c.on&&e.k=='h'){if(cvHold(e,c))return}_ai(e)}}
{const _tk=talk;talk=function(e,h){if(--e.tk>0||e.t!='Human')return;e.tk=rr(250,600);if(e.cv&&e.cv.on)return;
 const o=find(e,q=>!foeOf(q)&&q.t=='Human'&&!(q.cv&&q.cv.on)&&!q.team&&!isWorker(q),140);if(!o||isWorker(e))return;startCv(e,o)}}
window.startCvX=startCv;

/* ---------- giant ragdolls: 10 to 25 units tall (1 unit = one person = 80px) ---------- */
let GH=0;const GHL=['Normal','10-25 units (random)','10 units','25 units'];
function giantize(e,r){const p=e.p,px=p[2].x,py=Math.max(p[8].y,p[10].y);for(const q of p){q.x=px+(q.x-px)*r;q.y=py+(q.y-py)*r;q.px=px+(q.px-px)*r;q.py=py+(q.py-py)*r;q.r*=r}for(const c of e.c)c[2]*=r;e.sc*=r;e.giant=r}
let _gt=0;
{const _sp=spawn;spawn=function(sl,i,x,y){
 if(!GH||sl!=0)return _sp.apply(this,arguments);
 const n0=E.length,rv=_sp.apply(this,arguments),nw=E.slice(n0).filter(e=>e.k=='h'&&!e.an&&!e.giant&&Math.abs(e.sc-1)<1e-9);
 if(!nw.length)return rv;
 const rs=nw.map(()=>GH==2?10:GH==3?25:rr(10,25)),tot=rs.reduce((a,b)=>a+26*b,0);let cur=nw[0].p[2].x-tot/2;
 nw.forEach((e,k)=>{giantize(e,rs[k]);const w=26*rs[k],dx=cur+w/2-e.p[2].x;cur+=w;if(nw.length>1)for(const q of e.p){q.x+=dx;q.px+=dx}});
 if(fr-_gt>1500){_gt=fr;toast('🗿 Giant ragdoll! Zoom out with － to see it')}
 return rv}}
mkT(v=>'🗿 Ragdoll height: '+GHL[v],()=>GH,()=>{GH=(GH+1)%4;toast('Ragdolls now spawn '+GHL[GH].toLowerCase()+(GH?' tall':' size'))});
SV_PR.push(['RDX11',()=>({GH,EMON}),v=>{if(!v||typeof v!='object')return;if(typeof v.GH=='number')GH=Math.max(0,Math.min(3,v.GH|0));if('EMON'in v)EMON=v.EMON?1:0;for(const f of TUPD)f()}]);

/* ---------- emotion upkeep + door animation ---------- */
let EMON=1;
mkT(v=>'😊 Show emotions: '+(v?'On':'Off'),()=>EMON,()=>{EMON^=1});
{const _st=step;step=function(){_st();
 for(const e of E){if(!emOK(e)||!e.al)continue;if(!e.em)initEm(e);
  if(e._hp!=null&&e.hp<e._hp-6){setEm(e,R()<.55?'scared':'angry')}e._hp=e.hp;
  if((fr+e.id)%420==0&&R()<.3){const k=pk(PERS[e.n]||EK);e.em.length>1&&R()<.5?e.em[R()<.5?0:1]=k:setEm(e,k);if(e.em[0]==e.em[1])e.em.pop()}
  if(e.hun!=null&&e.hun<18&&(fr+e.id)%240==0)setEm(e,'angry')}
 for(const b of SB){if(b.t!='Door')continue;if(b.x0==null)b.x0=b.x;const tg=b.open?1:0,o=b.o||0;b.o=o<tg?Math.min(tg,o+.045):Math.max(tg,o-.045);b.x=b.x0+(b.d||1)*b.w*.98*b.o}}}
{const _dr=draw;draw=function(){_dr();if(!EMON||T3.on)return;X.save();X.setTransform(1,0,0,1,0,0);X.textAlign='center';X.textBaseline='middle';
 for(const e of E){if(!e.em||!e.al||e.in||e.rm||!e.p||!e.p[0])continue;const q=e.p[0],s=Math.max(1,(e.sc||1)*(e.s||1)),fs=Math.min(54,15*cam.z*s),x=sx(q.x),y=sy(q.y)-(30*s*cam.z+fs*.7+(HBAR?10:2));
  if(fs<2||x<-60||x>W+60||y<-60||y>H+60)continue;X.font=fs+'px system-ui';X.fillText(e.em.map(k=>EMO[k]).join(''),x,y)}
 X.restore()}}

/* ---------- sliding door: only opens when the player double-clicks it ---------- */
S[3][2].push('Sliding Door');
{const _sp=spawn;spawn=function(sl,i,x,y){
 if(sl!=3||S[3][2][i]!='Sliding Door'||SAFE(()=>DEL||DRG||PM||TRM))return _sp.apply(this,arguments);
 snd(600,.05,'sine',.04,1.5);if(SAFE(()=>st.build))x=Math.round(x/20)*20;
 const DWd=110,DHh=140,WW=150,WH=300,g=px=>-hgt(px),dir=R()<.5?1:-1;
 const mk=(t,cx,w,h,extra)=>{const b=Object.assign({t,x:cx,y:g(cx)-h/2,w,h,d:1},extra||{});SB.push(b);return b};
 mk('Wall',x-DWd/2-WW/2,WW,WH);mk('Wall',x+DWd/2+WW/2,WW,WH);
 const lt=mk('Wall',x,DWd,WH-DHh);lt.y=g(x)-DHh-(WH-DHh)/2;
 mk('Door',x,DWd,DHh,{d:dir,x0:x,open:0,o:0});
 toast('🚪 Double-click the sliding door to open it');return}}
{const _dB=drawB;drawB=function(b){
 if(b.t!='Wall'&&b.t!='Door'){_dB(b);return}
 const k=cam.z,x=sx(b.x),y=sy(b.y),w=b.w*k,h=b.h*k;X.lineWidth=2*k;X.strokeStyle='#333';
 if(b.t=='Wall'){X.fillStyle='#8d5b45';X.fillRect(x-w/2,y-h/2,w,h);X.strokeRect(x-w/2,y-h/2,w,h);X.strokeStyle='rgba(0,0,0,.25)';X.lineWidth=k;
  X.beginPath();for(let r=0;r<b.h/20;r++){const yy=y-h/2+r*20*k;X.moveTo(x-w/2,yy);X.lineTo(x+w/2,yy);for(let c=(r%2?10:0);c<b.w;c+=40){X.moveTo(x-w/2+c*k,yy);X.lineTo(x-w/2+c*k,yy+20*k)}}X.stroke();return}
 X.fillStyle='#98a6b4';X.fillRect(x-w/2,y-h/2,w,h);X.strokeRect(x-w/2,y-h/2,w,h);
 X.strokeStyle='rgba(0,0,0,.28)';X.lineWidth=k*1.5;X.beginPath();for(let i=1;i<5;i++){X.moveTo(x-w/2+i*w/5,y-h/2);X.lineTo(x-w/2+i*w/5,y+h/2)}X.stroke();
 X.fillStyle='#cfe8f6';X.fillRect(x-w*.32,y-h*.32,w*.64,h*.16);X.fillStyle='#333';X.fillRect(x+(b.d>0?-1:1)*w*.4-3*k,y-6*k,6*k,28*k);
 X.fillStyle='#f4c430';X.fillRect(x-w/2,y+h/2-8*k,w,8*k);
 if(!b.open&&b.o<.02){X.fillStyle='rgba(0,0,0,.55)';X.font='bold '+Math.max(10,15*k)+'px system-ui';X.textAlign='center';X.textBaseline='middle';X.fillText('2x tap',x,y+h*.1)}}}
{let last={t:0,x:0,y:0,b:null};
 addEventListener('pointerdown',e=>{if(e.target!==C||!e.isPrimary||e.button!=0)return;
  if(SAFE(()=>DEL||DRG||PM||TRM||FZM||RPM||st.build))return;
  let px,py;T3.gnd=1;try{px=wx(e.clientX);py=wy(e.clientY)}catch(_){return}finally{T3.gnd=0}
  const b=SB.find(q=>q.t=='Door'&&Math.abs(px-q.x)<q.w/2+8&&Math.abs(py-q.y)<q.h/2+16),n=Date.now();
  if(!b){last={t:0,x:0,y:0,b:null};return}
  e.stopImmediatePropagation();e.preventDefault();
  if(last.b===b&&n-last.t<450&&Math.hypot(e.clientX-last.x,e.clientY-last.y)<45){b.open=b.open?0:1;snd(b.open?300:260,.5,'sawtooth',.05,.6);toast(b.open?'🚪 Door sliding open':'🚪 Door closing');last={t:0,x:0,y:0,b:null}}
  else last={t:n,x:e.clientX,y:e.clientY,b}},true)}

LOGS.push(['🏎 Tesla Roadster, emotions, real conversations, giants & the sliding door',[
'Tesla Roadster: new car in the Vehicles tab. A low, fast open-top sports car (speed 8.5, 500 health). Drive it from the double-tap menu like the other cars.',
'Emotions: every ragdoll has 1 or 2 emotions shown as emoji above its head (happy, sad, angry, scared, excited, calm, bored, curious). They depend on personality and change when ragdolls get hurt, hungry, talk, argue or make friends. Settings: Show emotions On/Off.',
'Conversations: ragdolls now hold real back-and-forth chats where every reply answers the line before it. Angry ones argue (and sometimes fight), sad ones get comforted, scared ones get reassured, builders talk shop. Friends say so at the end.',
'Talking: two ragdolls that are chatting walk up to each other, stop, face each other and stay put until the conversation ends. They stop early if a fight, fire or monster shows up.',
'Spawn amount: fixed. x5, x10 and x25 now really spawn that many at once.',
'Ragdoll height: Settings > Ragdoll height spawns ragdolls 10-25 units tall (random), exactly 10 or exactly 25 (1 unit = one normal person). The Size sliders for humans now go up to 25 too.',
'Builders on a team no longer need wood to build.',
'Sliding Door: in the Props tab. It spawns a brick wall with a door that slides sideways. It stays shut for everyone until you double-tap or double-click it, and double-tap again to close it.']]);
})();

/* ===== ADD-ON 12: sturdier collisions (planks, fast movers) + Spike Ball ===== */
(function(){
const hyp=Math.hypot;
/* planks used to be two bare end points: things fell through the middle. Treat them as real bars. */
function segCol(){
 if(T3.on)return;
 let pls=null;for(const q of E)if(q.t=='Plank'&&!q.in&&!q.rm&&q.p&&q.p.length==2)(pls||(pls=[])).push(q);
 if(!pls)return;
 for(const Q of pls){const a=Q.p[0],b=Q.p[1],sx_=b.x-a.x,sy_=b.y-a.y,L2=sx_*sx_+sy_*sy_;if(L2<1)continue;
  const L=Math.sqrt(L2),rs=(a.r+b.r)/2,nxs=-sy_/L,nys=sx_/L,
   x0=Math.min(a.x,b.x,a.px,b.px)-rs-4,x1=Math.max(a.x,b.x,a.px,b.px)+rs+4,y0=Math.min(a.y,b.y,a.py,b.py)-rs-4,y1=Math.max(a.y,b.y,a.py,b.py)+rs+4;
  for(const A of E){if(A===Q||A.in||A.rm||A.bx||A.k=='i'||A.t=='Plank'||A.sk||!A.p)continue;
   for(const p of A.p){const sp=hyp(p.x-p.px,p.y-p.py),m=p.r+rs;
    if(Math.max(p.x,p.px)<x0-p.r||Math.min(p.x,p.px)>x1+p.r||Math.max(p.y,p.py)<y0-p.r||Math.min(p.y,p.py)>y1+p.r)continue;
    let u=((p.x-a.x)*sx_+(p.y-a.y)*sy_)/L2;const u0=u;u=u<0?0:u>1?1:u;
    const cx=a.x+sx_*u,cy=a.y+sy_*u,dx=p.x-cx,dy=p.y-cy,d=Math.sqrt(dx*dx+dy*dy);
    const sP=(b.px-a.px)*(p.py-a.py)-(b.py-a.py)*(p.px-a.px),sN=sx_*(p.y-a.y)-sy_*(p.x-a.x);
    const tun=sP*sN<0&&u0>-.05&&u0<1.05&&d<m+sp+8;
    if(!tun&&d>=m)continue;
    let nx,ny;if(tun){const s=sP>0?1:-1;nx=nxs*s;ny=nys*s}else if(d>.001){nx=dx/d;ny=dy/d}else{const s=sP>=0?1:-1;nx=nxs*s;ny=nys*s}
    const vn=(p.x-p.px)*nx+(p.y-p.py)*ny,cxn=(cx+nx*m-p.x),cyn=(cy+ny*m-p.y);
    p.x+=cxn*.75;p.y+=cyn*.75;a.x-=cxn*.25*(1-u);a.y-=cyn*.25*(1-u);b.x-=cxn*.25*u;b.y-=cyn*.25*u;
    if(vn<0){const k=1+(A.bn?.6:0);p.px+=nx*vn*k;p.py+=ny*vn*k}
    if(ny<-.4){p.px+=(p.x-p.px)*.12;if(A.k=='h'&&(p===A.p[8]||p===A.p[10]))A.gl=Math.min(A.gl||0,cy-rs)}}}}}
/* very fast things (thrown, exploded, shot) used to skip right over each other between two frames */
function fastCol(){
 if(T3.on)return;
 let fast=null;
 for(const A of E){if(A.in||A.rm||A.sk||A.bx||!A.p)continue;for(const a of A.p)if(Math.abs(a.x-a.px)+Math.abs(a.y-a.py)>9)(fast||(fast=[])).push([A,a])}
 if(!fast)return;
 for(const[A,a]of fast){const ax=a.x-a.px,ay=a.y-a.py;
  for(const Q of E){if(Q===A||Q.in||Q.rm||Q.sk||Q.bx||!Q.p||Q.k=='i'&&A.k=='h'||A.k=='i'&&Q.k=='h'||(!RCOL&&A.k=='h'&&Q.k=='h')||(A.k=='h'&&Q.t=='Chair')||(Q.k=='h'&&A.t=='Chair')||Q.t=='Plank'||A.t=='Plank')continue;
   if(Math.abs(A.p[0].x-Q.p[0].x)>700)continue;
   for(const b of Q.p){const rx=a.px-b.px,ry=a.py-b.py,vx=ax-(b.x-b.px),vy=ay-(b.y-b.py),vv=vx*vx+vy*vy;if(vv<4)continue;
    const t=-(rx*vx+ry*vy)/vv;if(t<=0||t>=1)continue;
    const cx=rx+vx*t,cy=ry+vy*t,d2=cx*cx+cy*cy,m=a.r+b.r;if(d2>=m*m)continue;
    if(hyp(a.x-b.x,a.y-b.y)<m)continue; /* still overlapping: the normal solver already pushes them apart */
    const tc=Math.max(0,t-Math.sqrt(m*m-d2)/Math.sqrt(vv)),wa=A.wt||1,wb=Q.wt||1,sa=wb/(wa+wb),sb=wa/(wa+wb);
    if(a.hitF===fr||b.hitF===fr)continue;a.hitF=b.hitF=fr; /* one fast hit per point per frame, so crowds cannot stack speed */
    a.x=a.px+ax*tc;a.y=a.py+ay*tc;
    a.px=a.x-ax*.35*sa;a.py=a.y-ay*.35*sa;
    b.px-=ax*.45*sb;b.py-=ay*.45*sb}}}}
{const _st=step;step=function(){_st();segCol();segCol();fastCol();spikes();speedCap()}}
/* safety net: nothing may move so fast that it leaves the map in a blink */
function speedCap(){for(const e of E){if(e.in||e.rm||e.k!='h'||!e.p)continue;for(const p of e.p){if(!isFinite(p.x+p.y)){p.x=cam.x;p.y=-hgt(cam.x)-60;p.px=p.x;p.py=p.y}else if(!isFinite(p.px+p.py)){p.px=p.x;p.py=p.y}if(p.y<SP0)continue;const vx=p.x-p.px,vy=p.y-p.py,v=hyp(vx,vy);if(v>60){p.px=p.x-vx*60/v;p.py=p.y-vy*60/v}}}}

/* ---------- Spike Ball ---------- */
NPR['Spike Ball']=[20,'',0];S[3][2].push('Spike Ball');
{const _sp=spawn;spawn=function(sl,i,x,y){const n0=E.length,r=_sp.apply(this,arguments);if(sl==3&&S[3][2][i]=='Spike Ball')for(const e of E.slice(n0))if(e.t=='Spike Ball'){e.wt=1.6;e.p[0].r=20}return r}}
{const _dO=drawO;drawO=function(e){if(e.t!='Spike Ball'||e.k!='o'){_dO(e);return}
 const a=e.p[0],x=sx(a.x),y=sy(a.y),k=cam.z,r=a.r*k,rot=a.x*.03+a.y*.01;
 X.save();X.translate(x,y);X.rotate(rot);
 X.fillStyle='#8b8f98';X.strokeStyle='#2a2c31';X.lineWidth=Math.max(1,1.5*k);
 for(let i=0;i<12;i++){const t=i*Math.PI/6;X.save();X.rotate(t);X.beginPath();X.moveTo(-r*.28,-r*.85);X.lineTo(0,-r*1.5);X.lineTo(r*.28,-r*.85);X.closePath();X.fill();X.stroke();X.restore()}
 const g=X.createRadialGradient(-r*.3,-r*.3,r*.1,0,0,r);g.addColorStop(0,'#c9ced6');g.addColorStop(1,'#4a4e57');
 X.fillStyle=g;X.beginPath();X.arc(0,0,r,0,7);X.fill();X.stroke();
 X.fillStyle='#2a2c31';X.beginPath();X.arc(0,0,r*.18,0,7);X.fill();
 X.restore()}}
function spikes(){
 for(const s of E){if(s.t!='Spike Ball'||s.in||s.rm||!s.p)continue;const c=s.p[0];
  for(const e of E){if(e.k!='h'||!e.al||e.in||e.rm||e.imm||(e.spc||0)>fr)continue;
   for(const q of e.p){const dx=q.x-c.x,dy=q.y-c.y,d=hyp(dx,dy);if(d<c.r+q.r+9){
    const rv=hyp((q.x-q.px)-(c.x-c.px),(q.y-q.py)-(c.y-c.py));
    hurt(e,Math.min(40,5+rv*1.6),q,dx/(d||1)*2,dy/(d||1)*2-1);e.spc=fr+16;
    q.px-=dx/(d||1)*3;q.py-=dy/(d||1)*3+1.5;break}}}}}
})();

/* ===== ADD-ON: limb collisions (bones are solid, not just joints) ===== */
(function(){
const hyp=Math.hypot;
const inv=e=>1/((e.wt||1)*(e.sc||1));
const BD=[];
/* ---- collision damage: hurt scales with how fast things hit (relative speed along the contact) ---- */
let CDMG=1;const IT=13; /* px/frame below this is a bump, not an injury */
window.IMPACT_ON=()=>CDMG;
function hitOne(e,p,o,s,nx,ny){
 if(e.k!='h'||!e.al||e.in||e.rm||e.t=='Stickman'||(e.imc||0)>fr||p.imF===fr)return;
 if(o.k=='i'||o.b)return;
 const mE=(e.wt||1)*(e.sc||1),mO=(o.wt||1)*(o.sc||1)*(o.k=='h'?1:(o.m||1)),
  mf=Math.max(.35,Math.min(2.2,mO/(mO+mE)*2));
 let d=(s-IT)*1.4*mf;if(p===e.p[0])d*=1.3;
 if(d<1)return;d=Math.min(d,50);
 p.imF=fr;e.imc=fr+30;
 hurt(e,d,p,nx*Math.min(3,s*.15),ny*Math.min(3,s*.15))}
/* joint-vs-joint, called from the main solver before it separates the two points (a goes from a to b along n) */
window.IMPACT=function(A,a,Q,b,nx,ny){
 if(!CDMG||st.build)return;
 const s=((a.x-a.px)-(b.x-b.px))*nx+((a.y-a.py)-(b.y-b.py))*ny;
 if(s<IT)return;
 hitOne(A,a,Q,s,-nx,-ny);hitOne(Q,b,A,s,nx,ny)};
try{mkT(v=>'💥 Collision damage: '+(v?'On':'Off'),()=>CDMG,()=>{CDMG^=1});SV_PR.push(['CDMG',()=>CDMG,v=>{CDMG=v?1:0}])}catch(_){}

/* one box per body (positions + speed), so far-apart bodies cost nothing */
function gather(){
 BD.length=0;
 for(const e of E){
  if(e.k!='h'||e.in||e.rm||e.bur||e.jy||!e.p||!e.c)continue;
  let x0=1e9,y0=1e9,x1=-1e9,y1=-1e9,sp=0,mr=0;
  for(const p of e.p){
   if(p.x<x0)x0=p.x;if(p.x>x1)x1=p.x;if(p.y<y0)y0=p.y;if(p.y>y1)y1=p.y;
   p.q0x=p.px;p.q0y=p.py; /* where it was at the start of the frame: fixed reference for "which side was I on" */
   const v=Math.abs(p.x-p.px)+Math.abs(p.y-p.py);if(v>sp)sp=v;if(p.r>mr)mr=p.r}
  const pad=sp+mr*2+8;
  BD.push({e,x0:x0-pad,y0:y0-pad,x1:x1+pad,y1:y1+pad,w:inv(e)})}}
/* points of body A against the limbs (bones) of body Q */
function pointsVsLimbs(A,wA,Q,wQ){
 const P=A.p,K=Q.p,cu=Q.cu;
 for(const c of Q.c){
  const i0=c[0],i1=c[1];if(cu&&cu[i0+'-'+i1])continue;
  const a=K[i0],b=K[i1];if(!a||!b)continue;
  const sx=b.x-a.x,sy=b.y-a.y,L2=sx*sx+sy*sy;if(L2<9)continue;
  const rs=(a.r+b.r)*.5,
   bx0=Math.min(a.x,b.x,a.q0x,b.q0x)-rs-4,bx1=Math.max(a.x,b.x,a.q0x,b.q0x)+rs+4,
   by0=Math.min(a.y,b.y,a.q0y,b.q0y)-rs-4,by1=Math.max(a.y,b.y,a.q0y,b.q0y)+rs+4;
  for(const p of P){
   const pr=p.r;
   if(Math.max(p.x,p.q0x)+pr<bx0||Math.min(p.x,p.q0x)-pr>bx1||Math.max(p.y,p.q0y)+pr<by0||Math.min(p.y,p.q0y)-pr>by1)continue;
   const u0=((p.x-a.x)*sx+(p.y-a.y)*sy)/L2;
   /* the two ends are already handled by the joint-vs-joint circles; the gap between them is ours */
   if(u0<.1||u0>.9)continue;
   const cx=a.x+sx*u0,cy=a.y+sy*u0,dx=p.x-cx,dy=p.y-cy,d=Math.sqrt(dx*dx+dy*dy),m=pr+rs,
    al=1-u0,be=u0,
    vpx=p.x-p.px,vpy=p.y-p.py,
    vax=a.x-a.px,vay=a.y-a.py,vbx=b.x-b.px,vby=b.y-b.py,
    bvx=vax*al+vbx*be,bvy=vay*al+vby*be,
    rx=vpx-bvx,ry=vpy-bvy,rsp=Math.sqrt(rx*rx+ry*ry);
   /* which side of the limb was the point on a moment ago? (stops fast limbs slicing through each other) */
   const sP=(b.q0x-a.q0x)*(p.q0y-a.q0y)-(b.q0y-a.q0y)*(p.q0x-a.q0x),sN=sx*(p.y-a.y)-sy*(p.x-a.x);
   const slice=sP*sN<0&&d<m+rsp+6;
   if(!slice&&d>=m)continue;
   const L=Math.sqrt(L2),tnx=-sy/L,tny=sx/L;
   let nx,ny;
   if(slice){const s=sP>0?1:-1;nx=tnx*s;ny=tny*s}
   else if(d>.001){nx=dx/d;ny=dy/d}
   else{const s=sP>=0?1:-1;nx=tnx*s;ny=tny*s}
   /* depth along the normal; a slice is pushed all the way back to the side it came from */
   let pen=slice?m-(dx*nx+dy*ny):m-d;
   if(pen<=0)continue;if(pen>14)pen=14;
   const w=wA+wQ*(al*al+be*be);if(w<=0)continue;
   const lam=pen*(slice?1:.7)/w;
   /* positions */
   p.x+=nx*lam*wA;p.y+=ny*lam*wA;
   a.x-=nx*lam*wQ*al;a.y-=ny*lam*wQ*al;b.x-=nx*lam*wQ*be;b.y-=ny*lam*wQ*be;
   /* velocities: remove the approach speed (a little bounce on hard hits), keep light friction.
      px/py are rebuilt from the OLD velocity so the push-out itself adds no energy. */
   const rvn=rx*nx+ry*ny;let dvn=0;
   if(CDMG&&!st.build&&rvn<-IT){hitOne(A,p,Q,-rvn,nx,ny);hitOne(Q,u0<.5?a:b,A,-rvn,-nx,-ny)}
   if(rvn<0)dvn=-(1+(rvn<-3?.2:0))*rvn/w;
   const tx=rx-rvn*nx,ty=ry-rvn*ny,kt=.12/w;
   const fpx=nx*dvn*wA-tx*kt*wA,fpy=ny*dvn*wA-ty*kt*wA,
    fax=-nx*dvn*wQ*al+tx*kt*wQ*al,fay=-ny*dvn*wQ*al+ty*kt*wQ*al,
    fbx=-nx*dvn*wQ*be+tx*kt*wQ*be,fby=-ny*dvn*wQ*be+ty*kt*wQ*be;
   p.px=p.x-(vpx+fpx);p.py=p.y-(vpy+fpy);
   a.px=a.x-(vax+fax);a.py=a.y-(vay+fay);
   b.px=b.x-(vbx+fbx);b.py=b.y-(vby+fby)}}}
function limbCol(){
 if(T3.on||!RCOL)return;
 gather();const n=BD.length;if(n<2)return;
 for(let pass=0;pass<2;pass++)
  for(let i=0;i<n;i++){const A=BD[i];
   for(let j=i+1;j<n;j++){const Q=BD[j];
    if(A.x1<Q.x0||Q.x1<A.x0||A.y1<Q.y0||Q.y1<A.y0)continue;
    if(A.e.grab===Q.e||Q.e.grab===A.e)continue;
    pointsVsLimbs(A.e,A.w,Q.e,Q.w);pointsVsLimbs(Q.e,Q.w,A.e,A.w)}}}
{const _st=step;step=function(){_st();limbCol()}}
LOGS.push(['🦴 Solid limbs',['Ragdoll limbs are now solid along their whole length, not just at the joints. Arms and legs can no longer poke through other bodies between two joints, and fast swings or throws are stopped by a limb instead of slicing through it.','Resting contact is calmer: bodies lying on or against each other no longer micro-bounce, and the body-vs-body solver runs every pass when the scene is small. Follows the Ragdoll collision setting.']]);
LOGS.push(['💥 Collision damage',['Ragdolls now get hurt when something hits them hard. Damage grows with how fast the hit was and how heavy the thing was (a thrown crate or a flying ragdoll hurts more than a nudge), and head hits hurt extra. Slow bumps and walking into each other do nothing.','Toggle it in Settings: 💥 Collision damage.']]);
})();

/* ===== ADD-ON: Spider (Animals slot): starts small, eats people, gets bigger with every meal ===== */
(function(){
AN.Spider={hp:60,sc:.55,ws:.5,cs:1.25,rng:40,c:30,d:10,sight:1100};
ANS.Spider=['#2b2230','#1a1418','#6b1020'];LNA.Spider=['*hiss*','🕷','Skitter skitter...'];
if(!S[8][2].includes('Spider')){S[8][2].push('Spider');try{ui()}catch(_){}}
const MAXSC=8,GROW=1.15;
const onGround=e=>Math.max(e.p[8].y,e.p[10].y)+e.p[8].r>=-hgt(e.p[2].x)-8;
/* pick the next meal: anyone who is not an animal and not too big for this spider (bodies count too, but people alive are preferred) */
function pickMeal(e){
 const h=e.p[2];let best=null,bd=(1000+e.sc*350)*RK(e);
 for(const o of E){
  if(o===e||o.k!='h'||o.in||o.rm||o.an||o.t=='Spider'||o.imm||!o.p||o.p.length<11)continue;
  if(o.sc>Math.max(1.25,e.sc*1.5))continue;
  if(typeof gd2!='undefined'&&gd2&&gd2.e===o)continue;
  if(!zReach(e,o,1.5))continue;
  if(E.some(s=>s!==e&&s.t=='Spider'&&s.spe>0&&s.tg===o))continue;
  let d=Math.abs(o.p[2].x-h.x)+Math.abs(o.p[2].y-h.y)*.5;if(!o.al)d*=1.6;
  if(d<bd){bd=d;best=o}}
 return best}
function devour(e,t){
 const q=t.p[1];blood(q.x,q.y,45);organs(q.x,q.y,6);snd(90,.3,'sawtooth',.1,.4);
 if(typeof gd2!='undefined'&&gd2&&gd2.e===t)gd2=null;
 rm(t);e.tg=0;e.eaten=(e.eaten||0)+1;e.acd=40;
 e.mh+=70;e.hp=Math.min(e.mh,e.hp+70);
 const k=Math.min(GROW,MAXSC/e.sc);
 if(k>1.005&&window.SIZE){window.SIZE(e,k);shake=Math.max(shake,3+e.sc)}
 say(e,pk(['😋 Yum!','🕷 More...','*munch*']))}
function spAI(e){
 const h=e.p[2];
 if(e.burn>0){e.burn--;dmg(e,.2);G.push({x:h.x+rr(-8,8),y:h.y+rr(-30,10),vx:0,vy:-1,l:20,k:'f',r:5,c:pk(['#f80','#fc2'])})}
 if(!pre(e))return;
 e.ch=0;if(!(e.acd>0))e.acd=0;else e.acd--;
 /* eating: the victim is held at the mouth, bitten over and over, then swallowed */
 if(e.spe>0){
  const t=e.tg;
  if(!t||t.rm||t.in||!E.includes(t)){e.spe=0;e.tg=0;return}
  e.dir=0;e.ch=1;e.spe--;
  const k=e.sc*.9,c=70-e.spe,q=t.p[1];
  q.x=q.px=h.x+e.f*32*k+Math.sin(c*.9)*e.sc*2;q.y=q.py=h.y-8*k+Math.cos(c*1.2)*e.sc*1.5;
  if(t.al){t.stun=Math.max(t.stun,8);t.foe=0;t.go=0;t.dir=0}
  if(c%10==5){if(t.al){hurt(t,2+e.sc*1.5,q,0,0);say(t,pk(['AAAGH!','Put me down!','HELP!','It\'s eating me!']))}blood(q.x,q.y,4,e.f*1.5,-1);snd(rr(300,500),.06,'sawtooth',.05,.5)}
  if(e.spe==0)devour(e,t);
  return}
 const T=pickMeal(e);
 if(!T){wander(e);e.aim=e.f>0?0:Math.PI;if(R()<.003)say(e,pk(LNA.Spider));return}
 const dx=T.p[2].x-h.x,dy=T.p[2].y-h.y,rc=e.sc*34+T.sc*14;
 e.f=sg(dx)||e.f;e.aim=e.f>0?0:Math.PI;e.ch=1;e.dir=Math.abs(dx)>rc*.6?e.f:0;
 /* grab */
 if(Math.abs(dx)<rc&&Math.abs(dy)<e.sc*60+T.sc*50&&e.acd<=0){
  e.spe=70;e.tg=T;e.dir=0;e.acd=0;
  if(T.al){hurt(T,6+e.sc*2,T.p[1],e.f*2,-2);say(T,'AAAH! A SPIDER!')}
  snd(300,.2,'sawtooth',.09,.5);say(e,'🕷 *hiss*');return}
 /* pounce */
 if(e.acd<=0&&onGround(e)&&Math.abs(dx)>e.sc*70&&Math.abs(dx)<e.sc*60+240&&Math.abs(dy)<200){
  const vx=e.f*(8+Math.min(5,e.sc)),vy=-10;for(const p of e.p){p.px=p.x-vx;p.py=p.y-vy}
  e.acd=80;e.ic=90;snd(500,.15,'square',.05,1.6)}}
/* hook into the AI and the drawing */
const _ai=ai;ai=function(e){if(e.t=='Spider'&&e.al&&!e.z&&!e.in&&e.p&&e.p.length>=11){spAI(e);return}return _ai.apply(this,arguments)};
function drawSpider(e){
 const z=cam.z,p=e.p,f=e.f||1,U=z*e.sc*1.5*(e.s||1),al=e.al,
  mv=al?Math.min(1,Math.abs(e.sp||0)/.25):0,ph=e.ph||0,eat=e.spe>0,
  gy=sy(Math.max(p[8].y,p[10].y)+p[8].r),hx=sx(p[2].x);
 X.save();
 let by;
 if(al){X.translate(hx,gy);by=-17*U}
 else{const a=Math.atan2(p[0].y-p[2].y,p[0].x-p[2].x)+Math.PI/2;X.translate(sx(p[2].x),sy(p[2].y));X.rotate(a);by=0}
 X.scale(f,1);X.lineCap='round';X.lineJoin='round';
 const OL='#0d0a0e',LEG='#241a26',curl=al?0:1;
 /* eight legs */
 for(let i=0;i<8;i++){
  const lean=(i-3.5)/3.5,bx=lean*4.5*U,pha=ph+i*1.57,
   fx=lean*(curl?10:31)*U+(curl?0:Math.sin(pha)*7*U*mv),fy=curl?by-24*U:-Math.max(0,Math.cos(pha))*6*U*mv,
   kx=bx+lean*(curl?12:19)*U+(i%2?2:-2)*U,ky=by-(curl?18:14)*U;
  X.strokeStyle=OL;X.lineWidth=3.6*U;X.beginPath();X.moveTo(bx,by);X.lineTo(kx,ky);X.lineTo(fx,fy);X.stroke();
  X.strokeStyle=LEG;X.lineWidth=2*U;X.beginPath();X.moveTo(bx,by);X.lineTo(kx,ky);X.lineTo(fx,fy);X.stroke()}
 /* abdomen, thorax, head */
 X.fillStyle='#2b2230';X.strokeStyle=OL;X.lineWidth=1.4*U;
 X.beginPath();X.ellipse(-9*U,by-3*U,13*U,10*U,0,0,7);X.fill();X.stroke();
 X.fillStyle='#b01630';X.beginPath();X.moveTo(-9*U,by-9*U);X.lineTo(-5*U,by-3*U);X.lineTo(-9*U,by+3*U);X.lineTo(-13*U,by-3*U);X.closePath();X.fill();
 X.fillStyle='#352a3b';X.beginPath();X.ellipse(5*U,by-1*U,8*U,6.5*U,0,0,7);X.fill();X.stroke();
 X.fillStyle='#3d3042';X.beginPath();X.ellipse(12*U,by-1.5*U,5.5*U,5*U,0,0,7);X.fill();X.stroke();
 /* eyes and fangs */
 X.fillStyle=!al?'#999':eat?'#ffd23a':'#ff2a2a';
 if(al){for(const[ex,ey,er]of[[13,-4,1.5],[15.5,-2.5,1.2],[11,-5.5,1.1],[14,-6,.9]]){X.beginPath();X.arc(ex*U,by+ey*U,er*U,0,7);X.fill()}}
 else{X.strokeStyle='#999';X.lineWidth=1*U;X.beginPath();X.moveTo(11*U,by-5*U);X.lineTo(15*U,by-1*U);X.moveTo(15*U,by-5*U);X.lineTo(11*U,by-1*U);X.stroke()}
 X.fillStyle='#fff';const op=eat?2.6*U:.8*U;
 X.beginPath();X.moveTo(15.5*U,by+1*U);X.lineTo(17*U,by+1*U);X.lineTo(16.5*U,by+3.6*U+op);X.closePath();X.fill();
 X.beginPath();X.moveTo(13*U,by+1.4*U);X.lineTo(14.6*U,by+1.4*U);X.lineTo(14.2*U,by+3.8*U+op);X.closePath();X.fill();
 X.restore();
 /* web thread to whatever it is eating */
 if(eat&&e.tg&&e.tg.p&&!e.tg.rm){const q=e.tg.p[1];X.strokeStyle='rgba(240,240,255,.8)';X.lineWidth=Math.max(1,z);X.beginPath();X.moveTo(hx+f*14*U,gy-17*U);X.lineTo(sx(q.x),sy(q.y));X.stroke()}
 if(al){const w=Math.max(30,34*U),x=hx,y=gy-36*U;
  if(e.hp<e.mh){X.fillStyle='#400';X.fillRect(x-w/2,y,w,4*z);X.fillStyle='#3d3';X.fillRect(x-w/2,y,w*Math.max(0,e.hp/e.mh),4*z)}
  if(e.eaten){X.fillStyle='#fff';X.font='bold '+Math.max(10,11*z)+'px system-ui';X.textAlign='center';X.fillText('🕷 '+e.eaten+' eaten',x,y-4*z)}}}
{const _dP=drawP;drawP=function(e){if(e.t=='Spider'&&e.p&&!e.in&&e.p.length>=11){drawSpider(e);return}_dP.apply(this,arguments)}}
LOGS.push(['🕷 Spider',['New animal in the Animals slot. It starts small, hunts people, bites and webs them, then eats them whole. Every meal makes it bigger and tougher, up to roughly Titan size.','It prefers living people but will eat bodies too. It leaps at targets, and it can be killed like any other animal, so kill it while it is still small.']]);
})();

/* ===== ADD-ON 14: stacking liquids, Mechanical slot, silent Stickman ===== */
(function(){
const HS=123,MC=[];window.MECH=MC;try{SV_ARR.push(['MECH',()=>MC])}catch(_){}let pn=null,po=null;window.MECHHIDE=()=>{if(pn)pn.style.display='none'};
S.push(['⚙','Mechanical',['Motor Wheel','Pressure Chamber','Stretch O Matic','Thingy Shooter','Propeller']]);ui();
{const _sy=say;say=function(e,t){if(e&&e.t=='Stickman')return;return _sy.apply(this,arguments)}}
{const _sp=spawn;spawn=function(sl,i,x,y){
 {const o=MC.find(o=>Math.abs(o.x-x)<o.w/2+12&&Math.abs(o.y-y)<o.h/2+12);if(o){if(o.k=='w'||(S[sl]&&S[sl][1]=='Mechanical'))return;const t=performance.now();if(t-(o.ct||0)<350){o.ct=t;return}o.ct=t}}
 if(S[sl]&&S[sl][1]=='Mechanical'){snd(600,.05,'sine',.04,1.5);const w=S[sl][2][i]=='Motor Wheel',gy=-hgt(x)-HS/2;
  const nm=S[sl][2][i];if(window.MECHNEW&&window.MECHNEW(nm,x,y))return;
  MC.push(w?{k:'w',x,y:Math.min(y,gy),w:HS,h:HS,vx:0,vy:0,on:0,a:0,d:1}:{k:'p',x,y:Math.min(y,gy),w:90,h:HS,vy:0,pr:5});return}
 return _sp.apply(this,arguments)}}
function panel(o){po=o;if(!pn){pn=document.createElement('div');pn.style.cssText='position:fixed;left:50%;bottom:70px;transform:translateX(-50%);z-index:9;background:#1b2230f2;color:#eef4fa;padding:10px 14px;border-radius:10px;border:1px solid #567;display:none;font:13px system-ui;text-align:center';document.body.append(pn)}
 if(o.k!='w'&&o.k!='p'){window.MECHPANEL2(o,pn);return}
 const w=o.k=='w';pn.innerHTML=(w?'<div>Motor wheel: <b id="pv"></b></div><input id="ps" type="range" min="1" max="10" step="1" style="width:200px"><br><button id="pd"></button> <button id="pm"></button> ':'<div>Pressure: <b id="pv"></b></div><input id="ps" type="range" min="0" max="10" step="1" style="width:200px"><br>')+'<br><label>Size <input id="pz" type="range" min="0.4" max="3" step="0.05" style="width:160px"></label><br><button id="pf"></button> <button id="pr">Remove</button> <button id="pc">Close</button>';
 const sl=pn.querySelector('#ps'),pv=pn.querySelector('#pv'),sh=()=>{pv.textContent=w?'speed '+(o.sp||5)+(o.on?' (on)':' (off)')+', '+(o.d>0?'right':'left'):o.pr};
 sl.value=w?(o.sp||5):o.pr;sh();sl.oninput=()=>{if(w)o.sp=+sl.value;else o.pr=+sl.value;sh()};
 if(w){const bd=pn.querySelector('#pd'),bm=pn.querySelector('#pm'),lb=()=>{bd.textContent='Direction: '+(o.d>0?'→':'←');bm.textContent=o.on?'Motor: ON':'Motor: OFF'};lb();bd.onclick=()=>{o.d*=-1;lb();sh()};bm.onclick=()=>{o.on^=1;lb();sh()}}
 pn.querySelector('#pr').onclick=()=>{const i=MC.indexOf(o);if(i>=0)MC.splice(i,1);pn.style.display='none'};pn.querySelector('#pc').onclick=()=>pn.style.display='none';{o.bw=o.bw||o.w;o.bh=o.bh||o.h;const sz=pn.querySelector('#pz'),fb=pn.querySelector('#pf'),lf=()=>{fb.textContent='❄ Freeze: '+(o.fz?'On':'Off')};sz.value=o.w/o.bw;sz.oninput=()=>{const k=+sz.value;o.w=o.bw*k;o.h=o.bh*k};lf();fb.onclick=()=>{o.fz=o.fz?0:1;if(o.fz){o.vx=0;o.vy=0}lf()}}pn.style.display='block'}
let dr=null,dtT=0,dtO=null;
const hit=(x,y)=>{for(let i=MC.length-1;i>=0;i--){const o=MC[i];if(Math.abs(o.x-x)<o.w/2+8&&Math.abs(o.y-y)<o.h/2+8)return o}};
document.addEventListener('pointerdown',ev=>{if(ev.target!==C||ev.button!=0)return;const x=wx(ev.clientX),y=wy(ev.clientY),o=hit(x,y);if(!o)return;ev.stopPropagation();C.setPointerCapture(ev.pointerId);dr={o,id:ev.pointerId,ox:x-o.x,oy:y-o.y,sx:ev.clientX,sy:ev.clientY,m:0};o.vx=0;o.vy=0},true);
document.addEventListener('pointermove',ev=>{if(!dr||ev.pointerId!=dr.id)return;ev.stopPropagation();const o=dr.o,x=wx(ev.clientX),y=wy(ev.clientY);if(Math.hypot(ev.clientX-dr.sx,ev.clientY-dr.sy)>10)dr.m=1;if(!dr.m||o.fz)return;
 const nx=x-dr.ox,ny=y-dr.oy,ddx=nx-o.x,ddy=ny-o.y;if(o.k=='p')for(const e of E){if(e.in||e.rm||!e.p)continue;for(const p of e.p)if(Math.abs(p.x-o.x)<o.w/2-8&&Math.abs(p.y-o.y)<o.h/2-8){p.x+=ddx;p.px+=ddx;p.y+=ddy;p.py+=ddy}}
 o.x=nx;o.y=ny;o.vy=0;o.drg=1},true);
const endp=ev=>{if(!dr||ev.pointerId!=dr.id)return;ev.stopPropagation();const d=dr;dr=null;d.o.drg=0;if(!d.m&&ev.type=='pointerup'){const t=performance.now();if(dtO===d.o&&t-dtT<350){dtT=0;dtO=null;if(d.o.k=='w'){d.o.on^=1;snd(d.o.on?300:200,.1,'square',.05,.5)}panel(d.o)}else{dtT=t;dtO=d.o}}};
document.addEventListener('pointerup',endp,true);document.addEventListener('pointercancel',endp,true);
{const _st=step;step=function(){_st();
 for(const e of E)if(e.t=='Stickman')e.sb=0;
 for(const o of MC){if(!o.drg&&!o.fz){o.vy+=.5;o.y+=o.vy;const gy=-hgt(o.x)-o.h/2;if(o.y>gy){o.y=gy;o.vy=0}}
  if(o.k=='w'&&!o.drg&&!o.fz){o.vx+=((o.on?(o.sp||5)*o.d:0)-o.vx)*.05;o.x+=o.vx;o.a+=o.vx/(o.w/2);if(o.on&&fr%6==0)G.push({x:o.x-o.d*o.w/2,y:-hgt(o.x)-4,vx:-o.d*rr(.5,2),vy:rr(-2,-.5),l:20,k:'f',r:3,c:'#aaa'})}
  const top=o.y-o.h/2,g=st.g||.5;
  if(o.k=='p'&&o.pr>0&&fr%3==0)G.push({x:o.x+rr(-12,12),y:top-10,vx:rr(-.5,.5),vy:-o.pr*.6-rr(0,2),l:25,k:'f',r:3,c:'#cfe8ff'});
  for(const e of E){if(e.in||e.rm||!e.p)continue;for(const p of e.p){const dx=p.x-o.x,dy=p.y-o.y;
   if(o.k=='w'){const R=o.w/2,d=hy(dx,dy)||.01,m=R+p.r;if(d<m){const mv=Math.min(m-d,6);p.x+=dx/d*mv;p.y+=dy/d*mv;if(Math.abs(o.vx)>.5){p.x+=o.vx*.3;p.px+=o.vx*.3}}}
   else if(o.k=='p'){const W=o.w/2,H=o.h/2,T=8,ix=W-T-p.r,iy=H-T-p.r,held=gd2&&gd2.e===e,pdx=p.px-o.x,pdy=p.py-o.y,ins=Math.abs(dx)<ix&&Math.abs(dy)<iy;
    if(ins){if(e.k=='h'&&e.al&&e.dmgf!==fr&&o.pr>=9){e.dmgf=fr;dmg(e,.08)}p.py+=g*(o.pr/10)*1.5}
    else if(!held&&Math.abs(dx)<W+p.r&&Math.abs(dy)<H+p.r){
     if(Math.abs(pdx)<W-T&&Math.abs(pdy)<H-T){const nx=Math.max(-ix,Math.min(ix,dx)),ny=Math.max(-iy,Math.min(iy,dy));p.x+=Math.max(-8,Math.min(8,nx-dx));p.y+=Math.max(-8,Math.min(8,ny-dy))}
     else{const ax=W+p.r-Math.abs(dx),ay=H+p.r-Math.abs(dy);if(ay<ax)p.y+=Math.sign(dy||1)*Math.min(ay,6);else p.x+=Math.sign(dx||1)*Math.min(ax,6)}}
    if(!ins&&Math.abs(dx)<W+30&&p.y<top&&top-p.y<260)p.py+=g*(o.pr/5)*1.2*(1-(top-p.y)/260)}}}}
 if(!MP.w){const C=new Map(),RK={Lava:4,Acid:3,Slime:2};
  for(const q of L){if(q.at||q.t=='Alien Goop')continue;const g0=pgy(q);if(q.y>=g0-1||q.stk){q.g0=g0;const k=Math.round(q.x/5);let a=C.get(k);if(!a)C.set(k,a=[]);a.push(q)}}
  for(const[k,a]of C){a.sort((u,v)=>(RK[v.t]||1)-(RK[u.t]||1)||v.y-u.y);for(let i=0;i<a.length;i++){const q=a[i];q.y=q.g0-i*4;q.vy=0;q.vx=0;q.stk=1}
   const n=a.length,l=C.get(k-1),r=C.get(k+1),ln=l?l.length:0,rn=r?r.length:0,m=Math.min(ln,rn);
   if(n-m>=2){const t=a[n-1];t.x+=(ln<rn||(ln==rn&&R()<.5)?-5:5);t.stk=1}}}}}
{const _dr=draw;draw=function(){_dr.apply(this,arguments);const z=cam.z;
 for(const o of MC){X.save();X.translate(sx(o.x),sy(o.y));X.scale(z,z);
  if(o.k=='w'){const R=o.w/2;X.rotate(o.a);X.fillStyle='#222';X.beginPath();X.arc(0,0,R,0,7);X.fill();X.fillStyle='#8a8f96';X.beginPath();X.arc(0,0,R-12,0,7);X.fill();X.strokeStyle='#444';X.lineWidth=6;
   for(let i=0;i<6;i++){X.beginPath();X.moveTo(0,0);X.lineTo(Math.cos(i*1.0472)*(R-12),Math.sin(i*1.0472)*(R-12));X.stroke()}X.fillStyle=o.on?'#3d3':'#d33';X.beginPath();X.arc(0,0,9,0,7);X.fill()}
  else if(o.k=='p'){const w=o.w,h=o.h;X.fillStyle='rgba(170,215,255,'+(.12+o.pr*.02)+')';X.fillRect(-w/2,-h/2,w,h);
   X.strokeStyle='rgba(210,238,255,.9)';X.lineWidth=8;X.strokeRect(-w/2+4,-h/2+4,w-8,h-8);
   X.strokeStyle='rgba(255,255,255,.35)';X.lineWidth=5;X.beginPath();X.moveTo(-w/2+18,-h/2+24);X.lineTo(-w/2+18,-h/2+70);X.moveTo(-w/2+30,-h/2+14);X.lineTo(-w/2+30,-h/2+30);X.stroke();
   X.fillStyle='#667';X.fillRect(-10,-h/2-26,20,22);X.fillStyle='#fff';X.strokeStyle='#445';X.lineWidth=3;X.beginPath();X.arc(0,-h/2-44,20,0,7);X.fill();X.stroke();
   const t=-2.2+o.pr/10*4.4;X.strokeStyle='#d22';X.beginPath();X.moveTo(0,-h/2-44);X.lineTo(Math.sin(t)*16,-h/2-44-Math.cos(t)*16);X.stroke();
   X.fillStyle='#fff';X.font='bold 16px system-ui';X.textAlign='center';X.fillText(o.pr,0,h/2-14)}
  X.restore();if(o.fz){X.save();X.translate(sx(o.x),sy(o.y));X.scale(z,z);X.fillStyle='rgba(140,210,255,.28)';X.strokeStyle='rgba(190,235,255,.9)';X.lineWidth=4;if(o.k=='w'){X.beginPath();X.arc(0,0,o.w/2,0,7);X.fill();X.stroke()}else{X.fillRect(-o.w/2,-o.h/2,o.w,o.h);X.strokeRect(-o.w/2,-o.h/2,o.w,o.h)}X.font='28px system-ui';X.textAlign='center';X.fillStyle='#fff';X.fillText('❄',0,10);X.restore()}}}}
})();
/* ===== ADD-ON 15: limb health bars, limbs break, then explode off ===== */
(function(){
const SHOWB=0,LK={0:['h','0-1'],3:['la','1-3'],4:['la','1-3'],5:['ra','1-5'],6:['ra','1-5'],7:['ll','2-7'],8:['ll','2-7'],9:['rl','2-9'],10:['rl','2-9']},
 LI={h:[0],la:[3,4],ra:[5,6],ll:[7,8],rl:[9,10]},CK={h:'0-1',la:'1-3',ra:'1-5',ll:'2-7',rl:'2-9'},BP={h:[0,1],la:[3,-1],ra:[6,1],ll:[7,-1],rl:[9,1]},
 ok=e=>e&&e.k=='h'&&!e.an&&e.p&&e.p.length==11&&e.cu,LMX=e=>40*Math.max(1,e.sc||1);
{const _hu=hurt;hurt=function(e,a,p,fx,fy){const g=ok(e)&&!e.imm&&a>0;_hu.apply(this,arguments);if(!g||!p)return;const m=LK[e.p.indexOf(p)];if(!m||e.cu[m[1]])return;
 const LM=LMX(e),k=m[0];if(!e.lh){e.lh={h:LM,la:LM,ra:LM,ll:LM,rl:LM};e.lb={}}e.lh[k]-=a;
 if(e.lh[k]<=0){if(!e.lb[k]){e.lb[k]=1;e.lh[k]=Math.max(1,LM*.75+e.lh[k]);snd(250,.12,'triangle',.07,.5);blood(p.x,p.y,10);if(k=='la'||k=='ra')e.wep=0;if(k=='h')e.stun=Math.max(e.stun||0,60)}
  else{cutk(e,m[1]);for(const i of LI[k]){const q=e.p[i];q.px-=rr(-9,9);q.py+=rr(6,14);blood(q.x,q.y,24);organs(q.x,q.y,3)}if(k=='la'||k=='ra')e.wep=0;snd(100,.25,'sawtooth',.1,.6)}}}}
{const _st=step;step=function(){_st();for(const e of E)if(e.lb&&e.p&&((e.lb.ll&&!e.cu['2-7'])||(e.lb.rl&&!e.cu['2-9'])))e.sp*=.7}}
{const _dr=draw;draw=function(){_dr.apply(this,arguments);const z=cam.z;if(!SHOWB||z<.4)return;const vs=typeof vis=='function'?vis:()=>true;
 for(const e of E){if(!ok(e)||e.in||e.rm||!e.al||!vs(e.p[2].x))continue;const LM=LMX(e),w=14*z,h=2.6*z;
  for(const k in LI){if(e.cu[CK[k]])continue;const r=Math.max(0,Math.min(1,(e.lh?e.lh[k]:LM)/LM)),b=!!(e.lb&&e.lb[k]),q=e.p[BP[k][0]],sd=BP[k][1],x=sx(q.x)+sd*(w/2+9*z)-w/2,y=sy(q.y)-h/2;
   X.fillStyle='#200';X.fillRect(x-1,y-1,w+2,h+2);X.fillStyle=b?'#f90':r>.5?'#3d3':r>.25?'#fd3':'#f33';X.fillRect(x,y,w*r,h);if(b){X.fillStyle='#fff';X.fillRect(x+w/2-.5*z,y-1.5*z,z,h+3*z)}}}}}
})();
/* ===== ADD-ON 16: month and season clock (changes every 15 in-game days) ===== */
(function(){
const MO=['January','February','March','April','May','June','July','August','September','October','November','December'],SE=[['❄','Winter'],['🌱','Spring'],['☀','Summer'],['🍂','Autumn']],
 el=document.createElement('div');
el.style.cssText='position:fixed;right:8px;top:48px;z-index:4;pointer-events:none;background:rgba(27,34,48,.85);color:#eef4fa;padding:4px 10px;border-radius:8px;border:1px solid #567;font:bold 12px system-ui;text-align:right;line-height:1.35';
document.body.append(el);
let last='';
{const _st=step;step=function(){_st();if(fr%20)return;const D=typeof DAY=='number'?DAY:9600,day=(fr/D)|0,k=(day/15)|0,s=SE[k%4],t='<div>'+s[0]+' '+s[1]+'</div><div>'+MO[k%12]+' · day '+(day%15+1)+'/15</div>';
 if(t!==last){last=t;el.innerHTML=t}const b=document.getElementById('top');if(b){const y=Math.round(b.getBoundingClientRect().bottom)+6;if(el.style.top!=y+'px')el.style.top=y+'px'}}}
})();
/* ===== ADD-ON 17: season and month looks + season-based weather chances ===== */
(function(){
const SC=[{c:'#cfe6ff',a:.14},{c:'#b6f0b0',a:.08},{c:'#ffe08a',a:.10},{c:'#ff9a4a',a:.12}],
 MT=['#9ab8ff','#a9c7ff','#b9e0a0','#c8f0a0','#ffd0e8','#ffe27a','#ffc04a','#ffb060','#ffa040','#ff8a3a','#b07a5a','#c0d8ff'],
 SW=[{snow:5,fog:2,rain:1,storm:.3},{rain:4,storm:2,fog:2,snow:.2},{storm:3,rain:1,fog:.5,snow:0},{rain:3,fog:3,storm:1.5,snow:.5}],SM=[1.3,1.1,.7,1.2],
 cal=()=>{const D=typeof DAY=='number'?DAY:9600,k=(((fr/D)|0)/15)|0;return{k,s:k%4,m:k%12}};
window.autoWx=function(){if(typeof WXON!='undefined'&&!WXON)return'clear';const c=cal(),ch=Math.min(.95,PCH.wx/100*SM[c.s]*(1+.2*Math.sin(c.m*.5236+1)));if(R()>=ch)return'clear';
 const w=SW[c.s];let t=0;for(const k in w)t+=w[k];let r=R()*t;for(const k in w){r-=w[k];if(r<=0)return k}return'rain'};
let lk=-1;
{const _st=step;step=function(){_st();if(fr%60)return;const k=cal().k;if(lk>=0&&k!==lk&&(typeof WXON=='undefined'||WXON))setW(window.autoWx());lk=k}}
{const _dr=draw;draw=function(){_dr.apply(this,arguments);if(SPK()>=.5)return;const c=cal();
 X.save();X.globalAlpha=SC[c.s].a;X.fillStyle=SC[c.s].c;X.fillRect(0,0,W,H);X.globalAlpha=.07;X.fillStyle=MT[c.m];X.fillRect(0,0,W,H);X.globalAlpha=1;
 if(c.s==0){const g=X.createRadialGradient(W/2,H/2,Math.min(W,H)*.35,W/2,H/2,Math.max(W,H)*.75);g.addColorStop(0,'rgba(220,240,255,0)');g.addColorStop(1,'rgba(220,240,255,.3)');X.fillStyle=g;X.fillRect(0,0,W,H)}
 else if(c.s==2){const g=X.createRadialGradient(W-70,90,10,W-70,90,Math.max(W,H)*.7);g.addColorStop(0,'rgba(255,235,130,.3)');g.addColorStop(1,'rgba(255,235,130,0)');X.fillStyle=g;X.fillRect(0,0,W,H)}
 else if(!T3.on){const au=c.s==3,n=au?36:30,cl=au?['#d2691e','#e8a317','#b5381c']:['#ffc0d8','#fff0f5','#ffd7e6'];
  for(let i=0;i<n;i++){const x=((i*97+fr*(.5+i%3*.3))%W)+Math.sin(fr*.03+i)*12,y=(i*61+fr*((au?.9:.6)+i%4*.25))%H;X.fillStyle=cl[i%3];
   if(au){X.save();X.translate(x,y);X.rotate(fr*.04+i);X.fillRect(-3,-2,6,4);X.restore()}else{X.beginPath();X.arc(x,y,2.5,0,7);X.fill()}}}
 X.restore()}}
})();
/* ===== ADD-ON 13: Stickman (from The Powder Toy) ===== */
(function(){
S[0][2].push('Stickman');
let STR=1;const PEND=[];
const TPT=['Where is the powder?','Please do not drop me in acid.','I am made of pixels. Probably.','Heat... too much heat!','Is that... plutonium?','Sand again?!','Do not shake the screen.','I respawn, you know.'];
{const _sp=spawn;spawn=function(sl,i,x,y){const n0=E.length,r=_sp.apply(this,arguments);
 if(sl==0&&S[0][2][i]=='Stickman')for(const e of E.slice(n0))if(e.t=='Stickman'&&e.k=='h'){e.n='friendly';e.hp=e.mh=100;e.spn={x:e.p[2].x,y:e.p[2].y}}
 return r}}
function respawn(old,s){
 const e=person('Stickman',s.x,s.y);e.n='friendly';e.hp=e.mh=100;e.spn={x:s.x,y:s.y};e.f=old&&old.f||1;
 for(let i=0;i<18;i++)G.push({x:s.x+rr(-14,14),y:s.y+rr(-70,30),vx:rr(-2,2),vy:rr(-3,0),l:30,k:'f',r:5,c:'#fff'});
 snd(900,.15,'square',.04,.5);say(e,'⬜ STKM respawned')}
{const _st=step;step=function(){_st();
 for(const e of E){if(e.t!='Stickman'||e.k!='h'||e.z||e.an)continue;
  if(!e.spn)e.spn={x:e.p[2].x,y:e.p[2].y};
  if(e.al&&!e.in&&!(e.stun>0)&&!e.comp){const p=e.p,s2=e.sc*e.s,hp=p[2],gd=Math.max(p[8].y,p[10].y)>(e.gl||0)-p[8].r-3;
   if(gd&&!(e.jt>fr)&&R()<.02){e.jt=fr+rr(45,140);for(const q of p)q.py+=20;if(R()<.6){e.fl=40;e.fd=R()<.5?1:-1}}
   if(e.fl>0){const th=(1-e.fl/40)*6.2832*e.fd,cs=Math.cos(th),sn=Math.sin(th),st=(q,x,y)=>{q.x=q.px=hp.x+(x*cs-y*sn)*s2;q.y=q.py=hp.y+(x*sn+y*cs)*s2};st(p[1],0,-30);st(p[0],0,-48);st(p[3],-4,-20);st(p[4],-6,-10);st(p[5],4,-20);st(p[6],6,-10);e.fl--}}
  if((!e.al||e.bur)&&!e.rg){e.rg=1;if(STR)PEND.push({old:e,s:e.spn,at:fr+240})}
  else if(e.al&&!e.in&&(fr+e.id)%1100==0&&R()<.5&&!(e.sb>0))say(e,e.burn>0?'Heat... too much heat!':pk(TPT))}
 for(let i=PEND.length-1;i>=0;i--){const q=PEND[i];if(fr<q.at)continue;PEND.splice(i,1);if(STR&&(E.includes(q.old)||q.old.rm))respawn(q.old,q.s)}
 if(fr%5400==0&&E.some(e=>e.t=='Stickman'&&e.al&&!e.rm))RX.push({t:'Townsfolk report a plain white stickman who keeps coming back from the dead. He says he has done this before.',u:fr+2000})}}
mkT(v=>'⬜ Stickman respawns at its spawn point: '+(v?'On':'Off'),()=>STR,()=>{STR^=1;if(!STR)PEND.length=0;toast(STR?'Stickmen respawn after dying':'Stickmen stay dead')});
SV_PR.push(['RDX13',()=>({STR}),v=>{if(v&&typeof v=='object'&&'STR'in v)STR=v.STR?1:0;for(const f of TUPD)f()}]);
{const _dp=drawP;drawP=function(e){if(e.t!='Stickman'||e.k!='h'||e.z){_dp(e);return}
 const p=e.p,z=cam.z,s=e.sc*e.s,al=e.al&&!e.bur,has=(a,b)=>e.c.some(q=>(q[0]==a&&q[1]==b)||(q[0]==b&&q[1]==a)),
  ed=[[0,1],[1,2],[2,7],[7,8],[2,9],[9,10]].filter(([a,b])=>has(a,b));
 X.save();X.globalAlpha=al?1:.5;X.lineCap='round';
 const P=4*Math.max(1,Math.round(s/1.5)),c=q=>[Math.round(q.x/P),Math.round(q.y/P)],
 px=(i,j)=>{X.fillStyle='#fff';X.fillRect(Math.round(sx(i*P)),Math.round(sy(j*P)),Math.ceil(P*z),Math.ceil(P*z))},
 L=(A,B)=>{let[x0,y0]=A,[x1,y1]=B,dx=Math.abs(x1-x0),dy=-Math.abs(y1-y0),ix=x0<x1?1:-1,iy=y0<y1?1:-1,er=dx+dy,n=0;for(;;){px(x0,y0);if(x0==x1&&y0==y1||++n>300)break;const t=2*er;if(t>=dy){er+=dy;x0+=ix}if(t<=dx){er+=dx;y0+=iy}}},hc=c(p[0]);
 for(const[a,b]of ed){L(a==0?[hc[0],hc[1]+2]:c(p[a]),c(p[b]));if(b==8||b==10){const f=c(p[b]);px(f[0]+(e.f||1),f[1])}}
 for(let i=-1;i<=1;i++){px(hc[0]+i,hc[1]-2);px(hc[0]+i,hc[1]+2);px(hc[0]-2,hc[1]+i);px(hc[0]+2,hc[1]+i)}
 const hd=p[0],hx=sx(hd.x),hy_=sy(hd.y),r=8*s*z;
 if(e.imm){X.fillStyle='rgba(255,215,0,.25)';X.beginPath();X.arc(sx(p[1].x),sy(p[1].y+10*s),44*s*z,0,7);X.fill()}
 if(e.al&&e.hp<e.mh){const w=22*z,y=hy_-r-8*z;X.fillStyle='#400';X.fillRect(hx-w/2,y,w,3*z);X.fillStyle='#3d3';X.fillRect(hx-w/2,y,w*Math.max(0,e.hp/e.mh),3*z)}
 X.restore();
 if(e.wep&&has(5,6)){const h=p[6],fl=Math.cos(e.aim)<0?-1:1,ml=MEL[e.wep.t];let a=e.al&&!e.stun?e.aim+(e.sw>0&&ml?(-.9+(14-e.sw)/14*1.8)*fl:0):Math.atan2(p[6].y-p[5].y,p[6].x-p[5].x);dw(e.wep.t,h.x,h.y,a,e.al&&!e.stun?fl:1,e.sc,0)}}}
LOGS.push(['⬜ Stickman (from The Powder Toy)',[
'Stickman: new ragdoll in the People tab. A plain white stick figure with a round head, just like the STKM from The Powder Toy. 100 health, no job, no personality.',
'Respawn: like the real one, a Stickman that dies comes back about 4 seconds later at the spot where it was first placed, with a burst of white pixels. Settings: Stickman respawns On/Off.',
'Radio: the news now and then mentions the stickman that keeps coming back from the dead.']]);
})();
/* ===== ADD-ON 18: white ground in winter + Krampus (midnight on December 10) ===== */
(function(){
const DL=9600,MIDN=7200,
 cal=()=>{const day=(fr/DL)|0,k=(day/15)|0;return{day,m:k%12,s:k%4,dom:day%15+1,ph:fr%DL}};
/* ---- 1. white ground in winter (2D and 3D both read MP.top / MP.gr) ---- */
const WG={0:['#e6edf4','#dde6f2'],1:['#e6edf4','#dde6f2'],3:['#cfd9ec','#aab6d0'],4:['#e4e9f0','#d6dce6']};
for(const m of MAPS){m.t0=m.top;m.g0=m.gr}
const paint=()=>{const w=cal().s==0;MAPS.forEach((m,i)=>{const c=WG[i];if(!c)return;m.top=w?c[0]:m.t0;m.gr=w?c[1]:m.g0})};
{const _d=draw;draw=function(){paint();return _d.apply(this,arguments)}}
/* ---- 2. Krampus ---- */
S[0][2].push('Krampus');
let KRD=-1,KRc=null,lc=-1e9;const KQ=[],KS=[];
const isBad=o=>o.k=='h'&&o.al&&!o.in&&!o.rm&&!o.kq&&!(o.kskip>fr)&&o.t!='Krampus'&&o!==PC&&(MON(o)||(!o.an&&o.rec>0));
function gz(e,r){const p=e.p,px=p[2].x,py=Math.max(p[8].y,p[10].y);for(const q of p){q.x=px+(q.x-px)*r;q.y=py+(q.y-py)*r;q.px=px+(q.px-px)*r;q.py=py+(q.py-py)*r;q.r*=r}for(const c of e.c)c[2]*=r;e.sc*=r;e.giant=r}
function mk(x,y,auto){
 const e=person('Krampus',x,y);e.n='grumpy';e.hp=e.mh=1500;e.imm=1;e.ov={sk:'#3a2a22',sh:'#2b1c16',pn:'#1d130f'};e.hair='#0c0806';
 gz(e,2.2);e.ic=9e5;e.auto=auto?1:0;e.ks=0;e.born=fr;e.kt=null;e.kcd=0;e.kst=fr;e.knone=0;
 for(let i=0;i<30;i++)G.push({x:x+rr(-30,30),y:y+rr(-120,20),vx:rr(-2,2),vy:rr(-3,0),l:40,k:'f',r:5,c:pk(['#e22','#fa0','#333'])});
 snd(60,.8,'sawtooth',.1,.4);shake=Math.max(shake,5);return e}
function summon(){
 const side=R()<.5?-1:1,x=cam.x+side*rr(900,1300),e=mk(x,-hgt(x)-60,1);e.f=-side;
 toast('😈 Krampus has come out!');
 RX.push({t:'BREAKING NEWS! It is midnight on December 10 and Krampus has come out. He is hunting monsters and anyone with a criminal record. Get indoors!',u:fr+2400});
 say(e,'😈 Who has been BAD this year?')}
/* he stuffs a ragdoll into his sack: the body is pulled into the sack, shrinks, then is gone */
function stuff(e,t){
 if(t.kq)return;t.kq=1;t.stun=999;e.kt=null;KS.push({t,e,at:fr});
 say(e,pk(['Into the sack with you! 🎒','Another one for the list.','Naughty list: done.']));snd(200,.2,'triangle',.06,.8)}
function sackStep(){
 for(let i=KS.length-1;i>=0;i--){const o=KS[i],t=o.t,e=o.e;
  if(t.rm||!E.includes(t)||e.rm||!e.p){KS.splice(i,1);continue}
  const f=e.f||1,sx_=e.p[1].x-f*e.sc*11,sy_=e.p[1].y+e.sc*2;
  t.stun=999;t.s=Math.max(.25,t.s*.94);
  for(const q of t.p){q.x+=(sx_-q.x)*.2;q.y+=(sy_-q.y)*.2;q.px=q.x;q.py=q.y}
  if(fr-o.at>45||hy(t.p[1].x-sx_,t.p[1].y-sy_)<14*e.sc){
   KS.splice(i,1);spark(sx_,sy_,16,['#e22','#fd2','#6c4','#fff']);snd(140,.12,'sawtooth',.06,.6);
   e.ks=(e.ks||0)+1;rm(t);shake=Math.max(shake,2)}}}
function leave(e){
 const q=e.p[2];spark(q.x,q.y,40,['#e22','#fa0','#333']);
 RX.push({t:'Krampus has gone back to the mountains'+(e.ks?' and took '+e.ks+(e.ks>1?' bad ones':' bad one')+' away in his sack.':'. He found nobody on his list tonight.'),u:fr+2000});
 toast('😈 Krampus has left');snd(70,.6,'sawtooth',.08,.4);KQ.push(e)}
function kAI(e){
 e.stun=0;e.comp=0;e.ic=9e5;
 const h=e.p[2];let t=e.kt;
 if(!t||!isBad(t)||fr%45==e.id%45){const n=find(e,isBad,1e9);if(n!==t){t=e.kt=n;e.kst=fr}}
 if(t&&fr-e.kst>900){t.kskip=fr+1500;t=e.kt=find(e,isBad,1e9);e.kst=fr}
 if(e.auto&&fr-e.born>7200&&!KS.length){leave(e);return}
 if(!t){
  if(e.auto){if(!e.knone)e.knone=fr;if(fr-e.knone>300&&!KS.length){leave(e);return}}
  wander(e);return}
 e.knone=0;
 const q=t.p[2],dx=q.x-h.x,dy=q.y-h.y,reach=40*e.sc;
 e.f=sg(dx)||e.f;e.aim=e.f>0?0:Math.PI;
 if(Math.abs(dx)>reach){
  e.dir=e.f;e.run=1;const v=e.f*3.4;for(const p of e.p){p.x+=v;p.px+=v}}
 if(dy<-100*e.sc&&Math.abs(dx)<reach*2.5&&!(e.kj>fr)){e.kj=fr+60;for(const p of e.p)p.py+=26}
 if(Math.abs(dx)<=reach*1.25&&Math.abs(dy)<260*e.sc&&zReach(e,t,1.4)){
  e.dir=0;
  if(!(e.kcd>fr)){
   e.kcd=fr+34;e.sw=14;e.kst=fr;
   hurt(t,Math.max(50,t.mh*.06),t.p[1],e.f*7,-6);t.stun=Math.max(t.stun,24);
   for(const i of[4,6]){e.p[i].x+=e.f*16;e.p[i].y-=14}
   shake=Math.max(shake,3);snd(90,.15,'sawtooth',.08,.5);
   say(e,pk(['😈 NAUGHTY!','Krampus sees all.','The list says BAD.']));
   if(R()<.5)say(t,pk(['Noooo!','😱 Not the sack!','I was good this year!','Help!']));
   if(t.imm||!t.al)stuff(e,t)}}}
{const _a=ai;ai=function(e){
 if(e.k=='h'&&e.t=='Krampus'&&e!==PC){
  e.imm=1;if(!e.al){e.al=1}e.hp=e.mh;e.dir=0;e.fgt=0;e.run=0;if(e.sw>0)e.sw--;e.burn=0;kAI(e);return}
 _a(e);
 const K=KRc;if(!K||e.rm||e.k!='h'||!e.al||e.in||e.an||e.t=='Krampus'||!(e.rec>0)||e===PC||e.kq||e.stun>0||e.comp||MON(e))return;
 const dx=e.p[2].x-K.p[2].x;
 if(Math.abs(dx)<700){e.dir=sg(dx)||1;e.f=e.dir;e.run=1;if(!(e.kfl>fr)){e.kfl=fr+300;say(e,pk(['😱 Krampus!','🏃 He is coming for me!','Not me! Not me!']))}}}}
{const _st=step;step=function(){
 _st();
 if(KQ.length)for(const t of KQ.splice(0))rm(t);
 if(st.build)return;
 sackStep();
 const K=KRc;if(K&&K.al&&!K.rm&&K.p){
  if(fr%5==0)G.push({x:K.p[0].x+rr(-10,10)*K.sc,y:K.p[0].y-6*K.sc,vx:rr(-.5,.5),vy:-rr(.8,1.8),l:30,k:'f',r:3,c:pk(['#f60','#fa0','#f30'])});
  if(K.dir&&fr%22==0)snd(2200,.03,'square',.015,0)}
 if(fr-lc>=30||fr<lc){lc=fr;KRc=E.find(x=>x.t=='Krampus'&&x.al&&!x.rm)||null;const c=cal();
  if(c.m==11&&c.dom==10&&c.ph>=MIDN&&KRD!=c.day){KRD=c.day;summon()}}}}
{const _sp=spawn;spawn=function(sl,i,x,y){
 if(sl==0&&S[0][2][i]=='Krampus'){mk(x,Math.min(y,spFl(x,y))-40,0);return}
 return _sp.apply(this,arguments)}}
SV_PR.push(['RDX18',()=>({KRD}),v=>{if(v&&typeof v=='object'&&typeof v.KRD=='number')KRD=v.KRD}]);
/* ---- look (2D): fur collar, beard, glowing eyes, fangs, horns, tongue, hooves, manacles, chain, birch rod, sack that grows ---- */
const kd=e=>{const p=e.p,z=cam.z,k=e.sc*e.s;return{p,z,f:e.f||1,r:8*k*z,hx:sx(p[0].x),hh:sy(p[0].y),bx:sx(p[1].x),by:sy(p[1].y)}};
/* drawn after the old postcard look: dark fur, red-banded horns, red slatted tub, gold chain, birch switch */
function kDraw(e){
 const g=kd(e),p=g.p,r=g.r,f=g.f,z=g.z,FUR='#37302b',FAR='#241f1c',GOLD='#a8873f';
 const P=i=>[sx(p[i].x),sy(p[i].y)],at=(q,x,y)=>[q[0]+f*x*r,q[1]+y*r],hd=P(0),ch=P(1),hip=P(2);
 const up=e.al&&hip[1]-hd[1]>r*2.5&&!(e.stun>0),has=k=>!e.cu[k];
 const path=(pts,w,c)=>{X.strokeStyle=c;X.lineWidth=Math.max(1,w*r);X.beginPath();X.moveTo(...pts[0]);for(let i=1;i<pts.length;i++)X.lineTo(...pts[i]);X.stroke()};
 const poly=(pts,c)=>{X.fillStyle=c;X.beginPath();X.moveTo(...pts[0]);for(let i=1;i<pts.length;i++)X.lineTo(...pts[i]);X.closePath();X.fill()};
 const oval=(q,a,b,c,rot=0)=>{X.fillStyle=c;X.beginPath();X.ellipse(q[0],q[1],a*r,b*r,rot,0,7);X.fill()};
 const curve=(a,c,b,w,col)=>{X.strokeStyle=col;X.lineWidth=Math.max(1,w*r);X.beginPath();X.moveTo(...a);X.quadraticCurveTo(...c,...b);X.stroke()};
 const tufts=(a,b,c)=>{for(let i=1;i<7;i++){const x=a[0]+(b[0]-a[0])*i/7,y=a[1]+(b[1]-a[1])*i/7;path([[x,y],[x-f*r*.55,y+r*.45]],.14,c)}};
 const leg=(k,n,c)=>{if(!has('2-'+k))return;const kn=P(k),ft=P(n),hock=[(kn[0]+ft[0])/2-f*r*.8,(kn[1]+ft[1])/2+r*.1];
  path([hip,kn],1.05,c);tufts(hip,kn,c);if(!has(k+'-'+n))return;path([kn,hock],.65,c);path([hock,ft],.4,c);tufts(kn,hock,c);
  poly([at(ft,-.35,-.35),at(ft,.25,-.35),at(ft,.75,.3),at(ft,-.45,.3)],'#12100e')};
 const chain=(a,b,sag)=>{X.strokeStyle=GOLD;X.lineWidth=Math.max(1,.11*r);for(let i=0;i<=10;i++){const t=i/10,x=a[0]+(b[0]-a[0])*t,y=a[1]+(b[1]-a[1])*t+Math.sin(t*3.14)*sag*r;X.beginPath();X.ellipse(x,y,.13*r,.22*r,i&1?1.2:0,0,7);X.stroke()}};
 X.save();X.lineCap='round';X.lineJoin='round';
 /* tail with tuft */
 const tw=Math.sin(fr*.08)*.4,te=at(hip,-3.9,-1.6+tw);
 curve(at(hip,-.2,0),at(hip,-4.6,1.8),te,.3,FUR);oval(te,.35,.7,'#4a3d2c',f*.5);
 leg(7,8,FAR);
 /* back arm holding the chain */
 const bh=up?at(ch,2.3,1.1):P(4);
 if(has('1-3')){const el=up?at(ch,.8,1.5):P(3);path([ch,el],.7,FAR);if(has('3-4')){path([el,bh],.55,FAR);oval(bh,.38,.38,FAR);chain(bh,at(bh,-1.1,2.3),.5);chain(bh,at(bh,-.2,2.6),.2)}}
 /* shaggy torso */
 curve(hip,at(ch,-.5,.6),ch,2.1,FUR);tufts(at(ch,.8,0),at(hip,.8,0),FUR);
 /* red wooden tub on his back, with whoever is in it */
 {const c=at(ch,-1.9,.1),n=e.ks||0;X.save();X.translate(...c);X.scale(f,1);X.rotate(.2);
  X.fillStyle='#5e1410';X.beginPath();X.ellipse(0,-1.7*r,1.5*r,.4*r,0,0,7);X.fill();
  if(n){X.fillStyle='#40633a';X.fillRect(-.6*r,-2.2*r,1.2*r,.8*r);X.fillStyle='#f0c6a0';X.beginPath();X.arc(.1*r,-2.7*r,.65*r,0,7);X.fill();X.fillStyle='#5a3a20';X.beginPath();X.arc(0,-2.95*r,.7*r,2.7,6.5);X.fill();
   X.fillStyle='#222';for(const x of[.15,.5]){X.beginPath();X.arc(x*r,-2.75*r,.08*r,0,7);X.fill()}X.beginPath();X.arc(.35*r,-2.4*r,.14*r,0,7);X.fill()}
  const tub=()=>{X.beginPath();X.moveTo(-1.5*r,-1.7*r);X.quadraticCurveTo(0,-1.15*r,1.5*r,-1.7*r);X.lineTo(1.05*r,1.6*r);X.quadraticCurveTo(0,1.95*r,-1.05*r,1.6*r);X.closePath()};
  X.fillStyle='#c9241c';tub();X.fill();X.strokeStyle='#6e120d';X.lineWidth=Math.max(1,.12*r);X.stroke();
  for(let i=-2;i<=2;i++)path([[i*.5*r,-1.4*r],[i*.36*r,1.7*r]],.07,'#7d1a12');
  for(const[y,w]of[[-.9,1.38],[.9,1.15]])curve([-w*r,y*r],[0,(y+.4)*r],[w*r,y*r],.3,'#8a7032');
  X.restore()}
 curve(at(ch,.7,-.4),at(ch,-.2,1),at(hip,-1,-.3),.25,'#8a7032');
 curve(at(hip,-1,-.45),at(hip,0,-.1),at(hip,.95,-.5),.45,'#b5251d');
 leg(9,10,FUR);
 /* head */
 if(has('0-1')){path([ch,hd],1.4,FUR);
  for(let i=0;i<6;i++)path([at(hd,-.5,i*.25),at(hd,-1.7,.5+i*.35)],.2,FUR);
  const horn=(x,dx,c)=>{const a=at(hd,x,-.8),m=at(hd,x+dx+.35,-2),b=at(hd,x+dx-.35,-3.3);curve(a,m,b,.42,c);curve(at(hd,x+.05,-1),at(hd,x+dx+.2,-1.9),b,.14,'#17100e')};
  horn(.25,.2,'#8f1c16');
  poly([at(hd,-.5,-.5),at(hd,-2,-1.5),at(hd,-.9,.3)],FUR);poly([at(hd,-.7,-.4),at(hd,-1.6,-1.15),at(hd,-.9,0)],'#7a3b32');
  oval(hd,1.05,1.1,FUR);poly([at(hd,.3,-.7),at(hd,1.7,.05),at(hd,1.55,.5),at(hd,.4,.4)],FUR);
  horn(-.35,-.2,'#c22a1f');
  poly([at(hd,.4,.55),at(hd,1.45,.65),at(hd,.5,1)],'#2a0907');
  const wag=Math.sin(fr*.12)*.25;curve(at(hd,.85,.7),at(hd,2.1,.7),at(hd,2.4,1.8+wag),.3,'#d62a24');
  for(const x of[.85,1.2])poly([at(hd,x,.52),at(hd,x+.2,.55),at(hd,x+.08,.85)],'#eee6d0');
  poly([at(hd,0,.7),at(hd,1.1,1),at(hd,.7,2.2),at(hd,.55,1.5),at(hd,.1,2)],'#171210');
  oval(at(hd,.55,-.25),.24,.18,'#e0b84a');oval(at(hd,.62,-.25),.09,.14,'#140a05');path([at(hd,.2,-.62),at(hd,.95,-.35)],.18,'#171210');
  X.font='bold '+(11*z)+'px system-ui';X.textAlign='center';X.fillStyle='#b0120c';X.fillText('KRAMPUS'+(e.ks?' x'+e.ks:''),hd[0],hd[1]-r*4)}
 /* front arm raising the birch switch */
 if(has('1-5')){const sw=e.sw>0?1-e.sw/14:0,el=up?at(ch,2,-.1+sw*.5):P(5),h=up?at(ch,3.8,-1.2+sw*2):P(6);
  path([ch,el],.85,FUR);tufts(ch,el,FUR);
  if(has('5-6')){path([el,h],.65,FUR);const a=-1.15+sw*1.7,V=(l,t)=>[h[0]+f*Math.cos(a+t)*l*r,h[1]+Math.sin(a+t)*l*r];
   path([V(-1.2,0),V(1.4,0)],.3,'#2c2118');for(let i=-5;i<=5;i++)curve(V(.9,0),V(2.2,i*.05),V(3.5-Math.abs(i)*.12,i*.07),.08,i&1?'#3a2c1c':'#1d1710');
   oval(h,.45,.45,FUR)}}
 X.restore()}
{const _dp=drawP;drawP=function(e){
 if(e.t!='Krampus'||e.in||!e.p[0]){_dp(e);return}
 kDraw(e)}}
LOGS.push(['❄ White winter & 😈 Krampus',[
'Winter: while the season clock at the top right says Winter, the ground is white on every map except the Ocean (the Snow map already was). It turns back to normal when winter ends.',
'Krampus (People tab, or automatic): at midnight on December 10 (the clock shows December, day 10/15) he walks in from beside the camera. 2.2x human size, 1500 HP. He cannot die: he is immortal, cannot be stunned, cut up or burned, and revives if anything somehow kills him.',
'Look: horns, glowing red eyes, fangs, a long wagging tongue, a shaggy fur collar, a beard, cloven hooves, iron manacles, a rattling chain, a bundle of birch twigs he swings when he whips, embers drifting off him, and a name tag that counts how many he has taken. The sack on his back gets bigger and wiggles with every ragdoll inside.',
'Who he hunts: every monster type (Monster, Shadow, Skinwalker, Still Life, Titan, Digger, Necromancer, skeletons, zombies) and every ragdoll with a criminal record (the red tag). Anyone inside a building is safe.',
'How he punishes: he runs up to the nearest bad one and whips them until they are dead. The body is then pulled into his sack, shrinks and is gone for good. Immortal targets get stuffed in after the first whip. Ragdolls with a record see him coming and run.',
'He leaves when nobody bad is left (after about 5 seconds) or after 2 minutes, once he has finished stuffing. A Krampus you spawn yourself from the People tab never leaves on his own.',
'Radio: the news announces when he comes out and what he took away.']]);
})();
/* ===== ADD-ON 19: Holidays (follow the month and day clock) ===== */
(function(){
const DL=9600;
let HOLON=1;try{if(localStorage.getItem('rdHolidays')==='0')HOLON=0}catch(_){}
const HD=[
 {id:'ny',m:0,d:1,ic:'🎆',n:"New Year's Day"},
 {id:'val',m:1,d:7,ic:'💘',n:"Valentine's Day"},
 {id:'pat',m:2,d:8,ic:'🍀',n:"St. Patrick's Day"},
 {id:'fool',m:3,d:1,ic:'🤡',n:"April Fools' Day"},
 {id:'east',m:3,d:12,ic:'🐰',n:'Easter'},
 {id:'jul',m:6,d:4,ic:'🎇',n:'Independence Day'},
 {id:'hal',m:9,d:15,ic:'🎃',n:'Halloween'},
 {id:'thx',m:10,d:12,ic:'🦃',n:'Thanksgiving'},
 {id:'xmas',m:11,d:12,ic:'🎄',n:'Christmas'}];
let FORCE=-1,fcnt=0;
const cal=()=>{const day=(fr/DL)|0,k=(day/15)|0;return{day,m:k%12,dom:day%15+1,ph:fr%DL}};
const cur=()=>{if(!HOLON)return null;if(FORCE>=0)return HD[FORCE];const c=cal();return HD.find(h=>h.m==c.m&&h.d==c.dom)||null};
const nextH=()=>{const c=cal(),yd=c.m*15+c.dom-1;let b=null,bd=1e9;for(const h of HD){let d=h.m*15+h.d-1-yd;if(d<=0)d+=180;if(d<bd){bd=d;b=h}}return[b,bd]};

/* ---------- radio lines: one source for what is said, the catalog and the reasons ---------- */
const esc=s=>s.replace(/[.*+?^${}()|[\]\\]/g,'\\$&');
const L=(k,tpl,why)=>{try{RLCAT.push([k,tpl]);NWR.unshift([new RegExp('^'+tpl.split('#').map(esc).join('.*')+'$'),why])}catch(_){}return tpl};
const F=(tpl,...v)=>{let i=0;return tpl.replace(/#/g,()=>v[i++])};
const ST={
 ny:L('event',"HAPPY NEW YEAR! Fireworks are lighting up the sky as the new year begins.",'It became New Year\'s Day (January, day 1), or you started it from Settings.'),
 val:L('event',"Happy Valentine's Day! Love is in the air, hearts are floating and singles are feeling brave.",'It became Valentine\'s Day (February, day 7), or you started it from Settings.'),
 pat:L('event',"Happy St. Patrick's Day! A rainbow is out and gold coins are turning up on the ground.",'It became St. Patrick\'s Day (March, day 8), or you started it from Settings.'),
 fool:L('event',"Today is April Fools' Day. Residents are pranking each other, so do not believe everything you hear.",'It became April Fools\' Day (April, day 1), or you started it from Settings.'),
 east:L('event',"Happy Easter! Colored eggs are hidden all over town and everyone is out hunting for them.",'It became Easter (April, day 12), or you started it from Settings.'),
 jul:L('event',"Happy Independence Day! Fireworks are booming over the whole town.",'It became Independence Day (July, day 4), or you started it from Settings.'),
 hal:L('event',"Happy Halloween! Pumpkins are glowing, ghosts are floating around and the kids are out trick or treating.",'It became Halloween (October, day 15), or you started it from Settings.'),
 thx:L('event',"Happy Thanksgiving! A giant feast has been set out and everyone is invited to the table.",'It became Thanksgiving (November, day 12), or you started it from Settings.'),
 xmas:L('event',"MERRY CHRISTMAS! Santa is in town, snow is falling and gifts are dropping from the sky.",'It became Christmas (December, day 12), or you started it from Settings.')};
const EN={
 ny:L('event',"The New Year party is over. The fireworks have stopped and everyone is heading home.",'New Year\'s Day just ended.'),
 val:L('event',"Valentine's Day is over. The hearts have faded, but the couples are still together.",'Valentine\'s Day just ended.'),
 pat:L('event',"St. Patrick's Day is over. The rainbow has faded and the gold coins are all gone.",'St. Patrick\'s Day just ended.'),
 fool:L('event',"April Fools' Day is over. The pranks are done, and the radio promises to go back to being serious.",'April Fools\' Day just ended.'),
 east:L('event',"Easter is over. Any eggs that were not found have been swept away.",'Easter just ended.'),
 jul:L('event',"Independence Day is over. The fireworks have stopped and the sky is quiet again.",'Independence Day just ended.'),
 hal:L('event',"Halloween is over. The pumpkins and ghosts have vanished for another year.",'Halloween just ended.'),
 thx:L('event',"Thanksgiving is over. The table has been cleared and everyone is full.",'Thanksgiving just ended.'),
 xmas:L('event',"Christmas is over. Santa has gone back to the North Pole and the snow has stopped.",'Christmas just ended.')};
const L_CD=L('event',"The New Year countdown has begun! Ten seconds to go.",'It is the last 10 seconds of the year (December, day 15).');
const AB='A holiday is on right now, so the news can pick this line.';
const NS={
 ny:[L('news',"Fireworks have been going off all day to welcome the new year.",AB)],
 val:[L('news',"Roses are selling out across town. Singles are asked to be patient.",AB)],
 pat:[L('news',"Everyone is wearing green today. Anyone who is not is getting a very friendly pinch.",AB)],
 fool:[L('news',"Breaking: gravity has been cancelled. Update: gravity has not been cancelled. April Fools!",AB)],
 east:[L('news',"Kids are racing around town looking for colored eggs. Some are hidden in very rude places.",AB)],
 jul:[L('news',"Residents are gathering to watch the fireworks. Please keep your pets indoors.",AB)],
 hal:[L('news',"Residents report floating white figures that say boo. Experts say they are harmless, mostly.",AB)],
 thx:[L('news',"The Thanksgiving table is packed with turkey, rolls and pie. Everyone is invited.",AB)],
 xmas:[L('news',"Every tree in town is lit up for Christmas, and the snow is not stopping.",AB)]};
const NN={
 ny:L('news',"New Year fireworks launched so far: #.",'It is New Year\'s Day and fireworks have been launched.'),
 val:L('news',"Couples celebrating Valentine's Day right now: #.",'It is Valentine\'s Day and at least one couple exists.'),
 pat:L('news',"Gold coins found by lucky residents so far today: #.",'It is St. Patrick\'s Day and a resident has found a gold coin.'),
 fool:L('news',"April Fools pranks pulled so far today: #. Do not trust anything on the radio.",'It is April Fools\' Day and at least one prank has been pulled.'),
 east:L('news',"Eggs still hidden around town: #. Eggs found so far: #.",'It is Easter and eggs are hidden in the world.'),
 jul:L('news',"Fireworks launched so far today: #. Cover your ears!",'It is Independence Day and fireworks have been launched.'),
 hal:L('news',"Trick or treat tally: # candies handed out so far.",'It is Halloween and candy has been handed out.'),
 thx:L('news',"Residents at the Thanksgiving table right now: #. Save some pie!",'It is Thanksgiving and residents are at the table.'),
 xmas:L('news',"Santa's delivery report: # gifts delivered so far.",'It is Christmas and Santa has delivered gifts.')};
const L_CAL=L('news',"Calendar check: # arrives in # days.",'A holiday is less than a week away and none is on today.');
const L_CAL1=L('news',"Calendar check: # is tomorrow. Start getting ready!",'A holiday is tomorrow.');
const GR={
 ny:['🥳 Happy New Year!','🎆 Look at those fireworks!','New year, new me!'],
 val:["💘 Happy Valentine's Day!",'🌹 Roses are red...','❤ Love is in the air'],
 pat:["🍀 Happy St. Patrick's Day!",'Wearing green today!','☘ Feeling lucky!'],
 fool:['🤡 Is that real? Or a joke?','I do not believe anything today.','April Fools!'],
 east:['🐰 Happy Easter!','🥚 Where are the eggs?','Egg hunt time!'],
 jul:['🎇 Happy Independence Day!','Ooooh! Look at that one!','🎆 Boom!'],
 hal:['🎃 Happy Halloween!','👻 So spooky tonight...','Nice costume!'],
 thx:['🦃 Happy Thanksgiving!','🥧 I love pie.','🙏 Thankful for everyone here.'],
 xmas:['🎄 Merry Christmas!','🎁 Did Santa visit you?','☃ Let it snow!']};
try{TALK.push(
['Rick, what is your favorite holiday?','Anything with a day off, Maya.','The town now has nine of them, with fireworks, eggs, pumpkins and a feast.','Nine holidays and nobody remembers to buy gifts early.'],
['Maya, is it true Halloween has ghosts now?','They float around and say boo to anyone who walks past, Rick.','And the kids just walk up and ask strangers for candy?','Somehow that is the one night it works.'],
['Rick, I heard the whole town sits down for a Thanksgiving feast.','Yes, Maya. Nobody invited the radio, so we are just reading the menu.','Turkey, rolls and pie?','The pie always goes first.'],
['Quick poll, Rick. What do you believe on April first?','Nothing, Maya. Everything on this radio is completely true.','Is that so?','April Fools!'])}catch(_){}

/* ---------- state ---------- */
let act=null,actKey='',cdN=0,cdShow=0,t0=0;
let FWK=[],FPT=[],HRT=[],EGG=[],PUM=[],GHO=[],XT=[],FLK=[],TBL=null;
const CNT={fw:0,pr:0,coin:0,egg:0,cand:0,gift:0};
const COLS=['#ff4040','#ffd040','#40ff80','#40c0ff','#d070ff','#ff80c0','#ffffff','#ff9030'];
const vw=()=>(W/2)/cam.z+300;
const hum=()=>E.filter(e=>e.k=='h'&&e.al&&!e.rm&&!e.in&&e.t=='Human'&&!e.z&&!e.an&&e.p&&e.p[2]);
const seen=(a,m)=>a.filter(e=>Math.abs(e.p[2].x-cam.x)<vw()*(m||1));
const gnd=x=>-hgt(x);
const pull=(e,x)=>{if(e.go||e.foe||e.arr||e.jail||e.in||e.team)return;const dx=x-e.p[2].x;if(Math.abs(dx)<40){e.wk=0;e.dir=0;e.wd=40;return}e.wk=1;e.wdr=dx>0?1:-1;e.wd=45};
const isKid=e=>e.baby||e.id%4==0;

function launch(x){FWK.push({x,y:gnd(x),vx:rr(-.8,.8),vy:-rr(9,13),c:pk(COLS),t:0});CNT.fw++}
function burst(f){const n=rr(28,46)|0,sp=rr(2.5,4.5),sh=pk([0,1,2]);
 for(let k=0;k<n;k++){const a=k/n*6.283,s=(sh==1&&k%2)?sp*.55:sp;FPT.push({x:f.x,y:f.y,vx:Math.cos(a)*s,vy:Math.sin(a)*s,l:55,m:55,c:f.c,r:2.2})}
 if(sh==2)for(let k=0;k<14;k++)FPT.push({x:f.x,y:f.y,vx:rr(-1,1),vy:rr(-1,1),l:40,m:40,c:'#ffffff',r:1.6});
 if(Math.abs(f.x-cam.x)<vw())snd(rr(70,110),.3,'sawtooth',.03,.3)}
function fwStep(){
 for(let i=FWK.length-1;i>=0;i--){const f=FWK[i];f.x+=f.vx;f.y+=f.vy;f.vy+=.16;f.t++;
  if(f.t%2==0)FPT.push({x:f.x,y:f.y,vx:rr(-.3,.3),vy:rr(0,.4),l:14,m:14,c:'#ffd9a0',r:1.6});
  if(f.vy>-1.2||f.t>90){burst(f);FWK.splice(i,1)}}
 for(let i=FPT.length-1;i>=0;i--){const p=FPT[i];p.x+=p.vx;p.y+=p.vy;p.vy+=.05;p.vx*=.985;if(--p.l<=0)FPT.splice(i,1)}
 if(FPT.length>700)FPT.splice(0,FPT.length-700)}

function sprinkle(arr,n,spread){for(let k=0;k<n;k++){const x=cam.x+rr(-spread,spread);arr.push({x,gy:gnd(x),c:pk(['#ff6b6b','#ffd93d','#6bcB77','#4d96ff','#c77dff','#ff9f1c']),c2:pk(['#fff','#ffe','#222'])})}}
function fillArr(arr,n,spread){arr.length=0;for(let k=0;k<n;k++){const x=cam.x+rr(-spread,spread);arr.push({x,gy:gnd(x),c:pk(['#ff6b6b','#ffd93d','#6bcB77','#4d96ff','#c77dff','#ff9f1c']),c2:pk(['#ffffff','#fff3c0','#2b2b2b'])})}}

function hStart(h){
 t0=fr;CNT.fw=CNT.pr=CNT.coin=CNT.egg=CNT.cand=CNT.gift=0;
 EGG.length=PUM.length=GHO.length=XT.length=FLK.length=HRT.length=0;TBL=null;
 toast(h.ic+' '+h.n+'!');snd(660,.3,'triangle',.06,1.2);
 RX.push({t:ST[h.id],u:fr+2400});
 if(h.id=='ny')for(let k=0;k<6;k++)setTimeout(()=>{if(act&&act.id=='ny')launch(cam.x+rr(-vw(),vw()))},k*250);
 if(h.id=='east')fillArr(EGG,36,3500);
 if(h.id=='hal'){fillArr(PUM,24,3500);for(let k=0;k<8;k++){const x=cam.x+rr(-2500,2500);GHO.push({x,y:gnd(x)-rr(70,220),vx:rr(-.6,.6),ph:rr(0,6),boo:0,nx:0})}}
 if(h.id=='thx'){const x=cam.x;TBL={x,gy:gnd(x)};for(const e of hum())if(e.hun!=null){e.hun=100;e.starve=0}}
 if(h.id=='xmas'){for(let k=0;k<6;k++){const x=cam.x+(k-2.5)*rr(500,700);XT.push({x,gy:gnd(x)})}
  for(let k=0;k<150;k++)FLK.push({x:rr(0,W),y:rr(0,H),s:rr(1,2.8),v:rr(.6,1.8),d:rr(-.4,.4)});
  SAFE(()=>{const b=E.length;spawn(0,S[0][2].indexOf('Santa'),cam.x+rr(-300,300),cam.y-200);for(const e of E.slice(b))if(e.t=='Santa'){e.holi=1;e.hp=e.mh=2000}});
  SAFE(()=>spawn(9,S[9][2].indexOf('Gift Rain'),cam.x,cam.y))}}
function hEnd(h){
 RX.push({t:EN[h.id],u:fr+1800});
 for(const e of E.slice())if(e.holi)rm(e);
 EGG.length=PUM.length=GHO.length=XT.length=FLK.length=HRT.length=0;TBL=null}
const SAFE=f=>{try{return f()}catch(_){return 0}};

let HUMS=[];
function holStep(){
 const c=cal(),h=cur(),key=h?h.id+(FORCE>=0?'F'+fcnt:':'+c.day):'';
 if(key!==actKey){if(act)hEnd(act);act=h;actKey=key;if(h)hStart(h)}
 if(HOLON&&FORCE<0&&c.m==11&&c.dom==15&&c.ph>=DL-600){const n=Math.ceil((DL-c.ph)/60);
  if(n!==cdN){cdN=n;cdShow=fr+50;toast('🎆 '+n+'...');snd(400+(10-n)*40,.12,'sine',.05,0);if(n==10)RX.push({t:L_CD,u:fr+1200})}}else cdN=0;
 fwStep();
 for(let i=HRT.length-1;i>=0;i--){const q=HRT[i];q.y-=.6;q.x+=Math.sin((fr+q.s)*.08)*.4;if(--q.l<=0)HRT.splice(i,1)}
 for(const f of FLK){f.y+=f.v;f.x+=f.d+Math.sin((fr+f.s*50)*.03)*.3;if(f.y>H+4){f.y=-4;f.x=rr(0,W)}if(f.x<-4)f.x=W+4;if(f.x>W+4)f.x=-4}
 if(!act)return;
 const id=act.id;
 if(fr%20==0)HUMS=hum();
 const hs=HUMS.filter(e=>!e.rm&&e.al&&!e.in);
 /* fireworks */
 if(id=='jul'&&fr%40==0&&R()<.7)launch(cam.x+rr(-vw(),vw()));
 if(id=='ny'&&(fr-t0<1800?fr%14==0:fr%90==0))launch(cam.x+rr(-vw(),vw()));
 if((id=='jul'||id=='ny')&&fr%600==0){const a=seen(hs)[0];if(a)say(a,pk(['🎆 Ooooh!','🎇 So pretty!','Look at that one!']))}
 /* every few seconds somebody wishes everyone a happy holiday */
 if(fr%700==0){const a=pk(seen(hs,1.5));if(a)say(a,pk(GR[id]))}
 if(fr%20!=0)return;
 if(id=='val'){
  for(const e of seen(hs,1.5))if(e.pt&&e.pt.al&&e.id<e.pt.id&&R()<.4)HRT.push({x:(e.p[2].x+e.pt.p[2].x)/2,y:e.p[2].y-50,l:90,s:rr(0,60)});
  for(const e of hs)if(e.pt&&e.pt.al&&e.vg!==actKey){e.vg=actKey;e.cash=(e.cash||0)+20;say(e,'🌹 Happy Valentine\'s Day!')}
  if(fr%240==0){const bs=hs.filter(e=>e.g=='m'&&!e.pt&&!isWorker(e)&&!e.baby&&!e.team&&!e.foe);const b=pk(seen(bs,2));
   if(b){const g=find(b,o=>o.g=='f'&&!o.pt&&!isWorker(o)&&!o.baby&&o.t=='Human'&&!o.z&&!o.team&&!o.foe,400);if(g&&R()<.5){b.pt=g;g.pt=b;say(b,'💘 Be my Valentine?');say(g,'❤ Yes!');for(let k=0;k<4;k++)HRT.push({x:b.p[2].x+rr(-30,30),y:b.p[2].y-50,l:90,s:rr(0,60)})}}}}
 if(id=='pat'&&fr%180==0){const a=pk(seen(hs,1.5));if(a){a.cash=(a.cash||0)+5;CNT.coin++;spark(a.p[2].x,a.p[2].y,12,['#ffd23a','#fff3a0','#ffb000']);say(a,pk(['🍀 Found a gold coin!','🪙 Lucky me!','Ooh, shiny!']));snd(1100,.1,'sine',.04,1.3)}}
 if(id=='fool'&&fr%200==0){const a=pk(seen(hs,1.5));if(a){const b=find(a,o=>o.t=='Human'&&!o.z&&!o.team&&!o.foe,260);
   if(b){const d=(b.p[2].x>a.p[2].x?1:-1);for(const q of b.p){q.px=q.x-d*6;q.py=q.y+3}CNT.pr++;say(a,'🤡 April Fools!');say(b,'😠 Hey!');spark(b.p[2].x,b.p[2].y,18,['#ff6b6b','#ffd93d','#4d96ff','#6bcB77']);snd(300,.2,'square',.04,2)}}}
 if(id=='east'){
  for(const e of hs)for(let i=EGG.length-1;i>=0;i--){const g=EGG[i];if(Math.abs(e.p[2].x-g.x)<30&&Math.abs(e.p[2].y+g.gy)<90){EGG.splice(i,1);CNT.egg++;e.eggs=(e.eggs||0)+1;e.cash=(e.cash||0)+(e.baby?4:2);spark(g.x,g.gy-8,10,[g.c,g.c2]);say(e,'🥚 Found an egg! ('+e.eggs+')');snd(900,.08,'triangle',.04,1.4)}}
  if(EGG.length<12&&fr%600==0)sprinkle(EGG,10,3500);
  for(const e of seen(hs,2)){if(EGG.length&&e.id%3){let n=null,bd=500;for(const g of EGG){const d=Math.abs(g.x-e.p[2].x);if(d<bd){bd=d;n=g}}if(n)pull(e,n.x)}}}
 if(id=='hal'){
  for(const g of GHO){g.x+=g.vx+Math.sin((fr+g.ph*60)*.02)*.4;g.y+=Math.sin((fr+g.ph*40)*.03)*.5;if(Math.abs(g.x-cam.x)>5000)g.x=cam.x+rr(-2500,2500)}
  for(const g of GHO){if(fr<g.nx)continue;const v=hs.find(e=>Math.abs(e.p[2].x-g.x)<140&&Math.abs(e.p[2].y-g.y)<260);
   if(v){g.nx=fr+240;g.boo=fr+70;const d=v.p[2].x>g.x?1:-1;say(v,pk(['😱 Aaah! A ghost!','👻 It said boo!','Nope nope nope!']));v.wk=1;v.wdr=d;v.wd=70;snd(180,.4,'sine',.04,.5)}}
  if(fr%120==0){for(const t of seen(hs,1.5).filter(e=>isKid(e)&&!(e.tt>fr)).slice(0,6)){const gv=find(t,o=>o.t=='Human'&&!isKid(o)&&!o.z&&!o.team&&!o.foe,400);
    if(gv){if(Math.abs(gv.p[2].x-t.p[2].x)<90){t.tt=fr+900;CNT.cand++;t.hp=Math.min(t.mh,t.hp+10);say(t,'🎃 Trick or treat!');say(gv,pk(['🍬 Here, have some candy!','🍫 Happy Halloween!','Take two!']));snd(700,.1,'triangle',.04,1.2)}else pull(t,gv.p[2].x)}}}}
 if(id=='thx'&&TBL){
  if(fr%2400==0)for(const e of hs)if(e.hun!=null){e.hun=100;e.starve=0;e.bor=Math.min(100,(e.bor||0)+25)}
  for(const e of seen(hs,3)){if(e.id%2&&Math.abs(e.p[2].x-TBL.x)<1800)pull(e,TBL.x+((e.id%9)-4)*18)}
  if(fr%400==0){const g=hs.filter(e=>Math.abs(e.p[2].x-TBL.x)<260);const a=pk(g);if(a)say(a,pk(['🙏 I am thankful for my friends.','🦃 This turkey is amazing!','🥧 Save me some pie!','I am thankful for this table.']))}}
 if(id=='xmas'){
  if(fr%1800==0&&fr>0)SAFE(()=>spawn(9,S[9][2].indexOf('Gift Rain'),cam.x,cam.y));
  if(fr%120==0){const a=pk(seen(hs,2).filter(e=>e.xg!==actKey));if(a&&giveItem(a,pk(['Heal','Heal','Pistol','Knife','Sword','Shotgun']))){a.xg=actKey;a.cash=(a.cash||0)+25;CNT.gift++;spark(a.p[2].x,a.p[2].y,16,['#e22','#2c4','#fd2','#fff']);say(a,pk(['🎁 A present for me?!','Thank you, Santa!','Merry Christmas! 🎄']));snd(880,.12,'triangle',.04,1.3)}}}
}

/* ---------- drawing (2D only) ---------- */
const ell=(x,y,rx,ry,c)=>{X.fillStyle=c;X.beginPath();X.ellipse(x,y,Math.max(.5,rx),Math.max(.5,ry),0,0,7);X.fill()};
function holDraw(){
 if(T3.on||!HOLON||(!act&&!FPT.length&&!FWK.length&&!(fr<cdShow)))return;
 X.save();X.setTransform(1,0,0,1,0,0);
 const z=cam.z,id=act&&act.id,on=x=>{const px=sx(x);return px>-80&&px<W+80?px:null};
 /* screen tint */
 if(id=='hal'){X.fillStyle='rgba(70,20,100,.16)';X.fillRect(0,0,W,H)}
 else if(id=='pat'){X.fillStyle='rgba(30,160,70,.09)';X.fillRect(0,0,W,H);X.lineWidth=Math.max(3,8*z);X.globalAlpha=.22;['#e33','#f90','#fd3','#3b3','#39f','#63d','#a4c'].forEach((c,i)=>{X.strokeStyle=c;X.beginPath();X.arc(W*.5,H*.95,W*.42-i*Math.max(3,8*z),Math.PI,0);X.stroke()});X.globalAlpha=1}
 else if(id=='val'){X.fillStyle='rgba(255,80,140,.07)';X.fillRect(0,0,W,H)}
 /* ground objects */
 for(const g of EGG){const px=on(g.x);if(px==null)continue;const py=sy(g.gy);ell(px,py-8*z,6*z,8*z,g.c);X.fillStyle=g.c2;X.fillRect(px-5*z,py-9*z,10*z,2*z)}
 for(const g of PUM){const px=on(g.x);if(px==null)continue;const py=sy(g.gy),r=13*z;ell(px,py-r,r*1.1,r*.9,'#f08a1c');ell(px,py-r,r*.5,r*.9,'#d9700e');X.fillStyle='#3a7d2a';X.fillRect(px-2*z,py-r*2.05,4*z,5*z);
  X.fillStyle='#ffe27a';X.beginPath();X.moveTo(px-6*z,py-r*1.2);X.lineTo(px-2*z,py-r*1.2);X.lineTo(px-4*z,py-r*1.5);X.fill();X.beginPath();X.moveTo(px+2*z,py-r*1.2);X.lineTo(px+6*z,py-r*1.2);X.lineTo(px+4*z,py-r*1.5);X.fill();X.fillRect(px-6*z,py-r*.7,12*z,3*z)}
 for(const t of XT){const px=on(t.x);if(px==null)continue;const py=sy(t.gy);X.fillStyle='#6b4423';X.fillRect(px-5*z,py-14*z,10*z,14*z);
  for(let k=0;k<3;k++){X.fillStyle=k%2?'#1f8a3a':'#2aa84a';X.beginPath();X.moveTo(px-(46-k*10)*z,py-(14+k*26)*z);X.lineTo(px+(46-k*10)*z,py-(14+k*26)*z);X.lineTo(px,py-(60+k*26)*z);X.fill()}
  X.fillStyle='#ffd23a';X.beginPath();X.arc(px,py-92*z,5*z,0,7);X.fill();
  for(let k=0;k<9;k++){X.fillStyle=((fr>>4)+k)%3==0?'#ff4040':((fr>>4)+k)%3==1?'#40c0ff':'#ffe040';X.beginPath();X.arc(px+Math.sin(k*2.3)*(34-k*3)*z,py-(24+k*7)*z,2.4*z,0,7);X.fill()}}
 if(TBL){const px=on(TBL.x);if(px!=null){const py=sy(TBL.gy);X.fillStyle='#6b4423';X.fillRect(px-84*z,py-30*z,6*z,30*z);X.fillRect(px+78*z,py-30*z,6*z,30*z);X.fillStyle='#c0392b';X.fillRect(px-96*z,py-36*z,192*z,8*z);X.fillStyle='#fff';X.fillRect(px-96*z,py-36*z,192*z,2*z);
  ell(px,py-46*z,22*z,10*z,'#a0522d');ell(px-40*z,py-43*z,10*z,6*z,'#e8c27a');ell(px+46*z,py-43*z,9*z,7*z,'#d9a441');for(let k=0;k<3;k++)ell(px+(k*12-8)*z,py-41*z+0,5*z,3.5*z,'#e0b070')}}
 for(const g of GHO){const px=on(g.x);if(px==null)continue;const py=sy(g.y),r=16*z,w=Math.sin(fr*.1+g.ph)*3*z;X.globalAlpha=.6;X.fillStyle='#fff';X.beginPath();X.arc(px,py,r,Math.PI,0);X.lineTo(px+r,py+r*1.3);for(let k=4;k>=0;k--)X.lineTo(px-r+(k*r/2),py+r*(k%2?1.0:1.4)+w*(k%2?1:-1));X.closePath();X.fill();X.globalAlpha=1;
  X.fillStyle='#222';X.beginPath();X.arc(px-r*.35,py-r*.1,r*.15,0,7);X.arc(px+r*.35,py-r*.1,r*.15,0,7);X.fill();ell(px,py+r*.35,r*.16,r*.22,'#222');
  if(fr<g.boo){X.font='bold '+(14*z)+'px system-ui';X.textAlign='center';X.fillStyle='#fff';X.fillText('BOO!',px,py-r*1.5)}}
 /* hearts */
 if(HRT.length){X.textAlign='center';for(const q of HRT){const px=on(q.x);if(px==null)continue;X.globalAlpha=Math.min(1,q.l/40);X.font=(16*z)+'px system-ui';X.fillText('❤',px,sy(q.y))}X.globalAlpha=1}
 /* fireworks */
 if(FPT.length||FWK.length){X.globalCompositeOperation='lighter';for(const p of FPT){const px=sx(p.x);if(px<-10||px>W+10)continue;X.globalAlpha=Math.max(0,p.l/p.m);X.fillStyle=p.c;X.beginPath();X.arc(px,sy(p.y),Math.max(.8,p.r*z),0,7);X.fill()}
  X.globalAlpha=1;for(const f of FWK){X.fillStyle='#fff';X.beginPath();X.arc(sx(f.x),sy(f.y),Math.max(1,2.2*z),0,7);X.fill()}X.globalCompositeOperation='source-over';X.globalAlpha=1}
 /* snow */
 if(FLK.length){X.fillStyle='rgba(255,255,255,.85)';for(const f of FLK){X.beginPath();X.arc(f.x,f.y,f.s,0,7);X.fill()}}
 /* New Year countdown */
 if(fr<cdShow&&cdN>0){X.font='bold '+Math.round(Math.min(W,H)*.28)+'px system-ui';X.textAlign='center';X.fillStyle='rgba(255,230,120,.9)';X.strokeStyle='rgba(0,0,0,.5)';X.lineWidth=6;X.strokeText(cdN,W/2,H*.38);X.fillText(cdN,W/2,H*.38)}
 X.restore()}

/* ---------- banner under the season clock ---------- */
const bn=document.createElement('div');
bn.style.cssText='position:fixed;right:8px;top:92px;z-index:4;pointer-events:none;background:rgba(27,34,48,.85);color:#eef4fa;padding:4px 10px;border-radius:8px;border:1px solid #567;font:bold 12px system-ui;text-align:right;line-height:1.35;max-width:52vw';
document.body.append(bn);let lastB='';
function holBanner(){
 if(fr%20)return;let t='';
 if(HOLON){if(act)t='<div>'+act.ic+' '+act.n+' · today!</div>';else{const[n,d]=nextH();if(n)t='<div style="opacity:.8;font-weight:normal">'+n.ic+' '+n.n+' in '+d+' day'+(d==1?'':'s')+'</div>'}}
 if(t!==lastB){lastB=t;bn.innerHTML=t;bn.style.display=t?'block':'none'}
 if(t){let ck=null;for(const d of document.querySelectorAll('body>div'))if(d!==bn&&/· day \d+\/15/.test(d.textContent||'')){ck=d;break}
  const y=ck?Math.round(ck.getBoundingClientRect().bottom)+6:92;if(bn.style.top!=y+'px')bn.style.top=y+'px'}}

/* ---------- hooks ---------- */
{const _s=step;step=function(){_s();if(st.build)return;try{holStep();holBanner()}catch(_){}}}
{const _d=draw;draw=function(){_d();try{holDraw()}catch(_){}}}
{const _nl=newsLine;newsLine=function(){try{for(const t of holNews())RX.push({t,u:fr+2})}catch(_){}return _nl()}}
function holNews(){const o=[];if(!HOLON)return o;
 if(act){const id=act.id;o.push(NS[id][0]);
  if(id=='ny'&&CNT.fw)o.push(F(NN.ny,CNT.fw));
  if(id=='jul'&&CNT.fw)o.push(F(NN.jul,CNT.fw));
  if(id=='val'){const n=hum().filter(e=>e.pt&&e.pt.al).length>>1;if(n)o.push(F(NN.val,n))}
  if(id=='pat'&&CNT.coin)o.push(F(NN.pat,CNT.coin));
  if(id=='fool'&&CNT.pr)o.push(F(NN.fool,CNT.pr));
  if(id=='east')o.push(F(NN.east,EGG.length,CNT.egg));
  if(id=='hal'&&CNT.cand)o.push(F(NN.hal,CNT.cand));
  if(id=='thx'&&TBL){const n=hum().filter(e=>Math.abs(e.p[2].x-TBL.x)<260).length;if(n)o.push(F(NN.thx,n))}
  if(id=='xmas'&&CNT.gift)o.push(F(NN.xmas,CNT.gift))}
 else{const[n,d]=nextH();if(n&&d<=7)o.push(d==1?F(L_CAL1,n.n):F(L_CAL,n.n,d))}
 return o}
const RM=[[/Halloween|boo\b/i,'🎃 The radio says it is Halloween!'],[/Thanksgiving/i,'🦃 The radio says dinner is ready!'],[/Christmas|Santa/i,'🎄 The radio says Santa is here!'],[/Easter|egg/i,'🥚 The radio says there are eggs out there!'],[/Valentine|Love is in/i,'💘 The radio says love is in the air!'],[/Patrick|gold coin/i,'🍀 The radio says there is gold out there!'],[/April Fools/i,'🤡 The radio says it is April Fools. Careful!'],[/Independence|fireworks|New Year/i,'🎆 The radio says fireworks!']];
try{const _rc=react;react=function(txt,r){_rc.apply(this,arguments);try{const m=RM.find(a=>a[0].test(txt));if(!m||!r||!r.p||!r.p[0])return;for(const e of E)if(e.k=='h'&&e.al&&!e.rm&&e.t=='Human'&&!e.z&&!e.in&&e.p&&e.p[2]&&Math.abs(e.p[2].x-r.p[0].x)<2600&&R()<.35)say(e,m[1])}catch(_){}}}catch(_){}

/* ---------- settings ---------- */
mkT(v=>'🎉 Holidays: '+(v?'On':'Off'),()=>HOLON,()=>{HOLON^=1;try{localStorage.setItem('rdHolidays',HOLON)}catch(_){}});
mkT(v=>'🎊 Start a holiday: '+(v<0?'Auto (follows the calendar)':HD[v].ic+' '+HD[v].n),()=>FORCE,()=>{FORCE=FORCE+1>=HD.length?-1:FORCE+1;fcnt++;if(FORCE>=0)HOLON=1;toast(FORCE<0?'Holidays follow the calendar':HD[FORCE].ic+' '+HD[FORCE].n)});
window.HOLI={HD,force:i=>{FORCE=i;fcnt++;HOLON=1},get act(){return act},CNT,get state(){return{egg:EGG.length,pum:PUM.length,gho:GHO.length,xt:XT.length,fw:FWK.length,fp:FPT.length}}};

/* ---------- logs ---------- */
LOGS.push(['🎉 Holidays',[
'Holidays follow the month and day clock under the season clock (each month has 15 days). A banner under the clock shows today\'s holiday or the next one and how many days are left. Each holiday lasts one in-game day, and the news announces when it starts and when it ends.',
'Settings: 🎉 Holidays turns all holidays on or off (remembered). 🎊 Start a holiday cycles Auto (follows the calendar), then each holiday in turn, and starts it right now so you can watch it. Fireworks, eggs, pumpkins, ghosts, the feast table, trees and snow show in the normal 2D view only. The gameplay parts also work in 3D mode.',
'🎆 New Year\'s Day (January, day 1): in the last 10 seconds of December a big countdown appears. Then a fireworks barrage starts the year, with a slower show for the rest of the day. People cheer.',
'💘 Valentine\'s Day (February, day 7): hearts float over couples, every ragdoll in a couple gets a $20 gift, and singles pair up more easily (a single boy asks a nearby single girl every 4 seconds, 50% chance she says yes).',
'🍀 St. Patrick\'s Day (March, day 8): a green tint and a rainbow. Every 3 seconds a random resident finds a gold coin worth $5.',
'🤡 April Fools\' Day (April, day 1): every 3 seconds a resident pranks a nearby one with a surprise shove and confetti. The news refuses to be believed.',
'🐰 Easter (April, day 12): 36 colored eggs are hidden around the camera, and 10 more are hidden whenever fewer than 12 are left. Residents walk toward eggs and collect them for $2 ($4 for kids). Leftover eggs are swept away at the end.',
'🎇 Independence Day (July, day 4): fireworks launch all day and people say ooh.',
'🎃 Halloween (October, day 15): a purple tint, 24 glowing pumpkins, and 8 ghosts that float around and scare anyone who comes near (they flee). Kids, plus about one in four adults who dress up, go trick or treating: they walk up to a grown-up, who hands out candy that heals 10 HP.',
'🦃 Thanksgiving (November, day 12): a giant feast table is set where the camera is. Everyone\'s hunger refills to full when the day starts and again every 40 seconds, half of all residents walk over and sit at the table, and they say what they are thankful for.',
'🎄 Christmas (December, day 12): snow falls, 6 decorated trees light up, Santa walks in (2000 HP, leaves at the end of the day) and a Gift Rain drops every 30 seconds. Every resident near the camera also receives one gift (a heal, a pistol, a knife, a sword or a shotgun) and $25 from Santa.',
'Radio: the news announces every holiday when it starts and ends, counts down the New Year, reports live numbers (fireworks launched, couples, coins, pranks, eggs, candies, guests at the table, gifts), and warns when a holiday is under a week away. People near a Radio react to the holiday news. The Talk Show has four new holiday scripts. Everything the radio says about holidays is in 📻 Radio lines with the reason.']]);
SAFE(()=>{const c=LOGS.find(x=>x[0]=='⚙ Settings');if(c)c[1].push('Holidays: 🎉 Holidays turns holidays on or off, and 🎊 Start a holiday starts any holiday right now (tap again to move to the next one, and after the last one it goes back to Auto, which follows the calendar).')});

/* ===== Skip day button ===== */
(function(){
 const DAYF=window.RDX&&RDX.DAY||9600;
 const lane=Array.from(document.querySelectorAll('#top .lane')).find(l=>l!==T3.row)||$('top');
 const b=document.createElement('button');b.textContent='\u23ED Skip day';b.title='Skip ahead to the start of the next in-game day';
 b.onclick=()=>{
  const to=(Math.floor(fr/DAYF)+1)*DAYF,d=to-fr;if(d<=0)return;
  fr=to;
  for(const e of E){if(e.hz!=null&&e.hz!==undefined)e.hz+=d;if(e.hun!=null)e.hun=Math.max(0,e.hun-100/19200*d);if(e.bor!=null)e.bor=Math.max(0,e.bor-100/11000*d)}
  b.classList.add('on');setTimeout(()=>b.classList.remove('on'),250);
  try{RX.push({t:'A day has passed.',u:fr+600})}catch(_){}
 };
 const sv=document.getElementById('rdSaveBtn'),rs=document.getElementById('rdResetBtn');if(rs&&sv){stP.append(rs);stP.append(sv)}
 lane.prepend(b);
 const bm=document.createElement('button');bm.textContent='\u23ED Skip month';bm.title='Skip ahead to day 1 of the next month';
 bm.onclick=()=>{const ML=15*DAYF,to=(Math.floor(fr/ML)+1)*ML,d=to-fr;fr=to;
  for(const e of E)if(e.hz!=null)e.hz+=d; /* hunger and boredom stay as they are, so nobody starves from the jump */
  bm.classList.add('on');setTimeout(()=>bm.classList.remove('on'),250);
  try{RX.push({t:'A month has passed.',u:fr+600})}catch(_){}};
 b.after(bm);
})();
})();
</script>
<script>
/* ===== ADD-ON: Clear wipes everything, double-tap properties for everything, Mechanical freeze + rope ===== */
function clearAllExtra(){
 try{for(const[n,g]of SV_ARR){if(n=='WPT'||n=='RLOG')continue;let a;try{a=g()}catch(_){continue}if(Array.isArray(a))a.length=0}}catch(_){}
 try{if(window.MECH)window.MECH.length=0}catch(_){}
 try{PDS.length=0;PMT.length=0}catch(_){}
 try{FOL=null}catch(_){}
 try{PC=null}catch(_){}
 try{RA=null}catch(_){}
 try{if(typeof IB!='undefined'&&IB){IB=null;IV.style.display='none'}}catch(_){}
 try{for(const el of [fm,window.PPEL,$('mn'),RMT])if(el)el.style.display='none'}catch(_){}
 try{if(window.MECHHIDE)window.MECHHIDE()}catch(_){}
 try{toast('🗑 Everything cleared')}catch(_){}
}
(function(){
 const IP=e=>{try{window.RDX10.itemPanel(e)}catch(x){console.error('props',x&&x.message,x&&x.stack)}};
 /* guns and bombs: their double-tap menu gets a Properties button */
 {const _m=menu;menu=function(e,x,y){_m.apply(this,arguments);try{const m=$('mn'),b=document.createElement('button');b.textContent='⚙ Properties';b.onclick=()=>{m.style.display='none';IP(e)};m.append(b)}catch(_){}}}
 /* C4: the remote gets a Properties button for the charge that was tapped */
 {let cur=null;const pb=document.createElement('button');pb.textContent='⚙ Properties';pb.style.cssText='padding:4px 10px';
  pb.onclick=()=>{RMT.style.display='none';if(cur&&!cur.rm)IP(cur)};RMT.insertBefore(pb,RMT.lastChild);
  const _c=c4Remote;c4Remote=function(x,y,e){cur=e||null;pb.style.display=e?'':'none';return _c.apply(this,arguments)}}
 /* radios: still change channel, and also open Properties */
 {const _r=radioNext;radioNext=function(e){const r=_r.apply(this,arguments);if(e&&e.p)IP(e);return r}}
})();
try{LOGS.push(['🗑 Clear everything, properties & machines',[
'🗑 Clear now wipes the whole world: ragdolls, animals, vehicles, buildings, props, weapons, bombs, liquids, disasters, ropes, UFOs and their shots, space worms, black holes, giant gifts, meteors, tornadoes, tsunamis, fires, queued news and all Mechanical machines. It also stops following or controlling anything and closes open menus. Your waypoints, the radio lines list, the terrain shape and your settings are kept (use Reset map for the terrain).',
'Double-tap anything for ⚙ Properties: ragdolls, animals and vehicles (menu), buildings (inside), props, melee weapons and syringes (opens right away), guns and bombs (their menu), C4 (the remote), radios (changes channel and opens Properties), and Mechanical machines (their panel now has Size and Freeze).',
'Mechanical slot: Motor Wheels and Pressure Chambers can now be frozen with the 🧊 Freeze button (they stop moving and show ice; a frozen chamber still pushes air) and roped with the 🪢 Rope button, to ragdolls, props, vehicles, other machines or a spot in the world. A rope pulls a frozen machine nowhere. Machines are now stored in save slots too.']])}catch(_){}
</script>
