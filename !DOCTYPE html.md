<!DOCTYPE html>  
<html>  
<head>  
<meta name="viewport" content="width=device-width, initial-scale=1.0">  
<title>Zainab 💖 Subhan</title>  
  
<style>  
body {  
    margin: 0;  
    height: 100vh;  
    display: flex;  
    justify-content: center;  
    align-items: center;  
    background: linear-gradient(135deg, #ff4e8b, #a64bf4);  
    font-family: 'Segoe UI', sans-serif;  
    color: white;  
    text-align: center;  
    overflow: hidden;  
    transition: 0.2s;  
}  
  
.shake {  
    animation: shake 0.3s;  
}  
  
@keyframes shake {  
    0% { transform: translate(5px, 5px); }  
    25% { transform: translate(-5px, 0px); }  
    50% { transform: translate(5px, -5px); }  
    75% { transform: translate(-5px, 5px); }  
    100% { transform: translate(0, 0); }  
}  
  
.card {  
    background: rgba(255,255,255,0.15);  
    padding: 30px;  
    border-radius: 20px;  
    width: 90%;  
    max-width: 360px;  
    box-shadow: 0 15px 40px rgba(0,0,0,0.3);  
}  
  
.buttons {  
    margin-top: 30px;  
    position: relative;  
    height: 200px;  
}  
  
button {  
    border: none;  
    padding: 14px 26px;  
    border-radius: 30px;  
    font-size: 16px;  
    cursor: pointer;  
    transition: 0.3s ease;  
    position: absolute;  
}  
  
#yesBtn {  
    background: white;  
    color: #ff4e8b;  
    left: 50%;  
    transform: translateX(-50%);  
}  
  
#noBtn {  
    background: #ff2e2e;  
    color: white;  
    top: 80px;  
    left: 50%;  
    transform: translateX(-50%);  
}  
  
#timer {  
    margin-top: 15px;  
    font-weight: bold;  
}  
  
.confetti {  
    position: fixed;  
    width: 8px;  
    height: 8px;  
    animation: fall 3s linear forwards;  
}  
  
@keyframes fall {  
    from { transform: translateY(-10vh) rotate(0deg); }  
    to { transform: translateY(110vh) rotate(720deg); }  
}  
</style>  
</head>  
  
<body>  
  
<div class="card">  
    <h2>Subhan 😏</h2>  
    <p>Will you be Zainab's Valentine? 💖</p>  
    <div id="timer">You have 10 seconds to choose 👀</div>  
  
    <div class="buttons">  
        <button id="yesBtn">❤️ Yes</button>  
        <button id="noBtn">❌ No</button>  
    </div>  
</div>  
  
<audio id="heartBreak" src="https://assets.mixkit.co/sfx/preview/mixkit-cartoon-crying-518.mp3"></audio>  
<audio id="romanticMusic" src="https://assets.mixkit.co/music/preview/mixkit-romantic-01-112.mp3" loop></audio>  
  
<script>  
const yesBtn = document.getElementById("yesBtn");  
const noBtn = document.getElementById("noBtn");  
const heartBreak = document.getElementById("heartBreak");  
const romanticMusic = document.getElementById("romanticMusic");  
const timerDisplay = document.getElementById("timer");  
  
let scale = 1;  
let noSize = 1;  
let clickCount = 0;  
let timeLeft = 10;  
  
romanticMusic.volume = 0.5;  
  
let countdown = setInterval(() => {  
    timeLeft--;  
    timerDisplay.innerText = "You have " + timeLeft + " seconds to choose 👀";  
  
    if (timeLeft <= 0) {  
        clearInterval(countdown);  
        timerDisplay.innerText = "Time's up... Guess it's YES 😌";  
        yesBtn.click();  
    }  
}, 1000);  
  
noBtn.addEventListener("mouseover", () => {  
    const x = Math.random() * 300 - 150;  
    const y = Math.random() * 150 - 75;  
    noBtn.style.transform = `translate(${x}px, ${y}px) scale(${noSize})`;  
});  
  
noBtn.addEventListener("click", () => {  
    heartBreak.play();  
    document.body.classList.add("shake");  
    setTimeout(() => document.body.classList.remove("shake"), 300);  
  
    clickCount++;  
    noSize -= 0.2;  
    noBtn.style.transform = `translateX(-50%) scale(${noSize})`;  
  
    alert("Are you sure??? 😳");  
  
    if (clickCount >= 3) {  
        noBtn.style.display = "none";  
    }  
});  
  
yesBtn.addEventListener("click", () => {  
    romanticMusic.play();  
    clearInterval(countdown);  
    scale += 0.7;  
    yesBtn.style.transform = `translateX(-50%) scale(${scale})`;  
    createConfetti();  
  
    setTimeout(() => {  
        document.body.innerHTML = `  
        <div style="display:flex;justify-content:center;align-items:center;height:100vh;background:linear-gradient(135deg,#ff4e8b,#a64bf4);color:white;text-align:center;">  
            <div>  
                <h1>WISE DECISION 😌💍</h1>  
                <h2>Subhan 💖 Zainab Forever</h2>  
                <p>You had absolutely no other option 😏</p>  
            </div>  
        </div>`;  
    }, 1500);  
});  
  
function createConfetti() {  
    for(let i = 0; i < 80; i++) {  
        const confetti = document.createElement("div");  
        confetti.classList.add("confetti");  
        confetti.style.left = Math.random() * 100 + "vw";  
        confetti.style.background = `hsl(${Math.random() * 360}, 100%, 50%)`;  
        document.body.appendChild(confetti);  
        setTimeout(() => confetti.remove(), 3000);  
    }  
}  
</script>  
  
</body>  
</html>  
