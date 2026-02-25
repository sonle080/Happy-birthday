<!DOCTYPE html>
<html lang="ru">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=yes">
    <title>С днём рождения, Андрей! ❤️</title>
    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
            -webkit-tap-highlight-color: transparent;
        }

        body {
            min-height: 100vh;
            display: flex;
            align-items: center;
            justify-content: center;
            font-family: 'Segoe UI', Roboto, -apple-system, BlinkMacSystemFont, system-ui, sans-serif;
            background: #0b0f1a;
            padding: 8px;
        }

        .game-container {
            position: relative;
            width: 100%;
            max-width: 1100px;
            height: min(700px, 95vh);
            background: radial-gradient(circle at 30% 40%, #3a3f5e, #1a1e2f);
            border-radius: clamp(24px, 5vw, 48px) clamp(24px, 5vw, 48px) clamp(20px, 4vw, 32px) clamp(20px, 4vw, 32px);
            box-shadow: 0 25px 50px -6px rgba(0,0,0,0.8), 0 0 0 1px rgba(255,215,0,0.2) inset;
            overflow: hidden;
            transition: background 1.2s ease, box-shadow 0.8s;
        }

        .cloud-layer {
            position: absolute;
            inset: 0;
            background: 
                radial-gradient(circle at 20% 30%, rgba(90, 100, 130, 0.7) 5%, transparent 25%),
                radial-gradient(circle at 85% 60%, rgba(110, 120, 150, 0.8) 10%, transparent 30%),
                radial-gradient(circle at 40% 80%, rgba(80, 90, 120, 0.8) 8%, transparent 28%),
                radial-gradient(circle at 10% 70%, rgba(105, 110, 140, 0.7) 12%, transparent 35%),
                radial-gradient(circle at 70% 15%, rgba(95, 105, 135, 0.8) 10%, transparent 30%),
                #1e2338;
            background-blend-mode: overlay, soft-light, normal;
            transition: opacity 1.5s ease-in-out;
            opacity: 1;
            pointer-events: none;
            z-index: 5;
        }

        .moon {
            position: absolute;
            top: clamp(20px, 5%, 50px);
            left: 50%;
            transform: translateX(-50%);
            width: clamp(60px, 12vw, 90px);
            height: clamp(60px, 12vw, 90px);
            background: #b0b7cf;
            border-radius: 50%;
            box-shadow: 0 0 25px 5px rgba(220, 210, 170, 0.3), inset -8px -4px 8px rgba(0,0,0,0.4);
            filter: blur(2px) brightness(0.7);
            transition: all 1.2s ease;
            z-index: 10;
        }

        .stars-area {
            position: absolute;
            inset: 0;
            z-index: 20;
            pointer-events: none;
        }

        .safe-zone {
            position: absolute;
            top: clamp(80px, 15%, 120px);
            left: clamp(15px, 4%, 30px);
            right: clamp(15px, 4%, 30px);
            bottom: clamp(120px, 25%, 150px);
            pointer-events: none;
            z-index: 1;
        }

        .heart {
            position: absolute;
            width: clamp(40px, 8vw, 48px);
            height: clamp(40px, 8vw, 48px);
            cursor: pointer;
            pointer-events: auto;
            display: flex;
            align-items: center;
            justify-content: center;
            transition: transform 0.1s, filter 0.2s, text-shadow 0.2s, z-index 0s;
            filter: brightness(0.45) blur(0.4px);
            animation: twinkle 3s infinite alternate ease-in-out;
            user-select: none;
            z-index: 30;
            background: transparent;
            border: none;
            -webkit-touch-callout: none;
        }

        .heart.wish-heart:hover {
            z-index: 9999 !important;
        }

        .heart::before {
            content: "❤️";
            font-size: clamp(36px, 7vw, 42px);
            line-height: 1;
            position: absolute;
            top: 50%;
            left: 50%;
            transform: translate(-50%, -50%);
            filter: drop-shadow(0 0 4px #ff9eb5);
        }

        .heart-content {
            position: relative;
            z-index: 2;
            font-size: clamp(18px, 4vw, 22px);
            font-weight: 800;
            color: #190b14;
            text-shadow: 0 0 8px #fff0f5;
            background: rgba(255, 240, 245, 0.3);
            border-radius: 50%;
            width: clamp(24px, 5vw, 30px);
            height: clamp(24px, 5vw, 30px);
            display: flex;
            align-items: center;
            justify-content: center;
            pointer-events: none;
        }

        .heart-wish {
            position: absolute;
            bottom: 100%;
            left: 50%;
            transform: translateX(-50%);
            background: rgba(30, 20, 40, 0.95);
            backdrop-filter: blur(8px);
            -webkit-backdrop-filter: blur(8px);
            color: #ffd9e6;
            padding: clamp(6px, 2vw, 10px) clamp(12px, 3vw, 20px);
            border-radius: 40px;
            font-size: clamp(0.8rem, 3vw, 1.1rem);
            white-space: nowrap;
            border: 2px solid #ffa0c0;
            box-shadow: 0 0 30px #ff69b4, 0 5px 15px rgba(0,0,0,0.5);
            opacity: 0;
            transition: opacity 0.2s ease;
            pointer-events: none;
            z-index: 10000;
            font-weight: 500;
            letter-spacing: 0.5px;
        }

        @media (hover: hover) {
            .heart.wish-heart:hover .heart-wish {
                opacity: 1;
            }
        }

        /* Для touch устройств показываем пожелание при касании */
        .heart.wish-heart.touch-active .heart-wish {
            opacity: 1;
        }

        @keyframes twinkle {
            0% { filter: brightness(0.45) blur(0.4px); text-shadow: 0 0 3px #ffb6c1; }
            100% { filter: brightness(0.7) blur(0.2px); text-shadow: 0 0 12px #ff69b4; }
        }

        .heart:not(.collected):hover {
            filter: brightness(1.5) blur(0px);
            text-shadow: 0 0 28px #ff9eb5;
            transform: scale(1.15);
            animation: none;
        }

        .heart.collected {
            filter: brightness(1.5) blur(0px);
            text-shadow: 0 0 28px #ffb6c1, 0 0 0 2px #ffc0cb;
            animation: none;
            transform: scale(1.1);
            cursor: default;
        }

        .heart.wrong {
            filter: brightness(2) !important;
            text-shadow: 0 0 45px #ff4444, 0 0 0 4px #ff0000 !important;
            transition: 0.08s;
        }
        .heart.wrong::before {
            filter: drop-shadow(0 0 15px red);
        }

        .heart.wish-heart {
            cursor: help;
        }
        .heart.wish-heart:hover {
            filter: brightness(1.5) blur(0px);
            text-shadow: 0 0 28px #ffb8d2;
            transform: scale(1.1);
        }

        .word-panel {
            position: absolute;
            bottom: clamp(15px, 3%, 25px);
            left: 0;
            right: 0;
            display: flex;
            flex-direction: column;
            align-items: center;
            gap: clamp(8px, 2vw, 12px);
            z-index: 40;
            pointer-events: none;
            padding: 0 10px;
        }

        .slots {
            display: flex;
            gap: clamp(8px, 2vw, 18px);
            justify-content: center;
            flex-wrap: wrap;
            background: rgba(10, 14, 30, 0.5);
            backdrop-filter: blur(10px);
            -webkit-backdrop-filter: blur(10px);
            padding: clamp(12px, 3vw, 18px) clamp(15px, 4vw, 30px);
            border-radius: 60px;
            border: 1px solid rgba(255, 105, 180, 0.3);
            box-shadow: 0 10px 30px -10px black;
            width: fit-content;
            max-width: 95%;
        }

        .slot {
            width: clamp(40px, 10vw, 60px);
            height: clamp(50px, 12vw, 70px);
            background: rgba(0, 0, 0, 0.5);
            border: 3px solid #9b6b7c;
            border-radius: clamp(12px, 3vw, 20px);
            display: flex;
            align-items: center;
            justify-content: center;
            font-size: clamp(30px, 8vw, 44px);
            font-weight: 800;
            color: #ffc0cb;
            text-shadow: 0 0 15px #ff69b4;
            box-shadow: inset 0 -5px 8px #00000055, 0 5px 10px #00000070;
            transition: border-color 0.2s;
            font-family: 'Courier New', monospace;
        }

        .slot.filled {
            border-color: #ffa5c3;
            background: rgba(40, 20, 30, 0.8);
        }

        .hint {
            color: #f0c0d0;
            font-size: clamp(0.9rem, 3vw, 1.1rem);
            letter-spacing: 2px;
            background: #0b0e1bcc;
            padding: clamp(6px, 2vw, 10px) clamp(16px, 4vw, 28px);
            border-radius: 40px;
            backdrop-filter: blur(6px);
            -webkit-backdrop-filter: blur(6px);
            border: 1px solid #ffaebc;
            font-weight: 400;
            margin-bottom: clamp(4px, 1vh, 8px);
            text-align: center;
            white-space: nowrap;
            max-width: 90%;
        }

        .reset-btn {
            position: absolute;
            top: clamp(10px, 3%, 20px);
            right: clamp(10px, 3%, 30px);
            background: #2a2f4bdd;
            border: 2px solid #ffaebc;
            color: #ffe4ed;
            padding: clamp(8px, 2vw, 12px) clamp(16px, 3vw, 26px);
            border-radius: 50px;
            font-size: clamp(1rem, 4vw, 1.3rem);
            font-weight: bold;
            backdrop-filter: blur(8px);
            -webkit-backdrop-filter: blur(8px);
            cursor: pointer;
            z-index: 200;
            transition: all 0.2s;
            box-shadow: 0 0 15px #ff85a2;
            letter-spacing: 1px;
            pointer-events: auto;
            -webkit-tap-highlight-color: transparent;
        }

        .reset-btn:hover {
            background: #4a3f70;
            border-color: #ffb6c1;
            box-shadow: 0 0 30px #ffb6c1;
            transform: scale(1.05);
        }

        .reset-btn:active {
            transform: scale(0.95);
        }

        .win-message {
            position: absolute;
            top: 0;
            left: 0;
            width: 100%;
            height: 100%;
            display: flex;
            flex-direction: column;
            align-items: center;
            justify-content: center;
            z-index: 100;
            background: transparent;
            pointer-events: none;
            opacity: 0;
            transition: opacity 1.2s ease;
            backdrop-filter: blur(0);
            padding: 20px;
            text-align: center;
        }

        .win-message.show {
            opacity: 1;
            pointer-events: none;
            backdrop-filter: blur(2px);
        }

        .cake-constellation {
            position: relative;
            width: min(380px, 80vw);
            height: min(280px, 60vw);
            margin-bottom: clamp(15px, 4vh, 30px);
            filter: drop-shadow(0 0 25px #ff3b6f);
            max-width: 90%;
        }

        .cake-star {
            position: absolute;
            width: clamp(16px, 4vw, 24px);
            height: clamp(16px, 4vw, 24px);
            background: transparent;
            border-radius: 50%;
            z-index: 102;
        }
        .cake-star::after {
            content: "❤️";
            font-size: clamp(28px, 7vw, 40px);
            position: absolute;
            top: -18px;
            left: -12px;
            filter: drop-shadow(0 0 18px #ff3b6f);
        }

        .constellation-line {
            position: absolute;
            background: transparent;
            border-top: 3px dashed #ff99bb;
            box-shadow: 0 0 18px #ff69b4;
            transform-origin: 0 0;
            z-index: 101;
            width: 100px;
            height: 0px;
            opacity: 0.9;
            pointer-events: none;
        }

        .win-text {
            font-size: clamp(2rem, 8vw, 3.5rem);
            font-weight: 900;
            color: #fff0f5;
            text-shadow: 0 0 25px #ff3388, 0 0 50px #ff0055;
            background: linear-gradient(45deg, #ffb6c1, #ff69b4);
            -webkit-background-clip: text;
            -webkit-text-fill-color: transparent;
            background-clip: text;
            margin-bottom: clamp(10px, 3vh, 20px);
            text-align: center;
            line-height: 1.2;
            padding: 0 10px;
        }

        .win-sub {
            font-size: clamp(1.5rem, 6vw, 2.5rem);
            color: #ffe4ed;
            text-shadow: 0 0 25px #ff69b4;
            font-weight: 500;
            padding: 0 10px;
        }

        /* Адаптация для очень маленьких экранов */
        @media (max-width: 380px) {
            .slots {
                gap: 5px;
                padding: 10px;
            }
            .slot {
                width: 35px;
                height: 45px;
                font-size: 28px;
                border-width: 2px;
            }
            .heart-wish {
                font-size: 0.7rem;
                padding: 4px 8px;
                white-space: normal;
                min-width: 120px;
                text-align: center;
            }
        }

        /* Для ландшафтной ориентации */
        @media (max-height: 500px) and (orientation: landscape) {
            .game-container {
                height: 95vh;
            }
            .safe-zone {
                bottom: 100px;
            }
            .slots {
                padding: 8px 15px;
            }
            .slot {
                width: 40px;
                height: 50px;
                font-size: 32px;
            }
        }
    </style>
</head>
<body>
    <div class="game-container" id="gameContainer">
        <div class="cloud-layer" id="cloudLayer"></div>
        <div class="moon" id="moon"></div>

        <div class="safe-zone" id="safeZone"></div>

        <div class="stars-area" id="starsArea"></div>

        <div class="word-panel">
            <div class="slots" id="letterSlots"></div>
            <div class="hint" id="hintMessage">Найди все буквы своего имени</div>
        </div>

        <button class="reset-btn" id="resetGameBtn">✨ Заново ✨</button>

        <div class="win-message" id="winMessage">
            <div class="cake-constellation" id="cakeConstellation"></div>
            <div class="win-text">С днём рождения!</div>
            <div class="win-sub">Я тебя люблю ❤️</div>
        </div>
    </div>

    <script>
        (function() {
            const TARGET_WORD = "АНДРЕЙ";
            const LETTERS = TARGET_WORD.split('');

            const WISHES = [
                "✨ Ты самый лучший ✨",
                "😊 Улыбнись 😊",
                "💫 Обнимаю 💫",
                "🎁 Ты особенный 🎁",
                "🌟 Сияй ярко 🌟",
                "💖 Ты любим 💖"
            ];

            let collectedLetters = [];
            let heartObjects = [];
            let winMessageEl = document.getElementById('winMessage');
            let cloudLayer = document.getElementById('cloudLayer');
            let moon = document.getElementById('moon');
            let starsArea = document.getElementById('starsArea');
            let slotsContainer = document.getElementById('letterSlots');
            let safeZone = document.getElementById('safeZone');
            const resetBtn = document.getElementById('resetGameBtn');

            const MIN_DISTANCE = 70; // Немного уменьшил для мобильных
            const BOTTOM_EXCLUDE_ZONE = 68;

            // Определяем touch-устройства
            const isTouchDevice = ('ontouchstart' in window) || (navigator.maxTouchPoints > 0);

            function getRandomPositionInSafeZone(existingPositions = []) {
                const safeRect = safeZone.getBoundingClientRect();
                const containerRect = document.getElementById('gameContainer').getBoundingClientRect();
                
                let safeLeft = ((safeRect.left - containerRect.left) / containerRect.width) * 100;
                let safeRight = ((safeRect.right - containerRect.left) / containerRect.width) * 100;
                let safeTop = ((safeRect.top - containerRect.top) / containerRect.height) * 100;
                
                // Корректируем safeTop, чтобы не заходить на луну
                safeTop = Math.max(safeTop, 12);
                
                let attempts = 0;
                const maxAttempts = 1000;
                
                while (attempts < maxAttempts) {
                    let leftPercent = safeLeft + 5 + Math.random() * (safeRight - safeLeft - 10);
                    
                    let topPercent;
                    if (safeTop < 15) {
                        topPercent = 15 + Math.random() * (BOTTOM_EXCLUDE_ZONE - 20);
                    } else {
                        topPercent = safeTop + Math.random() * (BOTTOM_EXCLUDE_ZONE - safeTop - 5);
                    }
                    
                    if (topPercent > BOTTOM_EXCLUDE_ZONE) {
                        topPercent = BOTTOM_EXCLUDE_ZONE - 5 - Math.random() * 10;
                    }
                    
                    const leftPx = (leftPercent / 100) * containerRect.width;
                    const topPx = (topPercent / 100) * containerRect.height;
                    
                    let tooClose = false;
                    for (const pos of existingPositions) {
                        const dx = leftPx - pos.x;
                        const dy = topPx - pos.y;
                        const distance = Math.sqrt(dx * dx + dy * dy);
                        if (distance < MIN_DISTANCE) {
                            tooClose = true;
                            break;
                        }
                    }
                    
                    if (!tooClose) {
                        return { 
                            left: leftPercent + '%', 
                            top: topPercent + '%',
                            x: leftPx,
                            y: topPx
                        };
                    }
                    
                    attempts++;
                }
                
                return { 
                    left: (safeLeft + 10 + Math.random() * (safeRight - safeLeft - 20)) + '%', 
                    top: (20 + Math.random() * 40) + '%',
                    x: 0,
                    y: 0
                };
            }

            function shuffleArray(arr) {
                for (let i = arr.length - 1; i > 0; i--) {
                    const j = Math.floor(Math.random() * (i + 1));
                    [arr[i], arr[j]] = [arr[j], arr[i]];
                }
                return arr;
            }

            function renderHearts() {
                starsArea.innerHTML = '';

                const shuffledLetters = shuffleArray([...LETTERS]);
                
                heartObjects = [];
                const usedPositions = [];

                // Буквенные сердечки
                for (let i = 0; i < 6; i++) {
                    const heart = document.createElement('div');
                    heart.className = 'heart letter-heart';
                    heart.setAttribute('data-letter', shuffledLetters[i]);
                    
                    const pos = getRandomPositionInSafeZone(usedPositions);
                    heart.style.left = pos.left;
                    heart.style.top = pos.top;
                    
                    if (pos.x) {
                        usedPositions.push({ x: pos.x, y: pos.y });
                    }
                    
                    const contentSpan = document.createElement('span');
                    contentSpan.className = 'heart-content';
                    contentSpan.textContent = '';
                    heart.appendChild(contentSpan);

                    heart.addEventListener('mouseenter', function(e) {
                        if (!this.classList.contains('collected')) {
                            this.querySelector('.heart-content').textContent = this.dataset.letter;
                        }
                    });
                    heart.addEventListener('mouseleave', function(e) {
                        if (!this.classList.contains('collected')) {
                            this.querySelector('.heart-content').textContent = '';
                        }
                    });

                    // Для touch устройств
                    if (isTouchDevice) {
                        heart.addEventListener('touchstart', function(e) {
                            e.preventDefault();
                            if (!this.classList.contains('collected')) {
                                this.querySelector('.heart-content').textContent = this.dataset.letter;
                            }
                        });
                        heart.addEventListener('touchend', function(e) {
                            e.preventDefault();
                            setTimeout(() => {
                                if (!this.classList.contains('collected')) {
                                    this.querySelector('.heart-content').textContent = '';
                                }
                            }, 300);
                        });
                    }

                    heart.addEventListener('click', letterHeartClickHandler);

                    starsArea.appendChild(heart);
                    heartObjects.push({
                        element: heart,
                        letter: shuffledLetters[i],
                        isCollected: false,
                        type: 'letter'
                    });
                }

                // Сердечки с пожеланиями
                for (let i = 0; i < 6; i++) {
                    const wishHeart = document.createElement('div');
                    wishHeart.className = 'heart wish-heart';
                    
                    const pos = getRandomPositionInSafeZone(usedPositions);
                    wishHeart.style.left = pos.left;
                    wishHeart.style.top = pos.top;
                    
                    if (pos.x) {
                        usedPositions.push({ x: pos.x, y: pos.y });
                    }
                    
                    const contentSpan = document.createElement('span');
                    contentSpan.className = 'heart-content';
                    contentSpan.textContent = '';
                    wishHeart.appendChild(contentSpan);

                    const wishBubble = document.createElement('div');
                    wishBubble.className = 'heart-wish';
                    wishBubble.textContent = WISHES[i];
                    wishHeart.appendChild(wishBubble);

                    // Для touch устройств - показываем пожелание при касании
                    if (isTouchDevice) {
                        wishHeart.addEventListener('touchstart', function(e) {
                            e.preventDefault();
                            this.classList.add('touch-active');
                        });
                        wishHeart.addEventListener('touchend', function(e) {
                            e.preventDefault();
                            setTimeout(() => {
                                this.classList.remove('touch-active');
                            }, 500);
                        });
                    }

                    wishHeart.addEventListener('click', function(e) {
                        this.classList.add('wrong');
                        setTimeout(() => {
                            this.classList.remove('wrong');
                        }, 200);
                    });

                    starsArea.appendChild(wishHeart);
                    heartObjects.push({
                        element: wishHeart,
                        type: 'wish',
                        wish: WISHES[i]
                    });
                }
            }

            function updateSlots() {
                slotsContainer.innerHTML = '';
                for (let i = 0; i < 6; i++) {
                    const slot = document.createElement('div');
                    slot.className = 'slot';
                    if (collectedLetters[i]) {
                        slot.textContent = collectedLetters[i];
                        slot.classList.add('filled');
                    } else {
                        slot.textContent = '';
                        slot.classList.remove('filled');
                    }
                    slotsContainer.appendChild(slot);
                }
            }

            function letterHeartClickHandler(e) {
                const heart = e.currentTarget;
                if (heart.classList.contains('collected')) return;

                const letter = heart.dataset.letter;
                if (collectedLetters.length >= 6) return;

                const nextExpectedLetter = TARGET_WORD[collectedLetters.length];

                if (letter === nextExpectedLetter) {
                    heart.classList.add('collected');
                    heart.querySelector('.heart-content').textContent = letter;
                    collectedLetters.push(letter);
                    updateSlots();

                    if (collectedLetters.length === 6 && collectedLetters.join('') === TARGET_WORD) {
                        winGame();
                    }
                } else {
                    heart.classList.add('wrong');
                    setTimeout(() => {
                        heart.classList.remove('wrong');
                    }, 200);
                }
            }

            function winGame() {
                cloudLayer.style.opacity = '0';
                moon.style.filter = 'blur(0px) brightness(1.3)';
                moon.style.boxShadow = '0 0 45px 15px #ffc0cb, inset -4px -2px 8px #3f331a';
                moon.style.background = '#ffdbeb';
                winMessageEl.classList.add('show');
                drawHeartConstellation();
            }

            function drawHeartConstellation() {
                const cakeBox = document.getElementById('cakeConstellation');
                cakeBox.innerHTML = '';

                const containerWidth = cakeBox.clientWidth;
                const containerHeight = cakeBox.clientHeight;
                
                // Адаптивные координаты
                const points = [
                    { x: containerWidth * 0.5, y: containerHeight * 0.18 },
                    { x: containerWidth * 0.68, y: containerHeight * 0.36 },
                    { x: containerWidth * 0.76, y: containerHeight * 0.61 },
                    { x: containerWidth * 0.5, y: containerHeight * 0.86 },
                    { x: containerWidth * 0.24, y: containerHeight * 0.61 },
                    { x: containerWidth * 0.32, y: containerHeight * 0.36 },
                ];

                points.forEach((p) => {
                    const star = document.createElement('div');
                    star.className = 'cake-star';
                    star.style.left = p.x + 'px';
                    star.style.top = p.y + 'px';
                    cakeBox.appendChild(star);
                });

                const lines = [
                    [0, 1], [1, 2], [2, 3], [3, 4], [4, 5], [5, 0], [0, 3]
                ];

                lines.forEach(pair => {
                    const p1 = points[pair[0]];
                    const p2 = points[pair[1]];
                    const angle = Math.atan2(p2.y - p1.y, p2.x - p1.x) * 180 / Math.PI;
                    const length = Math.hypot(p2.x - p1.x, p2.y - p1.y);

                    const line = document.createElement('div');
                    line.className = 'constellation-line';
                    line.style.width = length + 'px';
                    line.style.left = p1.x + 'px';
                    line.style.top = p1.y + 'px';
                    line.style.transform = `rotate(${angle}deg)`;
                    cakeBox.appendChild(line);
                });
            }

            function resetGame() {
                winMessageEl.classList.remove('show');
                cloudLayer.style.opacity = '1';
                moon.style.filter = 'blur(2px) brightness(0.7)';
                moon.style.boxShadow = '0 0 25px 5px rgba(220, 210, 170, 0.3), inset -8px -4px 8px rgba(0,0,0,0.4)';
                moon.style.background = '#b0b7cf';

                collectedLetters = [];
                renderHearts();
                updateSlots();
            }

            function initGame() {
                slotsContainer.innerHTML = '';
                for (let i = 0; i < 6; i++) {
                    const slot = document.createElement('div');
                    slot.className = 'slot';
                    slotsContainer.appendChild(slot);
                }
                resetGame();
            }

            resetBtn.addEventListener('click', resetGame);
            
            // Адаптация при изменении размера
            let resizeTimer;
            window.addEventListener('resize', () => {
                clearTimeout(resizeTimer);
                resizeTimer = setTimeout(() => {
                    resetGame();
                }, 250);
            });
            
            initGame();

            // Предотвращаем зумирование при двойном тапе
            document.addEventListener('touchstart', (e) => {
                if (e.target.closest('.heart')) {
                    e.preventDefault();
                }
            }, { passive: false });
        })();
    </script>
</body>
</html>
