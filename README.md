# Bug-Andro-V2-By-Ean-
Bug Wa  
<!DOCTYPE html>
<html lang="id">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>OTAX BUG SENDER</title>

<style>
*{
margin:0;
padding:0;
box-sizing:border-box;
font-family:Arial,sans-serif;
}

body{
height:100vh;
display:flex;
justify-content:center;
align-items:center;
background:radial-gradient(circle at top,#1b1464,#090016,#000);
overflow:hidden;
color:white;
}

.blur{
position:absolute;
width:300px;
height:300px;
background:#3b82f6;
filter:blur(120px);
opacity:0.4;
}

.blur2{
position:absolute;
width:250px;
height:250px;
background:#9333ea;
filter:blur(120px);
opacity:0.4;
right:0;
bottom:0;
}

.panel{
position:relative;
width:340px;
padding:20px;
border-radius:25px;
background:rgba(255,255,255,0.06);
backdrop-filter:blur(20px);
border:1px solid rgba(255,255,255,0.1);
box-shadow:0 0 30px rgba(0,0,0,0.6);
}

.logo{
text-align:center;
font-size:28px;
font-weight:bold;
margin-bottom:20px;
background:linear-gradient(to right,#60a5fa,#c084fc);
-webkit-background-clip:text;
-webkit-text-fill-color:transparent;
}

.label{
font-size:12px;
margin-bottom:8px;
opacity:0.7;
}

.input{
width:100%;
padding:14px;
border:none;
outline:none;
border-radius:15px;
background:rgba(255,255,255,0.08);
color:white;
margin-bottom:18px;
}

.grid{
display:grid;
grid-template-columns:1fr 1fr;
gap:12px;
margin-bottom:18px;
}

.card{
background:rgba(255,255,255,0.06);
border:1px solid rgba(255,255,255,0.08);
padding:15px;
border-radius:18px;
text-align:center;
cursor:pointer;
transition:0.25s;
}

.card:hover{
transform:scale(1.05);
background:rgba(96,165,250,0.2);
}

.card.active{
background:rgba(59,130,246,0.35);
border:1px solid #60a5fa;
box-shadow:0 0 15px #3b82f6;
}

.send{
width:100%;
padding:15px;
border:none;
border-radius:18px;
font-size:16px;
font-weight:bold;
background:linear-gradient(to right,#3b82f6,#8b5cf6);
color:white;
cursor:pointer;
transition:0.3s;
}

.send:hover{
transform:scale(1.03);
}

.loading{
margin-top:18px;
display:none;
}

.bar{
width:100%;
height:12px;
background:rgba(255,255,255,0.1);
border-radius:20px;
overflow:hidden;
margin-top:10px;
}

.fill{
width:0%;
height:100%;
background:linear-gradient(to right,#3b82f6,#8b5cf6);
transition:0.2s;
}

.result{
margin-top:18px;
text-align:center;
font-weight:bold;
display:none;
color:#60a5fa;
animation:blink 1s infinite;
}

@keyframes blink{
50%{opacity:0.5;}
}
</style>
</head>
<body>

<div class="blur"></div>
<div class="blur2"></div>

<div class="panel">
<div class="logo">OTAX</div>

<div class="label">NOMOR TARGET</div>
<input type="text" class="input" id="nomor" placeholder="08xxxxxxxxxx">

<div class="label">PILIH BUG</div>
<div class="grid">
<div class="card active">SPAM DELAY</div>
<div class="card">SPAM CRASH</div>
<div class="card">INVISIBLE BUG</div>
<div class="card">DELAY UI</div>
</div>

<div class="label">PILIH SERVER</div>
<div class="grid">
<div class="card active">Pribadi</div>
<div class="card">Global</div>
</div>

<button class="send" onclick="mulaiPrank()">KIRIM BUG</button>

<div class="loading" id="loading">
<div style="margin-bottom:8px">Mengirim bug WhatsApp...</div>
<div class="bar">
<div class="fill" id="fill"></div>
</div>
</div>

<div class="result" id="result">
BUG BERHASIL DIKIRIM 😂
</div>
</div>

<script>
function mulaiPrank(){
const nomor=document.getElementById('nomor').value;

if(nomor.trim()===''){
alert('Masukkan nomor target!');
return;
}

const loading=document.getElementById('loading');
const fill=document.getElementById('fill');
const result=document.getElementById('result');

loading.style.display='block';
result.style.display='none';
fill.style.width='0%';

let progress=0;

const interval=setInterval(()=>{
progress+=4;
fill.style.width=progress+'%';

if(progress>=100){
clearInterval(interval);
setTimeout(()=>{
loading.style.display='none';
result.style.display='block';
},700);
}
},120);
}
</script>

</body>
</html>
