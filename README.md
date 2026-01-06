# gildong-roulette<!doctype html>
<html lang="ko">
<head>
  <meta charset="utf-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1" />
  <title>헬키푸키 길동점 룰렛</title>
  <style>
    body { font-family: system-ui, -apple-system, Segoe UI, Roboto, Arial, sans-serif; margin: 0; padding: 24px; background:#fafafa; }
    .wrap { max-width: 520px; margin: 0 auto; }
    .card { background:#fff; border:1px solid #e8e8e8; border-radius: 14px; padding: 18px; box-shadow: 0 4px 14px rgba(0,0,0,.04); }
    h1 { font-size: 18px; margin: 0 0 10px; }
    p { margin: 8px 0; color:#333; line-height:1.5; }
    .wheelBox { display:flex; justify-content:center; margin: 16px 0 10px; }
    .wheel {
      width: 280px; height: 280px; border-radius: 50%;
      border: 10px solid #222; position: relative; overflow: hidden;
      transform: rotate(0deg); transition: transform 4s cubic-bezier(.12,.78,.12,1);
      background: conic-gradient(#ffd6d6 0 20%, #fff2cc 20% 45%, #d9f2ff 45% 65%, #e6ffd9 65% 85%, #e9ddff 85% 100%);
    }
    .pointer {
      width: 0; height: 0; border-left: 14px solid transparent; border-right: 14px solid transparent;
      border-bottom: 22px solid #222; margin: 0 auto 8px;
    }
    .labels { position:absolute; inset:0; display:flex; align-items:center; justify-content:center; }
    .labels div { position:absolute; width: 100%; text-align:center; font-weight:700; font-size:14px; }
    .btn { width:100%; padding: 12px 14px; border-radius: 12px; border: none; font-size:16px; font-weight:700; cursor:pointer; }
    .btnSpin { background:#222; color:#fff; }
    .btnGet  { background:#ffe600; color:#111; display:none; margin-top: 10px; }
    .muted { color:#666; font-size:13px; }
    .result { margin-top: 12px; font-weight:800; font-size: 18px; }
  </style>
</head>
<body>
  <div class="wrap">
    <div class="card">
      <h1>리뷰 감사 룰렛 이벤트 🎯</h1>
      <p class="muted">아래 버튼을 눌러 룰렛을 돌리면 당첨 쿠폰을 바로 받을 수 있어요.</p>

      <div class="pointer"></div>
      <div class="wheelBox">
        <div id="wheel" class="wheel">
          <div class="labels">
            <div style="transform: rotate(18deg) translateY(-120px);">음료</div>
            <div style="transform: rotate(63deg) translateY(-120px);">3,000원</div>
            <div style="transform: rotate(117deg) translateY(-120px);">떡볶이</div>
            <div style="transform: rotate(162deg) translateY(-120px);">순대</div>
            <div style="transform: rotate(234deg) translateY(-120px);">미니샐러드</div>
          </div>
        </div>
      </div>

      <button id="spinBtn" class="btn btnSpin">룰렛 돌리기</button>
      <div id="result" class="result"></div>
      <button id="getBtn" class="btn btnGet">쿠폰 받기</button>

      <p class="muted" style="margin-top:12px;">
        * 쿠폰은 카카오톡 채널에서 확인/사용 가능합니다. (네트워크 상황에 따라 로딩이 걸릴 수 있어요)
      </p>
    </div>
  </div>

<script>
  // ✅ 여기 5개 URL만 네 쿠폰 링크로 바꿔 넣으면 완성!
  const prizes = [
    { name: "음료",       url: "여기에_음료쿠폰_URL",       weight: 30 },
    { name: "3,000원 할인", url: "여기에_3000원쿠폰_URL",     weight: 5  },
    { name: "떡볶이 1인",  url: "여기에_떡볶이쿠폰_URL",     weight: 12 },
    { name: "순대",       url: "여기에_순대쿠폰_URL",       weight: 8  },
    { name: "미니샐러드",  url: "여기에_미니샐러드쿠폰_URL",  weight: 45 }
  ];

  // (선택) 하루 1회 제한: 필요 없으면 아래 true를 false로 바꿔.
  const limitOncePerDay = true;
  const key = "hp_gildong_roulette_last";

  const wheel = document.getElementById("wheel");
  const spinBtn = document.getElementById("spinBtn");
  const getBtn  = document.getElementById("getBtn");
  const result  = document.getElementById("result");

  let chosen = null;
  let spinning = false;

  function weightedPick(items) {
    const total = items.reduce((s, x) => s + x.weight, 0);
    let r = Math.random() * total;
    for (const it of items) {
      r -= it.weight;
      if (r <= 0) return it;
    }
    return items[items.length - 1];
  }

  function canSpinToday() {
    if (!limitOncePerDay) return true;
    const last = localStorage.getItem(key);
    if (!last) return true;
    const lastDate = new Date(last);
    const now = new Date();
    return now.toDateString() !== lastDate.toDateString();
  }

  function markSpun() {
    if (!limitOncePerDay) return;
    localStorage.setItem(key, new Date().toISOString());
  }

  spinBtn.addEventListener("click", () => {
    if (spinning) return;

    if (!canSpinToday()) {
      result.textContent = "오늘은 이미 참여했어요! 내일 다시 도전해주세요 🙂";
      return;
    }

    spinning = true;
    chosen = weightedPick(prizes);

    // 룰렛 회전(시각효과용) — 결과는 chosen으로 이미 확정
    const spins = 6; // 많이 돌수록 재미
    const deg = spins * 360 + Math.floor(Math.random() * 360);
    wheel.style.transform = `rotate(${deg}deg)`;

    result.textContent = "";
    getBtn.style.display = "none";

    setTimeout(() => {
      markSpun();
      result.textContent = `🎉 당첨: ${chosen.name}`;
      getBtn.style.display = "block";
      spinning = false;
    }, 4200);
  });

  getBtn.addEventListener("click", () => {
    if (!chosen) return;
    // iOS에서 팝업 차단이 있을 수 있어 버튼 클릭으로 직접 이동시키는 방식이 안전
    window.location.href = chosen.url;
  });
</script>
</body>
</html>
