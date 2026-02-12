<!DOCTYPE html>  
<html lang="en">  
<head>  
<meta charset="UTF-8" />  
<meta name="viewport" content="width=device-width, initial-scale=1.0" />  
<title>Be My Valentine 💖</title>  
  
<style>  
body {  
  margin: 0;  
  font-family: 'Poppins', sans-serif;  
  background: linear-gradient(135deg, #ff9a9e, #fad0c4);  
  display: flex;  
  justify-content: center;  
  align-items: center;  
  height: 100vh;  
  overflow: hidden;  
}  
  
/* Floating hearts */  
.heart {  
  position: absolute;  
  color: rgba(255, 255, 255, 0.6);  
  font-size: 20px;  
  animation: float 6s infinite ease-in;  
}  
  
@keyframes float {  
  0% { transform: translateY(100vh); opacity: 0; }  
  50% { opacity: 1; }  
  100% { transform: translateY(-10vh); opacity: 0; }  
}  
  
/* Popup box */  
.popup {  
  background: white;  
  padding: 30px;  
  border-radius: 20px;  
  text-align: center;  
  box-shadow: 0 10px 30px rgba(0,0,0,0.2);  
  max-width: 400px;  
  animation: pop 0.5s ease;  
}  
  
@keyframes pop {  
  from { transform: scale(0.8); opacity: 0; }  
  to { transform: scale(1); opacity: 1; }  
}  
  
.popup h1 {  
  color: #ff4d6d;  
  font-size: 22px;  
  margin-bottom: 20px;  
}  
  
.buttons {  
  display: flex;  
  justify-content: center;  
  gap: 20px;  
  position: relative;  
}  
  
button {  
  padding: 12px 25px;  
  border: none;  
  border-radius: 25px;  
  font-size: 16px;  
  cursor: pointer;  
  transition: 0.2s ease;  
}  
  
#yesBtn {  
  background: #ff4d6d;  
  color: white;  
}  
  
#yesBtn:hover {  
  transform: scale(1.1);  
}  
  
#noBtn {  
  background: #f8c0cc;  
  color: #333;  
  position: absolute;  
}  
  
/* Success message */  
.success {  
  display: none;  
  font-size: 22px;  
  color: #ff4d6d;  
  font-weight: bold;  
}  
</style>  
</head>  
  
<body>  
  
<div class="popup" id="popup">  
  <h1>Will you be my Valentine you beautiful girl? 💖</h1>  
  <div class="buttons">  
    <button id="yesBtn">Yes 💘</button>  
    <button id="noBtn">No 🙄</button>  
  </div>  
  <div class="success" id="successMessage">  
    Yayyy! You just made me the happiest person alive 😍💞  
  </div>  
</div>  
  
<script>  
// Create floating hearts  
for (let i = 0; i < 25; i++) {  
  const heart = document.createElement("div");  
  heart.className = "heart";  
  heart.innerHTML = "💖";  
  heart.style.left = Math.random() * 100 + "vw";  
  heart.style.animationDuration = 3 + Math.random() * 5 + "s";  
  heart.style.fontSize = 15 + Math.random() * 25 + "px";  
  document.body.appendChild(heart);  
}  
  
// NO button runs away  
const noBtn = document.getElementById("noBtn");  
  
noBtn.addEventListener("mouseover", moveButton);  
noBtn.addEventListener("click", moveButton);  
  
function moveButton() {  
  const x = Math.random() * (window.innerWidth - 100);  
  const y = Math.random() * (window.innerHeight - 60);  
  noBtn.style.left = x + "px";  
  noBtn.style.top = y + "px";  
}  
  
// YES button success  
document.getElementById("yesBtn").addEventListener("click", () => {  
  document.querySelector(".buttons").style.display = "none";  
  document.getElementById("successMessage").style.display = "block";  
});  
</script>  
  
</body>  
</html>  
