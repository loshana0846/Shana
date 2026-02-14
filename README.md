<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <title>Be My Valentine 💖</title>
  <style>
    body {
      font-family: 'Arial', sans-serif;
      background: linear-gradient(135deg, #ffdde1, #ee9ca7);
      text-align: center;
      padding: 50px;
      color: #333;
    }

    h1 {
      font-size: 40px;
      margin-bottom: 30px;
    }

    button {
      font-size: 20px;
      padding: 15px 30px;
      margin: 10px;
      border: none;
      border-radius: 30px;
      cursor: pointer;
      transition: all 0.3s ease;
    }

    #yesBtn {
      background-color: #ff4d6d;
      color: white;
    }

    #noBtn {
      background-color: #ccc;
    }

    #result {
      display: none;
      margin-top: 40px;
    }

    img {
      max-width: 90%;
      border-radius: 20px;
      margin-top: 20px;
    }

    .letter {
      background: white;
      padding: 25px;
      border-radius: 20px;
      margin-top: 20px;
      font-size: 18px;
      line-height: 1.6;
    }
  </style>
</head>
<body>

  <h1>Will you be my Valentine? 💘</h1>

  <div id="buttons">
    <button id="yesBtn" onclick="sayYes()">YES 💖</button>
    <button id="noBtn" onclick="makeYesBigger()">NO 🙈</button>
  </div>

  <div id="result">
    <h1>You said YES 😭❤️</h1>
    <img src="love.jpg" alt="Love Image">

    <div class="letter">
      <p>My dearest Darsh,</p>

      <p>
        From the moment you came into my life, you became my safe place,
        my chaos, my calm, and my forever favourite person.
      </p>

      <p>
        This little page is just a tiny reflection of how big my love for you is.
        Thank you for choosing me, for loving me, and for being mine.
      </p>

      <p>
        Happy Valentine’s Day, my love. 💕  
        Always yours.
      </p>
    </div>
  </div>

  <script>
    let yesSize = 20;

    function makeYesBigger() {
      yesSize += 10;
      document.getElementById("yesBtn").style.fontSize = yesSize + "px";
    }

    function sayYes() {
      document.getElementById("buttons").style.display = "none";
      document.getElementById("result").style.display = "block";
    }
  </script>

</body>
</html>
