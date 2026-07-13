<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Raksha Bandhan Surprise</title>
    <script src="https://cdn.jsdelivr.net/npm/canvas-confetti@1.6.0/dist/confetti.browser.min.js"></script>
    <link href="https://fonts.googleapis.com/css2?family=Dancing+Script:wght@700&family=Poppins:wght@300;400&display=swap" rel="stylesheet">
    <style>
        body { margin: 0; background: linear-gradient(135deg, #ff9a9e 0%, #fad0c4 100%); font-family: 'Poppins', sans-serif; display: flex; justify-content: center; align-items: center; min-height: 100vh; overflow: hidden; text-align: center; }
        .card { background: white; padding: 40px; border-radius: 30px; box-shadow: 0 20px 50px rgba(0,0,0,0.2); width: 90%; max-width: 450px; z-index: 10; }
        h1 { font-family: 'Dancing Script', cursive; color: #d63384; font-size: 3rem; }
        .quote { font-style: italic; color: #555; margin: 20px 0; min-height: 60px; }
        button { background: #d63384; color: white; border: none; padding: 15px 30px; border-radius: 50px; font-weight: bold; cursor: pointer; transition: 0.3s; margin: 10px; box-shadow: 0 5px 15px rgba(214, 51, 132, 0.3); }
        button:hover { transform: translateY(-5px); background: #b82563; }
        .heart { position: absolute; font-size: 24px; animation: floatUp 5s linear infinite; pointer-events: none; }
        @keyframes floatUp { 0% { transform: translateY(100vh); opacity: 1; } 100% { transform: translateY(-10vh); opacity: 0; } }
    </style>
</head>
<body>

<div class="card">
    <h1>Happy Raksha Bandhan! 💖</h1>
    <p id="quote" class="quote">"Thanks for being the best sibling I could ask for (even when you're annoying)!"</p>
    <button onclick="revealGift()">🎁 Reveal My Surprise</button>
    <br>
    <button onclick="changeQuote()" style="background:#5a5a5a;">New Quote</button>
</div>

<script>
    // Confetti Effect
    function revealGift() {
        confetti({ particleCount: 200, spread: 70, origin: { y: 0.6 } });
        alert("Surprise! You are the best sister in the world! 🌟");
    }

    // Dynamic Quotes
    const quotes = ["I'm only nice to you because mom told me to.", "You're lucky to have a sibling as cool as me.", "We are like Tom & Jerry – fighting, but incomplete without each other.", "Thanks for always taking the blame for me!"];
    function changeQuote() { document.getElementById('quote').innerText = quotes[Math.floor(Math.random() * quotes.length)]; }

    // Floating Hearts
    function createHeart() {
        const h = document.createElement('div');
        h.innerHTML = '❤️';
        h.className = 'heart';
        h.style.left = Math.random() * 100 + 'vw';
        h.style.animationDuration = (Math.random() * 3 + 3) + 's';
        document.body.appendChild(h);
        setTimeout(() => h.remove(), 6000);
    }
    setInterval(createHeart, 800);
</script>

</body>
</html>
