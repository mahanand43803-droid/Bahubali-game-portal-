
<!DOCTYPE html>
<html lang="hi">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>BAHUBALI 3D RACING</title>
<style>
*{box-sizing:border-box}
body{margin:0;background:#050914;color:white;font-family:Arial;overflow:hidden}
canvas{display:block;width:100vw;height:100vh}
#hud{position:fixed;top:12px;left:12px;right:12px;display:flex;justify-content:space-between;pointer-events:none}
.panel{background:#071629dd;border:1px solid #00d9ff;padding:10px 14px;border-radius:12px;font-weight:bold}
#controls{position:fixed;bottom:22px;left:0;right:0;display:flex;justify-content:space-around}
button{background:#00cfff;color:#00101b;border:0;border-radius:15px;padding:16px 27px;font-size:25px;font-weight:bold}
#start{position:fixed;inset:0;background:#020817dd;display:flex;align-items:center;justify-content:center;text-align:center}
#start button{font-size:20px}
h1{color:#00eaff;text-shadow:0 0 15px #00dfff}
</style>
</head>
<body>
<canvas id="game"></canvas>

<div id="hud">
 <div class="panel">SCORE: <span id="score">0</span></div>
 <div class="panel">SPEED: <span id="speed">0</span></div>
</div>

<div id="controls">
 <button id="left">⬅️</button>
 <button id="right">➡️</button>
</div>

<div id="start">
 <div>
  <h1>BAHUBALI RACING</h1>
  <p>Traffic se bacho aur coins collect karo!</p>
  <button id="play">START RACE 🏁</button>
  <p>Mobile par Left / Right button dabao</p>
 </div>
</div>

<script>
const canvas=document.getElementById("game");
const ctx=canvas.getContext("2d");
let W,H,player=0,traffic=[],coins=[],score=0,speed=5,roadMove=0;
let playing=false,frame=0,keys={left:false,right:false};

function resize(){
 W=canvas.width=innerWidth;
 H=canvas.height=innerHeight;
}
addEventListener("resize",resize);resize();

function car(x,y,w,h,color){
 ctx.fillStyle="#111";
 ctx.fillRect(x-3,y+h*.7,w+6,h*.25);
 ctx.fillStyle=color;
 ctx.beginPath();
 ctx.moveTo(x+w*.15,y+h);
 ctx.lineTo(x+w*.05,y+h*.35);
 ctx.lineTo(x+w*.28,y+h*.08);
 ctx.lineTo(x+w*.75,y+h*.08);
 ctx.lineTo(x+w*.95,y+h*.35);
 ctx.lineTo(x+w*.85,y+h);
 ctx.closePath();ctx.fill();
 ctx.fillStyle="#9eeaff";
 ctx.fillRect(x+w*.27,y+h*.2,w*.46,h*.22);
 ctx.fillStyle="#fff";
 ctx.fillRect(x+w*.12,y+h*.82,w*.16,h*.09);
 ctx.fillRect(x+w*.72,y+h*.82,w*.16,h*.09);
}

function road(){
 let horizon=H*.23;
 let bottom=H;
 let center=W/2;
 ctx.fillStyle="#183d23";ctx.fillRect(0,0,W,H);
 ctx.fillStyle="#333a45";
 ctx.beginPath();
 ctx.moveTo(center-W*.12,horizon);
 ctx.lineTo(center+W*.12,horizon);
 ctx.lineTo(center+W*.49,bottom);
 ctx.lineTo(center-W*.49,bottom);
 ctx.fill();

 ctx.strokeStyle="#fff";ctx.lineWidth=4;
 ctx.beginPath();
 ctx.moveTo(center-W*.12,horizon);
 ctx.lineTo(center-W*.49,bottom);
 ctx.moveTo(center+W*.12,horizon);
 ctx.lineTo(center+W*.49,bottom);
 ctx.stroke();

 for(let lane=1;lane<=2;lane++){
  for(let i=0;i<9;i++){
   let t=(i/9+roadMove)%1;
   let y=horizon+t*t*(H-horizon);
   let x=center+(lane-1.5)*W*.245*t;
   let dash=5+t*28;
   ctx.fillStyle="#fff";
   ctx.fillRect(x-dash/2,y,dash, t*35+3);
  }
 }
 // roadside trees
 for(let i=0;i<12;i++){
  let t=(i/12+roadMove*.6)%1;
  let y=horizon+t*t*(H-horizon);
  let size=8+t*32;
  for(let side of [-1,1]){
   let x=center+side*(W*.13+t*W*.42);
   ctx.fillStyle="#704522";ctx.fillRect(x-size*.1,y,size*.2,size);
   ctx.fillStyle="#087b37";
   ctx.beginPath();ctx.arc(x,y,size*.55,0,Math.PI*2);ctx.fill();
  }
 }
}

function laneX(lane,y){
 let t=(y-H*.23)/(H*.77);
 return W/2+(lane-1)*W*.245*t;
}

function draw(){
 road();
 // traffic
 traffic.forEach(o=>{
  let y=o.y;
  let t=(y-H*.23)/(H*.77);
  let w=22+t*40,h=38+t*48;
  let x=laneX(o.lane,y)-w/2;
  car(x,y,w,h,o.color);
 });
 // coins
 coins.forEach(c=>{
  let t=(c.y-H*.23)/(H*.77);
  let x=laneX(c.lane,c.y);
  ctx.fillStyle="#ffd900";
  ctx.beginPath();ctx.arc(x,c.y,6+t*13,0,Math.PI*2);ctx.fill();
  ctx.strokeStyle="#fff5a0";ctx.lineWidth=2;ctx.stroke();
 });
 // player
 let y=H*.77,w=Math.min(65,W*.16),h=w*1.45;
 let x=W/2+player*W*.245-w/2;
 car(x,y,w,h,"#00dfff");
}

function reset(){
 player=0;traffic=[];coins=[];score=0;speed=5;frame=0;roadMove=0;
 document.getElementById("score").textContent=0;
}

function endGame(){
 playing=false;
 document.getElementById("start").style.display="flex";
 document.querySelector("#start h1").textContent="RACE OVER!";
 document.querySelector("#start p").textContent="Your Score: "+score;
 document.getElementById("play").textContent="PLAY AGAIN 🏁";
}

function loop(){
 if(!playing)return;
 frame++;
 speed=Math.min(13,5+score/250);
 roadMove=(roadMove+speed*.002)%1;
 if(keys.left)player=Math.max(-1,player-.075);
 if(keys.right)player=Math.min(1,player+.075);

 if(frame%65===0){
  traffic.push({lane:Math.floor(Math.random()*3)-1,y:H*.25,color:["#ff3434","#ffae00","#b44cff"][Math.floor(Math.random()*3)]});
 }
 if(frame%95===0){
  coins.push({lane:Math.floor(Math.random()*3)-1,y:H*.25});
 }

 traffic.forEach(o=>o.y+=speed*1.5);
 coins.forEach(c=>c.y+=speed*1.5);

 let py=H*.77;
 traffic=traffic.filter(o=>{
  if(o.y>py-35&&o.y<py+65&&o.lane===Math.round(player)){
   endGame();return false;
  }
  return o.y<H+100;
 });
 coins=coins.filter(c=>{
  if(c.y>py-25&&c.y<py+45&&c.lane===Math.round(player)){
   score+=10;return false;
  }
  return c.y<H+50;
 });
 score++;
 document.getElementById("score").textContent=score;
 document.getElementById("speed").textContent=Math.round(speed*10);
 draw();
 requestAnimationFrame(loop);
}

document.getElementById("play").onclick=()=>{
 reset();playing=true;
 document.getElementById("start").style.display="none";
 loop();
};

function hold(id,key){
 let b=document.getElementById(id);
 b.addEventListener("pointerdown",e=>{e.preventDefault();keys[key]=true});
 b.addEventListener("pointerup",()=>keys[key]=false);
 b.addEventListener("pointerleave",()=>keys[key]=false);
 b.addEventListener("pointercancel",()=>keys[key]=false);
}
hold("left","left");hold("right","right");
addEventListener("keydown",e=>{
 if(e.key==="ArrowLeft")keys.left=true;
 if(e.key==="ArrowRight")keys.right=true;
});
addEventListener("keyup",e=>{
 if(e.key==="ArrowLeft")keys.left=false;
 if(e.key==="ArrowRight")keys.right=false;
});
draw();
</script>
</body>
</html>
