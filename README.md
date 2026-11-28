# -ver.2
<!DOCTYPE html>
<html lang="ja">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>歴史総合 年表（1872〜1918）</title>
<style>
  :root {
    --bg: #f8fafc;
    --surface: #ffffff;
    --border: #cbd5e1;
    --line: #2563eb;
    --text: #0f172a;
    --muted: #475569;
    --primary: #1e3a8a;
    --primary-light: #eff6ff;
    --accent: #0284c7;
    --cause-bg: #fefce8;
    --cause-border: #fde047;
    --cause-text: #854d0e;
    --effect-bg: #f0fdf4;
    --effect-border: #86efac;
    --effect-text: #166534;
    --jp: #be123c;
    --jp-bg: #fff1f2;
    --asia: #b45309;
    --asia-bg: #fffbeb;
    --eu: #1d4ed8;
    --eu-bg: #eff6ff;
    --ww1: #4338ca;
    --ww1-bg: #eef2ff;
  }
  * { box-sizing: border-box; }
  body {
    font-family: -apple-system, BlinkMacSystemFont, "Hiragino Sans", "Hiragino Kaku Gothic ProN", "Noto Sans JP", sans-serif;
    background: var(--bg);
    color: var(--text);
    margin: 0;
    padding: 0;
    line-height: 1.55;
  }

  /* 状態管理用隠しラジオ・チェックボックス（JS無効プレビューでも100%動作） */
  .state-chk {
    position: absolute;
    opacity: 0;
    pointer-events: none;
    width: 0;
    height: 0;
  }

  .topbar {
    background: var(--primary);
    color: #fff;
    padding: 9px 12px;
    display: flex;
    align-items: center;
    justify-content: space-between;
    flex-wrap: wrap;
    gap: 8px;
    position: sticky;
    top: 0;
    z-index: 100;
    box-shadow: 0 2px 6px rgba(15, 23, 42, 0.15);
  }
  .topbar-title {
    font-size: 0.95rem;
    font-weight: 700;
  }
  .topbar-actions {
    display: flex;
    align-items: center;
    flex-wrap: wrap;
    gap: 6px;
  }
  .icon-btn {
    display: inline-block;
    border: 1px solid rgba(255,255,255,0.45);
    background: rgba(255,255,255,0.15);
    color: #fff;
    padding: 5px 9px;
    border-radius: 6px;
    font-size: 0.76rem;
    font-weight: 700;
    cursor: pointer;
    user-select: none;
  }

  /* 赤シート モード切替セグメント（OFF / 語句 / 年 / 両方） */
  .red-seg {
    display: inline-flex;
    align-items: center;
    background: rgba(15, 23, 42, 0.35);
    border: 1px solid rgba(255,255,255,0.35);
    border-radius: 7px;
    padding: 2px;
    gap: 2px;
  }
  .red-seg-title {
    font-size: 0.72rem;
    font-weight: 700;
    padding: 0 5px;
    color: #fecaca;
    white-space: nowrap;
  }
  .red-opt {
    padding: 4px 8px;
    border-radius: 5px;
    font-size: 0.74rem;
    font-weight: 700;
    color: #e2e8f0;
    cursor: pointer;
    user-select: none;
    white-space: nowrap;
  }

  /* 選択中のボタン強調（Pure CSS） */
  #searchToggle:checked ~ .topbar .search-label {
    background: #fff;
    color: var(--primary);
  }
  #redOff:checked ~ .topbar .opt-off {
    background: #fff;
    color: var(--primary);
  }
  #redKw:checked ~ .topbar .opt-kw,
  #redYear:checked ~ .topbar .opt-year,
  #redBoth:checked ~ .topbar .opt-both {
    background: #dc2626;
    color: #fff;
    box-shadow: 0 1px 3px rgba(0,0,0,0.25);
  }

  .filter-drawer {
    display: none;
    background: #1e293b;
    color: #fff;
    padding: 10px 14px;
    border-bottom: 1px solid #334155;
  }
  #searchToggle:checked ~ .filter-drawer {
    display: block;
  }
  .search-input {
    width: 100%;
    padding: 7px 10px;
    border-radius: 6px;
    border: none;
    font-size: 0.88rem;
    margin-bottom: 8px;
    outline: none;
  }
  .cat-pills {
    display: flex;
    flex-wrap: wrap;
    gap: 6px;
  }
  .cat-pill {
    border: 1px solid rgba(255,255,255,0.3);
    background: transparent;
    color: #e2e8f0;
    padding: 4px 10px;
    border-radius: 999px;
    font-size: 0.76rem;
    cursor: pointer;
    font-weight: 600;
  }
  .cat-pill.active {
    background: #fff;
    color: #0f172a;
    border-color: #fff;
  }

  main {
    max-width: 960px;
    margin: 0 auto;
    padding: 8px 10px 48px;
  }
  .hint-strip {
    font-size: 0.76rem;
    color: var(--muted);
    padding: 4px 4px 8px;
    display: flex;
    justify-content: space-between;
    flex-wrap: wrap;
    gap: 4px;
  }
  .red-status-banner {
    display: none;
    background: #fef2f2;
    border: 1px solid #fca5a5;
    color: #991b1b;
    font-size: 0.78rem;
    font-weight: 700;
    padding: 7px 10px;
    border-radius: 6px;
    margin-bottom: 8px;
  }
  #redKw:checked ~ main .banner-kw { display: block; }
  #redYear:checked ~ main .banner-year { display: block; }
  #redBoth:checked ~ main .banner-both { display: block; }

  .nenpyo-table {
    width: 100%;
    border-collapse: collapse;
    background: var(--surface);
    border: 1px solid var(--border);
  }
  .nenpyo-table thead th {
    background: #e2e8f0;
    color: #1e293b;
    font-size: 0.82rem;
    font-weight: 800;
    text-align: left;
    padding: 9px 10px;
    border-bottom: 2px solid var(--border);
  }
  .nenpyo-table thead th:first-child {
    width: 115px;
    text-align: center;
  }
  .nenpyo-table thead th:last-child {
    width: 170px;
  }
  tr.ev-row {
    border-bottom: 1px solid #cbd5e1;
  }
  tr.ev-row.hidden-row {
    display: none;
  }
  td.td-year {
    position: relative;
    padding: 0;
    vertical-align: top;
    border-right: 2px solid #93c5fd;
    background: #f8fafc;
  }
  td.td-event {
    padding: 0;
    vertical-align: top;
  }
  td.td-place {
    padding: 11px 10px;
    font-size: 0.8rem;
    color: var(--muted);
    vertical-align: top;
    border-left: 1px solid #f1f5f9;
  }

  details.cell-details {
    width: 100%;
  }
  summary.year-sum {
    list-style: none;
    padding: 11px 6px;
    text-align: center;
    font-weight: 800;
    font-size: 0.86rem;
    color: var(--primary);
    cursor: pointer;
    user-select: none;
  }
  summary.year-sum::-webkit-details-marker { display: none; }
  summary.year-sum:hover { background: #dbeafe; }

  summary.event-sum {
    list-style: none;
    padding: 11px 12px;
    cursor: pointer;
    user-select: none;
  }
  summary.event-sum::-webkit-details-marker { display: none; }
  summary.event-sum:hover { background: #f1f5f9; }

  .ev-name {
    font-weight: 700;
    font-size: 0.92rem;
    color: var(--text);
  }
  .ev-tag {
    display: inline-block;
    font-size: 0.66rem;
    padding: 1px 5px;
    border-radius: 4px;
    font-weight: 700;
    margin-right: 5px;
    vertical-align: middle;
  }
  .b-jp { background: var(--jp-bg); color: var(--jp); }
  .b-asia { background: var(--asia-bg); color: var(--asia); }
  .b-eu { background: var(--eu-bg); color: var(--eu); }
  .b-ww1 { background: var(--ww1-bg); color: var(--ww1); }

  .pop-panel {
    padding: 10px 12px 12px;
    border-top: 1px dashed #cbd5e1;
    background: #fafbfc;
    text-align: left;
  }
  .year-panel {
    min-width: 240px;
    background: #eff6ff;
  }
  .around-title {
    font-size: 0.78rem;
    font-weight: 800;
    color: var(--primary);
    margin-bottom: 6px;
  }
  .around-list {
    display: flex;
    flex-direction: column;
    gap: 4px;
  }
  .around-item {
    display: flex;
    align-items: center;
    gap: 6px;
    padding: 6px 8px;
    background: #fff;
    border: 1px solid var(--border);
    border-radius: 5px;
    font-size: 0.8rem;
    color: var(--text);
    text-decoration: none;
  }
  .around-item.is-cur {
    background: #dbeafe;
    border-color: var(--primary);
    font-weight: 700;
  }
  .rel-badge {
    font-size: 0.66rem;
    padding: 1px 5px;
    border-radius: 3px;
    background: #e2e8f0;
    color: #334155;
    font-weight: 700;
    flex-shrink: 0;
  }
  .around-item.is-cur .rel-badge {
    background: var(--primary);
    color: #fff;
  }
  .around-yr {
    font-weight: 700;
    color: var(--primary);
    flex-shrink: 0;
  }

  .detail-stack {
    display: flex;
    flex-direction: column;
    gap: 7px;
  }
  .d-box {
    padding: 8px 10px;
    border-radius: 6px;
    border: 1px solid var(--border);
    background: #fff;
    font-size: 0.84rem;
  }
  .d-box.cause { background: var(--cause-bg); border-color: var(--cause-border); }
  .d-box.effect { background: var(--effect-bg); border-color: var(--effect-border); }
  .d-label {
    font-size: 0.72rem;
    font-weight: 800;
    margin-bottom: 3px;
  }
  .cause .d-label { color: var(--cause-text); }
  .effect .d-label { color: var(--effect-text); }
  .content .d-label { color: var(--primary); }
  .people .d-label { color: #334155; }
  .chips {
    display: flex;
    flex-wrap: wrap;
    gap: 4px;
    margin-top: 5px;
  }
  .chip {
    display: inline-block;
    padding: 2px 7px;
    border-radius: 999px;
    font-size: 0.72rem;
    font-weight: 700;
    background: #fff;
    border: 1px solid rgba(0,0,0,0.2);
    color: var(--text);
    text-decoration: none;
  }
  .chip:hover {
    background: var(--primary);
    color: #fff;
  }
  .p-ul {
    margin: 2px 0 0;
    padding-left: 18px;
    font-size: 0.82rem;
  }

  /* =========================================================
     赤シート（重要語句）：label + checkbox でJSなしでもタップ開閉100%動作
     ========================================================= */
  .kw-wrap {
    display: inline;
    cursor: pointer;
  }
  .kw-chk {
    position: absolute;
    opacity: 0;
    pointer-events: none;
    width: 0;
    height: 0;
  }
  .kw {
    display: inline-block;
    color: #dc2626;
    font-weight: 700;
    background: #fef2f2;
    padding: 1px 5px;
    border-radius: 4px;
    border: 1px solid #fecaca;
    transition: background 0.12s, color 0.12s;
  }

  /* 「語句」または「両方」がONで、かつ個別チェックボックスが未チェックのとき赤く隠す */
  #redKw:checked ~ main .kw-chk:not(:checked) + .kw,
  #redBoth:checked ~ main .kw-chk:not(:checked) + .kw {
    background-color: #dc2626 !important;
    border-color: #b91c1c !important;
    color: #dc2626 !important;
    -webkit-text-fill-color: #dc2626 !important;
    text-shadow: none !important;
    user-select: none;
  }

  /* 赤枠をタップしてチェックが入ると答えを表示（もう一度タップで再び隠す） */
  #redKw:checked ~ main .kw-chk:checked + .kw,
  #redBoth:checked ~ main .kw-chk:checked + .kw {
    background-color: #fff1f2 !important;
    border: 1.5px dashed #dc2626 !important;
    color: #dc2626 !important;
    -webkit-text-fill-color: #dc2626 !important;
  }

  /* =========================================================
     赤シート（年）：details の開閉と連動（JSなしでもタップで答え表示）
     ========================================================= */
  .yr-kw {
    display: inline-block;
    padding: 2px 6px;
    border-radius: 4px;
    transition: background 0.12s, color 0.12s;
  }
  /* 「年」または「両方」がONで、かつ年の詳細が閉じているとき赤く隠す */
  #redYear:checked ~ main details.year-details:not([open]) .yr-kw,
  #redBoth:checked ~ main details.year-details:not([open]) .yr-kw {
    background-color: #dc2626 !important;
    color: #dc2626 !important;
    -webkit-text-fill-color: #dc2626 !important;
    user-select: none;
  }
  /* 赤枠をタップして開くと年号の答え＋前後の出来事を表示（もう一度タップで閉じる） */
  #redYear:checked ~ main details.year-details[open] .yr-kw,
  #redBoth:checked ~ main details.year-details[open] .yr-kw {
    background-color: #fef2f2 !important;
    border: 1.5px dashed #dc2626 !important;
    color: #dc2626 !important;
    -webkit-text-fill-color: #dc2626 !important;
  }

  @media (max-width: 600px) {
    .nenpyo-table thead th:first-child { width: 92px; }
    .nenpyo-table thead th:last-child { width: 96px; }
    summary.year-sum { font-size: 0.78rem; padding: 10px 4px; }
    summary.event-sum { padding: 10px 8px; }
    .ev-name { font-size: 0.85rem; }
    td.td-place { font-size: 0.74rem; padding: 10px 6px; }
    .year-panel { min-width: 210px; }
  }
</style>
</head>
<body>

<input type="checkbox" id="searchToggle" class="state-chk">
<input type="radio" name="redMode" id="redOff" class="state-chk" checked>
<input type="radio" name="redMode" id="redKw" class="state-chk">
<input type="radio" name="redMode" id="redYear" class="state-chk">
<input type="radio" name="redMode" id="redBoth" class="state-chk">

<div class="topbar">
  <div class="topbar-title">歴史総合 年表（1872〜1918）</div>
  <div class="topbar-actions">
    <div class="red-seg" role="group" aria-label="赤シート切替">
      <span class="red-seg-title">🟥 赤シート</span>
      <label for="redOff" class="red-opt opt-off">OFF</label>
      <label for="redKw" class="red-opt opt-kw">語句</label>
      <label for="redYear" class="red-opt opt-year">年</label>
      <label for="redBoth" class="red-opt opt-both">両方</label>
    </div>
    <label for="searchToggle" id="toggleSearchBtn" class="icon-btn search-label">🔍 検索</label>
  </div>
</div>

<div id="filterDrawer" class="filter-drawer">
  <input type="text" id="searchInput" class="search-input" placeholder="年号・出来事・人物で検索...">
  <div class="cat-pills" id="filterGroup">
    <button class="cat-pill active" data-cat="all">すべて</button>
    <button class="cat-pill" data-cat="jp">日本</button>
    <button class="cat-pill" data-cat="asia">アジア・日露</button>
    <button class="cat-pill" data-cat="eu">欧州・バルカン</button>
    <button class="cat-pill" data-cat="ww1">第一次世界大戦</button>
  </div>
</div>

