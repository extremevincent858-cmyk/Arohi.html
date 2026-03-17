index.html
<!DOCTYPE html>
<html>
<head>
<meta charset="UTF-8">
<title>Arohi ❤️</title>
<style>
body{
margin:0;
height:100vh;
display:flex;
justify-content:center;
align-items:center;
font-family:Arial;
background:linear-gradient(135deg,#ff758c,#ff7eb3);
overflow:hidden;
color:white;
text-align:center;
}
.container{
background:rgba(0,0,0,0.4);
padding:40px;
border-radius:20px;
}
button{
padding:12px 25px;
font-size:18px;
border:none;
border-radius:30px;
margin:10px;
cursor:pointer;
}
.yes{
background:#ff2e63;
color:white;
}
.no{
background:#555;
color:white;
position:relative;
}
.heart{
position:fixed;
bottom:-10px;
animation:float 6s linear forwards;
}
@keyframes float{
0%{transform:translateY(0);opacity:1;}
100%{transform:translateY(-100vh);opacity:0;}
}
.rose{
position:fixed;
top:-10px;
animation:fall 8s linear forwards;
}
@keyframes fall{
0%{transform:translateY(0) rotate(0);}
100%{transform:translateY(110vh) rotate(360deg);}
}
</style>
</head>
<body>
<div class="container">
<h1>Dear Arohi ❤️</h1>
<p>
From the moment you came into my life  
everything became magical ✨
</p>
<h2>Will You Be Mine Forever? 💍</h2>
<button class="yes" onclick="love()">Yes ❤️</button>
<button class="no" onmouseover="moveButton()" onclick="noLove()" id="noBtn">No 💔</button>
<p id="msg"></p>
</div>
<audio autoplay loop>
<source src="https://cdn.pixabay.com/download/audio/2022/03/15/audio_5d3f3d6f3a.mp3" type="audio/mpeg">
</audio>
<script>
function love(){
document.getElementById("msg").innerHTML=
"Arohi ❤️ You made Rafi the happiest person alive 💍";
setInterval(createHeart,300);
setInterval(createRose,500);
}
function noLove(){
let confirmLove = confirm("Are you sure Arohi? 🥺😢");
if(confirmLove){
document.getElementById("msg").innerHTML=
"Rafi is crying now 😭💔 Please think again...";
}
}
function moveButton(){
let btn=document.getElementById("noBtn");
btn.style.position="absolute";
btn.style.left=Math.random()*80+"vw";
btn.style.top=Math.random()*80+"vh";
}
function createHeart(){
let heart=document.createElement("div");
heart.className="heart";
heart.innerHTML="❤️";
heart.style.left=Math.random()*100+"vw";
heart.style.fontSize=(20+Math.random()*30)+"px";
document.body.appendChild(heart);
setTimeout(()=>heart.remove(),6000);
}
function createRose(){
let rose=document.createElement("div");
rose.className="rose";
rose.innerHTML="🌹";
rose.style.left=Math.random()*100+"vw";
document.body.appendChild(rose);
setTimeout(()=>rose.remove(),8000);
}
</script>
</body>
</html>
