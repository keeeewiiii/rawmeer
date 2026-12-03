<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>For You</title>
  <link rel="preconnect" href="https://fonts.googleapis.com" />
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin />
  <link href="https://fonts.googleapis.com/css2?family=Lora:ital,wght@0,400;0,500;1,400&family=Montserrat:wght@500;600&display=swap" rel="stylesheet" />
  <style>
    :root {
      --bg-pink: #f7d9d9;
      --env-red: #ff2a2a;
      --env-side: #ff9999;
      --env-bottom: #ff8585;
      --env-inside: #d92626;
      --paper-bg: #ffffff;
      --text-color: #2f2424;
    }

    * {
      box-sizing: border-box;
      margin: 0;
      padding: 0;
    }

    body {
      min-height: 100vh;
      background-color: var(--bg-pink);
      display: flex;
      flex-direction: column;
      align-items: center;
      justify-content: center;
      font-family: 'Montserrat', sans-serif;
      overflow-x: hidden;
      padding: 20px;
    }

    .scene {
      display: flex;
      flex-direction: column;
      align-items: center;
      justify-content: center;
      width: 100%;
      max-width: 720px;
      margin-top: 140px;
      transition: margin-top 0.6s cubic-bezier(0.22, 1, 0.36, 1);
    }

    .scene.is-open {
      margin-top: 250px;
    }

    /* Envelope Wrapper */
    .envelope-wrapper {
      position: relative;
      width: 300px;
      height: 190px;
      cursor: pointer;
      filter: drop-shadow(0 12px 20px rgba(0, 0, 0, 0.14));
      user-select: none;
    }

    /* Envelope Back / Interior */
    .envelope-back {
      position: absolute;
      inset: 0;
      background-color: var(--env-inside);
      border-radius: 2px;
      z-index: 1;
    }

    /* Pop-Out Flower Bouquet */
    .bouquet {
      position: absolute;
      right: 40px;
      bottom: 24px;
      width: 155px;
      height: 195px;
      z-index: 2;
      pointer-events: none;
      opacity: 0;
      transform: translate(0, 20px) rotate(0deg) scale(0.65);
      transform-origin: bottom center;
      transition:
        transform 0.75s cubic-bezier(0.34, 1.4, 0.64, 1),
        opacity 0.35s ease,
        z-index 0s linear 0.3s;
    }

    .scene.is-open .bouquet {
      opacity: 1;
      z-index: 7;
      transform: translate(175px, -210px) rotate(14deg) scale(1);
      transition-delay: 0.25s;
    }

    /* Letter Card */
    .letter {
      position: absolute;
      left: 50%;
      bottom: 8px;
      width: 276px;
      height: 170px;
      transform: translateX(-50%) translateY(0);
      background-color: var(--paper-bg);
      border-radius: 3px;
      padding: 24px 26px;
      z-index: 3;
      box-shadow: 0 4px 16px rgba(0, 0, 0, 0.08);
      overflow: hidden;
      transition:
        transform 0.65s cubic-bezier(0.22, 1, 0.36, 1),
        width 0.65s cubic-bezier(0.22, 1, 0.36, 1),
        height 0.65s cubic-bezier(0.22, 1, 0.36, 1),
        box-shadow 0.65s ease;
    }

    .scene.is-open .letter {
      width: min(420px, 88vw);
      height: 365px;
      transform: translateX(-50%) translateY(-205px);
      box-shadow: 0 14px 34px rgba(0, 0, 0, 0.12);
      z-index: 6;
      overflow-y: auto;
      cursor: default;
      transition-delay: 0.22s;
    }

    /* Subtle scrollbar for smaller screens */
    .letter::-webkit-scrollbar {
      width: 4px;
    }
    .letter::-webkit-scrollbar-thumb {
      background: #f0baba;
      border-radius: 4px;
    }

    .letter-content {
      font-family: 'Lora', Georgia, serif;
      color: var(--text-color);
      font-size: 0.94rem;
      line-height: 1.68;
      opacity: 0;
      transition: opacity 0.35s ease;
    }

    .scene.is-open .letter-content {
      opacity: 1;
      transition-delay: 0.45s;
    }

    .letter-content p {
      margin-bottom: 14px;
    }

    .letter-content p:last-child {
      margin-bottom: 0;
    }

    .letter-greeting {
      font-weight: 500;
    }

    .letter-signoff {
      margin-top: 16px;
      font-style: italic;
    }

    /* Envelope Front Pocket (Left, Right, Bottom Triangles) */
    .envelope-front {
      position: absolute;
      inset: 0;
      z-index: 4;
      pointer-events: none;
    }

    /* Left & Right Side Flaps */
    .envelope-front::before {
      content: '';
      position: absolute;
      inset: 0;
      border-left: 150px solid var(--env-side);
      border-right: 150px solid var(--env-side);
      border-top: 95px solid transparent;
      border-bottom: 95px solid transparent;
    }

    /* Bottom Flap */
    .envelope-front::after {
      content: '';
      position: absolute;
      inset: 0;
      border-bottom: 102px solid #ff8585;
      border-left: 150px solid transparent;
      border-right: 150px solid transparent;
    }

    /* Top Flap */
    .envelope-flap {
      position: absolute;
      top: 0;
      left: 0;
      width: 0;
      height: 0;
      border-top: 106px solid var(--env-red);
      border-left: 150px solid transparent;
      border-right: 150px solid transparent;
      transform-origin: top center;
      transition: transform 0.45s cubic-bezier(0.4, 0, 0.2, 1), z-index 0s linear 0.22s;
      z-index: 5;
      pointer-events: none;
    }

    .scene.is-open .envelope-flap {
      transform: rotateX(180deg);
      z-index: 1;
      transition: transform 0.45s cubic-bezier(0.4, 0, 0.2, 1), z-index 0s linear 0.15s;
    }

    /* Floating Hearts Container */
    .hearts-layer {
      position: absolute;
      top: 0;
      left: 50%;
      width: 300px;
      height: 190px;
      transform: translateX(-50%);
      pointer-events: none;
      z-index: 8;
    }

    .floating-heart {
      position: absolute;
      bottom: 90px;
      width: 16px;
      height: 16px;
      opacity: 0;
      animation: floatUp var(--dur, 2.4s) ease-out forwards;
    }

    @keyframes floatUp {
      0% {
        opacity: 0;
        transform: translate(0, 0) scale(0.5);
      }
      18% {
        opacity: 0.9;
      }
      100% {
        opacity: 0;
        transform: translate(var(--dx, 0px), var(--dy, -220px)) scale(1.05);
      }
    }

    /* Controls */
    .controls {
      margin-top: 32px;
      display: flex;
      gap: 16px;
      z-index: 10;
    }

    .btn {
      background: transparent;
      border: 1.5px solid var(--env-red);
      color: var(--env-red);
      font-family: 'Montserrat', sans-serif;
      font-size: 12px;
      font-weight: 600;
      letter-spacing: 0.08em;
      text-transform: uppercase;
      padding: 10px 28px;
      border-radius: 3px;
      cursor: pointer;
      transition: background-color 0.2s ease, color 0.2s ease, transform 0.1s ease;
    }

    .btn:hover {
      background-color: var(--env-red);
      color: #ffffff;
    }

    .btn:active {
      transform: scale(0.97);
    }

    @media (max-width: 640px) {
      .scene.is-open {
        margin-top: 320px;
      }
      .scene.is-open .letter {
        height: 360px;
        transform: translateX(-50%) translateY(-195px);
      }
      .bouquet {
        width: 120px;
        height: 150px;
        right: 90px;
      }
      .scene.is-open .bouquet {
        transform: translate(115px, -310px) rotate(14deg) scale(0.95);
      }
    }
  </style>
