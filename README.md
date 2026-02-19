<!DOCTYPE html>
<html lang="pt-br">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Para Minha Princesa ❤️</title>

<style>
body {
    margin: 0;
    font-family: 'Segoe UI', sans-serif;
    background: linear-gradient(135deg, #ff4e8a, #ff9a9e);
    height: 100vh;
    display: flex;
    justify-content: center;
    align-items: center;
    overflow: hidden;
    color: white;
    text-align: center;
}

.container {
    background: rgba(0,0,0,0.4);
    padding: 40px;
    border-radius: 20px;
    box-shadow: 0 0 40px rgba(0,0,0,0.4);
    max-width: 500px;
    animation: fadeIn 1.5s ease-in-out;
}

h1 {
    font-size: 32px;
    margin-bottom: 10px;
    animation: glow 2s infinite alternate;
}

button {
    padding: 12px 25px;
    border: none;
    border-radius: 30px;
    background: white;
    color: #ff4e8a;
    font-weight: bold;
    cursor: pointer;
    margin-top: 20px;
    transition: 0.3s;
}

button:hover {
    transform: scale(1.1);
}

.hidden {
    display: none;
}

@keyframes fadeIn {
    from {opacity: 0; transform: translateY(30px);}
    to {opacity: 1; transform: translateY(0);}
}

@keyframes glow {
    from { text-shadow: 0 0 10px #fff; }
    to { text-shadow: 0 0 25px #fff, 0 0 40px #ffdde1; }
}

/* Corações */
.heart {
    position: absolute;
    color: #fff;
    animation: floatUp 6s linear infinite;
    font-size: 20px;
}

@keyframes floatUp {
    0% { transform: translateY(100vh); opacity: 1;}
    100% { transform: translateY(-10vh); opacity: 0;}
}
</style>
</head>

<body>

<audio autoplay loop>
    <source src="https://www.bensound.com/bensound-music/bensound-romantic.mp3" type="audio/mp3">
</audio>

<div class="container" id="page1">
    <h1>👑 Minha Princesa 👑</h1>
    <p>Prepare seu coração... porque isso é só pra você ❤️</p>
    <button onclick="nextPage()">Abrir Mensagem 💌</button>
</div>

<div class="container hidden" id="page2">
    <h1>💖 Minha Princesa 💖</h1>
    <p>
        Desde que você entrou na minha vida,<br>
        tudo ganhou mais cor, mais sentido e mais felicidade.<br><br>
        Seu sorriso é meu lugar favorito,<br>
        seu abraço é onde eu encontro paz.<br><br>
        Se eu pudesse escolher mil vezes,<br>
        escolheria você em todas elas.<br><br>
        Você não é só especial...<br>
        você é o melhor presente que a vida me deu. ❤️✨
    </p>
</div>

<script>
function nextPage() {
    document.getElementById("page1").classList.add("hidden");
    document.getElementById("page2").classList.remove("hidden");
}

/* Criar corações */
setInterval(function() {
    let heart = document.createElement("div");
    heart.className = "heart";
    heart.innerHTML = "❤️";
    heart.style.left = Math.random() * 100 + "vw";
    heart.style.fontSize = (Math.random() * 20 + 15) + "px";
    document.body.appendChild(heart);

    setTimeout(() => {
        heart.remove();
    }, 6000);
}, 500);
</script>

</body>
</html>
