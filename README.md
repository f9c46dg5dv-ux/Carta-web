<!DOCTYPE html>
<html lang="es">
<head>
  <meta charset="UTF-8">
  <title>Carta Legendaria</title>
  <style>
    body {
      background-color: #0d0d0d;
      color: #fff;
      font-family: 'Trebuchet MS', sans-serif;
      text-align: center;
      padding: 40px;
    }
    #cofre {
      width: 220px;
      cursor: pointer;
      transition: transform 0.3s;
    }
    #cofre:hover {
      transform: scale(1.1);
    }
    .mensaje {
      display: none;
      margin-top: 30px;
      animation: fadeIn 2s ease-in-out;
    }
    @keyframes fadeIn {
      from { opacity: 0; }
      to { opacity: 1; }
    }
    .personaje {
      margin: 20px 0;
    }
  </style>
</head>
<body>
  <h1>💎 Carta Legendaria 💎</h1>
  <p>Toca el cofre para desbloquear</p>
  <img id="cofre" src="cofre.png" alt="Cofre Clash Royale" onclick="mostrarMensajes()">

  <div id="mensaje1" class="mensaje personaje">
    <img src="rey.png" alt="Rey feliz" width="100"><br>
    <p><strong>Rareza:</strong> Legendaria<br><strong>Elixir:</strong> Infinito<br><strong>Habilidad:</strong> Amar</p>
  </div>

  <div id="mensaje2" class="mensaje personaje">
    <img src="corazon.png" alt="Corazón con alas" width="80"><br>
    <p>Guapote, quiero que sepas cuánto te amo. Aunque la distancia nos separe, así te amo con mi corazón.</p>
  </div>

  <div id="mensaje3" class="mensaje personaje">
    <img src="dragon.png" alt="Dragón bebé" width="100"><br>
    <p>A veces me gustaría poder abrazarte y compartir esos momentos que solo tú y yo sabemos disfrutar.</p>
  </div>

  <div id="mensaje4" class="mensaje personaje">
    <img src="duende.png" alt="Duende feliz" width="90"><br>
    <p>Eres una persona increíble y me alegra tenerte en mi vida. Sigamos construyendo esta historia juntos, a nuestro ritmo.</p>
  </div>

  <script>
    function mostrarMensajes() {
      document.getElementById("mensaje1").style.display = "block";
      setTimeout(() => document.getElementById("mensaje2").style.display = "block", 1500);
      setTimeout(() => document.getElementById("mensaje3").style.display = "block", 3000);
      setTimeout(() => document.getElementById("mensaje4").style.display = "block", 4500);
    }
  </script>
</body>
</html>
