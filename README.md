<!DOCTYPE html>
<html lang="fr">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Leaderboard Bière Pong</title>
<style>
body{
  font-family: Arial, sans-serif;
  background: linear-gradient(135deg,#0f172a,#334155);
  color:white;
  margin:0;
  padding:20px;
}
.container{
  max-width:1100px;
  margin:auto;
}
h1{
  text-align:center;
}
.grid{
  display:grid;
  grid-template-columns:repeat(auto-fit,minmax(300px,1fr));
  gap:20px;
}
.card{
  background:#111827;
  padding:20px;
  border-radius:20px;
}
.photo{
  width:100px;
  height:100px;
  background:#374151;
  border-radius:15px;
  display:flex;
  align-items:center;
  justify-content:center;
  margin-bottom:10px;
}
.stat{
  margin:8px 0;
  font-size:14px;
}
.bar{
  width:100%;
}
</style>
</head>
<body>
<div class="container">
<h1>🍺 Leaderboard Bière Pong</h1>

<div class="grid">

<div class="card">
<div class="photo">Photo</div>
<h2>Joueur 1</h2>
<p><i>Phrase drôle...</i></p>
<p><b>IQ Bière Pong:</b> 100</p>

<div class="stat">Litres totaux consommés: 0</div>
<div class="stat">Taux de réussite aux tirs: 50%</div>
<div class="stat">Gobelets explosés: 0</div>
<div class="stat">Airballs honteux: 0</div>
<div class="stat">Bières renversées accidentellement: 0</div>
<div class="stat">Séries de victoires: 0</div>
<div class="stat">Dignité restante: 100%</div>
<div class="stat">Revanches demandées: 0</div>
</div>

<div class="card">
<div class="photo">Photo</div>
<h2>Joueur 2</h2>
<p><i>Phrase drôle...</i></p>
<p><b>IQ Bière Pong:</b> 100</p>

<div class="stat">Litres totaux consommés: 0</div>
<div class="stat">Taux de réussite aux tirs: 50%</div>
<div class="stat">Gobelets explosés: 0</div>
<div class="stat">Airballs honteux: 0</div>
<div class="stat">Bières renversées accidentellement: 0</div>
<div class="stat">Séries de victoires: 0</div>
<div class="stat">Dignité restante: 100%</div>
<div class="stat">Revanches demandées: 0</div>
</div>

</div>
</div>
</body>
</html>
