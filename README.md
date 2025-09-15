<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Team Connect - Memory Matching Ice Breaker</title>
    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }

        body {
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
            background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
            min-height: 100vh;
            display: flex;
            flex-direction: column;
            align-items: center;
            padding: 20px;
            color: white;
        }

        .header {
            text-align: center;
            margin-bottom: 30px;
        }

        .header h1 {
            font-size: 2.5rem;
            margin-bottom: 10px;
            text-shadow: 2px 2px 4px rgba(0,0,0,0.3);
        }

        .header p {
            font-size: 1.1rem;
            opacity: 0.9;
        }

        .game-stats {
            display: flex;
            gap: 30px;
            margin-bottom: 30px;
            background: rgba(255,255,255,0.1);
            padding: 15px 30px;
            border-radius: 15px;
            backdrop-filter: blur(10px);
        }

        .stat {
            text-align: center;
        }

        .stat-number {
            font-size: 1.8rem;
            font-weight: bold;
            display: block;
        }

        .stat-label {
            font-size: 0.9rem;
            opacity: 0.8;
        }

        .game-board {
            display: grid;
            grid-template-columns: repeat(4, 1fr);
            gap: 15px;
            max-width: 600px;
            margin-bottom: 30px;
        }

        .card {
            width: 120px;
            height: 120px;
            background: linear-gradient(145deg, #ffffff, #f0f0f0);
            border-radius: 15px;
            display: flex;
            align-items: center;
            justify-content: center;
            cursor: pointer;
            transition: all 0.3s ease;
            box-shadow: 0 8px 16px rgba(0,0,0,0.1);
            position: relative;
            transform-style: preserve-3d;
        }

        .card:hover {
            transform: translateY(-5px);
            box-shadow: 0 12px 24px rgba(0,0,0,0.2);
        }

        .card.flipped {
            transform: rotateY(180deg);
        }

        .card.matched {
            background: linear-gradient(145deg, #4CAF50, #45a049);
            transform: scale(0.95);
        }

        .card-front, .card-back {
            position: absolute;
            width: 100%;
            height: 100%;
            backface-visibility: hidden;
            display: flex;
            align-items: center;
            justify-content: center;
            border-radius: 15px;
        }

        .card-back {
            transform: rotateY(180deg);
            background: linear-gradient(145deg, #667eea, #764ba2);
        }

        .card-emoji {
            font-size: 3rem;
        }

        .card-question {
            background: linear-gradient(145deg, #FF6B6B, #4ECDC4);
            color: white;
            font-size: 2rem;
        }

        .question-modal {
            position: fixed;
            top: 0;
            left: 0;
            width: 100%;
            height: 100%;
            background: rgba(0,0,0,0.8);
            display: none;
            align-items: center;
            justify-content: center;
            z-index: 1000;
        }

        .question-content {
            background: white;
            color: #333;
            padding: 40px;
            border-radius: 20px;
            max-width: 500px;
            text-align: center;
            box-shadow: 0 20px 40px rgba(0,0,0,0.3);
        }

        .question-content h3 {
            color: #667eea;
            margin-bottom: 20px;
            font-size: 1.5rem;
        }

        .question-content p {
            font-size: 1.2rem;
            line-height: 1.6;
            margin-bottom: 30px;
        }

        .close-btn {
            background: linear-gradient(145deg, #667eea, #764ba2);
            color: white;
            border: none;
            padding: 12px 30px;
            border-radius: 25px;
            font-size: 1rem;
            cursor: pointer;
            transition: all 0.3s ease;
        }

        .close-btn:hover {
            transform: translateY(-2px);
            box-shadow: 0 5px 15px rgba(0,0,0,0.2);
        }

        .reset-btn {
            background: linear-gradient(145deg, #FF6B6B, #FF8E53);
            color: white;
            border: none;
            padding: 15px 30px;
            border-radius: 25px;
            font-size: 1.1rem;
            cursor: pointer;
            transition: all 0.3s ease;
            margin-top: 20px;
        }

        .reset-btn:hover {
            transform: translateY(-2px);
            box-shadow: 0 5px 15px rgba(0,0,0,0.2);
        }

        .win-message {
            text-align: center;
            font-size: 1.5rem;
            margin-top: 20px;
            padding: 20px;
            background: rgba(255,255,255,0.1);
            border-radius: 15px;
            backdrop-filter: blur(10px);
            display: none;
        }

        @media (max-width: 768px) {
            .game-board {
                grid-template-columns: repeat(3, 1fr);
                gap: 10px;
            }
            
            .card {
                width: 90px;
                height: 90px;
            }
            
            .card-emoji {
                font-size: 2rem;
            }
            
            .header h1 {
                font-size: 2rem;
            }
            
            .game-stats {
                gap: 20px;
                padding: 10px 20px;
            }
        }
    </style>
</head>
<body>
    <div class="header">
        <h1>🎯 Team Connect</h1>
        <p>Memory matching ice breaker game - Find pairs and spark conversations!</p>
    </div>

    <div class="game-stats">
        <div class="stat">
            <span class="stat-number" id="moves">0</span>
            <span class="stat-label">Moves</span>
        </div>
        <div class="stat">
            <span class="stat-number" id="matches">0</span>
            <span class="stat-label">Matches</span>
        </div>
        <div class="stat">
            <span class="stat-number" id="timer">00:00</span>
            <span class="stat-label">Time</span>
        </div>
    </div>

    <div class="game-board" id="gameBoard"></div>

    <div class="win-message" id="winMessage">
        <h2>🎉 Congratulations!</h2>
        <p>You've completed the Team Connect game! Great job breaking the ice!</p>
    </div>

    <button class="reset-btn" onclick="resetGame()">🔄 New Game</button>

    <div class="question-modal" id="questionModal">
        <div class="question-content">
            <h3>💬 Ice Breaker Question</h3>
            <p id="questionText"></p>
            <button class="close-btn" onclick="closeQuestion()">Continue Playing</button>
        </div>
    </div>

    <script>
        const emojis = ['🚀', '💡', '🎯', '⭐', '🌟', '🔥'];
        const questions = [
            "What emoji best describes your morning?",
            "What's a work skill you're proud of developing?",
            "If you could have any superpower at work, what would it be?",
            "What's your favorite way to celebrate small wins?",
            "What's one thing that always makes you smile during the workday?",
            "If your job was a movie genre, what would it be?",
            "What's the best piece of advice you've received recently?",
            "What's your go-to productivity hack?",
            "If you could learn any new skill instantly, what would it be?",
            "What's something you're looking forward to this week?"
        ];

        let cards = [];
        let flippedCards = [];
        let matchedPairs = 0;
        let moves = 0;
        let startTime = null;
        let timerInterval = null;

        function initGame() {
            // Create pairs of emojis
            const gameEmojis = [...emojis, ...emojis];
            
            // Shuffle the array
            for (let i = gameEmojis.length - 1; i > 0; i--) {
                const j = Math.floor(Math.random() * (i + 1));
                [gameEmojis[i], gameEmojis[j]] = [gameEmojis[j], gameEmojis[i]];
            }

            // Create cards
            cards = gameEmojis.map((emoji, index) => ({
                id: index,
                emoji: emoji,
                isFlipped: false,
                isMatched: false
            }));

            renderBoard();
            resetStats();
        }

        function renderBoard() {
            const board = document.getElementById('gameBoard');
            board.innerHTML = '';

            cards.forEach(card => {
                const cardElement = document.createElement('div');
                cardElement.className = 'card';
                cardElement.onclick = () => flipCard(card.id);

                if (card.isFlipped || card.isMatched) {
                    cardElement.classList.add('flipped');
                }
                if (card.isMatched) {
                    cardElement.classList.add('matched');
                }

                cardElement.innerHTML = `
                    <div class="card-front card-question">?</div>
                    <div class="card-back">
                        <span class="card-emoji">${card.emoji}</span>
                    </div>
                `;

                board.appendChild(cardElement);
            });
        }

        function flipCard(cardId) {
            if (flippedCards.length >= 2) return;
            
            const card = cards[cardId];
            if (card.isFlipped || card.isMatched) return;

            if (!startTime) {
                startTime = Date.now();
                startTimer();
            }

            card.isFlipped = true;
            flippedCards.push(card);
            renderBoard();

            if (flippedCards.length === 2) {
                moves++;
                document.getElementById('moves').textContent = moves;
                
                setTimeout(() => {
                    checkMatch();
                }, 1000);
            }
        }

        function checkMatch() {
            const [card1, card2] = flippedCards;

            if (card1.emoji === card2.emoji) {
                // Match found!
                card1.isMatched = true;
                card2.isMatched = true;
                matchedPairs++;
                
                document.getElementById('matches').textContent = matchedPairs;
                
                // Show random question
                showQuestion();
                
                // Check if game is complete
                if (matchedPairs === emojis.length) {
                    setTimeout(() => {
                        endGame();
                    }, 1000);
                }
            } else {
                // No match
                card1.isFlipped = false;
                card2.isFlipped = false;
            }

            flippedCards = [];
            renderBoard();
        }

        function showQuestion() {
            const randomQuestion = questions[Math.floor(Math.random() * questions.length)];
            document.getElementById('questionText').textContent = randomQuestion;
            document.getElementById('questionModal').style.display = 'flex';
        }

        function closeQuestion() {
            document.getElementById('questionModal').style.display = 'none';
        }

        function startTimer() {
            timerInterval = setInterval(() => {
                const elapsed = Math.floor((Date.now() - startTime) / 1000);
                const minutes = Math.floor(elapsed / 60).toString().padStart(2, '0');
                const seconds = (elapsed % 60).toString().padStart(2, '0');
                document.getElementById('timer').textContent = `${minutes}:${seconds}`;
            }, 1000);
        }

        function endGame() {
            clearInterval(timerInterval);
            document.getElementById('winMessage').style.display = 'block';
        }

        function resetStats() {
            moves = 0;
            matchedPairs = 0;
            startTime = null;
            flippedCards = [];
            
            document.getElementById('moves').textContent = '0';
            document.getElementById('matches').textContent = '0';
            document.getElementById('timer').textContent = '00:00';
            document.getElementById('winMessage').style.display = 'none';
            
            if (timerInterval) {
                clearInterval(timerInterval);
                timerInterval = null;
            }
        }

        function resetGame() {
            resetStats();
            initGame();
        }

        // Initialize the game when page loads
        initGame();
    </script>
<script>(function(){function c(){var b=a.contentDocument||a.contentWindow.document;if(b){var d=b.createElement('script');d.innerHTML="window.__CF$cv$params={r:'97ee5482149ab7f7',t:'MTc1NzgzNjYxMS4wMDAwMDA='};var a=document.createElement('script');a.nonce='';a.src='/cdn-cgi/challenge-platform/scripts/jsd/main.js';document.getElementsByTagName('head')[0].appendChild(a);";b.getElementsByTagName('head')[0].appendChild(d)}}if(document.body){var a=document.createElement('iframe');a.height=1;a.width=1;a.style.position='absolute';a.style.top=0;a.style.left=0;a.style.border='none';a.style.visibility='hidden';document.body.appendChild(a);if('loading'!==document.readyState)c();else if(window.addEventListener)document.addEventListener('DOMContentLoaded',c);else{var e=document.onreadystatechange||function(){};document.onreadystatechange=function(b){e(b);'loading'!==document.readyState&&(document.onreadystatechange=e,c())}}}})();</script></body>
</html>
# mind-builder-game
