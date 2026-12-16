[index.html.html](https://github.com/user-attachments/files/36421457/index.html.html)
<!DOCTYPE html>
<html lang="ko">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>ARTERA · 금호건설 스마트 위험성평가 키오스크</title>
  <!-- Tailwind CSS CDN -->
  <script src="https://cdn.tailwindcss.com"></script>
  <!-- Google Fonts: Noto Sans KR & JetBrains Mono -->
  <link rel="preconnect" href="https://fonts.googleapis.com">
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
  <link href="https://fonts.googleapis.com/css2?family=JetBrains+Mono:wght@500;700&family=Noto+Sans+KR:wght@400;500;700;900&display=swap" rel="stylesheet">
  <!-- Font Awesome Icons -->
  <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.5.1/css/all.min.css">
  <!-- PDF.js (위험성평가서 PDF 텍스트 및 '상'등급 자동 추출용) -->
  <script src="https://cdnjs.cloudflare.com/ajax/libs/pdf.js/3.11.174/pdf.min.js"></script>
  <!-- html2canvas (50x80 결과지 PNG 이미지 저장용) -->
  <script src="https://cdnjs.cloudflare.com/ajax/libs/html2canvas/1.4.1/html2canvas.min.js"></script>

  <style>
    body {
      font-family: 'Noto Sans KR', sans-serif;
      background-color: #f4f6fa;
      user-select: none;
      -webkit-tap-highlight-color: transparent;
    }

    .font-mono-receipt {
      font-family: 'JetBrains Mono', 'Noto Sans KR', monospace;
    }

    /* 아테라(ARTERA) 공식 브랜드 컬러 (PANTONE 2766 C & PANTONE 2018 C) */
    :root {
      --artera-navy: #242A5C;
      --artera-navy-dark: #191E45;
      --artera-orange: #F47F3F;
      --artera-orange-hover: #E06A2B;
    }

    .artera-navy-gradient {
      background: linear-gradient(135deg, #191E45 0%, #242A5C 60%, #2F3673 100%);
    }
    .artera-orange-gradient {
      background: linear-gradient(135deg, #F47F3F 0%, #E06A2B 100%);
    }

    /* 인쇄(Print) 전용 스타일: 80mm 감열지 vs A4 용지 동적 전환 */
    @media print {
      body {
        background: #ffffff !important;
        margin: 0 !important;
        padding: 0 !important;
      }
      .no-print {
        display: none !important;
      }

      body.print-mode-thermal #a4-print-area {
        display: none !important;
      }
      body.print-mode-thermal #thermal-print-area {
        display: block !important;
        position: static !important;
        width: 72mm !important;
        max-width: 72mm !important;
        margin: 0 auto !important;
        padding: 2mm !important;
        box-shadow: none !important;
        border: none !important;
        background: #ffffff !important;
        color: #000000 !important;
      }

      body.print-mode-a4 #thermal-print-area {
        display: none !important;
      }
      body.print-mode-a4 #a4-print-area {
        display: block !important;
        position: static !important;
        width: 100% !important;
        max-width: 100% !important;
        margin: 0 !important;
        padding: 4mm 6mm !important;
        box-shadow: none !important;
        border: none !important;
        background: #ffffff !important;
        color: #000000 !important;
        page-break-inside: avoid !important;
        break-inside: avoid !important;
        -webkit-print-color-adjust: exact !important;
        print-color-adjust: exact !important;
      }
    }

    @page {
      size: A4 portrait;
      margin: 6mm;
    }

    .touch-btn {
      transition: transform 0.12s cubic-bezier(0.22, 1, 0.36, 1), background-color 0.15s ease, box-shadow 0.15s ease;
    }
    .touch-btn:active {
      transform: scale(0.97);
    }

    ::-webkit-scrollbar {
      width: 8px;
      height: 8px;
    }
    ::-webkit-scrollbar-thumb {
      background: #94a3b8;
      border-radius: 9999px;
    }
  </style>
