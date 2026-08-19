<!DOCTYPE html>
<html>
<head>
<title>Jisan Birthday 🎂</title>
<style>
body{text-align:center;font-family:Arial;background:#ff416c;color:white;padding:50px}
#gift{font-size:90px;cursor:pointer}
#surprise{display:none}
</style>
</head>
<body>
<div id="gift" onclick="openGift()">🎁</div>
<h1>Tap the Gift!</h1>
<div id="surprise">
<h1>🎉 YOU'RE INVITED! 🎉</h1>
<h2>🎂 JISAN'S 14th BIRTHDAY 🎂</h2>
<p>📅 27 August 2026</p>
<p>⏰ 1:00 PM</p>
<p>📍 Salar Office Para</p>
<p>🍽️ Red Chili Newton</p>
<h3>❤️ See you there!</h3>
</div>
<script>
function openGift(){
document.getElementById("gift").style.display="none";
document.getElementById("surprise").style.display="block";
}
</script>
</body>
</html>