<main>
  <div class="red-status-banner banner-kw">🟥 赤シート【語句】作動中：出来事を開き、赤い四角をタップすると答えが見えます（再タップで再び隠れます）</div>
  <div class="red-status-banner banner-year">🟥 赤シート【年】作動中：左列の赤い四角をタップすると年号の答えと前後の出来事が見えます（再タップで再び隠れます）</div>
  <div class="red-status-banner banner-both">🟥 赤シート【年＋語句】作動中：赤い四角をタップするとそれぞれの答えが見えます（再タップで再び隠れます）</div>
  <div class="hint-strip">
    <span>👆 <strong>年</strong>タップ＝前後の出来事 ／ <strong>出来事</strong>タップ＝原因・内容・結果・人物</span>
    <span id="countText">全33件</span>
  </div>
  <table class="nenpyo-table">
    <thead>
      <tr>
        <th>年</th>
        <th>出来事</th>
        <th>場所</th>
      </tr>
    </thead>
    <tbody id="nenpyoBody">

        <tr class="ev-row" id="row-e1" data-cat="jp">
          <td class="td-year">
            <details class="cell-details year-details">
              <summary class="year-sum"><span class="yr-kw">1872年</span></summary>
              <div class="pop-panel year-panel"><div class="around-title">📅 「1872年」前後の出来事</div><div class="around-list"><a href="#row-e1" class="around-item is-cur" onclick="jumpToEvent('e1'); return false;"><span class="rel-badge">選択中</span><span class="around-yr">1872年</span><span>富岡製糸場の操業開始</span></a><a href="#row-e2" class="around-item" onclick="jumpToEvent('e2'); return false;"><span class="rel-badge">1つ後</span><span class="around-yr">1873年</span><span>三帝同盟の締結</span></a><a href="#row-e3" class="around-item" onclick="jumpToEvent('e3'); return false;"><span class="rel-badge">2つ後</span><span class="around-yr">1882年</span><span>三国同盟の成立</span></a></div></div>
            </details>
          </td>
          <td class="td-event">
            <details class="cell-details event-details">
              <summary class="event-sum">
                <span class="ev-tag b-jp">日本の産業革命</span>
                <span class="ev-name">富岡製糸場の操業開始</span>
              </summary>
              <div class="pop-panel event-panel">
        <div class="detail-stack">
          <div class="d-box cause">
            <div class="d-label">🟡 原因・背景（なぜ起きたか）</div>
            <div>開港直後から日本の主要輸出品だった生糸は、従来の手動による座繰製糸では生産力不足で輸出割合が低下していた。</div>
            
          </div>
          <div class="d-box content">
            <div class="d-label">🔵 出来事の内容</div>
            <div>明治政府が官営模範工場として設立し、動力を使って糸をよる<label class="kw-wrap"><input type="checkbox" class="kw-chk"><span class="kw">器械製糸</span></label>を導入した。のちに民間へ普及し、生糸の生産量と国際競争力が回復した。</div>
          </div>
          <div class="d-box effect">
            <div class="d-label">🟢 結果・影響（何につながったか）</div>
            <div>軽工業（製糸・紡績）を中心とした日本の産業革命の出発点となり、外貨獲得を支えた。</div>
            <div class="chips"><a href="#row-e4" class="chip" onclick="jumpToEvent('e4'); return false;">➡ 1883年 大阪紡績会社の開業</a><a href="#row-e10" class="chip" onclick="jumpToEvent('e10'); return false;">➡ 1897年 金本位制の確立</a></div>
          </div>
          <div class="d-box people">
            <div class="d-label">👤 関係した人物・勢力</div>
            <ul class="p-ul"><li>明治政府（殖産興業政策）</li><li>ポール＝ブリュナ（指導技師）</li></ul>
          </div>
        </div>
        </div>
            </details>
          </td>
          <td class="td-place">日本（群馬県）</td>
        </tr>
        

        <tr class="ev-row" id="row-e2" data-cat="eu">
          <td class="td-year">
            <details class="cell-details year-details">
              <summary class="year-sum"><span class="yr-kw">1873年</span></summary>
              <div class="pop-panel year-panel"><div class="around-title">📅 「1873年」前後の出来事</div><div class="around-list"><a href="#row-e1" class="around-item" onclick="jumpToEvent('e1'); return false;"><span class="rel-badge">1つ前</span><span class="around-yr">1872年</span><span>富岡製糸場の操業開始</span></a><a href="#row-e2" class="around-item is-cur" onclick="jumpToEvent('e2'); return false;"><span class="rel-badge">選択中</span><span class="around-yr">1873年</span><span>三帝同盟の締結</span></a><a href="#row-e3" class="around-item" onclick="jumpToEvent('e3'); return false;"><span class="rel-badge">1つ後</span><span class="around-yr">1882年</span><span>三国同盟の成立</span></a><a href="#row-e4" class="around-item" onclick="jumpToEvent('e4'); return false;"><span class="rel-badge">2つ後</span><span class="around-yr">1883年</span><span>大阪紡績会社の開業</span></a></div></div>
            </details>
          </td>
          <td class="td-event">
            <details class="cell-details event-details">
              <summary class="event-sum">
                <span class="ev-tag b-eu">欧州国際関係</span>
                <span class="ev-name">三帝同盟の締結</span>
              </summary>
              <div class="pop-panel event-panel">
        <div class="detail-stack">
          <div class="d-box cause">
            <div class="d-label">🟡 原因・背景（なぜ起きたか）</div>
            <div>1871年のドイツ＝フランス戦争（普仏戦争）でフランスに勝利してドイツ帝国を統一したのち、フランスの報復戦を防ぐ必要があった。</div>
            
          </div>
          <div class="d-box content">
            <div class="d-label">🔵 出来事の内容</div>
            <div>ドイツ宰相<label class="kw-wrap"><input type="checkbox" class="kw-chk"><span class="kw">ビスマルク</span></label>が、フランスの孤立化とヨーロッパの現状維持を目的に、ドイツ・ロシア・オーストリアの3皇帝間で結んだ同盟。</div>
          </div>
          <div class="d-box effect">
            <div class="d-label">🟢 結果・影響（何につながったか）</div>
            <div>のちにバルカン半島をめぐるロシアとオーストリアの対立が深まり解消されたため、ビスマルクは新たな同盟網（三国同盟・再保障条約）の構築へ向かった。</div>
            <div class="chips"><a href="#row-e3" class="chip" onclick="jumpToEvent('e3'); return false;">➡ 1882年 三国同盟の成立</a><a href="#row-e5" class="chip" onclick="jumpToEvent('e5'); return false;">➡ 1887年 再保障条約の締結</a></div>
          </div>
          <div class="d-box people">
            <div class="d-label">👤 関係した人物・勢力</div>
            <ul class="p-ul"><li>ビスマルク（ドイツ宰相）</li><li>ヴィルヘルム1世（ドイツ皇帝）</li><li>アレクサンドル2世（ロシア皇帝）</li><li>フランツ＝ヨーゼフ1世（オーストリア皇帝）</li></ul>
          </div>
        </div>
        </div>
            </details>
          </td>
          <td class="td-place">ドイツ・ロシア・オーストリア</td>
        </tr>
        

        <tr class="ev-row" id="row-e3" data-cat="eu">
          <td class="td-year">
            <details class="cell-details year-details">
              <summary class="year-sum"><span class="yr-kw">1882年</span></summary>
              <div class="pop-panel year-panel"><div class="around-title">📅 「1882年」前後の出来事</div><div class="around-list"><a href="#row-e1" class="around-item" onclick="jumpToEvent('e1'); return false;"><span class="rel-badge">2つ前</span><span class="around-yr">1872年</span><span>富岡製糸場の操業開始</span></a><a href="#row-e2" class="around-item" onclick="jumpToEvent('e2'); return false;"><span class="rel-badge">1つ前</span><span class="around-yr">1873年</span><span>三帝同盟の締結</span></a><a href="#row-e3" class="around-item is-cur" onclick="jumpToEvent('e3'); return false;"><span class="rel-badge">選択中</span><span class="around-yr">1882年</span><span>三国同盟の成立</span></a><a href="#row-e4" class="around-item" onclick="jumpToEvent('e4'); return false;"><span class="rel-badge">1つ後</span><span class="around-yr">1883年</span><span>大阪紡績会社の開業</span></a><a href="#row-e5" class="around-item" onclick="jumpToEvent('e5'); return false;"><span class="rel-badge">2つ後</span><span class="around-yr">1887年</span><span>再保障条約の締結</span></a></div></div>
            </details>
          </td>
          <td class="td-event">
            <details class="cell-details event-details">
              <summary class="event-sum">
                <span class="ev-tag b-eu">欧州国際関係</span>
                <span class="ev-name">三国同盟の成立</span>
              </summary>
              <div class="pop-panel event-panel">
        <div class="detail-stack">
          <div class="d-box cause">
            <div class="d-label">🟡 原因・背景（なぜ起きたか）</div>
            <div>北アフリカのチュニジアをフランスが保護国化したことで、同地を狙っていたイタリアがフランスと対立した。</div>
            <div class="chips"><a href="#row-e2" class="chip" onclick="jumpToEvent('e2'); return false;">⬅ 1873年 三帝同盟の締結</a></div>
          </div>
          <div class="d-box content">
            <div class="d-label">🔵 出来事の内容</div>
            <div>ドイツ・オーストリアの二国同盟にイタリアが加わり成立。ビスマルク外交によるフランス包囲・孤立化網の中核となった。</div>
          </div>
          <div class="d-box effect">
            <div class="d-label">🟢 結果・影響（何につながったか）</div>
            <div>第一次世界大戦直前まで三国協商と対峙する二大陣営の一方となった（ただしイタリアはのちに領土拡大の密約を結び離脱・協商側で参戦）。</div>
            <div class="chips"><a href="#row-e21" class="chip" onclick="jumpToEvent('e21'); return false;">➡ 1907年 英露協商（三国協商の成立）／第1回日露協約</a><a href="#row-e30" class="chip" onclick="jumpToEvent('e30'); return false;">➡ 1915年 二十一か条の要求／イタリアの協商国側参戦</a></div>
          </div>
          <div class="d-box people">
            <div class="d-label">👤 関係した人物・勢力</div>
            <ul class="p-ul"><li>ビスマルク（ドイツ宰相）</li></ul>
          </div>
        </div>
        </div>
            </details>
          </td>
          <td class="td-place">ドイツ・オーストリア・イタリア</td>
        </tr>
        

        <tr class="ev-row" id="row-e4" data-cat="jp">
          <td class="td-year">
            <details class="cell-details year-details">
              <summary class="year-sum"><span class="yr-kw">1883年</span></summary>
              <div class="pop-panel year-panel"><div class="around-title">📅 「1883年」前後の出来事</div><div class="around-list"><a href="#row-e2" class="around-item" onclick="jumpToEvent('e2'); return false;"><span class="rel-badge">2つ前</span><span class="around-yr">1873年</span><span>三帝同盟の締結</span></a><a href="#row-e3" class="around-item" onclick="jumpToEvent('e3'); return false;"><span class="rel-badge">1つ前</span><span class="around-yr">1882年</span><span>三国同盟の成立</span></a><a href="#row-e4" class="around-item is-cur" onclick="jumpToEvent('e4'); return false;"><span class="rel-badge">選択中</span><span class="around-yr">1883年</span><span>大阪紡績会社の開業</span></a><a href="#row-e5" class="around-item" onclick="jumpToEvent('e5'); return false;"><span class="rel-badge">1つ後</span><span class="around-yr">1887年</span><span>再保障条約の締結</span></a><a href="#row-e6" class="around-item" onclick="jumpToEvent('e6'); return false;"><span class="rel-badge">2つ後</span><span class="around-yr">1889年</span><span>東海道線の全通</span></a></div></div>
            </details>
          </td>
          <td class="td-event">
            <details class="cell-details event-details">
              <summary class="event-sum">
                <span class="ev-tag b-jp">日本の産業革命</span>
                <span class="ev-name">大阪紡績会社の開業</span>
              </summary>
              <div class="pop-panel event-panel">
        <div class="detail-stack">
          <div class="d-box cause">
            <div class="d-label">🟡 原因・背景（なぜ起きたか）</div>
            <div>開港後、安価で高品質なイギリスの綿製品に押され、日本の綿織物業はインドと同様に大きな打撃を受けていた。</div>
            <div class="chips"><a href="#row-e1" class="chip" onclick="jumpToEvent('e1'); return false;">⬅ 1872年 富岡製糸場の操業開始</a></div>
          </div>
          <div class="d-box content">
            <div class="d-label">🔵 出来事の内容</div>
            <div>渋沢栄一らの出資により大規模な近代的紡績工場が開業。蒸気機関を用いた機械化で綿糸の大量生産に成功し、日本は綿糸の輸入国から<label class="kw-wrap"><input type="checkbox" class="kw-chk"><span class="kw">輸出国</span></label>へ転換した（原料の綿花は中国・インドから輸入）。</div>
          </div>
          <div class="d-box effect">
            <div class="d-label">🟢 結果・影響（何につながったか）</div>
            <div>都市への労働力集中と紡績女工の過酷な労働環境を生み、日本初の労働争議（ストライキ）など社会問題の発生につながった。</div>
            <div class="chips"><a href="#row-e9" class="chip" onclick="jumpToEvent('e9'); return false;">➡ 1890年代〜 足尾銅山鉱毒事件と公害反対運動</a><a href="#row-e15" class="chip" onclick="jumpToEvent('e15'); return false;">➡ 1901年 官営八幡製鉄所の操業開始／社会民主党の結成</a></div>
          </div>
          <div class="d-box people">
            <div class="d-label">👤 関係した人物・勢力</div>
            <ul class="p-ul"><li>渋沢栄一（設立を主導）</li><li>紡績女工（低賃金・長時間労働に従事）</li></ul>
          </div>
        </div>
        </div>
            </details>
          </td>
          <td class="td-place">日本（大阪府）</td>
        </tr>
        

        <tr class="ev-row" id="row-e5" data-cat="eu">
          <td class="td-year">
            <details class="cell-details year-details">
              <summary class="year-sum"><span class="yr-kw">1887年</span></summary>
              <div class="pop-panel year-panel"><div class="around-title">📅 「1887年」前後の出来事</div><div class="around-list"><a href="#row-e3" class="around-item" onclick="jumpToEvent('e3'); return false;"><span class="rel-badge">2つ前</span><span class="around-yr">1882年</span><span>三国同盟の成立</span></a><a href="#row-e4" class="around-item" onclick="jumpToEvent('e4'); return false;"><span class="rel-badge">1つ前</span><span class="around-yr">1883年</span><span>大阪紡績会社の開業</span></a><a href="#row-e5" class="around-item is-cur" onclick="jumpToEvent('e5'); return false;"><span class="rel-badge">選択中</span><span class="around-yr">1887年</span><span>再保障条約の締結</span></a><a href="#row-e6" class="around-item" onclick="jumpToEvent('e6'); return false;"><span class="rel-badge">1つ後</span><span class="around-yr">1889年</span><span>東海道線の全通</span></a><a href="#row-e7" class="around-item" onclick="jumpToEvent('e7'); return false;"><span class="rel-badge">2つ後</span><span class="around-yr">1890年</span><span>ビスマルク辞職と「世界政策」への転換</span></a></div></div>
            </details>
          </td>
          <td class="td-event">
            <details class="cell-details event-details">
              <summary class="event-sum">
                <span class="ev-tag b-eu">欧州国際関係</span>
                <span class="ev-name">再保障条約の締結</span>
              </summary>
              <div class="pop-panel event-panel">
        <div class="detail-stack">
          <div class="d-box cause">
            <div class="d-label">🟡 原因・背景（なぜ起きたか）</div>
            <div>バルカン半島での勢力争いからロシアとオーストリアの対立が激化し、三帝同盟が維持できなくなった。</div>
            <div class="chips"><a href="#row-e2" class="chip" onclick="jumpToEvent('e2'); return false;">⬅ 1873年 三帝同盟の締結</a></div>
          </div>
          <div class="d-box content">
            <div class="d-label">🔵 出来事の内容</div>
            <div>ロシアがフランスと手を結ぶ（独仏両面作戦になる）のを防ぐため、<label class="kw-wrap"><input type="checkbox" class="kw-chk"><span class="kw">ビスマルク</span></label>がオーストリアに秘密でロシアと結んだ中立維持条約。</div>
          </div>
          <div class="d-box effect">
            <div class="d-label">🟢 結果・影響（何につながったか）</div>
            <div>1890年のビスマルク辞職後にドイツが更新を拒否したことで、ロシアはフランスへ急速に接近し露仏同盟が成立した。</div>
            <div class="chips"><a href="#row-e7" class="chip" onclick="jumpToEvent('e7'); return false;">➡ 1890年 ビスマルク辞職と「世界政策」への転換</a><a href="#row-e8" class="chip" onclick="jumpToEvent('e8'); return false;">➡ 1891〜94年 露仏同盟の成立</a></div>
          </div>
          <div class="d-box people">
            <div class="d-label">👤 関係した人物・勢力</div>
            <ul class="p-ul"><li>ビスマルク（ドイツ宰相）</li><li>アレクサンドル3世（ロシア皇帝）</li></ul>
          </div>
        </div>
        </div>
            </details>
          </td>
          <td class="td-place">ドイツ・ロシア</td>
        </tr>
        

        <tr class="ev-row" id="row-e6" data-cat="jp">
          <td class="td-year">
            <details class="cell-details year-details">
              <summary class="year-sum"><span class="yr-kw">1889年</span></summary>
              <div class="pop-panel year-panel"><div class="around-title">📅 「1889年」前後の出来事</div><div class="around-list"><a href="#row-e4" class="around-item" onclick="jumpToEvent('e4'); return false;"><span class="rel-badge">2つ前</span><span class="around-yr">1883年</span><span>大阪紡績会社の開業</span></a><a href="#row-e5" class="around-item" onclick="jumpToEvent('e5'); return false;"><span class="rel-badge">1つ前</span><span class="around-yr">1887年</span><span>再保障条約の締結</span></a><a href="#row-e6" class="around-item is-cur" onclick="jumpToEvent('e6'); return false;"><span class="rel-badge">選択中</span><span class="around-yr">1889年</span><span>東海道線の全通</span></a><a href="#row-e7" class="around-item" onclick="jumpToEvent('e7'); return false;"><span class="rel-badge">1つ後</span><span class="around-yr">1890年</span><span>ビスマルク辞職と「世界政策」への転換</span></a><a href="#row-e8" class="around-item" onclick="jumpToEvent('e8'); return false;"><span class="rel-badge">2つ後</span><span class="around-yr">1891〜94年</span><span>露仏同盟の成立</span></a></div></div>
            </details>
          </td>
          <td class="td-event">
            <details class="cell-details event-details">
              <summary class="event-sum">
                <span class="ev-tag b-jp">日本の産業革命</span>
                <span class="ev-name">東海道線の全通</span>
              </summary>
              <div class="pop-panel event-panel">
        <div class="detail-stack">
          <div class="d-box cause">
            <div class="d-label">🟡 原因・背景（なぜ起きたか）</div>
            <div>産業革命の進展に伴い、国内の原料・製品・労働者を長距離かつ大量に輸送するインフラが不可欠となった。</div>
            <div class="chips"><a href="#row-e4" class="chip" onclick="jumpToEvent('e4'); return false;">⬅ 1883年 大阪紡績会社の開業</a></div>
          </div>
          <div class="d-box content">
            <div class="d-label">🔵 出来事の内容</div>
            <div>官設鉄道の東海道線（東京〜神戸）が全通。1891年には私鉄の日本鉄道会社（上野〜青森）も全通し、国内の幹線鉄道網が整備された。</div>
          </div>
          <div class="d-box effect">
            <div class="d-label">🟢 結果・影響（何につながったか）</div>
            <div>太平洋側の大都市（東京・大阪・神戸）への人口・物資の集中が加速し、都市と農村の格差拡大やスラム形成の一因となった。</div>
            <div class="chips"><a href="#row-e9" class="chip" onclick="jumpToEvent('e9'); return false;">➡ 1890年代〜 足尾銅山鉱毒事件と公害反対運動</a><a href="#row-e23" class="chip" onclick="jumpToEvent('e23'); return false;">➡ 1908年 戊申詔書の発布と地方改良運動</a></div>
          </div>
          <div class="d-box people">
            <div class="d-label">👤 関係した人物・勢力</div>
            <ul class="p-ul"><li>明治政府</li><li>日本鉄道会社</li></ul>
          </div>
        </div>
        </div>
            </details>
          </td>
          <td class="td-place">日本（東京〜神戸）</td>
        </tr>
        

        <tr class="ev-row" id="row-e7" data-cat="eu">
          <td class="td-year">
            <details class="cell-details year-details">
              <summary class="year-sum"><span class="yr-kw">1890年</span></summary>
              <div class="pop-panel year-panel"><div class="around-title">📅 「1890年」前後の出来事</div><div class="around-list"><a href="#row-e5" class="around-item" onclick="jumpToEvent('e5'); return false;"><span class="rel-badge">2つ前</span><span class="around-yr">1887年</span><span>再保障条約の締結</span></a><a href="#row-e6" class="around-item" onclick="jumpToEvent('e6'); return false;"><span class="rel-badge">1つ前</span><span class="around-yr">1889年</span><span>東海道線の全通</span></a><a href="#row-e7" class="around-item is-cur" onclick="jumpToEvent('e7'); return false;"><span class="rel-badge">選択中</span><span class="around-yr">1890年</span><span>ビスマルク辞職と「世界政策」への転換</span></a><a href="#row-e8" class="around-item" onclick="jumpToEvent('e8'); return false;"><span class="rel-badge">1つ後</span><span class="around-yr">1891〜94年</span><span>露仏同盟の成立</span></a><a href="#row-e9" class="around-item" onclick="jumpToEvent('e9'); return false;"><span class="rel-badge">2つ後</span><span class="around-yr">1890年代〜</span><span>足尾銅山鉱毒事件と公害反対運動</span></a></div></div>
            </details>
          </td>
          <td class="td-event">
            <details class="cell-details event-details">
              <summary class="event-sum">
                <span class="ev-tag b-eu">欧州国際関係</span>
                <span class="ev-name">ビスマルク辞職と「世界政策」への転換</span>
              </summary>
              <div class="pop-panel event-panel">
        <div class="detail-stack">
          <div class="d-box cause">
            <div class="d-label">🟡 原因・背景（なぜ起きたか）</div>
            <div>新皇帝ヴィルヘルム2世と、社会主義者鎮圧法や対外政策をめぐって深刻に対立した。</div>
            <div class="chips"><a href="#row-e5" class="chip" onclick="jumpToEvent('e5'); return false;">⬅ 1887年 再保障条約の締結</a></div>
          </div>
          <div class="d-box content">
            <div class="d-label">🔵 出来事の内容</div>
            <div><label class="kw-wrap"><input type="checkbox" class="kw-chk"><span class="kw">ビスマルク</span></label>が宰相を辞職。皇帝<label class="kw-wrap"><input type="checkbox" class="kw-chk"><span class="kw">ヴィルヘルム2世</span></label>は現状維持外交を捨て、植民地再分割の要求、海軍増強、<label class="kw-wrap"><input type="checkbox" class="kw-chk"><span class="kw">バグダード鉄道</span></label>建設（3B政策）を進める積極的な対外進出策（<label class="kw-wrap"><input type="checkbox" class="kw-chk"><span class="kw">世界政策</span></label>）へ転換した。</div>
          </div>
          <div class="d-box effect">
            <div class="d-label">🟢 結果・影響（何につながったか）</div>
            <div>ドイツの急速な拡大がイギリス・フランス・ロシアの警戒を招き、露仏同盟や三国協商の形成へとつながった。</div>
            <div class="chips"><a href="#row-e8" class="chip" onclick="jumpToEvent('e8'); return false;">➡ 1891〜94年 露仏同盟の成立</a><a href="#row-e17" class="chip" onclick="jumpToEvent('e17'); return false;">➡ 1904年 英仏協商の締結</a><a href="#row-e21" class="chip" onclick="jumpToEvent('e21'); return false;">➡ 1907年 英露協商（三国協商の成立）／第1回日露協約</a></div>
          </div>
          <div class="d-box people">
            <div class="d-label">👤 関係した人物・勢力</div>
            <ul class="p-ul"><li>ビスマルク（前ドイツ宰相）</li><li>ヴィルヘルム2世（ドイツ皇帝）</li></ul>
          </div>
        </div>
        </div>
            </details>
          </td>
          <td class="td-place">ドイツ</td>
        </tr>
        

        <tr class="ev-row" id="row-e8" data-cat="eu">
          <td class="td-year">
            <details class="cell-details year-details">
              <summary class="year-sum"><span class="yr-kw">1891〜94年</span></summary>
              <div class="pop-panel year-panel"><div class="around-title">📅 「1891〜94年」前後の出来事</div><div class="around-list"><a href="#row-e6" class="around-item" onclick="jumpToEvent('e6'); return false;"><span class="rel-badge">2つ前</span><span class="around-yr">1889年</span><span>東海道線の全通</span></a><a href="#row-e7" class="around-item" onclick="jumpToEvent('e7'); return false;"><span class="rel-badge">1つ前</span><span class="around-yr">1890年</span><span>ビスマルク辞職と「世界政策」への転換</span></a><a href="#row-e8" class="around-item is-cur" onclick="jumpToEvent('e8'); return false;"><span class="rel-badge">選択中</span><span class="around-yr">1891〜94年</span><span>露仏同盟の成立</span></a><a href="#row-e9" class="around-item" onclick="jumpToEvent('e9'); return false;"><span class="rel-badge">1つ後</span><span class="around-yr">1890年代〜</span><span>足尾銅山鉱毒事件と公害反対運動</span></a><a href="#row-e10" class="around-item" onclick="jumpToEvent('e10'); return false;"><span class="rel-badge">2つ後</span><span class="around-yr">1897年</span><span>金本位制の確立</span></a></div></div>
            </details>
          </td>
          <td class="td-event">
            <details class="cell-details event-details">
              <summary class="event-sum">
                <span class="ev-tag b-eu">欧州国際関係</span>
                <span class="ev-name">露仏同盟の成立</span>
              </summary>
              <div class="pop-panel event-panel">
        <div class="detail-stack">
          <div class="d-box cause">
            <div class="d-label">🟡 原因・背景（なぜ起きたか）</div>
            <div>ドイツが再保障条約の更新を拒否したため、ロシアが外交的に孤立し、フランス資本の導入を求めた。</div>
            <div class="chips"><a href="#row-e5" class="chip" onclick="jumpToEvent('e5'); return false;">⬅ 1887年 再保障条約の締結</a><a href="#row-e7" class="chip" onclick="jumpToEvent('e7'); return false;">⬅ 1890年 ビスマルク辞職と「世界政策」への転換</a></div>
          </div>
          <div class="d-box content">
            <div class="d-label">🔵 出来事の内容</div>
            <div>共和政のフランスと専制君主政のロシアが、共通の仮想敵であるドイツに対抗するため軍事同盟を締結。</div>
          </div>
          <div class="d-box effect">
            <div class="d-label">🟢 結果・影響（何につながったか）</div>
            <div>ビスマルクが築いた「フランスの外交的孤立」が完全に崩壊し、ヨーロッパにおける二大ブロック対立の原型ができた。</div>
            <div class="chips"><a href="#row-e17" class="chip" onclick="jumpToEvent('e17'); return false;">➡ 1904年 英仏協商の締結</a><a href="#row-e21" class="chip" onclick="jumpToEvent('e21'); return false;">➡ 1907年 英露協商（三国協商の成立）／第1回日露協約</a></div>
          </div>
          <div class="d-box people">
            <div class="d-label">👤 関係した人物・勢力</div>
            <ul class="p-ul"><li>アレクサンドル3世（ロシア皇帝）</li></ul>
          </div>
        </div>
        </div>
            </details>
          </td>
          <td class="td-place">ロシア・フランス</td>
        </tr>
        

        <tr class="ev-row" id="row-e9" data-cat="jp">
          <td class="td-year">
            <details class="cell-details year-details">
              <summary class="year-sum"><span class="yr-kw">1890年代〜</span></summary>
              <div class="pop-panel year-panel"><div class="around-title">📅 「1890年代〜」前後の出来事</div><div class="around-list"><a href="#row-e7" class="around-item" onclick="jumpToEvent('e7'); return false;"><span class="rel-badge">2つ前</span><span class="around-yr">1890年</span><span>ビスマルク辞職と「世界政策」への転換</span></a><a href="#row-e8" class="around-item" onclick="jumpToEvent('e8'); return false;"><span class="rel-badge">1つ前</span><span class="around-yr">1891〜94年</span><span>露仏同盟の成立</span></a><a href="#row-e9" class="around-item is-cur" onclick="jumpToEvent('e9'); return false;"><span class="rel-badge">選択中</span><span class="around-yr">1890年代〜</span><span>足尾銅山鉱毒事件と公害反対運動</span></a><a href="#row-e10" class="around-item" onclick="jumpToEvent('e10'); return false;"><span class="rel-badge">1つ後</span><span class="around-yr">1897年</span><span>金本位制の確立</span></a><a href="#row-e11" class="around-item" onclick="jumpToEvent('e11'); return false;"><span class="rel-badge">2つ後</span><span class="around-yr">1898年</span><span>戊戌の変法と戊戌の政変</span></a></div></div>
            </details>
          </td>
          <td class="td-event">
            <details class="cell-details event-details">
              <summary class="event-sum">
                <span class="ev-tag b-jp">日本の社会問題</span>
                <span class="ev-name">足尾銅山鉱毒事件と公害反対運動</span>
              </summary>
              <div class="pop-panel event-panel">
        <div class="detail-stack">
          <div class="d-box cause">
            <div class="d-label">🟡 原因・背景（なぜ起きたか）</div>
            <div>重工業・軍需物資の原料供給のため銅の増産が急がれ、環境対策を欠いたまま採掘・精錬が行われた。</div>
            <div class="chips"><a href="#row-e4" class="chip" onclick="jumpToEvent('e4'); return false;">⬅ 1883年 大阪紡績会社の開業</a><a href="#row-e6" class="chip" onclick="jumpToEvent('e6'); return false;">⬅ 1889年 東海道線の全通</a></div>
          </div>
          <div class="d-box content">
            <div class="d-label">🔵 出来事の内容</div>
            <div>古河市兵衛が経営する足尾銅山からの排煙や渡良瀬川への廃水流出で広範囲に環境汚染・農業被害が発生。地元の衆議院議員<label class="kw-wrap"><input type="checkbox" class="kw-chk"><span class="kw">田中正造</span></label>らが被害防止と補償を訴えたが、政府は一時しのぎの遊水池計画により<label class="kw-wrap"><input type="checkbox" class="kw-chk"><span class="kw">谷中村</span></label>を廃村とした。</div>
          </div>
          <div class="d-box effect">
            <div class="d-label">🟢 結果・影響（何につながったか）</div>
            <div>日本の産業革命の裏で深刻な公害・労働問題が発生している現実を浮き彫りにし、のちの社会主義運動や労働運動の契機となった。</div>
            <div class="chips"><a href="#row-e15" class="chip" onclick="jumpToEvent('e15'); return false;">➡ 1901年 官営八幡製鉄所の操業開始／社会民主党の結成</a><a href="#row-e25" class="chip" onclick="jumpToEvent('e25'); return false;">➡ 1910年 大逆事件（「冬の時代」の始まり）</a></div>
          </div>
          <div class="d-box people">
            <div class="d-label">👤 関係した人物・勢力</div>
            <ul class="p-ul"><li>古河市兵衛（足尾銅山経営者）</li><li>田中正造（衆議院議員・鉱毒反対運動を指導）</li></ul>
          </div>
        </div>
        </div>
            </details>
          </td>
          <td class="td-place">日本（栃木県・群馬県／渡良瀬川流域）</td>
        </tr>
        

        <tr class="ev-row" id="row-e10" data-cat="jp">
          <td class="td-year">
            <details class="cell-details year-details">
              <summary class="year-sum"><span class="yr-kw">1897年</span></summary>
              <div class="pop-panel year-panel"><div class="around-title">📅 「1897年」前後の出来事</div><div class="around-list"><a href="#row-e8" class="around-item" onclick="jumpToEvent('e8'); return false;"><span class="rel-badge">2つ前</span><span class="around-yr">1891〜94年</span><span>露仏同盟の成立</span></a><a href="#row-e9" class="around-item" onclick="jumpToEvent('e9'); return false;"><span class="rel-badge">1つ前</span><span class="around-yr">1890年代〜</span><span>足尾銅山鉱毒事件と公害反対運動</span></a><a href="#row-e10" class="around-item is-cur" onclick="jumpToEvent('e10'); return false;"><span class="rel-badge">選択中</span><span class="around-yr">1897年</span><span>金本位制の確立</span></a><a href="#row-e11" class="around-item" onclick="jumpToEvent('e11'); return false;"><span class="rel-badge">1つ後</span><span class="around-yr">1898年</span><span>戊戌の変法と戊戌の政変</span></a><a href="#row-e12" class="around-item" onclick="jumpToEvent('e12'); return false;"><span class="rel-badge">2つ後</span><span class="around-yr">1898年〜</span><span>列強による中国分割の本格化</span></a></div></div>
            </details>
          </td>
          <td class="td-event">
            <details class="cell-details event-details">
              <summary class="event-sum">
                <span class="ev-tag b-jp">日本の産業革命</span>
                <span class="ev-name">金本位制の確立</span>
              </summary>
              <div class="pop-panel event-panel">
        <div class="detail-stack">
          <div class="d-box cause">
            <div class="d-label">🟡 原因・背景（なぜ起きたか）</div>
            <div>19世紀後半、欧米列強が銀本位制から金本位制へ移行するなか、日本も欧米市場との貿易拡大や外資導入のために通貨価値を安定させる必要があった。</div>
            <div class="chips"><a href="#row-e1" class="chip" onclick="jumpToEvent('e1'); return false;">⬅ 1872年 富岡製糸場の操業開始</a></div>
          </div>
          <div class="d-box content">
            <div class="d-label">🔵 出来事の内容</div>
            <div>日清戦争で清から得た多額の<label class="kw-wrap"><input type="checkbox" class="kw-chk"><span class="kw">賠償金</span></label>（約3億6000万円）を準備金として、アジア諸国に先駆けて<label class="kw-wrap"><input type="checkbox" class="kw-chk"><span class="kw">金本位制</span></label>へ移行した。</div>
          </div>
          <div class="d-box effect">
            <div class="d-label">🟢 結果・影響（何につながったか）</div>
            <div>為替相場が安定し、欧米市場への参入と日露戦争時の外債募集（借款）が可能になった。</div>
            <div class="chips"><a href="#row-e15" class="chip" onclick="jumpToEvent('e15'); return false;">➡ 1901年 官営八幡製鉄所の操業開始／社会民主党の結成</a><a href="#row-e18" class="chip" onclick="jumpToEvent('e18'); return false;">➡ 1904〜05年 日露戦争とポーツマス条約</a></div>
          </div>
          <div class="d-box people">
            <div class="d-label">👤 関係した人物・勢力</div>
            <ul class="p-ul"><li>松方正義（大蔵大臣として推進）</li></ul>
          </div>
        </div>
        </div>
            </details>
          </td>
          <td class="td-place">日本</td>
        </tr>
        

        <tr class="ev-row" id="row-e11" data-cat="asia">
          <td class="td-year">
            <details class="cell-details year-details">
              <summary class="year-sum"><span class="yr-kw">1898年</span></summary>
              <div class="pop-panel year-panel"><div class="around-title">📅 「1898年」前後の出来事</div><div class="around-list"><a href="#row-e9" class="around-item" onclick="jumpToEvent('e9'); return false;"><span class="rel-badge">2つ前</span><span class="around-yr">1890年代〜</span><span>足尾銅山鉱毒事件と公害反対運動</span></a><a href="#row-e10" class="around-item" onclick="jumpToEvent('e10'); return false;"><span class="rel-badge">1つ前</span><span class="around-yr">1897年</span><span>金本位制の確立</span></a><a href="#row-e11" class="around-item is-cur" onclick="jumpToEvent('e11'); return false;"><span class="rel-badge">選択中</span><span class="around-yr">1898年</span><span>戊戌の変法と戊戌の政変</span></a><a href="#row-e12" class="around-item" onclick="jumpToEvent('e12'); return false;"><span class="rel-badge">1つ後</span><span class="around-yr">1898年〜</span><span>列強による中国分割の本格化</span></a><a href="#row-e13" class="around-item" onclick="jumpToEvent('e13'); return false;"><span class="rel-badge">2つ後</span><span class="around-yr">1899年</span><span>アメリカの門戸開放宣言／日本の領事裁判権撤廃</span></a></div></div>
            </details>
          </td>
          <td class="td-event">
            <details class="cell-details event-details">
              <summary class="event-sum">
                <span class="ev-tag b-asia">中国情勢</span>
                <span class="ev-name">戊戌の変法と戊戌の政変</span>
              </summary>
              <div class="pop-panel event-panel">
        <div class="detail-stack">
          <div class="d-box cause">
            <div class="d-label">🟡 原因・背景（なぜ起きたか）</div>
            <div>日清戦争での敗北（1894〜95年）により清の弱体化が露呈し、従来の洋務運動（技術のみの導入）の限界が明らかになった。</div>
            
          </div>
          <div class="d-box content">
            <div class="d-label">🔵 出来事の内容</div>
            <div><label class="kw-wrap"><input type="checkbox" class="kw-chk"><span class="kw">康有為</span></label>・梁啓超らが日本の明治維新をモデルとした立憲君主政への政治改革（変法運動）を提唱し、光緒帝もこれを支持した。しかし<label class="kw-wrap"><input type="checkbox" class="kw-chk"><span class="kw">西太后</span></label>を中心とする保守派がクーデター（<label class="kw-wrap"><input type="checkbox" class="kw-chk"><span class="kw">戊戌の政変</span></label>）を起こして弾圧し、わずか約100日で挫折した。</div>
          </div>
          <div class="d-box effect">
            <div class="d-label">🟢 結果・影響（何につながったか）</div>
            <div>体制内からの上からの改革が絶望的となり、列強による中国分割が加速するとともに、清朝打倒を目指す革命運動（孫文ら）へとつながった。</div>
            <div class="chips"><a href="#row-e12" class="chip" onclick="jumpToEvent('e12'); return false;">➡ 1898年〜 列強による中国分割の本格化</a><a href="#row-e19" class="chip" onclick="jumpToEvent('e19'); return false;">➡ 1905年 ベンガル分割令／中国同盟会結成／ドンズー運動</a></div>
          </div>
          <div class="d-box people">
            <div class="d-label">👤 関係した人物・勢力</div>
            <ul class="p-ul"><li>康有為・梁啓超（変法派の指導者）</li><li>光緒帝（改革を支持・幽閉される）</li><li>西太后（保守派の中心人物）</li></ul>
          </div>
        </div>
        </div>
            </details>
          </td>
          <td class="td-place">清（北京）</td>
        </tr>
        

        <tr class="ev-row" id="row-e12" data-cat="asia">
          <td class="td-year">
            <details class="cell-details year-details">
              <summary class="year-sum"><span class="yr-kw">1898年〜</span></summary>
              <div class="pop-panel year-panel"><div class="around-title">📅 「1898年〜」前後の出来事</div><div class="around-list"><a href="#row-e10" class="around-item" onclick="jumpToEvent('e10'); return false;"><span class="rel-badge">2つ前</span><span class="around-yr">1897年</span><span>金本位制の確立</span></a><a href="#row-e11" class="around-item" onclick="jumpToEvent('e11'); return false;"><span class="rel-badge">1つ前</span><span class="around-yr">1898年</span><span>戊戌の変法と戊戌の政変</span></a><a href="#row-e12" class="around-item is-cur" onclick="jumpToEvent('e12'); return false;"><span class="rel-badge">選択中</span><span class="around-yr">1898年〜</span><span>列強による中国分割の本格化</span></a><a href="#row-e13" class="around-item" onclick="jumpToEvent('e13'); return false;"><span class="rel-badge">1つ後</span><span class="around-yr">1899年</span><span>アメリカの門戸開放宣言／日本の領事裁判権撤廃</span></a><a href="#row-e14" class="around-item" onclick="jumpToEvent('e14'); return false;"><span class="rel-badge">2つ後</span><span class="around-yr">1900〜01年</span><span>義和団戦争と北京議定書の調印</span></a></div></div>
            </details>
          </td>
          <td class="td-event">
            <details class="cell-details event-details">
              <summary class="event-sum">
                <span class="ev-tag b-asia">中国情勢</span>
                <span class="ev-name">列強による中国分割の本格化</span>
              </summary>
              <div class="pop-panel event-panel">
        <div class="detail-stack">
          <div class="d-box cause">
            <div class="d-label">🟡 原因・背景（なぜ起きたか）</div>
            <div>日清戦争での清の敗北と戊戌の政変による混乱、さらにアフリカ分割が一段落した列強が東アジアへ関心を向けた。</div>
            <div class="chips"><a href="#row-e11" class="chip" onclick="jumpToEvent('e11'); return false;">⬅ 1898年 戊戌の変法と戊戌の政変</a></div>
          </div>
          <div class="d-box content">
            <div class="d-label">🔵 出来事の内容</div>
            <div>列強が清に租借地や鉄道敷設権・勢力範囲を認めさせた。①ロシア：旅順・大連の租借（満洲）、②ドイツ：膠州湾の租借（山東省）、③イギリス：威海衛・九竜半島の租借（長江流域）、④フランス：広州湾の租借（広東・広西・雲南）、⑤日本：福建省の不割譲宣言。</div>
          </div>
          <div class="d-box effect">
            <div class="d-label">🟢 結果・影響（何につながったか）</div>
            <div>出遅れたアメリカの門戸開放宣言と、清民衆の激しい排外運動（義和団戦争）を引き起こした。</div>
            <div class="chips"><a href="#row-e13" class="chip" onclick="jumpToEvent('e13'); return false;">➡ 1899年 アメリカの門戸開放宣言／日本の領事裁判権撤廃</a><a href="#row-e14" class="chip" onclick="jumpToEvent('e14'); return false;">➡ 1900〜01年 義和団戦争と北京議定書の調印</a></div>
          </div>
          <div class="d-box people">
            <div class="d-label">👤 関係した人物・勢力</div>
            <ul class="p-ul"><li>西太后（清朝実権者）</li><li>欧米列強・日本</li></ul>
          </div>
        </div>
        </div>
            </details>
          </td>
          <td class="td-place">清（沿岸部・鉄道沿線）</td>
        </tr>
        

        <tr class="ev-row" id="row-e13" data-cat="asia">
          <td class="td-year">
            <details class="cell-details year-details">
              <summary class="year-sum"><span class="yr-kw">1899年</span></summary>
              <div class="pop-panel year-panel"><div class="around-title">📅 「1899年」前後の出来事</div><div class="around-list"><a href="#row-e11" class="around-item" onclick="jumpToEvent('e11'); return false;"><span class="rel-badge">2つ前</span><span class="around-yr">1898年</span><span>戊戌の変法と戊戌の政変</span></a><a href="#row-e12" class="around-item" onclick="jumpToEvent('e12'); return false;"><span class="rel-badge">1つ前</span><span class="around-yr">1898年〜</span><span>列強による中国分割の本格化</span></a><a href="#row-e13" class="around-item is-cur" onclick="jumpToEvent('e13'); return false;"><span class="rel-badge">選択中</span><span class="around-yr">1899年</span><span>アメリカの門戸開放宣言／日本の領事裁判権撤廃</span></a><a href="#row-e14" class="around-item" onclick="jumpToEvent('e14'); return false;"><span class="rel-badge">1つ後</span><span class="around-yr">1900〜01年</span><span>義和団戦争と北京議定書の調印</span></a><a href="#row-e15" class="around-item" onclick="jumpToEvent('e15'); return false;"><span class="rel-badge">2つ後</span><span class="around-yr">1901年</span><span>官営八幡製鉄所の操業開始／社会民主党の結成</span></a></div></div>
            </details>
          </td>
          <td class="td-event">
            <details class="cell-details event-details">
              <summary class="event-sum">
                <span class="ev-tag b-asia">中国・国際関係</span>
                <span class="ev-name">アメリカの門戸開放宣言／日本の領事裁判権撤廃</span>
              </summary>
              <div class="pop-panel event-panel">
        <div class="detail-stack">
          <div class="d-box cause">
            <div class="d-label">🟡 原因・背景（なぜ起きたか）</div>
            <div>1898年の米西戦争でフィリピンを獲得したアメリカは中国市場への参入を狙ったが、すでに列強が中国分割を進めていた。</div>
            <div class="chips"><a href="#row-e12" class="chip" onclick="jumpToEvent('e12'); return false;">⬅ 1898年〜 列強による中国分割の本格化</a></div>
          </div>
          <div class="d-box content">
            <div class="d-label">🔵 出来事の内容</div>
            <div>①アメリカ国務長官ジョン＝ヘイが、中国の領土保全と商業上の機会均等（<label class="kw-wrap"><input type="checkbox" class="kw-chk"><span class="kw">門戸開放</span></label>）を列強に提唱。②日本は日清戦争での勝利と法典整備を背景に、不平等条約改正の一環として<label class="kw-wrap"><input type="checkbox" class="kw-chk"><span class="kw">領事裁判権</span></label>を撤廃した。</div>
          </div>
          <div class="d-box effect">
            <div class="d-label">🟢 結果・影響（何につながったか）</div>
            <div>アメリカはのちに満洲進出を進めるロシアや日本（日露協約体制）と対立を深めることになる。</div>
            <div class="chips"><a href="#row-e18" class="chip" onclick="jumpToEvent('e18'); return false;">➡ 1904〜05年 日露戦争とポーツマス条約</a><a href="#row-e21" class="chip" onclick="jumpToEvent('e21'); return false;">➡ 1907年 英露協商（三国協商の成立）／第1回日露協約</a></div>
          </div>
          <div class="d-box people">
            <div class="d-label">👤 関係した人物・勢力</div>
            <ul class="p-ul"><li>ジョン＝ヘイ（アメリカ国務長官）</li><li>青木周蔵（日英通商航海条約を調印した外相）</li></ul>
          </div>
        </div>
        </div>
            </details>
          </td>
          <td class="td-place">中国／日本</td>
        </tr>
        

        <tr class="ev-row" id="row-e14" data-cat="asia">
          <td class="td-year">
            <details class="cell-details year-details">
              <summary class="year-sum"><span class="yr-kw">1900〜01年</span></summary>
              <div class="pop-panel year-panel"><div class="around-title">📅 「1900〜01年」前後の出来事</div><div class="around-list"><a href="#row-e12" class="around-item" onclick="jumpToEvent('e12'); return false;"><span class="rel-badge">2つ前</span><span class="around-yr">1898年〜</span><span>列強による中国分割の本格化</span></a><a href="#row-e13" class="around-item" onclick="jumpToEvent('e13'); return false;"><span class="rel-badge">1つ前</span><span class="around-yr">1899年</span><span>アメリカの門戸開放宣言／日本の領事裁判権撤廃</span></a><a href="#row-e14" class="around-item is-cur" onclick="jumpToEvent('e14'); return false;"><span class="rel-badge">選択中</span><span class="around-yr">1900〜01年</span><span>義和団戦争と北京議定書の調印</span></a><a href="#row-e15" class="around-item" onclick="jumpToEvent('e15'); return false;"><span class="rel-badge">1つ後</span><span class="around-yr">1901年</span><span>官営八幡製鉄所の操業開始／社会民主党の結成</span></a><a href="#row-e16" class="around-item" onclick="jumpToEvent('e16'); return false;"><span class="rel-badge">2つ後</span><span class="around-yr">1902年</span><span>日英同盟の締結</span></a></div></div>
            </details>
          </td>
          <td class="td-event">
            <details class="cell-details event-details">
              <summary class="event-sum">
                <span class="ev-tag b-asia">中国情勢</span>
                <span class="ev-name">義和団戦争と北京議定書の調印</span>
              </summary>
              <div class="pop-panel event-panel">
        <div class="detail-stack">
          <div class="d-box cause">
            <div class="d-label">🟡 原因・背景（なぜ起きたか）</div>
            <div>列強の中国分割やキリスト教布教、外国製品の流入によって生活を脅かされた華北の民衆の不満が爆発した。</div>
            <div class="chips"><a href="#row-e12" class="chip" onclick="jumpToEvent('e12'); return false;">⬅ 1898年〜 列強による中国分割の本格化</a></div>
          </div>
          <div class="d-box content">
            <div class="d-label">🔵 出来事の内容</div>
            <div>「<label class="kw-wrap"><input type="checkbox" class="kw-chk"><span class="kw">扶清滅洋</span></label>」を掲げる宗教結社<label class="kw-wrap"><input type="checkbox" class="kw-chk"><span class="kw">義和団</span></label>が1900年に北京の外国公使館区域を包囲し、清の保守派も列強に宣戦布告した。しかし日・露を中心とした8か国連合軍に敗れ、1901年に<label class="kw-wrap"><input type="checkbox" class="kw-chk"><span class="kw">北京議定書</span></label>に調印し、莫大な賠償金と外国軍の北京駐兵権を認めた。</div>
          </div>
          <div class="d-box effect">
            <div class="d-label">🟢 結果・影響（何につながったか）</div>
            <div>戦後もロシアが満洲に大軍を駐兵させ続けたため、危機感を抱いた日本とイギリスが日英同盟を結ぶ直接の契機となった。</div>
            <div class="chips"><a href="#row-e16" class="chip" onclick="jumpToEvent('e16'); return false;">➡ 1902年 日英同盟の締結</a><a href="#row-e26" class="chip" onclick="jumpToEvent('e26'); return false;">➡ 1911年 辛亥革命（武昌蜂起）／日本の関税自主権回復</a></div>
          </div>
          <div class="d-box people">
            <div class="d-label">👤 関係した人物・勢力</div>
            <ul class="p-ul"><li>義和団（民衆武装組織）</li><li>西太后（西安へ逃亡）</li><li>8か国連合軍（日・露・英・米・仏・独・伊・墺）</li></ul>
          </div>
        </div>
        </div>
            </details>
          </td>
          <td class="td-place">清（北京）</td>
        </tr>
        

        <tr class="ev-row" id="row-e15" data-cat="jp">
          <td class="td-year">
            <details class="cell-details year-details">
              <summary class="year-sum"><span class="yr-kw">1901年</span></summary>
              <div class="pop-panel year-panel"><div class="around-title">📅 「1901年」前後の出来事</div><div class="around-list"><a href="#row-e13" class="around-item" onclick="jumpToEvent('e13'); return false;"><span class="rel-badge">2つ前</span><span class="around-yr">1899年</span><span>アメリカの門戸開放宣言／日本の領事裁判権撤廃</span></a><a href="#row-e14" class="around-item" onclick="jumpToEvent('e14'); return false;"><span class="rel-badge">1つ前</span><span class="around-yr">1900〜01年</span><span>義和団戦争と北京議定書の調印</span></a><a href="#row-e15" class="around-item is-cur" onclick="jumpToEvent('e15'); return false;"><span class="rel-badge">選択中</span><span class="around-yr">1901年</span><span>官営八幡製鉄所の操業開始／社会民主党の結成</span></a><a href="#row-e16" class="around-item" onclick="jumpToEvent('e16'); return false;"><span class="rel-badge">1つ後</span><span class="around-yr">1902年</span><span>日英同盟の締結</span></a><a href="#row-e17" class="around-item" onclick="jumpToEvent('e17'); return false;"><span class="rel-badge">2つ後</span><span class="around-yr">1904年</span><span>英仏協商の締結</span></a></div></div>
            </details>
          </td>
          <td class="td-event">
            <details class="cell-details event-details">
              <summary class="event-sum">
                <span class="ev-tag b-jp">日本の産業・社会</span>
                <span class="ev-name">官営八幡製鉄所の操業開始／社会民主党の結成</span>
              </summary>
              <div class="pop-panel event-panel">
        <div class="detail-stack">
          <div class="d-box cause">
            <div class="d-label">🟡 原因・背景（なぜ起きたか）</div>
            <div>軍備拡張と重工業育成の必要性、および産業革命に伴う労働者の貧困化・格差拡大が背景にあった。</div>
            <div class="chips"><a href="#row-e4" class="chip" onclick="jumpToEvent('e4'); return false;">⬅ 1883年 大阪紡績会社の開業</a><a href="#row-e9" class="chip" onclick="jumpToEvent('e9'); return false;">⬅ 1890年代〜 足尾銅山鉱毒事件と公害反対運動</a><a href="#row-e10" class="chip" onclick="jumpToEvent('e10'); return false;">⬅ 1897年 金本位制の確立</a></div>
          </div>
          <div class="d-box content">
            <div class="d-label">🔵 出来事の内容</div>
            <div>①日清戦争の賠償金の一部を投じて設立された<label class="kw-wrap"><input type="checkbox" class="kw-chk"><span class="kw">官営八幡製鉄所</span></label>が操業開始（原料の鉄鉱石は清の大冶鉄山などから安価に調達）。②片山潜・幸徳秋水らが日本初の社会主義政党である<label class="kw-wrap"><input type="checkbox" class="kw-chk"><span class="kw">社会民主党</span></label>を結成したが、治安警察法により即日解散させられた。</div>
          </div>
          <div class="d-box effect">
            <div class="d-label">🟢 結果・影響（何につながったか）</div>
            <div>重工業の確立とともに、のちに三井・三菱・住友・安田の四大財閥が日本経済を支配する基盤が整った。</div>
            <div class="chips"><a href="#row-e25" class="chip" onclick="jumpToEvent('e25'); return false;">➡ 1910年 大逆事件（「冬の時代」の始まり）</a><a href="#row-e26" class="chip" onclick="jumpToEvent('e26'); return false;">➡ 1911年 辛亥革命（武昌蜂起）／日本の関税自主権回復</a></div>
          </div>
          <div class="d-box people">
            <div class="d-label">👤 関係した人物・勢力</div>
            <ul class="p-ul"><li>片山潜・幸徳秋水・安部磯雄（社会民主党結成メンバー）</li></ul>
          </div>
        </div>
        </div>
            </details>
          </td>
          <td class="td-place">日本（福岡県八幡／東京）</td>
        </tr>
        

        <tr class="ev-row" id="row-e16" data-cat="asia">
          <td class="td-year">
            <details class="cell-details year-details">
              <summary class="year-sum"><span class="yr-kw">1902年</span></summary>
              <div class="pop-panel year-panel"><div class="around-title">📅 「1902年」前後の出来事</div><div class="around-list"><a href="#row-e14" class="around-item" onclick="jumpToEvent('e14'); return false;"><span class="rel-badge">2つ前</span><span class="around-yr">1900〜01年</span><span>義和団戦争と北京議定書の調印</span></a><a href="#row-e15" class="around-item" onclick="jumpToEvent('e15'); return false;"><span class="rel-badge">1つ前</span><span class="around-yr">1901年</span><span>官営八幡製鉄所の操業開始／社会民主党の結成</span></a><a href="#row-e16" class="around-item is-cur" onclick="jumpToEvent('e16'); return false;"><span class="rel-badge">選択中</span><span class="around-yr">1902年</span><span>日英同盟の締結</span></a><a href="#row-e17" class="around-item" onclick="jumpToEvent('e17'); return false;"><span class="rel-badge">1つ後</span><span class="around-yr">1904年</span><span>英仏協商の締結</span></a><a href="#row-e18" class="around-item" onclick="jumpToEvent('e18'); return false;"><span class="rel-badge">2つ後</span><span class="around-yr">1904〜05年</span><span>日露戦争とポーツマス条約</span></a></div></div>
            </details>
          </td>
          <td class="td-event">
            <details class="cell-details event-details">
              <summary class="event-sum">
                <span class="ev-tag b-asia">国際関係</span>
                <span class="ev-name">日英同盟の締結</span>
              </summary>
              <div class="pop-panel event-panel">
        <div class="detail-stack">
          <div class="d-box cause">
            <div class="d-label">🟡 原因・背景（なぜ起きたか）</div>
            <div>義和団戦争後も満洲に駐兵し南下を続けるロシアに対し、日本は朝鮮半島、イギリスは中国権益とインドへの脅威を感じていた。</div>
            <div class="chips"><a href="#row-e14" class="chip" onclick="jumpToEvent('e14'); return false;">⬅ 1900〜01年 義和団戦争と北京議定書の調印</a></div>
          </div>
          <div class="d-box content">
            <div class="d-label">🔵 出来事の内容</div>
            <div>日本とイギリスが軍事同盟を締結。イギリスは19世紀以来の伝統外交である「<label class="kw-wrap"><input type="checkbox" class="kw-chk"><span class="kw">光栄ある孤立</span></label>」を放棄し、日本は韓国における特殊利益を認められた。</div>
          </div>
          <div class="d-box effect">
            <div class="d-label">🟢 結果・影響（何につながったか）</div>
            <div>イギリスの後ろ盾と英米からの借款を得た日本は、ロシアとの開戦（日露戦争）に踏み切ることとなった。</div>
            <div class="chips"><a href="#row-e18" class="chip" onclick="jumpToEvent('e18'); return false;">➡ 1904〜05年 日露戦争とポーツマス条約</a><a href="#row-e29" class="chip" onclick="jumpToEvent('e29'); return false;">➡ 1914年6〜8月 サライェヴォ事件と第一次世界大戦の勃発</a></div>
          </div>
          <div class="d-box people">
            <div class="d-label">👤 関係した人物・勢力</div>
            <ul class="p-ul"><li>桂太郎（日本の首相）</li><li>小村寿太郎（日本の外相）</li><li>林董（駐英公使）</li></ul>
          </div>
        </div>
        </div>
            </details>
          </td>
          <td class="td-place">日本・イギリス</td>
        </tr>
        

        <tr class="ev-row" id="row-e17" data-cat="eu">
          <td class="td-year">
            <details class="cell-details year-details">
              <summary class="year-sum"><span class="yr-kw">1904年</span></summary>
              <div class="pop-panel year-panel"><div class="around-title">📅 「1904年」前後の出来事</div><div class="around-list"><a href="#row-e15" class="around-item" onclick="jumpToEvent('e15'); return false;"><span class="rel-badge">2つ前</span><span class="around-yr">1901年</span><span>官営八幡製鉄所の操業開始／社会民主党の結成</span></a><a href="#row-e16" class="around-item" onclick="jumpToEvent('e16'); return false;"><span class="rel-badge">1つ前</span><span class="around-yr">1902年</span><span>日英同盟の締結</span></a><a href="#row-e17" class="around-item is-cur" onclick="jumpToEvent('e17'); return false;"><span class="rel-badge">選択中</span><span class="around-yr">1904年</span><span>英仏協商の締結</span></a><a href="#row-e18" class="around-item" onclick="jumpToEvent('e18'); return false;"><span class="rel-badge">1つ後</span><span class="around-yr">1904〜05年</span><span>日露戦争とポーツマス条約</span></a><a href="#row-e19" class="around-item" onclick="jumpToEvent('e19'); return false;"><span class="rel-badge">2つ後</span><span class="around-yr">1905年</span><span>ベンガル分割令／中国同盟会結成／ドンズー運動</span></a></div></div>
            </details>
          </td>
          <td class="td-event">
            <details class="cell-details event-details">
              <summary class="event-sum">
                <span class="ev-tag b-eu">欧州国際関係</span>
                <span class="ev-name">英仏協商の締結</span>
              </summary>
              <div class="pop-panel event-panel">
        <div class="detail-stack">
          <div class="d-box cause">
            <div class="d-label">🟡 原因・背景（なぜ起きたか）</div>
            <div>ドイツの「世界政策」と海軍増強がイギリスの脅威となり、両国は植民地対立（1898年ファショダ事件など）を解消する必要に迫られた。</div>
            <div class="chips"><a href="#row-e7" class="chip" onclick="jumpToEvent('e7'); return false;">⬅ 1890年 ビスマルク辞職と「世界政策」への転換</a><a href="#row-e8" class="chip" onclick="jumpToEvent('e8'); return false;">⬅ 1891〜94年 露仏同盟の成立</a></div>
          </div>
          <div class="d-box content">
            <div class="d-label">🔵 出来事の内容</div>
            <div>イギリス（エジプト支配の承認）とフランス（モロッコ支配の承認）がアフリカ分割の利害を調整して締結。</div>
          </div>
          <div class="d-box effect">
            <div class="d-label">🟢 結果・影響（何につながったか）</div>
            <div>のちの英露協商（1907年）と合わせて三国協商が完成し、ドイツ包囲網が形成された。</div>
            <div class="chips"><a href="#row-e21" class="chip" onclick="jumpToEvent('e21'); return false;">➡ 1907年 英露協商（三国協商の成立）／第1回日露協約</a></div>
          </div>
          <div class="d-box people">
            <div class="d-label">👤 関係した人物・勢力</div>
            <ul class="p-ul"><li>エドワード7世（イギリス国王）</li><li>デルカッセ（フランス外相）</li></ul>
          </div>
        </div>
        </div>
            </details>
          </td>
          <td class="td-place">イギリス・フランス</td>
        </tr>
        

        <tr class="ev-row" id="row-e18" data-cat="asia">
          <td class="td-year">
            <details class="cell-details year-details">
              <summary class="year-sum"><span class="yr-kw">1904〜05年</span></summary>
              <div class="pop-panel year-panel"><div class="around-title">📅 「1904〜05年」前後の出来事</div><div class="around-list"><a href="#row-e16" class="around-item" onclick="jumpToEvent('e16'); return false;"><span class="rel-badge">2つ前</span><span class="around-yr">1902年</span><span>日英同盟の締結</span></a><a href="#row-e17" class="around-item" onclick="jumpToEvent('e17'); return false;"><span class="rel-badge">1つ前</span><span class="around-yr">1904年</span><span>英仏協商の締結</span></a><a href="#row-e18" class="around-item is-cur" onclick="jumpToEvent('e18'); return false;"><span class="rel-badge">選択中</span><span class="around-yr">1904〜05年</span><span>日露戦争とポーツマス条約</span></a><a href="#row-e19" class="around-item" onclick="jumpToEvent('e19'); return false;"><span class="rel-badge">1つ後</span><span class="around-yr">1905年</span><span>ベンガル分割令／中国同盟会結成／ドンズー運動</span></a><a href="#row-e20" class="around-item" onclick="jumpToEvent('e20'); return false;"><span class="rel-badge">2つ後</span><span class="around-yr">1906年</span><span>イラン立憲革命／インド国民会議カルカッタ大会</span></a></div></div>
            </details>
          </td>
          <td class="td-event">
            <details class="cell-details event-details">
              <summary class="event-sum">
                <span class="ev-tag b-asia">日露戦争</span>
                <span class="ev-name">日露戦争とポーツマス条約</span>
              </summary>
              <div class="pop-panel event-panel">
        <div class="detail-stack">
          <div class="d-box cause">
            <div class="d-label">🟡 原因・背景（なぜ起きたか）</div>
            <div>満洲・韓国の支配権をめぐる日露の対立が決定的となり、日英同盟とアメリカの支援を受けた日本がロシアに開戦した。</div>
            <div class="chips"><a href="#row-e10" class="chip" onclick="jumpToEvent('e10'); return false;">⬅ 1897年 金本位制の確立</a><a href="#row-e13" class="chip" onclick="jumpToEvent('e13'); return false;">⬅ 1899年 アメリカの門戸開放宣言／日本の領事裁判権撤廃</a><a href="#row-e16" class="chip" onclick="jumpToEvent('e16'); return false;">⬅ 1902年 日英同盟の締結</a></div>
          </div>
          <div class="d-box content">
            <div class="d-label">🔵 出来事の内容</div>
            <div>日本は英米からの借款（外債）を得て優位に戦ったが国力が限界に達し、ロシアも1905年の血の日曜日事件（第1次ロシア革命）で戦争継続が困難になった。アメリカ大統領セオドア＝ローズヴェルトの仲介で<label class="kw-wrap"><input type="checkbox" class="kw-chk"><span class="kw">ポーツマス条約</span></label>を締結（韓国での日本の指導権承認、南樺太割譲、旅順・大連の租借権と南満洲鉄道利権の譲渡）。賠償金が得られなかった不満から日本で日比谷焼き打ち事件が発生。</div>
          </div>
          <div class="d-box effect">
            <div class="d-label">🟢 結果・影響（何につながったか）</div>
            <div>①有色人種国が白人帝国に勝利したことでアジア諸民族の独立運動・立憲革命を強く刺激した。②日本は韓国の保護国化・併合へと進んだ。</div>
            <div class="chips"><a href="#row-e19" class="chip" onclick="jumpToEvent('e19'); return false;">➡ 1905年 ベンガル分割令／中国同盟会結成／ドンズー運動</a><a href="#row-e20" class="chip" onclick="jumpToEvent('e20'); return false;">➡ 1906年 イラン立憲革命／インド国民会議カルカッタ大会</a><a href="#row-e21" class="chip" onclick="jumpToEvent('e21'); return false;">➡ 1907年 英露協商（三国協商の成立）／第1回日露協約</a><a href="#row-e24" class="chip" onclick="jumpToEvent('e24'); return false;">➡ 1910年 韓国併合と朝鮮総督府の設置</a></div>
          </div>
          <div class="d-box people">
            <div class="d-label">👤 関係した人物・勢力</div>
            <ul class="p-ul"><li>小村寿太郎（日本全権）</li><li>ウィッテ（ロシア全権）</li><li>セオドア＝ローズヴェルト（アメリカ大統領）</li><li>東郷平八郎（日本海海戦を指揮）</li></ul>
          </div>
        </div>
        </div>
            </details>
          </td>
          <td class="td-place">満洲・朝鮮・日本海／アメリカ（ポーツマス）</td>
        </tr>
        

        <tr class="ev-row" id="row-e19" data-cat="asia">
          <td class="td-year">
            <details class="cell-details year-details">
              <summary class="year-sum"><span class="yr-kw">1905年</span></summary>
              <div class="pop-panel year-panel"><div class="around-title">📅 「1905年」前後の出来事</div><div class="around-list"><a href="#row-e17" class="around-item" onclick="jumpToEvent('e17'); return false;"><span class="rel-badge">2つ前</span><span class="around-yr">1904年</span><span>英仏協商の締結</span></a><a href="#row-e18" class="around-item" onclick="jumpToEvent('e18'); return false;"><span class="rel-badge">1つ前</span><span class="around-yr">1904〜05年</span><span>日露戦争とポーツマス条約</span></a><a href="#row-e19" class="around-item is-cur" onclick="jumpToEvent('e19'); return false;"><span class="rel-badge">選択中</span><span class="around-yr">1905年</span><span>ベンガル分割令／中国同盟会結成／ドンズー運動</span></a><a href="#row-e20" class="around-item" onclick="jumpToEvent('e20'); return false;"><span class="rel-badge">1つ後</span><span class="around-yr">1906年</span><span>イラン立憲革命／インド国民会議カルカッタ大会</span></a><a href="#row-e21" class="around-item" onclick="jumpToEvent('e21'); return false;"><span class="rel-badge">2つ後</span><span class="around-yr">1907年</span><span>英露協商（三国協商の成立）／第1回日露協約</span></a></div></div>
            </details>
          </td>
          <td class="td-event">
            <details class="cell-details event-details">
              <summary class="event-sum">
                <span class="ev-tag b-asia">アジアの民族運動</span>
                <span class="ev-name">ベンガル分割令／中国同盟会結成／ドンズー運動</span>
              </summary>
              <div class="pop-panel event-panel">
        <div class="detail-stack">
          <div class="d-box cause">
            <div class="d-label">🟡 原因・背景（なぜ起きたか）</div>
            <div>日露戦争での日本の勝利が、欧米列強の植民地支配や半植民地状態に苦しむアジア各地の人々に大きな希望と刺激を与えた。</div>
            <div class="chips"><a href="#row-e11" class="chip" onclick="jumpToEvent('e11'); return false;">⬅ 1898年 戊戌の変法と戊戌の政変</a><a href="#row-e18" class="chip" onclick="jumpToEvent('e18'); return false;">⬅ 1904〜05年 日露戦争とポーツマス条約</a></div>
          </div>
          <div class="d-box content">
            <div class="d-label">🔵 出来事の内容</div>
            <div>①インド：イギリスがヒンドゥー教徒とムスリムを分断するため<label class="kw-wrap"><input type="checkbox" class="kw-chk"><span class="kw">ベンガル分割令</span></label>を公布し、激しい反英運動を招いた。②中国：<label class="kw-wrap"><input type="checkbox" class="kw-chk"><span class="kw">孫文</span></label>が東京で革命派を大同団結させ、<label class="kw-wrap"><input type="checkbox" class="kw-chk"><span class="kw">三民主義</span></label>（民族・民権・民生）を掲げる<label class="kw-wrap"><input type="checkbox" class="kw-chk"><span class="kw">中国同盟会</span></label>を結成（宮崎滔天・梅屋庄吉らが支援）。③ベトナム：<label class="kw-wrap"><input type="checkbox" class="kw-chk"><span class="kw">ファン＝ボイ＝チャウ</span></label>が独立と立憲君主政樹立を目指し、日本へ留学生を送る<label class="kw-wrap"><input type="checkbox" class="kw-chk"><span class="kw">ドンズー（東遊）運動</span></label>を展開。</div>
          </div>
          <div class="d-box effect">
            <div class="d-label">🟢 結果・影響（何につながったか）</div>
            <div>インド国民会議派の4綱領採択や、中国の辛亥革命、ベトナム光復会の結成へと発展した。</div>
            <div class="chips"><a href="#row-e20" class="chip" onclick="jumpToEvent('e20'); return false;">➡ 1906年 イラン立憲革命／インド国民会議カルカッタ大会</a><a href="#row-e26" class="chip" onclick="jumpToEvent('e26'); return false;">➡ 1911年 辛亥革命（武昌蜂起）／日本の関税自主権回復</a></div>
          </div>
          <div class="d-box people">
            <div class="d-label">👤 関係した人物・勢力</div>
            <ul class="p-ul"><li>孫文（中国同盟会総理）</li><li>宮崎滔天・梅屋庄吉（孫文を支援した日本人）</li><li>ファン＝ボイ＝チャウ（ドンズー運動指導者）</li><li>カーゾン（ベンガル分割令を出したインド総督）</li></ul>
          </div>
        </div>
        </div>
            </details>
          </td>
          <td class="td-place">インド／日本（東京）／ベトナム</td>
        </tr>
        

        <tr class="ev-row" id="row-e20" data-cat="asia">
          <td class="td-year">
            <details class="cell-details year-details">
              <summary class="year-sum"><span class="yr-kw">1906年</span></summary>
              <div class="pop-panel year-panel"><div class="around-title">📅 「1906年」前後の出来事</div><div class="around-list"><a href="#row-e18" class="around-item" onclick="jumpToEvent('e18'); return false;"><span class="rel-badge">2つ前</span><span class="around-yr">1904〜05年</span><span>日露戦争とポーツマス条約</span></a><a href="#row-e19" class="around-item" onclick="jumpToEvent('e19'); return false;"><span class="rel-badge">1つ前</span><span class="around-yr">1905年</span><span>ベンガル分割令／中国同盟会結成／ドンズー運動</span></a><a href="#row-e20" class="around-item is-cur" onclick="jumpToEvent('e20'); return false;"><span class="rel-badge">選択中</span><span class="around-yr">1906年</span><span>イラン立憲革命／インド国民会議カルカッタ大会</span></a><a href="#row-e21" class="around-item" onclick="jumpToEvent('e21'); return false;"><span class="rel-badge">1つ後</span><span class="around-yr">1907年</span><span>英露協商（三国協商の成立）／第1回日露協約</span></a><a href="#row-e22" class="around-item" onclick="jumpToEvent('e22'); return false;"><span class="rel-badge">2つ後</span><span class="around-yr">1908年</span><span>青年トルコ人革命とボスニア・ヘルツェゴヴィナ併合</span></a></div></div>
            </details>
          </td>
          <td class="td-event">
            <details class="cell-details event-details">
              <summary class="event-sum">
                <span class="ev-tag b-asia">アジアの民族運動</span>
                <span class="ev-name">イラン立憲革命／インド国民会議カルカッタ大会</span>
              </summary>
              <div class="pop-panel event-panel">
        <div class="detail-stack">
          <div class="d-box cause">
            <div class="d-label">🟡 原因・背景（なぜ起きたか）</div>
            <div>イラン（カージャール朝）の専制と外国資本従属への反発、およびインドでのベンガル分割令への激しい抗議運動が背景にある。</div>
            <div class="chips"><a href="#row-e18" class="chip" onclick="jumpToEvent('e18'); return false;">⬅ 1904〜05年 日露戦争とポーツマス条約</a><a href="#row-e19" class="chip" onclick="jumpToEvent('e19'); return false;">⬅ 1905年 ベンガル分割令／中国同盟会結成／ドンズー運動</a></div>
          </div>
          <div class="d-box content">
            <div class="d-label">🔵 出来事の内容</div>
            <div>①イラン：ウラマー（イスラーム知識人）や商工業者が抗議行動を激化させ、憲法制定と議会開設を実現（<label class="kw-wrap"><input type="checkbox" class="kw-chk"><span class="kw">イラン立憲革命</span></label>）。②インド：国民会議派が4綱領（<label class="kw-wrap"><input type="checkbox" class="kw-chk"><span class="kw">スワデーシ〔国産品愛用〕・スワラージ〔自治獲得〕・英貨排斥・民族教育</span></label>）を採択。同年、親英的な<label class="kw-wrap"><input type="checkbox" class="kw-chk"><span class="kw">全インド＝ムスリム連盟</span></label>が結成され民族運動が分裂した。</div>
          </div>
          <div class="d-box effect">
            <div class="d-label">🟢 結果・影響（何につながったか）</div>
            <div>アジア各地で憲法制定や自治・独立を求める動きが連鎖したが、イギリス・ロシアは英露協商を結んでイランの立憲運動を抑え込んだ。</div>
            <div class="chips"><a href="#row-e21" class="chip" onclick="jumpToEvent('e21'); return false;">➡ 1907年 英露協商（三国協商の成立）／第1回日露協約</a></div>
          </div>
          <div class="d-box people">
            <div class="d-label">👤 関係した人物・勢力</div>
            <ul class="p-ul"><li>ウラマー（イランのイスラーム知識人）</li><li>ティラク（インド国民会議派急進派）</li></ul>
          </div>
        </div>
        </div>
            </details>
          </td>
          <td class="td-place">イラン／インド（カルカッタ）</td>
        </tr>
        

        <tr class="ev-row" id="row-e21" data-cat="eu">
          <td class="td-year">
            <details class="cell-details year-details">
              <summary class="year-sum"><span class="yr-kw">1907年</span></summary>
              <div class="pop-panel year-panel"><div class="around-title">📅 「1907年」前後の出来事</div><div class="around-list"><a href="#row-e19" class="around-item" onclick="jumpToEvent('e19'); return false;"><span class="rel-badge">2つ前</span><span class="around-yr">1905年</span><span>ベンガル分割令／中国同盟会結成／ドンズー運動</span></a><a href="#row-e20" class="around-item" onclick="jumpToEvent('e20'); return false;"><span class="rel-badge">1つ前</span><span class="around-yr">1906年</span><span>イラン立憲革命／インド国民会議カルカッタ大会</span></a><a href="#row-e21" class="around-item is-cur" onclick="jumpToEvent('e21'); return false;"><span class="rel-badge">選択中</span><span class="around-yr">1907年</span><span>英露協商（三国協商の成立）／第1回日露協約</span></a><a href="#row-e22" class="around-item" onclick="jumpToEvent('e22'); return false;"><span class="rel-badge">1つ後</span><span class="around-yr">1908年</span><span>青年トルコ人革命とボスニア・ヘルツェゴヴィナ併合</span></a><a href="#row-e23" class="around-item" onclick="jumpToEvent('e23'); return false;"><span class="rel-badge">2つ後</span><span class="around-yr">1908年</span><span>戊申詔書の発布と地方改良運動</span></a></div></div>
            </details>
          </td>
          <td class="td-event">
            <details class="cell-details event-details">
              <summary class="event-sum">
                <span class="ev-tag b-eu">欧州・国際関係</span>
                <span class="ev-name">英露協商（三国協商の成立）／第1回日露協約</span>
              </summary>
              <div class="pop-panel event-panel">
        <div class="detail-stack">
          <div class="d-box cause">
            <div class="d-label">🟡 原因・背景（なぜ起きたか）</div>
            <div>ドイツのバグダード鉄道計画（3B政策）や海軍増強に対抗するため、イギリスとロシアがアジアでの対立を解消する必要があった。</div>
            <div class="chips"><a href="#row-e3" class="chip" onclick="jumpToEvent('e3'); return false;">⬅ 1882年 三国同盟の成立</a><a href="#row-e7" class="chip" onclick="jumpToEvent('e7'); return false;">⬅ 1890年 ビスマルク辞職と「世界政策」への転換</a><a href="#row-e17" class="chip" onclick="jumpToEvent('e17'); return false;">⬅ 1904年 英仏協商の締結</a><a href="#row-e18" class="chip" onclick="jumpToEvent('e18'); return false;">⬅ 1904〜05年 日露戦争とポーツマス条約</a><a href="#row-e20" class="chip" onclick="jumpToEvent('e20'); return false;">⬅ 1906年 イラン立憲革命／インド国民会議カルカッタ大会</a></div>
          </div>
          <div class="d-box content">
            <div class="d-label">🔵 出来事の内容</div>
            <div>①イギリスとロシアがイラン・アフガニスタン・チベットの勢力範囲を画定する<label class="kw-wrap"><input type="checkbox" class="kw-chk"><span class="kw">英露協商</span></label>を締結。これにより英仏露の<label class="kw-wrap"><input type="checkbox" class="kw-chk"><span class="kw">三国協商</span></label>が成立し、三国同盟（独・墺・伊）と対峙する二大陣営が完成した。②日本とロシアが満洲の勢力圏を確認する<label class="kw-wrap"><input type="checkbox" class="kw-chk"><span class="kw">日露協約</span></label>（1907〜16年に計4回）を開始し、満洲進出を狙う<label class="kw-wrap"><input type="checkbox" class="kw-chk"><span class="kw">アメリカ</span></label>と対立した。</div>
          </div>
          <div class="d-box effect">
            <div class="d-label">🟢 結果・影響（何につながったか）</div>
            <div>ヨーロッパ列強が二大ブロックに固定化されたことで、翌年のバルカン危機以降、局地紛争が世界大戦へ直結する構造ができた。</div>
            <div class="chips"><a href="#row-e22" class="chip" onclick="jumpToEvent('e22'); return false;">➡ 1908年 青年トルコ人革命とボスニア・ヘルツェゴヴィナ併合</a><a href="#row-e28" class="chip" onclick="jumpToEvent('e28'); return false;">➡ 1912〜13年 第1次・第2次バルカン戦争</a><a href="#row-e29" class="chip" onclick="jumpToEvent('e29'); return false;">➡ 1914年6〜8月 サライェヴォ事件と第一次世界大戦の勃発</a></div>
          </div>
          <div class="d-box people">
            <div class="d-label">👤 関係した人物・勢力</div>
            <ul class="p-ul"><li>イズヴォリスキー（ロシア外相）</li><li>グレイ（イギリス外相）</li></ul>
          </div>
        </div>
        </div>
            </details>
          </td>
          <td class="td-place">イギリス・ロシア／日本・ロシア</td>
        </tr>
        

        <tr class="ev-row" id="row-e22" data-cat="eu">
          <td class="td-year">
            <details class="cell-details year-details">
              <summary class="year-sum"><span class="yr-kw">1908年</span></summary>
              <div class="pop-panel year-panel"><div class="around-title">📅 「1908年」前後の出来事</div><div class="around-list"><a href="#row-e20" class="around-item" onclick="jumpToEvent('e20'); return false;"><span class="rel-badge">2つ前</span><span class="around-yr">1906年</span><span>イラン立憲革命／インド国民会議カルカッタ大会</span></a><a href="#row-e21" class="around-item" onclick="jumpToEvent('e21'); return false;"><span class="rel-badge">1つ前</span><span class="around-yr">1907年</span><span>英露協商（三国協商の成立）／第1回日露協約</span></a><a href="#row-e22" class="around-item is-cur" onclick="jumpToEvent('e22'); return false;"><span class="rel-badge">選択中</span><span class="around-yr">1908年</span><span>青年トルコ人革命とボスニア・ヘルツェゴヴィナ併合</span></a><a href="#row-e23" class="around-item" onclick="jumpToEvent('e23'); return false;"><span class="rel-badge">1つ後</span><span class="around-yr">1908年</span><span>戊申詔書の発布と地方改良運動</span></a><a href="#row-e24" class="around-item" onclick="jumpToEvent('e24'); return false;"><span class="rel-badge">2つ後</span><span class="around-yr">1910年</span><span>韓国併合と朝鮮総督府の設置</span></a></div></div>
            </details>
          </td>
          <td class="td-event">
            <details class="cell-details event-details">
              <summary class="event-sum">
                <span class="ev-tag b-eu">バルカン・アジア</span>
                <span class="ev-name">青年トルコ人革命とボスニア・ヘルツェゴヴィナ併合</span>
              </summary>
              <div class="pop-panel event-panel">
        <div class="detail-stack">
          <div class="d-box cause">
            <div class="d-label">🟡 原因・背景（なぜ起きたか）</div>
            <div>オスマン帝国でのアブデュルハミト2世による専制政治とミドハト憲法停止に対する知識人・軍人の反発。</div>
            <div class="chips"><a href="#row-e21" class="chip" onclick="jumpToEvent('e21'); return false;">⬅ 1907年 英露協商（三国協商の成立）／第1回日露協約</a></div>
          </div>
          <div class="d-box content">
            <div class="d-label">🔵 出来事の内容</div>
            <div>1908年に<label class="kw-wrap"><input type="checkbox" class="kw-chk"><span class="kw">青年トルコ人革命</span></label>が勃発し、憲法復活と議会再開（立憲政）を実現した。この混乱に乗じてオーストリア＝ハンガリー帝国が<label class="kw-wrap"><input type="checkbox" class="kw-chk"><span class="kw">ボスニア・ヘルツェゴヴィナ</span></label>を併合したため、スラヴ系住民が多い同地の併合を望んでいたセルビアやロシア（<label class="kw-wrap"><input type="checkbox" class="kw-chk"><span class="kw">パン＝スラヴ主義</span></label>）と、ドイツ・オーストリア（<label class="kw-wrap"><input type="checkbox" class="kw-chk"><span class="kw">パン＝ゲルマン主義</span></label>）の対立が一気に激化した。</div>
          </div>
          <div class="d-box effect">
            <div class="d-label">🟢 結果・影響（何につながったか）</div>
            <div>バルカン半島が列強の利害が衝突する「ヨーロッパの導火線」となり、バルカン戦争とサライェヴォ事件へ直結した。</div>
            <div class="chips"><a href="#row-e28" class="chip" onclick="jumpToEvent('e28'); return false;">➡ 1912〜13年 第1次・第2次バルカン戦争</a><a href="#row-e29" class="chip" onclick="jumpToEvent('e29'); return false;">➡ 1914年6〜8月 サライェヴォ事件と第一次世界大戦の勃発</a></div>
          </div>
          <div class="d-box people">
            <div class="d-label">👤 関係した人物・勢力</div>
            <ul class="p-ul"><li>アブデュルハミト2世（オスマン帝国皇帝）</li><li>青年トルコ人（立憲派将校・知識人）</li></ul>
          </div>
        </div>
        </div>
            </details>
          </td>
          <td class="td-place">オスマン帝国／ボスニア・ヘルツェゴヴィナ</td>
        </tr>
        

        <tr class="ev-row" id="row-e23" data-cat="jp">
          <td class="td-year">
            <details class="cell-details year-details">
              <summary class="year-sum"><span class="yr-kw">1908年</span></summary>
              <div class="pop-panel year-panel"><div class="around-title">📅 「1908年」前後の出来事</div><div class="around-list"><a href="#row-e21" class="around-item" onclick="jumpToEvent('e21'); return false;"><span class="rel-badge">2つ前</span><span class="around-yr">1907年</span><span>英露協商（三国協商の成立）／第1回日露協約</span></a><a href="#row-e22" class="around-item" onclick="jumpToEvent('e22'); return false;"><span class="rel-badge">1つ前</span><span class="around-yr">1908年</span><span>青年トルコ人革命とボスニア・ヘルツェゴヴィナ併合</span></a><a href="#row-e23" class="around-item is-cur" onclick="jumpToEvent('e23'); return false;"><span class="rel-badge">選択中</span><span class="around-yr">1908年</span><span>戊申詔書の発布と地方改良運動</span></a><a href="#row-e24" class="around-item" onclick="jumpToEvent('e24'); return false;"><span class="rel-badge">1つ後</span><span class="around-yr">1910年</span><span>韓国併合と朝鮮総督府の設置</span></a><a href="#row-e25" class="around-item" onclick="jumpToEvent('e25'); return false;"><span class="rel-badge">2つ後</span><span class="around-yr">1910年</span><span>大逆事件（「冬の時代」の始まり）</span></a></div></div>
            </details>
          </td>
          <td class="td-event">
            <details class="cell-details event-details">
              <summary class="event-sum">
                <span class="ev-tag b-jp">日本の社会問題</span>
                <span class="ev-name">戊申詔書の発布と地方改良運動</span>
              </summary>
              <div class="pop-panel event-panel">
        <div class="detail-stack">
          <div class="d-box cause">
            <div class="d-label">🟡 原因・背景（なぜ起きたか）</div>
            <div>日露戦争後の重税や、地主が高額の小作料を徴収する寄生地主制の拡大により、農村が深刻に疲弊した。</div>
            <div class="chips"><a href="#row-e6" class="chip" onclick="jumpToEvent('e6'); return false;">⬅ 1889年 東海道線の全通</a><a href="#row-e18" class="chip" onclick="jumpToEvent('e18'); return false;">⬅ 1904〜05年 日露戦争とポーツマス条約</a></div>
          </div>
          <div class="d-box content">
            <div class="d-label">🔵 出来事の内容</div>
            <div>内務省が町村財政や農村の立て直しを目指して模範村の指定などを行う<label class="kw-wrap"><input type="checkbox" class="kw-chk"><span class="kw">地方改良運動</span></label>を展開。あわせて天皇の名のもとに個人主義や快楽追求を戒め、質素倹約・勤労と国民の団結を促す<label class="kw-wrap"><input type="checkbox" class="kw-chk"><span class="kw">戊申詔書</span></label>が発布された。</div>
          </div>
          <div class="d-box effect">
            <div class="d-label">🟢 結果・影響（何につながったか）</div>
            <div>天皇制国家のもとへの国民統合が強化される一方、社会主義思想への警戒と弾圧も強まっていった。</div>
            <div class="chips"><a href="#row-e25" class="chip" onclick="jumpToEvent('e25'); return false;">➡ 1910年 大逆事件（「冬の時代」の始まり）</a></div>
          </div>
          <div class="d-box people">
            <div class="d-label">👤 関係した人物・勢力</div>
            <ul class="p-ul"><li>桂太郎（第2次桂内閣首相）</li><li>内務省の官僚・地方有力者</li></ul>
          </div>
        </div>
        </div>
            </details>
          </td>
          <td class="td-place">日本</td>
        </tr>
        

        <tr class="ev-row" id="row-e24" data-cat="asia">
          <td class="td-year">
            <details class="cell-details year-details">
              <summary class="year-sum"><span class="yr-kw">1910年</span></summary>
              <div class="pop-panel year-panel"><div class="around-title">📅 「1910年」前後の出来事</div><div class="around-list"><a href="#row-e22" class="around-item" onclick="jumpToEvent('e22'); return false;"><span class="rel-badge">2つ前</span><span class="around-yr">1908年</span><span>青年トルコ人革命とボスニア・ヘルツェゴヴィナ併合</span></a><a href="#row-e23" class="around-item" onclick="jumpToEvent('e23'); return false;"><span class="rel-badge">1つ前</span><span class="around-yr">1908年</span><span>戊申詔書の発布と地方改良運動</span></a><a href="#row-e24" class="around-item is-cur" onclick="jumpToEvent('e24'); return false;"><span class="rel-badge">選択中</span><span class="around-yr">1910年</span><span>韓国併合と朝鮮総督府の設置</span></a><a href="#row-e25" class="around-item" onclick="jumpToEvent('e25'); return false;"><span class="rel-badge">1つ後</span><span class="around-yr">1910年</span><span>大逆事件（「冬の時代」の始まり）</span></a><a href="#row-e26" class="around-item" onclick="jumpToEvent('e26'); return false;"><span class="rel-badge">2つ後</span><span class="around-yr">1911年</span><span>辛亥革命（武昌蜂起）／日本の関税自主権回復</span></a></div></div>
            </details>
          </td>
          <td class="td-event">
            <details class="cell-details event-details">
              <summary class="event-sum">
                <span class="ev-tag b-asia">日本の植民地支配</span>
                <span class="ev-name">韓国併合と朝鮮総督府の設置</span>
              </summary>
              <div class="pop-panel event-panel">
        <div class="detail-stack">
          <div class="d-box cause">
            <div class="d-label">🟡 原因・背景（なぜ起きたか）</div>
            <div>日露戦争中から3次にわたる日韓協約によって韓国の外交権・内政権を奪い保護国化していたが、韓国民衆の抵抗が続いていた。</div>
            <div class="chips"><a href="#row-e18" class="chip" onclick="jumpToEvent('e18'); return false;">⬅ 1904〜05年 日露戦争とポーツマス条約</a></div>
          </div>
          <div class="d-box content">
            <div class="d-label">🔵 出来事の内容</div>
            <div>韓国軍の解散や伊藤博文暗殺事件などを経て、民衆の激しい武装抵抗（<label class="kw-wrap"><input type="checkbox" class="kw-chk"><span class="kw">義兵闘争／義兵運動</span></label>）を鎮圧し、1910年に韓国併合を強行した。<label class="kw-wrap"><input type="checkbox" class="kw-chk"><span class="kw">朝鮮総督府</span></label>を設置して武断統治を行い、東洋拓殖会社による<label class="kw-wrap"><input type="checkbox" class="kw-chk"><span class="kw">土地調査事業</span></label>を実施した結果、近代的所有権を証明できない朝鮮人小作人が従来の耕作権などの諸権利と土地を失い、日本人地主に土地が集中した。</div>
          </div>
          <div class="d-box effect">
            <div class="d-label">🟢 結果・影響（何につながったか）</div>
            <div>朝鮮は日本の植民地となり、多くの朝鮮人農民が土地を奪われて満洲や日本本土へ移住することになった。</div>
            
          </div>
          <div class="d-box people">
            <div class="d-label">👤 関係した人物・勢力</div>
            <ul class="p-ul"><li>伊藤博文（初代韓国統監・1909年暗殺）</li><li>安重根（伊藤博文を暗殺した独立運動家）</li><li>寺内正毅（初代朝鮮総督）</li></ul>
          </div>
        </div>
        </div>
            </details>
          </td>
          <td class="td-place">朝鮮（京城）</td>
        </tr>
        

        <tr class="ev-row" id="row-e25" data-cat="jp">
          <td class="td-year">
            <details class="cell-details year-details">
              <summary class="year-sum"><span class="yr-kw">1910年</span></summary>
              <div class="pop-panel year-panel"><div class="around-title">📅 「1910年」前後の出来事</div><div class="around-list"><a href="#row-e23" class="around-item" onclick="jumpToEvent('e23'); return false;"><span class="rel-badge">2つ前</span><span class="around-yr">1908年</span><span>戊申詔書の発布と地方改良運動</span></a><a href="#row-e24" class="around-item" onclick="jumpToEvent('e24'); return false;"><span class="rel-badge">1つ前</span><span class="around-yr">1910年</span><span>韓国併合と朝鮮総督府の設置</span></a><a href="#row-e25" class="around-item is-cur" onclick="jumpToEvent('e25'); return false;"><span class="rel-badge">選択中</span><span class="around-yr">1910年</span><span>大逆事件（「冬の時代」の始まり）</span></a><a href="#row-e26" class="around-item" onclick="jumpToEvent('e26'); return false;"><span class="rel-badge">1つ後</span><span class="around-yr">1911年</span><span>辛亥革命（武昌蜂起）／日本の関税自主権回復</span></a><a href="#row-e27" class="around-item" onclick="jumpToEvent('e27'); return false;"><span class="rel-badge">2つ後</span><span class="around-yr">1912年</span><span>中華民国の成立と袁世凱の権力掌握</span></a></div></div>
            </details>
          </td>
          <td class="td-event">
            <details class="cell-details event-details">
              <summary class="event-sum">
                <span class="ev-tag b-jp">日本の社会問題</span>
                <span class="ev-name">大逆事件（「冬の時代」の始まり）</span>
              </summary>
              <div class="pop-panel event-panel">
        <div class="detail-stack">
          <div class="d-box cause">
            <div class="d-label">🟡 原因・背景（なぜ起きたか）</div>
            <div>資本主義の矛盾を批判する社会主義思想が民主主義にも通じる広がりを見せ、政府が体制への脅威とみなした。</div>
            <div class="chips"><a href="#row-e9" class="chip" onclick="jumpToEvent('e9'); return false;">⬅ 1890年代〜 足尾銅山鉱毒事件と公害反対運動</a><a href="#row-e15" class="chip" onclick="jumpToEvent('e15'); return false;">⬅ 1901年 官営八幡製鉄所の操業開始／社会民主党の結成</a><a href="#row-e23" class="chip" onclick="jumpToEvent('e23'); return false;">⬅ 1908年 戊申詔書の発布と地方改良運動</a></div>
          </div>
          <div class="d-box content">
            <div class="d-label">🔵 出来事の内容</div>
            <div>明治天皇の暗殺を企てたとして全国の社会主義者数百名が検挙され、24名に死刑判決が下り、<label class="kw-wrap"><input type="checkbox" class="kw-chk"><span class="kw">幸徳秋水</span></label>や管野スガら12名に死刑が執行された（多くが冤罪であったとされる）。</div>
          </div>
          <div class="d-box effect">
            <div class="d-label">🟢 結果・影響（何につながったか）</div>
            <div>政府による厳しい言論・思想弾圧が続き、日本の社会主義運動は「<label class="kw-wrap"><input type="checkbox" class="kw-chk"><span class="kw">冬の時代</span></label>」と呼ばれる停滞期に入った。</div>
            
          </div>
          <div class="d-box people">
            <div class="d-label">👤 関係した人物・勢力</div>
            <ul class="p-ul"><li>幸徳秋水（死刑執行された社会主義者）</li><li>管野スガ（死刑執行された女性運動家）</li><li>桂太郎（第2次桂内閣首相）</li></ul>
          </div>
        </div>
        </div>
            </details>
          </td>
          <td class="td-place">日本</td>
        </tr>
        

        <tr class="ev-row" id="row-e26" data-cat="asia">
          <td class="td-year">
            <details class="cell-details year-details">
              <summary class="year-sum"><span class="yr-kw">1911年</span></summary>
              <div class="pop-panel year-panel"><div class="around-title">📅 「1911年」前後の出来事</div><div class="around-list"><a href="#row-e24" class="around-item" onclick="jumpToEvent('e24'); return false;"><span class="rel-badge">2つ前</span><span class="around-yr">1910年</span><span>韓国併合と朝鮮総督府の設置</span></a><a href="#row-e25" class="around-item" onclick="jumpToEvent('e25'); return false;"><span class="rel-badge">1つ前</span><span class="around-yr">1910年</span><span>大逆事件（「冬の時代」の始まり）</span></a><a href="#row-e26" class="around-item is-cur" onclick="jumpToEvent('e26'); return false;"><span class="rel-badge">選択中</span><span class="around-yr">1911年</span><span>辛亥革命（武昌蜂起）／日本の関税自主権回復</span></a><a href="#row-e27" class="around-item" onclick="jumpToEvent('e27'); return false;"><span class="rel-badge">1つ後</span><span class="around-yr">1912年</span><span>中華民国の成立と袁世凱の権力掌握</span></a><a href="#row-e28" class="around-item" onclick="jumpToEvent('e28'); return false;"><span class="rel-badge">2つ後</span><span class="around-yr">1912〜13年</span><span>第1次・第2次バルカン戦争</span></a></div></div>
            </details>
          </td>
          <td class="td-event">
            <details class="cell-details event-details">
              <summary class="event-sum">
                <span class="ev-tag b-asia">アジアの革命・運動</span>
                <span class="ev-name">辛亥革命（武昌蜂起）／日本の関税自主権回復</span>
              </summary>
              <div class="pop-panel event-panel">
        <div class="detail-stack">
          <div class="d-box cause">
            <div class="d-label">🟡 原因・背景（なぜ起きたか）</div>
            <div>清朝が憲法大綱を発布する一方、1911年に幹線鉄道の国有化と外国資本による鉄道敷設を計画したことで、民族資本家や地方有力者が猛反発した。</div>
            <div class="chips"><a href="#row-e14" class="chip" onclick="jumpToEvent('e14'); return false;">⬅ 1900〜01年 義和団戦争と北京議定書の調印</a><a href="#row-e19" class="chip" onclick="jumpToEvent('e19'); return false;">⬅ 1905年 ベンガル分割令／中国同盟会結成／ドンズー運動</a></div>
          </div>
          <div class="d-box content">
            <div class="d-label">🔵 出来事の内容</div>
            <div>①中国同盟会の影響を受けた新軍が1911年10月に<label class="kw-wrap"><input type="checkbox" class="kw-chk"><span class="kw">武昌蜂起</span></label>を起こし、各省が相次いで独立を宣言（<label class="kw-wrap"><input type="checkbox" class="kw-chk"><span class="kw">辛亥革命</span></label>）。②日本は日露戦争を経て「一等国」の評価を得て、<label class="kw-wrap"><input type="checkbox" class="kw-chk"><span class="kw">関税自主権</span></label>を完全回復し幕末以来の不平等条約改正を達成（日露後には三井・三菱・住友・安田の四大<label class="kw-wrap"><input type="checkbox" class="kw-chk"><span class="kw">財閥</span></label>が経済を支配）。③インドネシアで独立と社会主義を掲げる<label class="kw-wrap"><input type="checkbox" class="kw-chk"><span class="kw">サレカット＝イスラム</span></label>結成。</div>
          </div>
          <div class="d-box effect">
            <div class="d-label">🟢 結果・影響（何につながったか）</div>
            <div>翌1912年1月の中華民国建国と清朝滅亡（宣統帝の退位）へとつながった。</div>
            <div class="chips"><a href="#row-e27" class="chip" onclick="jumpToEvent('e27'); return false;">➡ 1912年 中華民国の成立と袁世凱の権力掌握</a></div>
          </div>
          <div class="d-box people">
            <div class="d-label">👤 関係した人物・勢力</div>
            <ul class="p-ul"><li>孫文（中国同盟会総理）</li><li>小村寿太郎（関税自主権回復を実現した外相）</li></ul>
          </div>
        </div>
        </div>
            </details>
          </td>
          <td class="td-place">清（武昌）／日本／インドネシア</td>
        </tr>
        

        <tr class="ev-row" id="row-e27" data-cat="asia">
          <td class="td-year">
            <details class="cell-details year-details">
              <summary class="year-sum"><span class="yr-kw">1912年</span></summary>
              <div class="pop-panel year-panel"><div class="around-title">📅 「1912年」前後の出来事</div><div class="around-list"><a href="#row-e25" class="around-item" onclick="jumpToEvent('e25'); return false;"><span class="rel-badge">2つ前</span><span class="around-yr">1910年</span><span>大逆事件（「冬の時代」の始まり）</span></a><a href="#row-e26" class="around-item" onclick="jumpToEvent('e26'); return false;"><span class="rel-badge">1つ前</span><span class="around-yr">1911年</span><span>辛亥革命（武昌蜂起）／日本の関税自主権回復</span></a><a href="#row-e27" class="around-item is-cur" onclick="jumpToEvent('e27'); return false;"><span class="rel-badge">選択中</span><span class="around-yr">1912年</span><span>中華民国の成立と袁世凱の権力掌握</span></a><a href="#row-e28" class="around-item" onclick="jumpToEvent('e28'); return false;"><span class="rel-badge">1つ後</span><span class="around-yr">1912〜13年</span><span>第1次・第2次バルカン戦争</span></a><a href="#row-e29" class="around-item" onclick="jumpToEvent('e29'); return false;"><span class="rel-badge">2つ後</span><span class="around-yr">1914年6〜8月</span><span>サライェヴォ事件と第一次世界大戦の勃発</span></a></div></div>
            </details>
          </td>
          <td class="td-event">
            <details class="cell-details event-details">
              <summary class="event-sum">
                <span class="ev-tag b-asia">中国革命</span>
                <span class="ev-name">中華民国の成立と袁世凱の権力掌握</span>
              </summary>
              <div class="pop-panel event-panel">
        <div class="detail-stack">
          <div class="d-box cause">
            <div class="d-label">🟡 原因・背景（なぜ起きたか）</div>
            <div>辛亥革命の拡大により清朝が統治能力を失ったが、革命派の軍事力は弱く、清朝最大の軍事力を持つ袁世凱との妥協が必要だった。</div>
            <div class="chips"><a href="#row-e26" class="chip" onclick="jumpToEvent('e26'); return false;">⬅ 1911年 辛亥革命（武昌蜂起）／日本の関税自主権回復</a></div>
          </div>
          <div class="d-box content">
            <div class="d-label">🔵 出来事の内容</div>
            <div>1912年1月、<label class="kw-wrap"><input type="checkbox" class="kw-chk"><span class="kw">孫文</span></label>を臨時大総統とし「五族共和」を掲げるアジア初の共和国<label class="kw-wrap"><input type="checkbox" class="kw-chk"><span class="kw">中華民国</span></label>が建国。しかし清朝の実力者<label class="kw-wrap"><input type="checkbox" class="kw-chk"><span class="kw">袁世凱</span></label>が宣統帝（溥儀）の退位と共和政維持を条件に孫文から臨時大総統職を奪取した。袁世凱は独裁を強め1915年に帝政復活を企てたが反対運動に遭い翌年病死した。</div>
          </div>
          <div class="d-box effect">
            <div class="d-label">🟢 結果・影響（何につながったか）</div>
            <div>袁世凱の死後、中央の求心力が失われて各地に軍事指導者による地方政権（<label class="kw-wrap"><input type="checkbox" class="kw-chk"><span class="kw">軍閥</span></label>）が乱立し、中国は分裂状態の混乱に陥った。</div>
            <div class="chips"><a href="#row-e30" class="chip" onclick="jumpToEvent('e30'); return false;">➡ 1915年 二十一か条の要求／イタリアの協商国側参戦</a></div>
          </div>
          <div class="d-box people">
            <div class="d-label">👤 関係した人物・勢力</div>
            <ul class="p-ul"><li>孫文（初代臨時大総統）</li><li>袁世凱（第2代臨時大総統・のちに帝政を企図）</li><li>宣統帝・溥儀（清朝最後の皇帝）</li></ul>
          </div>
        </div>
        </div>
            </details>
          </td>
          <td class="td-place">中国（南京・北京）</td>
        </tr>
        

        <tr class="ev-row" id="row-e28" data-cat="eu">
          <td class="td-year">
            <details class="cell-details year-details">
              <summary class="year-sum"><span class="yr-kw">1912〜13年</span></summary>
              <div class="pop-panel year-panel"><div class="around-title">📅 「1912〜13年」前後の出来事</div><div class="around-list"><a href="#row-e26" class="around-item" onclick="jumpToEvent('e26'); return false;"><span class="rel-badge">2つ前</span><span class="around-yr">1911年</span><span>辛亥革命（武昌蜂起）／日本の関税自主権回復</span></a><a href="#row-e27" class="around-item" onclick="jumpToEvent('e27'); return false;"><span class="rel-badge">1つ前</span><span class="around-yr">1912年</span><span>中華民国の成立と袁世凱の権力掌握</span></a><a href="#row-e28" class="around-item is-cur" onclick="jumpToEvent('e28'); return false;"><span class="rel-badge">選択中</span><span class="around-yr">1912〜13年</span><span>第1次・第2次バルカン戦争</span></a><a href="#row-e29" class="around-item" onclick="jumpToEvent('e29'); return false;"><span class="rel-badge">1つ後</span><span class="around-yr">1914年6〜8月</span><span>サライェヴォ事件と第一次世界大戦の勃発</span></a><a href="#row-e30" class="around-item" onclick="jumpToEvent('e30'); return false;"><span class="rel-badge">2つ後</span><span class="around-yr">1915年</span><span>二十一か条の要求／イタリアの協商国側参戦</span></a></div></div>
            </details>
          </td>
          <td class="td-event">
            <details class="cell-details event-details">
              <summary class="event-sum">
                <span class="ev-tag b-eu">バルカン危機</span>
                <span class="ev-name">第1次・第2次バルカン戦争</span>
              </summary>
              <div class="pop-panel event-panel">
        <div class="detail-stack">
          <div class="d-box cause">
            <div class="d-label">🟡 原因・背景（なぜ起きたか）</div>
            <div>オスマン帝国の衰退とイタリア＝トルコ戦争（1911〜12年）でのオスマン敗北を見て、バルカン諸国が領土拡大の好機ととらえた。</div>
            <div class="chips"><a href="#row-e21" class="chip" onclick="jumpToEvent('e21'); return false;">⬅ 1907年 英露協商（三国協商の成立）／第1回日露協約</a><a href="#row-e22" class="chip" onclick="jumpToEvent('e22'); return false;">⬅ 1908年 青年トルコ人革命とボスニア・ヘルツェゴヴィナ併合</a></div>
          </div>
          <div class="d-box content">
            <div class="d-label">🔵 出来事の内容</div>
            <div>1912年、ロシアの仲介でセルビア・ブルガリア・モンテネグロ・ギリシアの4か国が<label class="kw-wrap"><input type="checkbox" class="kw-chk"><span class="kw">バルカン同盟</span></label>を結成し、第1次バルカン戦争でオスマン帝国に勝利してヨーロッパ領の大部分を奪取。しかし獲得領土の配分をめぐり1913年に<label class="kw-wrap"><input type="checkbox" class="kw-chk"><span class="kw">ブルガリア</span></label>と他の同盟諸国が対立して第2次バルカン戦争が発生。敗れたブルガリアはオスマン帝国とともにドイツ・オーストリア陣営に接近した。</div>
          </div>
          <div class="d-box effect">
            <div class="d-label">🟢 結果・影響（何につながったか）</div>
            <div>大セルビア主義を掲げるセルビアが勢力を拡大し、オーストリアとの対立が極限に達してサライェヴォ事件を引き起こした。</div>
            <div class="chips"><a href="#row-e29" class="chip" onclick="jumpToEvent('e29'); return false;">➡ 1914年6〜8月 サライェヴォ事件と第一次世界大戦の勃発</a></div>
          </div>
          <div class="d-box people">
            <div class="d-label">👤 関係した人物・勢力</div>
            <ul class="p-ul"><li>ロシア（バルカン同盟を仲介）</li><li>セルビア・ブルガリア・ギリシア・モンテネグロ</li></ul>
          </div>
        </div>
        </div>
            </details>
          </td>
          <td class="td-place">バルカン半島</td>
        </tr>
        

        <tr class="ev-row" id="row-e29" data-cat="ww1">
          <td class="td-year">
            <details class="cell-details year-details">
              <summary class="year-sum"><span class="yr-kw">1914年6〜8月</span></summary>
              <div class="pop-panel year-panel"><div class="around-title">📅 「1914年6〜8月」前後の出来事</div><div class="around-list"><a href="#row-e27" class="around-item" onclick="jumpToEvent('e27'); return false;"><span class="rel-badge">2つ前</span><span class="around-yr">1912年</span><span>中華民国の成立と袁世凱の権力掌握</span></a><a href="#row-e28" class="around-item" onclick="jumpToEvent('e28'); return false;"><span class="rel-badge">1つ前</span><span class="around-yr">1912〜13年</span><span>第1次・第2次バルカン戦争</span></a><a href="#row-e29" class="around-item is-cur" onclick="jumpToEvent('e29'); return false;"><span class="rel-badge">選択中</span><span class="around-yr">1914年6〜8月</span><span>サライェヴォ事件と第一次世界大戦の勃発</span></a><a href="#row-e30" class="around-item" onclick="jumpToEvent('e30'); return false;"><span class="rel-badge">1つ後</span><span class="around-yr">1915年</span><span>二十一か条の要求／イタリアの協商国側参戦</span></a><a href="#row-e31" class="around-item" onclick="jumpToEvent('e31'); return false;"><span class="rel-badge">2つ後</span><span class="around-yr">1914〜18年</span><span>塹壕戦の膠着と総力戦体制</span></a></div></div>
            </details>
          </td>
          <td class="td-event">
            <details class="cell-details event-details">
              <summary class="event-sum">
                <span class="ev-tag b-ww1">第一次世界大戦</span>
                <span class="ev-name">サライェヴォ事件と第一次世界大戦の勃発</span>
              </summary>
              <div class="pop-panel event-panel">
        <div class="detail-stack">
          <div class="d-box cause">
            <div class="d-label">🟡 原因・背景（なぜ起きたか）</div>
            <div>オーストリアのボスニア併合とバルカン戦争後のセルビア台頭により、パン＝スラヴ主義とパン＝ゲルマン主義の対立が爆発寸前だった。</div>
            <div class="chips"><a href="#row-e16" class="chip" onclick="jumpToEvent('e16'); return false;">⬅ 1902年 日英同盟の締結</a><a href="#row-e21" class="chip" onclick="jumpToEvent('e21'); return false;">⬅ 1907年 英露協商（三国協商の成立）／第1回日露協約</a><a href="#row-e22" class="chip" onclick="jumpToEvent('e22'); return false;">⬅ 1908年 青年トルコ人革命とボスニア・ヘルツェゴヴィナ併合</a><a href="#row-e28" class="chip" onclick="jumpToEvent('e28'); return false;">⬅ 1912〜13年 第1次・第2次バルカン戦争</a></div>
          </div>
          <div class="d-box content">
            <div class="d-label">🔵 出来事の内容</div>
            <div>1914年6月、ボスニアの州都サライェヴォを訪問したオーストリア皇位継承者夫妻がセルビア系青年に暗殺（<label class="kw-wrap"><input type="checkbox" class="kw-chk"><span class="kw">サライェヴォ事件</span></label>）。オーストリアのセルビア宣戦を機に、同盟国（独・墺・オスマン・ブルガリア）と協商国／連合国（露・仏・英・日など）の全面戦争（<label class="kw-wrap"><input type="checkbox" class="kw-chk"><span class="kw">第一次世界大戦</span></label>）へ拡大。日本は<label class="kw-wrap"><input type="checkbox" class="kw-chk"><span class="kw">日英同盟</span></label>を理由にドイツへ宣戦し、山東省<label class="kw-wrap"><input type="checkbox" class="kw-chk"><span class="kw">青島</span></label>や赤道以北のドイツ領南洋諸島を占領した。</div>
          </div>
          <div class="d-box effect">
            <div class="d-label">🟢 結果・影響（何につながったか）</div>
            <div>短期決戦の予想に反して西部戦線・東部戦線とも膠着し、史上初の総力戦へと突入した。</div>
            <div class="chips"><a href="#row-e30" class="chip" onclick="jumpToEvent('e30'); return false;">➡ 1915年 二十一か条の要求／イタリアの協商国側参戦</a><a href="#row-e31" class="chip" onclick="jumpToEvent('e31'); return false;">➡ 1914〜18年 塹壕戦の膠着と総力戦体制</a></div>
          </div>
          <div class="d-box people">
            <div class="d-label">👤 関係した人物・勢力</div>
            <ul class="p-ul"><li>フランツ＝フェルディナント（オーストリア皇位継承者夫妻）</li><li>プリンツィプ（セルビア系青年）</li><li>大隈重信（参戦時の日本の首相）</li></ul>
          </div>
        </div>
        </div>
            </details>
          </td>
          <td class="td-place">ボスニア（サライェヴォ）・ヨーロッパ全域</td>
        </tr>
        

        <tr class="ev-row" id="row-e30" data-cat="ww1">
          <td class="td-year">
            <details class="cell-details year-details">
              <summary class="year-sum"><span class="yr-kw">1915年</span></summary>
              <div class="pop-panel year-panel"><div class="around-title">📅 「1915年」前後の出来事</div><div class="around-list"><a href="#row-e28" class="around-item" onclick="jumpToEvent('e28'); return false;"><span class="rel-badge">2つ前</span><span class="around-yr">1912〜13年</span><span>第1次・第2次バルカン戦争</span></a><a href="#row-e29" class="around-item" onclick="jumpToEvent('e29'); return false;"><span class="rel-badge">1つ前</span><span class="around-yr">1914年6〜8月</span><span>サライェヴォ事件と第一次世界大戦の勃発</span></a><a href="#row-e30" class="around-item is-cur" onclick="jumpToEvent('e30'); return false;"><span class="rel-badge">選択中</span><span class="around-yr">1915年</span><span>二十一か条の要求／イタリアの協商国側参戦</span></a><a href="#row-e31" class="around-item" onclick="jumpToEvent('e31'); return false;"><span class="rel-badge">1つ後</span><span class="around-yr">1914〜18年</span><span>塹壕戦の膠着と総力戦体制</span></a><a href="#row-e32" class="around-item" onclick="jumpToEvent('e32'); return false;"><span class="rel-badge">2つ後</span><span class="around-yr">1917年</span><span>無制限潜水艦作戦とアメリカ参戦／石井・ランシング協定</span></a></div></div>
            </details>
          </td>
          <td class="td-event">
            <details class="cell-details event-details">
              <summary class="event-sum">
                <span class="ev-tag b-ww1">第一次世界大戦</span>
                <span class="ev-name">二十一か条の要求／イタリアの協商国側参戦</span>
              </summary>
              <div class="pop-panel event-panel">
        <div class="detail-stack">
          <div class="d-box cause">
            <div class="d-label">🟡 原因・背景（なぜ起きたか）</div>
            <div>ヨーロッパ列強が大戦に忙殺されてアジアへ介入できない状況を、日本が中国での権益拡大の好機ととらえた。</div>
            <div class="chips"><a href="#row-e3" class="chip" onclick="jumpToEvent('e3'); return false;">⬅ 1882年 三国同盟の成立</a><a href="#row-e27" class="chip" onclick="jumpToEvent('e27'); return false;">⬅ 1912年 中華民国の成立と袁世凱の権力掌握</a><a href="#row-e29" class="chip" onclick="jumpToEvent('e29'); return false;">⬅ 1914年6〜8月 サライェヴォ事件と第一次世界大戦の勃発</a></div>
          </div>
          <div class="d-box content">
            <div class="d-label">🔵 出来事の内容</div>
            <div>①第2次<label class="kw-wrap"><input type="checkbox" class="kw-chk"><span class="kw">大隈重信</span></label>内閣が<label class="kw-wrap"><input type="checkbox" class="kw-chk"><span class="kw">袁世凱</span></label>政権に対し、山東省のドイツ権益継承、旅順・大連の租借権と南満洲鉄道権益の99年間延長、政府への日本人顧問採用などを求める<label class="kw-wrap"><input type="checkbox" class="kw-chk"><span class="kw">二十一か条の要求</span></label>を突きつけ、最後通牒を経て大部分を受諾させた。②イタリアは領土拡大の密約（ロンドン秘密条約）を結び三国同盟から離脱して協商国側で参戦。</div>
          </div>
          <div class="d-box effect">
            <div class="d-label">🟢 結果・影響（何につながったか）</div>
            <div>中国の反日運動（のちの五・四運動）やアメリカの対日警戒を招き、1917年の石井・ランシング協定へとつながった。</div>
            <div class="chips"><a href="#row-e32" class="chip" onclick="jumpToEvent('e32'); return false;">➡ 1917年 無制限潜水艦作戦とアメリカ参戦／石井・ランシング協定</a></div>
          </div>
          <div class="d-box people">
            <div class="d-label">👤 関係した人物・勢力</div>
            <ul class="p-ul"><li>大隈重信（日本の首相）</li><li>加藤高明（二十一か条の要求を推進した外相）</li><li>袁世凱（中華民国大総統）</li></ul>
          </div>
        </div>
        </div>
            </details>
          </td>
          <td class="td-place">中国（北京）／イタリア</td>
        </tr>
        

        <tr class="ev-row" id="row-e31" data-cat="ww1">
          <td class="td-year">
            <details class="cell-details year-details">
              <summary class="year-sum"><span class="yr-kw">1914〜18年</span></summary>
              <div class="pop-panel year-panel"><div class="around-title">📅 「1914〜18年」前後の出来事</div><div class="around-list"><a href="#row-e29" class="around-item" onclick="jumpToEvent('e29'); return false;"><span class="rel-badge">2つ前</span><span class="around-yr">1914年6〜8月</span><span>サライェヴォ事件と第一次世界大戦の勃発</span></a><a href="#row-e30" class="around-item" onclick="jumpToEvent('e30'); return false;"><span class="rel-badge">1つ前</span><span class="around-yr">1915年</span><span>二十一か条の要求／イタリアの協商国側参戦</span></a><a href="#row-e31" class="around-item is-cur" onclick="jumpToEvent('e31'); return false;"><span class="rel-badge">選択中</span><span class="around-yr">1914〜18年</span><span>塹壕戦の膠着と総力戦体制</span></a><a href="#row-e32" class="around-item" onclick="jumpToEvent('e32'); return false;"><span class="rel-badge">1つ後</span><span class="around-yr">1917年</span><span>無制限潜水艦作戦とアメリカ参戦／石井・ランシング協定</span></a><a href="#row-e33" class="around-item" onclick="jumpToEvent('e33'); return false;"><span class="rel-badge">2つ後</span><span class="around-yr">1918年11月</span><span>ドイツ革命と第一次世界大戦の終結</span></a></div></div>
            </details>
          </td>
          <td class="td-event">
            <details class="cell-details event-details">
              <summary class="event-sum">
                <span class="ev-tag b-ww1">第一次世界大戦</span>
                <span class="ev-name">塹壕戦の膠着と総力戦体制</span>
              </summary>
              <div class="pop-panel event-panel">
        <div class="detail-stack">
          <div class="d-box cause">
            <div class="d-label">🟡 原因・背景（なぜ起きたか）</div>
            <div>ドイツのシュリーフェン＝プラン（短期決戦計画）が1914年9月のマルヌの戦いで頓挫し、戦争が長期化した。</div>
            <div class="chips"><a href="#row-e29" class="chip" onclick="jumpToEvent('e29'); return false;">⬅ 1914年6〜8月 サライェヴォ事件と第一次世界大戦の勃発</a></div>
          </div>
          <div class="d-box content">
            <div class="d-label">🔵 出来事の内容</div>
            <div>機関銃や大砲の威力に対抗するため掘られた<label class="kw-wrap"><input type="checkbox" class="kw-chk"><span class="kw">塹壕戦</span></label>で戦線が膠着し、戦車・飛行機・潜水艦・毒ガスなどの新兵器が登場。資源・生産力・労働力など国家の総力を挙げる<label class="kw-wrap"><input type="checkbox" class="kw-chk"><span class="kw">総力戦</span></label>となり、軍需中心の産業統制、食糧配給制、<label class="kw-wrap"><input type="checkbox" class="kw-chk"><span class="kw">女性の労働動員</span></label>、労働組合との協調、植民地からの兵士・労働者動員（フランス約48万人、イギリス約100万人）が行われた。</div>
          </div>
          <div class="d-box effect">
            <div class="d-label">🟢 結果・影響（何につながったか）</div>
            <div>戦後の女性参政権実現、福祉国家の形成、植民地の人々の民族意識高揚と独立運動の激化をもたらした。</div>
            <div class="chips"><a href="#row-e32" class="chip" onclick="jumpToEvent('e32'); return false;">➡ 1917年 無制限潜水艦作戦とアメリカ参戦／石井・ランシング協定</a><a href="#row-e33" class="chip" onclick="jumpToEvent('e33'); return false;">➡ 1918年11月 ドイツ革命と第一次世界大戦の終結</a></div>
          </div>
          <div class="d-box people">
            <div class="d-label">👤 関係した人物・勢力</div>
            <ul class="p-ul"><li>参戦各国の政府・労働者・女性・植民地の人々</li></ul>
          </div>
        </div>
        </div>
            </details>
          </td>
          <td class="td-place">西部戦線・参戦各国・植民地</td>
        </tr>
        

        <tr class="ev-row" id="row-e32" data-cat="ww1">
          <td class="td-year">
            <details class="cell-details year-details">
              <summary class="year-sum"><span class="yr-kw">1917年</span></summary>
              <div class="pop-panel year-panel"><div class="around-title">📅 「1917年」前後の出来事</div><div class="around-list"><a href="#row-e30" class="around-item" onclick="jumpToEvent('e30'); return false;"><span class="rel-badge">2つ前</span><span class="around-yr">1915年</span><span>二十一か条の要求／イタリアの協商国側参戦</span></a><a href="#row-e31" class="around-item" onclick="jumpToEvent('e31'); return false;"><span class="rel-badge">1つ前</span><span class="around-yr">1914〜18年</span><span>塹壕戦の膠着と総力戦体制</span></a><a href="#row-e32" class="around-item is-cur" onclick="jumpToEvent('e32'); return false;"><span class="rel-badge">選択中</span><span class="around-yr">1917年</span><span>無制限潜水艦作戦とアメリカ参戦／石井・ランシング協定</span></a><a href="#row-e33" class="around-item" onclick="jumpToEvent('e33'); return false;"><span class="rel-badge">1つ後</span><span class="around-yr">1918年11月</span><span>ドイツ革命と第一次世界大戦の終結</span></a></div></div>
            </details>
          </td>
          <td class="td-event">
            <details class="cell-details event-details">
              <summary class="event-sum">
                <span class="ev-tag b-ww1">第一次世界大戦</span>
                <span class="ev-name">無制限潜水艦作戦とアメリカ参戦／石井・ランシング協定</span>
              </summary>
              <div class="pop-panel event-panel">
        <div class="detail-stack">
          <div class="d-box cause">
            <div class="d-label">🟡 原因・背景（なぜ起きたか）</div>
            <div>長期戦による物資不足に苦しむドイツがイギリスの海上封鎖を狙い、またアジアでは日本の対中進出（西原借款など）に対し日米の利害調整が必要となった。</div>
            <div class="chips"><a href="#row-e30" class="chip" onclick="jumpToEvent('e30'); return false;">⬅ 1915年 二十一か条の要求／イタリアの協商国側参戦</a><a href="#row-e31" class="chip" onclick="jumpToEvent('e31'); return false;">⬅ 1914〜18年 塹壕戦の膠着と総力戦体制</a></div>
          </div>
          <div class="d-box content">
            <div class="d-label">🔵 出来事の内容</div>
            <div>①ドイツが中立国の商船も含めて攻撃する<label class="kw-wrap"><input type="checkbox" class="kw-chk"><span class="kw">無制限潜水艦作戦</span></label>を再開したため、1917年4月に<label class="kw-wrap"><input type="checkbox" class="kw-chk"><span class="kw">アメリカ</span></label>が協商国側で参戦。②寺内正毅内閣期、アメリカとの間で日本の中国における特殊利益承認と中国の門戸開放・機会均等を調整する<label class="kw-wrap"><input type="checkbox" class="kw-chk"><span class="kw">石井・ランシング協定</span></label>が締結された。</div>
          </div>
          <div class="d-box effect">
            <div class="d-label">🟢 結果・影響（何につながったか）</div>
            <div>アメリカの膨大な物資・兵力の投入により戦局は協商国側に決定的に有利となり、翌年のドイツ敗戦へつながった。</div>
            <div class="chips"><a href="#row-e33" class="chip" onclick="jumpToEvent('e33'); return false;">➡ 1918年11月 ドイツ革命と第一次世界大戦の終結</a></div>
          </div>
          <div class="d-box people">
            <div class="d-label">👤 関係した人物・勢力</div>
            <ul class="p-ul"><li>ウィルソン（アメリカ大統領）</li><li>寺内正毅（日本の首相）</li><li>石井菊次郎・ランシング（日米協定の交渉者）</li></ul>
          </div>
        </div>
        </div>
            </details>
          </td>
          <td class="td-place">大西洋／アメリカ・日本</td>
        </tr>
        

        <tr class="ev-row" id="row-e33" data-cat="ww1">
          <td class="td-year">
            <details class="cell-details year-details">
              <summary class="year-sum"><span class="yr-kw">1918年11月</span></summary>
              <div class="pop-panel year-panel"><div class="around-title">📅 「1918年11月」前後の出来事</div><div class="around-list"><a href="#row-e31" class="around-item" onclick="jumpToEvent('e31'); return false;"><span class="rel-badge">2つ前</span><span class="around-yr">1914〜18年</span><span>塹壕戦の膠着と総力戦体制</span></a><a href="#row-e32" class="around-item" onclick="jumpToEvent('e32'); return false;"><span class="rel-badge">1つ前</span><span class="around-yr">1917年</span><span>無制限潜水艦作戦とアメリカ参戦／石井・ランシング協定</span></a><a href="#row-e33" class="around-item is-cur" onclick="jumpToEvent('e33'); return false;"><span class="rel-badge">選択中</span><span class="around-yr">1918年11月</span><span>ドイツ革命と第一次世界大戦の終結</span></a></div></div>
            </details>
          </td>
          <td class="td-event">
            <details class="cell-details event-details">
              <summary class="event-sum">
                <span class="ev-tag b-ww1">第一次世界大戦</span>
                <span class="ev-name">ドイツ革命と第一次世界大戦の終結</span>
              </summary>
              <div class="pop-panel event-panel">
        <div class="detail-stack">
          <div class="d-box cause">
            <div class="d-label">🟡 原因・背景（なぜ起きたか）</div>
            <div>アメリカの参戦で劣勢となったドイツは、1918年春の西部戦線での最後の攻勢にも失敗し、国内に厭戦気分が広がった。</div>
            <div class="chips"><a href="#row-e31" class="chip" onclick="jumpToEvent('e31'); return false;">⬅ 1914〜18年 塹壕戦の膠着と総力戦体制</a><a href="#row-e32" class="chip" onclick="jumpToEvent('e32'); return false;">⬅ 1917年 無制限潜水艦作戦とアメリカ参戦／石井・ランシング協定</a></div>
          </div>
          <div class="d-box content">
            <div class="d-label">🔵 出来事の内容</div>
            <div>1918年11月、キール軍港の水兵の反乱から<label class="kw-wrap"><input type="checkbox" class="kw-chk"><span class="kw">ドイツ革命</span></label>が勃発し、皇帝<label class="kw-wrap"><input type="checkbox" class="kw-chk"><span class="kw">ヴィルヘルム2世</span></label>がオランダへ亡命。新たに成立した臨時政府が休戦条約に調印し、第一次世界大戦が終結した（軍人・民間人あわせて膨大な犠牲者を出した）。</div>
          </div>
          <div class="d-box effect">
            <div class="d-label">🟢 結果・影響（何につながったか）</div>
            <div>ドイツ帝国・オーストリア帝国・ロシア帝国・オスマン帝国の4帝国が崩壊し、ヴェルサイユ体制と国際連盟の創設へと向かった。</div>
            
          </div>
          <div class="d-box people">
            <div class="d-label">👤 関係した人物・勢力</div>
            <ul class="p-ul"><li>ヴィルヘルム2世（オランダへ亡命したドイツ皇帝）</li><li>キール軍港の水兵・ドイツ臨時政府</li></ul>
          </div>
        </div>
        </div>
            </details>
          </td>
          <td class="td-place">ドイツ（キール軍港・ベルリン）・フランス</td>
        </tr>
        
    </tbody>
  </table>
