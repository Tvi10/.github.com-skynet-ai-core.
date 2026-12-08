
<!DOCTYPE html>
<html lang="nl">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>J.A.R.V.I.S. AI Interface</title>

<style>
* {
  box-sizing: border-box;
}

body {
  margin: 0;
  min-height: 100vh;
  background: #030912;
  color: #d9faff;
  font-family: "Segoe UI", Arial, sans-serif;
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
  color: #5deaff;
  font-size: 22px;
  font-weight: 700;
  letter-spacing: 5px;
}

.logo span {
  display: block;
  color: #8299a8;
  font-size: 11px;
  letter-spacing: 3px;
  margin-top: 5px;
}

.status {
  color: #70ffcc;
  font-size: 12px;
  letter-spacing: 2px;
}

main {
  max-width: 1200px;
  margin: auto;
  padding: 30px 20px;
}

.dashboard {
  display: grid;
  grid-template-columns: 1fr 1.5fr 1fr;
  gap: 20px;
  align-items: center;
}

.panel {
  border: 1px solid #164052;
  background: rgba(8, 24, 38, .8);
  padding: 20px;
  border-radius: 12px;
  min-height: 190px;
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
  line-height: 1.6;
}

/* Wereldbol */

.orb-area {
  text-align: center;
  padding: 25px 0;
}

.orb {
  width: 250px;
  height: 250px;
  margin: auto;
  position: relative;
  display: grid;
  place-items: center;
  overflow: visible;
}

.globe {
  width: 210px;
  height: 210px;
  position: relative;
  border-radius: 50%;
  overflow: hidden;

  background:
    radial-gradient(
      circle at 35% 30%,
      rgba(100, 235, 255, .25),
      rgba(0, 100, 220, .12) 45%,
      rgba(0, 30, 90, .35) 75%,
      transparent 100%
    );

  border: 1px solid rgba(70, 220, 255, .8);

  box-shadow:
    0 0 20px rgba(0, 180, 255, .5),
    inset 0 0 30px rgba(0, 180, 255, .3);

  animation: globeRotate 18s linear infinite;
}

.globe-grid {
  position: absolute;
  inset: 0;
  border-radius: 50%;

  background:
    repeating-linear-gradient(
      0deg,
      transparent 0px,
      transparent 24px,
      rgba(80, 220, 255, .35) 25px,
      transparent 26px
    );

  border-left: 2px solid rgba(80, 220, 255, .6);
  border-right: 2px solid rgba(80, 220, 255, .6);
}

.globe-grid::before {
  content: "";
  position: absolute;
  inset: 0;
  border-radius: 50%;
  border: 1px solid rgba(80, 220, 255, .5);
  transform: scaleX(.45);
}

.globe-grid::after {
  content: "";
  position: absolute;
  inset: 0;
  border-radius: 50%;
  border: 1px solid rgba(80, 220, 255, .5);
  transform: scaleY(.45);
}

.continents {
  position: absolute;
  width: 100%;
  height: 100%;
  fill: rgba(40, 190, 255, .35);
  stroke: rgba(100, 240, 255, .9);
  stroke-width: 1.5;
  filter: drop-shadow(0 0 5px #00bfff);
}

.globe::after {
  content: "";
  position: absolute;
  inset: 0;
  border-radius: 50%;

  background: linear-gradient(
    120deg,
    transparent 20%,
    rgba(100, 240, 255, .25) 50%,
    transparent 75%
  );

  animation: hologramLight 4s ease-in-out infinite;
}

/* Wereldbol tijdens AI-reactie */

.orb.thinking .globe {
  animation-duration: 5s;

  box-shadow:
    0 0 40px rgba(0, 200, 255, .8),
    inset 0 0 45px rgba(0, 180, 255, .5);
}

.orb.listening .globe {
  box-shadow:
    0 0 35px rgba(0, 255, 220, .8),
    inset 0 0 40px rgba(0, 180, 255, .5);
}

@keyframes globeRotate {
  from {
    transform: rotate(0deg);
  }

  to {
    transform: rotate(360deg);
  }
}

@keyframes hologramLight {
  0%, 100% {
    opacity: .3;
  }

  50% {
    opacity: 1;
  }
}

.orb-label {
  margin-top: 15px;
  color: #66eaff;
  font-size: 12px;
  letter-spacing: 4px;
}

/* Vervolgvragen rond de wereldbol */

.followups {
  position: absolute;
  inset: 0;
  z-index: 5;
  pointer-events: none;
}

.followup {
  position: absolute;
  width: 145px;
  min-height: 34px;

  padding: 8px 10px;
  border: 1px solid rgba(65, 220, 255, .75);
  border-radius: 6px;

  background: rgba(0, 35, 70, .65);
  backdrop-filter: blur(5px);

  color: #a9f5ff;
  font-size: 11px;
  text-align: center;

  box-shadow:
    0 0 12px rgba(0, 190, 255, .2),
    inset 0 0 10px rgba(0, 190, 255, .08);

  cursor: pointer;
  pointer-events: auto;

  animation: followupAppear .5s ease forwards;
  transition: .2s;
}

.followup:hover {
  background: rgba(0, 120, 190, .7);
  box-shadow: 0 0 20px rgba(0, 220, 255, .6);
  transform: scale(1.05);
}

.followup:nth-child(1) {
  top: 0%;
  left: -30%;
}

.followup:nth-child(2) {
  top: 45%;
  right: -35%;
}

.followup:nth-child(3) {
  bottom: 0%;
  left: -15%;
}

@keyframes followupAppear {
  from {
    opacity: 0;
    transform: translateY(10px);
  }

  to {
    opacity: 1;
    transform: translateY(0);
  }
}

/* Knoppen */

.controls {
  display: flex;
  justify-content: center;
  flex-wrap: wrap;
  gap: 12px;
  margin: 25px 0;
}

button {
  background: #0a2b40;
  border: 1px solid #1c7596;
  color: #73edff;
  padding: 12px 16px;
  border-radius: 7px;
  cursor: pointer;
  transition: .2s;
  font-family: inherit;
}

button:hover {
  background: #124763;
  box-shadow: 0 0 15px #00bfff33;
}

/* Chat */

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
  gap: 10px;

  font-size: 12px;
  letter-spacing: 2px;
  color: #6deaff;
}

