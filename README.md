<!DOCTYPE html>
<html lang="zh-HK">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no">
<title>港超聯主帥模擬器 v1.0</title>
<style>
  :root {
    --bg:#07111a;
    --bg-grad:radial-gradient(circle at 50% -10%, #0f2e47 0%, #07131e 55%, #03080d 100%);
    --card:rgba(13, 28, 42, 0.93);
    --card-border:rgba(56, 189, 248, 0.25);
    --accent:#38bdf8;
    --accent-bright:#7dd3fc;
    --green:#10b981;
    --gold:#f59e0b;
    --danger:#ef4444;
    --text:#f8fafc;
    --muted:#94a3b8;
  }
  * {
    box-sizing:border-box;
    font-family:-apple-system,BlinkMacSystemFont,"PingFang HK","Microsoft JhengHei",sans-serif;
    -webkit-tap-highlight-color:transparent;
  }
  body {
    margin:0;
    background:var(--bg);
    background-image:var(--bg-grad);
    min-height:100vh;
    color:var(--text);
    padding-bottom:84px;
  }
  header {
    background:linear-gradient(180deg, rgba(6,18,29,0.98) 0%, rgba(4,12,20,0.95) 100%);
    padding:10px 14px;
    border-bottom:1px solid rgba(56, 189, 248, 0.26);
    position:sticky;
    top:0;
    z-index:10;
    backdrop-filter:blur(8px);
  }
  .top-row {
    display:flex;
    justify-content:space-between;
    align-items:center;
    font-weight:800;
    font-size:15px;
    gap:8px;
  }
  .coach-pill { display:inline-flex; align-items:center; gap:6px; }
  .style-tag {
    background:linear-gradient(135deg, #38bdf8, #0284c7);
    color:#03111c;
    font-size:11px;
    font-weight:900;
    padding:2px 7px;
    border-radius:6px;
  }
  .hdr-actions {
    display:flex;
    gap:6px;
    margin-top:8px;
  }
  .hdr-btn {
    flex:1;
    margin:0;
    padding:6px 8px;
    font-size:11.5px;
    border-radius:9px;
    font-weight:800;
  }
  .sub-row {
    font-size:11px;
    color:var(--muted);
    margin-top:7px;
    display:flex;
    flex-wrap:wrap;
    gap:5px;
  }
  .badge {
    background:rgba(15, 23, 42, 0.82);
    padding:2px 8px;
    border-radius:999px;
    color:#e2e8f0;
    font-size:11px;
    border:1px solid rgba(148,163,184,0.22);
  }
  .badge.gold { background:rgba(245,158,11,0.16); color:#fcd34d; border-color:rgba(245,158,11,0.5); }
  .badge.green { background:rgba(16,185,129,0.18); color:#6ee7b7; border-color:rgba(16,185,129,0.5); }
  .badge.blue { background:rgba(56,189,248,0.16); color:#7dd3fc; border-color:rgba(56,189,248,0.5); }
  .badge.danger { background:rgba(239,68,68,0.22); color:#fca5a5; border-color:rgba(239,68,68,0.6); }

  .container { max-width:680px; margin:0 auto; padding:12px; }
  .card {
    background:var(--card);
    border-radius:16px;
    padding:14px;
    margin-bottom:12px;
    border:1px solid var(--card-border);
    box-shadow:0 10px 24px rgba(0,0,0,0.35);
  }
  .patch-card {
    background:linear-gradient(145deg, rgba(14, 48, 74, 0.92), rgba(9, 25, 40, 0.95));
    border-color:rgba(56, 189, 248, 0.45);
  }
  .mini-goal-bar {
    background:rgba(56, 189, 248, 0.12);
    border:1px solid rgba(56, 189, 248, 0.35);
    border-radius:12px;
    padding:9px 12px;
    margin-bottom:10px;
    font-size:12px;
    display:flex;
    justify-content:space-between;
    align-items:center;
    gap:8px;
    cursor:pointer;
  }

  .pitch-stage {
    position:relative;
    border-radius:14px;
    padding:13px;
    margin-bottom:10px;
    background:
      repeating-linear-gradient(90deg, rgba(255,255,255,0.035) 0 36px, rgba(0,0,0,0.08) 36px 72px),
      linear-gradient(180deg, rgba(16, 185, 129, 0.22) 0%, rgba(6, 42, 34, 0.84) 100%);
    border:1px solid rgba(52, 211, 153, 0.42);
    overflow:hidden;
  }
  .pitch-stage.cup-mode {
    background:
      repeating-linear-gradient(90deg, rgba(251,191,36,0.05) 0 36px, rgba(0,0,0,0.12) 36px 72px),
      linear-gradient(180deg, rgba(245, 158, 11, 0.24) 0%, rgba(45, 25, 6, 0.86) 100%);
    border:1px solid rgba(251, 191, 36, 0.58);
  }
  .pitch-stage.life-mode {
    background:
      linear-gradient(180deg, rgba(56, 189, 248, 0.18) 0%, rgba(11, 27, 43, 0.88) 100%);
    border:1px solid rgba(56, 189, 248, 0.45);
  }
  .pitch-top {
    display:flex;
    justify-content:space-between;
    align-items:center;
    font-size:12px;
    margin-bottom:8px;
    font-weight:800;
    gap:6px;
  }
  .mode-pill {
    padding:3px 9px;
    border-radius:999px;
    font-size:11px;
    font-weight:900;
    background:rgba(16, 185, 129, 0.22);
    color:#6ee7b7;
    border:1px solid rgba(52, 211, 153, 0.5);
  }
  .pitch-stage.cup-mode .mode-pill {
    background:rgba(245, 158, 11, 0.25);
    color:#fde68a;
    border:1px solid rgba(251, 191, 36, 0.65);
  }
  .pitch-stage.life-mode .mode-pill {
    background:rgba(56, 189, 248, 0.22);
    color:#bae6fd;
    border:1px solid rgba(56, 189, 248, 0.6);
  }

  .tactic-strip {
    display:grid;
    grid-template-columns:repeat(3, 1fr);
    gap:6px;
    margin-bottom:8px;
  }
  .tactic-pill {
    padding:6px 4px;
    border-radius:9px;
    font-size:11px;
    font-weight:800;
    text-align:center;
    background:rgba(2, 12, 20, 0.65);
    border:1px solid rgba(148, 163, 184, 0.26);
    color:#cbd5e1;
    cursor:pointer;
  }
  .tactic-pill.active {
    background:rgba(56, 189, 248, 0.25);
    border-color:#38bdf8;
    color:#fff;
  }

  .scoreboard {
    display:flex;
    justify-content:space-between;
    align-items:center;
    background:rgba(2, 10, 18, 0.84);
    border:1px solid rgba(255,255,255,0.12);
    border-radius:12px;
    padding:9px 12px;
    margin-bottom:8px;
  }
  .team-box { flex:1; text-align:center; font-weight:800; font-size:12.5px; }
  .team-sub { font-size:10px; color:var(--muted); font-weight:500; margin-top:2px; }
  .score-box {
    background:rgba(56, 189, 248, 0.16);
    border:1px solid rgba(56, 189, 248, 0.45);
    color:#fff;
    padding:5px 11px;
    border-radius:10px;
    font-size:15px;
    font-weight:900;
    min-width:78px;
    text-align:center;
  }
  .pitch-stage.cup-mode .score-box {
    background:rgba(245, 158, 11, 0.22);
    border-color:rgba(251, 191, 36, 0.65);
    color:#fef3c7;
  }

  .event-hero { text-align:center; padding:4px 4px 2px; }
  .hero-icon { font-size:28px; line-height:1.15; margin-bottom:3px; animation:popIn 0.24s ease; }
  .hero-line { font-size:14px; font-weight:800; color:#f8fafc; line-height:1.38; }
  .hero-sub { font-size:12px; color:#bae6fd; margin-top:3px; }
  .pitch-stage.cup-mode .hero-sub { color:#fde68a; }
  @keyframes popIn {
    0% { transform:scale(0.82); opacity:0.5; }
    100% { transform:scale(1); opacity:1; }
  }

  .trophy-anim-box {
    text-align:center;
    padding:14px 10px;
    border-radius:14px;
    background:radial-gradient(circle at 50% 25%, rgba(251,191,36,0.34), rgba(120,53,15,0.28) 70%, rgba(12,28,42,0.92));
    border:1.5px solid rgba(251,191,36,0.72);
    margin-bottom:12px;
  }
  .trophy-bounce {
    font-size:52px;
    display:inline-block;
    animation:trophyBounce 0.95s ease infinite alternate;
    filter:drop-shadow(0 0 16px rgba(251,191,36,0.85));
  }
  .confetti-row {
    font-size:18px;
    letter-spacing:6px;
    animation:confettiPulse 1.2s ease infinite alternate;
  }
  @keyframes trophyBounce {
    0% { transform:translateY(4px) scale(0.96) rotate(-4deg); }
    100% { transform:translateY(-8px) scale(1.12) rotate(4deg); }
  }
  @keyframes confettiPulse {
    0% { opacity:0.55; transform:scale(0.96); }
    100% { opacity:1; transform:scale(1.05); }
  }

  .zone-grid {
    display:grid;
    grid-template-columns:repeat(3, 1fr);
    gap:8px;
    margin-top:8px;
  }
  .zone-btn {
    margin:0;
    padding:11px 6px;
    border-radius:12px;
    font-size:12px;
    font-weight:800;
    display:flex;
    flex-direction:column;
    align-items:center;
    gap:3px;
  }
  .zone-sub { font-size:10px; font-weight:600; opacity:0.9; }

  h2,h3 { margin:0 0 8px 0; font-size:15.5px; font-weight:800; }
  label { display:block; font-size:12px; color:var(--muted); margin:8px 0 4px; }
  input,select {
    width:100%;
    padding:10px 12px;
    border-radius:10px;
    border:1px solid rgba(148,163,184,0.35);
    background:rgba(4, 13, 22, 0.88);
    color:#fff;
    font-size:14px;
  }
  button {
    width:100%;
    padding:11px 12px;
    border:none;
    border-radius:12px;
    background:linear-gradient(135deg, #38bdf8, #0284c7);
    color:#03111c;
    font-weight:800;
    font-size:13.5px;
    cursor:pointer;
    margin-top:7px;
    touch-action:manipulation;
    line-height:1.3;
    box-shadow:0 4px 12px rgba(56, 189, 248, 0.22);
    transition:transform 0.1s ease;
  }
  button:active { transform:scale(0.97); }
  button.sec {
    background:rgba(30, 41, 59, 0.92);
    color:#f1f5f9;
    border:1px solid rgba(148,163,184,0.28);
    box-shadow:none;
  }
  button.warn {
    background:linear-gradient(135deg, #f59e0b, #d97706);
    color:#140c00;
  }
  button.green-btn {
    background:linear-gradient(135deg, #10b981, #059669);
    color:#02120c;
  }
  button.danger-btn {
    background:linear-gradient(135deg, #ef4444, #b91c1c);
    color:#fff;
    box-shadow:none;
  }
  button.outline {
    background:rgba(4, 13, 22, 0.72);
    border:1px solid rgba(56, 189, 248, 0.28);
    color:#e2e8f0;
    font-size:12px;
    padding:9px 8px;
    margin-top:0;
    box-shadow:none;
  }
  .grid2 { display:grid; grid-template-columns:1fr 1fr; gap:8px; }
  .stat-row { display:flex; justify-content:space-between; font-size:13px; margin:7px 0 3px; }
  .bar { height:8px; background:rgba(2, 10, 18, 0.85); border-radius:999px; overflow:hidden; }
  .bar-fill { height:100%; background:linear-gradient(90deg, #0284c7, #38bdf8); transition:width 0.25s ease; }

  table.standings {
    width:100%;
    border-collapse:collapse;
    font-size:12px;
  }
  table.standings th, table.standings td {
    padding:6px 4px;
    text-align:center;
    border-bottom:1px solid rgba(148,163,184,0.15);
  }
  table.standings th { color:var(--muted); font-weight:700; }
  table.standings td.team-col, table.standings th.team-col { text-align:left; padding-left:6px; }
  tr.my-row { background:rgba(56, 189, 248, 0.16); font-weight:800; color:#fff; }

  .trophy-pill {
    display:inline-block;
    background:rgba(245, 158, 11, 0.15);
    border:1px solid rgba(245, 158, 11, 0.45);
    color:#fde68a;
    padding:3px 9px;
    border-radius:999px;
    font-size:11.5px;
    margin:2px 4px 2px 0;
  }
  .changelog-box {
    background:rgba(2, 10, 18, 0.65);
    border:1px solid rgba(56, 189, 248, 0.25);
    border-radius:12px;
    padding:10px 12px;
    margin-bottom:10px;
  }
  .changelog-ver {
    font-size:13px;
    font-weight:900;
    color:var(--accent-bright);
    margin-bottom:4px;
  }
  nav {
    position:fixed;
    bottom:0; left:0; right:0;
    background:rgba(3, 10, 17, 0.97);
    border-top:1px solid rgba(56, 189, 248, 0.24);
    display:flex;
    z-index:20;
  }
  nav button {
    margin:0; border-radius:0; background:transparent; color:var(--muted);
    padding:12px 4px; font-size:12px; border-top:3px solid transparent; box-shadow:none;
  }
  nav button.active {
    color:var(--accent-bright); border-top-color:var(--accent-bright);
    background:rgba(56, 189, 248, 0.08);
  }
  .modal {
    position:fixed; inset:0; background:rgba(0,0,0,0.85);
    display:flex; align-items:center; justify-content:center; padding:16px; z-index:50;
  }
  .modal-content {
    background:#0b1c2c; border:1px solid rgba(56, 189, 248, 0.45);
    border-radius:16px; padding:16px; max-width:520px; width:100%; max-height:86vh; overflow-y:auto;
  }
  .patch-list { margin:0; padding-left:16px; font-size:12.5px; color:#e0f2fe; line-height:1.58; }
  .hidden { display:none !important; }
</style>
</head>
<body>

<div id="setup-screen" class="container">
  <div class="card patch-card">
    <div style="display:flex;justify-content:space-between;align-items:center;gap:8px;margin-bottom:6px;">
      <h3 style="margin:0;">🏟️ 港超聯主帥模擬器（v1.0）</h3>
      <button type="button" class="outline" style="width:auto;padding:5px 9px;font-size:11px;" onclick="openChangelogModal()">📜 版本說明</button>
    </div>
    <ul class="patch-list">
      <li>自創主帥身份與執教風格，揀選 11 支香港超級聯賽球會之一執掌教鞭。</li>
      <li>真實 11 隊港超聯積分榜（雙循環賽制）＋高級組銀牌、足總盃、聯賽盃淘汰賽。</li>
      <li>臨場指揮換人變陣、雨戰／紅牌／補時絕殺突發事件、賽後記者會與轉會跳槽。</li>
    </ul>
  </div>

  <div class="card">
    <h2>👔 製造教練・開展港超執教生涯</h2>
    <p style="font-size:12.5px;color:var(--muted);margin:0 0 8px 0;">設定你嘅主帥背景同首間執教嘅港超聯球會</p>

    <label>主帥名稱</label>
    <input id="in-coach-name" value="偉傑／秀英" placeholder="輸入主帥名稱">

    <div class="grid2">
      <div>
        <label>起步年齡</label>
        <select id="in-coach-age">
          <option value="30">30 歲（少帥新星・適應快）</option>
          <option value="36" selected>36 歲（黃金當打・平衡型）</option>
          <option value="44">44 歲（資深教頭・聲望高）</option>
        </select>
      </div>
      <div>
        <label>執教風格</label>
        <select id="in-coach-style">
          <option value="進攻壓迫型">進攻壓迫型（入球多、搶攻加成）</option>
          <option value="穩守反擊型">穩守反擊型（對強隊抗衡力強、少失波）</option>
          <option value="青訓培養型">青訓培養型（U22 成長快、預算省）</option>
          <option value="更衣室大師">更衣室大師（士氣高、班主信任高）</option>
        </select>
      </div>
    </div>

    <label>首間執教港超聯球會（11 隊任揀）</label>
    <select id="in-club"></select>
    <div id="club-preview-box" style="margin-top:8px;padding:10px;border-radius:10px;background:rgba(2,10,18,0.65);border:1px solid rgba(56,189,248,0.22);font-size:12px;line-height:1.55;color:#cbd5e1;"></div>

    <button type="button" id="btn-start-game">✍️ 簽約上任・開記者會！</button>
    <button type="button" class="sec hidden" id="btn-continue-save">▶️ 繼續上次執教存檔</button>
  </div>
</div>

<div id="game-ui" class="hidden">
  <header>
    <div class="top-row">
      <span class="coach-pill">
        <span class="style-tag" id="hdr-style">進攻壓迫型</span>
        <span id="hdr-name">偉傑／秀英</span>
      </span>
      <span id="hdr-season" style="color:var(--accent-bright);font-size:13px;">2026/27 球季・36 歲</span>
    </div>
    <div class="sub-row">
      <span class="badge blue" id="hdr-club">傑志</span>
      <span class="badge" id="hdr-tier">爭標班霸</span>
      <span class="badge green" id="hdr-rank">第 1 名（0 分）</span>
      <span class="badge" id="hdr-ovr">戰力 78</span>
      <span class="badge" id="hdr-morale">士氣 75</span>
      <span class="badge" id="hdr-board">班主信任 70</span>
      <span class="badge gold" id="hdr-budget">預算 $120萬</span>
      <span class="badge gold" id="hdr-trophies">🏆 0 盃</span>
      <span class="badge blue" id="hdr-rep">聲望 45</span>
    </div>
    <div class="hdr-actions">
      <button type="button" class="sec hdr-btn" onclick="returnToHome()">🏠 返回主畫面</button>
      <button type="button" class="outline hdr-btn" onclick="openChangelogModal()">📜 版本說明</button>
      <button type="button" class="danger-btn hdr-btn" onclick="retireCoach()">🛑 掛帥退休</button>
    </div>
  </header>

  <div id="tab-main" class="container">
    <div class="mini-goal-bar" onclick="switchTab('table')">
      <span id="mini-goal-text">📌 班主目標載入中...</span>
      <span style="color:var(--accent-bright);font-weight:800;">積分榜 ➔</span>
    </div>

    <div class="card">
      <div class="pitch-stage" id="pitch-stage">
        <div class="pitch-top">
          <span class="mode-pill" id="mode-pill">🏟️ 港超聯賽</span>
          <span id="venue-tag">📍 旺角大球場</span>
        </div>

        <div class="tactic-strip" id="tactic-strip">
          <div class="tactic-pill active" data-tac="attack" onclick="setTactic('attack')">🔥 主動壓迫</div>
          <div class="tactic-pill" data-tac="balanced" onclick="setTactic('balanced')">⚖️ 平衡控制</div>
          <div class="tactic-pill" data-tac="counter" onclick="setTactic('counter')">🛡️ 穩守突擊</div>
        </div>

        <div class="scoreboard">
          <div class="team-box" id="sb-home">我隊<div class="team-sub">主隊</div></div>
          <div class="score-box" id="sb-score">0 - 0</div>
          <div class="team-box" id="sb-away">對手<div class="team-sub">客隊</div></div>
        </div>

        <div class="event-hero">
          <div class="hero-icon" id="hero-icon">📋</div>
          <div class="hero-line" id="hero-line">準備開波！</div>
          <div class="hero-sub" id="hero-sub">揀定戰術同臨場指令</div>
        </div>
      </div>

      <div id="action-area"></div>
    </div>

    <div class="card">
      <div style="display:flex;justify-content:space-between;align-items:center;margin-bottom:6px;">
        <h3 style="margin:0;">📋 每季領隊指令（2 次）</h3>
        <span id="cmd-status" style="font-size:11.5px;color:var(--accent-bright);">可用 2 次（下季重置）</span>
      </div>
      <div class="grid2">
        <button type="button" class="outline" onclick="doCoachAction('tactics')">🧠 加強戰術演練（戰力+2 疲勞+）</button>
        <button type="button" class="outline" onclick="doCoachAction('u22')">🌱 提拔 U22 青年軍（潛力+ 省預算）</button>
        <button type="button" class="outline" onclick="doCoachAction('dinner')">🍲 全隊打邊爐團建（士氣+14 -$8萬）</button>
        <button type="button" class="outline" onclick="doCoachAction('sign')">✍️ 轉會窗增兵（戰力+3 -$35萬）</button>
      </div>
    </div>
  </div>

  <div id="tab-table" class="container hidden">
    <div class="card">
      <h3 id="table-title">🏆 港超聯賽積分榜</h3>
      <div style="overflow-x:auto;">
        <table class="standings" id="standings-table"></table>
      </div>
    </div>
  </div>

  <div id="tab-stats" class="container hidden">
    <div class="card patch-card">
      <h3>👔 領隊檔案與班主期望</h3>
      <div id="coach-detail-box" style="font-size:12.5px;line-height:1.65;"></div>
    </div>
    <div class="card">
      <h3>🏆 教練榮譽櫃</h3>
      <div id="trophy-cabinet" style="font-size:12.5px;">暫無獎盃</div>
    </div>
    <div class="card">
      <h3>📊 球隊狀態指標</h3>
      <div id="stats-bars"></div>
    </div>
  </div>

  <div id="tab-log" class="container hidden">
    <div class="card">
      <h3>📜 執教大事紀</h3>
      <div id="log-history" style="font-size:12.5px;line-height:1.6;color:#cbd5e1;">未有紀錄</div>
    </div>
  </div>

  <nav>
    <button type="button" id="nav-main" class="active" onclick="switchTab('main')">⚽ 督師</button>
    <button type="button" id="nav-table" onclick="switchTab('table')">📊 積分榜</button>
    <button type="button" id="nav-stats" onclick="switchTab('stats')">👔 檔案</button>
    <button type="button" id="nav-log" onclick="switchTab('log')">📜 紀錄</button>
  </nav>
</div>

<div id="modal" class="modal hidden">
  <div class="modal-content" id="modal-body"></div>
</div>

<script>
const APP_VERSION = "v1.0";
const SAVE_KEY = "HKPL_COACH_SIM_V1";

const HKPL_CLUBS_DATA = [
  { name: "傑志", tier: "爭標班霸", ovr: 80, budget: 160, venue: "旺角大球場", goalType: "top2", goalText: "聯賽前 2 名＋力爭盃賽冠軍" },
  { name: "理文", tier: "爭標班霸", ovr: 79, budget: 155, venue: "將軍澳運動場", goalType: "top2", goalText: "聯賽前 2 名＋衝擊錦標" },
  { name: "東方", tier: "前列勁旅", ovr: 76, budget: 120, venue: "旺角大球場", goalType: "top4", goalText: "聯賽前 4 名＋盃賽殺入四強" },
  { name: "大埔", tier: "前列勁旅", ovr: 76, budget: 115, venue: "大埔運動場", goalType: "top4", goalText: "聯賽前 4 名＋守住地區主場" },
  { name: "冠忠南區", tier: "中游硬骨頭", ovr: 72, budget: 95, venue: "香港仔運動場", goalType: "top6", goalText: "聯賽上半版（前 6 名）" },
  { name: "標準流浪", tier: "盃賽黑馬", ovr: 70, budget: 85, venue: "青衣運動場", goalType: "top7", goalText: "聯賽前 7 名＋培育年輕球員" },
  { name: "至尊沙田", tier: "青訓新勢力", ovr: 69, budget: 90, venue: "沙田運動場", goalType: "top7", goalText: "聯賽前 7 名＋打出青春風暴" },
  { name: "和富九龍城", tier: "地區實力派", ovr: 68, budget: 80, venue: "深水埗運動場", goalType: "top8", goalText: "聯賽前 8 名＋穩健立足" },
  { name: "高力北區", tier: "地區拚搏隊", ovr: 66, budget: 72, venue: "北區運動場", goalType: "top9", goalText: "聯賽前 9 名＋避免包尾" },
  { name: "東區", tier: "地區新軍", ovr: 65, budget: 68, venue: "小西灣運動場", goalType: "top10", goalText: "聯賽前 10 名＋逐步站穩陣腳" },
  { name: "港會", tier: "業餘特色隊", ovr: 63, budget: 60, venue: "香港足球會球場", goalType: "survive", goalText: "力拚每一場＋唔好包尾" }
];

const COACH_STYLES = {
  "進攻壓迫型": { atkBonus: 0.05, defBonus: -0.01, youthBonus: 0, moraleBonus: 0, desc: "主動壓迫搶攻成功率高，入球較多" },
  "穩守反擊型": { atkBonus: 0.00, defBonus: 0.06, youthBonus: 0, moraleBonus: 0, desc: "對強隊抗衡力高，容易守住勝果" },
  "青訓培養型": { atkBonus: 0.01, defBonus: 0.01, youthBonus: 1, moraleBonus: 2, desc: "提拔 U22 效果翻倍，節省轉會開支" },
  "更衣室大師": { atkBonus: 0.02, defBonus: 0.02, youthBonus: 0, moraleBonus: 6, desc: "球員士氣高企，班主信任度更穩" }
};

const HKPL_CUPS = ["香港高級組銀牌", "香港足總盃", "港超聯賽盃"];

let G = {};

function rand(arr) { return arr[Math.floor(Math.random() * arr.length)]; }
function getClubObj(name) { return HKPL_CLUBS_DATA.find(c => c.name === name) || HKPL_CLUBS_DATA[0]; }
function getStyleObj() { return COACH_STYLES[G.style] || COACH_STYLES["進攻壓迫型"]; }

function populateClubSelect() {
  const sel = document.getElementById("in-club");
  if (!sel) return;
  sel.innerHTML = HKPL_CLUBS_DATA.map(c =>
    `<option value="${c.name}">${c.name}（${c.tier}・戰力 ${c.ovr}・預算 $${c.budget}萬）</option>`
  ).join("");
  const updatePreview = () => {
    const c = getClubObj(sel.value);
    document.getElementById("club-preview-box").innerHTML =
      `<b>球會定位：</b>${c.tier} ｜ <b>主場：</b>${c.venue}<br>` +
      `<b>班底戰力：</b>${c.ovr} ｜ <b>轉會預算：</b>$${c.budget} 萬<br>` +
      `<b>班主期望：</b>${c.goalText}`;
  };
  sel.onchange = updatePreview;
  updatePreview();
}

function initLeagueTable() {
  return HKPL_CLUBS_DATA.map(c => ({
    name: c.name,
    ovr: c.name === G.club ? G.teamOvr : c.ovr,
    p: 0, w: 0, d: 0, l: 0, gf: 0, ga: 0, pts: 0
  }));
}

function sortTable() {
  G.table.sort((a, b) => (b.pts - a.pts) || ((b.gf - b.ga) - (a.gf - a.ga)) || (b.gf - a.gf) || (b.ovr - a.ovr));
}

function getMyRank() {
  sortTable();
  const idx = G.table.findIndex(r => r.name === G.club);
  return idx >= 0 ? idx + 1 : 6;
}

function getMyTableRow() {
  return G.table.find(r => r.name === G.club) || { pts: 0, p: 0, w: 0, d: 0, l: 0, gf: 0, ga: 0 };
}

function buildSeasonSchedule() {
  const others = HKPL_CLUBS_DATA.map(c => c.name).filter(n => n !== G.club);
  const firstHalf = others.slice().sort(() => 0.5 - Math.random());
  const secondHalf = others.slice().sort(() => 0.5 - Math.random());
  const cup1 = HKPL_CUPS[0];
  const cup2 = HKPL_CUPS[1];

  const queue = [];
  queue.push({ kind: "event", label: "季前備戰" });
  for (let i = 0; i < 4; i++) queue.push({ kind: "league", round: i + 1, label: `港超聯第 ${i + 1} 輪`, opp: firstHalf[i], isHome: i % 2 === 0 });
  queue.push({ kind: "cup_semi", cupName: cup1, label: `${cup1}・準決賽`, opp: rand(others) });
  for (let i = 4; i < 7; i++) queue.push({ kind: "league", round: i + 1, label: `港超聯第 ${i + 1} 輪`, opp: firstHalf[i], isHome: i % 2 === 0 });
  queue.push({ kind: "cup_final", cupName: cup1, label: `${cup1}・決賽`, opp: rand(["傑志", "理文", "東方", "大埔"].filter(n => n !== G.club)) });
  queue.push({ kind: "event", label: "季中轉會與更衣室" });
  for (let i = 7; i < 10; i++) queue.push({ kind: "league", round: i + 1, label: `港超聯第 ${i + 1} 輪`, opp: firstHalf[i], isHome: i % 2 === 0 });
  queue.push({ kind: "cup_semi", cupName: cup2, label: `${cup2}・準決賽`, opp: rand(others) });
  for (let i = 0; i < 5; i++) queue.push({ kind: "league", round: i + 11, label: `港超聯第 ${i + 11} 輪`, opp: secondHalf[i], isHome: i % 2 === 1 });
  queue.push({ kind: "cup_final", cupName: cup2, label: `${cup2}・決賽`, opp: rand(["傑志", "理文", "東方", "大埔"].filter(n => n !== G.club)) });
  for (let i = 5; i < 10; i++) queue.push({ kind: "league", round: i + 11, label: `港超聯第 ${i + 11} 輪`, opp: secondHalf[i], isHome: i % 2 === 1 });
  return queue;
}

function startGame() {
  const coachName = (document.getElementById("in-coach-name").value || "").trim() || "偉傑／秀英";
  const age = parseInt(document.getElementById("in-coach-age").value, 10) || 36;
  const style = document.getElementById("in-coach-style").value || "進攻壓迫型";
  const clubName = document.getElementById("in-club").value || "傑志";
  const clubObj = getClubObj(clubName);
  const stObj = COACH_STYLES[style];

  G = {
    coachName,
    age,
    seasonYear: 2026,
    style,
    club: clubObj.name,
    teamOvr: clubObj.ovr,
    budget: clubObj.budget,
    morale: Math.min(95, 72 + stObj.moraleBonus),
    boardTrust: Math.min(95, 70 + Math.round(stObj.moraleBonus / 2)),
    reputation: age >= 44 ? 58 : age >= 36 ? 46 : 36,
    tactic: "attack",
    cmdsLeft: 2,
    trophies: [],
    seasonTrophies: [],
    cup1Out: false,
    cup2Out: false,
    careerWins: 0,
    careerDraws: 0,
    careerLosses: 0,
    table: [],
    queue: [],
    stepIdx: 0,
    history: []
  };

  G.table = initLeagueTable();
  G.queue = buildSeasonSchedule();
  G.history.push(`<b>2026/27 球季（${G.age} 歲）：</b>正式上任成為港超聯「${G.club}」主帥（${G.style}），班主目標：${clubObj.goalText}。`);

  document.getElementById("setup-screen").classList.add("hidden");
  document.getElementById("game-ui").classList.remove("hidden");
  saveGame();
  renderAll();
  renderStep();
}

function saveGame() {
  try {
    if (G && G.coachName) localStorage.setItem(SAVE_KEY, JSON.stringify(G));
  } catch (e) {}
}

function loadSaveGame() {
  try {
    const raw = localStorage.getItem(SAVE_KEY);
    if (!raw) return;
    G = JSON.parse(raw);
    document.getElementById("setup-screen").classList.add("hidden");
    document.getElementById("game-ui").classList.remove("hidden");
    renderAll();
    renderStep();
  } catch (e) {
    startGame();
  }
}

function returnToHome() {
  saveGame();
  document.getElementById("game-ui").classList.add("hidden");
  document.getElementById("setup-screen").classList.remove("hidden");
  const contBtn = document.getElementById("btn-continue-save");
  if (contBtn && G && G.coachName) contBtn.classList.remove("hidden");
}

function retireCoach() {
  if (!confirm("確定要掛帥退休，結算你嘅港超聯主帥生涯？")) return;
  showCareerSummary(true);
}

function setTactic(tac) {
  G.tactic = tac;
  document.querySelectorAll(".tactic-pill").forEach(el => {
    el.classList.toggle("active", el.getAttribute("data-tac") === tac);
  });
  saveGame();
}

function switchTab(tab) {
  ["main", "table", "stats", "log"].forEach(t => {
    document.getElementById("tab-" + t).classList.add("hidden");
    document.getElementById("nav-" + t).classList.remove("active");
  });
  document.getElementById("tab-" + tab).classList.remove("hidden");
  document.getElementById("nav-" + tab).classList.add("active");
  renderAll();
}

function renderAll() {
  const clubObj = getClubObj(G.club);
  const rank = getMyRank();
  const row = getMyTableRow();

  document.getElementById("hdr-style").innerText = G.style;
  document.getElementById("hdr-name").innerText = G.coachName;
  document.getElementById("hdr-season").innerText = `${G.seasonYear}/${String(G.seasonYear + 1).slice(-2)} 球季・${G.age} 歲`;
  document.getElementById("hdr-club").innerText = G.club;
  document.getElementById("hdr-tier").innerText = clubObj.tier;
  document.getElementById("hdr-rank").innerText = `第 ${rank}/11 名（${row.pts} 分）`;
  document.getElementById("hdr-ovr").innerText = `戰力 ${G.teamOvr}`;

  const moraleEl = document.getElementById("hdr-morale");
  moraleEl.innerText = `士氣 ${G.morale}`;
  moraleEl.className = "badge " + (G.morale >= 75 ? "green" : G.morale <= 45 ? "danger" : "");

  const boardEl = document.getElementById("hdr-board");
  boardEl.innerText = `信任 ${G.boardTrust}`;
  boardEl.className = "badge " + (G.boardTrust >= 75 ? "green" : G.boardTrust <= 40 ? "danger" : "");

  document.getElementById("hdr-budget").innerText = `預算 $${G.budget}萬`;
  document.getElementById("hdr-trophies").innerText = `🏆 ${G.trophies.length} 盃`;
  document.getElementById("hdr-rep").innerText = `聲望 ${G.reputation}`;

  document.getElementById("mini-goal-text").innerHTML = `📌 <b>班主目標</b>：${clubObj.goalText}（現排第 ${rank} 名）`;
  document.getElementById("cmd-status").innerText = G.cmdsLeft > 0 ? `可用 ${G.cmdsLeft} 次（下季重置）` : "✔ 本季指令已用完";

  document.querySelectorAll(".tactic-pill").forEach(el => {
    el.classList.toggle("active", el.getAttribute("data-tac") === G.tactic);
  });

  // 積分榜
  sortTable();
  document.getElementById("table-title").innerText = `🏆 ${G.seasonYear}/${String(G.seasonYear + 1).slice(-2)} 港超聯積分榜`;
  document.getElementById("standings-table").innerHTML = `
    <thead>
      <tr>
        <th>名次</th><th class="team-col">球會</th><th>賽</th><th>勝</th><th>和</th><th>負</th><th>得失</th><th>分</th>
      </tr>
    </thead>
    <tbody>
      ${G.table.map((r, i) => `
        <tr class="${r.name === G.club ? "my-row" : ""}">
          <td>${i + 1}</td>
          <td class="team-col">${r.name}</td>
          <td>${r.p}</td>
          <td>${r.w}</td>
          <td>${r.d}</td>
          <td>${r.l}</td>
          <td>${r.gf - r.ga >= 0 ? "+" + (r.gf - r.ga) : (r.gf - r.ga)}</td>
          <td><b>${r.pts}</b></td>
        </tr>
      `).join("")}
    </tbody>
  `;

  // 領隊檔案
  const stObj = getStyleObj();
  document.getElementById("coach-detail-box").innerHTML =
    `<b>主帥：</b>${G.coachName}（${G.age} 歲・${G.style}）<br>` +
    `<b>風格特點：</b>${stObj.desc}<br>` +
    `<b>執教球會：</b>${G.club}（主場：${clubObj.venue}）<br>` +
    `<b>生涯總戰績：</b>${G.careerWins} 勝 ${G.careerDraws} 和 ${G.careerLosses} 負<br>` +
    `<b>今季班主目標：</b>${clubObj.goalText}`;

  document.getElementById("trophy-cabinet").innerHTML = G.trophies.length
    ? G.trophies.map(t => `<span class="trophy-pill">🏆 ${t}</span>`).join("")
    : "暫無獎盃，帶領港超球隊奪冠捧盃吧！";

  const bars = [
    ["球隊戰力", G.teamOvr],
    ["更衣室士氣", G.morale],
    ["班主信任度", G.boardTrust],
    ["球壇聲望", G.reputation]
  ];
  document.getElementById("stats-bars").innerHTML = bars.map(b =>
    `<div class="stat-row"><span>${b[0]}</span><b>${Math.max(0, Math.min(100, Math.round(b[1])))}</b></div>
     <div class="bar"><div class="bar-fill" style="width:${Math.max(0, Math.min(100, b[1]))}%"></div></div>`
  ).join("");

  document.getElementById("log-history").innerHTML = G.history.length
    ? G.history.slice().reverse().map(x => `<div style="padding:6px 0;border-bottom:1px solid rgba(56,189,248,0.12);">${x}</div>`).join("")
    : "未有紀錄";
}

function setBoardVisual({ mode, pillText, venue, home, away, score, icon, line, sub }) {
  const stage = document.getElementById("pitch-stage");
  stage.classList.remove("cup-mode", "life-mode");
  if (mode === "cup") stage.classList.add("cup-mode");
  if (mode === "life") stage.classList.add("life-mode");

  document.getElementById("mode-pill").innerText = pillText;
  document.getElementById("venue-tag").innerText = venue;
  document.getElementById("sb-home").innerHTML = `${home}<div class="team-sub">主隊</div>`;
  document.getElementById("sb-away").innerHTML = `${away}<div class="team-sub">客隊</div>`;
  document.getElementById("sb-score").innerText = score;

  const ic = document.getElementById("hero-icon");
  ic.innerText = icon;
  ic.style.animation = "none";
  void ic.offsetWidth;
  ic.style.animation = "popIn 0.24s ease";
  document.getElementById("hero-line").innerText = line;
  document.getElementById("hero-sub").innerText = sub;
}

function simulateOtherLeagueMatches(excludeTeams) {
  const pool = G.table.filter(r => !excludeTeams.includes(r.name)).sort(() => 0.5 - Math.random());
  for (let i = 0; i + 1 < pool.length; i += 2) {
    const a = pool[i], b = pool[i + 1];
    const diff = (a.ovr - b.ovr) * 0.025 + 0.06;
    const roll = Math.random();
    let ga = 0, gb = 0;
    if (roll < 0.44 + diff) {
      ga = 1 + Math.floor(Math.random() * 3);
      gb = Math.floor(Math.random() * ga);
      a.w++; b.l++; a.pts += 3;
    } else if (roll < 0.72 + diff * 0.3) {
      ga = gb = Math.floor(Math.random() * 3);
      a.d++; b.d++; a.pts += 1; b.pts += 1;
    } else {
      gb = 1 + Math.floor(Math.random() * 3);
      ga = Math.floor(Math.random() * gb);
      b.w++; a.l++; b.pts += 3;
    }
    a.p++; b.p++;
    a.gf += ga; a.ga += gb;
    b.gf += gb; b.ga += ga;
  }
}

function triggerTrophyModal(trophyName, prizeBudget, onDone) {
  showModal(`
    <div class="trophy-anim-box">
      <div class="confetti-row">✨🎉🏆🎉✨</div>
      <div class="trophy-bounce">🏆</div>
      <h2 style="color:#fde68a;margin:8px 0 4px 0;">港超盃賽封王・主帥捧盃！</h2>
      <div style="font-size:15px;font-weight:900;color:#fff;">${trophyName}</div>
      <div style="font-size:12.5px;color:#fcd34d;margin-top:4px;">球會獎金入帳 +$${prizeBudget}萬・班主信任大升！</div>
      <div class="confetti-row" style="margin-top:6px;">🥇👏🔥👏🥇</div>
    </div>
    <button type="button" class="warn" id="btn-trophy-next">繼續賽季 ➔</button>
  `);
  document.getElementById("btn-trophy-next").onclick = () => {
    closeModal();
    if (onDone) onDone();
  };
}

function openPressConferenceModal(outcome, opp, label, onDone) {
  showModal(`
    <h3 style="color:var(--accent-bright);">🎤 賽後記者會・本地體育記者提問</h3>
    <p style="font-size:12.5px;color:#cbd5e1;margin:0 0 8px 0;">
      啱啱對完 <b>${opp}</b>（${outcome === "w" ? "全取三分／晉級" : outcome === "d" ? "賽和收場" : "落敗"}），你喺記者會點講？
    </p>
    <button type="button" class="green-btn pc-btn" data-m="praise">👏 讚賞球員拚勁，將功勞歸於團隊（士氣 +6・聲望 +2）</button>
    <button type="button" class="warn pc-btn" data-m="fire">🔥 直言仲有改善空間，下場要踢得更狠（戰力 +1・士氣 -2）</button>
    <button type="button" class="sec pc-btn" data-m="board">🤝 感謝班主同球迷入場打氣（班主信任 +5・聲望 +2）</button>
  `);
  document.querySelectorAll(".pc-btn").forEach(btn => {
    btn.onclick = () => {
      const m = btn.getAttribute("data-m");
      if (m === "praise") {
        G.morale = Math.min(100, G.morale + 6);
        G.reputation = Math.min(100, G.reputation + 2);
      } else if (m === "fire") {
        G.teamOvr = Math.min(92, G.teamOvr + 1);
        G.morale = Math.max(20, G.morale - 2);
      } else {
        G.boardTrust = Math.min(100, G.boardTrust + 5);
        G.reputation = Math.min(100, G.reputation + 2);
      }
      closeModal();
      saveGame();
      renderAll();
      if (onDone) onDone();
    };
  });
}

function renderEventStep(step) {
  const clubObj = getClubObj(G.club);
  const events = [
    {
      icon: "🗞️",
      line: "更衣室突發・主力外援同本地小將操練時有摩擦",
      sub: "記者已經收到少少風聲，你點處理？",
      a: {
        label: "🤝 私下約兩人傾偈做和事佬",
        sub: "士氣+8 班主信任+3",
        fn: () => {
          G.morale = Math.min(100, G.morale + 8);
          G.boardTrust = Math.min(100, G.boardTrust + 3);
          return ["🤝", "成功化解更衣室矛盾，全隊重新團結！", "士氣 +8・信任 +3"];
        }
      },
      b: {
        label: "⚡ 鐵腕立規矩，邊個唔聽話就坐冷板凳",
        sub: "戰力+1 聲望+4 士氣-4",
        fn: () => {
          G.teamOvr = Math.min(92, G.teamOvr + 1);
          G.reputation = Math.min(100, G.reputation + 4);
          G.morale = Math.max(20, G.morale - 4);
          return ["⚡", "主帥威信十足，操練紀律明顯提升！", "戰力 +1・聲望 +4"];
        }
      }
    },
    {
      icon: "🌱",
      line: "青訓報告・U22 梯隊有位快馬小將狀態大勇",
      sub: "青訓教練推薦佢上一隊跟操，你決定點做？",
      a: {
        label: "⬆️ 正式提拔上一隊輪換名單",
        sub: "戰力+1 士氣+5 聲望+3",
        fn: () => {
          const bonus = G.style === "青訓培養型" ? 2 : 1;
          G.teamOvr = Math.min(92, G.teamOvr + bonus);
          G.morale = Math.min(100, G.morale + 5);
          G.reputation = Math.min(100, G.reputation + 3);
          return ["⬆️", `提拔 U22 小將上一隊！戰力 +${bonus}`, "士氣 +5・球圈讚賞"];
        }
      },
      b: {
        label: "📋 留喺 U22 繼續操熟戰術先",
        sub: "班主信任+4 預算+$10萬",
        fn: () => {
          G.boardTrust = Math.min(100, G.boardTrust + 4);
          G.budget += 10;
          return ["📋", "穩陣安排獲班主認同，撥出額外青訓津貼！", "預算 +$10萬・信任 +4"];
        }
      }
    },
    {
      icon: "🌧️",
      line: "場地與備戰・連日大雨令訓練場草地偏軟",
      sub: "大戰在即，你會調整操練定照原定計劃？",
      a: {
        label: "🧠 改喺室內做錄像分析＋死球戰術",
        sub: "戰力+1 士氣+4",
        fn: () => {
          G.teamOvr = Math.min(92, G.teamOvr + 1);
          G.morale = Math.min(100, G.morale + 4);
          return ["🧠", "死球戰術演練純熟，球員體能亦保持充沛！", "戰力 +1・士氣 +4"];
        }
      },
      b: {
        label: "🔥 照去真草練雨戰適應",
        sub: "聲望+4 戰力+1 士氣-3",
        fn: () => {
          G.teamOvr = Math.min(92, G.teamOvr + 1);
          G.reputation = Math.min(100, G.reputation + 4);
          G.morale = Math.max(20, G.morale - 3);
          return ["🔥", "全隊濕身加操，媒體大讚主帥夠拼！", "戰力 +1・聲望 +4"];
        }
      }
    }
  ];

  const ev = rand(events);
  setBoardVisual({
    mode: "life",
    pillText: `📋 球會事務・${step.label}`,
    venue: `📍 ${clubObj.venue}`,
    home: G.club,
    away: "教練室",
    score: "STAFF",
    icon: ev.icon,
    line: ev.line,
    sub: ev.sub
  });

  document.getElementById("action-area").innerHTML = `
    <div class="grid2">
      <button type="button" id="ev-a">${ev.a.label}<div class="zone-sub">${ev.a.sub}</div></button>
      <button type="button" class="sec" id="ev-b">${ev.b.label}<div class="zone-sub">${ev.b.sub}</div></button>
    </div>
  `;
  document.getElementById("ev-a").onclick = () => {
    const [ic, ln, sb] = ev.a.fn();
    finishStep(step.label, ic, ln, sb);
  };
  document.getElementById("ev-b").onclick = () => {
    const [ic, ln, sb] = ev.b.fn();
    finishStep(step.label, ic, ln, sb);
  };
}

function renderMatchStep(step) {
  const clubObj = getClubObj(G.club);
  const stObj = getStyleObj();
  const isCupSemi = step.kind === "cup_semi";
  const isCupFinal = step.kind === "cup_final";
  const isCup = isCupSemi || isCupFinal;

  if ((isCupSemi && step.cupName === HKPL_CUPS[0] && G.cup1Out) ||
      (isCupFinal && step.cupName === HKPL_CUPS[0] && G.cup1Out) ||
      (isCupSemi && step.cupName === HKPL_CUPS[1] && G.cup2Out) ||
      (isCupFinal && step.cupName === HKPL_CUPS[1] && G.cup2Out)) {
    G.stepIdx += 1;
    renderStep();
    return;
  }

  const opp = step.opp;
  const oppObj = getClubObj(opp);
  const venue = step.isHome || isCup ? (isCupFinal ? "📍 香港大球場（決賽）" : `📍 ${clubObj.venue}`) : `📍 ${oppObj.venue}（作客）`;

  const situation = rand([
    { code: "normal", text: "70 分鐘膠著・對方體能開始下降", choices: [
      { label: "⚡ 換入快馬翼鋒強攻", sub: "搶攻搏絕殺", mod: 0.06 },
      { label: "🧠 換入中場控制節奏", sub: "穩中求勝", mod: 0.03 },
      { label: "🛡️ 派防中加強攔截", sub: "先保不失", mod: 0.01 }
    ]},
    { code: "behind", text: "下半場落後一球・需要主帥果斷變陣！", choices: [
      { label: "🔥 改踢 3-4-3 全軍壓上", sub: "高風險高回報", mod: 0.07 },
      { label: "🎯 改打兩翼傳中轟炸", sub: "針對高空球", mod: 0.04 },
      { label: "⚖️ 保持陣型耐心滲透", sub: "避免再失反擊", mod: 0.01 }
    ]},
    { code: "rain", text: "🌧️ 場地濕滑雨戰・短傳容易被截！", choices: [
      { label: "🚀 改踢長傳衝吊＋逼搶二點", sub: "最啱雨戰爛地", mod: 0.07 },
      { label: "🛡️ 收縮防線打反擊", sub: "減少後場失誤", mod: 0.04 },
      { label: "⚽ 堅持地面組織", sub: "考驗球員基本功", mod: -0.02 }
    ]},
    { code: "red", text: "🟥 對方球員領紅被逐・我隊多打一人！", choices: [
      { label: "🔥 立即換前鋒圍攻禁區", sub: "乘勝追擊", mod: 0.09 },
      { label: "🔄 拉開兩邊大範圍轉移", sub: "消耗對手體能", mod: 0.06 },
      { label: "🧘 穩控皮球唔急進", sub: "防止對方偷雞", mod: 0.03 }
    ]}
  ]);

  setBoardVisual({
    mode: isCup ? "cup" : "league",
    pillText: isCup ? `🏆 ${step.label}` : `🏟️ ${step.label}`,
    venue,
    home: step.isHome !== false ? G.club : opp,
    away: step.isHome !== false ? opp : G.club,
    score: situation.code === "behind" ? "0 - 1" : "1 - 1",
    icon: isCupFinal ? "🏆" : "📋",
    line: `${step.label} vs ${opp}（戰力 ${oppObj.ovr}）`,
    sub: situation.text
  });

  const playMatch = (choiceMod, choiceLabel) => {
    const tacMod = G.tactic === "attack" ? (0.03 + stObj.atkBonus)
                 : G.tactic === "counter" ? (0.02 + stObj.defBonus)
                 : 0.02;
    const ovrDiff = (G.teamOvr - oppObj.ovr) * 0.024;
    const moraleMod = (G.morale - 65) * 0.003;
    const homeMod = step.isHome !== false ? 0.03 : -0.02;
    const cupMod = isCupFinal ? -0.04 : 0;

    const winProb = Math.max(0.16, Math.min(0.86, 0.44 + ovrDiff + tacMod + moraleMod + homeMod + choiceMod + cupMod));
    const drawProb = isCup ? 0 : 0.24;
    const roll = Math.random();

    let outcome = "l";
    let myGoals = 0, oppGoals = 0;

    if (roll < winProb) {
      outcome = "w";
      myGoals = 1 + Math.floor(Math.random() * 3);
      oppGoals = Math.floor(Math.random() * myGoals);
    } else if (!isCup && roll < winProb + drawProb) {
      outcome = "d";
      myGoals = oppGoals = Math.floor(Math.random() * 3);
    } else {
      outcome = "l";
      oppGoals = 1 + Math.floor(Math.random() * 3);
      myGoals = Math.floor(Math.random() * oppGoals);
    }

    const scoreStr = step.isHome !== false ? `${myGoals} - ${oppGoals}` : `${oppGoals} - ${myGoals}`;
    let lineText = "", subText = "", icon = "⚽";
    let wonTrophy = "";
    let prize = 0;

    if (!isCup) {
      const myRow = getMyTableRow();
      const oppRow = G.table.find(r => r.name === opp);
      myRow.p++; oppRow.p++;
      myRow.gf += myGoals; myRow.ga += oppGoals;
      oppRow.gf += oppGoals; oppRow.ga += myGoals;

      if (outcome === "w") {
        myRow.w++; oppRow.l++; myRow.pts += 3;
        G.careerWins++;
        G.morale = Math.min(100, G.morale + 4);
        G.boardTrust = Math.min(100, G.boardTrust + 3);
        G.reputation = Math.min(100, G.reputation + 2);
        icon = "🔥";
        lineText = `【賽果：${G.club} ${myGoals}-${oppGoals} 勝 ${opp}】臨場「${choiceLabel}」見效，全取三分！`;
        subText = `聯賽升至第 ${getMyRank()} 名（${myRow.pts} 分）`;
      } else if (outcome === "d") {
        myRow.d++; oppRow.d++; myRow.pts += 1; oppRow.pts += 1;
        G.careerDraws++;
        icon = "🤝";
        lineText = `【賽果：${G.club} ${myGoals}-${oppGoals} 和 ${opp}】雙方各取一分。`;
        subText = `現排第 ${getMyRank()} 名（${myRow.pts} 分）`;
      } else {
        myRow.l++; oppRow.w++; oppRow.pts += 3;
        G.careerLosses++;
        G.morale = Math.max(20, G.morale - 5);
        G.boardTrust = Math.max(15, G.boardTrust - 4);
        icon = "💢";
        lineText = `【賽果：${G.club} ${myGoals}-${oppGoals} 負 ${opp}】未能扭轉局勢，全失三分。`;
        subText = `現排第 ${getMyRank()} 名（${myRow.pts} 分）`;
      }
      simulateOtherLeagueMatches([G.club, opp]);
    } else if (isCupSemi) {
      if (outcome === "w") {
        G.careerWins++;
        G.morale = Math.min(100, G.morale + 6);
        G.reputation = Math.min(100, G.reputation + 3);
        icon = "🎟️";
        lineText = `【準決賽賽果：${G.club} ${myGoals}-${oppGoals} 勝 ${opp}】殺入「${step.cupName}」決賽！`;
        subText = "距離捧盃仲差最後一場！";
      } else {
        G.careerLosses++;
        if (step.cupName === HKPL_CUPS[0]) G.cup1Out = true;
        if (step.cupName === HKPL_CUPS[1]) G.cup2Out = true;
        G.morale = Math.max(20, G.morale - 4);
        icon = "❌";
        lineText = `【準決賽賽果：${G.club} ${myGoals}-${oppGoals} 負 ${opp}】四強止步出局。`;
        subText = "專心應付餘下港超賽事";
      }
    } else if (isCupFinal) {
      if (outcome === "w") {
        G.careerWins++;
        wonTrophy = `${G.seasonYear}/${String(G.seasonYear + 1).slice(-2)} ${step.cupName}（${G.club}）`;
        prize = 25;
        G.trophies.push(wonTrophy);
        G.seasonTrophies.push(wonTrophy);
        G.budget += prize;
        G.morale = Math.min(100, G.morale + 10);
        G.boardTrust = Math.min(100, G.boardTrust + 12);
        G.reputation = Math.min(100, G.reputation + 7);
        icon = "🏆";
        lineText = `【決賽賽果：${G.club} ${myGoals}-${oppGoals} 勝 ${opp}】香港大球場封王捧盃！`;
        subText = `奪得「${step.cupName}」・獎金 +$${prize}萬`;
      } else {
        G.careerLosses++;
        G.morale = Math.max(20, G.morale - 5);
        icon = "🥈";
        lineText = `【決賽賽果：${G.club} ${myGoals}-${oppGoals} 負 ${opp}】決賽飲恨奪亞。`;
        subText = "未能捧盃，重整旗鼓";
      }
    }

    setBoardVisual({
      mode: isCup ? "cup" : "league",
      pillText: isCup ? `🏆 ${step.label}` : `🏟️ ${step.label}`,
      venue,
      home: step.isHome !== false ? G.club : opp,
      away: step.isHome !== false ? opp : G.club,
      score: scoreStr,
      icon,
      line: lineText,
      sub: subText
    });

    const afterMatch = () => {
      if (Math.random() < 0.35) {
        openPressConferenceModal(outcome, opp, step.label, () => finishStep(step.label, icon, lineText, subText));
      } else {
        finishStep(step.label, icon, lineText, subText);
      }
    };

    if (wonTrophy) {
      triggerTrophyModal(wonTrophy, prize, afterMatch);
    } else {
      afterMatch();
    }
  };

  document.getElementById("action-area").innerHTML = `
    <div class="zone-grid">
      ${situation.choices.map((ch, idx) => `
        <button type="button" class="${idx === 0 ? "warn" : idx === 1 ? "" : "green-btn"} zone-btn" id="mc-${idx}">
          ${ch.label}
          <div class="zone-sub">${ch.sub}</div>
        </button>
      `).join("")}
    </div>
  `;
  situation.choices.forEach((ch, idx) => {
    document.getElementById(`mc-${idx}`).onclick = () => playMatch(ch.mod, ch.label);
  });
}

function finishStep(label, icon, line, sub) {
  G.history.push(`<b>${G.seasonYear}/${String(G.seasonYear + 1).slice(-2)}（${label}）：</b>${line}（${sub}）`);
  G.stepIdx += 1;
  saveGame();
  renderAll();

  if (G.stepIdx >= G.queue.length) {
    document.getElementById("action-area").innerHTML = `<button type="button" class="warn" onclick="openSeasonSummaryModal()">📋 查看球季總結 ➔</button>`;
  } else {
    document.getElementById("action-area").innerHTML = `<button type="button" onclick="renderStep()">下一輪賽程（${G.stepIdx + 1}/${G.queue.length}）➔</button>`;
  }
}

function renderStep() {
  if (!G.queue || !G.queue.length) G.queue = buildSeasonSchedule();
  const step = G.queue[G.stepIdx];
  if (!step) return openSeasonSummaryModal();
  if (step.kind === "event") renderEventStep(step);
  else renderMatchStep(step);
  saveGame();
}

function doCoachAction(type) {
  if (G.cmdsLeft <= 0) return alert("今季 2 次領隊指令已用完，下季會重置！");
  if (type === "tactics") {
    G.teamOvr = Math.min(92, G.teamOvr + 2);
    G.morale = Math.max(20, G.morale - 4);
  } else if (type === "u22") {
    const gain = G.style === "青訓培養型" ? 2 : 1;
    G.teamOvr = Math.min(92, G.teamOvr + gain);
    G.reputation = Math.min(100, G.reputation + 3);
    G.boardTrust = Math.min(100, G.boardTrust + 3);
  } else if (type === "dinner") {
    if (G.budget < 8) return alert("球會預算唔夠 $8 萬！");
    G.budget -= 8;
    G.morale = Math.min(100, G.morale + 14);
  } else if (type === "sign") {
    if (G.budget < 35) return alert("球會預算唔夠 $35 萬！");
    G.budget -= 35;
    G.teamOvr = Math.min(92, G.teamOvr + 3);
    G.morale = Math.min(100, G.morale + 4);
  }
  G.cmdsLeft -= 1;
  saveGame();
  renderAll();
}

function checkGoalAchieved(clubObj, rank) {
  const gt = clubObj.goalType;
  if (gt === "top2") return rank <= 2;
  if (gt === "top4") return rank <= 4;
  if (gt === "top6") return rank <= 6;
  if (gt === "top7") return rank <= 7;
  if (gt === "top8") return rank <= 8;
  if (gt === "top9") return rank <= 9;
  if (gt === "top10") return rank <= 10;
  return rank <= 10;
}

function openSeasonSummaryModal() {
  sortTable();
  const rank = getMyRank();
  const row = getMyTableRow();
  const clubObj = getClubObj(G.club);
  const seasonLabel = `${G.seasonYear}/${String(G.seasonYear + 1).slice(-2)}`;

  if (rank === 1) {
    const leagueCup = `${seasonLabel} 港超聯賽冠軍（${G.club}）`;
    G.trophies.push(leagueCup);
    G.seasonTrophies.push(leagueCup);
    G.reputation = Math.min(100, G.reputation + 10);
    G.boardTrust = Math.min(100, G.boardTrust + 15);
  }

  const goalMet = checkGoalAchieved(clubObj, rank);
  if (goalMet) {
    G.boardTrust = Math.min(100, G.boardTrust + 10);
    G.budget += 45;
  } else {
    G.boardTrust = Math.max(10, G.boardTrust - 18);
    G.budget += 25;
  }

  const cupsWonText = G.seasonTrophies.length ? G.seasonTrophies.join("、") : "今季未有錦標";
  G.history.push(`<b>📋 ${seasonLabel} 球季總結：</b>帶領「${G.club}」奪港超第 <b>${rank}</b> 名（${row.pts} 分）｜${cupsWonText}`);
  saveGame();

  showModal(`
    <h2 style="color:var(--accent-bright);">📋 ${seasonLabel} 港超聯球季總結</h2>
    <div style="font-size:13px;line-height:1.72;background:rgba(2,10,18,0.68);padding:12px;border-radius:12px;border:1px solid rgba(56,189,248,0.28);">
      <b>執教球會：</b>${G.club}（${clubObj.tier}）<br>
      <b>最終排名：</b>第 <b>${rank}</b> / 11 名（${row.w}勝 ${row.d}和 ${row.l}負・${row.pts} 分）<br>
      <b>班主目標：</b>${clubObj.goalText} ➔ <b>${goalMet ? "✔ 順利達標！" : "✘ 未能達標"}</b><br>
      <b>今季錦標：</b>${cupsWonText}<br>
      <b>新季撥款：</b>+${goalMet ? "$45萬" : "$25萬"} ｜ <b>班主信任：</b>${G.boardTrust}
    </div>
    <button type="button" id="btn-next-season">進入新球季・決定教鞭去向 ➔</button>
  `);

  document.getElementById("btn-next-season").onclick = () => {
    closeModal();
    advanceToNextSeason();
  };
}

function advanceToNextSeason() {
  G.age += 1;
  G.seasonYear += 1;
  G.cmdsLeft = 2;
  G.seasonTrophies = [];
  G.cup1Out = false;
  G.cup2Out = false;

  if (G.age >= 65) {
    return showCareerSummary(false);
  }

  // 如果班主信任過低，會被炒魷魚
  if (G.boardTrust <= 22) {
    const offers = HKPL_CLUBS_DATA.filter(c => c.name !== G.club && c.ovr <= 74).sort(() => 0.5 - Math.random()).slice(0, 3);
    showModal(`
      <h3 style="color:var(--danger);">💥 球會聲明・你已被「${G.club}」解僱！</h3>
      <p style="font-size:13px;line-height:1.55;">由於戰績未達班主期望，球會決定易帥。不過仍有其他港超球會向你招手：</p>
      ${offers.map((c, i) => `<button type="button" class="offer-btn" data-i="${i}">✍️ 接掌「${c.name}」（${c.tier}・戰力 ${c.ovr}）</button>`).join("")}
    `);
    document.querySelectorAll(".offer-btn").forEach(btn => {
      btn.onclick = () => {
        const picked = offers[parseInt(btn.getAttribute("data-i"), 10)];
        switchClub(picked.name);
      };
    });
    return;
  }

  // 聲望高時有其他港超勁旅挖角
  const biggerOffers = HKPL_CLUBS_DATA.filter(c => c.name !== G.club && (G.reputation >= 55 ? true : c.ovr <= 76)).sort(() => 0.5 - Math.random()).slice(0, 2);
  showModal(`
    <h3 style="color:var(--gold);">👔 ${G.seasonYear}/${String(G.seasonYear + 1).slice(-2)} 季前主帥動向</h3>
    <p style="font-size:13px;line-height:1.55;">你可以繼續留任<b>${G.club}</b>衝擊新球季，亦可以接受其他港超球會邀請轉會執教：</p>
    <button type="button" class="green-btn" id="btn-stay-club">🏠 留任「${G.club}」（戰力 ${G.teamOvr}・預算 $${G.budget}萬）</button>
    ${biggerOffers.map((c, i) => `<button type="button" class="offer-btn" data-i="${i}">✈️ 轉投「${c.name}」（${c.tier}・戰力 ${c.ovr}）</button>`).join("")}
  `);

  document.getElementById("btn-stay-club").onclick = () => {
    G.table = initLeagueTable();
    G.queue = buildSeasonSchedule();
    G.stepIdx = 0;
    closeModal();
    saveGame();
    renderAll();
    renderStep();
  };

  document.querySelectorAll(".offer-btn").forEach(btn => {
    btn.onclick = () => {
      const picked = biggerOffers[parseInt(btn.getAttribute("data-i"), 10)];
      switchClub(picked.name);
    };
  });
}

function switchClub(newClubName) {
  const cObj = getClubObj(newClubName);
  G.club = cObj.name;
  G.teamOvr = cObj.ovr;
  G.budget = cObj.budget;
  G.morale = 75;
  G.boardTrust = 72;
  G.table = initLeagueTable();
  G.queue = buildSeasonSchedule();
  G.stepIdx = 0;
  G.history.push(`<b>👔 ${G.seasonYear}/${String(G.seasonYear + 1).slice(-2)} 球季：</b>轉投執教港超聯「${G.club}」（${cObj.tier}）！`);
  closeModal();
  saveGame();
  renderAll();
  renderStep();
}

function showCareerSummary(isEarly) {
  localStorage.removeItem(SAVE_KEY);
  const trophyText = G.trophies.length ? G.trophies.join("、") : "暫無獎盃";
  const titleBadge = G.trophies.length >= 4 ? "👑 港超聯傳奇名帥"
                   : G.trophies.length >= 2 ? "🏆 冠軍級教頭"
                   : G.reputation >= 65 ? "🌟 本地人氣主帥"
                   : "📋 港超實幹派教練";

  showModal(`
    <h2 style="color:var(--gold);">${isEarly ? "🛑 掛帥退休・執教生涯總結" : "🏆 榮休・港超聯主帥生涯總結"}</h2>
    <div style="font-size:13px;line-height:1.72;background:rgba(2,10,18,0.68);padding:12px;border-radius:12px;border:1px solid rgba(245,158,11,0.38);">
      <b>教練稱號：</b><span style="color:#fde68a;font-weight:800;">${titleBadge}</span><br>
      <b>主帥檔案：</b>${G.coachName}（${G.style}・退休年齡 ${G.age} 歲）<br>
      <b>最後執教：</b>${G.club}<br>
      <b>生涯總戰績：</b>${G.careerWins} 勝 ${G.careerDraws} 和 ${G.careerLosses} 負<br>
      <b>球壇聲望：</b>${G.reputation}<br>
      <b>執教錦標（${G.trophies.length} 個）：</b>${trophyText}
    </div>
    <button type="button" class="warn" onclick="location.reload()">🔄 製造新教練・重新開檔</button>
  `);
}

function openChangelogModal() {
  showModal(`
    <h2 style="color:var(--accent-bright);">📜 港超聯主帥模擬器（${APP_VERSION}）</h2>
    <div class="changelog-box">
      <div class="changelog-ver">v1.0 首發版本</div>
      <ul class="patch-list">
        <li>製造教練系統：自訂主帥名稱、年齡與四種執教風格（進攻壓迫、穩守反擊、青訓培養、更衣室大師）。</li>
        <li>完整 11 支港超聯球會、真實雙循環積分榜、高級組銀牌與足總盃淘汰賽。</li>
        <li>賽前戰術切換、臨場變陣決策、賽後記者會、U22 提拔與季尾轉會跳槽。</li>
      </ul>
    </div>
    <button type="button" onclick="closeModal()">關閉</button>
  `);
}

function showModal(html) {
  document.getElementById("modal-body").innerHTML = html;
  document.getElementById("modal").classList.remove("hidden");
}
function closeModal() {
  document.getElementById("modal").classList.add("hidden");
}

window.addEventListener("DOMContentLoaded", () => {
  populateClubSelect();
  document.getElementById("btn-start-game").onclick = startGame;
  document.getElementById("btn-continue-save").onclick = loadSaveGame;
  try {
    if (localStorage.getItem(SAVE_KEY)) document.getElementById("btn-continue-save").classList.remove("hidden");
  } catch (e) {}
});
if (document.readyState !== "loading") {
  populateClubSelect();
  document.getElementById("btn-start-game").onclick = startGame;
  document.getElementById("btn-continue-save").onclick = loadSaveGame;
}
</script>
</body>
</html>
