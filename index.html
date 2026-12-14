<!DOCTYPE html>
<html lang="ru">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>DroneWar</title>
<style>
*{box-sizing:border-box}
body{
 margin:0;background:#101820;color:white;
 font-family:Arial;text-align:center;
}
h1{color:#65df9b}
canvas{
 width:96%;max-width:700px;
 background:#626b48;
 border:3px solid #9ba58c;
 border-radius:10px;
 touch-action:none;
}
.controls{
 display:flex;justify-content:center;
 gap:12px;margin:15px;flex-wrap:wrap;
}
button{
 padding:16px 22px;border:0;
 border-radius:12px;background:#303e4b;
 color:white;font-size:18px;
}
</style>
</head>
<body>

<h1>🚁 DRONE WAR</h1>
<p>Аркадная тренировочная миссия</p>

<canvas id="game" width="700" height="450"></canvas>

<div class="controls">
<button id="left">⬅️</button>
<button id="up">⬆️</button>
<button id="down">⬇️</button>
<button id="right">➡️</button>
<button id="action">💥 Импульс</button>
</div>

<p id="score">Очки: 0</p>

<script>
const c=document.getElementById("game");
const ctx=c.getContext("2d");

let drone={x:350,y:220};
let score=0;
let pulse=0;
let keys={};
let vehicles=[
{x:80,y:90,v:1.1},
{x:580,y:340,v:-1.3},
{x:500,y:120,v:0.9}
];

let buildings=[
{x:150,y:160,w:65,h:55,hp:1},
{x:480,y:260,w:75,h:65,hp:1},
{x:280,y:40,w:65,h:55,hp:1}
];

function button(id,key){
 const b=document.getElementById(id);
 b.onpointerdown=e=>{e.preventDefault();keys[key]=true};
 b.onpointerup=b.onpointerleave=()=>keys[key]=false;
}
button("left","left");
button("right","right");
button("up","up");
button("down","down");

document.getElementById("action").onclick=()=>{
 pulse=25;
 for(let v of vehicles){
  if(Math.hypot(v.x-drone.x,v.y-drone.y)<90){
   v.disabled=120;
   score+=10;
  }
 }
 for(let b of buildings){
  if(b.hp && Math.hypot(b.x+30-drone.x,b.y+25-drone.y)<90){
   b.hp=0;
   score+=20;
  }
 }
};

function draw(){
 ctx.clearRect(0,0,700,450);

 ctx.fillStyle="#737b50";
 ctx.fillRect(0,0,700,450);

 // Дороги
 ctx.fillStyle="#45483e";
 ctx.fillRect(0,200,700,55);
 ctx.fillRect(320,0,55,450);

 // Здания
 for(let b of buildings){
  if(!b.hp)continue;
  ctx.fillStyle="#a5a08c";
  ctx.fillRect(b.x,b.y,b.w,b.h);
  ctx.fillStyle="#555";
  ctx.fillRect(b.x+10,b.y+10,12,12);
  ctx.fillRect(b.x+40,b.y+10,12,12);
 }

 // Военная техника в игровом мире
 for(let v of vehicles){
  if(v.disabled>0){
   v.disabled--;
   ctx.fillStyle="#777";
  }else{
   ctx.fillStyle="#344e35";
   v.x+=v.v;
   if(v.x>680||v.x<20)v.v*=-1;
  }
  ctx.fillRect(v.x-20,v.y-12,40,24);
  ctx.fillStyle="#222";
  ctx.fillRect(v.x-12,v.y-17,24,10);
 }

 // Дрон
 ctx.save();
 ctx.translate(drone.x,drone.y);
 ctx.fillStyle="#20252a";
 ctx.fillRect(-15,-8,30,16);
 ctx.fillStyle="#ddd";
 ctx.beginPath();
 ctx.arc(-20,-13,7,0,7);
 ctx.arc(20,-13,7,0,7);
 ctx.arc(-20,13,7,0,7);
 ctx.arc(20,13,7,0,7);
 ctx.fill();
 ctx.restore();

 // Импульс
 if(pulse>0){
  ctx.strokeStyle="#ffb347";
  ctx.lineWidth=5;
  ctx.beginPath();
  ctx.arc(drone.x,dr
