<!DOCTYPE html>
<html lang="zh-TW">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no" />
  <title>網頁程式設計作品集 | SnapMap 好友自拍足跡地圖</title>

  <!-- Tailwind CSS CDN -->
  <script src="https://cdn.tailwindcss.com"></script>

  <!-- Leaflet.js CSS & JS -->
  <link rel="stylesheet" href="https://unpkg.com/leaflet@1.9.4/dist/leaflet.css" integrity="sha256-p4NxAoJBhIIN+hmNHrzRCf9tD/miZyoHS5obTRR9BMY=" crossorigin="" />
  <script src="https://unpkg.com/leaflet@1.9.4/dist/leaflet.js" integrity="sha256-20nQCchB9co0qIjJZRGuk2/Z9VM+kNiyxNV1lvTlZBo=" crossorigin=""></script>

  <!-- Google Fonts: 襯線字體 (作品集) & 日系圓體 (足跡地圖) -->
  <link rel="preconnect" href="https://fonts.googleapis.com">
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
  <link href="https://fonts.googleapis.com/css2?family=Noto+Sans+TC:wght@400;500;700&family=Noto+Serif+TC:wght@400;600;700&family=Zen+Maru+Gothic:wght@500;700&display=swap" rel="stylesheet">

  <script>
    // =========================================================================
    // 【一、我的自訂風格與色系（請學生修改這 3 行即可）】
    // =========================================================================
    const SITE_THEME_NAME = "文青風";
    const VISUAL_STYLE = "日系";
    const COLOR_SCHEME = "米白底配莫蘭迪鼠尾草綠按鈕";

    // =========================================================================
    // 【三、後端 API 串接規格（嚴格鎖定，不可修改欄位與參數名稱）】
    // =========================================================================
    const GAS_API_URL = "https://script.google.com/macros/s/AKfycbyEdt0YtOMH7LwflwuXtbfMBtENXd8VhmVZoM14QuUq93zK-bKgFygSL-e1Vxau43piEg/exec";

    // Tailwind 自訂日系色票設定
    tailwind.config = {
      theme: {
        extend: {
          colors: {
            'washi-bg': '#FAF8F5',       // 日系和紙米白底
            'washi-card': '#FFFDF9',     // 卡片暖白
            'washi-border': '#E6E0D6',   // 亞麻細邊框
            'sage-main': '#849B87',      // 莫蘭迪鼠尾草綠主色
            'sage-hover': '#6F8672',     // 鼠尾草綠懸停深色
            'sage-light': '#EBF0EC',     // 淺鼠尾草綠底
            'ink-dark': '#3E433E',       // 溫潤墨灰主文字
            'ink-muted': '#7D847D',      // 淺灰次要文字
            'terracotta': '#C86D51',     // 陶土紅徽章
          },
          fontFamily: {
            sans: ['"Zen Maru Gothic"', '"Noto Sans TC"', 'sans-serif'],
            serif: ['"Noto Serif TC"', 'serif'],
          }
        }
      }
    }
  </script>

  <style>
    /* =========================================================================
       作品集首頁樣式 (Portfolio View)
       ========================================================================= */
    :root {
      --bg-color: #f7f5f0;
      --card-unlocked-bg: #ffffff;
      --card-locked-bg: #eae8e1;
      --primary-text: #3c3c3c;
      --secondary-text: #7c7c7c;
      --accent-color: #8c977d; /* 莫蘭迪鼠尾草綠 */
      --accent-hover: #707b62;
      --locked-text: #9e9e9e;
      --shadow-sm: 0 4px 12px rgba(0, 0, 0, 0.04);
      --shadow-lg: 0 12px 24px rgba(0, 0, 0, 0.08);
      --transition: all 0.35s cubic-bezier(0.25, 0.8, 0.25, 1);
    }

    * {
      box-sizing: border-box;
      margin: 0;
      padding: 0;
    }

    body {
      background-color: var(--bg-color);
      color: var(--primary-text);
      min-height: 100vh;
    }

    #portfolioView {
      font-family: 'Noto Serif TC', serif, -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto;
      background-color: var(--bg-color);
      color: var(--primary-text);
      min-height: 100vh;
      display: flex;
      flex-direction: column;
      align-items: center;
      justify-content: flex-start;
      padding: 3rem 1.5rem;
      line-height: 1.6;
    }

    .profile-header {
      text-align: center;
      margin-bottom: 2.5rem;
      animation: fadeIn 1s ease-in-out;
    }

    .avatar-wrapper {
      position: relative;
      width: 140px;
      height: 140px;
      margin: 0 auto 1.2rem;
      border-radius: 50%;
      padding: 5px;
      background: linear-gradient(135deg, var(--accent-color), #c2b9a7);
      box-shadow: var(--shadow-sm);
      transition: var(--transition);
    }

    .avatar-wrapper:hover {
      transform: scale(1.05) rotate(2deg);
      box-shadow: var(--shadow-lg);
    }

    .avatar-img {
      width: 100%;
      height: 100%;
      object-fit: cover;
      object-position: top center;
      border-radius: 50%;
      background-color: #e0e0e0;
      display: block;
    }

    .profile-name {
      font-size: 1.8rem;
      font-weight: 700;
      color: var(--primary-text);
      letter-spacing: 2px;
      margin-bottom: 0.3rem;
    }

    .profile-subtitle {
      font-size: 0.95rem;
      color: var(--secondary-text);
      letter-spacing: 1px;
    }

    .portfolio-grid {
      width: 100%;
      max-width: 900px;
      display: grid;
      grid-template-columns: repeat(4, 1fr);
      gap: 1.25rem;
      margin-top: 1rem;
    }

    .card {
      display: flex;
      flex-direction: column;
      align-items: center;
      justify-content: center;
      height: 110px;
      border-radius: 14px;
      text-decoration: none;
      position: relative;
      overflow: hidden;
      padding: 1rem;
      transition: var(--transition);
      user-select: none;
    }

    .card.unlocked {
      background-color: var(--card-unlocked-bg);
      color: var(--primary-text);
      box-shadow: var(--shadow-sm);
      border: 1px solid rgba(0, 0, 0, 0.05);
      cursor: pointer;
    }

    .card.unlocked .week-tag {
      font-size: 0.75rem;
      font-weight: 600;
      color: var(--accent-color);
      letter-spacing: 1px;
      margin-bottom: 0.3rem;
      text-transform: uppercase;
    }

    .card.unlocked .title {
      font-size: 1rem;
      font-weight: 600;
      text-align: center;
      color: var(--primary-text);
      transition: var(--transition);
    }

    .card.unlocked:hover {
      transform: translateY(-6px);
      box-shadow: var(--shadow-lg);
      border-color: var(--accent-color);
      background-color: #faf9f6;
    }

    .card.unlocked:hover .title {
      color: var(--accent-color);
    }

    .card.unlocked::after {
      content: '';
      position: absolute;
      bottom: 0;
      left: 0;
      width: 100%;
      height: 4px;
      background-color: var(--accent-color);
      transform: scaleX(0);
      transition: var(--transition);
    }

    .card.unlocked:hover::after {
      transform: scaleX(1);
    }

    .card.locked {
      background-color: var(--card-locked-bg);
      color: var(--locked-text);
      cursor: not-allowed;
      border: 1px dashed #d0cdb8;
    }

    .card.locked .lock-icon {
      font-size: 1.4rem;
      margin-bottom: 0.3rem;
      opacity: 0.7;
      transition: transform 0.3s ease;
    }

    .card.locked .title {
      font-size: 0.9rem;
      font-weight: 400;
      color: var(--locked-text);
    }

    .card.locked:hover {
      background-color: #e4e1d7;
    }

    .card.locked:hover .lock-icon {
      animation: shake 0.5s ease-in-out;
    }

    @keyframes fadeIn {
      from { opacity: 0; transform: translateY(-10px); }
      to { opacity: 1; transform: translateY(0); }
    }

    @keyframes shake {
      0%, 100% { transform: rotate(0deg); }
      20% { transform: rotate(-12deg); }
      40% { transform: rotate(12deg); }
      60% { transform: rotate(-8deg); }
      80% { transform: rotate(8deg); }
    }

    @media (max-width: 768px) {
      .portfolio-grid {
        grid-template-columns: repeat(2, 1fr);
        gap: 1rem;
      }
    }

    @media (max-width: 480px) {
      #portfolioView {
        padding: 2rem 1rem;
      }
      .portfolio-grid {
        grid-template-columns: repeat(2, 1fr);
        gap: 0.8rem;
      }
      .card {
        height: 100px;
        padding: 0.8rem;
      }
      .card.unlocked .title {
        font-size: 0.9rem;
      }
    }

    .portfolio-footer {
      margin-top: 3.5rem;
      font-size: 0.8rem;
      color: var(--secondary-text);
      letter-spacing: 1px;
    }

    /* =========================================================================
       作業七：SnapMap 好友自拍足跡地圖樣式 (SnapMap View)
       ========================================================================= */
    #snapMapView {
      font-family: 'Zen Maru Gothic', 'Noto Sans TC', sans-serif;
      color: #3E433E;
    }

    #map {
      position: fixed;
      inset: 0;
      height: 100vh;
      width: 100vw;
      z-index: 1;
    }

    .leaflet-tile-pane {
      filter: sepia(12%) saturate(85%) brightness(102%) contrast(95%);
    }

    .custom-selfie-pin {
      background: transparent;
      border: none;
    }

    .pin-avatar-wrapper {
      position: relative;
      width: 54px;
      height: 54px;
      border-radius: 9999px;
      background-color: #FFFDF9;
      padding: 3px;
      box-shadow: 0 4px 12px rgba(62, 67, 62, 0.22);
      border: 2px solid #849B87;
      transition: transform 0.2s cubic-bezier(0.34, 1.56, 0.64, 1);
    }

    .pin-avatar-wrapper:hover {
      transform: scale(1.12);
      z-index: 999;
    }

    .pin-avatar-wrapper img {
      width: 100%;
      height: 100%;
      object-fit: cover;
      border-radius: 9999px;
      display: block;
    }

    .pin-avatar-wrapper::after {
      content: '';
      position: absolute;
      bottom: -7px;
      left: 50%;
      transform: translateX(-50%);
      border-width: 7px 6px 0;
      border-style: solid;
      border-color: #849B87 transparent transparent transparent;
    }

    .pin-count-badge {
      position: absolute;
      top: -4px;
      right: -4px;
      background-color: #C86D51;
      color: #FFFDF9;
      font-size: 11px;
      font-weight: 700;
      min-width: 20px;
      height: 20px;
      padding: 0 5px;
      border-radius: 9999px;
      display: flex;
      align-items: center;
      justify-content: center;
      border: 2px solid #FFFDF9;
      box-shadow: 0 2px 5px rgba(0, 0, 0, 0.2);
    }

    .current-loc-dot {
      width: 20px;
      height: 20px;
      background-color: #849B87;
      border: 3px solid #FFFDF9;
      border-radius: 50%;
      box-shadow: 0 0 0 6px rgba(132, 155, 135, 0.35);
      animation: pulseRing 2s infinite;
    }

    @keyframes pulseRing {
      0% { box-shadow: 0 0 0 0 rgba(132, 155, 135, 0.6); }
      70% { box-shadow: 0 0 0 14px rgba(132, 155, 135, 0); }
      100% { box-shadow: 0 0 0 0 rgba(132, 155, 135, 0); }
    }

    .leaflet-popup-content-wrapper {
      background-color: #FFFDF9;
      color: #3E433E;
      border-radius: 18px;
      border: 1px solid #E6E0D6;
      box-shadow: 0 10px 25px rgba(62, 67, 62, 0.15);
      padding: 0;
      overflow: hidden;
    }

    .leaflet-popup-content {
      margin: 0 !important;
      width: 260px !important;
    }

    .leaflet-popup-tip {
      background-color: #FFFDF9;
      border: 1px solid #E6E0D6;
    }

    .leaflet-container a.leaflet-popup-close-button {
      color: #7D847D;
      top: 8px;
      right: 8px;
      background: rgba(255, 253, 249, 0.85);
      border-radius: 50%;
      width: 24px;
      height: 24px;
      line-height: 22px;
      text-align: center;
      font-size: 16px;
      z-index: 10;
    }
  </style>
