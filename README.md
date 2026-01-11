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
    padding: 28px;
    border-radius: 25px;
    text-align: center;
    max-width: 360px;
    box-shadow: 0 15px 30px rgba(255,105,180,0.4);
    animation: pop 1s ease;
}

h1 {
    color: #ff4f9a;
    font-size: 22px;
    animation: glow 2s infinite alternate;
}

.nama {
    font-size: 26px;
    color: #ff2f8e;
    margin-bottom: 10px;
}

button {
    margin-top: 20px;
    padding: 14px 25px;
    border: none;
    border-radius: 30px;
    background: linear-gradient(135deg, #ff4f9a, #ff85c2);
    color: white;
    font-size: 16px;
    cursor: pointer;
    box-shadow: 0 8px 15px rgba(255,79,154,0.4);
    animation: pulse 1.5s infinite;
}

@keyframes pop {
    from {transform: scale(0.7); opacity: 0;}
    to {transform: scale(1); opacity: 1;}
}

@keyframes glow {
    from {text-shadow: 0 0 5px #ff9acb;}
    to {text-shadow: 0 0 15px #ff4f9a;}
}

@keyframes pulse {
    0% {transform: scale(1);}
    50% {transform: scale(1.08);}
    100% {transform: scale(1);}
}

.heart {
    position: fixed;
    bottom: -20px;
    font-size: 22px;
    color: #ff4f9a;
    animation: float 6s linear infinite;
}

@keyframes float {
    from {
        transform: translateY(0) scale(1);
        opacity: 1;
    }
    to {
        transform: translateY(-100vh) scale(1.5);
        opacity: 0;
    }
}
</style>
</head>

<body>

<div class="card">
    <div class="nama" id="namaMahasiswa"></div>

    <h1>
        SELAMAT KAMU TERPILIH MENJADI SALAH SATU MAHASISWA
        YANG MENDAPATKAN REWARD
        DARI BU RISA SYANTIK SYALALALALA
    </h1>

    <button onclick="ambilReward()">🎁 Ambil Reward</button>
</div>

<script>
// Ambil nama dari URL
const params = new URLSearchParams(window.location.search);
const nama = params.get("nama") || "MAHASISWA SPESIAL";
document.getElementById("namaMahasiswa").innerText = "SELAMAT " + nama.toUpperCase();

// Animasi love
setInterval(() => {
    const heart = document.createElement("div");
    heart.className = "heart";
    heart.innerHTML = "❤";
    heart.style.left = Math.random() * 100 + "vw";
    document.body.appendChild(heart);
    setTimeout(() => heart.remove(), 6000);
}, 400);

// Tombol WhatsApp
function ambilReward() {
    window.location.href =
    "https://wa.me/628XXXXXXXXXX?text=Halo%20Bu%20Risa,%20saya%20" +
    nama +
    "%20ingin%20mengambil%20reward%20saya.%20Terima%20kasih%20💖";
}
</script>

</body>
</html>
