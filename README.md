# Riya-
Hellomymotu
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<title>Valentine 💖</title>
<style>
  body {
    height: 100vh;
    margin: 0;
    display: flex;
    flex-direction: column;
    justify-content: center;
    align-items: center;
    font-family: Arial, sans-serif;
    background: linear-gradient(135deg, #ff9a9e, #fad0c4);
    overflow: hidden;
  }

  h1 {
    color: #fff;
    margin-bottom: 30px;
    text-align: center;
  }

  .buttons {
    position: relative;
    width: 300px;
    height: 150px;
  }

  button {
    padding: 12px 24px;
    font-size: 18px;
    border: none;
    border-radius: 8px;
    cursor: pointer;
    position: absolute;
  }

  #yes {
    background-color: #28a745;
    color: white;
    left: 50%;
    transform: translateX(-50%);
  }

  #no {
    background-color: #dc3545;
    color: white;
    top: 60px;
    left: 50%;
    transform: translateX(-50%);
  }

  #message {
    margin-top: 30px;
    font-size: 22px;
    color: #fff;
    display: none;
  }
</style>
</head>
<body>

<h1>Will you be my Valentine, Riya? 💘</h1>

<div class="buttons">
  <button id="yes">Yes 💖</button>
  <button id="no">No 😅</button>
</div>

<div id="message">🎉 Congratulations! You just made my day 💕</div>

<script>
  const noBtn = document.getElementById("no");
  const yesBtn = document.getElementById("yes");
  const msg = document.getElementById("message");

  noBtn.addEventListener("mouseover", () => {
    const x = Math.random() * 250;
    const y = Math.random() * 120;
    noBtn.style.left = x + "px";
    noBtn.style.top = y + "px";
  });

  yesBtn.addEventListener("click", () => {
    msg.style.display = "block";
    yesBtn.style.display = "none";
    noBtn.style.display = "none";
  });
</script>

</body>
</html>