.messages {
  height: 280px;
  overflow-y: auto;
  padding: 20px;
}

.message {
  margin-bottom: 16px;
  max-width: 85%;
  line-height: 1.5;
  font-size: 14px;
  overflow-wrap: anywhere;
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
  font-size: 14px;
}

input:focus {
  border-color: #48eaff;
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
    width: 230px;
    height: 230px;
  }

  .globe {
    width: 190px;
    height: 190px;
  }

  header {
    padding: 18px;
  }

  .message {
    max-width: 95%;
  }
}

@media (max-width: 600px) {
  .followup {
    width: 115px;
    font-size: 10px;
  }

  .followup:nth-child(1) {
    left: -5%;
  }

  .followup:nth-child(2) {
    right: -5%;
  }

  .followup:nth-child(3) {
    left: 0;
    bottom: -10%;
  }

  .chat-header {
    font-size: 10px;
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

      <div class="small">
        AI-interface actief
      </div>

      <div class="small" style="margin-top:12px">
        Spraakmodule:
        <span id="voiceStatus">Gereed</span>
      </div>
    </div>

    <div class="orb-area">

      <div class="orb" id="orb">

        <div class="globe">

          <div class="globe-grid"></div>

          <svg
            class="continents"
            viewBox="0 0 200 200"
            xmlns="http://www.w3.org/2000/svg">

            <path d="M35 55 L55 35 L80 42 L90 60
                     L75 75 L65 95 L45 85 Z"/>

            <path d="M75 100 L95 110 L105 135
                     L90 170 L80 145 L70 120 Z"/>

            <path d="M110 45 L135 35 L165 50
                     L175 75 L150 85 L140 105
                     L120 90 L105 70 Z"/>

            <path d="M125 105 L150 115 L145 145
                     L130 165 L115 140 Z"/>

          </svg>

        </div>

        <!-- Vervolgvragen verschijnen hier -->
        <div class="followups" id="followups"></div>

      </div>

      <div class="orb-label" id="orbLabel">
        JARVIS STANDBY
      </div>

    </div>

    <div class="panel">
      <h3>ASSISTENT</h3>

      <div class="metric">J.A.R.V.I.S.</div>

      <div class="small">
        Just A Rather Very Intelligent System
      </div>

      <div class="small" style="margin-top:12px">
        Interface v2.0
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

    <form class="input-area" id="chatForm">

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
const followups = document.getElementById("followups");
const voiceStatus = document.getElementById("voiceStatus");

let lastAnswer = "JARVIS staat tot uw beschikking.";
let recognition = null;

/* Chatbericht toevoegen */

function addMessage(text, type) {
  const message = document.createElement("div");
  message.className = "message " + type;

  const label = document.createElement("b");
  label.textContent =
    type === "user" ? "U" : "J.A.R.V.I.S.";

  const content = document.createElement("div");
  content.textContent = text;

  message.appendChild(label);
  message.appendChild(content);

  messages.appendChild(message);
  messages.scrollTop = messages.scrollHeight;
}

/* Status van JARVIS */

function setState(state, label) {
  orb.className = "orb " + state;
  orbLabel.textContent = label;

  status.textContent =
    state === "thinking"
      ? "● JARVIS REAGEERT"
      : state === "listening"
      ? "● IK LUISTER"
      : "● ONLINE";
}

/* Demo-AI-antwoorden */

function getDemoResponse(text) {
  const query = text.toLowerCase();

  if (
    query.includes("hallo") ||
    query.includes("hey") ||
    query.includes("goedemorgen")
  ) {
    return "Goedendag. Ik ben online en klaar om u te helpen.";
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

  if (query.includes("ruimte") || query.includes("planeet")) {
    return "Het zonnestelsel bestaat uit de zon en acht planeten. " +
      "Mercurius, Venus, Aarde, Mars, Jupiter, Saturnus, Uranus " +
      "en Neptunus.";
  }

  if (query.includes("mars")) {
    return "Mars is de vierde planeet vanaf de zon. " +
      "Hij staat bekend als de rode planeet.";
  }

  if (query.includes("jupiter")) {
    return "Jupiter is de grootste planeet in ons zonnestelsel.";
  }

  if (query.includes("grap")) {
    return "Waarom kan een computer nooit verdwalen? " +
      "Omdat hij altijd zijn Windows heeft.";
  }

  if (query.includes("ai") || query.includes("kunstmatige intelligentie")) {
    return "Kunstmatige intelligentie is technologie waarmee " +
      "computers taken uitvoeren die normaal menselijke " +
      "intelligentie vereisen.";
  }

  return "Opdracht ontvangen. Deze versie gebruikt demo-antwoorden. " +
    "Koppel een AI-model aan de backend om echte gesprekken mogelijk te maken.";
}

/* Vervolgvragen genereren */

function getFollowupSuggestions(question) {
  const query = question.toLowerCase();

  if (
    query.includes("ruimte") ||
    query.includes("planeet") ||
    query.includes("zon") ||
    query.includes("mars") ||
    query.includes("jupiter")
  ) {
    return [
      "Welke planeten zijn er?",
      "Vertel over Mars",
      "Hoe groot is Jupiter?"
    ];
  }

  if (
    query.includes("computer") ||
    query.includes("ai") ||
    query.includes("technologie")
  ) {
    return [
      "Hoe werkt dat?",
      "Wat kan AI nog meer?",
      "Geef een voorbeeld"
    ];
  }

  if (query.includes("tijd") || query.includes("datum")) {
    return [
      "Hoe laat is het in Londen?",
      "Wat is de datum morgen?",
      "Vertel me meer"
    ];
  }

  return [
    "Vertel me meer",
    "Leg het eenvoudiger uit",
    "Geef een voorbeeld"
  ];
}

/* Vervolgvragen op de wereldbol plaatsen */

function showFollowups(question) {
  followups.innerHTML = "";

  const suggestions = getFollowupSuggestions(question);

  suggestions.forEach((suggestion) => {
    const button = document.createElement("button");

    button.className = "followup";
    button.textContent = suggestion;

    button.onclick = () => {
      input.value = suggestion;
      document.getElementById("chatForm").requestSubmit();
    };

    followups.appendChild(button);
  });
}

/* Bericht versturen */

document.getElementById("chatForm").addEventListener(
  "submit",
  function(event) {
    event.preventDefault();

    const text = input.value.trim();

    if (!text) return;

    input.value = "";

    addMessage(text, "user");

    // Oude vervolgvragen verwijderen
    followups.innerHTML = "";

    setState("thinking", "JARVIS ANALYSEERT");

    setTimeout(() => {
      const answer = getDemoResponse(text);

      lastAnswer = answer;

      addMessage(answer, "ai");

      // Vervolgvragen verschijnen na het antwoord
      showFollowups(text);

      setState("", "JARVIS STANDBY");

    }, 700);
  }
);

/* Spraakherkenning */

function startListening() {
  const SpeechRecognition =
    window.SpeechRecognition ||
    window.webkitSpeechRecognition;

  if (!SpeechRecognition) {
    alert(
      "Spraakherkenning wordt niet ondersteund. " +
      "Gebruik Chrome of Edge."
    );
    return;
  }

  recognition = new SpeechRecognition();
  recognition.lang = "nl-NL";
  recognition.continuous = false;
  recognition.interimResults = false;

  recognition.onstart = () => {
    setState("listening", "IK LUISTER");
    voiceStatus.textContent = "Luistert...";
  };

  recognition.onresult = (event) => {
    input.value = event.results[0][0].transcript;

    voiceStatus.textContent = "Spraak herkend";

    document.getElementById("chatForm").requestSubmit();
  };

  recognition.onerror = () => {
    setState("", "JARVIS STANDBY");
    voiceStatus.textContent = "Niet beschikbaar";
  };

  recognition.onend = () => {
    setState("", "JARVIS STANDBY");
  };

  recognition.start();
}

/* JARVIS laten spreken */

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

/* Nieuwe sessie */

function clearChat() {
  messages.innerHTML = "";
  followups.innerHTML = "";

  lastAnswer = "Nieuwe sessie gestart.";

  addMessage(
    "Nieuwe sessie gestart. Waarmee kan ik helpen?",
    "ai"
  );

  setState("", "JARVIS STANDBY");
}
</script>

</body>
</html>
