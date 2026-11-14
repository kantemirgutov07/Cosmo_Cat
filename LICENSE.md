[Cosmo_Cat_(VIP).html](https://github.com/user-attachments/files/34847436/Cosmo_Cat_.VIP.html)
<!doctype html>
<html lang="ru">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>Cosmo Cat — Космический раннер</title>
<style>
:root{color-scheme:dark;--text:#eff5ff;--muted:#9daed6;--blue:#42d9ff;--purple:#a35cff}
*{box-sizing:border-box}
body{margin:0;min-height:100vh;display:grid;place-items:center;padding:18px;background:radial-gradient(ellipse at 50% 0%,#17123e 0,#07091c 45%,#02040d 100%);color:var(--text);font-family:ui-monospace,SFMono-Regular,Menlo,Consolas,monospace}
.app{width:min(1120px,100%)}
.header{display:flex;align-items:center;justify-content:space-between;gap:12px;margin-bottom:12px;text-transform:uppercase;letter-spacing:.16em;font-size:12px;color:#a9b7e9}
.logo{font-weight:900;color:white;text-shadow:0 0 15px #6b7cff;letter-spacing:.2em}
.frame{position:relative;border:1px solid #5a56a0;box-shadow:0 0 32px #3020a044,0 20px 80px #0009;overflow:hidden;background:#05091d;border-radius:8px}
canvas{display:block;width:100%;height:auto;aspect-ratio:16/7;image-rendering:pixelated;touch-action:manipulation;cursor:pointer}
.hud{position:absolute;top:15px;left:18px;right:18px;display:flex;justify-content:space-between;align-items:flex-start;gap:10px;pointer-events:none;font-size:clamp(10px,1.5vw,15px);letter-spacing:.08em;text-shadow:0 2px 5px #000}
.hud .right{text-align:right;line-height:1.7}.muted{color:#aebce5}
.overlay{position:absolute;inset:0;display:flex;align-items:center;justify-content:center;flex-direction:column;text-align:center;padding:18px;background:linear-gradient(180deg,#02051a22,#05051b8c);text-shadow:0 2px 8px #000}
.overlay.hidden{display:none}
.kicker{font-size:11px;letter-spacing:.35em;color:#b9a6ff;margin-bottom:12px}
h1{margin:0 0 10px;font-size:clamp(25px,5vw,54px);letter-spacing:.1em;color:#fff;text-shadow:0 0 12px #54dfff,3px 3px #6e3dba}
.message{margin:0 0 22px;font-size:clamp(12px,1.8vw,18px);color:#e4edff}
button{font:inherit;font-weight:800;letter-spacing:.1em;color:#fff;background:linear-gradient(100deg,#2567d9,#823fe1);border:1px solid #a9dfff;border-radius:4px;padding:12px 20px;cursor:pointer;box-shadow:0 0 22px #287dff55;pointer-events:auto}
button:hover{filter:brightness(1.2);transform:translateY(-1px)}
.footer{display:flex;justify-content:space-between;align-items:center;flex-wrap:wrap;gap:12px;padding:14px 2px 0;font-size:11px;letter-spacing:.08em;color:#8190bc}
.keys{display:flex;align-items:center;gap:8px;flex-wrap:wrap}
kbd{border:1px solid #606ca9;border-bottom-width:3px;border-radius:3px;padding:5px 8px;color:#f4f5ff;min-width:27px;text-align:center;font:inherit;background:#111633}
@media(max-width:600px){body{padding:9px}.header{font-size:9px}.hud{top:8px;left:9px;right:9px}.footer{font-size:9px}.overlay{padding:8px}.message{margin-bottom:12px}button{padding:9px 13px}}
</style>
</head>
<body>
<main class="app">
 <header class="header"><div class="logo">✦ COSMO CAT</div><div>GALAXY RUNNER / 001</div></header>
 <section class="frame">
  <canvas id="game" width="960" height="420" aria-label="Космический раннер. Перелетайте между двумя полосами и уклоняйтесь от астероидов и дронов."></canvas>
  <div class="hud"><div>♥ <span id="lives">×1</span><div class="muted" style="margin-top:8px">КОСМОС · СЕКТОР 01</div></div><div class="right">СЧЁТ: <b id="score">00000</b><br>РЕКОРД: <b id="best">00000</b></div></div>
  <div class="overlay" id="overlay"><div class="kicker" id="kicker">8-BIT GALAXY ARCADE</div><h1 id="title">COSMO CAT</h1><p class="message" id="message">Нажми ПРОБЕЛ, чтобы начать</p><button id="start">НАЧАТЬ ПОЛЁТ ↗</button></div>
 </section>
 <footer class="footer"><div class="keys"><kbd>SPACE</kbd><kbd>↑</kbd><span>СМЕНИТЬ ПОЛОСУ</span><kbd>P</kbd><span>ПАУЗА</span></div><div>УКЛОНЯЙСЯ ОТ АСТЕРОИДОВ И ДРОНОВ</div></footer>
</main>
<script>
(()=>{
const canvas=document.querySelector('#game'),ctx=canvas.getContext('2d'),$=id=>document.getElementById(id);
const W=960,H=420,topY=112,bottomY=286;
const laser = {
  phase: "idle",
  timer: 0,
  nextAt: 0,
  beamY: (112 + 286) / 2 +22
};
let state='ready',score=0,best=+(localStorage.getItem('cosmoCatBest')||0),speed=4.0,spawn=90,last=0,scroll=0,elapsed=0,obstacles=[],stars=[],particles=[],lives=3;
$('best').textContent=String(best).padStart(5,'0');
for(let i=0;i<130;i++)stars.push({x:Math.random()*W,y:Math.random()*H,z:.25+Math.random()*1.8,size:Math.random()<.15?3:1,phase:Math.random()*7});
const cat={x:112,y:bottomY,w:60,h:45,targetY:bottomY,run:0};

const catSprite=new Image(); catSprite.src='cat.png';
const rnd=(a,b)=>a+Math.random()*(b-a);
function rect(x,y,w,h,c){ctx.fillStyle=c;ctx.fillRect(Math.round(x),Math.round(y),w,h)}
function circle(x,y,r,c){ctx.fillStyle=c;ctx.beginPath();ctx.arc(x,y,r,0,Math.PI*2);ctx.fill()}
function drawSpace(t){
 ctx.fillStyle='#020308';ctx.fillRect(0,0,W,H);
 stars.forEach(s=>{const x=((s.x-scroll*s.z*.25)%(W+10)+W+10)%(W+10);const tw=.35+.65*(.5+.5*Math.sin(t*.002+s.phase));ctx.globalAlpha=tw;rect(x,s.y,s.size,s.size,s.z>1.5?'#b9dcff':'#edf4ff')});ctx.globalAlpha=1;
 // Две тонкие светящиеся полосы полёта
 [topY+22,bottomY+22].forEach((y,i)=>{ctx.globalAlpha=.28;rect(0,y,W,1,i===0?'#8d69ff':'#35cfff');ctx.globalAlpha=.12;rect(0,y+4,W,1,'#7d8dff');ctx.globalAlpha=1});
}
function drawAsteroid(a){
 ctx.save();ctx.translate(a.x,a.y);ctx.rotate(a.rot);const r=a.r;const pts=[];for(let i=0;i<12;i++){let ang=i*Math.PI/6,rr=r*(.78+(.5+.5*Math.sin(i*12.7+a.seed))*.23);pts.push([Math.cos(ang)*rr,Math.sin(ang)*rr])}ctx.beginPath();pts.forEach((p,i)=>i?ctx.lineTo(...p):ctx.moveTo(...p));ctx.closePath();ctx.fillStyle='#514d7c';ctx.fill();ctx.strokeStyle='#a6a4df';ctx.lineWidth=2;ctx.stroke();circle(-r*.25,-r*.2,r*.19,'#282744');circle(r*.3,r*.22,r*.13,'#302d50');circle(r*.18,-r*.36,r*.08,'#252541');rect(-r*.45,-r*.45,Math.max(3,r*.25),3,'#b4b6f5');ctx.restore();
}
function drawDrone(d,t){
 ctx.save();ctx.translate(d.x,d.y);const pulse=1+Math.sin(t*.009+d.phase)*.08;
 // Небольшой инопланетный дрон с центральным глазом и боковыми огоньками
 ctx.globalAlpha=.22;circle(0,0, d.r+8,'#ff3d9a');ctx.globalAlpha=1;
 ctx.fillStyle='#40245f';ctx.strokeStyle='#ff83d0';ctx.lineWidth=2;ctx.beginPath();ctx.moveTo(-d.r,-5);ctx.lineTo(-d.r-8,-11);ctx.lineTo(-d.r-11,-5);ctx.lineTo(-d.r-7,5);ctx.lineTo(-d.r,5);ctx.closePath();ctx.fill();ctx.stroke();
 ctx.beginPath();ctx.moveTo(d.r,-5);ctx.lineTo(d.r+8,-11);ctx.lineTo(d.r+11,-5);ctx.lineTo(d.r+7,5);ctx.lineTo(d.r,5);ctx.closePath();ctx.fill();ctx.stroke();
 circle(0,0,d.r,'#743a91');circle(0,0,d.r*.68,'#c35ad4');circle(0,0,d.r*.38*pulse,'#ffecff');circle(0,0,d.r*.18,'#39f6ff');
 circle(-d.r-8,0,2.5,'#ff6a54');circle(d.r+8,0,2.5,'#ff6a54');ctx.restore();
}
function drawCat(t){
  const x=cat.x,y=cat.y;
 // Красно-оранжевое анимированное пламя из сопла ранца (направлено влево)
 if(state==='running'){
   const f=2+Math.random()*5, nozzleX=x+5, nozzleY=y+29;
   // мягкое красное свечение
   circle(nozzleX-7, nozzleY, 8+f*.45, '#690b19');
   // внешний красный язык
   ctx.fillStyle='#0000ff';ctx.beginPath();
   ctx.moveTo(nozzleX, nozzleY-5);ctx.lineTo(nozzleX-13-f, nozzleY-1);
   ctx.lineTo(nozzleX-18-f, nozzleY+1);ctx.lineTo(nozzleX-8-f, nozzleY+4);
   ctx.lineTo(nozzleX, nozzleY+5);ctx.closePath();ctx.fill();
   // оранжевое ядро
   ctx.fillStyle='#ff7628';ctx.beginPath();ctx.moveTo(nozzleX, nozzleY-3);
   ctx.lineTo(nozzleX-8-f*.55,nozzleY);ctx.lineTo(nozzleX-11-f*.45,nozzleY+1);
   ctx.lineTo(nozzleX,nozzleY+3);ctx.closePath();ctx.fill();
   // яркий жёлтый участок у сопла
   ctx.fillStyle='#ffd35b';ctx.fillRect(nozzleX-5,nozzleY-1,5,2);
   for(let i=0;i<3;i++)circle(nozzleX-10-Math.random()*13,nozzleY+(Math.random()-.5)*12,1+Math.random()*1.2,i%2?'#ff452b':'#ffb33b');
 }
 // Неподвижный PNG кота. Физика и координаты персонажа не меняются.
 if(catSprite.complete&&catSprite.naturalWidth>0){
   ctx.drawImage(catSprite,x+1,y-18,90,65);
 }else{
   // Запасной кот, если cat.png ещё не найден
   rect(x+5,y+20,12,15,'#e78b55');rect(x+8,y+24,7,7,'#52dcff');
   rect(x+14,y+31,9,11,'#e6edff');rect(x+16,y+39,10,5,'#a8c7ff');
   rect(x+39,y+31,8,10,'#e6edff');rect(x+37,y+39,10,5,'#a8c7ff');
   rect(x+10,y+16,37,20,'#dce8ff');rect(x+17,y+13,23,23,'#f4f6ff');
   circle(x+38,y+13,21,'#b9dfff');circle(x+38,y+13,17,'#253c77');circle(x+34,y+10,12,'#486bc0');
   circle(x+32,y+11,2,'#fff');circle(x+44,y+11,2,'#fff');
 }
}
//Лазер
function drawLaser(t) {
  if (score >= 2000 || laser.phase === 'idle') return;

  const y = laser.beamY;

  if (laser.phase === 'warning') {
    const pulse = 0.6 + 0.4 * Math.sin(t * 0.025);

    ctx.save();
    ctx.globalAlpha = pulse;
    ctx.fillStyle = '#ff001e';
    ctx.shadowColor = '#ff001e';
    ctx.shadowBlur = 25;
    ctx.font = 'bold 48px monospace';
    ctx.textAlign = 'center';
    ctx.fillText('!', 480, y);
    ctx.restore();

    ctx.save();
    ctx.strokeStyle = '#ff001e';
    ctx.globalAlpha = 0.4;
    ctx.setLineDash([10, 10]);
    ctx.lineWidth = 3;
    ctx.beginPath();
    ctx.moveTo(0, y);
    ctx.lineTo(960, y);
    ctx.stroke();
    ctx.setLineDash([]);
    ctx.restore();
  }

  if (laser.phase === 'fire') {
    ctx.save();

    ctx.strokeStyle = '#ff001e';
    ctx.lineWidth = 15;
    ctx.shadowColor = '#ff001e';
    ctx.shadowBlur = 35;
    ctx.beginPath();
    ctx.moveTo(0, y);
    ctx.lineTo(960, y);
    ctx.stroke();

    ctx.strokeStyle = '#ffffff';
    ctx.lineWidth = 3;
    ctx.beginPath();
    ctx.moveTo(0, y);
    ctx.lineTo(960, y);
    ctx.stroke();

    ctx.restore();
  }
}
function draw(){
 const t=performance.now();drawSpace(t);
 for(let i=0;i<24;i++){const x=((i*49-scroll*1.2)%(W+20)+W+20)%(W+20);rect(x,baseYSafe()+((i*31)%90),2,2,'#25336a')}
 obstacles.forEach(o=>o.type==='asteroid'?drawAsteroid(o):drawDrone(o,t));drawLaser(t);drawCat(t);
 particles.forEach(p=>circle(p.x,p.y,p.r,p.c));
}
function baseYSafe(){return 320}
function startGame(){score=0;laser.phase = 'idle'; laser.timer = 0; laser.nextAt = 0;speed=4;spawn=85;obstacles=[];particles=[];lives=1;cat.y=bottomY;cat.targetY=bottomY;state='running';$('score').textContent='00000';$('lives').textContent='×1';$('overlay').classList.add('hidden');last=performance.now()}
function jump(){if(state==='ready'||state==='over'){startGame();return}if(state==='paused'){resume();return}cat.targetY=cat.targetY===bottomY?topY:bottomY}
function pause(){if(state==='running'){state='paused';showOverlay('ПАУЗА','КОСМИЧЕСКИЙ ОТДЫХ','Нажми P или кнопку ниже, чтобы продолжить','ПРОДОЛЖИТЬ ▶')}else if(state==='paused')resume()}
function resume(){state='running';$('overlay').classList.add('hidden');last=performance.now()}
function showOverlay(title,kicker,msg,btn){$('title').textContent=title;$('kicker').textContent=kicker;$('message').textContent=msg;$('start').textContent=btn;$('overlay').classList.remove('hidden')}
function crash(){state='over';lives=0;$('lives').textContent='×0';const n=Math.floor(score);if(n>best){best=n;localStorage.setItem('cosmoCatBest',best)}$('best').textContent=String(best).padStart(5,'0');showOverlay('СТОЛКНОВЕНИЕ','СВЯЗЬ ПОТЕРЯНА',`ТВОЙ СЧЁТ: ${String(n).padStart(5,'0')}`,'ПОПРОБОВАТЬ СНОВА ↻');for(let i=0;i<22;i++)particles.push({x:cat.x+30,y:cat.y+20,vx:rnd(-4,4),vy:rnd(-5,3),r:rnd(1,3),life:30,c:i%2?'#64eaff':'#bd7aff'})}
function update(dt){
 if(state!=='running')return;
 function drawLaser(t) {
  if (score >= 2000 || laser.phase === 'idle') return;

  const y = laser.beamY;

  if (laser.phase === 'warning') {
    const pulse = 0.6 + 0.4 * Math.sin(t * 0.025);

    ctx.save();
    ctx.globalAlpha = pulse;
    ctx.fillStyle = '#ff001e';
    ctx.shadowColor = '#ff001e';
    ctx.shadowBlur = 25;
    ctx.font = 'bold 48px monospace';
    ctx.textAlign = 'center';
    ctx.fillText('!', 480, y);
    ctx.restore();

    ctx.save();
    ctx.strokeStyle = '#ff001e';
    ctx.globalAlpha = 0.4;
    ctx.setLineDash([10, 10]);
    ctx.lineWidth = 3;
    ctx.beginPath();
    ctx.moveTo(0, y);
    ctx.lineTo(960, y);
    ctx.stroke();
    ctx.setLineDash([]);
    ctx.restore();
  }

  if (laser.phase === 'fire') {
    ctx.save();

    ctx.strokeStyle = '#ff001e';
    ctx.lineWidth = 15;
    ctx.shadowColor = '#ff001e';
    ctx.shadowBlur = 35;
    ctx.beginPath();
    ctx.moveTo(0, y);
    ctx.lineTo(960, y);
    ctx.stroke();

    ctx.strokeStyle = '#ffffff';
    ctx.lineWidth = 3;
    ctx.beginPath();
    ctx.moveTo(0, y);
    ctx.lineTo(960, y);
    ctx.stroke();

    ctx.restore();
  }
}
 const d=Math.min(dt/16.67,2.4);elapsed+=dt;score+=d*speed*.095;speed=Math.min(8.5,speed+.008*d);scroll+=speed*d;cat.run+=d*.25;
 // Плавное перемещение к выбранной полосе, без резкого телепортирования
 cat.y+=(cat.targetY-cat.y)*Math.min(1,.12*d);
 spawn-=d;if(spawn<=0){const lane=Math.random()<.5?topY:bottomY;const type=Math.random()<.62?'asteroid':'drone';if(type==='asteroid'){const r=rnd(17,27);obstacles.push({type,x:W+35,y:lane+22,r,rot:rnd(0,6),spin:rnd(-.035,.035),seed:rnd(0,10),lane})}else{const r=rnd(15,20);obstacles.push({type,x:W+35,y:lane+22,r,phase:rnd(0,7),lane})}spawn=rnd(50,80)-(speed-4)*2.5}
 obstacles.forEach(o=>{o.x-=speed*d;if(o.type==='asteroid')o.rot+=o.spin*d});obstacles=obstacles.filter(o=>o.x+(o.r||20)>-20);
 for(const o of obstacles){const dx=cat.x+27-o.x,dy=cat.y+22-o.y;const r=o.r||18;if(Math.abs(dx)<r+22&&Math.abs(dy)<r+16){crash();break}}
 particles.forEach(p=>{p.x+=p.vx*d;p.y+=p.vy*d;p.life-=d});particles=particles.filter(p=>p.life>0);$('score').textContent=String(Math.floor(score)).padStart(5,'0');
}
function loop(now){const dt=last?now-last:16.67;last=now;update(dt);draw();requestAnimationFrame(loop)}
$('start').addEventListener('click',()=>state==='paused'?resume():startGame());
canvas.addEventListener('pointerdown',jump);
window.addEventListener('keydown',e=>{if(['Space','ArrowUp','ArrowDown'].includes(e.code))e.preventDefault();if((e.code==='Space'||e.code==='ArrowUp'||e.code==='ArrowDown')&&!e.repeat)jump();if(e.code==='KeyP'||e.code==='Escape')pause()});
draw();requestAnimationFrame(loop);
})();
</script>
</body>
</html>
