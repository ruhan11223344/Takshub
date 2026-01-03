<!DOCTYPE html>
<html lang="bn">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>Taks Hub</title>

<style>
/* 🔥 Blogger Header Remove */
header, nav, .navbar, .header, .top-bar {display:none!important;}
body{
  margin:0!important;
  padding:0!important;
  font-family: Arial, sans-serif;
  background: linear-gradient(135deg,#0f2027,#203a43,#2c5364);
  color:#fff;
  text-align:center;
}
.app{padding:20px;}
.logo{
  width:110px;
  height:110px;
  margin:auto;
  border-radius:50%;
  background: linear-gradient(45deg,#00ffd5,#ffd000);
  display:flex;
  align-items:center;
  justify-content:center;
  font-size:26px;
  font-weight:bold;
  color:#000;
}
.date{
  margin-top:10px;
  font-size:15px;
}
.card{
  background: rgba(255,255,255,.15);
  margin:15px;
  padding:20px;
  border-radius:18px;
}
.count{
  font-size:42px;
  color:#00ffd5;
  font-weight:bold;
}
button{
  padding:14px 26px;
  border:none;
  border-radius:14px;
  font-weight:bold;
  background: linear-gradient(45deg,#ffd000,#ff9900);
}
.hidden{display:none;}
a{color:#00ffd5;text-decoration:none;font-weight:bold;}
</style>
</head>

<body>

<div class="app">

<div class="logo">Task Hub</div>

<!-- ✅ DATE FROM START -->
<div class="date" id="date"></div>

<div class="card">
  আজকের বাকি অ্যাড
  <div class="count" id="ads">200</div>
</div>

<div class="card">
  <button onclick="watchAd()">▶ বিজ্ঞাপন দেখুন</button>
</div>

<div class="card hidden" id="done">
  <h3>❌ ডেইলি অ্যাড লিমিট শেষ</h3>
  <a href="https://t.me/Taks_Hub_Add_Bot">📩 Bot Open</a><br><br>
  <a href="https://t.me/suportadminbd1">👤 Admin Contact</a>
</div>

</div>

<script>
// ✅ DATE 100% FIX
document.getElementById("date").innerText =
new Date().toLocaleDateString('bn-BD',{
  weekday:'long',
  year:'numeric',
  month:'long',
  day:'numeric'
});

// DAILY LIMIT
let today = new Date().toDateString();
let day = localStorage.getItem("day");
let ads = parseInt(localStorage.getItem("ads"));

if(day !== today || isNaN(ads)){
  ads = 200;
  localStorage.setItem("day", today);
  localStorage.setItem("ads", ads);
}
document.getElementById("ads").innerText = ads;

function watchAd(){
  if(ads<=0){
    document.getElementById("done").classList.remove("hidden");
    return;
  }
  ads--;
  localStorage.setItem("ads",ads);
  document.getElementById("ads").innerText = ads;
}
</script>

</body>
</html>
