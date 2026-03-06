# EID-MUBARAK
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<title>Ramadan Kareem</title>

<style>

body{
margin:0;
height:100vh;
display:flex;
justify-content:center;
align-items:center;
background:linear-gradient(#000428,#004e92);
font-family:Segoe UI;
overflow:hidden;
color:white;
}

/* Card */
.card{
width:500px;
height:620px;
background:rgba(255,255,255,0.08);
border-radius:30px;
text-align:center;
padding:30px;
box-shadow:0 0 80px gold;
backdrop-filter:blur(15px);
z-index:2;
}

/* Arabic text */
.arabic{
font-size:45px;
color:gold;
text-shadow:0 0 25px gold;
margin-top:10px;
}

/* English text */
h1{
font-size:40px;
color:gold;
text-shadow:0 0 30px gold;
}

p{
font-size:18px;
}

/* Lanterns */
.lanterns{
font-size:60px;
display:flex;
justify-content:space-around;
animation:swing 3s infinite ease-in-out;
}

@keyframes swing{
0%{transform:rotate(-5deg)}
50%{transform:rotate(5deg)}
100%{transform:rotate(-5deg)}
}

/* Moving Moon */
.moon{
width:120px;
height:120px;
background:gold;
border-radius:50%;
position:absolute;
top:80px;
left:-150px;
box-shadow:0 0 40px gold;
animation:moonmove 30s linear infinite;
}

.moon:after{
content:'';
position:absolute;
width:120px;
height:120px;
background:#004e92;
border-radius:50%;
left:35px;
top:-5px;
}

@keyframes moonmove{
0%{left:-150px}
100%{left:110%}
}

/* Stars */
.star{
position:absolute;
width:3px;
height:3px;
background:white;
border-radius:50%;
animation:twinkle 2s infinite alternate;
}

@keyframes twinkle{
from{opacity:0.2}
to{opacity:1}
}

/* Fireworks */
.fire{
position:absolute;
width:6px;
height:6px;
background:gold;
border-radius:50%;
animation:explode 1.5s forwards;
}

@keyframes explode{
0%{transform:scale(1);opacity:1}
100%{transform:scale(12);opacity:0}
}

/* Mosque skyline */
.mosque{
position:absolute;
bottom:0;
width:100%;
height:160px;
background:black;
clip-path:polygon(0 100%,10% 60%,20% 100%,30% 50%,40% 100%,50% 40%,60% 100%,70% 60%,80% 100%,90% 50%,100% 100%);
}

/* Button */
button{
margin-top:25px;
padding:12px 30px;
border:none;
border-radius:30px;
background:gold;
font-size:17px;
cursor:pointer;
box-shadow:0 0 20px gold;
}

button:hover{
background:orange;
}

</style>
</head>

<body>

<div class="moon"></div>

<div class="card">

<div class="lanterns">🏮 🏮 🏮</div>

<div class="arabic">رمضان كريم</div>

<h1>Ramadan Kareem 🌙</h1>

<p>
May Allah bless you with peace,<br>
joy and prosperity in this holy month.
</p>

<button onclick="playAudio()">Play Ramadan Nasheed 🔊</button>

<audio id="ramadanAudio">
<source src="C:\Users\Intel\Documents\Custom Office Templates\ramadan auido.mpeg" type="audio/mpeg">
</audio>

</div>

<div class="mosque"></div>

<script>

/* Create stars */
for(let i=0;i<150;i++){
let star=document.createElement("div");
star.className="star";
star.style.top=Math.random()*100+"%";
star.style.left=Math.random()*100+"%";
document.body.appendChild(star);
}

/* Fireworks */
setInterval(()=>{
let f=document.createElement("div");
f.className="fire";
f.style.left=Math.random()*100+"%";
f.style.top=Math.random()*60+"%";
document.body.appendChild(f);

setTimeout(()=>f.remove(),1500);

},900);

function playAudio(){
document.getElementById("ramadanAudio").play();
}

</script>

</body>
</html>