</head>
<body>

  <main class="scene" id="scene">
    <div class="envelope-wrapper" id="envelope" title="Click to open">
      <div class="envelope-back"></div>

      <!-- Pop-out Flower Bouquet SVG -->
      <div class="bouquet" aria-hidden="true">
        <svg viewBox="0 0 160 200" fill="none" xmlns="http://www.w3.org/2000/svg">
          <!-- Greenery / Leaves -->
          <path d="M80 120 C52 95, 32 72, 28 46 C48 54, 65 76, 80 120 Z" fill="#68a67d"/>
          <path d="M80 120 C108 95, 128 72, 132 46 C112 54, 95 76, 80 120 Z" fill="#57946c"/>
          <path d="M80 112 C42 104, 20 96, 12 78 C34 76, 58 88, 80 112 Z" fill="#7ab88f"/>
          <path d="M80 112 C118 104, 140 96, 148 78 C126 76, 102 88, 80 112 Z" fill="#68a67d"/>
          <path d="M80 105 C68 72, 68 42, 80 18 C92 42, 92 72, 80 105 Z" fill="#7ab88f"/>

          <!-- Stems -->
          <path d="M52 68 L80 155" stroke="#4c825f" stroke-width="3.5" stroke-linecap="round"/>
          <path d="M108 68 L80 155" stroke="#4c825f" stroke-width="3.5" stroke-linecap="round"/>
          <path d="M80 48 L80 155" stroke="#4c825f" stroke-width="4" stroke-linecap="round"/>
          <path d="M38 92 L80 155" stroke="#4c825f" stroke-width="3" stroke-linecap="round"/>
          <path d="M122 92 L80 155" stroke="#4c825f" stroke-width="3" stroke-linecap="round"/>

          <!-- Small White Daisies -->
          <g transform="translate(36, 86)">
            <circle cx="0" cy="-8" r="5" fill="#ffffff"/>
            <circle cx="8" cy="0" r="5" fill="#ffffff"/>
            <circle cx="0" cy="8" r="5" fill="#ffffff"/>
            <circle cx="-8" cy="0" r="5" fill="#ffffff"/>
            <circle cx="0" cy="0" r="4.5" fill="#ffd166"/>
          </g>
          <g transform="translate(124, 86)">
            <circle cx="0" cy="-8" r="5" fill="#ffffff"/>
            <circle cx="8" cy="0" r="5" fill="#ffffff"/>
            <circle cx="0" cy="8" r="5" fill="#ffffff"/>
            <circle cx="-8" cy="0" r="5" fill="#ffffff"/>
            <circle cx="0" cy="0" r="4.5" fill="#ffd166"/>
          </g>

          <!-- Left Coral Rose -->
          <g transform="translate(52, 64)">
            <circle cx="0" cy="0" r="20" fill="#ff6b6b"/>
            <circle cx="-3" cy="-2" r="14" fill="#ff8585"/>
            <path d="M-7 -2 C-7 -8, 6 -8, 6 -1 C6 5, -4 6, -4 0 C-4 -3, 2 -3, 2 0" stroke="#e03131" stroke-width="2.5" stroke-linecap="round"/>
          </g>

          <!-- Right Blush Rose -->
          <g transform="translate(108, 64)">
            <circle cx="0" cy="0" r="20" fill="#ff8fa3"/>
            <circle cx="3" cy="-2" r="14" fill="#ffb3c1"/>
            <path d="M-7 -2 C-7 -8, 6 -8, 6 -1 C6 5, -4 6, -4 0 C-4 -3, 2 -3, 2 0" stroke="#e64980" stroke-width="2.5" stroke-linecap="round"/>
          </g>

          <!-- Center Red Rose -->
          <g transform="translate(80, 46)">
            <circle cx="0" cy="0" r="23" fill="#ff2a2a"/>
            <circle cx="0" cy="-2" r="16" fill="#ff5252"/>
            <path d="M-8 -2 C-8 -9, 7 -9, 7 -1 C7 6, -5 7, -5 0 C-5 -4, 3 -4, 3 0" stroke="#b81414" stroke-width="2.8" stroke-linecap="round"/>
          </g>

          <!-- Kraft Paper Cone Wrap -->
          <polygon points="44,104 116,104 80,192" fill="#f3d5b5"/>
          <polygon points="80,104 116,104 80,192" fill="#e6be9a"/>
          <polygon points="52,104 108,104 80,122" fill="#d4a373"/>

          <!-- Red Ribbon Bow -->
          <path d="M80 142 C66 132, 58 146, 80 146 C102 146, 94 132, 80 142 Z" fill="#ff2a2a"/>
          <path d="M80 144 L68 162" stroke="#ff2a2a" stroke-width="3.5" stroke-linecap="round"/>
          <path d="M80 144 L92 162" stroke="#ff2a2a" stroke-width="3.5" stroke-linecap="round"/>
          <circle cx="80" cy="144" r="4" fill="#d92626"/>
        </svg>
      </div>

      <!-- Pop-out Letter -->
      <article class="letter" id="letter">
        <div class="letter-content">
          <p class="letter-greeting">hello there, my super super senior.</p>
          <p>
            three months of “i hate yous,” “why are you always asleep?” and constant bursts of irritation every time you attempt to indulge in a little pda. and yet, somehow, here we are. i know this might come off as super silly, but i just wanted to take a moment to thank you for putting up with me all this while.
          </p>
          <p>
            happy anniversary, baby. may we set sail for many more months of bickering, fondness, and our wonderfully dysfunctional little romance.
          </p>
          <p class="letter-signoff">
            with all my love,<br />
            sudhi
          </p>
        </div>
      </article>

      <div class="envelope-front"></div>
      <div class="envelope-flap"></div>
      <div class="hearts-layer" id="heartsLayer"></div>
    </div>

    <div class="controls">
      <button class="btn" id="openBtn" type="button">Open</button>
      <button class="btn" id="closeBtn" type="button">Close</button>
    </div>
  </main>

  <script>
    const scene = document.getElementById('scene');
    const envelope = document.getElementById('envelope');
    const openBtn = document.getElementById('openBtn');
    const closeBtn = document.getElementById('closeBtn');
    const heartsLayer = document.getElementById('heartsLayer');

    let isOpen = false;

    function spawnHearts() {
      heartsLayer.innerHTML = '';
      const heartCount = 6;

      for (let i = 0; i < heartCount; i++) {
        const heart = document.createElement('div');
        heart.className = 'floating-heart';

        const startX = 75 + (i * 28) + (Math.random() * 14 - 7);
        const driftX = (Math.random() - 0.5) * 90;
        const riseY = -(210 + Math.random() * 90);
        const duration = 2.0 + Math.random() * 0.8;
        const delay = 0.25 + i * 0.14;

        heart.style.left = `${startX}px`;
        heart.style.setProperty('--dx', `${driftX}px`);
        heart.style.setProperty('--dy', `${riseY}px`);
        heart.style.setProperty('--dur', `${duration}s`);
        heart.style.animationDelay = `${delay}s`;

        heart.innerHTML = `
          <svg viewBox="0 0 24 24" fill="#ff2a2a" width="100%" height="100%">
            <path d="M12 21.35l-1.45-1.32C5.4 15.36 2 12.28 2 8.5 2 5.42 4.42 3 7.5 3c1.74 0 3.41.81 4.5 2.09C13.09 3.81 14.76 3 16.5 3 19.58 3 22 5.42 22 8.5c0 3.78-3.4 6.86-8.55 11.54L12 21.35z"/>
          </svg>
        `;

        heartsLayer.appendChild(heart);
      }
    }

    function openEnvelope() {
      if (isOpen) return;
      isOpen = true;
      scene.classList.add('is-open');
      spawnHearts();
    }

    function closeEnvelope() {
      if (!isOpen) return;
      isOpen = false;
      scene.classList.remove('is-open');
      heartsLayer.innerHTML = '';
    }

    openBtn.addEventListener('click', openEnvelope);
    closeBtn.addEventListener('click', closeEnvelope);
    envelope.addEventListener('click', (e) => {
      if (!isOpen) {
        openEnvelope();
      } else if (!e.target.closest('.letter')) {
        closeEnvelope();
      }
    });
  </script>
</body>
</html>
