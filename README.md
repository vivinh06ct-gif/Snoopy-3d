<!DOCTYPE html>
<html lang="vi">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no" />
  <title>Snoopy Giáng Sinh & Vũ Trụ Artemis II 3D (1 - 101 Tuổi)</title>
  <script src="https://cdn.tailwindcss.com"></script>
  <script src="https://cdnjs.cloudflare.com/ajax/libs/three.js/r128/three.min.js"></script>
  <link href="https://fonts.googleapis.com/css2?family=Quicksand:wght@500;600;700;800&display=swap" rel="stylesheet">
  <style>
    * {
      box-sizing: border-box;
      user-select: none;
      -webkit-user-select: none;
      font-family: 'Quicksand', sans-serif;
    }
    body, html {
      margin: 0;
      padding: 0;
      width: 100%;
      height: 100%;
      overflow: hidden;
      background: #030712;
    }
    #appViewport {
      position: relative;
      width: 100vw;
      height: 100vh;
      overflow: hidden;
    }
    #gameCanvas {
      display: block;
      width: 100%;
      height: 100%;
      touch-action: none;
    }
    ::-webkit-scrollbar {
      width: 5px;
      height: 5px;
    }
    ::-webkit-scrollbar-track {
      background: rgba(255, 255, 255, 0.06);
      border-radius: 999px;
    }
    ::-webkit-scrollbar-thumb {
      background: rgba(245, 158, 11, 0.65);
      border-radius: 999px;
    }
    @keyframes floatUp {
      0% { transform: translateY(0) scale(0.92); opacity: 1; }
      100% { transform: translateY(-48px) scale(1.12); opacity: 0; }
    }
    .floating-toast {
      animation: floatUp 1.65s ease-out forwards;
    }
    @keyframes popIn {
      0% { transform: translate(-50%, 8px) scale(0.85); opacity: 0; }
      100% { transform: translate(-50%, 0) scale(1); opacity: 1; }
    }
    .proximity-btn {
      animation: popIn 0.2s cubic-bezier(0.22, 1, 0.36, 1) forwards;
    }
    .glass-panel {
      background: rgba(10, 17, 36, 0.86);
      backdrop-filter: blur(12px);
      -webkit-backdrop-filter: blur(12px);
      border: 1px solid rgba(255, 255, 255, 0.16);
    }
    .btn-festive {
      transition: transform 0.12s ease, filter 0.12s ease, background-color 0.15s ease;
    }
    .btn-festive:active {
      transform: scale(0.94);
    }
    .nola-sticker {
      background: linear-gradient(135deg, #fef08a 0%, #f59e0b 52%, #b45309 100%);
      box-shadow: 0 2px 10px rgba(245, 158, 11, 0.55), inset 0 1.5px 2px rgba(255, 255, 255, 0.9);
      color: #451a03;
      border: 1.5px solid #fef9c3;
      position: relative;
    }
    .nola-sticker::after {
      content: "✦";
      position: absolute;
      top: -4px;
      right: -3px;
      font-size: 8px;
      color: #fffbeb;
      text-shadow: 0 0 4px #f59e0b;
    }
    #leftToolbarDrawer {
      position: fixed;
      left: 0;
      top: 54%;
      transform: translate3d(0, -50%, 0);
      max-height: calc(100vh - 128px);
      transition: transform 0.28s cubic-bezier(0.22, 1, 0.36, 1);
      will-change: transform;
    }
    #leftToolbarDrawer.drawer-closed {
      transform: translate3d(calc(-100% + 36px), -50%, 0);
    }
    @keyframes handleGlow {
      0%, 100% { box-shadow: 0 4px 16px rgba(245, 158, 11, 0.35); }
      50% { box-shadow: 0 4px 22px rgba(251, 191, 36, 0.75); }
    }
    #btnToggleLeftDrawer {
      animation: handleGlow 2.4s infinite ease-in-out;
    }
    #spaceFadeOverlay {
      transition: opacity 0.65s ease;
    }
    @media (orientation: portrait) and (max-width: 640px) {
      #rotateHintBanner {
        display: flex !important;
      }
    }
  </style>
