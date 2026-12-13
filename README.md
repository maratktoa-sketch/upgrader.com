<!DOCTYPE html>
<html lang="ru">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>CS2 Upgrader (Roast Edition)</title>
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
            margin-bottom: 20px;
            text-shadow: 0 0 10px rgba(255, 184, 0, 0.5);
            display: flex;
            align-items: center;
            gap: 10px;
        }

        /* Кнопка сброса для тестов */
        .reset-btn {
            background: #333;
            color: #aaa;
            border: 1px solid #555;
            padding: 5px 10px;
            border-radius: 5px;
            cursor: pointer;
            font-size: 12px;
            margin-bottom: 20px;
        }
        .reset-btn:hover { color: #fff; border-color: #fff; }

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
            width: 300px;
            height: 350px;
            display: flex;
            flex-direction: column;
            align-items: center;
            justify-content: center;
            border: 1px solid #333;
            box-shadow: 0 4px 15px rgba(0,0,0,0.5);
            cursor: pointer;
            transition: transform 0.2s;
        }
        .panel:hover { transform: scale(1.02); border-color: var(--gold); }
        .panel h3 { color: #aaa; font-size: 14px; text-align: center; margin-bottom: 20px; }
        .skin-img { font-size: 60px; margin-bottom: 10px; }
        .skin-name { font-weight: bold; font-size: 18px; color: var(--gold); text-align: center; }
        .skin-price { color: #888; margin-top: 5px; }
        
        .circle-container {
            position: relative;
            width: 300px;
            height: 300px;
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
        }
        .circle-percent { font-size: 40px; font-weight: 900; color: var(--orange); }
        .circle-label { font-size: 14px; color: #888; margin-top: -5px; }
        
        .arrow {
            position: absolute;
            top: -20px;
            left: 50%;
            transform: translateX(-50%);
            width: 0; height: 0;
            border-left: 10px solid transparent;
            border-right: 10px solid transparent;
            border-top: 15px solid var(--gold);
            transition: transform 0.5s ease-out;
        }

        .btn-upgrade {
            background: linear-gradient(90deg, #ffb800, #ff6b00);
            color: #000;
            font-weight: bold;
            font-size: 18px;
            padding: 15px 40px;
            border: none;
            border-radius: 10px;
            cursor: pointer;
            margin-top: 30px;
            text-transform: uppercase;
            box-shadow: 0 4px 15px rgba(255, 107, 0, 0.4);
            transition: 0.2s;
        }
        .btn-upgrade:hover { filter: brightness(1.2); }
        .btn-upgrade:active { transform: scale(0.95); }
        
        .balance { margin-top: 20px; font-size: 20px; color: var(--gold); font-weight: bold; }
    </style>
</head>
<body>

    <div class="header">
        <span>🗡️ UPGRADER</span>
    </div>

    <button class="reset-btn" id="reset-btn">Сбросить прогресс (для тестов)</button>

    <div class="main-container">
        <!-- Левая панель (что апаем) -->
        <div class="panel" id="left-panel">
            <h3>Выбери скин, который хочешь прокачать</h3>
            <div class="skin-img" id="left-img">🔪</div>
            <div class="skin-name" id="left-name">Karambit | Fade</div>
            <div class="skin-price" id="left-price">500 монет</div>
        </div>

        <!-- Центральный круг -->
        <div class="circle-container">
            <svg width="300" height="300">
                <circle cx="150" cy="150" r="130" stroke="#333" stroke-width="20" fill="transparent" />
                <circle class="progress-ring__circle" id="progress-ring" cx="150" cy="150" r="130" stroke="var(--orange)" stroke-width="20" fill="transparent" stroke-dasharray="816" stroke-dashoffset="408" />
            </svg>
            
            <div class="arrow" id="arrow"></div>
            
            <div class="circle-text">
                <div class="circle-percent" id="chance-text">50.00%</div>
                <div class="circle-label">средний шанс</div>
            </div>
        </div>

        <!-- Правая панель (что получаем) -->
        <div class="panel" id="right-panel">
            <h3>Выбери скин, который хочешь получить</h3>
            <div class="skin-img" id="right-img">🔫</div>
            <div class="skin-name" id="right-name">AWP | Dragon Lore</div>
            <div class="skin-price" id="right-price">1000 монет</div>
        </div>
    </div>

    <button class="btn-upgrade" id="btn-upgrade">ПРОКАЧАТЬ</button>
    
    <div class="balance">Баланс: <span id="balance-amount">1000</span> монет</div>

    <script>
        // Список скинов (рофл база)
        const skins = [
            { name: 'Karambit | Fade', img: '🔪', price: 500 },
            { name: 'AWP | Dragon Lore', img: '🔫', price: 1000 },
            { name: 'M4A4 | Howl', img: '💥', price: 1500 },
            { name: 'Butterfly | Doppler', img: '🦋', price: 2000 },
            { name: 'AK-47 | Fire Serpent', img: '🔥', price: 800 },
            { name: 'Glock | Fade', img: '🔫', price: 300 },
            { name: 'Knife | Neon Rider', img: '🔪', price: 1200 }
        ];

        // Загружаем баланс из кэша или ставим 1000
        let currentBalance = parseInt(localStorage.getItem('cs2_rofl_balance')) || 1000;
        
        // Загружаем индексы скинов (чтобы сохранялось, какой скин выбран)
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
        const arrow = document.getElementById('arrow');

        // Обновление баланса на экране и в кэше
        function updateBalance() {
            balanceEl.innerText = currentBalance;
            localStorage.setItem('cs2_rofl_balance', currentBalance);
        }
        updateBalance();

        // Пересчет шанса
        function calculateChance() {
            let chance = (currentLeftSkin.price / currentRightSkin.price) * 100;
            if (chance > 100) chance = 100;
            if (chance < 1) chance = 1; // минимум 1%
            
            chanceText.innerText = chance.toFixed(2) + '%';
            
            // Обновляем оранжевую дугу (816 - длина окружности r=130)
            const circumference = 2 * Math.PI * 130;
            const offset = circumference - (chance / 100) * circumference;
            progressRing.style.strokeDashoffset = offset;

            // Меняем цвет дуги в зависимости от шанса
            if (chance > 60) progressRing.style.stroke = '#4caf50'; // Зеленый
            else if (chance > 30) progressRing.style.stroke = '#ffb800'; // Желтый
            else progressRing.style.stroke = '#f44336'; // Красный
        }

        // Отрисовка панелей
        function updateUI() {
            leftName.innerText = currentLeftSkin.name;
            leftImg.innerText = currentLeftSkin.img;
            leftPrice.innerText = currentLeftSkin.price + ' монет';

            rightName.innerText = currentRightSkin.name;
            rightImg.innerText = currentRightSkin.img;
            rightPrice.innerText = currentRightSkin.price + ' монет';

            calculateChance();
        }
        updateUI();

        // Клик по левой панели (перебор скинов)
        document.getElementById('left-panel').addEventListener('click', () => {
            leftSkinIndex = (leftSkinIndex + 1) % skins.length;
            currentLeftSkin = skins[leftSkinIndex];
            localStorage.setItem('cs2_left_skin', leftSkinIndex); // Сохраняем в кэш
            updateUI();
        });

        // Клик по правой панели
        document.getElementById('right-panel').addEventListener('click', () => {
            rightSkinIndex = (rightSkinIndex + 1) % skins.length;
            currentRightSkin = skins[rightSkinIndex];
            localStorage.setItem('cs2_right_skin', rightSkinIndex); // Сохраняем в кэш
            updateUI();
        });

        // Логика прокрутки
        btn.addEventListener('click', () => {
            if (currentBalance < currentLeftSkin.price) {
                alert("Недостаточно монет для апгрейда!");
                return;
            }

            // Списываем цену левого скина
            currentBalance -= currentLeftSkin.price;
            updateBalance();

            // Блокируем кнопку
            btn.disabled = true;
            btn.innerText = "КРУТИМ...";

            // Рандомный поворот стрелки (от 720 до 1080 градусов)
            const randomDeg = Math.floor(Math.random() * 360) + 720;
            arrow.style.transform = `translateX(-50%) rotate(${randomDeg}deg)`;

            setTimeout(() => {
                // Определяем шанс
                let chance = (currentLeftSkin.price / currentRightSkin.price) * 100;
                if (chance > 100) chance = 100;

                const roll = Math.random() * 100;

                if (roll <= chance) {
                    // УСПЕХ
                    alert(`🔥 УСПЕХ! Ты выбил ${currentRightSkin.name}!`);
                    currentBalance += currentRightSkin.price; // Начисляем стоимость выигранного скина
                } else {
                    // ЛУЗ
                    alert(`💀 ЛУЗ! Ты потерял ${currentLeftSkin.name}.`);
                }

                updateBalance();
                
                // Сбрасываем стрелку в исходное положение (0 градусов) без анимации
                arrow.style.transition = 'none';
                arrow.style.transform = `translateX(-50%) rotate(0deg)`;
                
                // Возвращаем кнопку
                setTimeout(() => {
                    arrow.style.transition = 'transform 0.5s ease-out';
                }, 50);

                btn.disabled = false;
                btn.innerText = "ПРОКАЧАТЬ";
            }, 1500); // 1.5 секунды крутим
        });

        // Кнопка сброса (если натестировал миллион и хочешь начать заново)
        document.getElementById('reset-btn').addEventListener('click', () => {
            if(confirm('Точно сбросить весь прогресс?')) {
                localStorage.clear();
                location.reload();
            }
        });
    </script>
</body>
</html>
