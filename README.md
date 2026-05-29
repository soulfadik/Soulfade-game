# Soulfade-game
Испытай удачу
<!DOCTYPE html>
<html lang="ru">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0, viewport-fit=cover">
    <title>Soulfade | Угадай число</title>
    <!-- Подключаем Telegram WebApp SDK -->
    <script src="https://telegram.org/js/telegram-web-app.js"></script>
    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
            user-select: none;
        }

        body {
            /* Фон будет автоматически подстраиваться под тему Telegram (светлая/тёмная) */
            background-color: var(--tg-theme-bg-color);
            color: var(--tg-theme-text-color);
            font-family: system-ui, -apple-system, 'Segoe UI', Roboto, Helvetica, Arial, sans-serif;
            display: flex;
            justify-content: center;
            align-items: center;
            min-height: 100vh;
            padding: 20px;
            transition: background-color 0.2s;
        }

        .container {
            max-width: 450px;
            width: 100%;
            text-align: center;
            background-color: var(--tg-theme-secondary-bg-color);
            border-radius: 28px;
            padding: 32px 24px;
            box-shadow: 0 8px 20px rgba(0,0,0,0.1);
        }

        /* --- Анимация логотипа --- */
        @keyframes soulfadeGlow {
            0% { filter: drop-shadow(0 0 5px #ff00cc) drop-shadow(0 0 10px #ff00cc); opacity: 0.8; transform: scale(1);}
            50% { filter: drop-shadow(0 0 20px #ff00cc) drop-shadow(0 0 30px #ff00cc); opacity: 1; transform: scale(1.05);}
            100% { filter: drop-shadow(0 0 5px #ff00cc) drop-shadow(0 0 10px #ff00cc); opacity: 0.8; transform: scale(1);}
        }

        .logo {
            font-size: 5rem;
            font-weight: bold;
            background: linear-gradient(135deg, #ff00cc, #3333ff);
            -webkit-background-clip: text;
            background-clip: text;
            color: transparent;
            margin-bottom: 20px;
            animation: soulfadeGlow 2s ease-in-out infinite;
        }

        .title {
            font-size: 1.8rem;
            font-weight: bold;
            margin-bottom: 8px;
        }

        .subtitle {
            font-size: 0.9rem;
            color: var(--tg-theme-hint-color);
            margin-bottom: 30px;
        }

        /* --- Игровой блок --- */
        .game-area {
            background-color: var(--tg-theme-bg-color);
            border-radius: 20px;
            padding: 20px;
            margin-bottom: 24px;
        }

        .guess-input {
            width: 100%;
            padding: 14px;
            font-size: 1.2rem;
            text-align: center;
            border: 2px solid var(--tg-theme-button-color);
            border-radius: 16px;
            background-color: var(--tg-theme-bg-color);
            color: var(--tg-theme-text-color);
            margin-bottom: 20px;
            outline: none;
            transition: 0.2s;
        }

        .guess-input:focus {
            border-color: #ff00cc;
            box-shadow: 0 0 8px #ff00cc;
        }

        .message {
            font-size: 1rem;
            margin-bottom: 20px;
            padding: 10px;
            border-radius: 12px;
            background-color: var(--tg-theme-secondary-bg-color);
            word-wrap: break-word;
        }

        button {
            background-color: var(--tg-theme-button-color);
            color: var(--tg-theme-button-text-color);
            border: none;
            border-radius: 16px;
            padding: 14px 20px;
            font-size: 1rem;
            font-weight: bold;
            width: 100%;
            cursor: pointer;
            transition: transform 0.1s, opacity 0.2s;
            margin-bottom: 12px;
        }

        button:active {
            transform: scale(0.97);
        }

        button.secondary {
            background-color: var(--tg-theme-secondary-bg-color);
            color: var(--tg-theme-text-color);
            border: 1px solid var(--tg-theme-button-color);
        }

        .prize-info {
            font-size: 0.85rem;
            color: var(--tg-theme-hint-color);
            margin-top: 15px;
        }

        /* Стили для платной разблокировки */
        .paywall {
            margin-top: 24px;
        }
    </style>
</head>
<body>
    <div class="container" id="app">
        <div class="logo">SOULFADE</div>
        <div class="title">Угадай код Soulfade</div>
        <div class="subtitle">Загадано число от 1 до 10</div>

        <div class="game-area">
            <input type="number" id="guessInput" class="guess-input" placeholder="Введи число" min="1" max="10">
            <div class="message" id="messageArea">Введи число и нажми "Проверить"</div>
            <button id="checkBtn">ПРОВЕРИТЬ</button>
            <button id="resetBtn" class="secondary">НОВАЯ ИГРА</button>
        </div>

        <!-- Платная разблокировка подсказки -->
        <div class="paywall">
            <button id="buyHintBtn">💎 КУПИТЬ ПОДСКАЗКУ (1 попытка) — 5 ⭐</button>
            <div class="prize-info">
                🎁 За каждую победу ты получаешь промокод на скидку 15% для Soulfade!
            </div>
        </div>
    </div>

    <script>
        // Получаем объект WebApp для взаимодействия с Telegram
        let tg = window.Telegram.WebApp;
        // Уведомляем Telegram, что приложение готово
        tg.ready();
        // Растягиваем приложение на весь экран
        tg.expand();
        // Меняем цвета на основе темы Telegram
        document.body.style.backgroundColor = tg.themeParams.bg_color;

        // --- Игровая логика ---
        let secretNumber = Math.floor(Math.random() * 10) + 1;
        let attempts = 0;
        let gameActive = true;
        let hintPurchased = false;

        const guessInput = document.getElementById('guessInput');
        const messageArea = document.getElementById('messageArea');
        const checkBtn = document.getElementById('checkBtn');
        const resetBtn = document.getElementById('resetBtn');
        const buyHintBtn = document.getElementById('buyHintBtn');

        function showMessage(text, isError = false) {
            messageArea.innerHTML = text;
            messageArea.style.color = isError ? '#ff5e57' : 'inherit';
        }

        function winGame() {
            if (!gameActive) return;
            gameActive = false;
            const promoCode = `SOULFADE15${Math.floor(Math.random() * 1000)}`;
            showMessage(`🎉 ПОБЕДА! Твой промокод: ${promoCode}\nСкидка 15% на все услуги Soulfade! 🎉`);
            // Отправляем промокод обратно боту (можно сохранять в базу данных бота)
            tg.sendData(JSON.stringify({ event: 'win', promoCode: promoCode }));
            checkBtn.disabled = true;
        }

        function loseGame() {
            gameActive = false;
            showMessage(`😭 Не повезло. Загадано было число ${secretNumber}. Нажми "Новая игра" чтобы попробовать ещё раз! 😭`);
            checkBtn.disabled = true;
        }

        function resetGame() {
            secretNumber = Math.floor(Math.random() * 10) + 1;
            attempts = 0;
            gameActive = true;
            checkBtn.disabled = false;
            guessInput.value = '';
            showMessage('Игра началась заново! Введи число от 1 до 10.');
        }

        function checkGuess() {
            if (!gameActive) return;
            const guess = parseInt(guessInput.value);
            if (isNaN(guess) || guess < 1 || guess > 10) {
                showMessage('❌ Введи число от 1 до 10!', true);
                return;
            }
            attempts++;
            if (guess === secretNumber) {
                winGame();
            } else if (guess < secretNumber) {
                showMessage(`📉 Загаданное число БОЛЬШЕ, чем ${guess}. Осталось ${3 - attempts} попыток.`);
                if (attempts >= 3) loseGame();
            } else {
                showMessage(`📈 Загаданное число МЕНЬШЕ, чем ${guess}. Осталось ${3 - attempts} попыток.`);
                if (attempts >= 3) loseGame();
            }
            guessInput.value = '';
        }

        async function buyHint() {
            if (!gameActive) {
                showMessage('Игра не активна. Начни новую игру!');
                return;
            }
            if (hintPurchased) {
                showMessage('Ты уже купил подсказку в этой игре!');
                return;
            }
            // Создаём инвойс на оплату 5 Telegram Stars
            const invoiceLink = await createStarsInvoice(5);
            if (!invoiceLink) return;
            // Отправляем инвойс через WebApp API
            tg.openInvoice(invoiceLink, (status) => {
                if (status === 'paid') {
                    // Деньги получены, можно дать подсказку
                    hintPurchased = true;
                    if (secretNumber % 2 === 0) {
                        showMessage(`💡 Подсказка: Загаданное число чётное!`);
                    } else {
                        showMessage(`💡 Подсказка: Загаданное число нечётное!`);
                    }
                } else {
                    showMessage('Оплата не прошла. Попробуй ещё раз.');
                }
            });
        }

        async function createStarsInvoice(amount) {
            // ВРЕМЕННЫЙ ЗАГЛУШКА: реально здесь ты должен вызвать backend твоего бота
            // в ответ на invoiceLink от Telegram Payments через предварительно созданный инвойс
            // через метод createInvoiceLink твоего бота с payload.
            // Инвойс: title, description, payload, currency ("XTR"), prices = [{ label: "Подсказка", amount: amount }]
            // Это должен делать backend-сервер твоего бота.
            // return invoiceLink от Telegram.
            console.log(`Запрос invoice для ${amount} XTR...`);
            return 'https://t.me/bot/soulfadegame?start=invoice_12345'; // Пример заглушки, реально invoice link приходит с бекенда после создания
        }

        checkBtn.addEventListener('click', checkGuess);
        resetBtn.addEventListener('click', resetGame);
        buyHintBtn.addEventListener('click', buyHint);
    </script>
</body>
</html>
