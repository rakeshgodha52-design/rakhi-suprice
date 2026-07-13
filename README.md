<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <title>Happy Raksha Bandhan!</title>
    <style>
        body { margin: 0; background: #ffeef2; font-family: 'Arial', sans-serif; text-align: center; overflow-x: hidden; }
        .container { padding: 50px; }
        h1 { color: #d63384; }
        .heart { position: absolute; color: #ff4d6d; font-size: 20px; animation: float 4s linear infinite; }
        @keyframes float { 0% { transform: translateY(100vh); opacity: 1; } 100% { transform: translateY(-10vh); opacity: 0; } }
        .quote-box { background: white; padding: 20px; border-radius: 15px; margin: 20px auto; width: 80%; box-shadow: 0 4px 15px rgba(0,0,0,0.1); }
        button { padding: 10px 20px; font-size: 16px; cursor: pointer; background: #ff4d6d; color: white; border: none; border-radius: 5px; }
    </style>
</head>
<body>

<div class="container">
    <h1>Happy Raksha Bandhan! 💖</h1>
    <div class="quote-box" id="quote">"Our bond is like a superhero duo: I provide the chaos, and you provide the solution!"</div>
    <button onclick="changeQuote()">Next Funny Quote</button>

    <div class="quote-box">
        <h3>Game: How well do you know me?</h3>
        <p id="game-text">Is my favorite food pizza?</p>
        <button onclick="check(true)">Yes</button>
        <button onclick="check(false)">No</button>
    </div>
</div>

<script>
    // Floating Hearts
    setInterval(() => {
        let heart = document.createElement('div');
        heart.innerHTML = '❤️';
        heart.className = 'heart';
        heart.style.left = Math.random() * 100 + 'vw';
        document.body.appendChild(heart);
        setTimeout(() => heart.remove(), 4000);
    }, 500);

    // Quotes
    const quotes = ["I'm only nice to you because mom told me to.", "You're lucky to have a sibling as cool as me.", "I promise to protect you... mostly from your own bad decisions."];
    function changeQuote() { document.getElementById('quote').innerText = quotes[Math.floor(Math.random() * quotes.length)]; }

    // Simple Game
    function check(ans) { alert(ans ? "Correct! You know me too well! 🧠" : "Wrong! Time to learn more about your favorite sibling. 😉"); }
</script>

</body>
</html>
