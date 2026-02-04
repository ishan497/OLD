# OLD
Old 
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <title>Shafna Is Getting Old 😼</title>
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <style>
    body {
      margin: 0;
      padding: 0;
      font-family: "Comic Sans MS", "Poppins", cursive;
      background: linear-gradient(135deg, #ffe6f0, #fff7cc);
      height: 100vh;
      overflow: hidden;
      display: flex;
      align-items: center;
      justify-content: center;
    }

    .card {
      background: white;
      border-radius: 30px;
      padding: 30px;
      max-width: 420px;
      text-align: center;
      box-shadow: 0 25px 50px rgba(0,0,0,0.15);
      z-index: 2;
      animation: float 4s ease-in-out infinite;
    }

    @keyframes float {
      0%, 100% { transform: translateY(0); }
      50% { transform: translateY(-12px); }
    }

    h1 {
      color: #ff6f91;
      font-size: 2.2rem;
      margin-bottom: 10px;
    }

    p {
      color: #555;
      font-size: 1.1rem;
      line-height: 1.5;
    }

    .main-cat {
      font-size: 5.5rem;
      cursor: pointer;
      animation: wiggle 2s infinite;
    }

    @keyframes wiggle {
      0% { transform: rotate(0deg); }
      25% { transform: rotate(6deg); }
      50% { transform: rotate(0deg); }
      75% { transform: rotate(-6deg); }
      100% { transform: rotate(0deg); }
    }

    button {
      margin-top: 20px;
      padding: 12px 24px;
      border: none;
      border-radius: 25px;
      background: #ff6f91;
      color: white;
      font-size: 1rem;
      cursor: pointer;
      transition: 0.3s;
    }

    button:hover {
      background: #ff4f7a;
      transform: scale(1.05);
    }

    .message {
      margin-top: 15px;
      font-size: 1.05rem;
      color: #ff6f91;
      min-height: 28px;
    }

    /* Background cats */
    .bg-cat {
      position: absolute;
      font-size: 2.8rem;
      opacity: 0.85;
      animation: walk linear infinite;
      cursor: pointer;
    }

    @keyframes walk {
      from { transform: translateX(-100px); }
      to { transform: translateX(110vw); }
    }
  </style>
</head>
<body>

  <!-- Walking cats -->
  <div class="bg-cat" style="top: 12%; animation-duration: 14s;">🐈</div>
  <div class="bg-cat" style="top: 35%; animation-duration: 20s;">🐈‍⬛</div>
  <div class="bg-cat" style="top: 65%; animation-duration: 17s;">🐈</div>
  <div class="bg-cat" style="top: 85%; animation-duration: 23s;">🐈‍⬛</div>

  <div class="card">
    <div class="main-cat" onclick="meow()">🐱</div>

    <h1>Shafna is getting old</h1>

    <p>
      But don’t panic 😌<br>
      She’s just leveling up —<br>
      like a cat gaining extra naps 💤
    </p>

    <button onclick="showMessage()">Get cat wisdom</button>
    <div class="message" id="message"></div>
  </div>

  <!-- Meow sound -->
  <audio id="meowSound">
    <source src="https://www.myinstants.com/media/sounds/cat-meow.mp3" type="audio/mpeg">
  </audio>

  <script>
    const messages = [
      "Older? No. Just more cuddly 😽",
      "Age unlocked: professional napper 💤",
      "Still cute. Cats confirmed it 🐾",
      "Getting older but somehow smaller?? 🐱",
      "Vintage, rare, and extremely adorable ✨"
    ];

    function showMessage() {
      const msg = messages[Math.floor(Math.random() * messages.length)];
      document.getElementById("message").innerText = msg;
    }

    function meow() {
      document.getElementById("meowSound").play();
    }
  </script>

</body>
</html>
