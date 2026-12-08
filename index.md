
<!DOCTYPE html>
<html lang="nl">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>J.A.R.V.I.S. AI</title>

<style>
* {
  box-sizing: border-box;
}

body {
  margin: 0;
  background: #050b13;
  color: #d8f7ff;
  font-family: "Segoe UI", Arial, sans-serif;
  min-height: 100vh;
  overflow-x: hidden;
}

body::before {
  content: "";
  position: fixed;
  inset: 0;
  pointer-events: none;
  background:
    linear-gradient(rgba(0, 210, 255, .035) 1px, transparent 1px),
    linear-gradient(90deg, rgba(0, 210, 255, .035) 1px, transparent 1px);
  background-size: 40px 40px;
}

header {
  display: flex;
  justify-content: space-between;
  align-items: center;
  padding: 22px 5%;
  border-bottom: 1px solid #123747;
}

.logo {
  font-size: 22px;
  font-weight: 700;
  letter-spacing: 5px;
  color: #5deaff;
}

.logo span {
  color: #8299a8;
  font-size: 11px;
  display: block;
  letter-spacing: 3px;
  margin-top: 5px;
}

.status {
  font-size: 12px;
  color: #70ffcc;
  letter-spacing: 2px;
}

main {
  max-width: 1200px;
  margin: auto;
  padding: 30px 20px;
}

.dashboard {
  display: grid;
  grid-template-columns: 1fr 1.4fr 1fr;
  gap: 20px;
  align-items: center;
}

.panel {
  border: 1px solid #164052;
  background: rgba(8, 24, 38, .8);
  padding: 20px;
  border-radius: 12px;
  min-height: 190px;
  box-shadow: 0 0 25px rgba(0, 180, 255, .04);
}

.panel h3 {
  color: #6deaff;
  font-size: 12px;
  letter-spacing: 2px;
  margin: 0 0 20px;
}

.metric {
  font-size: 25px;
  margin: 12px 0;
}

.small {
  font-size: 12px;
  color: #7898aa;
}

.orb-area {
  text-align: center;
  padding: 20px 0;
}

.orb {
  width: 220px;
  height: 220px;
  margin: auto;
  border-radius: 50%;
  position: relative;
  display: grid;
  place-items: center;
  background: radial-gradient(
    circle,
    #0b5675 0%,
    #07334e 30%,
    #061a2b 60%,
    transparent 70%
  );
  animation: pulse 4s infinite ease-in-out;
}

.orb::before,
.orb::after {
  content: "";
  position: absolute;
  border-radius: 50%;
  border: 2px solid #26dfff;
  inset: 8px;
  box-shadow: 0 0 25px #00bfff66;
  animation: rotate 12s linear infinite;
}

.orb::after {
  inset: 25px;
  border-color: #7ef8ff;
  border-style: dashed;
  animation-direction: reverse;
  animation-duration: 18s;
}

