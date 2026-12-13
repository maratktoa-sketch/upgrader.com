<html lang="ru">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>CS2 Upgrader</title>
    <style>
        :root {
            --bg: #121212;
            --panel: #1e1e1e;
            --gold: #ffb800;
            --orange: #ff6b00;
            --text: #ffffff;
        }
        body {
            background-color: var(--bg);
            color: var(--text);
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
            display: flex;
            flex-direction: column;
            align-items: center;
            margin: 0;
            padding: 20px;
            user-select: none;
        }
        
        .header {
            font-size: 32px;
            font-weight: 900;
            color: var(--gold);
            text-transform: uppercase;
            margin-bottom: 30px;
            text-shadow: 0 0 10px rgba(255, 184, 0, 0.5);
            display: flex;
            align-items: center;
            gap: 10px;
        }

        .main-container {
            display: flex;
            gap: 40px;
            align-items: center;
            justify-content: center;
            width: 100%;
            max-width: 1200px;
        }
        
        .panel {
            background-color: var(--panel);
            border-radius: 15px;
            padding: 20px;
            width: 260px;
            height: 320px;
            display: flex;
            flex-direction: column;
            align-items: center;
            justify-content: center;
            border: 1px solid #333;
            box-shadow: 0 4px 15px rgba(0,0,0,0.5);
            cursor: pointer;
            transition: transform 0.2s, border-color 0.2s;
            background: linear-gradient(180deg, rgba(30,30,30,1) 0%, rgba(15,15,15,1) 100%);
        }
        .panel:hover { transform: scale(1.02); border-color: var(--gold); }
        .panel h3 { color: #888; font-size: 13px; text-align: center; margin-bottom: 15px; height: 30px; }
        
        .skin-img {
            width: 180px;
            height: 120px;
            object-fit: contain;
            margin-bottom: 10px;
            filter: drop-shadow(0 5px 10px rgba(0,0,0,0.8));
            transition: transform 0.2s;
        }
        .panel:hover .skin-img { transform: translateY(-5px) scale(1.05); }
        
        .skin-name { font-weight: bold; font-size: 16px; color: var(--gold); text-align: center; height: 40px; display: flex; align-items: center;}
        .skin-price { color: #4caf50; font-weight: bold; margin-top: 5px; font-size: 15px;}
        
        /* Центральная колонка */
        .center-column {
            display: flex;
            flex-direction: column;
            align-items: center;
        }

        .circle-container {
            position: relative;
            width: 320px;
            height: 320px;
            display: flex;
            align-items: center;
            justify-content: center;
        }
        .progress-ring__circle {
            transition: stroke-dashoffset 0.35s;
            transform: rotate(-90deg);
            transform-origin: 50% 50%;
        }
        .circle-text {
            position: absolute;
            text-align: center;
            z-index: 10;
        }
        .circle-percent { font-size: 42px; font-weight: 900; color: var(--orange); text-shadow: 0 2px 5px rgba(0,0,0,0.8); }
        .circle-label { font-size: 14px; color: #aaa; margin-top: -5px; text-transform: uppercase; letter-spacing: 1px;}
        
        /* Стрелка */
        .arrow-container {
            position: absolute;
            width: 100%;
            height: 100%;
            top: 0;
            left: 0;
            pointer-events: none;
            display: flex;
            justify-content: center;
            align-items: center;
            transition: transform 1.5s cubic-bezier(0.1, 0.8, 0.2, 1);
        }
        
        .arrow-svg {
            width: 260px;
            height: 260px;
        }

        .btn-upgrade {
            background: linear-gradient(90deg, #ffb800, #ff6b00);
            color: #000;
            font-weight: 900;
            font-size: 20px;
            padding: 15px 50px;
            border: none;
            border-radius: 10px;
            cursor: pointer;
            margin-top: 30px;
            text-transform: uppercase;
            box-shadow: 0 4px 15px rgba(255, 107, 0, 0.4);
            transition: 0.2s;
            width: 100%;
            max-width: 300px;
        }
        .btn-upgrade:hover { filter: brightness(1.2); transform: translateY(-2px); }
        .btn-upgrade:active { transform: scale(0.95); }
        .btn-upgrade:disabled { opacity: 0.5; cursor: not-allowed; filter: grayscale(1); transform: none;}
        
        .balance { margin-top: 30px; font-size: 22px; color: var(--gold); font-weight: bold; }
        .balance span { color: #4caf50; }
    </style>
</head>
<body>

    <div class="header">
        <span>🗡️ UPGRADER</span>
    </div>

    <div class="main-container">
        <!-- Левая панель -->
        <div class="panel" id="left-panel">
            <h3>Выбери скин, который хочешь прокачать</h3>
            <img class="skin-img" id="left-img" src="" alt="skin">
            <div class="skin-name" id="left-name">Загрузка...</div>
            <div class="skin-price" id="left-price">0 монет</div>
        </div>

        <!-- Центр: Круг + Кнопка -->
        <div class="center-column">
            <div class="circle-container">
                <svg width="320" height="320">
                    <circle cx="160" cy="160" r="140" stroke="#222" stroke-width="25" fill="transparent" />
                    <circle class="progress-ring__circle" id="progress-ring" cx="160" cy="160" r="140" stroke="var(--orange)" stroke-width="25" fill="transparent" stroke-dasharray="879" stroke-dashoffset="439" />
                </svg>
                
                <div class="arrow-container" id="arrow-container">
                    <svg class="arrow-svg" viewBox="0 0 260 260">
                        <line x1="130" y1="130" x2="130" y2="0" stroke="#ffffff" stroke-width="4" />
                        <polygon points="120,-10 140,-10 130,-25" fill="#ffffff" />
                    </svg>
                </div>
                
                <div class="circle-text">
                    <div class="circle-percent" id="chance-text">50.00%</div>
                    <div class="circle-label">шанс апгрейда</div>
                </div>
            </div>

            <button class="btn-upgrade" id="btn-upgrade">ПРОКАЧАТЬ</button>
        </div>

        <!-- Правая панель -->
        <div class="panel" id="right-panel">
            <h3>Выбери скин, который хочешь получить</h3>
            <img class="skin-img" id="right-img" src="" alt="skin">
            <div class="skin-name" id="right-name">Загрузка...</div>
            <div class="skin-price" id="right-price">0 монет</div>
        </div>
    </div>
    
    <div class="balance">Баланс: <span id="balance-amount">1000</span> монет</div>

    <script>
        // ВСТАВЛЯЕМ КАРТИНКИ КАК BASE64 (Они уже внутри файла, грузить нечего)
        const imgKarambit = "data:image/svg+xml;utf8,<svg xmlns='http://www.w3.org/2000/svg' viewBox='0 0 100 100'><path d='M20 80 Q 50 20 80 20 Q 70 50 30 70 Z' fill='%23ffb800'/><circle cx='20' cy='80' r='10' fill='%23333'/></svg>";
        const imgAWP = "data:image/svg+xml;utf8,<svg xmlns='http://www.w3.org/2000/svg' viewBox='0 0 100 100'><rect x='10' y='40' width='80' height='20' fill='%234caf50'/><rect x='40' y='20' width='20' height='60' fill='%23222'/><circle cx='80' cy='50' r='10' fill='%23ff6b00'/></svg>";
        const imgM4 = "data:image/svg+xml;utf8,<svg xmlns='http://www.w3.org/2000/svg' viewBox='0 0 100 100'><rect x='20' y='40' width='60' height='15' fill='%23f44336'/><rect x='30' y='20' width='15' height='60' fill='%23222'/></svg>";
        const imgButterfly = "data:image/svg+xml;utf8,<svg xmlns='http://www.w3.org/2000/svg' viewBox='0 0 100 100'><path d='M30 70 L 50 30 L 70 70 Z' fill='%2300bcd4'/><circle cx='50' cy='50' r='5' fill='%23fff'/></svg>";
        const imgAK = "data:image/svg+xml;utf8,<svg xmlns='http://www.w3.org/2000/svg' viewBox='0 0 100 100'><rect x='10' y='50' width='80' height='15' fill='%23ff9800'/><rect x='40' y='20' width='15' height='60' fill='%23555'/></svg>";
        const imgGlock = "data:image/svg+xml;utf8,<svg xmlns='http://www.w3.org/2000/svg' viewBox='0 0 100 100'><rect x='30' y='40' width='50' height='20' fill='%23e91e63'/><rect x='40' y='60' width='20' height='20' fill='%23222'/></svg>";
        const imgTalon = "data:image/svg+xml;utf8,<svg xmlns='http://www.w3.org/2000/svg' viewBox='0 0 100 100'><path d='M20 50 Q 50 10 80 50 Q 50 90 20 50 Z' fill='%23ffeb3b'/></svg>";

        const skins = [
            { name: 'Karambit | Fade', img: imgKarambit, price: 500 },
            { name: 'AWP | Dragon Lore', img: imgAWP, price: 1000 },
            { name: 'M4A4 | Howl', img: imgM4, price: 1500 },
            { name: 'Butterfly | Doppler', img: imgButterfly, price: 2000 },
            { name: 'AK-47 | Fire Serpent', img: imgAK, price: 800 },
            { name: 'Glock-18 | Fade', img: imgGlock, price: 300 },
            { name: 'Talon | Marble Fade', img: imgTalon, price: 1200 }
        ];

        let currentBalance = parseInt(localStorage.getItem('cs2_rofl_balance')) || 1000;
        let leftSkinIndex = parseInt(localStorage.getItem('cs2_left_skin')) || 0;
        let rightSkinIndex = parseInt(localStorage.getItem('cs2_right_skin')) || 1;

        let currentLeftSkin = skins[leftSkinIndex];
        let currentRightSkin = skins[rightSkinIndex];

        const leftName = document.getElementById('left-name');
        const leftImg = document.getElementById('left-img');
        const leftPrice = document.getElementById('left-price');
        const rightName = document.getElementById('right-name');
        const rightImg = document.getElementById('right-img');
        const rightPrice = document.getElementById('right-price');
        const chanceText = document.getElementById('chance-text');
        const progressRing = document.getElementById('progress-ring');
        const balanceEl = document.getElementById('balance-amount');
        const btn = document.getElementById('btn-upgrade');
        const arrowContainer = document.getElementById('arrow-container');

        function updateBalance() {
            balanceEl.innerText = currentBalance;
            localStorage.setItem('cs2_rofl_balance', currentBalance);
        }
        updateBalance();

        function calculateChance() {
            let chance = (currentLeftSkin.price / currentRightSkin.price) * 100;
            if (chance > 100) chance = 100;
            if (chance < 1) chance = 1;
            
            chanceText.innerText = chance.toFixed(2) + '%';
            
            const circumference = 879;
            const offset = circumference - (chance / 100) * circumference;
            progressRing.style.strokeDashoffset = offset;

            if (chance > 60) progressRing.style.stroke = '#4caf50';
            else if (chance > 30) progressRing.style.stroke = '#ffb800';
            else progressRing.style.stroke = '#f44336';
            
            return chance;
        }

        function updateUI() {
            leftName.innerText = currentLeftSkin.name;
            leftImg.src = currentLeftSkin.img;
            leftPrice.innerText = currentLeftSkin.price + ' монет';

            rightName.innerText = currentRightSkin.name;
            rightImg.src = currentRightSkin.img;
            rightPrice.innerText = currentRightSkin.price + ' монет';

            calculateChance();
        }
        updateUI();

        document.getElementById('left-panel').addEventListener('click', () => {
            leftSkinIndex = (leftSkinIndex + 1) % skins.length;
            currentLeftSkin = skins[leftSkinIndex];
            localStorage.setItem('cs2_left_skin', leftSkinIndex);
            updateUI();
        });

        document.getElementById('right-panel').addEventListener('click', () => {
            rightSkinIndex = (rightSkinIndex + 1) % skins.length;
            currentRightSkin = skins[rightSkinIndex];
            localStorage.setItem('cs2_right_skin', rightSkinIndex);
            updateUI();
        });

        btn.addEventListener('click', () => {
            if (currentBalance < currentLeftSkin.price) {
                alert("Недостаточно монет для апгрейда!");
                return;
            }

            currentBalance -= currentLeftSkin.price;
            updateBalance();

            btn.disabled = true;
            btn.innerText = "КРУТИМ...";

            const chance = calculateChance();
            const roll = Math.random() * 100;
            let isWin = roll <= chance;

            let targetAngle = 0;
            if (isWin) {
                targetAngle = Math.random() * (chance / 100 * 360);
            } else {
                targetAngle = (chance / 100 * 360) + Math.random() * ((100 - chance) / 100 * 360);
            }

            const totalRotation = targetAngle + (360 * 5);
            arrowContainer.style.transform = `rotate(${totalRotation}deg)`;

            setTimeout(() => {
                if (isWin) {
                    alert(`🔥 УСПЕХ! Ты выбил ${currentRightSkin.name}!`);
                    currentBalance += currentRightSkin.price;
                } else {
                    alert(`💀 ЛУЗ! Ты потерял ${currentLeftSkin.name}.`);
                }

                updateBalance();
                
                arrowContainer.style.transition = 'none';
                arrowContainer.style.transform = `rotate(0deg)`;
                
                setTimeout(() => {
                    arrowContainer.style.transition = 'transform 1.5s cubic-bezier(0.1, 0.8, 0.2, 1)';
                }, 50);

                btn.disabled = false;
                btn.innerText = "ПРОКАЧАТЬ";
            }, 1500);
        });
    </script>
</body>
</html>
