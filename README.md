<!DOCTYPE html>
<html lang="id">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Reward Spesial</title>

<style>
@import url('https://fonts.googleapis.com/css2?family=Poppins:wght@600;800&display=swap');

body {
    margin: 0;
    height: 100vh;
    background: linear-gradient(135deg, #ffd6e8, #ff9acb);
    display: flex;
    justify-content: center;
    align-items: center;
    font-family: 'Poppins', sans-serif;
    overflow: hidden;
}

.card {
    background: white;
    padding: 30px;
    border-radius: 25px;
    text-align: center;
    max-width: 350px;
    box-shadow: 0 15px 30px rgba(255,105,180,0.4);
    animation: pop 1s ease;
}

h1 {
    color: #ff4f9a;
    font-size: 22px;
    animation: textGlow 2s infinite alternate;
}

@keyframes pop {
    from {
        transform: scale(0.7);
        opacity: 0;
    }
    to {
        transform: scale(1);
        opacity: 1;
    }
}

@keyframes textGlow {
    from {
        text-shadow: 0 0 5px #ff9acb;
    }
    to {
        text-shadow: 0 0 15px #ff4f9a;
    }
}

.heart {
    position: fixed;
    bottom: -20px;
    font-size: 20px;
    color: #ff4f9a;
    animation: float 5s linear infinite;
}

@keyframes float {
    0% {
        transform: translateY(0) scale(1);
        opacity: 1;
    }
    100% {
        transform: translateY(-100vh) scale(1.5);
        opacity: 0;
    }
}
</style>
</head>

<body>

<div class="card">
    <h1>
        SELAMAT KAMU TERPILIH MENJADI SALAH SATU MAHASISWA<br><br>
        YANG MENDAPATKAN REWARD<br><br>
        DARI BU RISA SYANTIK SYALALALALA
    </h1>
</div>

<script>
setInterval(() => {
    const heart = document.createElement("div");
    heart.className = "heart";
    heart.innerHTML = "❤";
    heart.style.left = Math.random() * 100 + "vw";
    document.body.appendChild(heart);

    setTimeout(() => {
        heart.remove();
    }, 5000);
}, 400);
</script>

</body>
</html>
