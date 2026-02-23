# issap.github.io
<!DOCTYPE html>
<html lang="es">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Control ESP32</title>

<script src="https://unpkg.com/mqtt/dist/mqtt.min.js"></script>

<style>
*{
  box-sizing: border-box;
  margin: 0;
  padding: 0;
  font-family: 'Segoe UI', sans-serif;
}

body{
  min-height: 100vh;
  display: flex;
  justify-content: center;
  align-items: center;
  background: #0f172a;
  color: #e2e8f0;
  padding: 20px;
}

.container{
  width: 100%;
  max-width: 380px;
  text-align: center;
}

h1{
  font-size: 22px;
  font-weight: 500;
  margin-bottom: 35px;
  letter-spacing: 1px;
}

/* Estado conexión */
.connection{
  font-size: 14px;
  margin-bottom: 25px;
  color: #94a3b8;
}

.connection span{
  font-weight: 600;
}

.connected{
  color: #22c55e;
}

.disconnected{
  color: #ef4444;
}

/* Botones */
button{
  width: 100%;
  padding: 18px;
  margin: 12px 0;
  border-radius: 12px;
  border: 1px solid #334155;
  background: #1e293b;
  color: #cbd5e1;
  font-size: 16px;
  font-weight: 600;
  cursor: pointer;
  transition: all .25s ease;
}

button:hover{
  background: #273449;
}

/* Animación Pulse */
@keyframes pulseGreen {
  0% { box-shadow: 0 0 0 0 rgba(34,197,94,.5); }
  70% { box-shadow: 0 0 0 12px rgba(34,197,94,0); }
  100% { box-shadow: 0 0 0 0 rgba(34,197,94,0); }
}

@keyframes pulseRed {
  0% { box-shadow: 0 0 0 0 rgba(239,68,68,.5); }
  70% { box-shadow: 0 0 0 12px rgba(239,68,68,0); }
  100% { box-shadow: 0 0 0 0 rgba(239,68,68,0); }
}

.active-on{
  background: #14532d;
  border-color: #22c55e;
  color: #22c55e;
  animation: pulseGreen 1.5s infinite;
}

.active-off{
  background: #7f1d1d;
  border-color: #ef4444;
  color: #ef4444;
  animation: pulseRed 1.5s infinite;
}

footer{
  margin-top: 30px;
  font-size: 12px;
  color: #64748b;
}
</style>
</head>

<body>

<div class="container">

  <h1>Control Remoto ESP32</h1>

  <div class="connection">
    Estado MQTT: <span id="connStatus" class="disconnected">Desconectado</span>
  </div>

  <button id="btnOn" onclick="encender()">ENCENDER</button>
  <button id="btnOff" onclick="apagar()">APAGAR</button>

  <footer>MQTT Web Control</footer>

</div>

<script>
const BROKER = "wss://broker.hivemq.com:8884/mqtt";
const TOPIC  = "marian/led/control";

const client = mqtt.connect(BROKER);

const btnOn  = document.getElementById("btnOn");
const btnOff = document.getElementById("btnOff");
const connStatus = document.getElementById("connStatus");

/* ===== Eventos MQTT ===== */

client.on("connect", () => {
  connStatus.textContent = "Conectado";
  connStatus.classList.remove("disconnected");
  connStatus.classList.add("connected");
});

client.on("reconnect", () => {
  connStatus.textContent = "Reconectando...";
});

client.on("close", () => {
  connStatus.textContent = "Desconectado";
  connStatus.classList.remove("connected");
  connStatus.classList.add("disconnected");
});

client.on("error", () => {
  connStatus.textContent = "Error";
  connStatus.classList.remove("connected");
  connStatus.classList.add("disconnected");
});

/* ===== Acciones ===== */

function encender(){
  client.publish(TOPIC, "ON");
  btnOn.classList.add("active-on");
  btnOff.classList.remove("active-off");
}

function apagar(){
  client.publish(TOPIC, "OFF");
  btnOff.classList.add("active-off");
  btnOn.classList.remove("active-on");
}
</script>

</body>
</html>