.orb-core {
  width: 75px;
  height: 75px;
  border-radius: 50%;
  background: radial-gradient(circle, #c8ffff, #00aaff 45%, #06314d);
  box-shadow: 0 0 35px #00cfff;
  z-index: 1;
}

.orb.listening {
  filter: hue-rotate(35deg);
  animation-duration: 1s;
}

.orb.thinking {
  filter: hue-rotate(120deg);
  animation-duration: .7s;
}

@keyframes rotate {
  to { transform: rotate(360deg); }
}

@keyframes pulse {
  50% { transform: scale(1.04); }
}

.orb-label {
  margin-top: 20px;
  font-size: 12px;
  letter-spacing: 4px;
  color: #66eaff;
}

.chat {
  margin-top: 30px;
  border: 1px solid #164052;
  border-radius: 12px;
  background: rgba(7, 20, 32, .9);
  overflow: hidden;
}

.chat-header {
  padding: 18px 22px;
  border-bottom: 1px solid #164052;
  display: flex;
  justify-content: space-between;
  font-size: 12px;
  letter-spacing: 2px;
  color: #6deaff;
}

.messages {
  height: 260px;
  overflow-y: auto;
  padding: 20px;
}

.message {
  margin-bottom: 16px;
  max-width: 85%;
  line-height: 1.5;
  font-size: 14px;
}

.message.user {
  margin-left: auto;
  color: #a4f5ff;
  text-align: right;
}

.message.ai {
  color: #c3dce8;
}

.message b {
  display: block;
  font-size: 10px;
  letter-spacing: 2px;
  margin-bottom: 5px;
  color: #42dfff;
}

.input-area {
  display: flex;
  gap: 10px;
  padding: 15px;
  border-top: 1px solid #164052;
}

input {
  flex: 1;
  min-width: 0;
  background: #071522;
  border: 1px solid #1b4a60;
  color: white;
  padding: 14px;
  border-radius: 7px;
  outline: none;
}

input:focus {
  border-color: #48eaff;
}

button {
  background: #0a2b40;
  border: 1px solid #1c7596;
  color: #73edff;
  padding: 12px 16px;
  border-radius: 7px;
  cursor: pointer;
  transition: .2s;
}

button:hover {
  background: #124763;
  box-shadow: 0 0 15px #00bfff33;
}

.controls {
  display: flex;
  justify-content: center;
  flex-wrap: wrap;
  gap: 12px;
  margin: 25px 0;
}

footer {
  text-align: center;
  color: #476779;
  font-size: 11px;
  letter-spacing: 2px;
  padding: 25px;
}

@media (max-width: 800px) {
  .dashboard {
    grid-template-columns: 1fr;
  }

  .orb-area {
    grid-row: 1;
  }

  .orb {
    width: 180px;
    height: 180px;
  }

  header {
    padding: 18px;
  }

  .message {
    max-width: 95%;
  }
}
</style>
</head>

<body>

<header>
  <div class="logo">
    J.A.R.V.I.S.
    <span>PERSONAL AI SYSTEM</span>
  </div>
  <div class="status" id="status">● ONLINE</div>
</header>

<main>

  <section class="dashboard">

    <div class="panel">
      <h3>SYSTEEMSTATUS</h3>
      <div class="metric">ONLINE</div>
      <div class="small">AI-interface actief</div>
      <div class="small" style="margin-top:12px">
        Spraakmodule: <span id="voiceStatus">Gereed</span>
      </div>
    </div>

    <div class="orb-area">
      <div class="orb" id="orb">
        <div class="orb-core"></div>
      </div>
      <div class="orb-label" id="orbLabel">
        JARVIS STANDBY
      </div>
    </div>

    <div class="panel">
      <h3>ASSISTENT</h3>
      <div class="metric">J.A.R.V.I.S.</div>
      <div class="small">Just A Rather Very Intelligent System</div>
      <div class="small" style="margin-top:12px">
        Interface v1.0
      </div>
    </div>

  </section>

  <div class="controls">
    <button onclick="startListening()">🎙 Spraak</button>
    <button onclick="speakLast()">🔊 Spreek antwoord</button>
    <button onclick="clearChat()">↻ Nieuwe sessie</button>
  </div>

  <section class="chat">

    <div class="chat-header">
      <span>NEURALE COMMUNICATIE</span>
      <span>SECURE CHANNEL</span>
    </div>

    <div class="messages" id="messages">
      <div class="message ai">
        <b>J.A.R.V.I.S.</b>
        Goedemorgen. JARVIS-interface is online.
        Waarmee kan ik u helpen?
      </div>
    </div>

    <form class="input-area" onsubmit="sendMessage(event)">
      <input
        id="userInput"
        placeholder="Typ een opdracht..."
        autocomplete="off"
      >
      <button type="submit">Verstuur</button>
    </form>

  </section>

</main>

<footer>
  J.A.R.V.I.S. INTERFACE // AI SYSTEM
</footer>

<script>
const messages = document.getElementById("messages");
const input = document.getElementById("userInput");
const orb = document.getElementById("orb");
const orbLabel = document.getElementById("orbLabel");
const status = document.getElementById("status");

let lastAnswer = "JARVIS staat tot uw beschikking.";
let recognition = null;

function addMessage(text, type) {
  const message = document.createElement("div");
  message.className = "message " + type;

  const label = document.createElement("b");
  label.textContent = type === "user" ? "U" : "J.A.R.V.I.S.";

  const content = document.createElement("div");
  content.textContent = text;

  message.appendChild(label);
  message.appendChild(content);

  messages.appendChild(message);
  messages.scrollTop = messages.scrollHeight;
}

function setState(state, label) {
  orb.className = "orb " + state;
  orbLabel.textContent = label;
  status.textContent = state === "thinking"
    ? "● PROCESSING"
    : state === "listening"
    ? "● LISTENING"
    : "● ONLINE";
}

function sendMessage(event) {
  event.preventDefault();

  const text = input.value.trim();
  if (!text) return;

  input.value = "";
  addMessage(text, "user");

  setState("thinking", "JARVIS ANALYSEERT");

  setTimeout(() => {
    const answer = getDemoResponse(text);
    lastAnswer = answer;

    addMessage(answer, "ai");
    setState("", "JARVIS STANDBY");
  }, 700);
}

// Demo-antwoorden.
// Vervang deze functie later door een echte AI-backend.
function getDemoResponse(text) {
  const query = text.toLowerCase();

  if (query.includes("hallo") || query.includes("hey")) {
    return "Hallo. Ik ben online en klaar om u te helpen.";
  }

  if (query.includes("tijd")) {
    return "De huidige tijd is " +
      new Date().toLocaleTimeString("nl-NL", {
        hour: "2-digit",
        minute: "2-digit"
      }) + ".";
  }

  if (query.includes("datum")) {
    return "Vandaag is het " +
      new Date().toLocaleDateString("nl-NL") + ".";
  }

  if (query.includes("wie ben")) {
    return "Ik ben JARVIS, uw persoonlijke AI-interface.";
  }

  if (query.includes("status")) {
    return "Alle interface-modules zijn operationeel.";
  }

  if (query.includes("grap")) {
    return "Waarom kan een computer nooit verdwalen? " +
      "Omdat hij altijd zijn Windows heeft.";
  }

  return "Opdracht ontvangen. Deze demo gebruikt momenteel " +
    "vooraf ingestelde antwoorden. Koppel een AI-model aan " +
    "de backend om echte gesprekken mogelijk te maken.";
}

function startListening() {
  const SpeechRecognition =
    window.SpeechRecognition ||
    window.webkitSpeechRecognition;

  if (!SpeechRecognition) {
    alert("Spraakherkenning wordt niet ondersteund. " +
      "Gebruik Chrome of Edge.");
    return;
  }

  recognition = new SpeechRecognition();
  recognition.lang = "nl-NL";
  recognition.continuous = false;
  recognition.interimResults = false;

  recognition.onstart = () => {
    setState("listening", "IK LUISTER");
    document.getElementById("voiceStatus").textContent =
      "Luistert...";
  };

  recognition.onresult = (event) => {
    input.value = event.results[0][0].transcript;
    document.getElementById("voiceStatus").textContent =
      "Spraak herkend";
    input.form.requestSubmit();
  };

  recognition.onerror = () => {
    setState("", "JARVIS STANDBY");
    document.getElementById("voiceStatus").textContent =
      "Niet beschikbaar";
  };
  <input id="userInput" placeholder="Typ een opdracht...">
<button onclick="sendMessage()">Verstuur</button> 

  recognition.onend = () => {
    setState("", "JARVIS STANDBY");
  };

  recognition.start();
}

function speakLast() {
  if (!("speechSynthesis" in window)) {
    alert("Spraakuitvoer wordt niet ondersteund.");
    return;
  }

  speechSynthesis.cancel();

  const speech = new SpeechSynthesisUtterance(lastAnswer);
  speech.lang = "nl-NL";
  speech.rate = 1;
  speech.pitch = 0.9;

  speechSynthesis.speak(speech);
}

function clearChat() {
  messages.innerHTML = "";
  lastAnswer = "Nieuwe sessie gestart.";
  addMessage("Nieuwe sessie gestart. Waarmee kan ik helpen?", "ai");
  setState("", "JARVIS STANDBY");
}
</script>

</body>
</html>

