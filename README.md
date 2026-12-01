[index.html](https://github.com/user-attachments/files/35658093/index.html)[Uploading <!DOCTYPE html>
<html lang="ko">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>2027 새해 행운 메시지 - 미래에서 온 비밀 편지</title>
  <link rel="preconnect" href="https://fonts.googleapis.com" />
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin />
  <link href="https://fonts.googleapis.com/css2?family=Cormorant+Garamond:ital,wght@0,600;0,700;1,600&family=Noto+Serif+KR:wght@400;600;700&family=Pretendard:wght@400;500;600;700&display=swap" rel="stylesheet" />
  <style>
    :root {
      --night-deep: #070c22;
      --night-navy: #111b48;
      --night-purple: #28164f;
      --snow-white: #ffffff;
      --champagne-gold: #e9ca7a;
      --parchment-bg: #fdfaf3;
      --ink-dark: #1d192b;
    }

    * {
      box-sizing: border-box;
      margin: 0;
      padding: 0;
      -webkit-tap-highlight-color: transparent;
    }

    html, body {
      width: 100%;
      min-height: 100%;
      overflow-x: hidden;
      font-family: 'Pretendard', -apple-system, BlinkMacSystemFont, 'Apple SD Gothic Neo', sans-serif;
      color: var(--snow-white);
      background: var(--night-deep);
    }

    /* 밤의 조명 남색 & 보라색 클래식 그라데이션 배경 */
    .night-sky-bg {
      position: fixed;
      inset: 0;
      z-index: 0;
      background:
        radial-gradient(circle at 50% 24%, rgba(96, 62, 172, 0.45) 0%, transparent 56%),
        radial-gradient(circle at 18% 72%, rgba(27, 48, 118, 0.55) 0%, transparent 54%),
        radial-gradient(circle at 82% 76%, rgba(65, 34, 128, 0.48) 0%, transparent 52%),
        linear-gradient(180deg, #060a1d 0%, #101942 48%, #231347 100%);
      pointer-events: none;
    }

    /* 배경 하단 자연스러운 은빛 눈 언덕 실루엣 */
    .snow-ground {
      position: fixed;
      left: -10%;
      right: -10%;
      bottom: -42px;
      height: 185px;
      border-radius: 50% 50% 0 0 / 100% 100% 0 0;
      background: radial-gradient(ellipse at 50% 18%, rgba(235, 242, 255, 0.24) 0%, rgba(162, 178, 224, 0.1) 55%, transparent 82%);
      filter: blur(2px);
      z-index: 1;
      pointer-events: none;
    }

    /* 배경 눈송이 & 별빛 캔버스 */
    #bg-canvas {
      position: fixed;
      inset: 0;
      width: 100%;
      height: 100%;
      z-index: 2;
      pointer-events: none;
    }

    /* 축하 별가루 폭죽 캔버스 */
    #celebration-canvas {
      position: fixed;
      inset: 0;
      width: 100%;
      height: 100%;
      z-index: 30;
      pointer-events: none;
    }

    /* 메인 레이아웃 (구형 브라우저 100vh 폴백 포함) */
    .app-shell {
      position: relative;
      z-index: 10;
      min-height: 100vh;
      min-height: 100dvh;
      max-width: 520px;
      margin: 0 auto;
      padding: 24px 18px 26px;
      display: flex;
      flex-direction: column;
      align-items: center;
      justify-content: space-between;
    }

    /* 헤더 */
    .header-area {
      text-align: center;
      width: 100%;
    }

    .badge-year {
      display: inline-flex;
      align-items: center;
      gap: 6px;
      padding: 5px 14px;
      border-radius: 999px;
      font-family: 'Cormorant Garamond', Georgia, serif;
      font-size: 0.85rem;
      font-weight: 700;
      letter-spacing: 0.15em;
      color: var(--champagne-gold);
      background: rgba(255, 255, 255, 0.07);
      border: 1px solid rgba(233, 202, 122, 0.32);
      backdrop-filter: blur(8px);
      margin-bottom: 10px;
    }

    .main-title {
      font-family: 'Noto Serif KR', Georgia, serif;
      font-size: clamp(1.5rem, 5.5vw, 1.98rem);
      font-weight: 700;
      letter-spacing: -0.02em;
      line-height: 1.3;
      color: var(--snow-white);
      text-shadow: 0 4px 22px rgba(6, 10, 29, 0.75);
    }

    .sub-caption {
      margin-top: 6px;
      font-size: 0.88rem;
      color: rgba(235, 239, 255, 0.84);
    }

    /* 타깃 선택 탭 */
    .target-selector {
      display: flex;
      flex-wrap: wrap;
      justify-content: center;
      gap: 7px;
      margin-top: 15px;
    }

    .target-btn {
      padding: 8px 15px;
      border-radius: 999px;
      border: 1px solid rgba(255, 255, 255, 0.18);
      background: rgba(17, 27, 72, 0.54);
      color: rgba(255, 255, 255, 0.84);
      font-size: 0.84rem;
      font-weight: 500;
      cursor: pointer;
      backdrop-filter: blur(6px);
      transition: transform 0.25s cubic-bezier(0.22, 1, 0.36, 1), background 0.25s ease, border-color 0.25s ease, color 0.25s ease, box-shadow 0.25s ease;
    }

    .target-btn:hover {
      border-color: rgba(233, 202, 122, 0.55);
      color: #ffffff;
      transform: translateY(-2px);
    }

    .target-btn:active {
      transform: scale(0.95);
    }

    .target-btn.active {
      background: linear-gradient(135deg, #4b2b82 0%, #273782 100%);
      border-color: var(--champagne-gold);
      color: var(--champagne-gold);
      font-weight: 600;
      box-shadow: 0 6px 16px rgba(75, 43, 130, 0.45);
    }

    /* 스테이지 전환 컨테이너 */
    .stage-container {
      width: 100%;
      flex: 1;
      display: flex;
      align-items: center;
      justify-content: center;
      padding: 14px 0;
    }

    .stage-view {
      display: none;
      width: 100%;
      flex-direction: column;
      align-items: center;
      justify-content: center;
      animation: smoothStageEnter 0.65s cubic-bezier(0.22, 1, 0.36, 1) forwards;
    }

    .stage-view.active {
      display: flex;
    }

    @keyframes smoothStageEnter {
      from { opacity: 0; transform: translateY(18px) scale(0.96); }
      to { opacity: 1; transform: translateY(0) scale(1); }
    }

    /* 1단계: 테두리 없이 밤하늘 눈 위에 자연스럽게 서 있는 귀여운 고양이 눈사람 */
    .gift-trigger {
      position: relative;
      background: none;
      border: none;
      outline: none;
      cursor: pointer;
      padding: 8px;
      display: flex;
      flex-direction: column;
      align-items: center;
      justify-content: center;
    }

    .gift-glow {
      position: absolute;
      width: 260px;
      height: 260px;
      border-radius: 50%;
      background: radial-gradient(circle, rgba(255, 255, 255, 0.22) 0%, rgba(155, 125, 235, 0.18) 44%, transparent 72%);
      animation: pulseGlow 3.2s ease-in-out infinite;
      pointer-events: none;
    }

    .cat-snowman-wrapper {
      position: relative;
      width: 235px;
      height: 255px;
      display: flex;
      align-items: center;
      justify-content: center;
      background: transparent;
      border: none;
      box-shadow: none;
      filter: drop-shadow(0 16px 26px rgba(5, 9, 26, 0.68));
      animation: snowmanFloat 3.6s ease-in-out infinite;
    }

    .cat-snowman-svg {
      width: 100%;
      height: 100%;
      overflow: visible;
      transition: transform 0.4s cubic-bezier(0.22, 1, 0.36, 1);
    }

    .gift-trigger:hover .cat-snowman-svg {
      transform: scale(1.04) translateY(-2px);
    }

    /* 눈사람 머리 & 몸통 열림 애니메이션용 그룹 */
    .snowman-head-group {
      transform-origin: 115px 128px;
      transition: transform 0.7s cubic-bezier(0.22, 1, 0.36, 1), opacity 0.65s ease;
    }

    .snowman-body-group {
      transform-origin: 115px 190px;
      transition: transform 0.7s cubic-bezier(0.22, 1, 0.36, 1), opacity 0.65s ease;
    }

    /* 고양이 눈 깜빡임 & 귀 쫑긋 */
    .cat-eye-group {
      transform-origin: center 110px;
      animation: catBlink 4.3s infinite;
    }

    .cat-left-ear {
      transform-origin: 82px 74px;
      animation: earTwitch 5.2s ease-in-out infinite;
    }

    @keyframes catBlink {
      0%, 46%, 50%, 94%, 98%, 100% { transform: scaleY(1); }
      48%, 96% { transform: scaleY(0.1); }
    }

    @keyframes earTwitch {
      0%, 84%, 92%, 100% { transform: rotate(0deg); }
      88% { transform: rotate(-6deg); }
    }

    /* 눈사람 열기 동작 */
    .gift-trigger.opening .cat-snowman-wrapper {
      animation: none;
    }

    .gift-trigger.opening .snowman-head-group {
      transform: translateY(-48px) rotate(-14deg) scale(0.95);
      opacity: 0;
    }

    .gift-trigger.opening .snowman-body-group {
      transform: translateY(14px) scale(0.94);
      opacity: 0;
    }

    @keyframes snowmanFloat {
      0%, 100% { transform: translateY(0) rotate(-0.8deg); }
      50% { transform: translateY(-7px) rotate(0.8deg); }
    }

    @keyframes pulseGlow {
      0%, 100% { transform: scale(0.94); opacity: 0.7; }
      50% { transform: scale(1.08); opacity: 1; }
    }

    .hint-pill {
      margin-top: 10px;
      display: inline-flex;
      align-items: center;
      gap: 8px;
      padding: 8px 16px;
      border-radius: 999px;
      background: rgba(17, 27, 72, 0.58);
      border: 1px solid rgba(255, 255, 255, 0.18);
      font-size: 0.85rem;
      color: #f4f6ff;
      backdrop-filter: blur(8px);
      transition: transform 0.25s ease;
    }

    .gift-trigger:hover + .hint-pill,
    .envelope-trigger:hover + .hint-pill {
      transform: translateY(-2px);
    }

    .star-ornament {
      color: var(--champagne-gold);
      animation: twinkleText 2s ease-in-out infinite;
    }

    @keyframes twinkleText {
      0%, 100% { opacity: 0.5; transform: scale(0.9); }
      50% { opacity: 1; transform: scale(1.15); }
    }

    /* 2단계: 미래에서 온 비밀 편지 봉투 */
    .envelope-trigger {
      position: relative;
      background: none;
      border: none;
      cursor: pointer;
      padding: 10px;
      width: 100%;
      max-width: 320px;
    }

    .secret-envelope {
      position: relative;
      width: 100%;
      height: 205px;
      border-radius: 18px;
      background: linear-gradient(145deg, #faf4e8 0%, #eadec7 100%);
      box-shadow:
        0 20px 42px rgba(7, 11, 30, 0.68),
        0 0 28px rgba(233, 202, 122, 0.26);
      overflow: hidden;
      border: 1.5px solid rgba(212, 175, 95, 0.7);
      animation: envelopeFloat 3s ease-in-out infinite;
      transition: transform 0.35s cubic-bezier(0.22, 1, 0.36, 1);
    }

    .envelope-trigger:hover .secret-envelope {
      transform: translateY(-4px) scale(1.02);
    }

    @keyframes envelopeFloat {
      0%, 100% { transform: translateY(0); }
      50% { transform: translateY(-6px); }
    }

    .envelope-flap {
      position: absolute;
      top: 0;
      left: 0;
      width: 100%;
      height: 112px;
      background: linear-gradient(180deg, #e5d5b7 0%, #f5ecda 100%);
      clip-path: polygon(0 0, 100% 0, 50% 100%);
      border-bottom: 1px solid rgba(180, 145, 85, 0.4);
      transform-origin: top center;
      transition: transform 0.65s cubic-bezier(0.22, 1, 0.36, 1);
      z-index: 3;
    }

    .envelope-trigger.opening .envelope-flap {
      transform: rotateX(180deg);
    }

    .wax-seal {
      position: absolute;
      top: 84px;
      left: 50%;
      transform: translate(-50%, -50%);
      width: 54px;
      height: 54px;
      border-radius: 50%;
      background: radial-gradient(circle at 35% 30%, #4b2b82 0%, #271a54 72%, #170f36 100%);
      border: 2px solid #e9ca7a;
      box-shadow: 0 6px 14px rgba(18, 12, 46, 0.5);
      display: flex;
      align-items: center;
      justify-content: center;
      font-family: 'Cormorant Garamond', Georgia, serif;
      font-weight: 700;
      font-size: 0.95rem;
      color: #f9e6b3;
      letter-spacing: 0.04em;
      z-index: 4;
      transition: transform 0.45s ease, opacity 0.45s ease;
    }

    .envelope-trigger.opening .wax-seal {
      transform: translate(-50%, -50%) scale(1.25);
      opacity: 0;
    }

    .envelope-label {
      position: absolute;
      bottom: 22px;
      left: 0;
      width: 100%;
      text-align: center;
      color: #3d3126;
      z-index: 2;
      padding: 0 16px;
    }

    .envelope-from {
      font-family: 'Cormorant Garamond', Georgia, serif;
      font-size: 0.85rem;
      font-weight: 700;
      letter-spacing: 0.12em;
      color: #6b5230;
      text-transform: uppercase;
    }

    .envelope-to {
      margin-top: 4px;
      font-family: 'Noto Serif KR', Georgia, serif;
      font-size: 1.05rem;
      font-weight: 700;
      color: #241b15;
    }

    .back-link-btn {
      margin-top: 12px;
      background: none;
      border: none;
      color: rgba(235, 239, 255, 0.72);
      font-size: 0.82rem;
      text-decoration: underline;
      text-underline-offset: 4px;
      cursor: pointer;
      padding: 6px 12px;
      transition: color 0.2s ease;
    }

    .back-link-btn:hover {
      color: var(--champagne-gold);
    }

    /* 3단계: 2027년 편지 공개 카드 */
    .letter-card {
      width: 100%;
      background: var(--parchment-bg);
      color: var(--ink-dark);
      border-radius: 22px;
      padding: 24px 22px 22px;
      border: 1.5px solid rgba(218, 184, 108, 0.72);
      box-shadow:
        0 24px 48px rgba(7, 11, 30, 0.7),
        0 0 32px rgba(233, 202, 122, 0.24);
      position: relative;
    }

    .letter-header {
      display: flex;
      align-items: center;
      justify-content: space-between;
      flex-wrap: wrap;
      gap: 6px;
      border-bottom: 1px dashed rgba(168, 138, 84, 0.45);
      padding-bottom: 12px;
      margin-bottom: 16px;
    }

    .letter-date {
      font-family: 'Cormorant Garamond', Georgia, serif;
      font-size: 0.9rem;
      font-weight: 700;
      color: #7c5c2b;
      letter-spacing: 0.08em;
    }

    .letter-recipient {
      font-size: 0.82rem;
      font-weight: 600;
      color: #46287a;
      background: rgba(70, 40, 122, 0.1);
      padding: 4px 10px;
      border-radius: 999px;
    }

    .letter-body {
      font-family: 'Noto Serif KR', Georgia, serif;
      font-size: 1.03rem;
      line-height: 1.78;
      color: #221d33;
      word-break: keep-all;
      margin-bottom: 20px;
    }

    .fortune-meta-grid {
      display: grid;
      grid-template-columns: 1fr 1fr;
      gap: 10px;
      margin-bottom: 18px;
    }

    .meta-box {
      background: #f4eee1;
      border: 1px solid rgba(196, 165, 105, 0.45);
      border-radius: 14px;
      padding: 12px;
      display: flex;
      flex-direction: column;
      gap: 6px;
    }

    .meta-label {
      font-size: 0.75rem;
      font-weight: 600;
      color: #78664e;
    }

    .color-value-wrap {
      display: flex;
      align-items: center;
      gap: 8px;
    }

    .color-swatch {
      width: 18px;
      height: 18px;
      border-radius: 50%;
      border: 1.5px solid rgba(0, 0, 0, 0.18);
      flex-shrink: 0;
    }

    .meta-value {
      font-size: 0.92rem;
      font-weight: 700;
      color: #231b38;
    }

    /* 버튼 애니메이션 */
    .action-btn {
      width: 100%;
      padding: 14px 18px;
      border-radius: 14px;
      border: none;
      background: linear-gradient(135deg, #3b226e 0%, #1d2d73 100%);
      color: #fdf6e4;
      font-size: 0.95rem;
      font-weight: 600;
      cursor: pointer;
      display: inline-flex;
      align-items: center;
      justify-content: center;
      gap: 8px;
      box-shadow: 0 8px 20px rgba(29, 45, 115, 0.35);
      transition: transform 0.25s cubic-bezier(0.22, 1, 0.36, 1), box-shadow 0.25s ease, background 0.3s ease;
    }

    .action-btn:hover {
      transform: translateY(-2px);
      background: linear-gradient(135deg, #4f2f91 0%, #273c96 100%);
      box-shadow: 0 12px 24px rgba(59, 34, 110, 0.45);
    }

    .action-btn:active {
      transform: scale(0.97);
    }

    /* 하단 안내 문구 */
    .footer-disclaimer {
      text-align: center;
      font-size: 0.76rem;
      line-height: 1.5;
      color: rgba(220, 226, 250, 0.68);
      margin-top: 10px;
    }

    /* 초소형 모바일 화면(360px 이하) 대응 */
    @media (max-width: 360px) {
      .app-shell {
        padding: 18px 14px 22px;
      }
      .cat-snowman-wrapper {
        width: 205px;
        height: 225px;
      }
      .fortune-meta-grid {
        grid-template-columns: 1fr;
      }
      .letter-body {
        font-size: 0.97rem;
      }
    }

    @media (prefers-reduced-motion: reduce) {
      .cat-snowman-wrapper, .gift-glow, .star-ornament, .secret-envelope, .cat-eye-group, .cat-left-ear {
        animation: none !important;
      }
      .action-btn:hover, .action-btn:active, .target-btn:hover {
        transform: none !important;
      }
    }
  </style>
</head>
<body>
  <div class="night-sky-bg"></div>
  <div class="snow-ground"></div>
  <canvas id="bg-canvas"></canvas>
  <canvas id="celebration-canvas"></canvas>

  <main class="app-shell">
    <header class="header-area">
      <div class="badge-year">✦ NEW YEAR 2027 ✦</div>
      <h1 class="main-title">2027 새해 행운 메시지</h1>
      <p class="sub-caption">눈 내리는 겨울 밤, 미래에서 도착한 비밀 편지</p>

      <nav class="target-selector" aria-label="수신 대상 선택">
        <button type="button" class="target-btn active" data-target="student">대학생</button>
        <button type="button" class="target-btn" data-target="friend">친구</button>
        <button type="button" class="target-btn" data-target="lover">연인</button>
        <button type="button" class="target-btn" data-target="family">가족</button>
      </nav>
    </header>

    <div class="stage-container">
      <!-- 1단계: 테두리 없이 자연스럽게 서 있는 귀여운 고양이 눈사람 -->
      <section id="stage-gift" class="stage-view active" aria-label="고양이 눈사람 단계">
        <button id="gift-btn" class="gift-trigger" type="button" aria-label="고양이 눈사람 열어보기">
          <div class="gift-glow"></div>
          <div class="cat-snowman-wrapper">
            <svg class="cat-snowman-svg" viewBox="0 0 230 250" xmlns="http://www.w3.org/2000/svg" role="img" aria-label="리본과 체크 목도리를 두른 귀여운 하얀 고양이 눈사람">
              <defs>
                <filter id="softSnowTexture" x="-12%" y="-12%" width="124%" height="124%">
                  <feTurbulence type="fractalNoise" baseFrequency="0.55" numOctaves="3" result="noise" />
                  <feDisplacementMap in="SourceGraphic" in2="noise" scale="2.1" xChannelSelector="R" yChannelSelector="G" />
                </filter>
                <radialGradient id="snowHeadGrad" cx="40%" cy="32%" r="68%">
                  <stop offset="0%" stop-color="#ffffff" />
                  <stop offset="66%" stop-color="#f0f4fa" />
                  <stop offset="100%" stop-color="#cdd6e8" />
                </radialGradient>
                <radialGradient id="snowBodyGrad" cx="38%" cy="28%" r="72%">
                  <stop offset="0%" stop-color="#ffffff" />
                  <stop offset="64%" stop-color="#eaeff8" />
                  <stop offset="100%" stop-color="#c2cce0" />
                </radialGradient>
                <linearGradient id="brownFabric" x1="0%" y1="0%" x2="100%" y2="100%">
                  <stop offset="0%" stop-color="#402b24" />
                  <stop offset="50%" stop-color="#2b1b16" />
                  <stop offset="100%" stop-color="#1c110e" />
                </linearGradient>
              </defs>

              <!-- 발밑 부드러운 눈 그림자 -->
              <ellipse cx="115" cy="233" rx="68" ry="12" fill="rgba(10, 16, 42, 0.42)" />
              <ellipse cx="115" cy="231" rx="54" ry="8" fill="rgba(235, 242, 255, 0.25)" />

              <!-- 몸통 & 목도리 그룹 -->
              <g class="snowman-body-group">
                <g filter="url(#softSnowTexture)">
                  <ellipse cx="115" cy="183" rx="56" ry="51" fill="url(#snowBodyGrad)" />
                </g>

                <!-- 단추 2개 -->
                <g>
                  <circle cx="115" cy="182" r="5.5" fill="#1c1615" />
                  <circle cx="113.3" cy="180.3" r="1.6" fill="#ffffff" opacity="0.7" />
                  <circle cx="115" cy="202" r="5.5" fill="#1c1615" />
                  <circle cx="113.3" cy="200.3" r="1.6" fill="#ffffff" opacity="0.7" />
                </g>

                <!-- 체크 무늬 목도리 자락 -->
                <g>
                  <path d="M131 145 L160 147 L164 206 L133 205 Z" fill="url(#brownFabric)" />
                  <line x1="141" y1="146" x2="143" y2="205" stroke="#99877e" stroke-width="1.3" opacity="0.7" />
                  <line x1="151" y1="147" x2="154" y2="206" stroke="#99877e" stroke-width="1.3" opacity="0.7" />
                  <line x1="132" y1="166" x2="161" y2="168" stroke="#99877e" stroke-width="1.3" opacity="0.7" />
                  <line x1="133" y1="186" x2="163" y2="188" stroke="#99877e" stroke-width="1.3" opacity="0.7" />
                  <path d="M135 205 v5 M141 205 v5 M147 205 v5 M153 206 v5 M159 206 v5" stroke="#2b1b16" stroke-width="1.8" stroke-linecap="round" />
                </g>

                <!-- 체크 무늬 목도리 둘레 -->
                <g>
                  <path d="M68 133 Q115 147 162 133 Q167 145 161 155 Q115 167 69 155 Q63 145 68 133 Z" fill="url(#brownFabric)" />
                  <path d="M69 143 Q115 155 161 143" stroke="#99877e" stroke-width="1.4" fill="none" opacity="0.75" />
                  <line x1="90" y1="137" x2="88" y2="158" stroke="#99877e" stroke-width="1.3" opacity="0.7" />
                  <line x1="115" y1="140" x2="115" y2="161" stroke="#99877e" stroke-width="1.3" opacity="0.7" />
                  <line x1="140" y1="137" x2="142" y2="158" stroke="#99877e" stroke-width="1.3" opacity="0.7" />
                </g>
              </g>

              <!-- 고양이 머리 & 귀 & 표정 그룹 -->
              <g class="snowman-head-group">
                <g filter="url(#softSnowTexture)">
                  <!-- 왼쪽 귀 -->
                  <g class="cat-left-ear">
                    <path d="M70 91 L71 50 Q72 45 77 48 L101 71 Z" fill="url(#snowHeadGrad)" />
                    <path d="M75 84 L76 58 L93 73 Z" fill="#f7cad6" opacity="0.48" />
                  </g>
                  <!-- 오른쪽 귀 -->
                  <path d="M160 91 L159 50 Q158 45 153 48 L129 71 Z" fill="url(#snowHeadGrad)" />
                  <path d="M155 84 L154 58 L137 73 Z" fill="#f7cad6" opacity="0.48" />
                  <!-- 동글동글한 고양이 눈사람 얼굴 -->
                  <ellipse cx="115" cy="107" rx="50" ry="39" fill="url(#snowHeadGrad)" />
                </g>

                <!-- 귀 옆 클래식 브라운 리본 -->
                <g transform="translate(142, 68) rotate(14)">
                  <path d="M0 0 L-16 -10 Q-20 0 -16 10 Z" fill="#2e1d18" />
                  <path d="M0 0 L16 -10 Q20 0 16 10 Z" fill="#2e1d18" />
                  <path d="M-2 2 L-11 18 L-5 19 L0 4 Z" fill="#241612" />
                  <path d="M2 2 L11 18 L5 19 L0 4 Z" fill="#241612" />
                  <rect x="-4" y="-4" width="8" height="8" rx="2.5" fill="#3f2822" />
                </g>

                <!-- 나뭇가지 수염 -->
                <g stroke="#4e3a31" stroke-width="1.7" stroke-linecap="round">
                  <line x1="78" y1="111" x2="51" y2="107" />
                  <line x1="77" y1="116" x2="49" y2="117" />
                  <line x1="79" y1="121" x2="53" y2="126" />
                  <line x1="152" y1="111" x2="179" y2="107" />
                  <line x1="153" y1="116" x2="181" y2="117" />
                  <line x1="151" y1="121" x2="177" y2="126" />
                </g>

                <!-- 초롱초롱한 단추 눈 & 연분홍 볼터치 -->
                <g class="cat-eye-group">
                  <ellipse cx="86" cy="119" rx="7.5" ry="4.2" fill="#f5a6b8" opacity="0.52" />
                  <ellipse cx="144" cy="119" rx="7.5" ry="4.2" fill="#f5a6b8" opacity="0.52" />
                  <circle cx="92" cy="110" r="5.6" fill="#171211" />
                  <circle cx="90.2" cy="108.2" r="1.8" fill="#ffffff" />
                  <circle cx="138" cy="110" r="5.6" fill="#171211" />
                  <circle cx="136.2" cy="108.2" r="1.8" fill="#ffffff" />
                </g>

                <!-- 눈 결정 하이라이트 -->
                <circle cx="100" cy="82" r="2.2" fill="#ffffff" opacity="0.9" />
                <circle cx="128" cy="92" r="1.8" fill="#ffffff" opacity="0.85" />
              </g>
            </svg>
          </div>
        </button>
        <div class="hint-pill">
          <span class="star-ornament">✦</span>
          <span>귀여운 고양이 눈사람을 터치해 선물을 열어보세요</span>
          <span class="star-ornament">✦</span>
        </div>
      </section>

      <!-- 2단계: 미래에서 온 비밀 편지 봉투 -->
      <section id="stage-envelope" class="stage-view" aria-label="비밀 편지 봉투 단계">
        <button id="envelope-btn" class="envelope-trigger" type="button" aria-label="미래에서 온 비밀 편지 열기">
          <div class="secret-envelope">
            <div class="envelope-flap"></div>
            <div class="wax-seal">2027</div>
            <div class="envelope-label">
              <div class="envelope-from">From. 2027년의 너에게</div>
              <div id="envelope-recipient-text" class="envelope-to">미래에서 온 비밀 편지</div>
            </div>
          </div>
        </button>
        <div class="hint-pill">
          <span class="star-ornament">✦</span>
          <span>인장이 찍힌 편지 봉투를 눌러 열어보세요</span>
          <span class="star-ornament">✦</span>
        </div>
        <button id="back-to-start-btn" class="back-link-btn" type="button">처음으로 돌아가기</button>
      </section>

      <!-- 3단계: 2027년 편지 공개 카드 -->
      <section id="stage-letter" class="stage-view" aria-label="2027년 행운 편지 결과">
        <article class="letter-card">
          <div class="letter-header">
            <span class="letter-date">2027. 01. 01 · SPECIAL LETTER</span>
            <span id="letter-badge-target" class="letter-recipient">대학생을 위한 응원</span>
          </div>

          <p id="letter-message" class="letter-body"></p>

          <div class="fortune-meta-grid">
            <div class="meta-box">
              <span class="meta-label">나의 행운의 색상</span>
              <div class="color-value-wrap">
                <span id="lucky-color-swatch" class="color-swatch"></span>
                <span id="lucky-color-name" class="meta-value"></span>
              </div>
            </div>
            <div class="meta-box">
              <span class="meta-label">2027년 핵심 키워드</span>
              <span id="lucky-keyword" class="meta-value"></span>
            </div>
          </div>

          <button id="retry-btn" class="action-btn" type="button">
            <span>❄️</span>
            <span>새로운 행운 편지 다시 뽑기</span>
          </button>
        </article>
      </section>
    </div>

    <footer class="footer-disclaimer">
      본 콘텐츠는 실제 미래나 운세를 예측하는 서비스가 아니며,<br />
      새해의 설렘과 따뜻한 응원을 전하기 위해 제작되었습니다.
    </footer>
  </main>

  <script>
    window.addEventListener("DOMContentLoaded", () => {
      try {
        // 20개의 새해 응원 메시지 + 행운의 색상 + 2027년 키워드 데이터
        const FORTUNE_MESSAGES = [
          { text: "밤새 고민하며 버텨낸 시간들이 2027년에는 가장 단단한 실력이 되어 빛날 거예요. 조급해하지 않아도 당신의 속도는 충분히 훌륭합니다.", colorName: "미드나잇 사파이어", colorHex: "#243b82", keyword: "#단단한성장" },
          { text: "올 한 해 내딛는 모든 작은 발걸음이 결국 원하던 꿈의 문 앞에 닿을 거예요. 스스로를 믿고 당당하게 걸어가세요.", colorName: "샴페인 골드", colorHex: "#e5c16c", keyword: "#자신감충전" },
          { text: "매일의 목표와 고민을 묵묵히 해내온 당신은 이미 대단한 사람이에요. 2027년에는 노력한 만큼 기분 좋은 보상이 쏟아질 거예요.", colorName: "스노우 펄 화이트", colorHex: "#f4f6fc", keyword: "#노력의결실" },
          { text: "잠시 멈춰 서서 숨을 고르는 시간도 성장의 일부예요. 2027년에는 마음의 여유와 따뜻한 행운이 늘 곁에 머물기를 바랍니다.", colorName: "라벤더 미스트", colorHex: "#9b7ede", keyword: "#마음의여유" },
          { text: "예상치 못한 기분 좋은 우연이 찾아와 일상을 반짝이게 만들 거예요. 설레는 마음으로 새로운 한 해를 맞이해 보세요.", colorName: "로열 바이올렛", colorHex: "#5d3891", keyword: "#설레는기회" },
          { text: "남들과 비교하느라 스스로를 작게 만들지 마세요. 당신만의 고유한 색깔이 2027년 가장 많은 사람들의 시선을 사로잡을 거예요.", colorName: "오로라 퍼플", colorHex: "#7c4dff", keyword: "#나만의색깔" },
          { text: "고민하던 선택의 갈림길에서 가장 현명하고 후회 없는 길을 만나게 될 거예요. 당신의 직감을 믿고 한 걸음 내디뎌 보세요.", colorName: "스타라이트 실버", colorHex: "#c9d4e8", keyword: "#현명한선택" },
          { text: "바쁜 일상 속에서도 소중한 사람들과 웃음 짓는 따뜻한 순간들이 가득할 거예요. 당신의 진심이 깊은 인연으로 돌아옵니다.", colorName: "로즈 쿼츠", colorHex: "#e89eb8", keyword: "#따뜻한인연" },
          { text: "포기하고 싶었던 순간에도 끝까지 해내려 했던 마음이 2027년 기적 같은 성취의 열쇠가 되어줄 거예요.", colorName: "에메랄드 민트", colorHex: "#38b28d", keyword: "#기적의성취" },
          { text: "올해는 건강과 활력이 넘쳐 무엇이든 즐겁게 도전할 수 있는 한 해가 될 거예요. 맛있는 음식과 충분한 휴식도 꼭 챙기세요.", colorName: "피치 코랄", colorHex: "#f28b79", keyword: "#건강과활력" },
          { text: "작은 호기심으로 시작한 일이 2027년 일상을 바꾸는 멋진 이야기로 자라날 거예요. 망설이지 말고 시작해 보세요.", colorName: "코발트 블루", colorHex: "#2b59c3", keyword: "#새로운도전" },
          { text: "힘들 때마다 곁을 지켜주는 든든한 응원군이 늘 함께하고 있어요. 혼자 짊어지려 하지 말고 가끔은 기대어도 괜찮습니다.", colorName: "웜 아이보리", colorHex: "#f3ead8", keyword: "#든든한응원" },
          { text: "2027년에는 당신의 아이디어와 재능이 제자리를 찾아 반짝반짝 빛을 발할 거예요. 준비된 당신에게 최고의 무대가 열립니다.", colorName: "앰버 골드", colorHex: "#d99b38", keyword: "#재능만개" },
          { text: "지나간 아쉬움은 하얀 눈과 함께 보내버리세요. 새하얀 도화지 위에 그리는 2027년은 분명 가장 아름다운 그림이 될 거예요.", colorName: "윈터 스카이", colorHex: "#7aa7e8", keyword: "#산뜻한출발" },
          { text: "밤하늘의 별처럼 묵묵히 자리를 지켜온 당신에게 2027년 가장 눈부신 스포트라이트가 비춰질 거예요. 마음껏 빛나세요.", colorName: "문라이트 옐로우", colorHex: "#f5d77f", keyword: "#눈부신주인공" },
          { text: "작은 성취에도 스스로를 아낌없이 칭찬해 주세요. 긍정적인 마음이 더 큰 행운과 기분 좋은 소식들을 자석처럼 끌어당길 거예요.", colorName: "벨벳 플럼", colorHex: "#6e2c7b", keyword: "#행운자석" },
          { text: "배움의 즐거움과 새로운 영감이 샘솟는 한 해가 될 거예요. 책 한 권, 대화 한 마디에서 기분 좋은 힌트를 얻게 됩니다.", colorName: "인디고 나이트", colorHex: "#262b66", keyword: "#영감의원천" },
          { text: "어제보다 조금 더 단단하고 부드러워진 모습을 만나게 될 거예요. 어떤 바람이 불어도 흔들리지 않는 멋진 나무처럼 자라납니다.", colorName: "포레스트 세이지", colorHex: "#6a9c78", keyword: "#흔들림없는중심" },
          { text: "2027년 달력에는 기분 좋은 약속과 설레는 여행, 뿌듯한 기념일들이 빼곡히 채워질 거예요. 매일이 작은 축제가 됩니다.", colorName: "선셋 마젠타", colorHex: "#b84a8c", keyword: "#설레는일상" },
          { text: "건넨 다정한 말 한마디가 돌고 돌아 2027년 가장 큰 복이 되어 돌아올 거예요. 올 한 해도 정말 잘 해낼 수 있습니다!", colorName: "크리스탈 블루", colorHex: "#8ec5fc", keyword: "#다정한행복" }
        ];

        const TARGET_CONFIG = {
          student: { label: "대학생을 위한 응원", prefix: "치열한 청춘을 걷고 있는 너에게," },
          friend: { label: "소중한 친구에게", prefix: "언제나 내 편이 되어주는 친구야," },
          lover: { label: "사랑하는 연인에게", prefix: "함께하는 매일이 선물인 너에게," },
          family: { label: "따뜻한 가족에게", prefix: "가장 든든한 울타리가 되어주는 가족에게," }
        };

        let currentTarget = "student";
        let lastIndex = -1;
        let isTransitioning = false;

        const stageGift = document.getElementById("stage-gift");
        const stageEnvelope = document.getElementById("stage-envelope");
        const stageLetter = document.getElementById("stage-letter");
        const giftBtn = document.getElementById("gift-btn");
        const envelopeBtn = document.getElementById("envelope-btn");
        const backToStartBtn = document.getElementById("back-to-start-btn");
        const retryBtn = document.getElementById("retry-btn");
        const targetBtns = document.querySelectorAll(".target-btn");

        const envelopeRecipientText = document.getElementById("envelope-recipient-text");
        const letterBadgeTarget = document.getElementById("letter-badge-target");
        const letterMessage = document.getElementById("letter-message");
        const luckyColorSwatch = document.getElementById("lucky-color-swatch");
        const luckyColorName = document.getElementById("lucky-color-name");
        const luckyKeyword = document.getElementById("lucky-keyword");

        function getSafeTargetInfo(key) {
          return TARGET_CONFIG[key] || TARGET_CONFIG.student;
        }

        function switchStage(targetStage) {
          [stageGift, stageEnvelope, stageLetter].forEach((el) => el.classList.remove("active"));
          targetStage.classList.add("active");
        }

        function resetToStart() {
          isTransitioning = false;
          giftBtn.classList.remove("opening");
          envelopeBtn.classList.remove("opening");
          switchStage(stageGift);
        }

        // 타깃 탭 선택 처리 (애니메이션 진행 중 충돌 방지)
        targetBtns.forEach((btn) => {
          btn.addEventListener("click", () => {
            if (isTransitioning) return;
            const selectedKey = btn.dataset.target;
            if (!TARGET_CONFIG[selectedKey]) return;

            targetBtns.forEach((b) => b.classList.remove("active"));
            btn.classList.add("active");
            currentTarget = selectedKey;

            const targetInfo = getSafeTargetInfo(currentTarget);
            envelopeRecipientText.textContent = `${targetInfo.label} 편지`;

            if (stageLetter.classList.contains("active")) {
              renderRandomFortune();
            }
          });
        });

        // 1단계: 고양이 눈사람 열기 -> 비밀 편지 봉투 등장
        giftBtn.addEventListener("click", () => {
          if (isTransitioning || giftBtn.classList.contains("opening")) return;
          isTransitioning = true;
          giftBtn.classList.add("opening");
          launchCelebration(50);

          setTimeout(() => {
            giftBtn.classList.remove("opening");
            const targetInfo = getSafeTargetInfo(currentTarget);
            envelopeRecipientText.textContent = `${targetInfo.label} 편지`;
            switchStage(stageEnvelope);
            isTransitioning = false;
          }, 680);
        });

        // 2단계: 미래에서 온 비밀 편지 봉투 클릭 -> 편지 내용 공개
        envelopeBtn.addEventListener("click", () => {
          if (isTransitioning || envelopeBtn.classList.contains("opening")) return;
          isTransitioning = true;
          envelopeBtn.classList.add("opening");
          renderRandomFortune();
          launchCelebration(85);

          setTimeout(() => {
            envelopeBtn.classList.remove("opening");
            switchStage(stageLetter);
            isTransitioning = false;
          }, 620);
        });

        // 2단계에서 처음으로 돌아가기 버튼
        backToStartBtn.addEventListener("click", () => {
          if (isTransitioning) return;
          resetToStart();
        });

        // 3단계에서 다시 뽑기 버튼
        retryBtn.addEventListener("click", () => {
          if (isTransitioning) return;
          resetToStart();
        });

        function renderRandomFortune() {
          if (!FORTUNE_MESSAGES.length) return;
          let idx = Math.floor(Math.random() * FORTUNE_MESSAGES.length);
          if (idx === lastIndex && FORTUNE_MESSAGES.length > 1) {
            idx = (idx + 1) % FORTUNE_MESSAGES.length;
          }
          lastIndex = idx;

          const item = FORTUNE_MESSAGES[idx];
          const targetInfo = getSafeTargetInfo(currentTarget);

          letterBadgeTarget.textContent = targetInfo.label;
          letterMessage.textContent = `${targetInfo.prefix} ${item.text}`;
          luckyColorSwatch.style.backgroundColor = item.colorHex;
          luckyColorName.textContent = item.colorName;
          luckyKeyword.textContent = item.keyword;
        }

        // 배경 눈 내리기 & 반짝이는 별빛 애니메이션
        const bgCanvas = document.getElementById("bg-canvas");
        const bgCtx = bgCanvas.getContext("2d");
        let width = Math.max(window.innerWidth, 300);
        let height = Math.max(window.innerHeight, 400);
        bgCanvas.width = width;
        bgCanvas.height = height;

        const stars = Array.from({ length: 80 }, () => ({
          nx: Math.random(),
          ny: Math.random() * 0.72,
          r: Math.random() * 1.8 + 0.6,
          phase: Math.random() * Math.PI * 2,
          speed: Math.random() * 0.03 + 0.015
        }));

        const snowflakes = Array.from({ length: 140 }, () => ({
          x: Math.random() * width,
          y: Math.random() * height,
          r: Math.random() * 3.5 + 1.5,
          vy: Math.random() * 1.15 + 0.6,
          vx: Math.random() * 0.6 - 0.3,
          swayPhase: Math.random() * Math.PI * 2,
          alpha: Math.random() * 0.55 + 0.42,
          isCrystal: Math.random() > 0.72
        }));

        function drawSnowCrystal(ctx, x, y, radius, alpha) {
          ctx.save();
          ctx.translate(x, y);
          ctx.strokeStyle = `rgba(255, 255, 255, ${alpha})`;
          ctx.lineWidth = 1.1;
          for (let i = 0; i < 6; i++) {
            ctx.rotate(Math.PI / 3);
            ctx.beginPath();
            ctx.moveTo(0, 0);
            ctx.lineTo(0, radius * 1.55);
            ctx.stroke();
          }
          ctx.restore();
        }

        function animateBackground() {
          bgCtx.clearRect(0, 0, width, height);

          // 반짝이는 별 그리기 (화면 비율 좌표 사용으로 리사이즈 시에도 균일 유지)
          stars.forEach((s) => {
            s.phase += s.speed;
            const opacity = 0.25 + ((Math.sin(s.phase) + 1) / 2) * 0.75;
            bgCtx.beginPath();
            bgCtx.arc(s.nx * width, s.ny * height, s.r, 0, Math.PI * 2);
            bgCtx.fillStyle = `rgba(255, 248, 225, ${opacity})`;
            bgCtx.fill();
          });

          // 눈 내리기 그리기
          snowflakes.forEach((f) => {
            f.swayPhase += 0.022;
            f.y += f.vy;
            f.x += f.vx + Math.sin(f.swayPhase) * 0.48;

            if (f.y > height + 10) {
              f.y = -10;
              f.x = Math.random() * width;
            }
            if (f.x > width + 10) f.x = -10;
            if (f.x < -10) f.x = width + 10;

            if (f.isCrystal) {
              drawSnowCrystal(bgCtx, f.x, f.y, f.r, f.alpha);
            } else {
              bgCtx.beginPath();
              bgCtx.arc(f.x, f.y, f.r, 0, Math.PI * 2);
              bgCtx.fillStyle = `rgba(255, 255, 255, ${f.alpha})`;
              bgCtx.fill();
            }
          });

          requestAnimationFrame(animateBackground);
        }

        // 축하 별가루 폭죽 애니메이션
        const celCanvas = document.getElementById("celebration-canvas");
        const celCtx = celCanvas.getContext("2d");
        celCanvas.width = width;
        celCanvas.height = height;
        let particles = [];

        function launchCelebration(count) {
          const colors = ["#ffffff", "#e9ca7a", "#b993ff", "#d4b8ff", "#8ec5fc"];
          const cx = width / 2;
          const cy = height * 0.46;

          for (let i = 0; i < count; i++) {
            const angle = Math.random() * Math.PI * 2;
            const speed = Math.random() * 5.5 + 2;
            particles.push({
              x: cx,
              y: cy,
              vx: Math.cos(angle) * speed,
              vy: Math.sin(angle) * speed - 2,
              size: Math.random() * 4.5 + 2.5,
              color: colors[Math.floor(Math.random() * colors.length)],
              life: 1
            });
          }
        }

        function animateCelebration() {
          celCtx.clearRect(0, 0, width, height);
          particles = particles.filter((p) => p.life > 0.02);

          particles.forEach((p) => {
            p.x += p.vx;
            p.y += p.vy;
            p.vy += 0.12;
            p.life *= 0.96;

            celCtx.save();
            celCtx.globalAlpha = p.life;
            celCtx.fillStyle = p.color;
            celCtx.beginPath();
            celCtx.arc(p.x, p.y, p.size, 0, Math.PI * 2);
            celCtx.fill();
            celCtx.restore();
          });

          requestAnimationFrame(animateCelebration);
        }

        window.addEventListener("resize", () => {
          width = bgCanvas.width = celCanvas.width = Math.max(window.innerWidth, 300);
          height = bgCanvas.height = celCanvas.height = Math.max(window.innerHeight, 400);
        });

        animateBackground();
        animateCelebration();
      } catch (err) {
        console.error("2027 새해 행운 메시지 초기화 중 오류:", err);
      }
    });
  </script>
</body>
</html>index.html…]()
