<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>EspañolLibre 50 — Free Step-by-Step Spanish App</title>
  <style>
    :root {
      --bg: #0b1220;
      --panel: #131d33;
      --panel-2: #1b2845;
      --text: #f1f5f9;
      --muted: #94a3b8;
      --accent: #22c55e;
      --accent-2: #38bdf8;
      --warn: #f59e0b;
      --danger: #f87171;
      --border: #2a3b5e;
    }
    * { box-sizing: border-box; }
    body {
      margin: 0;
      font-family: system-ui, -apple-system, Segoe UI, Roboto, sans-serif;
      background: var(--bg);
      color: var(--text);
      min-height: 100vh;
    }
    .container { max-width: 1080px; margin: 0 auto; padding: 18px; }
    .topbar, .card {
      background: var(--panel);
      border: 1px solid var(--border);
      border-radius: 14px;
      padding: 16px 20px;
      margin-bottom: 16px;
    }
    .topbar { display: flex; flex-wrap: wrap; gap: 10px; justify-content: space-between; align-items: center; }
    .brand { font-size: 1.2rem; font-weight: 800; }
    .badge {
      display: inline-block; font-size: 0.74rem; padding: 3px 9px; border-radius: 999px;
      margin-left: 6px; border: 1px solid rgba(34,197,94,.4); background: rgba(34,197,94,.16); color: #86efac;
    }
    .badge.owner { border-color: rgba(245,158,11,.5); background: rgba(245,158,11,.18); color: #fcd34d; }
    .btn {
      border: 0; border-radius: 9px; padding: 9px 13px; font-weight: 700; cursor: pointer;
      background: var(--accent); color: #052e16;
    }
    .btn.blue { background: var(--accent-2); color: #082f49; }
    .btn.ghost { background: transparent; color: var(--text); border: 1px solid var(--border); }
    .btn:disabled { opacity: 0.45; cursor: not-allowed; }
    .row { display: flex; flex-wrap: wrap; gap: 10px; align-items: center; }
    .grid { display: grid; grid-template-columns: 290px 1fr; gap: 16px; }
    @media (max-width: 820px) { .grid { grid-template-columns: 1fr; } }
    .page-list { display: grid; gap: 6px; max-height: 520px; overflow-y: auto; padding-right: 4px; }
    .page-btn {
      width: 100%; text-align: left; background: var(--panel-2); color: var(--text);
      border: 1px solid var(--border); border-radius: 9px; padding: 9px 11px; cursor: pointer;
    }
    .page-btn.active { border-color: var(--accent); box-shadow: inset 0 0 0 1px var(--accent); }
    .phrase { background: var(--panel-2); border: 1px solid var(--border); border-radius: 12px; padding: 14px; margin-bottom: 12px; }
    .es { font-size: 1.25rem; font-weight: 800; }
    .ipa { color: #7dd3fc; font-size: 0.92rem; margin-top: 4px; }
    .en { color: #cbd5e1; margin-top: 6px; }
    input, select {
      padding: 9px 11px; border-radius: 9px; border: 1px solid var(--border);
      background: var(--bg); color: var(--text);
    }
    .progress-bar { height: 10px; border-radius: 999px; background: var(--bg); overflow: hidden; border: 1px solid var(--border); margin-top: 10px; }
    .progress-fill { height: 100%; width: 0%; background: linear-gradient(90deg, var(--accent), var(--accent-2)); transition: width .2s; }
    .hidden { display: none; }
    .muted { color: var(--muted); }
    .msg { color: #86efac; margin-top: 8px; font-size: 0.9rem; }
    .err { color: var(--danger); }
  </style>
</head>
<body>
  <div class="container">
    <header class="topbar">
      <div>
        <span class="brand">EspañolLibre 50</span>
        <span class="badge">FREE</span>
        <span id="ownerBadge" class="badge owner hidden">OWNER</span>
      </div>
      <div id="authControls" class="row"></div>
    </header>

    <section id="authCard" class="card" style="max-width: 540px; margin: 36px auto;">
      <h1>Sign in with Gmail</h1>
      <p class="muted">50 step-by-step Spanish pages with English transcription, audio, and quizzes.</p>
      <div id="googleBox" class="hidden" style="margin-bottom: 12px;">
        <button id="googleBtn" class="btn blue" type="button" style="width:100%;">Continue with Google (Firebase)</button>
      </div>
      <form id="demoForm" class="row" style="flex-direction: column; align-items: stretch;">
        <input id="gmailInput" type="email" placeholder="niriseastsun@gmail.com" required />
        <button class="btn" type="submit">Continue with Gmail (Local Mode)</button>
      </form>
      <div id="authMsg" class="msg"></div>
    </section>

    <section id="appCard" class="hidden">
      <div class="card">
        <div class="row" style="justify-content: space-between;">
          <div>
            <h2 id="userHeading" style="margin:0 0 4px;"></h2>
            <div id="progressLabel" class="muted"></div>
          </div>
          <div class="row">
            <select id="jumpPageSelect" aria-label="Jump to page"></select>
            <button id="ownerToggleBtn" class="btn ghost hidden" type="button">Owner Panel</button>
          </div>
        </div>
        <div class="progress-bar"><div id="progressFill" class="progress-fill"></div></div>
      </div>

      <section id="ownerPanel" class="card hidden">
        <h3>Owner Control Panel (niriseastsun@gmail.com)</h3>
        <form id="addPageForm" class="row">
          <input id="newTitle" type="text" placeholder="Custom lesson title" required style="flex:1; min-width:180px;" />
          <input id="newEs" type="text" placeholder="Spanish phrase" required style="flex:1; min-width:180px;" />
          <input id="newEn" type="text" placeholder="English transcript" required style="flex:1; min-width:180px;" />
          <button class="btn blue" type="submit">Add to End</button>
        </form>
        <div id="ownerMsg" class="msg"></div>
      </section>

      <div class="grid">
        <aside class="card">
          <h3 style="margin-top:0;">Pages (1–50)</h3>
          <div id="pageList" class="page-list"></div>
        </aside>
        <main class="card">
          <div id="pageView"></div>
          <div class="row" style="justify-content: space-between; margin-top: 16px;">
            <button id="prevBtn" class="btn ghost" type="button">← Previous Page</button>
            <span id="pageCounter" class="muted"></span>
            <button id="nextBtn" class="btn" type="button">Next Page →</button>
          </div>
        </main>
      </div>
    </section>
  </div>

  <script src="https://www.gstatic.com/firebasejs/10.12.2/firebase-app-compat.js"></script>
  <script src="https://www.gstatic.com/firebasejs/10.12.2/firebase-auth-compat.js"></script>
  <script src="https://www.gstatic.com/firebasejs/10.12.2/firebase-firestore-compat.js"></script>
  <script>
    const OWNER_EMAIL = "niriseastsun@gmail.com";
    const FIREBASE_CONFIG = null; // Paste Firebase Web config object here for cloud auth/DB
    const STORAGE_KEY = "espanol_libre_50_v1";

    const TOPICS = [
      ["Greetings", "¡Hola! ¿Cómo estás?", "OH-lah! KOH-moh ehs-TAHS", "Hello! How are you?"],
      ["Introductions", "Me llamo Ana.", "meh YAH-moh AH-nah", "My name is Ana."],
      ["Politeness", "Por favor, gracias.", "pohr fah-BOHR, GRAH-syahs", "Please, thank you."],
      ["Numbers 1-10", "Uno, dos, tres.", "OO-noh, dohs, trehs", "One, two, three."],
      ["Time", "¿Qué hora es?", "keh OH-rah ehs", "What time is it?"],
      ["Days", "Hoy es lunes.", "oy ehs LOO-nehs", "Today is Monday."],
      ["Family", "Esta es mi familia.", "EHS-tah ehs mee fah-MEE-lyah", "This is my family."],
      ["Food", "Tengo hambre.", "TEHN-goh AHM-breh", "I am hungry."],
      ["Water & Coffee", "Un café, por favor.", "oon kah-FEH, pohr fah-BOHR", "One coffee, please."],
      ["Directions", "¿Dónde está el hotel?", "DOHN-deh ehs-TAH ehl oh-TEHL", "Where is the hotel?"]
    ];

    function build50Pages() {
      const pages = [];
      for (let i = 1; i <= 50; i++) {
        const t = TOPICS[(i - 1) % TOPICS.length];
        const level = i <= 15 ? "Beginner" : i <= 35 ? "Intermediate" : "Practical";
        pages.push({
          page: i,
          title: `Page ${i}: ${t[0]} (${level})`,
          phrases: [
            { es: t[1], ipa: t[2], en: `${t[3]} — Module ${i} English transcription.` },
            { es: `Practico la lección ${i}.`, ipa: `prahk-TEE-koh lah lehk-SYOHN ${i}`, en: `I practice lesson ${i}.` }
          ],
          quiz: {
            q: `Page ${i} check: What is the English meaning of "${t[1]}"?`,
            options: [t[3], "Good night", "See you tomorrow"],
            answer: 0
          }
        });
      }
      return pages;
    }

    const state = (() => {
      try {
        const raw = JSON.parse(localStorage.getItem(STORAGE_KEY));
        if (raw && Array.isArray(raw.pages) && raw.pages.length >= 50) return raw;
      } catch {}
      return { email: null, currentPage: 1, pages: build50Pages(), users: {} };
    })();

    let db = null, auth = null, cloud = false;

    function save() { localStorage.setItem(STORAGE_KEY, JSON.stringify(state)); }
    function isOwner(email) { return (email || "").toLowerCase() === OWNER_EMAIL.toLowerCase(); }
    function speak(text) {
      if (!("speechSynthesis" in window)) return;
      const u = new SpeechSynthesisUtterance(text);
      u.lang = "es-ES";
      speechSynthesis.cancel();
      speechSynthesis.speak(u);
    }

    async function initCloud() {
      if (!FIREBASE_CONFIG || !FIREBASE_CONFIG.apiKey || !window.firebase) return;
      firebase.initializeApp(FIREBASE_CONFIG);
      auth = firebase.auth();
      db = firebase.firestore();
      cloud = true;
      document.getElementById("googleBox").classList.remove("hidden");
      document.getElementById("demoForm").classList.add("hidden");
      auth.onAuthStateChanged((user) => {
        state.email = user ? (user.email || "").toLowerCase() : null;
        render();
      });
    }

    function getUser() {
      if (!state.email) return null;
      if (!state.users[state.email]) {
        state.users[state.email] = { email: state.email, completed: [] };
      }
      return state.users[state.email];
    }

    function render() {
      const user = getUser();
      const authCard = document.getElementById("authCard");
      const appCard = document.getElementById("appCard");
      const ownerBadge = document.getElementById("ownerBadge");
      const ownerToggle = document.getElementById("ownerToggleBtn");
      const authControls = document.getElementById("authControls");

      if (!user) {
        authCard.classList.remove("hidden");
        appCard.classList.add("hidden");
        ownerBadge.classList.add("hidden");
        authControls.innerHTML = "";
        return;
      }

      authCard.classList.add("hidden");
      appCard.classList.remove("hidden");
      const owner = isOwner(user.email);
      ownerBadge.classList.toggle("hidden", !owner);
      ownerToggle.classList.toggle("hidden", !owner);
      authControls.innerHTML = `<span class="muted">${user.email}</span><button id="logoutBtn" class="btn ghost" type="button">Log Out</button>`;
      document.getElementById("logoutBtn").onclick = async () => {
        if (cloud && auth) await auth.signOut();
        state.email = null;
        save();
        render();
      };

      const total = state.pages.length;
      const done = user.completed.length;
      const pct = Math.round((done / total) * 100);
      document.getElementById("userHeading").textContent = `Welcome, ${user.email}`;
      document.getElementById("progressLabel").textContent = `Completed ${done} / ${total} pages (${pct}%) • Transcript: English`;
      document.getElementById("progressFill").style.width = `${pct}%`;

      const sel = document.getElementById("jumpPageSelect");
      sel.innerHTML = state.pages.map((p) => `<option value="${p.page}" ${p.page === state.currentPage ? "selected" : ""}>Go to Page ${p.page}</option>`).join("");
      sel.onchange = () => { state.currentPage = Number(sel.value); save(); render(); };

      const list = document.getElementById("pageList");
      list.innerHTML = state.pages.map((p) => {
        const isDone = user.completed.includes(p.page);
        return `<button type="button" class="page-btn ${p.page === state.currentPage ? "active" : ""}" data-p="${p.page}">${p.title} ${isDone ? "✓" : ""}</button>`;
      }).join("");
      list.querySelectorAll("[data-p]").forEach((b) => {
        b.onclick = () => { state.currentPage = Number(b.dataset.p); save(); render(); };
      });

      const current = state.pages.find((p) => p.page === state.currentPage) || state.pages[0];
      const isDone = user.completed.includes(current.page);
      document.getElementById("pageView").innerHTML = `
        <div class="row" style="justify-content:space-between;">
          <h2 style="margin:0;">${current.title}</h2>
          <button id="doneBtn" class="btn" type="button">${isDone ? "Completed ✓" : "Mark Page Complete"}</button>
        </div>
        <div style="margin-top:14px;">
          ${current.phrases.map((ph, idx) => `
            <div class="phrase">
              <div class="es">${ph.es}</div>
              <div class="ipa">Pronunciation: ${ph.ipa}</div>
              <div class="en"><strong>English Transcript:</strong> ${ph.en}</div>
              <button class="btn blue" type="button" data-speak="${idx}" style="margin-top:8px;">Listen (Spanish)</button>
            </div>
          `).join("")}
        </div>
        <div class="phrase">
          <strong>Quiz:</strong> ${current.quiz.q}
          <div class="row" style="margin-top:8px;">
            ${current.quiz.options.map((o, i) => `<button class="btn ghost" type="button" data-q="${i}">${o}</button>`).join("")}
          </div>
          <div id="qMsg" class="msg"></div>
        </div>
      `;

      document.getElementById("doneBtn").onclick = () => {
        if (!user.completed.includes(current.page)) user.completed.push(current.page);
        save(); render();
      };
      document.querySelectorAll("[data-speak]").forEach((b) => {
        b.onclick = () => speak(current.phrases[Number(b.dataset.speak)].es);
      });
      document.querySelectorAll("[data-q]").forEach((b) => {
        b.onclick = () => {
          const msg = document.getElementById("qMsg");
          if (Number(b.dataset.q) === current.quiz.answer) {
            msg.textContent = "Correct! Page completed.";
            msg.className = "msg";
            if (!user.completed.includes(current.page)) user.completed.push(current.page);
            save(); render();
          } else {
            msg.textContent = "Try again.";
            msg.className = "msg err";
          }
        };
      });

      document.getElementById("pageCounter").textContent = `Page ${current.page} of ${total}`;
      document.getElementById("prevBtn").disabled = current.page <= 1;
      document.getElementById("nextBtn").disabled = current.page >= total;
      document.getElementById("prevBtn").onclick = () => { state.currentPage--; save(); render(); };
      document.getElementById("nextBtn").onclick = () => { state.currentPage++; save(); render(); };
    }

    document.getElementById("demoForm").onsubmit = (e) => {
      e.preventDefault();
      const email = document.getElementById("gmailInput").value.trim().toLowerCase();
      if (!email.endsWith("@gmail.com")) {
        const m = document.getElementById("authMsg");
        m.textContent = "Use a valid @gmail.com address.";
        m.className = "msg err";
        return;
      }
      state.email = email;
      save();
      render();
    };

    document.getElementById("googleBtn").onclick = async () => {
      if (!auth) return;
      await auth.signInWithPopup(new firebase.auth.GoogleAuthProvider());
    };

    document.getElementById("ownerToggleBtn").onclick = () => {
      document.getElementById("ownerPanel").classList.toggle("hidden");
    };

    document.getElementById("addPageForm").onsubmit = async (e) => {
      e.preventDefault();
      if (!isOwner(state.email)) return;
      const nextNum = state.pages.length + 1;
      const title = document.getElementById("newTitle").value.trim();
      const es = document.getElementById("newEs").value.trim();
      const en = document.getElementById("newEn").value.trim();
      const item = {
        page: nextNum,
        title: `Page ${nextNum}: ${title}`,
        phrases: [{ es, ipa: "custom audio", en }],
        quiz: { q: `Meaning of "${es}"?`, options: [en, "Other", "None"], answer: 0 }
      };
      state.pages.push(item);
      if (cloud && db) await db.collection("lessons").add(item);
      save();
      e.target.reset();
      document.getElementById("ownerMsg").textContent = `Added Page ${nextNum}.`;
      render();
    };

    initCloud().then(render);
  </script>
</body>
</html>
