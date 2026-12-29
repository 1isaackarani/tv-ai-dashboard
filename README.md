# tv-ai-dashboard
Index.html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>TV AI Dashboard</title>
  <style>
    :root {
      --bg-dark: #07131e;
      --card-bg: rgba(16, 40, 56, 0.65);
      --card-border: rgba(46, 204, 113, 0.28);
      --emerald: #2ecc71;
      --cyan: #38bdf8;
      --text-main: #f1f5f9;
      --text-muted: #94a3b8;
      --focus-ring: #34d399;
    }

    * {
      box-sizing: border-box;
      margin: 0;
      padding: 0;
    }

    body {
      width: 100vw;
      height: 100vh;
      overflow: hidden;
      font-family: system-ui, -apple-system, "Segoe UI", Roboto, sans-serif;
      color: var(--text-main);
      background: radial-gradient(circle at top left, #0f3b3e 0%, var(--bg-dark) 55%, #050b14 100%);
      padding: 28px 36px;
      display: grid;
      grid-template-rows: auto 1fr auto;
      gap: 24px;
    }

    .card {
      background: var(--card-bg);
      border: 2px solid var(--card-border);
      border-radius: 24px;
      backdrop-filter: blur(8px);
      -webkit-backdrop-filter: blur(8px);
      padding: 28px 32px;
      box-shadow: 0 12px 32px rgba(0, 0, 0, 0.4);
    }

    header {
      display: flex;
      justify-content: space-between;
      align-items: center;
    }

    .clock-group h1 {
      font-size: 64px;
      font-weight: 700;
      letter-spacing: -1px;
      line-height: 1;
      color: #ffffff;
    }

    .clock-group p {
      font-size: 26px;
      color: var(--emerald);
      margin-top: 6px;
      font-weight: 500;
    }

    .status-badge {
      display: flex;
      align-items: center;
      gap: 14px;
      font-size: 24px;
      color: var(--text-muted);
      background: rgba(15, 23, 42, 0.6);
      padding: 14px 24px;
      border-radius: 999px;
      border: 2px solid rgba(56, 189, 248, 0.3);
    }

    .dot {
      width: 16px;
      height: 16px;
      border-radius: 50%;
      background: var(--emerald);
      box-shadow: 0 0 12px var(--emerald);
    }

    main {
      display: grid;
      grid-template-columns: 2fr 1fr;
      gap: 24px;
      min-height: 0;
    }

    .ai-panel {
      display: flex;
      flex-direction: column;
      justify-content: space-between;
      min-height: 0;
    }

    .panel-header {
      display: flex;
      justify-content: space-between;
      align-items: center;
      margin-bottom: 18px;
    }

    .panel-title {
      font-size: 32px;
      font-weight: 700;
      color: var(--cyan);
      display: flex;
      align-items: center;
      gap: 12px;
    }

    .ai-output {
      font-size: 30px;
      line-height: 1.48;
      color: var(--text-main);
      flex: 1;
      overflow-y: auto;
      padding-right: 8px;
    }

    .ai-output ul {
      padding-left: 34px;
      margin-top: 10px;
    }

    .ai-output li {
      margin-bottom: 12px;
    }

    .ai-meta {
      font-size: 20px;
      color: var(--text-muted);
      margin-top: 16px;
    }

    .side-panel {
      display: flex;
      flex-direction: column;
      gap: 18px;
    }

    .side-title {
      font-size: 28px;
      font-weight: 600;
      color: var(--emerald);
      margin-bottom: 4px;
    }

    button {
      width: 100%;
      padding: 20px 24px;
      font-size: 26px;
      font-weight: 600;
      color: var(--text-main);
      background: rgba(15, 41, 58, 0.85);
      border: 3px solid rgba(56, 189, 248, 0.25);
      border-radius: 18px;
      cursor: pointer;
      text-align: left;
      transition: transform 0.12s ease, border-color 0.12s ease, background 0.12s ease;
    }

    button:focus {
      outline: none;
      border-color: var(--focus-ring);
      background: rgba(46, 204, 113, 0.22);
      transform: scale(1.03);
      box-shadow: 0 0 20px rgba(52, 211, 153, 0.35);
    }

    .btn-accent {
      background: rgba(46, 204, 113, 0.18);
      border-color: rgba(46, 204, 113, 0.45);
    }

    .btn-danger {
      margin-top: auto;
      font-size: 22px;
      color: #fca5a5;
      border-color: rgba(248, 113, 113, 0.35);
    }

    footer {
      display: flex;
      justify-content: space-between;
      align-items: center;
      font-size: 22px;
      color: var(--text-muted);
      padding: 0 8px;
    }

    .modal-backdrop {
      position: fixed;
      inset: 0;
      background: rgba(5, 11, 20, 0.88);
      display: none;
      align-items: center;
      justify-content: center;
      z-index: 50;
    }

    .modal-backdrop.active {
      display: flex;
    }

    .modal {
      width: 720px;
      max-width: 90vw;
    }

    .modal h2 {
      font-size: 36px;
      margin-bottom: 16px;
      color: var(--emerald);
    }

    .modal p {
      font-size: 24px;
      color: var(--text-muted);
      margin-bottom: 20px;
      line-height: 1.4;
    }

    .modal input {
      width: 100%;
      padding: 18px 22px;
      font-size: 26px;
      border-radius: 14px;
      border: 3px solid var(--cyan);
      background: #0b1926;
      color: #ffffff;
      margin-bottom: 22px;
    }

    .modal-actions {
      display: grid;
      grid-template-columns: 1fr 1fr;
      gap: 16px;
    }
  </style>
</head>
<body>

  <header>
    <div class="clock-group">
      <h1 id="clock">--:--</h1>
      <p id="date">Loading date...</p>
    </div>
    <div class="status-badge">
      <span class="dot" id="status-dot"></span>
      <span id="status-text">Gemini Ready • Nairobi</span>
    </div>
  </header>

  <main>
    <section class="card ai-panel">
      <div>
        <div class="panel-header">
          <div class="panel-title">✨ AI Daily Brief</div>
          <div class="ai-meta" id="mode-label">Mode: Daily Summary</div>
        </div>
        <div class="ai-output" id="ai-output">
          Press <strong>OK</strong> on any mode button or wait for your daily Gemini brief to load...
        </div>
      </div>
      <div class="ai-meta" id="last-updated">Last updated: Never • Auto-refreshes every 60 mins</div>
    </section>

    <aside class="card side-panel">
      <div class="side-title">Remote Controls</div>
      <button class="btn-accent" onclick="fetchBrief('daily')">🔄 Refresh Daily Brief</button>
      <button onclick="fetchBrief('tech')">💻 Tech &amp; Coding Tip</button>
      <button onclick="fetchBrief('focus')">🎯 Focus &amp; Motivation</button>
      <button onclick="openPromptModal()">💬 Ask Custom Prompt</button>
      <button class="btn-danger" onclick="openKeyModal()">🔑 Set / Change API Key</button>
    </aside>
  </main>

  <footer>
    <div>Use D-pad ▲ ▼ to navigate • Press OK to select</div>
    <div>1080p TV Dashboard • Pure HTML/CSS/JS</div>
  </footer>

  <div class="modal-backdrop" id="key-modal">
    <div class="card modal">
      <h2>Gemini API Key</h2>
      <p>Enter your free Gemini API key. It stays saved locally on this TV browser and is never uploaded to GitHub.</p>
      <input type="password" id="api-key-input" placeholder="AIza..." />
      <div class="modal-actions">
        <button class="btn-accent" onclick="saveApiKey()">Save &amp; Start</button>
        <button onclick="closeModals()">Cancel</button>
      </div>
    </div>
  </div>

  <div class="modal-backdrop" id="prompt-modal">
    <div class="card modal">
      <h2>Ask Gemini</h2>
      <p>Type a quick question to display on your TV screen:</p>
      <input type="text" id="custom-prompt-input" placeholder="e.g., Give me 3 quick dinner ideas" />
      <div class="modal-actions">
        <button class="btn-accent" onclick="submitCustomPrompt()">Send to TV</button>
        <button onclick="closeModals()">Cancel</button>
      </div>
    </div>
  </div>

  <script>
    const MODEL = "gemini-3.5-flash-lite";
    const REFRESH_MS = 60 * 60 * 1000;

    function updateClock() {
      const now = new Date();
      document.getElementById("clock").textContent = now.toLocaleTimeString("en-KE", {
        hour: "2-digit",
        minute: "2-digit",
        hour12: true
      });
      document.getElementById("date").textContent = now.toLocaleDateString("en-KE", {
        weekday: "long",
        day: "numeric",
        month: "long",
        year: "numeric"
      });
    }
    setInterval(updateClock, 1000);
    updateClock();

    function getApiKey() {
      return localStorage.getItem("gemini_tv_api_key") || "";
    }

    function openKeyModal() {
      document.getElementById("api-key-input").value = getApiKey();
      document.getElementById("key-modal").classList.add("active");
      setTimeout(() => document.getElementById("api-key-input").focus(), 100);
    }

    function saveApiKey() {
      const key = document.getElementById("api-key-input").value.trim();
      if (!key) return;
      localStorage.setItem("gemini_tv_api_key", key);
      closeModals();
      fetchBrief("daily");
    }

    function openPromptModal() {
      document.getElementById("custom-prompt-input").value = "";
      document.getElementById("prompt-modal").classList.add("active");
      setTimeout(() => document.getElementById("custom-prompt-input").focus(), 100);
    }

    function closeModals() {
      document.querySelectorAll(".modal-backdrop").forEach(m => m.classList.remove("active"));
    }

    function escapeHtml(str) {
      return str
        .replace(/&/g, "&amp;")
        .replace(/</g, "&lt;")
        .replace(/>/g, "&gt;")
        .replace(/"/g, "&quot;");
    }

    async function callGemini(promptText, modeLabel) {
      const apiKey = getApiKey();
      if (!apiKey) {
        openKeyModal();
        return;
      }

      const output = document.getElementById("ai-output");
      const statusText = document.getElementById("status-text");
      const modeEl = document.getElementById("mode-label");

      modeEl.textContent = "Mode: " + modeLabel;
      statusText.textContent = "Thinking...";
      output.textContent = "Fetching fresh summary from Gemini...";

      try {
        const url = `https://generativelanguage.googleapis.com/v1beta/models/${MODEL}:generateContent?key=${encodeURIComponent(apiKey)}`;
        const res = await fetch(url, {
          method: "POST",
          headers: { "Content-Type": "application/json" },
          body: JSON.stringify({
            contents: [{ parts: [{ text: promptText }] }],
            generationConfig: {
              maxOutputTokens: 280
            }
          })
        });

        const data = await res.json();
        if (!res.ok) {
          throw new Error(data.error?.message || "API request failed");
        }

        const text = data.candidates?.[0]?.content?.parts?.[0]?.text || "No response received.";
        output.innerHTML = formatForTV(text);
        statusText.textContent = "Gemini Ready • Nairobi";

        const timeStr = new Date().toLocaleTimeString("en-KE", { hour: "2-digit", minute: "2-digit" });
        document.getElementById("last-updated").textContent = `Last updated: ${timeStr} • Auto-refreshes every 60 mins`;
      } catch (err) {
        statusText.textContent = "Error";
        output.textContent = "Could not load brief: " + err.message;
      }
    }

    function formatForTV(text) {
      const lines = text.split("\n").map(l => l.trim()).filter(Boolean);
      const items = [];
      const paras = [];

      for (const line of lines) {
        const safe = escapeHtml(line).replace(/\*\*(.*?)\*\*/g, "<strong>$1</strong>");
        if (safe.startsWith("* ") || safe.startsWith("- ")) {
          items.push(`<li>${safe.slice(2)}</li>`);
        } else {
          paras.push(`<p style="margin-bottom:12px;">${safe}</p>`);
        }
      }

      return paras.join("") + (items.length ? `<ul>${items.join("")}</ul>` : "");
    }

    function fetchBrief(type) {
      const today = new Date().toLocaleDateString("en-KE", { weekday: "long", month: "long", day: "numeric" });
      if (type === "daily") {
        callGemini(
          `Today is ${today} in Nairobi, Kenya. Give me a crisp 3-bullet TV dashboard brief: 1) a short greeting and evening tip, 2) one interesting science or tech fact, and 3) one quick productivity reminder. Keep it under 90 words total, easy to read from across a living room.`,
          "Daily Summary"
        );
      } else if (type === "tech") {
        callGemini(
          "Give me 3 short bullet points with one practical HTML/CSS/JS or Arduino tip for a developer and teacher. Keep it under 90 words total, punchy, and easy to read on a TV.",
          "Tech & Coding Tip"
        );
      } else if (type === "focus") {
        callGemini(
          "Give me 1 short motivational quote and 2 practical focus habits for today in 3 crisp bullet points. Under 80 words total.",
          "Focus & Motivation"
        );
      }
    }

    function submitCustomPrompt() {
      const q = document.getElementById("custom-prompt-input").value.trim();
      if (!q) return;
      closeModals();
      callGemini(`${q}. Keep the answer brief, structured in 2-4 short bullet points, under 90 words total for a TV screen.`, "Custom Prompt");
    }

    window.addEventListener("load", () => {
      const firstBtn = document.querySelector(".side-panel button");
      if (firstBtn) firstBtn.focus();

      if (getApiKey()) {
        fetchBrief("daily");
      } else {
        document.getElementById("ai-output").innerHTML =
          "Welcome! Press <strong>OK</strong> on <strong>Set / Change API Key</strong> to connect your free Gemini API key and load your live brief.";
      }

      setInterval(() => {
        if (getApiKey()) fetchBrief("daily");
      }, REFRESH_MS);
    });
  </script>
</body>
</html>