</head>
<body class="relative text-white">

  <div id="appViewport">
    <!-- Fullscreen 3D WebGL Game Canvas -->
    <canvas id="gameCanvas"></canvas>

    <!-- Portrait Orientation Helper Banner -->
    <div id="rotateHintBanner" class="hidden fixed bottom-16 left-1/2 -translate-x-1/2 z-30 glass-panel border-amber-400/70 bg-slate-950/90 text-amber-200 px-3 py-1 rounded-full text-[11px] font-bold items-center gap-2 shadow-lg whitespace-nowrap">
      <span>🔄 Xoay ngang điện thoại để ngắm toàn cảnh 3D rộng nhất!</span>
      <button type="button" onclick="requestLandscapeLock()" class="bg-amber-400 text-slate-950 px-2 py-0.5 rounded-full text-[10px] font-black">Xoay ngang</button>
    </div>

    <!-- Fade-to-dark overlay for Artemis II rocket launch & moon transition -->
    <div id="spaceFadeOverlay" class="fixed inset-0 z-50 bg-black pointer-events-none opacity-0 flex flex-col items-center justify-center gap-3">
      <div id="spaceFadeIcon" class="text-6xl animate-bounce">🚀</div>
      <div id="spaceFadeText" class="text-lg sm:text-2xl font-extrabold text-amber-300 tracking-wide text-center px-4">
        Tên lửa Artemis II đang lao vút vào không gian...
      </div>
    </div>

    <!-- Proximity Interaction Floating Button -->
    <div id="proximityActionContainer" class="fixed z-20 pointer-events-none hidden" style="left: 50%; top: 50%;">
      <button id="proximityActionBtn" class="proximity-btn pointer-events-auto glass-panel border-amber-300/85 bg-slate-900/95 hover:bg-amber-400 hover:text-slate-950 text-amber-200 px-3.5 py-2 rounded-2xl text-xs sm:text-sm font-extrabold shadow-2xl flex items-center gap-2 whitespace-nowrap cursor-pointer">
        <span id="proxIcon" class="text-lg">✨</span>
        <span id="proxLabel">Tương tác</span>
      </button>
    </div>

    <!-- ==================== TOP HUD BAR ==================== -->
    <div id="topHud" class="fixed top-0 left-0 right-0 z-20 p-1.5 sm:p-2.5 pointer-events-none flex flex-col gap-1.5">
      <div class="flex flex-wrap items-center justify-between gap-1.5 sm:gap-2">
        <!-- Snoopy Age (1 -> 101) & EXP -->
        <div class="glass-panel rounded-2xl px-2.5 py-1 sm:px-3.5 sm:py-1.5 flex items-center gap-2 pointer-events-auto shadow-lg">
          <div class="w-8 h-8 sm:w-9 sm:h-9 rounded-full bg-white border-2 border-slate-900 flex items-center justify-center shadow-inner overflow-hidden shrink-0">
            <svg viewBox="0 0 100 100" class="w-7 h-7">
              <path d="M22,48 C15,48 12,56 18,61 C24,66 36,68 50,65 C62,62 72,54 72,42 C72,26 56,18 42,22 C32,25 27,36 25,46 Z" fill="#e5e7eb" stroke="#111" stroke-width="4.5"/>
              <ellipse cx="18" cy="51" rx="6.5" ry="5.2" fill="#111"/>
              <path d="M58,34 C65,32 72,40 70,54 C68,64 60,66 56,58 C53,51 53,36 58,34 Z" fill="#111"/>
              <ellipse cx="42" cy="36" rx="2.4" ry="4" fill="#111"/>
              <path d="M26,57 Q38,63 47,53" fill="none" stroke="#111" stroke-width="3.2" stroke-linecap="round"/>
            </svg>
          </div>
          <div class="min-w-[96px] sm:min-w-[130px]">
            <div class="flex items-center justify-between text-[11px] sm:text-xs font-extrabold">
              <span class="text-amber-300">SNOOPY 3D</span>
              <span id="ageDisplay" class="bg-red-600 text-white px-1.5 py-0.5 rounded-full text-[10px]">1 Tuổi</span>
            </div>
            <div class="w-full h-1.5 bg-slate-700/90 rounded-full mt-1 overflow-hidden">
              <div id="expBar" class="h-full bg-gradient-to-r from-amber-400 to-yellow-300 transition-all duration-300" style="width: 10%;"></div>
            </div>
            <div class="flex justify-between text-[9px] sm:text-[10px] text-slate-300 mt-0.5">
              <span id="expText">10/100</span>
              <span>Max: 101</span>
            </div>
          </div>
        </div>

        <!-- Survival Bars -->
        <div class="glass-panel rounded-2xl px-2 py-1 sm:px-3.5 sm:py-1.5 flex items-center gap-2 sm:gap-3.5 pointer-events-auto shadow-lg">
          <div class="flex flex-col items-center min-w-[40px] sm:min-w-[52px]">
            <div class="flex items-center gap-0.5 text-[11px] sm:text-xs font-bold text-orange-300">
              <span>🍗</span>
              <span id="hungerVal">80%</span>
            </div>
            <div class="w-full h-1.5 bg-slate-700 rounded-full mt-0.5 overflow-hidden">
              <div id="hungerBar" class="h-full bg-orange-400 transition-all duration-300" style="width: 80%;"></div>
            </div>
            <span class="text-[9px] text-slate-300">Độ no</span>
          </div>

          <div class="flex flex-col items-center min-w-[40px] sm:min-w-[52px]">
            <div class="flex items-center gap-0.5 text-[11px] sm:text-xs font-bold text-sky-300">
              <span>💤</span>
              <span id="energyVal">85%</span>
            </div>
            <div class="w-full h-1.5 bg-slate-700 rounded-full mt-0.5 overflow-hidden">
              <div id="energyBar" class="h-full bg-sky-400 transition-all duration-300" style="width: 85%;"></div>
            </div>
            <span class="text-[9px] text-slate-300">Giấc ngủ</span>
          </div>

          <div class="flex flex-col items-center min-w-[40px] sm:min-w-[52px]">
            <div class="flex items-center gap-0.5 text-[11px] sm:text-xs font-bold text-pink-300">
              <span>❤️</span>
              <span id="happyVal">90%</span>
            </div>
            <div class="w-full h-1.5 bg-slate-700 rounded-full mt-0.5 overflow-hidden">
              <div id="happyBar" class="h-full bg-pink-400 transition-all duration-300" style="width: 90%;"></div>
            </div>
            <span class="text-[9px] text-slate-300">Vui vẻ</span>
          </div>

          <div class="flex flex-col items-center min-w-[40px] sm:min-w-[52px]">
            <div class="flex items-center gap-0.5 text-[11px] sm:text-xs font-bold text-teal-300">
              <span>✨</span>
              <span id="cleanVal">92%</span>
            </div>
            <div class="w-full h-1.5 bg-slate-700 rounded-full mt-0.5 overflow-hidden">
              <div id="cleanBar" class="h-full bg-teal-400 transition-all duration-300" style="width: 92%;"></div>
            </div>
            <span class="text-[9px] text-slate-300">Sạch sẽ</span>
          </div>
        </div>

        <!-- Account Badge, 3D Camera Angle, Clock & Nola ('N') Currency Sticker -->
        <div class="glass-panel rounded-2xl px-2 py-1 sm:px-3 sm:py-1.5 flex items-center gap-1.5 sm:gap-2 pointer-events-auto shadow-lg">
          <button type="button" onclick="cycleCameraAngle()" id="btnCamAngle" class="flex items-center gap-1 bg-amber-900/75 hover:bg-amber-800 border border-amber-400/60 px-2 py-1 rounded-xl text-[10px] sm:text-xs font-extrabold text-amber-200 cursor-pointer" title="Đổi góc quay 3D (Chính diện / Ngang / Sau lưng / Trên cao)">
            <span>🎥</span>
            <span id="camAngleLabel">3D Chuẩn</span>
          </button>

          <button type="button" onclick="openAccountModal()" id="btnAccountBadge" class="flex items-center gap-1 bg-indigo-900/70 hover:bg-indigo-800 border border-indigo-400/50 px-2 py-1 rounded-xl text-[10px] sm:text-xs font-extrabold text-indigo-200 cursor-pointer" title="Tài khoản & Lưu trữ">
            <span>👤</span>
            <span id="accountBadgeName">Khách</span>
          </button>

          <div class="flex items-center gap-1 bg-slate-900/80 px-2 py-1 rounded-xl border border-slate-700">
            <span id="clockIcon" class="text-xs sm:text-sm">☀️</span>
            <div>
              <div id="clockTime" class="text-[11px] sm:text-xs font-extrabold text-emerald-300 leading-none">08:00</div>
              <div id="dayDisplay" class="text-[9px] text-slate-400 leading-none mt-0.5">Ngày 1</div>
            </div>
            <button id="btnFastTime" title="Tua nhanh thời gian" class="ml-0.5 text-[10px] bg-slate-800 hover:bg-slate-700 px-1 py-0.5 rounded text-amber-300 font-bold">⏩</button>
          </div>

          <div class="flex items-center gap-1 bg-amber-500/20 border border-amber-400/60 px-2 py-1 rounded-xl shadow-inner" title="Đơn vị tiền tệ: Nola (N)">
            <span class="nola-sticker w-5 h-5 sm:w-6 sm:h-6 rounded-full flex items-center justify-center text-[10px] sm:text-xs font-black shrink-0">N</span>
            <div class="leading-none">
              <span id="coinDisplay" class="text-xs sm:text-sm font-extrabold text-amber-300">65</span>
              <span class="text-[9px] font-extrabold text-amber-200/90 ml-0.5">Nola</span>
            </div>
          </div>
        </div>
      </div>

      <!-- Hungry / Sleep Warning Banners -->
      <div id="hungerAlertBanner" class="hidden mx-auto glass-panel border-orange-400 bg-orange-950/95 text-orange-200 px-3.5 py-1 rounded-full text-xs font-bold shadow-xl flex items-center gap-2 pointer-events-auto">
        <span>🍗 Gâu gâu! Snoopy đang đói bụng lắm rồi! Hãy cho Snoopy ăn tại Bàn ăn nhé!</span>
        <button onclick="openDiningTableModal()" class="bg-amber-400 text-slate-900 px-2.5 py-0.5 rounded-full text-xs font-extrabold hover:bg-amber-300">Cho ăn ngay</button>
      </div>

      <div id="sleepAlertBanner" class="hidden mx-auto glass-panel border-amber-400 bg-indigo-950/95 text-amber-200 px-3.5 py-1 rounded-full text-xs font-bold shadow-xl flex items-center gap-2 pointer-events-auto animate-bounce">
        <span>🌙 Đã tối (21:00) hoặc Snoopy đã buồn ngủ! Hãy đưa Snoopy về Phòng ngủ!</span>
        <button onclick="switchScene(1)" class="bg-amber-400 text-slate-900 px-2.5 py-0.5 rounded-full text-xs font-extrabold hover:bg-amber-300">Về Phòng Ngủ</button>
      </div>
    </div>

    <!-- ==================== LEFT SLIDE-OUT TOOLBAR WITH TRIANGLE BUTTON (▶ / ◀) ==================== -->
    <div id="leftToolbarDrawer" class="z-30 flex items-center pointer-events-none">
      <div class="pointer-events-auto glass-panel border-l-0 border-amber-400/45 bg-slate-950/92 rounded-r-3xl p-2 shadow-2xl flex flex-col gap-1 max-h-[calc(100vh-134px)] overflow-y-auto w-[154px] sm:w-[178px]">
        <div class="flex items-center justify-between px-1">
          <span class="text-[10px] font-extrabold uppercase tracking-wider text-amber-300">Khu Vực (8 Cảnh 3D)</span>
          <span id="currentSceneBadge" class="text-[10px] font-bold text-emerald-300 truncate max-w-[68px]">Ngoài trời</span>
        </div>
        <div class="grid grid-cols-1 gap-0.5">
          <button type="button" onclick="switchScene(0)" id="navScene0" class="scene-btn btn-festive w-full px-2 py-1 rounded-xl text-[11px] sm:text-xs font-bold flex items-center gap-1.5 border border-emerald-400 bg-emerald-600/85 text-white shadow cursor-pointer">
            <span class="text-sm leading-none">🌲</span>
            <span>Ngoài trời</span>
          </button>
          <button type="button" onclick="switchScene(1)" id="navScene1" class="scene-btn btn-festive w-full px-2 py-1 rounded-xl text-[11px] sm:text-xs font-bold flex items-center gap-1.5 border border-transparent text-slate-300 hover:bg-slate-800 cursor-pointer">
            <span class="text-sm leading-none">🛏️</span>
            <span>Phòng ngủ</span>
          </button>
          <button type="button" onclick="switchScene(2)" id="navScene2" class="scene-btn btn-festive w-full px-2 py-1 rounded-xl text-[11px] sm:text-xs font-bold flex items-center gap-1.5 border border-transparent text-slate-300 hover:bg-slate-800 cursor-pointer">
            <span class="text-sm leading-none">🍳</span>
            <span>Nhà bếp</span>
          </button>
          <button type="button" onclick="switchScene(3)" id="navScene3" class="scene-btn btn-festive w-full px-2 py-1 rounded-xl text-[11px] sm:text-xs font-bold flex items-center gap-1.5 border border-transparent text-slate-300 hover:bg-slate-800 cursor-pointer">
            <span class="text-sm leading-none">🌱</span>
            <span>Khu vườn</span>
          </button>
          <button type="button" onclick="switchScene(4)" id="navScene4" class="scene-btn btn-festive w-full px-2 py-1 rounded-xl text-[11px] sm:text-xs font-bold flex items-center gap-1.5 border border-transparent text-slate-300 hover:bg-slate-800 cursor-pointer">
            <span class="text-sm leading-none">🛒</span>
            <span>Siêu thị</span>
          </button>
          <button type="button" onclick="switchScene(5)" id="navScene5" class="scene-btn btn-festive w-full px-2 py-1 rounded-xl text-[11px] sm:text-xs font-bold flex items-center gap-1.5 border border-transparent text-slate-300 hover:bg-slate-800 cursor-pointer">
            <span class="text-sm leading-none">👗</span>
            <span>Phòng thay đồ</span>
          </button>
          <button type="button" onclick="switchScene(6)" id="navScene6" class="scene-btn btn-festive w-full px-2 py-1 rounded-xl text-[11px] sm:text-xs font-bold flex items-center gap-1.5 border border-transparent text-slate-300 hover:bg-slate-800 cursor-pointer">
            <span class="text-sm leading-none">🚀</span>
            <span>Bệ phóng Artemis</span>
          </button>
          <button type="button" onclick="switchScene(7)" id="navScene7" class="scene-btn btn-festive w-full px-2 py-1 rounded-xl text-[11px] sm:text-xs font-bold flex items-center gap-1.5 border border-transparent text-slate-300 hover:bg-slate-800 cursor-pointer">
            <span class="text-sm leading-none">🌕</span>
            <span>Mặt Trăng</span>
          </button>
        </div>

        <div class="h-px bg-white/15 my-0.5 shrink-0"></div>

        <!-- Context Quick Action Button -->
        <button type="button" id="btnContextAreaAction" onclick="triggerContextAreaAction()" class="btn-festive w-full bg-gradient-to-r from-amber-500 to-orange-500 hover:brightness-110 text-slate-950 px-2 py-1.5 rounded-xl text-[11px] sm:text-xs font-extrabold flex items-center justify-center gap-1 shadow-md cursor-pointer shrink-0">
          <span id="ctxAreaIcon" class="text-sm leading-none">🎆</span>
          <span id="ctxAreaLabel">Bắn pháo hoa</span>
        </button>

        <div class="h-px bg-white/15 my-0.5 shrink-0"></div>

        <div class="text-[10px] font-extrabold uppercase tracking-wider text-amber-300 px-1">Thời Trang & Chăm Sóc</div>
        <div class="flex flex-col gap-0.5">
          <button type="button" onclick="openWardrobeModal()" class="btn-festive w-full bg-fuchsia-600/85 hover:bg-fuchsia-500 border border-fuchsia-400/60 px-2 py-1 rounded-xl text-[11px] sm:text-xs font-extrabold text-white flex items-center justify-between cursor-pointer">
            <span class="flex items-center gap-1">
              <span>👗</span>
              <span>Thay đồ & Son</span>
            </span>
            <span class="text-[9px] bg-white/20 px-1 rounded">3D</span>
          </button>

          <button type="button" onclick="openStyleShopModal()" class="btn-festive w-full bg-amber-600/85 hover:bg-amber-500 border border-amber-300/60 px-2 py-1 rounded-xl text-[11px] sm:text-xs font-extrabold text-white flex items-center justify-between cursor-pointer">
            <span class="flex items-center gap-1">
              <span>💎</span>
              <span>Shop Đồ & Chơi</span>
            </span>
            <span class="text-[9px] text-amber-200">Nola</span>
          </button>

          <button type="button" onclick="openDiningTableModal()" class="btn-festive w-full bg-amber-500/25 hover:bg-amber-500/40 border border-amber-400/60 px-2 py-1 rounded-xl text-[11px] sm:text-xs font-extrabold text-amber-200 flex items-center justify-between cursor-pointer">
            <span class="flex items-center gap-1">
              <span>🍽️</span>
              <span>Bàn ăn</span>
            </span>
            <span id="foodCountBadge" class="bg-amber-400 text-slate-950 text-[10px] font-black px-1.5 rounded-full">2</span>
          </button>

          <button type="button" onclick="groomSnoopy()" class="btn-festive w-full bg-teal-600/80 hover:bg-teal-500 border border-teal-400/60 px-2 py-1 rounded-xl text-[11px] sm:text-xs font-extrabold text-white flex items-center gap-1.5 cursor-pointer">
            <span>🛁</span>
            <span>Tắm & Chải lông</span>
          </button>

          <button type="button" id="btnSleepToggle" onclick="toggleSleepState()" class="btn-festive w-full bg-indigo-600/85 hover:bg-indigo-500 border border-indigo-400/60 px-2 py-1 rounded-xl text-[11px] sm:text-xs font-extrabold text-white flex items-center gap-1.5 cursor-pointer">
            <span>💤</span>
            <span>Đi ngủ</span>
          </button>

          <button type="button" onclick="openDailyGift()" class="btn-festive w-full bg-rose-600/85 hover:bg-rose-500 border border-rose-400/60 px-2 py-1 rounded-xl text-[11px] sm:text-xs font-extrabold text-white flex items-center justify-between cursor-pointer">
            <span class="flex items-center gap-1">
              <span>🎁</span>
              <span>Mở quà</span>
            </span>
            <span id="giftReadyDot" class="w-2 h-2 rounded-full bg-amber-300 animate-ping"></span>
          </button>

          <button type="button" onclick="openModal('questModal')" class="btn-festive w-full bg-red-600/85 hover:bg-red-500 border border-red-400/60 px-2 py-1 rounded-xl text-[11px] sm:text-xs font-extrabold text-white flex items-center justify-between cursor-pointer">
            <span class="flex items-center gap-1">
              <span>📋</span>
              <span>Nhiệm vụ</span>
            </span>
            <span id="questBadge" class="bg-amber-400 text-slate-900 text-[10px] font-black px-1.5 rounded-full">!</span>
          </button>

          <button type="button" onclick="openModal('minigameModal'); startMinigame('xo');" class="btn-festive w-full bg-purple-600/85 hover:bg-purple-500 border border-purple-400/60 px-2 py-1 rounded-xl text-[11px] sm:text-xs font-extrabold text-white flex items-center justify-between cursor-pointer">
            <span class="flex items-center gap-1">
              <span>🎮</span>
              <span>Trò chơi</span>
            </span>
            <span class="text-[10px] font-black text-amber-300">+5N</span>
          </button>

          <button type="button" onclick="openAccountModal()" class="btn-festive w-full bg-cyan-700/85 hover:bg-cyan-600 border border-cyan-400/60 px-2 py-1 rounded-xl text-[11px] sm:text-xs font-extrabold text-white flex items-center justify-between cursor-pointer">
            <span class="flex items-center gap-1">
              <span>🔐</span>
              <span>Tài khoản</span>
            </span>
            <span class="text-[9px] text-cyan-200">Lưu</span>
          </button>

          <button type="button" id="btnAudio" class="btn-festive w-full bg-emerald-600 hover:bg-emerald-500 px-2 py-1 rounded-xl text-[11px] sm:text-xs font-extrabold text-white flex items-center gap-1.5 shadow cursor-pointer">
            <span id="audioIcon">🔇</span>
            <span id="audioLabel">Nhạc nền</span>
          </button>
        </div>
      </div>

      <!-- Triangle Pull-Tab Handle Button (▶ / ◀) -->
      <button type="button" id="btnToggleLeftDrawer" onclick="toggleLeftDrawer()" aria-label="Mở hoặc thu gọn thanh công cụ" title="Bấm để mở / thu gọn thanh công cụ" class="pointer-events-auto glass-panel border-l-0 border-2 border-amber-400 bg-slate-900/95 hover:bg-amber-400 hover:text-slate-950 text-amber-300 w-9 h-[64px] rounded-r-2xl shadow-2xl flex items-center justify-center cursor-pointer transition-colors shrink-0">
        <svg id="drawerTriangleSvg" viewBox="0 0 24 24" class="w-5 h-5 fill-current transition-transform duration-300 rotate-180">
          <polygon points="5,3 21,12 5,21" />
        </svg>
      </button>
    </div>

    <!-- Bottom-Right Compact Movement D-Pad -->
    <div class="fixed bottom-2.5 right-2.5 z-20 flex items-center gap-1 glass-panel p-1 rounded-2xl shadow-xl">
      <button id="btnTouchLeft" class="btn-festive w-9 h-8 sm:w-10 sm:h-9 rounded-xl bg-slate-800/90 hover:bg-slate-700 active:bg-amber-500/40 border border-slate-600 flex items-center justify-center text-xs font-extrabold" title="Đi sang trái (Phím A)">◀ A</button>
      <button id="btnTouchJump" class="btn-festive w-10 h-8 sm:w-11 sm:h-9 rounded-xl bg-slate-800/90 hover:bg-slate-700 active:bg-emerald-500/40 border border-slate-600 flex items-center justify-center text-xs font-extrabold text-emerald-300" title="Nhảy (Phím S / Space)">▲ S</button>
      <button id="btnTouchRight" class="btn-festive w-9 h-8 sm:w-10 sm:h-9 rounded-xl bg-slate-800/90 hover:bg-slate-700 active:bg-amber-500/40 border border-slate-600 flex items-center justify-center text-xs font-extrabold" title="Đi sang phải (Phím D / B)">B ▶</button>
    </div>

    <!-- Toast Notification Container -->
    <div id="toastContainer" class="fixed top-20 left-1/2 -translate-x-1/2 z-50 pointer-events-none flex flex-col items-center gap-1"></div>
  </div>

  <!-- ==================== MODALS ==================== -->

  <!-- ACCOUNT LOGIN / REGISTER MODAL -->
  <div id="accountModal" class="fixed inset-0 z-50 hidden bg-black/80 backdrop-blur-md flex items-center justify-center p-2 sm:p-4">
    <div class="glass-panel bg-slate-900/95 border-cyan-400/50 rounded-3xl w-full max-w-md overflow-hidden shadow-2xl">
      <div class="px-4 py-3 border-b border-slate-700 flex items-center justify-between bg-gradient-to-r from-cyan-900/80 to-indigo-900/70">
        <div class="flex items-center gap-2">
          <span class="text-2xl">🔐</span>
          <div>
            <h2 class="text-base font-extrabold text-cyan-200">Tài Khoản & Lưu Trữ Hành Trình</h2>
            <p class="text-[11px] text-slate-300">Đăng nhập / Tạo tài khoản để lưu tiến trình chơi</p>
          </div>
        </div>
        <button onclick="closeModal('accountModal')" class="w-8 h-8 rounded-full bg-slate-800 hover:bg-red-600 flex items-center justify-center font-bold">✕</button>
      </div>

      <div class="p-4 space-y-3">
        <div id="accountStatusBox" class="bg-slate-800/90 border border-slate-700 rounded-2xl p-2.5 text-xs flex items-center justify-between">
          <div>
            Trạng thái: <b id="accountCurrentUserLabel" class="text-amber-300">Chưa đăng nhập (Khách)</b>
          </div>
          <button type="button" onclick="saveAccountProgress(true)" class="bg-emerald-600 hover:bg-emerald-500 text-white px-2.5 py-1 rounded-lg text-[11px] font-extrabold">💾 Lưu ngay</button>
        </div>

        <div class="space-y-2">
          <label class="block text-xs font-bold text-slate-300">Tên tài khoản</label>
          <input id="accUsernameInput" type="text" placeholder="Ví dụ: snoopy_fan_2026" class="w-full px-3 py-2 rounded-xl bg-slate-800 border border-slate-600 text-sm text-white focus:outline-none focus:border-cyan-400" />
          <label class="block text-xs font-bold text-slate-300">Mật khẩu</label>
          <input id="accPasswordInput" type="password" placeholder="Nhập mật khẩu..." class="w-full px-3 py-2 rounded-xl bg-slate-800 border border-slate-600 text-sm text-white focus:outline-none focus:border-cyan-400" />
        </div>

        <div class="grid grid-cols-2 gap-2 pt-1">
          <button type="button" onclick="handleAccountAuth('login')" class="py-2 rounded-xl bg-cyan-600 hover:bg-cyan-500 text-white text-xs font-extrabold cursor-pointer">🔑 Đăng nhập</button>
          <button type="button" onclick="handleAccountAuth('register')" class="py-2 rounded-xl bg-amber-400 hover:bg-amber-300 text-slate-950 text-xs font-extrabold cursor-pointer">✨ Tạo tài khoản mới</button>
        </div>

        <div id="accountSavedList" class="text-[11px] text-slate-400 pt-1"></div>
      </div>
    </div>
  </div>

  <!-- WARDROBE, OUTFITS & MAKEUP STUDIO MODAL (WITH LIVE 360° 3D SNOOPY PREVIEW) -->
  <div id="wardrobeModal" class="fixed inset-0 z-40 hidden bg-black/80 backdrop-blur-md flex items-center justify-center p-2 sm:p-4">
    <div class="glass-panel bg-slate-900/95 border-fuchsia-400/50 rounded-3xl w-full max-w-4xl max-h-[92vh] flex flex-col overflow-hidden shadow-2xl">
      <div class="px-4 py-3 border-b border-slate-700 flex items-center justify-between bg-gradient-to-r from-fuchsia-900/80 to-indigo-900/70">
        <div class="flex items-center gap-2.5">
          <span class="text-2xl">👗</span>
          <div>
            <h2 class="text-base sm:text-lg font-extrabold text-fuchsia-200">Phòng Thay Đồ & Trang Điểm 3D Cho Snoopy</h2>
            <p class="text-xs text-slate-300">Xoay 360° ngắm mô hình 3D Snoopy mặc Vest, Đầm, Áo dài, NASA, Nón lá, Nơ, Cà vạt & Trang điểm!</p>
          </div>
        </div>
        <button onclick="closeModal('wardrobeModal')" class="w-8 h-8 rounded-full bg-slate-800 hover:bg-red-600 flex items-center justify-center font-bold">✕</button>
      </div>

      <div class="p-3 sm:p-4 overflow-y-auto grid grid-cols-1 md:grid-cols-12 gap-3 sm:gap-4">
        <div class="md:col-span-5 bg-slate-800/80 border border-slate-700 rounded-2xl p-3 flex flex-col items-center justify-between">
          <div class="text-xs font-extrabold text-amber-300 mb-1">✨ Xem Trước Mô Hình 3D (Kéo để xoay 360°)</div>
          <canvas id="wardrobePreviewCanvas" width="270" height="240" class="rounded-2xl bg-[#383838] border border-slate-600 cursor-grab active:cursor-grabbing touch-none"></canvas>
          <div class="w-full grid grid-cols-3 gap-1.5 mt-2">
            <button onclick="clearOutfit()" class="py-1.5 rounded-xl bg-slate-700 hover:bg-slate-600 text-[11px] font-bold">Tháo đồ</button>
            <button onclick="clearMakeup()" class="py-1.5 rounded-xl bg-slate-700 hover:bg-slate-600 text-[11px] font-bold">Tẩy trang</button>
            <button onclick="randomizeStyle()" class="py-1.5 rounded-xl bg-fuchsia-600 hover:bg-fuchsia-500 text-[11px] font-extrabold">🎲 Phối ngẫu nhiên</button>
          </div>
        </div>

        <div class="md:col-span-7 flex flex-col gap-2.5">
          <div class="flex gap-1.5 bg-slate-800 p-1.5 rounded-2xl border border-slate-700">
            <button onclick="switchWardrobeTab('outfits')" id="wTab_outfits" class="flex-1 py-1.5 rounded-xl text-xs font-extrabold bg-fuchsia-600 text-white">👔 Trang Phục</button>
            <button onclick="switchWardrobeTab('accessories')" id="wTab_accessories" class="flex-1 py-1.5 rounded-xl text-xs font-extrabold bg-slate-700 text-slate-200">🎩 Nón & Phụ Kiện</button>
            <button onclick="switchWardrobeTab('makeup')" id="wTab_makeup" class="flex-1 py-1.5 rounded-xl text-xs font-extrabold bg-slate-700 text-slate-200">💄 Trang Điểm (Son & Màu)</button>
          </div>

          <div id="wardrobeContentArea" class="bg-slate-800/60 border border-slate-700 rounded-2xl p-3 max-h-[52vh] overflow-y-auto space-y-3"></div>
        </div>
      </div>
    </div>
  </div>

  <!-- JEWELRY, TOYS, ROCKET BOOSTER & STYLE SHOP MODAL -->
  <div id="styleShopModal" class="fixed inset-0 z-40 hidden bg-black/80 backdrop-blur-sm flex items-center justify-center p-3">
    <div class="glass-panel bg-slate-900/95 border-amber-400/50 rounded-3xl w-full max-w-4xl max-h-[88vh] flex flex-col overflow-hidden shadow-2xl">
      <div class="p-4 border-b border-slate-700 flex items-center justify-between bg-gradient-to-r from-amber-900/80 to-purple-900/70">
        <div class="flex items-center gap-2.5">
          <span class="text-2xl">🎅</span>
          <div>
            <h2 class="text-base sm:text-lg font-extrabold text-amber-300">Cửa Hàng Đồ Chơi, Trang Sức & Linh Kiện Tên Lửa</h2>
            <p class="text-xs text-slate-300 flex items-center gap-1.5">
              Số dư: <b id="styleShopCoinText" class="text-amber-300">0</b>
              <span class="nola-sticker w-4 h-4 rounded-full inline-flex items-center justify-center text-[9px] font-black">N</span>
              <span>Nola</span>
            </p>
          </div>
        </div>
        <button onclick="closeModal('styleShopModal')" class="w-8 h-8 rounded-full bg-slate-800 hover:bg-red-600 flex items-center justify-center font-bold">✕</button>
      </div>
      <div id="styleShopBody" class="p-4 overflow-y-auto space-y-5"></div>
    </div>
  </div>

  <!-- CLOSE-UP DINING TABLE MODAL -->
  <div id="diningModal" class="fixed inset-0 z-40 hidden bg-black/80 backdrop-blur-md flex items-center justify-center p-2 sm:p-4">
    <div class="glass-panel bg-slate-900/95 border-amber-400/50 rounded-3xl w-full max-w-3xl max-h-[92vh] flex flex-col overflow-hidden shadow-2xl">
      <div class="px-4 py-3 border-b border-slate-700 flex items-center justify-between bg-gradient-to-r from-red-900/75 to-amber-900/55">
        <div class="flex items-center gap-2.5">
          <span class="text-2xl">🍽️</span>
          <div>
            <h2 class="text-base sm:text-lg font-extrabold text-amber-300">Bàn Ăn Giáng Sinh (Góc Cận Cảnh)</h2>
            <p class="text-xs text-slate-200">Chọn món bày lên đĩa, sau đó kéo chiếc muỗng múc từng miếng đút cho Snoopy!</p>
          </div>
        </div>
        <button onclick="closeDiningTableModal()" class="w-8 h-8 rounded-full bg-slate-800 hover:bg-red-600 flex items-center justify-center font-bold">✕</button>
      </div>

      <div class="relative w-full bg-amber-950/40 flex flex-col items-center justify-center">
        <canvas id="diningCanvas" width="720" height="360" class="w-full max-h-[54vh] block cursor-grab active:cursor-grabbing touch-none"></canvas>
        <div id="diningHintBanner" class="absolute top-2.5 left-1/2 -translate-x-1/2 bg-slate-950/80 border border-amber-400/50 px-3.5 py-1 rounded-full text-xs font-extrabold text-amber-200 shadow-lg pointer-events-none whitespace-nowrap">
          👇 Chọn một món ăn bên dưới để bày lên đĩa!
        </div>
      </div>

      <div class="p-3 bg-slate-950/85 border-t border-slate-700">
        <div class="flex items-center justify-between mb-2">
          <span class="text-xs font-extrabold text-amber-300">🍱 Khay món ăn của bạn (Bấm để bày ra đĩa):</span>
          <button onclick="closeDiningTableModal(); switchScene(2); openKitchenModal();" class="text-[11px] bg-orange-500 hover:bg-orange-400 text-slate-950 font-extrabold px-2.5 py-1 rounded-lg">👨‍🍳 Vào Bếp Nấu Thêm</button>
        </div>
        <div id="diningInventoryList" class="flex items-center gap-2 overflow-x-auto pb-1 min-h-[54px]"></div>
      </div>
    </div>
  </div>

  <!-- FRIDGE & KITCHEN COOKING MODAL -->
  <div id="kitchenModal" class="fixed inset-0 z-40 hidden bg-black/75 backdrop-blur-sm flex items-center justify-center p-3">
    <div class="glass-panel bg-slate-900/95 border-amber-500/40 rounded-3xl w-full max-w-4xl max-h-[88vh] flex flex-col overflow-hidden shadow-2xl">
      <div class="p-4 border-b border-slate-700 flex items-center justify-between bg-gradient-to-r from-red-900/60 to-amber-900/40">
        <div class="flex items-center gap-2">
          <span class="text-2xl">👨‍🍳</span>
          <div>
            <h2 class="text-base sm:text-lg font-extrabold text-amber-300">Nhà Bếp & Tủ Lạnh Giáng Sinh</h2>
            <p class="text-xs text-slate-300">Lấy nguyên liệu từ tủ lạnh và nấu 12 món ăn ngon cho Snoopy</p>
          </div>
        </div>
        <button onclick="closeModal('kitchenModal')" class="w-8 h-8 rounded-full bg-slate-800 hover:bg-red-600 flex items-center justify-center font-bold">✕</button>
      </div>

      <div class="p-4 overflow-y-auto grid grid-cols-1 md:grid-cols-12 gap-4">
        <div class="md:col-span-5 bg-slate-800/70 rounded-2xl p-3 border border-slate-700">
          <h3 class="text-sm font-extrabold text-sky-300 mb-2 flex items-center justify-between">
            <span>🧊 Tủ lạnh nguyên liệu</span>
            <button onclick="closeModal('kitchenModal'); switchScene(4);" class="text-[11px] bg-emerald-600 hover:bg-emerald-500 text-white px-2 py-0.5 rounded-lg">+ Đi Siêu thị</button>
          </h3>
          <div id="fridgeGrid" class="grid grid-cols-3 gap-2"></div>
        </div>

        <div class="md:col-span-7 bg-slate-800/70 rounded-2xl p-3 border border-slate-700">
          <h3 class="text-sm font-extrabold text-orange-300 mb-2">🍳 Công Thức Nấu Ăn (12 Món)</h3>
          <div id="recipeList" class="grid grid-cols-1 sm:grid-cols-2 gap-2.5 max-h-[52vh] overflow-y-auto pr-1"></div>
        </div>
      </div>
    </div>
  </div>

  <!-- SUPERMARKET SHELF MODAL -->
  <div id="shopModal" class="fixed inset-0 z-40 hidden bg-black/75 backdrop-blur-sm flex items-center justify-center p-3">
    <div class="glass-panel bg-slate-900/95 border-emerald-500/40 rounded-3xl w-full max-w-4xl max-h-[88vh] flex flex-col overflow-hidden shadow-2xl">
      <div class="p-4 border-b border-slate-700 flex items-center justify-between bg-gradient-to-r from-emerald-900/80 to-red-900/60">
        <div class="flex items-center gap-2.5">
          <span class="text-2xl">🛍️</span>
          <div>
            <h2 class="text-base sm:text-lg font-extrabold text-emerald-300">Kệ Hàng Siêu Thị Giáng Sinh</h2>
            <p class="text-xs text-slate-300 flex items-center gap-1.5">
              Số dư hiện tại: <b id="shopCoinText" class="text-amber-300">0</b>
              <span class="nola-sticker w-4 h-4 rounded-full inline-flex items-center justify-center text-[9px] font-black">N</span>
              <span>Nola</span>
            </p>
          </div>
        </div>
        <button onclick="closeModal('shopModal')" class="w-8 h-8 rounded-full bg-slate-800 hover:bg-red-600 flex items-center justify-center font-bold">✕</button>
      </div>

      <div class="p-4 overflow-y-auto space-y-5">
        <div>
          <h3 class="text-sm font-extrabold text-rose-300 mb-2 flex items-center gap-1.5">
            <span>🍰</span>
            <span>Quầy Bánh & Đồ Ăn Sẵn (Bày lên bàn ăn ngay)</span>
          </h3>
          <div id="shopReadyFoodGrid" class="grid grid-cols-2 sm:grid-cols-4 gap-2.5"></div>
        </div>

        <div>
          <h3 class="text-sm font-extrabold text-amber-300 mb-2 flex items-center gap-1.5">
            <span>🥩</span>
            <span>Quầy Nguyên Liệu Nấu Ăn (Lưu vào Tủ lạnh)</span>
          </h3>
          <div id="shopIngredientsGrid" class="grid grid-cols-2 sm:grid-cols-4 gap-2.5"></div>
        </div>

        <div>
          <h3 class="text-sm font-extrabold text-lime-300 mb-2 flex items-center gap-1.5">
            <span>🌱</span>
            <span>Quầy Hạt Giống Trồng Vườn</span>
          </h3>
          <div id="shopSeedsGrid" class="grid grid-cols-2 sm:grid-cols-3 gap-2.5"></div>
        </div>
      </div>
    </div>
  </div>

  <!-- GARDEN PLANTING MODAL -->
  <div id="gardenModal" class="fixed inset-0 z-40 hidden bg-black/75 backdrop-blur-sm flex items-center justify-center p-3">
    <div class="glass-panel bg-slate-900/95 border-lime-500/40 rounded-3xl w-full max-w-2xl max-h-[85vh] flex flex-col overflow-hidden shadow-2xl">
      <div class="p-4 border-b border-slate-700 flex items-center justify-between bg-gradient-to-r from-lime-900/60 to-emerald-900/60">
        <div class="flex items-center gap-2">
          <span class="text-2xl">🌻</span>
          <div>
            <h2 class="text-base sm:text-lg font-extrabold text-lime-300">Chăm Sóc Khu Vườn</h2>
            <p class="text-xs text-slate-300">Gieo hạt, tưới nước và thu hoạch nông sản tươi sạch (Cẩn thận dính bùn nhé!)</p>
          </div>
        </div>
        <button onclick="closeModal('gardenModal')" class="w-8 h-8 rounded-full bg-slate-800 hover:bg-red-600 flex items-center justify-center font-bold">✕</button>
      </div>
      <div class="p-4 overflow-y-auto space-y-4">
        <div id="gardenPlotsUI" class="grid grid-cols-2 sm:grid-cols-3 gap-3"></div>
        <div class="bg-slate-800/80 p-3 rounded-2xl border border-slate-700">
          <div class="text-xs font-bold text-slate-300 mb-2">Túi hạt giống của bạn (Chọn loại hạt để gieo):</div>
          <div id="seedBagUI" class="flex flex-wrap gap-2"></div>
        </div>
      </div>
    </div>
  </div>

  <!-- QUESTS MODAL -->
  <div id="questModal" class="fixed inset-0 z-40 hidden bg-black/75 backdrop-blur-sm flex items-center justify-center p-3">
    <div class="glass-panel bg-slate-900/95 border-red-500/40 rounded-3xl w-full max-w-xl max-h-[85vh] flex flex-col overflow-hidden shadow-2xl">
      <div class="p-4 border-b border-slate-700 flex items-center justify-between bg-gradient-to-r from-red-900/70 to-amber-900/50">
        <div class="flex items-center gap-2">
          <span class="text-2xl">📜</span>
          <div>
            <h2 class="text-base sm:text-lg font-extrabold text-amber-300">Bảng Nhiệm Vụ Giáng Sinh & Vũ Trụ</h2>
            <p class="text-xs text-slate-300">Hoàn thành nhiệm vụ để nhận thưởng Nola (N) & kinh nghiệm</p>
          </div>
        </div>
        <button onclick="closeModal('questModal')" class="w-8 h-8 rounded-full bg-slate-800 hover:bg-red-600 flex items-center justify-center font-bold">✕</button>
      </div>
      <div id="questListUI" class="p-4 overflow-y-auto space-y-2.5"></div>
    </div>
  </div>

  <!-- MINIGAMES HUB MODAL -->
  <div id="minigameModal" class="fixed inset-0 z-40 hidden bg-black/80 backdrop-blur-sm flex items-center justify-center p-3">
    <div class="glass-panel bg-slate-900/95 border-indigo-500/40 rounded-3xl w-full max-w-2xl max-h-[92vh] flex flex-col overflow-hidden shadow-2xl">
      <div class="p-3.5 border-b border-slate-700 flex items-center justify-between bg-gradient-to-r from-indigo-900/70 to-purple-900/50">
        <div class="flex items-center gap-2">
          <span class="text-2xl">🎮</span>
          <div>
            <h2 class="text-base sm:text-lg font-extrabold text-indigo-300">Khu Vui Chơi Giáng Sinh (6 Trò Chơi)</h2>
            <p class="text-xs text-slate-300 flex items-center gap-1">
              Thắng mỗi trò nhận <b class="text-amber-300">5+</b>
              <span class="nola-sticker w-4 h-4 rounded-full inline-flex items-center justify-center text-[9px] font-black">N</span>
              <span>Nola (Độ khó tăng dần!)</span>
            </p>
          </div>
        </div>
        <button onclick="closeMinigameModal()" class="w-8 h-8 rounded-full bg-slate-800 hover:bg-red-600 flex items-center justify-center font-bold">✕</button>
      </div>

      <div class="p-2 bg-slate-800/80 border-b border-slate-700 grid grid-cols-3 sm:grid-cols-6 gap-1.5">
        <button onclick="startMinigame('xo')" id="tabMg_xo" class="mg-tab px-2 py-1.5 rounded-xl text-[11px] font-bold bg-indigo-600 text-white">❌⭕ Cờ X-O</button>
        <button onclick="startMinigame('puzzle')" id="tabMg_puzzle" class="mg-tab px-2 py-1.5 rounded-xl text-[11px] font-bold bg-slate-700 text-slate-200">🧩 Xếp Hình</button>
        <button onclick="startMinigame('bounce')" id="tabMg_bounce" class="mg-tab px-2 py-1.5 rounded-xl text-[11px] font-bold bg-slate-700 text-slate-200">🏐 Chọi Bóng</button>
        <button onclick="startMinigame('snowball')" id="tabMg_snowball" class="mg-tab px-2 py-1.5 rounded-xl text-[11px] font-bold bg-slate-700 text-slate-200">❄️ Ném Tuyết</button>
        <button onclick="startMinigame('catch')" id="tabMg_catch" class="mg-tab px-2 py-1.5 rounded-xl text-[11px] font-bold bg-slate-700 text-slate-200">🎁 Hứng Quà</button>
        <button onclick="startMinigame('memory')" id="tabMg_memory" class="mg-tab px-2 py-1.5 rounded-xl text-[11px] font-bold bg-slate-700 text-slate-200">🃏 Lật Thẻ</button>
      </div>

      <div id="minigameBody" class="p-4 flex-1 overflow-y-auto flex flex-col items-center justify-center min-h-[340px]"></div>
    </div>
  </div>

  <script>
    /**
     * ============================================================================
     * 1. WEB AUDIO API - NHẠC NỀN GIÁNG SINH, TIẾNG SNOOPY KÊU ĐÓI & SFX
     * ============================================================================
     */
    class ChristmasAudio {
      constructor() {
        this.ctx = null;
        this.isPlaying = false;
        this.bgmTimer = null;
        this.noteIndex = 0;
        this.melody = [
          { f: 329.63, d: 0.24 }, { f: 329.63, d: 0.24 }, { f: 329.63, d: 0.48 },
          { f: 329.63, d: 0.24 }, { f: 329.63, d: 0.24 }, { f: 329.63, d: 0.48 },
          { f: 329.63, d: 0.24 }, { f: 392.00, d: 0.24 }, { f: 261.63, d: 0.34 }, { f: 293.66, d: 0.14 }, { f: 329.63, d: 0.78 },
          { f: 349.23, d: 0.24 }, { f: 349.23, d: 0.24 }, { f: 349.23, d: 0.34 }, { f: 349.23, d: 0.14 },
          { f: 349.23, d: 0.24 }, { f: 329.63, d: 0.24 }, { f: 329.63, d: 0.24 }, { f: 329.63, d: 0.24 },
          { f: 329.63, d: 0.24 }, { f: 293.66, d: 0.24 }, { f: 293.66, d: 0.24 }, { f: 329.63, d: 0.24 }, { f: 293.66, d: 0.48 }, { f: 392.00, d: 0.48 },
          { f: 0, d: 0.32 },
          { f: 261.63, d: 0.26 }, { f: 349.23, d: 0.26 }, { f: 349.23, d: 0.14 }, { f: 392.00, d: 0.14 }, { f: 349.23, d: 0.14 }, { f: 329.63, d: 0.14 },
          { f: 293.66, d: 0.26 }, { f: 293.66, d: 0.26 }, { f: 293.66, d: 0.26 },
          { f: 392.00, d: 0.26 }, { f: 392.00, d: 0.14 }, { f: 440.00, d: 0.14 }, { f: 392.00, d: 0.14 }, { f: 349.23, d: 0.14 },
          { f: 329.63, d: 0.26 }, { f: 261.63, d: 0.26 }, { f: 261.63, d: 0.26 },
          { f: 440.00, d: 0.26 }, { f: 440.00, d: 0.14 }, { f: 493.88, d: 0.14 }, { f: 440.00, d: 0.14 }, { f: 392.00, d: 0.14 },
          { f: 349.23, d: 0.26 }, { f: 293.66, d: 0.26 }, { f: 261.63, d: 0.14 }, { f: 261.63, d: 0.14 },
          { f: 293.66, d: 0.26 }, { f: 392.00, d: 0.26 }, { f: 329.63, d: 0.26 }, { f: 349.23, d: 0.62 },
          { f: 0, d: 0.45 }
        ];
      }

      init() {
        if (!this.ctx) {
          this.ctx = new (window.AudioContext || window.webkitAudioContext)();
        }
        if (this.ctx.state === 'suspended') {
          this.ctx.resume();
        }
      }

      toggle() {
        this.init();
        this.isPlaying = !this.isPlaying;
        const btn = document.getElementById('btnAudio');
        const icon = document.getElementById('audioIcon');
        const label = document.getElementById('audioLabel');
        if (this.isPlaying) {
          icon.textContent = '🎵';
          label.textContent = 'Đang phát';
          btn.classList.remove('bg-emerald-600', 'text-white');
          btn.classList.add('bg-amber-400', 'text-slate-950');
          this.playNextNote();
        } else {
          icon.textContent = '🔇';
          label.textContent = 'Nhạc nền';
          btn.classList.add('bg-emerald-600', 'text-white');
          btn.classList.remove('bg-amber-400', 'text-slate-950');
          clearTimeout(this.bgmTimer);
        }
      }

      playNextNote() {
        if (!this.isPlaying) return;
        const note = this.melody[this.noteIndex];
        this.noteIndex = (this.noteIndex + 1) % this.melody.length;

        if (note.f > 0 && this.ctx) {
          const now = this.ctx.currentTime;
          const osc = this.ctx.createOscillator();
          const harm = this.ctx.createOscillator();
          const gain = this.ctx.createGain();
          osc.type = 'triangle';
          harm.type = 'sine';
          osc.frequency.setValueAtTime(note.f * 2, now);
          harm.frequency.setValueAtTime(note.f * 4, now);

          gain.gain.setValueAtTime(0.001, now);
          gain.gain.exponentialRampToValueAtTime(0.055, now + 0.02);
          gain.gain.exponentialRampToValueAtTime(0.0008, now + note.d * 1.3);

          osc.connect(gain);
          harm.connect(gain);
          gain.connect(this.ctx.destination);
          osc.start(now);
          harm.start(now);
          osc.stop(now + note.d * 1.35);
          harm.stop(now + note.d * 1.35);
        }

        this.bgmTimer = setTimeout(() => this.playNextNote(), note.d * 940);
      }

      playHungryCry() {
        try {
          this.init();
          const now = this.ctx.currentTime;
          [0, 0.22].forEach((offset, idx) => {
            const osc = this.ctx.createOscillator();
            const gain = this.ctx.createGain();
            osc.type = 'triangle';
            const baseFreq = idx === 0 ? 430 : 490;
            osc.frequency.setValueAtTime(baseFreq, now + offset);
            osc.frequency.exponentialRampToValueAtTime(baseFreq * 1.32, now + offset + 0.07);
            osc.frequency.exponentialRampToValueAtTime(baseFreq * 0.72, now + offset + 0.18);

            gain.gain.setValueAtTime(0.001, now + offset);
            gain.gain.exponentialRampToValueAtTime(0.14, now + offset + 0.03);
            gain.gain.exponentialRampToValueAtTime(0.001, now + offset + 0.19);

            osc.connect(gain);
            gain.connect(this.ctx.destination);
            osc.start(now + offset);
            osc.stop(now + offset + 0.2);
          });
        } catch (e) {}
      }

      playSfx(type) {
        try {
          this.init();
          const now = this.ctx.currentTime;
          const osc = this.ctx.createOscillator();
          const gain = this.ctx.createGain();
          osc.connect(gain);
          gain.connect(this.ctx.destination);

          if (type === 'jump') {
            osc.type = 'sine';
            osc.frequency.setValueAtTime(260, now);
            osc.frequency.exponentialRampToValueAtTime(520, now + 0.16);
            gain.gain.setValueAtTime(0.12, now);
            gain.gain.exponentialRampToValueAtTime(0.001, now + 0.17);
            osc.start(now);
            osc.stop(now + 0.18);
          } else if (type === 'bonk') {
            osc.type = 'triangle';
            osc.frequency.setValueAtTime(620, now);
            osc.frequency.exponentialRampToValueAtTime(240, now + 0.14);
            gain.gain.setValueAtTime(0.15, now);
            gain.gain.exponentialRampToValueAtTime(0.001, now + 0.15);
            osc.start(now);
            osc.stop(now + 0.16);
          } else if (type === 'eat') {
            osc.type = 'triangle';
            osc.frequency.setValueAtTime(380, now);
            osc.frequency.setValueAtTime(520, now + 0.08);
            osc.frequency.setValueAtTime(660, now + 0.16);
            gain.gain.setValueAtTime(0.15, now);
            gain.gain.exponentialRampToValueAtTime(0.001, now + 0.26);
            osc.start(now);
            osc.stop(now + 0.27);
          } else if (type === 'coin' || type === 'win') {
            osc.type = 'sine';
            osc.frequency.setValueAtTime(587.33, now);
            osc.frequency.setValueAtTime(880, now + 0.09);
            gain.gain.setValueAtTime(0.14, now);
            gain.gain.exponentialRampToValueAtTime(0.001, now + 0.35);
            osc.start(now);
            osc.stop(now + 0.36);
          } else if (type === 'cook') {
            osc.type = 'sawtooth';
            osc.frequency.setValueAtTime(180, now);
            osc.frequency.linearRampToValueAtTime(320, now + 0.3);
            gain.gain.setValueAtTime(0.08, now);
            gain.gain.exponentialRampToValueAtTime(0.001, now + 0.32);
            osc.start(now);
            osc.stop(now + 0.33);
          } else if (type === 'throw') {
            osc.type = 'sine';
            osc.frequency.setValueAtTime(450, now);
            osc.frequency.exponentialRampToValueAtTime(160, now + 0.14);
            gain.gain.setValueAtTime(0.1, now);
            gain.gain.exponentialRampToValueAtTime(0.001, now + 0.15);
            osc.start(now);
            osc.stop(now + 0.16);
          } else if (type === 'firework') {
            osc.type = 'sine';
            osc.frequency.setValueAtTime(320, now);
            osc.frequency.exponentialRampToValueAtTime(980, now + 0.28);
            gain.gain.setValueAtTime(0.11, now);
            gain.gain.exponentialRampToValueAtTime(0.001, now + 0.32);
            osc.start(now);
            osc.stop(now + 0.34);
          } else if (type === 'bell') {
            osc.type = 'sine';
            osc.frequency.setValueAtTime(1046.5, now);
            osc.frequency.setValueAtTime(1318.5, now + 0.1);
            gain.gain.setValueAtTime(0.14, now);
            gain.gain.exponentialRampToValueAtTime(0.001, now + 0.45);
            osc.start(now);
            osc.stop(now + 0.46);
          } else if (type === 'rocket') {
            osc.type = 'sawtooth';
            osc.frequency.setValueAtTime(75, now);
            osc.frequency.exponentialRampToValueAtTime(340, now + 0.9);
            gain.gain.setValueAtTime(0.16, now);
            gain.gain.exponentialRampToValueAtTime(0.001, now + 1.0);
            osc.start(now);
            osc.stop(now + 1.02);
          }
        } catch (e) {}
      }
    }
    const audio = new ChristmasAudio();
    document.getElementById('btnAudio').addEventListener('click', () => audio.toggle());

    /**
     * ============================================================================
     * 2. DỮ LIỆU GAME: NGUYÊN LIỆU, 12 MÓN ĂN, TRANG PHỤC, TRANG ĐIỂM & ĐỒ CHƠI
     * ============================================================================
     */
    const INGREDIENTS = {
      flour:      { id: 'flour',      name: 'Bột mì',       icon: '🌾', price: 3, source: 'shop' },
      sugar:      { id: 'sugar',      name: 'Đường ngọt',   icon: '🍬', price: 2, source: 'shop' },
      egg:        { id: 'egg',        name: 'Trứng gà',     icon: '🥚', price: 3, source: 'shop' },
      milk:       { id: 'milk',       name: 'Sữa tươi',     icon: '🥛', price: 3, source: 'shop' },
      cheese:     { id: 'cheese',     name: 'Phô mai',      icon: '🧀', price: 4, source: 'shop' },
      meat:       { id: 'meat',       name: 'Thịt gà tây',  icon: '🍗', price: 6, source: 'shop' },
      salmon:     { id: 'salmon',     name: 'Cá hồi',       icon: '🐟', price: 7, source: 'shop' },
      choco:      { id: 'choco',      name: 'Socola',       icon: '🍫', price: 4, source: 'shop' },
      cream:      { id: 'cream',      name: 'Kem tươi',     icon: '🍦', price: 4, source: 'shop' },
      honey:      { id: 'honey',      name: 'Mật ong',      icon: '🍯', price: 4, source: 'shop' },
      strawberry: { id: 'strawberry', name: 'Dâu tây',      icon: '🍓', price: 5, source: 'garden' },
      carrot:     { id: 'carrot',     name: 'Cà rốt',       icon: '🥕', price: 3, source: 'garden' },
      tomato:     { id: 'tomato',     name: 'Cà chua',      icon: '🍅', price: 3, source: 'garden' },
      apple:      { id: 'apple',      name: 'Táo đỏ',       icon: '🍎', price: 4, source: 'garden' },
      pumpkin:    { id: 'pumpkin',    name: 'Bí đỏ',        icon: '🎃', price: 5, source: 'garden' },
      cabbage:    { id: 'cabbage',    name: 'Bắp cải',      icon: '🥬', price: 3, source: 'garden' }
    };

    const SEEDS = [
      { id: 'seed_strawberry', crop: 'strawberry', name: 'Hạt Dâu tây', icon: '🍓', price: 2 },
      { id: 'seed_carrot',     crop: 'carrot',     name: 'Hạt Cà rốt',  icon: '🥕', price: 1 },
      { id: 'seed_tomato',     crop: 'tomato',     name: 'Hạt Cà chua', icon: '🍅', price: 1 },
      { id: 'seed_apple',      crop: 'apple',      name: 'Cây Táo non', icon: '🍎', price: 2 },
      { id: 'seed_pumpkin',    crop: 'pumpkin',    name: 'Hạt Bí đỏ',   icon: '🎃', price: 2 },
      { id: 'seed_cabbage',    crop: 'cabbage',    name: 'Hạt Bắp cải', icon: '🥬', price: 1 }
    ];

    const RECIPES = [
      { id: 'gingerbread',  name: 'Bánh Quy Gừng Noel',      icon: '🍪', req: { flour: 1, sugar: 1, egg: 1 },        hunger: 24, happy: 12, exp: 36, shopPrice: 8 },
      { id: 'hot_choco',    name: 'Socola Nóng Marshmallow', icon: '☕', req: { milk: 1, choco: 1, sugar: 1 },     hunger: 21, happy: 18, exp: 33, shopPrice: 7 },
      { id: 'roast_turkey', name: 'Gà Tây Quay Giáng Sinh',  icon: '🍖', req: { meat: 1, carrot: 1, honey: 1 },     hunger: 45, happy: 24, exp: 66, shopPrice: 15 },
      { id: 'pumpkin_soup', name: 'Súp Bí Đỏ Kem Tươi',    icon: '🥣', req: { pumpkin: 1, milk: 1, cream: 1 },   hunger: 30, happy: 15, exp: 45, shopPrice: 10 },
      { id: 'straw_cake',   name: 'Bánh Kem Dâu Tây',      icon: '🎂', req: { flour: 1, strawberry: 1, cream: 1 }, hunger: 33, happy: 27, exp: 57, shopPrice: 12 },
      { id: 'cheese_pizza', name: 'Pizza Phô Mai Cà Chua', icon: '🍕', req: { flour: 1, cheese: 1, tomato: 1 },  hunger: 36, happy: 18, exp: 51, shopPrice: 11 },
      { id: 'salmon_steak', name: 'Cá Hồi Áp Chảo',        icon: '🍣', req: { salmon: 1, cabbage: 1, honey: 1 },  hunger: 39, happy: 18, exp: 60, shopPrice: 14 },
      { id: 'veggie_salad', name: 'Salad Rau Củ Tươi',     icon: '🥗', req: { cabbage: 1, tomato: 1, carrot: 1 },hunger: 21, happy: 12, exp: 33, shopPrice: 8 },
      { id: 'honey_pancake',name: 'Bánh Kếp Mật Ong',      icon: '🥞', req: { flour: 1, egg: 1, honey: 1 },      hunger: 27, happy: 18, exp: 42, shopPrice: 9 },
      { id: 'spaghetti',    name: 'Mì Ý Sốt Cà Chua',      icon: '🍝', req: { flour: 1, tomato: 1, cheese: 1 },  hunger: 30, happy: 15, exp: 48, shopPrice: 11 },
      { id: 'apple_pie',    name: 'Bánh Táo Nướng Quế',    icon: '🥧', req: { apple: 1, flour: 1, sugar: 1 },    hunger: 30, happy: 21, exp: 45, shopPrice: 10 },
      { id: 'snow_sundae',  name: 'Kem Tuyết Giáng Sinh',  icon: '🍨', req: { cream: 1, choco: 1, strawberry: 1 },hunger: 24, happy: 30, exp: 51, shopPrice: 12 }
    ];

    const OUTFITS = [
      { id: 'none',          name: 'Mặc định tự nhiên', icon: '🐶', type: 'none',     color: '#ffffff', accent: '#111111', price: 0 },
      { id: 'suit_navy',     name: 'Bộ Vest Xanh Đen',  icon: '🤵', type: 'suit',     color: '#1e293b', accent: '#f59e0b', price: 12 },
      { id: 'suit_crimson',  name: 'Vest Đỏ Noel',      icon: '🎩', type: 'suit',     color: '#991b1b', accent: '#fde047', price: 14 },
      { id: 'dress_pink',    name: 'Đầm Công Chúa Hồng', icon: '👗', type: 'dress',    color: '#f472b6', accent: '#fef08a', price: 12 },
      { id: 'dress_emerald', name: 'Đầm Xanh Ngọc Lục', icon: '💃', type: 'dress',    color: '#10b981', accent: '#fef3c7', price: 13 },
      { id: 'ao_dai_red',    name: 'Áo Dài Đỏ Gấm',     icon: '🏮', type: 'aodai',    color: '#dc2626', accent: '#facc15', price: 15 },
      { id: 'ao_dai_sky',    name: 'Áo Dài Xanh Thiên', icon: '🦋', type: 'aodai',    color: '#0284c7', accent: '#f8fafc', price: 15 },
      { id: 'tee_star',      name: 'Áo Thun Sao Vàng',  icon: '👕', type: 'tee',      color: '#38bdf8', accent: '#fde047', price: 7 },
      { id: 'tee_nasa',      name: 'Áo Thun NASA',      icon: '🛸', type: 'nasa_tee', color: '#f8fafc', accent: '#2563eb', price: 10 },
      { id: 'pants_tay',     name: 'Quần Tây Lịch Lãm', icon: '👖', type: 'pants_tay',color: '#1e1b4b', accent: '#475569', price: 8 },
      { id: 'pants_jean',    name: 'Quần Jean Xanh',    icon: '👖', type: 'pants_jean',color:'#2563eb', accent: '#93c5fd', price: 8 },
      { id: 'pants_wide',    name: 'Quần Ống Rộng Kem', icon: '🩳', type: 'pants_wide',color:'#fef3c7', accent: '#d97706', price: 9 },
      { id: 'nasa_astronaut',name: 'Đồ Phi Hành Gia NASA',icon:'👨‍🚀', type: 'nasa_full',color:'#f8fafc', accent: '#ea580c', price: 25 }
    ];

    const ACCESSORIES = [
      { id: 'none',         name: 'Không phụ kiện',    icon: '✨', cat: 'none',    price: 0 },
      { id: 'non_la',       name: 'Nón Lá Việt Nam',   icon: '👒', cat: 'hat',     price: 8 },
      { id: 'santa_hat',    name: 'Nón Ông Già Noel',  icon: '🎅', cat: 'hat',     price: 7 },
      { id: 'beret_purple', name: 'Nón Beret Tím',     icon: '🟣', cat: 'hat',     price: 8 },
      { id: 'bow_red',      name: 'Nơ Đỏ Xinh Xắn',    icon: '🎀', cat: 'bow',     price: 6 },
      { id: 'bow_gold',     name: 'Nơ Vàng Lấp Lánh',  icon: '🎗️', cat: 'bow',     price: 7 },
      { id: 'tie_royal',    name: 'Cà Vạt Xanh Đỏ',    icon: '👔', cat: 'tie',     price: 7 },
      { id: 'necklace_gem', name: 'Vòng Cổ Pha Lê',    icon: '💎', cat: 'jewelry', price: 12 },
      { id: 'camera_retro', name: 'Máy Ảnh Chụp Hình', icon: '📷', cat: 'toy',     price: 11 },
      { id: 'rubik_cube',   name: 'Khối Rubik 3x3',    icon: '🧊', cat: 'toy',     price: 9 },
      { id: 'toy_rocket',   name: 'Tên Lửa Đồ Chơi',   icon: '🚀', cat: 'toy',     price: 14 }
    ];

    const MAKEUP_COLORS = [
      { id: 'none',         name: 'Mặt mộc tự nhiên',  hex: null,        lip: null,        group: 'Tự nhiên', price: 0 },
      { id: 'red_light',    name: 'Đỏ Hồng Đào (Sáng)',hex: '#fda4af',   lip: '#fb7185',   group: 'Đỏ • Ấm',  price: 4 },
      { id: 'red_classic',  name: 'Đỏ Cherry (Vừa)',   hex: '#f43f5e',   lip: '#e11d48',   group: 'Đỏ • Ấm',  price: 5 },
      { id: 'red_wine',     name: 'Đỏ Rượu Vang (Tối)',hex: '#be123c',   lip: '#881337',   group: 'Đỏ • Đậm', price: 6 },
      { id: 'yellow_sun',   name: 'Vàng Nắng (Sáng)',  hex: '#fef08a',   lip: '#eab308',   group: 'Vàng • Ấm',price: 4 },
      { id: 'yellow_amber', name: 'Vàng Hổ Phách (Đậm)',hex:'#fbbf24',   lip: '#d97706',   group: 'Vàng • Ấm',price: 5 },
      { id: 'blue_ice',     name: 'Xanh Băng (Lạnh Sáng)',hex:'#bae6fd',  lip: '#38bdf8',   group: 'Xanh • Lạnh',price:5 },
      { id: 'blue_ocean',   name: 'Xanh Đại Dương',    hex: '#60a5fa',   lip: '#1d4ed8',   group: 'Xanh • Lạnh',price:6 },
      { id: 'blue_midnight',name: 'Xanh Đêm (Tối Lạnh)',hex:'#3b82f6',   lip: '#1e3a8a',   group: 'Xanh • Lạnh',price:6 },
      { id: 'purple_lilac', name: 'Tím Tử Đinh Hương', hex: '#e9d5ff',   lip: '#c084fc',   group: 'Tím • Lạnh',price: 5 },
      { id: 'purple_royal', name: 'Tím Hoàng Gia (Đậm)',hex:'#a855f7',   lip: '#6b21a8',   group: 'Tím • Lạnh',price: 6 }
    ];

    const TOTAL_SCENES = 8;

    const state = {
      currentUser: null,
      scene: 0,
      age: 1,
      maxAge: 101,
      exp: 10,
      expToNext: 100,
      hunger: 80,
      energy: 85,
      happiness: 90,
      cleanliness: 92,
      muddy: false,
      coins: 65,
      day: 1,
      gameMinutes: 8 * 60,
      fastTime: false,
      isSleeping: false,
      bathAnimTimer: 0,
      leftDrawerOpen: true,

      equippedOutfit: 'none',
      equippedAccessory: 'none',
      equippedMakeup: 'none',
      ownedOutfits: ['none', 'suit_navy', 'dress_pink', 'non_la', 'bow_red', 'rubik_cube'],
      ownedAccessories: ['none', 'non_la', 'bow_red', 'rubik_cube'],
      ownedMakeup: ['none', 'red_light', 'red_classic', 'blue_ice', 'purple_lilac'],

      boosterParts: 0,

      messyToys: [
        { icon: '🧊', xPos: 1.5, zPos: 1.2 },
        { icon: '🚀', xPos: 2.3, zPos: 0.9 },
        { icon: '📷', xPos: 3.0, zPos: 1.4 }
      ],
      toyBoxFull: false,

      snowmanStage: 1,
      bellCooldown: 0,
      giftCooldown: 0,
      hungryCryCooldown: 0,
      sledRideTimer: 0,
      rocketLaunching: false,

      // World X coordinate in 3D units [-8.5, 8.5]
      snoopy: {
        x: -1.5,
        y: 0,
        vy: 0,
        dir: 1,
        isMoving: false,
        walkFrame: 0,
        targetX: null,
        cookAnimTimer: 0,
        farmAnimTimer: 0,
        playAnimTimer: 0,
        cryAnimTimer: 0,
        bonkAnimTimer: 0,
        heartParticles: []
      },

      fridge: {
        flour: 3, sugar: 3, egg: 3, milk: 3, cheese: 2, meat: 2, salmon: 1, choco: 2,
        cream: 2, honey: 2, strawberry: 2, carrot: 2, tomato: 2, apple: 1, pumpkin: 1, cabbage: 1
      },

      cookedTray: [
        { uid: 101, recipeId: 'gingerbread' },
        { uid: 102, recipeId: 'straw_cake' }
      ],

      seeds: {
        seed_strawberry: 2, seed_carrot: 2, seed_tomato: 2,
        seed_apple: 1, seed_pumpkin: 1, seed_cabbage: 1
      },
      selectedSeed: 'seed_strawberry',

      plots: Array.from({ length: 6 }, (_, i) => ({
        id: i,
        crop: i === 0 ? 'strawberry' : (i === 1 ? 'carrot' : null),
        progress: i === 0 ? 100 : (i === 1 ? 60 : 0),
        watered: i === 1
      })),

      mgLevels: { xo: 1, puzzle: 1, bounce: 1, snowball: 1, catch: 1, memory: 1 },

      quests: [
        { id: 'q_feed',    title: 'Đút Snoopy ăn hết 2 đĩa tại Bàn ăn', current: 0, target: 2, rewardCoins: 5, rewardExp: 40, claimed: false },
        { id: 'q_cook',    title: 'Nấu 2 món ăn ngon trong Nhà bếp',     current: 0, target: 2, rewardCoins: 5, rewardExp: 45, claimed: false },
        { id: 'q_harvest', title: 'Thu hoạch 2 lần nông sản ở Khu vườn', current: 0, target: 2, rewardCoins: 5, rewardExp: 40, claimed: false },
        { id: 'q_outdoor', title: 'Chơi 3 hoạt động ngoài trời',         current: 0, target: 3, rewardCoins: 5, rewardExp: 35, claimed: false },
        { id: 'q_play',    title: 'Thắng 2 trò chơi trong Khu vui chơi', current: 0, target: 2, rewardCoins: 6, rewardExp: 50, claimed: false },
        { id: 'q_space',   title: 'Bay tên lửa Artemis II lên Mặt Trăng',current: 0, target: 1, rewardCoins: 8, rewardExp: 55, claimed: false }
      ]
    };

    /**
     * ============================================================================
     * 3. TÀI KHOẢN NGƯỜI DÙNG (ĐĂNG KÝ / ĐĂNG NHẬP / LƯU TIẾN TRÌNH) & XOAY NGANG
     * ============================================================================
     */
    const ACCOUNTS_STORAGE_KEY = 'snoopy_artemis_3d_accounts_v1';

    function getAccountsDB() {
      try { return JSON.parse(localStorage.getItem(ACCOUNTS_STORAGE_KEY) || '{}'); }
      catch (e) { return {}; }
    }

    function setAccountsDB(db) {
      try { localStorage.setItem(ACCOUNTS_STORAGE_KEY, JSON.stringify(db)); }
      catch (e) {}
    }

    function serializeGameState() {
      return {
        scene: state.scene,
        age: state.age,
        exp: state.exp,
        expToNext: state.expToNext,
        hunger: state.hunger,
        energy: state.energy,
        happiness: state.happiness,
        cleanliness: state.cleanliness,
        muddy: state.muddy,
        coins: state.coins,
        day: state.day,
        gameMinutes: state.gameMinutes,
        equippedOutfit: state.equippedOutfit,
        equippedAccessory: state.equippedAccessory,
        equippedMakeup: state.equippedMakeup,
        ownedOutfits: state.ownedOutfits,
        ownedAccessories: state.ownedAccessories,
        ownedMakeup: state.ownedMakeup,
        boosterParts: state.boosterParts,
        messyToys: state.messyToys,
        toyBoxFull: state.toyBoxFull,
        snowmanStage: state.snowmanStage,
        fridge: state.fridge,
        cookedTray: state.cookedTray,
        seeds: state.seeds,
        selectedSeed: state.selectedSeed,
        plots: state.plots,
        mgLevels: state.mgLevels,
        quests: state.quests
      };
    }

    function applySavedGameState(saved) {
      if (!saved) return;
      Object.assign(state, {
        scene: saved.scene ?? 0,
        age: saved.age ?? 1,
        exp: saved.exp ?? 10,
        expToNext: saved.expToNext ?? 100,
        hunger: saved.hunger ?? 80,
        energy: saved.energy ?? 85,
        happiness: saved.happiness ?? 90,
        cleanliness: saved.cleanliness ?? 92,
        muddy: Boolean(saved.muddy),
        coins: saved.coins ?? 65,
        day: saved.day ?? 1,
        gameMinutes: saved.gameMinutes ?? 480,
        equippedOutfit: saved.equippedOutfit || 'none',
        equippedAccessory: saved.equippedAccessory || 'none',
        equippedMakeup: saved.equippedMakeup || 'none',
        ownedOutfits: saved.ownedOutfits || state.ownedOutfits,
        ownedAccessories: saved.ownedAccessories || state.ownedAccessories,
        ownedMakeup: saved.ownedMakeup || state.ownedMakeup,
        boosterParts: saved.boosterParts ?? 0,
        messyToys: Array.isArray(saved.messyToys) ? saved.messyToys : [],
        toyBoxFull: Boolean(saved.toyBoxFull),
        snowmanStage: saved.snowmanStage ?? 1,
        fridge: saved.fridge || state.fridge,
        cookedTray: saved.cookedTray || state.cookedTray,
        seeds: saved.seeds || state.seeds,
        selectedSeed: saved.selectedSeed || 'seed_strawberry',
        plots: saved.plots || state.plots,
        mgLevels: saved.mgLevels || state.mgLevels,
        quests: saved.quests || state.quests
      });
      syncSnoopy3DAppearance(mainSnoopyRig);
      switchScene(state.scene);
      updateHUD();
      updateQuestBadge();
    }

    function saveAccountProgress(showNotice = false) {
      if (!state.currentUser) {
        if (showNotice) showToast('⚠️ Hãy đăng nhập tài khoản trước để lưu hành trình!');
        return;
      }
      const db = getAccountsDB();
      if (db[state.currentUser]) {
        db[state.currentUser].save = serializeGameState();
        db[state.currentUser].updatedAt = new Date().toLocaleString('vi-VN');
        setAccountsDB(db);
        if (showNotice) showToast(`💾 Đã lưu tiến trình tài khoản "${state.currentUser}"!`);
        renderAccountModalInfo();
      }
    }

    function openAccountModal() {
      renderAccountModalInfo();
      openModal('accountModal');
    }

    function renderAccountModalInfo() {
      const label = document.getElementById('accountCurrentUserLabel');
      const listEl = document.getElementById('accountSavedList');
      if (state.currentUser) {
        label.textContent = `${state.currentUser} (Đang lưu tự động)`;
        document.getElementById('accountBadgeName').textContent = state.currentUser;
      } else {
        label.textContent = 'Chưa đăng nhập (Khách)';
        document.getElementById('accountBadgeName').textContent = 'Khách';
      }
      const db = getAccountsDB();
      const names = Object.keys(db);
      listEl.innerHTML = names.length
        ? `Tài khoản đã lưu trên máy: <b class="text-cyan-300">${names.join(', ')}</b>`
        : 'Chưa có tài khoản nào — Nhập tên & mật khẩu rồi bấm "Tạo tài khoản mới".';
    }

    function handleAccountAuth(mode) {
      const userEl = document.getElementById('accUsernameInput');
      const passEl = document.getElementById('accPasswordInput');
      const username = (userEl.value || '').trim();
      const password = (passEl.value || '').trim();

      if (!username || !password) {
        showToast('⚠️ Vui lòng nhập đầy đủ Tên tài khoản và Mật khẩu!');
        return;
      }

      const db = getAccountsDB();

      if (mode === 'register') {
        if (db[username]) {
          showToast('❌ Tên tài khoản này đã tồn tại! Hãy bấm Đăng nhập.');
          return;
        }
        db[username] = {
          password: password,
          save: serializeGameState(),
          updatedAt: new Date().toLocaleString('vi-VN')
        };
        setAccountsDB(db);
        state.currentUser = username;
        audio.playSfx('win');
        renderAccountModalInfo();
        showToast(`🎉 Tạo tài khoản "${username}" thành công! Đã tự động chuyển ngang & lưu.`);
        requestLandscapeLock();
      } else {
        if (!db[username]) {
          showToast('❌ Không tìm thấy tài khoản này! Hãy tạo tài khoản mới.');
          return;
        }
        if (db[username].password !== password) {
          showToast('❌ Sai mật khẩu rồi! Kiểm tra lại nhé.');
          return;
        }
        state.currentUser = username;
        applySavedGameState(db[username].save);
        audio.playSfx('win');
        renderAccountModalInfo();
        showToast(`🔑 Chào mừng "${username}" quay trở lại! Đã tải dữ liệu đã lưu.`);
        requestLandscapeLock();
      }
    }

    function requestLandscapeLock() {
      try {
        if (document.documentElement.requestFullscreen && !document.fullscreenElement) {
          document.documentElement.requestFullscreen().catch(() => {});
        }
        if (screen.orientation && screen.orientation.lock) {
          screen.orientation.lock('landscape').catch(() => {});
        }
      } catch (e) {}
    }

    /**
     * ============================================================================
     * 4. THANH CÔNG CỤ BÊN TRÁI & HÀNH ĐỘNG KHU VỰC (8 CẢNH)
     * ============================================================================
     */
    window.toggleLeftDrawer = function toggleLeftDrawer() {
      state.leftDrawerOpen = !state.leftDrawerOpen;
      const drawer = document.getElementById('leftToolbarDrawer');
      const triSvg = document.getElementById('drawerTriangleSvg');
      if (state.leftDrawerOpen) {
        drawer.classList.remove('drawer-closed');
        triSvg.classList.add('rotate-180');
      } else {
        drawer.classList.add('drawer-closed');
        triSvg.classList.remove('rotate-180');
      }
    };

    const SCENE_META = [
      { name: 'Ngoài trời',       icon: '🎆', label: 'Bắn pháo hoa' },
      { name: 'Phòng ngủ',        icon: '💤', label: 'Lên giường ngủ' },
      { name: 'Nhà bếp',          icon: '🍳', label: 'Tủ lạnh & Bếp' },
      { name: 'Khu vườn',         icon: '🌱', label: 'Trồng & Tưới cây' },
      { name: 'Siêu thị',         icon: '🛒', label: 'Mở Kệ Hàng' },
      { name: 'Phòng thay đồ',    icon: '👗', label: 'Thay đồ & Son' },
      { name: 'Bệ phóng Artemis', icon: '🚀', label: 'Phóng tên lửa!' },
      { name: 'Mặt Trăng',        icon: '🌍', label: 'Bay về Trái Đất' }
    ];

    function updateContextAreaButton() {
      const meta = SCENE_META[state.scene] || SCENE_META[0];
      document.getElementById('currentSceneBadge').textContent = meta.name;
      document.getElementById('ctxAreaIcon').textContent = state.isSleeping ? '☀️' : meta.icon;
      document.getElementById('ctxAreaLabel').textContent = state.isSleeping ? 'Đánh thức dậy' : meta.label;
    }

    window.triggerContextAreaAction = function triggerContextAreaAction() {
      if (state.isSleeping) {
        wakeUpSnoopy();
        return;
      }
      if (state.scene === 0) launchFirework3D(state.snoopy.x);
      else if (state.scene === 1) startSleeping();
      else if (state.scene === 2) openKitchenModal();
      else if (state.scene === 3) openGardenModal();
      else if (state.scene === 4) openShopModal();
      else if (state.scene === 5) openWardrobeModal();
      else if (state.scene === 6) launchArtemisToMoon();
      else if (state.scene === 7) returnFromMoonToEarth();
    };

    window.openDailyGift = function openDailyGift() {
      if (state.giftCooldown > 0) {
        showToast(`⏳ Hộp quà tiếp theo sẽ sẵn sàng sau ${state.giftCooldown}s!`);
        return;
      }
      state.giftCooldown = 45;
      document.getElementById('giftReadyDot').classList.add('hidden');
      const bonusCoins = 5 + Math.floor(Math.random() * 6);
      const bonusRec = RECIPES[Math.floor(Math.random() * RECIPES.length)];
      state.coins += bonusCoins;
      state.cookedTray.push({ uid: Date.now() + Math.random(), recipeId: bonusRec.id });
      audio.playSfx('win');
      addExp(25);
      showToast(`🎁 Mở quà Giáng sinh: +${bonusCoins} Nola & 1 ${bonusRec.name}!`);
      updateHUD();
    };

    /**
     * ============================================================================
     * 5. HỆ THỐNG ĐỒ HỌA 3D THREE.JS — NHÂN VẬT SNOOPY GIỐNG HÌNH 100%
     *    (Cel-Shaded Comic Ink Outline + Tai & Đốm Lưng Đen Phác Thảo Trắng +
     *     Tỉ lệ Đầu-Mõm-Mắt-Mũi-Miệng Cười-Vòng Cổ-Đuôi Có Khoanh Đen-Bàn Chân 3 Ngón)
     * ============================================================================
     */
    const gameCanvas = document.getElementById('gameCanvas');
    const renderer = new THREE.WebGLRenderer({ canvas: gameCanvas, antialias: true, powerPreference: 'high-performance' });
    renderer.setPixelRatio(Math.min(window.devicePixelRatio, 2));
    renderer.setSize(window.innerWidth, window.innerHeight);
    renderer.shadowMap.enabled = true;
    renderer.shadowMap.type = THREE.PCFSoftShadowMap;
    renderer.outputEncoding = THREE.sRGBEncoding;

    const scene3D = new THREE.Scene();
    scene3D.background = new THREE.Color('#091126');

    const camera = new THREE.PerspectiveCamera(42, window.innerWidth / window.innerHeight, 0.1, 200);
    camera.position.set(0, 3.4, 11.8);
    camera.lookAt(0, 1.85, 0);

    // Camera view presets (allowing player to inspect Snoopy from all reference angles!)
    const CAMERA_MODES = [
      { id: 'default', label: '3D Chuẩn',   offset: new THREE.Vector3(0, 3.2, 11.5), lookY: 1.8 },
      { id: 'front34', label: 'Góc 3/4',    offset: new THREE.Vector3(-2.6, 2.3, 5.4), lookY: 1.65 },
      { id: 'side',    label: 'Góc Ngang',  offset: new THREE.Vector3(-5.8, 2.1, 0.2), lookY: 1.65 },
      { id: 'back',    label: 'Sau Lưng',   offset: new THREE.Vector3(-2.4, 2.4, -5.2), lookY: 1.65 },
      { id: 'top',     label: 'Trên Cao',   offset: new THREE.Vector3(-1.8, 6.2, 3.6), lookY: 1.4 }
    ];
    let camModeIndex = 0;
    let userYawOffset = 0;

    function cycleCameraAngle() {
      camModeIndex = (camModeIndex + 1) % CAMERA_MODES.length;
      userYawOffset = 0;
      document.getElementById('camAngleLabel').textContent = CAMERA_MODES[camModeIndex].label;
      audio.playSfx('jump');
    }

    // Lighting setup tuned for crisp cel-shaded comic look + festive glow
    const ambientLight = new THREE.AmbientLight(0xffffff, 0.72);
    scene3D.add(ambientLight);

    const dirLight = new THREE.DirectionalLight(0xffffff, 0.65);
    dirLight.position.set(-5, 11, 8);
    dirLight.castShadow = true;
    dirLight.shadow.mapSize.width = 1024;
    dirLight.shadow.mapSize.height = 1024;
    dirLight.shadow.camera.near = 1;
    dirLight.shadow.camera.far = 35;
    dirLight.shadow.camera.left = -12;
    dirLight.shadow.camera.right = 12;
    dirLight.shadow.camera.top = 12;
    dirLight.shadow.camera.bottom = -4;
    scene3D.add(dirLight);

    const rimLight = new THREE.DirectionalLight(0xbae6fd, 0.25);
    rimLight.position.set(6, 5, -7);
    scene3D.add(rimLight);

    // 3-step Toon Gradient Map matching the exact light-grey/off-white cel-shading in the reference images
    function createCelGradientTexture() {
      const c = document.createElement('canvas');
      c.width = 4;
      c.height = 1;
      const g = c.getContext('2d');
      // Shadow band -> Mid band -> Lit off-white band (matches reference #c6c6c6 & #dcdcdc)
      g.fillStyle = '#bdbdbd'; g.fillRect(0, 0, 1, 1);
      g.fillStyle = '#d4d4d4'; g.fillRect(1, 0, 1, 1);
      g.fillStyle = '#e4e4e4'; g.fillRect(2, 0, 2, 1);
      const tex = new THREE.CanvasTexture(c);
      tex.minFilter = THREE.NearestFilter;
      tex.magFilter = THREE.NearestFilter;
      return tex;
    }
    const celGradientMap = createCelGradientTexture();

    // Chalky white-on-black sketchy ink texture for Snoopy's Ears & Back Spot (exact match to images!)
    function createSketchyInkTexture() {
      const c = document.createElement('canvas');
      c.width = 512;
      c.height = 512;
      const g = c.getContext('2d');

      // Deep matte ink black base
      g.fillStyle = '#090909';
      g.fillRect(0, 0, 512, 512);

      // Organic chalky white sketchy ink strokes & speckles inside the black fill
      g.strokeStyle = 'rgba(235, 235, 235, 0.72)';
      g.fillStyle = 'rgba(235, 235, 235, 0.78)';
      let seed = 42;
      const rand = () => {
        seed = (seed * 1664525 + 1013904223) % 4294967296;
        return seed / 4294967296;
      };

      for (let i = 0; i < 620; i++) {
        const x = 35 + rand() * 442;
        const y = 35 + rand() * 442;
        const len = 3 + rand() * 14;
        const ang = rand() * Math.PI * 2;
        g.lineWidth = 0.9 + rand() * 1.4;
        g.beginPath();
        g.moveTo(x, y);
        g.quadraticCurveTo(
          x + Math.cos(ang + 0.4) * len * 0.6,
          y + Math.sin(ang + 0.4) * len * 0.6,
          x + Math.cos(ang) * len,
          y + Math.sin(ang) * len
        );
        g.stroke();

        if (rand() < 0.45) {
          g.beginPath();
          g.arc(x + (rand() - 0.5) * 8, y + (rand() - 0.5) * 8, 0.8 + rand() * 1.5, 0, Math.PI * 2);
          g.fill();
        }
      }

      const tex = new THREE.CanvasTexture(c);
      tex.wrapS = THREE.RepeatWrapping;
      tex.wrapT = THREE.RepeatWrapping;
      return tex;
    }
    const sketchyInkTex = createSketchyInkTexture();

    // Helper: Add a crisp comic black outline (inverted hull) to any mesh
    function addInkOutline(mesh, thickness = 0.028, color = 0x0b0b0b) {
      const outlineMat = new THREE.MeshBasicMaterial({
        color: color,
        side: THREE.BackSide
      });
      const outlineMesh = new THREE.Mesh(mesh.geometry, outlineMat);
      outlineMesh.scale.setScalar(1 + thickness);
      outlineMesh.renderOrder = -1;
      mesh.add(outlineMesh);
      return outlineMesh;
    }

    /**
     * BUILD THE 100%-ACCURATE 3D SNOOPY CHARACTER RIG
     * Matching all 5 reference views (Back 3/4, Top-Down, Front 3/4, Side Profile, High 3/4)
     */
    function buildSnoopy3DRig() {
      const root = new THREE.Group();

      const whiteToonMat = new THREE.MeshToonMaterial({
        color: 0xf4f4f4,
        gradientMap: celGradientMap
      });

      const inkBlackMat = new THREE.MeshBasicMaterial({
        color: 0x0b0b0b
      });

      const sketchySpotMat = new THREE.MeshBasicMaterial({
        map: sketchyInkTex
      });

      // --- 1. TORSO (Pear-shaped upright Snoopy torso) ---
      const bodyPivot = new THREE.Group();
      bodyPivot.position.set(0, 0.62, 0);
      root.add(bodyPivot);

      const torsoPts = [];
      const steps = 32;
      for (let i = 0; i <= steps; i++) {
        const t = i / steps; // 0 = bottom pelvis, 1 = top neck base
        const y = t * 1.02;
        let r;
        if (t < 0.15) {
          r = 0.24 + Math.sin((t / 0.15) * (Math.PI / 2)) * 0.22;
        } else if (t < 0.55) {
          r = 0.46 + Math.sin(((t - 0.15) / 0.4) * Math.PI) * 0.05;
        } else {
          const u = (t - 0.55) / 0.45;
          r = 0.46 * (1 - u * 0.58);
        }
        torsoPts.push(new THREE.Vector2(Math.max(0.01, r), y));
      }
      const torsoGeo = new THREE.LatheGeometry(torsoPts, 40);
      // Slight belly forward protrusion & lateral proportion
      const tPos = torsoGeo.attributes.position;
      for (let i = 0; i < tPos.count; i++) {
        let vx = tPos.getX(i);
        let vy = tPos.getY(i);
        let vz = tPos.getZ(i);
        const hNorm = vy / 1.02;
        vx *= 0.94;
        if (vz > 0) {
          vz += Math.sin(hNorm * Math.PI) * 0.06; // subtle chubby tummy forward
        }
        tPos.setXYZ(i, vx, vy, vz);
      }
      torsoGeo.computeVertexNormals();
      const torsoMesh = new THREE.Mesh(torsoGeo, whiteToonMat);
      torsoMesh.castShadow = true;
      torsoMesh.receiveShadow = true;
      addInkOutline(torsoMesh, 0.042);
      bodyPivot.add(torsoMesh);

      // --- BACK BLACK SKETCHY SPOT (Exact match to Image 1 & Image 4) ---
      const backSpotGeo = new THREE.SphereGeometry(0.495, 28, 24, Math.PI * 0.80, Math.PI * 0.40, Math.PI * 0.28, Math.PI * 0.34);
      const backSpotMesh = new THREE.Mesh(backSpotGeo, sketchySpotMat);
      backSpotMesh.position.set(0, 0.48, -0.005);
      backSpotMesh.scale.set(0.92, 1.06, 0.99);
      bodyPivot.add(backSpotMesh);

      // --- TAIL WITH BLACK BASE RING (Exact match to Image 1 & Image 4) ---
      const tailPivot = new THREE.Group();
      tailPivot.position.set(0, 0.22, -0.42);
      tailPivot.rotation.x = 0.68; // angled backward & downward like reference
      bodyPivot.add(tailPivot);

      const tailPts = [
        new THREE.Vector2(0.075, 0.0),
        new THREE.Vector2(0.082, 0.12),
        new THREE.Vector2(0.068, 0.28),
        new THREE.Vector2(0.042, 0.38),
        new THREE.Vector2(0.005, 0.41)
      ];
      const tailGeo = new THREE.LatheGeometry(tailPts, 20);
      tailGeo.rotateX(-Math.PI / 2);
      const tailMesh = new THREE.Mesh(tailGeo, whiteToonMat);
      tailMesh.castShadow = true;
      addInkOutline(tailMesh, 0.08);
      tailPivot.add(tailMesh);

      // Black base band on tail
      const tailRingGeo = new THREE.CylinderGeometry(0.084, 0.080, 0.055, 20);
      tailRingGeo.rotateX(-Math.PI / 2);
      const tailRingMesh = new THREE.Mesh(tailRingGeo, inkBlackMat);
      tailRingMesh.position.set(0, 0, -0.025);
      tailPivot.add(tailRingMesh);

      // --- NECK & BLACK COLLAR ---
      const neckGeo = new THREE.CylinderGeometry(0.18, 0.22, 0.22, 24);
      const neckMesh = new THREE.Mesh(neckGeo, whiteToonMat);
      neckMesh.position.set(0, 1.04, 0.01);
      addInkOutline(neckMesh, 0.05);
      bodyPivot.add(neckMesh);

      const collarGeo = new THREE.CylinderGeometry(0.198, 0.205, 0.075, 28);
      const collarMesh = new THREE.Mesh(collarGeo, inkBlackMat);
      collarMesh.position.set(0, 1.05, 0.01);
      bodyPivot.add(collarMesh);

      // --- 2. HEAD GROUP (Large Iconic Peanut-Shaped Head + Snout + Ears + Eyes + Nose + Smile) ---
      const headPivot = new THREE.Group();
      headPivot.position.set(0, 1.12, 0.02);
      bodyPivot.add(headPivot);

      // Sculpted continuous smooth head + snout mesh
      const headGeo = new THREE.SphereGeometry(1, 64, 48);
      const hPos = headGeo.attributes.position;
      for (let i = 0; i < hPos.count; i++) {
        let nx = hPos.getX(i);
        let ny = hPos.getY(i);
        let nz = hPos.getZ(i);

        let x = nx * 0.66;
        let y = ny * 0.68;
        let z = nz * 0.68;

        if (nz > 0) {
          // Smoothly extrude snout forward (+Z)
          const t = nz; // 0 to 1
          const smoothT = t * t * (3 - 2 * t);
          z = nz * 1.48;

          // Brow dip between cranium and snout (matches side profile Image 4)
          const bridgeDip = Math.exp(-Math.pow((t - 0.34) / 0.20, 2));
          if (ny > 0) {
            y -= bridgeDip * 0.13 * ny;
          }

          // Snout vertical shift & rounded volume
          y = y * (1 - 0.18 * smoothT) - 0.12 * smoothT;

          // Top-down width contour: slight waist at bridge, full rounded snout tip (Image 2)
          const widthMod = 1 - 0.10 * bridgeDip + 0.04 * Math.sin(t * Math.PI);
          x *= widthMod;
        } else {
          // Slightly fuller back of cranium
          z *= 1.04;
        }

        hPos.setXYZ(i, x, y + 0.56, z);
      }
      headGeo.computeVertexNormals();
      const headMesh = new THREE.Mesh(headGeo, whiteToonMat);
      headMesh.castShadow = true;
      headMesh.receiveShadow = true;
      addInkOutline(headMesh, 0.030);
      headPivot.add(headMesh);

      // --- NOSE (Glossy/Ink-black rounded oval at snout tip) ---
      const noseGeo = new THREE.SphereGeometry(0.115, 24, 18);
      const noseMesh = new THREE.Mesh(noseGeo, inkBlackMat);
      noseMesh.scale.set(1.04, 0.86, 0.92);
      noseMesh.position.set(0, 0.43, 1.47);
      headPivot.add(noseMesh);

      // --- EYES (Solid black vertical-oval eyes on upper-side behind brow dip) ---
      const eyeGeo = new THREE.SphereGeometry(0.068, 20, 16);
      const leftEye = new THREE.Mesh(eyeGeo, inkBlackMat);
      leftEye.scale.set(0.45, 1.18, 0.85);
      leftEye.position.set(0.51, 0.79, 0.30);
      leftEye.rotation.y = 0.42;
      leftEye.rotation.z = -0.15;
      headPivot.add(leftEye);

      const rightEye = new THREE.Mesh(eyeGeo, inkBlackMat);
      rightEye.scale.set(0.45, 1.18, 0.85);
      rightEye.position.set(-0.51, 0.79, 0.30);
      rightEye.rotation.y = -0.42;
      rightEye.rotation.z = 0.15;
      headPivot.add(rightEye);

      // --- SMILE CURVES & SIGNATURE END TICK MARKS (Both sides, matching Images 3 & 4) ---
      function createSmileSide(sideSign) {
        const smileGroup = new THREE.Group();
        const curve = new THREE.CatmullRomCurve3([
          new THREE.Vector3(sideSign * 0.34, 0.18, 1.04),
          new THREE.Vector3(sideSign * 0.49, 0.14, 0.76),
          new THREE.Vector3(sideSign * 0.56, 0.19, 0.48),
          new THREE.Vector3(sideSign * 0.55, 0.32, 0.25)
        ]);
        const tubeGeo = new THREE.TubeGeometry(curve, 24, 0.014, 8, false);
        smileGroup.add(new THREE.Mesh(tubeGeo, inkBlackMat));

        // Short upturned smile corner tick mark
        const tickCurve = new THREE.CatmullRomCurve3([
          new THREE.Vector3(sideSign * 0.56, 0.35, 0.28),
          new THREE.Vector3(sideSign * 0.54, 0.29, 0.21)
        ]);
        const tickGeo = new THREE.TubeGeometry(tickCurve, 8, 0.014, 8, false);
        smileGroup.add(new THREE.Mesh(tickGeo, inkBlackMat));
        return smileGroup;
      }
      headPivot.add(createSmileSide(1));
      headPivot.add(createSmileSide(-1));

      // --- FLOPPY EARS (Teardrop 3D ears with sketchy ink texture & black outline) ---
      function createFloppyEar(sideSign) {
        const earPivot = new THREE.Group();
        earPivot.position.set(sideSign * 0.62, 0.74, -0.22);

        const earGeo = new THREE.SphereGeometry(1, 32, 24);
        const ePos = earGeo.attributes.position;
        for (let i = 0; i < ePos.count; i++) {
          let ex = ePos.getX(i);
          let ey = ePos.getY(i);
          let ez = ePos.getZ(i);

          // Map ey [-1, 1] -> [0, 1] from bottom tip to top attachment
          const v = (ey + 1) * 0.5;
          const taper = 0.62 + 0.38 * Math.sin(v * Math.PI * 0.85);
          ex *= 0.11 * taper;
          ez *= 0.28 * taper;
          ey = (v - 0.92) * 0.86; // hangs downward from pivot

          // Subtle natural outward curve
          ex += sideSign * Math.pow(1 - v, 1.8) * 0.08;
          ePos.setXYZ(i, ex, ey, ez);
        }
        earGeo.computeVertexNormals();

        const earMesh = new THREE.Mesh(earGeo, sketchySpotMat);
        earMesh.castShadow = true;
        addInkOutline(earMesh, 0.055);
        earPivot.add(earMesh);
        return earPivot;
      }
      const leftEarPivot = createFloppyEar(1);
      const rightEarPivot = createFloppyEar(-1);
      headPivot.add(leftEarPivot);
      headPivot.add(rightEarPivot);

      // --- 3. ARMS (Hanging smoothly at sides with tiny hand finger crease lines) ---
      function createArm(sideSign) {
        const armPivot = new THREE.Group();
        armPivot.position.set(sideSign * 0.34, 0.88, 0.02);

        const armPts = [
          new THREE.Vector2(0.005, 0.02),
          new THREE.Vector2(0.095, -0.04),
          new THREE.Vector2(0.115, -0.26),
          new THREE.Vector2(0.118, -0.48),
          new THREE.Vector2(0.095, -0.58),
          new THREE.Vector2(0.005, -0.62)
        ];
        const armGeo = new THREE.LatheGeometry(armPts, 20);
        const aPos = armGeo.attributes.position;
        for (let i = 0; i < aPos.count; i++) {
          let ax = aPos.getX(i);
          let ay = aPos.getY(i);
          let az = aPos.getZ(i);
          const d = Math.abs(ay) / 0.62;
          // Curve gently outward around torso then inward at hand
          ax += sideSign * Math.sin(d * Math.PI) * 0.09;
          az *= 1.12;
          aPos.setXYZ(i, ax, ay, az);
        }
        armGeo.computeVertexNormals();
        const armMesh = new THREE.Mesh(armGeo, whiteToonMat);
        armMesh.castShadow = true;
        addInkOutline(armMesh, 0.065);
        armPivot.add(armMesh);

        // Two subtle finger lines on hand tip (matches Images 1 & 4)
        [-0.03, 0.03].forEach((zOff) => {
          const fCurve = new THREE.CatmullRomCurve3([
            new THREE.Vector3(sideSign * 0.04, -0.55, zOff),
            new THREE.Vector3(sideSign * 0.02, -0.61, zOff)
          ]);
          const fGeo = new THREE.TubeGeometry(fCurve, 6, 0.007, 6, false);
          armPivot.add(new THREE.Mesh(fGeo, inkBlackMat));
        });

        return armPivot;
      }
      const leftArmPivot = createArm(1);
      const rightArmPivot = createArm(-1);
      bodyPivot.add(leftArmPivot);
      bodyPivot.add(rightArmPivot);

      // --- 4. LEGS & BIG FLAT-SOLED PAWS WITH 3 TOES (Exact match to Images 3, 4, 5) ---
      function createLegAndFoot(sideSign) {
        const legPivot = new THREE.Group();
        legPivot.position.set(sideSign * 0.22, 0.66, 0.02);

        // Short leg ankle column
        const legGeo = new THREE.CylinderGeometry(0.13, 0.15, 0.44, 20);
        const legMesh = new THREE.Mesh(legGeo, whiteToonMat);
        legMesh.position.set(0, -0.22, -0.02);
        legMesh.castShadow = true;
        addInkOutline(legMesh, 0.055);
        legPivot.add(legMesh);

        // Big flat-bottomed paddle foot with 3 rounded toes
        const footGeo = new THREE.SphereGeometry(1, 32, 24);
        const fPos = footGeo.attributes.position;
        for (let i = 0; i < fPos.count; i++) {
          let fx = fPos.getX(i);
          let fy = fPos.getY(i);
          let fz = fPos.getZ(i);

          // Extend forward (+Z), widen front toe-box
          fz = fz * 0.44 + 0.18;
          const frontFactor = Math.max(0, (fz + 0.2) / 0.8);
          fx *= 0.24 * (0.82 + 0.34 * frontFactor);

          // Flat sole at bottom, rounded dome on top
          if (fy < 0) {
            fy *= 0.04;
          } else {
            fy *= 0.19 * (1 - 0.18 * frontFactor);
          }

          fPos.setXYZ(i, fx, fy - 0.62, fz);
        }
        footGeo.computeVertexNormals();
        const footMesh = new THREE.Mesh(footGeo, whiteToonMat);
        footMesh.castShadow = true;
        footMesh.receiveShadow = true;
        addInkOutline(footMesh, 0.042);
        legPivot.add(footMesh);

        // Two crisp ink toe-divider lines creating 3 toes on front of each foot
        [-0.085, 0.085].forEach((xOff) => {
          const toeCurve = new THREE.CatmullRomCurve3([
            new THREE.Vector3(xOff, -0.52, 0.42),
            new THREE.Vector3(xOff * 1.15, -0.58, 0.56),
            new THREE.Vector3(xOff * 1.2, -0.63, 0.61)
          ]);
          const toeGeo = new THREE.TubeGeometry(toeCurve, 10, 0.009, 6, false);
          legPivot.add(new THREE.Mesh(toeGeo, inkBlackMat));
        });

        return legPivot;
      }
      const leftLegPivot = createLegAndFoot(1);
      const rightLegPivot = createLegAndFoot(-1);
      root.add(leftLegPivot);
      root.add(rightLegPivot);

      // --- 5. WOODSTOCK 3D COMPANION ON HEAD ---
      const woodstockGroup = new THREE.Group();
      woodstockGroup.position.set(0, 1.26, 0.05);
      headPivot.add(woodstockGroup);

      const yellowToonMat = new THREE.MeshToonMaterial({ color: 0xfde047, gradientMap: celGradientMap });
      const wsBody = new THREE.Mesh(new THREE.SphereGeometry(0.11, 16, 14), yellowToonMat);
      wsBody.scale.set(0.85, 1.15, 0.9);
      addInkOutline(wsBody, 0.08);
      woodstockGroup.add(wsBody);

      const wsHead = new THREE.Mesh(new THREE.SphereGeometry(0.12, 16, 14), yellowToonMat);
      wsHead.position.set(0, 0.16, 0.05);
      wsHead.scale.set(0.95, 0.9, 1.25);
      addInkOutline(wsHead, 0.08);
      woodstockGroup.add(wsHead);

      [-0.03, 0, 0.03].forEach((fx, idx) => {
        const feather = new THREE.Mesh(new THREE.CylinderGeometry(0.008, 0.008, 0.12, 6), inkBlackMat);
        feather.position.set(fx, 0.28, 0.02);
        feather.rotation.z = (idx - 1) * 0.25;
        woodstockGroup.add(feather);
      });

      // --- 6. DYNAMIC 3D OUTFITS, ACCESSORIES, MAKEUP & MUD OVERLAY GROUP ---
      const dynamicGearGroup = new THREE.Group();
      bodyPivot.add(dynamicGearGroup);

      const dynamicHeadGearGroup = new THREE.Group();
      headPivot.add(dynamicHeadGearGroup);

      return {
        root,
        bodyPivot,
        headPivot,
        leftEarPivot,
        rightEarPivot,
        leftArmPivot,
        rightArmPivot,
        leftLegPivot,
        rightLegPivot,
        tailPivot,
        woodstockGroup,
        dynamicGearGroup,
        dynamicHeadGearGroup
      };
    }

    const mainSnoopyRig = buildSnoopy3DRig();
    scene3D.add(mainSnoopyRig.root);

    // Sync 3D outfits, hats, bows, ties, toys, NASA helmet, makeup & mud spots onto any Snoopy rig
    function syncSnoopy3DAppearance(rig) {
      while (rig.dynamicGearGroup.children.length > 0) {
        rig.dynamicGearGroup.remove(rig.dynamicGearGroup.children[0]);
      }
      while (rig.dynamicHeadGearGroup.children.length > 0) {
        rig.dynamicHeadGearGroup.remove(rig.dynamicHeadGearGroup.children[0]);
      }

      const outfit = OUTFITS.find(o => o.id === state.equippedOutfit);
      if (outfit && outfit.type !== 'none') {
        const col = new THREE.Color(outfit.color);
        const accCol = new THREE.Color(outfit.accent);
        const clothMat = new THREE.MeshToonMaterial({ color: col, gradientMap: celGradientMap });
        const accMat = new THREE.MeshToonMaterial({ color: accCol, gradientMap: celGradientMap });

        if (outfit.type === 'suit' || outfit.type === 'tee' || outfit.type === 'nasa_tee') {
          const topH = outfit.type === 'suit' ? 0.68 : 0.52;
          const jacket = new THREE.Mesh(new THREE.CylinderGeometry(0.28, 0.49, topH, 28), clothMat);
          jacket.position.set(0, 0.96 - topH / 2, 0.01);
          addInkOutline(jacket, 0.035);
          rig.dynamicGearGroup.add(jacket);

          const lapel = new THREE.Mesh(new THREE.BoxGeometry(0.16, 0.24, 0.12), accMat);
          lapel.position.set(0, 0.82, 0.34);
          rig.dynamicGearGroup.add(lapel);
        } else if (outfit.type === 'dress' || outfit.type === 'aodai') {
          const gown = new THREE.Mesh(new THREE.CylinderGeometry(0.26, 0.64, 0.86, 32), clothMat);
          gown.position.set(0, 0.52, 0.01);
          addInkOutline(gown, 0.035);
          rig.dynamicGearGroup.add(gown);

          const sash = new THREE.Mesh(new THREE.TorusGeometry(0.42, 0.04, 10, 28), accMat);
          sash.rotation.x = Math.PI / 2;
          sash.position.set(0, 0.56, 0.01);
          rig.dynamicGearGroup.add(sash);
        } else if (outfit.type === 'pants_tay' || outfit.type === 'pants_jean' || outfit.type === 'pants_wide') {
          const rBot = outfit.type === 'pants_wide' ? 0.54 : 0.47;
          const pants = new THREE.Mesh(new THREE.CylinderGeometry(0.45, rBot, 0.44, 28), clothMat);
          pants.position.set(0, 0.32, 0.01);
          addInkOutline(pants, 0.035);
          rig.dynamicGearGroup.add(pants);
        } else if (outfit.type === 'nasa_full') {
          const suit = new THREE.Mesh(new THREE.CylinderGeometry(0.32, 0.54, 0.88, 28), clothMat);
          suit.position.set(0, 0.54, 0.01);
          addInkOutline(suit, 0.035);
          rig.dynamicGearGroup.add(suit);

          const belt = new THREE.Mesh(new THREE.CylinderGeometry(0.51, 0.51, 0.09, 28), accMat);
          belt.position.set(0, 0.50, 0.01);
          rig.dynamicGearGroup.add(belt);

          // Transparent 3D NASA Space Helmet
          const helmetMat = new THREE.MeshPhysicalMaterial({
            color: 0xbae6fd,
            transparent: true,
            opacity: 0.28,
            roughness: 0.1
          });
          const helmet = new THREE.Mesh(new THREE.SphereGeometry(1.12, 28, 24), helmetMat);
          helmet.scale.set(0.82, 0.86, 1.48);
          helmet.position.set(0, 0.56, 0.36);
          rig.dynamicHeadGearGroup.add(helmet);
        }
      }

      // Makeup (blush cheeks + lipstick)
      const mk = MAKEUP_COLORS.find(m => m.id === state.equippedMakeup);
      if (mk && mk.hex) {
        const blushMat = new THREE.MeshBasicMaterial({ color: new THREE.Color(mk.hex), transparent: true, opacity: 0.65 });
        [-0.54, 0.54].forEach((bx) => {
          const blush = new THREE.Mesh(new THREE.SphereGeometry(0.11, 14, 12), blushMat);
          blush.scale.set(0.45, 0.85, 1.15);
          blush.position.set(bx, 0.44, 0.62);
          rig.dynamicHeadGearGroup.add(blush);
        });
        if (mk.lip) {
          const lipMat = new THREE.MeshBasicMaterial({ color: new THREE.Color(mk.lip) });
          const lip = new THREE.Mesh(new THREE.TorusGeometry(0.14, 0.025, 8, 18, Math.PI), lipMat);
          lip.rotation.x = Math.PI * 0.85;
          lip.position.set(0, 0.14, 1.18);
          rig.dynamicHeadGearGroup.add(lip);
        }
      }

      // Mud smudges when muddy
      if (state.muddy || state.cleanliness < 40) {
        const mudMat = new THREE.MeshBasicMaterial({ color: 0x713f12, transparent: true, opacity: 0.72 });
        [[0.36, 0.35, 0.25], [-0.34, 0.42, 0.22], [0.12, 0.24, 0.44]].forEach(([mx, my, mz]) => {
          const spot = new THREE.Mesh(new THREE.SphereGeometry(0.11, 12, 10), mudMat);
          spot.scale.set(1.1, 0.7, 0.8);
          spot.position.set(mx, my, mz);
          rig.dynamicGearGroup.add(spot);
        });
      }

      // Accessories (Nón Lá, Santa Hat, Beret, Bow, Tie, Necklace, Rubik, Camera, Toy Rocket)
      const acc = ACCESSORIES.find(a => a.id === state.equippedAccessory);
      if (acc && acc.cat !== 'none') {
        if (acc.id === 'non_la') {
          const coneMat = new THREE.MeshToonMaterial({ color: 0xeab308, gradientMap: celGradientMap });
          const nonLa = new THREE.Mesh(new THREE.ConeGeometry(0.95, 0.52, 32), coneMat);
          nonLa.position.set(0, 1.38, 0.05);
          addInkOutline(nonLa, 0.03);
          rig.dynamicHeadGearGroup.add(nonLa);
        } else if (acc.id === 'santa_hat') {
          const redMat = new THREE.MeshToonMaterial({ color: 0xdc2626, gradientMap: celGradientMap });
          const whiteMat = new THREE.MeshToonMaterial({ color: 0xffffff, gradientMap: celGradientMap });
          const hat = new THREE.Mesh(new THREE.ConeGeometry(0.55, 0.85, 24), redMat);
          hat.position.set(-0.08, 1.48, -0.05);
          hat.rotation.z = 0.28;
          addInkOutline(hat, 0.03);
          rig.dynamicHeadGearGroup.add(hat);

          const brim = new THREE.Mesh(new THREE.TorusGeometry(0.54, 0.11, 12, 24), whiteMat);
          brim.rotation.x = Math.PI / 2;
          brim.position.set(0, 1.14, 0.02);
          rig.dynamicHeadGearGroup.add(brim);

          const pom = new THREE.Mesh(new THREE.SphereGeometry(0.13, 14, 12), whiteMat);
          pom.position.set(-0.32, 1.84, -0.05);
          rig.dynamicHeadGearGroup.add(pom);
        } else if (acc.id === 'beret_purple') {
          const purpMat = new THREE.MeshToonMaterial({ color: 0x9333ea, gradientMap: celGradientMap });
          const beret = new THREE.Mesh(new THREE.SphereGeometry(0.58, 24, 16), purpMat);
          beret.scale.set(1.1, 0.35, 1.1);
          beret.position.set(-0.08, 1.24, 0.02);
          beret.rotation.z = 0.18;
          addInkOutline(beret, 0.035);
          rig.dynamicHeadGearGroup.add(beret);
        } else if (acc.id === 'bow_red' || acc.id === 'bow_gold') {
          const bowMat = new THREE.MeshToonMaterial({ color: acc.id === 'bow_red' ? 0xef4444 : 0xfacc15, gradientMap: celGradientMap });
          const bow = new THREE.Mesh(new THREE.BoxGeometry(0.32, 0.14, 0.09), bowMat);
          bow.position.set(0, 1.04, 0.22);
          addInkOutline(bow, 0.06);
          rig.dynamicGearGroup.add(bow);
        } else if (acc.id === 'tie_royal') {
          const tieMat = new THREE.MeshToonMaterial({ color: 0x2563eb, gradientMap: celGradientMap });
          const tie = new THREE.Mesh(new THREE.ConeGeometry(0.09, 0.36, 4), tieMat);
          tie.rotation.x = Math.PI;
          tie.position.set(0, 0.85, 0.28);
          addInkOutline(tie, 0.06);
          rig.dynamicGearGroup.add(tie);
        } else if (acc.id === 'necklace_gem') {
          const gemMat = new THREE.MeshBasicMaterial({ color: 0x38bdf8 });
          const gem = new THREE.Mesh(new THREE.OctahedronGeometry(0.09), gemMat);
          gem.position.set(0, 1.01, 0.23);
          rig.dynamicGearGroup.add(gem);
        } else if (acc.id === 'rubik_cube') {
          const rubik = new THREE.Mesh(new THREE.BoxGeometry(0.24, 0.24, 0.24), new THREE.MeshBasicMaterial({ color: 0xef4444 }));
          rubik.position.set(0.46, 0.30, 0.25);
          addInkOutline(rubik, 0.06);
          rig.dynamicGearGroup.add(rubik);
        } else if (acc.id === 'camera_retro') {
          const cam = new THREE.Mesh(new THREE.BoxGeometry(0.28, 0.18, 0.14), new THREE.MeshBasicMaterial({ color: 0x334155 }));
          cam.position.set(0, 0.82, 0.34);
          addInkOutline(cam, 0.06);
          rig.dynamicGearGroup.add(cam);
        } else if (acc.id === 'toy_rocket') {
          const rkt = new THREE.Mesh(new THREE.ConeGeometry(0.11, 0.36, 16), new THREE.MeshBasicMaterial({ color: 0xf8fafc }));
          rkt.position.set(0.46, 0.38, 0.25);
          addInkOutline(rkt, 0.06);
          rig.dynamicGearGroup.add(rkt);
        }
      }

      // Hide Woodstock if wearing Nón Lá or Chef Hat
      rig.woodstockGroup.visible = (state.equippedAccessory !== 'non_la' && state.snoopy.cookAnimTimer <= 0);
    }

    /**
     * ============================================================================
     * 6. XÂY DỰNG 8 THẾ GIỚI 3D CHI TIẾT (NGOÀI TRỜI, PHÒNG NGỦ, BẾP, VƯỜN,
     *    SIÊU THỊ, PHÒNG THAY ĐỒ, BỆ PHÓNG ARTEMIS II, MẶT TRĂNG)
     * ============================================================================
     */
    const sceneGroups = Array.from({ length: TOTAL_SCENES }, () => {
      const g = new THREE.Group();
      scene3D.add(g);
      return g;
    });

    // Helper: Build a 3D Christmas Tree with glowing star & ornaments
    function create3DChristmasTree(x, z, scale = 1, snowCovered = true) {
      const tree = new THREE.Group();
      tree.position.set(x, 0, z);
      tree.scale.setScalar(scale);

      const trunk = new THREE.Mesh(
        new THREE.CylinderGeometry(0.18, 0.24, 0.7, 12),
        new THREE.MeshLambertMaterial({ color: 0x5c3a21 })
      );
      trunk.position.y = 0.35;
      trunk.castShadow = true;
      tree.add(trunk);

      const foliageMat = new THREE.MeshLambertMaterial({ color: snowCovered ? 0x15803d : 0x16a34a });
      const snowMat = new THREE.MeshLambertMaterial({ color: 0xf8fafc });

      [
        { y: 1.2, r: 1.25, h: 1.4 },
        { y: 2.0, r: 0.98, h: 1.25 },
        { y: 2.75, r: 0.68, h: 1.1 }
      ].forEach((tier) => {
        const cone = new THREE.Mesh(new THREE.ConeGeometry(tier.r, tier.h, 16), foliageMat);
        cone.position.y = tier.y;
        cone.castShadow = true;
        tree.add(cone);

        if (snowCovered) {
          const cap = new THREE.Mesh(new THREE.ConeGeometry(tier.r * 0.45, tier.h * 0.42, 16), snowMat);
          cap.position.y = tier.y + tier.h * 0.29;
          tree.add(cap);
        }
      });

      const ornCols = [0xef4444, 0xfacc15, 0x38bdf8, 0xf472b6, 0xa855f7];
      for (let i = 0; i < 12; i++) {
        const ang = (i / 12) * Math.PI * 2;
        const level = i % 3;
        const rad = [1.05, 0.80, 0.52][level];
        const oy = [0.85, 1.65, 2.45][level];
        const orb = new THREE.Mesh(
          new THREE.SphereGeometry(0.09, 10, 10),
          new THREE.MeshBasicMaterial({ color: ornCols[i % ornCols.length] })
        );
        orb.position.set(Math.cos(ang) * rad, oy, Math.sin(ang) * rad);
        tree.add(orb);
      }

      const star = new THREE.Mesh(
        new THREE.OctahedronGeometry(0.24),
        new THREE.MeshBasicMaterial({ color: 0xfde047 })
      );
      star.position.y = 3.45;
      tree.add(star);

      return tree;
    }

    function create3DGiftBox(x, z, w = 0.5, h = 0.45, boxHex = 0xdc2626, ribHex = 0xfacc15) {
      const box = new THREE.Group();
      box.position.set(x, h / 2, z);
      const mesh = new THREE.Mesh(new THREE.BoxGeometry(w, h, w), new THREE.MeshLambertMaterial({ color: boxHex }));
      mesh.castShadow = true;
      box.add(mesh);

      const rib1 = new THREE.Mesh(new THREE.BoxGeometry(w + 0.03, h + 0.03, 0.08), new THREE.MeshBasicMaterial({ color: ribHex }));
      const rib2 = new THREE.Mesh(new THREE.BoxGeometry(0.08, h + 0.03, w + 0.03), new THREE.MeshBasicMaterial({ color: ribHex }));
      box.add(rib1, rib2);
      return box;
    }

    // --- POPULATE SCENE 0: OUTDOOR WINTER WONDERLAND ---
    const outdoorFloor = new THREE.Mesh(
      new THREE.BoxGeometry(28, 1, 16),
      new THREE.MeshLambertMaterial({ color: 0xf1f5f9 })
    );
    outdoorFloor.position.set(0, -0.5, 0);
    outdoorFloor.receiveShadow = true;
    sceneGroups[0].add(outdoorFloor);

    // Distant snow mountains
    [-8, -2.5, 3.5, 8.5].forEach((mx, idx) => {
      const h = 4.2 + (idx % 2) * 1.5;
      const mtn = new THREE.Mesh(
        new THREE.ConeGeometry(3.4, h, 6),
        new THREE.MeshLambertMaterial({ color: 0x334155 })
      );
      mtn.position.set(mx, h / 2 - 0.1, -6.5);
      sceneGroups[0].add(mtn);
    });

    sceneGroups[0].add(create3DChristmasTree(-6.2, -1.8, 1.25, true));
    sceneGroups[0].add(create3DChristmasTree(-4.4, -2.4, 0.9, true));
    sceneGroups[0].add(create3DChristmasTree(6.2, -1.8, 1.3, true));
    sceneGroups[0].add(create3DGiftBox(-5.6, -1.0, 0.55, 0.45, 0xdc2626, 0xfacc15));
    sceneGroups[0].add(create3DGiftBox(5.6, -1.0, 0.6, 0.5, 0x16a34a, 0xef4444));

    // Firework launcher box at x = -2.4
    const fwBox = new THREE.Mesh(
      new THREE.BoxGeometry(0.75, 0.52, 0.55),
      new THREE.MeshLambertMaterial({ color: 0xb91c1c })
    );
    fwBox.position.set(-2.4, 0.26, -0.8);
    fwBox.castShadow = true;
    sceneGroups[0].add(fwBox);

    // Progressive 3D Snowman at x = 0
    const snowman3D = new THREE.Group();
    snowman3D.position.set(0, 0, -1.2);
    const smBase = new THREE.Mesh(new THREE.SphereGeometry(0.55, 20, 16), new THREE.MeshLambertMaterial({ color: 0xffffff }));
    smBase.position.y = 0.52;
    smBase.castShadow = true;
    const smHead = new THREE.Mesh(new THREE.SphereGeometry(0.38, 20, 16), new THREE.MeshLambertMaterial({ color: 0xffffff }));
    smHead.position.y = 1.28;
    smHead.castShadow = true;
    const smHat = new THREE.Mesh(new THREE.CylinderGeometry(0.24, 0.24, 0.35, 16), new THREE.MeshLambertMaterial({ color: 0x1e293b }));
    smHat.position.y = 1.72;
    const smScarf = new THREE.Mesh(new THREE.TorusGeometry(0.34, 0.07, 10, 20), new THREE.MeshLambertMaterial({ color: 0xef4444 }));
    smScarf.rotation.x = Math.PI / 2;
    smScarf.position.y = 0.98;
    snowman3D.add(smBase, smHead, smHat, smScarf);
    sceneGroups[0].add(snowman3D);

    // Parked 3D Sled at x = 2.3
    const sled3D = new THREE.Mesh(
      new THREE.BoxGeometry(1.1, 0.25, 0.65),
      new THREE.MeshLambertMaterial({ color: 0xdc2626 })
    );
    sled3D.position.set(2.3, 0.16, -0.7);
    sled3D.castShadow = true;
    sceneGroups[0].add(sled3D);

    // Snowball pile at x = 4.2
    const sbPile = new THREE.Group();
    sbPile.position.set(4.2, 0, -0.7);
    [[-0.22, 0.16, 0], [0.22, 0.16, 0], [0, 0.16, 0.2], [0, 0.42, 0.06]].forEach(([sx, sy, sz]) => {
      const b = new THREE.Mesh(new THREE.SphereGeometry(0.2, 14, 12), new THREE.MeshLambertMaterial({ color: 0xffffff }));
      b.position.set(sx, sy, sz);
      sbPile.add(b);
    });
    sceneGroups[0].add(sbPile);

    // 3D Fallen Star mesh (appears outdoors)
    const fallenStar3D = new THREE.Mesh(
      new THREE.OctahedronGeometry(0.42),
      new THREE.MeshBasicMaterial({ color: 0xfde047 })
    );
    fallenStar3D.visible = false;
    sceneGroups[0].add(fallenStar3D);

    // 3D Snowflakes
    const snowGeo = new THREE.BufferGeometry();
    const snowCount = 260;
    const snowPositions = new Float32Array(snowCount * 3);
    for (let i = 0; i < snowCount; i++) {
      snowPositions[i * 3] = (Math.random() - 0.5) * 24;
      snowPositions[i * 3 + 1] = Math.random() * 10;
      snowPositions[i * 3 + 2] = (Math.random() - 0.5) * 12;
    }
    snowGeo.setAttribute('position', new THREE.BufferAttribute(snowPositions, 3));
    const snowPoints = new THREE.Points(snowGeo, new THREE.PointsMaterial({ color: 0xffffff, size: 0.12 }));
    sceneGroups[0].add(snowPoints);

    // --- POPULATE SCENE 1: BEDROOM (Bubble Bathtub + Fireplace + Toy Box + Bed) ---
    const bedRoomFloor = new THREE.Mesh(new THREE.BoxGeometry(26, 1, 14), new THREE.MeshLambertMaterial({ color: 0x451a03 }));
    bedRoomFloor.position.set(0, -0.5, 0);
    bedRoomFloor.receiveShadow = true;
    const bedRoomWall = new THREE.Mesh(new THREE.BoxGeometry(26, 10, 0.5), new THREE.MeshLambertMaterial({ color: 0x78350f }));
    bedRoomWall.position.set(0, 4.5, -4.5);
    sceneGroups[1].add(bedRoomFloor, bedRoomWall);

    // Bubble Bathtub at x = -4.6
    const tubGroup = new THREE.Group();
    tubGroup.position.set(-4.6, 0, -1.2);
    const tubBody = new THREE.Mesh(new THREE.BoxGeometry(1.9, 0.85, 1.0), new THREE.MeshLambertMaterial({ color: 0xe0f2fe }));
    tubBody.position.y = 0.45;
    tubBody.castShadow = true;
    const tubFoam = new THREE.Mesh(new THREE.BoxGeometry(1.75, 0.2, 0.86), new THREE.MeshBasicMaterial({ color: 0xffffff }));
    tubFoam.position.y = 0.88;
    tubGroup.add(tubBody, tubFoam);
    sceneGroups[1].add(tubGroup);

    // Fireplace at x = -1.2
    const fpGroup = new THREE.Group();
    fpGroup.position.set(-1.2, 0, -3.5);
    const fpBrick = new THREE.Mesh(new THREE.BoxGeometry(2.2, 2.6, 0.9), new THREE.MeshLambertMaterial({ color: 0x991b1b }));
    fpBrick.position.y = 1.3;
    const fpFire = new THREE.Mesh(new THREE.ConeGeometry(0.45, 0.9, 12), new THREE.MeshBasicMaterial({ color: 0xf97316 }));
    fpFire.position.set(0, 0.55, 0.35);
    fpGroup.add(fpBrick, fpFire);
    sceneGroups[1].add(fpGroup);

    // Toy Box & Messy Toys around x = 0.9
    const toyBoxMesh = new THREE.Mesh(new THREE.BoxGeometry(0.9, 0.65, 0.65), new THREE.MeshLambertMaterial({ color: 0xb45309 }));
    toyBoxMesh.position.set(0.9, 0.33, -1.4);
    sceneGroups[1].add(toyBoxMesh);

    const messyToyMeshes = [];
    [0xef4444, 0x38bdf8, 0xfacc15].forEach((col, idx) => {
      const m = new THREE.Mesh(new THREE.BoxGeometry(0.32, 0.32, 0.32), new THREE.MeshLambertMaterial({ color: col }));
      m.position.set(1.6 + idx * 0.55, 0.16, 0.8);
      messyToyMeshes.push(m);
      sceneGroups[1].add(m);
    });

    // Cozy Bed at x = 3.8
    const bedGroup = new THREE.Group();
    bedGroup.position.set(3.8, 0, -1.4);
    const bedBase = new THREE.Mesh(new THREE.BoxGeometry(2.7, 0.55, 1.5), new THREE.MeshLambertMaterial({ color: 0x7c2d12 }));
    bedBase.position.y = 0.28;
    const blanket = new THREE.Mesh(new THREE.BoxGeometry(2.1, 0.25, 1.46), new THREE.MeshLambertMaterial({ color: 0xdc2626 }));
    blanket.position.set(0.25, 0.62, 0);
    const pillow = new THREE.Mesh(new THREE.BoxGeometry(0.55, 0.22, 1.1), new THREE.MeshLambertMaterial({ color: 0xffffff }));
    pillow.position.set(-0.95, 0.68, 0);
    bedGroup.add(bedBase, blanket, pillow);
    sceneGroups[1].add(bedGroup);
    sceneGroups[1].add(create3DChristmasTree(6.4, -2.2, 1.15, false));

    // --- POPULATE SCENE 2: KITCHEN ---
    const kitFloor = new THREE.Mesh(new THREE.BoxGeometry(26, 1, 14), new THREE.MeshLambertMaterial({ color: 0x78350f }));
    kitFloor.position.set(0, -0.5, 0);
    kitFloor.receiveShadow = true;
    const kitWall = new THREE.Mesh(new THREE.BoxGeometry(26, 10, 0.5), new THREE.MeshLambertMaterial({ color: 0xfef3c7 }));
    kitWall.position.set(0, 4.5, -4.5);
    sceneGroups[2].add(kitFloor, kitWall);

    // Fridge at x = -5.2
    const fridge3D = new THREE.Mesh(new THREE.BoxGeometry(1.5, 3.4, 1.2), new THREE.MeshLambertMaterial({ color: 0xf8fafc }));
    fridge3D.position.set(-5.2, 1.7, -2.4);
    fridge3D.castShadow = true;
    sceneGroups[2].add(fridge3D);

    // Stove & Pot at x = -1.3
    const stove3D = new THREE.Mesh(new THREE.BoxGeometry(2.4, 1.4, 1.2), new THREE.MeshLambertMaterial({ color: 0x92400e }));
    stove3D.position.set(-1.3, 0.7, -2.4);
    const pot3D = new THREE.Mesh(new THREE.CylinderGeometry(0.42, 0.38, 0.45, 18), new THREE.MeshLambertMaterial({ color: 0xdc2626 }));
    pot3D.position.set(-1.3, 1.62, -2.4);
    sceneGroups[2].add(stove3D, pot3D);

    // Dining Table at x = 2.8
    const tableGroup = new THREE.Group();
    tableGroup.position.set(2.8, 0, -1.2);
    const tableTop = new THREE.Mesh(new THREE.BoxGeometry(2.5, 0.22, 1.4), new THREE.MeshLambertMaterial({ color: 0xdc2626 }));
    tableTop.position.y = 1.05;
    const plate3D = new THREE.Mesh(new THREE.CylinderGeometry(0.38, 0.3, 0.06, 20), new THREE.MeshBasicMaterial({ color: 0xffffff }));
    plate3D.position.set(-0.35, 1.19, 0.1);
    tableGroup.add(tableTop, plate3D);
    sceneGroups[2].add(tableGroup);
    sceneGroups[2].add(create3DChristmasTree(6.3, -2.2, 1.1, false));

    // --- POPULATE SCENE 3: GARDEN ---
    const gardenFloor = new THREE.Mesh(new THREE.BoxGeometry(26, 1, 14), new THREE.MeshLambertMaterial({ color: 0xf1f5f9 }));
    gardenFloor.position.set(0, -0.5, 0);
    gardenFloor.receiveShadow = true;
    sceneGroups[3].add(gardenFloor);

    // Mud puddles
    [-2.5, 2.0].forEach((px) => {
      const mud = new THREE.Mesh(new THREE.CylinderGeometry(0.65, 0.65, 0.04, 18), new THREE.MeshLambertMaterial({ color: 0x78350f }));
      mud.position.set(px, 0.02, 0.7);
      sceneGroups[3].add(mud);
    });

    // 6 3D Garden Plots
    const gardenPlotMeshes = [];
    for (let i = 0; i < 6; i++) {
      const px = -4.2 + i * 1.68;
      const pGroup = new THREE.Group();
      pGroup.position.set(px, 0, -1.2);

      const soil = new THREE.Mesh(new THREE.BoxGeometry(1.25, 0.25, 1.25), new THREE.MeshLambertMaterial({ color: 0x78350f }));
      soil.position.y = 0.12;
      const plant = new THREE.Mesh(new THREE.SphereGeometry(0.32, 14, 12), new THREE.MeshLambertMaterial({ color: 0x22c55e }));
      plant.position.y = 0.45;
      pGroup.add(soil, plant);
      sceneGroups[3].add(pGroup);
      gardenPlotMeshes.push({ group: pGroup, soil, plant });
    }
    sceneGroups[3].add(create3DChristmasTree(-6.5, -2.2, 1.1, true));
    sceneGroups[3].add(create3DChristmasTree(6.5, -2.2, 1.15, true));

    // --- POPULATE SCENE 4: SUPERMARKET ---
    const shopFloor = new THREE.Mesh(new THREE.BoxGeometry(26, 1, 14), new THREE.MeshLambertMaterial({ color: 0xfef3c7 }));
    shopFloor.position.set(0, -0.5, 0);
    const shopWall = new THREE.Mesh(new THREE.BoxGeometry(26, 10, 0.5), new THREE.MeshLambertMaterial({ color: 0x7f1d1d }));
    shopWall.position.set(0, 4.5, -4.5);
    sceneGroups[4].add(shopFloor, shopWall);

    [-4.0, 0.2].forEach((sx) => {
      const shelf = new THREE.Mesh(new THREE.BoxGeometry(2.7, 3.1, 0.9), new THREE.MeshLambertMaterial({ color: 0x78350f }));
      shelf.position.set(sx, 1.55, -2.4);
      sceneGroups[4].add(shelf);
    });
    const counter3D = new THREE.Mesh(new THREE.BoxGeometry(1.6, 1.3, 1.0), new THREE.MeshLambertMaterial({ color: 0x065f46 }));
    counter3D.position.set(3.8, 0.65, -1.6);
    sceneGroups[4].add(counter3D);
    sceneGroups[4].add(create3DChristmasTree(6.4, -2.2, 1.2, false));

    // --- POPULATE SCENE 5: WARDROBE ---
    const wardFloor = new THREE.Mesh(new THREE.BoxGeometry(26, 1, 14), new THREE.MeshLambertMaterial({ color: 0x500724 }));
    wardFloor.position.set(0, -0.5, 0);
    const wardWall = new THREE.Mesh(new THREE.BoxGeometry(26, 10, 0.5), new THREE.MeshLambertMaterial({ color: 0x701a75 }));
    wardWall.position.set(0, 4.5, -4.5);
    sceneGroups[5].add(wardFloor, wardWall);

    const closet3D = new THREE.Mesh(new THREE.BoxGeometry(2.2, 3.4, 1.1), new THREE.MeshLambertMaterial({ color: 0x78350f }));
    closet3D.position.set(-4.2, 1.7, -2.3);
    const vanity3D = new THREE.Mesh(new THREE.BoxGeometry(2.0, 1.2, 0.9), new THREE.MeshLambertMaterial({ color: 0x9d174d }));
    vanity3D.position.set(0.6, 0.6, -2.0);
    const mirror3D = new THREE.Mesh(new THREE.CylinderGeometry(0.75, 0.75, 0.1, 24), new THREE.MeshBasicMaterial({ color: 0xfef3c7 }));
    mirror3D.rotation.x = Math.PI / 2;
    mirror3D.position.set(0.6, 2.1, -2.3);
    sceneGroups[5].add(closet3D, vanity3D, mirror3D);
    sceneGroups[5].add(create3DChristmasTree(6.4, -2.2, 1.1, false));

    // --- POPULATE SCENE 6: ARTEMIS II LAUNCHPAD ---
    const padFloor = new THREE.Mesh(new THREE.BoxGeometry(26, 1, 14), new THREE.MeshLambertMaterial({ color: 0x1e293b }));
    padFloor.position.set(0, -0.5, 0);
    sceneGroups[6].add(padFloor);

    const earthInSky = new THREE.Mesh(new THREE.SphereGeometry(0.95, 24, 20), new THREE.MeshBasicMaterial({ color: 0x2563eb }));
    earthInSky.position.set(5.5, 4.8, -5.5);
    sceneGroups[6].add(earthInSky);

    const tower3D = new THREE.Mesh(new THREE.BoxGeometry(0.75, 4.8, 0.75), new THREE.MeshLambertMaterial({ color: 0x64748b }));
    tower3D.position.set(1.6, 2.4, -1.8);
    sceneGroups[6].add(tower3D);

    const rocket3D = new THREE.Group();
    rocket3D.position.set(2.8, 0, -1.8);
    const coreStage = new THREE.Mesh(new THREE.CylinderGeometry(0.32, 0.32, 3.4, 20), new THREE.MeshLambertMaterial({ color: 0xea580c }));
    coreStage.position.y = 1.7;
    const noseCone = new THREE.Mesh(new THREE.ConeGeometry(0.32, 0.9, 20), new THREE.MeshLambertMaterial({ color: 0xffffff }));
    noseCone.position.y = 3.85;
    const srbL = new THREE.Mesh(new THREE.CylinderGeometry(0.14, 0.14, 2.6, 16), new THREE.MeshLambertMaterial({ color: 0xf8fafc }));
    srbL.position.set(-0.46, 1.3, 0);
    const srbR = srbL.clone();
    srbR.position.x = 0.46;
    const rocketFlame = new THREE.Mesh(new THREE.ConeGeometry(0.45, 1.4, 16), new THREE.MeshBasicMaterial({ color: 0xf97316 }));
    rocketFlame.rotation.x = Math.PI;
    rocketFlame.position.y = -0.6;
    rocketFlame.visible = false;
    rocket3D.add(coreStage, noseCone, srbL, srbR, rocketFlame);
    sceneGroups[6].add(rocket3D);
    sceneGroups[6].add(create3DChristmasTree(-6.2, -2.0, 1.1, true));

    // --- POPULATE SCENE 7: MOON SURFACE (Earth + Lander + Moon Alien + Santa Booster Shop) ---
    const moonFloor = new THREE.Mesh(new THREE.BoxGeometry(26, 1, 14), new THREE.MeshLambertMaterial({ color: 0x94a3b8 }));
    moonFloor.position.set(0, -0.5, 0);
    moonFloor.receiveShadow = true;
    sceneGroups[7].add(moonFloor);

    const bigEarth = new THREE.Mesh(new THREE.SphereGeometry(1.4, 28, 24), new THREE.MeshBasicMaterial({ color: 0x1d4ed8 }));
    bigEarth.position.set(4.8, 4.6, -5.5);
    const earthLand = new THREE.Mesh(new THREE.SphereGeometry(1.42, 20, 16, 0, 1.6, 0.5, 1.4), new THREE.MeshBasicMaterial({ color: 0x22c55e }));
    earthLand.position.copy(bigEarth.position);
    sceneGroups[7].add(bigEarth, earthLand);

    // Lunar Lander at x = -4.6
    const lander3D = new THREE.Group();
    lander3D.position.set(-4.6, 0, -1.6);
    const landerCab = new THREE.Mesh(new THREE.BoxGeometry(1.3, 0.85, 1.1), new THREE.MeshLambertMaterial({ color: 0xfacc15 }));
    landerCab.position.y = 1.05;
    const landerBoosters = new THREE.Mesh(new THREE.BoxGeometry(1.65, 0.75, 0.5), new THREE.MeshLambertMaterial({ color: 0xea580c }));
    landerBoosters.position.y = 0.55;
    landerBoosters.visible = false;
    lander3D.add(landerCab, landerBoosters);
    sceneGroups[7].add(lander3D);

    // Friendly Green Moon Alien at x = -0.3
    const alien3D = new THREE.Group();
    alien3D.position.set(-0.3, 0, -1.4);
    const alienBody = new THREE.Mesh(new THREE.SphereGeometry(0.32, 16, 14), new THREE.MeshLambertMaterial({ color: 0x4ade80 }));
    alienBody.position.y = 0.45;
    const alienHead = new THREE.Mesh(new THREE.SphereGeometry(0.38, 16, 14), new THREE.MeshLambertMaterial({ color: 0x4ade80 }));
    alienHead.scale.set(1.2, 0.85, 1);
    alienHead.position.y = 0.98;
    alien3D.add(alienBody, alienHead);
    sceneGroups[7].add(alien3D);

    // Santa Claus on Moon at x = 2.4
    const moonSanta3D = new THREE.Group();
    moonSanta3D.position.set(2.4, 0, -1.4);
    const santaCoat = new THREE.Mesh(new THREE.CylinderGeometry(0.28, 0.42, 0.9, 16), new THREE.MeshLambertMaterial({ color: 0xdc2626 }));
    santaCoat.position.y = 0.45;
    const santaHead = new THREE.Mesh(new THREE.SphereGeometry(0.28, 16, 14), new THREE.MeshLambertMaterial({ color: 0xfde68a }));
    santaHead.position.y = 1.12;
    const santaHat = new THREE.Mesh(new THREE.ConeGeometry(0.28, 0.5, 16), new THREE.MeshLambertMaterial({ color: 0xdc2626 }));
    santaHat.position.y = 1.52;
    moonSanta3D.add(santaCoat, santaHead, santaHat);
    sceneGroups[7].add(moonSanta3D);
    sceneGroups[7].add(create3DChristmasTree(6.2, -2.0, 1.05, false));

    // 3D Fireworks particle pool
    let fireworks3D = [];
    function launchFirework3D(originX) {
      audio.playSfx('firework');
      const colors = [0xef4444, 0xfacc15, 0x38bdf8, 0x4ade80, 0xf472b6, 0xc084fc];
      for (let b = 0; b < 3; b++) {
        const cx = Math.max(-6, Math.min(6, originX + (b - 1) * 2.2));
        const cy = 3.2 + Math.random() * 1.6;
        const cz = -2.0;
        const col = colors[Math.floor(Math.random() * colors.length)];
        for (let i = 0; i < 20; i++) {
          const mesh = new THREE.Mesh(
            new THREE.SphereGeometry(0.08, 8, 8),
            new THREE.MeshBasicMaterial({ color: col })
          );
          mesh.position.set(cx, cy, cz);
          const theta = Math.random() * Math.PI * 2;
          const phi = Math.random() * Math.PI;
          const spd = 0.06 + Math.random() * 0.08;
          scene3D.add(mesh);
          fireworks3D.push({
            mesh,
            vx: Math.sin(phi) * Math.cos(theta) * spd,
            vy: Math.cos(phi) * spd + 0.04,
            vz: Math.sin(phi) * Math.sin(theta) * spd,
            life: 1.0
          });
        }
      }
      state.happiness = Math.min(100, state.happiness + 8);
      state.snoopy.playAnimTimer = 45;
      addExp(12);
      progressQuest('q_outdoor', 1);
      updateHUD();
    }

    // Fallen Star logic in 3D
    let fallenStar = null;
    let fallenStarSpawnTimer = 14;

    function spawnFallenStarOutdoors() {
      if (fallenStar) return;
      const targetX = (Math.random() - 0.5) * 9;
      fallenStar = { x: targetX, y: 0.45, state: 'landed', vy: 0, bobPhase: 0 };
      fallenStar3D.position.set(targetX, 0.45, 0.3);
      fallenStar3D.visible = true;
      if (state.scene === 0) {
        showToast('⭐ Một ngôi sao băng 3D vừa đáp xuống sân ngoài trời!');
      }
    }

    function triggerFallenStarLaunch() {
      if (!fallenStar || fallenStar.state === 'launching') return;
      fallenStar.state = 'launching';
      fallenStar.vy = 0.24;
      audio.playSfx('firework');
      const reward = 5;
      state.coins += reward;
      state.happiness = Math.min(100, state.happiness + 10);
      addExp(20);
      showToast(`🌟 Ngôi sao bay vút lên trời & nở pháo hoa! +${reward} Nola (N)!`);
      updateHUD();
    }

    // Rocket launch & return
    let rocketAnim = { active: false, yOffset: 0, vy: 0.03 };

    function launchArtemisToMoon() {
      if (rocketAnim.active || state.rocketLaunching) return;
      state.rocketLaunching = true;
      rocketAnim = { active: true, yOffset: 0, vy: 0.03 };
      rocketFlame.visible = true;
      audio.playSfx('rocket');
      showToast('🚀 Khai hỏa tên lửa Artemis II hướng thẳng tới Mặt Trăng!');

      const overlay = document.getElementById('spaceFadeOverlay');
      const iconEl = document.getElementById('spaceFadeIcon');
      const textEl = document.getElementById('spaceFadeText');

      setTimeout(() => {
        iconEl.textContent = '🚀';
        textEl.textContent = 'Tên lửa Artemis II đang lao vút qua tầng khí quyển...';
        overlay.style.opacity = '1';
      }, 850);

      setTimeout(() => {
        iconEl.textContent = '🌕';
        textEl.textContent = 'Đã hạ cánh an toàn lên bề mặt Mặt Trăng! Nhìn kìa, Trái Đất xanh biếc!';
      }, 1550);

      setTimeout(() => {
        rocketAnim.active = false;
        rocketAnim.yOffset = 0;
        rocket3D.position.y = 0;
        rocketFlame.visible = false;
        state.rocketLaunching = false;
        switchScene(7);
        progressQuest('q_space', 1);
        addExp(30);
        overlay.style.opacity = '0';
      }, 2300);
    }

    function returnFromMoonToEarth() {
      if (state.boosterParts < 1) {
        showToast('🎅 Cần lắp tầng đẩy Booster do Ông già Noel bán trên Mặt Trăng để bay về Trái Đất!');
        return;
      }
      const overlay = document.getElementById('spaceFadeOverlay');
      const iconEl = document.getElementById('spaceFadeIcon');
      const textEl = document.getElementById('spaceFadeText');
      iconEl.textContent = '🌍';
      textEl.textContent = 'Tầng đẩy Booster khai hỏa! Đang bay trở về Trái Đất Giáng Sinh...';
      overlay.style.opacity = '1';
      audio.playSfx('rocket');

      setTimeout(() => {
        state.boosterParts = Math.max(0, state.boosterParts - 1);
        switchScene(0);
        overlay.style.opacity = '0';
        showToast('🎄 Snoopy đã trở về sân Giáng Sinh an toàn nhờ tầng đẩy Booster!');
      }, 950);
    }

    /**
     * ============================================================================
     * 7. NÚT TƯƠNG TÁC KHI LẠI GẦN VẬT THỂ TRONG KHÔNG GIAN 3D
     * ============================================================================
     */
    let currentProximityAction = null;
    const proxContainer = document.getElementById('proximityActionContainer');
    const proxBtn = document.getElementById('proximityActionBtn');
    const proxIcon = document.getElementById('proxIcon');
    const proxLabel = document.getElementById('proxLabel');

    proxBtn.addEventListener('click', () => {
      if (currentProximityAction && typeof currentProximityAction.fn === 'function') {
        currentProximityAction.fn();
      }
    });

    function project3DToScreen(x, y, z) {
      const vec = new THREE.Vector3(x, y, z);
      vec.project(camera);
      return {
        x: (vec.x * 0.5 + 0.5) * window.innerWidth,
        y: (-vec.y * 0.5 + 0.5) * window.innerHeight
      };
    }

    function updateProximityInteraction() {
      if (state.isSleeping) {
        proxContainer.classList.add('hidden');
        currentProximityAction = null;
        return;
      }

      const sx = state.snoopy.x;
      let candidate = null;

      if (state.scene === 0) {
        if (fallenStar && fallenStar.state === 'landed' && Math.abs(sx - fallenStar.x) < 1.3) {
          candidate = {
            wx: fallenStar.x, wy: 1.4, wz: 0.3,
            icon: '🌟',
            label: 'Nhặt sao băng phóng pháo hoa (+5 Nola)',
            fn: () => triggerFallenStarLaunch()
          };
        } else if (Math.abs(sx - (-6.2)) < 1.4) {
          candidate = {
            wx: -6.2, wy: 3.2, wz: -1.8,
            icon: '🔔',
            label: 'Rung chuông nhận quà',
            fn: () => {
              if (state.bellCooldown > 0) {
                showToast(`⏳ Chuông đang ngân vang, đợi ${state.bellCooldown}s nữa nhé!`);
                return;
              }
              state.bellCooldown = 15;
              const giftCoins = 3 + Math.floor(Math.random() * 4);
              state.coins += giftCoins;
              state.happiness = Math.min(100, state.happiness + 8);
              state.snoopy.playAnimTimer = 50;
              audio.playSfx('bell');
              addExp(15);
              progressQuest('q_outdoor', 1);
              showToast(`🔔 Leng keng! Ông già Noel tặng +${giftCoins} Nola! (+15 EXP)`);
              updateHUD();
            }
          };
        } else if (Math.abs(sx - (-2.4)) < 1.3) {
          candidate = {
            wx: -2.4, wy: 1.5, wz: -0.8,
            icon: '🎆',
            label: 'Bắn pháo hoa 3D',
            fn: () => launchFirework3D(-2.4)
          };
        } else if (Math.abs(sx - 0) < 1.3) {
          const stageLabels = ['Đắp đầu người tuyết', 'Đội mũ & quàng khăn', 'Chơi với Người tuyết'];
          candidate = {
            wx: 0, wy: 2.2, wz: -1.2,
            icon: '⛄',
            label: stageLabels[state.snowmanStage - 1],
            fn: () => {
              if (state.snowmanStage < 3) {
                state.snowmanStage += 1;
                showToast(`⛄ Tuyệt vời! Người tuyết 3D đã nâng lên cấp ${state.snowmanStage}/3!`);
              } else {
                showToast('⛄ Snoopy nhảy múa vui vẻ quanh Người tuyết!');
              }
              state.happiness = Math.min(100, state.happiness + 9);
              state.snoopy.playAnimTimer = 55;
              audio.playSfx('jump');
              addExp(14);
              progressQuest('q_outdoor', 1);
              updateHUD();
            }
          };
        } else if (Math.abs(sx - 2.3) < 1.3) {
          candidate = {
            wx: 2.3, wy: 1.2, wz: -0.7,
            icon: '🛷',
            label: 'Lướt xe trượt tuyết',
            fn: () => {
              state.sledRideTimer = 140;
              state.snoopy.dir = 1;
              state.happiness = Math.min(100, state.happiness + 11);
              audio.playSfx('win');
              addExp(16);
              progressQuest('q_outdoor', 1);
              showToast('🛷 Vù vù! Snoopy lướt xe trượt tuyết Giáng sinh!');
              updateHUD();
            }
          };
        } else if (Math.abs(sx - 4.2) < 1.3) {
          candidate = {
            wx: 4.2, wy: 1.3, wz: -0.7,
            icon: '❄️',
            label: 'Ném cầu tuyết',
            fn: () => {
              audio.playSfx('throw');
              state.happiness = Math.min(100, state.happiness + 7);
              state.snoopy.playAnimTimer = 40;
              addExp(12);
              progressQuest('q_outdoor', 1);
              showToast('❄️ Bụp bụp! Snoopy ném cầu tuyết tung tóe!');
              updateHUD();
            }
          };
        }
      } else if (state.scene === 1) {
        if (Math.abs(sx - (-4.6)) < 1.5) {
          candidate = { wx: -4.6, wy: 1.6, wz: -1.2, icon: '🛁', label: 'Tắm bọt & chải lông', fn: () => groomSnoopy() };
        } else if (state.messyToys.length > 0 && Math.abs(sx - 1.5) < 1.8) {
          candidate = { wx: 1.2, wy: 1.3, wz: 0.4, icon: '📦', label: 'Dọn đồ chơi vào hộp', fn: () => tidyBedroomToys() };
        } else if (Math.abs(sx - 3.8) < 1.7) {
          candidate = { wx: 3.8, wy: 1.6, wz: -1.4, icon: '💤', label: 'Đi ngủ trên giường', fn: () => startSleeping() };
        }
      } else if (state.scene === 2) {
        if (Math.abs(sx - (-5.2)) < 1.5) {
          candidate = { wx: -5.2, wy: 3.4, wz: -2.4, icon: '🧊', label: 'Mở Tủ lạnh', fn: () => openKitchenModal() };
        } else if (Math.abs(sx - (-1.3)) < 1.6) {
          candidate = { wx: -1.3, wy: 2.3, wz: -2.4, icon: '🍳', label: 'Nấu ăn', fn: () => openKitchenModal() };
        } else if (Math.abs(sx - 2.8) < 1.7) {
          candidate = { wx: 2.8, wy: 1.9, wz: -1.2, icon: '🍽️', label: 'Ngồi Bàn Ăn (Góc cận)', fn: () => openDiningTableModal() };
        }
      } else if (state.scene === 3) {
        if (sx >= -5.0 && sx <= 5.0) {
          candidate = { wx: sx, wy: 1.8, wz: -1.2, icon: '🌱', label: 'Chăm sóc vườn', fn: () => openGardenModal() };
        }
      } else if (state.scene === 4) {
        if (Math.abs(sx - (-4.0)) < 1.7) {
          candidate = { wx: -4.0, wy: 3.1, wz: -2.4, icon: '🛍️', label: 'Xem kệ đồ ăn', fn: () => openShopModal() };
        } else if (Math.abs(sx - 0.2) < 1.7) {
          candidate = { wx: 0.2, wy: 3.1, wz: -2.4, icon: '🛒', label: 'Mua nguyên liệu', fn: () => openShopModal() };
        }
      } else if (state.scene === 5) {
        if (Math.abs(sx - (-4.2)) < 1.7) {
          candidate = { wx: -4.2, wy: 3.3, wz: -2.3, icon: '👔', label: 'Mở Tủ Đồ & Thay Đồ 3D', fn: () => openWardrobeModal('outfits') };
        } else if (Math.abs(sx - 0.6) < 1.6) {
          candidate = { wx: 0.6, wy: 2.8, wz: -2.0, icon: '💄', label: 'Bàn Trang Điểm & Son', fn: () => openWardrobeModal('makeup') };
        } else if (Math.abs(sx - 4.0) < 1.8) {
          candidate = { wx: 4.0, wy: 2.4, wz: -1.5, icon: '💎', label: 'Shop Đồ Chơi & Trang Sức', fn: () => openStyleShopModal() };
        }
      } else if (state.scene === 6) {
        if (Math.abs(sx - 2.6) < 2.1) {
          candidate = { wx: 2.8, wy: 3.8, wz: -1.8, icon: '🚀', label: 'Phóng Tên Lửa Artemis II lên Mặt Trăng!', fn: () => launchArtemisToMoon() };
        }
      } else if (state.scene === 7) {
        if (Math.abs(sx - (-0.3)) < 1.4) {
          candidate = {
            wx: -0.3, wy: 1.8, wz: -1.4,
            icon: '👽',
            label: 'Trò chuyện với Người Ngoài Hành Tinh (+3 Nola)',
            fn: () => {
              state.coins += 3;
              state.happiness = Math.min(100, state.happiness + 10);
              state.snoopy.playAnimTimer = 45;
              audio.playSfx('win');
              addExp(15);
              showToast('👽 "Zorblax chào Snoopy!" Người ngoài hành tinh tặng +3 Nola!');
              updateHUD();
            }
          };
        } else if (Math.abs(sx - 2.4) < 1.4) {
          candidate = {
            wx: 2.4, wy: 2.1, wz: -1.4,
            icon: '🎅',
            label: state.boosterParts > 0 ? 'Đã có Tầng đẩy Booster!' : 'Mua Tầng đẩy Booster về Trái Đất (10 Nola)',
            fn: () => buyMoonBooster()
          };
        } else if (Math.abs(sx - (-4.6)) < 1.7) {
          candidate = { wx: -4.6, wy: 2.0, wz: -1.6, icon: '🌍', label: 'Bay Tên Lửa Về Trái Đất', fn: () => returnFromMoonToEarth() };
        }
      }

      if (candidate) {
        currentProximityAction = candidate;
        proxIcon.textContent = candidate.icon;
        proxLabel.textContent = candidate.label;
        const scr = project3DToScreen(candidate.wx, candidate.wy, candidate.wz);
        proxContainer.style.left = Math.max(105, Math.min(window.innerWidth - 105, scr.x)) + 'px';
        proxContainer.style.top = Math.max(95, Math.min(window.innerHeight - 90, scr.y)) + 'px';
        proxContainer.classList.remove('hidden');
      } else {
        currentProximityAction = null;
        proxContainer.classList.add('hidden');
      }
    }

    function tidyBedroomToys() {
      if (state.messyToys.length === 0) return;
      state.messyToys = [];
      state.toyBoxFull = true;
      state.happiness = Math.min(100, state.happiness + 8);
      state.snoopy.playAnimTimer = 45;
      audio.playSfx('win');
      addExp(15);
      showToast('📦 Snoopy đã dọn gọn đồ chơi vào hộp rồi! Phòng ngủ ngăn nắp hẳn!');
      updateHUD();
    }

    function buyMoonBooster() {
      if (state.boosterParts > 0) {
        showToast('🚀 Bạn đã có Tầng đẩy Booster rồi! Lại tàu đổ bộ để bay về Trái Đất nhé!');
        return;
      }
      if (state.coins < 10) {
        showToast('❌ Cần 10 Nola để mua Tầng đẩy Booster từ Ông già Noel!');
        return;
      }
      state.coins -= 10;
      state.boosterParts = 1;
      audio.playSfx('coin');
      addExp(20);
      showToast('🎅 Đã mua Tầng đẩy Booster! Giờ có thể bay về Trái Đất rồi!');
      updateHUD();
    }

    function groomSnoopy() {
      if (state.isSleeping) {
        showToast('💤 Snoopy đang ngủ ngon lành!');
        return;
      }
      if (state.scene !== 1) switchScene(1);
      state.snoopy.x = -4.6;
      state.bathAnimTimer = 95;
      state.cleanliness = Math.min(100, state.cleanliness + 35);
      state.muddy = false;
      state.happiness = Math.min(100, state.happiness + 10);
      state.snoopy.playAnimTimer = 60;
      audio.playSfx('bell');
      addExp(15);
      syncSnoopy3DAppearance(mainSnoopyRig);
      showToast('🛁 Snoopy tắm bọt & chải lông thơm tho sạch bong (+35% Sạch sẽ, +15 EXP)!');
      updateHUD();
    }

    /**
     * ============================================================================
     * 8. CƠ CHẾ BÀN ĂN GÓC CẬN CẢNH TRONG NHÀ BẾP & ĐÚT TỪNG MIẾNG BẰNG MUỖNG
     * ============================================================================
     */
    const diningCanvas = document.getElementById('diningCanvas');
    const dCtx = diningCanvas.getContext('2d');
    let diningRafId = null;

    const diningState = {
      activeFoodUid: null,
      activeRecipe: null,
      bites: [],
      spoon: { x: 540, y: 265, holdingBite: null, dragging: false },
      snoopyMouthOpen: false,
      snoopyChewTimer: 0,
      particles: []
    };

    function openDiningTableModal() {
      if (state.isSleeping) {
        showToast('💤 Snoopy đang ngủ! Hãy đánh thức Snoopy trước nhé.');
        return;
      }
      if (state.scene !== 2) switchScene(2);

      diningState.spoon = { x: 545, y: 265, holdingBite: null, dragging: false };
      diningState.snoopyMouthOpen = false;
      diningState.snoopyChewTimer = 0;
      diningState.particles = [];

      if (diningState.bites.length === 0 && state.cookedTray.length > 0) {
        serveDishToPlate(state.cookedTray[0].uid);
      } else {
        updateDiningHint();
      }

      renderDiningInventory();
      openModal('diningModal');

      if (diningRafId) cancelAnimationFrame(diningRafId);
      diningLoop();
    }

    function closeDiningTableModal() {
      if (diningRafId) {
        cancelAnimationFrame(diningRafId);
        diningRafId = null;
      }
      closeModal('diningModal');
    }

    function updateDiningHint() {
      const hint = document.getElementById('diningHintBanner');
      if (diningState.spoon.holdingBite) {
        hint.textContent = '🥄 Đưa chiếc muỗng lên miệng Snoopy đang há to nhé!';
      } else if (diningState.bites.length > 0) {
        hint.textContent = '🥄 Kéo chiếc muỗng chạm vào miếng thức ăn trên đĩa để múc!';
      } else if (state.cookedTray.length > 0) {
        hint.textContent = '👇 Chọn một món ăn bên dưới để bày lên đĩa!';
      } else {
        hint.textContent = '🍳 Hết món rồi! Hãy vào Bếp nấu thêm hoặc mua tại Siêu thị!';
      }
    }

    function renderDiningInventory() {
      const list = document.getElementById('diningInventoryList');
      if (state.cookedTray.length === 0) {
        list.innerHTML = `<span class="text-xs text-slate-400 italic px-2">Khay trống — Nấu trong Bếp hoặc mua bánh kẹo ở Siêu thị nhé!</span>`;
        return;
      }
      list.innerHTML = state.cookedTray.map(item => {
        const rec = RECIPES.find(r => r.id === item.recipeId);
        const isServed = diningState.activeFoodUid === item.uid;
        return `
          <button
            onclick="serveDishToPlate(${item.uid})"
            class="btn-festive shrink-0 px-3 py-1.5 rounded-2xl border ${isServed ? 'bg-amber-500/35 border-amber-300 ring-2 ring-amber-400' : 'bg-slate-800 hover:bg-slate-700 border-slate-600'} flex items-center gap-2 text-left transition"
          >
            <span class="text-2xl">${rec.icon}</span>
            <div>
              <div class="text-xs font-extrabold text-amber-200 leading-tight">${rec.name}</div>
              <div class="text-[10px] text-emerald-300">+${rec.hunger} No • +${rec.exp} EXP</div>
            </div>
          </button>
        `;
      }).join('');
    }

    function serveDishToPlate(uid) {
      const item = state.cookedTray.find(f => f.uid === uid);
      if (!item) return;
      const rec = RECIPES.find(r => r.id === item.recipeId);

      diningState.activeFoodUid = uid;
      diningState.activeRecipe = rec;
      diningState.spoon.holdingBite = null;
      diningState.spoon.x = 545;
      diningState.spoon.y = 265;

      diningState.bites = [
        { id: 1, dx: -36, dy: 4,   icon: rec.icon, scale: 0.92 },
        { id: 2, dx: 36,  dy: 4,   icon: rec.icon, scale: 0.92 },
        { id: 3, dx: 0,   dy: -10, icon: rec.icon, scale: 1.0 }
      ];

      audio.playSfx('jump');
      renderDiningInventory();
      updateDiningHint();
    }

    function getDiningCanvasPos(e) {
      const rect = diningCanvas.getBoundingClientRect();
      return {
        x: (e.clientX - rect.left) * (diningCanvas.width / rect.width),
        y: (e.clientY - rect.top) * (diningCanvas.height / rect.height)
      };
    }

    diningCanvas.addEventListener('pointerdown', (e) => {
      const pos = getDiningCanvasPos(e);
      diningState.spoon.x = pos.x;
      diningState.spoon.y = pos.y;
      diningState.spoon.dragging = true;
      diningCanvas.setPointerCapture(e.pointerId);
    });

    diningCanvas.addEventListener('pointermove', (e) => {
      if (!diningState.spoon.dragging) return;
      const pos = getDiningCanvasPos(e);
      diningState.spoon.x = Math.max(40, Math.min(diningCanvas.width - 40, pos.x));
      diningState.spoon.y = Math.max(40, Math.min(diningCanvas.height - 25, pos.y));

      const plateX = 360, plateY = 278;

      if (!diningState.spoon.holdingBite && diningState.bites.length > 0) {
        for (let i = diningState.bites.length - 1; i >= 0; i--) {
          const b = diningState.bites[i];
          if (Math.hypot(diningState.spoon.x - (plateX + b.dx), diningState.spoon.y - (plateY + b.dy)) < 38) {
            diningState.spoon.holdingBite = b;
            diningState.bites.splice(i, 1);
            audio.playSfx('jump');
            updateDiningHint();
            break;
          }
        }
      }

      const mouthDist = Math.hypot(diningState.spoon.x - 360, diningState.spoon.y - 146);
      diningState.snoopyMouthOpen = Boolean(diningState.spoon.holdingBite && mouthDist < 125);

      if (diningState.spoon.holdingBite && mouthDist < 48) {
        consumeScoopedBite();
      }
    });

    diningCanvas.addEventListener('pointerup', () => {
      diningState.spoon.dragging = false;
      diningState.snoopyMouthOpen = false;
    });

    function consumeScoopedBite() {
      const rec = diningState.activeRecipe;
      if (!rec) return;

      diningState.spoon.holdingBite = null;
      diningState.snoopyMouthOpen = false;
      diningState.snoopyChewTimer = 38;

      const biteHunger = Math.ceil(rec.hunger / 3);
      const biteHappy = Math.ceil(rec.happy / 3);
      const biteExp = Math.ceil(rec.exp / 3);

      state.hunger = Math.min(100, state.hunger + biteHunger);
      state.happiness = Math.min(100, state.happiness + biteHappy);
      addExp(biteExp);

      for (let i = 0; i < 6; i++) {
        diningState.particles.push({
          x: 360 + (Math.random() - 0.5) * 90,
          y: 120 + (Math.random() - 0.5) * 40,
          vy: 1.2 + Math.random() * 1.2,
          icon: i % 2 === 0 ? '❤️' : '✨',
          life: 1.0
        });
      }

      audio.playSfx('eat');

      if (diningState.bites.length === 0) {
        const idx = state.cookedTray.findIndex(f => f.uid === diningState.activeFoodUid);
        if (idx !== -1) state.cookedTray.splice(idx, 1);
        diningState.activeFoodUid = null;
        diningState.activeRecipe = null;
        progressQuest('q_feed', 1);
        showToast(`😋 Snoopy đã ăn sạch đĩa ${rec.name}!`);
        renderDiningInventory();
      } else {
        showToast(`😋 Mlem! Ngon quá (+${biteHunger} No, +${biteExp} EXP)`);
      }

      updateDiningHint();
      updateHUD();
    }

    function diningLoop() {
      const cw = diningCanvas.width;
      const ch = diningCanvas.height;
      dCtx.clearRect(0, 0, cw, ch);

      const bg = dCtx.createLinearGradient(0, 0, 0, ch);
      bg.addColorStop(0, '#451a03');
      bg.addColorStop(0.65, '#78350f');
      bg.addColorStop(1, '#92400e');
      dCtx.fillStyle = bg;
      dCtx.fillRect(0, 0, cw, ch);

      drawCloseUpDiningSnoopy(dCtx, 360, 232);

      dCtx.fillStyle = '#b91c1c';
      dCtx.beginPath();
      dCtx.roundRect(60, 224, cw - 120, 136, 22);
      dCtx.fill();
      dCtx.strokeStyle = '#facc15';
      dCtx.lineWidth = 4;
      dCtx.stroke();

      dCtx.fillStyle = '#fef2f2';
      dCtx.fillRect(210, 226, 300, 134);

      dCtx.fillStyle = '#ffffff';
      dCtx.strokeStyle = '#cbd5e1';
      dCtx.lineWidth = 3;
      dCtx.beginPath();
      dCtx.ellipse(360, 282, 94, 32, 0, 0, Math.PI * 2);
      dCtx.fill();
      dCtx.stroke();

      diningState.bites.forEach((b) => {
        dCtx.save();
        dCtx.font = `${Math.round(36 * b.scale)}px sans-serif`;
        dCtx.textAlign = 'center';
        dCtx.textBaseline = 'middle';
        dCtx.fillText(b.icon, 360 + b.dx, 280 + b.dy);
        dCtx.restore();
      });

      drawInteractiveSpoon(dCtx, diningState.spoon.x, diningState.spoon.y, diningState.spoon.holdingBite);

      for (let i = diningState.particles.length - 1; i >= 0; i--) {
        const p = diningState.particles[i];
        p.y -= p.vy;
        p.life -= 0.022;
        if (p.life <= 0) {
          diningState.particles.splice(i, 1);
        } else {
          dCtx.save();
          dCtx.globalAlpha = p.life;
          dCtx.font = '24px sans-serif';
          dCtx.fillText(p.icon, p.x, p.y);
          dCtx.restore();
        }
      }

      if (diningState.snoopyChewTimer > 0) diningState.snoopyChewTimer--;
      diningRafId = requestAnimationFrame(diningLoop);
    }

    function drawCloseUpDiningSnoopy(ctx, cx, tableY) {
      ctx.save();
      const isChewing = !diningState.snoopyMouthOpen && diningState.snoopyChewTimer > 0;
      const chewSquash = isChewing ? Math.sin(Date.now() * 0.045) * 0.04 : 0;
      const bob = Math.abs(Math.sin(Date.now() * 0.008)) * 3;

      ctx.translate(cx, tableY - bob);
      ctx.scale(1.22 * (1 + chewSquash), 1.22 * (1 - chewSquash));
      ctx.lineCap = 'round';
      ctx.lineJoin = 'round';
      ctx.strokeStyle = '#0d0d0d';

      ctx.fillStyle = '#e5e7eb';
      ctx.lineWidth = 4.0;
      ctx.beginPath();
      ctx.moveTo(-12, -46);
      ctx.bezierCurveTo(-24, -28, -26, -6, -22, 6);
      ctx.lineTo(22, 6);
      ctx.bezierCurveTo(26, -6, 24, -28, 12, -46);
      ctx.closePath();
      ctx.fill();
      ctx.stroke();

      ctx.fillStyle = '#0d0d0d';
      ctx.beginPath();
      ctx.roundRect(-13, -50, 26, 6, 3);
      ctx.fill();

      ctx.save();
      ctx.translate(0, -96);

      [-42, 42].forEach((ex, idx) => {
        ctx.save();
        ctx.translate(ex, -2);
        ctx.rotate((idx === 0 ? 1 : -1) * 0.2);
        ctx.fillStyle = '#0d0d0d';
        ctx.beginPath();
        ctx.ellipse(idx === 0 ? -7 : 7, 15, 11, 24, 0, 0, Math.PI * 2);
        ctx.fill();
        ctx.restore();
      });

      ctx.fillStyle = '#e5e7eb';
      ctx.lineWidth = 4.4;
      ctx.beginPath();
      ctx.moveTo(-32, -14);
      ctx.bezierCurveTo(-34, -44, -18, -54, 0, -54);
      ctx.bezierCurveTo(18, -54, 34, -44, 32, -14);
      ctx.bezierCurveTo(52, -9, 54, 22, 32, 34);
      ctx.bezierCurveTo(15, 42, -15, 42, -32, 34);
      ctx.bezierCurveTo(-54, 22, -52, -9, -32, -14);
      ctx.closePath();
      ctx.fill();
      ctx.stroke();

      ctx.fillStyle = '#0d0d0d';
      ctx.beginPath();
      ctx.ellipse(-16, -16, 4.5, 7, 0, 0, Math.PI * 2);
      ctx.ellipse(16, -16, 4.5, 7, 0, 0, Math.PI * 2);
      ctx.fill();

      ctx.beginPath();
      ctx.ellipse(0, -4, 10.5, 7.8, 0, 0, Math.PI * 2);
      ctx.fill();

      if (diningState.snoopyMouthOpen) {
        ctx.fillStyle = '#881337';
        ctx.beginPath();
        ctx.ellipse(0, 21, 18, 14, 0, 0, Math.PI * 2);
        ctx.fill();
        ctx.stroke();
      } else {
        ctx.lineWidth = 4.2;
        ctx.beginPath();
        ctx.arc(0, 10, 21, 0.15 * Math.PI, 0.85 * Math.PI);
        ctx.stroke();
      }

      ctx.restore();
      ctx.restore();
    }

    function drawInteractiveSpoon(ctx, x, y, holdingBite) {
      ctx.save();
      ctx.translate(x, y);
      ctx.rotate(-0.35);
      ctx.fillStyle = '#cbd5e1';
      ctx.strokeStyle = '#334155';
      ctx.lineWidth = 2.2;
      ctx.beginPath();
      ctx.roundRect(14, -5, 86, 10, 5);
      ctx.fill();
      ctx.stroke();

      ctx.fillStyle = '#f8fafc';
      ctx.beginPath();
      ctx.ellipse(0, 0, 22, 13, 0, 0, Math.PI * 2);
      ctx.fill();
      ctx.stroke();

      if (holdingBite) {
        ctx.rotate(0.35);
        ctx.font = '32px sans-serif';
        ctx.textAlign = 'center';
        ctx.textBaseline = 'middle';
        ctx.fillText(holdingBite.icon, 0, -6);
      }
      ctx.restore();
    }

    /**
     * ============================================================================
     * 9. PHÒNG THAY ĐỒ 3D (XOAY 360° NGẮM NHÂN VẬT GIỐNG HÌNH 100%)
     * ============================================================================
     */
    let currentWardrobeTab = 'outfits';
    let previewRenderer = null;
    let previewScene = null;
    let previewCamera = null;
    let previewRig = null;
    let previewYaw = 0.65;
    let previewDragging = false;
    let previewLastX = 0;
    let previewRafId = null;

    function initWardrobe3DPreview() {
      const pCanvas = document.getElementById('wardrobePreviewCanvas');
      if (!previewRenderer) {
        previewRenderer = new THREE.WebGLRenderer({ canvas: pCanvas, antialias: true });
        previewRenderer.setSize(pCanvas.width, pCanvas.height);
        previewRenderer.setPixelRatio(Math.min(window.devicePixelRatio, 2));

        previewScene = new THREE.Scene();
        previewScene.background = new THREE.Color('#3a3a3a'); // exact neutral dark-grey background from reference images!

        previewCamera = new THREE.PerspectiveCamera(36, pCanvas.width / pCanvas.height, 0.1, 50);
        previewCamera.position.set(0, 1.55, 5.2);
        previewCamera.lookAt(0, 1.38, 0);

        const amb = new THREE.AmbientLight(0xffffff, 0.78);
        const dir = new THREE.DirectionalLight(0xffffff, 0.58);
        dir.position.set(-3, 6, 5);
        previewScene.add(amb, dir);

        previewRig = buildSnoopy3DRig();
        previewScene.add(previewRig.root);

        pCanvas.addEventListener('pointerdown', (e) => {
          previewDragging = true;
          previewLastX = e.clientX;
          pCanvas.setPointerCapture(e.pointerId);
        });
        pCanvas.addEventListener('pointermove', (e) => {
          if (!previewDragging) return;
          previewYaw += (e.clientX - previewLastX) * 0.015;
          previewLastX = e.clientX;
        });
        pCanvas.addEventListener('pointerup', () => { previewDragging = false; });
      }
      syncSnoopy3DAppearance(previewRig);
    }

    function openWardrobeModal(tab = null) {
      if (tab) currentWardrobeTab = tab;
      switchWardrobeTab(currentWardrobeTab);
      openModal('wardrobeModal');
      initWardrobe3DPreview();
      if (previewRafId) cancelAnimationFrame(previewRafId);
      drawWardrobePreviewLoop();
    }

    function switchWardrobeTab(tab) {
      currentWardrobeTab = tab;
      ['outfits', 'accessories', 'makeup'].forEach(t => {
        const el = document.getElementById('wTab_' + t);
        if (t === tab) {
          el.className = 'flex-1 py-1.5 rounded-xl text-xs font-extrabold bg-fuchsia-600 text-white';
        } else {
          el.className = 'flex-1 py-1.5 rounded-xl text-xs font-extrabold bg-slate-700 text-slate-200';
        }
      });
      renderWardrobeTabContent();
    }

    function renderWardrobeTabContent() {
      const area = document.getElementById('wardrobeContentArea');

      if (currentWardrobeTab === 'outfits') {
        area.innerHTML = `
          <div class="text-xs font-extrabold text-fuchsia-300 mb-1.5">Chọn trang phục 3D cho Snoopy (Vest, Đầm, Áo dài, Quần, Phi hành gia NASA):</div>
          <div class="grid grid-cols-2 sm:grid-cols-3 gap-2">
            ${OUTFITS.map(o => {
              const owned = state.ownedOutfits.includes(o.id);
              const active = state.equippedOutfit === o.id;
              return `
                <button onclick="selectOutfit('${o.id}')" class="p-2.5 rounded-2xl border text-left transition flex flex-col justify-between ${active ? 'bg-fuchsia-600/35 border-fuchsia-300 ring-2 ring-fuchsia-400' : (owned ? 'bg-slate-900/90 hover:bg-slate-800 border-slate-600' : 'bg-slate-900/50 border-slate-700 opacity-85')}">
                  <div class="flex items-center gap-2">
                    <span class="text-2xl">${o.icon}</span>
                    <div class="leading-tight">
                      <div class="text-xs font-extrabold text-white">${o.name}</div>
                      <div class="text-[10px] ${active ? 'text-amber-300 font-bold' : (owned ? 'text-emerald-300' : 'text-amber-300')}">
                        ${active ? '✓ Đang mặc' : (owned ? 'Bấm để mặc' : `Mua ${o.price} Nola`)}
                      </div>
                    </div>
                  </div>
                </button>
              `;
            }).join('')}
          </div>
        `;
      } else if (currentWardrobeTab === 'accessories') {
        area.innerHTML = `
          <div class="text-xs font-extrabold text-amber-300 mb-1.5">Chọn Nón lá, Nón Noel, Nơ, Cà vạt, Trang sức & Đồ chơi 3D:</div>
          <div class="grid grid-cols-2 sm:grid-cols-3 gap-2">
            ${ACCESSORIES.map(a => {
              const owned = state.ownedAccessories.includes(a.id);
              const active = state.equippedAccessory === a.id;
              return `
                <button onclick="selectAccessory('${a.id}')" class="p-2.5 rounded-2xl border text-left transition flex flex-col justify-between ${active ? 'bg-amber-500/30 border-amber-300 ring-2 ring-amber-400' : (owned ? 'bg-slate-900/90 hover:bg-slate-800 border-slate-600' : 'bg-slate-900/50 border-slate-700 opacity-85')}">
                  <div class="flex items-center gap-2">
                    <span class="text-2xl">${a.icon}</span>
                    <div class="leading-tight">
                      <div class="text-xs font-extrabold text-white">${a.name}</div>
                      <div class="text-[10px] ${active ? 'text-amber-300 font-bold' : (owned ? 'text-emerald-300' : 'text-amber-300')}">
                        ${active ? '✓ Đang dùng' : (owned ? 'Bấm để đeo/cầm' : `Mua ${a.price} Nola`)}
                      </div>
                    </div>
                  </div>
                </button>
              `;
            }).join('')}
          </div>
        `;
      } else {
        area.innerHTML = `
          <div class="text-xs font-extrabold text-pink-300 mb-1.5">Bảng Màu Trang Điểm & Son Môi 3D (Đỏ, Vàng, Xanh, Tím • Sáng / Tối / Ấm / Lạnh):</div>
          <div class="grid grid-cols-2 sm:grid-cols-3 gap-2">
            ${MAKEUP_COLORS.map(m => {
              const owned = state.ownedMakeup.includes(m.id);
              const active = state.equippedMakeup === m.id;
              return `
                <button onclick="selectMakeup('${m.id}')" class="p-2.5 rounded-2xl border text-left transition flex items-center gap-2.5 ${active ? 'bg-pink-600/35 border-pink-300 ring-2 ring-pink-400' : 'bg-slate-900/90 hover:bg-slate-800 border-slate-600'}">
                  <span class="w-7 h-7 rounded-full border-2 border-white/80 shrink-0 flex items-center justify-center text-[10px] font-black" style="background: ${m.hex || '#334155'}">
                    ${m.hex ? '' : '✕'}
                  </span>
                  <div class="leading-tight">
                    <div class="text-xs font-extrabold text-white">${m.name}</div>
                    <div class="text-[10px] text-slate-300">${m.group}</div>
                    <div class="text-[10px] ${active ? 'text-amber-300 font-bold' : (owned ? 'text-emerald-300' : 'text-amber-300')}">
                      ${active ? '✓ Đang dùng' : (owned ? 'Bấm để thoa' : `Mua ${m.price} Nola`)}
                    </div>
                  </div>
                </button>
              `;
            }).join('')}
          </div>
        `;
      }
    }

    function selectOutfit(id) {
      const item = OUTFITS.find(o => o.id === id);
      if (!item) return;
      if (!state.ownedOutfits.includes(id)) {
        if (state.coins < item.price) {
          showToast(`❌ Cần ${item.price} Nola để mua ${item.name}!`);
          return;
        }
        state.coins -= item.price;
        state.ownedOutfits.push(id);
        audio.playSfx('coin');
        showToast(`🛍️ Đã mua ${item.name}!`);
      } else {
        audio.playSfx('jump');
      }
      state.equippedOutfit = id;
      state.happiness = Math.min(100, state.happiness + 4);
      addExp(6);
      syncSnoopy3DAppearance(mainSnoopyRig);
      if (previewRig) syncSnoopy3DAppearance(previewRig);
      updateHUD();
      renderWardrobeTabContent();
    }

    function selectAccessory(id) {
      const item = ACCESSORIES.find(a => a.id === id);
      if (!item) return;
      if (!state.ownedAccessories.includes(id)) {
        if (state.coins < item.price) {
          showToast(`❌ Cần ${item.price} Nola để mua ${item.name}!`);
          return;
        }
        state.coins -= item.price;
        state.ownedAccessories.push(id);
        audio.playSfx('coin');
        showToast(`🛍️ Đã mua ${item.name}!`);
      } else {
        audio.playSfx('jump');
      }
      state.equippedAccessory = id;
      state.happiness = Math.min(100, state.happiness + 4);
      addExp(6);
      syncSnoopy3DAppearance(mainSnoopyRig);
      if (previewRig) syncSnoopy3DAppearance(previewRig);
      updateHUD();
      renderWardrobeTabContent();
    }

    function selectMakeup(id) {
      const item = MAKEUP_COLORS.find(m => m.id === id);
      if (!item) return;
      if (!state.ownedMakeup.includes(id)) {
        if (state.coins < item.price) {
          showToast(`❌ Cần ${item.price} Nola để mua màu ${item.name}!`);
          return;
        }
        state.coins -= item.price;
        state.ownedMakeup.push(id);
        audio.playSfx('coin');
        showToast(`💄 Đã mua màu trang điểm ${item.name}!`);
      } else {
        audio.playSfx('jump');
      }
      state.equippedMakeup = id;
      addExp(5);
      syncSnoopy3DAppearance(mainSnoopyRig);
      if (previewRig) syncSnoopy3DAppearance(previewRig);
      updateHUD();
      renderWardrobeTabContent();
    }

    function clearOutfit() {
      state.equippedOutfit = 'none';
      state.equippedAccessory = 'none';
      syncSnoopy3DAppearance(mainSnoopyRig);
      if (previewRig) syncSnoopy3DAppearance(previewRig);
      renderWardrobeTabContent();
    }

    function clearMakeup() {
      state.equippedMakeup = 'none';
      syncSnoopy3DAppearance(mainSnoopyRig);
      if (previewRig) syncSnoopy3DAppearance(previewRig);
      renderWardrobeTabContent();
    }

    function randomizeStyle() {
      const ownedO = OUTFITS.filter(o => state.ownedOutfits.includes(o.id));
      const ownedA = ACCESSORIES.filter(a => state.ownedAccessories.includes(a.id));
      const ownedM = MAKEUP_COLORS.filter(m => state.ownedMakeup.includes(m.id));
      if (ownedO.length) state.equippedOutfit = ownedO[Math.floor(Math.random() * ownedO.length)].id;
      if (ownedA.length) state.equippedAccessory = ownedA[Math.floor(Math.random() * ownedA.length)].id;
      if (ownedM.length) state.equippedMakeup = ownedM[Math.floor(Math.random() * ownedM.length)].id;
      audio.playSfx('win');
      syncSnoopy3DAppearance(mainSnoopyRig);
      if (previewRig) syncSnoopy3DAppearance(previewRig);
      renderWardrobeTabContent();
    }

    function drawWardrobePreviewLoop() {
      const modal = document.getElementById('wardrobeModal');
      if (modal.classList.contains('hidden')) {
        previewRafId = null;
        return;
      }
      if (!previewDragging) previewYaw += 0.012;
      if (previewRig && previewRenderer) {
        previewRig.root.rotation.y = previewYaw;
        previewRig.bodyPivot.position.y = 0.62 + Math.sin(Date.now() * 0.005) * 0.02;
        previewRenderer.render(previewScene, previewCamera);
      }
      previewRafId = requestAnimationFrame(drawWardrobePreviewLoop);
    }

    function openStyleShopModal() {
      document.getElementById('styleShopCoinText').textContent = state.coins;
      const body = document.getElementById('styleShopBody');

      const toyItems = ACCESSORIES.filter(a => a.cat === 'toy' || a.cat === 'jewelry' || a.cat === 'hat');
      const outfitItems = OUTFITS.filter(o => o.price > 0);

      body.innerHTML = `
        <div>
          <h3 class="text-sm font-extrabold text-amber-300 mb-2">🎅 Ông Già Noel — Linh Kiện Tên Lửa Về Trái Đất</h3>
          <div class="grid grid-cols-1 sm:grid-cols-2 gap-2.5">
            <div class="bg-slate-800/90 border border-amber-400/50 rounded-2xl p-3 flex items-center justify-between">
              <div class="flex items-center gap-2.5">
                <span class="text-3xl">🚀</span>
                <div>
                  <div class="text-xs font-extrabold text-white">Tầng Đẩy Booster Artemis</div>
                  <div class="text-[11px] text-slate-300">
                    Đang có: <b class="text-emerald-300">${state.boosterParts}</b> tầng đẩy
                  </div>
                </div>
              </div>
              <button onclick="buyMoonBooster(); openStyleShopModal();" class="bg-amber-400 hover:bg-amber-300 text-slate-950 px-3 py-1.5 rounded-xl text-xs font-extrabold">Mua 10N</button>
            </div>
          </div>
        </div>

        <div>
          <h3 class="text-sm font-extrabold text-sky-300 mb-2">🧸 Đồ Chơi, Trang Sức & Nón (Rubik, Máy ảnh, Tên lửa đồ chơi, Nón lá)</h3>
          <div class="grid grid-cols-2 sm:grid-cols-4 gap-2.5">
            ${toyItems.map(t => {
              const owned = state.ownedAccessories.includes(t.id);
              return `
                <div class="bg-slate-800/90 border border-slate-700 rounded-2xl p-2.5 flex flex-col justify-between">
                  <div class="flex items-center gap-2">
                    <span class="text-2xl">${t.icon}</span>
                    <div class="text-xs font-extrabold text-white leading-tight">${t.name}</div>
                  </div>
                  <button onclick="selectAccessory('${t.id}'); openStyleShopModal();" class="mt-2 w-full py-1.5 rounded-xl text-xs font-extrabold ${owned ? 'bg-emerald-700 text-emerald-100' : 'bg-amber-400 hover:bg-amber-300 text-slate-950'}">
                    ${owned ? '✓ Đã sở hữu' : `Mua ${t.price} Nola`}
                  </button>
                </div>
              `;
            }).join('')}
          </div>
        </div>

        <div>
          <h3 class="text-sm font-extrabold text-fuchsia-300 mb-2">👔 Bộ Sưu Tập Trang Phục (Vest, Đầm, Áo Dài, Quần & NASA)</h3>
          <div class="grid grid-cols-2 sm:grid-cols-4 gap-2.5">
            ${outfitItems.map(o => {
              const owned = state.ownedOutfits.includes(o.id);
              return `
                <div class="bg-slate-800/90 border border-slate-700 rounded-2xl p-2.5 flex flex-col justify-between">
                  <div class="flex items-center gap-2">
                    <span class="text-2xl">${o.icon}</span>
                    <div class="text-xs font-extrabold text-white leading-tight">${o.name}</div>
                  </div>
                  <button onclick="selectOutfit('${o.id}'); openStyleShopModal();" class="mt-2 w-full py-1.5 rounded-xl text-xs font-extrabold ${owned ? 'bg-emerald-700 text-emerald-100' : 'bg-fuchsia-500 hover:bg-fuchsia-400 text-white'}">
                    ${owned ? '✓ Đã sở hữu' : `Mua ${o.price} Nola`}
                  </button>
                </div>
              `;
            }).join('')}
          </div>
        </div>
      `;
      openModal('styleShopModal');
    }

    /**
     * ============================================================================
     * 10. ĐIỀU KHIỂN DI CHUYỂN 3D (A, S, D/B), NHẢY & CHẠM VÀO SNOOPY
     * ============================================================================
     */
    const keys = {};
    window.addEventListener('keydown', (e) => {
      const k = e.key.toLowerCase();
      keys[k] = true;
      if (k === 's' || k === ' ') {
        if (document.querySelectorAll('.fixed:not(.hidden) #kitchenModal, .fixed:not(.hidden) #shopModal, .fixed:not(.hidden) #gardenModal, .fixed:not(.hidden) #questModal, .fixed:not(.hidden) #minigameModal, .fixed:not(.hidden) #diningModal, .fixed:not(.hidden) #wardrobeModal, .fixed:not(.hidden) #styleShopModal, .fixed:not(.hidden) #accountModal').length === 0) {
          e.preventDefault();
          triggerJump();
        }
      }
    });
    window.addEventListener('keyup', (e) => {
      keys[e.key.toLowerCase()] = false;
    });

    function bindHoldButton(id, keyName) {
      const btn = document.getElementById(id);
      btn.addEventListener('pointerdown', (e) => { e.preventDefault(); keys[keyName] = true; });
      btn.addEventListener('pointerup', () => { keys[keyName] = false; });
      btn.addEventListener('pointerleave', () => { keys[keyName] = false; });
      btn.addEventListener('pointercancel', () => { keys[key
