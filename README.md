<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>A Surprise for Riddhima</title>
    <script src="https://cdn.jsdelivr.net/npm/canvas-confetti@1.6.0/dist/confetti.browser.min.js"></script>
    <link href="https://fonts.googleapis.com/css2?family=Dancing+Script:wght@700&family=Quicksand:wght@400;600&display=swap" rel="stylesheet">
    <style>
        body {
            margin: 0;
            padding: 0;
            display: flex;
            justify-content: center;
            align-items: center;
            min-height: 100vh;
            font-family: 'Quicksand', sans-serif;
            background: #ffd1dc url('https://www.patternpictures.com/wp-content/uploads/small-pink-hearts-seamless-patternpictures-1912-1500x1000.png') repeat;
            background-size: 180px 120px; /* Adjust scale for subtlety */
            background-blend-mode: overlay;
            background-color: #ffd1dc; /* pastel pink base */
            overflow: hidden;
        }

        .card {
            background: rgba(255, 255, 255, 0.94); /* Slightly more opaque for better readability */
            padding: 45px 35px;
            border-radius: 24px;
            box-shadow: 0 12px 40px rgba(0,0,0,0.14);
            text-align: center;
            max-width: 440px;
            width: 90%;
            backdrop-filter: blur(4px); /* Optional soft glass effect */
            border: 1px solid rgba(255, 255, 255, 0.5);
        }

        h2 { 
            color: #d63384; 
            line-height: 1.45; 
            margin: 0 0 1.2rem 0;
        }
        
        .final-question {
            font-family: 'Dancing Script', cursive;
            color: #ff0000;
            font-size: 3rem;
            margin: 30px 0 25px;
        }

        .btn-container {
            display: flex;
            justify-content: center;
            gap: 24px;
            margin-top: 28px;
        }

        button {
            padding: 14px 32px;
            border: none;
            border-radius: 50px;
            cursor: pointer;
            font-weight: bold;
            font-size: 1.15rem;
            transition: all 0.22s;
        }

        .btn-yes { 
            background-color: #ff4d6d; 
            color: white; 
        }
        .btn-no { 
            background-color: #e9ecef; 
            color: #495057; 
        }

        button:hover { 
            transform: scale(1.08); 
            box-shadow: 0 6px 18px rgba(0,0,0,0.15);
        }

        button:active {
            transform: scale(0.98);
        }
    </style>
</head>
<body>

<div class="card">
    <div id="content">
        <h2>You know how much I love you, so here is a little surprise for you...</h2>
        <div class="btn-container">
            <button class="btn-yes" onclick="nextQuestion()">Next ❤️</button>
        </div>
    </div>
</div>

<script>
    let currentStep = 0;
    const questions = [
        "Are you ready for a few questions, Riddhima?",
        "Do you think we make the best team ever?",
        "Will you promise to always share your snacks with me?",
        "Do you know you're the prettiest girl in the world?",
        "Are you ready for the most important question?"
    ];

    const backupLines = [
        "Wait, really? Think again! 🥺",
        "Aisa karke mera dil mat todo... please? 💔",
        "You're breaking my heart! Try that 'Yes' button.",
        "I'll ask again... you know you want to say yes!",
        "Don't be mean! Click Yes! ❤️"
    ];

    function nextQuestion() {
        const content = document.getElementById('content');

        if (currentStep < questions.length) {
            content.innerHTML = `
                <h2>${questions[currentStep]}</h2>
                <div class="btn-container">
                    <button class="btn-yes" onclick="nextQuestion()">Yes!</button>
                    <button class="btn-no" onclick="wrongAnswer()">No</button>
                </div>
            `;
            currentStep++;
        } else {
            showFinalQuestion();
        }
    }

    function wrongAnswer() {
        const display = document.querySelector('#content h2');
        const randomLine = backupLines[Math.floor(Math.random() * backupLines.length)];
        display.innerText = randomLine;
    }

    function showFinalQuestion() {
        const content = document.getElementById('content');
        content.innerHTML = `
            <h2 class="final-question">Will You Be My Valentine?</h2>
            <div class="btn-container">
                <button class="btn-yes" onclick="celebrate()">Yes!</button>
                <button class="btn-no" onclick="heartbreak()">No</button>
            </div>
        `;
    }

    function heartbreak() {
        const content = document.getElementById('content');
        content.innerHTML = `
            <h2 style="color: #d63384;">Aisa karke mera dil mat todo...</h2>
            <h2 class="final-question">Will You Be My Valentine?</h2>
            <div class="btn-container">
                <button class="btn-yes" onclick="celebrate()">Yes!</button>
                <button class="btn-no" onclick="celebrate()">Yes (No is disabled now!)</button>
            </div>
        `;
    }

    function celebrate() {
        const content = document.getElementById('content');
        content.innerHTML = `
            <h2 style="font-size: 2.8rem; color: #ff4d6d; margin-bottom: 1rem;">YAY! ❤️</h2>
            <p style="font-size: 1.4rem; color: #333;">I love you, Riddhima!</p>
        `;
        confetti({
            particleCount: 200,
            spread: 90,
            origin: { y: 0.6 }
        });
    }
</script>
</body>
</html>
