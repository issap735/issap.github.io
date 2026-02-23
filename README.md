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
  font-family: 'Inter', sans-serif;
}

body{
  min-height: 100vh;
  display: flex;
  justify-content: center;
  align-items: center;
  background: linear-gradient(160deg,#0b1220,#0f1c33);
  color: #e5e7eb;
  padding: 20px;
}

.container{
  width: 100%;
  max-width: 400px;
  text-align: center;
}

h1{
  font-size: 24px;
  font-weight: 500;
  margin-bottom: 30px;
}

/* Badge conexión */
.status{
  display: inline-block;
  padding: 6px 14px;
  border-radius: 20px;
  font-size: 13px;
  margin-bottom: 35px;
  background: #1f2937;
  color: #9ca3af;
  transition: all .3s ease;
}

.status.connected{
  background: rgba(34,197,94,.15);
  color: #22c55e;
}

.status.disconnected{
  background: rgba(239,68,68,.15);
  color: #ef4444;
}

/* Botones */
button{
  width: 100%;
  padding: 18px;
  margin: 12px 0;
  border-radius: 14px;
  border: 1px solid #334155;
  background: #1e293b;
  color: #cbd5e1;
  font-size: 15px;
  font-weight: 600;
  cursor: pointer;
  transition: all .25s ease;
}

button:hover{
  background: #273449;
}

/* Animación sutil */
@keyframes softPulse {
  0% { transform: scale(1); }
  50% { transform: scale(1.02); }
  100% { transform: scale(1); }
}

.active-on{
  border-color: #22c55e;
  color: #22c55e;
  animation: softPulse 2s infinite;
}

.active-off{
  border-color: #ef4444;
  color: #ef4444;
  animation: softPulse 2s infinite;
}

footer{
  margin-top: 35px;
  font-size: 12px;
  color: #64748b;
}
</style>
</head>

<body>

<div class="container">
  <h1>Control Remoto ESP32</h1>

  <div id="connStatus" class="status disconnected">
    Desconectado
  </div>

  <button id="btnOn">ENCENDER</button>
  <button id="btnOff">APAGAR</button>

  <footer>MQTT Web Control</footer>
</div>

<script>
const BROKER = "wss://broker.hivemq.com:8884/mqtt";
const TOPIC  = "marian/led/control";

const client = mqtt.connect(BROKER);

const btnOn  = document.getElementById("btnOn");
const btnOff = document.getElementById("btnOff");
const status = document.getElementById("connStatus");

/* Estado conexión */

client.on("connect", () => {
  status.textContent = "Conectado";
  status.classList.remove("disconnected");
  status.classList.add("connected");
});

client.on("close", () => {
  status.textContent = "Desconectado";
  status.classList.remove("connected");
  status.classList.add("disconnected");
});

client.on("error", () => {
  status.textContent = "Error";
});

/* Botones */

btnOn.addEventListener("click", () => {
  client.publish(TOPIC, "ON");
  btnOn.classList.add("active-on");
  btnOff.classList.remove("active-off");
});

btnOff.addEventListener("click", () => {
  client.publish(TOPIC, "OFF");
  btnOff.classList.add("active-off");
  btnOn.classList.remove("active-on");
});
</script>

</body>
</html>
