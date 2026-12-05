<!doctype html>
<html lang="ko">
  <head>
    <meta charset="utf-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1" />
    <meta name="theme-color" content="#f6f7fb" />
    <title>뱅!</title>
    <style>
      :root {
        color-scheme: light;
        font-family: Pretendard, -apple-system, BlinkMacSystemFont, "Segoe UI",
          sans-serif;
        color: #fa5151;
        background: #f6f7fb;
        font-synthesis: none;
        text-rendering: optimizeLegibility;
        -webkit-font-smoothing: antialiased;
        -moz-osx-font-smoothing: grayscale;
      }

      * {
        box-sizing: border-box;
      }

      body {
        min-width: 320px;
        min-height: 100vh;
        margin: 0;
        padding: 48px 20px;
        background:
          radial-gradient(ellipse at 10% 5%, #e8e9ff 0, transparent 34%),
          radial-gradient(ellipse at 95% 85%, #ffe9e8 0, transparent 30%),
          #f6f7fb;
      }

      button {
        font: inherit;
      }

      .page {
        width: min(100%, 720px);
        margin: 0 auto;
      }

      .heading {
        margin: 0 0 28px;
        text-align: center;
      }

      .eyebrow {
        display: inline-flex;
        align-items: center;
        gap: 7px;
        margin-bottom: 12px;
        color: #d4b3b3;
        font-size: 13px;
        font-weight: 750;
        letter-spacing: 0.04em;
      }

      h1 {
        margin: 0;
        font-size: clamp(30px, 6vw, 42px);
        letter-spacing: -0.055em;
      }

      .subtitle {
        margin: 11px 0 0;
        color: #b85f5f;
        font-size: 15px;
      }

      .card {
        overflow: hidden;
        border: 1px solid #ff0000;
        border-radius: 22px;
        background: #fff;
        box-shadow: 0 18px 55px #25234b12;
      }

      .card-content {
        padding: clamp(22px, 5vw, 34px);
      }

      .choices {
        display: grid;
        grid-template-columns: repeat(3, 1fr);
        gap: 12px;
        margin: 0;
        padding: 0;
        list-style: none;
      }

      .choice {
        display: grid;
        min-height: 112px;
        place-content: center;
        gap: 5px;
        border: 1px solid #eceaf8;
        border-radius: 15px;
        background: #fbfaff;
        text-align: center;
      }

      .choice-number {
        color: #5e0000;
        font-size: 32px;
        font-weight: 800;
        line-height: 1.1;
      }

      .choice-caption {
        color: #ca0000a6;
        font-size: 12px;
      }

      .draw-note {
        margin: 17px 0 0;
        color: #8b7777;
        font-size: 13px;
        line-height: 1.6;
        text-align: center;
      }

      .draw-button {
        width: 100%;
        min-height: 54px;
        margin-top: 24px;
        border: 0;
        border-radius: 13px;
        background: linear-gradient(110deg, #129b1d, #008116);
        box-shadow: 0 8px 18px #8ed892;
        color: #fff;
        font-size: 16px;
        font-weight: 750;
        cursor: pointer;
        transition: transform 150ms, box-shadow 150ms, opacity 150ms;
      }

      .draw-button:hover:not(:disabled) {
        transform: translateY(-2px);
        box-shadow: 0 11px 22px #7168e844;
      }

      .draw-button:disabled {
        box-shadow: none;
        cursor: not-allowed;
        opacity: 0.45;
      }

      .message {
        min-height: 20px;
        margin: 12px 0 0;
        color: #dc5d69;
        font-size: 13px;
        text-align: center;
      }

      .result {
        display: none;
        padding: 25px clamp(22px, 5vw, 34px) 30px;
        border-top: 1px solid #f0eff7;
        background: linear-gradient(135deg, #fbfaff, #fff8f8);
        text-align: center;
      }

      .result.visible {
        display: block;
        animation: appear 280ms ease-out;
      }

      .result-label {
        margin: 0 0 14px;
        color: #77778b;
        font-size: 13px;
        font-weight: 650;
      }

      .winners {
        display: flex;
        flex-wrap: wrap;
        justify-content: center;
        gap: 9px;
      }

      .winner {
        display: grid;
        width: 100px;
        height: 100px;
        place-content: center;
        border: 1px solid #e7e4ff;
        border-radius: 50%;
        background: white;
        color: #bb1313;
        font-size: 42px;
        font-weight: 800;
        animation: pop 300ms backwards;
      }

      .card-content.completed .choice {
        opacity: 0.55;
      }

      .footer {
        margin-top: 19px;
        color: #a0a0af;
        font-size: 12px;
        text-align: center;
      }

      @keyframes appear {
        from {
          transform: translateY(6px);
          opacity: 0;
        }
        to {
          transform: translateY(0);
          opacity: 1;
        }
      }

      @keyframes pop {
        from {
          transform: scale(0.85);
          opacity: 0;
        }
        to {
          transform: scale(1);
          opacity: 1;
        }
      }

      @media (max-width: 460px) {
        body {
          padding: 34px 14px;
        }

        .choices {
          gap: 8px;
        }
      }

      @media (prefers-reduced-motion: reduce) {
        *,
        *::before,
        *::after {
          scroll-behavior: auto !important;
          animation-duration: 0.01ms !important;
          animation-iteration-count: 1 !important;
          transition-duration: 0.01ms !important;
        }
      }
    </style>
  </head>
  <body>
    <main class="page">
      <header class="heading">
        <div class="eyebrow">✨ LUCKY DRAW</div>
        <h1>♡</h1>
        <p class="subtitle">사랑해?</p>
      </header>

      <section class="card" aria-label="뽑기 도구">
        <div class="card-content" id="card-content">
          <ul class="choices" aria-label="뽑기 항목">
            <li class="choice"><span class="choice-number">간암</span><span class="choice-caption">첫 번째</span></li>
            <li class="choice"><span class="choice-number">폐암</span><span class="choice-caption">두 번째</span></li>
            <li class="choice"><span class="choice-number">직장암</span><span class="choice-caption">세 번째</span></li>
          </ul>

          <button class="draw-button" id="draw-button" type="button">
            PEW!
          </button>
          <p class="message" id="message" role="status" aria-live="polite"></p>
          <p class="draw-note">뽑기는 한 번만 할 수 있어요.</p>
        </div>

        <div class="result" id="result" aria-live="polite">
          <p class="result-label">your......</p>
          <div class="winners" id="winners"></div>
        </div>
      </section>

      <footer class="footer">
        결과는 저장돼요.
      </footer>
    </main>

    <script>
      const storageKey = "today-lucky-draw-result-v1";
      const cardContent = document.querySelector("#card-content");
      const drawButton = document.querySelector("#draw-button");
      const message = document.querySelector("#message");
      const result = document.querySelector("#result");
      const winnersContainer = document.querySelector("#winners");

      function showResult(number) {
        const badge = document.createElement("span");
        badge.className = "winner";
        badge.textContent = String(number);
        winnersContainer.replaceChildren(badge);
        result.classList.add("visible");
        cardContent.classList.add("completed");
        drawButton.disabled = true;
        drawButton.textContent = "이미 뽑기를 완료했어요";
      }

      function drawNumber() {
        if (drawButton.disabled) return;

        const number = Math.floor(Math.random() * 3) + 1;
        try {
          window.localStorage.setItem(storageKey, String(number));
        } catch {
          message.textContent =
            "뽑기를 진행하지 못했어요.";
          return;
        }

        message.textContent = "";
        showResult(number);
      }

      drawButton.addEventListener("click", drawNumber);

      try {
        const savedResult = window.localStorage.getItem(storageKey);
        if (savedResult !== null) {
          const number = Number(savedResult);
          if ([1, 2, 3].includes(number)) {
            showResult(number);
          } else {
            drawButton.disabled = true;
            message.textContent =
              "다시 뽑을 수 없어요.";
          }
        }
      } catch {
        drawButton.disabled = true;
        message.textContent =
          "뽑기를 진행할 수 없어요.";
      }
    </script>
  </body>
</html>
