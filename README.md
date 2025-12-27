<!DOCTYPE html>
<html lang="pt-BR">
<head>
<meta charset="UTF-8">
<title>TikDivulga</title>
<style>
body {
  font-family: Arial, sans-serif;
  background: #f5f5f5;
  margin: 0;
}
header {
  background: #000;
  color: #fff;
  padding: 15px;
  text-align: center;
}
.container {
  padding: 15px;
}
.card {
  background: #fff;
  border-radius: 8px;
  padding: 15px;
  margin-bottom: 15px;
}
.card h3 {
  margin: 0 0 10px;
}
.button {
  display: inline-block;
  margin-right: 10px;
  padding: 10px 15px;
  background: #ff0050;
  color: #fff;
  text-decoration: none;
  border-radius: 5px;
}
.button.follow {
  background: #000;
}
footer {
  text-align: center;
  padding: 15px;
}
</style>
</head>
<body>

<header>
  <h1>TikDivulga</h1>
  <p>Divulgue seu vídeo do TikTok gratuitamente</p>
</header>

<div class="container">

  <div class="card">
    <h3>@criador_exemplo</h3>
    <a class="button" href="https://www.tiktok.com" target="_blank">Ver vídeo</a>
    <a class="button follow" href="https://www.tiktok.com/@criador_exemplo" target="_blank">Seguir</a>
  </div>

</div>

<footer>
  <a href="enviar.html">➕ Enviar meu vídeo</a>
</footer>

</body>
</html><!DOCTYPE html>
<html lang="pt-BR">
<head>
<meta charset="UTF-8">
<title>Enviar Vídeo - TikDivulga</title>
<style>
body {
  font-family: Arial, sans-serif;
  background: #f5f5f5;
}
.container {
  max-width: 400px;
  margin: 40px auto;
  background: #fff;
  padding: 20px;
  border-radius: 8px;
}
input, button {
  width: 100%;
  padding: 10px;
  margin-bottom: 10px;
}
button {
  background: #ff0050;
  color: #fff;
  border: none;
  border-radius: 5px;
}
</style>
</head>
<body>

<div class="container">
  <h2>Enviar vídeo</h2>

  <input type="text" placeholder="@ do TikTok">
  <input type="text" placeholder="Link do vídeo">

  <button>Enviar</button>

  <p style="font-size:12px;">* Versão de teste. Em breve automático.</p>
</div>

</body>
</html>
