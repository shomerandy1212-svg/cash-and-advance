<!DOCTYPE html>
<html lang="ja">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>現金・立替記録ツール</title>
  <style>
    :root {
      --primary: #2563eb;
      --primary-hover: #1d4ed8;
      --advance: #0d9488;
      --advance-hover: #0f766e;
      --bg: #f8fafc;
      --card: #ffffff;
      --text: #1e293b;
      --text-muted: #64748b;
      --border: #e2e8f0;
      --danger: #ef4444;
      --danger-hover: #dc2626;
      --radius: 8px;
    }

    * {
      box-sizing: border-box;
      margin: 0;
      padding: 0;
    }

    body {
      font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, "Helvetica Neue", Arial, "Hiragino Kaku Gothic ProN", "Hiragino Sans", Meiryo, sans-serif;
      background-color: var(--bg);
      color: var(--text);
      line-height: 1.5;
      padding: 16px;
    }

    body.mode-advances {
      --primary: var(--advance);
      --primary-hover: var(--advance-hover);
    }

    .container {
      max-width: 960px;
      margin: 0 auto;
    }

    header {
      display: flex;
      justify-content: space-between;
      align-items: center;
      margin-bottom: 14px;
      flex-wrap: wrap;
      gap: 12px;
    }

    h1 {
      font-size: 1.35rem;
      font-weight: 700;
      display: flex;
      align-items: center;
      gap: 8px;
    }

    .sync-badge {
      font-size: 0.75rem;
      padding: 3px 8px;
      border-radius: 999px;
      background: #e0f2fe;
      color: #0369a1;
      font-weight: 600;
    }

    .sync-badge.error {
      background: #fee2e2;
      color: #b91c1c;
    }

    .sync-badge.loading {
      background: #fef3c7;
      color: #b45309;
    }

    .header-actions {
      display: flex;
      gap: 8px;
      align-items: center;
    }

    /* タブナビゲーション */
    .tabs {
      display: flex;
      gap: 6px;
      margin-bottom: 14px;
      border-bottom: 2px solid var(--border);
    }

    .tab-btn {
      padding: 10px 20px;
      background: transparent;
      color: var(--text-muted);
      border: none;
      border-bottom: 3px solid transparent;
      border-radius: 6px 6px 0 0;
      font-size: 0.98rem;
      font-weight: 700;
      margin-bottom: -2px;
      cursor: pointer;
      transition: all 0.15s;
    }

    .tab-btn:hover {
      color: var(--text);
      background: rgba(226, 232, 240, 0.45);
    }

    .tab-btn.active {
      color: var(--primary);
      border-bottom-color: var(--primary);
      background: #fff;
    }

    .card {
      background: var(--card);
      border-radius: var(--radius);
      box-shadow: 0 1px 3px rgba(0, 0, 0, 0.08);
      border: 1px solid var(--border);
      padding: 16px;
      margin-bottom: 16px;
    }

    /* 1行入力フォーム */
    .entry-form {
      display: grid;
      grid-template-columns: 145px 1fr 125px 130px auto;
      gap: 8px;
      align-items: center;
    }

    @media (max-width: 768px) {
      .entry-form {
        grid-template-columns: 1fr 1fr;
      }
      .entry-form .col-desc {
        grid-column: 1 / -1;
      }
      .entry-form .col-btn {
        grid-column: 1 / -1;
      }
    }

    input, select {
      width: 100%;
      padding: 9px 10px;
      border: 1px solid var(--border);
      border-radius: 6px;
      font-size: 0.95rem;
      color: var(--text);
      background-color: #fff;
      transition: border-color 0.15s;
    }

    input:focus, select:focus {
      outline: none;
      border-color: var(--primary);
      box-shadow: 0 0 0 2px rgba(37, 99, 235, 0.15);
    }

    input[type="number"] {
      text-align: right;
    }

    button {
      cursor: pointer;
      border: none;
      border-radius: 6px;
      font-size: 0.9rem;
      font-weight: 600;
      padding: 9px 14px;
      transition: background-color 0.15s, opacity 0.15s;
      display: inline-flex;
      align-items: center;
      justify-content: center;
      gap: 6px;
      white-space: nowrap;
    }

    button:disabled {
      opacity: 0.55;
      cursor: not-allowed;
    }

    .btn-primary {
      background-color: var(--primary);
      color: #fff;
    }

    .btn-primary:hover:not(:disabled) {
      background-color: var(--primary-hover);
    }

    .btn-outline {
      background-color: #fff;
      color: var(--text);
      border: 1px solid var(--border);
    }

    .btn-outline:hover:not(:disabled) {
      background-color: #f1f5f9;
    }

    .btn-icon {
      padding: 6px 8px;
      background: transparent;
      color: var(--text-muted);
    }

    .btn-icon:hover {
      background: #f1f5f9;
      color: var(--text);
    }

    .btn-icon.delete:hover {
      background: #fee2e2;
      color: var(--danger);
    }

    /* ツールバー・集計バー */
    .toolbar {
      display: flex;
      justify-content: space-between;
      align-items: center;
      flex-wrap: wrap;
      gap: 12px;
      margin-bottom: 12px;
    }

    .filter-group {
      display: flex;
      align-items: center;
      gap: 8px;
    }

    .filter-group select {
      width: auto;
      min-width: 140px;
      font-weight: 600;
    }

    .summary {
      font-size: 0.95rem;
      color: var(--text-muted);
      display: flex;
      align-items: baseline;
      gap: 12px;
    }

    .summary strong {
      font-size: 1.25rem;
      color: var(--text);
      font-variant-numeric: tabular-nums;
    }

    /* テーブル */
    .table-wrapper {
      overflow-x: auto;
    }

    table {
      width: 100%;
      border-collapse: collapse;
      font-size: 0.92rem;
    }

    th, td {
      padding: 10px 12px;
      text-align: left;
      border-bottom: 1px solid var(--border);
    }

    th {
      background-color: #f8fafc;
      color: var(--text-muted);
      font-weight: 600;
      font-size: 0.82rem;
      white-space: nowrap;
    }

    td.num, th.num {
      text-align: right;
      font-variant-numeric: tabular-nums;
    }

    td.actions, th.actions {
      text-align: right;
      width: 90px;
      white-space: nowrap;
    }

    tbody tr:hover {
      background-color: #f8fafc;
    }

    .badge {
      display: inline-block;
      padding: 2px 8px;
      border-radius: 999px;
      font-size: 0.78rem;
      font-weight: 600;
      background-color: #e2e8f0;
      color: #334155;
    }

    .badge[data-cat="外食"] { background: #ffedd5; color: #c2410c; }
    .badge[data-cat="食費"] { background: #dcfce7; color: #15803d; }
    .badge[data-cat="娯楽"] { background: #f3e8ff; color: #7e22ce; }
    .badge[data-cat="経費"] { background: #dbeafe; color: #1d4ed8; }
    .badge[data-cat="雑貨"] { background: #fef3c7; color: #b45309; }
    .badge[data-cat="税金"] { background: #fee2e2; color: #b91c1c; }
    .badge[data-cat="医療"] { background: #ccfbf1; color: #0f766e; }

    .empty-state {
      text-align: center;
      padding: 36px 16px;
      color: var(--text-muted);
    }

    /* モーダル */
    .modal-backdrop {
      position: fixed;
      inset: 0;
      background: rgba(15, 23, 42, 0.45);
      display: none;
      align-items: center;
      justify-content: center;
      padding: 16px;
      z-index: 100;
    }

    .modal-backdrop.open {
      display: flex;
    }

    .modal {
      background: #fff;
      border-radius: var(--radius);
      max-width: 440px;
      width: 100%;
      padding: 20px;
      box-shadow: 0 10px 25px rgba(0, 0, 0, 0.15);
    }

    .modal h2 {
      font-size: 1.1rem;
      margin-bottom: 14px;
    }

    .form-group {
      margin-bottom: 12px;
    }

    .form-group label {
      display: block;
      font-size: 0.85rem;
      font-weight: 600;
      margin-bottom: 4px;
      color: var(--text-muted);
    }

    .modal-actions {
      display: flex;
      justify-content: flex-end;
      gap: 8px;
      margin-top: 16px;
    }

    .help-text {
      font-size: 0.8rem;
      color: var(--text-muted);
      margin-top: 4px;
    }
  </style>
</head>
<body>

<div class="container">
  <header>
    <h1>
      現金・立替記録ツール
      <span id="syncStatus" class="sync-badge">未接続</span>
    </h1>
    <div class="header-actions">
      <button type="button" class="btn-outline" id="btnRefresh" title="スプレッドシートから最新データを取得">
        ↻ 再読込
      </button>
      <button type="button" class="btn-outline" id="btnSettings" title="GAS API URL設定">
        ⚙ 接続設定
      </button>
    </div>
  </header>

  <!-- タブ切り替え -->
  <nav class="tabs" role="tablist">
    <button type="button" class="tab-btn active" data-sheet="records" role="tab" aria-selected="true">現金記録</button>
    <button type="button" class="tab-btn" data-sheet="advances" role="tab" aria-selected="false">立替</button>
  </nav>

  <!-- 1行入力フォーム -->
  <div class="card">
    <form id="entryForm" class="entry-form">
      <div>
        <input type="date" id="inputDate" required aria-label="日付">
      </div>
      <div class="col-desc">
        <input type="text" id="inputDesc" placeholder="内容（例：ランチ、文房具）" required aria-label="内容">
      </div>
      <div>
        <select id="inputCat" aria-label="カテゴリー">
          <option value="外食">外食</option>
          <option value="食費">食費</option>
          <option value="娯楽">娯楽</option>
          <option value="経費">経費</option>
          <option value="雑貨">雑貨</option>
          <option value="税金">税金</option>
          <option value="医療">医療</option>
          <option value="その他">その他</option>
        </select>
      </div>
      <div>
        <input type="number" id="inputAmount" placeholder="金額" min="1" step="1" required aria-label="金額">
      </div>
      <div class="col-btn">
        <button type="submit" class="btn-primary" id="btnSubmit">＋ 追加</button>
      </div>
    </form>
  </div>

  <!-- 一覧・集計・CSV出力 -->
  <div class="card">
    <div class="toolbar">
      <div class="filter-group">
        <select id="monthFilter" aria-label="表示月の選択"></select>
        <button type="button" class="btn-outline" id="btnCsv">⬇ CSV出力</button>
      </div>
      <div class="summary">
        <span id="summaryLabel">現金合計:</span>
        <span id="recordCount">0件</span>
        <strong id="totalAmount">¥0</strong>
      </div>
    </div>

    <div class="table-wrapper">
      <table>
        <thead>
          <tr>
            <th style="width: 115px;">日付</th>
            <th>内容</th>
            <th style="width: 95px;">カテゴリー</th>
            <th class="num" style="width: 120px;">金額</th>
            <th class="actions">操作</th>
          </tr>
        </thead>
        <tbody id="recordTableBody">
          <tr>
            <td colspan="5" class="empty-state">データを読み込んでいます...</td>
          </tr>
        </tbody>
      </table>
    </div>
  </div>
</div>

<!-- 編集モーダル -->
<div class="modal-backdrop" id="editModal">
  <div class="modal">
    <h2>記録の編集</h2>
    <form id="editForm">
      <input type="hidden" id="editId">
      <div class="form-group">
        <label for="editDate">日付</label>
        <input type="date" id="editDate" required>
      </div>
      <div class="form-group">
        <label for="editDesc">内容</label>
        <input type="text" id="editDesc" required>
      </div>
      <div class="form-group">
        <label for="editCat">カテゴリー</label>
        <select id="editCat">
          <option value="外食">外食</option>
          <option value="食費">食費</option>
          <option value="娯楽">娯楽</option>
          <option value="経費">経費</option>
          <option value="雑貨">雑貨</option>
          <option value="税金">税金</option>
          <option value="医療">医療</option>
          <option value="その他">その他</option>
        </select>
      </div>
      <div class="form-group">
        <label for="editAmount">金額（円）</label>
        <input type="number" id="editAmount" min="1" step="1" required>
      </div>
      <div class="modal-actions">
        <button type="button" class="btn-outline" id="btnCancelEdit">キャンセル</button>
        <button type="submit" class="btn-primary" id="btnSaveEdit">保存する</button>
      </div>
    </form>
  </div>
</div>

<!-- GAS接続設定モーダル -->
<div class="modal-backdrop" id="settingsModal">
  <div class="modal">
    <h2>Googleスプレッドシート接続設定</h2>
    <form id="settingsForm">
      <div class="form-group">
        <label for="apiUrlInput">GAS ウェブアプリ URL</label>
        <input type="url" id="apiUrlInput" placeholder="https://script.google.com/macros/s/..." required>
        <p class="help-text">Apps Scriptでデプロイした「/exec」で終わるURLを入力してください。このブラウザに記憶されます。</p>
      </div>
      <div class="modal-actions">
        <button type="button" class="btn-outline" id="btnCancelSettings">閉じる</button>
        <button type="submit" class="btn-primary">保存して接続</button>
      </div>
    </form>
  </div>
</div>

<script>
  // ▼ ここにGASのウェブアプリURLを貼り付けておくと、どの端末でも自動接続されます
  const GAS_API_URL = 'https://script.google.com/macros/s/AKfycbyUf0WxwMDRlkt8gFe6GOlDWxVuMrqoZyL2EdKZ3DesEtSfew8vAeLFqIL1i3S0NswUIg/exec';

  const STORAGE_KEY_URL = 'cash_tracker_gas_url';
  let currentSheet = 'records'; // 'records' (現金記録) | 'advances' (立替)
  let dataStore = {
    records: [],
    advances: []
  };

  // DOM要素
  const syncStatusEl = document.getElementById('syncStatus');
  const tabButtons = document.querySelectorAll('.tab-btn');
  const entryForm = document.getElementById('entryForm');
  const inputDate = document.getElementById('inputDate');
  const inputDesc = document.getElementById('inputDesc');
  const inputCat = document.getElementById('inputCat');
  const inputAmount = document.getElementById('inputAmount');
  const btnSubmit = document.getElementById('btnSubmit');

  const monthFilter = document.getElementById('monthFilter');
  const recordTableBody = document.getElementById('recordTableBody');
  const summaryLabelEl = document.getElementById('summaryLabel');
  const recordCountEl = document.getElementById('recordCount');
  const totalAmountEl = document.getElementById('totalAmount');

  function getTodayString() {
    const now = new Date();
    const y = now.getFullYear();
    const m = String(now.getMonth() + 1).padStart(2, '0');
    const d = String(now.getDate()).padStart(2, '0');
    return `${y}-${m}-${d}`;
  }

  function getApiUrl() {
    return GAS_API_URL.trim() || localStorage.getItem(STORAGE_KEY_URL) || '';
  }

  function setStatus(text, type = 'normal') {
    syncStatusEl.textContent = text;
    syncStatusEl.className = 'sync-badge';
    if (type === 'error') syncStatusEl.classList.add('error');
    if (type === 'loading') syncStatusEl.classList.add('loading');
  }

  // タブ切り替え処理
  function switchTab(sheetName) {
    currentSheet = sheetName;

    tabButtons.forEach(btn => {
      const isActive = btn.dataset.sheet === sheetName;
      btn.classList.toggle('active', isActive);
      btn.setAttribute('aria-selected', isActive);
    });

    if (sheetName === 'advances') {
      document.body.classList.add('mode-advances');
      summaryLabelEl.textContent = '立替合計:';
      inputDesc.placeholder = '立替内容（例：〇〇さん分ランチ、備品立替）';
    } else {
      document.body.classList.remove('mode-advances');
      summaryLabelEl.textContent = '現金合計:';
      inputDesc.placeholder = '内容（例：ランチ、文房具）';
    }

    updateMonthOptions();
    renderTable();
    fetchRecords(sheetName);
  }

  tabButtons.forEach(btn => {
    btn.addEventListener('click', () => {
      if (btn.dataset.sheet !== currentSheet) {
        switchTab(btn.dataset.sheet);
      }
    });
  });

  // 初期化
  function init() {
    inputDate.value = getTodayString();
    updateMonthOptions();

    const url = getApiUrl();
    if (!url) {
      setStatus('URL未設定', 'error');
      recordTableBody.innerHTML = '<tr><td colspan="5" class="empty-state">右上の「⚙ 接続設定」からGASのURLを設定してください。</td></tr>';
      openSettingsModal();
    } else {
      fetchRecords(currentSheet);
    }
  }

  // スプレッドシートからデータ取得 (GET)
  async function fetchRecords(targetSheet = currentSheet) {
    const url = getApiUrl();
    if (!url) return;

    setStatus('同期中...', 'loading');
    try {
      const separator = url.includes('?') ? '&' : '?';
      const res = await fetch(`${url}${separator}sheet=${encodeURIComponent(targetSheet)}`);
      if (!res.ok) throw new Error(`HTTP ${res.status}`);
      const json = await res.json();

      if (json.status === 'success') {
        dataStore[targetSheet] = Array.isArray(json.data) ? json.data : [];
        if (targetSheet === currentSheet) {
          updateMonthOptions();
          renderTable();
        }
        setStatus('同期済み');
      } else {
        throw new Error(json.message || 'データ取得エラー');
      }
    } catch (err) {
      console.error(err);
      setStatus('通信エラー', 'error');
      if (targetSheet === currentSheet) {
        recordTableBody.innerHTML = `<tr><td colspan="5" class="empty-state">データの読み込みに失敗しました。「${targetSheet}」シートの存在とGASの公開設定を確認してください。</td></tr>`;
      }
    }
  }

  // GASへデータ送信 (POST)
  async function postToGas(payload) {
    const url = getApiUrl();
    if (!url) {
      alert('先にGASのURLを設定してください。');
      return false;
    }

    setStatus('保存中...', 'loading');
    try {
      const res = await fetch(url, {
        method: 'POST',
        headers: { 'Content-Type': 'text/plain;charset=utf-8' },
        body: JSON.stringify({ ...payload, sheet: currentSheet })
      });
      if (!res.ok) throw new Error(`HTTP ${res.status}`);
      const json = await res.json();
      if (json.status !== 'success') {
        throw new Error(json.message || '保存エラー');
      }
      setStatus('同期済み');
      return true;
    } catch (err) {
      console.error(err);
      setStatus('保存失敗', 'error');
      alert('スプレッドシートへの保存に失敗しました。ネットワークまたはGASの設定を確認してください。');
      return false;
    }
  }

  // 月フィルター選択肢の更新
  function updateMonthOptions() {
    const list = dataStore[currentSheet] || [];
    const currentSelected = monthFilter.value;
    const currentMonth = getTodayString().slice(0, 7);
    const months = new Set([currentMonth]);

    list.forEach(r => {
      if (r.date && r.date.length >= 7) {
        months.add(r.date.slice(0, 7));
      }
    });

    const sortedMonths = Array.from(months).sort().reverse();
    monthFilter.innerHTML = '';

    sortedMonths.forEach(m => {
      const opt = document.createElement('option');
      opt.value = m;
      const [y, mo] = m.split('-');
      opt.textContent = `${y}年${Number(mo)}月`;
      monthFilter.appendChild(opt);
    });

    const allOpt = document.createElement('option');
    allOpt.value = 'ALL';
    allOpt.textContent = 'すべての期間';
    monthFilter.appendChild(allOpt);

    if (currentSelected && Array.from(monthFilter.options).some(o => o.value === currentSelected)) {
      monthFilter.value = currentSelected;
    } else {
      monthFilter.value = currentMonth;
    }
  }

  // 現在のフィルター条件に合致するレコードを取得
  function getFilteredRecords() {
    const list = dataStore[currentSheet] || [];
    const target = monthFilter.value;
    return list
      .filter(r => target === 'ALL' || (r.date && r.date.startsWith(target)))
      .sort((a, b) => (b.date || '').localeCompare(a.date || ''));
  }

  // テーブル描画
  function renderTable() {
    const filtered = getFilteredRecords();
    const total = filtered.reduce((sum, r) => sum + (Number(r.amount) || 0), 0);

    recordCountEl.textContent = `${filtered.length}件`;
    totalAmountEl.textContent = `¥${total.toLocaleString()}`;

    if (filtered.length === 0) {
      recordTableBody.innerHTML = '<tr><td colspan="5" class="empty-state">該当する記録がありません</td></tr>';
      return;
    }

    recordTableBody.innerHTML = filtered.map(r => `
      <tr>
        <td>${escapeHtml(r.date)}</td>
        <td>${escapeHtml(r.description)}</td>
        <td><span class="badge" data-cat="${escapeHtml(r.category)}">${escapeHtml(r.category)}</span></td>
        <td class="num">¥${Number(r.amount).toLocaleString()}</td>
        <td class="actions">
          <button type="button" class="btn-icon" onclick="openEditModal('${escapeHtml(r.id)}')" title="編集">✏️</button>
          <button type="button" class="btn-icon delete" onclick="deleteRecord('${escapeHtml(r.id)}')" title="削除">🗑️</button>
        </td>
      </tr>
    `).join('');
  }

  function escapeHtml(str) {
    return String(str ?? '')
      .replace(/&/g, '&amp;')
      .replace(/</g, '&lt;')
      .replace(/>/g, '&gt;')
      .replace(/"/g, '&quot;')
      .replace(/'/g, '&#39;');
  }

  // 新規追加処理
  entryForm.addEventListener('submit', async (e) => {
    e.preventDefault();
    const newRecord = {
      id: Date.now().toString(36) + Math.random().toString(36).slice(2, 6),
      date: inputDate.value,
      description: inputDesc.value.trim(),
      category: inputCat.value,
      amount: Number(inputAmount.value)
    };

    if (!newRecord.date || !newRecord.description || newRecord.amount <= 0) return;

    btnSubmit.disabled = true;
    const ok = await postToGas({ action: 'add', record: newRecord });
    btnSubmit.disabled = false;

    if (ok) {
      dataStore[currentSheet].push(newRecord);
      updateMonthOptions();
      const addedMonth = newRecord.date.slice(0, 7);
      if (monthFilter.value !== 'ALL' && monthFilter.value !== addedMonth) {
        monthFilter.value = addedMonth;
      }
      renderTable();

      inputDesc.value = '';
      inputAmount.value = '';
      inputDesc.focus();
    }
  });

  // 削除処理
  window.deleteRecord = async function(id) {
    const list = dataStore[currentSheet] || [];
    const target = list.find(r => r.id === id);
    if (!target) return;
    if (!confirm(`「${target.date} ${target.description}（¥${Number(target.amount).toLocaleString()}）」を削除しますか？`)) {
      return;
    }

    const ok = await postToGas({ action: 'delete', id: id });
    if (ok) {
      dataStore[currentSheet] = list.filter(r => r.id !== id);
      updateMonthOptions();
      renderTable();
    }
  };

  // 編集モーダル操作
  const editModal = document.getElementById('editModal');
  const editForm = document.getElementById('editForm');

  window.openEditModal = function(id) {
    const list = dataStore[currentSheet] || [];
    const target = list.find(r => r.id === id);
    if (!target) return;

    document.getElementById('editId').value = target.id;
    document.getElementById('editDate').value = target.date;
    document.getElementById('editDesc').value = target.description;
    document.getElementById('editCat').value = target.category;
    document.getElementById('editAmount').value = target.amount;
    editModal.classList.add('open');
  };

  document.getElementById('btnCancelEdit').addEventListener('click', () => {
    editModal.classList.remove('open');
  });

  editForm.addEventListener('submit', async (e) => {
    e.preventDefault();
    const updated = {
      id: document.getElementById('editId').value,
      date: document.getElementById('editDate').value,
      description: document.getElementById('editDesc').value.trim(),
      category: document.getElementById('editCat').value,
      amount: Number(document.getElementById('editAmount').value)
    };

    const btnSave = document.getElementById('btnSaveEdit');
    btnSave.disabled = true;
    const ok = await postToGas({ action: 'update', record: updated });
    btnSave.disabled = false;

    if (ok) {
      const list = dataStore[currentSheet];
      const idx = list.findIndex(r => r.id === updated.id);
      if (idx !== -1) list[idx] = updated;
      editModal.classList.remove('open');
      updateMonthOptions();
      renderTable();
    }
  });

  // 接続設定モーダル操作
  const settingsModal = document.getElementById('settingsModal');
  const settingsForm = document.getElementById('settingsForm');
  const apiUrlInput = document.getElementById('apiUrlInput');

  function openSettingsModal() {
    apiUrlInput.value = getApiUrl();
    settingsModal.classList.add('open');
  }

  document.getElementById('btnSettings').addEventListener('click', openSettingsModal);
  document.getElementById('btnCancelSettings').addEventListener('click', () => {
    settingsModal.classList.remove('open');
  });

  settingsForm.addEventListener('submit', (e) => {
    e.preventDefault();
    const val = apiUrlInput.value.trim();
    if (val) {
      localStorage.setItem(STORAGE_KEY_URL, val);
      settingsModal.classList.remove('open');
      fetchRecords(currentSheet);
    }
  });

  // フィルター変更・再読込
  monthFilter.addEventListener('change', renderTable);
  document.getElementById('btnRefresh').addEventListener('click', () => fetchRecords(currentSheet));

  // 月別CSV出力（タブに応じてファイル名も自動切り替え）
  document.getElementById('btnCsv').addEventListener('click', () => {
    const filtered = getFilteredRecords();
    if (filtered.length === 0) {
      alert('出力するデータがありません。');
      return;
    }

    const header = ['日付', '内容', 'カテゴリー', '金額'];
    const rows = filtered
      .slice()
      .sort((a, b) => (a.date || '').localeCompare(b.date || ''))
      .map(r => [
        r.date,
        `"${String(r.description).replace(/"/g, '""')}"`,
        r.category,
        r.amount
      ].join(','));

    const csvContent = '\uFEFF' + [header.join(','), ...rows].join('\r\n');
    const blob = new Blob([csvContent], { type: 'text/csv;charset=utf-8;' });
    const url = URL.createObjectURL(blob);

    const a = document.createElement('a');
    const prefix = currentSheet === 'advances' ? 'advance_log' : 'cash_log';
    const label = monthFilter.value === 'ALL' ? 'all' : monthFilter.value;
    a.href = url;
    a.download = `${prefix}_${label}.csv`;
    document.body.appendChild(a);
    a.click();
    document.body.removeChild(a);
    URL.revokeObjectURL(url);
  });

  init();
</script>
</body>
</html>
