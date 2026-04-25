# RASYIDweb
Dilla kamu adalah orang terdekatku
<!DOCTYPE html>
<html lang="id">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Aku Ingin Menjadi Pacarmu</title>
  <style>
    body {
      margin: 0;
      font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
      background: linear-gradient(135deg, #ff9a9e, #fad0c4);
      color: #fff;
      overflow: hidden;
    }

    .container {
      position: relative;
      z-index: 2;
      background: rgba(0,0,0,0.4);
      padding: 40px;
      border-radius: 20px;
      box-shadow: 0 10px 30px rgba(0,0,0,0.3);
      text-align: center;
      max-width: 500px;
      margin: auto;
      top: 50%;
      transform: translateY(-50%);
    }

    h1 {
      font-size: 2.5em;
      margin-bottom: 20px;
    }

    p {
      font-size: 1.2em;
      margin-bottom: 30px;
    }

    button {
      padding: 12px 25px;
      font-size: 1em;
      border: none;
      border-radius: 25px;
      cursor: pointer;
      margin: 10px;
      transition: 0.3s;
    }

    .yes {
      background-color: #ff4d6d;
      color: white;
    }

    .no {
      background-color: #ccc;
      color: black;
      position: absolute;
    }

    button:hover {
      transform: scale(1.1);
    }

    /* Hati jatuh */
    .heart {
      position: fixed;
      top: -10px;
      font-size: 20px;
      animation: fall linear forwards;
      z-index: 1;
    }

    @keyframes fall {
      to {
        transform: translateY(100vh);
        opacity: 0;
      }
    }
  </style>
</head>
<body>
  <div class="container">
    <h1>💖 Aku Ingin Menjadi Pacarmu 💖</h1>
    <p>Sejak pertama kali aku mengenalmu, ada sesuatu yang berbeda.
    Aku nyaman, aku bahagia, dan aku ingin kamu tahu...
    aku ingin jadi bagian dari hidupmu 💕</p>

    <h2>Maukah kamu jadi pacarku?</h2>

    <button class="yes" onclick="alert('Yay! Aku bahagia banget 😍')">Ya</button>
    <button class="no" id="noBtn">Tidak</button>
  </div>

  <script>
    const noBtn = document.getElementById('noBtn');

    noBtn.addEventListener('mouseover', () => {
      const x = Math.random() * window.innerWidth;
      const y = Math.random() * window.innerHeight;
      noBtn.style.left = x + 'px';
      noBtn.style.top = y + 'px';
    });

    // Animasi hati jatuh
    function createHeart() {
      const heart = document.createElement('div');
      heart.classList.add('heart');
      heart.innerHTML = '💖';
      heart.style.left = Math.random() * window.innerWidth + 'px';
      heart.style.animationDuration = (Math.random() * 3 + 2) + 's';
      heart.style.fontSize = (Math.random() * 20 + 10) + 'px';
      document.body.appendChild(heart);

      setTimeout(() => {
        heart.remove();
      }, 5000);
    }

    setInterval(createHeart, 300);
  </script>

  <!--
  CARA HOST ONLINE (GRATIS):

  1. GitHub Pages:
     - Buka github.com
     - Buat repository baru
     - Upload file index.html
     - Masuk ke Settings > Pages
     - Aktifkan Pages dari branch main
     - Website kamu akan punya link seperti:
       https://username.github.io/nama-repo

  2. Netlify:
     - Buka netlify.com
     - Drag & drop file HTML kamu
     - Langsung dapat link website

  3. Vercel:
     - Buka vercel.com
     - Import project atau upload file
     - Otomatis jadi website online
  -->
</body>
</html>
