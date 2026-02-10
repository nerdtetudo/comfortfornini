# comfortfornini
for my only love
[mylovenini.txt](https://github.com/user-attachments/files/25207301/mylovenini.txt)
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>For When You Have a Bad Day</title>
    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }

        body {
            min-height: 100vh;
            display: flex;
            flex-direction: column;
            justify-content: center;
            align-items: center;
            background: linear-gradient(135deg, #1a237e 0%, #3949ab 40%, #5c6bc0 100%);
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
            overflow: hidden;
            position: relative;
            cursor: default;
            user-select: none;
        }

        /* Floating background elements */
        .bg-element {
            position: fixed;
            font-size: 25px;
            animation: floatBg 8s ease-in-out infinite;
            opacity: 0.5;
            pointer-events: none;
            z-index: 1;
        }

        @keyframes floatBg {
            0%, 100% { transform: translateY(0) rotate(0deg); }
            50% { transform: translateY(-25px) rotate(10deg); }
        }

        /* Character images in background */
        .char-bg {
            position: fixed;
            width: 60px;
            height: 60px;
            object-fit: contain;
            opacity: 0.4;
            animation: gentleFloat 4s ease-in-out infinite;
            z-index: 2;
            pointer-events: none;
        }

        .char-1 { top: 10%; left: 5%; animation-delay: 0s; }
        .char-2 { top: 15%; right: 5%; animation-delay: 0.5s; }
        .char-3 { bottom: 15%; left: 8%; animation-delay: 1s; }
        .char-4 { bottom: 20%; right: 8%; animation-delay: 1.5s; }
        .char-5 { top: 50%; left: 3%; animation-delay: 0.8s; transform: translateY(-50%); }

        @keyframes gentleFloat {
            0%, 100% { transform: translateY(0) rotate(-3deg); }
            50% { transform: translateY(-12px) rotate(3deg); }
        }

        /* Main container */
        .container {
            display: flex;
            flex-direction: column;
            align-items: center;
            justify-content: center;
            z-index: 10;
            position: relative;
        }

        /* Big Heart Button */
        .big-heart-btn {
            background: linear-gradient(135deg, #ff6b9d, #ff8fab);
            border: none;
            cursor: pointer;
            padding: 0;
            display: flex;
            flex-direction: column;
            align-items: center;
            justify-content: center;
            box-shadow: 0 15px 40px rgba(255, 107, 157, 0.4);
            transition: all 0.3s ease;
            animation: heartbeatMain 1.5s ease-in-out infinite;
            position: relative;
            z-index: 10;
        }

        .big-heart-btn:hover {
            transform: scale(1.08);
            box-shadow: 0 20px 50px rgba(255, 107, 157, 0.5);
        }

        .big-heart-btn:active {
            transform: scale(0.95);
        }

        @keyframes heartbeatMain {
            0%, 100% { transform: scale(1); }
            50% { transform: scale(1.05); }
        }

        .heart-shape {
            width: 220px;
            height: 200px;
            display: flex;
            align-items: center;
            justify-content: center;
            position: relative;
        }

        .heart-emoji {
            font-size: 100px;
            filter: drop-shadow(0 5px 15px rgba(255, 105, 180, 0.5));
        }

        .heart-text {
            position: absolute;
            color: white;
            font-size: 16px;
            font-weight: bold;
            text-shadow: 1px 1px 3px rgba(0,0,0,0.2);
            text-align: center;
            padding: 0 20px;
            max-width: 180px;
            line-height: 1.3;
        }

        /* Heart-shaped Message popup */
        .message-popup {
            position: fixed;
            top: 50%;
            left: 50%;
            transform: translate(-50%, -50%);
            width: 380px;
            height: 380px;
            z-index: 100;
            opacity: 0;
            pointer-events: none;
            transition: opacity 0.4s ease;
            cursor: pointer;
        }

        .message-popup.show {
            opacity: 1;
            pointer-events: auto;
        }

        .message-popup svg {
            width: 100%;
            height: 100%;
            filter: drop-shadow(0 10px 30px rgba(0, 0, 0, 0.2));
        }

        .message-content {
            position: absolute;
            top: 50%;
            left: 50%;
            transform: translate(-50%, -50%);
            text-align: center;
            width: 240px;
            pointer-events: none;
        }

        .message-content h2 {
            color: #e84a5f;
            font-size: 20px;
            line-height: 1.4;
            font-weight: 600;
        }

        /* Popup star animation */
        .popup-star {
            position: fixed;
            font-size: 80px;
            opacity: 0;
            pointer-events: none;
            z-index: 101;
            filter: drop-shadow(0 0 20px rgba(255, 223, 0, 0.8));
            animation: starPop 1.5s ease-out forwards;
        }

        @keyframes starPop {
            0% { opacity: 0; transform: scale(0) rotate(0deg); }
            50% { opacity: 1; transform: scale(1.2) rotate(180deg); }
            100% { opacity: 0; transform: scale(1.5) rotate(360deg); }
        }

        /* Pop effect for heart */
        .pop-effect {
            position: fixed;
            font-size: 40px;
            pointer-events: none;
            z-index: 50;
            animation: popFloat 1s ease-out forwards;
        }

        @keyframes popFloat {
            0% { opacity: 1; transform: translateY(0) scale(1); }
            100% { opacity: 0; transform: translateY(-80px) scale(1.5); }
        }

        /* Instruction text */
        .instruction {
            margin-top: 40px;
            color: #b0a0d0;
            font-size: 14px;
            text-align: center;
            z-index: 10;
        }

        /* Responsive */
        @media (max-width: 480px) {
            .heart-shape {
                width: 180px;
                height: 160px;
            }
            .heart-emoji {
                font-size: 70px;
            }
            .heart-text {
                font-size: 13px;
            }
            .char-bg {
                width: 45px;
                height: 45px;
            }
            .message-popup {
                width: 300px;
                height: 300px;
            }
            .message-content {
                width: 180px;
            }
            .message-content h2 {
                font-size: 16px;
            }
        }
    </style>
</head>
<body>
    <!-- Background images -->
    <img src="uploads/image.png" alt="Character" class="char-bg char-1">
    <img src="uploads/image_20260210_093611_1.png" alt="Character" class="char-bg char-2">
    <img src="uploads/image_20260210_093612_1.png" alt="Character" class="char-bg char-3">
    <img src="uploads/image_20260210_093612_2.png" alt="Character" class="char-bg char-4">
    <img src="uploads/image_20260210_093744_1.png" alt="Character" class="char-bg char-5">

    <!-- Floating background elements container -->
    <div id="bg-container"></div>

    <div class="container">
        <button class="big-heart-btn" id="heartBtn">
            <div class="heart-shape">
                <span class="heart-emoji">💕</span>
                <span class="heart-text">press whenever you have a bad day</span>
            </div>
        </button>
        
        <p class="instruction">tap the heart whenever you need some love</p>
    </div>

    <!-- Heart-shaped Message Popup -->
    <div class="message-popup" id="messagePopup" onclick="closePopup()">
        <svg viewBox="0 0 200 200" xmlns="http://www.w3.org/2000/svg">
            <defs>
                <linearGradient id="heartGradient" x1="0%" y1="0%" x2="100%" y2="100%">
                    <stop offset="0%" style="stop-color:#fff5f7"/>
                    <stop offset="100%" style="stop-color:#ffe4e9"/>
                </linearGradient>
            </defs>
            <path d="M100 185 C 100 185 10 115 10 60 C 10 20 50 5 100 45 C 150 5 190 20 190 60 C 190 115 100 185 100 185 Z" 
                  fill="url(#heartGradient)" stroke="#ffcdd2" stroke-width="2"/>
        </svg>
        <div class="message-content">
            <h2 id="messageText"></h2>
        </div>
    </div>

    <script>
        const messages = [
            "i love you sm princess",
            "you are my favorite star!💫",
            "you n me always forever",
            "its going to be okay, dont worry🩵",
            "you're not alone :)",
            "you are young, you have the right to be happy",
            "i'd choose you again and again",
            "i will bug🐞 you in every universe",
            "you still have soo much time",
            "you can be everything, and you will",
            "healing takes time, and you have plenty of it",
            "you went through so much, and yet somehow, you made it out..you'll do it again",
            "be patient with yourself, you deserve kindness",
            "im forever grateful to have you by my side"
        ];

        let currentIndex = 0;
        let isAnimating = false;

        // Create background elements
        function createBackgroundElements() {
            const container = document.getElementById('bg-container');
            const bgElements = ['⭐', '✨', '💫', '🩵', '💚', '💗', '💖', '💙'];
            
            // Create floating elements
            for (let i = 0; i < 20; i++) {
                const element = document.createElement('div');
                element.className = 'bg-element';
                element.innerHTML = bgElements[Math.floor(Math.random() * bgElements.length)];
                element.style.left = Math.random() * 95 + '%';
                element.style.top = Math.random() * 90 + '%';
                element.style.animationDelay = Math.random() * 8 + 's';
                element.style.fontSize = (Math.random() * 15 + 18) + 'px';
                container.appendChild(element);
            }
        }

        // Show random message
        function showMessage() {
            if (isAnimating) return;
            isAnimating = true;
            
            const message = messages[currentIndex];
            currentIndex = (currentIndex + 1) % messages.length;
            
            const popup = document.getElementById('messagePopup');
            const messageText = document.getElementById('messageText');
            
            // Extract message and check for star
            let displayText = message;
            if (message.includes('💫')) {
                displayText = message.replace('💫', '');
                showPopupStar();
            }
            
            messageText.textContent = displayText;
            popup.classList.add('show');
            
            // Create pop effects
            createPopEffects();
        }

        // Show popup star
        function showPopupStar() {
            const star = document.createElement('div');
            star.className = 'popup-star';
            star.innerHTML = '💫';
            star.style.left = '50%';
            star.style.top = '25%';
            star.style.transform = 'translate(-50%, -50%)';
            document.body.appendChild(star);
            
            setTimeout(() => star.remove(), 1500);
        }

        // Create pop effects around heart
        function createPopEffects() {
            const btn = document.getElementById('heartBtn');
            const rect = btn.getBoundingClientRect();
            const centerX = rect.left + rect.width / 2;
            const centerY = rect.top + rect.height / 2;
            const hearts = ['💕', '💗', '💖', '💓', '💝', '❤️'];
            
            for (let i = 0; i < 8; i++) {
                setTimeout(() => {
                    const pop = document.createElement('div');
                    pop.className = 'pop-effect';
                    pop.innerHTML = hearts[Math.floor(Math.random() * hearts.length)];
                    pop.style.left = (centerX + (Math.random() - 0.5) * 150) + 'px';
                    pop.style.top = (centerY + (Math.random() - 0.5) * 100) + 'px';
                    document.body.appendChild(pop);
                    
                    setTimeout(() => pop.remove(), 1000);
                }, i * 50);
            }
        }

        // Close popup
        function closePopup() {
            const popup = document.getElementById('messagePopup');
            popup.classList.remove('show');
            isAnimating = false;
        }

        // Event listeners
        document.getElementById('heartBtn').addEventListener('click', showMessage);

        // Initialize
        createBackgroundElements();
    </script>
</body>
</html>
