<!DOCTYPE html>
<html lang="tr">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no">
    <title>Piksel Dinozor Ultimate v4.0</title>
    <style>
        body {
            margin: 0;
            background: #060608;
            display: flex;
            justify-content: center;
            align-items: center;
            height: 100vh;
            overflow: hidden;
            touch-action: none;
            font-family: 'Courier New', Courier, monospace;
            user-select: none;
        }
        #game-container {
            position: relative;
            width: 100%;
            max-width: 700px;
            height: 300px;
            box-shadow: 0 0 60px rgba(0, 0, 0, 0.95);
            border: 4px solid #fff;
            overflow: hidden;
            background: #111;
        }
        canvas {
            display: block;
            width: 100%;
            height: 100%;
        }
        .hud {
            position: absolute;
            background: rgba(0, 0, 0, 0.85);
            padding: 6px 12px;
            border: 2px solid #fff;
            color: #fff;
            font-size: 13px;
            font-weight: bold;
            z-index: 10;
            text-transform: uppercase;
        }
        #map-board { top: 15px; left: 20px; border-color: #3498db; }
        #score-container { 
            top: 15px; right: 110px; border-color: #2ecc71;
            display: flex; gap: 15px; color: #5ff55f;
        }
        #hi-score { color: #f1c40f; }
        #coin-hud { color: #ffd700; font-weight: bold; }
        
        #exit-btn {
            position: absolute;
            top: 15px;
            right: 20px;
            background: #e74c3c;
            border: 2px solid #fff;
            color: #fff;
            padding: 6px 12px;
            font-size: 12px;
            font-weight: bold;
            cursor: pointer;
            z-index: 15;
            font-family: monospace;
            border-radius: 4px;
            box-shadow: 0 3px 0 #c0392b;
        }
        #exit-btn:active {
            transform: translateY(3px);
            box-shadow: none;
        }

        #menu-container {
            position: absolute;
            top: 0; left: 0; width: 100%; height: 100%;
            background: rgba(8, 8, 14, 0.98);
            display: flex;
            flex-direction: column;
            justify-content: center;
            align-items: center;
            z-index: 20;
            color: #fff;
            padding: 10px;
            box-sizing: border-box;
        }
        #menu-container h2 {
            margin: 0 0 5px 0;
            letter-spacing: 2px;
            font-size: 18px;
            text-shadow: 0 0 12px #2ecc71;
        }
        
        #secret-code-container {
            margin-bottom: 8px;
            display: flex;
            gap: 5px;
            align-items: center;
            height: 25px;
        }
        #cheat-input {
            background: #222;
            border: 1px solid #444;
            color: #fff;
            padding: 4px 8px;
            font-family: monospace;
            font-size: 11px;
            border-radius: 4px;
            width: 100px;
            text-align: center;
        }
        #cheat-btn {
            background: #34495e;
            border: none;
            color: white;
            padding: 4px 10px;
            font-size: 10px;
            cursor: pointer;
            border-radius: 4px;
            font-family: monospace;
        }
        #disable-cheat-btn {
            background: #555;
            border: 1px solid #777;
            color: #eee;
            width: 24px;
            height: 24px;
            font-size: 11px;
            font-weight: bold;
            cursor: pointer;
            border-radius: 4px;
            font-family: monospace;
            display: none;
            text-align: center;
            line-height: 20px;
        }

        #total-coins-display {
            font-size: 12px;
            color: #ffd700;
            margin-bottom: 10px;
            font-weight: bold;
            border: 1px dashed #ffd700;
            padding: 3px 8px;
        }
        .char-options {
            display: flex;
            gap: 8px;
            margin-bottom: 12px;
            flex-wrap: wrap;
            justify-content: center;
            max-width: 660px;
        }
        .char-box {
            border: 2px solid #444;
            background: #131316;
            padding: 6px;
            width: 90px;
            text-align: center;
            cursor: pointer;
            border-radius: 6px;
            position: relative;
        }
        .char-box p {
            margin: 4px 0 0 0;
            font-size: 8px;
            font-weight: bold;
        }
        .char-box .price-tag {
            font-size: 8px;
            color: #ffd700;
            margin-top: 2px;
        }
        .char-box.active {
            border-color: #2ecc71;
            box-shadow: 0 0 10px rgba(46, 204, 113, 0.5);
        }
        .char-box.locked {
            opacity: 0.4;
            border-color: #e74c3c;
        }
        .char-preview-box {
            width: 35px;
            height: 35px;
            margin: 0 auto;
        }
        
        .menu-buttons {
            display: flex;
            gap: 15px;
        }
        .btn {
            color: white;
            border: none;
            padding: 8px 22px;
            font-size: 12px;
            font-family: monospace;
            font-weight: bold;
            cursor: pointer;
            border-radius: 4px;
        }
        #start-btn { background: #2ecc71; box-shadow: 0 4px 0 #27ae60; }
        #buy-btn { background: #f1c40f; color: #111; box-shadow: 0 4px 0 #d35400; }
        .btn:disabled { background: #555 !important; box-shadow: none !important; color: #aaa; cursor: not-allowed; }

        .screen { display: flex; flex-direction: column; align-items: center; }
        #wallet-display {
            font-size: 12px; color: #ffd700; margin-bottom: 10px; font-weight: bold;
            border: 1px dashed #ffd700; padding: 3px 8px; display: flex; gap: 12px;
        }
        #wallet-display .diamond-part { color: #00e6ff; }
        #equipped-preview {
            font-size: 11px; color: #7bed9f; margin-bottom: 10px; text-align: center;
        }
        .shop-buttons { display: flex; gap: 10px; margin-top: 10px; }
        .shop-btn { background: #34495e; box-shadow: 0 4px 0 #2c3e50; font-size: 11px; padding: 8px 16px; }
        .coin-packages { display: flex; gap: 10px; margin-bottom: 14px; flex-wrap: wrap; justify-content: center; }
        .coin-pack {
            border: 2px solid #444; background: #131316; padding: 10px; width: 100px;
            text-align: center; cursor: pointer; border-radius: 6px;
        }
        .coin-pack:hover { border-color: #00e6ff; }
        .coin-pack p { margin: 0 0 4px 0; font-size: 11px; font-weight: bold; color: #ffd700; }
        .coin-pack .price-tag { font-size: 10px; color: #00e6ff; }
        #diamond-display { font-size: 12px; color: #00e6ff; margin-bottom: 10px; font-weight: bold; border: 1px dashed #00e6ff; padding: 3px 8px; }
    </style>
</head>
<body>

    <div id="game-container">
        <button id="exit-btn" style="display: none;" onclick="exitToMenu()">KAPAT</button>

        <div id="menu-container">
            <!-- ANA EKRAN -->
            <div id="main-screen" class="screen">
                <h2>PİKSEL DİNOZOR ULTİMATE</h2>

                <div id="secret-code-container">
                    <input type="text" id="cheat-input" placeholder="PROMO KOD">
                    <button id="cheat-btn" onclick="checkCheat()">UYGULA</button>
                    <button id="disable-cheat-btn" title="Hileyi Kapat" onclick="disableCheat()">X</button>
                </div>

                <div id="wallet-display">
                    <span id="wallet-coins">0 COIN</span>
                    <span class="diamond-part" id="wallet-diamonds">💎 0</span>
                </div>

                <div id="equipped-preview">Seçili: KLASİK DİNO (x1.0 coin)</div>

                <div class="menu-buttons">
                    <button id="start-btn" class="btn" onclick="startGameWithChar()">OYUNU BAŞLAT</button>
                </div>

                <div class="shop-buttons">
                    <button class="btn shop-btn" onclick="openShop('costume')">👕 KOSTÜM MAĞAZASI</button>
                    <button class="btn shop-btn" onclick="openShop('coin')">💰 COIN MAĞAZASI</button>
                </div>
            </div>

            <!-- KOSTÜM MAĞAZASI -->
            <div id="costume-shop-screen" class="screen" style="display:none;">
                <h2>KOSTÜM MAĞAZASI</h2>
                <div id="total-coins-display">CÜZDAN: 0 COIN</div>

                <div class="char-options">
                    <div class="char-box active" id="box-0" onclick="selectChar(0)">
                        <div class="char-preview-box" id="prev-0"></div>
                        <p>KLASİK DİNO</p>
                        <div class="price-tag">AÇIK</div>
                    </div>
                    <div class="char-box locked" id="box-1" onclick="selectChar(1)">
                        <div class="char-preview-box" id="prev-1"></div>
                        <p>PARTİ DİNOSU</p>
                        <div class="price-tag">15 COIN</div>
                    </div>
                    <div class="char-box locked" id="box-2" onclick="selectChar(2)">
                        <div class="char-preview-box" id="prev-2"></div>
                        <p>SİBER VİZÖR</p>
                        <div class="price-tag">30 COIN</div>
                    </div>
                    <div class="char-box locked" id="box-3" onclick="selectChar(3)">
                        <div class="char-preview-box" id="prev-3"></div>
                        <p>KRAL TACIDAR 👑</p>
                        <div class="price-tag">50 COIN</div>
                    </div>
                    <div class="char-box locked" id="box-4" onclick="selectChar(4)">
                        <div class="char-preview-box" id="prev-4"></div>
                        <p>DJ DİNOZOR 🎧</p>
                        <div class="price-tag">75 COIN</div>
                    </div>
                    <div class="char-box locked" id="box-5" onclick="selectChar(5)">
                        <div class="char-preview-box" id="prev-5"></div>
                        <p>SAMURAY 🗡️</p>
                        <div class="price-tag">100 COIN</div>
                    </div>
                    <div class="char-box locked" id="box-6" onclick="selectChar(6)">
                        <div class="char-preview-box" id="prev-6"></div>
                        <p>GÖLGE NİNJA 🥷</p>
                        <div class="price-tag">125 COIN</div>
                    </div>
                    <div class="char-box locked" id="box-7" onclick="selectChar(7)">
                        <div class="char-preview-box" id="prev-7"></div>
                        <p>UZAYLI DİNO 👽</p>
                        <div class="price-tag">150 COIN</div>
                    </div>
                    <div class="char-box locked" id="box-8" onclick="selectChar(8)">
                        <div class="char-preview-box" id="prev-8"></div>
                        <p>EFSANE ALTIN DİNO 🏆</p>
                        <div class="price-tag">200 COIN</div>
                    </div>
                </div>

                <div class="menu-buttons">
                    <button id="buy-btn" class="btn" style="display:none;" onclick="buyCostume()">KOSTÜMÜ SATIN AL</button>
                    <button class="btn shop-btn" onclick="closeShop()">GERİ</button>
                </div>
            </div>

            <!-- COIN MAĞAZASI (Elmas ile Coin al) -->
            <div id="coin-shop-screen" class="screen" style="display:none;">
                <h2>ELMAS İLE COIN AL</h2>
                <div id="diamond-display">💎 ELMAS: 0</div>

                <div class="coin-packages">
                    <div class="coin-pack" onclick="buyCoins(0)">
                        <p>50 COIN</p>
                        <div class="price-tag">💎 5</div>
                    </div>
                    <div class="coin-pack" onclick="buyCoins(1)">
                        <p>150 COIN</p>
                        <div class="price-tag">💎 12</div>
                    </div>
                    <div class="coin-pack" onclick="buyCoins(2)">
                        <p>400 COIN</p>
                        <div class="price-tag">💎 25</div>
                    </div>
                </div>

                <div class="menu-buttons">
                    <button class="btn shop-btn" onclick="closeShop()">GERİ</button>
                </div>
            </div>
        </div>

        <div id="map-board" class="hud" style="display:none;">Bölge: Şehir</div>
        <div id="score-container" class="hud" style="display:none;">
            <span id="coin-hud">COINS: 0</span>
            <span id="diamond-hud">💎 0</span>
            <span id="hi-score">HI 00000</span>
            <span id="score">SCORE 00000</span>
        </div>
        <canvas id="g" width="700" height="300"></canvas>
    </div>

<script>
    const canvas = document.getElementById("g");
    const ctx = canvas.getContext("2d");
    const scoreDisplay = document.getElementById("score");
    const hiDisplay = document.getElementById("hi-score");
    const coinHud = document.getElementById("coin-hud");
    const diamondHud = document.getElementById("diamond-hud");
    const mapBoard = document.getElementById("map-board");
    const scoreContainer = document.getElementById("score-container");
    const menu = document.getElementById("menu-container");
    const totalCoinsDisplay = document.getElementById("total-coins-display");
    const startBtn = document.getElementById("start-btn");
    const buyBtn = document.getElementById("buy-btn");
    const exitBtn = document.getElementById("exit-btn");
    const mainScreen = document.getElementById("main-screen");
    const costumeShopScreen = document.getElementById("costume-shop-screen");
    const coinShopScreen = document.getElementById("coin-shop-screen");
    const walletCoins = document.getElementById("wallet-coins");
    const walletDiamonds = document.getElementById("wallet-diamonds");
    const equippedPreview = document.getElementById("equipped-preview");
    const diamondDisplay = document.getElementById("diamond-display");

    let godMode = false;
    
    function checkCheat() {
        const input = document.getElementById("cheat-input").value.trim();
        if (input === "ars1") {
            godMode = true;
            document.getElementById("cheat-input").style.display = "none";
            document.getElementById("cheat-btn").style.display = "none";
            document.getElementById("disable-cheat-btn").style.display = "block";
        }
        document.getElementById("cheat-input").value = "";
    }

    function disableCheat() {
        godMode = false;
        document.getElementById("disable-cheat-btn").style.display = "none";
        document.getElementById("cheat-input").style.display = "block";
        document.getElementById("cheat-btn").style.display = "block";
    }

    let highScore = localStorage.getItem("dino_v4_hi") || 0;
    let totalCoins = parseFloat(localStorage.getItem("dino_v4_coins")) || 0;
    let totalDiamonds = parseInt(localStorage.getItem("dino_v4_diamonds")) || 0;
    let ownedCostumes = JSON.parse(localStorage.getItem("dino_v4_owned")) || [true, false, false, false, false, false, false, false, false];
    // Eski kayıtlarda (6 kostümlük) eksik kalan yeni kostüm slotlarını tamamla
    while (ownedCostumes.length < 9) ownedCostumes.push(false);

    hiDisplay.innerText = "HI " + String(highScore).padStart(5, '0');
    
    const costumePrices = [0, 15, 30, 50, 75, 100, 125, 150, 200];
    // Her kostümün coin kazanma çarpanı (para çarpanı) - ne kadar pahalıysa o kadar çok coin kazandırır
    const costumeMultipliers = [1, 1.1, 1.2, 1.3, 1.4, 1.5, 1.6, 1.8, 2.0];
    const costumeNames = ["KLASİK DİNO", "PARTİ DİNOSU", "SİBER VİZÖR", "KRAL TACIDAR", "DJ DİNOZOR", "SAMURAY", "GÖLGE NİNJA", "UZAYLI DİNO", "EFSANE ALTIN DİNO"];
    // Elmasla satın alınabilecek coin paketleri
    const coinPackages = [ { coins: 50, diamonds: 5 }, { coins: 150, diamonds: 12 }, { coins: 400, diamonds: 25 } ];
    let selectedIndex = 0;

    // --- HARİTA TEMALARI (dış resimler yerine güvenilir, canvas ile çizilen arka planlar) ---
    const mapThemes = {
        "ŞEHİR": { sky1: "#1e272e", sky2: "#485460", ground: "#222" },
        "SAHRA ÇÖLÜ": { sky1: "#f6b93b", sky2: "#ffd68a", ground: "#d35400" },
        "GİZEMLİ ORMAN": { sky1: "#0a3d2e", sky2: "#16a085", ground: "#27ae60" },
        "BUZUL DÜNYASI": { sky1: "#74b9ff", sky2: "#dff9fb", ground: "#2c3e50" },
        "CEHENNEM": { sky1: "#3d0c02", sky2: "#7f1d1d", ground: "#111" },
        "AY YÜZEYİ": { sky1: "#000010", sky2: "#1b1b3a", ground: "#2f3542" },
        "OKYANUS DERİNLİĞİ": { sky1: "#023e8a", sky2: "#0096c7", ground: "#0466c8" },
        "FUTBOL SAHASI": { sky1: "#74b9ff", sky2: "#a1e3ff", ground: "#2ecc71" }
    };

    function updateMenuUI() {
        totalCoinsDisplay.innerText = "CÜZDAN: " + Math.floor(totalCoins) + " COIN";
        walletCoins.innerText = Math.floor(totalCoins) + " COIN";
        walletDiamonds.innerText = "💎 " + totalDiamonds;
        diamondDisplay.innerText = "💎 ELMAS: " + totalDiamonds;
        equippedPreview.innerText = "Seçili: " + costumeNames[selectedIndex] + " (x" + costumeMultipliers[selectedIndex].toFixed(1) + " coin)";

        for (let i = 0; i < 9; i++) {
            let box = document.getElementById("box-" + i);
            let priceTag = box.querySelector(".price-tag");
            
            if (ownedCostumes[i]) {
                box.classList.remove("locked");
                if (priceTag) priceTag.innerText = "SAHİPSİN";
            } else {
                box.classList.add("locked");
                if (priceTag) priceTag.innerText = costumePrices[i] + " COIN";
            }

            if (i === viewingIndex) box.classList.add("active");
            else box.classList.remove("active");
        }

        if (ownedCostumes[viewingIndex]) {
            buyBtn.style.display = "none";
        } else {
            buyBtn.style.display = "block";
            if (totalCoins >= costumePrices[viewingIndex]) {
                buyBtn.disabled = false;
                buyBtn.innerText = "SATIN AL (" + costumePrices[viewingIndex] + " COIN)";
            } else {
                buyBtn.disabled = true;
                buyBtn.innerText = "YETERSİZ COIN!";
            }
        }
    }

    function openShop(type) {
        mainScreen.style.display = "none";
        costumeShopScreen.style.display = "none";
        coinShopScreen.style.display = "none";
        if (type === "costume") costumeShopScreen.style.display = "flex";
        else if (type === "coin") coinShopScreen.style.display = "flex";
        updateMenuUI();
    }

    function closeShop() {
        costumeShopScreen.style.display = "none";
        coinShopScreen.style.display = "none";
        mainScreen.style.display = "flex";
        updateMenuUI();
    }

    function buyCoins(packIndex) {
        let pack = coinPackages[packIndex];
        if (totalDiamonds >= pack.diamonds) {
            totalDiamonds -= pack.diamonds;
            totalCoins += pack.coins;
            localStorage.setItem("dino_v4_diamonds", totalDiamonds);
            localStorage.setItem("dino_v4_coins", totalCoins);
            updateMenuUI();
        }
    }

    let viewingIndex = 0; // Mağazada şu an incelenen/satın alınmak istenen kostüm

    function selectChar(index) {
        viewingIndex = index;
        if (ownedCostumes[index]) {
            selectedIndex = index; // Sadece sahip olunan kostüm ekipmen olarak seçilir
        }
        updateMenuUI();
    }

    function buyCostume() {
        let price = costumePrices[viewingIndex];
        if (totalCoins >= price && !ownedCostumes[viewingIndex]) {
            totalCoins -= price;
            ownedCostumes[viewingIndex] = true;
            selectedIndex = viewingIndex; // Satın alınca otomatik ekip et
            localStorage.setItem("dino_v4_coins", totalCoins);
            localStorage.setItem("dino_v4_owned", JSON.stringify(ownedCostumes));
            updateMenuUI();
        }
    }

    function startGameWithChar() {
        menu.style.display = "none";
        mapBoard.style.display = "block";
        scoreContainer.style.display = "flex";
        exitBtn.style.display = "block";
        gameActive = true;
        resetGame();
    }

    function exitToMenu() {
        stopMusic();
        gameActive = false;
        over = false;
        exitBtn.style.display = "none";
        mapBoard.style.display = "none";
        scoreContainer.style.display = "none";
        menu.style.display = "flex";
        costumeShopScreen.style.display = "none";
        coinShopScreen.style.display = "none";
        mainScreen.style.display = "flex";
        updateMenuUI();
    }

    let audioCtx = null;
    let musicInterval = null;
    let noteIndex = 0;
    const melody = [261.63, 0, 329.63, 261.63, 392.00, 0, 392.00, 349.23];

    function startMusic() {
        if (audioCtx || over || !gameActive) return;
        audioCtx = new (window.AudioContext || window.webkitAudioContext)();
        musicInterval = setInterval(() => {
            if (over || !gameActive) return;
            let currentNote = melody[noteIndex % melody.length];
            if (currentNote > 0) {
                let osc = audioCtx.createOscillator();
                let gain = audioCtx.createGain();
                osc.type = "triangle";
                osc.frequency.setValueAtTime(currentNote, audioCtx.currentTime);
                gain.gain.setValueAtTime(0.012, audioCtx.currentTime);
                gain.gain.exponentialRampToValueAtTime(0.0001, audioCtx.currentTime + 0.2);
                osc.connect(gain); gain.connect(audioCtx.destination);
                osc.start(); osc.stop(audioCtx.currentTime + 0.2);
            }
            noteIndex++;
        }, 220);
    }

    function stopMusic() {
        if (musicInterval) { clearInterval(musicInterval); musicInterval = null; }
        if (audioCtx) { audioCtx.close(); audioCtx = null; }
    }

    let lastTime = 0, score = 0, scoreTimer = 0, gameSpeed = 340, over = false, gameActive = false;
    let obstacleTimer = 0, nextObstacleTime = 1.3, currentMapIndex = 0, bgScrollX = 0;
    let maps = ["ŞEHİR", "SAHRA ÇÖLÜ", "GİZEMLİ ORMAN", "BUZUL DÜNYASI", "CEHENNEM", "AY YÜZEYİ", "OKYANUS DERİNLİĞİ", "FUTBOL SAHASI"], obs = [], particles = [], coins = [], keys = {};
    
    let p = { x: 70, y: 205, w: 36, h: 50, originalH: 50, vy: 0, g: 42, jf: -770, isJumping: false, isDucking: false };
    let coinSpawnTimer = 0;
    let screenShake = 0;

    function triggerJump() {
        if (!gameActive) return;
        if (over) { exitToMenu(); return; }
        if (!audioCtx) startMusic();
        if (!p.isJumping && !p.isDucking) { p.vy = p.jf; p.isJumping = true; }
    }

    window.addEventListener("keydown", (e) => {
        keys[e.code] = true;
        if (e.code === "Space" || e.code === "ArrowUp") { triggerJump(); e.preventDefault(); }
    });
    window.addEventListener("keyup", (e) => { keys[e.code] = false; });
    window.addEventListener("touchstart", (e) => {
        if (!gameActive) return;
        if(e.target.id === "exit-btn") return;
        let touchY = e.touches[0].clientY;
        if (touchY < window.innerHeight / 2) { triggerJump(); } else { p.isDucking = true; }
    });
    window.addEventListener("touchend", () => { p.isDucking = false; });

    function resetGame() {
        stopMusic();
        p.y = 205; p.vy = 0; p.h = p.originalH; p.isJumping = false; p.isDucking = false;
        obs = []; particles = []; coins = []; score = 0; scoreTimer = 0; gameSpeed = 340; over = false;
        obstacleTimer = 0; coinSpawnTimer = 0; nextObstacleTime = 1.3; currentMapIndex = 0; bgScrollX = 0; screenShake = 0;
        coinHud.innerText = "COINS: " + Math.floor(totalCoins);
        diamondHud.innerText = "💎 " + totalDiamonds;
        mapBoard.innerText = "Bölge: " + maps[currentMapIndex];
        startMusic();
    }

    function createParticle(x, y, vx, vy, size, alpha, color) {
        particles.push({ x: x, y: y, vx: vx, vy: vy, size: size, alpha: alpha, color: color });
    }

    function createExplosion(x, y, color, count=15) {
        for(let i=0; i<count; i++) {
            let angle = Math.random() * Math.PI * 2;
            let speed = Math.random() * 150 + 50;
            createParticle(
                x, y, 
                Math.cos(angle) * speed, Math.sin(angle) * speed, 
                Math.random() * 4 + 2, 1.0, color
            );
        }
    }

    function drawDino(x, y, w, h, isDucking, type, animTime) {
        ctx.save();
        ctx.translate(x, y);

        let mainColor = "#2ecc71"; 
        if (type === 1) mainColor = "#9b59b6";
        if (type === 2) mainColor = "#34495e";
        if (type === 3) mainColor = "#e67e22";
        if (type === 4) mainColor = "#1abc9c";
        if (type === 5) mainColor = "#34495e";
        if (type === 6) mainColor = "#1c1c1c";
        if (type === 7) mainColor = "#7bed9f";
        if (type === 8) mainColor = "#f9ca24";

        ctx.fillStyle = mainColor;

        if (isDucking) {
            ctx.fillRect(0, 15, 36, 20); 
            ctx.fillRect(30, 5, 14, 15); 
            ctx.fillStyle = "#000"; ctx.fillRect(38, 8, 3, 3); 
            ctx.fillStyle = mainColor; ctx.fillRect(-8, 15, 10, 10);
            let step = Math.floor(animTime / 80) % 2;
            ctx.fillStyle = mainColor;
            if (step === 0) ctx.fillRect(8, 35, 6, 5); else ctx.fillRect(22, 35, 6, 5);
        } else {
            ctx.fillRect(4, 14, 26, 22); 
            ctx.fillRect(16, 0, 20, 16);  
            ctx.fillRect(0, 18, 6, 12);   
            ctx.fillStyle = (type === 2) ? "#00ffff" : "#000"; 
            ctx.fillRect(28, 4, 4, 4);
            ctx.fillStyle = mainColor; ctx.fillRect(28, 22, 6, 4);
            ctx.fillStyle = "#d35400"; ctx.fillRect(0, 14, 4, 4); ctx.fillRect(4, 10, 4, 4);

            let step = Math.floor(animTime / 75) % 2;
            ctx.fillStyle = mainColor;
            if (p.isJumping) {
                ctx.fillRect(8, 36, 5, 14); ctx.fillRect(20, 36, 5, 14);
            } else {
                ctx.fillRect(8, 36, 5, step === 0 ? 14 : 8);
                ctx.fillRect(20, 36, 5, step === 1 ? 14 : 8);
            }
        }

        if (type === 1) { 
            ctx.fillStyle = "#e74c3c";
            if (isDucking) { ctx.beginPath(); ctx.moveTo(32, 5); ctx.lineTo(38, -7); ctx.lineTo(44, 5); ctx.fill(); }
            else { ctx.beginPath(); ctx.moveTo(20, 0); ctx.lineTo(26, -14); ctx.lineTo(32, 0); ctx.fill(); ctx.fillStyle="#fff"; ctx.fillRect(24,-16,4,4);}
        }
        if (type === 2) { 
            ctx.fillStyle = "#00ffff";
            if (isDucking) ctx.fillRect(32, 4, 14, 4); else ctx.fillRect(24, 4, 14, 4);
        }
        if (type === 3) { 
            ctx.fillStyle = "#f1c40f";
            if (isDucking) {
                ctx.fillRect(28, -4, 16, 10);
            } else {
                ctx.fillRect(16, -8, 18, 9);
                ctx.clearRect(20, -8, 3, 4); ctx.clearRect(27, -8, 3, 4);
            }
        }
        if (type === 4) { 
            ctx.fillStyle = "#e74c3c"; 
            if (isDucking) {
                ctx.fillRect(28, 4, 4, 10); ctx.fillStyle="#fff"; ctx.fillRect(24, 2, 10, 3);
            } else {
                ctx.fillRect(14, 2, 5, 10); ctx.fillRect(26, 2, 5, 10); 
                ctx.fillStyle = "#111"; ctx.fillRect(17, 0, 11, 3); 
            }
        }
        if (type === 5) { 
            ctx.fillStyle = "#e74c3c";
            if (!isDucking) {
                ctx.fillRect(16, 2, 20, 3); ctx.fillRect(12, 3, 4, 4); 
                ctx.fillStyle = "#7f8c8d"; ctx.fillRect(-6, 2, 4, 22); 
                ctx.fillStyle = "#f1c40f"; ctx.fillRect(-6, 24, 4, 6); 
            } else {
                ctx.fillRect(28, 2, 16, 3);
            }
        }
        if (type === 6) { 
            ctx.fillStyle = "#111";
            if (isDucking) { ctx.fillRect(30, 2, 16, 8); ctx.fillStyle = "#e74c3c"; ctx.fillRect(34, 5, 3, 2); }
            else {
                ctx.fillRect(14, -2, 20, 8); 
                ctx.fillStyle = "#e74c3c"; ctx.fillRect(18, 1, 3, 2); 
            }
        }
        if (type === 7) { 
            ctx.fillStyle = "#00e6e6";
            if (isDucking) { ctx.beginPath(); ctx.ellipse(36, 2, 8, 5, 0, 0, Math.PI * 2); ctx.fill(); }
            else { ctx.beginPath(); ctx.ellipse(24, -4, 10, 6, 0, 0, Math.PI * 2); ctx.fill(); }
            ctx.fillStyle = "#000"; ctx.fillRect(26, -6, 3, 3); ctx.fillRect(32, -6, 3, 3);
        }
        if (type === 8) { 
            ctx.fillStyle = "#ffd700";
            if (isDucking) {
                ctx.fillRect(30, -3, 14, 6);
            } else {
                ctx.fillRect(16, -10, 18, 6);
                ctx.fillRect(16, -14, 3, 5); ctx.fillRect(23, -16, 3, 7); ctx.fillRect(30, -14, 3, 5);
            }
        }

        ctx.restore();
    }

    function drawObstacle(o, type) {
        ctx.save();
        if (type === "ŞEHİR") { 
            ctx.fillStyle = "#e67e22";
            ctx.beginPath(); ctx.moveTo(o.x + o.w/2, o.y); ctx.lineTo(o.x + o.w, o.y + o.h); ctx.lineTo(o.x, o.y + o.h); ctx.closePath(); ctx.fill();
            ctx.fillStyle = "#fff"; ctx.fillRect(o.x + o.w*0.25, o.y + o.h*0.4, o.w*0.5, o.h*0.15);
            ctx.fillStyle = "#222"; ctx.fillRect(o.x - 3, o.y + o.h - 3, o.w + 6, 4);
        } else if (type === "SAHRA ÇÖLÜ") { 
            ctx.fillStyle = "#27ae60"; ctx.fillRect(o.x + o.w * 0.3, o.y, o.w * 0.4, o.h);
            ctx.fillRect(o.x, o.y + o.h * 0.3, o.w * 0.3, o.h * 0.15); ctx.fillRect(o.x + o.w * 0.7, o.y + o.h * 0.45, o.w * 0.3, o.h * 0.15);
        } else if (type === "GİZEMLİ ORMAN") { 
            ctx.fillStyle = "#8b5a2b"; ctx.fillRect(o.x, o.y, o.w, o.h);
            ctx.fillStyle = "#2ecc71"; ctx.fillRect(o.x + 2, o.y, 4, o.h * 0.6);
        } else if (type === "BUZUL DÜNYASI") { 
            ctx.fillStyle = "#74b9ff"; ctx.beginPath(); ctx.moveTo(o.x + o.w/2, o.y); ctx.lineTo(o.x + o.w, o.y + o.h); ctx.lineTo(o.x, o.y + o.h); ctx.closePath(); ctx.fill();
            ctx.fillStyle = "#dff9fb"; ctx.beginPath(); ctx.moveTo(o.x+o.w/2,o.y); ctx.lineTo(o.x+o.w*0.65,o.y+o.h*0.35); ctx.lineTo(o.x+o.w*0.35,o.y+o.h*0.35); ctx.closePath(); ctx.fill();
        } else if (type === "CEHENNEM") { 
            ctx.fillStyle = "#c0392b";
            ctx.beginPath();
            ctx.moveTo(o.x + o.w/2, o.y);
            ctx.quadraticCurveTo(o.x, o.y + o.h*0.5, o.x + o.w*0.3, o.y + o.h);
            ctx.quadraticCurveTo(o.x + o.w/2, o.y + o.h*0.8, o.x + o.w*0.7, o.y + o.h);
            ctx.quadraticCurveTo(o.x + o.w, o.y + o.h*0.5, o.x + o.w/2, o.y);
            ctx.fill();
            ctx.fillStyle = "#f39c12";
            ctx.beginPath();
            ctx.moveTo(o.x + o.w/2, o.y + o.h*0.3);
            ctx.quadraticCurveTo(o.x + o.w*0.35, o.y + o.h*0.6, o.x + o.w/2, o.y + o.h*0.9);
            ctx.quadraticCurveTo(o.x + o.w*0.65, o.y + o.h*0.6, o.x + o.w/2, o.y + o.h*0.3);
            ctx.fill();
        } else if (type === "AY YÜZEYİ") { 
            ctx.fillStyle = "#95a5a6";
            ctx.beginPath();
            ctx.moveTo(o.x, o.y + o.h*0.6);
            ctx.lineTo(o.x + o.w*0.3, o.y);
            ctx.lineTo(o.x + o.w*0.7, o.y + o.h*0.1);
            ctx.lineTo(o.x + o.w, o.y + o.h*0.5);
            ctx.lineTo(o.x + o.w*0.8, o.y + o.h);
            ctx.lineTo(o.x + o.w*0.2, o.y + o.h);
            ctx.closePath(); ctx.fill();
            ctx.fillStyle = "#636e72";
            ctx.beginPath(); ctx.arc(o.x + o.w*0.4, o.y + o.h*0.4, 4, 0, Math.PI * 2); ctx.fill();
        } else if (type === "OKYANUS DERİNLİĞİ") { 
            ctx.fillStyle = "#0984e3";
            ctx.beginPath(); ctx.moveTo(o.x, o.y + o.h); ctx.lineTo(o.x + o.w*0.5, o.y); ctx.lineTo(o.x + o.w, o.y + o.h*0.6); ctx.lineTo(o.x + o.w*0.7, o.y + o.h); ctx.closePath(); ctx.fill();
            ctx.fillStyle = "#fff"; ctx.fillRect(o.x + o.w*0.35, o.y + o.h*0.15, 3, 3);
        } else if (type === "FUTBOL SAHASI") { 
            ctx.fillStyle = "#fff";
            ctx.beginPath(); ctx.arc(o.x + o.w/2, o.y + o.h/2, o.w/2, 0, Math.PI * 2); ctx.fill();
            ctx.strokeStyle = "#111"; ctx.lineWidth = 2;
            ctx.beginPath(); ctx.moveTo(o.x, o.y + o.h/2); ctx.lineTo(o.x + o.w, o.y + o.h/2); ctx.stroke();
            ctx.beginPath(); ctx.arc(o.x + o.w/2, o.y + o.h/2, o.w*0.28, 0, Math.PI * 2); ctx.stroke();
        }
        ctx.restore();
    }

    function drawMapBackground(map, scrollX) {
        let theme = mapThemes[map] || mapThemes["ŞEHİR"];
        let grad = ctx.createLinearGradient(0, 0, 0, 255);
        grad.addColorStop(0, theme.sky1);
        grad.addColorStop(1, theme.sky2);
        ctx.fillStyle = grad;
        ctx.fillRect(0, 0, 700, 255);

        if (map === "ŞEHİR") {
            ctx.fillStyle = "rgba(0,0,0,0.35)";
            for (let i = 0; i < 6; i++) {
                let bx = ((i * 150 + scrollX * 0.4) % 800) - 100;
                ctx.fillRect(bx, 120, 70, 140);
                ctx.fillStyle = "rgba(255,220,120,0.5)";
                ctx.fillRect(bx + 10, 140, 8, 8); ctx.fillRect(bx + 30, 160, 8, 8); ctx.fillRect(bx + 50, 130, 8, 8);
                ctx.fillStyle = "rgba(0,0,0,0.35)";
            }
        } else if (map === "SAHRA ÇÖLÜ") {
            ctx.fillStyle = "rgba(255,220,150,0.9)";
            ctx.beginPath(); ctx.arc(580, 60, 35, 0, Math.PI * 2); ctx.fill();
            ctx.fillStyle = "rgba(211,84,0,0.4)";
            for (let i = 0; i < 4; i++) {
                let bx = ((i * 220 + scrollX * 0.3) % 900) - 150;
                ctx.beginPath(); ctx.ellipse(bx, 230, 100, 45, 0, 0, Math.PI * 2); ctx.fill();
            }
        } else if (map === "GİZEMLİ ORMAN") {
            ctx.fillStyle = "rgba(0,40,15,0.6)";
            for (let i = 0; i < 7; i++) {
                let bx = ((i * 120 + scrollX * 0.45) % 800) - 100;
                ctx.fillRect(bx, 90, 14, 165);
                ctx.beginPath(); ctx.arc(bx + 7, 85, 38, 0, Math.PI * 2); ctx.fill();
            }
        } else if (map === "BUZUL DÜNYASI") {
            ctx.fillStyle = "rgba(255,255,255,0.6)";
            for (let i = 0; i < 5; i++) {
                let bx = ((i * 170 + scrollX * 0.35) % 850) - 120;
                ctx.beginPath(); ctx.moveTo(bx, 255); ctx.lineTo(bx + 60, 110); ctx.lineTo(bx + 120, 255); ctx.fill();
            }
        } else if (map === "CEHENNEM") {
            ctx.fillStyle = "rgba(255,90,0,0.35)";
            for (let i = 0; i < 4; i++) {
                let bx = ((i * 200 + scrollX * 0.5) % 900) - 150;
                ctx.beginPath(); ctx.moveTo(bx, 255); ctx.lineTo(bx + 50, 150); ctx.lineTo(bx + 100, 255); ctx.fill();
            }
            ctx.fillStyle = "rgba(231,76,60,0.2)"; ctx.fillRect(0, 0, 700, 255);
        } else if (map === "AY YÜZEYİ") {
            ctx.fillStyle = "#fff";
            for (let i = 0; i < 25; i++) {
                let sx = (i * 43 + scrollX * 0.2) % 700;
                ctx.fillRect(sx, (i * 27) % 160, 2, 2);
            }
            ctx.fillStyle = "rgba(150,150,160,0.6)";
            for (let i = 0; i < 4; i++) {
                let bx = ((i * 220 + scrollX * 0.3) % 900) - 150;
                ctx.beginPath(); ctx.arc(bx, 245, 45, Math.PI, 0); ctx.fill();
            }
        } else if (map === "OKYANUS DERİNLİĞİ") {
            ctx.fillStyle = "rgba(255,255,255,0.2)";
            for (let i = 0; i < 10; i++) {
                let bx = (i * 85 + scrollX * 0.6) % 750;
                let by = (i * 33) % 200;
                ctx.beginPath(); ctx.arc(bx, by, 4, 0, Math.PI * 2); ctx.fill();
            }
            ctx.fillStyle = "rgba(9,132,227,0.25)"; ctx.fillRect(0, 0, 700, 255);
        } else if (map === "FUTBOL SAHASI") {
            ctx.fillStyle = "rgba(255,255,255,0.8)";
            for (let i = 0; i < 7; i++) {
                let bx = ((i * 130 + scrollX * 0.4) % 800) - 100;
                ctx.fillRect(bx, 50, 6, 100);
            }
            ctx.fillStyle = "rgba(255,255,255,0.85)";
            for (let i = 0; i < 6; i++) {
                let stripeX = (i * 120 + scrollX * 0.5) % 720;
                ctx.fillRect(stripeX, 255, 3, 45);
            }
        }
    }

    function run(timestamp) {
        if (!lastTime) lastTime = timestamp;
        let dt = (timestamp - lastTime) / 1000;
        lastTime = timestamp;
        if (dt > 0.1) dt = 0.1;

        if (gameActive && !over) {
            scoreTimer += dt;
            if (scoreTimer >= 0.1) {
                score++; scoreTimer = 0;
                scoreDisplay.innerText = "SCORE " + String(score).padStart(5, '0');
                if (score > highScore) {
                    highScore = score; localStorage.setItem("dino_v4_hi", highScore);
                    hiDisplay.innerText = "HI " + String(highScore).padStart(5, '0');
                }
            }

            let newMapIndex = Math.floor(score / 250) % maps.length;
            if (newMapIndex !== currentMapIndex) {
                currentMapIndex = newMapIndex; mapBoard.innerText = "Bölge: " + maps[currentMapIndex];
                totalDiamonds += 5;
                localStorage.setItem("dino_v4_diamonds", totalDiamonds);
                diamondHud.innerText = "💎 " + totalDiamonds;
                createExplosion(350, 40, "#00e6ff", 10);
            }

            gameSpeed = 340 + (score * 0.52);
            bgScrollX -= (gameSpeed * 0.25) * dt;
            if (bgScrollX <= -700) bgScrollX = 0;

            if (keys["ArrowDown"]) { if (!p.isJumping) { p.isDucking = true; p.h = 30; p.y = 225; } } 
            else if (!p.isJumping) { p.isDucking = false; p.h = p.originalH; p.y = 205; }

            if (p.isJumping) {
                p.vy += p.g * 50 * dt; p.y += p.vy * dt;
                if (p.y >= 205) { p.y = 205; p.vy = 0; p.isJumping = false; }
            } else if (!p.isDucking && Math.random() < 0.25) { 
                let dColor = (maps[currentMapIndex] === "BUZUL DÜNYASI") ? "#fff" : (maps[currentMapIndex] === "SAHRA ÇÖLÜ" ? "#f1c40f" : "#555");
                createParticle(p.x + 4, 253, -(gameSpeed * 0.3 + Math.random() * 40), -(Math.random() * 20), Math.random()*2+1, 0.8, dColor); 
            }

            if (screenShake > 0) screenShake -= dt * 30;

            for (let i = particles.length - 1; i >= 0; i--) {
                particles[i].x += particles[i].vx * dt; particles[i].y += particles[i].vy * dt; particles[i].alpha -= 1.8 * dt;
                if (particles[i].alpha <= 0) particles.splice(i, 1);
            }

            coinSpawnTimer += dt;
            if (coinSpawnTimer >= 0.8) { 
                let randY = Math.random() > 0.5 ? 130 : 205; 
                coins.push({ x: 740, y: randY, w: 16, h: 16, collected: false });
                if (Math.random() < 0.4) {
                    coins.push({ x: 780, y: randY === 130 ? 205 : 130, w: 16, h: 16, collected: false });
                }
                coinSpawnTimer = 0;
            }

            for (let i = coins.length - 1; i >= 0; i--) {
                coins[i].x -= gameSpeed * dt;
                if (!coins[i].collected && p.x < coins[i].x + coins[i].w && p.x + p.w > coins[i].x && p.y < coins[i].y + coins[i].h && p.y + p.h > coins[i].y) {
                    coins[i].collected = true; totalCoins += 1 * costumeMultipliers[selectedIndex];
                    localStorage.setItem("dino_v4_coins", totalCoins);
                    coinHud.innerText = "COINS: " + Math.floor(totalCoins);
                    createExplosion(coins[i].x + 8, coins[i].y + 8, "#ffd700", 8);
                }
                if (coins[i].x < -40 || coins[i].collected) coins.splice(i, 1);
            }

            obstacleTimer += dt;
            if (obstacleTimer >= nextObstacleTime) {
                let isLarge = Math.random() > 0.4;
                obs.push({ x: 900, y: isLarge ? 210 : 225, w: isLarge ? 26 : 22, h: isLarge ? 45 : 30 }); 
                obstacleTimer = 0;
                nextObstacleTime = Math.max(0.7, 1.3 - (gameSpeed * 0.0014)) + Math.random() * 0.5;
            }

            for (let i = obs.length - 1; i >= 0; i--) {
                obs[i].x -= gameSpeed * dt;
                if (p.x + 6 < obs[i].x + obs[i].w && p.x + p.w - 6 > obs[i].x && p.y + 4 < obs[i].y + obs[i].h && p.y + p.h > obs[i].y) { 
                    if (!godMode) { 
                        over = true; screenShake = 15;
                        createExplosion(p.x + 20, p.y + 20, "#ff4757", 25);
                        stopMusic(); 
                    }
                }
                if (obs[i].x < -40) obs.splice(i, 1);
            }
        }

        ctx.clearRect(0, 0, 700, 300);
        ctx.save();
        if (screenShake > 0) {
            ctx.translate((Math.random() - 0.5) * screenShake, (Math.random() - 0.5) * screenShake);
        }

        // --- TEMA TABANLI, HER ZAMAN ÇALIŞAN ARKA PLAN ÇİZİM SİSTEMİ ---
        let currentMap = maps[currentMapIndex];
        drawMapBackground(currentMap, bgScrollX);

        let groundColor = (mapThemes[currentMap] && mapThemes[currentMap].ground) || "#222";
        ctx.fillStyle = groundColor;
        ctx.fillRect(0, 255, 700, 45);
        ctx.fillStyle = "#fff"; ctx.fillRect(0, 255, 700, 3);

        particles.forEach(pt => { 
            ctx.save(); ctx.globalAlpha = pt.alpha; ctx.fillStyle = pt.color; 
            ctx.fillRect(pt.x, pt.y, pt.size, pt.size); ctx.restore();
        });
        
        obs.forEach(o => drawObstacle(o, currentMap));

        coins.forEach(c => {
            ctx.fillStyle = "#ffd700"; ctx.beginPath();
            let radius = 7 + Math.sin(timestamp * 0.015) * 2;
            ctx.arc(c.x + 8, c.y + 8, Math.abs(radius), 0, Math.PI * 2); ctx.fill();
        });

        if (gameActive) {
            drawDino(p.x, p.y, p.w, p.h, p.isDucking, selectedIndex, timestamp);
        }

        if (over) {
            ctx.fillStyle = "rgba(0,0,0,0.85)"; ctx.fillRect(0, 0, 700, 300);
            ctx.fillStyle = "#fff"; ctx.font = "bold 26px 'Courier New'"; ctx.textAlign = "center";
            ctx.fillText("DİNO ELENDİ!", 350, 120);
            ctx.font = "14px 'Courier New'"; ctx.fillStyle = "#ffd700"; 
            ctx.fillText("MENÜYE DÖNMEK İÇİN EKRANA DOKUNUN VEYA 'KAPAT'A BASIN", 350, 160);
        }
        
        ctx.restore();
        requestAnimationFrame(run);
    }

    function drawPreviews() {
        const colors = ["#2ecc71", "#9b59b6", "#34495e", "#e67e22", "#1abc9c", "#34495e", "#1c1c1c", "#7bed9f", "#f9ca24"];
        for(let i=0; i<9; i++) {
            let pCanvas = document.getElementById("prev-canvas-" + i);
            if(!pCanvas) {
                pCanvas = document.createElement("canvas");
                pCanvas.id = "prev-canvas-" + i; pCanvas.width = 35; pCanvas.height = 35;
                document.getElementById("prev-" + i).appendChild(pCanvas);
            }
            let pCtx = pCanvas.getContext("2d"); pCtx.clearRect(0,0,35,35);
            pCtx.fillStyle = colors[i]; pCtx.fillRect(4, 10, 18, 15); pCtx.fillRect(12, 2, 14, 10);
            pCtx.fillRect(8, 25, 3, 6); pCtx.fillRect(16, 25, 3, 6);
        }
    }

    updateMenuUI();
    setTimeout(drawPreviews, 200);
    requestAnimationFrame(run);
</script>
</body>
</html>
 
