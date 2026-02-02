<!DOCTYPE html>  
<html lang="en">  
<head>  
<meta charset="UTF-8">  
<title>Valentine?</title>  
  
<style>  
body {  
    margin: 0;  
    height: 100vh;  
    font-family: Arial, sans-serif;  
    background: linear-gradient(135deg, #ff758c, #ff7eb3);  
    overflow: hidden;  
    display: flex;  
    justify-content: center;  
    align-items: center;  
}  
  
.card {  
    background: white;  
    padding: 25px;  
    border-radius: 15px;  
    text-align: center;  
    width: 90%;  
    max-width: 350px;  
    box-shadow: 0 10px 25px rgba(0,0,0,0.3);  
    position: relative;  
    z-index: 2;  
}  
  
h1 {  
    color: #e91e63;  
}  
  
button {  
    padding: 12px 20px;  
    border: none;  
    border-radius: 25px;  
    font-size: 16px;  
    margin: 10px;  
    cursor: pointer;  
}  
  
.yes {  
    background: #e91e63;  
    color: white;  
}  
  
.no {  
    background: #ddd;  
    position: absolute;  
}  
  
img {  
    width: 100%;  
    margin-top: 15px;  
    border-radius: 10px;  
}  
  
/* Floating hearts */  
.heart {  
    position: absolute;  
    bottom: -20px;  
    color: rgba(255,255,255,0.8);  
    font-size: 20px;  
    animation: float 6s linear infinite;  
}  
  
@keyframes float {  
    0% { transform: translateY(0); opacity: 1; }  
    100% { transform: translateY(-100vh); opacity: 0; }  
}  
</style>  
</head>  
  
<body>  
  
<!-- Background Music -->  
<audio autoplay loop>  
  <source src="https://www.bensound.com/bensound-music/bensound-love.mp3" type="audio/mpeg">  
</audio>  
  
<div class="card" id="box">  
    <h1>Will you be my Valentine,<br>Shahrukh? ❤️</h1>  
    <button class="yes" onclick="yesClicked()">Yes 💘</button>  
    <button class="no" id="noBtn" onmouseover="moveNo()">No 🙈</button>  
</div>  
  
<script>  
// YES CLICK  
function yesClicked() {  
    document.getElementById("box").innerHTML = `  
        <h1>Best decision ever 😍💖</h1>  
        <p>I love you forever ❤️</p>  
        <img src="https://media.giphy.com/media/l0MYt5jPR6QX5pnqM/giphy.gif">  
    `;  
  
    // WhatsApp auto message  
    window.open(  
      "https://wa.me/?text=Yes! 💖 Best decision ever 😍 I love you too!",  
      "_blank"  
    );  
}  
  
// NO BUTTON RUNS AWAY  
function moveNo() {  
    const btn = document.getElementById("noBtn");  
    btn.style.top = Math.random() * 300 + "px";  
    btn.style.left = Math.random() * 200 + "px";  
}  
  
// Floating hearts generator  
setInterval(() => {  
    const heart = document.createElement("div");  
    heart.className = "heart";  
    heart.innerHTML = "❤️";  
    heart.style.left = Math.random() * 100 + "vw";  
    heart.style.fontSize = Math.random() * 20 + 15 + "px";  
    document.body.appendChild(heart);  
  
    setTimeout(() => heart.remove(), 6000);  
}, 500);  
</script>  
  
</body>  
</html>  
