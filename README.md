# Teddy-kriti
Teddy day 
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <title>Kriti the Teddy 💕</title>
  <style>
    body {
      margin: 0;
      padding: 0;
      background: linear-gradient(135deg, #ffb6c1, #ffe4e1);
      font-family: 'Comic Sans MS', cursive, sans-serif;
      overflow: hidden;
      text-align: center;
    }

    h1 {
      margin-top: 40px;
      font-size: 3rem;
      color: #b30059;
    }

    p {
      font-size: 1.3rem;
      color: #800040;
      margin: 10px 20px;
    }

    .teddy {
      font-size: 6rem;
      margin-top: 20px;
      animation: bounce 2s infinite;
    }

    @keyframes bounce {
      0%, 100% { transform: translateY(0); }
      50% { transform: translateY(-20px); }
    }

    button {
      margin-top: 30px;
      padding: 15px 30px;
      font-size: 1.2rem;
      background-color: #ff4d88;
      border: none;
      border-radius: 30px;
      color: white;
      cursor: pointer;
      box-shadow: 0 5px 15px rgba(0,0,0,0.2);
    }

    button:hover {
      background-color: #ff1a66;
    }

    .floating-teddy {
      position: absolute;
      font-size: 3rem;
      animation: floatUp 4s linear forwards;
    }

    @keyframes floatUp {
      from {
        transform: translateY(0);
        opacity: 1;
      }
      to {
        transform: translateY(-200px);
        opacity: 0;
      }
    }
  </style>
</head>
<body>

  <h1>Kriti the Teddy 🧸💖</h1>

  <div class="teddy">🧸💋🧸</div>

  <p>
    Kriti is giving the sweetest kisses 💕  
    Wrapped in love, cuddles, and forever vibes 💫  
  </p>

  <p>
    “Every kiss from Kriti says:  
    *You’re my favorite cuddle forever* 😘”
  </p>

  <button onclick="spreadTeddies()">Click for Teddy Love 💕</button>

  <script>
    function spreadTeddies() {
      for (let i = 0; i < 20; i++) {
        const teddy = document.createElement("div");
        teddy.classList.add("floating-teddy");
        teddy.innerHTML = "🧸💖";
        teddy.style.left = Math.random() * window.innerWidth + "px";
        teddy.style.top = window.innerHeight + "px";
        document.body.appendChild(teddy);

        setTimeout(() => {
          teddy.remove();
        }, 4000);
      }
    }
  </script>

</body>
</html>
