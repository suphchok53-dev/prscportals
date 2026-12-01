<!DOCTYPE html>
<html lang="th">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no, viewport-fit=cover" />
  <meta name="theme-color" content="#ffffff" />
  <title>SheetBrush Pro — ระบายสี Google Sheets</title>

  <link rel="preconnect" href="https://fonts.googleapis.com" />
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin />
  <link href="https://fonts.googleapis.com/css2?family=Noto+Sans+Thai:wght@400;500;600;700&family=Prompt:wght@400;500;600;700&family=Roboto+Mono:wght@400;500;600&display=swap" rel="stylesheet" />

  <script src="https://cdn.tailwindcss.com"></script>
  <script>
    tailwind.config = {
      theme: {
        extend: {
          fontFamily: {
            sans: ['Prompt', 'Noto Sans Thai', 'system-ui', '-apple-system', 'sans-serif'],
            mono: ['Roboto Mono', 'monospace'],
          },
          colors: {
            brand: {
              50: '#fce8e6',
              100: '#fad2cf',
              500: '#ea4335',
              600: '#d93025',
              700: '#b31412',
            },
            sheet: {
              header: '#f8f9fa',
              border: '#dadce0',
              blue: '#1a73e8',
            }
          }
        }
      }
    };
  </script>

  <!-- Google Identity Services (OAuth 2.0) -->
  <script src="https://accounts.google.com/gsi/client" async defer></script>

  <style>
    :root {
      --sat: env(safe-area-inset-top, 0px);
      --sab: env(safe-area-inset-bottom, 0px);
      --sal: env(safe-area-inset-left, 0px);
      --sar: env(safe-area-inset-right, 0px);
    }

    html, body {
      height: 100dvh;
      width: 100%;
      margin: 0;
      padding: 0;
      overflow: hidden;
      overscroll-behavior: none;
      -webkit-overscroll-behavior: none;
      background-color: #ffffff;
      color: #202124;
      font-family: 'Prompt', 'Noto Sans Thai', system-ui, sans-serif;
      -webkit-tap-highlight-color: transparent;
      -webkit-text-size-adjust: 100%;
      user-select: none;
      -webkit-user-select: none;
    }

    input, textarea, select {
      user-select: text;
      -webkit-user-select: text;
    }

    .hidden {
      display: none !important;
    }

    .app-shell {
      height: 100dvh;
      width: 100%;
      display: flex;
      flex-direction: column;
      padding-top: var(--sat);
      padding-left: var(--sal);
      padding-right: var(--sar);
    }

    /* Native 60fps Sticky Spreadsheet Scroller */
    .sheet-scroller {
      flex: 1;
      overflow: auto;
      position: relative;
      background-color: #f1f3f4;
      -webkit-overflow-scrolling: touch;
      overscroll-behavior: contain;
    }

    .sheet-grid-layout {
      display: grid;
      grid-template-columns: 42px max-content;
      grid-template-rows: 26px max-content;
      width: max-content;
      height: max-content;
      background-color: #ffffff;
    }

    .corner-box {
      position: sticky;
      top: 0;
      left: 0;
      z-index: 30;
      width: 42px;
      height: 26px;
      background-color: #f8f9fa;
      border-right: 1px solid #c4c7c5;
      border-bottom: 1px solid #c4c7c5;
    }

    .corner-box::after {
      content: '';
      position: absolute;
      right: 3px;
      bottom: 3px;
      width: 0;
      height: 0;
      border-style: solid;
      border-width: 0 0 6px 6px;
      border-color: transparent transparent #d93025 transparent;
    }

    .col-header-sticky {
      position: sticky;
      top: 0;
      z-index: 20;
      background-color: #f8f9fa;
      border-bottom: 1px solid #c4c7c5;
      display: block;
    }

    .row-header-sticky {
      position: sticky;
      left: 0;
      z-index: 20;
      background-color: #f8f9fa;
      border-right: 1px solid #c4c7c5;
      display: block;
    }

    #gridCanvas {
      display: block;
      touch-action: none;
      cursor: crosshair;
      background-color: #ffffff;
    }

    .no-scrollbar::-webkit-scrollbar { display: none; }
    .no-scrollbar { -ms-overflow-style: none; scrollbar-width: none; }
    .thin-scroll::-webkit-scrollbar { width: 6px; height: 6px; }
    .thin-scroll::-webkit-scrollbar-thumb { background: #cbd5e1; border-radius: 9999px; }

    .tool-btn { transition: background-color 0.12s, color 0.12s, border-color 0.12s; }
    .tool-btn.active {
      background-color: #fce8e6;
      color: #d93025;
      border-color: #f6aea9;
      font-weight: 600;
    }

    .swatch-btn { transition: transform 0.1s ease; }
    .swatch-btn:active { transform: scale(0.92); }
    .swatch-btn.selected {
      box-shadow: 0 0 0 2px #ffffff, 0 0 0 4px #d93025;
      transform: scale(1.06);
      z-index: 2;
    }

    /* Modals & Slide-up Sheets */
    .modal-backdrop {
      position: fixed;
      inset: 0;
      z-index: 60;
      background: rgba(32, 33, 36, 0.45);
      display: flex;
      align-items: flex-end;
      justify-content: center;
    }
    @media (min-width: 768px) {
      .modal-backdrop {
        align-items: center;
        padding: 16px;
      }
    }

    .modal-card {
      width: 100%;
      max-height: 86dvh;
      background: #ffffff;
      border-radius: 20px 20px 0 0;
      box-shadow: 0 -8px 28px rgba(0, 0, 0, 0.18);
      display: flex;
      flex-direction: column;
      overflow: hidden;
    }
    @media (min-width: 768px) {
      .modal-card {
        max-width: 560px;
        border-radius: 16px;
        box-shadow: 0 18px 42px rgba(0, 0, 0, 0.2);
      }
      .modal-card.wide { max-width: 680px; }
    }

    .safe-bottom-pad { padding-bottom: max(6px, var(--sab)); }
    .sheet-safe-bottom { padding-bottom: max(20px, var(--sab)); }
  </style>
</head>
<body>
  <div class="app-shell">
    <!-- =======================================================================
         1. TOP HEADER BAR (GOOGLE SHEETS WHITE & RED THEME)
         ======================================================================= -->
    <header class="bg-white border-b border-sheet-border z-40 shrink-0">
      <!-- Desktop / Tablet Header (>= 768px) -->
      <div class="hidden md:flex items-center justify-between gap-2 px-3 h-12">
        <div class="flex items-center gap-2 min-w-0">
          <!-- Red SheetBrush Icon -->
          <div class="w-8 h-8 rounded-lg bg-brand-600 text-white flex items-center justify-center shadow-sm shrink-0">
            <svg class="w-4 h-4" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.2">
              <rect x="3" y="3" width="7" height="7" rx="1" fill="currentColor" fill-opacity="0.3"/>
              <rect x="14" y="3" width="7" height="7" rx="1"/>
              <rect x="3" y="14" width="7" height="7" rx="1"/>
              <path d="M14 17.5l2.5 2.5L21 15"/>
            </svg>
          </div>

          <!-- Project Picker Button -->
          <button onclick="openProjectModal()" title="เลือกไฟล์ Google Sheets หรือโปรเจกต์ตัวอย่าง" class="flex items-center gap-1.5 px-2.5 h-8 rounded-lg hover:bg-slate-100 border border-sheet-border text-left transition max-w-[260px]">
            <span id="statusDotDesktop" class="w-2.5 h-2.5 rounded-full bg-brand-600 shrink-0"></span>
            <span id="projectNameDesktop" class="text-sm font-semibold text-slate-800 truncate">แมวแดงพิกเซล (32×32)</span>
            <svg class="w-3.5 h-3.5 text-slate-500 shrink-0" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.2"><path d="m6 9 6 6 6-6"/></svg>
          </button>

          <!-- Sheet Tab Selector -->
          <select id="sheetTabSelectDesktop" onchange="switchSheetTab(this.value)" title="เลือกแท็บชีต" class="h-8 px-2 rounded-lg border border-sheet-border bg-sheet-header text-xs font-semibold text-slate-700 focus:outline-none focus:border-brand-600">
            <option value="PixelCat">PixelCat</option>
          </select>

          <span id="readOnlyBadgeDesktop" class="hidden px-2 py-0.5 rounded bg-amber-100 text-amber-800 text-[11px] font-semibold shrink-0">ดูอย่างเดียว</span>
        </div>

        <!-- Right Controls: Diff-Sync, Auto Checkboxes, Zoom, Google Login -->
        <div class="flex items-center gap-2 shrink-0">
          <!-- Diff-Sync Button -->
          <button id="btnSyncDesktop" onclick="syncToSheets()" class="flex items-center gap-1.5 px-3 h-8 rounded-lg bg-brand-600 hover:bg-brand-700 active:scale-95 text-white text-xs font-semibold shadow-sm transition">
            <svg id="syncIconDesktop" class="w-3.5 h-3.5" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.4"><path d="M21 12a9 9 0 0 0-9-9 9.75 9.75 0 0 0-6.74 2.74L3 8"/><path d="M3 3v5h5"/><path d="M3 12a9 9 0 0 0 9 9 9.75 9.75 0 0 0 6.74-2.74L21 16"/><path d="M16 16h5v5"/></svg>
            <span id="syncLabelDesktop">ซิงก์ (0)</span>
          </button>

          <!-- Auto-Sync & Auto-Pull Checkboxes -->
          <div class="hidden xl:flex items-center gap-2.5 px-2.5 h-8 rounded-lg bg-sheet-header border border-sheet-border text-xs">
            <label class="flex items-center gap-1.5 cursor-pointer select-none">
              <input type="checkbox" id="chkAutoSyncDesktop" onchange="toggleAutoSync(this.checked)" class="accent-brand-600 w-3.5 h-3.5 rounded" />
              <span class="font-medium text-slate-700">Auto-Sync</span>
            </label>
            <span class="w-px h-4 bg-sheet-border"></span>
            <label class="flex items-center gap-1.5 cursor-pointer select-none">
              <input type="checkbox" id="chkAutoPullDesktop" onchange="toggleAutoPull(this.checked)" class="accent-brand-600 w-3.5 h-3.5 rounded" />
              <span class="font-medium text-slate-700">Auto-Pull</span>
            </label>
          </div>

          <!-- Zoom Controls (-, 100%, +) -->
          <div class="flex items-center bg-sheet-header border border-sheet-border rounded-lg h-8 px-1">
            <button onclick="changeZoom(-0.15)" title="ซูมออก" class="w-6 h-6 rounded hover:bg-white text-slate-700 font-bold text-sm flex items-center justify-center">−</button>
            <button onclick="resetZoom()" id="zoomLabelDesktop" title="รีเซ็ตซูม 100%" class="px-1.5 text-xs font-semibold text-slate-700 min-w-[44px] text-center">100%</button>
            <button onclick="changeZoom(0.15)" title="ซูมเข้า" class="w-6 h-6 rounded hover:bg-white text-slate-700 font-bold text-sm flex items-center justify-center">+</button>
          </div>

          <!-- API Settings -->
          <button onclick="openApiModal()" title="ตั้งค่า Google Client ID" class="w-8 h-8 rounded-lg border border-sheet-border bg-white hover:bg-slate-50 text-slate-600 flex items-center justify-center">
            <svg class="w-4 h-4" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><circle cx="12" cy="12" r="3"/><path d="M19.4 15a1.65 1.65 0 0 0 .33 1.82l.06.06a2 2 0 0 1 0 2.83 2 2 0 0 1-2.83 0l-.06-.06a1.65 1.65 0 0 0-1.82-.33 1.65 1.65 0 0 0-1 1.51V21a2 2 0 0 1-2 2 2 2 0 0 1-2-2v-.09A1.65 1.65 0 0 0 9 19.4a1.65 1.65 0 0 0-1.82.33l-.06.06a2 2 0 0 1-2.83 0 2 2 0 0 1 0-2.83l.06-.06a1.65 1.65 0 0 0 .33-1.82 1.65 1.65 0 0 0-1.51-1H3a2 2 0 0 1-2-2 2 2 0 0 1 2-2h.09A1.65 1.65 0 0 0 4.6 9a1.65 1.65 0 0 0-.33-1.82l-.06-.06a2 2 0 0 1 0-2.83 2 2 0 0 1 2.83 0l.06.06a1.65 1.65 0 0 0 1.82.33H9a1.65 1.65 0 0 0 1-1.51V3a2 2 0 0 1 2-2 2 2 0 0 1 2 2v.09a1.65 1.65 0 0 0 1 1.51 1.65 1.65 0 0 0 1.82-.33l.06-.06a2 2 0 0 1 2.83 0 2 2 0 0 1 0 2.83l-.06.06a1.65 1.65 0 0 0-.33 1.82V9a1.65 1.65 0 0 0 1.51 1H21a2 2 0 0 1 2 2 2 2 0 0 1-2 2h-.09a1.65 1.65 0 0 0-1.51 1z"/></svg>
          </button>

          <!-- Login Google -->
          <button id="btnGoogleDesktop" onclick="handleGoogleAuth()" class="flex items-center gap-1.5 px-2.5 h-8 rounded-lg border border-sheet-border bg-white hover:bg-slate-50 text-xs font-semibold text-slate-700 transition">
            <svg class="w-4 h-4 shrink-0" viewBox="0 0 24 24"><path fill="#EA4335" d="M12 5.38c1.62 0 3.06.56 4.21 1.64l3.15-3.15C17.45 2.09 14.97 1 12 1 7.7 1 3.99 3.47 2.18 7.07l3.66 2.84c.87-2.6 3.3-4.53 6.16-4.53z"/><path fill="#4285F4" d="M22.56 12.25c0-.78-.07-1.53-.2-2.25H12v4.26h5.92c-.26 1.37-1.04 2.53-2.21 3.31v2.77h3.57c2.08-1.92 3.28-4.74 3.28-8.09z"/><path fill="#FBBC05" d="M5.84 14.09c-.22-.66-.35-1.36-.35-2.09s.13-1.43.35-2.09V7.07H2.18C1.43 8.55 1 10.22 1 12s.43 3.45 1.18 4.93l2.85-2.22.81-.62z"/><path fill="#34A853" d="M12 23c2.97 0 5.46-.98 7.28-2.66l-3.57-2.77c-.98.66-2.23 1.06-3.71 1.06-2.86 0-5.29-1.93-6.16-4.53H2.18v2.84C3.99 20.53 7.7 23 12 23z"/></svg>
            <span id="googleLabelDesktop">ล็อคอิน Google</span>
          </button>
        </div>
      </div>

      <!-- Mobile Compact Header (< 768px) -->
      <div class="flex md:hidden items-center justify-between gap-1.5 px-2.5 h-12">
        <button onclick="openProjectModal()" class="flex items-center gap-1.5 px-2.5 h-9 rounded-lg bg-sheet-header border border-sheet-border min-w-0 flex-1">
          <span class="w-5 h-5 rounded bg-brand-600 text-white text-[10px] font-bold flex items-center justify-center shrink-0">SB</span>
          <span id="projectNameMobile" class="text-xs font-semibold text-slate-800 truncate">แมวแดงพิกเซล</span>
          <svg class="w-3.5 h-3.5 text-slate-400 shrink-0" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.2"><path d="m6 9 6 6 6-6"/></svg>
        </button>

        <button onclick="syncToSheets()" class="flex items-center gap-1 px-2.5 h-9 rounded-lg bg-brand-600 active:bg-brand-700 text-white text-xs font-semibold shadow-sm shrink-0">
          <svg id="syncIconMobile" class="w-3.5 h-3.5" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.4"><path d="M21 12a9 9 0 0 0-9-9 9.75 9.75 0 0 0-6.74 2.74L3 8"/><path d="M3 3v5h5"/><path d="M3 12a9 9 0 0 0 9 9 9.75 9.75 0 0 0 6.74-2.74L21 16"/><path d="M16 16h5v5"/></svg>
          <span id="syncLabelMobile">ซิงก์ (0)</span>
        </button>

        <button onclick="openMobileMenuModal()" aria-label="เมนูและการเชื่อมต่อ" class="w-9 h-9 rounded-lg border border-sheet-border bg-white flex items-center justify-center text-slate-700 shrink-0">
          <svg class="w-4 h-4" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.2"><line x1="3" y1="6" x2="21" y2="6"/><line x1="3" y1="12" x2="21" y2="12"/><line x1="3" y1="18" x2="21" y2="18"/></svg>
        </button>
      </div>

      <!-- =====================================================================
           2. ALWAYS-VISIBLE QUICK COLOR & BRUSH RIBBON
           ===================================================================== -->
      <div class="flex items-center gap-2 px-2.5 md:px-3 py-1.5 bg-sheet-header border-t border-sheet-border overflow-x-auto no-scrollbar">
        <!-- Active Swatch + Hex + Native Picker -->
        <div class="flex items-center gap-1.5 shrink-0">
          <label id="activeSwatchLabel" class="relative w-7 h-7 rounded-md border border-slate-300 shadow-sm cursor-pointer overflow-hidden shrink-0" style="background:#d93025" title="เลือกสีอิสระ">
            <input type="color" id="nativeColorInput" value="#d93025" oninput="selectColor(this.value, false)" onchange="selectColor(this.value, true)" class="opacity-0 absolute inset-0 w-full h-full cursor-pointer" />
          </label>
          <span id="activeHexText" class="hidden sm:inline text-xs font-mono font-bold text-slate-700">#D93025</span>
        </div>

        <span class="w-px h-5 bg-sheet-border shrink-0"></span>

        <!-- สีในชีตนี้ (Sheet Extracted Colors) -->
        <div id="sheetColorsWrap" class="hidden items-center gap-1 shrink-0">
          <span class="text-[11px] font-medium text-slate-500 whitespace-nowrap">สีในชีตนี้:</span>
          <div id="sheetColorsList" class="flex items-center gap-1"></div>
          <span class="w-px h-5 bg-sheet-border ml-1 shrink-0"></span>
        </div>

        <!-- ล่าสุด (Recent Colors) -->
        <div id="recentColorsWrap" class="flex items-center gap-1 shrink-0">
          <span class="hidden lg:inline text-[11px] font-medium text-slate-500 whitespace-nowrap">ล่าสุด:</span>
          <div id="recentColorsList" class="flex items-center gap-1"></div>
          <span class="w-px h-5 bg-sheet-border ml-1 shrink-0"></span>
        </div>

        <!-- 12 Quick Standard Google Sheets Colors -->
        <div id="quickColorsList" class="flex items-center gap-1 shrink-0"></div>

        <!-- + สีทั้งหมด (48) Button -->
        <button onclick="openToolModal('palette')" class="px-2.5 h-7 rounded-md bg-white hover:bg-brand-50 border border-sheet-border hover:border-brand-500 text-xs font-semibold text-brand-600 whitespace-nowrap shrink-0">
          + สีทั้งหมด (48)
        </button>

        <span class="w-px h-5 bg-sheet-border shrink-0"></span>

        <!-- Brush Sizes (1x1, 2x2, 3x3, 5x5) -->
        <div id="brushSizeGroup" class="flex items-center gap-1 shrink-0"></div>

        <span class="w-px h-5 bg-sheet-border shrink-0"></span>

        <!-- Symmetry Selector (ปิด, ซ้าย-ขวา, บน-ล่าง, 4 ทิศ) -->
        <div class="flex items-center gap-1 shrink-0">
          <span class="hidden lg:inline text-[11px] font-medium text-slate-500">สมมาตร:</span>
          <select id="symmetrySelect" onchange="setSymmetryMode(this.value)" class="h-7 px-2 rounded-md border border-sheet-border bg-white text-xs font-semibold text-slate-700 focus:outline-none focus:border-brand-600">
            <option value="none">ปิด</option>
            <option value="h">ซ้าย-ขวา</option>
            <option value="v">บน-ล่าง</option>
            <option value="4way">4 ทิศ</option>
          </select>
        </div>
      </div>

      <!-- =====================================================================
           3. GOOGLE SHEETS FORMULA BAR (fx) + UNDO/REDO + STYLUS PALM MODE
           ===================================================================== -->
      <div class="flex items-center justify-between h-8 bg-white border-t border-sheet-border px-2.5 gap-2 text-xs">
        <div class="flex items-center gap-2 min-w-0 flex-1">
          <!-- Name Box (Active Cell Coordinate e.g. A1) -->
          <div id="formulaCellCoord" class="w-14 font-mono font-bold text-slate-800 text-center border-r border-sheet-border pr-2 shrink-0">A1</div>
          <!-- fx icon -->
          <span class="font-serif italic font-bold text-slate-400 select-none shrink-0">fx</span>
          <!-- Active Cell Color & Value -->
          <span id="formulaColorChip" class="w-3.5 h-3.5 rounded-sm border border-slate-300 bg-white shrink-0"></span>
          <span id="formulaCellInfo" class="font-mono text-[11px] text-slate-600 truncate">ว่าง (#FFFFFF)</span>
        </div>

        <div class="flex items-center gap-1.5 shrink-0">
          <!-- Friend Demo Quick Button (Demo Mode) -->
          <button id="btnDemoFriend" onclick="simulateFriendPaint()" class="hidden sm:inline-flex items-center gap-1 px-2 h-6 rounded bg-brand-50 hover:bg-brand-100 text-brand-700 text-[11px] font-semibold">
            👥 จำลองเพื่อนระบาย
          </button>

          <!-- Undo / Redo Buttons -->
          <button id="btnUndo" onclick="undo()" title="ย้อนกลับ (Ctrl+Z / แตะ 2 นิ้ว)" class="px-2 h-6 rounded border border-sheet-border bg-sheet-header hover:bg-slate-100 disabled:opacity-35 text-slate-700 font-semibold flex items-center gap-1">
            <svg class="w-3.5 h-3.5" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.2"><path d="M3 7v6h6"/><path d="M21 17a9 9 0 0 0-9-9 9 9 0 0 0-6 2.3L3 13"/></svg>
            <span class="hidden sm:inline">ย้อนกลับ</span>
          </button>
          <button id="btnRedo" onclick="redo()" title="ทำซ้ำ (Ctrl+Y / แตะ 3 นิ้ว)" class="px-2 h-6 rounded border border-sheet-border bg-sheet-header hover:bg-slate-100 disabled:opacity-35 text-slate-700 font-semibold flex items-center gap-1">
            <svg class="w-3.5 h-3.5" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.2"><path d="M21 7v6h-6"/><path d="M3 17a9 9 0 0 1 9-9 9 9 0 0 1 6 2.3L21 13"/></svg>
            <span class="hidden sm:inline">ทำซ้ำ</span>
          </button>

          <!-- Stylus-Only Palm Rejection Toggle -->
          <button id="btnPalmMode" onclick="togglePalmRejection()" title="โหมดปากกา (iPad/Tablet): วาดเฉพาะปากกา นิ้วใช้เลื่อนจอ" class="px-2 h-6 rounded border border-sheet-border bg-white hover:bg-slate-50 text-slate-700 text-[11px] font-semibold flex items-center gap-1">
            <span>✏️</span>
            <span>โหมดปากกา</span>
          </button>
        </div>
      </div>
    </header>

    <!-- =======================================================================
         4. MAIN WORKSPACE: LEFT TOOL RAIL + NATIVE STICKY SPREADSHEET SCROLLER
         ======================================================================= -->
    <div class="flex flex-1 min-h-0 overflow-hidden">
      <!-- Left Tool Rail (Desktop & Tablet >= 768px) -->
      <aside class="hidden md:flex flex-col items-center w-[70px] bg-white border-r border-sheet-border py-2 px-1.5 gap-1 overflow-y-auto thin-scroll shrink-0">
        <button data-tool="brush" onclick="setTool('brush')" title="แปรง (B)" class="tool-btn w-full py-1.5 rounded-lg border border-transparent flex flex-col items-center gap-0.5 text-slate-600 hover:bg-slate-50">
          <svg class="w-4 h-4" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><path d="m9.06 11.9 8.07-8.06a2.85 2.85 0 1 1 4.03 4.03l-8.06 8.08"/><path d="M7.07 14.94c-1.66 0-3 1.35-3 3.02 0 1.33-2.5 1.52-2 2.02 1.08 1.1 2.49 2.02 4 2.02 2.2 0 4-1.8 4-4.04a3.01 3.01 0 0 0-3-3.02z"/></svg>
          <span class="text-[10px]">แปรง</span>
        </button>

        <button data-tool="eraser" onclick="setTool('eraser')" title="ยางลบ (E)" class="tool-btn w-full py-1.5 rounded-lg border border-transparent flex flex-col items-center gap-0.5 text-slate-600 hover:bg-slate-50">
          <svg class="w-4 h-4" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><path d="m7 21-4.3-4.3c-1-1-1-2.5 0-3.4l9.6-9.6c1-1 2.5-1 3.4 0l5.6 5.6c1 1 1 2.5 0 3.4L13 21"/><path d="M22 21H7"/><path d="m5 11 9 9"/></svg>
          <span class="text-[10px]">ยางลบ</span>
        </button>

        <button data-tool="fill" onclick="setTool('fill')" title="ถังสี (G)" class="tool-btn w-full py-1.5 rounded-lg border border-transparent flex flex-col items-center gap-0.5 text-slate-600 hover:bg-slate-50">
          <svg class="w-4 h-4" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><path d="m19 11-8-8-8.6 8.6a2 2 0 0 0 0 2.8l5.2 5.2c.8.8 2 .8 2.8 0L19 11Z"/><path d="m5 2 5 5"/><path d="M2 13h15"/><path d="M22 20a2 2 0 1 1-4 0c0-1.6 1.7-2.4 2-4 .3 1.6 2 2.4 2 4Z"/></svg>
          <span class="text-[10px]">ถังสี</span>
        </button>

        <button data-tool="eyedropper" onclick="setTool('eyedropper')" title="ดูดสี (I / คลิกขวา)" class="tool-btn w-full py-1.5 rounded-lg border border-transparent flex flex-col items-center gap-0.5 text-slate-600 hover:bg-slate-50">
          <svg class="w-4 h-4" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><path d="m2 22 1-1h3l9-9"/><path d="M3 21v-3l9-9"/><path d="m15 6 3.4-3.4a2.1 2.1 0 1 1 3 3L18 9l.4.4a2.1 2.1 0 1 1-3 3l-3.8-3.8a2.1 2.1 0 1 1 3-3l.4.4Z"/></svg>
          <span class="text-[10px]">ดูดสี</span>
        </button>

        <button data-tool="line" onclick="setTool('line')" title="เส้นตรง (L)" class="tool-btn w-full py-1.5 rounded-lg border border-transparent flex flex-col items-center gap-0.5 text-slate-600 hover:bg-slate-50">
          <svg class="w-4 h-4" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.2"><line x1="5" y1="19" x2="19" y2="5"/></svg>
          <span class="text-[10px]">เส้นตรง</span>
        </button>

        <button data-tool="rect" onclick="toggleRectTool()" title="สี่เหลี่ยม (R - กดซ้ำสลับโปร่ง/ทึบ)" class="tool-btn w-full py-1.5 rounded-lg border border-transparent flex flex-col items-center gap-0.5 text-slate-600 hover:bg-slate-50">
          <svg id="rectIconDesktop" class="w-4 h-4" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><rect x="4" y="5" width="16" height="14" rx="1.5"/></svg>
          <span class="text-[10px]">สี่เหลี่ยม</span>
          <span id="rectModeTextDesktop" class="text-[9px] px-1 rounded bg-slate-100 text-slate-500">โปร่ง</span>
        </button>

        <button data-tool="hand" onclick="setTool('hand')" title="มือจับเลื่อนจอ (H / Space)" class="tool-btn w-full py-1.5 rounded-lg border border-transparent flex flex-col items-center gap-0.5 text-slate-600 hover:bg-slate-50">
          <svg class="w-4 h-4" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><path d="M18 11V6a2 2 0 0 0-4 0v4"/><path d="M14 10V4a2 2 0 0 0-4 0v6"/><path d="M10 10.5V6a2 2 0 0 0-4 0v8"/><path d="M18 8a2 2 0 1 1 4 0v6a8 8 0 0 1-8 8h-2c-2.8 0-4.5-.86-5.99-2.34l-3.6-3.6a2 2 0 0 1 2.83-2.82L7 15"/></svg>
          <span class="text-[10px]">มือจับ</span>
        </button>

        <div class="w-9 h-px bg-sheet-border my-1"></div>

        <button onclick="openToolModal('grid')" class="tool-btn w-full py-1.5 rounded-lg border border-transparent flex flex-col items-center gap-0.5 text-slate-600 hover:bg-slate-50">
          <svg class="w-4 h-4" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><rect x="3" y="3" width="18" height="18" rx="2"/><line x1="3" y1="9" x2="21" y2="9"/><line x1="3" y1="15" x2="21" y2="15"/><line x1="9" y1="3" x2="9" y2="21"/><line x1="15" y1="3" x2="15" y2="21"/></svg>
          <span class="text-[10px]">ตาราง</span>
        </button>

        <button onclick="openToolModal('trace')" class="tool-btn w-full py-1.5 rounded-lg border border-transparent flex flex-col items-center gap-0.5 text-slate-600 hover:bg-slate-50">
          <svg class="w-4 h-4" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><rect x="3" y="3" width="14" height="14" rx="2"/><path d="M7 21h12a2 2 0 0 0 2-2V7"/></svg>
          <span class="text-[10px]">ลอกลาย</span>
        </button>

        <button onclick="openToolModal('import')" class="tool-btn w-full py-1.5 rounded-lg border border-transparent flex flex-col items-center gap-0.5 text-slate-600 hover:bg-slate-50">
          <svg class="w-4 h-4" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><rect x="3" y="3" width="18" height="18" rx="2"/><circle cx="8.5" cy="8.5" r="1.5"/><path d="m21 15-5-5L5 21"/></svg>
          <span class="text-[10px]">แปลงรูป</span>
        </button>

        <button onclick="openToolModal('export')" class="tool-btn w-full py-1.5 rounded-lg border border-transparent flex flex-col items-center gap-0.5 text-slate-600 hover:bg-slate-50">
          <svg class="w-4 h-4" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><path d="M21 15v4a2 2 0 0 1-2 2H5a2 2 0 0 1-2-2v-4"/><polyline points="7 10 12 15 17 10"/><line x1="12" y1="15" x2="12" y2="3"/></svg>
          <span class="text-[10px]">บันทึก PNG</span>
        </button>
      </aside>

      <!-- Native CSS Sticky Spreadsheet Scroller (ZERO JS scroll listeners, ZERO ResizeObserver) -->
      <main id="sheetScroller" class="sheet-scroller">
        <div class="sheet-grid-layout">
          <div class="corner-box" title="ตาราง Google Sheets"></div>
          <canvas id="colHeaderCanvas" class="col-header-sticky"></canvas>
          <canvas id="rowHeaderCanvas" class="row-header-sticky"></canvas>
          <canvas id="gridCanvas"></canvas>
        </div>
      </main>
    </div>

    <!-- =======================================================================
         5. GOOGLE SHEETS BOTTOM SHEET-TABS BAR + MOBILE ZOOM
         ======================================================================= -->
    <div class="flex items-center justify-between h-8 bg-sheet-header border-t border-sheet-border px-2.5 z-30 shrink-0">
      <div id="bottomSheetTabs" class="flex items-center gap-1 overflow-x-auto no-scrollbar h-full pt-1 flex-1 pr-2"></div>

      <!-- Mobile/Compact Zoom Bar -->
      <div class="flex md:hidden items-center gap-1 shrink-0">
        <button onclick="changeZoom(-0.15)" class="w-6 h-6 rounded bg-white border border-sheet-border text-xs font-bold">−</button>
        <button onclick="resetZoom()" id="zoomLabelMobile" class="px-1.5 text-[11px] font-semibold text-slate-700 min-w-[40px] text-center">100%</button>
        <button onclick="changeZoom(0.15)" class="w-6 h-6 rounded bg-white border border-sheet-border text-xs font-bold">+</button>
      </div>
    </div>

    <!-- =======================================================================
         6. MOBILE THUMB-FRIENDLY BOTTOM DOCK (< 768px)
         ======================================================================= -->
    <nav class="flex md:hidden items-center justify-around bg-white border-t border-sheet-border px-1 pt-1 safe-bottom-pad z-30 shrink-0">
      <button data-tool="brush" onclick="setTool('brush')" class="tool-btn flex-1 py-1.5 rounded-xl border border-transparent flex flex-col items-center gap-0.5 text-slate-600">
        <svg class="w-5 h-5" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><path d="m9.06 11.9 8.07-8.06a2.85 2.85 0 1 1 4.03 4.03l-8.06 8.08"/><path d="M7.07 14.94c-1.66 0-3 1.35-3 3.02 0 1.33-2.5 1.52-2 2.02 1.08 1.1 2.49 2.02 4 2.02 2.2 0 4-1.8 4-4.04a3.01 3.01 0 0 0-3-3.02z"/></svg>
        <span class="text-[10px]">แปรง</span>
      </button>

      <button data-tool="eraser" onclick="setTool('eraser')" class="tool-btn flex-1 py-1.5 rounded-xl border border-transparent flex flex-col items-center gap-0.5 text-slate-600">
        <svg class="w-5 h-5" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><path d="m7 21-4.3-4.3c-1-1-1-2.5 0-3.4l9.6-9.6c1-1 2.5-1 3.4 0l5.6 5.6c1 1 1 2.5 0 3.4L13 21"/><path d="M22 21H7"/><path d="m5 11 9 9"/></svg>
        <span class="text-[10px]">ยางลบ</span>
      </button>

      <button data-tool="fill" onclick="setTool('fill')" class="tool-btn flex-1 py-1.5 rounded-xl border border-transparent flex flex-col items-center gap-0.5 text-slate-600">
        <svg class="w-5 h-5" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><path d="m19 11-8-8-8.6 8.6a2 2 0 0 0 0 2.8l5.2 5.2c.8.8 2 .8 2.8 0L19 11Z"/><path d="m5 2 5 5"/><path d="M2 13h15"/><path d="M22 20a2 2 0 1 1-4 0c0-1.6 1.7-2.4 2-4 .3 1.6 2 2.4 2 4Z"/></svg>
        <span class="text-[10px]">ถังสี</span>
      </button>

      <button data-tool="eyedropper" onclick="setTool('eyedropper')" class="tool-btn flex-1 py-1.5 rounded-xl border border-transparent flex flex-col items-center gap-0.5 text-slate-600">
        <svg class="w-5 h-5" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><path d="m2 22 1-1h3l9-9"/><path d="M3 21v-3l9-9"/><path d="m15 6 3.4-3.4a2.1 2.1 0 1 1 3 3L18 9l.4.4a2.1 2.1 0 1 1-3 3l-3.8-3.8a2.1 2.1 0 1 1 3-3l.4.4Z"/></svg>
        <span class="text-[10px]">ดูดสี</span>
      </button>

      <button data-tool="hand" onclick="setTool('hand')" class="tool-btn flex-1 py-1.5 rounded-xl border border-transparent flex flex-col items-center gap-0.5 text-slate-600">
        <svg class="w-5 h-5" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><path d="M18 11V6a2 2 0 0 0-4 0v4"/><path d="M14 10V4a2 2 0 0 0-4 0v6"/><path d="M10 10.5V6a2 2 0 0 0-4 0v8"/><path d="M18 8a2 2 0 1 1 4 0v6a8 8 0 0 1-8 8h-2c-2.8 0-4.5-.86-5.99-2.34l-3.6-3.6a2 2 0 0 1 2.83-2.82L7 15"/></svg>
        <span class="text-[10px]">มือจับ</span>
      </button>

      <button onclick="openToolModal('more')" class="tool-btn flex-1 py-1.5 rounded-xl border border-transparent flex flex-col items-center gap-0.5 text-slate-600">
        <svg class="w-5 h-5" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><circle cx="12" cy="12" r="1.5" fill="currentColor"/><circle cx="19" cy="12" r="1.5" fill="currentColor"/><circle cx="5" cy="12" r="1.5" fill="currentColor"/></svg>
        <span class="text-[10px]">เครื่องมือ</span>
      </button>
    </nav>
  </div>

  <!-- Toast Notification -->
  <div id="toastBox" class="hidden pointer-events-none fixed top-16 left-1/2 -translate-x-1/2 z-[90] px-4 py-2 rounded-full bg-slate-900/90 text-white text-xs font-medium shadow-lg max-w-[90vw] text-center"></div>

  <!-- =========================================================================
       MODAL 1: UNIFIED TOOL & 48-COLOR PALETTE SHEET
       ========================================================================= -->
  <div id="toolModal" class="hidden modal-backdrop" onclick="closeToolModal()">
    <div class="modal-card" onclick="event.stopPropagation()">
      <div class="md:hidden flex justify-center pt-2.5 pb-1 shrink-0" onclick="closeToolModal()">
        <div class="w-10 h-1.5 rounded-full bg-slate-300"></div>
      </div>
      <div class="flex items-center justify-between px-4 py-3 border-b border-slate-100 shrink-0">
        <h2 id="toolModalTitle" class="font-bold text-sm text-slate-900">เครื่องมือ</h2>
        <button onclick="closeToolModal()" class="w-8 h-8 rounded-full hover:bg-slate-100 flex items-center justify-center text-slate-500">✕</button>
      </div>
      <div id="toolModalTabs" class="hidden flex items-center gap-1 px-4 pt-2.5 pb-1.5 bg-slate-50 border-b border-slate-100 overflow-x-auto no-scrollbar shrink-0">
        <button onclick="openToolModal('more')" data-tmod="more" class="tmod-tab px-2.5 py-1.5 rounded-lg text-xs font-semibold whitespace-nowrap">รูปทรง</button>
        <button onclick="openToolModal('grid')" data-tmod="grid" class="tmod-tab px-2.5 py-1.5 rounded-lg text-xs font-semibold whitespace-nowrap">ตาราง</button>
        <button onclick="openToolModal('trace')" data-tmod="trace" class="tmod-tab px-2.5 py-1.5 rounded-lg text-xs font-semibold whitespace-nowrap">ลอกลาย</button>
        <button onclick="openToolModal('import')" data-tmod="import" class="tmod-tab px-2.5 py-1.5 rounded-lg text-xs font-semibold whitespace-nowrap">แปลงรูป</button>
        <button onclick="openToolModal('export')" data-tmod="export" class="tmod-tab px-2.5 py-1.5 rounded-lg text-xs font-semibold whitespace-nowrap">บันทึก PNG</button>
      </div>
      <div id="toolModalBody" class="p-4 overflow-y-auto thin-scroll sheet-safe-bottom space-y-4 text-sm"></div>
    </div>
  </div>

  <!-- =========================================================================
       MODAL 2: PROJECT & GOOGLE SHEETS PICKER
       ========================================================================= -->
  <div id="projectModal" class="hidden modal-backdrop" onclick="closeProjectModal()">
    <div class="modal-card wide" onclick="event.stopPropagation()">
      <div class="md:hidden flex justify-center pt-2.5 pb-1 shrink-0" onclick="closeProjectModal()">
        <div class="w-10 h-1.5 rounded-full bg-slate-300"></div>
      </div>
      <div class="flex items-center justify-between px-4 py-3 border-b border-slate-100 shrink-0">
        <div>
          <h2 class="font-bold text-base text-slate-900">เลือกโปรเจกต์ / Google Sheets</h2>
          <p class="text-xs text-slate-500">เลือกไฟล์ตัวอย่างออฟไลน์ หรือเปิด Google Sheets ของคุณและเพื่อน</p>
        </div>
        <button onclick="closeProjectModal()" class="w-8 h-8 rounded-full hover:bg-slate-100 flex items-center justify-center text-slate-500">✕</button>
      </div>
      <div class="flex items-center gap-1.5 px-4 py-2.5 border-b border-slate-100 overflow-x-auto no-scrollbar shrink-0">
        <button onclick="switchProjectTab('demo')" data-ptab="demo" class="ptab-btn px-3 py-1.5 rounded-lg text-xs font-semibold whitespace-nowrap">โหมดทดลอง (3 แบบ)</button>
        <button onclick="switchProjectTab('mine')" data-ptab="mine" class="ptab-btn px-3 py-1.5 rounded-lg text-xs font-semibold whitespace-nowrap">ไฟล์ของฉัน</button>
        <button onclick="switchProjectTab('shared')" data-ptab="shared" class="ptab-btn px-3 py-1.5 rounded-lg text-xs font-semibold whitespace-nowrap">แชร์กับฉัน</button>
        <button onclick="switchProjectTab('link')" data-ptab="link" class="ptab-btn px-3 py-1.5 rounded-lg text-xs font-semibold whitespace-nowrap">วางลิงก์ / ID</button>
      </div>
      <div id="projectModalBody" class="p-4 overflow-y-auto thin-scroll sheet-safe-bottom min-h-[260px]"></div>
    </div>
  </div>

  <!-- =========================================================================
       MODAL 3: MOBILE MENU & GOOGLE CONNECTION SHEET (< 768px)
       ========================================================================= -->
  <div id="mobileMenuModal" class="hidden modal-backdrop" onclick="closeMobileMenuModal()">
    <div class="modal-card" onclick="event.stopPropagation()">
      <div class="flex justify-center pt-2.5 pb-1 shrink-0" onclick="closeMobileMenuModal()">
        <div class="w-10 h-1.5 rounded-full bg-slate-300"></div>
      </div>
      <div class="flex items-center justify-between px-4 py-3 border-b border-slate-100">
        <h2 class="font-bold text-sm text-slate-900">เมนูและการเชื่อมต่อ Google Sheets</h2>
        <button onclick="closeMobileMenuModal()" class="w-8 h-8 rounded-full hover:bg-slate-100 flex items-center justify-center text-slate-500">✕</button>
      </div>
      <div id="mobileMenuBody" class="p-4 overflow-y-auto thin-scroll sheet-safe-bottom space-y-3 text-sm"></div>
    </div>
  </div>

  <!-- =========================================================================
       MODAL 4: API SETTINGS (GOOGLE OAUTH CLIENT ID)
       ========================================================================= -->
  <div id="apiModal" class="hidden modal-backdrop" onclick="closeApiModal()">
    <div class="modal-card" onclick="event.stopPropagation()">
      <div class="md:hidden flex justify-center pt-2.5 pb-1 shrink-0" onclick="closeApiModal()">
        <div class="w-10 h-1.5 rounded-full bg-slate-300"></div>
      </div>
      <div class="flex items-center justify-between px-4 py-3 border-b border-slate-100">
        <h2 class="font-bold text-sm text-slate-900">ตั้งค่า API (Google OAuth Client ID)</h2>
        <button onclick="closeApiModal()" class="w-8 h-8 rounded-full hover:bg-slate-100 flex items-center justify-center text-slate-500">✕</button>
      </div>
      <div class="p-4 overflow-y-auto thin-scroll sheet-safe-bottom space-y-3 text-xs">
        <div class="p-3 rounded-xl bg-emerald-50 border border-emerald-200 text-emerald-800">
          ✅ ระบบฝัง <b>Google OAuth Client ID</b> เริ่มต้นไว้ให้แล้ว สามารถกดปุ่ม <b>ล็อคอิน Google</b> ได้ทันที
        </div>
        <div>
          <label class="block font-bold text-slate-700 mb-1">Google OAuth Client ID</label>
          <input id="apiClientIdInput" type="text" class="w-full px-3 py-2 rounded-lg border border-slate-300 font-mono text-xs" />
        </div>
        <div class="flex gap-2">
          <button onclick="saveApiClientId()" class="flex-1 py-2.5 rounded-lg bg-brand-600 text-white font-semibold">บันทึก Client ID</button>
          <button onclick="resetApiClientId()" class="px-3 py-2.5 rounded-lg bg-slate-100 text-slate-700 font-semibold">ค่าเริ่มต้น</button>
        </div>
      </div>
    </div>
  </div>

  <script>
    'use strict';

    /* =========================================================================
       1. CONSTANTS & EMBEDDED CLIENT ID
       ========================================================================= */
    const DEFAULT_CLIENT_ID = '625103982774-igr42iuqhrngki67musjiurme4gfunbo.apps.googleusercontent.com';
    let clientId = localStorage.getItem('sheetbrush_client_id') || DEFAULT_CLIENT_ID;

    const QUICK_12_COLORS = [
      '#d93025', '#ea4335', '#ff9900', '#fbbc04',
      '#34a853', '#00acc1', '#1a73e8', '#4a86e8',
      '#9900ff', '#ec4899', '#434343', '#000000'
    ];

    const GOOGLE_SHEETS_48_COLORS = [
      '#000000', '#434343', '#666666', '#999999', '#b7b7b7', '#cccccc', '#e6e6e6', '#ffffff',
      '#980000', '#ff0000', '#ff9900', '#ffff00', '#00ff00', '#00ffff', '#4a86e8', '#9900ff',
      '#e6b8af', '#f4cccc', '#fce5cd', '#fff2cc', '#d9ead3', '#d0e0e3', '#c9daf8', '#d9d2e9',
      '#dd7e6b', '#ea9999', '#f9cb9c', '#ffe599', '#b6d7a8', '#a2c4c9', '#a4c2f4', '#b4a7d6',
      '#cc4125', '#e06666', '#f6b26b', '#ffd966', '#93c47d', '#76a5af', '#6d9eeb', '#8e7cc3',
      '#a61c00', '#cc0000', '#e69138', '#f1c232', '#6aa84f', '#45818e', '#3c78d8', '#674ea7'
    ];

    const BRUSH_SIZES = [1, 2, 3, 5];
    const MAX_HISTORY = 40;

    /* =========================================================================
       2. APPLICATION STATE
       ========================================================================= */
    const state = {
      mode: 'demo',
      demoKey: 'cat',
      projectName: 'แมวแดงพิกเซล (32×32)',
      spreadsheetId: null,
      sheetTabs: [{ title: 'PixelCat', sheetId: 0 }],
      activeSheetTab: 'PixelCat',
      activeSheetId: 0,
      readOnly: false,

      rows: 32,
      cols: 32,
      startCol: 0,
      startRow: 1,
      grid: [],
      lastSyncedGrid: [],
      cellTexts: [],
      dirtyCells: new Set(),

      tool: 'brush',
      rectFilled: false,
      color: '#d93025',
      brushSize: 1,
      symmetry: 'none', // 'none' | 'h' | 'v' | '4way'
      sheetColors: [],
      recentColors: ['#d93025', '#1a73e8', '#34a853', '#fbbc04'],

      showGridlines: true,
      showCellText: true,
      zoom: 1,
      palmRejection: false,

      activeCell: { r: 0, c: 0 },
      hoverCell: null,
      spaceDown: false,

      autoSync: false,
      autoPull: false,
      isSyncing: false,
      autoPullTimer: null,
      autoSyncTimer: null,

      trace: {
        img: null,
        dataUrl: null,
        visible: true,
        opacity: 40,
        scale: 100,
        offsetX: 0,
        offsetY: 0
      },

      importStaging: {
        img: null,
        dataUrl: null,
        mode: 'sheets48',
        maxColors: 12
      },

      exportOpt: {
        cellPx: 20,
        includeGrid: true,
        includeText: true
      },

      undoStack: [],
      redoStack: [],
      activeProjectTab: 'demo',

      accessToken: null,
      tokenClient: null,
      userEmail: null
    };

    const pointerState = {
      activePointers: new Map(),
      isDrawing: false,
      isPanning: false,
      mode: 'idle', // 'idle' | 'draw' | 'shape' | 'pan' | 'pinch'
      maxPointers: 0,
      startTime: 0,
      maxMove: 0,
      lastCell: null,
      shapeStart: null,
      shapeEnd: null,
      panStart: null,
      pinchStart: null,
      snapshot: null,
      strokeChanged: false
    };

    const scroller = document.getElementById('sheetScroller');
    const colCanvas = document.getElementById('colHeaderCanvas');
    const rowCanvas = document.getElementById('rowHeaderCanvas');
    const gridCanvas = document.getElementById('gridCanvas');
    const colCtx = colCanvas.getContext('2d');
    const rowCtx = rowCanvas.getContext('2d');
    const gridCtx = gridCanvas.getContext('2d');

    let rafScheduled = false;
    function scheduleRender() {
      if (rafScheduled) return;
      rafScheduled = true;
      requestAnimationFrame(() => {
        rafScheduled = false;
        renderAllCanvases();
      });
    }

    /* =========================================================================
       3. COORDINATE, COLOR & MATRIX HELPERS
       ========================================================================= */
    function colToLetter(idx) {
      let n = idx + 1;
      let s = '';
      while (n > 0) {
        const r = (n - 1) % 26;
        s = String.fromCharCode(65 + r) + s;
        n = Math.floor((n - 1) / 26);
      }
      return s;
    }

    function letterToCol(str) {
      const clean = String(str || '').toUpperCase().replace(/[^A-Z]/g, '');
      if (!clean) return 0;
      let num = 0;
      for (let i = 0; i < clean.length; i++) {
        num = num * 26 + (clean.charCodeAt(i) - 64);
      }
      return Math.max(0, num - 1);
    }

    function parseCellRef(ref) {
      const m = String(ref || 'A1').trim().toUpperCase().match(/^([A-Z]{1,3})(\d{1,5})$/);
      if (!m) return null;
      return { startCol: letterToCol(m[1]), startRow: Math.max(1, parseInt(m[2], 10)) };
    }

    function formatCellRef(r, c) {
      return `${colToLetter(state.startCol + c)}${state.startRow + r}`;
    }

    function normalizeHex(hex) {
      if (!hex) return null;
      let h = String(hex).trim().toLowerCase();
      if (!h.startsWith('#')) h = '#' + h;
      if (/^#[0-9a-f]{3}$/.test(h)) h = '#' + h[1]+h[1]+h[2]+h[2]+h[3]+h[3];
      return /^#[0-9a-f]{6}$/.test(h) ? h : null;
    }

    function hexToRgb255(hex) {
      const h = normalizeHex(hex) || '#ffffff';
      return [parseInt(h.slice(1, 3), 16), parseInt(h.slice(3, 5), 16), parseInt(h.slice(5, 7), 16)];
    }

    function hexToRgb01(hex) {
      const [r, g, b] = hexToRgb255(hex);
      return { red: r / 255, green: g / 255, blue: b / 255 };
    }

    function rgb01ToHex(rgb) {
      if (!rgb) return null;
      const r = Math.round(Math.min(1, Math.max(0, rgb.red || 0)) * 255);
      const g = Math.round(Math.min(1, Math.max(0, rgb.green || 0)) * 255);
      const b = Math.round(Math.min(1, Math.max(0, rgb.blue || 0)) * 255);
      const hex = '#' + [r, g, b].map(v => v.toString(16).padStart(2, '0')).join('');
      return hex === '#ffffff' ? null : hex;
    }

    function getLuminance(hex) {
      if (!hex) return 1;
      const [r, g, b] = hexToRgb255(hex);
      return (0.299 * r + 0.587 * g + 0.114 * b) / 255;
    }

    function createMatrix(rows, cols, fill = null) {
      return Array.from({ length: rows }, () => Array(cols).fill(fill));
    }

    function cloneGrid(g) {
      return g.map(row => row.slice());
    }

    function extractSheetColors() {
      const counts = new Map();
      for (let r = 0; r < state.rows; r++) {
        for (let c = 0; c < state.cols; c++) {
          const hex = state.grid[r]?.[c];
          if (hex && hex !== '#ffffff') counts.set(hex, (counts.get(hex) || 0) + 1);
        }
      }
      state.sheetColors = [...counts.entries()].sort((a, b) => b[1] - a[1]).slice(0, 10).map(e => e[0]);
      renderColorRibbon();
    }

    function recomputeDirtyCells() {
      state.dirtyCells.clear();
      for (let r = 0; r < state.rows; r++) {
        for (let c = 0; c < state.cols; c++) {
          const cur = state.grid[r]?.[c] || null;
          const base = state.lastSyncedGrid[r]?.[c] || null;
          if (cur !== base) state.dirtyCells.add(`${r},${c}`);
        }
      }
      updateSyncLabels();
    }

    /* =========================================================================
       4. DEMO PROJECTS
       ========================================================================= */
    function loadDemoProject(key) {
      state.mode = 'demo';
      state.demoKey = key;
      state.spreadsheetId = null;
      state.readOnly = false;
      state.startCol = 0;
      state.startRow = 1;
      state.activeCell = { r: 0, c: 0 };
      state.undoStack = [];
      state.redoStack = [];
      state.dirtyCells.clear();

      if (key === 'cat') {
        state.projectName = 'แมวแดงพิกเซล (32×32)';
        state.sheetTabs = [{ title: 'PixelCat', sheetId: 0 }, { title: 'Sheet2', sheetId: 1 }];
        state.activeSheetTab = 'PixelCat';
        state.rows = 32;
        state.cols = 32;
        state.grid = createMatrix(32, 32, null);
        state.cellTexts = createMatrix(32, 32, '');

        const map = { 'R': '#d93025', 'L': '#ea4335', 'P': '#f6aea9', 'W': '#fff8f6', 'K': '#202124', 'Y': '#fbbc04' };
        const art24 = [
          '......RR........RR......',
          '.....RLRR......RRLR.....',
          '.....RPLRR....RRLPR.....',
          '.....RPLRRRRRRRRLPR.....',
          '.....RRRRLLLLLLRRRR.....',
          '....RRRLLLLLLLLLLRRR....',
          '....RRLLKKLLLLKKLLRR....',
          '....RRLLKKLLLLKKLLRR....',
          '....RRLLLLLPPPLLLLRR....',
          '....RRRLLWWPPWWLLRRR....',
          '.....RRRWWWWWWWWRRR.....',
          '......RRRRYYYYRRRR......',
          '.....RRRLLLLLLLLRRR.....',
          '.....RRLLWWWWWWLLRR.....',
          '.....RRLLWWWWWWLLRR..R..',
          '.....RRRLLLLLLLLRRR.RR..',
          '......RRRRRRRRRRRRRRR...',
          '.......RRR....RRR.......'
        ];
        for (let r = 0; r < art24.length; r++) {
          for (let c = 0; c < 24; c++) {
            const ch = art24[r][c];
            if (map[ch]) state.grid[r + 6][c + 4] = map[ch];
          }
        }
      } else if (key === 'number') {
        state.projectName = 'ระบายสีตามตัวเลข — หัวใจ (24×24)';
        state.sheetTabs = [{ title: 'ColorByNumber', sheetId: 0 }];
        state.activeSheetTab = 'ColorByNumber';
        state.rows = 24;
        state.cols = 24;
        state.showCellText = true;
        state.grid = createMatrix(24, 24, null);
        state.cellTexts = createMatrix(24, 24, '');

        const starter = { '1': '#d93025', '2': '#ea4335', '3': '#fad2cf', '4': '#fbbc04' };
        for (let r = 0; r < 24; r++) {
          for (let c = 0; c < 24; c++) {
            const nx = (c - 11.5) / 8.5;
            const ny = -(r - 11.5) / 8.5;
            const heart = Math.pow(nx * nx + ny * ny - 1, 3) - nx * nx * Math.pow(ny, 3);
            let code = '4';
            if (heart <= -0.18) code = '1';
            else if (heart <= 0.04) code = '2';
            else if (heart <= 0.45) code = '3';
            state.cellTexts[r][c] = code;
            if (r < 5 && c < 6) state.grid[r][c] = starter[code];
          }
        }
      } else {
        state.projectName = 'งานกลุ่มจำลองเพื่อนระบาย (28×28)';
        state.sheetTabs = [{ title: 'TeamBoard', sheetId: 0 }];
        state.activeSheetTab = 'TeamBoard';
        state.rows = 28;
        state.cols = 28;
        state.grid = createMatrix(28, 28, null);
        state.cellTexts = createMatrix(28, 28, '');

        for (let c = 0; c < 28; c++) {
          state.grid[25][c] = '#34a853';
          state.grid[26][c] = '#188038';
          state.grid[27][c] = '#137333';
        }
        [[2,3],[2,4],[3,2],[3,3],[3,4],[3,5],[4,3],[4,4]].forEach(([r,c]) => state.grid[r][c] = '#fbbc04');
        for (let r = 19; r <= 24; r++) {
          for (let c = 5; c <= 11; c++) state.grid[r][c] = '#fce8e6';
        }
        for (let c = 4; c <= 12; c++) state.grid[18][c] = '#d93025';
        for (let c = 5; c <= 11; c++) state.grid[17][c] = '#d93025';
        for (let c = 6; c <= 10; c++) state.grid[16][c] = '#ea4335';
      }

      state.lastSyncedGrid = cloneGrid(state.grid);
      extractSheetColors();
      updateHeaderUI();
      updateFormulaBar();
      updateUndoRedoButtons();
      updateSyncLabels();
      syncCanvasSizes();
      scheduleRender();
    }

    /* =========================================================================
       5. 1:1 EXACT SQUARE CANVAS SIZING & RENDERING (ZERO RESIZE OBSERVER)
       ========================================================================= */
    function getCellPx() {
      return Math.max(8, Math.round(24 * state.zoom));
    }

    function syncCanvasSizes() {
      const cellPx = getCellPx();
      const gridW = state.cols * cellPx;
      const gridH = state.rows * cellPx;

      gridCanvas.width = gridW;
      gridCanvas.height = gridH;
      gridCanvas.style.width = gridW + 'px';
      gridCanvas.style.height = gridH + 'px';

      colCanvas.width = gridW;
      colCanvas.height = 26;
      colCanvas.style.width = gridW + 'px';
      colCanvas.style.height = '26px';

      rowCanvas.width = 42;
      rowCanvas.height = gridH;
      rowCanvas.style.width = '42px';
      rowCanvas.style.height = gridH + 'px';
    }

    function renderAllCanvases() {
      const cellPx = getCellPx();
      const gridW = state.cols * cellPx;
      const gridH = state.rows * cellPx;
      const focus = state.hoverCell || state.activeCell;

      // 1. Column Header Canvas (A, B, C...)
      colCtx.fillStyle = '#f8f9fa';
      colCtx.fillRect(0, 0, gridW, 26);
      colCtx.font = '600 11px Prompt, sans-serif';
      colCtx.textAlign = 'center';
      colCtx.textBaseline = 'middle';

      for (let c = 0; c < state.cols; c++) {
        const x = c * cellPx;
        const isSel = focus && focus.c === c;
        if (isSel) {
          colCtx.fillStyle = '#e8f0fe';
          colCtx.fillRect(x, 0, cellPx, 26);
        }
        colCtx.fillStyle = isSel ? '#1a73e8' : '#5f6368';
        colCtx.fillText(colToLetter(state.startCol + c), x + cellPx / 2, 13.5);

        colCtx.strokeStyle = '#dadce0';
        colCtx.lineWidth = 1;
        colCtx.beginPath();
        colCtx.moveTo(x + cellPx - 0.5, 0);
        colCtx.lineTo(x + cellPx - 0.5, 26);
        colCtx.stroke();
      }

      // 2. Row Header Canvas (1, 2, 3...)
      rowCtx.fillStyle = '#f8f9fa';
      rowCtx.fillRect(0, 0, 42, gridH);
      rowCtx.font = '600 11px Prompt, sans-serif';
      rowCtx.textAlign = 'center';
      rowCtx.textBaseline = 'middle';

      for (let r = 0; r < state.rows; r++) {
        const y = r * cellPx;
        const isSel = focus && focus.r === r;
        if (isSel) {
          rowCtx.fillStyle = '#e8f0fe';
          rowCtx.fillRect(0, y, 42, cellPx);
        }
        rowCtx.fillStyle = isSel ? '#1a73e8' : '#5f6368';
        rowCtx.fillText(String(state.startRow + r), 21, y + cellPx / 2 + 0.5);

        rowCtx.strokeStyle = '#dadce0';
        rowCtx.lineWidth = 1;
        rowCtx.beginPath();
        rowCtx.moveTo(0, y + cellPx - 0.5);
        rowCtx.lineTo(42, y + cellPx - 0.5);
        rowCtx.stroke();
      }

      // 3. Main Grid Canvas
      gridCtx.fillStyle = '#ffffff';
      gridCtx.fillRect(0, 0, gridW, gridH);

      // Tracing Overlay underneath gridlines
      if (state.trace.img && state.trace.visible) {
        const t = state.trace;
        gridCtx.save();
        gridCtx.globalAlpha = t.opacity / 100;
        const imgAspect = t.img.width / t.img.height;
        const gridAspect = gridW / gridH;
        let dw, dh;
        if (imgAspect > gridAspect) {
          dw = gridW * (t.scale / 100);
          dh = dw / imgAspect;
        } else {
          dh = gridH * (t.scale / 100);
          dw = dh * imgAspect;
        }
        const dx = (gridW - dw) / 2 + (t.offsetX / 100) * gridW;
        const dy = (gridH - dh) / 2 + (t.offsetY / 100) * gridH;
        gridCtx.drawImage(t.img, dx, dy, dw, dh);
        gridCtx.restore();
      }

      // Cells + Adaptive Contrast Gridlines
      for (let r = 0; r < state.rows; r++) {
        const y = r * cellPx;
        for (let c = 0; c < state.cols; c++) {
          const x = c * cellPx;
          const hex = state.grid[r][c];
          if (hex) {
            gridCtx.fillStyle = hex;
            gridCtx.fillRect(x, y, cellPx, cellPx);
          }
          if (state.showGridlines) {
            gridCtx.strokeStyle = getLuminance(hex) < 0.35 ? 'rgba(255, 255, 255, 0.22)' : '#e0e0e0';
            gridCtx.lineWidth = 1;
            gridCtx.strokeRect(x + 0.5, y + 0.5, cellPx - 1, cellPx - 1);
          }
        }
      }

      // Cell Text / Numbers
      if (state.showCellText && cellPx >= 12) {
        const fontSize = Math.max(9, Math.min(13, Math.floor(cellPx * 0.46)));
        gridCtx.font = `600 ${fontSize}px Prompt, sans-serif`;
        gridCtx.textAlign = 'center';
        gridCtx.textBaseline = 'middle';
        for (let r = 0; r < state.rows; r++) {
          const y = r * cellPx;
          for (let c = 0; c < state.cols; c++) {
            const txt = state.cellTexts[r]?.[c];
            if (txt) {
              const hex = state.grid[r][c];
              gridCtx.fillStyle = getLuminance(hex) < 0.42 ? 'rgba(255,255,255,0.9)' : 'rgba(32,33,36,0.8)';
              gridCtx.fillText(txt.slice(0, 3), c * cellPx + cellPx / 2, y + cellPx / 2 + 0.5);
            }
          }
        }
      }

      // Symmetry Axes
      if (state.symmetry !== 'none') {
        gridCtx.save();
        gridCtx.strokeStyle = 'rgba(217, 48, 37, 0.75)';
        gridCtx.lineWidth = 2;
        gridCtx.setLineDash([5, 4]);
        if (state.symmetry === 'h' || state.symmetry === '4way') {
          gridCtx.beginPath();
          gridCtx.moveTo(gridW / 2, 0);
          gridCtx.lineTo(gridW / 2, gridH);
          gridCtx.stroke();
        }
        if (state.symmetry === 'v' || state.symmetry === '4way') {
          gridCtx.beginPath();
          gridCtx.moveTo(0, gridH / 2);
          gridCtx.lineTo(gridW, gridH / 2);
          gridCtx.stroke();
        }
        gridCtx.restore();
      }

      // Shape Tool Ghost Preview
      if (pointerState.mode === 'shape' && pointerState.shapeStart && pointerState.shapeEnd) {
        const preview = computeShapeCells(pointerState.shapeStart, pointerState.shapeEnd, state.tool, state.rectFilled);
        gridCtx.save();
        gridCtx.globalAlpha = 0.55;
        gridCtx.fillStyle = state.color;
        for (const [pr, pc] of preview) {
          for (const [mr, mc] of getSymmetricPoints(pr, pc)) {
            if (mr >= 0 && mr < state.rows && mc >= 0 && mc < state.cols) {
              gridCtx.fillRect(mc * cellPx, mr * cellPx, cellPx, cellPx);
            }
          }
        }
        gridCtx.restore();
      }

      // Google Sheets Blue Active Cell Highlight (#1a73e8)
      if (focus && focus.r >= 0 && focus.r < state.rows && focus.c >= 0 && focus.c < state.cols) {
        const size = (state.tool === 'brush' || state.tool === 'eraser') ? state.brushSize : 1;
        const offset = Math.floor(size / 2);
        const pts = getSymmetricPoints(focus.r, focus.c);
        pts.forEach(([pr, pc], i) => {
          const bx = (pc - offset) * cellPx;
          const by = (pr - offset) * cellPx;
          const bw = size * cellPx;
          const bh = size * cellPx;
          gridCtx.strokeStyle = '#1a73e8';
          gridCtx.lineWidth = 2;
          gridCtx.strokeRect(bx + 1, by + 1, bw - 2, bh - 2);
          if (i === 0 && size === 1) {
            gridCtx.fillStyle = '#1a73e8';
            gridCtx.fillRect(bx + bw - 4, by + bh - 4, 5, 5);
          }
        });
      }
    }

    /* =========================================================================
       6. SAFE DRAWING ALGORITHMS (STRICT LOOP GUARDS & INPUT VALIDATION)
       ========================================================================= */
    function getSymmetricPoints(r, c) {
      const pts = [[r, c]];
      if (state.symmetry === 'h' || state.symmetry === '4way') pts.push([r, state.cols - 1 - c]);
      if (state.symmetry === 'v' || state.symmetry === '4way') pts.push([state.rows - 1 - r, c]);
      if (state.symmetry === '4way') pts.push([state.rows - 1 - r, state.cols - 1 - c]);
      const seen = new Set();
      return pts.filter(([pr, pc]) => {
        const k = `${pr},${pc}`;
        if (seen.has(k)) return false;
        seen.add(k);
        return true;
      });
    }

    function paintCell(r, c, hexVal) {
      if (!Number.isInteger(r) || !Number.isInteger(c)) return false;
      if (r < 0 || r >= state.rows || c < 0 || c >= state.cols) return false;
      const normalized = hexVal === '#ffffff' ? null : normalizeHex(hexVal);
      if (state.grid[r][c] === normalized) return false;
      state.grid[r][c] = normalized;
      const key = `${r},${c}`;
      const base = state.lastSyncedGrid[r]?.[c] || null;
      if (normalized !== base) state.dirtyCells.add(key);
      else state.dirtyCells.delete(key);
      return true;
    }

    function applyBrush(r, c, hexVal) {
      if (!Number.isInteger(r) || !Number.isInteger(c)) return false;
      const size = state.brushSize;
      const offset = Math.floor(size / 2);
      let changed = false;
      for (const [sr, sc] of getSymmetricPoints(r, c)) {
        for (let dr = 0; dr < size; dr++) {
          for (let dc = 0; dc < size; dc++) {
            if (paintCell(sr - offset + dr, sc - offset + dc, hexVal)) changed = true;
          }
        }
      }
      return changed;
    }

    function drawLine(r0, c0, r1, c1) {
      if (![r0, c0, r1, c1].every(Number.isInteger)) return [];
      const cells = [];
      let dr = Math.abs(r1 - r0);
      let dc = Math.abs(c1 - c0);
      let sr = r0 < r1 ? 1 : -1;
      let sc = c0 < c1 ? 1 : -1;
      let err = dc - dr;
      let r = r0;
      let c = c0;
      const maxSteps = state.rows + state.cols + 16;
      let guard = 0;
      while (guard++ < maxSteps) {
        cells.push([r, c]);
        if (r === r1 && c === c1) break;
        const e2 = 2 * err;
        if (e2 > -dr) { err -= dr; c += sc; }
        if (e2 < dc) { err += dc; r += sr; }
      }
      return cells;
    }

    function computeShapeCells(start, end, toolType, filled) {
      if (!start || !end) return [];
      if (toolType === 'line') return drawLine(start.r, start.c, end.r, end.c);
      const rMin = Math.max(0, Math.min(start.r, end.r));
      const rMax = Math.min(state.rows - 1, Math.max(start.r, end.r));
      const cMin = Math.max(0, Math.min(start.c, end.c));
      const cMax = Math.min(state.cols - 1, Math.max(start.c, end.c));
      const cells = [];
      for (let r = rMin; r <= rMax; r++) {
        for (let c = cMin; c <= cMax; c++) {
          if (filled || r === rMin || r === rMax || c === cMin || c === cMax) cells.push([r, c]);
        }
      }
      return cells;
    }

    function floodFill(startR, startC, fillHex) {
      if (!Number.isInteger(startR) || !Number.isInteger(startC)) return false;
      if (startR < 0 || startR >= state.rows || startC < 0 || startC >= state.cols) return false;
      const target = state.grid[startR][startC];
      const newColor = fillHex === '#ffffff' ? null : normalizeHex(fillHex);
      if (target === newColor) return false;

      const total = state.rows * state.cols;
      const visited = new Uint8Array(total);
      const queue = [startR * state.cols + startC];
      visited[startR * state.cols + startC] = 1;
      let head = 0;
      let guard = 0;
      let changed = false;

      while (head < queue.length && guard++ < total) {
        const idx = queue[head++];
        const r = Math.floor(idx / state.cols);
        const c = idx % state.cols;
        if (paintCell(r, c, newColor)) changed = true;

        if (r > 0) {
          const ni = (r - 1) * state.cols + c;
          if (!visited[ni] && state.grid[r - 1][c] === target) { visited[ni] = 1; queue.push(ni); }
        }
        if (r + 1 < state.rows) {
          const ni = (r + 1) * state.cols + c;
          if (!visited[ni] && state.grid[r + 1][c] === target) { visited[ni] = 1; queue.push(ni); }
        }
        if (c > 0) {
          const ni = r * state.cols + (c - 1);
          if (!visited[ni] && state.grid[r][c - 1] === target) { visited[ni] = 1; queue.push(ni); }
        }
        if (c + 1 < state.cols) {
          const ni = r * state.cols + (c + 1);
          if (!visited[ni] && state.grid[r][c + 1] === target) { visited[ni] = 1; queue.push(ni); }
        }
      }
      return changed;
    }

    function pushUndo(snap) {
      if (!snap) return;
      state.undoStack.push(snap);
      if (state.undoStack.length > MAX_HISTORY) state.undoStack.shift();
      state.redoStack = [];
      updateUndoRedoButtons();
    }

    function undo() {
      if (state.undoStack.length === 0) return;
      state.redoStack.push(cloneGrid(state.grid));
      state.grid = state.undoStack.pop();
      recomputeDirtyCells();
      updateFormulaBar();
      updateUndoRedoButtons();
      scheduleRender();
    }

    function redo() {
      if (state.redoStack.length === 0) return;
      state.undoStack.push(cloneGrid(state.grid));
      state.grid = state.redoStack.pop();
      recomputeDirtyCells();
      updateFormulaBar();
      updateUndoRedoButtons();
      scheduleRender();
    }

    function updateUndoRedoButtons() {
      document.getElementById('btnUndo').disabled = state.undoStack.length === 0;
      document.getElementById('btnRedo').disabled = state.redoStack.length === 0;
    }

    /* =========================================================================
       7. POINTER, TOUCH & GESTURE HANDLING (CLEAN WINDOW RESET)
       ========================================================================= */
    function clientToCell(clientX, clientY) {
      const rect = gridCanvas.getBoundingClientRect();
      const cellPx = getCellPx();
      const c = Math.floor((clientX - rect.left) / cellPx);
      const r = Math.floor((clientY - rect.top) / cellPx);
      if (r < 0 || r >= state.rows || c < 0 || c >= state.cols) return null;
      return { r, c };
    }

    function resetAllPointerState() {
      pointerState.activePointers.clear();
      pointerState.isDrawing = false;
      pointerState.isPanning = false;
      pointerState.mode = 'idle';
      pointerState.maxPointers = 0;
      pointerState.shapeStart = null;
      pointerState.shapeEnd = null;
      pointerState.panStart = null;
      pointerState.pinchStart = null;
      pointerState.snapshot = null;
      pointerState.strokeChanged = false;
      updateGridCursor();
    }

    window.addEventListener('pointerup', resetAllPointerState);
    window.addEventListener('pointercancel', resetAllPointerState);
    window.addEventListener('blur', resetAllPointerState);

    gridCanvas.addEventListener('contextmenu', e => e.preventDefault());

    gridCanvas.addEventListener('pointerdown', e => {
      e.stopPropagation();
      try { gridCanvas.setPointerCapture(e.pointerId); } catch (_) {}

      const now = performance.now();
      pointerState.activePointers.set(e.pointerId, {
        x: e.clientX,
        y: e.clientY,
        startX: e.clientX,
        startY: e.clientY,
        type: e.pointerType
      });

      if (pointerState.activePointers.size === 1) {
        pointerState.maxPointers = 1;
        pointerState.startTime = now;
        pointerState.maxMove = 0;
      } else {
        pointerState.maxPointers = Math.max(pointerState.maxPointers, pointerState.activePointers.size);
      }

      // Multi-finger pinch/scroll
      if (pointerState.activePointers.size >= 2) {
        if (pointerState.snapshot && (pointerState.isDrawing || now - pointerState.startTime < 140)) {
          state.grid = pointerState.snapshot;
          recomputeDirtyCells();
          scheduleRender();
        }
        pointerState.isDrawing = false;
        pointerState.mode = 'pinch';
        const pts = [...pointerState.activePointers.values()];
        pointerState.pinchStart = {
          dist: Math.hypot(pts[1].x - pts[0].x, pts[1].y - pts[0].y) || 1,
          zoom: state.zoom,
          midX: (pts[0].x + pts[1].x) / 2,
          midY: (pts[0].y + pts[1].y) / 2,
          scrollLeft: scroller.scrollLeft,
          scrollTop: scroller.scrollTop
        };
        return;
      }

      // Right-click eyedropper
      if (e.pointerType === 'mouse' && e.button === 2) {
        const cell = clientToCell(e.clientX, e.clientY);
        if (cell) pickColorAt(cell.r, cell.c);
        return;
      }

      // Panning (Hand tool, Spacebar, middle mouse, or finger while Stylus-only mode active)
      const fingerInStylusMode = state.palmRejection && e.pointerType === 'touch';
      if (state.tool === 'hand' || state.spaceDown || (e.pointerType === 'mouse' && e.button === 1) || fingerInStylusMode) {
        pointerState.isPanning = true;
        pointerState.mode = 'pan';
        pointerState.panStart = {
          x: e.clientX,
          y: e.clientY,
          scrollLeft: scroller.scrollLeft,
          scrollTop: scroller.scrollTop
        };
        gridCanvas.style.cursor = 'grabbing';
        return;
      }

      const cell = clientToCell(e.clientX, e.clientY);
      if (!cell) return;

      state.activeCell = cell;
      updateFormulaBar();

      if (state.readOnly && state.tool !== 'eyedropper') {
        showToast('ชีตนี้เป็นสิทธิ์ "ดูอย่างเดียว" ไม่สามารถแก้ไขได้');
        scheduleRender();
        return;
      }

      if (state.tool === 'eyedropper') {
        pickColorAt(cell.r, cell.c);
        scheduleRender();
        return;
      }

      pointerState.snapshot = cloneGrid(state.grid);
      pointerState.strokeChanged = false;

      if (state.tool === 'fill') {
        let changed = false;
        for (const [sr, sc] of getSymmetricPoints(cell.r, cell.c)) {
          if (floodFill(sr, sc, state.color)) changed = true;
        }
        if (changed) {
          pushUndo(pointerState.snapshot);
          updateSyncLabels();
          updateFormulaBar();
          scheduleAutoSync();
          scheduleRender();
        }
        pointerState.snapshot = null;
        return;
      }

      if (state.tool === 'line' || state.tool === 'rect') {
        pointerState.mode = 'shape';
        pointerState.shapeStart = cell;
        pointerState.shapeEnd = cell;
        scheduleRender();
        return;
      }

      // Brush or Eraser
      pointerState.isDrawing = true;
      pointerState.mode = 'draw';
      pointerState.lastCell = cell;
      const paintHex = state.tool === 'eraser' ? null : state.color;
      if (applyBrush(cell.r, cell.c, paintHex)) {
        pointerState.strokeChanged = true;
        updateSyncLabels();
        updateFormulaBar();
      }
      scheduleRender();
    });

    gridCanvas.addEventListener('pointermove', e => {
      const cell = clientToCell(e.clientX, e.clientY);
      if (cell) {
        if (!state.hoverCell || state.hoverCell.r !== cell.r || state.hoverCell.c !== cell.c) {
          state.hoverCell = cell;
          updateFormulaBar();
          if (pointerState.mode === 'idle') scheduleRender();
        }
      }

      const tracked = pointerState.activePointers.get(e.pointerId);
      if (!tracked) return;
      tracked.x = e.clientX;
      tracked.y = e.clientY;
      pointerState.maxMove = Math.max(pointerState.maxMove, Math.hypot(e.clientX - tracked.startX, e.clientY - tracked.startY));

      if (pointerState.mode === 'pinch' && pointerState.activePointers.size >= 2 && pointerState.pinchStart) {
        const pts = [...pointerState.activePointers.values()];
        const dist = Math.hypot(pts[1].x - pts[0].x, pts[1].y - pts[0].y) || 1;
        const midX = (pts[0].x + pts[1].x) / 2;
        const midY = (pts[0].y + pts[1].y) / 2;
        setZoom(pointerState.pinchStart.zoom * (dist / pointerState.pinchStart.dist));
        scroller.scrollLeft = pointerState.pinchStart.scrollLeft - (midX - pointerState.pinchStart.midX);
        scroller.scrollTop = pointerState.pinchStart.scrollTop - (midY - pointerState.pinchStart.midY);
        return;
      }

      if (pointerState.mode === 'pan' && pointerState.panStart) {
        scroller.scrollLeft = pointerState.panStart.scrollLeft - (e.clientX - pointerState.panStart.x);
        scroller.scrollTop = pointerState.panStart.scrollTop - (e.clientY - pointerState.panStart.y);
        return;
      }

      if (pointerState.mode === 'draw' && pointerState.isDrawing && cell) {
        state.activeCell = cell;
        const paintHex = state.tool === 'eraser' ? null : state.color;
        const prev = pointerState.lastCell || cell;
        const line = drawLine(prev.r, prev.c, cell.r, cell.c);
        let changed = false;
        for (const [lr, lc] of line) {
          if (applyBrush(lr, lc, paintHex)) changed = true;
        }
        pointerState.lastCell = cell;
        if (changed) {
          pointerState.strokeChanged = true;
          updateSyncLabels();
          updateFormulaBar();
          scheduleRender();
        }
        return;
      }

      if (pointerState.mode === 'shape' && cell) {
        pointerState.shapeEnd = cell;
        scheduleRender();
      }
    });

    gridCanvas.addEventListener('pointerup', e => {
      e.stopPropagation();
      pointerState.activePointers.delete(e.pointerId);

      if (pointerState.mode === 'shape' && pointerState.shapeStart && pointerState.shapeEnd) {
        const cells = computeShapeCells(pointerState.shapeStart, pointerState.shapeEnd, state.tool, state.rectFilled);
        let changed = false;
        for (const [sr, sc] of cells) {
          for (const [mr, mc] of getSymmetricPoints(sr, sc)) {
            if (paintCell(mr, mc, state.color)) changed = true;
          }
        }
        if (changed) {
          pushUndo(pointerState.snapshot);
          updateSyncLabels();
          scheduleAutoSync();
        }
      }

      if (pointerState.mode === 'draw' && pointerState.strokeChanged) {
        pushUndo(pointerState.snapshot);
        scheduleAutoSync();
      }

      if (pointerState.activePointers.size === 0) {
        const elapsed = performance.now() - pointerState.startTime;
        if (pointerState.mode === 'pinch' && elapsed < 300 && pointerState.maxMove < 16) {
          if (pointerState.maxPointers === 2) { undo(); showToast('ย้อนกลับ (แตะ 2 นิ้ว)'); }
          else if (pointerState.maxPointers >= 3) { redo(); showToast('ทำซ้ำ (แตะ 3 นิ้ว)'); }
        }
        resetAllPointerState();
        scheduleRender();
      }
    });

    // Keyboard shortcuts
    window.addEventListener('keydown', e => {
      const tag = document.activeElement?.tagName;
      if (tag === 'INPUT' || tag === 'TEXTAREA' || tag === 'SELECT') return;
      if (e.code === 'Space') { e.preventDefault(); state.spaceDown = true; updateGridCursor(); return; }
      if ((e.ctrlKey || e.metaKey) && e.key.toLowerCase() === 'z') { e.preventDefault(); e.shiftKey ? redo() : undo(); return; }
      if ((e.ctrlKey || e.metaKey) && e.key.toLowerCase() === 'y') { e.preventDefault(); redo(); return; }
      const k = e.key.toLowerCase();
      if (k === 'b') setTool('brush');
      else if (k === 'e') setTool('eraser');
      else if (k === 'g') setTool('fill');
      else if (k === 'i') setTool('eyedropper');
      else if (k === 'l') setTool('line');
      else if (k === 'r') toggleRectTool();
      else if (k === 'h') setTool('hand');
      else if (k === 'escape') { closeToolModal(); closeProjectModal(); closeMobileMenuModal(); closeApiModal(); }
    });

    window.addEventListener('keyup', e => {
      if (e.code === 'Space') { state.spaceDown = false; updateGridCursor(); }
    });

    /* =========================================================================
       8. TOOLS, COLORS & UI SYNC
       ========================================================================= */
    function updateGridCursor() {
      if (state.spaceDown || state.tool === 'hand') gridCanvas.style.cursor = 'grab';
      else if (state.tool === 'eyedropper') gridCanvas.style.cursor = 'copy';
      else gridCanvas.style.cursor = 'crosshair';
    }

    function setTool(t) {
      state.tool = t;
      document.querySelectorAll('[data-tool]').forEach(btn => {
        btn.classList.toggle('active', btn.dataset.tool === t);
      });
      updateGridCursor();
      scheduleRender();
    }

    function toggleRectTool() {
      if (state.tool === 'rect') {
        state.rectFilled = !state.rectFilled;
        showToast(state.rectFilled ? 'สี่เหลี่ยม: แบบทึบ' : 'สี่เหลี่ยม: แบบโปร่ง');
      }
      setTool('rect');
      document.getElementById('rectModeTextDesktop').textContent = state.rectFilled ? 'ทึบ' : 'โปร่ง';
      document.getElementById('rectIconDesktop').setAttribute('fill', state.rectFilled ? 'currentColor' : 'none');
    }

    function selectColor(hex, notify = true) {
      const clean = normalizeHex(hex);
      if (!clean) return;
      state.color = clean;
      state.recentColors = [clean, ...state.recentColors.filter(c => c !== clean)].slice(0, 6);
      if (['eraser', 'eyedropper', 'hand'].includes(state.tool)) setTool('brush');
      renderColorRibbon();
      if (notify) showToast(`เลือกสี ${clean.toUpperCase()}`);
    }

    function pickColorAt(r, c) {
      const hex = state.grid[r]?.[c] || '#ffffff';
      selectColor(hex, true);
    }

    function setBrushSize(sz) {
      state.brushSize = sz;
      renderBrushRibbon();
      scheduleRender();
    }

    function setSymmetryMode(mode) {
      state.symmetry = mode;
      document.getElementById('symmetrySelect').value = mode;
      scheduleRender();
    }

    function togglePalmRejection() {
      state.palmRejection = !state.palmRejection;
      const btn = document.getElementById('btnPalmMode');
      btn.classList.toggle('bg-brand-600', state.palmRejection);
      btn.classList.toggle('text-white', state.palmRejection);
      btn.classList.toggle('border-brand-600', state.palmRejection);
      showToast(state.palmRejection ? 'เปิดโหมดปากกา: วาดเฉพาะ Stylus นิ้วใช้เลื่อนจอ' : 'ปิดโหมดปากกา: ใช้นิ้วหรือปากกาวาดได้');
    }

    function setZoom(val) {
      state.zoom = Math.max(0.35, Math.min(3.0, Number(val.toFixed(2))));
      const pct = Math.round(state.zoom * 100) + '%';
      document.getElementById('zoomLabelDesktop').textContent = pct;
      document.getElementById('zoomLabelMobile').textContent = pct;
      syncCanvasSizes();
      scheduleRender();
    }

    function changeZoom(delta) { setZoom(state.zoom + delta); }
    function resetZoom() { setZoom(1); }

    function renderColorRibbon() {
      document.getElementById('activeSwatchLabel').style.backgroundColor = state.color;
      document.getElementById('activeHexText').textContent = state.color.toUpperCase();
      document.getElementById('nativeColorInput').value = state.color;

      const swatchHtml = (hex) => {
        const sel = state.color === hex ? 'selected' : '';
        return `<button onclick="selectColor('${hex}', true)" title="${hex.toUpperCase()}" style="background:${hex}" class="swatch-btn w-6 h-6 rounded border border-black/15 shrink-0 ${sel}"></button>`;
      };

      const sheetWrap = document.getElementById('sheetColorsWrap');
      const sheetList = document.getElementById('sheetColorsList');
      if (state.sheetColors.length > 0) {
        sheetWrap.classList.remove('hidden');
        sheetWrap.classList.add('flex');
        sheetList.innerHTML = state.sheetColors.slice(0, 6).map(swatchHtml).join('');
      } else {
        sheetWrap.classList.add('hidden');
      }

      document.getElementById('recentColorsList').innerHTML = state.recentColors.slice(0, 4).map(swatchHtml).join('');
      document.getElementById('quickColorsList').innerHTML = QUICK_12_COLORS.map(swatchHtml).join('');
    }

    function renderBrushRibbon() {
      document.getElementById('brushSizeGroup').innerHTML = BRUSH_SIZES.map(sz => {
        const active = state.brushSize === sz
          ? 'bg-brand-600 text-white border-brand-600'
          : 'bg-white text-slate-700 border-sheet-border hover:bg-slate-50';
        return `<button onclick="setBrushSize(${sz})" class="px-2 h-7 rounded-md border text-xs font-semibold shrink-0 ${active}">${sz}×${sz}</button>`;
      }).join('');
    }

    function updateFormulaBar() {
      const cell = state.hoverCell || state.activeCell;
      if (!cell || cell.r >= state.rows || cell.c >= state.cols) return;
      document.getElementById('formulaCellCoord').textContent = formatCellRef(cell.r, cell.c);
      const hex = state.grid[cell.r]?.[cell.c] || null;
      const txt = state.cellTexts[cell.r]?.[cell.c] || '';
      document.getElementById('formulaColorChip').style.backgroundColor = hex || '#ffffff';
      const parts = [hex ? `สี ${hex.toUpperCase()}` : 'ว่าง (#FFFFFF)'];
      if (txt) parts.push(`ค่า: "${txt}"`);
      parts.push(`[${state.rows}×${state.cols}]`);
      document.getElementById('formulaCellInfo').textContent = parts.join(' • ');
    }

    function updateHeaderUI() {
      document.getElementById('projectNameDesktop').textContent = state.projectName;
      document.getElementById('projectNameMobile').textContent = state.projectName;
      document.getElementById('statusDotDesktop').className = state.mode === 'sheets'
        ? 'w-2.5 h-2.5 rounded-full bg-emerald-500 shrink-0'
        : 'w-2.5 h-2.5 rounded-full bg-brand-600 shrink-0';

      document.getElementById('readOnlyBadgeDesktop').classList.toggle('hidden', !state.readOnly);
      document.getElementById('btnDemoFriend').classList.toggle('hidden', state.mode !== 'demo');

      const tabOpts = state.sheetTabs.map(t => `<option value="${escapeHtml(t.title)}" ${t.title === state.activeSheetTab ? 'selected' : ''}>${escapeHtml(t.title)}</option>`).join('');
      document.getElementById('sheetTabSelectDesktop').innerHTML = tabOpts;

      document.getElementById('bottomSheetTabs').innerHTML = state.sheetTabs.map(t => {
        const act = t.title === state.activeSheetTab;
        return `<button onclick="switchSheetTab('${escapeJs(t.title)}')" class="px-3 h-6 rounded-t-md text-xs font-semibold whitespace-nowrap ${
          act ? 'bg-white text-brand-600 border border-b-0 border-sheet-border shadow-sm' : 'text-slate-600 hover:bg-slate-200/70'
        }">${escapeHtml(t.title)}</button>`;
      }).join('');

      document.getElementById('googleLabelDesktop').textContent = state.accessToken
        ? (state.userEmail ? state.userEmail.split('@')[0] : 'เชื่อมต่อแล้ว')
        : 'ล็อคอิน Google';
    }

    function updateSyncLabels() {
      const n = state.dirtyCells.size;
      document.getElementById('syncLabelDesktop').textContent = `ซิงก์ (${n})`;
      document.getElementById('syncLabelMobile').textContent = `ซิงก์ (${n})`;
    }

    /* =========================================================================
       9. MODALS: TOOLS, PROJECT PICKER, MOBILE MENU, API SETTINGS
       ========================================================================= */
    function openToolModal(tab) {
      const modal = document.getElementById('toolModal');
      const title = document.getElementById('toolModalTitle');
      const tabsBar = document.getElementById('toolModalTabs');
      const body = document.getElementById('toolModalBody');

      const showTabs = tab !== 'palette';
      tabsBar.classList.toggle('hidden', !showTabs);
      if (showTabs) {
        tabsBar.querySelectorAll('.tmod-tab').forEach(b => {
          const act = b.dataset.tmod === tab;
          b.className = `tmod-tab px-2.5 py-1.5 rounded-lg text-xs font-semibold whitespace-nowrap ${act ? 'bg-brand-600 text-white' : 'bg-white text-slate-600 border border-slate-200'}`;
        });
      }

      if (tab === 'palette') {
        title.textContent = 'จานสี Google Sheets มาตรฐาน (48 สี)';
        body.innerHTML = `
          <div class="grid grid-cols-8 gap-1.5">
            ${GOOGLE_SHEETS_48_COLORS.map(hex => {
              const sel = state.color === hex ? 'selected' : '';
              return `<button onclick="selectColor('${hex}', true); closeToolModal();" style="background:${hex}" class="swatch-btn aspect-square rounded-lg border border-black/15 ${sel}"></button>`;
            }).join('')}
          </div>
        `;
      } else if (tab === 'more') {
        title.textContent = 'เครื่องมือรูปทรง';
        body.innerHTML = `
          <div class="grid grid-cols-3 gap-2">
            <button onclick="setTool('line'); closeToolModal();" class="p-3 rounded-xl border border-slate-200 hover:bg-brand-50 text-xs font-semibold text-center">📏 เส้นตรง</button>
            <button onclick="state.rectFilled=false; setTool('rect'); closeToolModal();" class="p-3 rounded-xl border border-slate-200 hover:bg-brand-50 text-xs font-semibold text-center">⬜ สี่เหลี่ยมโปร่ง</button>
            <button onclick="state.rectFilled=true; setTool('rect'); closeToolModal();" class="p-3 rounded-xl border border-slate-200 hover:bg-brand-50 text-xs font-semibold text-center">🟥 สี่เหลี่ยมทึบ</button>
          </div>
        `;
      } else if (tab === 'grid') {
        title.textContent = 'ตั้งค่าตาราง & พิกัดเริ่มต้น';
        body.innerHTML = `
          <div class="grid grid-cols-3 gap-2">
            <div>
              <label class="block text-[11px] font-semibold text-slate-600 mb-1">แถว (5-80)</label>
              <input id="inpRows" type="number" min="5" max="80" value="${state.rows}" class="w-full px-2.5 py-2 rounded-lg border border-slate-300 text-xs font-bold text-center" />
            </div>
            <div>
              <label class="block text-[11px] font-semibold text-slate-600 mb-1">คอลัมน์ (5-80)</label>
              <input id="inpCols" type="number" min="5" max="80" value="${state.cols}" class="w-full px-2.5 py-2 rounded-lg border border-slate-300 text-xs font-bold text-center" />
            </div>
            <div>
              <label class="block text-[11px] font-semibold text-slate-600 mb-1">ช่องเริ่มต้น</label>
              <input id="inpStartRef" type="text" value="${formatCellRef(0,0)}" placeholder="A1" class="w-full px-2.5 py-2 rounded-lg border border-slate-300 text-xs font-mono font-bold text-center uppercase" />
            </div>
          </div>
          <button onclick="applyGridConfig()" class="w-full py-2.5 rounded-lg bg-brand-600 text-white text-xs font-semibold">อัปเดตขนาดตาราง</button>
          <div class="grid grid-cols-2 gap-2">
            <button onclick="state.showGridlines=!state.showGridlines; scheduleRender(); openToolModal('grid');" class="py-2.5 px-3 rounded-lg border border-slate-200 text-xs font-semibold">
              เส้นตาราง: ${state.showGridlines ? 'เปิด' : 'ปิด'}
            </button>
            <button onclick="state.showCellText=!state.showCellText; scheduleRender(); openToolModal('grid');" class="py-2.5 px-3 rounded-lg border border-slate-200 text-xs font-semibold">
              ตัวเลขในช่อง: ${state.showCellText ? 'เปิด' : 'ปิด'}
            </button>
          </div>
          <button onclick="makeSheetCellsSquare()" class="w-full py-2.5 rounded-lg border border-brand-200 bg-brand-50 text-brand-700 text-xs font-semibold">⬜ ปรับช่องใน Google Sheets เป็นจัตุรัส 24×24px</button>
          <button onclick="clearAllColors()" class="w-full py-2.5 rounded-lg bg-slate-100 hover:bg-red-50 text-slate-700 text-xs font-semibold">🗑️ ล้างสีทั้งหมดบนกระดาน</button>
        `;
      } else if (tab === 'trace') {
        title.textContent = 'ลอกลายภาพต้นแบบ (Tracing Overlay)';
        const t = state.trace;
        body.innerHTML = `
          <label class="block p-4 rounded-xl border-2 border-dashed border-slate-300 text-center cursor-pointer bg-slate-50">
            <span class="text-xs font-semibold text-slate-700">${t.img ? 'เปลี่ยนภาพลอกลาย' : 'อัปโหลดภาพสำหรับลอกลาย'}</span>
            <input type="file" accept="image/*" onchange="loadTraceFile(this)" class="hidden" />
          </label>
          ${t.img ? `
            <div class="space-y-2.5">
              <div class="flex justify-between text-xs"><span>ความโปร่งแสง</span><span>${t.opacity}%</span></div>
              <input type="range" min="0" max="100" value="${t.opacity}" oninput="state.trace.opacity=+this.value; scheduleRender();" class="w-full accent-brand-600" />
              <div class="flex justify-between text-xs"><span>ขนาดภาพ</span><span>${t.scale}%</span></div>
              <input type="range" min="20" max="220" value="${t.scale}" oninput="state.trace.scale=+this.value; scheduleRender();" class="w-full accent-brand-600" />
              <div class="grid grid-cols-2 gap-2">
                <div>
                  <span class="text-[11px] text-slate-500">เลื่อน X</span>
                  <input type="range" min="-50" max="50" value="${t.offsetX}" oninput="state.trace.offsetX=+this.value; scheduleRender();" class="w-full accent-brand-600" />
                </div>
                <div>
                  <span class="text-[11px] text-slate-500">เลื่อน Y</span>
                  <input type="range" min="-50" max="50" value="${t.offsetY}" oninput="state.trace.offsetY=+this.value; scheduleRender();" class="w-full accent-brand-600" />
                </div>
              </div>
              <button onclick="state.trace.img=null; scheduleRender(); openToolModal('trace');" class="w-full py-2 rounded-lg bg-red-50 text-brand-700 text-xs font-semibold">ลบภาพลอกลาย</button>
            </div>
          ` : ''}
        `;
      } else if (tab === 'import') {
        title.textContent = 'แปลงรูปภาพลงตาราง (Image-to-Sheet)';
        const imp = state.importStaging;
        body.innerHTML = `
          <label class="block p-4 rounded-xl border-2 border-dashed border-slate-300 text-center cursor-pointer bg-slate-50">
            ${imp.dataUrl ? `<img src="${imp.dataUrl}" class="max-h-24 mx-auto rounded-lg mb-2" />` : ''}
            <span class="text-xs font-semibold text-slate-700">${imp.img ? 'เปลี่ยนรูปภาพ' : 'เลือกรูปภาพ PNG / JPG'}</span>
            <input type="file" accept="image/*" onchange="loadImportFile(this)" class="hidden" />
          </label>
          <div class="space-y-1.5 text-xs">
            <button onclick="state.importStaging.mode='sheets48'; openToolModal('import');" class="w-full p-2.5 rounded-lg border text-left font-semibold ${imp.mode==='sheets48'?'border-brand-600 bg-brand-50 text-brand-700':'border-slate-200'}">🎨 จานสี Google Sheets 48 สี</button>
            <button onclick="state.importStaging.mode='auto'; openToolModal('import');" class="w-full p-2.5 rounded-lg border text-left font-semibold ${imp.mode==='auto'?'border-brand-600 bg-brand-50 text-brand-700':'border-slate-200'}">✨ สีตรงจากภาพต้นฉบับ (อัตโนมัติ)</button>
            <button onclick="state.importStaging.mode='custom'; openToolModal('import');" class="w-full p-2.5 rounded-lg border text-left font-semibold ${imp.mode==='custom'?'border-brand-600 bg-brand-50 text-brand-700':'border-slate-200'}">🧩 จำกัดจำนวนสี (${imp.maxColors} สี)</button>
          </div>
          ${imp.mode==='custom' ? `<input type="range" min="2" max="24" value="${imp.maxColors}" oninput="state.importStaging.maxColors=+this.value; openToolModal('import');" class="w-full accent-brand-600" />` : ''}
          <button onclick="convertImageToGrid()" ${!imp.img ? 'disabled' : ''} class="w-full py-2.5 rounded-lg bg-brand-600 disabled:opacity-40 text-white text-xs font-semibold">แปลงลงตาราง (${state.rows}×${state.cols})</button>
        `;
      } else if (tab === 'export') {
        title.textContent = 'บันทึกเป็นรูปภาพ PNG';
        const ex = state.exportOpt;
        body.innerHTML = `
          <div class="grid grid-cols-3 gap-2">
            ${[10, 20, 30].map(px => `<button onclick="state.exportOpt.cellPx=${px}; openToolModal('export');" class="py-2 rounded-lg border text-xs font-bold ${ex.cellPx===px?'bg-brand-600 text-white border-brand-600':'border-slate-200'}">${px} px/ช่อง</button>`).join('')}
          </div>
          <div class="grid grid-cols-2 gap-2">
            <button onclick="state.exportOpt.includeGrid=!state.exportOpt.includeGrid; openToolModal('export');" class="py-2 px-3 rounded-lg border border-slate-200 text-xs font-semibold">เส้นตาราง: ${ex.includeGrid?'รวม':'ไม่รวม'}</button>
            <button onclick="state.exportOpt.includeText=!state.exportOpt.includeText; openToolModal('export');" class="py-2 px-3 rounded-lg border border-slate-200 text-xs font-semibold">ตัวเลขในช่อง: ${ex.includeText?'รวม':'ไม่รวม'}</button>
          </div>
          <button onclick="downloadPng()" class="w-full py-2.5 rounded-lg bg-brand-600 text-white text-xs font-semibold">⬇️ ดาวน์โหลดไฟล์ .PNG</button>
        `;
      }

      modal.classList.remove('hidden');
    }

    function closeToolModal() {
      document.getElementById('toolModal').classList.add('hidden');
    }

    function openProjectModal() {
      document.getElementById('projectModal').classList.remove('hidden');
      switchProjectTab(state.activeProjectTab);
    }

    function closeProjectModal() {
      document.getElementById('projectModal').classList.add('hidden');
    }

    async function switchProjectTab(tab) {
      state.activeProjectTab = tab;
      document.querySelectorAll('.ptab-btn').forEach(b => {
        const act = b.dataset.ptab === tab;
        b.className = `ptab-btn px-3 py-1.5 rounded-lg text-xs font-semibold whitespace-nowrap ${act ? 'bg-brand-600 text-white' : 'bg-slate-100 text-slate-600'}`;
      });
      const body = document.getElementById('projectModalBody');

      if (tab === 'demo') {
        const items = [
          { key: 'cat', icon: '🐱', name: 'แมวแดงพิกเซล (32×32)', desc: 'ภาพพิกเซลน้องแมว 32×32 พร้อมทดลองระบายสี สมมาตร และส่งออก PNG' },
          { key: 'number', icon: '❤️', name: 'ระบายสีตามตัวเลข — หัวใจ (24×24)', desc: 'ตารางตัวเลข 1-4 ในแต่ละช่อง ระบายสีแล้วตัวเลขไม่หาย' },
          { key: 'collab', icon: '👥', name: 'งานกลุ่มจำลองเพื่อนระบาย (28×28)', desc: 'กดจำลองเพื่อนระบาย หรือเปิด Auto-Pull เพื่อดูสีเพื่อนอัปเดตสด' }
        ];
        body.innerHTML = `<div class="space-y-2">${items.map(it => `
          <button onclick="loadDemoProject('${it.key}'); closeProjectModal();" class="w-full p-3 rounded-xl border border-slate-200 hover:border-brand-500 hover:bg-brand-50/40 flex items-start gap-3 text-left">
            <span class="text-2xl">${it.icon}</span>
            <div>
              <div class="text-xs font-bold text-slate-900">${it.name}</div>
              <div class="text-[11px] text-slate-500 mt-0.5">${it.desc}</div>
            </div>
          </button>
        `).join('')}</div>`;
      } else if (tab === 'mine' || tab === 'shared') {
        if (!state.accessToken) {
          body.innerHTML = `
            <div class="text-center py-8 space-y-3">
              <div class="text-xs font-bold text-slate-800">กรุณาล็อคอิน Google เพื่อดูรายชื่อไฟล์</div>
              <button onclick="handleGoogleAuth()" class="px-4 py-2 rounded-lg bg-brand-600 text-white text-xs font-semibold">ล็อคอิน Google</button>
            </div>
          `;
          return;
        }
        body.innerHTML = `<div class="py-8 text-center text-xs text-slate-500">กำลังโหลดรายชื่อ Google Sheets...</div>`;
        try {
          const files = await fetchDriveFiles(tab);
          if (!files.length) {
            body.innerHTML = `<div class="py-8 text-center text-xs text-slate-500">ไม่พบไฟล์ Google Sheets ในหมวดนี้</div>`;
            return;
          }
          body.innerHTML = `<div class="space-y-2">${files.map(f => {
            const canEdit = f.capabilities?.canEdit !== false;
            return `
              <button onclick="openSpreadsheetById('${f.id}', '${escapeJs(f.name)}', ${canEdit})" class="w-full p-3 rounded-xl border border-slate-200 hover:border-brand-500 flex items-center justify-between gap-2 text-left">
                <div class="min-w-0">
                  <div class="text-xs font-bold text-slate-800 truncate">📊 ${escapeHtml(f.name)}</div>
                  <div class="text-[11px] text-slate-400">ID: ${f.id.slice(0, 14)}...</div>
                </div>
                <span class="px-2 py-0.5 rounded-full text-[10px] font-bold shrink-0 ${canEdit ? 'bg-emerald-100 text-emerald-700' : 'bg-slate-200 text-slate-600'}">${canEdit ? 'แก้ไขได้' : 'ดูอย่างเดียว'}</span>
              </button>
            `;
          }).join('')}</div>`;
        } catch (err) {
          body.innerHTML = `<div class="py-8 text-center text-xs text-brand-600">โหลดรายชื่อไฟล์ไม่สำเร็จ: ${escapeHtml(err.message)}</div>`;
        }
      } else if (tab === 'link') {
        body.innerHTML = `
          <div class="space-y-3">
            <label class="block text-xs font-bold text-slate-700">วางลิงก์ Google Sheets หรือ Spreadsheet ID</label>
            <input id="inpSheetLink" type="text" placeholder="https://docs.google.com/spreadsheets/d/..." class="w-full px-3 py-2 rounded-lg border border-slate-300 text-xs" />
            <button onclick="openPastedSheetLink()" class="w-full py-2.5 rounded-lg bg-brand-600 text-white text-xs font-semibold">เปิดไฟล์ Google Sheets</button>
          </div>
        `;
      }
    }

    function openMobileMenuModal() {
      const body = document.getElementById('mobileMenuBody');
      body.innerHTML = `
        <div class="p-3 rounded-xl bg-slate-50 border border-slate-200 flex items-center justify-between gap-2">
          <div class="min-w-0">
            <div class="text-xs font-bold text-slate-800">${state.accessToken ? 'เชื่อมต่อบัญชี Google แล้ว' : 'ยังไม่ได้ล็อคอิน Google'}</div>
            <div class="text-[11px] text-slate-500 truncate">${state.userEmail || 'กดปุ่มด้านขวาเพื่อเชื่อมต่อชีตจริง'}</div>
          </div>
          <button onclick="handleGoogleAuth()" class="px-3 py-2 rounded-lg bg-brand-600 text-white text-xs font-semibold shrink-0">${state.accessToken ? 'สลับบัญชี' : 'ล็อคอิน Google'}</button>
        </div>
        <div class="space-y-2 text-xs">
          <label class="flex items-center justify-between p-3 rounded-xl border border-slate-200">
            <span class="font-semibold">Auto-Sync (ซิงก์อัตโนมัติ)</span>
            <input type="checkbox" ${state.autoSync ? 'checked' : ''} onchange="toggleAutoSync(this.checked)" class="accent-brand-600 w-4 h-4" />
          </label>
          <label class="flex items-center justify-between p-3 rounded-xl border border-slate-200">
            <span class="font-semibold">Auto-Pull (ดึงงานเพื่อนทุก 8 วิ)</span>
            <input type="checkbox" ${state.autoPull ? 'checked' : ''} onchange="toggleAutoPull(this.checked)" class="accent-brand-600 w-4 h-4" />
          </label>
        </div>
        <div class="grid grid-cols-2 gap-2">
          ${state.mode === 'demo'
            ? `<button onclick="simulateFriendPaint(); closeMobileMenuModal();" class="py-2.5 rounded-lg bg-brand-50 text-brand-700 text-xs font-semibold">👥 จำลองเพื่อนระบาย</button>`
            : `<button onclick="pullFromSheets(false); closeMobileMenuModal();" class="py-2.5 rounded-lg bg-brand-50 text-brand-700 text-xs font-semibold">🔄 ดึงสีล่าสุดจากชีต</button>`}
          <button onclick="closeMobileMenuModal(); openApiModal();" class="py-2.5 rounded-lg bg-slate-100 text-slate-700 text-xs font-semibold">⚙️ ตั้งค่า API</button>
        </div>
      `;
      document.getElementById('mobileMenuModal').classList.remove('hidden');
    }

    function closeMobileMenuModal() {
      document.getElementById('mobileMenuModal').classList.add('hidden');
    }

    function openApiModal() {
      document.getElementById('apiClientIdInput').value = clientId;
      document.getElementById('apiModal').classList.remove('hidden');
    }

    function closeApiModal() {
      document.getElementById('apiModal').classList.add('hidden');
    }

    function saveApiClientId() {
      const val = document.getElementById('apiClientIdInput').value.trim();
      clientId = val || DEFAULT_CLIENT_ID;
      localStorage.setItem('sheetbrush_client_id', clientId);
      state.tokenClient = null;
      closeApiModal();
      showToast('บันทึก Client ID เรียบร้อยแล้ว');
    }

    function resetApiClientId() {
      clientId = DEFAULT_CLIENT_ID;
      localStorage.removeItem('sheetbrush_client_id');
      document.getElementById('apiClientIdInput').value = DEFAULT_CLIENT_ID;
      state.tokenClient = null;
      showToast('รีเซ็ตเป็น Client ID เริ่มต้นแล้ว');
    }

    /* =========================================================================
       10. GRID CONFIG, TRACING, IMAGE-TO-SHEET & PNG EXPORT
       ========================================================================= */
    function applyGridConfig() {
      const r = Math.max(5, Math.min(80, parseInt(document.getElementById('inpRows').value, 10) || state.rows));
      const c = Math.max(5, Math.min(80, parseInt(document.getElementById('inpCols').value, 10) || state.cols));
      const parsed = parseCellRef(document.getElementById('inpStartRef').value);
      if (!parsed) { showToast('รูปแบบช่องเริ่มต้นไม่ถูกต้อง เช่น A1, D5'); return; }

      pushUndo(cloneGrid(state.grid));
      const ng = createMatrix(r, c, null);
      const ns = createMatrix(r, c, null);
      const nt = createMatrix(r, c, '');
      for (let i = 0; i < Math.min(r, state.rows); i++) {
        for (let j = 0; j < Math.min(c, state.cols); j++) {
          ng[i][j] = state.grid[i][j];
          ns[i][j] = state.lastSyncedGrid[i]?.[j] || null;
          nt[i][j] = state.cellTexts[i]?.[j] || '';
        }
      }
      state.rows = r;
      state.cols = c;
      state.startCol = parsed.startCol;
      state.startRow = parsed.startRow;
      state.grid = ng;
      state.lastSyncedGrid = ns;
      state.cellTexts = nt;
      recomputeDirtyCells();
      syncCanvasSizes();
      scheduleRender();
      closeToolModal();
      showToast(`ปรับตารางเป็น ${r}×${c} เริ่มที่ ${formatCellRef(0, 0)}`);
      if (state.mode === 'sheets' && state.spreadsheetId) pullFromSheets(true);
    }

    function clearAllColors() {
      pushUndo(cloneGrid(state.grid));
      for (let r = 0; r < state.rows; r++) {
        for (let c = 0; c < state.cols; c++) paintCell(r, c, null);
      }
      updateSyncLabels();
      scheduleRender();
      scheduleAutoSync();
      closeToolModal();
      showToast('ล้างสีทั้งหมดเรียบร้อยแล้ว');
    }

    function loadTraceFile(input) {
      const file = input.files?.[0];
      if (!file) return;
      const reader = new FileReader();
      reader.onload = ev => {
        const img = new Image();
        img.onload = () => {
          state.trace.img = img;
          state.trace.dataUrl = ev.target.result;
          state.trace.visible = true;
          openToolModal('trace');
          scheduleRender();
        };
        img.src = ev.target.result;
      };
      reader.readAsDataURL(file);
    }

    function loadImportFile(input) {
      const file = input.files?.[0];
      if (!file) return;
      const reader = new FileReader();
      reader.onload = ev => {
        const img = new Image();
        img.onload = () => {
          state.importStaging.img = img;
          state.importStaging.dataUrl = ev.target.result;
          openToolModal('import');
        };
        img.src = ev.target.result;
      };
      reader.readAsDataURL(file);
    }

    function convertImageToGrid() {
      const imp = state.importStaging;
      if (!imp.img) return;
      const off = document.createElement('canvas');
      off.width = state.cols;
      off.height = state.rows;
      const octx = off.getContext('2d');
      octx.fillStyle = '#ffffff';
      octx.fillRect(0, 0, state.cols, state.rows);
      octx.drawImage(imp.img, 0, 0, state.cols, state.rows);
      const px = octx.getImageData(0, 0, state.cols, state.rows).data;

      let palette = null;
      if (imp.mode === 'sheets48') {
        palette = GOOGLE_SHEETS_48_COLORS.map(hex => {
          const [r, g, b] = hexToRgb255(hex);
          return { r, g, b, hex };
        });
      } else if (imp.mode === 'custom') {
        const step = Math.max(1, Math.floor(256 / Math.cbrt(imp.maxColors)));
        palette = [];
        for (let r = 0; r < 256; r += step) {
          for (let g = 0; g < 256; g += step) {
            for (let b = 0; b < 256; b += step) {
              palette.push({ r, g, b, hex: '#' + [r, g, b].map(v => Math.min(255, v).toString(16).padStart(2, '0')).join('') });
            }
          }
        }
      }

      pushUndo(cloneGrid(state.grid));
      for (let r = 0; r < state.rows; r++) {
        for (let c = 0; c < state.cols; c++) {
          const i = (r * state.cols + c) * 4;
          if (px[i + 3] < 60) { paintCell(r, c, null); continue; }
          const cr = px[i], cg = px[i + 1], cb = px[i + 2];
          let hex = '#' + [cr, cg, cb].map(v => v.toString(16).padStart(2, '0')).join('');
          if (palette) {
            let best = Infinity;
            for (const p of palette) {
              const d = (cr - p.r) ** 2 + (cg - p.g) ** 2 + (cb - p.b) ** 2;
              if (d < best) { best = d; hex = p.hex; }
            }
          }
          paintCell(r, c, hex);
        }
      }
      extractSheetColors();
      updateSyncLabels();
      scheduleRender();
      scheduleAutoSync();
      closeToolModal();
      showToast('แปลงรูปภาพลงตารางเรียบร้อยแล้ว');
    }

    function downloadPng() {
      const cellPx = state.exportOpt.cellPx;
      const off = document.createElement('canvas');
      off.width = state.cols * cellPx;
      off.height = state.rows * cellPx;
      const octx = off.getContext('2d');
      octx.fillStyle = '#ffffff';
      octx.fillRect(0, 0, off.width, off.height);

      for (let r = 0; r < state.rows; r++) {
        for (let c = 0; c < state.cols; c++) {
          const hex = state.grid[r][c];
          if (hex) {
            octx.fillStyle = hex;
            octx.fillRect(c * cellPx, r * cellPx, cellPx, cellPx);
          }
          if (state.exportOpt.includeGrid) {
            octx.strokeStyle = getLuminance(hex) < 0.35 ? 'rgba(255,255,255,0.22)' : '#e0e0e0';
            octx.strokeRect(c * cellPx + 0.5, r * cellPx + 0.5, cellPx - 1, cellPx - 1);
          }
          if (state.exportOpt.includeText && state.cellTexts[r]?.[c]) {
            octx.font = `600 ${Math.max(9, Math.round(cellPx * 0.45))}px Prompt, sans-serif`;
            octx.textAlign = 'center';
            octx.textBaseline = 'middle';
            octx.fillStyle = getLuminance(hex) < 0.42 ? '#ffffff' : '#202124';
            octx.fillText(state.cellTexts[r][c], c * cellPx + cellPx / 2, r * cellPx + cellPx / 2);
          }
        }
      }
      const a = document.createElement('a');
      a.download = `sheetbrush-${Date.now()}.png`;
      a.href = off.toDataURL('image/png');
      a.click();
      showToast('ดาวน์โหลด PNG เรียบร้อยแล้ว');
    }

    /* =========================================================================
       11. GOOGLE OAUTH 2.0, DRIVE API & SHEETS API
       ========================================================================= */
    function handleGoogleAuth() {
      try {
        if (!window.google?.accounts?.oauth2) {
          showToast('กำลังโหลด Google Login กรุณาลองอีกครั้งใน 2 วินาที');
          return;
        }
        if (!state.tokenClient) {
          state.tokenClient = window.google.accounts.oauth2.initTokenClient({
            client_id: clientId,
            scope: 'https://www.googleapis.com/auth/spreadsheets https://www.googleapis.com/auth/drive.readonly',
            callback: async (resp) => {
              if (resp.error) { showToast('ล็อคอินไม่สำเร็จ: ' + resp.error); return; }
              state.accessToken = resp.access_token;
              try {
                const uRes = await fetch('https://www.googleapis.com/drive/v3/about?fields=user(emailAddress)', {
                  headers: { Authorization: `Bearer ${state.accessToken}` }
                });
                if (uRes.ok) {
                  const uData = await uRes.json();
                  state.userEmail = uData.user?.emailAddress || null;
                }
              } catch (_) {}
              updateHeaderUI();
              if (!document.getElementById('projectModal').classList.contains('hidden')) switchProjectTab(state.activeProjectTab);
              if (!document.getElementById('mobileMenuModal').classList.contains('hidden')) openMobileMenuModal();
              showToast('ล็อคอิน Google สำเร็จแล้ว!');
            }
          });
        }
        state.tokenClient.requestAccessToken({ prompt: state.accessToken ? 'select_account' : 'consent' });
      } catch (err) {
        showToast('เกิดข้อผิดพลาดในการเชื่อมต่อ Google: ' + err.message);
      }
    }

    async function fetchDriveFiles(kind) {
      const q = kind === 'mine'
        ? "mimeType='application/vnd.google-apps.spreadsheet' and 'me' in owners and trashed=false"
        : "mimeType='application/vnd.google-apps.spreadsheet' and sharedWithMe=true and trashed=false";
      const url = `https://www.googleapis.com/drive/v3/files?q=${encodeURIComponent(q)}&fields=files(id,name,capabilities(canEdit))&orderBy=modifiedTime desc&pageSize=30`;
      const res = await fetch(url, { headers: { Authorization: `Bearer ${state.accessToken}` } });
      if (!res.ok) throw new Error(`HTTP ${res.status}`);
      const data = await res.json();
      return data.files || [];
    }

    function openPastedSheetLink() {
      const raw = (document.getElementById('inpSheetLink')?.value || '').trim();
      const m = raw.match(/\/spreadsheets\/d\/([a-zA-Z0-9-_]+)/);
      const id = m ? m[1] : raw;
      if (!/^[a-zA-Z0-9-_]{15,}$/.test(id)) { showToast('ไม่พบ Spreadsheet ID ที่ถูกต้อง'); return; }
      openSpreadsheetById(id, null, true);
    }

    async function openSpreadsheetById(spreadsheetId, name = null, canEdit = true) {
      if (!state.accessToken) { handleGoogleAuth(); return; }
      try {
        showToast('กำลังโหลด Google Sheets...');
        const metaRes = await fetch(`https://sheets.googleapis.com/v4/spreadsheets/${encodeURIComponent(spreadsheetId)}?fields=properties.title,sheets.properties(sheetId,title,gridProperties)`, {
          headers: { Authorization: `Bearer ${state.accessToken}` }
        });
        if (!metaRes.ok) throw new Error(`HTTP ${metaRes.status}`);
        const meta = await metaRes.json();

        state.mode = 'sheets';
        state.spreadsheetId = spreadsheetId;
        state.projectName = name || meta.properties?.title || 'Google Sheet';
        state.readOnly = !canEdit;
        state.sheetTabs = (meta.sheets || []).map(s => ({
          title: s.properties.title,
          sheetId: s.properties.sheetId,
          gridProps: s.properties.gridProperties
        }));
        if (!state.sheetTabs.length) state.sheetTabs = [{ title: 'Sheet1', sheetId: 0 }];
        state.activeSheetTab = state.sheetTabs[0].title;
        state.activeSheetId = state.sheetTabs[0].sheetId;

        const gp = state.sheetTabs[0].gridProps;
        state.rows = Math.max(10, Math.min(60, gp?.rowCount || 32));
        state.cols = Math.max(10, Math.min(60, gp?.columnCount || 32));
        state.grid = createMatrix(state.rows, state.cols, null);
        state.lastSyncedGrid = createMatrix(state.rows, state.cols, null);
        state.cellTexts = createMatrix(state.rows, state.cols, '');
        state.dirtyCells.clear();
        state.undoStack = [];
        state.redoStack = [];

        closeProjectModal();
        updateHeaderUI();
        syncCanvasSizes();
        await pullFromSheets(true);
      } catch (err) {
        showToast('เปิดไฟล์ไม่สำเร็จ: ' + err.message);
      }
    }

    async function switchSheetTab(tabTitle) {
      const found = state.sheetTabs.find(t => t.title === tabTitle);
      if (!found) return;
      state.activeSheetTab = found.title;
      state.activeSheetId = found.sheetId;
      updateHeaderUI();
      if (state.mode === 'sheets' && state.spreadsheetId) {
        state.dirtyCells.clear();
        await pullFromSheets(true);
      }
    }

    async function pullFromSheets(fullReplace = false) {
      if (state.mode !== 'sheets' || !state.spreadsheetId || !state.accessToken) return;
      try {
        const range = `'${state.activeSheetTab.replace(/'/g, "''")}'!${formatCellRef(0, 0)}:${formatCellRef(state.rows - 1, state.cols - 1)}`;
        const fields = 'sheets.data.rowData.values(formattedValue,userEnteredFormat.backgroundColorStyle,effectiveFormat.backgroundColorStyle,userEnteredFormat.backgroundColor)';
        const url = `https://sheets.googleapis.com/v4/spreadsheets/${encodeURIComponent(state.spreadsheetId)}?ranges=${encodeURIComponent(range)}&includeGridData=true&fields=${encodeURIComponent(fields)}`;
        const res = await fetch(url, { headers: { Authorization: `Bearer ${state.accessToken}` } });
        if (!res.ok) throw new Error(`HTTP ${res.status}`);
        const data = await res.json();
        const rowData = data.sheets?.[0]?.data?.[0]?.rowData || [];

        let updated = 0;
        for (let r = 0; r < state.rows; r++) {
          const vals = rowData[r]?.values || [];
          for (let c = 0; c < state.cols; c++) {
            const cell = vals[c] || {};
            const rgb = cell.userEnteredFormat?.backgroundColorStyle?.rgbColor ||
                        cell.effectiveFormat?.backgroundColorStyle?.rgbColor ||
                        cell.userEnteredFormat?.backgroundColor || null;
            const hex = rgb01ToHex(rgb);
            state.cellTexts[r][c] = cell.formattedValue ? String(cell.formattedValue) : '';
            const key = `${r},${c}`;
            if (fullReplace) {
              state.grid[r][c] = hex;
              state.lastSyncedGrid[r][c] = hex;
            } else if (!state.dirtyCells.has(key)) {
              if (state.grid[r][c] !== hex) { state.grid[r][c] = hex; updated++; }
              state.lastSyncedGrid[r][c] = hex;
            }
          }
        }
        extractSheetColors();
        updateSyncLabels();
        updateFormulaBar();
        scheduleRender();
        if (fullReplace) showToast(`โหลดชีต "${state.activeSheetTab}" เรียบร้อย`);
        else if (updated > 0) showToast(`อัปเดตสีจากเพื่อน ${updated} ช่อง`);
      } catch (err) {
        if (fullReplace) showToast('โหลดข้อมูลชีตไม่สำเร็จ: ' + err.message);
      }
    }

    async function syncToSheets() {
      if (state.isSyncing) return;
      if (state.mode === 'demo') {
        const count = state.dirtyCells.size;
        state.lastSyncedGrid = cloneGrid(state.grid);
        state.dirtyCells.clear();
        updateSyncLabels();
        extractSheetColors();
        showToast(count ? `ซิงก์สำเร็จ ${count} ช่อง (โหมดทดลอง)` : 'ทุกช่องซิงก์ล่าสุดแล้ว');
        return;
      }
      if (state.readOnly || !state.accessToken) {
        showToast(state.readOnly ? 'ชีตนี้เป็นสิทธิ์ "ดูอย่างเดียว"' : 'กรุณาล็อคอิน Google ก่อนซิงก์');
        return;
      }
      if (state.dirtyCells.size === 0) { showToast('ไม่มีช่องที่เปลี่ยนแปลง'); return; }

      state.isSyncing = true;
      document.getElementById('syncIconDesktop').classList.add('animate-spin');
      document.getElementById('syncIconMobile').classList.add('animate-spin');

      try {
        const requests = [];
        for (const key of state.dirtyCells) {
          const [r, c] = key.split(',').map(Number);
          requests.push({
            updateCells: {
              range: {
                sheetId: state.activeSheetId,
                startRowIndex: (state.startRow - 1) + r,
                endRowIndex: (state.startRow - 1) + r + 1,
                startColumnIndex: state.startCol + c,
                endColumnIndex: state.startCol + c + 1
              },
              rows: [{
                values: [{
                  userEnteredFormat: {
                    backgroundColorStyle: { rgbColor: hexToRgb01(state.grid[r][c] || '#ffffff') }
                  }
                }]
              }],
              fields: 'userEnteredFormat.backgroundColorStyle'
            }
          });
        }

        const count = state.dirtyCells.size;
        const res = await fetch(`https://sheets.googleapis.com/v4/spreadsheets/${encodeURIComponent(state.spreadsheetId)}:batchUpdate`, {
          method: 'POST',
          headers: {
            Authorization: `Bearer ${state.accessToken}`,
            'Content-Type': 'application/json'
          },
          body: JSON.stringify({ requests })
        });
        if (!res.ok) throw new Error(`HTTP ${res.status}`);

        state.lastSyncedGrid = cloneGrid(state.grid);
        state.dirtyCells.clear();
        updateSyncLabels();
        extractSheetColors();
        showToast(`ซิงก์ลง Google Sheets สำเร็จ ${count} ช่อง!`);
      } catch (err) {
        showToast('ซิงก์ไม่สำเร็จ: ' + err.message);
      } finally {
        state.isSyncing = false;
        document.getElementById('syncIconDesktop').classList.remove('animate-spin');
        document.getElementById('syncIconMobile').classList.remove('animate-spin');
      }
    }

    async function makeSheetCellsSquare() {
      if (state.mode !== 'sheets' || !state.accessToken || state.readOnly) {
        showToast('ช่องตารางเป็นสี่เหลี่ยมจัตุรัส 1:1 เรียบร้อยแล้ว');
        return;
      }
      try {
        const requests = [
          {
            updateDimensionProperties: {
              range: { sheetId: state.activeSheetId, dimension: 'COLUMNS', startIndex: state.startCol, endIndex: state.startCol + state.cols },
              properties: { pixelSize: 24 },
              fields: 'pixelSize'
            }
          },
          {
            updateDimensionProperties: {
              range: { sheetId: state.activeSheetId, dimension: 'ROWS', startIndex: state.startRow - 1, endIndex: (state.startRow - 1) + state.rows },
              properties: { pixelSize: 24 },
              fields: 'pixelSize'
            }
          }
        ];
        const res = await fetch(`https://sheets.googleapis.com/v4/spreadsheets/${encodeURIComponent(state.spreadsheetId)}:batchUpdate`, {
          method: 'POST',
          headers: { Authorization: `Bearer ${state.accessToken}`, 'Content-Type': 'application/json' },
          body: JSON.stringify({ requests })
        });
        if (!res.ok) throw new Error(`HTTP ${res.status}`);
        showToast('ปรับช่องใน Google Sheets เป็นจัตุรัส 24×24px แล้ว!');
      } catch (err) {
        showToast('ปรับขนาดไม่สำเร็จ: ' + err.message);
      }
    }

    function toggleAutoSync(val) {
      state.autoSync = val;
      const chk = document.getElementById('chkAutoSyncDesktop');
      if (chk) chk.checked = val;
      if (val && state.dirtyCells.size > 0) syncToSheets();
    }

    function scheduleAutoSync() {
      if (!state.autoSync) return;
      clearTimeout(state.autoSyncTimer);
      state.autoSyncTimer = setTimeout(() => {
        if (state.dirtyCells.size > 0) syncToSheets();
      }, 450);
    }

    function toggleAutoPull(val) {
      state.autoPull = val;
      const chk = document.getElementById('chkAutoPullDesktop');
      if (chk) chk.checked = val;
      clearInterval(state.autoPullTimer);
      if (val) {
        state.autoPullTimer = setInterval(() => {
          if (state.mode === 'sheets') pullFromSheets(false);
          else simulateFriendPaint();
        }, 8000);
      }
    }

    function simulateFriendPaint() {
      if (state.mode !== 'demo') { pullFromSheets(false); return; }
      const cr = 2 + Math.floor(Math.random() * Math.max(1, state.rows - 4));
      const cc = 2 + Math.floor(Math.random() * Math.max(1, state.cols - 4));
      const pts = [[0,0,'#fbbc04'],[-1,0,'#ea4335'],[1,0,'#ea4335'],[0,-1,'#ea4335'],[0,1,'#ea4335']];
      let n = 0;
      pts.forEach(([dr, dc, col]) => {
        const r = cr + dr, c = cc + dc, k = `${r},${c}`;
        if (r >= 0 && r < state.rows && c >= 0 && c < state.cols && !state.dirtyCells.has(k)) {
          state.grid[r][c] = col;
          state.lastSyncedGrid[r][c] = col;
          n++;
        }
      });
      if (n > 0) {
        extractSheetColors();
        scheduleRender();
        showToast(`👥 เพื่อนระบายสีเข้ามา ${n} ช่อง`);
      }
    }

    /* =========================================================================
       12. UTILITIES & BOOTSTRAP
       ========================================================================= */
    function showToast(msg) {
      const box = document.getElementById('toastBox');
      box.textContent = msg;
      box.classList.remove('hidden');
      clearTimeout(box._t);
      box._t = setTimeout(() => box.classList.add('hidden'), 2400);
    }

    function escapeHtml(s) {
      return String(s || '').replace(/[&<>"']/g, ch => ({ '&': '&amp;', '<': '&lt;', '>': '&gt;', '"': '&quot;', "'": '&#39;' }[ch]));
    }

    function escapeJs(s) {
      return String(s || '').replace(/\\/g, '\\\\').replace(/'/g, "\\'");
    }

    window.addEventListener('DOMContentLoaded', () => {
      renderColorRibbon();
      renderBrushRibbon();
      setTool('brush');
      loadDemoProject('cat');
    });
  </script>
</body>
</html>