</head>
<body class="antialiased">

  <!-- =========================================================================
       視圖一：網頁程式設計作品集首頁
       ========================================================================= -->
  <div id="portfolioView">
    <header class="profile-header">
      <div class="avatar-wrapper">
        <img src="IMG_5180.PNG" alt="個人大頭貼" class="avatar-img" onerror="this.src='https://via.placeholder.com/150/d2c9b1/ffffff?text=Avatar'">
      </div>
      <h1 class="profile-name">網頁程式設計作品集</h1>
      <p class="profile-subtitle">Web Design & Development Portfolio</p>
    </header>

    <main class="portfolio-grid">
      <!-- 已解鎖項目 1 ~ 7 -->
      <a href="w1/index.html" class="card unlocked">
        <span class="week-tag">Week 01</span>
        <span class="title">數位名片</span>
      </a>

      <a href="w2/index.html" class="card unlocked">
        <span class="week-tag">Week 02</span>
        <span class="title">今天吃甚麼?</span>
      </a>

      <a href="w3/index.html" class="card unlocked">
        <span class="week-tag">Week 03</span>
        <span class="title">作業 3</span>
      </a>

      <a href="w4/index.html" class="card unlocked">
        <span class="week-tag">Week 04</span>
        <span class="title">作業 4</span>
      </a>

      <a href="w5/index.html" class="card unlocked">
        <span class="week-tag">Week 05</span>
        <span class="title">作業 5</span>
      </a>

      <a href="w6/index.html" class="card unlocked">
        <span class="week-tag">Week 06</span>
        <span class="title">作業 6</span>
      </a>

      <!-- 作業七：點擊直接切換進入內嵌的 SnapMap 好友自拍足跡地圖 -->
      <div id="openWeek7Btn" role="button" tabindex="0" class="card unlocked">
        <span class="week-tag">Week 07</span>
        <span class="title">SnapMap 自拍足跡</span>
      </div>

      <!-- 未解鎖項目 8 ~ 16 -->
      <div class="card locked">
        <span class="lock-icon">🔒</span>
        <span class="title">Week 8 - 未解鎖</span>
      </div>
      <div class="card locked">
        <span class="lock-icon">🔒</span>
        <span class="title">Week 9 - 未解鎖</span>
      </div>
      <div class="card locked">
        <span class="lock-icon">🔒</span>
        <span class="title">Week 10 - 未解鎖</span>
      </div>
      <div class="card locked">
        <span class="lock-icon">🔒</span>
        <span class="title">Week 11 - 未解鎖</span>
      </div>
      <div class="card locked">
        <span class="lock-icon">🔒</span>
        <span class="title">Week 12 - 未解鎖</span>
      </div>
      <div class="card locked">
        <span class="lock-icon">🔒</span>
        <span class="title">Week 13 - 未解鎖</span>
      </div>
      <div class="card locked">
        <span class="lock-icon">🔒</span>
        <span class="title">Week 14 - 未解鎖</span>
      </div>
      <div class="card locked">
        <span class="lock-icon">🔒</span>
        <span class="title">Week 15 - 未解鎖</span>
      </div>
      <div class="card locked">
        <span class="lock-icon">🔒</span>
        <span class="title">Week 16 - 未解鎖</span>
      </div>
    </main>

    <footer class="portfolio-footer">
      <p>© Course Portfolio. All rights reserved.</p>
    </footer>
  </div>

  <!-- =========================================================================
       視圖二：作業七 - SnapMap 好友自拍足跡地圖（預設隱藏，點擊 Week 7 開啟）
       ========================================================================= -->
  <div id="snapMapView" class="hidden select-none">
    <!-- 全螢幕互動地圖容器 -->
    <div id="map"></div>

    <!-- 1. 登入遮罩（Modal） -->
    <div id="loginModal" class="fixed inset-0 z-50 flex items-center justify-center bg-stone-900/45 backdrop-blur-sm p-4 transition-opacity duration-300">
      <div class="w-full max-w-sm rounded-3xl bg-washi-card border border-washi-border p-7 shadow-2xl relative">
        <button
          id="btnBackFromModal"
          type="button"
          class="absolute top-4 left-4 text-xs text-ink-muted hover:text-ink-dark px-2.5 py-1.5 rounded-xl hover:bg-washi-bg transition cursor-pointer"
        >
          ← 作品集
        </button>

        <div class="text-center mb-6 mt-2">
          <div class="inline-flex items-center justify-center w-14 h-14 rounded-2xl bg-sage-light text-sage-main text-2xl mb-3 shadow-inner">
            🌿
          </div>
          <span id="themeBadge" class="inline-block px-3 py-0.5 rounded-full text-xs font-medium bg-sage-light text-sage-main mb-2">
            日系・文青風
          </span>
          <h1 class="text-2xl font-bold text-ink-dark tracking-wide">SnapMap 自拍足跡</h1>
          <p class="text-xs text-ink-muted mt-1">與好友在地圖上留下日常的溫柔瞬間</p>
        </div>

        <form id="loginForm" class="space-y-4">
          <div>
            <label for="inputUserName" class="block text-xs font-bold text-ink-dark mb-1.5 ml-1">你的文青暱稱</label>
            <input
              type="text"
              id="inputUserName"
              required
              maxlength="16"
              placeholder="例如：森永小鹿、喫茶店常客"
              class="w-full rounded-2xl border border-washi-border bg-washi-bg px-4 py-3 text-sm text-ink-dark placeholder-ink-muted/60 focus:border-sage-main focus:outline-none focus:ring-2 focus:ring-sage-main/20 transition"
            />
          </div>

          <div>
            <label for="inputRoomCode" class="block text-xs font-bold text-ink-dark mb-1.5 ml-1">房間代碼（Room Code）</label>
            <input
              type="text"
              id="inputRoomCode"
              required
              maxlength="24"
              placeholder="輸入相同代碼與好友連線"
              class="w-full rounded-2xl border border-washi-border bg-washi-bg px-4 py-3 text-sm text-ink-dark placeholder-ink-muted/60 focus:border-sage-main focus:outline-none focus:ring-2 focus:ring-sage-main/20 transition"
            />
          </div>

          <button
            type="submit"
            class="w-full mt-2 rounded-2xl bg-sage-main hover:bg-sage-hover active:scale-[0.99] py-3.5 text-sm font-bold text-white shadow-md shadow-sage-main/25 transition cursor-pointer"
          >
            進入足跡地圖
          </button>
        </form>
      </div>
    </div>

    <!-- 3. 頂部懸浮控制列 -->
    <header id="topBar" class="hidden fixed top-4 left-4 right-4 z-20 flex items-center justify-between gap-2 pointer-events-none">
      <div class="flex items-center gap-2 pointer-events-auto">
        <button
          id="btnBackPortfolio"
          type="button"
          title="返回作品集首頁"
          class="flex items-center justify-center rounded-2xl bg-washi-card/95 hover:bg-sage-light active:scale-95 backdrop-blur-md border border-washi-border px-3 py-3 text-xs font-bold text-ink-dark shadow-lg shadow-stone-900/5 transition cursor-pointer"
        >
          ←
        </button>

        <div class="flex items-center gap-2.5 rounded-2xl bg-washi-card/95 backdrop-blur-md border border-washi-border px-4 py-2.5 shadow-lg shadow-stone-900/5">
          <div class="w-2.5 h-2.5 rounded-full bg-sage-main animate-pulse"></div>
          <div class="text-xs leading-tight">
            <div class="text-ink-muted">房號：<span id="displayRoomCode" class="font-bold text-ink-dark">---</span></div>
            <div class="text-ink-muted mt-0.5">旅人：<span id="displayUserName" class="font-bold text-sage-main">---</span></div>
          </div>
        </div>
      </div>

      <button
        id="btnCopyInvite"
        type="button"
        class="pointer-events-auto flex items-center gap-1.5 rounded-2xl bg-washi-card/95 hover:bg-sage-light active:scale-95 backdrop-blur-md border border-washi-border px-4 py-3 text-xs font-bold text-ink-dark shadow-lg shadow-stone-900/5 transition cursor-pointer"
      >
        <span>🔗</span>
        <span id="copyBtnText">複製邀請連結</span>
      </button>
    </header>

    <!-- 座標微調提示小膠囊 -->
    <div id="coordHint" class="hidden fixed top-20 left-1/2 -translate-x-1/2 z-10 pointer-events-none">
      <div class="rounded-full bg-washi-card/90 backdrop-blur-sm border border-washi-border px-3.5 py-1 text-[11px] text-ink-muted shadow-sm whitespace-nowrap">
        💡 點擊地圖任意位置可手動微調打卡座標
      </div>
    </div>

    <!-- 3. 底部懸浮控制列 -->
    <footer id="bottomBar" class="hidden fixed bottom-6 left-4 right-4 z-20 flex items-center justify-center gap-3 pointer-events-none">
      <button
        id="btnRelocate"
        type="button"
        title="重新取得 GPS 定位"
        class="pointer-events-auto flex items-center justify-center gap-1.5 rounded-2xl bg-washi-card/95 hover:bg-sage-light active:scale-95 backdrop-blur-md border border-washi-border px-4 py-3.5 text-sm font-bold text-ink-dark shadow-lg shadow-stone-900/10 transition cursor-pointer"
      >
        <span>🎯</span>
        <span class="hidden sm:inline">重新定位</span>
      </button>

      <button
        id="btnTriggerCamera"
        type="button"
        class="pointer-events-auto flex items-center justify-center gap-2 rounded-2xl bg-sage-main hover:bg-sage-hover active:scale-95 px-6 py-3.5 text-sm font-bold text-white shadow-xl shadow-sage-main/30 transition cursor-pointer"
      >
        <span class="text-base">📸</span>
        <span>在此地自拍打卡</span>
      </button>

      <input
        type="file"
        id="cameraInput"
        accept="image/*"
        capture="user"
        class="hidden"
      />
    </footer>

    <!-- 4. 拍照壓縮與預覽發佈視窗（Modal） -->
    <div id="previewModal" class="hidden fixed inset-0 z-50 flex items-center justify-center bg-stone-900/55 backdrop-blur-sm p-4">
      <div class="w-full max-w-sm rounded-3xl bg-washi-card border border-washi-border p-6 shadow-2xl">
        <div class="flex items-center justify-between mb-3">
          <h2 class="text-lg font-bold text-ink-dark">✨ 預覽今日足跡</h2>
          <button id="btnCancelPreview" type="button" class="text-ink-muted hover:text-ink-dark text-sm px-2 py-1 cursor-pointer">✕</button>
        </div>

        <div class="rounded-2xl bg-washi-bg border border-washi-border p-2.5 mb-4 shadow-inner">
          <div class="aspect-square w-full overflow-hidden rounded-xl bg-stone-200 flex items-center justify-center">
            <img id="previewImage" src="" alt="自拍預覽" class="w-full h-full object-cover" />
          </div>
          <div class="mt-2 flex items-center justify-between text-[11px] text-ink-muted px-1">
            <span id="previewCoordText">📍 座標讀取中...</span>
            <span>JPEG 壓縮完成</span>
          </div>
        </div>

        <div class="mb-4">
          <label for="inputCaption" class="block text-xs font-bold text-ink-dark mb-1.5 ml-1">寫下一句此刻的心情留言</label>
          <input
            type="text"
            id="inputCaption"
            maxlength="60"
            placeholder="例如：午後的陽光剛剛好 ☕"
            class="w-full rounded-2xl border border-washi-border bg-washi-bg px-4 py-3 text-sm text-ink-dark placeholder-ink-muted/60 focus:border-sage-main focus:outline-none focus:ring-2 focus:ring-sage-main/20 transition"
          />
        </div>

        <div class="flex gap-2.5">
          <button
            id="btnRetake"
            type="button"
            class="flex-1 rounded-2xl border border-washi-border bg-washi-bg hover:bg-stone-100 py-3 text-xs font-bold text-ink-muted transition cursor-pointer"
          >
            重新拍攝
          </button>
          <button
            id="btnPublish"
            type="button"
            class="flex-[2] rounded-2xl bg-sage-main hover:bg-sage-hover active:scale-[0.99] py-3 text-sm font-bold text-white shadow-md shadow-sage-main/25 transition cursor-pointer flex items-center justify-center gap-1.5"
          >
            <span id="publishBtnText">發佈到地圖</span>
          </button>
        </div>
      </div>
    </div>

    <!-- Toast 全域輕量提示 -->
    <div id="toast" class="fixed bottom-24 left-1/2 -translate-x-1/2 z-50 pointer-events-none opacity-0 transition-opacity duration-300">
      <div id="toastMessage" class="rounded-full bg-ink-dark/90 text-washi-card px-4 py-2 text-xs font-medium shadow-lg whitespace-nowrap">
        提示訊息
      </div>
    </div>
  </div>

  <script>
    // =========================================================================
    // 視圖切換控制 (作品集首頁 <-> 作業七 SnapMap)
    // =========================================================================
    const portfolioView = document.getElementById('portfolioView');
    const snapMapView = document.getElementById('snapMapView');
    const openWeek7Btn = document.getElementById('openWeek7Btn');
    const btnBackPortfolio = document.getElementById('btnBackPortfolio');
    const btnBackFromModal = document.getElementById('btnBackFromModal');

    let isMapInitialized = false;

    function openSnapMapApp() {
      portfolioView.classList.add('hidden');
      snapMapView.classList.remove('hidden');
      document.body.style.overflow = 'hidden';

      if (!isMapInitialized) {
        initMap();
        isMapInitialized = true;
      }

      setTimeout(() => {
        if (map) {
          map.invalidateSize();
        }
      }, 150);
    }

    function backToPortfolio() {
      snapMapView.classList.add('hidden');
      portfolioView.classList.remove('hidden');
      document.body.style.overflow = 'auto';
      if (syncTimer) {
        clearInterval(syncTimer);
        syncTimer = null;
      }
    }

    openWeek7Btn.addEventListener('click', openSnapMapApp);
    btnBackPortfolio.addEventListener('click', backToPortfolio);
    btnBackFromModal.addEventListener('click', backToPortfolio);

    // =========================================================================
    // 作業七：狀態管理變數與 DOM 參照
    // =========================================================================
    let userName = '';
    let roomCode = '';
    let map = null;
    let currentLat = 25.033964;
    let currentLng = 121.564468;
    let userLocationMarker = null;
    let pinsLayerGroup = null;
    let selfieBase64 = '';
    let syncTimer = null;
    let activePopupInterval = null;
    let lastRenderedHash = '';

    const loginModal = document.getElementById('loginModal');
    const loginForm = document.getElementById('loginForm');
    const inputUserName = document.getElementById('inputUserName');
    const inputRoomCode = document.getElementById('inputRoomCode');
    const themeBadge = document.getElementById('themeBadge');

    const topBar = document.getElementById('topBar');
    const coordHint = document.getElementById('coordHint');
    const bottomBar = document.getElementById('bottomBar');
    const displayRoomCode = document.getElementById('displayRoomCode');
    const displayUserName = document.getElementById('displayUserName');
    const btnCopyInvite = document.getElementById('btnCopyInvite');
    const copyBtnText = document.getElementById('copyBtnText');

    const btnRelocate = document.getElementById('btnRelocate');
    const btnTriggerCamera = document.getElementById('btnTriggerCamera');
    const cameraInput = document.getElementById('cameraInput');

    const previewModal = document.getElementById('previewModal');
    const previewImage = document.getElementById('previewImage');
    const previewCoordText = document.getElementById('previewCoordText');
    const inputCaption = document.getElementById('inputCaption');
    const btnCancelPreview = document.getElementById('btnCancelPreview');
    const btnRetake = document.getElementById('btnRetake');
    const btnPublish = document.getElementById('btnPublish');
    const publishBtnText = document.getElementById('publishBtnText');

    themeBadge.textContent = `${VISUAL_STYLE}・${SITE_THEME_NAME}`;

    // =========================================================================
    // 1. 登入遮罩與 URL 參數自動帶入（若網址有 ?room=xxx 則直接開啟作業七並帶入）
    // =========================================================================
    window.addEventListener('DOMContentLoaded', () => {
      const urlParams = new URLSearchParams(window.location.search);
      const roomParam = urlParams.get('room');
      if (roomParam) {
        inputRoomCode.value = roomParam;
        openSnapMapApp();
      }
    });

    loginForm.addEventListener('submit', (e) => {
      e.preventDefault();
      const nameVal = inputUserName.value.trim();
      const roomVal = inputRoomCode.value.trim();
      if (!nameVal || !roomVal) return;

      userName = nameVal;
      roomCode = roomVal;

      // 更新網址參數但不重新整理頁面
      const newUrl = new URL(window.location.href);
      newUrl.searchParams.set('room', roomCode);
      window.history.pushState({ room: roomCode }, '', newUrl.toString());

      displayRoomCode.textContent = roomCode;
      displayUserName.textContent = userName;

      loginModal.classList.add('opacity-0', 'pointer-events-none');
      setTimeout(() => loginModal.classList.add('hidden'), 300);

      topBar.classList.remove('hidden');
      coordHint.classList.remove('hidden');
      bottomBar.classList.remove('hidden');

      setTimeout(() => {
        if (map) {
          map.invalidateSize();
        }
      }, 150);

      locateUser(true);
      fetchPinsFromServer();
      startAutoSync();
    });

    // =========================================================================
    // 2. 全螢幕互動地圖與定位邏輯
    // =========================================================================
    function initMap() {
      map = L.map('map', {
        zoomControl: false
      }).setView([currentLat, currentLng], 15);

      L.tileLayer('https://tile.openstreetmap.org/{z}/{x}/{y}.png', {
        maxZoom: 19,
        attribution: '&copy; <a href="https://www.openstreetmap.org/copyright">OpenStreetMap</a>'
      }).addTo(map);

      L.control.zoom({ position: 'bottomright' }).addTo(map);

      pinsLayerGroup = L.layerGroup().addTo(map);

      const locIcon = L.divIcon({
        className: 'custom-loc-pin',
        html: '<div class="current-loc-dot"></div>',
        iconSize: [20, 20],
        iconAnchor: [10, 10]
      });

      userLocationMarker = L.marker([currentLat, currentLng], {
        icon: locIcon,
        zIndexOffset: 500
      }).addTo(map);

      map.on('click', (e) => {
        currentLat = Number(e.latlng.lat.toFixed(6));
        currentLng = Number(e.latlng.lng.toFixed(6));
        updateUserMarkerPosition(false);
        showToast(`📍 已手動微調打卡位置 (${currentLat.toFixed(4)}, ${currentLng.toFixed(4)})`);
      });

      map.on('popupclose', () => {
        if (activePopupInterval) {
          clearInterval(activePopupInterval);
          activePopupInterval = null;
        }
      });
    }

    function updateUserMarkerPosition(panToCenter = true) {
      if (!userLocationMarker || !map) return;
      userLocationMarker.setLatLng([currentLat, currentLng]);
      if (panToCenter) {
        map.setView([currentLat, currentLng], 16, { animate: true });
      }
    }

    function locateUser(isInitial = false) {
      if (!navigator.geolocation) {
        showToast('⚠️ 瀏覽器不支援 GPS 定位，請點擊地圖設定位置');
        return;
      }

      if (!isInitial) showToast('🎯 正在重新取得 GPS 定位...');

      navigator.geolocation.getCurrentPosition(
        (pos) => {
          currentLat = Number(pos.coords.latitude.toFixed(6));
          currentLng = Number(pos.coords.longitude.toFixed(6));
          updateUserMarkerPosition(true);
          if (!isInitial) showToast('✅ 已定位至目前所在位置');
        },
        (err) => {
          console.warn('GPS 定位失敗:', err);
          if (!isInitial) {
            showToast('⚠️ 無法取得 GPS，您可直接點擊地圖微調座標');
          }
        },
        { enableHighAccuracy: true, timeout: 8000, maximumAge: 0 }
      );
    }

    btnRelocate.addEventListener('click', () => locateUser(false));

    btnCopyInvite.addEventListener('click', async () => {
      const inviteUrl = window.location.href;
      try {
        await navigator.clipboard.writeText(inviteUrl);
        copyBtnText.textContent = '已複製連結！';
        showToast('📋 已複製房間邀請連結，快傳給好友吧！');
        setTimeout(() => {
          copyBtnText.textContent = '複製邀請連結';
        }, 2500);
      } catch (err) {
        const tempInput = document.createElement('input');
        tempInput.value = inviteUrl;
        document.body.appendChild(tempInput);
        tempInput.select();
        document.execCommand('copy');
        document.body.removeChild(tempInput);
        showToast('📋 已複製邀請連結！');
      }
    });

    // =========================================================================
    // 4. 拍照壓縮與預覽發佈
    // =========================================================================
    btnTriggerCamera.addEventListener('click', () => {
      cameraInput.value = '';
      cameraInput.click();
    });

    btnRetake.addEventListener('click', () => {
      cameraInput.value = '';
      cameraInput.click();
    });

    btnCancelPreview.addEventListener('click', () => {
      previewModal.classList.add('hidden');
      selfieBase64 = '';
    });

    cameraInput.addEventListener('change', (e) => {
      const file = e.target.files && e.target.files[0];
      if (!file) return;

      const reader = new FileReader();
      reader.onload = (event) => {
        const img = new Image();
        img.onload = () => {
          const MAX_SIZE = 800;
          let width = img.width;
          let height = img.height;

          if (width > height) {
            if (width > MAX_SIZE) {
              height = Math.round((height * MAX_SIZE) / width);
              width = MAX_SIZE;
            }
          } else {
            if (height > MAX_SIZE) {
              width = Math.round((width * MAX_SIZE) / height);
              height = MAX_SIZE;
            }
          }

          const canvas = document.createElement('canvas');
          canvas.width = width;
          canvas.height = height;
          const ctx = canvas.getContext('2d');
          ctx.drawImage(img, 0, 0, width, height);

          selfieBase64 = canvas.toDataURL('image/jpeg', 0.75);

          previewImage.src = selfieBase64;
          previewCoordText.textContent = `📍 ${currentLat.toFixed(4)}, ${currentLng.toFixed(4)}`;
          inputCaption.value = '';
          previewModal.classList.remove('hidden');
        };
        img.src = event.target.result;
      };
      reader.readAsDataURL(file);
    });

    btnPublish.addEventListener('click', async () => {
      if (!selfieBase64) return;

      const caption = inputCaption.value.trim() || '在這裡留下足跡 🌿';
      btnPublish.disabled = true;
      btnPublish.classList.add('opacity-70', 'cursor-not-allowed');
      publishBtnText.textContent = '上傳沖洗中...';

      try {
        const payload = {
          action: 'checkin',
          room: roomCode,
          userName: userName,
          lat: currentLat,
          lng: currentLng,
          caption: caption,
          photoBase64: selfieBase64
        };

        const response = await fetch(GAS_API_URL, {
          method: 'POST',
          body: JSON.stringify(payload)
        });

        const result = await response.json();
        if (result && result.success) {
          showToast('🎉 自拍足跡已成功發佈到地圖！');
          previewModal.classList.add('hidden');
          selfieBase64 = '';
          lastRenderedHash = '';
          await fetchPinsFromServer();
        } else {
          throw new Error(result.error || '後端回傳失敗');
        }
      } catch (err) {
        console.error('發佈打卡失敗:', err);
        showToast('❌ 發佈失敗，請檢查網路或稍後再試');
      } finally {
        btnPublish.disabled = false;
        btnPublish.classList.remove('opacity-70', 'cursor-not-allowed');
        publishBtnText.textContent = '發佈到地圖';
      }
    });

    // =========================================================================
    // 5. 每 5 秒自動同步與 50 公尺內群組輪播圖釘
    // =========================================================================
    function startAutoSync() {
      if (syncTimer) clearInterval(syncTimer);
      syncTimer = setInterval(() => {
        if (!previewModal.classList.contains('hidden')) return;
        fetchPinsFromServer();
      }, 5000);
    }

    async function fetchPinsFromServer() {
      if (!roomCode) return;
      try {
        const url = `${GAS_API_URL}?room=${encodeURIComponent(roomCode)}`;
        const response = await fetch(url);
        const data = await response.json();

        if (data && data.success && Array.isArray(data.pins)) {
          const newHash = JSON.stringify(data.pins.map(p => p.id));
          if (newHash === lastRenderedHash) return;

          lastRenderedHash = newHash;
          renderGroupedPins(data.pins);
        }
      } catch (err) {
        console.error('同步打卡資料失敗:', err);
      }
    }

    function getDistanceInMeters(lat1, lng1, lat2, lng2) {
      const R = 6371000;
      const toRad = (deg) => (deg * Math.PI) / 180;
      const dLat = toRad(lat2 - lat1);
      const dLng = toRad(lng2 - lng1);
      const a =
        Math.sin(dLat / 2) * Math.sin(dLat / 2) +
        Math.cos(toRad(lat1)) * Math.cos(toRad(lat2)) *
        Math.sin(dLng / 2) * Math.sin(dLng / 2);
      const c = 2 * Math.atan2(Math.sqrt(a), Math.sqrt(1 - a));
      return R * c;
    }

    function groupPinsByProximity(pins, maxDistanceMeters = 50) {
      const groups = [];
      const sortedPins = [...pins].reverse();

      sortedPins.forEach((pin) => {
        if (isNaN(pin.lat) || isNaN(pin.lng)) return;

        let matchedGroup = null;
        for (const group of groups) {
          const dist = getDistanceInMeters(group.lat, group.lng, pin.lat, pin.lng);
          if (dist <= maxDistanceMeters) {
            matchedGroup = group;
            break;
          }
        }

        if (matchedGroup) {
          matchedGroup.items.push(pin);
        } else {
          groups.push({
            lat: pin.lat,
            lng: pin.lng,
            items: [pin]
          });
        }
      });

      return groups;
    }

    function renderGroupedPins(pins) {
      if (!pinsLayerGroup) return;
      pinsLayerGroup.clearLayers();

      const groups = groupPinsByProximity(pins, 50);

      groups.forEach((group) => {
        const latestPin = group.items[0];
        const totalCount = group.items.length;

        const badgeHtml = totalCount > 1
          ? `<span class="pin-count-badge">${totalCount}</span>`
          : '';

        const avatarHtml = `
          <div class="pin-avatar-wrapper">
            <img src="${escapeHtml(latestPin.photoUrl)}" alt="${escapeHtml(latestPin.userName)}" onerror="this.src='https://placehold.co/150x150/EBF0EC/849B87?text=Snap'" />
            ${badgeHtml}
          </div>
        `;

        const customIcon = L.divIcon({
          className: 'custom-selfie-pin',
          html: avatarHtml,
          iconSize: [54, 62],
          iconAnchor: [27, 60],
          popupAnchor: [0, -58]
        });

        const marker = L.marker([group.lat, group.lng], { icon: customIcon });

        marker.bindPopup(() => createCarouselPopupElement(group.items, marker), {
          maxWidth: 280,
          minWidth: 260,
          closeButton: true
        });

        marker.on('popupopen', () => {
          startPopupCarousel(group.items, marker);
        });

        pinsLayerGroup.addLayer(marker);
      });
    }

    let currentSlideIndex = 0;

    function createCarouselPopupElement(items, marker) {
      currentSlideIndex = 0;
      return buildPopupDomNode(items, currentSlideIndex, marker);
    }

    function buildPopupDomNode(items, index, marker) {
      const item = items[index];
      const total = items.length;

      const container = document.createElement('div');
      container.className = 'bg-washi-card text-ink-dark font-sans select-none';

      L.DomEvent.disableClickPropagation(container);
      L.DomEvent.disableScrollPropagation(container);

      const imgWrapper = document.createElement('div');
      imgWrapper.className = 'relative w-full h-52 bg-sage-light overflow-hidden';

      const img = document.createElement('img');
      img.src = item.photoUrl;
      img.alt = item.userName;
      img.className = 'w-full h-full object-cover transition-opacity duration-300';
      img.onerror = function () {
        this.src = 'https://placehold.co/400x400/EBF0EC/849B87?text=Photo';
      };
      imgWrapper.appendChild(img);

      if (total > 1) {
        const counterBadge = document.createElement('div');
        counterBadge.className = 'absolute top-2.5 left-2.5 rounded-full bg-stone-900/60 backdrop-blur-sm text-white text-[11px] font-bold px-2.5 py-0.5';
        counterBadge.textContent = `${index + 1} / ${total}`;
        imgWrapper.appendChild(counterBadge);
      }

      container.appendChild(imgWrapper);

      const infoBox = document.createElement('div');
      infoBox.className = 'p-3.5';

      const headerRow = document.createElement('div');
      headerRow.className = 'flex items-center justify-between gap-2 mb-1.5';

      const nameEl = document.createElement('span');
      nameEl.className = 'text-xs font-bold text-sage-main truncate';
      nameEl.textContent = `@${item.userName}`;

      const timeEl = document.createElement('span');
      timeEl.className = 'text-[11px] text-ink-muted shrink-0';
      timeEl.textContent = item.timestamp || '';

      headerRow.appendChild(nameEl);
      headerRow.appendChild(timeEl);

      const captionEl = document.createElement('p');
      captionEl.className = 'text-sm text-ink-dark leading-relaxed break-words';
      captionEl.textContent = item.caption || '在這裡打卡！';

      infoBox.appendChild(headerRow);
      infoBox.appendChild(captionEl);

      if (total > 1) {
        const navRow = document.createElement('div');
        navRow.className = 'mt-3 pt-2.5 border-t border-washi-border flex items-center justify-between gap-2';

        const prevBtn = document.createElement('button');
        prevBtn.type = 'button';
        prevBtn.className = 'flex-1 rounded-xl bg-washi-bg hover:bg-sage-light border border-washi-border py-1.5 text-xs font-bold text-ink-dark transition cursor-pointer';
        prevBtn.textContent = '◀ 上一張';
        L.DomEvent.on(prevBtn, 'click', (e) => {
          L.DomEvent.stopPropagation(e);
          currentSlideIndex = (currentSlideIndex - 1 + total) % total;
          updatePopupContent(items, currentSlideIndex, marker);
          resetCarouselTimer(items, marker);
        });

        const nextBtn = document.createElement('button');
        nextBtn.type = 'button';
        nextBtn.className = 'flex-1 rounded-xl bg-sage-main hover:bg-sage-hover py-1.5 text-xs font-bold text-white transition cursor-pointer';
        nextBtn.textContent = '下一張 ▶';
        L.DomEvent.on(nextBtn, 'click', (e) => {
          L.DomEvent.stopPropagation(e);
          currentSlideIndex = (currentSlideIndex + 1) % total;
          updatePopupContent(items, currentSlideIndex, marker);
          resetCarouselTimer(items, marker);
        });

        navRow.appendChild(prevBtn);
        navRow.appendChild(nextBtn);
        infoBox.appendChild(navRow);
      }

      container.appendChild(infoBox);
      return container;
    }

    function updatePopupContent(items, index, marker) {
      const popup = marker.getPopup();
      if (popup && popup.isOpen()) {
        const newDom = buildPopupDomNode(items, index, marker);
        popup.setContent(newDom);
      }
    }

    function startPopupCarousel(items, marker) {
      if (activePopupInterval) {
        clearInterval(activePopupInterval);
        activePopupInterval = null;
      }
      if (items.length <= 1) return;

      activePopupInterval = setInterval(() => {
        const popup = marker.getPopup();
        if (!popup || !popup.isOpen()) {
          clearInterval(activePopupInterval);
          activePopupInterval = null;
          return;
        }
        currentSlideIndex = (currentSlideIndex + 1) % items.length;
        updatePopupContent(items, currentSlideIndex, marker);
      }, 2500);
    }

    function resetCarouselTimer(items, marker) {
      startPopupCarousel(items, marker);
    }

    // =========================================================================
    // 工具函式
    // =========================================================================
    let toastTimeout = null;
    function showToast(msg) {
      const toast = document.getElementById('toast');
      const toastMessage = document.getElementById('toastMessage');
      toastMessage.textContent = msg;
      toast.classList.remove('opacity-0');
      if (toastTimeout) clearTimeout(toastTimeout);
      toastTimeout = setTimeout(() => {
        toast.classList.add('opacity-0');
      }, 2800);
    }

    function escapeHtml(str) {
      if (!str) return '';
      return String(str)
        .replace(/&/g, '&amp;')
        .replace(/</g, '&lt;')
        .replace(/>/g, '&gt;')
        .replace(/"/g, '&quot;')
        .replace(/'/g, '&#039;');
    }
  </script>
</body>
</html>
