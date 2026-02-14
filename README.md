<!DOCTYPE html>
<html lang="id">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>For Jasseline 🩷</title>

<style>
*{
  box-sizing:border-box;
  font-family:'Poppins',sans-serif;
}

body{
  margin:0;
  height:100vh;
  background:linear-gradient(180deg,#ffd6e8,#fff1f7);
  display:flex;
  justify-content:center;
  align-items:center;
}

.phone{
  width:360px;
  max-width:95%;
  background:#fff;
  border-radius:28px;
  padding:22px;
  box-shadow:0 22px 45px rgba(0,0,0,.18);
  display:flex;
  flex-direction:column;
  justify-content:space-between;
  animation:fade .8s ease;
}

@keyframes fade{
  from{opacity:0;transform:translateY(14px);}
  to{opacity:1;transform:translateY(0);}
}

h1{
  text-align:center;
  color:#ff4d88;
  margin-bottom:12px;
}

#text{
  flex:1;
  display:flex;
  align-items:center;
  justify-content:center;
  text-align:center;
  font-size:14.5px;
  line-height:1.7;
  color:#6b2245;
  padding:8px;
  transition:opacity .4s ease;
}

img{
  width:100%;
  border-radius:18px;
  margin-top:14px;
  display:none;
  box-shadow:0 14px 28px rgba(0,0,0,.22);
}

.photo-text{
  text-align:center;
  font-size:13px;
  color:#b8326a;
  margin-top:6px;
  display:none;
}

button{
  width:100%;
  padding:14px;
  border:none;
  border-radius:14px;
  font-size:15px;
  margin-top:10px;
  cursor:pointer;
}

#next{
  background:#ff4d88;
  color:#fff;
}

#dm{
  display:none;
  background:linear-gradient(45deg,#ff4d88,#ff85b3);
  color:white;
}
</style>
</head>

<body>

<!-- 🎧 MUSIK ROMANTIS / HANGAT -->
<audio autoplay loop>
  <source src="https://www.bensound.com/bensound-music/bensound-slowmotion.mp3">
</audio>

<div class="phone">
  <div>
    <h1>🩷 For Jasseline 🩷</h1>
    <div id="text"></div>

    <!-- FOTO MUNCUL DI AKHIR -->
    <img id="photo" src="https://i.pinimg.com/1200x/f1/28/97/f128971a3411acfe83deb657d54d417b.jpg" alt="my kid">
    <div id="photoText" class="photo-text">
      my little kid 🤍
    </div>
  </div>

  <div>
    <button id="next">Lanjut ➜</button>
    <button id="dm" onclick="goDM()">Balas Papa 🩷</button>
  </div>
</div>

<script>
const texts = [
  "Hai dede 🩷",
  "It’s papa.",
  "Papa bikin ini khusus buat kamu.",
  "Anakku yang manggil aku papa 🤍",
  "Papa manggil kamu dede.",
  "Kadang ade.",
  "Kadang… my favorite human.",
  "I know life can be heavy sometimes.",
  "Aku tau kamu sering kuat sendiri.",
  "Tapi kamu nggak harus selalu kuat.",
  "It’s okay to feel tired.",
  "It’s okay to feel lost.",
  "I’ll always be here for you.",
  "No matter what happens.",
  "Papa lihat usaha kamu.",
  "Papa lihat perjuangan kamu.",
  "And I’m so proud of you.",
  "Really. I’m proud of you.",
  "Papa sayang kamu.",
  "SAYANG BANGET.",
  "Kalau suatu hari kamu ngerasa sendirian…",
  "Ingat ini ya:",
  "Papa will stay. Always 🩷"
];

let i=0;
const textEl=document.getElementById("text");
const nextBtn=document.getElementById("next");
const photo=document.getElementById("photo");
const photoText=document.getElementById("photoText");
const dmBtn=document.getElementById("dm");

textEl.innerHTML=texts[0];

nextBtn.onclick=()=>{
  i++;
  textEl.style.opacity=0;

  setTimeout(()=>{
    if(i<texts.length){
      textEl.innerHTML=texts[i];
      textEl.style.opacity=1;
    }else{
      nextBtn.style.display="none";
      photo.style.display="block";
      photoText.style.display="block";
      dmBtn.style.display="block";
      textEl.innerHTML="Kalau kamu udah baca semuanya,<br>DM papa ya 🩷";
      textEl.style.opacity=1;
    }
  },300);
};

function goDM(){
  const msg=encodeURIComponent(
    "papa… 🩷\n" +
    "aku udah baca semuanya.\n" +
    "makasih yaa 🥺🤍\n" +
    "love u."
  );

  window.open(
    "https://www.instagram.com/direct/new/?username=drugstprn&text="+msg,
    "_blank"
  );
}
</script>

</body>
</html>
