<!DOCTYPE html>
<html>
<head>
  <title>Click the Box Game</title>
  <style>
    body {
      text-align: center;
      font-family: Arial;
      background: #111;
      color: white;
    }

    #box {
      width: 80px;
      height: 80px;
      background: red;
      position: absolute;
      cursor: pointer;
    }
  </style>
</head>
<body>

  <h1>🎮 Click the Box Game</h1>
  <h2>Score: <span id="score">0</span></h2>

  <div id="box"></div>

  <script>
    let score = 0;
    let box = document.getElementById("box");

    function moveBox() {
      let x = Math.random() * (window.innerWidth - 100);
      let y = Math.random() * (window.innerHeight - 100);
      box.style.left = x + "px";
      box.style.top = y + "px";
    }

    box.onclick = function () {
      score++;
      document.getElementById("score").innerText = score;
      moveBox();
    };

    moveBox();
  </script>

</body>
</html>
