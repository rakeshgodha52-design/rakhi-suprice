# rakhi-suprice
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Happy Raksha Bandhan 💖</title>
<style>
    body{
        margin:0;
        overflow:hidden;
        font-family: 'Segoe UI', sans-serif;
        background: linear-gradient(135deg,#ff9ec4,#ffd6e8,#fff3b0);
        text-align:center;
        color:#fff;
    }

    .container{
        position:relative;
        z-index:2;
        padding-top:70px;
    }

    h1{
        font-size:3rem;
        text-shadow:2px 2px 10px rgba(0,0,0,0.2);
    }

    .card{
        background:rgba(255,255,255,0.2);
        backdrop-filter: blur(10px);
        border-radius:20px;
        padding:20px;
        margin:20px auto;
        width:90%;
        max-width:500px;
        box-shadow:0 10px 30px rgba(0,0,0,0.15);
    }

    button{
        padding:12px 20px;
        border:none;
        border-radius:30px;
        background:#ff4d88;
        color:white;
        font-size:1rem;
        cursor:pointer;
        margin:10px;
    }

    button:hover{
        transform:scale(1.05);
    }

    .heart{
        position:absolute;
        color:#ff2d75;
        animation: float 6s linear infinite;
        user-select:none;
    }

    @keyframes float{
        from{
            transform:translateY(100vh) scale(0.5);
            opacity:1;
        }
        to{
            transform:translateY(-10vh) scale(1.5);
            opacity:0;
        }
    }

    #gameArea{
        margin-top:15px;
    }

    .rakhi{
        font-size:3rem;
        cursor:pointer;
        display:inline-block;
        transition: transform .2s;
    }

    .rakhi:hover{
        transform:scale(1.2);
    }

    footer{
        position:fixed;
        bottom:10px;
        width:100%;
        color:white;
        z-index:2;
    }
</style>
</head>
<body>

<div class="container">
    <h1>🌸 Happy Raksha Bandhan 🌸</h1>

    <div class="card">
        <h2>For My Amazing Sister 💕</h2>
        <p id="quote">A sister is part best friend, part superhero, and part professional troublemaker! 😆</p>
        <button onclick="newQuote()">Show Another Cute Quote</button>
    </div>

    <div class="card">
        <h2>🎁 Funny Surprise</h2>
        <button onclick="surprise()">Click Me</button>
        <p id="surpriseText"></p>
    </div>

    <div class="card">
        <h2>🎮 Catch the Rakhi Game</h2>
        <p>Tap the rakhi as many times as you can!</p>
        <div id="gameArea">
            <span class="rakhi" onclick="score++ ; updateScore(); moveRakhi()" id="rakhi">🪢</span>
        </div>
        <h3>Score: <span id="score">0</span></h3>
    </div>
</div>

<footer>Made with ❤️ by your brother</footer>

<script>
const quotes = [
    "Sisters: because parents needed a witness for your childhood.",
    "You annoy me the most, and I love you the most. Happy Raksha Bandhan! 💖",
    "A sister is a forever friend wrapped in endless memories. 🌸",
    "Thanks for stealing my snacks and still being my favorite human. 😜",
    "No matter how much we fight, I'll always be there for you. ❤️"
];

function newQuote(){
    document.getElementById('quote').innerText =
        quotes[Math.floor(Math.random()*quotes.length)];
}

function surprise(){
    const msgs = [
        "You unlocked: Best Sister Award 🏆",
        "Error 404: A better sister was not found! 😂",
        "Warning: Excessive cuteness detected! 💕",
        "Congratulations! You get lifetime free brother support. 🤝"
    ];
    document.getElementById('surpriseText').innerText =
        msgs[Math.floor(Math.random()*msgs.length)];
}

for(let i=0;i<40;i++){
    const heart=document.createElement('div');
    heart.className='heart';
    heart.innerHTML='❤';
    heart.style.left=Math.random()*100+'vw';
    heart.style.fontSize=(15+Math.random()*30)+'px';
    heart.style.animationDuration=(3+Math.random()*5)+'s';
    heart.style.animationDelay=Math.random()*5+'s';
    document.body.appendChild(heart);
}

let score = 0;

function updateScore(){
    document.getElementById('score').innerText = score;
}

function moveRakhi(){
    const rakhi = document.getElementById('rakhi');
    rakhi.style.position='relative';
    rakhi.style.left=(Math.random()*200-100)+'px';
    rakhi.style.top=(Math.random()*120-60)+'px';
}
</script>

</body>
</html>
