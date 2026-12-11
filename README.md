<!DOCTYPE html>
<html lang="en" dir="ltr">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Pomodoro Study Timer</title>
  <style>
    @import url('https://fonts.googleapis.com/css2?family=Poppins:wght@400;500;600;700;800&display=swap');

    :root {
      --bg-gradient: linear-gradient(135deg, #1e4d3b 0%, #3a7d63 45%, #89c4a7 100%);
      --card-bg: rgba(24, 58, 45, 0.45);
      --card-border: rgba(214, 245, 227, 0.35);
      --text-color: #f4fbf7;
      --accent-color: #fde68a;
      --btn-bg: #fde68a;
      --btn-text: #1b4332;
      --ring-track: rgba(255, 255, 255, 0.2);
      --ring-progress: #fde68a;
      --shadow: 0 20px 50px rgba(0, 0, 0, 0.28);
    }

    /* 1. Ghibli Mode */
    [data-theme="ghibli"] {
      --bg-gradient: linear-gradient(135deg, #1e4d3b 0%, #3a7d63 45%, #89c4a7 100%);
      --card-bg: rgba(24, 58, 45, 0.48);
      --card-border: rgba(214, 245, 227, 0.35);
      --text-color: #f4fbf7;
      --accent-color: #fde68a;
      --btn-bg: #fde68a;
      --btn-text: #1b4332;
      --ring-progress: #fde68a;
    }

    /* 2. Harry Potter Mode */
    [data-theme="potter"] {
      --bg-gradient: linear-gradient(135deg, #140c1c 0%, #3b132a 50%, #5c1d24 100%);
      --card-bg: rgba(25, 14, 28, 0.65);
      --card-border: rgba(212, 175, 55, 0.45);
      --text-color: #fdf6e3;
      --accent-color: #f5c542;
      --btn-bg: #d4af37;
      --btn-text: #1a0f1d;
      --ring-progress: #f5c542;
    }

    /* 3. Japan Sakura Mode */
    [data-theme="japan"] {
      --bg-gradient: linear-gradient(135deg, #3b1c32 0%, #8c3b5e 50%, #e5989b 100%);
      --card-bg: rgba(59, 28, 50, 0.48);
      --card-border: rgba(255, 214, 224, 0.4);
      --text-color: #fff5f7;
      --accent-color: #ffd6e0;
      --btn-bg: #ffd6e0;
      --btn-text: #4a1533;
      --ring-progress: #ffb3c6;
    }

    /* 4. Autumn Leaves Mode */
    [data-theme="autumn"] {
      --bg-gradient: linear-gradient(135deg, #431407 0%, #9a3412 50%, #d97706 100%);
      --card-bg: rgba(67, 20, 7, 0.52);
      --card-border: rgba(254, 215, 170, 0.35);
      --text-color: #fff7ed;
      --accent-color: #fed7aa;
      --btn-bg: #fb923c;
      --btn-text: #2c0b02;
      --ring-progress: #fdba74;
    }

    /* 5. Cosmic Night Mode */
    [data-theme="cosmic"] {
      --bg-gradient: linear-gradient(135deg, #090d16 0%, #16213e 50%, #2c3e75 100%);
      --card-bg: rgba(15, 23, 42, 0.62);
      --card-border: rgba(147, 197, 253, 0.3);
      --text-color: #f8fafc;
      --accent-color: #93c5fd;
      --btn-bg: #93c5fd;
      --btn-text: #0f172a;
      --ring-progress: #93c5fd;
    }

    * {
      box-sizing: border-box;
      margin: 0;
      padding: 0;
      font-family: 'Poppins', sans-serif;
    }

    body {
      min-height: 100vh;
      background: var(--bg-gradient);
      color: var(--text-color);
      display: flex;
      flex-direction: column;
      align-items: center;
      justify-content: center;
      padding: 16px;
      transition: background 0.7s ease;
      overflow-x: hidden;
      position: relative;
    }

    /* Floating Particles */
    #particles-container {
      position: fixed;
      inset: 0;
      pointer-events: none;
      overflow: hidden;
      z-index: 0;
    }

    .particle {
      position: absolute;
      top: -10%;
      opacity: 0.75;
      animation: fall linear infinite;
      user-select: none;
    }

    @keyframes fall {
      0% {
        transform: translateY(-10vh) rotate(0deg) translateX(0);
        opacity: 0;
      }
      15% { opacity: 0.8; }
      85% { opacity: 0.8; }
      100% {
        transform: translateY(110vh) rotate(360deg) translateX(30px);
        opacity: 0;
      }
    }

    /* Top Bar */
    .top-bar {
      position: relative;
      z-index: 2;
      width: 100%;
      max-width: 560px;
      display: flex;
      justify-content: space-between;
      align-items: center;
      margin-bottom: 14px;
      gap: 8px;
      flex-wrap: wrap;
    }

    .theme-selector {
      display: flex;
      gap: 5px;
      flex-wrap: wrap;
      background: var(--card-bg);
      padding: 6px;
      border-radius: 16px;
      border: 1px solid var(--card-border);
      backdrop-filter: blur(12px);
    }

    .theme-btn {
      background: transparent;
      border: none;
      color: var(--text-color);
      padding: 6px 10px;
      border-radius: 11px;
      cursor: pointer;
      font-size: 0.8rem;
      font-weight: 600;
      transition: all 0.25s ease;
      display: flex;
      align-items: center;
      gap: 4px;
    }

    .theme-btn:hover {
      background: rgba(255, 255, 255, 0.15);
    }

    .theme-btn.active {
      background: var(--btn-bg);
      color: var(--btn-text);
      box-shadow: 0 4px 12px rgba(0, 0, 0, 0.2);
    }

    .icon-actions {
      display: flex;
      gap: 6px;
    }

    .action-icon-btn {
      background: var(--card-bg);
      border: 1px solid var(--card-border);
      color: var(--text-color);
      height: 38px;
      min-width: 38px;
      padding: 0 10px;
      border-radius: 12px;
      cursor: pointer;
      display: flex;
      align-items: center;
      justify-content: center;
      font-size: 0.9rem;
      font-weight: 700;
      backdrop-filter: blur(12px);
      transition: transform 0.2s, background 0.2s;
    }

    .action-icon-btn:hover {
      transform: scale(1.06);
      background: rgba(255, 255, 255, 0.25);
    }

    /* Main Card */
    .main-card {
      position: relative;
      z-index: 2;
      width: 100%;
      max-width: 560px;
      background: var(--card-bg);
      border: 1px solid var(--card-border);
      border-radius: 28px;
      padding: 26px 22px;
      backdrop-filter: blur(16px);
      -webkit-backdrop-filter: blur(16px);
      box-shadow: var(--shadow);
      text-align: center;
      transition: all 0.4s ease;
    }

    .theme-quote {
      font-size: 0.9rem;
      color: var(--accent-color);
      margin-bottom: 16px;
      font-weight: 500;
      min-height: 24px;
    }

    /* Mode Tabs */
    .mode-tabs {
      display: flex;
      justify-content: center;
      gap: 8px;
      margin-bottom: 22px;
      background: rgba(0, 0, 0, 0.2);
      padding: 6px;
      border-radius: 16px;
    }

    .mode-tab {
      flex: 1;
      padding: 9px 8px;
      border: none;
      border-radius: 12px;
      background: transparent;
      color: var(--text-color);
      font-weight: 600;
      font-size: 0.85rem;
      cursor: pointer;
      transition: all 0.25s ease;
    }

    .mode-tab.active {
      background: var(--btn-bg);
      color: var(--btn-text);
      box-shadow: 0 4px 12px rgba(0, 0, 0, 0.18);
    }

    /* Circular Timer */
    .timer-wrapper {
      position: relative;
      width: 240px;
      height: 240px;
      margin: 0 auto 22px;
      display: flex;
      align-items: center;
      justify-content: center;
    }

    .progress-ring {
      position: absolute;
      top: 0;
      left: 0;
      transform: rotate(-90deg);
    }

    .progress-ring__track {
      stroke: var(--ring-track);
      stroke-width: 9;
      fill: transparent;
    }

    .progress-ring__circle {
      stroke: var(--ring-progress);
      stroke-width: 9;
      stroke-linecap: round;
      fill: transparent;
      transition: stroke-dashoffset 0.3s linear, stroke 0.4s ease;
    }

    .timer-display {
      position: relative;
      z-index: 2;
      display: flex;
      flex-direction: column;
      align-items: center;
    }

    .time-text {
      font-size: 3.3rem;
      font-weight: 800;
      letter-spacing: 2px;
      line-height: 1;
      font-variant-numeric: tabular-nums;
    }

    .status-label {
      font-size: 0.85rem;
      margin-top: 8px;
      opacity: 0.88;
      font-weight: 500;
    }

    /* Controls */
    .controls {
      display: flex;
      justify-content: center;
      align-items: center;
      gap: 12px;
      margin-bottom: 20px;
    }

    .btn-primary {
      background: var(--btn-bg);
      color: var(--btn-text);
      border: none;
      padding: 13px 38px;
      border-radius: 16px;
      font-size: 1.05rem;
      font-weight: 800;
      cursor: pointer;
      box-shadow: 0 8px 20px rgba(0, 0, 0, 0.2);
      transition: transform 0.2s, box-shadow 0.2s;
      letter-spacing: 0.5px;
    }

    .btn-primary:hover {
      transform: translateY(-2px);
      box-shadow: 0 12px 24px rgba(0, 0, 0, 0.28);
    }

    .btn-secondary {
      background: rgba(255, 255, 255, 0.15);
      color: var(--text-color);
      border: 1px solid var(--card-border);
      padding: 13px 20px;
      border-radius: 16px;
      font-size: 0.95rem;
      font-weight: 600;
      cursor: pointer;
      transition: background 0.2s;
    }

    .btn-secondary:hover {
      background: rgba(255, 255, 255, 0.25);
    }

    /* Task Input */
    .task-box {
      display: flex;
      gap: 8px;
      margin-bottom: 14px;
    }

    .task-input {
      flex: 1;
      background: rgba(0, 0, 0, 0.22);
      border: 1px solid var(--card-border);
      border-radius: 12px;
      padding: 10px 14px;
      color: var(--text-color);
      font-size: 0.9rem;
      outline: none;
    }

    .task-input::placeholder {
      color: rgba(255, 255, 255, 0.6);
    }

    /* Stats Bar */
    .stats-bar {
      display: flex;
      justify-content: space-between;
      align-items: center;
      font-size: 0.85rem;
      opacity: 0.9;
      padding-top: 10px;
      border-top: 1px solid rgba(255, 255, 255, 0.15);
    }

    /* Settings Modal */
    .modal-overlay {
      position: fixed;
      inset: 0;
      background: rgba(0, 0, 0, 0.68);
      backdrop-filter: blur(6px);
      display: none;
      align-items: center;
      justify-content: center;
      z-index: 10;
      padding: 16px;
    }

    .modal-overlay.open {
      display: flex;
    }

    .modal-box {
      background: #1e293b;
      color: #f8fafc;
      width: 100%;
      max-width: 390px;
      border-radius: 22px;
      padding: 24px;
      border: 1px solid rgba(255, 255, 255, 0.15);
      box-shadow: 0 25px 50px rgba(0, 0, 0, 0.4);
    }

    .modal-header {
      display: flex;
      justify-content: space-between;
      align-items: center;
      margin-bottom: 18px;
    }

    .modal-header h3 {
      font-size: 1.1rem;
    }

    .close-modal {
      background: transparent;
      border: none;
      color: #94a3b8;
      font-size: 1.5rem;
      cursor: pointer;
    }

    .setting-row {
      display: flex;
      justify-content: space-between;
      align-items: center;
      margin-bottom: 14px;
    }

    .setting-row label {
      font-weight: 500;
      font-size: 0.92rem;
    }

    .setting-row input {
      width: 85px;
      padding: 8px;
      border-radius: 10px;
      border: 1px solid #475569;
      background: #0f172a;
      color: #fff;
      font-size: 1rem;
      text-align: center;
      font-weight: 700;
    }

    .save-settings-btn {
      width: 100%;
      padding: 12px;
      background: #38bdf8;
      color: #0f172a;
      border: none;
      border-radius: 12px;
      font-weight: 700;
      font-size: 0.98rem;
      cursor: pointer;
      margin-top: 8px;
    }

    @media (max-width: 520px) {
      .theme-selector {
        width: 100%;
        justify-content: center;
      }
      .top-bar {
        justify-content: center;
      }
      .timer-wrapper {
        width: 210px;
        height: 210px;
      }
      .time-text {
        font-size: 2.8rem;
      }
    }
  </style>
</head>
<body data-theme="ghibli">

  <div id="particles-container"></div>

  <!-- Top Controls -->
  <div class="top-bar">
    <div class="theme-selector">
      <button class="theme-btn active" onclick="setTheme('ghibli', this)">🌿 <span data-i18n="themeGhibli">Ghibli</span></button>
      <button class="theme-btn" onclick="setTheme('potter', this)">⚡ <span data-i18n="themePotter">Hogwarts</span></button>
      <button class="theme-btn" onclick="setTheme('japan', this)">🌸 <span data-i18n="themeJapan">Japan</span></button>
      <button class="theme-btn" onclick="setTheme('autumn', this)">🍁 <span data-i18n="themeAutumn">Autumn</span></button>
      <button class="theme-btn" onclick="setTheme('cosmic', this)">🌌 <span data-i18n="themeCosmic">Cosmic</span></button>
    </div>

    <div class="icon-actions">
      <button class="action-icon-btn" onclick="toggleLanguage()" id="lang-btn" title="Switch Language">FR</button>
      <button class="action-icon-btn" onclick="testBell()" title="Test Alarm Sound">🔔</button>
      <button class="action-icon-btn" onclick="openSettings()" title="Timer Settings">⚙️</button>
      <button class="action-icon-btn" onclick="toggleFullscreen()" id="fullscreen-btn" title="Fullscreen">⛶</button>
    </div>
  </div>

  <!-- Main Card -->
  <div class="main-card">
    <div class="theme-quote" id="theme-quote"></div>

    <div class="mode-tabs">
      <button class="mode-tab active" id="tab-focus" onclick="switchMode('focus')">📚 <span data-i18n="focusTab">Focus</span></button>
      <button class="mode-tab" id="tab-short" onclick="switchMode('short')">☕ <span data-i18n="shortTab">Short Break</span></button>
      <button class="mode-tab" id="tab-long" onclick="switchMode('long')">🛋️ <span data-i18n="longTab">Long Break</span></button>
    </div>

    <div class="timer-wrapper">
      <svg class="progress-ring" width="240" height="240" viewBox="0 0 240 240">
        <circle class="progress-ring__track" cx="120" cy="120" r="108" />
        <circle class="progress-ring__circle" id="progress-circle" cx="120" cy="120" r="108" />
      </svg>
      <div class="timer-display">
        <div class="time-text" id="time-display">25:00</div>
        <div class="status-label" id="status-label">Ready to focus?</div>
      </div>
    </div>

    <div class="controls">
      <button class="btn-primary" id="start-btn" onclick="toggleTimer()">Start</button>
      <button class="btn-secondary" id="reset-btn" onclick="resetTimer()">Reset</button>
    </div>

    <div class="task-box">
      <input type="text" class="task-input" id="task-input" placeholder="What are you studying in this session?" />
    </div>

    <div class="stats-bar">
      <span><span data-i18n="sessionsLabel">Completed sessions today:</span> <strong id="session-count">0</strong> 🎯</span>
      <button onclick="resetSessions()" style="background:none;border:none;color:inherit;text-decoration:underline;cursor:pointer;font-size:0.82rem;" data-i18n="clearBtn">Clear</button>
    </div>
  </div>

  <!-- Settings Modal -->
  <div class="modal-overlay" id="settings-modal">
    <div class="modal-box">
      <div class="modal-header">
        <h3 data-i18n="settingsTitle">⏱️ Timer Settings (Minutes)</h3>
        <button class="close-modal" onclick="closeSettings()">&times;</button>
      </div>
      <div class="setting-row">
        <label data-i18n="focusLabel">📚 Study / Focus:</label>
        <input type="number" id="input-focus" min="1" max="180" value="25" />
      </div>
      <div class="setting-row">
        <label data-i18n="shortLabel">☕ Short Break:</label>
        <input type="number" id="input-short" min="1" max="60" value="5" />
      </div>
      <div class="setting-row">
        <label data-i18n="longLabel">🛋️ Long Break:</label>
        <input type="number" id="input-long" min="1" max="90" value="15" />
      </div>
      <button class="save-settings-btn" onclick="saveSettings()" data-i18n="saveBtn">Save & Apply</button>
    </div>
  </div>

  <script>
    // Bilingual Dictionary (EN / FR)
    const i18n = {
      en: {
        themeGhibli: "Ghibli",
        themePotter: "Hogwarts",
        themeJapan: "Japan",
        themeAutumn: "Autumn",
        themeCosmic: "Cosmic",
        focusTab: "Study",
        shortTab: "Short Break",
        longTab: "Long Break",
        start: "Start",
        pause: "Pause",
        resume: "Resume",
        reset: "Reset",
        ready: "Ready to focus?",
        paused: "Paused",
        focusing: "Deep focus in progress 🔥",
        breaking: "Enjoy your break ☕",
        doneFocus: "Great job! Study session complete 🎉",
        doneBreak: "Break is over! Back to study 💪",
        placeholder: "What are you studying in this session?",
        sessionsLabel: "Completed sessions today:",
        clearBtn: "Clear",
        settingsTitle: "⏱️ Timer Settings (Minutes)",
        focusLabel: "📚 Study Time:",
        shortLabel: "☕ Short Break:",
        longLabel: "🛋️ Long Break:",
        saveBtn: "Save & Apply",
        notifTitle: "Pomodoro Timer",
        notifFocusDone: "Study session finished! Time for a break.",
        notifBreakDone: "Break is over! Ready to study again?",
        quotes: {
          ghibli: "“Quiet focus creates miracles. Take a deep breath and begin.” 🌿",
          potter: "“Wit beyond measure is a man's greatest treasure. Lumos!” ⚡",
          japan: "“Small steps every day build mountains of achievement.” 🌸",
          autumn: "“Cozy autumn vibes for deep concentration and progress.” 🍁",
          cosmic: "“Under these stars, you are building your future step by step.” 🌌"
        }
      },
      fr: {
        themeGhibli: "Ghibli",
        themePotter: "Poudlard",
        themeJapan: "Japon",
        themeAutumn: "Automne",
        themeCosmic: "Étoiles",
        focusTab: "Étude",
        shortTab: "Pause courte",
        longTab: "Longue pause",
        start: "Démarrer",
        pause: "Pause",
        resume: "Reprendre",
        reset: "Réinitialiser",
        ready: "Prête à étudier ?",
        paused: "En pause",
        focusing: "Concentration intense 🔥",
        breaking: "Profite de ta pause ☕",
        doneFocus: "Bravo ! Session d'étude terminée 🎉",
        doneBreak: "Pause terminée ! On reprend 💪",
        placeholder: "Quelle matière révises-tu durant cette session ?",
        sessionsLabel: "Sessions terminées aujourd'hui :",
        clearBtn: "Effacer",
        settingsTitle: "⏱️ Réglages du minuteur (Minutes)",
        focusLabel: "📚 Temps d'étude :",
        shortLabel: "☕ Pause courte :",
        longLabel: "🛋️ Longue pause :",
        saveBtn: "Enregistrer",
        notifTitle: "Minuteur Pomodoro",
        notifFocusDone: "Session d'étude terminée ! C'est l'heure de la pause.",
        notifBreakDone: "La pause est finie ! Prête à reprendre ?",
        quotes: {
          ghibli: "« Le calme crée des miracles. Respire profondément et lance-toi. » 🌿",
          potter: "« L'esprit est notre plus grande magie. Lumos sur tes objectifs ! » ⚡",
          japan: "« Chaque petit pas construit une montagne de réussite. » 🌸",
          autumn: "« Une ambiance d'automne chaleureuse pour une concentration maximale. » 🍁",
          cosmic: "« Sous ces étoiles, tu construis ton avenir pas à pas. » 🌌"
        }
      }
    };

    const themeParticles = {
      ghibli: ["🍃", "🌱", "✨", "🍀"],
      potter: ["✨", "⚡", "🦉", "📜"],
      japan: ["🌸", "💮", "🎐", "✨"],
      autumn: ["🍁", "🍂", "🌻", "🧡"],
      cosmic: ["⭐", "✨", "🌙", "💫"]
    };

    let currentLang = 'en';
    let currentTheme = 'ghibli';
    let durations = { focus: 25, short: 5, long: 15 };
    let currentMode = 'focus';

    // Timestamp-based variables for accurate background execution
    let timeLeft = durations.focus * 60;
    let totalTime = durations.focus * 60;
    let endTime = null;
    let timerInterval = null;
    let isRunning = false;
    let completedSessions = 0;

    // SVG Ring Setup
    const circle = document.getElementById('progress-circle');
    const radius = circle.r.baseVal.value;
    const circumference = radius * 2 * Math.PI;
    circle.style.strokeDasharray = `${circumference} ${circumference}`;
    circle.style.strokeDashoffset = 0;

    function setProgress(percent) {
      const offset = circumference - (percent / 100) * circumference;
      circle.style.strokeDashoffset = offset;
    }

    // Unlock AudioContext on first user interaction so alarm always plays even in background
    let audioCtx = null;
    function initAudio() {
      if (!audioCtx) {
        audioCtx = new (window.AudioContext || window.webkitAudioContext)();
      }
      if (audioCtx.state === 'suspended') {
        audioCtx.resume();
      }
    }

    function updateDisplay() {
      const minutes = Math.floor(timeLeft / 60);
      const seconds = timeLeft % 60;
      const formatted = `${String(minutes).padStart(2, '0')}:${String(seconds).padStart(2, '0')}`;
      document.getElementById('time-display').textContent = formatted;
      document.title = `(${formatted}) Pomodoro`;

      const percent = totalTime > 0 ? ((totalTime - timeLeft) / totalTime) * 100 : 0;
      setProgress(100 - percent);
    }

    function toggleTimer() {
      initAudio();
      requestNotificationPermission();

      const t = i18n[currentLang];
      const startBtn = document.getElementById('start-btn');
      const statusLabel = document.getElementById('status-label');

      if (isRunning) {
        clearInterval(timerInterval);
        isRunning = false;
        startBtn.textContent = t.resume;
        statusLabel.textContent = t.paused;
      } else {
        isRunning = true;
        startBtn.textContent = t.pause;
        statusLabel.textContent = currentMode === 'focus' ? t.focusing : t.breaking;

        // Calculate exact end timestamp
        endTime = Date.now() + timeLeft * 1000;

        timerInterval = setInterval(tick, 250);
      }
    }

    function tick() {
      if (!isRunning) return;
      const remainingMs = endTime - Date.now();
      const newTimeLeft = Math.max(0, Math.ceil(remainingMs / 1000));

      if (newTimeLeft !== timeLeft) {
        timeLeft = newTimeLeft;
        updateDisplay();
      }

      if (timeLeft <= 0) {
        finishSession();
      }
    }

    // Recalculate immediately when switching back to the tab
    document.addEventListener("visibilitychange", () => {
      if (!document.hidden && isRunning) {
        tick();
      }
    });

    function resetTimer() {
      clearInterval(timerInterval);
      isRunning = false;
      endTime = null;
      timeLeft = durations[currentMode] * 60;
      totalTime = timeLeft;

      const t = i18n[currentLang];
      document.getElementById('start-btn').textContent = t.start;
      document.getElementById('status-label').textContent = t.ready;
      updateDisplay();
    }

    function finishSession() {
      clearInterval(timerInterval);
      isRunning = false;
      endTime = null;
      playAlarmChime();

      const t = i18n[currentLang];
      document.getElementById('start-btn').textContent = t.start;

      if (currentMode === 'focus') {
        completedSessions++;
        document.getElementById('session-count').textContent = completedSessions;
        sendNotification(t.notifTitle, t.notifFocusDone);
        switchMode(completedSessions % 4 === 0 ? 'long' : 'short');
        document.getElementById('status-label').textContent = t.doneFocus;
      } else {
        sendNotification(t.notifTitle, t.notifBreakDone);
        switchMode('focus');
        document.getElementById('status-label').textContent = t.doneBreak;
      }
    }

    function switchMode(mode) {
      currentMode = mode;
      document.querySelectorAll('.mode-tab').forEach(btn => btn.classList.remove('active'));
      document.getElementById(`tab-${mode}`).classList.add('active');
      resetTimer();
    }

    function setTheme(themeName, btnElement) {
      currentTheme = themeName;
      document.body.setAttribute('data-theme', themeName);
      document.querySelectorAll('.theme-btn').forEach(b => b.classList.remove('active'));
      if (btnElement) btnElement.classList.add('active');

      document.getElementById('theme-quote').textContent = i18n[currentLang].quotes[themeName];
      spawnParticles(themeParticles[themeName]);
    }

    function spawnParticles(symbols) {
      const container = document.getElementById('particles-container');
      container.innerHTML = '';
      for (let i = 0; i < 16; i++) {
        const span = document.createElement('span');
        span.className = 'particle';
        span.textContent = symbols[Math.floor(Math.random() * symbols.length)];
        span.style.left = Math.random() * 100 + 'vw';
        span.style.animationDuration = (8 + Math.random() * 10) + 's';
        span.style.animationDelay = (Math.random() * 8) + 's';
        span.style.fontSize = (1 + Math.random() * 0.8) + 'rem';
        container.appendChild(span);
      }
    }

    function toggleLanguage() {
      currentLang = currentLang === 'en' ? 'fr' : 'en';
      document.documentElement.lang = currentLang;
      document.getElementById('lang-btn').textContent = currentLang === 'en' ? 'FR' : 'EN';
      applyTranslations();
    }

    function applyTranslations() {
      const t = i18n[currentLang];
      document.querySelectorAll('[data-i18n]').forEach(el => {
        const key = el.getAttribute('data-i18n');
        if (t[key]) el.textContent = t[key];
      });

      document.getElementById('task-input').placeholder = t.placeholder;
      document.getElementById('reset-btn').textContent = t.reset;
      document.getElementById('theme-quote').textContent = t.quotes[currentTheme];

      const startBtn = document.getElementById('start-btn');
      const statusLabel = document.getElementById('status-label');

      if (isRunning) {
        startBtn.textContent = t.pause;
        statusLabel.textContent = currentMode === 'focus' ? t.focusing : t.breaking;
      } else if (timeLeft < totalTime && timeLeft > 0) {
        startBtn.textContent = t.resume;
        statusLabel.textContent = t.paused;
      } else {
        startBtn.textContent = t.start;
        statusLabel.textContent = t.ready;
      }
    }

    function toggleFullscreen() {
      const btn = document.getElementById('fullscreen-btn');
      if (!document.fullscreenElement) {
        document.documentElement.requestFullscreen().catch(() => {});
        btn.textContent = '✕';
      } else {
        document.exitFullscreen().catch(() => {});
        btn.textContent = '⛶';
      }
    }

    function openSettings() {
      document.getElementById('input-focus').value = durations.focus;
      document.getElementById('input-short').value = durations.short;
      document.getElementById('input-long').value = durations.long;
      document.getElementById('settings-modal').classList.add('open');
    }

    function closeSettings() {
      document.getElementById('settings-modal').classList.remove('open');
    }

    function saveSettings() {
      const f = parseInt(document.getElementById('input-focus').value) || 25;
      const s = parseInt(document.getElementById('input-short').value) || 5;
      const l = parseInt(document.getElementById('input-long').value) || 15;

      durations = {
        focus: Math.max(1, Math.min(180, f)),
        short: Math.max(1, Math.min(60, s)),
        long: Math.max(1, Math.min(90, l))
      };

      closeSettings();
      resetTimer();
    }

    function resetSessions() {
      completedSessions = 0;
      document.getElementById('session-count').textContent = '0';
    }

    // Pleasant 3-note chime that plays clearly even in background tabs
    function playAlarmChime() {
      try {
        initAudio();
        const notes = [523.25, 659.25, 783.99, 1046.50]; // C5, E5, G5, C6
        notes.forEach((freq, idx) => {
          const osc = audioCtx.createOscillator();
          const gain = audioCtx.createGain();
          osc.type = 'triangle';
          osc.frequency.setValueAtTime(freq, audioCtx.currentTime + idx * 0.22);

          gain.gain.setValueAtTime(0.001, audioCtx.currentTime + idx * 0.22);
          gain.gain.exponentialRampToValueAtTime(0.4, audioCtx.currentTime + idx * 0.22 + 0.04);
          gain.gain.exponentialRampToValueAtTime(0.001, audioCtx.currentTime + idx * 0.22 + 0.9);

          osc.connect(gain);
          gain.connect(audioCtx.destination);
          osc.start(audioCtx.currentTime + idx * 0.22);
          osc.stop(audioCtx.currentTime + idx * 0.22 + 0.95);
        });
      } catch (e) {}
    }

    function testBell() {
      playAlarmChime();
    }

    function requestNotificationPermission() {
      if ("Notification" in window && Notification.permission === "default") {
        Notification.requestPermission();
      }
    }

    function sendNotification(title, body) {
      if ("Notification" in window && Notification.permission === "granted") {
        new Notification(title, { body });
      }
    }

    // Initial Boot
    setTheme('ghibli', document.querySelector('.theme-btn'));
    applyTranslations();
    updateDisplay();
  </script>
</body>
</html>

