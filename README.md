# birthday-website-
website ucapan ulang tahun 

<!DOCTYPE html>
<html lang="id">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Happy Birthday!</title>

<style>
* {
  margin: 0;
  padding: 0;
  box-sizing: border-box;
}

body {
  min-height: 100vh;
  font-family: 'Segoe UI', sans-serif;
  background: linear-gradient(135deg, #17113b, #542b78, #a34c85);
  color: white;
  display: flex;
  justify-content: center;
  align-items: center;
  text-align: center;
  overflow-x: hidden;
  padding: 20px;
}

.container {
  width: 100%;
  max-width: 450px;
  padding: 35px 25px;
  background: rgba(255,255,255,0.12);
  border: 1px solid rgba(255,255,255,0.2);
  border-radius: 25px;
  backdrop-filter: blur(12px);
  box-shadow: 0 10px 40px rgba(0,0,0,0.3);
  animation: muncul 1s ease;
  position: relative;
  z-index: 2;
}

h1 {
  font-size: 30px;
  margin-bottom: 15px;
}

p {
  line-height: 1.7;
  margin-bottom: 20px;
}

input {
  width: 100%;
  padding: 14px;
  border: none;
  border-radius: 12px;
  outline: none;
  font-size: 16px;
  margin-bottom: 15px;
  text-align: center;
}

button {
  padding: 13px 25px;
  border: none;
  border-radius: 30px;
  background: #ff79b0;
  color: white;
  font-size: 16px;
  font-weight: bold;
  cursor: pointer;
  transition: 0.3s;
}

button:hover {
  transform: scale(1.06);
  background: #ff4f9a;
}

#hasil {
  display: none;
}

.kue {
  font-size: 75px;
  margin: 15px;
  animation: goyang 2s infinite;
}

#pesanRahasia {
  display: none;
  margin-top: 20px;
  padding: 15px;
  background: rgba(255,255,255,0.15);
  border-radius: 15px;
}

.bintang {
  position: fixed;
  color: white;
  animation: jatuh linear infinite;
  pointer-events: none;
}

@keyframes muncul {
  from {opacity: 0; transform: translateY(30px);}
  to {opacity: 1; transform: translateY(0);}
}

@keyframes goyang {
  0%,100% {transform: rotate(-4deg);}
  50% {transform: rotate(4deg);}
}

@keyframes jatuh {
  from {transform: translateY(-10vh) rotate(0deg);}
  to {transform: translateY(110vh) rotate(360deg);}
}
</style>
</head>

<body>

<div class="container" id="awal">
  <h1>🎉 Birthday Time! 🎂</h1>
  <p>Ada seseorang yang sedang berulang tahun hari ini!</p>
  <p>Masukkan namanya di bawah ini:</p>

  <input type="text" id="nama" placeholder="Masukkan nama..." maxlength="40">

  <br>
  <button onclick="mulai()">Buka Ucapan 🎁</button>
</div>

<div class="container" id="hasil">
  <h1>🎊 Happy Birthday! 🎊</h1>

  <div class="kue">🎂</div>

  <h1 id="namaHasil"></h1>

  <p>
    Selamat ulang tahun!
    Semoga hari istimewamu dipenuhi kebahagiaan,
    tawa, dan kenangan indah.
  </p>

  <p>
    Semoga semua harapan baikmu tercapai,
    selalu diberikan kesehatan, kesuksesan,
    dan kebahagiaan dalam setiap langkah.
  </p>

  <button onclick="bukaPesan()">💌 Pesan Rahasia</button>

  <div id="pesanRahasia">
    <h3>✨ Pesan Spesial ✨</h3>
    <p>
      Jangan pernah berhenti bermimpi.
      Teruslah belajar, berkembang, dan menjadi
      versi terbaik dari dirimu sendiri!
    </p>
    <p>Have a wonderful birthday! ❤️</p>
  </div>

  <br><br>
  <button onclick="location.reload()">Kembali</button>
</div>

<script>
function mulai() {
  let nama = document.getElementById("nama").value.trim();

  if (nama === "") {
    alert("Masukkan nama terlebih dahulu!");
    return;
  }

  document.getElementById("awal").style.display = "none";
  document.getElementById("hasil").style.display = "block";

  document.getElementById("namaHasil").textContent = nama;

  buatConfetti();
}

function bukaPesan() {
  let pesan = document.getElementById("pesanRahasia");

  if (pesan.style.display === "block") {
    pesan.style.display = "none";
  } else {
    pesan.style.display = "block";
  }
}

function buatConfetti() {
  const simbol = ["🎉", "✨", "🎊", "⭐", "💖"];

  for (let i = 0; i < 45; i++) {
    let bintang = document.createElement("div");

    bintang.className = "bintang";
    bintang.textContent =
      simbol[Math.floor(Math.random() * simbol.length)];

    bintang.style.left = Math.random() * 100 + "vw";
    bintang.style.animationDuration =
      (3 + Math.random() * 5) + "s";
    bintang.style.animationDelay =
      Math.random() * 4 + "s";
    bintang.style.fontSize =
      (15 + Math.random() * 20) + "px";

    document.body.appendChild(bintang);
  }
}
</script>

</body>
</html>
