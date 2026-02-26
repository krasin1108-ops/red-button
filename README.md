[clicker.html](https://github.com/user-attachments/files/25584565/clicker.html)
<!DOCTYPE html>
<html>
<head>
<meta charset="UTF-8">
<title>Red Button Clicker</title>

<style>
body{
    background:black;
    margin:0;
    height:100vh;
    display:flex;
    justify-content:center;
    align-items:center;
    flex-direction:column;
    font-family:Arial;
    color:white;
    overflow:hidden;
}

/* СЧЁТ */
#score{
    font-size:50px;
    margin-bottom:20px;
}

/* ГЛАВНАЯ КНОПКА */
#mainButton{
    background:red;
    width:200px;
    height:200px;
    border-radius:50%;
    border:none;
    cursor:pointer;
    box-shadow:0 10px 0 darkred;
    transition:0.2s;
    position:relative;
}

#mainButton:active{
    transform:translateY(10px);
    box-shadow:0 0 0 darkred;
}

/* БОСС */
.boss{
    background:#8b0000 !important;
    animation:shake 0.2s infinite;
}

@keyframes shake{
    0%{transform:translateX(-3px);}
    50%{transform:translateX(3px);}
    100%{transform:translateX(-3px);}
}

#eyes{
    position:absolute;
    width:100%;
    top:60px;
    display:none;
    justify-content:space-around;
}

.eye{
    width:30px;
    height:20px;
    background:black;
    border-radius:50%;
}

/* КНОПКИ МЕНЮ */
#shopBtn, #settingsBtn{
    position:absolute;
    top:20px;
    width:70px;
    height:70px;
    border:none;
    border-radius:15px;
    cursor:pointer;
    font-size:30px;
}

#shopBtn{ left:20px; }
#settingsBtn{ right:20px; }

/* ОКНА */
.window{
    position:absolute;
    top:110px;
    width:300px;
    background:#111;
    padding:20px;
    border-radius:15px;
    display:none;
}

#shopWindow{ left:20px; }
#settingsWindow{ right:20px; }

button{
    margin:8px 0;
    padding:10px;
    cursor:pointer;
}

/* ПРОГРЕСС */
#bossProgress{
    margin-top:15px;
}
</style>
</head>

<body>

<button id="shopBtn" onclick="toggleShop()">🛒</button>
<button id="settingsBtn" onclick="toggleSettings()">⚙</button>

<div id="score">0</div>

<button id="mainButton" onclick="clicker()">
    <div id="eyes">
        <div class="eye"></div>
        <div class="eye"></div>
    </div>
</button>

<div id="bossProgress"></div>

<!-- МАГАЗИН -->
<div id="shopWindow" class="window">
<h2>МАГАЗИН</h2>
<div id="stats"></div>
<button onclick="upgradeClick()">+1 Сила клика</button>
<button onclick="buyMulti()"> x2 Множитель</button>
</div>

<!-- НАСТРОЙКИ -->
<div id="settingsWindow" class="window">
<h2>НАСТРОЙКИ</h2>
<button onclick="toggleSound()">Звук: <span id="soundStatus">ВКЛ</span></button>
<button onclick="toggleTheme()">Сменить тему</button>
<button onclick="resetGame()">СБРОСИТЬ ПРОГРЕСС</button>
</div>

<audio id="clickSound" src="click.mp3"></audio>

<script>
let score=0;
let clickPower=1;
let multi=1;

let upgradePrice=50;
let multiPrice=200;

let normalClicks=0;
let bossMode=false;
let bossHits=0;

let soundOn=true;
let dark=true;

/* ЗАГРУЗКА */
function loadGame(){
    let save=JSON.parse(localStorage.getItem("save"));
    if(save){
        score=save.score;
        clickPower=save.clickPower;
        multi=save.multi;
        upgradePrice=save.upgradePrice;
        multiPrice=save.multiPrice;
    }
}

/* СОХРАНЕНИЕ */
function saveGame(){
    localStorage.setItem("save",JSON.stringify({
        score,clickPower,multi,upgradePrice,multiPrice
    }));
}

/* ОБНОВЛЕНИЕ */
function updateAll(){
    document.getElementById("score").innerText=score;

    document.getElementById("stats").innerHTML=
        "Сила: "+clickPower+"<br>"+
        "Множитель: x"+multi+"<br>"+
        "Общая сила: "+(clickPower*multi)+"<br><br>"+
        "Апгрейд силы: "+upgradePrice+"<br>"+
        "Апгрейд множителя: "+multiPrice;
}

/* КЛИК */
function clicker(){
    let sound=document.getElementById("clickSound");
    sound.currentTime=0;
    if(soundOn) sound.play();

    if(!bossMode){
        score+=clickPower*multi;
        normalClicks++;

        if(normalClicks>=100){
    startBoss();
    normalClicks = 0; // чтобы снова считать до 100
}

    }else{
        bossHits++;
        updateBoss();

        if(bossHits>=30){
            killBoss();
        }
    }

    updateAll();
    saveGame();
}

/* БОСС */
function startBoss(){
    bossMode=true;
    bossHits=0;

    document.getElementById("mainButton").classList.add("boss");
    document.getElementById("eyes").style.display="flex";
    updateBoss();
}

function updateBoss(){
    document.getElementById("bossProgress").innerText=
        "БОСС: "+bossHits+" / 30";
}

function killBoss(){
    bossMode=false;
    normalClicks=0;
    score+=100;

    document.getElementById("mainButton").classList.remove("boss");
    document.getElementById("eyes").style.display="none";
    document.getElementById("bossProgress").innerText="";
}

/* МАГАЗИН */
function upgradeClick(){
    if(score>=upgradePrice){
        score-=upgradePrice;
        clickPower++;
        upgradePrice=Math.floor(upgradePrice*1.5);
    }
    updateAll();
}

function buyMulti(){
    if(score>=multiPrice){
        score-=multiPrice;
        multi++;
        multiPrice=Math.floor(multiPrice*2);
    }
    updateAll();
}

function toggleShop(){
    let w=document.getElementById("shopWindow");
    w.style.display=w.style.display==="block"?"none":"block";
}

/* НАСТРОЙКИ */
function toggleSettings(){
    let w=document.getElementById("settingsWindow");
    w.style.display=w.style.display==="block"?"none":"block";
}

function toggleSound(){
    soundOn=!soundOn;
    document.getElementById("soundStatus").innerText=soundOn?"ВКЛ":"ВЫКЛ";
}

function toggleTheme(){
    dark=!dark;
    document.body.style.background=dark?"black":"#333";
}

function resetGame(){
    localStorage.removeItem("save");
    location.reload();
}

/* СТАРТ */
loadGame();
updateAll();
</script>

</body>
</html>
