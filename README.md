<html lang="th">
<head>
  <meta charset="UTF-8" />
  <title>Cyber Shield – Cyberbullying Coping Skills</title>
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <style>
    :root {
      --bg-dark: #050816;
      --bg-card: #111827;
      --accent: #3b82f6;
      --accent-soft: rgba(59, 130, 246, 0.18);
      --accent-2: #a855f7;
      --text-main: #f9fafb;
      --text-muted: #9ca3af;
      --danger: #f97373;
      --safe: #22c55e;
      --border-soft: #1f2937;
      --radius-xl: 18px;
    }

    * {
      box-sizing: border-box;
    }

    body {
      margin: 0;
      font-family: system-ui, -apple-system, BlinkMacSystemFont, "Segoe UI",
        sans-serif;
      background: radial-gradient(circle at top, #1f2937, #020617 55%);
      color: var(--text-main);
      min-height: 100vh;
      position: relative;
      overflow-x: hidden;
    }

    /* floating emoji background */
    body::before {
      content: "💬 🔐 🧠 💖";
      position: fixed;
      right: -40px;
      top: 15%;
      opacity: 0.06;
      font-size: 72px;
      pointer-events: none;
      transform: rotate(-18deg);
    }

    body::after {
      content: "📱 🛡️ 🤝";
      position: fixed;
      left: -36px;
      bottom: 12%;
      opacity: 0.06;
      font-size: 70px;
      pointer-events: none;
      transform: rotate(12deg);
    }

    .app {
      max-width: 1100px;
      margin: 0 auto;
      padding: 16px 16px 40px;
    }

    header {
      display: flex;
      flex-direction: column;
      gap: 8px;
      margin-bottom: 18px;
    }

    header h1 {
      font-size: 1.9rem;
      display: flex;
      align-items: center;
      gap: 10px;
    }

    header h1 span.logo {
      display: inline-flex;
      align-items: center;
      justify-content: center;
      width: 42px;
      height: 42px;
      border-radius: 999px;
      background: radial-gradient(circle at 20% 20%, #3b82f6, #a855f7 75%);
      box-shadow: 0 0 18px rgba(59, 130, 246, 0.6);
      font-size: 22px;
      animation: pulseGlow 2.4s ease-in-out infinite;
    }

    @keyframes pulseGlow {
      0%, 100% {
        transform: scale(1);
        box-shadow: 0 0 18px rgba(59, 130, 246, 0.45);
      }
      50% {
        transform: scale(1.05);
        box-shadow: 0 0 26px rgba(129, 140, 248, 0.9);
      }
    }

    header p {
      color: var(--text-muted);
      max-width: 720px;
      font-size: 0.95rem;
    }

    .stats-bar {
      display: grid;
      grid-template-columns: repeat(3, minmax(0, 1fr));
      gap: 10px;
      margin: 14px 0 20px;
    }

    .stat-card {
      background: linear-gradient(135deg, #020617, #0b1220);
      border-radius: var(--radius-xl);
      border: 1px solid var(--border-soft);
      padding: 10px 12px;
      font-size: 0.8rem;
      position: relative;
      overflow: hidden;
    }

    .stat-card::after {
      content: "";
      position: absolute;
      inset: 0;
      background: radial-gradient(circle at top right, rgba(59,130,246,0.2), transparent 55%);
      opacity: 0.7;
      pointer-events: none;
    }

    .stat-card h3 {
      margin: 0;
      font-size: 0.8rem;
      display: flex;
      align-items: center;
      gap: 6px;
      color: #e5e7eb;
    }

    .stat-card h3 span.emoji {
      font-size: 1rem;
    }

    .stat-value {
      font-size: 1.3rem;
      font-weight: 700;
      margin-top: 4px;
      position: relative;
      z-index: 1;
    }

    .stat-bar {
      margin-top: 6px;
      height: 5px;
      border-radius: 999px;
      background: #020617;
      overflow: hidden;
      position: relative;
      z-index: 1;
    }

    .stat-bar-fill {
      height: 100%;
      border-radius: inherit;
      background: linear-gradient(90deg, var(--accent), var(--accent-2));
      width: 50%;
      transition: width 0.3s ease;
    }

    .main-card {
      background: rgba(15, 23, 42, 0.94);
      border-radius: 22px;
      border: 1px solid rgba(148, 163, 184, 0.35);
      box-shadow: 0 22px 60px rgba(15, 23, 42, 0.9);
      padding: 14px;
      backdrop-filter: blur(12px);
      position: relative;
    }

    .main-card::before {
      content: "CYBER • SHIELD";
      position: absolute;
      top: 10px;
      right: 16px;
      font-size: 0.6rem;
      letter-spacing: 0.16em;
      color: rgba(148, 163, 184, 0.4);
    }

    @media (min-width: 720px) {
      .main-card {
        padding: 18px 20px 22px;
      }
    }

    .tabs {
      display: flex;
      flex-wrap: wrap;
      gap: 8px;
      margin-bottom: 14px;
    }

    .tab-btn {
      border: 1px solid var(--border-soft);
      background: rgba(15, 23, 42, 0.85);
      color: var(--text-muted);
      border-radius: 999px;
      padding: 7px 14px;
      font-size: 0.85rem;
      cursor: pointer;
      display: inline-flex;
      align-items: center;
      gap: 6px;
      transition: all 0.18s ease;
    }

    .tab-btn span.emoji {
      font-size: 1rem;
    }

    .tab-btn.active {
      background: radial-gradient(
        circle at 20% 0%,
        rgba(59, 130, 246, 0.6),
        rgba(168, 85, 247, 0.4)
      );
      color: #f9fafb;
      border-color: rgba(129, 140, 248, 0.8);
      box-shadow: 0 0 0 1px rgba(30, 64, 175, 0.4);
    }

    .tab-btn:hover:not(.active) {
      border-color: rgba(148, 163, 184, 0.8);
      background: rgba(15, 23, 42, 0.95);
    }

    .tab-panel {
      display: none;
    }

    .tab-panel.active {
      display: block;
    }

    .panel-header {
      margin-bottom: 10px;
    }

    .panel-header h2 {
      margin: 0 0 4px;
      font-size: 1.25rem;
      display: flex;
      align-items: center;
      gap: 6px;
    }

    .panel-header h2 span {
      font-size: 1.2rem;
    }

    .panel-header p {
      margin: 0;
      font-size: 0.9rem;
      color: var(--text-muted);
    }

    .scenario-card {
      background: radial-gradient(circle at top left, #111827, #020617 70%);
      border-radius: 18px;
      border: 1px solid rgba(55, 65, 81, 0.9);
      padding: 12px 12px 14px;
      margin-top: 8px;
      position: relative;
    }

    @media (min-width: 720px) {
      .scenario-card {
        padding: 14px 16px 18px;
      }
    }

    .scenario-card::before {
      content: "EP.";
      position: absolute;
      top: 9px;
      left: 12px;
      font-size: 0.6rem;
      letter-spacing: 0.18em;
      color: rgba(148, 163, 184, 0.45);
    }

    .scenario-title {
      font-weight: 600;
      margin-bottom: 4px;
      font-size: 1rem;
      padding-left: 30px;
    }

    .scenario-meta {
      font-size: 0.8rem;
      color: var(--text-muted);
      margin-bottom: 8px;
      display: flex;
      justify-content: space-between;
      align-items: center;
      flex-wrap: wrap;
      gap: 4px;
    }

    .scenario-text {
      font-size: 0.92rem;
      line-height: 1.4;
      margin-bottom: 10px;
    }

    .choices {
      display: flex;
      flex-direction: column;
      gap: 6px;
      margin-bottom: 8px;
    }

    .choice-btn {
      width: 100%;
      text-align: left;
      border-radius: 12px;
      border: 1px solid rgba(55, 65, 81, 0.9);
      background: rgba(15, 23, 42, 0.9);
      padding: 8px 10px;
      font-size: 0.88rem;
      color: #e5e7eb;
      cursor: pointer;
      transition: all 0.18s ease;
      display: flex;
      gap: 6px;
    }

    .choice-btn::before {
      content: "👉";
      flex-shrink: 0;
      margin-top: 1px;
      font-size: 0.9rem;
      opacity: 0.8;
    }

    .choice-btn:hover {
      border-color: rgba(129, 140, 248, 0.9);
      background: rgba(30, 64, 175, 0.45);
      box-shadow: 0 0 0 1px rgba(129, 140, 248, 0.7);
      transform: translateY(-1px);
    }

    .choice-btn.selected {
      border-color: var(--accent);
      background: rgba(37, 99, 235, 0.55);
      box-shadow: 0 0 0 1px rgba(129, 140, 248, 0.9);
    }

    .feedback {
      margin-top: 6px;
      padding: 8px 10px;
      border-radius: 10px;
      background: rgba(15, 118, 110, 0.2);
      border: 1px solid rgba(34, 197, 94, 0.45);
      font-size: 0.85rem;
      color: #d1fae5;
    }

    .feedback::before {
      content: "💡 ";
      font-weight: 600;
    }

    .feedback.bad {
      background: rgba(127, 29, 29, 0.35);
      border-color: rgba(248, 113, 113, 0.7);
      color: #fee2e2;
    }

    .feedback.bad::before {
      content: "⚠️ ";
    }

    .scenario-progress {
      margin-top: 6px;
      display: flex;
      justify-content: space-between;
      align-items: center;
      font-size: 0.8rem;
      color: var(--text-muted);
    }

    .pill {
      display: inline-flex;
      align-items: center;
      gap: 4px;
      font-size: 0.75rem;
      padding: 3px 9px;
      border-radius: 999px;
      border: 1px solid rgba(148, 163, 184, 0.7);
      background: rgba(15, 23, 42, 0.95);
    }

    .pill-dot {
      width: 6px;
      height: 6px;
      border-radius: 999px;
      background: var(--accent);
    }

    .nav-scenario {
      display: flex;
      justify-content: flex-end;
      gap: 8px;
      margin-top: 10px;
    }

    .btn {
      border-radius: 999px;
      border: 1px solid rgba(148, 163, 184, 0.7);
      background: rgba(15, 23, 42, 0.95);
      color: #e5e7eb;
      font-size: 0.85rem;
      padding: 6px 12px;
      cursor: pointer;
      display: inline-flex;
      align-items: center;
      gap: 6px;
      transition: all 0.18s ease;
    }

    .btn-primary {
      border-color: rgba(59, 130, 246, 0.9);
      background: linear-gradient(
        135deg,
        rgba(59, 130, 246, 0.9),
        rgba(168, 85, 247, 0.95)
      );
      color: white;
      font-weight: 600;
      box-shadow: 0 0 18px rgba(59, 130, 246, 0.65);
    }

    .btn-primary:disabled {
      opacity: 0.6;
      cursor: not-allowed;
      box-shadow: none;
    }

    .btn:hover:not(:disabled) {
      border-color: rgba(191, 219, 254, 0.85);
      transform: translateY(-1px);
    }

    .btn-icon {
      font-size: 1rem;
    }

    /* Mini Game */

    .mini-card {
      margin-top: 6px;
      background: radial-gradient(circle at top, #020617, #020617 70%);
      border-radius: 18px;
      border: 1px solid rgba(55, 65, 81, 0.9);
      padding: 12px 12px 14px;
      font-size: 0.9rem;
    }

    .mini-card > div:first-child::before {
      content: "💬 ";
    }

    .mini-question {
      margin-top: 6px;
      margin-bottom: 8px;
      font-size: 0.95rem;
    }

    .tag-btns {
      display: flex;
      gap: 8px;
      flex-wrap: wrap;
    }

    .tag-btn {
      border-radius: 999px;
      border: 1px solid rgba(55, 65, 81, 0.9);
      padding: 6px 12px;
      font-size: 0.85rem;
      cursor: pointer;
      background: rgba(15, 23, 42, 0.95);
      display: inline-flex;
      align-items: center;
      gap: 4px;
      transition: all 0.18s ease;
    }

    .tag-btn:hover {
      border-color: rgba(74, 222, 128, 0.9);
    }

    .tag-btn-danger:hover {
      border-color: rgba(248, 113, 113, 0.9);
    }

    .mini-status {
      font-size: 0.8rem;
      margin-top: 6px;
      color: var(--text-muted);
      display: flex;
      justify-content: space-between;
      flex-wrap: wrap;
      gap: 4px;
    }

    /* Self check */

    .selfcheck-grid {
      margin-top: 8px;
      display: grid;
      gap: 8px;
    }

    .self-item {
      background: rgba(15, 23, 42, 0.95);
      border-radius: 14px;
      border: 1px solid rgba(55, 65, 81, 0.9);
      padding: 8px 10px;
      font-size: 0.85rem;
    }

    .self-item p {
      margin: 0 0 6px;
      display: flex;
      gap: 4px;
    }

    .self-item p::before {
      content: "🧠";
      flex-shrink: 0;
    }

    .self-options {
      display: flex;
      flex-wrap: wrap;
      gap: 6px;
      font-size: 0.8rem;
    }

    .self-radio {
      display: inline-flex;
      align-items: center;
      gap: 4px;
      padding: 4px 8px;
      border-radius: 999px;
      border: 1px solid rgba(75, 85, 99, 0.8);
      cursor: pointer;
      user-select: none;
      background: rgba(15, 23, 42, 0.98);
    }

    .self-radio input {
      display: none;
    }

    .self-radio.active {
      border-color: rgba(129, 140, 248, 0.95);
      background: rgba(30, 64, 175, 0.6);
    }

    .result-box {
      margin-top: 10px;
      padding: 10px;
      border-radius: 14px;
      border: 1px solid rgba(148, 163, 184, 0.9);
      background: rgba(15, 23, 42, 0.9);
      font-size: 0.9rem;
    }

    .result-title {
      font-weight: 600;
      margin-bottom: 4px;
    }

    .badge {
      display: inline-flex;
      align-items: center;
      gap: 5px;
      border-radius: 999px;
      padding: 3px 9px;
      font-size: 0.75rem;
      border: 1px solid rgba(148, 163, 184, 0.8);
      background: rgba(15, 23, 42, 0.95);
    }

    .badge.safe {
      border-color: rgba(74, 222, 128, 0.9);
      background: rgba(21, 128, 61, 0.25);
      color: #bbf7d0;
    }

    .badge.warn {
      border-color: rgba(234, 179, 8, 0.9);
      background: rgba(133, 77, 14, 0.35);
      color: #fef3c7;
    }

    .badge.danger {
      border-color: rgba(248, 113, 113, 0.95);
      background: rgba(127, 29, 29, 0.45);
      color: #fee2e2;
    }

    .knowledge {
      margin-top: 6px;
      font-size: 0.85rem;
      color: var(--text-muted);
      line-height: 1.5;
    }

    .knowledge ul {
      padding-left: 18px;
      margin: 4px 0 0;
    }

    .knowledge b::before {
      content: "⭐ ";
    }

    footer {
      margin-top: 16px;
      font-size: 0.75rem;
      color: var(--text-muted);
      text-align: right;
    }

    footer span.highlight {
      color: var(--accent-2);
      font-weight: 600;
    }

    @media (max-width: 640px) {
      header h1 {
        font-size: 1.5rem;
      }

      .stats-bar {
        grid-template-columns: 1fr;
      }

      .tab-btn {
        font-size: 0.8rem;
      }

      .scenario-meta {
        align-items: flex-start;
      }
    }
  </style>
</head>
<body>
<div class="app">
  <header>
    <h1>
      <span class="logo">🛡️</span>
      Cyber Shield – Coping Skills
    </h1>
    <p>
      เกมเว็บไซต์สำหรับนักเรียน ม.ปลาย เพื่อฝึก “รู้เท่าทัน – ป้องกัน – รับมือ”
      เมื่อเจอสถานการณ์ <b>Cyberbullying</b>
      พร้อมแบบประเมินความเครียดและความเสี่ยงด้วยตัวเอง 💬🧠
    </p>
  </header>

  <!-- Global Stats -->
  <div class="stats-bar">
    <div class="stat-card">
      <h3><span class="emoji">💖</span> สุขภาพใจ (Mind Health)</h3>
      <div class="stat-value" id="mindValue">75</div>
      <div class="stat-bar">
        <div class="stat-bar-fill" id="mindBar" style="width:75%"></div>
      </div>
    </div>
    <div class="stat-card">
      <h3><span class="emoji">🔐</span> ความปลอดภัยดิจิทัล (Safety)</h3>
      <div class="stat-value" id="safetyValue">70</div>
      <div class="stat-bar">
        <div class="stat-bar-fill" id="safetyBar" style="width:70%"></div>
      </div>
    </div>
    <div class="stat-card">
      <h3><span class="emoji">🤝</span> สายสัมพันธ์กับเพื่อน (Social)</h3>
      <div class="stat-value" id="socialValue">70</div>
      <div class="stat-bar">
        <div class="stat-bar-fill" id="socialBar" style="width:70%"></div>
      </div>
    </div>
  </div>

  <div class="main-card">
    <!-- Tabs -->
    <div class="tabs">
      <button class="tab-btn active" data-tab="story">
        <span class="emoji">📖</span> Story Mode
      </button>
      <button class="tab-btn" data-tab="mini">
        <span class="emoji">🎯</span> Detect the Bully
      </button>
      <button class="tab-btn" data-tab="selfcheck">
        <span class="emoji">🧠</span> Self-Check
      </button>
      <button class="tab-btn" data-tab="learn">
        <span class="emoji">📚</span> Learn & Tips
      </button>
    </div>

    <!-- Story Mode Panel -->
    <section class="tab-panel active" id="tab-story">
      <div class="panel-header">
        <h2><span>📖</span> Story Mode – สถานการณ์จำลอง</h2>
        <p>อ่านสถานการณ์ แล้วเลือกวิธีตอบสนองที่คิดว่าเหมาะสมที่สุดกับใจเรา และปลอดภัยที่สุด 🌱</p>
      </div>

      <div class="scenario-card">
        <div class="scenario-title" id="scenarioTitle"></div>
        <div class="scenario-meta">
          <span>
            ตอนที่ <span id="scenarioIndex"></span>/<span id="scenarioTotal"></span>
          </span>
          <span class="pill" id="scenarioTag">
            <span class="pill-dot"></span>
            <span id="scenarioTagText"></span>
          </span>
        </div>
        <div class="scenario-text" id="scenarioText"></div>

        <div class="choices" id="choicesContainer"></div>

        <div id="feedbackBox"></div>

        <div class="scenario-progress">
          <span id="scenarioHint">เลือกตัวเลือกเพื่อดูคำแนะนำการรับมือ ✨</span>
          <span id="scenarioScore"></span>
        </div>

        <div class="nav-scenario">
          <button class="btn" id="prevScenario">
            ◀ ก่อนหน้า
          </button>
          <button class="btn-primary" id="nextScenario">
            ถัดไป ▶
          </button>
        </div>
      </div>
    </section>

    <!-- Mini Game Panel -->
    <section class="tab-panel" id="tab-mini">
      <div class="panel-header">
        <h2><span>🎯</span> Detect the Bully – เกมจับให้ได้ว่าไหนคือบูลลี่</h2>
        <p>อ่านข้อความให้ดี แล้วตัดสินว่าเป็น “บูลลี่/คุกคาม” หรือเป็นการหยอกล้อทั่วไป 🙂</p>
      </div>

      <div class="mini-card">
        <div>ข้อความจากเพื่อนในโซเชียล:</div>
        <div class="mini-question" id="miniMessage"></div>

        <div class="tag-btns">
          <button class="tag-btn tag-btn-danger" data-tag="bully">
            🚫 เป็นการบูลลี่/คุกคาม
          </button>
          <button class="tag-btn" data-tag="notbully">
            💬 แค่ล้อเล่น / ไม่ใช่บูลลี่
          </button>
        </div>

        <div id="miniFeedback" class="feedback" style="display:none; margin-top:10px;"></div>

        <div class="mini-status">
          <span>ข้อที่ <span id="miniIndex"></span>/<span id="miniTotal"></span></span>
          <span>ตอบถูกทั้งหมด: <b id="miniCorrect">0</b> ข้อ ✅</span>
        </div>

        <div style="margin-top:10px; display:flex; justify-content:flex-end; gap:8px;">
          <button class="btn" id="miniReset">🔄 เริ่มใหม่</button>
          <button class="btn-primary" id="miniNext">ถ้อต่อไป ▶</button>
        </div>
      </div>
    </section>

    <!-- Self Check Panel -->
    <section class="tab-panel" id="tab-selfcheck">
      <div class="panel-header">
        <h2><span>🧠</span> Self-Check – ฉันกำลังถูก Cyberbully อยู่ไหม?</h2>
        <p>เลือกตามความรู้สึกจริงของตัวเองในช่วง 2 สัปดาห์ที่ผ่านมา เพื่อเช็กสัญญาณเตือนใจ 💭</p>
      </div>

      <div class="selfcheck-grid" id="selfcheckGrid">
        <!-- รายการคำถามจะถูกใส่ด้วย JS -->
      </div>

      <div style="margin-top:10px; display:flex; justify-content:flex-end; gap:8px;">
        <button class="btn" id="clearSelfcheck">🧹 ล้างคำตอบ</button>
        <button class="btn-primary" id="calcSelfcheck">
          ดูผลประเมิน 🪄
        </button>
      </div>

      <div id="selfResult" class="result-box" style="display:none;"></div>
    </section>

    <!-- Learn Panel -->
    <section class="tab-panel" id="tab-learn">
      <div class="panel-header">
        <h2><span>📚</span> Learn & Tips – รู้เท่าทันและรับมืออย่างปลอดภัย</h2>
        <p>สรุปความรู้สั้น ๆ ไว้เตือนใจ เวลาเราเจอสถานการณ์บนโลกออนไลน์ 💡</p>
      </div>

      <div class="knowledge">
        <b>Cyberbullying คืออะไร?</b>
        <ul>
          <li>การใช้เทคโนโลยีหรือโซเชียลมีเดีย ทำให้คนอื่นเสียใจ อับอาย โดนข่มขู่ หรือถูกกดดันซ้ำ ๆ</li>
          <li>เช่น โพสต์ด่า แฉ แซะ ประจาน แชร์รูปไม่ยินยอม ตัดต่อรูปแกล้ง หรือสร้างกลุ่มลับไว้ล้อ</li>
        </ul>

        <b>ถ้าเริ่มรู้สึกว่า “มันเกินไปแล้ว” ให้จำ 4 ขั้นตอนนี้ไว้</b>
        <ul>
          <li><b>หยุด (Stop)</b> – หยุดตอบ หยุดอ่าน หยุดเสพคอมเมนต์ซ้ำ ๆ 🛑</li>
          <li><b>เก็บ (Save)</b> – แคปหน้าจอ เก็บหลักฐานก่อนลบหรือบล็อก 📸</li>
          <li><b>บล็อก/แจ้ง (Block/Report)</b> – ใช้เครื่องมือรายงานและบล็อกจากแพลตฟอร์ม 🚫</li>
          <li><b>ขอความช่วยเหลือ (Seek Help)</b> – บอกครูที่ไว้ใจได้ พ่อแม่ เพื่อนสนิท หรือช่องทางให้คำปรึกษา 🤝</li>
        </ul>

        <b>ดูแลใจตัวเองระหว่างทาง</b>
        <ul>
          <li>พักจากหน้าจอสักระยะ ให้สายตาและสมองได้พัก 🌙</li>
          <li>หาคนที่ฟังเราโดยไม่ตัดสิน พูดออกมาดัง ๆ แล้วจะรู้ว่าเราไม่ได้อยู่คนเดียว 🗣️</li>
          <li>ทำกิจกรรมที่ทำให้รู้สึกมีคุณค่า เช่น ช่วยงานที่บ้าน อ่านหนังสือ วาดรูป เล่นดนตรี 🎨</li>
        </ul>

        <p style="margin-top:8px;">
          🌱 <i>จำไว้ว่า “ปัญหาบนหน้าจอ” ไม่ได้กำหนดคุณค่าของเรา คนที่ถูกบูลลี่ไม่ใช่คนผิด</i>
        </p>
      </div>
    </section>
  </div>

  <footer>
    Designed for <span class="highlight">M.4–M.6 Cyberbullying Coping Skills</span> 🎓
  </footer>
</div>

<script>
  // ---------------------------
  // Global State
  // ---------------------------
  const state = {
    mind: 75,
    safety: 70,
    social: 70,
  };

  function clampScore(value) {
    return Math.max(0, Math.min(100, value));
  }

  function updateStats() {
    const mindValue = document.getElementById("mindValue");
    const safetyValue = document.getElementById("safetyValue");
    const socialValue = document.getElementById("socialValue");
    const mindBar = document.getElementById("mindBar");
    const safetyBar = document.getElementById("safetyBar");
    const socialBar = document.getElementById("socialBar");

    mindValue.textContent = state.mind;
    safetyValue.textContent = state.safety;
    socialValue.textContent = state.social;

    mindBar.style.width = state.mind + "%";
    safetyBar.style.width = state.safety + "%";
    socialBar.style.width = state.social + "%";
  }

  // ---------------------------
  // Tabs
  // ---------------------------
  const tabButtons = document.querySelectorAll(".tab-btn");
  const tabPanels = document.querySelectorAll(".tab-panel");

  tabButtons.forEach((btn) => {
    btn.addEventListener("click", () => {
      const target = btn.getAttribute("data-tab");

      tabButtons.forEach((b) => b.classList.remove("active"));
      tabPanels.forEach((panel) => panel.classList.remove("active"));

      btn.classList.add("active");
      document.getElementById("tab-" + target).classList.add("active");
    });
  });

  // ---------------------------
  // Story Mode Data (6 ตอน)
  // ---------------------------
  const scenarios = [
    {
      title: "📱 IG Story แซะไม่เอ่ยชื่อ แต่ทุกคนรู้ว่าเป็นเรา",
      channelIcon: "📱",
      channelText: "IG Story / การแซะ",
      text:
        "เพื่อนในห้องโพสต์ IG Story ข้อความประมาณว่า “บางคนก็ชอบทำตัวเด่นแต่ไม่มีอะไรดีเลยอะ” " +
        "แม้จะไม่ได้แท็กชื่อ แต่คนส่วนใหญ่เดาว่าหมายถึงคุณ เพราะพึ่งลงคลิปรายงานหน้าห้องไปเมื่อวาน " +
        "หลังจากนั้นมีเพื่อนบางคนส่ง Story นี้มาแซว และมีอีโมจิหัวเราะหลายอัน",
      choices: [
        {
          text: "แคป Story เก็บไว้เป็นหลักฐาน แล้วปิดการมองเห็น IG Story ของเขา/บล็อก พร้อมห่างจากการอ่านคอมเมนต์สักพัก",
          impact: { mind: +3, safety: +3, social: 0 },
          good: true,
          feedback:
            "ดีมาก! การเก็บหลักฐานก่อนบล็อกช่วยให้ยังมีข้อมูลหากต้องรายงานเพิ่มเติม " +
            "และการพักจากการเสพเนื้อหาที่ทำให้เครียดช่วยปกป้องสุขภาพใจได้ดี 💖",
        },
        {
          text: "โพสต์ Story ตอบกลับทันทีแบบแรง ๆ เพื่อให้คนอื่นรู้ว่าเราไม่ยอมโดนว่าเฉย ๆ",
          impact: { mind: -4, safety: -3, social: -2 },
          good: false,
          feedback:
            "การตอบกลับด้วยถ้อยคำรุนแรงอาจทำให้สถานการณ์บานปลาย และเพิ่มความเครียดต่อตัวเราเอง " +
            "ลองใช้วิธีบล็อก/จำกัดการมองเห็น และคุยกับคนที่ไว้ใจได้แทนการปะทะตรง ๆ จะดีกว่า 🛑",
        },
        {
          text: "ทำเป็นไม่สนใจ แล้วอ่าน Story ซ้ำไปเรื่อย ๆ เพื่อดูว่าคนอื่นตอบอะไรบ้าง",
          impact: { mind: -3, safety: 0, social: 0 },
          good: false,
          feedback:
            "แม้การไม่ตอบโต้จะช่วยไม่ให้เรื่องใหญ่ขึ้น แต่การอ่านซ้ำ ๆ ทำให้เราจมอยู่กับคำพูดลบ ๆ มากเกินไป " +
            "ถ้ารู้สึกหน่วงใจลองพักจากหน้าจอ และไปทำกิจกรรมที่ทำให้รู้สึกดีขึ้นแทน 🌙",
        },
      ],
    },
    {
      title: "🎵 คลิป TikTok ที่มีคอมเมนต์ล้อรูปร่าง",
      channelIcon: "🎵",
      channelText: "TikTok / การล้อรูปร่าง",
      text:
        "คุณลงคลิปเต้นเล่น ๆ ใน TikTok แล้วมีคนเข้ามาคอมเมนต์ว่า “ตัวใหญ่ขนาดนี้กล้องรับไหวเหรอ” " +
        "และมีคนมากดถูกใจคอมเมนต์นี้จำนวนหนึ่ง คุณรู้สึกเสียหน้าและไม่มั่นใจในตัวเอง",
      choices: [
        {
          text: "ลบคอมเมนต์นั้น รายงานว่าเป็นการบูลลี่ และตั้งค่าให้คนที่คอมเมนต์ต้องผ่านการอนุมัติจากคุณก่อนแสดงบนคลิป",
          impact: { mind: +2, safety: +4, social: 0 },
          good: true,
          feedback:
            "ยอดเยี่ยม! นี่คือการใช้เครื่องมือในแพลตฟอร์มเพื่อปกป้องตัวเอง และจำกัดไม่ให้ข้อความลบ ๆ มาทำร้ายความรู้สึกซ้ำ ๆ 🔐",
        },
        {
          text: "ตอบคอมเมนต์กลับด้วยการด่ากลับแรงกว่าเดิม เพื่อให้รู้ว่าห้ามมาล้อเล่นแบบนี้",
          impact: { mind: -3, safety: -3, social: -1 },
          good: false,
          feedback:
            "การด่ากลับอาจทำให้เรารู้สึกสะใจชั่วคราว แต่เสี่ยงให้เกิดดราม่าที่ยืดเยื้อ และทำให้เราเครียดกว่าเดิม " +
            "การใช้ปุ่มลบ/รายงาน และคุยกับคนที่เข้าใจเราจะช่วยได้มากกว่า 💬",
        },
        {
          text: "ปิดคลิปนั้นไปเลย และตัดสินใจว่าจะไม่ลงอะไรอีกเพราะกลัวโดนล้อ",
          impact: { mind: -2, safety: +1, social: -2 },
          good: false,
          feedback:
            "การปิดคลิปช่วยให้เราไม่ต้องเจอคอมเมนต์ลบ ๆ ต่อ แต่ถ้าปล่อยให้เหตุการณ์นี้ทำให้เราหยุดทำในสิ่งที่ชอบ " +
            "อาจทำให้รู้สึกสูญเสียความมั่นใจในระยะยาว ลองหาคนคุยด้วย และค่อย ๆ กลับมาสร้างคอนเทนต์ในพื้นที่ที่ปลอดภัยกว่านี้ก็ได้ 🌱",
        },
      ],
    },
    {
      title: "💬 กลุ่มแชทลับที่ใช้ล้อเพื่อนในห้อง",
      channelIcon: "💬",
      channelText: "Group Chat / ล้อเลียน",
      text:
        "คุณถูกดึงเข้ากลุ่มแชทลับที่เพื่อนบางคนสร้างขึ้นมา เพื่อเอารูปเพื่อนในห้องมาแซะและตั้งฉายาล้อเลียน " +
        "ในกลุ่มมีการส่งสติกเกอร์และข้อความหัวเราะกันอย่างสนุกสนาน แต่คุณรู้สึกไม่โอเคกับสิ่งที่เกิดขึ้น",
      choices: [
        {
          text: "พิมพ์บอกในกลุ่มอย่างสุภาพว่าไม่สบายใจกับการล้อแบบนี้ และออกจากกลุ่ม พร้อมเซฟแชทหากสถานการณ์เกินเลย",
          impact: { mind: +3, safety: +3, social: +1 },
          good: true,
          feedback:
            "คุณกล้าพูดในสิ่งที่ถูกต้องและปกป้องทั้งตัวเองและเพื่อนที่ถูกล้อ การออกจากพื้นที่ที่ไม่สบายใจเป็นสิ่งที่ดี " +
            "และการเก็บหลักฐานไว้ เผื่อจำเป็นต้องเล่าให้ครูหรือผู้ปกครองฟัง ก็เป็นการป้องกันตัวเองอีกชั้นหนึ่ง 🤝",
        },
        {
          text: "อยู่ในกลุ่มต่อไปและส่งสติกเกอร์หัวเราะตามคนอื่นไปเรื่อย ๆ เพื่อไม่ให้ตัวเองโดนล้อบ้าง",
          impact: { mind: -3, safety: -2, social: +1 },
          good: false,
          feedback:
            "แม้มันจะช่วยให้เราไม่ตกเป็นเป้าในตอนนี้ แต่การร่วมมือในการล้อคนอื่นอาจทำให้เรารู้สึกผิดกับตัวเอง และทำให้บรรยากาศในห้องแย่ลง " +
            "เรามีสิทธิ์จะไม่เข้าร่วมความสนุกที่ทำร้ายคนอื่น 💔",
        },
        {
          text: "แคปหน้าจอทุกอย่าง แล้วส่งไปลงในอีกกลุ่มหนึ่งเพื่อเมาท์ว่าใครในกลุ่มนี้นิสัยแย่บ้าง",
          impact: { mind: -2, safety: -3, social: -3 },
          good: false,
          feedback:
            "การเอาเรื่องไปต่ออีกกลุ่มอาจยิ่งทำให้ความขัดแย้งกระจายกว้างขึ้น และเสี่ยงกลายเป็นดราม่าหลายฝั่ง " +
            "หากสถานการณ์รุนแรง ควรนำหลักฐานไปคุยกับครูที่ไว้ใจได้ มากกว่าการสร้างวงสนทนาใหม่เพื่อเมาท์ต่อ 🔁",
        },
      ],
    },
    {
      title: "🖼️ รูปตัดต่อเป็นมีมล้อในห้องเรียน",
      channelIcon: "🖼️",
      channelText: "Meme / ตัดต่อรูป",
      text:
        "มีคนเอารูปคุณตอนเผลอหลับในห้องเรียนไปตัดต่อเป็นมีม พร้อมเขียนข้อความแซวแรง ๆ " +
        "แล้วส่งต่อในไลน์กลุ่มห้องและกลุ่มอื่น ๆ บางคนหัวเราะ บางคนส่งสติกเกอร์ตาม คุณรู้สึกอายมากและไม่อยากไปโรงเรียน",
      choices: [
        {
          text: "ขอให้เพื่อนที่ไว้ใจได้ช่วยส่งภาพต้นฉบับและแชททั้งหมดให้ แล้วนำไปคุยกับครูประจำชั้น/ครูแนะแนวเพื่อหาทางจัดการร่วมกัน",
          impact: { mind: +3, safety: +3, social: +1 },
          good: true,
          feedback:
            "การขอผู้ใหญ่ช่วยจัดการโดยมีหลักฐานชัดเจน เป็นอีกทางที่ช่วยให้เรื่องหยุดและไม่บานปลาย " +
            "คุณไม่จำเป็นต้องรับมือกับความอายนี้คนเดียว ครูสามารถช่วยตั้งกติกาเรื่องการใช้รูปเพื่อนอย่างเคารพได้ 🧩",
        },
        {
          text: "พยายามทำเป็นขำไปกับคนอื่น แล้วแชร์มีมนั้นออกไปเพิ่ม เพื่อให้ดูเหมือนเราไม่ซีเรียส",
          impact: { mind: -3, safety: -1, social: +1 },
          good: false,
          feedback:
            "การแกล้งหัวเราะไปด้วยอาจช่วยให้ไม่โดนมองว่าอ่อนไหว แต่ถ้าภายในรู้สึกเจ็บมาก การฝืนขำอาจทำให้ใจเราอ่อนล้ามากขึ้น " +
            "เรามีสิทธิ์จะบอกว่าเราไม่โอเคกับการใช้รูปเราไปตัดต่อโดยไม่ขออนุญาต 😢",
        },
        {
          text: "ออกจากทุกกลุ่มที่มีรูปนั้น และบล็อกเพื่อนหลายคน รวมถึงหยุดคุยกับทุกคนทันที",
          impact: { mind: -2, safety: +2, social: -4 },
          good: false,
          feedback:
            "การออกจากกลุ่มและบล็อกบางคนอาจช่วยให้ไม่ต้องเห็นรูปนั้น แต่การตัดทุกคนออกในคราวเดียวอาจทำให้เรารู้สึกโดดเดี่ยวมากขึ้น " +
            "ลองเลือกบล็อกเฉพาะคนที่เป็นต้นตอ และให้เพื่อนที่เข้าใจเราอยู่ข้าง ๆ แทนจะดีกว่า 🤍",
        },
      ],
    },
    {
      title: "⚠️ ขู่เปิดเผยความลับผ่านแชทส่วนตัว",
      channelIcon: "⚠️",
      channelText: "DM / การขู่",
      text:
        "มีคนส่งข้อความมาขู่ในแชทส่วนตัวว่า “ถ้าไม่ทำตามที่บอก จะเอาข้อความ/รูปบางอย่างของคุณไปแฉในห้องและลงโซเชียล” " +
        "แม้คุณจะไม่ได้ทำอะไรผิดร้ายแรง แต่ก็กลัวว่าจะถูกเข้าใจผิดและถูกมองไม่ดี",
      choices: [
        {
          text: "หยุดตอบข้อความทันที แคปแชททุกอย่างเก็บไว้เป็นหลักฐาน แล้วบล็อก จากนั้นเล่าให้ผู้ปกครองหรือครูที่ไว้ใจได้ฟัง",
          impact: { mind: +2, safety: +4, social: 0 },
          good: true,
          feedback:
            "นี่คือการป้องกันตัวเองที่สำคัญมากในกรณีมีการขู่หรือแบล็กเมล การเก็บหลักฐานและแจ้งผู้ใหญ่ทันทีช่วยให้ได้รับการปกป้องทั้งด้านกฎหมายและความปลอดภัยบนโลกออนไลน์ 🛡️",
        },
        {
          text: "ยอมทำตามที่เขาบอกไปก่อน เพื่อให้เรื่องจบ ๆ ไป และหวังว่าเขาจะไม่เอาไปแฉจริง ๆ",
          impact: { mind: -4, safety: -4, social: -1 },
          good: false,
          feedback:
            "การยอมทำตามคนที่ขู่เราอาจทำให้เขากล้าขอมากขึ้นเรื่อย ๆ และกลายเป็นวงจรที่น่ากลัวกว่าเดิม " +
            "ถ้ามีการขู่ ควรหยุดตอบ เก็บหลักฐาน และรีบขอความช่วยเหลือจากผู้ใหญ่ทันทีจะดีกว่า ⚠️",
        },
        {
          text: "พยายามคุยอ้อนวอนให้เขาสงสาร และสัญญาว่าจะไม่ทำอะไรแบบนี้อีก เพื่อให้เขายกโทษให้",
          impact: { mind: -2, safety: -2, social: 0 },
          good: false,
          feedback:
            "การอ้อนวอนคนที่กำลังขู่เราอาจทำให้เขารู้สึกว่ามีอำนาจมากขึ้น " +
            "กรณีมีการขู่เปิดเผยข้อมูลส่วนตัว ถือเป็นเรื่องจริงจังที่ควรให้ผู้ใหญ่เข้ามาช่วย ไม่ควรแก้ปัญหาคนเดียว 🚨",
        },
      ],
    },
    {
      title: "📣 ไลฟ์สดที่มีคอมเมนต์รุมด่า",
      channelIcon: "📣",
      channelText: "Live / รุมคอมเมนต์",
      text:
        "คุณเข้าไปดูไลฟ์สดของเพื่อนคนหนึ่ง แล้วพบว่ามีคนในโรงเรียนหลายคนช่วยกันพิมพ์ด่าและประชดเพื่อนอีกคนหนึ่งแบบแรง ๆ " +
        "มีทั้งการด่าเรื่องหน้าตา ครอบครัว และผลการเรียน คุณไม่แน่ใจว่าจะทำอย่างไรดี",
      choices: [
        {
          text: "รายงาน (Report) ไลฟ์นั้นในแพลตฟอร์ม และแคปหน้าจอคอมเมนต์ที่รุนแรงไว้ ก่อนนำไปคุยกับครูหรือครูแนะแนว",
          impact: { mind: +2, safety: +3, social: +1 },
          good: true,
          feedback:
            "คุณกำลังใช้บทบาท “ผู้เห็นเหตุการณ์” ได้อย่างดีมาก การรายงานและเก็บหลักฐานช่วยให้มีข้อมูลชัดเจน " +
            "เพื่อหยุดวงจรรุมด่าแบบกลุ่ม และปกป้องคนที่ถูกทำร้ายทางคำพูด 👀",
        },
        {
          text: "เข้าร่วมพิมพ์คอมเมนต์แซวเบา ๆ ด้วย เพราะทุกคนก็ดูสนุก และเราไม่อยากเป็นคนนอกวง",
          impact: { mind: -2, safety: -2, social: +1 },
          good: false,
          feedback:
            "แม้มันจะดูเหมือนแค่ “แซวเล่น” แต่สำหรับคนที่ถูกด่า การที่มีคนจำนวนมากพิมพ์ซ้ำคือการทำร้ายความรู้สึกอย่างหนัก " +
            "การไม่เข้าร่วม และช่วยเป็นเสียงที่หยุดความรุนแรงบนแชท ถือเป็นความกล้าระดับหนึ่งเลยนะ 💪",
        },
        {
          text: "ออกจากไลฟ์เงียบ ๆ และทำเป็นมองไม่เห็น เพราะคิดว่าไม่ใช่เรื่องของเรา",
          impact: { mind: 0, safety: +1, social: 0 },
          good: false,
          feedback:
            "การออกจากไลฟ์ช่วยให้เราไม่ต้องเห็นข้อความแย่ ๆ ต่อ แต่ถ้าเราไม่ทำอะไรเลย วงจรรุมด่าอาจจะดำเนินต่อไป " +
            "ถ้ารู้สึกปลอดภัยพอ การรายงานหรือปรึกษาครูอาจช่วยให้คนที่ถูกบูลลี่ไม่ต้องอยู่คนเดียวในเหตุการณ์นี้ 🤍",
        },
      ],
    },
  ];

  let currentScenario = 0;
  let scenarioScores = new Array(scenarios.length).fill(null);

  function renderScenario(index) {
    const scenario = scenarios[index];
    const titleEl = document.getElementById("scenarioTitle");
    const textEl = document.getElementById("scenarioText");
    const indexEl = document.getElementById("scenarioIndex");
    const totalEl = document.getElementById("scenarioTotal");
    const choicesContainer = document.getElementById("choicesContainer");
    const feedbackBox = document.getElementById("feedbackBox");
    const scenarioScore = document.getElementById("scenarioScore");
    const nextBtn = document.getElementById("nextScenario");
    const prevBtn = document.getElementById("prevScenario");
    const tagTextEl = document.getElementById("scenarioTagText");

    titleEl.textContent = scenario.title;
    textEl.textContent = scenario.text;
    indexEl.textContent = index + 1;
    totalEl.textContent = scenarios.length;
    tagTextEl.textContent = `${scenario.channelIcon} ${scenario.channelText}`;

    choicesContainer.innerHTML = "";
    feedbackBox.innerHTML = "";
    feedbackBox.style.display = "none";

    scenario.choices.forEach((choice, i) => {
      const btn = document.createElement("button");
      btn.className = "choice-btn";
      btn.textContent = choice.text;
      btn.addEventListener("click", () => handleChoice(index, i));
      choicesContainer.appendChild(btn);
    });

    // update selected state if existed
    if (scenarioScores[index] !== null) {
      const selectedIndex = scenarioScores[index].choiceIndex;
      const btns = choicesContainer.querySelectorAll(".choice-btn");
      if (btns[selectedIndex]) {
        btns[selectedIndex].classList.add("selected");
      }
      feedbackBox.style.display = "block";
      feedbackBox.textContent = scenarioScores[index].feedback;
      feedbackBox.className = scenarioScores[index].good
        ? "feedback"
        : "feedback bad";
    }

    // update scenario overall score display
    const answeredCount = scenarioScores.filter((s) => s !== null).length;
    scenarioScore.textContent = `ตอบแล้ว ${answeredCount}/${scenarios.length} ตอน ✅`;

    prevBtn.disabled = index === 0;
    nextBtn.textContent =
      index === scenarios.length - 1 ? "สรุปตอนสุดท้าย ▶" : "ถัดไป ▶";
  }

  function handleChoice(scenarioIndex, choiceIndex) {
    const scenario = scenarios[scenarioIndex];
    const choice = scenario.choices[choiceIndex];

    // Update scores
    state.mind = clampScore(state.mind + choice.impact.mind);
    state.safety = clampScore(state.safety + choice.impact.safety);
    state.social = clampScore(state.social + choice.impact.social);
    updateStats();

    // Mark selected
    const choicesContainer = document.getElementById("choicesContainer");
    const btns = choicesContainer.querySelectorAll(".choice-btn");
    btns.forEach((b) => b.classList.remove("selected"));
    if (btns[choiceIndex]) {
      btns[choiceIndex].classList.add("selected");
    }

    // Feedback
    const feedbackBox = document.getElementById("feedbackBox");
    feedbackBox.style.display = "block";
    feedbackBox.textContent = choice.feedback;
    feedbackBox.className = choice.good ? "feedback" : "feedback bad";

    scenarioScores[scenarioIndex] = {
      choiceIndex,
      good: choice.good,
      feedback: choice.feedback,
    };

    const scenarioScore = document.getElementById("scenarioScore");
    const answeredCount = scenarioScores.filter((s) => s !== null).length;
    scenarioScore.textContent = `ตอบแล้ว ${answeredCount}/${scenarios.length} ตอน ✅`;
  }

  document.getElementById("nextScenario").addEventListener("click", () => {
    if (currentScenario < scenarios.length - 1) {
      currentScenario++;
      renderScenario(currentScenario);
    } else {
      // last scenario: show quick summary in alert
      const goodCount = scenarioScores.filter(
        (s) => s && s.good
      ).length;
      alert(
        "สรุป Story Mode 🎬\n\n" +
          `คุณเลือกวิธีรับมือที่เหมาะสมแล้ว ${goodCount}/${scenarios.length} ตอน\n` +
          "จำไว้ว่าการเก็บหลักฐาน บล็อก/รายงาน และขอความช่วยเหลือจากผู้ใหญ่ที่ไว้ใจได้ เป็นเกราะป้องกันที่สำคัญเสมอ 🛡️"
      );
    }
  });

  document.getElementById("prevScenario").addEventListener("click", () => {
    if (currentScenario > 0) {
      currentScenario--;
      renderScenario(currentScenario);
    }
  });

  // ---------------------------
  // Mini Game: Detect the Bully
  // ---------------------------
  const miniMessages = [
    {
      text: "แกตอบช้าตลอดเลยนะ เหนื่อยจะคุยด้วยแล้วอะ",
      isBully: false,
      explanation:
        "ประโยคนี้แรงและอาจทำให้รู้สึกไม่ดี แต่ยังไม่ชัดเจนว่าเป็นการบูลลี่ซ้ำ ๆ หากเกิดบ่อยและใช้คำกดดันตลอดเวลา จึงเริ่มเข้าใกล้การเป็น Cyberbullying",
    },
    {
      text: "อ้วนแบบนี้ใส่ชุดนักเรียนก็ไม่รอดหรอก เลิกพยายามเถอะ",
      isBully: true,
      explanation:
        "นี่คือการโจมตีรูปร่างโดยตรงและดูถูกคุณค่าในตัวคนฟัง เป็นรูปแบบหนึ่งของ Cyberbullying ที่ชัดเจน",
    },
    {
      text: "คลิปเมื่อกี้เต้นน่ารักดีนะ แต่กล้องสั่นนิดนึง ครั้งหน้าเราช่วยถ่ายให้ไหม",
      isBully: false,
      explanation:
        "แม้มีการวิจารณ์ แต่น้ำเสียงและเจตนาคือการช่วยให้ดีขึ้น ไม่ใช่การทำให้อีกฝ่ายอับอาย",
    },
    {
      text: "ใครจะไปชอบคนอย่างแกวะ ขนาดเพื่อนยังแทบไม่อยากคุยด้วยเลย ฮ่า ๆ",
      isBully: true,
      explanation:
        "เป็นคำพูดที่ลดคุณค่าตัวตน ทำให้รู้สึกโดดเดี่ยว และเป็นตัวอย่างชัดเจนของการบูลลี่ทางคำพูด",
    },
    {
      text: "เฮ้ย นายส่งงานช้าอีกแล้วนะ ระวังไม่ผ่านวิชานี้จริง ๆ ล่ะ",
      isBully: false,
      explanation:
        "เป็นการเตือนที่จริงจัง อาจฟังดูดุแต่เป็นไปในเชิงการเรียนมากกว่า ถ้าไม่ได้มีเจตนาทำให้อีกฝ่ายอับอายต่อหน้าคนอื่น",
    },
  ];

  let miniIndex = 0;
  let miniCorrect = 0;

  const miniMessageEl = document.getElementById("miniMessage");
  const miniIndexEl = document.getElementById("miniIndex");
  const miniTotalEl = document.getElementById("miniTotal");
  const miniCorrectEl = document.getElementById("miniCorrect");
  const miniFeedbackEl = document.getElementById("miniFeedback");
  const miniNextBtn = document.getElementById("miniNext");
  const miniResetBtn = document.getElementById("miniReset");
  const miniTagButtons = document.querySelectorAll(".tag-btns .tag-btn");

  miniTotalEl.textContent = miniMessages.length;

  function renderMini() {
    const data = miniMessages[miniIndex];
    miniMessageEl.textContent = "“" + data.text + "”";
    miniIndexEl.textContent = miniIndex + 1;
    miniCorrectEl.textContent = miniCorrect;
    miniFeedbackEl.style.display = "none";
    miniFeedbackEl.textContent = "";
  }

  function handleMiniAnswer(tag) {
    const data = miniMessages[miniIndex];
    const isCorrect = (tag === "bully" && data.isBully) ||
      (tag === "notbully" && !data.isBully);

    if (isCorrect) {
      miniCorrect++;
      state.mind = clampScore(state.mind + 1);
      state.safety = clampScore(state.safety + 1);
      updateStats();
      miniFeedbackEl.className = "feedback";
      miniFeedbackEl.textContent =
        "ตอบถูก ✅ " + data.explanation;
    } else {
      state.mind = clampScore(state.mind - 1);
      updateStats();
      miniFeedbackEl.className = "feedback bad";
      miniFeedbackEl.textContent =
        "ลองคิดใหม่อีกนิดนะ ❗ " + data.explanation;
    }

    miniCorrectEl.textContent = miniCorrect;
    miniFeedbackEl.style.display = "block";
  }

  miniTagButtons.forEach((btn) => {
    btn.addEventListener("click", () => {
      const tag = btn.getAttribute("data-tag");
      handleMiniAnswer(tag);
    });
  });

  miniNextBtn.addEventListener("click", () => {
    miniIndex = (miniIndex + 1) % miniMessages.length;
    renderMini();
  });

  miniResetBtn.addEventListener("click", () => {
    miniIndex = 0;
    miniCorrect = 0;
    renderMini();
  });

  // ---------------------------
  // Self-Check
  // ---------------------------
  const selfQuestions = [
    "ฉันรู้สึกกลัวหรือกังวลทุกครั้งก่อนเปิดโซเชียลมีเดีย",
    "มีคนส่งข้อความหรือคอมเมนต์ทำให้ฉันรู้สึกแย่ ซ้ำ ๆ มากกว่าหนึ่งครั้ง",
    "ฉันคิดมากกับคำพูดบนออนไลน์จนนอนไม่หลับหรือพักผ่อนไม่เพียงพอ",
    "ฉันเริ่มหลีกเลี่ยงการไปโรงเรียนหรือการพบเพื่อน เพราะกลัวจะโดนล้อเรื่องในโซเชียล",
    "ฉันรู้สึกว่าตัวเองไม่มีค่า หรือไม่ดีพอ เพราะสิ่งที่คนพูดถึงฉันบนออนไลน์",
  ];

  const selfScale = [
    { value: 0, label: "ไม่เคยเลย" },
    { value: 1, label: "นาน ๆ ครั้ง" },
    { value: 2, label: "บ่อยครั้ง" },
    { value: 3, label: "แทบทุกวัน" },
  ];

  const selfcheckGrid = document.getElementById("selfcheckGrid");

  selfQuestions.forEach((q, qi) => {
    const item = document.createElement("div");
    item.className = "self-item";

    const p = document.createElement("p");
    p.textContent = q;
    item.appendChild(p);

    const opts = document.createElement("div");
    opts.className = "self-options";

    selfScale.forEach((s) => {
      const label = document.createElement("label");
      label.className = "self-radio";
      label.innerHTML = `
        <input type="radio" name="self-${qi}" value="${s.value}" />
        <span>${s.label}</span>
      `;
      opts.appendChild(label);

      label.addEventListener("click", () => {
        // remove active from siblings
        const siblings = opts.querySelectorAll(".self-radio");
        siblings.forEach((sib) => sib.classList.remove("active"));
        label.classList.add("active");
      });
    });

    item.appendChild(opts);
    selfcheckGrid.appendChild(item);
  });

  document
    .getElementById("calcSelfcheck")
    .addEventListener("click", () => {
      let total = 0;
      let answered = 0;

      selfQuestions.forEach((_, qi) => {
        const radios = document.querySelectorAll(
          `input[name="self-${qi}"]`
        );
        let chosen = null;
        radios.forEach((r) => {
          if (r.checked) chosen = parseInt(r.value, 10);
        });
        if (chosen !== null) {
          total += chosen;
          answered++;
        }
      });

      const resultBox = document.getElementById("selfResult");
      if (answered === 0) {
        resultBox.style.display = "block";
        resultBox.innerHTML =
          "<div class='result-title'>ลองตอบอย่างน้อย 1 ข้อก่อนนะ 🙂</div>" +
          "<div>การสังเกตใจตัวเองเริ่มจากการกล้าตอบว่าเรารู้สึกอย่างไรจริง ๆ</div>";
        return;
      }

      // max score = selfQuestions.length * 3
      const maxScore = selfQuestions.length * 3;
      const level = total / maxScore;

      let levelText = "";
      let advice = "";
      let badgeClass = "";
      if (level < 0.3) {
        levelText = "ระดับความเสี่ยงต่ำ";
        badgeClass = "safe";
        advice =
          "ตอนนี้ดูเหมือนว่ายังไม่มีสัญญาณของ Cyberbullying ที่รุนแรงมากนัก " +
          "แต่ก็ยังควรระวังคำพูดบนออนไลน์ และช่วยเป็นเพื่อนที่คอยสังเกตคนรอบตัวด้วยนะ 💚";
      } else if (level < 0.6) {
        levelText = "เริ่มมีความเสี่ยง / ควรเฝ้าระวัง";
        badgeClass = "warn";
        advice =
          "มีบางสัญญาณที่บอกว่าเรื่องบนออนไลน์เริ่มส่งผลต่อความรู้สึกของคุณ " +
          "ลองคุยกับเพื่อนที่ไว้ใจได้ หรือครูที่คุณรู้สึกสบายใจที่จะเล่าให้ฟัง และใช้เครื่องมือบล็อก/รายงานเมื่อจำเป็น 💛";
      } else {
        levelText = "มีผลกระทบชัดเจนต่อใจ / ควรขอความช่วยเหลือ";
        badgeClass = "danger";
        advice =
          "สิ่งที่คุณเจอไม่ได้เล็กน้อยเลย และคุณไม่ควรต้องรับมือคนเดียว " +
          "ลองคุยกับครูที่ไว้ใจได้ ครูแนะแนว ผู้ปกครอง หรือผู้เชี่ยวชาญ ถ้ารู้สึกว่าความเครียดเริ่มหนักขึ้น " +
          "การขอความช่วยเหลือไม่ใช่ความอ่อนแอ แต่มันคือความกล้าหาญ 💗";
      }

      resultBox.style.display = "block";
      resultBox.innerHTML =
        `<div class="result-title">ผลประเมินเบื้องต้น</div>` +
        `<div style="margin-bottom:6px;">` +
        `<span class="badge ${badgeClass}">🔎 ${levelText}</span>` +
        `</div>` +
        `<div>คะแนนรวมของคุณ: <b>${total}</b> จาก ${maxScore}</div>` +
        `<div style="margin-top:6px;">${advice}</div>` +
        `<div style="margin-top:8px; font-size:0.8rem; color:#9ca3af;">` +
        `*แบบประเมินนี้เป็นเพียงการช่วยให้คุณสังเกตตัวเอง ไม่ใช่การวินิจฉัยทางจิตวิทยาอย่างเป็นทางการ` +
        `</div>`;
    });

  document
    .getElementById("clearSelfcheck")
    .addEventListener("click", () => {
      selfQuestions.forEach((_, qi) => {
        const radios = document.querySelectorAll(
          `input[name="self-${qi}"]`
        );
        radios.forEach((r) => {
          r.checked = false;
        });
        const labels = document.querySelectorAll(
          `label.self-radio`
        );
        labels.forEach((l) => l.classList.remove("active"));
      });
      const resultBox = document.getElementById("selfResult");
      resultBox.style.display = "none";
      resultBox.innerHTML = "";
    });

  // ---------------------------
  // Init
  // ---------------------------
  updateStats();
  renderScenario(currentScenario);
  renderMini();
</script>
</body>
</html>
