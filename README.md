<!DOCTYPE html>
<html lang="fa">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Mobina & Matin 🤍</title>
<style>
html, body {
  margin: 0;
  width: 100%;
  height: 100%;
}
body {
  background: url("photo.jpg") no-repeat center center/cover;
  display: flex;
  align-items: center;
  justify-content: center;
  font-family: sans-serif;
}
.text {
  color: white;
  font-size: 22px;
  text-align: center;
  background: rgba(0,0,0,0.45);
  padding: 16px 24px;
  border-radius: 16px;
}
.tap {
  position: absolute;
  bottom: 18px;
  width: 100%;
  text-align: center;
  color: white;
  font-size: 13px;
  opacity: 0.8;
}
</style>
</head>

<body onclick="playMusic()">
<audio id="music" loop>
  <source src="music.mp3" type="audio/mpeg">
</audio>

<div class="text">
Mobina & Matin 🤍<br>
For the rest of my life
</div>

<div class="tap">برای پخش موزیک صفحه را لمس کن 🎵</div>

<script>
function playMusic() {
  document.getElementById("music").play();
}
</script>
</body>
</html>
