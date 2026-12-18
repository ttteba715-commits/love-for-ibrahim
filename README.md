
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>For Ibrahim ♡</title>
<style>
* { box-sizing: border-box; }
body {
  margin: 0;
  min-height: 100vh;
  overflow: hidden;
  background: radial-gradient(ellipse at center, #351021 0%, #160711 55%, #080309 100%);
  color: white;
  font-family: Georgia, serif;
  display: flex;
  align-items: center;
  justify-content: center;
}
canvas { position: fixed; inset: 0; width: 100%; height: 100%; }
.content {
  position: relative;
  z-index: 2;
  text-align: center;
  padding: 20px;
}
h1 {
  font-size: clamp(27px, 7vw, 43px);
  font-weight: normal;
  color: #ffd5e4;
  text-shadow: 0 0 20px #ff4c91;
  margin-bottom: 8px;
}
p {
  color: #eeb6ce;
  letter-spacing: 3px;
  font-size: 13px;
}
.heart-wrap {
  width: 230px;
  height: 230px;
  margin: 35px auto;
  perspective: 800px;
  display: grid;
  place-items: center;
}
.heart {
  position: relative;
  width: 110px;
  height: 110px;
  background: linear-gradient(145deg, #ffb2d0, #fa277b 45%, #9d0648);
  transform: rotate(-45deg);
  animation: beat 1.15s infinite, glow 2s infinite alternate;
  box-shadow: 0 0 30px #ff347d, 0 0 75px #e91e63;
}
.heart::before, .heart::after {
  content: "";
  position: absolute;
  width: 110px;
  height: 110px;
  border-radius: 50%;
  background: inherit;
}
.heart::before { top: -55px; left: 0; }
.heart::after { left: 55px; top: 0; }
@keyframes beat {
  0%,100% { transform: rotate(-45deg) scale(1); }
  15% { transform: rotate(-45deg) scale(1.16); }
  30% { transform: rotate(-45deg) scale(1); }
  45% { transform: rotate(-45deg) scale(1.1); }
}
@keyframes glow {
  from { filter: brightness(.85); }
  to { filter: brightness(1.3); }
}
.words {
  min-height: 35px;
  font-size: 21px;
  color: #ffd4e6;
  text-shadow: 0 0 15px #ff4d96;
  animation: fade 3s infinite;
}
@keyframes fade {
  0%,100% { opacity: .3; }
  50% { opacity: 1; }
}
.small {
  margin-top: 35px;
  font-size: 15px;
  letter-spacing: 1px;
  color: #f5c3d8;
}
.spark {
  position: fixed;
  color: #ffb8d5;
  animation: float 5s linear infinite;
  opacity: .7;
}
@keyframes float {
  from { transform: translateY(105vh) rotate(0deg); opacity: 0; }
  20% { opacity: .8; }
  to { transform: translateY(-10vh) rotate(360deg); opacity: 0; }
}
</style>
</head>
<body>
<canvas id="stars"></canvas>
<div class="content">
  <h1>For Ibrahim ♡</h1>
  <p>YOU ARE MY FAVORITE UNIVERSE</p>
  <div class="heart-wrap">
    <div class="heart"></div>
  </div>
  <div class="words" id="words">I love you</div>
  <div class="small">In every universe, it's you. ♡</div>
</div>
<script>
const canvas = document.getElementById("stars");
const ctx = canvas.getContext("2d");
let stars = [];
function resize() {
  canvas.width = innerWidth * devicePixelRatio;
  canvas.height = innerHeight * devicePixelRatio;
  ctx.setTransform(devicePixelRatio,0,0,devicePixelRatio,0,0);
  stars = Array.from({length:110},()=>({
    x:Math.random()*innerWidth,
    y:Math.random()*innerHeight,
    r:Math.random()*1.8+.3,
    a:Math.random()
  }));
}
resize();
window.addEventListener("resize",resize);
function draw() {
  ctx.clearRect(0,0,innerWidth,innerHeight);
  stars.forEach(s=>{
    s.a += (Math.random()-.5)*.08;
    s.a = Math.max(.15,Math.min(1,s.a));
    ctx.beginPath();
    ctx.arc(s.x,s.y,s.r,0,Math.PI*2);
    ctx.fillStyle=`rgba(255,190,220,${s.a})`;
    ctx.fill();
  });
  requestAnimationFrame(draw);
}
draw();

const phrases = [
 "I love you ♡",
 "Je t’aime ♡",
 "Te amo ♡",
 "Ti amo ♡",
 "愛してる ♡",
 "Я тебя люблю ♡",
 "أحبك ♡",
 "أحبج هواي ♡"
];
let i=0;
setInterval(()=>{
  i=(i+1)%phrases.length;
  document.getElementById("words").textContent=phrases[i];
},2500);

for(let j=0;j<18;j++){
  const s=document.createElement("div");
  s.className="spark";
  s.textContent=Math.random()>.5?"✧":"♡";
  s.style.left=Math.random()*100+"vw";
  s.style.animationDelay=Math.random()*5+"s";
  s.style.fontSize=(12+Math.random()*17)+"px";
  document.body.appendChild(s);
}
</script>
</body>
</html>

