# neko-ai.
<!DOCTYPE html>
<html lang="pt-BR">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Neko AI</title>
<style>
* { box-sizing: border-box; }
body {
  margin: 0;
  background: #080b12;
  color: #f1f5ff;
  font-family: Arial, sans-serif;
  min-height: 100vh;
  display: flex;
  flex-direction: column;
}
header {
  padding: 19px;
  border-bottom: 1px solid #202a3b;
  display: flex;
  align-items: center;
  gap: 12px;
}
.logo {
  background: #102b52;
  color: #55aaff;
  border-radius: 12px;
  padding: 10px;
  font-weight: bold;
}
header h2 { margin: 0; font-size: 19px; }
.status { color: #8495ad; font-size: 11px; }
main {
  flex: 1;
  width: 100%;
  max-width: 760px;
  margin: auto;
  padding: 25px 18px;
  display: flex;
  flex-direction: column;
}
.welcome {
  margin: auto 0;
  text-align: center;
}
.welcome .symbol {
  font-size: 48px;
  color: #399aff;
}
.welcome h1 { font-size: 28px; }
.welcome p { color: #91a0b7; }
#messages {
  display: flex;
  flex-direction: column;
  gap: 15px;
  margin-bottom: 20px;
}
.message {
  padding: 14px 16px;
  border-radius: 15px;
  max-width: 88%;
  line-height: 1.5;
  overflow-wrap: anywhere;
}
.user {
  background: #15345b;
  align-self: flex-end;
}
.bot {
  background: #151c29;
  align-self: flex-start;
}
form {
  display: flex;
  gap: 9px;
  padding: 10px;
  border: 1px solid #29384f;
  border-radius: 16px;
  background: #101723;
}
input {
  flex: 1;
  min-width: 0;
  background: transparent;
  border: none;
  outline: none;
  color: white;
  font-size: 15px;
}
button {
  background: #2489ed;
  color: white;
  border: none;
  border-radius: 11px;
  padding: 12px 16px;
  font-weight: bold;
}
footer {
  text-align: center;
  padding: 15px;
  color: #65748a;
  font-size: 11px;
}
</style>
</head>
<body>

<header>
  <div class="logo">N</div>
  <div>
    <h2>Neko AI</h2>
    <div class="status">Seu assistente inteligente</div>
  </div>
</header>

<main>
  <section class="welcome" id="welcome">
    <div class="symbol">✦</div>
    <h1>Olá! Bem-vindo ao Neko AI.</h1>
    <p>O que você gostaria de descobrir hoje?</p>
  </section>

  <section id="messages"></section>

  <form id="chat">
    <input id="question"
      placeholder="Pergunte alguma coisa..."
      autocomplete="off" required>
    <button type="submit">Enviar</button>
  </form>
</main>

<footer>
  Neko AI · Seu espaço de conhecimento
</footer>

<script>
const form = document.getElementById("chat");
const input = document.getElementById("question");
const messages = document.getElementById("messages");
const welcome = document.getElementById("welcome");

form.addEventListener("submit", function(event) {
  event.preventDefault();

  const question = input.value.trim();
  if (!question) return;

  welcome.style.display = "none";

  const userMessage = document.createElement("div");
  userMessage.className = "message user";
  userMessage.textContent = question;
  messages.appendChild(userMessage);

  const botMessage = document.createElement("div");
  botMessage.className = "message bot";
  botMessage.textContent =
    "Sua mensagem foi recebida! Minha conexão com o modelo de inteligência artificial será configurada na próxima etapa.";
  messages.appendChild(botMessage);

  input.value = "";
});
</script>

</body>
</html>

<!DOCTYPE html>
<html lang="pt-BR">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Neko AI</title>
<style>
* { box-sizing: border-box; }
body {
  margin: 0;
  background: #080b12;
  color: #f1f5ff;
  font-family: Arial, sans-serif;
  min-height: 100vh;
  display: flex;
  flex-direction: column;
}
header {
  padding: 19px;
  border-bottom: 1px solid #202a3b;
  display: flex;
  align-items: center;
  gap: 12px;
}
.logo {
  background: #102b52;
  color: #55aaff;
  border-radius: 12px;
  padding: 10px;
  font-weight: bold;
}
header h2 { margin: 0; font-size: 19px; }
.status { color: #8495ad; font-size: 11px; }
main {
  flex: 1;
  width: 100%;
  max-width: 760px;
  margin: auto;
  padding: 25px 18px;
  display: flex;
  flex-direction: column;
}
.welcome {
  margin: auto 0;
  text-align: center;
}
.welcome .symbol {
  font-size: 48px;
  color: #399aff;
}
.welcome h1 { font-size: 28px; }
.welcome p { color: #91a0b7; }
#messages {
  display: flex;
  flex-direction: column;
  gap: 15px;
  margin-bottom: 20px;
}
.message {
  padding: 14px 16px;
  border-radius: 15px;
  max-width: 88%;
  line-height: 1.5;
  overflow-wrap: anywhere;
}
.user {
  background: #15345b;
  align-self: flex-end;
}
.bot {
  background: #151c29;
  align-self: flex-start;
}
form {
  display: flex;
  gap: 9px;
  padding: 10px;
  border: 1px solid #29384f;
  border-radius: 16px;
  background: #101723;
}
input {
  flex: 1;
  min-width: 0;
  background: transparent;
  border: none;
  outline: none;
  color: white;
  font-size: 15px;
}
button {
  background: #2489ed;
  color: white;
  border: none;
  border-radius: 11px;
  padding: 12px 16px;
  font-weight: bold;
}
footer {
  text-align: center;
  padding: 15px;
  color: #65748a;
  font-size: 11px;
}
</style>
</head>
<body>

<header>
  <div class="logo">N</div>
  <div>
    <h2>Neko AI</h2>
    <div class="status">Seu assistente inteligente</div>
  </div>
</header>

<main>
  <section class="welcome" id="welcome">
    <div class="symbol">✦</div>
    <h1>Olá! Bem-vindo ao Neko AI.</h1>
    <p>O que você gostaria de descobrir hoje?</p>
  </section>

  <section id="messages"></section>

  <form id="chat">
    <input id="question"
      placeholder="Pergunte alguma coisa..."
      autocomplete="off" required>
    <button type="submit">Enviar</button>
  </form>
</main>

<footer>
  Neko AI · Seu espaço de conhecimento
</footer>

<script>
const form = document.getElementById("chat");
const input = document.getElementById("question");
const messages = document.getElementById("messages");
const welcome = document.getElementById("welcome");

form.addEventListener("submit", function(event) {
  event.preventDefault();

  const question = input.value.trim();
  if (!question) return;

  welcome.style.display = "none";

  const userMessage = document.createElement("div");
  userMessage.className = "message user";
  userMessage.textContent = question;
  messages.appendChild(userMessage);

  const botMessage = document.createElement("div");
  botMessage.className = "message bot";
  botMessage.textContent =
    "Sua mensagem foi recebida! Minha conexão com o modelo de inteligência artificial será configurada na próxima etapa.";
  messages.appendChild(botMessage);

  input.value = "";
});
</script>

</body>
</html>
