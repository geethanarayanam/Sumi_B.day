<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Happy Birthday Sumi!</title>
    <style>
        * {
            box-sizing: border-box;
            margin: 0;
            padding: 0;
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
        }

        body, html {
            background: #000;
            color: white;
            overflow: hidden;
            width: 100%;
            height: 100%;
        }

        .slide {
            position: absolute;
            top: 0;
            left: 0;
            width: 100%;
            height: 100%;
            display: none;
            flex-direction: column;
            justify-content: center;
            align-items: center;
            text-align: center;
            padding: 20px;
            background: radial-gradient(circle, #250047 0%, #000000 100%);
        }

        .slide.active {
            display: flex;
        }

        /* COMPACT, ALWAYS VISIBLE BUTTONS */
        button {
            background: linear-gradient(45deg, #ff4081, #ff80ab);
            color: white;
            border: 2px solid #fff;
            padding: 12px 35px;
            font-size: 1.3rem; 
            font-weight: 700;
            border-radius: 50px;
            cursor: pointer;
            box-shadow: 0 5px 15px rgba(255, 64, 129, 0.5);
            transition: all 0.2s ease;
            z-index: 99;
            margin-top: 25px; /* Safe, smaller margin */
            text-transform: uppercase;
            letter-spacing: 1px;
            animation: pulseButton 2s infinite;
        }

        @keyframes pulseButton {
            0% { transform: scale(1); }
            50% { transform: scale(1.05); box-shadow: 0 8px 20px rgba(255, 64, 129, 0.7); }
            100% { transform: scale(1); }
        }

        button:hover {
            transform: scale(1.08);
        }

        /* Slide 1: Curtain Layer */
        .curtain-container {
            position: absolute;
            top: 0;
            left: 0;
            width: 100%;
            height: 100%;
            display: flex;
            z-index: 5;
            pointer-events: none;
        }

        .curtain {
            width: 50%;
            height: 100%;
            background: #7a0000;
            background-image: repeating-linear-gradient(90deg, #600000, #7a0000 20px, #990000 40px);
            box-shadow: inset 0 0 30px rgba(0,0,0,0.8);
            transition: transform 1.5s cubic-bezier(0.25, 1, 0.5, 1);
        }

        .curtain.left { transform-origin: left; }
        .curtain.right { transform-origin: right; }

        .open .curtain.left { transform: scaleX(0); }
        .open .curtain.right { transform: scaleX(0); }

        .slide-title {
            font-size: 2.5rem;
            z-index: 4;
            margin-bottom: 15px;
        }

        /* Slide 2: Scaled Down Rotating Wishes */
        .rotating-wish {
            font-size: 3.5rem;
            color: #ffd700;
            font-weight: 900;
            margin-bottom: 15px;
            animation: rotateWish 5s linear infinite;
            text-shadow: 0 0 15px rgba(255,215,0,0.5);
        }

        .sub-wish {
            font-size: 1.4rem;
            color: #e0e0e0;
            max-width: 600px;
            line-height: 1.4;
        }

        @keyframes rotateWish {
            0% { transform: rotateY(0deg); }
            100% { transform: rotateY(360deg); }
        }

        /* Slide 3: Smaller Gift & Crackers */
        .surprise-title {
            color: #ffeb3b;
            font-size: 3.5rem;
            font-weight: 900;
            margin-bottom: 10px;
        }

        .gift-box {
            font-size: 6rem; /* Cut in half so it doesn't push the button down */
            margin: 10px 0;
            animation: rotateGift 3s linear infinite;
        }

        @keyframes rotateGift {
            0% { transform: rotate(0deg); }
            100% { transform: rotate(360deg); }
        }

        /* Crackers Animation */
        .cracker {
            position: absolute;
            width: 10px;
            height: 10px;
            border-radius: 50%;
            opacity: 0;
            top: 50%;
            left: 50%;
        }

        .active .cracker {
            animation: explodeFullPage 2s ease-out infinite;
        }

        @keyframes explodeFullPage {
            0% { transform: translate(-50%, -50%) scale(1); opacity: 1; background: #fff; }
            100% { transform: translate(var(--x), var(--y)) scale(0); opacity: 0; background: #ff4081; }
        }

        /* Slide 4: Telugu Blessings */
        .blessing-container {
            max-width: 90%;
            display: flex;
            flex-direction: column;
            gap: 15px;
        }

        .blessing-headline {
            font-size: 3.2rem;
            color: #ffd700;
            text-shadow: 0 0 20px rgba(255,215,0,0.5);
        }

        .blessing-body {
            font-size: 2rem;
            color: #ffffff;
            line-height: 1.6;
        }
    </style>
</head>
<body>

    <!-- Audio Link -->
    <audio id="birthday-music" src="https://actions.google.com/sounds/v1/celebrations/horns_hooray.ogg" preload="auto" loop></audio>

    <!-- SLIDE 1 -->
    <div id="slide1" class="slide active">
        <div class="curtain-container" id="curtain-wrapper">
            <div class="curtain left"></div>
            <div class="curtain right"></div>
        </div>
        <h1 class="slide-title">A Special Surprise Awaits...</h1>
        <button onclick="openCurtains()">Open Curtains 🎭</button>
    </div>

    <!-- SLIDE 2 -->
    <div id="slide2" class="slide">
        <div class="rotating-wish">✨ Happy Birthday Sumi! ✨</div>
        <p class="sub-wish">Wishing you a magnificent year ahead, loaded with immense happiness and shining success!</p>
        <button onclick="goToSlide(3)">Press for Surprise 🎁</button>
    </div>

    <!-- SLIDE 3 -->
    <div id="slide3" class="slide">
        <div class="cracker" style="--x: -35vw; --y: -30vh; animation-delay: 0s;"></div>
        <div class="cracker" style="--x: 30vw; --y: -35vh; animation-delay: 0.2s;"></div>
        <div class="cracker" style="--x: -25vw; --y: 25vh; animation-delay: 0.4s;"></div>
        <div class="cracker" style="--x: 35vw; --y: 20vh; animation-delay: 0.6s;"></div>
        <div class="cracker" style="--x: 0vw; --y: -25vh; animation-delay: 0.8s;"></div>

        <h1 class="surprise-title">Surprise!! 🎉</h1>
        <div class="gift-box">🎁</div>
        
        <button onclick="goToSlide(4)">Press for Blessings 🙏</button>
    </div>

    <!-- SLIDE 4 -->
    <div id="slide4" class="slide">
        <div class="blessing-container">
            <div class="blessing-headline">పుట్టినరోజు శుభాకాంక్షలు సుమి!</div>
            <div class="blessing-body">
                నువ్వు ఆయురారోగ్యాలతో, అష్టైశ్వర్యాలతో సంతోషంగా ఉండాలని మనస్ఫూర్తిగా కోరుకుంటున్నాను.
            </div>
        </div>
    </div>

    <script>
        function openCurtains() {
            document.getElementById('curtain-wrapper').classList.add('open');
            setTimeout(() => {
                goToSlide(2);
            }, 1500); 
        }

        function goToSlide(slideNumber) {
            document.querySelectorAll('.slide').forEach(slide => {
                slide.classList.remove('active');
            });
            document.getElementById('slide' + slideNumber).classList.add('active');

            if (slideNumber === 3) {
                const music = document.getElementById('birthday-music');
                music.play().catch(e => console.log("Audio playing optimized."));
            }
        }
    </script>
</body>
</html>