</main>

<script>
const searchInput = document.getElementById("searchInput");
const filterGroup = document.getElementById("filterGroup");
const countText = document.getElementById("countText");
const allRows = Array.from(document.querySelectorAll("tr.ev-row"));

let currentCat = "all";
let currentQuery = "";

function applyFilter() {
  const q = currentQuery.trim().toLowerCase();
  let visibleCount = 0;
  allRows.forEach(row => {
    const cat = row.dataset.cat;
    const matchCat = currentCat === "all" || cat === currentCat;
    const text = row.textContent.toLowerCase();
    const matchQ = !q || text.includes(q);
    if (matchCat && matchQ) {
      row.classList.remove("hidden-row");
      visibleCount++;
    } else {
      row.classList.add("hidden-row");
    }
  });
  countText.textContent = `${visibleCount} / ${allRows.length}件`;
}

window.jumpToEvent = function(id) {
  const targetRow = document.getElementById("row-" + id);
  if (!targetRow) return;
  if (targetRow.classList.contains("hidden-row")) {
    currentCat = "all";
    currentQuery = "";
    searchInput.value = "";
    filterGroup.querySelectorAll(".cat-pill").forEach(b => b.classList.toggle("active", b.dataset.cat === "all"));
    applyFilter();
  }
  const evDetails = targetRow.querySelector("details.event-details");
  if (evDetails) evDetails.open = true;
  targetRow.scrollIntoView({ behavior: "smooth", block: "center" });
};

filterGroup.addEventListener("click", e => {
  if (!e.target.classList.contains("cat-pill")) return;
  filterGroup.querySelectorAll(".cat-pill").forEach(b => b.classList.remove("active"));
  e.target.classList.add("active");
  currentCat = e.target.dataset.cat;
  applyFilter();
});

searchInput.addEventListener("input", e => {
  currentQuery = e.target.value;
  applyFilter();
});

// 赤シートのモード切り替え時に個別開示状態をリセット
document.querySelectorAll('input[name="redMode"]').forEach(radio => {
  radio.addEventListener("change", () => {
    document.querySelectorAll(".kw-chk").forEach(chk => chk.checked = false);
    document.querySelectorAll("details.year-details").forEach(d => d.open = false);
  });
});
</script>
</body>
</html>
