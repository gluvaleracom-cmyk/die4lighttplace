[index22.html](https://github.com/user-attachments/files/23827763/index22.html)
<!DOCTYPE html>
<html lang="ru">
<head>
  <meta charset="UTF-8" />
  <title>Панель заготовок</title>
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <style>
    * {
      box-sizing: border-box;
      margin: 0;
      padding: 0;
    }

    :root {
      --bg-gradient: linear-gradient(135deg, #d9b4ff, #f1e4ff);
      --card-bg: rgba(255, 255, 255, 0.18);
      --border-glass: rgba(255, 255, 255, 0.4);
      --accent: #8b5cf6;
      --accent-soft: rgba(139, 92, 246, 0.2);
      --accent-strong: #6d28d9;
      --text-main: #1f2933;
      --text-muted: #6b7280;
      --danger: #ef4444;
      --shadow-soft: 0 18px 40px rgba(15, 23, 42, 0.25);
      --radius-xl: 22px;
      --radius-lg: 16px;
    }

    body {
      font-family: -apple-system, BlinkMacSystemFont, "SF Pro Text", system-ui, sans-serif;
      min-height: 100vh;
      background: var(--bg-gradient);
      color: var(--text-main);
      display: flex;
      align-items: stretch;
      justify-content: stretch;
    }

    /* AUTH LAYER */
    .auth-overlay {
      position: fixed;
      inset: 0;
      display: flex;
      align-items: center;
      justify-content: center;
      z-index: 20;
      backdrop-filter: blur(18px);
      background: radial-gradient(circle at top left, rgba(255, 255, 255, 0.8), rgba(168, 85, 247, 0.45));
    }

    .auth-card {
      width: 100%;
      max-width: 480px;
      padding: 32px 28px 26px;
      border-radius: 26px;
      background: rgba(255, 255, 255, 0.25);
      border: 1px solid var(--border-glass);
      box-shadow: var(--shadow-soft);
      backdrop-filter: blur(28px);
    }

    .auth-header {
      display: flex;
      justify-content: space-between;
      align-items: center;
      margin-bottom: 18px;
    }

    .auth-title {
      font-size: 24px;
      font-weight: 700;
      letter-spacing: 0.03em;
      text-transform: uppercase;
      color: var(--accent-strong);
    }

    .auth-subtitle {
      font-size: 12px;
      color: var(--text-muted);
      text-transform: uppercase;
      letter-spacing: 0.12em;
    }

    .auth-tabs {
      display: grid;
      grid-template-columns: 1fr 1fr;
      padding: 4px;
      border-radius: 999px;
      background: rgba(255, 255, 255, 0.6);
      margin-bottom: 18px;
    }

    .auth-tab {
      font-size: 13px;
      padding: 7px 0;
      border-radius: 999px;
      border: none;
      cursor: pointer;
      background: none;
      font-weight: 600;
      letter-spacing: 0.06em;
      text-transform: uppercase;
      color: var(--text-muted);
      transition: background 0.2s, color 0.2s, transform 0.1s;
    }

    .auth-tab.active {
      background: var(--accent);
      color: #fff;
      transform: translateY(-1px);
      box-shadow: 0 7px 16px rgba(88, 28, 135, 0.45);
    }

    .auth-form {
      display: none;
      animation: fadeIn 0.25s ease-out;
    }

    .auth-form.active {
      display: block;
    }

    .field {
      margin-bottom: 14px;
    }

    .field-label {
      font-size: 12px;
      text-transform: uppercase;
      letter-spacing: 0.12em;
      margin-bottom: 6px;
      color: var(--text-muted);
    }

    .field-input,
    .field-select,
    .field-textarea {
      width: 100%;
      border-radius: 999px;
      border: 1px solid rgba(148, 163, 184, 0.5);
      padding: 9px 14px;
      font-size: 14px;
      outline: none;
      background: rgba(255, 255, 255, 0.9);
      transition: border-color 0.15s, box-shadow 0.15s, background 0.15s;
    }

    .field-textarea {
      border-radius: 18px;
      min-height: 76px;
      resize: vertical;
    }

    .field-input:focus,
    .field-select:focus,
    .field-textarea:focus {
      border-color: var(--accent);
      box-shadow: 0 0 0 1px rgba(139, 92, 246, 0.45);
      background: #fff;
    }

    .field-select {
      appearance: none;
      background-image: linear-gradient(45deg, transparent 50%, #9ca3af 50%),
        linear-gradient(135deg, #9ca3af 50%, transparent 50%);
      background-position: calc(100% - 18px) calc(50% - 4px),
        calc(100% - 13px) calc(50% - 4px);
      background-size: 6px 6px, 6px 6px;
      background-repeat: no-repeat;
    }

    .auth-button {
      width: 100%;
      margin-top: 4px;
      border-radius: 999px;
      border: none;
      padding: 10px 16px;
      font-weight: 600;
      text-transform: uppercase;
      letter-spacing: 0.14em;
      cursor: pointer;
      background: linear-gradient(135deg, #a855f7, #6366f1);
      color: #fff;
      box-shadow: 0 12px 22px rgba(88, 28, 135, 0.6);
      transition: transform 0.12s ease, box-shadow 0.12s ease, filter 0.12s;
    }

    .auth-button:hover {
      transform: translateY(-1px);
      filter: brightness(1.03);
      box-shadow: 0 16px 30px rgba(76, 29, 149, 0.7);
    }

    .auth-note {
      margin-top: 10px;
      font-size: 11px;
      color: var(--text-muted);
      line-height: 1.5;
    }

    .auth-alert {
      margin-top: 6px;
      font-size: 12px;
      color: var(--danger);
    }

    @keyframes fadeIn {
      from {
        opacity: 0;
        transform: translateY(4px);
      }
      to {
        opacity: 1;
        transform: translateY(0);
      }
    }

    /* LAYOUT MAIN APP */

    .app {
      display: none;
      width: 100%;
      padding: 18px;
      gap: 18px;
    }

    .app.visible {
      display: grid;
      grid-template-columns: 260px minmax(0, 1fr);
      max-width: 1440px;
      margin: 0 auto;
      width: 100%;
    }

    .sidebar {
      border-radius: var(--radius-xl);
      padding: 16px 12px;
      background: rgba(255, 255, 255, 0.28);
      backdrop-filter: blur(20px);
      box-shadow: var(--shadow-soft);
      border: 1px solid rgba(255, 255, 255, 0.6);
      display: flex;
      flex-direction: column;
      min-height: 0;
    }

    .sidebar-header {
      display: flex;
      align-items: center;
      justify-content: space-between;
      margin-bottom: 8px;
      padding: 0 6px 6px;
      border-bottom: 1px dashed rgba(148, 163, 184, 0.5);
    }

    .sidebar-title {
      font-weight: 700;
      font-size: 18px;
      letter-spacing: 0.06em;
      text-transform: uppercase;
      color: var(--accent-strong);
    }

    .sidebar-tag {
      font-size: 11px;
      padding: 3px 9px;
      border-radius: 999px;
      border: 1px solid rgba(148, 163, 184, 0.6);
      background: rgba(255, 255, 255, 0.9);
      text-transform: uppercase;
      letter-spacing: 0.14em;
      color: var(--text-muted);
    }

    .category-list {
      margin-top: 10px;
      overflow-y: auto;
      padding-right: 4px;
      flex: 1;
    }

    .category-item {
      display: flex;
      align-items: center;
      justify-content: space-between;
      padding: 7px 8px;
      border-radius: 13px;
      cursor: pointer;
      margin-bottom: 4px;
      transition: background 0.12s, transform 0.05s;
    }

    .category-item:hover {
      background: rgba(255, 255, 255, 0.9);
      transform: translateY(-1px);
    }

    .category-item.active {
      background: var(--accent);
      color: #fff;
      box-shadow: 0 10px 22px rgba(88, 28, 135, 0.55);
    }

    .category-label {
      font-size: 13px;
      letter-spacing: 0.12em;
      text-transform: uppercase;
      font-weight: 600;
      white-space: nowrap;
      overflow: hidden;
      text-overflow: ellipsis;
    }

    .category-actions {
      display: flex;
      gap: 4px;
      font-size: 12px;
    }

    .icon-btn {
      width: 20px;
      height: 20px;
      border-radius: 999px;
      border: none;
      cursor: pointer;
      background: rgba(255, 255, 255, 0.6);
      display: inline-flex;
      align-items: center;
      justify-content: center;
      font-size: 11px;
      padding: 0;
      transition: background 0.1s, transform 0.05s;
    }

    .icon-btn:hover {
      background: #fff;
      transform: translateY(-1px);
    }

    .icon-btn.danger:hover {
      background: rgba(248, 113, 113, 0.15);
    }

    /* MAIN PANEL */

    .main-panel {
      display: flex;
      flex-direction: column;
      gap: 12px;
    }

    .top-bar {
      display: flex;
      justify-content: space-between;
      align-items: center;
    }

    .page-title {
      font-size: 26px;
      font-weight: 700;
      letter-spacing: 0.1em;
      text-transform: uppercase;
      color: #4c1d95;
    }

    .user-chip {
      display: inline-flex;
      align-items: center;
      gap: 6px;
      padding: 6px 10px;
      border-radius: 999px;
      background: rgba(255, 255, 255, 0.7);
      border: 1px solid rgba(148, 163, 184, 0.6);
      font-size: 12px;
      color: var(--text-muted);
    }

    .user-dot {
      width: 6px;
      height: 6px;
      border-radius: 50%;
      background: #22c55e;
      box-shadow: 0 0 0 4px rgba(34, 197, 94, 0.3);
    }

    .card {
      flex: 1;
      border-radius: var(--radius-xl);
      background: var(--card-bg);
      border: 1px solid var(--border-glass);
      box-shadow: var(--shadow-soft);
      backdrop-filter: blur(26px);
      padding: 18px 18px 16px;
      display: flex;
      flex-direction: column;
      min-height: 320px;
    }

    .card-header {
      display: flex;
      justify-content: space-between;
      align-items: center;
      margin-bottom: 10px;
    }

    .card-title-group {
      display: flex;
      flex-direction: column;
      gap: 4px;
    }

    .card-title {
      font-size: 16px;
      font-weight: 600;
      letter-spacing: 0.14em;
      text-transform: uppercase;
      color: var(--accent-strong);
    }

    .card-subtitle {
      font-size: 12px;
      color: var(--text-muted);
    }

    .template-controls {
      display: flex;
      align-items: center;
      gap: 8px;
    }

    .template-select {
      min-width: 180px;
    }

    .pill {
      border-radius: 999px;
      padding: 5px 10px;
      border: 1px solid rgba(148, 163, 184, 0.6);
      background: rgba(255, 255, 255, 0.85);
      font-size: 11px;
      text-transform: uppercase;
      letter-spacing: 0.12em;
      color: var(--text-muted);
    }

    .pill.accent {
      border-color: rgba(129, 140, 248, 0.9);
      background: rgba(129, 140, 248, 0.15);
      color: var(--accent-strong);
    }

    .btn {
      border-radius: 999px;
      border: none;
      padding: 6px 10px;
      font-size: 11px;
      text-transform: uppercase;
      letter-spacing: 0.12em;
      cursor: pointer;
      background: rgba(255, 255, 255, 0.9);
      color: var(--text-main);
      border: 1px solid rgba(148, 163, 184, 0.7);
      transition: background 0.12s, transform 0.05s, box-shadow 0.12s;
      display: inline-flex;
      align-items: center;
      gap: 5px;
    }

    .btn:hover {
      background: #fff;
      transform: translateY(-1px);
      box-shadow: 0 9px 18px rgba(148, 163, 184, 0.55);
    }

    .btn.primary {
      background: var(--accent);
      color: #fff;
      border-color: transparent;
      box-shadow: 0 10px 24px rgba(88, 28, 135, 0.7);
    }

    .btn.primary:hover {
      filter: brightness(1.03);
    }

    .btn.danger {
      background: rgba(248, 113, 113, 0.1);
      color: #b91c1c;
      border-color: rgba(248, 113, 113, 0.8);
    }

    .card-body {
      flex: 1;
      display: flex;
      flex-direction: column;
      gap: 8px;
      margin-top: 4px;
    }

    .template-title-input {
      border-radius: 999px;
      border: 1px dashed rgba(148, 163, 184, 0.9);
      padding: 8px 12px;
      font-size: 13px;
      outline: none;
      background: rgba(255, 255, 255, 0.85);
    }

    .template-textarea {
      flex: 1;
      border-radius: 18px;
      border: 1px solid rgba(148, 163, 184, 0.7);
      padding: 10px 14px;
      font-size: 14px;
      outline: none;
      resize: vertical;
      background: rgba(255, 255, 255, 0.92);
      line-height: 1.6;
      white-space: pre-wrap;
    }

    .card-footer {
      margin-top: 10px;
      display: flex;
      justify-content: space-between;
      align-items: center;
      font-size: 11px;
      color: var(--text-muted);
    }

    .badge {
      padding: 3px 7px;
      border-radius: 999px;
      background: rgba(255, 255, 255, 0.85);
      border: 1px solid rgba(148, 163, 184, 0.7);
      text-transform: uppercase;
      letter-spacing: 0.14em;
      font-size: 10px;
    }

    /* BOTTOM BAR */

    .bottom-bar {
      margin-top: 6px;
      padding: 10px 15px;
      border-radius: var(--radius-xl);
      background: rgba(255, 255, 255, 0.3);
      border: 1px solid rgba(255, 255, 255, 0.7);
      backdrop-filter: blur(18px);
      display: flex;
      justify-content: space-between;
      align-items: center;
      box-shadow: 0 10px 26px rgba(148, 163, 184, 0.5);
    }

    .bottom-buttons {
      display: flex;
      gap: 8px;
    }

    .bottom-info {
      font-size: 11px;
      color: var(--text-muted);
    }

    /* ADMIN REQUESTS */

    .admin-panel {
      margin-top: 10px;
      border-radius: 18px;
      padding: 10px 12px;
      background: rgba(255, 255, 255, 0.84);
      border: 1px dashed rgba(148, 163, 184, 0.8);
      font-size: 12px;
    }

    .admin-panel-title {
      font-size: 11px;
      text-transform: uppercase;
      letter-spacing: 0.16em;
      color: var(--text-muted);
      margin-bottom: 6px;
    }

    .admin-request-list {
      max-height: 90px;
      overflow-y: auto;
      margin-top: 6px;
    }

    .admin-request-item {
      padding: 3px 0;
      border-bottom: 1px dashed rgba(209, 213, 219, 0.9);
      font-size: 11px;
      display: flex;
      justify-content: space-between;
      gap: 6px;
    }

    .admin-request-item span {
      white-space: nowrap;
      overflow: hidden;
      text-overflow: ellipsis;
    }

    .admin-user-create {
      display: flex;
      gap: 6px;
      margin-top: 6px;
      flex-wrap: wrap;
    }

    .admin-user-input {
      flex: 1 1 140px;
    }

    .token-output {
      margin-top: 6px;
      font-size: 11px;
      color: var(--accent-strong);
    }

    /* RESPONSIVE */

    @media (max-width: 960px) {
      .app.visible {
        grid-template-columns: 1fr;
      }

      .sidebar {
        order: 2;
      }

      .main-panel {
        order: 1;
      }
    }

    @media (max-width: 720px) {
      .app {
        padding: 12px;
      }

      .sidebar {
        padding: 12px 10px;
      }

      .bottom-bar {
        flex-direction: column;
        align-items: flex-start;
        gap: 6px;
      }
    }
  </style>
</head>
<body>

  <!-- AUTH OVERLAY -->
  <div class="auth-overlay" id="authOverlay">
    <div class="auth-card">
      <div class="auth-header">
        <div>
          <div class="auth-title">Вход в панель</div>
          <div class="auth-subtitle">Доступ только через администратора</div>
        </div>
        <div class="badge">PRIVATE</div>
      </div>

      <div class="auth-tabs">
        <button class="auth-tab active" data-tab="login">Вход</button>
        <button class="auth-tab" data-tab="register">Заявка</button>
      </div>

      <!-- LOGIN FORM -->
      <form id="loginForm" class="auth-form active">
        <div class="field">
          <div class="field-label">Роль</div>
          <select class="field-select" id="loginRole">
            <option value="user">Пользователь</option>
            <option value="admin">Администратор</option>
          </select>
        </div>

        <div class="field">
          <div class="field-label">Имя пользователя</div>
          <input type="text" class="field-input" id="loginUsername" placeholder="ник / логин" autocomplete="off" />
        </div>

        <div class="field">
          <div class="field-label">Пароль / доступ</div>
          <input type="password" class="field-input" id="loginPassword" placeholder="введите пароль" />
        </div>

        <button type="submit" class="auth-button">Войти</button>
        <div class="auth-note">
          • Администратор входит с фиксированным паролем <b>qwerty1234</b>.<br />
          • Пользователи получают личный пароль-доступ у администратора.
        </div>
        <div class="auth-alert" id="loginError"></div>
      </form>

      <!-- REGISTER FORM -->
      <form id="registerForm" class="auth-form">
        <div class="field">
          <div class="field-label">Ник / имя</div>
          <input type="text" class="field-input" id="regName" placeholder="как к тебе обращаться" />
        </div>
        <div class="field">
          <div class="field-label">Комментарий</div>
          <textarea class="field-textarea" id="regComment" placeholder="например: хочу доступ к панели для работы"></textarea>
        </div>
        <button type="submit" class="auth-button">Отправить заявку</button>
        <div class="auth-note">
          Заявка сохраняется в памяти браузера и показывается в админ-панели.
          В боевом режиме здесь обычно отправляется письмо / заявка на сервер.
        </div>
        <div class="auth-alert" id="registerInfo"></div>
      </form>
    </div>
  </div>

  <!-- MAIN APP -->
  <div class="app" id="app">
    <!-- SIDEBAR -->
    <aside class="sidebar">
      <div class="sidebar-header">
        <div class="sidebar-title">Категории</div>
        <div class="sidebar-tag">Шаблоны</div>
      </div>
      <div class="category-list" id="categoryList">
        <!-- категории рендерятся JS -->
      </div>
    </aside>

    <!-- MAIN PANEL -->
    <main class="main-panel">
      <div class="top-bar">
        <div class="page-title">Новые</div>
        <div class="user-chip" id="userChip">
          <div class="user-dot"></div>
          <span id="userChipText">Режим: гость</span>
        </div>
      </div>

      <section class="card">
        <header class="card-header">
          <div class="card-title-group">
            <div class="card-title" id="cardCategoryTitle">РАССЫЛКИ</div>
            <div class="card-subtitle" id="cardTemplateSubtitle">Выберите или создайте заготовку.</div>
          </div>
          <div class="template-controls">
            <select class="field-select template-select" id="templateSelect"></select>
            <button class="btn" id="btnNewTemplate">+ Новая</button>
            <button class="btn danger" id="btnDeleteTemplate">🗑 Удалить</button>
          </div>
        </header>

        <div class="card-body">
          <input
            type="text"
            id="templateTitleInput"
            class="template-title-input"
            placeholder="Название заготовки"
          />
          <textarea
            id="templateContentInput"
            class="template-textarea"
            placeholder="Текст заготовки..."
          ></textarea>
        </div>

        <footer class="card-footer">
          <div>
            <span class="badge" id="modeBadge">Режим: просмотр</span>
          </div>
          <div style="display:flex;gap:6px;">
            <button class="btn primary" id="btnSaveTemplate">💾 Сохранить</button>
          </div>
        </footer>
      </section>

      <!-- ADMIN SECTION -->
      <section class="admin-panel" id="adminPanel" style="display:none;">
        <div class="admin-panel-title">Админ-панель доступа</div>
        <div class="admin-user-create">
          <input
            type="text"
            id="newUserNameInput"
            class="field-input admin-user-input"
            placeholder="ник пользователя для выдачи доступа"
          />
          <button class="btn primary" id="btnGenerateAccess">Выдать доступ</button>
        </div>
        <div class="token-output" id="tokenOutput"></div>

        <div style="margin-top:8px;font-size:11px;color:var(--text-muted);">
          История заявок:
        </div>
        <div class="admin-request-list" id="requestList"></div>
      </section>

      <!-- BOTTOM BAR -->
      <div class="bottom-bar">
        <div class="bottom-buttons">
          <button class="btn" id="btnExport">Экспорт</button>
          <button class="btn" id="btnImport">Импорт</button>
          <button class="btn" id="btnRefresh">Обновить</button>
        </div>
        <div class="bottom-info">
          Данные хранятся в localStorage браузера. Для реальной работы нужен сервер / база данных.
        </div>
      </div>
    </main>
  </div>

  <script>
    // -----------------------
    // INITIAL DATA
    // -----------------------
    const DEFAULT_CATEGORIES = [
      "РАССЫЛКИ",
      "ВЧ",
      "КАСТОМ",
      "ПЛАТКИ",
      "ОФФЕРЫ",
      "СЕКСИНГ",
      "РАБЫ",
      "ПРОБЛЕМЫ",
      "ФАКЛИСТ",
      "БАНДЛЫ",
      "ВОПРОСЫ",
      "ДИКРЕЙТ",
    ];

    const ADMIN_PASSWORD = "qwerty1234"; // как просили

    const STORAGE_KEYS = {
      TEMPLATES: "panel_templates_v1",
      USERS: "panel_users_v1",
      REQUESTS: "panel_requests_v1",
    };

    let templates = loadTemplates();
    let users = loadUsers();
    let requests = loadRequests();

    let currentCategory = DEFAULT_CATEGORIES[0];
    let currentTemplateId = null;
    let currentUser = null; // {name, role}

    // -----------------------
    // UTILITIES
    // -----------------------
    function uid() {
      return "id_" + Math.random().toString(36).slice(2) + Date.now().toString(36);
    }

    function loadTemplates() {
      try {
        const raw = localStorage.getItem(STORAGE_KEYS.TEMPLATES);
        if (raw) return JSON.parse(raw);
      } catch (e) {}
      // default skeleton with empty templates
      const data = {};
      DEFAULT_CATEGORIES.forEach((cat) => {
        data[cat] = [
          {
            id: uid(),
            title: "Пример — " + cat,
            content:
              "Здесь может быть текст заготовки для категории «" +
              cat +
              "».\n\nФорматируй текст как удобно: абзацы, подпункты, эмодзи и т.д.",
          },
        ];
      });
      localStorage.setItem(STORAGE_KEYS.TEMPLATES, JSON.stringify(data));
      return data;
    }

    function saveTemplates() {
      localStorage.setItem(STORAGE_KEYS.TEMPLATES, JSON.stringify(templates));
    }

    function loadUsers() {
      try {
        const raw = localStorage.getItem(STORAGE_KEYS.USERS);
        if (raw) return JSON.parse(raw);
      } catch (e) {}
      const data = {
        // пример пользователя
        demo: {
          name: "demo",
          token: "demo123",
        },
      };
      localStorage.setItem(STORAGE_KEYS.USERS, JSON.stringify(data));
      return data;
    }

    function saveUsers() {
      localStorage.setItem(STORAGE_KEYS.USERS, JSON.stringify(users));
    }

    function loadRequests() {
      try {
        const raw = localStorage.getItem(STORAGE_KEYS.REQUESTS);
        if (raw) return JSON.parse(raw);
      } catch (e) {}
      const data = [];
      localStorage.setItem(STORAGE_KEYS.REQUESTS, JSON.stringify(data));
      return data;
    }

    function saveRequests() {
      localStorage.setItem(STORAGE_KEYS.REQUESTS, JSON.stringify(requests));
    }

    function formatDateTime(ts) {
      const d = new Date(ts);
      const pad = (n) => String(n).padStart(2, "0");
      return (
        pad(d.getDate()) +
        "." +
        pad(d.getMonth() + 1) +
        " " +
        pad(d.getHours()) +
        ":" +
        pad(d.getMinutes())
      );
    }

    // -----------------------
    // AUTH UI
    // -----------------------
    const authOverlay = document.getElementById("authOverlay");
    const appRoot = document.getElementById("app");
    const loginForm = document.getElementById("loginForm");
    const registerForm = document.getElementById("registerForm");
    const loginError = document.getElementById("loginError");
    const registerInfo = document.getElementById("registerInfo");
    const loginRole = document.getElementById("loginRole");
    const loginUsername = document.getElementById("loginUsername");
    const loginPassword = document.getElementById("loginPassword");
    const regName = document.getElementById("regName");
    const regComment = document.getElementById("regComment");
    const modeBadge = document.getElementById("modeBadge");
    const userChipText = document.getElementById("userChipText");
    const adminPanel = document.getElementById("adminPanel");

    // tab switching
    document.querySelectorAll(".auth-tab").forEach((btn) => {
      btn.addEventListener("click", () => {
        document
          .querySelectorAll(".auth-tab")
          .forEach((el) => el.classList.remove("active"));
        btn.classList.add("active");

        const tab = btn.dataset.tab;
        if (tab === "login") {
          loginForm.classList.add("active");
          registerForm.classList.remove("active");
        } else {
          loginForm.classList.remove("active");
          registerForm.classList.add("active");
        }
      });
    });

    // login logic
    loginForm.addEventListener("submit", (e) => {
      e.preventDefault();
      loginError.textContent = "";

      const role = loginRole.value;
      const name = loginUsername.value.trim() || (role === "admin" ? "admin" : "");
      const pass = loginPassword.value;

      if (!pass) {
        loginError.textContent = "Введите пароль.";
        return;
      }

      if (role === "admin") {
        if (pass !== ADMIN_PASSWORD) {
          loginError.textContent = "Неверный админ-пароль.";
          return;
        }
        currentUser = { name: name || "admin", role: "admin" };
      } else {
        if (!name) {
          loginError.textContent = "Введите логин.";
          return;
        }
        const user = users[name];
        if (!user || user.token !== pass) {
          loginError.textContent = "Неверный логин или пароль-доступ.";
          return;
        }
        currentUser = { name, role: "user" };
      }

      enterApp();
    });

    function enterApp() {
      authOverlay.style.display = "none";
      appRoot.classList.add("visible");
      updateUserModeUI();
      renderCategories();
      selectCategory(currentCategory);
      renderRequests();
    }

    function updateUserModeUI() {
      if (!currentUser) return;
      userChipText.textContent =
        (currentUser.role === "admin" ? "Админ" : "Пользователь") +
        ": " +
        currentUser.name;
      modeBadge.textContent =
        "Режим: " + (currentUser.role === "admin" ? "редактирование" : "просмотр");
      const isAdmin = currentUser.role === "admin";

      adminPanel.style.display = isAdmin ? "block" : "none";

      // toggle editing
      document.getElementById("templateTitleInput").disabled = !isAdmin;
      document.getElementById("templateContentInput").disabled = !isAdmin;
      document.getElementById("btnNewTemplate").disabled = !isAdmin;
      document.getElementById("btnDeleteTemplate").disabled = !isAdmin;
      document.getElementById("btnSaveTemplate").disabled = !isAdmin;
    }

    // registration logic
    registerForm.addEventListener("submit", (e) => {
      e.preventDefault();
      registerInfo.textContent = "";
      const name = regName.value.trim();
      const comment = regComment.value.trim();
      if (!name) {
        registerInfo.textContent = "Укажи хоть какой-то ник.";
        return;
      }
      const entry = {
        id: uid(),
        name,
        comment,
        ts: Date.now(),
      };
      requests.unshift(entry);
      saveRequests();
      renderRequests();
      regName.value = "";
      regComment.value = "";
      registerInfo.style.color = "#16a34a";
      registerInfo.textContent = "Заявка сохранена. Админ увидит её в панели.";
      setTimeout(() => {
        registerInfo.textContent = "";
      }, 4000);
    });

    // -----------------------
    // CATEGORY / TEMPLATE UI
    // -----------------------
    const categoryListEl = document.getElementById("categoryList");
    const templateSelectEl = document.getElementById("templateSelect");
    const templateTitleInput = document.getElementById("templateTitleInput");
    const templateContentInput = document.getElementById("templateContentInput");
    const cardCategoryTitle = document.getElementById("cardCategoryTitle");
    const cardTemplateSubtitle = document.getElementById("cardTemplateSubtitle");

    function renderCategories() {
      categoryListEl.innerHTML = "";
      DEFAULT_CATEGORIES.forEach((cat) => {
        const item = document.createElement("div");
        item.className = "category-item";
        if (cat === currentCategory) item.classList.add("active");

        const label = document.createElement("div");
        label.className = "category-label";
        label.textContent = cat;

        const actions = document.createElement("div");
        actions.className = "category-actions";

        const btnAdd = document.createElement("button");
        btnAdd.className = "icon-btn";
        btnAdd.textContent = "+";
        btnAdd.title = "Новая заготовка в этой категории";
        btnAdd.addEventListener("click", (e) => {
          e.stopPropagation();
          if (!currentUser || currentUser.role !== "admin") return;
          selectCategory(cat);
          createNewTemplate(true);
        });

        const btnEdit = document.createElement("button");
        btnEdit.className = "icon-btn";
        btnEdit.textContent = "✎";
        btnEdit.title = "Переименовать категорию (только визуально)";
        btnEdit.addEventListener("click", (e) => {
          e.stopPropagation();
          if (!currentUser || currentUser.role !== "admin") return;
          const newName = prompt("Новое название категории:", cat);
          if (newName && newName.trim() && !templates[newName]) {
            templates[newName] = templates[cat];
            delete templates[cat];
            const idx = DEFAULT_CATEGORIES.indexOf(cat);
            if (idx >= 0) DEFAULT_CATEGORIES[idx] = newName;
            currentCategory = newName;
            saveTemplates();
            renderCategories();
            selectCategory(currentCategory);
          }
        });

        const btnDelete = document.createElement("button");
        btnDelete.className = "icon-btn danger";
        btnDelete.textContent = "🗑";
        btnDelete.title = "Очистить заготовки категории";
        btnDelete.addEventListener("click", (e) => {
          e.stopPropagation();
          if (!currentUser || currentUser.role !== "admin") return;
          if (
            confirm(
              "Очистить все заготовки категории «" + cat + "»? Категория останется пустой."
            )
          ) {
            templates[cat] = [];
            saveTemplates();
            if (cat === currentCategory) selectCategory(cat);
          }
        });

        actions.appendChild(btnAdd);
        actions.appendChild(btnEdit);
        actions.appendChild(btnDelete);

        item.appendChild(label);
        item.appendChild(actions);

        item.addEventListener("click", () => {
          selectCategory(cat);
        });

        categoryListEl.appendChild(item);
      });
    }

    function selectCategory(cat) {
      currentCategory = cat;
      cardCategoryTitle.textContent = cat;
      document
        .querySelectorAll(".category-item")
        .forEach((el) => el.classList.remove("active"));
      const items = Array.from(document.querySelectorAll(".category-item"));
      const match = items.find(
        (el) => el.querySelector(".category-label").textContent === cat
      );
      if (match) match.classList.add("active");

      renderTemplateOptions();
      const list = templates[cat] || [];
      if (list.length) {
        selectTemplate(list[0].id);
      } else {
        currentTemplateId = null;
        templateTitleInput.value = "";
        templateContentInput.value = "";
        cardTemplateSubtitle.textContent = "Пока нет заготовок. Создайте первую.";
      }
    }

    function renderTemplateOptions() {
      const list = templates[currentCategory] || [];
      templateSelectEl.innerHTML = "";
      list.forEach((tpl) => {
        const opt = document.createElement("option");
        opt.value = tpl.id;
        opt.textContent = tpl.title || "Без названия";
        templateSelectEl.appendChild(opt);
      });
      templateSelectEl.addEventListener("change", () => {
        selectTemplate(templateSelectEl.value);
      });
    }

    function selectTemplate(id) {
      const list = templates[currentCategory] || [];
      const tpl = list.find((t) => t.id === id);
      if (!tpl) return;
      currentTemplateId = id;
      templateSelectEl.value = id;
      templateTitleInput.value = tpl.title;
      templateContentInput.value = tpl.content;
      cardTemplateSubtitle.textContent = "Редактирование выбранной заготовки.";
    }

    function createNewTemplate(selectAfter = true) {
      if (!templates[currentCategory]) templates[currentCategory] = [];
      const newTpl = {
        id: uid(),
        title: "Новая заготовка",
        content: "",
      };
      templates[currentCategory].unshift(newTpl);
      saveTemplates();
      renderTemplateOptions();
      if (selectAfter) selectTemplate(newTpl.id);
    }

    // buttons
    document.getElementById("btnNewTemplate").addEventListener("click", () => {
      if (!currentUser || currentUser.role !== "admin") return;
      createNewTemplate(true);
    });

    document.getElementById("btnDeleteTemplate").addEventListener("click", () => {
      if (!currentUser || currentUser.role !== "admin") return;
      if (!currentTemplateId) return;
      const list = templates[currentCategory] || [];
      const tpl = list.find((t) => t.id === currentTemplateId);
      if (
        !confirm(
          "Удалить заготовку «" +
            (tpl ? tpl.title : "без названия") +
            "» из категории «" +
            currentCategory +
            "»?"
        )
      )
        return;
      templates[currentCategory] = list.filter((t) => t.id !== currentTemplateId);
      saveTemplates();
      renderTemplateOptions();
      const newList = templates[currentCategory];
      if (newList.length) {
        selectTemplate(newList[0].id);
      } else {
        currentTemplateId = null;
        templateTitleInput.value = "";
        templateContentInput.value = "";
        cardTemplateSubtitle.textContent = "Пока нет заготовок. Создайте новую.";
      }
    });

    document.getElementById("btnSaveTemplate").addEventListener("click", () => {
      if (!currentUser || currentUser.role !== "admin") return;
      if (!currentTemplateId) {
        createNewTemplate(false);
        currentTemplateId =
          templates[currentCategory][templates[currentCategory].length - 1].id;
      }
      const list = templates[currentCategory] || [];
      const idx = list.findIndex((t) => t.id === currentTemplateId);
      if (idx === -1) return;
      list[idx].title = templateTitleInput.value.trim() || "Без названия";
      list[idx].content = templateContentInput.value;
      saveTemplates();
      renderTemplateOptions();
      templateSelectEl.value = currentTemplateId;
      cardTemplateSubtitle.textContent = "Изменения сохранены.";
      setTimeout(() => {
        if (cardTemplateSubtitle.textContent === "Изменения сохранены.") {
          cardTemplateSubtitle.textContent = "Редактирование выбранной заготовки.";
        }
      }, 1600);
    });

    // -----------------------
    // ADMIN PANEL: REQUESTS & USERS
    // -----------------------
    const requestListEl = document.getElementById("requestList");
    const newUserNameInput = document.getElementById("newUserNameInput");
    const tokenOutput = document.getElementById("tokenOutput");

    function renderRequests() {
      requestListEl.innerHTML = "";
      if (!requests.length) {
        requestListEl.textContent = "Заявок пока нет.";
        return;
      }
      requests.forEach((r) => {
        const row = document.createElement("div");
        row.className = "admin-request-item";
        const left = document.createElement("span");
        left.textContent = r.name;
        const right = document.createElement("span");
        right.textContent = formatDateTime(r.ts);
        row.appendChild(left);
        row.appendChild(right);
        requestListEl.appendChild(row);
      });
    }

    document
      .getElementById("btnGenerateAccess")
      .addEventListener("click", () => {
        if (!currentUser || currentUser.role !== "admin") return;
        const name = newUserNameInput.value.trim();
        if (!name) {
          tokenOutput.style.color = "#b91c1c";
          tokenOutput.textContent = "Укажи ник пользователя.";
          return;
        }
        // simple random token
        const token =
          Math.random().toString(36).slice(2, 6) +
          Math.random().toString(36).slice(2, 6);
        users[name] = { name, token };
        saveUsers();
        tokenOutput.style.color = "#4c1d95";
        tokenOutput.innerHTML =
          "Пользователь <b>" +
          name +
          "</b> создан. Пароль-доступ: <b>" +
          token +
          "</b>";
        newUserNameInput.value = "";
      });

    // -----------------------
    // BOTTOM BAR ACTIONS
    // -----------------------
    document.getElementById("btnExport").addEventListener("click", () => {
      const payload = {
        templates,
        users,
        requests,
      };
      const blob = new Blob([JSON.stringify(payload, null, 2)], {
        type: "application/json",
      });
      const url = URL.createObjectURL(blob);
      const a = document.createElement("a");
      a.href = url;
      a.download = "panel_export.json";
      a.click();
      URL.revokeObjectURL(url);
    });

    document.getElementById("btnImport").addEventListener("click", () => {
      const input = document.createElement("input");
      input.type = "file";
      input.accept = "application/json";
      input.addEventListener("change", (e) => {
        const file = e.target.files[0];
        if (!file) return;
        const reader = new FileReader();
        reader.onload = () => {
          try {
            const data = JSON.parse(reader.result);
            if (data.templates) {
              templates = data.templates;
              saveTemplates();
            }
            if (data.users) {
              users = data.users;
              saveUsers();
            }
            if (data.requests) {
              requests = data.requests;
              saveRequests();
            }
            renderCategories();
            selectCategory(currentCategory);
            renderRequests();
            alert("Импорт завершён.");
          } catch (err) {
            alert("Ошибка импорта: " + err.message);
          }
        };
        reader.readAsText(file);
      });
      input.click();
    });

    document.getElementById("btnRefresh").addEventListener("click", () => {
      location.reload();
    });
  </script>
</body>
</html>
