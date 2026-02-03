<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <title>Be My Valentine 💘</title>
  <style>
    body {
      background: linear-gradient(135deg, #ff9a9e, #fad0c4);
      font-family: 'Arial', sans-serif;
      display: flex;
      justify-content: center;
      align-items: center;
      height: 100vh;
      margin: 0;
    }

    .card {
      background: white;
      padding: 30px;
      border-radius: 20px;
      text-align: center;
      box-shadow: 0 10px 25px rgba(0,0,0,0.2);
      max-width: 350px;
    }

    h1 {
      color: #ff4d6d;
    }

    p {
      font-size: 18px;
    }

    button {
      padding: 10px 20px;
      margin: 10px;
      border: none;
      border-radius: 20px;
      font-size: 16px;
      cursor: pointer;
    }

    .yes {
      background-color: #ff4d6d;
      color: white;
    }

    .no {
      background-color: #ccc;
    }

    .hidden {
      display: none;
    }
  </style>
</head>
<body>

  <div class="card">
    <h1>💌 Hey You 💌</h1>
    <p>I was going to ask normally…</p>
    <p>But I made a website instead 😄</p>
    <h2>Will you be my Valentine? ❤️</h2>

    <button class="yes" onclick="yesClicked()">Yes 💕</button>
    <button class="no" onclick="noClicked()">No 😅</button>

    <p id="response" class="hidden"></p>
  </div>

  <script>
    function yesClicked() {
      const response = document.getElementById("response");
      response.classList.remove("hidden");
      response.innerHTML = "YAY!!! 🥰💖 You just made my day!";
    }

    function noClicked() {
      const response = document.getElementById("response");
      response.classList.remove("hidden");
      response.innerHTML = "That’s okay 😊 Still wishing you lots of love!";
    }
  </script>

</body>
</html>
