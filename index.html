
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>DevToolkit | Developer Tools</title>
<style>
:root {
  --bg: #0c1020;
  --panel: #171d32;
  --panel2: #202943;
  --purple: #a78bfa;
  --teal: #5eead4;
  --text: #f5f3ff;
  --muted: #a5b0ca;
}
* { box-sizing: border-box; }
body {
  margin: 0;
  background: var(--bg);
  color: var(--text);
  font-family: Arial, sans-serif;
}
header {
  padding: 30px 7%;
  border-bottom: 1px solid #29314b;
  display: flex;
  justify-content: space-between;
  align-items: center;
  flex-wrap: wrap;
  gap: 15px;
}
.logo { font-size: 25px; font-weight: bold; }
.logo span { color: var(--purple); }
header p { color: var(--muted); font-size: 13px; }
main { max-width: 1100px; margin: 45px auto; padding: 0 20px; }
.intro { margin-bottom: 30px; }
.intro h1 { font-size: 34px; }
.intro p { color: var(--muted); }
.tools {
  display: grid;
  grid-template-columns: repeat(auto-fit,minmax(290px,1fr));
  gap: 20px;
}
.card {
  background: var(--panel);
  border: 1px solid #303956;
  border-radius: 16px;
  padding: 23px;
}
.card h2 { font-size: 19px; margin-top: 0; }
.card p { color: var(--muted); font-size: 13px; }
textarea, input, select {
  width: 100%;
  background: #0c1325;
  color: white;
  border: 1px solid #394562;
  border-radius: 9px;
  padding: 12px;
  margin: 8px 0;
  font: inherit;
}
textarea { min-height: 110px; resize: vertical; }
button {
  background: var(--purple);
  color: #171329;
  border: 0;
  padding: 11px 16px;
  border-radius: 8px;
  font-weight: bold;
  cursor: pointer;
  margin: 5px 4px 5px 0;
}
button:hover { filter: brightness(1.12); }
.secondary { background: var(--teal); }
.result { color: var(--teal); overflow-wrap: anywhere; }
.stats { display:flex; gap:25px; flex-wrap:wrap; color:var(--teal); }
footer {
  text-align: center;
  color: var(--muted);
  padding: 35px 15px;
  font-size: 13px;
}
</style>
</head>
<body>
<header>
  <div class="logo">🛠️ Dev<span>Toolkit</span></div>
  <p>Free tools for developers and creators</p>
</header>

<main>
  <section class="intro">
    <h1>Your everyday developer toolkit.</h1>
    <p>Simple, useful tools. No account required. Everything runs in your browser.</p>
  </section>

  <section class="tools">

    <div class="card">
      <h2>📝 Word Counter</h2>
      <p>Count words and characters instantly.</p>
      <textarea id="wordsInput" placeholder="Write something..."></textarea>
      <div class="stats">
        <span>Words: <b id="wordCount">0</b></span>
        <span>Characters: <b id="charCount">0</b></span>
      </div>
    </div>

    <div class="card">
      <h2>📦 JSON Formatter</h2>
      <p>Format and validate JSON data.</p>
      <textarea id="jsonInput" placeholder='{"name":"DevToolkit","version":1}'></textarea>
      <button onclick="formatJSON()">Format JSON</button>
      <button class="secondary" onclick="minifyJSON()">Minify</button>
      <p class="result" id="jsonResult" aria-live="polite"></p>
    </div>

    <div class="card">
      <h2>🔐 Password Generator</h2>
      <p>Create a random password securely in your browser.</p>
      <input type="number" id="passLength" value="16" min="8" max="64">
      <button onclick="generatePassword()">Generate password</button>
      <p class="result" id="passwordResult" aria-live="polite"></p>
      <button class="secondary" onclick="copyText('passwordResult')">Copy password</button>
    </div>

    <div class="card">
      <h2>🔤 Text Case Converter</h2>
      <p>Change your text to different formats.</p>
      <textarea id="caseInput" placeholder="Enter your text..."></textarea>
      <button onclick="convertCase('upper')">UPPERCASE</button>
      <button onclick="convertCase('lower')">lowercase</button>
      <button onclick="convertCase('title')">Title Case</button>
      <p class="result" id="caseResult" aria-live="polite"></p>
      <button class="secondary" onclick="copyText('caseResult')">Copy result</button>
    </div>

    <div class="card">
      <h2>🔗 URL Encoder / Decoder</h2>
      <p>Encode or decode text for URLs.</p>
      <textarea id="urlInput" placeholder="Enter URL text..."></textarea>
      <button onclick="urlConvert('encode')">Encode</button>
      <button class="secondary" onclick="urlConvert('decode')">Decode</button>
      <p class="result" id="urlResult" aria-live="polite"></p>
      <button class="secondary" onclick="copyText('urlResult')">Copy result</button>
    </div>

  </section>
</main>

<footer>
  DevToolkit · Free tools for everyone · Made with care ❤️
</footer>

<script>
const wordsInput = document.getElementById("wordsInput");

wordsInput.addEventListener("input", () => {
  const value = wordsInput.value;
  document.getElementById("wordCount").textContent =
    value.trim() ? value.trim().split(/\s+/).length : 0;
  document.getElementById("charCount").textContent = value.length;
});

function formatJSON() {
  try {
    const data = JSON.parse(document.getElementById("jsonInput").value);
    document.getElementById("jsonInput").value =
      JSON.stringify(data, null, 2);
    document.getElementById("jsonResult").textContent = "✓ Valid JSON!";
  } catch (error) {
    document.getElementById("jsonResult").textContent =
      "Invalid JSON: " + error.message;
  }
}

function minifyJSON() {
  try {
    const data = JSON.parse(document.getElementById("jsonInput").value);
    document.getElementById("jsonInput").value = JSON.stringify(data);
    document.getElementById("jsonResult").textContent = "✓ Minified!";
  } catch (error) {
    document.getElementById("jsonResult").textContent =
      "Invalid JSON: " + error.message;
  }
}

function generatePassword() {
  const length = Number(document.getElementById("passLength").value);
  if (!Number.isInteger(length) || length < 8 || length > 64) {
    document.getElementById("passwordResult").textContent =
      "Choose a length between 8 and 64.";
    return;
  }
  const chars = "ABCDEFGHIJKLMNOPQRSTUVWXYZabcdefghijklmnopqrstuvwxyz0123456789!@#$%^&*";
  const random = new Uint32Array(length);
  crypto.getRandomValues(random);
  let password = "";
  for (const n of random) password += chars[n % chars.length];
  document.getElementById("passwordResult").textContent = password;
}

function convertCase(type) {
  const text = document.getElementById("caseInput").value;
  let result = text;
  if (type === "upper") result = text.toUpperCase();
  if (type === "lower") result = text.toLowerCase();
  if (type === "title") {
    result = text.toLowerCase().replace(/\b\w/g, c => c.toUpperCase());
  }
  document.getElementById("caseResult").textContent = result;
}

function urlConvert(type) {
  const text = document.getElementById("urlInput").value;
  try {
    document.getElementById("urlResult").textContent =
      type === "encode" ? encodeURIComponent(text) : decodeURIComponent(text);
  } catch {
    document.getElementById("urlResult").textContent =
      "Invalid encoded URL text.";
  }
}

async function copyText(id) {
  const text = document.getElementById(id).textContent;
  if (!text) return;
  try {
    await navigator.clipboard.writeText(text);
    alert("Copied!");
  } catch {
    alert("Copy unavailable. Please select and copy the text manually.");
  }
}
</script>
</body>
</html>