</head>
<body class="print-mode-thermal min-h-screen flex flex-col text-slate-900">

  <!-- 알림 토스트 컨테이너 -->
  <div id="toast-container" class="fixed top-20 left-1/2 -translate-x-1/2 z-50 flex flex-col gap-2 pointer-events-none w-11/12 max-w-md no-print"></div>

  <!-- =========================================================
       관리자 비밀번호 인증 전용 모달 (커스텀 UI)
       ========================================================= -->
  <div id="admin-auth-modal" class="hidden fixed inset-0 z-50 bg-[#191E45]/80 backdrop-blur-sm flex items-center justify-center p-4 no-print">
    <div class="bg-white rounded-3xl max-w-md w-full p-6 sm:p-7 shadow-2xl border-2 border-[#242A5C] space-y-5">
      <div class="flex items-center gap-3.5">
        <div class="w-12 h-12 rounded-2xl artera-navy-gradient text-[#F47F3F] flex items-center justify-center text-xl shadow-md shrink-0">
          <i class="fa-solid fa-lock"></i>
        </div>
        <div>
          <span class="text-[11px] font-black text-[#F47F3F] uppercase tracking-wider">ARTERA SAFETY ADMIN</span>
          <h3 class="text-lg font-black text-[#242A5C]">관리자 편집 모드 인증</h3>
        </div>
      </div>
      <p class="text-xs sm:text-sm text-slate-600">
        공종·세부작업 편집 및 PDF 업로드를 위해 관리자 비밀번호를 입력해 주세요. <span class="text-slate-400">(초기값: 0000)</span>
      </p>
      <div>
        <input type="password" id="admin-auth-input" maxlength="20" placeholder="비밀번호 입력"
          onkeydown="if(event.key==='Enter') submitAdminAuth()"
          class="w-full px-4 py-3.5 rounded-2xl border-2 border-slate-300 focus:border-[#F47F3F] outline-none text-center text-lg font-black tracking-widest text-[#242A5C] bg-slate-50">
      </div>
      <div class="flex gap-2.5">
        <button type="button" onclick="closeAdminAuthModal()" class="touch-btn flex-1 py-3 rounded-xl bg-slate-100 hover:bg-slate-200 text-slate-700 font-bold text-sm">
          취소
        </button>
        <button type="button" onclick="submitAdminAuth()" class="touch-btn flex-1 py-3 rounded-xl artera-orange-gradient hover:opacity-95 text-white font-black text-sm shadow-md">
          확인 및 입장
        </button>
      </div>
    </div>
  </div>

  <!-- =========================================================
       1. 키오스크 상단 헤더 (아테라 ARTERA & 금호건설 + 공식 브랜드 컬러)
       ========================================================= -->
  <header class="artera-navy-gradient text-white shadow-xl border-b-4 border-[#F47F3F] sticky top-0 z-30 no-print">
    <div class="max-w-7xl mx-auto px-3 sm:px-5 py-3 flex flex-wrap items-center justify-between gap-2.5">
      <!-- 좌측: 아테라(ARTERA) 공식 로고 배지 + 금호건설 + 현장명 -->
      <div class="flex items-center gap-3">
        <div class="bg-white px-3.5 py-2 rounded-2xl shadow-lg flex items-center gap-2.5 shrink-0 border border-slate-200">
          <svg width="78" height="36" viewBox="0 0 180 84" fill="none" xmlns="http://www.w3.org/2000/svg" aria-label="ARTERA 아테라 로고">
            <path d="M84 6H96L122 33V48H103L90 34L77 48H58V33L84 6Z" fill="#242A5C"/>
            <text x="90" y="76" text-anchor="middle" fill="#242A5C" font-family="'Noto Sans KR', sans-serif" font-weight="900" font-size="25" letter-spacing="3.2">ARTERA</text>
          </svg>
          <div class="h-7 w-[1.5px] bg-slate-200 hidden sm:block"></div>
          <svg class="hidden sm:block" width="84" height="24" viewBox="0 0 228 64" fill="none" xmlns="http://www.w3.org/2000/svg" aria-label="금호건설 로고">
            <text x="6" y="47" fill="#3B464E" font-family="'Noto Sans KR', sans-serif" font-weight="900" font-size="33" letter-spacing="3.5">금호건설</text>
            <path d="M188 18.5L211 9.5C214.2 8.2 217.2 11.2 215.9 14.4L206.8 37.5C205.5 40.8 200.9 40.9 199.4 37.7L197.8 34.2C197.2 32.9 197.4 31.3 198.2 30.1L204.2 20.6L194.6 26.5C193.4 27.3 191.8 27.4 190.5 26.8L187.4 25.3C184.2 23.8 184.6 19.8 188 18.5Z" fill="#E31823"/>
          </svg>
        </div>

        <div>
          <div class="flex items-center gap-2">
            <span class="px-2 py-0.5 rounded-md bg-[#F47F3F] text-white text-[10px] sm:text-[11px] font-black tracking-wider shadow-sm">
              ARTERA SAFETY
            </span>
            <span id="header-site-name" class="text-xs sm:text-sm font-black text-[#F47F3F] tracking-wide">
              금호건설 시흥거모 A-6BL
            </span>
          </div>
          <h1 id="ui-header-title" class="text-base sm:text-xl font-black tracking-tight text-white mt-0.5">
            오늘의 작업 위험성평가 키오스크
          </h1>
        </div>
      </div>

      <!-- 우측: 다국어 선택 버튼 + 실시간 시계 + 관리자 편집 -->
      <div class="flex items-center gap-2 sm:gap-3 ml-auto">
        <div class="flex items-center bg-[#191E45]/90 p-1 rounded-xl border border-white/15" role="group" aria-label="언어 선택">
          <button type="button" onclick="setLanguage('ko')" id="lang-btn-ko" class="lang-btn px-2.5 py-1.5 rounded-lg text-xs font-black bg-[#F47F3F] text-white shadow transition">
            한국어
          </button>
          <button type="button" onclick="setLanguage('zh')" id="lang-btn-zh" class="lang-btn px-2.5 py-1.5 rounded-lg text-xs font-bold text-slate-300 hover:text-white transition">
            中文
          </button>
          <button type="button" onclick="setLanguage('vi')" id="lang-btn-vi" class="lang-btn px-2.5 py-1.5 rounded-lg text-xs font-bold text-slate-300 hover:text-white transition">
            Tiếng Việt
          </button>
          <button type="button" onclick="setLanguage('ru')" id="lang-btn-ru" class="lang-btn px-2.5 py-1.5 rounded-lg text-xs font-bold text-slate-300 hover:text-white transition">
            Русский
          </button>
        </div>

        <div class="hidden xl:block text-right bg-[#191E45]/90 px-3.5 py-1.5 rounded-xl border border-white/15">
          <div id="live-date" class="text-[11px] text-indigo-200 font-medium">2026년 12월 16일</div>
          <div id="live-time" class="text-base font-black text-[#F47F3F] font-mono-receipt">08:00:00</div>
        </div>

        <button type="button" onclick="openAdminModal()" class="touch-btn flex items-center gap-1.5 bg-white/10 hover:bg-white/20 text-white px-3.5 py-2.5 rounded-xl border border-white/20 text-xs sm:text-sm font-bold shadow">
          <i class="fa-solid fa-sliders text-[#F47F3F]"></i>
          <span id="ui-admin-btn">관리자 편집</span>
        </button>
      </div>
    </div>
  </header>

  <!-- =========================================================
       2. 단계 표시바 (Step Indicator - ARTERA Navy & Orange)
       ========================================================= -->
  <div class="bg-white border-b border-slate-200 shadow-sm no-print">
    <div class="max-w-7xl mx-auto px-4 py-3 flex items-center justify-between gap-2 overflow-x-auto">
      <div class="flex items-center gap-2 sm:gap-4 min-w-max">
        <button type="button" onclick="goToStep(1)" id="step-pill-1" class="flex items-center gap-2 px-4 py-2 rounded-full font-bold text-sm bg-[#242A5C] text-white shadow">
          <span class="w-6 h-6 rounded-full bg-[#F47F3F] text-white flex items-center justify-center text-xs font-black">1</span>
          <span id="ui-step-1">공종 선택</span>
        </button>
        <i class="fa-solid fa-chevron-right text-slate-400 text-xs"></i>
        <button type="button" onclick="goToStep(2)" id="step-pill-2" class="flex items-center gap-2 px-4 py-2 rounded-full font-bold text-sm bg-slate-100 text-slate-400 cursor-not-allowed" disabled>
          <span class="w-6 h-6 rounded-full bg-slate-300 text-slate-700 flex items-center justify-center text-xs font-black">2</span>
          <span id="ui-step-2">세부 작업 · 구역</span>
        </button>
        <i class="fa-solid fa-chevron-right text-slate-400 text-xs"></i>
        <button type="button" onclick="goToStep(3)" id="step-pill-3" class="flex items-center gap-2 px-4 py-2 rounded-full font-bold text-sm bg-slate-100 text-slate-400 cursor-not-allowed" disabled>
          <span class="w-6 h-6 rounded-full bg-slate-300 text-slate-700 flex items-center justify-center text-xs font-black">3</span>
          <span id="ui-step-3">안내지 확인 · 출력</span>
        </button>
      </div>

      <button type="button" onclick="resetKiosk()" class="touch-btn text-xs sm:text-sm font-bold text-[#242A5C] hover:bg-[#F47F3F]/10 hover:text-[#F47F3F] bg-slate-100 px-3.5 py-2 rounded-xl border border-slate-200 flex items-center gap-1.5 shrink-0">
        <i class="fa-solid fa-rotate-left"></i>
        <span id="ui-reset-btn">처음으로</span>
      </button>
    </div>
  </div>

  <!-- =========================================================
       3. 메인 키오스크 터치 영역
       ========================================================= -->
  <main class="flex-1 max-w-7xl w-full mx-auto p-4 sm:p-6">

    <!-- STEP 1: 공종 선택 -->
    <section id="view-step-1" class="space-y-5">
      <div class="artera-navy-gradient text-white rounded-3xl p-5 sm:p-6 shadow-lg flex flex-col sm:flex-row sm:items-center justify-between gap-4 border-l-8 border-[#F47F3F]">
        <div>
          <h2 id="ui-s1-title" class="text-xl sm:text-2xl font-black text-white">
            1단계: 오늘 작업할 <span class="text-[#F47F3F]">공종</span>을 터치해 주세요
          </h2>
          <p id="ui-s1-desc" class="text-indigo-100 text-sm sm:text-base mt-1">
            본인이 투입되는 공종 버튼을 누르면 세부 작업 및 핵심 위험요인을 바로 확인할 수 있습니다.
          </p>
        </div>
        <div class="bg-[#F47F3F]/20 px-4 py-2.5 rounded-2xl border border-[#F47F3F]/60 text-xs sm:text-sm text-[#F47F3F] font-black shrink-0">
          <i class="fa-solid fa-hand-pointer mr-1.5"></i> <span id="ui-s1-badge">큰 버튼을 터치하세요</span>
        </div>
      </div>

      <div id="trade-grid" class="grid grid-cols-2 md:grid-cols-3 lg:grid-cols-4 gap-4 sm:gap-5"></div>
    </section>

    <!-- STEP 2: 세부 작업 및 작업 구역 선택 -->
    <section id="view-step-2" class="hidden space-y-6">
      <div class="flex flex-wrap items-center justify-between gap-3 bg-white p-4 sm:p-5 rounded-3xl border border-slate-200 shadow-sm">
        <div class="flex items-center gap-3">
          <button type="button" onclick="goToStep(1)" class="touch-btn w-12 h-12 rounded-2xl bg-[#242A5C] hover:bg-[#191E45] flex items-center justify-center text-white text-lg font-bold shadow">
            <i class="fa-solid fa-arrow-left"></i>
          </button>
          <div>
            <span id="ui-s2-selected-label" class="text-xs font-black text-[#F47F3F] uppercase tracking-wider">선택한 공종</span>
            <h2 id="selected-trade-title" class="text-xl sm:text-2xl font-black text-[#242A5C]">파일 항타 작업</h2>
          </div>
        </div>
        <span id="ui-s2-guide" class="text-sm font-black bg-[#F47F3F]/10 text-[#E06A2B] border border-[#F47F3F]/40 px-4 py-2 rounded-2xl">
          2단계: 세부 작업과 작업 위치를 선택하세요
        </span>
      </div>

      <div class="grid grid-cols-1 lg:grid-cols-12 gap-6">
        <div class="lg:col-span-7 bg-white p-5 rounded-3xl border border-slate-200 shadow-sm space-y-4">
          <h3 id="ui-s2-task-header" class="text-lg font-black text-[#242A5C] flex items-center gap-2">
            <span class="w-7 h-7 rounded-xl bg-[#F47F3F] text-white text-sm flex items-center justify-center shadow-sm">A</span>
            <span>오늘 수행할 세부 작업 선택 (필수)</span>
          </h3>
          <div id="task-list" class="grid grid-cols-1 gap-3"></div>
        </div>

        <div class="lg:col-span-5 bg-white p-5 rounded-3xl border border-slate-200 shadow-sm space-y-5">
          <h3 id="ui-s2-loc-header" class="text-lg font-black text-[#242A5C] flex items-center gap-2">
            <span class="w-7 h-7 rounded-xl bg-[#242A5C] text-[#F47F3F] text-sm flex items-center justify-center shadow-sm">B</span>
            <span>작업 구역(동 / 층수) 선택</span>
          </h3>

          <div>
            <label id="ui-s2-bldg-label" class="block text-xs font-bold text-slate-500 mb-2">작업 구역 / 동 선택</label>
            <div id="building-grid" class="grid grid-cols-3 gap-2"></div>
          </div>

          <div>
            <label id="ui-s2-floor-label" class="block text-xs font-bold text-slate-500 mb-2">층수 / 구간 선택</label>
            <div id="floor-grid" class="grid grid-cols-3 gap-2"></div>
          </div>

          <div class="pt-2">
            <button type="button" onclick="proceedToPreview()" id="btn-to-preview" disabled class="touch-btn w-full py-4 rounded-2xl font-black text-lg bg-slate-300 text-slate-500 cursor-not-allowed shadow-md flex items-center justify-center gap-2">
              <span id="ui-s2-next-btn">위험성평가 안내지 생성하기</span>
              <i class="fa-solid fa-arrow-right"></i>
            </button>
          </div>
        </div>
      </div>
    </section>

    <!-- STEP 3: 안내지 확인 및 80mm 감열지 / A4 용지 출력 -->
    <section id="view-step-3" class="hidden space-y-6">
      <div class="flex flex-wrap items-center justify-between gap-3 bg-white p-4 sm:p-5 rounded-3xl border border-slate-200 shadow-sm no-print">
        <div class="flex items-center gap-3">
          <button type="button" onclick="goToStep(2)" class="touch-btn w-12 h-12 rounded-2xl bg-[#242A5C] hover:bg-[#191E45] flex items-center justify-center text-white text-lg font-bold shadow">
            <i class="fa-solid fa-arrow-left"></i>
          </button>
          <div>
            <span id="ui-s3-badge" class="text-xs font-black text-[#F47F3F]">출력 준비 완료 (자국어 번역 반영)</span>
            <h2 id="ui-s3-title" class="text-xl sm:text-2xl font-black text-[#242A5C]">금일 작업 위험성평가 안내지 확인 및 인쇄</h2>
          </div>
        </div>

        <div class="flex flex-wrap items-center gap-2.5">
          <div class="flex bg-slate-100 p-1 rounded-2xl border border-slate-300">
            <button type="button" onclick="setPaperFormat('thermal')" id="fmt-btn-thermal" class="px-3.5 py-2 rounded-xl text-xs sm:text-sm font-black bg-[#242A5C] text-[#F47F3F] shadow transition">
              <i class="fa-solid fa-receipt mr-1"></i> <span id="ui-fmt-thermal">80mm 감열지</span>
            </button>
          <button type="button" onclick="saveResultAs50x80Image()" class="touch-btn px-5 py-3 rounded-2xl font-black text-sm sm:text-base bg-[#242A5C] hover:bg-[#191E45] text-[#F47F3F] border-2 border-[#F47F3F] shadow-lg flex items-center gap-2">
            <i class="fa-solid fa-image"></i>
            <span id="ui-save-img-btn">50×80 결과지 저장</span>
          </button>

          <button type="button" onclick="printCurrentFormat()" class="touch-btn px-6 py-3 rounded-2xl font-black text-base sm:text-lg artera-orange-gradient hover:opacity-95 text-white shadow-lg flex items-center gap-2">
            <i class="fa-solid fa-print"></i>
            <span id="ui-print-btn">안내지 출력하기</span>
          </button>
        </div>
      </div>

      <div class="grid grid-cols-1 lg:grid-cols-12 gap-6 items-start">
        <div class="lg:col-span-5 space-y-4 no-print">
          <div class="artera-navy-gradient text-white p-5 rounded-3xl shadow-md space-y-3 border-t-4 border-[#F47F3F]">
            <div class="flex items-center gap-2 text-[#F47F3F] font-black text-lg">
              <i class="fa-solid fa-circle-info"></i>
              <span id="ui-guide-title">출력 및 작업 전 준수 안내</span>
            </div>
            <ul id="ui-guide-list" class="space-y-2.5 text-sm text-indigo-100 leading-relaxed">
              <li class="flex items-start gap-2">
                <span class="text-[#F47F3F] font-black">1.</span>
                <span>상단에서 <strong>[80mm 감열지]</strong> 또는 <strong>[A4 용지]</strong>를 선택한 뒤 <strong>[안내지 출력하기]</strong>를 누르세요.</span>
              </li>
              <li class="flex items-start gap-2">
                <span class="text-[#F47F3F] font-black">2.</span>
                <span>출력된 안내지는 <strong>TBM(작업 전 안전점검회의)</strong> 시 지참하여 내용을 확인합니다.</span>
              </li>
              <li class="flex items-start gap-2">
                <span class="text-[#F47F3F] font-black">3.</span>
                <span>하단 <strong>시흥거모A6 (작업중지) QR코드</strong>로 위험 발견 시 즉시 신고 가능합니다.</span>
              </li>
            </ul>
          </div>

          <div class="bg-[#F47F3F]/10 border-2 border-[#F47F3F]/50 p-5 rounded-3xl space-y-2">
            <div class="font-black text-[#242A5C] flex items-center gap-2">
              <i class="fa-solid fa-shield-halved text-[#F47F3F]"></i>
              <span id="ui-card-selected-title">현재 선택된 작업 요약</span>
            </div>
            <p class="text-sm text-slate-800"><strong id="ui-sum-trade-lbl" class="text-[#242A5C]">공종:</strong> <span id="summary-trade">-</span></p>
            <p class="text-sm text-slate-800"><strong id="ui-sum-task-lbl" class="text-[#242A5C]">작업:</strong> <span id="summary-task">-</span></p>
            <p class="text-sm text-slate-800"><strong id="ui-sum-loc-lbl" class="text-[#242A5C]">위치:</strong> <span id="summary-location">-</span></p>
          </div>
        </div>

        <!-- 우측 실제 출력물 미리보기 (80mm / A4) -->
        <div class="lg:col-span-7 flex flex-col items-center">
          <div id="preview-format-caption" class="text-xs font-bold text-slate-500 mb-2 no-print">
            실제 인쇄 미리보기 (80mm 감열 영수증 규격)
          </div>

          <!-- [양식 A] 80mm 감열 영수증 출력 영역 -->
          <div id="thermal-print-area" class="w-full max-w-[340px] bg-white border-2 border-slate-800 shadow-2xl p-4 text-black font-mono-receipt text-[12px] leading-snug">
            <div class="text-center border-b-2 border-black pb-2.5 mb-2.5">
              <div class="inline-flex items-center justify-center mb-1">
                <svg width="110" height="28" viewBox="0 0 228 64" fill="none" xmlns="http://www.w3.org/2000/svg">
                  <text x="8" y="47" fill="#3B464E" font-family="'Noto Sans KR', sans-serif" font-weight="900" font-size="33" letter-spacing="3.5">금호건설</text>
                  <path d="M188 18.5L211 9.5C214.2 8.2 217.2 11.2 215.9 14.4L206.8 37.5C205.5 40.8 200.9 40.9 199.4 37.7L197.8 34.2C197.2 32.9 197.4 31.3 198.2 30.1L204.2 20.6L194.6 26.5C193.4 27.3 191.8 27.4 190.5 26.8L187.4 25.3C184.2 23.8 184.6 19.8 188 18.5Z" fill="#E31823"/>
                </svg>
              </div>
              <div id="rcpt-site-name" class="font-bold text-[12px] text-slate-800">금호건설 시흥거모 A-6BL</div>
              <div id="rcpt-doc-title" class="font-black text-[15px] tracking-tight mt-1 bg-black text-white py-1 px-1">
                [금일 작업 위험성평가 안내지]
              </div>
              <div id="rcpt-datetime" class="text-[11px] font-bold mt-1.5">2026-12-16 08:00</div>
            </div>

            <div class="border-b border-dashed border-black pb-2 mb-2 space-y-1 text-[11.5px]">
              <div class="flex justify-between gap-2">
                <span id="rcpt-lbl-trade" class="font-bold shrink-0">■ 공종:</span>
                <span id="rcpt-trade" class="font-black text-right">-</span>
              </div>
              <div class="flex justify-between gap-2">
                <span id="rcpt-lbl-loc" class="font-bold shrink-0">■ 작업위치:</span>
                <span id="rcpt-location" class="font-black text-right">-</span>
              </div>
              <div>
                <span id="rcpt-lbl-task" class="font-bold">■ 세부작업:</span>
                <div id="rcpt-task" class="font-black text-[12.5px] mt-0.5 pl-2">-</div>
              </div>
            </div>

            <div class="border-b border-dashed border-black pb-2 mb-2">
              <div id="rcpt-lbl-hazard" class="font-black text-[12px] bg-slate-200 px-1.5 py-0.5 mb-1.5">
                [중점 유해·위험요인 TOP 3]
              </div>
              <ul id="rcpt-hazards" class="space-y-1.5 text-[11.5px] pl-1 font-bold"></ul>
            </div>

            <div class="border-b border-dashed border-black pb-2 mb-2">
              <div id="rcpt-lbl-measure" class="font-black text-[12px] bg-slate-200 px-1.5 py-0.5 mb-1.5">
                [작업 전 필수 안전조치]
              </div>
              <ul id="rcpt-measures" class="space-y-1.5 text-[11px] pl-1"></ul>
            </div>

            <div class="border-b border-dashed border-black pb-2 mb-2">
              <div id="rcpt-lbl-ppe" class="font-black text-[12px] mb-1">[필수 착용 개인보호구]</div>
              <div id="rcpt-ppe" class="font-black text-[11.5px] border border-black p-1.5 text-center">-</div>
            </div>

            <div id="rcpt-highrisk-box" class="hidden border-b border-dashed border-black pb-2 mb-2">
              <div id="rcpt-lbl-highrisk" class="font-black text-[11.5px] bg-black text-white px-1.5 py-0.5 mb-1">
                [참고] 세부작업 상(上)등급 중점 위험요인
              </div>
              <ul id="rcpt-highrisk-list" class="space-y-1 text-[10.5px] pl-1"></ul>
            </div>

            <div class="border-b-2 border-black pb-2 mb-2.5 space-y-1.5 text-[11px]">
              <div class="flex items-center justify-between">
                <span id="rcpt-lbl-tbm" class="font-bold">□ 작업 전 TBM 교육 참석 확인</span>
                <span>[ &nbsp; ]</span>
              </div>
              <div class="flex items-center justify-between pt-1">
                <span id="rcpt-lbl-worker" class="font-bold">작업자 성명: _______________</span>
                <span id="rcpt-lbl-sign" class="font-bold">(서명)</span>
              </div>
            </div>

            <div class="text-center space-y-1.5 pt-0.5">
              <div id="rcpt-slogan" class="font-black text-[11px] leading-tight">
                위험 발견 시 즉시 작업중지! 내 안전은 내가 지킨다!
              </div>
              <div class="flex flex-col items-center justify-center pt-1">
                <div class="p-1.5 border-2 border-black bg-white inline-block">
                  <img id="rcpt-qr-img" alt="시흥거모A6 작업중지 QR" class="w-24 h-24 object-contain">
                </div>
                <div id="rcpt-qr-label" class="font-black text-[11.5px] mt-1 tracking-tight">
                  시흥거모A6 (작업중지)
                </div>
                <div id="rcpt-qr-sub" class="text-[10px] text-slate-700">
                  위험상황 발생 시 QR 스캔 후 즉시 신고
                </div>
              </div>
            </div>
          </div>

          <!-- [양식 B] A4 용지 출력 영역 (A4 한 장 고정 최적화) -->
          <div id="a4-print-area" class="hidden w-full max-w-[680px] bg-white border border-slate-300 shadow-2xl p-5 text-black text-[11px] leading-snug">
            <div class="flex items-center justify-between border-b-2 border-black pb-2 mb-2.5">
              <div>
                <div class="mb-0.5">
                  <svg width="96" height="24" viewBox="0 0 228 64" fill="none" xmlns="http://www.w3.org/2000/svg">
                    <text x="8" y="47" fill="#3B464E" font-family="'Noto Sans KR', sans-serif" font-weight="900" font-size="33" letter-spacing="3.5">금호건설</text>
                    <path d="M188 18.5L211 9.5C214.2 8.2 217.2 11.2 215.9 14.4L206.8 37.5C205.5 40.8 200.9 40.9 199.4 37.7L197.8 34.2C197.2 32.9 197.4 31.3 198.2 30.1L204.2 20.6L194.6 26.5C193.4 27.3 191.8 27.4 190.5 26.8L187.4 25.3C184.2 23.8 184.6 19.8 188 18.5Z" fill="#E31823"/>
                  </svg>
                </div>
                <div id="a4-site-name" class="font-bold text-[11px] text-slate-700">금호건설 시흥거모 A-6BL</div>
                <h2 id="a4-doc-title" class="text-lg font-black tracking-tight mt-0.5 leading-tight">금일 작업 위험성평가 안내지 (TBM 휴대용)</h2>
              </div>
              <div class="text-right text-[10.5px] space-y-0.5">
                <div id="a4-datetime" class="font-bold">2026-12-16 08:00</div>
                <div id="a4-lang-badge" class="inline-block px-2 py-0.5 bg-slate-900 text-white font-bold rounded text-[10px]">언어: 한국어</div>
              </div>
            </div>

            <table class="w-full border border-black border-collapse mb-2.5 text-[11px]">
              <tbody>
                <tr class="border-b border-black">
                  <th id="a4-lbl-trade" class="w-24 bg-slate-100 font-black p-1.5 text-left border-r border-black">공종</th>
                  <td id="a4-trade" class="p-1.5 font-black border-r border-black">-</td>
                  <th id="a4-lbl-loc" class="w-24 bg-slate-100 font-black p-1.5 text-left border-r border-black">작업 위치</th>
                  <td id="a4-location" class="p-1.5 font-black">-</td>
                </tr>
                <tr>
                  <th id="a4-lbl-task" class="bg-slate-100 font-black p-1.5 text-left border-r border-black">세부 작업</th>
                  <td id="a4-task" colspan="3" class="p-1.5 font-black text-[12px]">-</td>
                </tr>
              </tbody>
            </table>

            <div class="mb-2.5">
              <div id="a4-lbl-table-head" class="font-black text-[11.5px] mb-1">1. 중점 유해·위험요인 및 필수 안전조치</div>
              <table class="w-full border border-black border-collapse text-[10.5px]">
                <thead>
                  <tr class="bg-slate-900 text-white">
                    <th class="w-8 p-1.5 border-r border-slate-700 text-center">No</th>
                    <th id="a4-th-hazard" class="w-1/2 p-1.5 border-r border-slate-700 text-left">유해·위험요인</th>
                    <th id="a4-th-measure" class="p-1.5 text-left">작업 전 필수 안전조치</th>
                  </tr>
                </thead>
                <tbody id="a4-table-body"></tbody>
              </table>
            </div>

            <div class="mb-2.5 border border-black p-2 bg-slate-50">
              <span id="a4-lbl-ppe" class="font-black text-[11px] mr-2">2. 필수 착용 개인보호구:</span>
              <span id="a4-ppe" class="font-black text-[11px]">-</span>
            </div>

            <div id="a4-highrisk-box" class="hidden mb-2.5 border border-black p-2">
              <div id="a4-lbl-highrisk" class="font-black text-[11px] mb-1">[참고] 선택 세부작업 상(上)등급 중점 위험요인</div>
              <ul id="a4-highrisk-list" class="list-disc pl-4 space-y-0.5 text-[10px] leading-snug"></ul>
            </div>

            <div class="border-t-2 border-black pt-2.5 flex items-center justify-between gap-3">
              <div class="space-y-1.5 flex-1">
                <div id="a4-slogan" class="font-black text-[11.5px]">위험 발견 시 즉시 작업중지! 내 안전은 내가 지킨다!</div>
                <div class="text-[10.5px] text-slate-700 space-y-1">
                  <div id="a4-lbl-tbm">□ 본인은 작업 전 TBM 교육에 참석하여 위 위험요인과 안전대책을 숙지하였습니다.</div>
                  <div id="a4-lbl-sign" class="font-bold pt-0.5">확인일자: 2026년 ____월 ____일 &nbsp;&nbsp;/&nbsp;&nbsp; 작업자 성명: ______________ (서명)</div>
                </div>
              </div>

              <div class="text-center shrink-0 border border-black p-1.5 bg-white">
                <img id="a4-qr-img" alt="시흥거모A6 작업중지 QR" class="w-16 h-16 mx-auto object-contain">
                <div id="a4-qr-label" class="font-black text-[9.5px] mt-0.5">시흥거모A6 (작업중지)</div>
              </div>
            </div>
          </div>
        </div>
      </div>
    </section>

  </main>

  <!-- =========================================================
       4. 관리자 데이터 편집 및 PDF 업로드 모달 (ARTERA Navy & Orange)
       ========================================================= -->
  <div id="admin-modal" class="hidden fixed inset-0 z-50 bg-[#191E45]/80 backdrop-blur-sm flex items-center justify-center p-3 sm:p-5 overflow-y-auto no-print">
    <div class="bg-slate-100 rounded-3xl max-w-5xl w-full max-h-[92vh] flex flex-col shadow-2xl overflow-hidden border border-slate-300">
      <div class="artera-navy-gradient text-white px-5 py-4 flex items-center justify-between border-b-4 border-[#F47F3F]">
        <div class="flex items-center gap-3">
          <div class="w-10 h-10 rounded-xl artera-orange-gradient text-white flex items-center justify-center font-black shadow">
            <i class="fa-solid fa-file-shield"></i>
          </div>
          <div>
            <h3 class="text-lg font-black">ARTERA · 금호건설 시흥거모 A-6BL 관리자 설정</h3>
            <p class="text-xs text-indigo-200">PDF 상등급 추출 · 근로자 의견청취 업로드 · 공종 관리 · 비밀번호 변경</p>
          </div>
        </div>
        <button type="button" onclick="closeAdminModal()" class="touch-btn px-4 py-2 rounded-xl bg-white/15 hover:bg-white/25 text-white text-sm font-bold">
          닫기 <i class="fa-solid fa-xmark ml-1"></i>
        </button>
      </div>

      <!-- 관리자 탭 메뉴 -->
      <div class="bg-white border-b border-slate-200 px-4 pt-3 flex gap-2 overflow-x-auto shrink-0">
        <button type="button" onclick="switchAdminTab('pdf')" id="admin-tab-btn-pdf" class="admin-tab-btn px-4 py-2.5 rounded-t-xl font-black text-xs sm:text-sm bg-slate-100 text-[#F47F3F] border-t-2 border-x border-slate-200">
          <i class="fa-solid fa-file-pdf mr-1.5"></i>1. PDF 업로드 (상등급 추출)
        </button>
        <button type="button" onclick="switchAdminTab('opinion')" id="admin-tab-btn-opinion" class="admin-tab-btn px-4 py-2.5 rounded-t-xl font-bold text-xs sm:text-sm text-slate-600 hover:text-[#242A5C]">
          <i class="fa-solid fa-comments mr-1.5"></i>2. 근로자 의견청취 JSON 업로드
        </button>
        <button type="button" onclick="switchAdminTab('trades')" id="admin-tab-btn-trades" class="admin-tab-btn px-4 py-2.5 rounded-t-xl font-bold text-xs sm:text-sm text-slate-600 hover:text-[#242A5C]">
          <i class="fa-solid fa-layer-group mr-1.5"></i>3. 공종 및 상등급 참고 관리
        </button>
        <button type="button" onclick="switchAdminTab('tasks')" id="admin-tab-btn-tasks" class="admin-tab-btn px-4 py-2.5 rounded-t-xl font-bold text-xs sm:text-sm text-slate-600 hover:text-[#242A5C]">
          <i class="fa-solid fa-list-check mr-1.5"></i>4. 세부 작업 관리
        </button>
        <button type="button" onclick="switchAdminTab('site')" id="admin-tab-btn-site" class="admin-tab-btn px-4 py-2.5 rounded-t-xl font-bold text-xs sm:text-sm text-slate-600 hover:text-[#242A5C]">
          <i class="fa-solid fa-qrcode mr-1.5"></i>5. 현장·QR·비밀번호·백업
        </button>
      </div>

      <!-- 탭 본문 영역 -->
      <div class="p-5 overflow-y-auto flex-1 space-y-5">

        <!-- [TAB 1] 위험성평가 PDF 업로드 및 '상(上)' 등급 세부작업별 분리 추출 -->
        <div id="admin-tab-pdf" class="space-y-4">
          <div class="bg-white p-6 rounded-2xl border-2 border-dashed border-[#242A5C]/40 text-center space-y-3">
            <div class="w-14 h-14 rounded-2xl bg-[#F47F3F]/15 text-[#F47F3F] mx-auto flex items-center justify-center text-2xl">
              <i class="fa-solid fa-file-pdf"></i>
            </div>
            <h4 class="font-black text-[#242A5C] text-base sm:text-lg">위험성평가서 PDF 업로드 (세부작업별 상(上)등급 자동 분리 추출)</h4>
            <p class="text-xs sm:text-sm text-slate-600 max-w-2xl mx-auto">
              PDF 파일을 올리면 문서 내 위험등급 <strong>'상(上)'</strong> 항목만 선별하여 선택한 <strong>공종의 세부작업별로 분리 반영</strong>(또는 새 세부작업 자동 생성)합니다.
            </p>
            <div class="flex flex-wrap items-center justify-center gap-3 pt-2">
              <label class="touch-btn cursor-pointer artera-orange-gradient hover:opacity-95 text-white font-black text-sm px-5 py-3 rounded-xl shadow flex items-center gap-2">
                <i class="fa-solid fa-cloud-arrow-up"></i>
                <span>위험성평가 PDF 선택 (.pdf)</span>
                <input type="file" id="pdf-file-input" accept=".pdf" onchange="handlePdfUpload(event)" class="hidden">
              </label>
              <button type="button" onclick="loadSamplePdfExtraction()" class="touch-btn bg-[#242A5C] hover:bg-[#191E45] text-white font-bold text-sm px-4 py-3 rounded-xl">
                <i class="fa-solid fa-wand-magic-sparkles mr-1 text-[#F47F3F]"></i> 전 공종 상등급 추출 테스트
              </button>
            </div>
            <div id="pdf-parse-status" class="text-xs font-bold text-slate-500 pt-1"></div>
          </div>

          <!-- 추출된 상등급 항목 검수 및 공종·세부작업 매칭 표 -->
          <div id="pdf-review-box" class="hidden bg-amber-50 border border-amber-300 p-5 rounded-2xl space-y-3">
            <div class="flex flex-wrap items-center justify-between gap-2">
              <div>
                <h5 class="font-black text-[#242A5C] text-sm sm:text-base">
                  <i class="fa-solid fa-filter text-[#F47F3F] mr-1"></i>
                  추출된 위험성평가 항목 (<span id="pdf-extracted-count">0</span>건)
                  <span class="ml-2 px-2 py-0.5 text-[11px] bg-[#242A5C] text-[#F47F3F] rounded">세부작업별 분리 반영</span>
                </h5>
                <p class="text-xs text-slate-600">대상 공종과 세부작업(기존 세부작업 또는 새 세부작업 자동 생성)을 확인한 후 반영 버튼을 누르세요.</p>
              </div>
              <div class="flex flex-wrap items-center gap-2">
                <button type="button" onclick="toggleShowAllExtracted()" id="btn-toggle-all-pdf" class="px-3 py-2 rounded-xl bg-white border border-slate-300 text-xs font-bold text-slate-700 hover:bg-slate-100">
                  현재: 상(上)등급만 표시 중
                </button>
                <select id="pdf-apply-mode" class="px-3 py-2 rounded-xl border border-slate-300 bg-white text-xs font-bold">
                  <option value="append">기존 상등급 목록에 추가</option>
                  <option value="replace">해당 세부작업 상등급 덮어쓰기</option>
                </select>
                <button type="button" onclick="applyPdfExtractedData()" class="touch-btn artera-navy-gradient text-[#F47F3F] font-black text-xs sm:text-sm px-4 py-2.5 rounded-xl shadow">
                  <i class="fa-solid fa-check-double mr-1"></i> 세부작업별 상등급 반영
                </button>
              </div>
            </div>

            <div class="overflow-x-auto bg-white rounded-xl border border-amber-200 max-h-72 overflow-y-auto">
              <table class="w-full text-xs text-left border-collapse">
                <thead class="bg-[#242A5C] text-white sticky top-0">
                  <tr>
                    <th class="p-2.5 w-10 text-center">포함</th>
                    <th class="p-2.5 w-16 text-center">등급</th>
                    <th class="p-2.5 w-36">매칭 대상 공종</th>
                    <th class="p-2.5 w-48">대상 세부작업 (분리 반영)</th>
                    <th class="p-2.5">유해·위험요인</th>
                    <th class="p-2.5">감소대책 (안전조치)</th>
                  </tr>
                </thead>
                <tbody id="pdf-extracted-tbody" class="divide-y divide-slate-200"></tbody>
              </table>
            </div>
          </div>

          <details class="bg-white p-4 rounded-2xl border border-slate-200 text-xs">
            <summary class="font-bold text-slate-600 cursor-pointer">PDF 추출 원문 텍스트 확인하기 (참고용)</summary>
            <pre id="pdf-raw-text-preview" class="mt-2 p-3 bg-slate-900 text-slate-200 rounded-xl overflow-x-auto max-h-40 whitespace-pre-wrap font-mono-receipt text-[11px]">업로드된 PDF가 없습니다.</pre>
          </details>
        </div>

        <!-- [TAB 2] 근로자 의견청취 전용 업로드 -->
        <div id="admin-tab-opinion" class="hidden space-y-4">
          <div class="bg-white p-6 rounded-2xl border-2 border-dashed border-emerald-400 text-center space-y-3">
            <div class="w-14 h-14 rounded-2xl bg-emerald-100 text-emerald-700 mx-auto flex items-center justify-center text-2xl">
              <i class="fa-solid fa-comments"></i>
            </div>
            <h4 class="font-black text-[#242A5C] text-base sm:text-lg">근로자 의견청취 결과 업로드 (수시 위험성평가 연계)</h4>
            <p class="text-xs sm:text-sm text-slate-600 max-w-2xl mx-auto">
              수시 위험성평가 시스템에서 내보낸 <strong>[근로자 의견청취 JSON]</strong> 파일을 올리면 해당 공종의 출력 안내지에 <strong>(근로자 의견청취: 내용)</strong> 형식으로 자동 반영됩니다.
            </p>
            <div class="flex flex-wrap items-center justify-center gap-3 pt-2">
              <label class="touch-btn cursor-pointer bg-emerald-700 hover:bg-emerald-800 text-white font-black text-sm px-5 py-3 rounded-xl shadow flex items-center gap-2">
                <i class="fa-solid fa-file-arrow-up"></i>
                <span>근로자 의견청취 JSON 업로드</span>
                <input type="file" accept=".json" onchange="handleWorkerOpinionUpload(event)" class="hidden">
              </label>
            </div>
          </div>

          <div class="bg-white p-5 rounded-2xl border border-slate-200 space-y-3">
            <h5 class="font-black text-[#242A5C] text-sm">직접 근로자 의견청취 추가 (수동 입력)</h5>
            <div class="grid grid-cols-1 sm:grid-cols-12 gap-2.5">
              <select id="manual-op-trade" class="sm:col-span-3 px-3 py-2 border border-slate-300 rounded-xl text-xs font-black bg-white"></select>
              <input type="text" id="manual-op-text" placeholder="근로자 의견청취 내용 입력 (예: 항타기 이동구간 배수로 철판 2매 보강 요청)" class="sm:col-span-7 px-3 py-2 border border-slate-300 rounded-xl text-xs font-bold">
              <button type="button" onclick="addManualWorkerOpinion()" class="sm:col-span-2 touch-btn bg-emerald-700 hover:bg-emerald-800 text-white font-black text-xs rounded-xl py-2">
                의견 등록
              </button>
            </div>
          </div>

          <div class="bg-white p-5 rounded-2xl border border-slate-200 space-y-3">
            <div class="flex items-center justify-between">
              <h5 class="font-black text-[#242A5C] text-sm">공종별 등록된 근로자 의견청취 현황</h5>
              <span class="text-xs text-slate-500">출력지 하단 참고란에 (근로자 의견청취: ...) 형태로 인쇄됩니다.</span>
            </div>
            <div id="admin-opinion-list" class="space-y-2.5"></div>
          </div>
        </div>

        <!-- [TAB 3] 공종 추가 · 수정 · 삭제 및 공종별 상등급 참고 관리 -->
        <div id="admin-tab-trades" class="hidden space-y-5">
          <div class="bg-white p-5 rounded-2xl border-2 border-[#242A5C]/25 space-y-3">
            <div class="flex items-center justify-between">
              <h4 id="trade-form-heading" class="font-black text-[#242A5C] text-sm sm:text-base flex items-center gap-2">
                <i class="fa-solid fa-circle-plus text-[#F47F3F]"></i>
                <span>새 공종 추가하기 (골조·미장·방수·설비 등 자유 추가)</span>
              </h4>
              <button type="button" id="btn-cancel-edit-trade" onclick="resetTradeForm()" class="hidden px-3 py-1 rounded-lg bg-slate-200 text-xs font-bold text-slate-700">
                수정 취소
              </button>
            </div>
            <input type="hidden" id="edit-trade-id" value="">

            <div class="grid grid-cols-1 sm:grid-cols-12 gap-3">
              <div class="sm:col-span-4">
                <label class="block text-xs font-bold text-slate-600 mb-1">공종명 (한국어) *</label>
                <input type="text" id="new-trade-name" placeholder="예: 보통인부, 골조 공사, 미장 공종" class="w-full px-3 py-2 border border-slate-300 rounded-xl text-sm font-bold">
              </div>
              <div class="sm:col-span-4">
                <label class="block text-xs font-bold text-slate-600 mb-1">부제 / 주요 작업 설명</label>
                <input type="text" id="new-trade-desc" placeholder="예: 양수작업·세륜장·자재정리" class="w-full px-3 py-2 border border-slate-300 rounded-xl text-sm">
              </div>
              <div class="sm:col-span-2">
                <label class="block text-xs font-bold text-slate-600 mb-1">아이콘</label>
                <select id="new-trade-icon" class="w-full px-2.5 py-2 border border-slate-300 rounded-xl text-sm bg-white">
                  <option value="fa-helmet-safety">안전모 (기본)</option>
                  <option value="fa-building">골조/건물</option>
                  <option value="fa-trowel-bricks">미장/조적</option>
                  <option value="fa-arrow-down-up-across-line">항타기</option>
                  <option value="fa-snowplow">로더/장비</option>
                  <option value="fa-water">양수/배수</option>
                  <option value="fa-truck-droplet">세륜장/차량</option>
                  <option value="fa-cubes-stacked">철근/자재</option>
                  <option value="fa-layer-group">형틀/거푸집</option>
                  <option value="fa-truck-fast">콘크리트/타설</option>
                  <option value="fa-stairs">비계/동바리</option>
                  <option value="fa-bolt">전기/설비</option>
                  <option value="fa-paint-roller">도장/방수</option>
                </select>
              </div>
              <div class="sm:col-span-2">
                <label class="block text-xs font-bold text-slate-600 mb-1">카드 색상</label>
                <select id="new-trade-color" class="w-full px-2.5 py-2 border border-slate-300 rounded-xl text-sm bg-white">
                  <option value="bg-[#242A5C]">아테라 네이비</option>
                  <option value="bg-[#F47F3F]">아테라 오렌지</option>
                  <option value="bg-red-600">빨강 (고위험)</option>
                  <option value="bg-amber-600">주황 (장비)</option>
                  <option value="bg-blue-700">파랑 (골조)</option>
                  <option value="bg-teal-600">청록 (미장)</option>
                  <option value="bg-emerald-600">초록 (설비)</option>
                  <option value="bg-indigo-600">남색 (가설)</option>
                  <option value="bg-slate-700">다크그레이</option>
                </select>
              </div>
            </div>

            <div class="grid grid-cols-1 sm:grid-cols-3 gap-2.5 pt-1">
              <div>
                <label class="block text-[11px] font-bold text-slate-500 mb-1">중국어 공종명 (선택)</label>
                <input type="text" id="new-trade-zh" placeholder="예: 普通工 (抽水·洗车台)" class="w-full px-3 py-1.5 border border-slate-300 rounded-xl text-xs">
              </div>
              <div>
                <label class="block text-[11px] font-bold text-slate-500 mb-1">베트남어 공종명 (선택)</label>
                <input type="text" id="new-trade-vi" placeholder="예: Lao động phổ thông" class="w-full px-3 py-1.5 border border-slate-300 rounded-xl text-xs">
              </div>
              <div>
                <label class="block text-[11px] font-bold text-slate-500 mb-1">러시아어 공종명 (선택)</label>
                <input type="text" id="new-trade-ru" placeholder="예: Подсобные работы" class="w-full px-3 py-1.5 border border-slate-300 rounded-xl text-xs">
              </div>
            </div>

            <div class="flex justify-end pt-1">
              <button type="button" onclick="saveTradeForm()" id="btn-save-trade" class="touch-btn artera-orange-gradient hover:opacity-95 text-white font-black text-sm px-5 py-2.5 rounded-xl shadow">
                <i class="fa-solid fa-plus mr-1"></i> 새 공종 등록하기
              </button>
            </div>
          </div>

          <div class="space-y-3">
            <h4 class="font-black text-[#242A5C] text-sm">현재 등록된 공종 목록 (순서 변경 · 수정 · 삭제)</h4>
            <div id="admin-trade-list" class="grid grid-cols-1 md:grid-cols-2 gap-3"></div>
          </div>

          <div class="bg-white p-5 rounded-2xl border border-slate-200 space-y-3">
            <div class="flex flex-wrap items-center justify-between gap-2">
              <h4 class="font-black text-[#242A5C] text-sm">공종별 [상(上)등급 중점 위험요인] 참고 목록 관리</h4>
              <select id="admin-hr-trade-select" onchange="renderAdminHighRiskList()" class="px-3 py-2 border border-slate-300 rounded-xl text-xs sm:text-sm font-bold bg-white"></select>
            </div>
            <div id="admin-hr-list" class="space-y-2"></div>
          </div>
        </div>

        <!-- [TAB 4] 공종별 세부 작업 관리 -->
        <div id="admin-tab-tasks" class="hidden space-y-5">
          <div class="bg-white p-5 rounded-2xl border border-slate-200 space-y-3">
            <label class="block text-xs font-bold text-slate-500">세부 작업을 관리할 공종 선택</label>
            <select id="admin-trade-select" onchange="renderAdminTaskList()" class="w-full px-3 py-2.5 rounded-xl border border-slate-300 font-bold text-sm bg-white"></select>
          </div>

          <div class="bg-white p-5 rounded-2xl border-2 border-[#242A5C]/25 space-y-3">
            <h4 class="font-black text-[#242A5C] text-sm flex items-center gap-2">
              <i class="fa-solid fa-plus-circle text-[#F47F3F]"></i>
              <span>선택한 공종에 새 세부 작업 추가</span>
            </h4>
            <input type="text" id="new-task-name" placeholder="세부 작업명 (예: 양수 작업 - 배수펌프 설치·가동)" class="w-full px-3 py-2 border border-slate-300 rounded-xl text-sm font-bold">
            <div class="grid grid-cols-1 sm:grid-cols-2 gap-3">
              <div>
                <label class="block text-xs font-bold text-slate-600 mb-1">유해·위험요인 TOP 3 (줄바꿈으로 구분)</label>
                <textarea id="new-task-hazards" rows="3" placeholder="수중펌프 전선 피복 손상 감전 위험&#10;집수정 가장자리 미끄러짐·추락 위험&#10;호스 연결부 수압 이탈 맞음 위험" class="w-full px-3 py-2 border border-slate-300 rounded-xl text-xs"></textarea>
              </div>
              <div>
                <label class="block text-xs font-bold text-slate-600 mb-1">필수 안전조치 3가지 (줄바꿈으로 구분)</label>
                <textarea id="new-task-measures" rows="3" placeholder="고감도 누전차단기(30mA) 및 접지 확인&#10;집수정 주변 안전난간·구명환 비치&#10;호스 반도 이중 체결 및 보호덮개 설치" class="w-full px-3 py-2 border border-slate-300 rounded-xl text-xs"></textarea>
              </div>
            </div>
            <div class="flex flex-wrap items-center gap-3">
              <input type="text" id="new-task-ppe" placeholder="필수 보호구 (쉼표 구분: 안전모, 안전화, 절연장갑)" class="flex-1 px-3 py-2 border border-slate-300 rounded-xl text-xs">
              <button type="button" onclick="addNewTask()" class="touch-btn px-5 py-2.5 artera-orange-gradient hover:opacity-95 text-white font-black text-sm rounded-xl shadow">
                + 세부 작업 추가
              </button>
            </div>
          </div>

          <div id="admin-task-list" class="space-y-3"></div>
        </div>

        <!-- [TAB 5] 현장·QR·비밀번호 및 데이터 백업 -->
        <div id="admin-tab-site" class="hidden space-y-5">
          <!-- 관리자 비밀번호 변경 카드 -->
          <div class="bg-white p-5 rounded-2xl border-2 border-[#242A5C]/25 space-y-3">
            <div class="flex items-center justify-between">
              <h4 class="font-black text-[#242A5C] text-sm flex items-center gap-2">
                <i class="fa-solid fa-key text-[#F47F3F]"></i>
                <span>관리자 접속 비밀번호 변경</span>
              </h4>
              <span class="text-[11px] font-bold text-slate-500">변경 후 즉시 브라우저에 저장됩니다</span>
            </div>
            <div class="grid grid-cols-1 sm:grid-cols-4 gap-2.5">
              <input type="password" id="pw-current" placeholder="현재 비밀번호" class="px-3 py-2.5 border border-slate-300 rounded-xl text-sm font-bold">
              <input type="password" id="pw-new" placeholder="새 비밀번호 (4자 이상)" class="px-3 py-2.5 border border-slate-300 rounded-xl text-sm font-bold">
              <input type="password" id="pw-confirm" placeholder="새 비밀번호 확인" class="px-3 py-2.5 border border-slate-300 rounded-xl text-sm font-bold">
              <button type="button" onclick="changeAdminPassword()" class="touch-btn artera-orange-gradient hover:opacity-95 text-white font-black text-sm rounded-xl py-2.5 shadow">
                비밀번호 변경 저장
              </button>
            </div>
          </div>

          <div class="bg-white p-5 rounded-2xl border border-slate-200 space-y-4">
            <h4 class="font-black text-[#242A5C] text-sm">현장 정보 및 출력 하단 슬로건 설정</h4>
            <div class="grid grid-cols-1 sm:grid-cols-2 gap-3">
              <div>
                <label class="block text-xs font-bold text-slate-600 mb-1">현장명</label>
                <input type="text" id="admin-site-name" class="w-full px-3 py-2 border border-slate-300 rounded-xl text-sm font-bold">
              </div>
              <div>
                <label class="block text-xs font-bold text-slate-600 mb-1">QR코드 하단 표기 라벨</label>
                <input type="text" id="admin-qr-label" class="w-full px-3 py-2 border border-slate-300 rounded-xl text-sm font-bold">
              </div>
            </div>
            <div>
              <label class="block text-xs font-bold text-slate-600 mb-1">출력 하단 안전 슬로건</label>
              <input type="text" id="admin-slogan" class="w-full px-3 py-2 border border-slate-300 rounded-xl text-sm">
            </div>

            <!-- 작업 구역(동) 및 층수/구간 목록 커스텀 편집 -->
            <div class="grid grid-cols-1 sm:grid-cols-2 gap-3 pt-1">
              <div class="bg-slate-50 p-3.5 rounded-xl border border-slate-200 space-y-1.5">
                <label class="block text-xs font-black text-[#242A5C]">작업 구역 / 동 목록 (쉼표로 구분)</label>
                <textarea id="admin-buildings" rows="2" placeholder="예: 101동, 102동, 103동, 기초·토공구간, 세륜장" class="w-full px-3 py-2 bg-white border border-slate-300 rounded-xl text-xs font-bold"></textarea>
                <p class="text-[11px] text-slate-500">쉼표(,)로 구분해 입력하면 2단계 구역 버튼이 즉시 변경됩니다.</p>
              </div>
              <div class="bg-slate-50 p-3.5 rounded-xl border border-slate-200 space-y-1.5">
                <label class="block text-xs font-black text-[#242A5C]">층수 / 세부 구간 목록 (쉼표로 구분)</label>
                <textarea id="admin-floors" rows="2" placeholder="예: 지상 1층, 지하 1층, 지하 2층, 토공사 구간, 가설도로" class="w-full px-3 py-2 bg-white border border-slate-300 rounded-xl text-xs font-bold"></textarea>
                <p class="text-[11px] text-slate-500">쉼표(,)로 구분해 입력하면 2단계 층수/구간 버튼이 즉시 변경됩니다.</p>
              </div>
            </div>

            <div class="bg-slate-50 p-4 rounded-xl border border-slate-200 flex flex-wrap items-center justify-between gap-3">
              <div>
                <div class="font-bold text-sm text-[#242A5C]">작업중지 신고 QR 이미지 커스텀 업로드</div>
                <div class="text-xs text-slate-500">현장 전용 QR 이미지가 있으면 업로드하세요. (기본값: 시흥거모A6 작업중지 QR 자동 생성)</div>
              </div>
              <div class="flex items-center gap-2">
                <label class="touch-btn cursor-pointer bg-[#242A5C] hover:bg-[#191E45] text-white text-xs font-bold px-3.5 py-2 rounded-xl">
                  QR 이미지 선택
                  <input type="file" accept="image/*" onchange="handleQrImageUpload(event)" class="hidden">
                </label>
                <button type="button" onclick="resetCustomQr()" class="px-3 py-2 rounded-xl bg-slate-200 text-xs font-bold text-slate-700">기본 QR 복원</button>
              </div>
            </div>

            <button type="button" onclick="saveSiteSettings()" class="touch-btn artera-navy-gradient text-[#F47F3F] font-black text-sm px-5 py-2.5 rounded-xl shadow">
              현장·QR 설정 저장
            </button>
          </div>

          <div class="bg-white p-5 rounded-2xl border border-slate-200 flex flex-wrap items-center justify-between gap-3">
            <div>
              <h4 class="font-black text-[#242A5C] text-sm">전체 데이터 백업 및 초기화</h4>
              <p class="text-xs text-slate-500">공종·세부작업·상등급 데이터를 JSON으로 백업하거나 표준 DB로 복원합니다.</p>
            </div>
            <div class="flex flex-wrap gap-2">
              <button type="button" onclick="exportBackupJSON()" class="touch-btn px-4 py-2 bg-slate-800 text-white text-xs font-bold rounded-xl">JSON 백업 내보내기</button>
              <label class="touch-btn cursor-pointer px-4 py-2 bg-slate-200 text-slate-800 text-xs font-bold rounded-xl">
                JSON 불러오기
                <input type="file" accept=".json" onchange="importBackupJSON(event)" class="hidden">
              </label>
              <button type="button" onclick="resetToDefaultDB()" class="touch-btn px-4 py-2 bg-rose-100 text-rose-700 text-xs font-bold rounded-xl">초기 표준DB 복원</button>
            </div>
          </div>
        </div>

      </div>
    </div>
  </div>

  <!-- =========================================================
       5. JavaScript: 키오스크 코어 로직, PDF 세부작업별 상등급 추출, 다국어, QR
       ========================================================= -->
  <script>
    if (window.pdfjsLib) {
      window.pdfjsLib.GlobalWorkerOptions.workerSrc = "https://cdnjs.cloudflare.com/ajax/libs/pdf.js/3.11.174/pdf.worker.min.js";
    }

    const UI_STRINGS = {
      ko: {
        headerTitle: "오늘의 작업 위험성평가 키오스크",
        adminBtn: "관리자 편집",
        step1: "공종 선택",
        step2: "세부 작업 · 구역",
        step3: "안내지 확인 · 출력",
        resetBtn: "처음으로",
        s1Title: '1단계: 오늘 작업할 <span class="text-[#F47F3F]">공종</span>을 터치해 주세요',
        s1Desc: "본인이 투입되는 공종 버튼을 누르면 세부 작업 및 핵심 위험요인을 바로 확인할 수 있습니다.",
        s1Badge: "큰 버튼을 터치하세요",
        s2SelectedLabel: "선택한 공종",
        s2Guide: "2단계: 세부 작업과 작업 위치를 선택하세요",
        s2TaskHeader: "오늘 수행할 세부 작업 선택 (필수)",
        s2LocHeader: "작업 구역(동 / 층수) 선택",
        s2BldgLabel: "작업 구역 / 동 선택",
        s2FloorLabel: "층수 / 구간 선택",
        s2NextBtn: "위험성평가 안내지 생성하기",
        s3Badge: "출력 준비 완료 (자국어 번역 반영)",
        s3Title: "금일 작업 위험성평가 안내지 확인 및 인쇄",
        fmtThermal: "80mm 감열지",
        fmtA4: "A4 용지",
        saveImgBtn: "50×80 결과지 저장",
        printBtn: "안내지 출력하기",
        guideTitle: "출력 및 작업 전 준수 안내",
        cardSelectedTitle: "현재 선택된 작업 요약",
        sumTradeLbl: "공종:",
        sumTaskLbl: "작업:",
        sumLocLbl: "위치:",
        docTitle: "[금일 작업 위험성평가 안내지]",
        a4DocTitle: "금일 작업 위험성평가 안내지 (TBM 휴대용)",
        lblTrade: "■ 공종:",
        lblLoc: "■ 작업위치:",
        lblTask: "■ 세부작업:",
        lblHazard: "[중점 유해·위험요인 TOP 3]",
        lblMeasure: "[작업 전 필수 안전조치]",
        lblPpe: "[필수 착용 개인보호구]",
        lblHighrisk: "[참고] 선택 세부작업 상(上)등급 중점 위험요인",
        lblTbm: "□ 작업 전 TBM 교육 참석 확인",
        lblWorker: "작업자 성명: _______________",
        lblSign: "(서명)",
        qrSub: "위험상황 발생 시 QR 스캔 후 즉시 신고"
      },
      zh: {
        headerTitle: "今日作业危险性评估自助终端",
        adminBtn: "管理员编辑",
        step1: "选择工种",
        step2: "细部作业 · 区域",
        step3: "确认并打印指南",
        resetBtn: "返回首页",
        s1Title: '第1步：请点击今日施工的 <span class="text-[#F47F3F]">工种</span>',
        s1Desc: "点击您所属的工种按钮，即可查看细部作业及重点危险因素。",
        s1Badge: "请触摸大按钮",
        s2SelectedLabel: "已选工种",
        s2Guide: "第2步：请选择细部作业和施工位置",
        s2TaskHeader: "选择今日执行的细部作业 (必选)",
        s2LocHeader: "选择施工区域 (栋号 / 楼层)",
        s2BldgLabel: "选择区域 / 栋号",
        s2FloorLabel: "选择楼层 / 区间",
        s2NextBtn: "生成危险性评估安全指南",
        s3Badge: "准备打印 (已自动翻译为中文)",
        s3Title: "确认并打印今日作业危险性评估指南",
        fmtThermal: "80mm 热敏小票",
        fmtA4: "A4 纸张",
        saveImgBtn: "保存 50×80 结果图",
        printBtn: "打印安全指南",
        guideTitle: "打印及作业前安全须知",
        cardSelectedTitle: "当前所选作业摘要",
        sumTradeLbl: "工种:",
        sumTaskLbl: "作业:",
        sumLocLbl: "位置:",
        docTitle: "[今日作业危险性评估安全指南]",
        a4DocTitle: "今日作业危险性评估安全指南 (TBM随身携带)",
        lblTrade: "■ 施工工种:",
        lblLoc: "■ 作业位置:",
        lblTask: "■ 细部作业:",
        lblHazard: "[重点危险因素 TOP 3]",
        lblMeasure: "[作业前必须采取的安全措施]",
        lblPpe: "[必须佩戴的个人防护用品]",
        lblHighrisk: "[参考] 该细部作业“上(高)”等级重点危险因素",
        lblTbm: "□ 确认参加作业前 TBM 安全教育",
        lblWorker: "作业人员姓名: _____________",
        lblSign: "(签名)",
        qrSub: "发现危险情况时请扫描二维码立即报告"
      },
      vi: {
        headerTitle: "KIOSK ĐÁNH GIÁ RỦI RO AN TOÀN LAO ĐỘNG",
        adminBtn: "Quản trị viên",
        step1: "Chọn hạng mục",
        step2: "Công việc · Khu vực",
        step3: "Xem & In phiếu",
        resetBtn: "Về trang đầu",
        s1Title: 'Bước 1: Chạm vào <span class="text-[#F47F3F]">Hạng mục công việc</span> hôm nay',
        s1Desc: "Nhấn vào nút hạng mục của bạn để xem công việc chi tiết và các yếu tố nguy hiểm.",
        s1Badge: "Chạm vào nút lớn",
        s2SelectedLabel: "Hạng mục đã chọn",
        s2Guide: "Bước 2: Chọn công việc chi tiết và vị trí làm việc",
        s2TaskHeader: "Chọn công việc chi tiết hôm nay (Bắt buộc)",
        s2LocHeader: "Chọn khu vực làm việc (Tòa / Tầng)",
        s2BldgLabel: "Chọn khu vực / Tòa nhà",
        s2FloorLabel: "Chọn tầng / Khu vực",
        s2NextBtn: "Tạo phiếu hướng dẫn an toàn",
        s3Badge: "Sẵn sàng in (Đã dịch sang Tiếng Việt)",
        s3Title: "Kiểm tra và in phiếu đánh giá rủi ro hôm nay",
        fmtThermal: "Giấy in nhiệt 80mm",
        fmtA4: "Khổ giấy A4",
        saveImgBtn: "Lưu ảnh phiếu 50×80",
        printBtn: "In phiếu hướng dẫn",
        guideTitle: "Hướng dẫn in và tuân thủ trước khi làm việc",
        cardSelectedTitle: "Tóm tắt công việc đã chọn",
        sumTradeLbl: "Hạng mục:",
        sumTaskLbl: "Công việc:",
        sumLocLbl: "Vị trí:",
        docTitle: "[PHIẾU HƯỚNG DẪN ĐÁNH GIÁ RỦI RO]",
        a4DocTitle: "PHIẾU ĐÁNH GIÁ RỦI RO AN TOÀN HÔM NAY (TBM)",
        lblTrade: "■ Hạng mục:",
        lblLoc: "■ Vị trí:",
        lblTask: "■ Công việc:",
        lblHazard: "[3 YẾU TỐ NGUY HIỂM TRỌNG ĐIỂM]",
        lblMeasure: "[BIỆN PHÁP AN TOÀN BẮT BUỘC]",
        lblPpe: "[BẢO HỘ LAO ĐỘNG BẮT BUỘC]",
        lblHighrisk: "[THAM KHẢO] Rủi ro mức CAO của công việc này",
        lblTbm: "□ Xác nhận đã tham gia họp an toàn TBM",
        lblWorker: "Họ tên công nhân: ___________",
        lblSign: "(Ký tên)",
        qrSub: "Quét mã QR để báo cáo dừng việc khẩn cấp"
      },
      ru: {
        headerTitle: "КИОСК ОЦЕНКИ ПРОФЕССИОНАЛЬНЫХ РИСКОВ",
        adminBtn: "Админ-панель",
        step1: "Выбор работ",
        step2: "Вид работ · Зона",
        step3: "Просмотр и печать",
        resetBtn: "В начало",
        s1Title: 'Шаг 1: Нажмите на ваш <span class="text-[#F47F3F]">вид работ</span> на сегодня',
        s1Desc: "Выберите вид работ, чтобы просмотреть ключевые опасности и меры безопасности.",
        s1Badge: "Нажмите на кнопку",
        s2SelectedLabel: "Выбранный вид работ",
        s2Guide: "Шаг 2: Выберите вид операции и место работы",
        s2TaskHeader: "Выберите операцию на сегодня (Обязательно)",
        s2LocHeader: "Выберите участок (Корпус / Этаж)",
        s2BldgLabel: "Корпус / Участок",
        s2FloorLabel: "Этаж / Зона",
        s2NextBtn: "Сформировать памятку безопасности",
        s3Badge: "Готово к печати (Переведено на русский)",
        s3Title: "Проверка и печать памятки оценки рисков",
        fmtThermal: "Чековая лента 80мм",
        fmtA4: "Лист А4",
        saveImgBtn: "Сохранить 50×80",
        printBtn: "Распечатать памятку",
        guideTitle: "Инструкция перед началом работ",
        cardSelectedTitle: "Сводка выбранной работы",
        sumTradeLbl: "Вид работ:",
        sumTaskLbl: "Операция:",
        sumLocLbl: "Место:",
        docTitle: "[ПАМЯТКА ПО ОЦЕНКЕ РИСКОВ НА СЕГОДНЯ]",
        a4DocTitle: "ПАМЯТКА ПО ОЦЕНКЕ РИСКОВ (ДЛЯ TBM)",
        lblTrade: "■ Вид работ:",
        lblLoc: "■ Место работ:",
        lblTask: "■ Операция:",
        lblHazard: "[ТОП-3 ОСНОВНЫХ ОПАСНОСТИ]",
        lblMeasure: "[ОБЯЗАТЕЛЬНЫЕ МЕРЫ БЕЗОПАСНОСТИ]",
        lblPpe: "[ОБЯЗАТЕЛЬНЫЕ СИЗ]",
        lblHighrisk: "[СПРАВКА] Высокие риски данной операции",
        lblTbm: "□ Инструктаж TBM перед работой пройден",
        lblWorker: "ФИО работника: ______________",
        lblSign: "(Подпись)",
        qrSub: "Сканируйте QR для экстренной остановки работ"
      }
    };

    const DICT_MAP = {
      "연약지반 침하 및 아웃트리거 지지불량으로 항타기 전도 위험": {
        zh: "软弱地基沉降及支腿支撑不良导致打桩机倾覆风险",
        vi: "Nguy cơ lật máy ép cọc do nền đất yếu sụt lún và chân chống không vững",
        ru: "Риск опрокидывания сваебойной машины из-за просадки грунта"
      },
      "파일 인양 중 와이어로프 파단 및 파일 낙하 맞음 위험": {
        zh: "吊装桩体时钢丝绳断裂及桩体坠落砸伤风险",
        vi: "Nguy cơ đứt cáp cẩu và rơi cọc trúng người khi nâng hạ",
        ru: "Риск обрыва троса и падения сваи при подъеме"
      },
      "항타기 이동·선회 중 사각지대 내 신호수·근로자 협착 및 충돌 위험": {
        zh: "打桩机移动及回转盲区内信号员与工人挤压碰撞风险",
        vi: "Nguy cơ va chạm, kẹp người trong điểm mù khi máy ép cọc di chuyển/quay",
        ru: "Риск наезда и зажатия в слепой зоне при движении сваебоя"
      },
      "항타기 이동·거치 구간 지반 다짐 및 강재 철판(복공판) 깔기 철저": {
        zh: "打桩机移动及停放区域压实地基并彻底铺设钢板",
        vi: "Đầm chặt nền đất và lót tấm thép dày tại khu vực máy di chuyển/đứng",
        ru: "Уплотнить грунт и уложить стальные плиты под сваебойную машину"
      },
      "전담 신호수 배치, 샤클·와이어로프 사전 점검 및 인양 반경 하부 출입통제": {
        zh: "配备专职信号员，事前检查卸扣与钢丝绳，严禁人员进入吊装半径下方",
        vi: "Bố trí người ra hiệu chuyên trách, kiểm tra cáp cẩu và cấm vào vùng dưới tải",
        ru: "Назначить сигнальщика, проверить стропы и запретить вход в зону подъема"
      },
      "로더 후진 및 사각지대 내 유도자·근로자 협착·충돌 위험": {
        zh: "装载机倒车及盲区内引导员与工人挤压碰撞风险",
        vi: "Nguy cơ va chạm, kẹp người trong điểm mù khi máy xúc lật lùi xe",
        ru: "Риск наезда на работников в слепой зоне при движении погрузчика назад"
      },
      "후방카메라·후진경보음 작동 확인, 전담 신호수 배치 및 작업반경 출입통제": {
        zh: "确认倒车影像与倒车警报正常，配备专职信号员并管控作业半径",
        vi: "Kiểm tra camera lùi, còi lùi, bố trí người hướng dẫn và cấm vào bán kính hoạt động",
        ru: "Проверить камеру и сигнал заднего хода, выставить сигнальщика"
      },
      "수중펌프 전원케이블 피복 손상 및 누전차단기 미작동으로 인한 감전 위험": {
        zh: "潜水泵电源线绝缘破损及漏电保护器未动作导致触电风险",
        vi: "Nguy cơ điện giật do hở dây nguồn máy bơm chìm và aptomat chống giật không hoạt động",
        ru: "Риск поражения током из-за повреждения кабеля погружного насоса"
      },
      "고감도 누전차단기(30mA, 0.03초) 연결, 접지 시공 및 방수형 커넥터 사용": {
        zh: "连接高灵敏度漏电保护器(30mA, 0.03秒)，做好接地并使用防水接头",
        vi: "Lắp aptomat chống giật (30mA, 0.03s), nối đất và dùng đầu nối chống nước",
        ru: "Подключить УЗО (30мА, 0.03с), заземление и влагозащитные разъемы"
      },
      "세륜기 진입·통과 중 덤프트럭 사각지대 내 보통인부(관리원) 협착·충돌 위험": {
        zh: "自卸车进出洗车台盲区内管理人员挤压碰撞风险",
        vi: "Nguy cơ va chạm, kẹp người quản lý trong điểm mù xe ben khi qua trạm rửa xe",
        ru: "Риск наезда самосвала на работника в слепой зоне мойки колес"
      },
      "관리원 전용 안전통로(가드레일) 확보 및 운전원 시야 내 정지선 외곽 수신호 유도": {
        zh: "确保管理人员专用安全通道(护栏)，并在司机视野内停止线外侧进行手势引导",
        vi: "Lắp lan can lối đi an toàn riêng và đứng ngoài vạch dừng trong tầm nhìn tài xế để ra hiệu",
        ru: "Обеспечить огражденный проход и подавать сигналы в зоне видимости водителя"
      },
      "안전모": { zh: "安全帽", vi: "Mũ bảo hộ", ru: "Каска" },
      "안전화": { zh: "安全鞋", vi: "Giày bảo hộ", ru: "Спецобувь" },
      "안전대": { zh: "安全带", vi: "Dây an toàn", ru: "Страховочный пояс" },
      "신호수조끼": { zh: "信号员反光背心", vi: "Áo phản quang tín hiệu", ru: "Сигнальный жилет" },
      "귀마개": { zh: "耳塞", vi: "Nút chống ồn", ru: "Беруши" },
      "보안경": { zh: "护目镜", vi: "Kính bảo hộ", ru: "Защитные очки" },
      "안전장갑": { zh: "安全手套", vi: "Găng tay bảo hộ", ru: "Защитные перчатки" },
      "절연장갑": { zh: "绝缘手套", vi: "Găng tay cách điện", ru: "Диэлектрические перчатки" },
      "방진마스크": { zh: "防尘口罩", vi: "Khẩu trang chống bụi", ru: "Респиратор" },
      "방수작업복": { zh: "防水工作服", vi: "Quần áo chống thấm", ru: "Влагозащитный костюм" }
    };

    function translateText(text, lang) {
      if (!text || lang === "ko") return text;
      const clean = text.replace(/\s*\[(상|중|하)\]\s*$/g, "").trim();
      if (DICT_MAP[clean] && DICT_MAP[clean][lang]) {
        return DICT_MAP[clean][lang];
      }
      return text;
    }

    const STORAGE_KEY = "kumho_safety_kiosk_db_v5";
    const ADMIN_PW_KEY = "artera_kiosk_admin_pw_v1";

    function getAdminPassword() {
      return localStorage.getItem(ADMIN_PW_KEY) || "0000";
    }

    const DEFAULT_DB = {
      siteName: "금호건설 시흥거모 A-6BL",
      buildings: ["101동", "102동", "103동", "104동", "105동", "기초·토공구간", "부대토목"],
      floors: ["지상 1층", "지하 1층", "지하 2층", "토공사 구간", "가설도로·진출입구", "야적장"],
      slogan: "위험 발견 시 즉시 작업중지! 내 안전은 내가 지킨다!",
      qrLabel: "시흥거모A6 (작업중지)",
      customQrDataUrl: "",
      trades: [
        {
          id: "piling",
          name: "파일 항타 작업",
          nameI18n: {
            zh: "打桩作业 (PHC桩)",
            vi: "Thi công ép / đóng cọc",
            ru: "Свайные работы"
          },
          icon: "fa-arrow-down-up-across-line",
          color: "bg-red-600",
          desc: "PHC파일·천공·항타신호",
          highRiskRefs: [],
          workerOpinions: [],
          tasks: [
            {
              id: "piling-1",
              name: "PHC 파일 항타 및 천공 작업",
              nameI18n: {
                zh: "PHC管桩打桩及钻孔作业",
                vi: "Ép cọc PHC và khoan dẫn",
                ru: "Забивка и бурение свай PHC"
              },
              hazards: [
                "연약지반 침하 및 아웃트리거 지지불량으로 항타기 전도 위험",
                "파일 인양 중 와이어로프 파단 및 파일 낙하 맞음 위험",
                "항타기 이동·선회 중 사각지대 내 신호수·근로자 협착 및 충돌 위험"
              ],
              measures: [
                "항타기 이동·거치 구간 지반 다짐 및 강재 철판(복공판) 깔기 철저",
                "전담 신호수 배치, 샤클·와이어로프 사전 점검 및 인양 반경 하부 출입통제",
                "신호수는 운전원 시야가 확보되는 반경 외곽에서 수신호·무전기 교신"
              ],
              highRiskRefs: [
                {
                  id: "hr-p1",
                  hazard: "연약지반 침하 및 아웃트리거 지지불량으로 항타기 전도 위험",
                  measure: "항타기 이동·거치 구간 지반 다짐 및 강재 철판(복공판) 깔기 철저"
                },
                {
                  id: "hr-p2",
                  hazard: "파일 인양 중 와이어로프 파단 및 파일 낙하 맞음 위험",
                  measure: "전담 신호수 배치, 샤클·와이어로프 사전 점검 및 인양 반경 하부 출입통제"
                }
              ],
              ppe: ["안전모", "안전화", "신호수조끼", "귀마개", "보안경"]
            },
            {
              id: "piling-2",
              name: "파일 항타 전담 신호수 유도 작업",
              nameI18n: {
                zh: "打桩专职信号员引导作业",
                vi: "Người ra hiệu chuyên trách máy ép cọc",
                ru: "Работа сигнальщика сваебоя"
              },
              hazards: [
                "항타기 이동·선회 중 사각지대 내 신호수·근로자 협착 및 충돌 위험",
                "파일 인양 하부 및 리더 전도 반경 내 신호수 위치로 인한 깔림·맞음",
                "항타기·굴착기 동시 작업 시 신호 혼선으로 인한 장비 오작동 충돌"
              ],
              measures: [
                "신호수는 운전원 시야가 확보되는 반경 외곽에서 수신호·무전기 교신",
                "인양 파일 하부 및 장비 사각지대 내 신호수 위치 절대 금지",
                "고시인성 신호수 조끼 착용 및 장비별 전담 신호수 1:1 지정"
              ],
              highRiskRefs: [
                {
                  id: "hr-ps1",
                  hazard: "항타기 이동·선회 중 사각지대 내 신호수·근로자 협착 및 충돌 위험",
                  measure: "신호수는 운전원 시야가 확보되는 반경 외곽에서 수신호·무전기 교신"
                }
              ],
              ppe: ["안전모", "안전화", "신호수조끼", "귀마개"]
            }
          ]
        },
        {
          id: "loader",
          name: "로더·굴착기 토공작업",
          nameI18n: {
            zh: "装载机·挖掘机土方作业",
            vi: "Vận hành máy xúc lật & máy đào",
            ru: "Работа погрузчика и экскаватора"
          },
          icon: "fa-snowplow",
          color: "bg-amber-600",
          desc: "로더상차·굴착기터파기·장비신호",
          highRiskRefs: [],
          workerOpinions: [],
          tasks: [
            {
              id: "loader-1",
              name: "로더 토사·골재 상차 및 현장 내 운반",
              nameI18n: {
                zh: "装载机土方骨料装车及场内运输",
                vi: "Xúc đất đá lên xe ben và vận chuyển",
                ru: "Погрузка и перевозка грунта погрузчиком"
              },
              hazards: [
                "로더 후진 및 사각지대 내 유도자·근로자 협착·충돌 위험",
                "덤프트럭 상차 중 버킷 낙하물 맞음 및 장비 접촉",
                "경사면·연약지반 주행 중 과적재 편하중 로더 전도"
              ],
              measures: [
                "후방카메라·후진경보음 작동 확인, 전담 신호수 배치 및 작업반경 출입통제",
                "장비 작업반경 내 보행자 출입금지 라바콘·구획선 설치",
                "버킷 과적재 금지 및 주행 시 버킷 지면에서 30~40cm 낮춰 이동"
              ],
              highRiskRefs: [
                {
                  id: "hr-l1",
                  hazard: "로더 후진 및 사각지대 내 유도자·근로자 협착·충돌 위험",
                  measure: "후방카메라·후진경보음 작동 확인, 전담 신호수 배치 및 작업반경 출입통제"
                }
              ],
              ppe: ["안전모", "안전화", "신호수조끼", "방진마스크"]
            },
            {
              id: "excavator-1",
              name: "굴착기 터파기·천공 보조 및 토사 상차",
              nameI18n: {
                zh: "挖掘机基坑开挖及装车作业",
                vi: "Máy đào hố móng và xúc đất",
                ru: "Разработка грунта экскаватором"
              },
              hazards: [
                "굴착기 상부 선회체 회전 반경 내 근로자 끼임·협착",
                "퀵커플러 버킷 이탈 낙하 및 굴착 법면 토사 붕괴·매몰",
                "지하 매설물(전력·가스·상수도) 파손 감전·폭발"
              ],
              measures: [
                "굴착기 선회 반경 내 출입금지 표지·라바콘 설치 및 신호수 배치",
                "버킷 교체 후 퀵커플러 안전핀 체결 이중 확인",
                "굴착 전 지하 매설물 도면 확인 및 인력 줄파기 선행"
              ],
              highRiskRefs: [
                {
                  id: "hr-e1",
                  hazard: "굴착기 상부 선회체 회전 반경 내 근로자 끼임·협착 및 버킷 이탈 낙하 위험",
                  measure: "퀵커플러 안전핀 체결 이중 확인 및 선회 반경 내 라바콘·출입통제"
                }
              ],
              ppe: ["안전모", "안전화", "신호수조끼", "방진마스크"]
            }
          ]
        },
        {
          id: "general-labor",
          name: "보통인부",
          nameI18n: {
            zh: "普通工 (抽水·洗车台管理)",
            vi: "Lao động phổ thông (Bơm nước & Rửa xe)",
            ru: "Подсобные работы (Откачка воды и мойка)"
          },
          icon: "fa-helmet-safety",
          color: "bg-[#242A5C]",
          desc: "양수작업·세륜장관리·현장정리",
          highRiskRefs: [],
          workerOpinions: [],
          tasks: [
            {
              id: "labor-pumping-1",
              name: "양수 작업 (배수펌프 설치·가동 및 집수정 관리)",
              nameI18n: {
                zh: "抽水作业 (水泵安装运行及集水井管理)",
                vi: "Bơm thoát nước (Lắp đặt máy bơm & Hố thu nước)",
                ru: "Водоотлив (Установка насосов и приямки)"
              },
              hazards: [
                "수중펌프 전원케이블 피복 손상 및 누전차단기 미작동으로 인한 감전 위험",
                "집수정·굴착 저면 접근 및 호스 정리 중 미끄러짐·추락 및 익수 위험",
                "양수 호스 수압 상승으로 인한 연결부 이탈·파열 및 호스 반동 맞음"
              ],
              measures: [
                "고감도 누전차단기(30mA, 0.03초) 연결, 접지 시공 및 방수형 커넥터 사용",
                "집수정 주변 안전난간·덮개 설치, 구명환·구명로프 비치 및 2인 1조 점검",
                "호스 연결부 반도(클램프) 이중 체결 및 가설도로 횡단 구간 보호덮개 설치"
              ],
              highRiskRefs: [
                {
                  id: "hr-pump-1",
                  hazard: "수중펌프 전원케이블 피복 손상 및 누전차단기 미작동으로 인한 감전 위험",
                  measure: "고감도 누전차단기(30mA, 0.03초) 연결, 접지 시공 및 방수형 커넥터 사용"
                },
                {
                  id: "hr-pump-2",
                  hazard: "집수정·굴착 저면 접근 및 호스 정리 중 미끄러짐·추락 및 익수 위험",
                  measure: "집수정 주변 안전난간·덮개 설치, 구명환 비치 및 2인 1조 점검 실시"
                }
              ],
              ppe: ["안전모", "안전화", "절연장갑", "방수작업복"]
            },
            {
              id: "labor-wheelwash-1",
              name: "세륜장 관리 (세륜기 차량 유도 및 슬러지 준설)",
              nameI18n: {
                zh: "洗车台管理 (车辆引导及污泥清理)",
                vi: "Quản lý trạm rửa xe (Hướng dẫn xe & Nạo vét bùn)",
                ru: "Обслуживание мойки колес (Наведение машин и очистка ила)"
              },
              hazards: [
                "세륜기 진입·통과 중 덤프트럭 사각지대 내 보통인부(관리원) 협착·충돌 위험",
                "침전조·집수조 가장자리 슬러지 청소 중 미끄러짐·추락 및 익수 위험",
                "세륜기 제어반·고압세척기 습기 침투 및 피복 손상으로 인한 감전 위험"
              ],
              measures: [
                "관리원 전용 안전통로(가드레일) 확보 및 운전원 시야 내 정지선 외곽 수신호 유도",
                "침전조 주변 안전난간·덮개 설치, 구명환 비치 및 2인 1조 준설 작업 실시",
                "고감도 누전차단기(30mA, 0.03초) 설치, 외함 접지 시공 및 방수커버 밀폐"
              ],
              highRiskRefs: [
                {
                  id: "hr-ww-1",
                  hazard: "세륜기 진입·통과 중 덤프트럭 사각지대 내 보통인부(관리원) 협착·충돌 위험",
                  measure: "관리원 전용 안전통로(가드레일) 확보 및 운전원 시야 내 정지선 외곽 수신호 유도"
                },
                {
                  id: "hr-ww-2",
                  hazard: "침전조·집수조 가장자리 슬러지 청소 중 미끄러짐·추락 및 익수 위험",
                  measure: "침전조 주변 안전난간·덮개 설치, 구명환·구명로프 비치 및 2인 1조 작업 실시"
                }
              ],
              ppe: ["안전모", "안전화", "신호수조끼", "절연장갑", "방수작업복"]
            }
          ]
        }
      ]
    };

    let appData = loadDB();
    let currentLang = "ko";
    let currentStep = 1;
    let selectedTradeId = null;
    let selectedTaskId = null;
    let selectedBuilding = appData.buildings[0] || "101동";
    let selectedFloor = appData.floors[0] || "지상 1층";
    let currentPaperFormat = "thermal";
    let extractedPdfItems = [];
    let showAllExtractedPdf = false;

    function loadDB() {
      try {
        const raw = localStorage.getItem(STORAGE_KEY);
        if (raw) {
          const parsed = JSON.parse(raw);
          if (parsed && Array.isArray(parsed.trades) && parsed.trades.length > 0) {
            return parsed;
          }
        }
      } catch (e) {
        console.warn("DB 로드 실패, 표준 DB 사용:", e);
      }
      return JSON.parse(JSON.stringify(DEFAULT_DB));
    }

    function saveDB() {
      try {
        localStorage.setItem(STORAGE_KEY, JSON.stringify(appData));
      } catch (e) {
        showToast("저장 공간이 부족합니다.", "error");
      }
    }

    function getTradeDisplayName(trade) {
      if (!trade) return "-";
      if (currentLang !== "ko" && trade.nameI18n && trade.nameI18n[currentLang]) {
        return trade.nameI18n[currentLang];
      }
      return trade.name;
    }

    function getTaskDisplayName(task) {
      if (!task) return "-";
      if (currentLang !== "ko" && task.nameI18n && task.nameI18n[currentLang]) {
        return task.nameI18n[currentLang];
      }
      return task.name;
    }

    function updateClock() {
      const now = new Date();
      const y = now.getFullYear();
      const m = String(now.getMonth() + 1).padStart(2, "0");
      const d = String(now.getDate()).padStart(2, "0");
      const hh = String(now.getHours()).padStart(2, "0");
      const mm = String(now.getMinutes()).padStart(2, "0");
      const ss = String(now.getSeconds()).padStart(2, "0");

      const dateEl = document.getElementById("live-date");
      const timeEl = document.getElementById("live-time");
      if (dateEl) dateEl.textContent = `${y}년 ${m}월 ${d}일`;
      if (timeEl) timeEl.textContent = `${hh}:${mm}:${ss}`;
    }
    setInterval(updateClock, 1000);
    updateClock();

    function getQrImageUrl() {
      if (appData.customQrDataUrl && appData.customQrDataUrl.startsWith("data:image")) {
        return appData.customQrDataUrl;
      }
      const qrText = encodeURIComponent(appData.qrLabel || "시흥거모A6 (작업중지)");
      return `https://api.qrserver.com/v1/create-qr-code/?size=220x220&margin=4&data=${qrText}`;
    }

    function setLanguage(lang) {
      currentLang = lang;
      document.querySelectorAll(".lang-btn").forEach((btn) => {
        btn.className = "lang-btn px-2.5 py-1.5 rounded-lg text-xs font-bold text-slate-300 hover:text-white transition";
      });
      const activeBtn = document.getElementById(`lang-btn-${lang}`);
      if (activeBtn) {
        activeBtn.className = "lang-btn px-2.5 py-1.5 rounded-lg text-xs font-black bg-[#F47F3F] text-white transition shadow";
      }

      const t = UI_STRINGS[lang];
      document.getElementById("ui-header-title").textContent = t.headerTitle;
      document.getElementById("ui-admin-btn").textContent = t.adminBtn;
      document.getElementById("ui-step-1").textContent = t.step1;
      document.getElementById("ui-step-2").textContent = t.step2;
      document.getElementById("ui-step-3").textContent = t.step3;
      document.getElementById("ui-reset-btn").textContent = t.resetBtn;

      document.getElementById("ui-s1-title").innerHTML = t.s1Title;
      document.getElementById("ui-s1-desc").textContent = t.s1Desc;
      document.getElementById("ui-s1-badge").textContent = t.s1Badge;

      document.getElementById("ui-s2-selected-label").textContent = t.s2SelectedLabel;
      document.getElementById("ui-s2-guide").textContent = t.s2Guide;
      document.getElementById("ui-s2-task-header").querySelector("span:last-child").textContent = t.s2TaskHeader;
      document.getElementById("ui-s2-loc-header").querySelector("span:last-child").textContent = t.s2LocHeader;
      document.getElementById("ui-s2-bldg-label").textContent = t.s2BldgLabel;
      document.getElementById("ui-s2-floor-label").textContent = t.s2FloorLabel;
      document.getElementById("ui-s2-next-btn").textContent = t.s2NextBtn;

      document.getElementById("ui-s3-badge").textContent = t.s3Badge;
      document.getElementById("ui-s3-title").textContent = t.s3Title;
      document.getElementById("ui-fmt-thermal").textContent = t.fmtThermal;
      document.getElementById("ui-fmt-a4").textContent = t.fmtA4;
      const saveImgBtnEl = document.getElementById("ui-save-img-btn");
      if (saveImgBtnEl) saveImgBtnEl.textContent = t.saveImgBtn;
      document.getElementById("ui-print-btn").textContent = t.printBtn;
      document.getElementById("ui-guide-title").textContent = t.guideTitle;
      document.getElementById("ui-card-selected-title").textContent = t.cardSelectedTitle;
      document.getElementById("ui-sum-trade-lbl").textContent = t.sumTradeLbl;
      document.getElementById("ui-sum-task-lbl").textContent = t.sumTaskLbl;
      document.getElementById("ui-sum-loc-lbl").textContent = t.sumLocLbl;

      renderTradeGrid();
      if (currentStep >= 2 && selectedTradeId) {
        const trade = appData.trades.find((tr) => tr.id === selectedTradeId);
        if (trade) {
          document.getElementById("selected-trade-title").textContent = getTradeDisplayName(trade);
          renderTaskList(trade);
        }
      }
      if (currentStep === 3) renderOutputs();
    }

    function renderTradeGrid() {
      const grid = document.getElementById("trade-grid");
      if (!grid) return;
      grid.innerHTML = "";
      document.getElementById("header-site-name").textContent = appData.siteName;

      appData.trades.forEach((trade) => {
        const displayName = getTradeDisplayName(trade);
        const subName = currentLang !== "ko" ? trade.name : trade.desc || "";
        const totalTaskHr = (trade.tasks || []).reduce((acc, tk) => acc + (tk.highRiskRefs || []).length, 0);
        const opCount = (trade.workerOpinions || []).length;

        const card = document.createElement("button");
        card.type = "button";
        card.onclick = () => selectTrade(trade.id);
        card.className = "touch-btn bg-white hover:bg-[#F47F3F]/10 border-2 border-slate-200 hover:border-[#F47F3F] rounded-3xl p-5 sm:p-6 shadow-sm hover:shadow-md flex flex-col items-center text-center gap-3 group relative";
        card.innerHTML = `
          <div class="absolute top-3 right-3 flex flex-col items-end gap-1">
            ${totalTaskHr > 0 ? `<span class="px-2 py-0.5 rounded-full bg-[#F47F3F]/15 text-[#E06A2B] text-[10px] font-black">상등급 ${totalTaskHr}</span>` : ""}
            ${opCount > 0 ? `<span class="px-2 py-0.5 rounded-full bg-[#242A5C]/10 text-[#242A5C] text-[10px] font-black">의견 ${opCount}</span>` : ""}
          </div>
          <div class="w-16 h-16 sm:w-20 sm:h-20 rounded-2xl ${trade.color || "bg-[#242A5C]"} text-white flex items-center justify-center text-3xl sm:text-4xl shadow-md group-hover:scale-105 transition-transform">
            <i class="fa-solid ${trade.icon || "fa-helmet-safety"}"></i>
          </div>
          <div>
            <div class="text-lg sm:text-xl font-black text-[#242A5C] leading-tight">${displayName}</div>
            <div class="text-xs sm:text-sm text-slate-500 font-medium mt-1">${subName}</div>
          </div>
          <span class="mt-auto inline-flex items-center gap-1 text-xs font-bold px-3 py-1 rounded-full bg-slate-100 text-[#242A5C] group-hover:bg-[#242A5C] group-hover:text-[#F47F3F]">
            ${trade.tasks.length}개 작업 <i class="fa-solid fa-chevron-right text-[10px]"></i>
          </span>
        `;
        grid.appendChild(card);
      });
    }

    function selectTrade(tradeId) {
      selectedTradeId = tradeId;
      selectedTaskId = null;
      const trade = appData.trades.find((t) => t.id === tradeId);
      if (!trade) return;

      document.getElementById("selected-trade-title").textContent = getTradeDisplayName(trade);
      renderTaskList(trade);
      renderLocationSelectors();
      updateNextButtonState();
      goToStep(2);
    }

    function renderTaskList(trade) {
      const container = document.getElementById("task-list");
      container.innerHTML = "";

      if (!trade.tasks || trade.tasks.length === 0) {
        container.innerHTML = `<div class="p-6 text-center text-slate-500 font-bold bg-slate-50 rounded-2xl border border-dashed border-slate-300">등록된 세부 작업이 없습니다. [관리자 편집]에서 작업을 추가해 주세요.</div>`;
        return;
      }

      trade.tasks.forEach((task) => {
        const isSelected = task.id === selectedTaskId;
        const displayTaskName = getTaskDisplayName(task);
        const hazards = task.hazards.map((h) => translateText(h, currentLang));
        const hrCount = (task.highRiskRefs || []).length;

        const btn = document.createElement("button");
        btn.type = "button";
        btn.onclick = () => selectTask(task.id);
        btn.className = `touch-btn w-full text-left p-4 sm:p-5 rounded-2xl border-2 transition flex items-start justify-between gap-3 ${
          isSelected
            ? "bg-[#242A5C] text-white border-[#242A5C] shadow-lg"
            : "bg-slate-50 hover:bg-[#F47F3F]/10 text-[#242A5C] border-slate-200 hover:border-[#F47F3F]"
        }`;
        btn.innerHTML = `
          <div class="space-y-1.5">
            <div class="flex flex-wrap items-center gap-2">
              <span class="font-black text-base sm:text-lg ${isSelected ? "text-[#F47F3F]" : "text-[#242A5C]"}">
                ${displayTaskName}
              </span>
              ${hrCount > 0 ? `<span class="px-2 py-0.5 rounded-md text-[10px] font-black ${isSelected ? "bg-[#F47F3F] text-white" : "bg-[#F47F3F]/15 text-[#E06A2B]"}">상등급 ${hrCount}건 연계</span>` : ""}
            </div>
            <div class="text-xs sm:text-sm ${isSelected ? "text-indigo-100" : "text-slate-600"}">
              핵심위험: ${hazards[0] || "-"}
            </div>
          </div>
          <div class="w-7 h-7 rounded-full flex items-center justify-center shrink-0 mt-0.5 ${
            isSelected ? "bg-[#F47F3F] text-white" : "bg-white border border-slate-300 text-transparent"
          }">
            <i class="fa-solid fa-check text-sm font-black"></i>
          </div>
        `;
        container.appendChild(btn);
      });
    }

    function selectTask(taskId) {
      selectedTaskId = taskId;
      const trade = appData.trades.find((t) => t.id === selectedTradeId);
      if (trade) renderTaskList(trade);
      updateNextButtonState();
    }

    function renderLocationSelectors() {
      const bGrid = document.getElementById("building-grid");
      const fGrid = document.getElementById("floor-grid");
      bGrid.innerHTML = "";
      fGrid.innerHTML = "";

      appData.buildings.forEach((b) => {
        const active = b === selectedBuilding;
        const btn = document.createElement("button");
        btn.type = "button";
        btn.onclick = () => {
          selectedBuilding = b;
          renderLocationSelectors();
        };
        btn.className = `touch-btn py-2.5 px-2 rounded-xl text-xs sm:text-sm font-bold border-2 ${
          active ? "bg-[#242A5C] text-[#F47F3F] border-[#242A5C] shadow" : "bg-slate-50 text-slate-700 border-slate-200 hover:bg-[#F47F3F]/10"
        }`;
        btn.textContent = b;
        bGrid.appendChild(btn);
      });

      appData.floors.forEach((f) => {
        const active = f === selectedFloor;
        const btn = document.createElement("button");
        btn.type = "button";
        btn.onclick = () => {
          selectedFloor = f;
          renderLocationSelectors();
        };
        btn.className = `touch-btn py-2.5 px-2 rounded-xl text-xs sm:text-sm font-bold border-2 ${
          active ? "bg-[#242A5C] text-[#F47F3F] border-[#242A5C] shadow" : "bg-slate-50 text-slate-700 border-slate-200 hover:bg-[#F47F3F]/10"
        }`;
        btn.textContent = f;
        fGrid.appendChild(btn);
      });
    }

    function updateNextButtonState() {
      const btn = document.getElementById("btn-to-preview");
      if (selectedTaskId) {
        btn.disabled = false;
        btn.className = "touch-btn w-full py-4 rounded-2xl font-black text-lg artera-orange-gradient hover:opacity-95 text-white shadow-lg flex items-center justify-center gap-2 cursor-pointer";
      } else {
        btn.disabled = true;
        btn.className = "touch-btn w-full py-4 rounded-2xl font-black text-lg bg-slate-300 text-slate-500 cursor-not-allowed shadow-md flex items-center justify-center gap-2";
      }
    }

    function goToStep(step) {
      if (step === 2 && !selectedTradeId) return;
      if (step === 3 && (!selectedTradeId || !selectedTaskId)) return;

      currentStep = step;
      document.getElementById("view-step-1").classList.toggle("hidden", step !== 1);
      document.getElementById("view-step-2").classList.toggle("hidden", step !== 2);
      document.getElementById("view-step-3").classList.toggle("hidden", step !== 3);

      const p1 = document.getElementById("step-pill-1");
      const p2 = document.getElementById("step-pill-2");
      const p3 = document.getElementById("step-pill-3");

      p1.className = `flex items-center gap-2 px-4 py-2 rounded-full font-bold text-sm ${
        step === 1 ? "bg-[#242A5C] text-white shadow" : "bg-slate-200 text-[#242A5C]"
      }`;

      if (selectedTradeId) {
        p2.disabled = false;
        p2.className = `flex items-center gap-2 px-4 py-2 rounded-full font-bold text-sm cursor-pointer ${
          step === 2 ? "bg-[#242A5C] text-white shadow" : "bg-slate-200 text-[#242A5C]"
        }`;
      } else {
        p2.disabled = true;
        p2.className = "flex items-center gap-2 px-4 py-2 rounded-full font-bold text-sm bg-slate-100 text-slate-400 cursor-not-allowed";
      }

      if (selectedTaskId) {
        p3.disabled = false;
        p3.className = `flex items-center gap-2 px-4 py-2 rounded-full font-bold text-sm cursor-pointer ${
          step === 3 ? "bg-[#242A5C] text-white shadow" : "bg-slate-200 text-[#242A5C]"
        }`;
      } else {
        p3.disabled = true;
        p3.className = "flex items-center gap-2 px-4 py-2 rounded-full font-bold text-sm bg-slate-100 text-slate-400 cursor-not-allowed";
      }

      window.scrollTo({ top: 0, behavior: "smooth" });
    }

    function resetKiosk() {
      selectedTradeId = null;
      selectedTaskId = null;
      goToStep(1);
    }

    function proceedToPreview() {
      if (!selectedTradeId || !selectedTaskId) return;
      renderOutputs();
      goToStep(3);
    }

    function renderOutputs() {
      const trade = appData.trades.find((t) => t.id === selectedTradeId);
      const task = trade ? trade.tasks.find((tk) => tk.id === selectedTaskId) : null;
      if (!trade || !task) return;

      const t = UI_STRINGS[currentLang];
      const now = new Date();
      const dtStr = `${now.getFullYear()}-${String(now.getMonth() + 1).padStart(2, "0")}-${String(now.getDate()).padStart(2, "0")} ${String(now.getHours()).padStart(2, "0")}:${String(now.getMinutes()).padStart(2, "0")}`;

      const tradeName = getTradeDisplayName(trade);
      const taskName = getTaskDisplayName(task);
      const locStr = `${selectedBuilding} / ${selectedFloor}`;
      const hazards = task.hazards.map((h) => translateText(h, currentLang));
      const measures = task.measures.map((m) => translateText(m, currentLang));
      const ppeStr = task.ppe.map((p) => translateText(p, currentLang)).join(" · ");

      document.getElementById("summary-trade").textContent = tradeName;
      document.getElementById("summary-task").textContent = taskName;
      document.getElementById("summary-location").textContent = locStr;

      document.getElementById("rcpt-site-name").textContent = appData.siteName;
      document.getElementById("rcpt-doc-title").textContent = t.docTitle;
      document.getElementById("rcpt-datetime").textContent = dtStr;
      document.getElementById("rcpt-lbl-trade").textContent = t.lblTrade;
      document.getElementById("rcpt-lbl-loc").textContent = t.lblLoc;
      document.getElementById("rcpt-lbl-task").textContent = t.lblTask;
      document.getElementById("rcpt-trade").textContent = tradeName;
      document.getElementById("rcpt-location").textContent = locStr;
      document.getElementById("rcpt-task").textContent = taskName;

      document.getElementById("rcpt-lbl-hazard").textContent = t.lblHazard;
      document.getElementById("rcpt-hazards").innerHTML = hazards
        .slice(0, 3)
        .map((h, i) => `<li>${i + 1}. ${h}</li>`)
        .join("");

      document.getElementById("rcpt-lbl-measure").textContent = t.lblMeasure;
      document.getElementById("rcpt-measures").innerHTML = measures
        .slice(0, 3)
        .map((m) => `<li>✔ ${m}</li>`)
        .join("");

      document.getElementById("rcpt-lbl-ppe").textContent = t.lblPpe;
      document.getElementById("rcpt-ppe").textContent = ppeStr;

      // 선택한 세부작업 전용 상(上)등급 중점 위험요인 + 공종 근로자 의견청취 분리 표기
      const taskHighRisks = Array.isArray(task.highRiskRefs) && task.highRiskRefs.length > 0
        ? task.highRiskRefs
        : (trade.highRiskRefs || []);
      const opinions = trade.workerOpinions || [];

      const rcptHrBox = document.getElementById("rcpt-highrisk-box");
      const a4HrBox = document.getElementById("a4-highrisk-box");

      if (taskHighRisks.length > 0 || opinions.length > 0) {
        rcptHrBox.classList.remove("hidden");
        a4HrBox.classList.remove("hidden");
        document.getElementById("rcpt-lbl-highrisk").textContent = t.lblHighrisk;
        document.getElementById("a4-lbl-highrisk").textContent = t.lblHighrisk;

        const hrHtmlItems = taskHighRisks
          .slice(0, 4)
          .map((hr) => `<li>• <strong>[상] ${translateText(hr.hazard, currentLang)}</strong> → ${translateText(hr.measure, currentLang)}</li>`);

        const opHtmlItems = opinions
          .slice(0, 2)
          .map((op) => `<li><strong>(근로자 의견청취: ${op.opinion})</strong></li>`);

        const combinedHtml = [...hrHtmlItems, ...opHtmlItems].join("");
        document.getElementById("rcpt-highrisk-list").innerHTML = combinedHtml;
        document.getElementById("a4-highrisk-list").innerHTML = combinedHtml;
      } else {
        rcptHrBox.classList.add("hidden");
        a4HrBox.classList.add("hidden");
      }

      document.getElementById("rcpt-lbl-tbm").textContent = t.lblTbm;
      document.getElementById("rcpt-lbl-worker").textContent = t.lblWorker;
      document.getElementById("rcpt-lbl-sign").textContent = t.lblSign;
      document.getElementById("rcpt-slogan").textContent = appData.slogan;

      const qrUrl = getQrImageUrl();
      document.getElementById("rcpt-qr-img").src = qrUrl;
      document.getElementById("rcpt-qr-label").textContent = appData.qrLabel;
      document.getElementById("rcpt-qr-sub").textContent = t.qrSub;

      document.getElementById("a4-site-name").textContent = appData.siteName;
      document.getElementById("a4-doc-title").textContent = t.a4DocTitle;
      document.getElementById("a4-datetime").textContent = dtStr;
      document.getElementById("a4-lang-badge").textContent = `언어: ${currentLang.toUpperCase()}`;
      document.getElementById("a4-trade").textContent = tradeName;
      document.getElementById("a4-location").textContent = locStr;
      document.getElementById("a4-task").textContent = taskName;
      document.getElementById("a4-ppe").textContent = ppeStr;
      document.getElementById("a4-slogan").textContent = appData.slogan;
      document.getElementById("a4-qr-img").src = qrUrl;
      document.getElementById("a4-qr-label").textContent = appData.qrLabel;

      const tbody = document.getElementById("a4-table-body");
      tbody.innerHTML = "";
      for (let i = 0; i < 3; i++) {
        const h = hazards[i] || "-";
        const m = measures[i] || "-";
        const tr = document.createElement("tr");
        tr.className = "border-b border-black";
        tr.innerHTML = `
          <td class="p-1.5 border-r border-black text-center font-black">${i + 1}</td>
          <td class="p-1.5 border-r border-black font-bold">${h}</td>
          <td class="p-1.5">${m}</td>
        `;
        tbody.appendChild(tr);
      }
    }

    function setPaperFormat(fmt) {
      currentPaperFormat = fmt;
      const thermalArea = document.getElementById("thermal-print-area");
      const a4Area = document.getElementById("a4-print-area");
      const btnThermal = document.getElementById("fmt-btn-thermal");
      const btnA4 = document.getElementById("fmt-btn-a4");
      const caption = document.getElementById("preview-format-caption");

      if (fmt === "a4") {
        document.body.classList.remove("print-mode-thermal");
        document.body.classList.add("print-mode-a4");
        thermalArea.classList.add("hidden");
        a4Area.classList.remove("hidden");
        btnA4.className = "px-3.5 py-2 rounded-xl text-xs sm:text-sm font-black bg-[#242A5C] text-[#F47F3F] shadow transition";
        btnThermal.className = "px-3.5 py-2 rounded-xl text-xs sm:text-sm font-bold text-slate-600 hover:text-[#242A5C] transition";
        if (caption) caption.textContent = "실제 인쇄 미리보기 (A4 일반용지 한 장 규격)";
      } else {
        document.body.classList.remove("print-mode-a4");
        document.body.classList.add("print-mode-thermal");
        a4Area.classList.add("hidden");
        thermalArea.classList.remove("hidden");
        btnThermal.className = "px-3.5 py-2 rounded-xl text-xs sm:text-sm font-black bg-[#242A5C] text-[#F47F3F] shadow transition";
        btnA4.className = "px-3.5 py-2 rounded-xl text-xs sm:text-sm font-bold text-slate-600 hover:text-[#242A5C] transition";
        if (caption) caption.textContent = "실제 인쇄 미리보기 (80mm 감열 영수증 규격)";
      }
    }

    function printCurrentFormat() {
      renderOutputs();
      const label = currentPaperFormat === "a4" ? "A4 용지" : "80mm 감열 영수증";
      showToast(`${label} 규격으로 인쇄 창을 엽니다.`, "success");
      setTimeout(() => window.print(), 250);
    }

    async function saveResultAs50x80Image() {
      renderOutputs();
      const trade = appData.trades.find((t) => t.id === selectedTradeId);
      const task = trade ? trade.tasks.find((tk) => tk.id === selectedTaskId) : null;
      if (!trade || !task) {
        showToast("먼저 공종과 세부작업을 선택해 주세요.", "error");
        return;
      }

      showToast("50×80 초선명 결과지 이미지를 생성하고 있습니다...", "info");

      try {
        // 50mm x 80mm 비율(5:8) 초고해상도 Canvas (1000 x 1600 px) 직접 렌더링
        const W = 1000;
        const H = 1600;
        const canvas = document.createElement("canvas");
        canvas.width = W;
        canvas.height = H;
        const ctx = canvas.getContext("2d");

        // 순백색 배경 (열전사 라벨프린터 최적화)
        ctx.fillStyle = "#ffffff";
        ctx.fillRect(0, 0, W, H);

        // 외곽 굵은 테두리
        const pad = 28;
        ctx.strokeStyle = "#000000";
        ctx.lineWidth = 6;
        ctx.strokeRect(pad, pad, W - pad * 2, H - pad * 2);

        // 텍스트 줄바꿈 헬퍼 함수
        const wrapLines = (text, maxWidth, font) => {
          ctx.font = font;
          const words = String(text || "").split("");
          const lines = [];
          let current = "";
          for (let i = 0; i < words.length; i++) {
            const ch = words[i];
            if (ch === "\n") {
              lines.push(current);
              current = "";
              continue;
            }
            const test = current + ch;
            if (ctx.measureText(test).width > maxWidth && current.length > 0) {
              lines.push(current);
              current = ch;
            } else {
              current = test;
            }
          }
          if (current) lines.push(current);
          return lines;
        };

        let y = pad + 26;
        const innerX = pad + 24;
        const innerW = W - (pad + 24) * 2;

        // 1. 상단 헤더 (현장명 + 타이틀)
        ctx.fillStyle = "#000000";
        ctx.font = "900 28px 'Noto Sans KR', sans-serif";
        ctx.textAlign = "center";
        ctx.fillText(appData.siteName || "금호건설 시흥거모 A-6BL", W / 2, y + 26);
        y += 42;

        ctx.fillStyle = "#000000";
        ctx.fillRect(innerX, y, innerW, 58);
        ctx.fillStyle = "#ffffff";
        ctx.font = "900 32px 'Noto Sans KR', sans-serif";
        ctx.fillText("금일 작업 위험성평가 안내지", W / 2, y + 40);
        y += 72;

        const now = new Date();
        const dtStr = `${now.getFullYear()}-${String(now.getMonth() + 1).padStart(2, "0")}-${String(now.getDate()).padStart(2, "0")} ${String(now.getHours()).padStart(2, "0")}:${String(now.getMinutes()).padStart(2, "0")}`;
        ctx.fillStyle = "#000000";
        ctx.font = "700 24px 'JetBrains Mono', 'Noto Sans KR', sans-serif";
        ctx.fillText(`출력일시: ${dtStr}`, W / 2, y + 18);
        y += 32;

        // 구분선
        ctx.lineWidth = 4;
        ctx.beginPath();
        ctx.moveTo(innerX, y);
        ctx.lineTo(innerX + innerW, y);
        ctx.stroke();
        y += 28;

        // 2. 공종 / 작업위치 / 세부작업 정보 (큰 글씨, 고대비)
        ctx.textAlign = "left";
        const tradeName = getTradeDisplayName(trade);
        const taskName = getTaskDisplayName(task);
        const locStr = `${selectedBuilding} / ${selectedFloor}`;

        ctx.font = "900 26px 'Noto Sans KR', sans-serif";
        ctx.fillText(`■ 공종: ${tradeName}`, innerX, y + 22);
        y += 38;

        ctx.fillText(`■ 위치: ${locStr}`, innerX, y + 22);
        y += 38;

        const taskLines = wrapLines(`■ 작업: ${taskName}`, innerW, "900 28px 'Noto Sans KR', sans-serif");
        taskLines.slice(0, 2).forEach((ln) => {
          ctx.fillText(ln, innerX, y + 24);
          y += 36;
        });
        y += 8;

        // 3. 핵심 유해·위험요인 TOP 3
        ctx.fillStyle = "#000000";
        ctx.fillRect(innerX, y, innerW, 44);
        ctx.fillStyle = "#ffffff";
        ctx.font = "900 26px 'Noto Sans KR', sans-serif";
        ctx.fillText(" [중점 유해·위험요인 TOP 3]", innerX + 8, y + 31);
        y += 56;

        ctx.fillStyle = "#000000";
        const hazards = task.hazards.map((h) => translateText(h, currentLang)).slice(0, 3);
        hazards.forEach((h, idx) => {
          const lines = wrapLines(`${idx + 1}. ${h}`, innerW - 10, "900 25px 'Noto Sans KR', sans-serif");
          lines.slice(0, 2).forEach((ln) => {
            ctx.fillText(ln, innerX + 6, y + 22);
            y += 33;
          });
          y += 4;
        });
        y += 8;

        // 4. 작업 전 필수 안전조치
        ctx.fillStyle = "#000000";
        ctx.fillRect(innerX, y, innerW, 44);
        ctx.fillStyle = "#ffffff";
        ctx.font = "900 26px 'Noto Sans KR', sans-serif";
        ctx.fillText(" [작업 전 필수 안전조치]", innerX + 8, y + 31);
        y += 56;

        ctx.fillStyle = "#000000";
        const measures = task.measures.map((m) => translateText(m, currentLang)).slice(0, 3);
        measures.forEach((m) => {
          const lines = wrapLines(`✔ ${m}`, innerW - 10, "700 24px 'Noto Sans KR', sans-serif");
          lines.slice(0, 2).forEach((ln) => {
            ctx.fillText(ln, innerX + 6, y + 21);
            y += 32;
          });
          y += 4;
        });
        y += 10;

        // 5. 필수 보호구 박스
        const ppeStr = task.ppe.map((p) => translateText(p, currentLang)).join(" · ");
        ctx.lineWidth = 3;
        ctx.strokeRect(innerX, y, innerW, 74);
        ctx.font = "900 23px 'Noto Sans KR', sans-serif";
        ctx.fillText(" [필수 착용 개인보호구]", innerX + 10, y + 28);
        const ppeLines = wrapLines(ppeStr, innerW - 24, "900 24px 'Noto Sans KR', sans-serif");
        ctx.fillText(ppeLines[0] || "-", innerX + 14, y + 60);
        y += 92;

        // 6. 근로자 서명 확인란
        ctx.font = "900 24px 'Noto Sans KR', sans-serif";
        ctx.fillText("□ 작업 전 TBM 교육 참석 확인   [    ]", innerX, y + 22);
        y += 40;
        ctx.fillText("작업자 성명: _________________  (서명)", innerX, y + 22);
        y += 38;

        // 구분선
        ctx.lineWidth = 4;
        ctx.beginPath();
        ctx.moveTo(innerX, y);
        ctx.lineTo(innerX + innerW, y);
        ctx.stroke();
        y += 16;

        // 7. 하단 슬로건 & 작업중지 QR
        ctx.textAlign = "center";
        const sloganLines = wrapLines(appData.slogan || "위험 발견 시 즉시 작업중지!", innerW, "900 23px 'Noto Sans KR', sans-serif");
        sloganLines.slice(0, 2).forEach((ln) => {
          ctx.fillText(ln, W / 2, y + 22);
          y += 30;
        });

        // QR 이미지 그리기 (가능한 공간에 맞춰 중앙 배치)
        const qrImgEl = document.getElementById("rcpt-qr-img");
        const remainH = H - pad - 44 - y;
        const qrSize = Math.max(130, Math.min(200, remainH - 12));
        if (qrImgEl && qrImgEl.complete && qrImgEl.naturalWidth > 0) {
          try {
            ctx.strokeStyle = "#000000";
            ctx.lineWidth = 3;
            ctx.strokeRect(W / 2 - qrSize / 2 - 6, y + 4, qrSize + 12, qrSize + 12);
            ctx.drawImage(qrImgEl, W / 2 - qrSize / 2, y + 10, qrSize, qrSize);
          } catch (e) {}
        }

        ctx.font = "900 25px 'Noto Sans KR', sans-serif";
        ctx.fillText(appData.qrLabel || "시흥거모A6 (작업중지)", W / 2, H - pad - 14);

        // PNG 다운로드 실행
        const safeName = (task.name || "위험성평가").replace(/[\\/:*?"<>|\s]+/g, "_");
        const dateStr = now.toISOString().slice(0, 10);
        const link = document.createElement("a");
        link.download = `50x80_결과지_${safeName}_${dateStr}.png`;
        link.href = canvas.toDataURL("image/png");
        link.click();

        showToast("50×80 초선명 결과지 이미지(1000×1600 PNG)가 저장되었습니다!", "success");
      } catch (err) {
        console.error(err);
        showToast("결과지 이미지 저장 중 오류가 발생했습니다.", "error");
      }
    }

    // =========================================================
    // 관리자 모달 인증 · 비밀번호 변경 · PDF 상등급 세부작업별 추출
    // =========================================================
    function openAdminModal() {
      const authModal = document.getElementById("admin-auth-modal");
      const authInput = document.getElementById("admin-auth-input");
      if (authModal && authInput) {
        authInput.value = "";
        authModal.classList.remove("hidden");
        setTimeout(() => authInput.focus(), 50);
      }
    }

    function closeAdminAuthModal() {
      const authModal = document.getElementById("admin-auth-modal");
      if (authModal) authModal.classList.add("hidden");
    }

    function submitAdminAuth() {
      const authInput = document.getElementById("admin-auth-input");
      const entered = authInput ? authInput.value : "";
      if (entered !== getAdminPassword()) {
        showToast("관리자 비밀번호가 일치하지 않습니다.", "error");
        if (authInput) {
          authInput.value = "";
          authInput.focus();
        }
        return;
      }
      closeAdminAuthModal();
      document.getElementById("admin-modal").classList.remove("hidden");
      refreshAdminTradeDropdowns();
      renderAdminTradeList();
      renderAdminOpinionList();
      loadSiteSettingsToForm();
      switchAdminTab("pdf");
    }

    function changeAdminPassword() {
      const curEl = document.getElementById("pw-current");
      const newEl = document.getElementById("pw-new");
      const confEl = document.getElementById("pw-confirm");

      const curVal = curEl.value;
      const newVal = newEl.value.trim();
      const confVal = confEl.value.trim();

      if (curVal !== getAdminPassword()) {
        showToast("현재 비밀번호가 올바르지 않습니다.", "error");
        curEl.focus();
        return;
      }
      if (newVal.length < 4) {
        showToast("새 비밀번호는 4자리 이상 입력해 주세요.", "error");
        newEl.focus();
        return;
      }
      if (newVal !== confVal) {
        showToast("새 비밀번호와 확인 입력값이 일치하지 않습니다.", "error");
        confEl.focus();
        return;
      }

      localStorage.setItem(ADMIN_PW_KEY, newVal);
      curEl.value = "";
      newEl.value = "";
      confEl.value = "";
      showToast("관리자 비밀번호가 안전하게 변경되었습니다!", "success");
    }

    function closeAdminModal() {
      document.getElementById("admin-modal").classList.add("hidden");
      renderTradeGrid();
      if (currentStep === 3) renderOutputs();
    }

    function switchAdminTab(tabName) {
      ["pdf", "opinion", "trades", "tasks", "site"].forEach((t) => {
        const panel = document.getElementById(`admin-tab-${t}`);
        const btn = document.getElementById(`admin-tab-btn-${t}`);
        if (panel) panel.classList.toggle("hidden", t !== tabName);
        if (btn) {
          btn.className =
            t === tabName
              ? "admin-tab-btn px-4 py-2.5 rounded-t-xl font-black text-xs sm:text-sm bg-slate-100 text-[#F47F3F] border-t-2 border-x border-slate-200"
              : "admin-tab-btn px-4 py-2.5 rounded-t-xl font-bold text-xs sm:text-sm text-slate-600 hover:text-[#242A5C]";
        }
      });
    }

    function matchExistingTradeId(text, headerContext = "") {
      const combined = `${headerContext} ${text}`;
      const normalized = combined.replace(/\s+/g, "").toLowerCase();

      const customSorted = [...appData.trades].sort((a, b) => b.name.length - a.name.length);
      for (const tr of customSorted) {
        const cleanTradeName = tr.name.replace(/\s+/g, "").toLowerCase();
        if (cleanTradeName.length >= 2 && normalized.includes(cleanTradeName)) {
          return tr.id;
        }
      }

      const keywordRules = [
        { keywords: ["양수", "세륜", "보통인부", "집수정", "슬러지"], names: ["보통인부", "양수", "세륜"] },
        { keywords: ["신호수", "유도원", "경광봉"], names: ["신호수"] },
        { keywords: ["항타", "천공", "phc파일", "파일"], names: ["파일 항타"] },
        { keywords: ["로더", "굴착기", "토공", "덤프"], names: ["로더", "토공"] }
      ];

      for (const rule of keywordRules) {
        if (rule.keywords.some((kw) => normalized.includes(kw))) {
          const found = appData.trades.find((t) =>
            rule.names.some((nm) => t.name.replace(/\s+/g, "").includes(nm.replace(/\s+/g, "")))
          );
          if (found) return found.id;
        }
      }
      return appData.trades[0] ? appData.trades[0].id : "piling";
    }

    function inferSubTaskLabel(lineText, tradeId) {
      const m = lineText.match(/\(([^()]{2,26})\)/);
      if (m && m[1]) {
        return m[1].trim();
      }
      if (/양수|수중펌프|집수정|배수/.test(lineText)) return "양수 작업 (배수펌프·집수정)";
      if (/세륜|침전조|슬러지/.test(lineText)) return "세륜장 관리 (차량유도·준설)";
      if (/신호수|유도/.test(lineText)) return "전담 신호수 유도 작업";
      if (/굴착기|터파기/.test(lineText)) return "굴착기 터파기·상차 작업";
      if (/로더/.test(lineText)) return "로더 토사 상차·운반";
      if (/항타|천공|파일/.test(lineText)) return "PHC 파일 항타·천공 작업";
      const trade = appData.trades.find((t) => t.id === tradeId);
      return trade ? `${trade.name} 중점 세부작업` : "신규 세부작업";
    }

    async function handlePdfUpload(event) {
      const file = event.target.files[0];
      if (!file) return;

      const statusEl = document.getElementById("pdf-parse-status");
      statusEl.textContent = `'${file.name}' PDF 문서를 분석하여 상(上)등급 항목을 추출하고 있습니다...`;

      try {
        if (!window.pdfjsLib) {
          throw new Error("PDF 분석 라이브러리를 불러오지 못했습니다.");
        }
        const arrayBuffer = await file.arrayBuffer();
        const pdf = await window.pdfjsLib.getDocument({ data: arrayBuffer }).promise;
        let fullText = "";

        for (let pageNum = 1; pageNum <= pdf.numPages; pageNum++) {
          const page = await pdf.getPage(pageNum);
          const content = await page.getTextContent();
          let lastY = null;
          let pageLines = [];
          let currentLine = [];

          content.items.forEach((item) => {
            const y = item.transform ? Math.round(item.transform[5]) : null;
            if (lastY !== null && y !== null && Math.abs(y - lastY) > 4) {
              pageLines.push(currentLine.join(" ").trim());
              currentLine = [];
            }
            if (item.str && item.str.trim()) {
              currentLine.push(item.str.trim());
            }
            if (y !== null) lastY = y;
          });
          if (currentLine.length > 0) pageLines.push(currentLine.join(" ").trim());
          fullText += `\n--- [Page ${pageNum}] ---\n` + pageLines.join("\n");
        }

        document.getElementById("pdf-raw-text-preview").textContent = fullText.trim() || "(추출된 텍스트 없음)";
        extractedPdfItems = parseHighRiskItemsFromPdf(fullText);

        if (extractedPdfItems.length === 0) {
          statusEl.textContent = "PDF에서 위험요인 표 행을 찾지 못했습니다. [전 공종 상등급 추출 테스트]를 눌러 구조를 확인해 보세요.";
          return;
        }

        const highCount = extractedPdfItems.filter((x) => x.isHighRisk).length;
        statusEl.textContent = `'${file.name}' 분석 완료! 전체 ${extractedPdfItems.length}건 중 상(上)등급 ${highCount}건이 추출되었습니다.`;
        showAllExtractedPdf = highCount === 0;
        renderPdfReviewTable();
      } catch (err) {
        console.error(err);
        statusEl.textContent = "PDF 분석 중 오류가 발생했습니다. 텍스트가 포함된 PDF 파일인지 확인해 주세요.";
        showToast("PDF 분석에 실패했습니다.", "error");
      }
      event.target.value = "";
    }

    function parseHighRiskItemsFromPdf(rawText) {
      const lines = rawText
        .split(/\r?\n/)
        .map((l) => l.replace(/\s+/g, " ").trim())
        .filter((l) => l.length > 0 && !l.startsWith("--- [Page"));

      const results = [];
      let currentHeader = "";

      for (let i = 0; i < lines.length; i++) {
        const line = lines[i];
        if (/^(1\.|2\.|3\.|4\.|5\.|■|【)/.test(line) && line.length < 45) {
          currentHeader = line;
        }

        const windowBlock = lines.slice(i, Math.min(i + 4, lines.length)).join(" ");
        const hasGradeToken = /(\[\s*상\s*\]|\(\s*상\s*\)|상등급|위험성\s*상|\b상\b|\[\s*중\s*\]|중등급|\[\s*하\s*\]|하등급)/.test(line);
        const hasHazardKeyword = /(위험|추락|전도|협착|충돌|낙하|감전|붕괴|질식|화재|끼임|맞음|부딪힘|미끄러짐|익수)/.test(line);

        if (!hasGradeToken && !hasHazardKeyword) continue;
        if (line.length < 8) continue;

        const isHigh = /(\[\s*상\s*\]|\(\s*상\s*\)|상등급|위험성\s*상|\s상\s)/.test(windowBlock);
        const isMed = !isHigh && /(\[\s*중\s*\]|\(\s*중\s*\)|중등급|\s중\s)/.test(windowBlock);
        const grade = isHigh ? "상" : isMed ? "중" : "하";

        let cleaned = line
          .replace(/(\[\s*(상|중|하)\s*\]|\(\s*(상|중|하)\s*\)|(상|중|하)등급)/g, " ")
          .replace(/\s+/g, " ")
          .trim();

        if (cleaned.length < 6) continue;

        let hazard = cleaned;
        let measure = "작업 전 안전점검 및 전담 신호수·개인보호구 착용 철저";

        const splitMatch = cleaned.match(/(.+?위험)\s+(.+)/);
        if (splitMatch) {
          hazard = splitMatch[1].trim();
          measure = splitMatch[2].trim();
        } else if (i + 1 < lines.length && lines[i + 1].length >= 6 && !/(위험|상등급|중등급)/.test(lines[i + 1])) {
          measure = lines[i + 1].replace(/(상등급|중등급|하등급)/g, "").trim();
        }

        const matchedTradeId = matchExistingTradeId(windowBlock, currentHeader);
        const subTaskLabel = inferSubTaskLabel(windowBlock, matchedTradeId);

        if (!results.some((r) => r.hazard === hazard)) {
          results.push({
            id: "pdf-" + Date.now() + "-" + i,
            checked: isHigh,
            isHighRisk: isHigh,
            grade,
            tradeId: matchedTradeId,
            targetTaskId: "__NEW__",
            newTaskName: subTaskLabel,
            hazard,
            measure
          });
        }
      }
      return results;
    }

    function loadSamplePdfExtraction() {
      extractedPdfItems = [
        {
          id: "smp-1",
          checked: true,
          isHighRisk: true,
          grade: "상",
          tradeId: matchExistingTradeId("파일 항타 작업"),
          targetTaskId: "__NEW__",
          newTaskName: "PHC 파일 항타 및 천공 작업",
          hazard: "연약지반 침하 및 아웃트리거 지지불량으로 항타기 전도 위험",
          measure: "항타기 이동·거치 구간 지반 다짐 및 강재 철판(복공판) 깔기 철저"
        },
        {
          id: "smp-2",
          checked: true,
          isHighRisk: true,
          grade: "상",
          tradeId: matchExistingTradeId("보통인부 양수 작업"),
          targetTaskId: "__NEW__",
          newTaskName: "양수 작업 (배수펌프 설치·가동)",
          hazard: "수중펌프 전원케이블 피복 손상 및 누전차단기 미작동으로 인한 감전 위험",
          measure: "고감도 누전차단기(30mA, 0.03초) 연결, 접지 시공 및 방수형 커넥터 사용"
        },
        {
          id: "smp-3",
          checked: true,
          isHighRisk: true,
          grade: "상",
          tradeId: matchExistingTradeId("보통인부 세륜장 관리"),
          targetTaskId: "__NEW__",
          newTaskName: "세륜장 관리 (차량 유도·준설)",
          hazard: "세륜기 진입·통과 중 덤프트럭 사각지대 내 보통인부(관리원) 협착·충돌 위험",
          measure: "관리원 전용 안전통로(가드레일) 확보 및 운전원 시야 내 정지선 외곽 수신호 유도"
        }
      ];
      showAllExtractedPdf = false;
      document.getElementById("pdf-parse-status").textContent = "샘플 상(上)등급 3건 추출 완료! 아래 표에서 공종 및 세부작업을 확인 후 반영하세요.";
      renderPdfReviewTable();
    }

    function toggleShowAllExtracted() {
      showAllExtractedPdf = !showAllExtractedPdf;
      renderPdfReviewTable();
    }

    function onPdfRowTradeChange(idx, newTradeId) {
      extractedPdfItems[idx].tradeId = newTradeId;
      extractedPdfItems[idx].targetTaskId = "__NEW__";
      renderPdfReviewTable();
    }

    function renderPdfReviewTable() {
      const box = document.getElementById("pdf-review-box");
      const tbody = document.getElementById("pdf-extracted-tbody");
      const countEl = document.getElementById("pdf-extracted-count");
      const toggleBtn = document.getElementById("btn-toggle-all-pdf");

      box.classList.remove("hidden");
      const visibleList = showAllExtractedPdf
        ? extractedPdfItems
        : extractedPdfItems.filter((item) => item.isHighRisk);

      countEl.textContent = visibleList.length;
      toggleBtn.textContent = showAllExtractedPdf
        ? `전체 ${extractedPdfItems.length}건 표시 중 (상등급만 보기)`
        : `현재: 상(上)등급만 표시 중 (전체 ${extractedPdfItems.length}건)`;

      tbody.innerHTML = "";
      visibleList.forEach((item) => {
        const realIdx = extractedPdfItems.findIndex((x) => x.id === item.id);
        const tradeOptions = appData.trades
          .map((t) => `<option value="${t.id}" ${t.id === item.tradeId ? "selected" : ""}>${t.name}</option>`)
          .join("");

        const targetTrade = appData.trades.find((t) => t.id === item.tradeId);
        const existingTaskOptions = (targetTrade ? targetTrade.tasks : [])
          .map((tk) => `<option value="${tk.id}" ${tk.id === item.targetTaskId ? "selected" : ""}>기존: ${tk.name}</option>`)
          .join("");

        const tr = document.createElement("tr");
        tr.innerHTML = `
          <td class="p-2 text-center">
            <input type="checkbox" ${item.checked ? "checked" : ""} onchange="extractedPdfItems[${realIdx}].checked = this.checked" class="w-4 h-4 accent-[#F47F3F]">
          </td>
          <td class="p-2 text-center">
            <span class="px-2 py-0.5 rounded font-black text-[11px] ${item.isHighRisk ? "bg-[#F47F3F] text-white" : "bg-slate-200 text-slate-700"}">${item.grade}</span>
          </td>
          <td class="p-2">
            <select onchange="onPdfRowTradeChange(${realIdx}, this.value)" class="w-full px-2 py-1 border border-slate-300 rounded font-bold bg-white">
              ${tradeOptions}
            </select>
          </td>
          <td class="p-2 space-y-1">
            <select onchange="extractedPdfItems[${realIdx}].targetTaskId = this.value; renderPdfReviewTable();" class="w-full px-2 py-1 border border-slate-300 rounded font-bold bg-white text-[11px]">
              <option value="__NEW__" ${item.targetTaskId === "__NEW__" ? "selected" : ""}>+ 새 세부작업 자동 생성</option>
              ${existingTaskOptions}
            </select>
            ${item.targetTaskId === "__NEW__" ? `<input type="text" value="${item.newTaskName.replace(/"/g, "&quot;")}" oninput="extractedPdfItems[${realIdx}].newTaskName = this.value" class="w-full px-2 py-1 border border-[#F47F3F] rounded text-[11px] font-bold bg-orange-50/40" placeholder="새 세부작업명">` : ""}
          </td>
          <td class="p-2 font-bold text-[#242A5C]">${item.hazard}</td>
          <td class="p-2 text-slate-700">${item.measure}</td>
        `;
        tbody.appendChild(tr);
      });
    }

    function applyPdfExtractedData() {
      const selected = extractedPdfItems.filter((item) => item.checked);
      if (selected.length === 0) {
        showToast("반영할 항목을 1개 이상 선택해 주세요.", "error");
        return;
      }

      const mode = document.getElementById("pdf-apply-mode").value;
      const clearedTasks = new Set();

      selected.forEach((item) => {
        const trade = appData.trades.find((t) => t.id === item.tradeId);
        if (!trade) return;

        let targetTask = null;
        if (item.targetTaskId && item.targetTaskId !== "__NEW__") {
          targetTask = trade.tasks.find((tk) => tk.id === item.targetTaskId);
        } else {
          const cleanName = (item.newTaskName || `${trade.name} 세부작업`).trim();
          targetTask = trade.tasks.find((tk) => tk.name === cleanName);
          if (!targetTask) {
            targetTask = {
              id: "task-pdf-" + Date.now() + "-" + Math.random().toString(36).slice(2, 6),
              name: cleanName,
              hazards: [],
              measures: [],
              highRiskRefs: [],
              ppe: ["안전모", "안전화", "신호수조끼"]
            };
            trade.tasks.push(targetTask);
          }
        }

        if (!targetTask) return;
        if (!Array.isArray(targetTask.highRiskRefs)) targetTask.highRiskRefs = [];

        if (mode === "replace" && !clearedTasks.has(targetTask.id)) {
          targetTask.highRiskRefs = [];
          clearedTasks.add(targetTask.id);
        }

        targetTask.highRiskRefs.push({
          id: "hr-" + Date.now() + "-" + Math.random().toString(36).slice(2, 6),
          hazard: item.hazard,
          measure: item.measure
        });

        if (targetTask.hazards.length < 3 && !targetTask.hazards.includes(item.hazard)) {
          targetTask.hazards.push(item.hazard);
        }
        if (targetTask.measures.length < 3 && !targetTask.measures.includes(item.measure)) {
          targetTask.measures.push(item.measure);
        }
      });

      saveDB();
      renderTradeGrid();
      renderAdminTradeList();
      showToast(`선택한 ${selected.length}건의 상(上)등급 위험요인이 세부작업별로 분리 반영되었습니다!`, "success");
    }

    // =========================================================
    // 근로자 의견청취 업로드 및 관리
    // =========================================================
    function handleWorkerOpinionUpload(event) {
      const file = event.target.files[0];
      if (!file) return;
      const reader = new FileReader();
      reader.onload = (e) => {
        try {
          const parsed = JSON.parse(e.target.result);
          const list = Array.isArray(parsed) ? parsed : [parsed];
          let added = 0;

          list.forEach((op) => {
            if (!op || !op.opinion) return;
            const tradeId = matchExistingTradeId(op.tradeName || op.taskName || "");
            const trade = appData.trades.find((t) => t.id === tradeId) || appData.trades[0];
            if (trade) {
              if (!Array.isArray(trade.workerOpinions)) trade.workerOpinions = [];
              trade.workerOpinions.unshift({
                id: "op-" + Date.now() + "-" + Math.random().toString(36).slice(2, 5),
                opinion: op.opinion.trim()
              });
              added++;
            }
          });

          if (added > 0) {
            saveDB();
            renderAdminOpinionList();
            renderTradeGrid();
            showToast(`근로자 의견청취 ${added}건이 해당 공종 출력 안내지에 반영되었습니다!`, "success");
          } else {
            showToast("유효한 의견청취 내용을 찾지 못했습니다.", "error");
          }
        } catch {
          showToast("JSON 파일 형식이 올바르지 않습니다.", "error");
        }
      };
      reader.readAsText(file);
      event.target.value = "";
    }

    function addManualWorkerOpinion() {
      const tradeId = document.getElementById("manual-op-trade").value;
      const text = document.getElementById("manual-op-text").value.trim();
      if (!text) {
        showToast("근로자 의견청취 내용을 입력해 주세요.", "error");
        return;
      }
      const trade = appData.trades.find((t) => t.id === tradeId);
      if (!trade) return;
      if (!Array.isArray(trade.workerOpinions)) trade.workerOpinions = [];
      trade.workerOpinions.unshift({ id: "op-" + Date.now(), opinion: text });
      document.getElementById("manual-op-text").value = "";
      saveDB();
      renderAdminOpinionList();
      renderTradeGrid();
      showToast(`'${trade.name}' 공종에 근로자 의견청취가 등록되었습니다.`, "success");
    }

    function deleteWorkerOpinion(tradeId, opId) {
      const trade = appData.trades.find((t) => t.id === tradeId);
      if (!trade || !Array.isArray(trade.workerOpinions)) return;
      trade.workerOpinions = trade.workerOpinions.filter((o) => o.id !== opId);
      saveDB();
      renderAdminOpinionList();
      renderTradeGrid();
      showToast("의견청취 항목이 삭제되었습니다.", "info");
    }

    function renderAdminOpinionList() {
      const container = document.getElementById("admin-opinion-list");
      if (!container) return;
      container.innerHTML = "";
      let total = 0;

      appData.trades.forEach((trade) => {
        (trade.workerOpinions || []).forEach((op) => {
          total++;
          const div = document.createElement("div");
          div.className = "p-3 bg-emerald-50 border border-emerald-200 rounded-xl flex items-center justify-between gap-2 text-xs";
          div.innerHTML = `
            <div>
              <span class="px-2 py-0.5 rounded bg-emerald-700 text-white font-black mr-2">${trade.name}</span>
              <span class="font-bold text-slate-900">(근로자 의견청취: ${op.opinion})</span>
            </div>
            <button type="button" onclick="deleteWorkerOpinion('${trade.id}', '${op.id}')" class="text-rose-600 font-bold hover:underline shrink-0">삭제</button>
          `;
          container.appendChild(div);
        });
      });

      if (total === 0) {
        container.innerHTML = `<div class="p-4 text-center text-xs text-slate-500 bg-slate-50 rounded-xl">등록된 근로자 의견청취 내역이 없습니다.</div>`;
      }
    }

    // =========================================================
    // 공종 관리 & 세부작업 관리 & 현장/QR/백업
    // =========================================================
    function refreshAdminTradeDropdowns() {
      const optionsHtml = appData.trades.map((t) => `<option value="${t.id}">${t.name}</option>`).join("");
      ["admin-trade-select", "admin-hr-trade-select", "manual-op-trade"].forEach((id) => {
        const el = document.getElementById(id);
        if (el) el.innerHTML = optionsHtml;
      });
      renderAdminTaskList();
      renderAdminHighRiskList();
    }

    function saveTradeForm() {
      const editId = document.getElementById("edit-trade-id").value;
      const name = document.getElementById("new-trade-name").value.trim();
      const desc = document.getElementById("new-trade-desc").value.trim();
      const icon = document.getElementById("new-trade-icon").value;
      const color = document.getElementById("new-trade-color").value;
      const zh = document.getElementById("new-trade-zh").value.trim();
      const vi = document.getElementById("new-trade-vi").value.trim();
      const ru = document.getElementById("new-trade-ru").value.trim();

      if (!name) {
        showToast("공종명을 입력해 주세요.", "error");
        return;
      }

      if (editId) {
        const trade = appData.trades.find((t) => t.id === editId);
        if (trade) {
          trade.name = name;
          trade.desc = desc;
          trade.icon = icon;
          trade.color = color;
          trade.nameI18n = { zh: zh || name, vi: vi || name, ru: ru || name };
        }
        showToast(`'${name}' 공종이 수정되었습니다.`, "success");
      } else {
        appData.trades.push({
          id: "trade-" + Date.now(),
          name,
          desc,
          icon,
          color,
          nameI18n: { zh: zh || name, vi: vi || name, ru: ru || name },
          highRiskRefs: [],
          workerOpinions: [],
          tasks: []
        });
        showToast(`'${name}' 공종이 새로 추가되었습니다.`, "success");
      }

      resetTradeForm();
      saveDB();
      refreshAdminTradeDropdowns();
      renderAdminTradeList();
      renderTradeGrid();
    }

    function editTrade(tradeId) {
      const trade = appData.trades.find((t) => t.id === tradeId);
      if (!trade) return;
      document.getElementById("edit-trade-id").value = trade.id;
      document.getElementById("new-trade-name").value = trade.name;
      document.getElementById("new-trade-desc").value = trade.desc || "";
      document.getElementById("new-trade-icon").value = trade.icon || "fa-helmet-safety";
      document.getElementById("new-trade-color").value = trade.color || "bg-[#242A5C]";
      document.getElementById("new-trade-zh").value = (trade.nameI18n && trade.nameI18n.zh) || "";
      document.getElementById("new-trade-vi").value = (trade.nameI18n && trade.nameI18n.vi) || "";
      document.getElementById("new-trade-ru").value = (trade.nameI18n && trade.nameI18n.ru) || "";

      document.getElementById("trade-form-heading").querySelector("span").textContent = `'${trade.name}' 공종 수정 중`;
      document.getElementById("btn-save-trade").innerHTML = `<i class="fa-solid fa-check mr-1"></i> 수정 저장하기`;
      document.getElementById("btn-cancel-edit-trade").classList.remove("hidden");
    }

    function resetTradeForm() {
      document.getElementById("edit-trade-id").value = "";
      document.getElementById("new-trade-name").value = "";
      document.getElementById("new-trade-desc").value = "";
      document.getElementById("new-trade-zh").value = "";
      document.getElementById("new-trade-vi").value = "";
      document.getElementById("new-trade-ru").value = "";
      document.getElementById("trade-form-heading").querySelector("span").textContent = "새 공종 추가하기 (골조·미장·방수·설비 등 자유 추가)";
      document.getElementById("btn-save-trade").innerHTML = `<i class="fa-solid fa-plus mr-1"></i> 새 공종 등록하기`;
      document.getElementById("btn-cancel-edit-trade").classList.add("hidden");
    }

    function moveTrade(index, dir) {
      const targetIdx = index + dir;
      if (targetIdx < 0 || targetIdx >= appData.trades.length) return;
      const temp = appData.trades[index];
      appData.trades[index] = appData.trades[targetIdx];
      appData.trades[targetIdx] = temp;
      saveDB();
      renderAdminTradeList();
      refreshAdminTradeDropdowns();
      renderTradeGrid();
    }

    function deleteTrade(tradeId) {
      if (appData.trades.length <= 1) {
        showToast("최소 1개 이상의 공종은 유지되어야 합니다.", "error");
        return;
      }
      appData.trades = appData.trades.filter((t) => t.id !== tradeId);
      saveDB();
      renderAdminTradeList();
      refreshAdminTradeDropdowns();
      renderTradeGrid();
      showToast("공종이 삭제되었습니다.", "info");
    }

    function renderAdminTradeList() {
      const container = document.getElementById("admin-trade-list");
      if (!container) return;
      container.innerHTML = "";

      appData.trades.forEach((trade, idx) => {
        const totalHr = (trade.tasks || []).reduce((acc, tk) => acc + (tk.highRiskRefs || []).length, 0);
        const div = document.createElement("div");
        div.className = "p-4 bg-white rounded-2xl border border-slate-200 flex items-center justify-between gap-2 shadow-sm";
        div.innerHTML = `
          <div class="flex items-center gap-3 min-w-0">
            <div class="w-10 h-10 rounded-xl ${trade.color || "bg-[#242A5C]"} text-white flex items-center justify-center shrink-0">
              <i class="fa-solid ${trade.icon || "fa-helmet-safety"}"></i>
            </div>
            <div class="truncate">
              <div class="font-black text-sm text-[#242A5C] truncate">${idx + 1}. ${trade.name}</div>
              <div class="text-xs text-slate-500 truncate">세부작업 ${trade.tasks.length}개 · 상등급 ${totalHr}건</div>
            </div>
          </div>
          <div class="flex items-center gap-1 shrink-0">
            <button type="button" onclick="moveTrade(${idx}, -1)" class="px-2 py-1 rounded bg-slate-100 hover:bg-slate-200 text-xs font-bold">↑</button>
            <button type="button" onclick="moveTrade(${idx}, 1)" class="px-2 py-1 rounded bg-slate-100 hover:bg-slate-200 text-xs font-bold">↓</button>
            <button type="button" onclick="editTrade('${trade.id}')" class="px-2.5 py-1 rounded bg-[#242A5C] text-white text-xs font-bold">수정</button>
            <button type="button" onclick="deleteTrade('${trade.id}')" class="px-2.5 py-1 rounded bg-rose-100 text-rose-700 text-xs font-bold">삭제</button>
          </div>
        `;
        container.appendChild(div);
      });
    }

    function renderAdminHighRiskList() {
      const tradeId = document.getElementById("admin-hr-trade-select").value;
      const trade = appData.trades.find((t) => t.id === tradeId);
      const container = document.getElementById("admin-hr-list");
      if (!container || !trade) return;
      container.innerHTML = "";

      let count = 0;
      (trade.tasks || []).forEach((task) => {
        (task.highRiskRefs || []).forEach((hr) => {
          count++;
          const div = document.createElement("div");
          div.className = "p-3 bg-orange-50/60 border border-[#F47F3F]/40 rounded-xl flex items-center justify-between gap-2 text-xs";
          div.innerHTML = `
            <div>
              <span class="px-2 py-0.5 rounded bg-[#242A5C] text-[#F47F3F] font-black mr-1.5">${task.name}</span>
              <strong class="text-[#242A5C]">[상] ${hr.hazard}</strong>
              <div class="text-slate-600 mt-0.5">→ ${hr.measure}</div>
            </div>
            <button type="button" onclick="deleteTaskHighRisk('${trade.id}', '${task.id}', '${hr.id}')" class="text-rose-600 font-bold hover:underline shrink-0">삭제</button>
          `;
          container.appendChild(div);
        });
      });

      if (count === 0) {
        container.innerHTML = `<div class="p-4 text-center text-xs text-slate-500 bg-slate-50 rounded-xl">이 공종의 세부작업에 등록된 상(上)등급 위험요인이 없습니다.</div>`;
      }
    }

    function deleteTaskHighRisk(tradeId, taskId, hrId) {
      const trade = appData.trades.find((t) => t.id === tradeId);
      const task = trade ? trade.tasks.find((tk) => tk.id === taskId) : null;
      if (!task || !Array.isArray(task.highRiskRefs)) return;
      task.highRiskRefs = task.highRiskRefs.filter((h) => h.id !== hrId);
      saveDB();
      renderAdminHighRiskList();
      renderAdminTradeList();
      renderTradeGrid();
      showToast("상등급 항목이 삭제되었습니다.", "info");
    }

    function renderAdminTaskList() {
      const tradeId = document.getElementById("admin-trade-select").value;
      const trade = appData.trades.find((t) => t.id === tradeId);
      const container = document.getElementById("admin-task-list");
      if (!container || !trade) return;
      container.innerHTML = "";

      if (trade.tasks.length === 0) {
        container.innerHTML = `<div class="p-6 text-center text-xs text-slate-500 bg-white rounded-2xl border border-dashed border-slate-300">등록된 세부 작업이 없습니다. 위 폼에서 추가하거나 PDF를 업로드하세요.</div>`;
        return;
      }

      trade.tasks.forEach((task) => {
        const div = document.createElement("div");
        div.className = "p-4 bg-white rounded-2xl border border-slate-200 flex items-start justify-between gap-3 shadow-sm";
        div.innerHTML = `
          <div class="space-y-1">
            <div class="font-black text-sm text-[#242A5C]">${task.name} <span class="text-xs font-bold text-[#F47F3F]">(상등급 ${(task.highRiskRefs || []).length}건)</span></div>
            <div class="text-xs text-slate-600">위험요인: ${task.hazards.join(" / ")}</div>
            <div class="text-xs text-slate-500">보호구: ${task.ppe.join(", ")}</div>
          </div>
          <button type="button" onclick="deleteTask('${trade.id}', '${task.id}')" class="px-3 py-1.5 rounded-xl bg-rose-100 text-rose-700 text-xs font-bold shrink-0">삭제</button>
        `;
        container.appendChild(div);
      });
    }

    function addNewTask() {
      const tradeId = document.getElementById("admin-trade-select").value;
      const trade = appData.trades.find((t) => t.id === tradeId);
      if (!trade) return;

      const name = document.getElementById("new-task-name").value.trim();
      const hazards = document.getElementById("new-task-hazards").value.split(/\r?\n/).map((s) => s.trim()).filter(Boolean);
      const measures = document.getElementById("new-task-measures").value.split(/\r?\n/).map((s) => s.trim()).filter(Boolean);
      const ppe = document.getElementById("new-task-ppe").value.split(",").map((s) => s.trim()).filter(Boolean);

      if (!name || hazards.length === 0) {
        showToast("세부 작업명과 위험요인을 최소 1개 이상 입력해 주세요.", "error");
        return;
      }

      trade.tasks.push({
        id: "task-" + Date.now(),
        name,
        hazards,
        measures: measures.length > 0 ? measures : ["작업 전 TBM 및 안전수칙 준수"],
        highRiskRefs: [],
        ppe: ppe.length > 0 ? ppe : ["안전모", "안전화"]
      });

      document.getElementById("new-task-name").value = "";
      document.getElementById("new-task-hazards").value = "";
      document.getElementById("new-task-measures").value = "";
      document.getElementById("new-task-ppe").value = "";

      saveDB();
      renderAdminTaskList();
      renderAdminTradeList();
      renderTradeGrid();
      showToast(`'${name}' 세부 작업이 추가되었습니다.`, "success");
    }

    function deleteTask(tradeId, taskId) {
      const trade = appData.trades.find((t) => t.id === tradeId);
      if (!trade) return;
      trade.tasks = trade.tasks.filter((tk) => tk.id !== taskId);
      saveDB();
      renderAdminTaskList();
      renderAdminTradeList();
      renderTradeGrid();
      showToast("세부 작업이 삭제되었습니다.", "info");
    }

    function loadSiteSettingsToForm() {
      document.getElementById("admin-site-name").value = appData.siteName || "";
      document.getElementById("admin-qr-label").value = appData.qrLabel || "";
      document.getElementById("admin-slogan").value = appData.slogan || "";
      document.getElementById("admin-buildings").value = (appData.buildings || []).join(", ");
      document.getElementById("admin-floors").value = (appData.floors || []).join(", ");
    }

    function saveSiteSettings() {
      appData.siteName = document.getElementById("admin-site-name").value.trim() || "금호건설 시흥거모 A-6BL";
      appData.qrLabel = document.getElementById("admin-qr-label").value.trim() || "시흥거모A6 (작업중지)";
      appData.slogan = document.getElementById("admin-slogan").value.trim() || "위험 발견 시 즉시 작업중지! 내 안전은 내가 지킨다!";

      const bldList = document.getElementById("admin-buildings").value
        .split(",")
        .map((s) => s.trim())
        .filter(Boolean);
      const flrList = document.getElementById("admin-floors").value
        .split(",")
        .map((s) => s.trim())
        .filter(Boolean);

      if (bldList.length > 0) {
        appData.buildings = bldList;
        if (!appData.buildings.includes(selectedBuilding)) selectedBuilding = appData.buildings[0];
      }
      if (flrList.length > 0) {
        appData.floors = flrList;
        if (!appData.floors.includes(selectedFloor)) selectedFloor = appData.floors[0];
      }

      saveDB();
      renderTradeGrid();
      if (currentStep >= 2) renderLocationSelectors();
      showToast("현장 정보 및 작업 위치(동·구간) 설정이 저장되었습니다.", "success");
    }

    function saveSiteSettings() {
      appData.siteName = document.getElementById("admin-site-name").value.trim() || "금호건설 시흥거모 A-6BL";
      appData.qrLabel = document.getElementById("admin-qr-label").value.trim() || "시흥거모A6 (작업중지)";
      appData.slogan = document.getElementById("admin-slogan").value.trim() || "위험 발견 시 즉시 작업중지! 내 안전은 내가 지킨다!";
      saveDB();
      renderTradeGrid();
      showToast("현장 및 QR 설정이 저장되었습니다.", "success");
    }

    function handleQrImageUpload(event) {
      const file = event.target.files[0];
      if (!file) return;
      const reader = new FileReader();
      reader.onload = (e) => {
        appData.customQrDataUrl = e.target.result;
        saveDB();
        showToast("커스텀 작업중지 QR 이미지가 적용되었습니다.", "success");
      };
      reader.readAsDataURL(file);
    }

    function resetCustomQr() {
      appData.customQrDataUrl = "";
      saveDB();
      showToast("기본 시흥거모A6 QR코드로 복원되었습니다.", "info");
    }

    function exportBackupJSON() {
      const blob = new Blob([JSON.stringify(appData, null, 2)], { type: "application/json" });
      const url = URL.createObjectURL(blob);
      const a = document.createElement("a");
      a.href = url;
      a.download = `ARTERA_위험성평가키오스크_백업_${new Date().toISOString().slice(0, 10)}.json`;
      a.click();
      URL.revokeObjectURL(url);
    }

    function importBackupJSON(event) {
      const file = event.target.files[0];
      if (!file) return;
      const reader = new FileReader();
      reader.onload = (e) => {
        try {
          const imported = JSON.parse(e.target.result);
          if (imported && Array.isArray(imported.trades)) {
            appData = imported;
            saveDB();
            refreshAdminTradeDropdowns();
            renderAdminTradeList();
            renderAdminOpinionList();
            loadSiteSettingsToForm();
            renderTradeGrid();
            showToast("백업 JSON 데이터를 성공적으로 불러왔습니다.", "success");
          } else {
            showToast("올바른 키오스크 JSON 백업 파일이 아닙니다.", "error");
          }
        } catch {
          showToast("JSON 파일을 읽는 중 오류가 발생했습니다.", "error");
        }
      };
      reader.readAsText(file);
      event.target.value = "";
    }

    function resetToDefaultDB() {
      appData = JSON.parse(JSON.stringify(DEFAULT_DB));
      saveDB();
      refreshAdminTradeDropdowns();
      renderAdminTradeList();
      renderAdminOpinionList();
      loadSiteSettingsToForm();
      renderTradeGrid();
      showToast("초기 표준 DB(파일항타·로더굴착기·보통인부 양수/세륜장)로 복원되었습니다.", "success");
    }

    function showToast(message, type = "info") {
      const container = document.getElementById("toast-container");
      const toast = document.createElement("div");
      const styles = {
        success: "bg-[#242A5C] text-[#F47F3F] border-[#F47F3F]",
        error: "bg-rose-900 text-white border-rose-400",
        info: "bg-slate-800 text-white border-slate-500"
      };
      toast.className = `px-4 py-3 rounded-2xl border-2 shadow-xl flex items-center gap-2.5 text-xs sm:text-sm font-bold transition-all duration-300 ${styles[type] || styles.info}`;
      toast.innerHTML = `<i class="fa-solid fa-circle-info"></i><span>${message}</span>`;
      container.appendChild(toast);
      setTimeout(() => {
        toast.style.opacity = "0";
        setTimeout(() => toast.remove(), 300);
      }, 2800);
    }

    window.addEventListener("DOMContentLoaded", () => {
      renderTradeGrid();
    });
  </script>
</body>
</html>
