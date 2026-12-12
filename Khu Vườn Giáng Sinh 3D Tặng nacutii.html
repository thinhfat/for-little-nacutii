<!DOCTYPE html>
<html lang="vi">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Đồng Cỏ & Khu Vườn Giáng Sinh 3D Tặng nacutii</title>
  <style>
    :root {
      --bg-dark: #09162e;
      --panel: rgba(11, 22, 46, 0.86);
      --border: rgba(253, 224, 71, 0.36);
      --text: #f8fafc;
      --muted: #cbd5e1;
      --gold: #fbbf24;
    }

    * {
      box-sizing: border-box;
      margin: 0;
      padding: 0;
      user-select: none;
    }

    html, body {
      width: 100%;
      height: 100%;
      overflow: hidden;
      background: var(--bg-dark);
      color: var(--text);
      font-family: "Segoe UI", system-ui, -apple-system, BlinkMacSystemFont, sans-serif;
    }

    #world-3d {
      position: fixed;
      inset: 0;
      width: 100%;
      height: 100%;
      z-index: 1;
    }

    /* Màn khóa mật khẩu ngày sinh + bàn phím số */
    #lock-screen {
      position: fixed;
      inset: 0;
      z-index: 30;
      display: flex;
      align-items: center;
      justify-content: center;
      padding: 16px;
      overflow-y: auto;
      background:
        radial-gradient(circle at 20% 20%, rgba(251, 191, 36, 0.16), transparent 42%),
        radial-gradient(circle at 80% 25%, rgba(56, 189, 248, 0.18), transparent 45%),
        linear-gradient(160deg, #060c1b 0%, #0e2042 55%, #142b54 100%);
      transition: opacity 0.45s ease, visibility 0.45s ease;
    }

    #lock-screen.hidden {
      opacity: 0;
      visibility: hidden;
      pointer-events: none;
    }

    .lock-card {
      width: 100%;
      max-width: 410px;
      background: rgba(10, 21, 44, 0.92);
      border: 1px solid var(--border);
      border-radius: 24px;
      padding: 22px 20px;
      text-align: center;
      box-shadow: 0 24px 65px rgba(0, 0, 0, 0.72), 0 0 38px rgba(251, 191, 36, 0.14);
      backdrop-filter: blur(14px);
    }

    .badge {
      display: inline-block;
      padding: 4px 12px;
      border-radius: 999px;
      font-size: 11.5px;
      font-weight: 600;
      color: #fde68a;
      background: rgba(251, 191, 36, 0.14);
      border: 1px solid rgba(251, 191, 36, 0.32);
      margin-bottom: 10px;
    }

    .lock-card h1 {
      font-size: 22px;
      margin-bottom: 6px;
    }

    .lock-card p {
      font-size: 13.5px;
      color: var(--muted);
      line-height: 1.45;
      margin-bottom: 14px;
    }

    .pin-row {
      display: flex;
      justify-content: center;
      gap: 10px;
      margin-bottom: 8px;
    }

    .pin-box {
      width: 50px;
      height: 56px;
      border-radius: 14px;
      border: 1.5px solid rgba(255, 255, 255, 0.22);
      background: rgba(255, 255, 255, 0.06);
      color: #fff;
      font-size: 24px;
      font-weight: 700;
      text-align: center;
      outline: none;
      transition: transform 0.15s ease, border-color 0.2s ease, box-shadow 0.2s ease;
    }

    .pin-box:focus,
    .pin-box.active-slot {
      transform: translateY(-2px);
      border-color: var(--gold);
      box-shadow: 0 0 0 3px rgba(251, 191, 36, 0.24);
    }

    .hint-msg {
      min-height: 18px;
      font-size: 12px;
      color: #93c5fd;
      margin-bottom: 4px;
    }

    .err-msg {
      min-height: 18px;
      font-size: 12.5px;
      color: #fca5a5;
      font-weight: 500;
      margin-bottom: 10px;
    }

    .numpad {
      display: grid;
      grid-template-columns: repeat(3, 1fr);
      gap: 8px;
      max-width: 276px;
      margin: 0 auto 12px;
    }

    .num-key {
      height: 44px;
      border-radius: 12px;
      background: rgba(255, 255, 255, 0.08);
      border: 1px solid rgba(255, 255, 255, 0.16);
      color: #fff;
      font-size: 17px;
      font-weight: 700;
      display: flex;
      align-items: center;
      justify-content: center;
    }

    .num-key:hover {
      background: rgba(251, 191, 36, 0.2);
      border-color: rgba(251, 191, 36, 0.5);
    }

    .num-key.key-del {
      font-size: 13.5px;
      color: #fecaca;
    }

    .num-key.key-go {
      font-size: 13.5px;
      background: linear-gradient(135deg, #f59e0b, #ef4444);
      border-color: transparent;
      color: #fff;
    }

    .btn-group {
      display: flex;
      gap: 10px;
      justify-content: center;
      flex-wrap: wrap;
    }

    button {
      cursor: pointer;
      border: none;
      font-family: inherit;
      font-weight: 600;
      transition: transform 0.15s ease, filter 0.2s ease, background 0.2s ease;
    }

    button:active {
      transform: scale(0.96);
    }

    .btn-primary {
      background: linear-gradient(135deg, #f59e0b, #ef4444);
      color: #fff;
      padding: 11px 20px;
      border-radius: 12px;
      font-size: 14px;
      box-shadow: 0 8px 22px rgba(239, 68, 68, 0.35);
    }

    .btn-primary:hover {
      filter: brightness(1.08);
    }

    .btn-secondary {
      background: rgba(255, 255, 255, 0.08);
      color: var(--text);
      padding: 11px 15px;
      border-radius: 12px;
      font-size: 13px;
      border: 1px solid rgba(255, 255, 255, 0.16);
    }

    /* HUD 3D */
    #hud {
      position: fixed;
      inset: 0;
      z-index: 10;
      pointer-events: none;
      opacity: 0;
      transition: opacity 0.6s ease;
    }

    #hud.visible {
      opacity: 1;
    }

    .hud-top {
      position: absolute;
      top: 14px;
      left: 14px;
      right: 14px;
      display: flex;
      justify-content: space-between;
      align-items: flex-start;
      gap: 10px;
      flex-wrap: wrap;
    }

    .info-box {
      pointer-events: auto;
      background: var(--panel);
      border: 1px solid rgba(255, 255, 255, 0.16);
      backdrop-filter: blur(12px);
      border-radius: 16px;
      padding: 10px 14px;
      box-shadow: 0 10px 26px rgba(0, 0, 0, 0.35);
    }

    .info-title {
      font-size: 14px;
      font-weight: 700;
      color: #fde68a;
    }

    .info-sub {
      font-size: 12px;
      color: var(--muted);
      margin-top: 2px;
    }

    .hud-actions {
      pointer-events: auto;
      display: flex;
      gap: 8px;
      flex-wrap: wrap;
    }

    .hud-btn {
      background: var(--panel);
      color: var(--text);
      border: 1px solid rgba(255, 255, 255, 0.16);
      backdrop-filter: blur(12px);
      padding: 9px 13px;
      border-radius: 12px;
      font-size: 12.5px;
      display: inline-flex;
      align-items: center;
      gap: 6px;
      box-shadow: 0 8px 20px rgba(0, 0, 0, 0.3);
    }

    .hud-btn.active {
      border-color: var(--gold);
      color: #fde68a;
    }

    /* Nút bấm / chạm tương tác (mở quà & đọc thư) */
    #action-prompt {
      position: absolute;
      bottom: 28px;
      right: 22px;
      pointer-events: auto;
      display: none;
      align-items: center;
      gap: 8px;
      padding: 13px 20px;
      border-radius: 999px;
      background: linear-gradient(135deg, rgba(245, 158, 11, 0.96), rgba(239, 68, 68, 0.96));
      border: 1.5px solid #fef08a;
      color: #fff;
      font-size: 13.5px;
      font-weight: 700;
      box-shadow: 0 12px 30px rgba(0, 0, 0, 0.5), 0 0 24px rgba(251, 191, 36, 0.45);
    }

    #action-prompt.show {
      display: inline-flex;
      animation: floatUp 1.7s ease-in-out infinite;
    }

    @keyframes floatUp {
      0%, 100% { transform: translateY(0); }
      50% { transform: translateY(-4px); }
    }

    .guide-panel {
      position: absolute;
      bottom: 194px;
      left: 18px;
      max-width: 390px;
      background: var(--panel);
      border: 1px solid rgba(255, 255, 255, 0.15);
      backdrop-filter: blur(10px);
      border-radius: 14px;
      padding: 9px 13px;
      font-size: 12px;
      color: var(--muted);
      line-height: 1.45;
    }

    .touch-controls {
      position: fixed;
      left: 18px;
      bottom: 18px;
      z-index: 12;
      pointer-events: auto;
      display: grid;
      grid-template-columns: repeat(3, 50px);
      grid-template-rows: repeat(3, 50px);
      gap: 6px;
      transform-origin: bottom left;
    }

    .t-btn {
      width: 50px;
      height: 50px;
      border-radius: 50%;
      background: rgba(11, 21, 45, 0.88);
      border: 1.5px solid rgba(255, 255, 255, 0.24);
      color: #fff;
      font-size: 15px;
      display: flex;
      align-items: center;
      justify-content: center;
      backdrop-filter: blur(8px);
      touch-action: none;
      box-shadow: 0 6px 16px rgba(0, 0, 0, 0.35);
    }

    .t-btn.pressed {
      background: rgba(251, 191, 36, 0.38);
      border-color: var(--gold);
      color: #fde68a;
    }

    .t-empty {
      visibility: hidden;
    }

    #letter-dialog {
      position: fixed;
      inset: 0;
      z-index: 40;
      display: none;
      align-items: center;
      justify-content: center;
      padding: 18px;
      background: rgba(3, 7, 18, 0.75);
      backdrop-filter: blur(8px);
    }

    #letter-dialog.open {
      display: flex;
    }

    .letter-sheet {
      width: 100%;
      max-width: 520px;
      max-height: 90vh;
      overflow-y: auto;
      background: linear-gradient(180deg, #142446 0%, #0b152b 100%);
      border: 1px solid rgba(251, 191, 36, 0.45);
      border-radius: 22px;
      padding: 22px;
      box-shadow: 0 26px 70px rgba(0, 0, 0, 0.75);
    }

    .sheet-top {
      display: flex;
      justify-content: space-between;
      align-items: center;
      gap: 10px;
      margin-bottom: 12px;
    }

    .sheet-tag {
      font-size: 12px;
      font-weight: 700;
      color: #fde68a;
      background: rgba(251, 191, 36, 0.14);
      border: 1px solid rgba(251, 191, 36, 0.32);
      padding: 4px 10px;
      border-radius: 999px;
    }

    .sheet-close {
      width: 34px;
      height: 34px;
      border-radius: 50%;
      background: rgba(255, 255, 255, 0.08);
      color: #fff;
      font-size: 15px;
      border: 1px solid rgba(255, 255, 255, 0.15);
    }

    .sheet-title {
      font-size: 20px;
      font-weight: 700;
      margin-bottom: 12px;
      color: #fff;
    }

    .sheet-media {
      width: 100%;
      aspect-ratio: 16 / 9;
      border-radius: 16px;
      overflow: hidden;
      border: 1px solid rgba(255, 255, 255, 0.14);
      background: #070e20;
      margin-bottom: 14px;
      display: flex;
      align-items: center;
      justify-content: center;
    }

    .sheet-media img,
    .sheet-media canvas {
      width: 100%;
      height: 100%;
      object-fit: cover;
      display: block;
    }

    .sheet-body {
      background: rgba(255, 248, 231, 0.06);
      border: 1px solid rgba(255, 255, 255, 0.1);
      border-radius: 14px;
      padding: 14px 16px;
      font-size: 14.5px;
      line-height: 1.65;
      color: #f1f5f9;
      white-space: pre-line;
      margin-bottom: 12px;
    }

    .sheet-sign {
      text-align: right;
      font-style: italic;
      color: #fcd34d;
      font-size: 13.5px;
      margin-bottom: 14px;
    }

    .sheet-foot {
      display: flex;
      justify-content: space-between;
      align-items: center;
      gap: 10px;
      flex-wrap: wrap;
      font-size: 12.5px;
      color: var(--muted);
    }

    #three-fallback {
      position: fixed;
      inset: 0;
      z-index: 50;
      display: none;
      align-items: center;
      justify-content: center;
      padding: 24px;
      background: #09162e;
      text-align: center;
    }

    @media (max-width: 640px) {
      .guide-panel {
        display: none;
      }
      .touch-controls {
        transform: scale(0.92);
        transform-origin: bottom left;
      }
      #action-prompt {
        bottom: 22px;
        right: 14px;
        max-width: calc(100vw - 178px);
        font-size: 12.5px;
        padding: 11px 16px;
      }
    }
  </style>
</head>
<body>
  <!-- Màn khóa mật khẩu ngày sinh + bàn phím số -->
  <section id="lock-screen">
    <div class="lock-card">
      <div class="badge">🎄 ĐỒNG CỎ GIÁNG SINH 3D TẶNG nacutii</div>
      <h1>Chào nacutii ✨</h1>
      <p>Nhập mật khẩu ngày sinh (4 chữ số) để mở cánh cổng bước vào đồng cỏ 3D rộng lớn, khu vườn có cây thông và ngôi làng đêm Noel nhé.</p>

      <div class="pin-row">
        <input class="pin-box active-slot" type="text" inputmode="numeric" maxlength="1" aria-label="Số 1" />
        <input class="pin-box" type="text" inputmode="numeric" maxlength="1" aria-label="Số 2" />
        <input class="pin-box" type="text" inputmode="numeric" maxlength="1" aria-label="Số 3" />
        <input class="pin-box" type="text" inputmode="numeric" maxlength="1" aria-label="Số 4" />
      </div>

      <div class="hint-msg" id="hint-msg"></div>
      <div class="err-msg" id="err-msg"></div>

      <div class="numpad" id="numpad" aria-label="Bàn phím nhập mật khẩu">
        <button class="num-key" data-digit="1" type="button">1</button>
        <button class="num-key" data-digit="2" type="button">2</button>
        <button class="num-key" data-digit="3" type="button">3</button>
        <button class="num-key" data-digit="4" type="button">4</button>
        <button class="num-key" data-digit="5" type="button">5</button>
        <button class="num-key" data-digit="6" type="button">6</button>
        <button class="num-key" data-digit="7" type="button">7</button>
        <button class="num-key" data-digit="8" type="button">8</button>
        <button class="num-key" data-digit="9" type="button">9</button>
        <button class="num-key key-del" data-action="del" type="button">Xóa</button>
        <button class="num-key" data-digit="0" type="button">0</button>
        <button class="num-key key-go" data-action="go" type="button">Mở</button>
      </div>

      <div class="btn-group">
        <button class="btn-secondary" id="hint-action" type="button">Gợi ý mật khẩu</button>
      </div>
    </div>
  </section>

  <!-- Không gian 3D Three.js -->
  <div id="world-3d"></div>

  <!-- HUD điều khiển -->
  <div id="hud">
    <div class="hud-top">
      <div class="info-box">
        <div class="info-title">❄️ Đồng Cỏ & Khu Vườn 3D — nacutii</div>
        <div class="info-sub" id="counter-sub">Đã mở quà: 0/4 • Đã đọc thư chim cánh cụt: 0/4</div>
      </div>

      <div class="hud-actions">
        <button class="hud-btn active" id="btn-music" type="button">🎵 Nhạc: Bật</button>
        <button class="hud-btn" id="btn-fireworks" type="button">🎆 Bắn Pháo Hoa</button>
        <button class="hud-btn" id="btn-santa" type="button">🎅 Ông Già Noel Thả Quà</button>
        <button class="hud-btn" id="btn-cam" type="button">🎥 Đặt Lại Góc Nhìn</button>
      </div>
    </div>

    <button id="action-prompt" type="button">
      <span id="prompt-emoji">🎁</span>
      <span id="prompt-text">Chạm để mở</span>
    </button>

    <div class="guide-panel">
      <b>Nút tròn bên trái / WASD / Mũi tên:</b> Di chuyển <b>nacutii</b> • <b>Chạm nút vàng hiện ra:</b> Mở quà / Đọc thư • <b>Kéo chuột:</b> Xoay góc nhìn.
    </div>

    <div class="touch-controls" aria-label="Nút điều khiển tròn">
      <div class="t-empty"></div>
      <button class="t-btn" data-dir="up" type="button">▲</button>
      <div class="t-empty"></div>
      <button class="t-btn" data-dir="left" type="button">◀</button>
      <button class="t-btn" data-dir="down" type="button">▼</button>
      <button class="t-btn" data-dir="right" type="button">▶</button>
    </div>
  </div>

  <!-- Hộp thư quà tặng, thư chim cánh cụt & màn tổng kết -->
  <div id="letter-dialog" role="dialog" aria-modal="true">
    <div class="letter-sheet">
      <div class="sheet-top">
        <span class="sheet-tag" id="sheet-tag">THƯ QUÀ TẶNG</span>
        <button class="sheet-close" id="sheet-close" type="button" aria-label="Đóng">✕</button>
      </div>
      <h2 class="sheet-title" id="sheet-title">Tiêu đề thư</h2>
      <div class="sheet-media" id="sheet-media"></div>
      <div class="sheet-body" id="sheet-body">Nội dung thư...</div>
      <div class="sheet-sign" id="sheet-sign">Gửi tới nacutii</div>
      <div class="sheet-foot">
        <span id="sheet-note"></span>
        <div style="display:flex; gap:8px; flex-wrap:wrap;">
          <button class="btn-secondary" id="sheet-boom" type="button" style="display:none; padding: 9px 14px; font-size: 13px;">
            🎆 Bắn pháo hoa
          </button>
          <button class="btn-primary" id="sheet-done" type="button" style="padding: 9px 16px; font-size: 13px;">
            Cất thư & Tiếp tục dạo chơi
          </button>
        </div>
      </div>
    </div>
  </div>

  <div id="three-fallback">
    <div style="max-width: 440px;">
      <h2 id="fallback-heading" style="margin-bottom: 10px; color: #fde68a;">Chưa tải được Three.js</h2>
      <p id="fallback-detail" style="color: #cbd5e1; line-height: 1.6;">
        Hãy kiểm tra kết nối mạng (trang tải Three.js qua CDN) rồi mở lại file HTML trên trình duyệt sau khi lưu trong VS Code.
      </p>
    </div>
  </div>

  <script src="https://cdnjs.cloudflare.com/ajax/libs/three.js/r128/three.min.js"></script>
  <script>
    /**
     * =========================================================================
     * CẤU HÌNH DỄ SỬA TRONG VS CODE
     * - passcode: mật khẩu ngày sinh ("2204")
     * - characterName: tên nhân vật chính ("nacutii")
     * - imageUrl: nếu muốn dùng ảnh thật, đặt ảnh cùng thư mục (vd: "./anh1.jpg")
     * =========================================================================
     */
    const CONFIG = {
      passcode: "2204",
      characterName: "nacutii",
      hint: "Gợi ý: Ngày sinh của cậu ghép lại thành 4 số (22/04 → 2204).",
      gifts: [
        {
          id: "gift-1",
          title: "Hộp Quà Đồng Cỏ Ánh Sao",
          tag: "QUÀ DƯỚI CÂY THÔNG • 1/4",
          pos: { x: 1.6, z: 3.4 },
          color: 0xef4444,
          ribbon: 0xfde047,
          imageUrl: "",
          theme: "meadow_night",
          sign: "Chúc nacutii mùa Giáng Sinh thật dịu dàng",
          message:
            "Chào nacutii,\n\nTớ dựng cả một cánh đồng cỏ 3D rộng lớn với con đường mòn dẫn vào khu vườn có hàng rào gỗ, ngôi nhà sáng đèn và cây thông Noel lung linh dành riêng cho cậu.\n\nMong Giáng Sinh năm nay mang tới cho nacutii thật nhiều niềm vui nhỏ, sự ấm áp và bình yên."
        },
        {
          id: "gift-2",
          title: "Hộp Quà Ngôi Nhà Ấm Áp",
          tag: "QUÀ DƯỚI CÂY THÔNG • 2/4",
          pos: { x: -1.8, z: 3.6 },
          color: 0x0ea5e9,
          ribbon: 0xfef08a,
          imageUrl: "",
          theme: "cottage_glow",
          sign: "Giữ ấm thật kỹ nhé nacutii ơi",
          message:
            "Gửi nacutii,\n\nGiữa bầu trời đêm có ông già Noel cưỡi tuần lộc bay ngang thả quà rơi vào ống khói, tớ cũng muốn gửi tới cậu thật nhiều năng lượng tích cực.\n\nCảm ơn nacutii vì đã làm cho những ngày đông trở nên đáng mong chờ hơn."
        },
        {
          id: "gift-3",
          title: "Hộp Quà Pháo Hoa Rực Rỡ",
          tag: "QUÀ DƯỚI CÂY THÔNG • 3/4",
          pos: { x: 3.1, z: 1.4 },
          color: 0x10b981,
          ribbon: 0xfda4af,
          imageUrl: "",
          theme: "fireworks_glow",
          sign: "Chúc mọi điều ước của nacutii đều thành hiện thực",
          message:
            "Gửi nacutii,\n\nKhi những chùm pháo hoa bung tỏa rực rỡ trên bầu trời, tớ chúc nacutii luôn tự tin, rạng rỡ và gặp nhiều điều may mắn.\n\nNhớ ghé đọc thư của đàn chim cánh cụt quanh sân vườn nữa nhé!"
        },
        {
          id: "gift-4",
          title: "Hộp Quà Cuối Cùng — Lời Hẹn Giáng Sinh",
          tag: "QUÀ DƯỚI CÂY THÔNG • 4/4",
          pos: { x: -3.0, z: 1.5 },
          color: 0xa855f7,
          ribbon: 0xfde047,
          imageUrl: "",
          theme: "final_card",
          sign: "Merry Christmas, nacutii! 🎄✨",
          message:
            "Gửi nacutii,\n\nCậu đã mở trọn vẹn 4 hộp quà dưới gốc cây thông rồi đấy!\n\nGiáng Sinh này chúc cậu có thật nhiều chuỗi thắng trong liên quân nhe . Chúc nacutii đánh trận nào thắng trận đó và đc lên rank cậu mong muốn nhaaa!"
        }
      ],
      penguins: [
        {
          id: "pen-1",
          name: "Pip (Mũ Đỏ)",
          hatColor: 0xef4444,
          scarfColor: 0xfbbf24,
          home: { x: -5.5, z: 4.5 },
          radius: 1.9,
          speed: 0.55,
          letterTitle: "Thư của Pip — Người giữ hàng rào gỗ",
          letterBody:
            "Chào nacutii!\n\nTớ là Pip đang canh gác quanh hàng rào gỗ và cây thông Noel đây. Hồi nãy tớ thấy ông già Noel bay ngang thả quà rơi thẳng vào ống khói luôn!\n\nNhớ đi dạo quanh sân vườn và mở đủ 4 hộp quà dưới gốc cây thông nhé nacutii."
        },
        {
          id: "pen-2",
          name: "Mochi (Khăn Xanh)",
          hatColor: 0x38bdf8,
          scarfColor: 0xfb7185,
          home: { x: 5.7, z: 4.6 },
          radius: 2.0,
          speed: 0.48,
          letterTitle: "Thư của Mochi — Người ngắm pháo hoa",
          letterBody:
            "Xin chào nacutii!\n\nBầu trời đêm trên đồng cỏ rộng lớn lắm, cứ vài phút lại có pháo hoa nở rộ trên cao.\n\nTớ viết bức thư này chúc nacutii mùa Giáng Sinh thật ngọt ngào và luôn giữ nụ cười xinh nha!"
        },
        {
          id: "pen-3",
          name: "Bông (Mũ Xanh Lá)",
          hatColor: 0x22c55e,
          scarfColor: 0xfde047,
          home: { x: 0.4, z: 10.2 },
          radius: 2.3,
          speed: 0.42,
          letterTitle: "Thư của Bông — Sứ giả đồng cỏ",
          letterBody:
            "Chào nacutii, cậu vừa đi dọc con đường mòn băng qua cánh đồng cỏ đúng không?\n\nĐom đóm xanh vàng bay lấp lánh quanh cỏ đẹp lắm, và ở cuối đường mòn là khu vườn có cây thông cùng tụi tớ đang chờ cậu!"
        },
        {
          id: "pen-4",
          name: "Kẹo (Mũ Tím)",
          hatColor: 0xc084fc,
          scarfColor: 0x34d399,
          home: { x: -6.2, z: -1.5 },
          radius: 1.7,
          speed: 0.52,
          letterTitle: "Thư của Kẹo — Bạn nhỏ của nacutii",
          letterBody:
            "Chào nacutii!\n\nCậu có thể bấm nút 'Bắn Pháo Hoa' hoặc 'Ông Già Noel Thả Quà' ở thanh phía trên để bầu trời thêm rộn ràng.\n\nChúc nacutii một mùa Giáng Sinh thật bình yên và rực rỡ!"
        }
      ],
      memories: [
        { x: -4.2, y: 1.85, z: 13.5, caption: "hem cóa ảnh :(( ", accent: "#fbbf24" },
        { x: 0.0, y: 2.15, z: 12.2, caption: "hem cóa ảnh :(( ", accent: "#38bdf8" },
        { x: 4.2, y: 1.85, z: 13.5, caption: "hem cóa ảnh :(( ", accent: "#fb7185" }
      ]
    };

    /* =========================================================================
       HỖ TRỢ HÌNH HỌC & CANVAS 2D AN TOÀN
       ========================================================================= */
    function traceRoundedRect(ctx, x, y, w, h, r) {
      const radius = Math.min(r, w / 2, h / 2);
      ctx.beginPath();
      ctx.moveTo(x + radius, y);
      ctx.lineTo(x + w - radius, y);
      ctx.quadraticCurveTo(x + w, y, x + w, y + radius);
      ctx.lineTo(x + w, y + h - radius);
      ctx.quadraticCurveTo(x + w, y + h, x + w - radius, y + h);
      ctx.lineTo(x + radius, y + h);
      ctx.quadraticCurveTo(x, y + h, x, y + h - radius);
      ctx.lineTo(x, y + radius);
      ctx.quadraticCurveTo(x, y, x + radius, y);
      ctx.closePath();
    }

    function createCapsuleMesh(radius, length, material, radialSegments = 16) {
      const group = new THREE.Group();
      const cyl = new THREE.Mesh(
        new THREE.CylinderGeometry(radius, radius, length, radialSegments, 1),
        material
      );
      cyl.castShadow = true;
      cyl.receiveShadow = true;

      const capGeo = new THREE.SphereGeometry(radius, radialSegments, 12);
      const topCap = new THREE.Mesh(capGeo, material);
      topCap.position.set(0, length / 2, 0);
      topCap.castShadow = true;

      const bottomCap = new THREE.Mesh(capGeo, material);
      bottomCap.position.set(0, -length / 2, 0);
      bottomCap.castShadow = true;

      group.add(cyl, topCap, bottomCap);
      return group;
    }

    function createMeadowTexture() {
      const c = document.createElement("canvas");
      c.width = 512;
      c.height = 512;
      const ctx = c.getContext("2d");

      const g = ctx.createRadialGradient(256, 256, 20, 256, 256, 260);
      g.addColorStop(0, "#247343");
      g.addColorStop(0.55, "#195732");
      g.addColorStop(1, "#0f381f");
      ctx.fillStyle = g;
      ctx.fillRect(0, 0, 512, 512);

      for (let i = 0; i < 650; i++) {
        const x = ((i * 73) % 508) + 2;
        const y = ((i * 137) % 508) + 2;
        ctx.strokeStyle = i % 3 === 0 ? "rgba(134, 239, 172, 0.28)" : "rgba(34, 197, 94, 0.34)";
        ctx.lineWidth = 1.5;
        ctx.beginPath();
        ctx.moveTo(x, y);
        ctx.lineTo(x + ((i % 5) - 2) * 1.4, y - 5);
        ctx.stroke();
      }

      const tex = new THREE.CanvasTexture(c);
      tex.wrapS = THREE.RepeatWrapping;
      tex.wrapT = THREE.RepeatWrapping;
      tex.repeat.set(16, 16);
      return tex;
    }

    function createHouseWallTexture(baseHex = "#fffbeb") {
      const c = document.createElement("canvas");
      c.width = 256;
      c.height = 256;
      const ctx = c.getContext("2d");

      ctx.fillStyle = baseHex;
      ctx.fillRect(0, 0, 256, 256);

      ctx.strokeStyle = "rgba(120, 53, 15, 0.16)";
      ctx.lineWidth = 2;
      for (let y = 16; y < 256; y += 22) {
        ctx.beginPath();
        ctx.moveTo(0, y);
        ctx.lineTo(256, y);
        ctx.stroke();
      }

      ctx.fillStyle = "#475569";
      ctx.fillRect(0, 226, 256, 30);

      return new THREE.CanvasTexture(c);
    }

    function createMemoryCardTexture(caption, accentColor) {
      const c = document.createElement("canvas");
      c.width = 256;
      c.height = 300;
      const ctx = c.getContext("2d");

      ctx.fillStyle = "#fffbeb";
      ctx.fillRect(0, 0, 256, 300);

      const sky = ctx.createLinearGradient(0, 18, 0, 225);
      sky.addColorStop(0, "#0c224c");
      sky.addColorStop(1, "#2563eb");
      ctx.fillStyle = sky;
      ctx.fillRect(18, 18, 220, 212);

      ctx.fillStyle = "#fde047";
      ctx.beginPath();
      ctx.arc(185, 62, 16, 0, Math.PI * 2);
      ctx.fill();

      ctx.fillStyle = "#16a34a";
      ctx.beginPath();
      ctx.moveTo(18, 230);
      ctx.lineTo(95, 138);
      ctx.lineTo(175, 230);
      ctx.closePath();
      ctx.fill();

      ctx.fillStyle = "#15803d";
      ctx.beginPath();
      ctx.moveTo(95, 230);
      ctx.lineTo(165, 152);
      ctx.lineTo(238, 230);
      ctx.closePath();
      ctx.fill();

      ctx.fillStyle = accentColor;
      ctx.fillRect(18, 224, 220, 6);

      ctx.fillStyle = "#1e293b";
      ctx.font = "bold 24px 'Segoe UI', sans-serif";
      ctx.textAlign = "center";
      ctx.fillText(caption, 128, 268);

      return new THREE.CanvasTexture(c);
    }

    function createPillLabelTexture(text, bg = "rgba(15, 23, 42, 0.88)", fg = "#ffffff", border = "rgba(251, 191, 36, 0.82)") {
      const c = document.createElement("canvas");
      c.width = 360;
      c.height = 96;
      const ctx = c.getContext("2d");

      ctx.clearRect(0, 0, 360, 96);
      ctx.fillStyle = bg;
      ctx.strokeStyle = border;
      ctx.lineWidth = 4;
      traceRoundedRect(ctx, 12, 12, 336, 72, 24);
      ctx.fill();
      ctx.stroke();

      ctx.fillStyle = fg;
      ctx.font = "bold 30px 'Segoe UI', sans-serif";
      ctx.textAlign = "center";
      ctx.textBaseline = "middle";
      ctx.fillText(text, 180, 49);

      const tex = new THREE.CanvasTexture(c);
      const mat = new THREE.SpriteMaterial({ map: tex, transparent: true, depthTest: false });
      const sp = new THREE.Sprite(mat);
      sp.scale.set(2.35, 0.62, 1);
      return sp;
    }

    /* =========================================================================
       NHẠC NỀN HỘP NHẠC GIÁNG SINH
       ========================================================================= */
    class MusicBox {
      constructor() {
        this.ctx = null;
        this.enabled = true;
        this.playing = false;
        this.step = 0;
        this.melody = [
          659.25, 659.25, 659.25, 0,
          659.25, 659.25, 659.25, 0,
          659.25, 783.99, 523.25, 587.33,
          659.25, 0, 0, 0,
          698.46, 698.46, 698.46, 698.46,
          698.46, 659.25, 659.25, 659.25,
          659.25, 587.33, 587.33, 659.25,
          587.33, 0, 783.99, 0
        ];
      }

      ensureCtx() {
        if (!this.ctx) {
          const AC = window.AudioContext || window.webkitAudioContext;
          if (AC) this.ctx = new AC();
        }
        if (this.ctx && this.ctx.state === "suspended") {
          this.ctx.resume().catch(() => {});
        }
      }

      playNote(freq) {
        if (!this.enabled || !this.ctx || !freq) return;
        const now = this.ctx.currentTime;
        const osc = this.ctx.createOscillator();
        const gain = this.ctx.createGain();
        osc.type = "triangle";
        osc.frequency.setValueAtTime(freq, now);
        gain.gain.setValueAtTime(0.0001, now);
        gain.gain.exponentialRampToValueAtTime(0.055, now + 0.025);
        gain.gain.exponentialRampToValueAtTime(0.0001, now + 0.42);
        osc.connect(gain);
        gain.connect(this.ctx.destination);
        osc.start(now);
        osc.stop(now + 0.44);
      }

      start() {
        this.ensureCtx();
        if (this.playing) return;
        this.playing = true;
        const stepLoop = () => {
          if (!this.playing) return;
          if (this.enabled) {
            this.playNote(this.melody[this.step % this.melody.length]);
            this.step++;
          }
          setTimeout(stepLoop, 360);
        };
        stepLoop();
      }

      setEnabled(val) {
        this.enabled = val;
        if (val) {
          this.ensureCtx();
          this.start();
        }
      }
    }

    const music = new MusicBox();

    /* =========================================================================
       TRẠNG THÁI & MÀN HÌNH KHÓA + BÀN PHÍM SỐ
       ========================================================================= */
    const state = {
      unlocked: false,
      modalOpen: false,
      openedGifts: new Set(),
      readPenguins: new Set(),
      completionShown: false,
      activeTarget: null
    };

    const pinInputs = Array.from(document.querySelectorAll(".pin-box"));
    const hintMsg = document.getElementById("hint-msg");
    const errMsg = document.getElementById("err-msg");
    let currentPinSlot = 0;

    function highlightPinSlot(idx) {
      currentPinSlot = Math.max(0, Math.min(pinInputs.length - 1, idx));
      pinInputs.forEach((box, i) => {
        box.classList.toggle("active-slot", i === currentPinSlot);
      });
    }

    function appendDigit(digit) {
      errMsg.textContent = "";
      let idx = pinInputs.findIndex((b) => b.value === "");
      if (idx === -1) idx = currentPinSlot;
      pinInputs[idx].value = digit;
      const nextEmpty = pinInputs.findIndex((b) => b.value === "");
      highlightPinSlot(nextEmpty !== -1 ? nextEmpty : Math.min(idx + 1, pinInputs.length - 1));
      if (pinInputs.map((b) => b.value).join("").length === 4) {
        verifyCode();
      }
    }

    function deleteDigit() {
      errMsg.textContent = "";
      let idx = currentPinSlot;
      if (!pinInputs[idx].value) {
        for (let i = pinInputs.length - 1; i >= 0; i--) {
          if (pinInputs[i].value !== "") {
            idx = i;
            break;
          }
        }
      }
      pinInputs[idx].value = "";
      highlightPinSlot(idx);
    }

    pinInputs.forEach((box, idx) => {
      box.addEventListener("focus", () => highlightPinSlot(idx));
      box.addEventListener("click", () => highlightPinSlot(idx));
      box.addEventListener("input", (e) => {
        const clean = e.target.value.replace(/\D/g, "").slice(-1);
        e.target.value = clean;
        errMsg.textContent = "";
        if (clean && idx < pinInputs.length - 1) {
          highlightPinSlot(idx + 1);
          pinInputs[idx + 1].focus();
        }
        if (pinInputs.map((b) => b.value).join("").length === 4) {
          verifyCode();
        }
      });
      box.addEventListener("keydown", (e) => {
        if (e.key === "Backspace" && !box.value && idx > 0) {
          highlightPinSlot(idx - 1);
          pinInputs[idx - 1].focus();
        } else if (e.key === "Enter") {
          verifyCode();
        }
      });
    });

    document.querySelectorAll("#numpad .num-key").forEach((keyBtn) => {
      keyBtn.addEventListener("click", () => {
        const digit = keyBtn.dataset.digit;
        const action = keyBtn.dataset.action;
        if (digit !== undefined) {
          appendDigit(digit);
        } else if (action === "del") {
          deleteDigit();
        } else if (action === "go") {
          verifyCode();
        }
      });
    });

    document.getElementById("hint-action").addEventListener("click", () => {
      hintMsg.textContent = CONFIG.hint;
    });

    function showFallbackError(title, detail) {
      document.getElementById("fallback-heading").textContent = title;
      document.getElementById("fallback-detail").textContent = detail;
      document.getElementById("three-fallback").style.display = "flex";
    }

    function verifyCode() {
      const code = pinInputs.map((b) => b.value).join("");
      if (code === CONFIG.passcode) {
        state.unlocked = true;
        document.getElementById("lock-screen").classList.add("hidden");
        document.getElementById("hud").classList.add("visible");
        music.setEnabled(true);
        music.start();
        if (!worldReady) initWorld3D();
        launchBurst(new THREE.Vector3(0, 15, -20), 0xfbbf24);
        launchBurst(new THREE.Vector3(-12, 17, -24), 0x38bdf8);
        launchBurst(new THREE.Vector3(12, 16, -22), 0xf43f5e);
      } else {
        errMsg.textContent = "Mật khẩu chưa đúng rồi, thử lại ngày sinh của nacutii nhé!";
      }
    }

    highlightPinSlot(0);

    function triggerCelebrationBurst() {
      const pal = [0xfbbf24, 0x38bdf8, 0xf43f5e, 0x4ade80, 0xc084fc];
      for (let i = 0; i < 4; i++) {
        launchBurst(
          new THREE.Vector3((Math.random() - 0.5) * 32, 13 + Math.random() * 6, -15 - Math.random() * 12),
          pal[i % pal.length]
        );
      }
    }

    function checkAllCollected() {
      if (
        !state.completionShown &&
        state.openedGifts.size >= CONFIG.gifts.length &&
        state.readPenguins.size >= CONFIG.penguins.length
      ) {
        state.completionShown = true;
        setTimeout(() => {
          triggerCelebrationBurst();
          openSheet({
            tag: "HOÀN TẤT TRỌN VẸN • 8/8",
            title: `Chúc mừng nacutii đã mở hết quà & đọc đủ thư!`,
            body:
              `Giáng Sinh này chúc ${CONFIG.characterName} luôn rạng rỡ, bình yên và gặp thật nhiều điều ấm áp.\n\nCậu vẫn có thể tiếp tục dạo chơi quanh đồng cỏ, gọi ông già Noel thả quà hoặc bắn pháo hoa bất cứ lúc nào nhé!`,
            sign: `Mùa Giáng Sinh an lành tặng ${CONFIG.characterName} 🎄✨`,
            imageUrl: "",
            theme: "final_card",
            note: "Đã thu thập đủ 4/4 quà & 4/4 thư chim cánh cụt",
            showBoomBtn: true
          });
        }, 280);
      }
    }

    function refreshCounter() {
      document.getElementById("counter-sub").textContent =
        `Đã mở quà: ${state.openedGifts.size}/${CONFIG.gifts.length} • Đã đọc thư chim cánh cụt: ${state.readPenguins.size}/${CONFIG.penguins.length}`;
    }

    /* =========================================================================
       TRANH MINH HỌA TRONG THƯ
       ========================================================================= */
    function buildLetterIllustration(theme) {
      const c = document.createElement("canvas");
      c.width = 800;
      c.height = 450;
      const ctx = c.getContext("2d");

      const sky = ctx.createLinearGradient(0, 0, 0, 315);
      sky.addColorStop(0, "#050b1a");
      sky.addColorStop(0.55, "#11244a");
      sky.addColorStop(1, "#1e3a5f");
      ctx.fillStyle = sky;
      ctx.fillRect(0, 0, 800, 315);

      const aura = ctx.createRadialGradient(540, 130, 10, 540, 130, 260);
      aura.addColorStop(0, "rgba(253, 224, 71, 0.24)");
      aura.addColorStop(0.55, "rgba(56, 189, 248, 0.14)");
      aura.addColorStop(1, "rgba(56, 189, 248, 0)");
      ctx.fillStyle = aura;
      ctx.fillRect(0, 0, 800, 315);

      for (let i = 0; i < 65; i++) {
        ctx.fillStyle = i % 4 === 0 ? "#fde68a" : "#ffffff";
        ctx.beginPath();
        ctx.arc(((i * 113) % 780) + 10, ((i * 61) % 210) + 12, (i % 3) + 1, 0, Math.PI * 2);
        ctx.fill();
      }

      const grass = ctx.createLinearGradient(0, 300, 0, 450);
      grass.addColorStop(0, "#166534");
      grass.addColorStop(1, "#052e16");
      ctx.fillStyle = grass;
      ctx.fillRect(0, 300, 800, 150);

      ctx.fillStyle = "#fef3c7";
      ctx.fillRect(150, 238, 132, 82);
      ctx.fillStyle = "#b91c1c";
      ctx.beginPath();
      ctx.moveTo(136, 238);
      ctx.lineTo(216, 182);
      ctx.lineTo(296, 238);
      ctx.closePath();
      ctx.fill();

      ctx.fillStyle = "#fbbf24";
      ctx.fillRect(176, 262, 26, 26);
      ctx.fillRect(230, 262, 26, 26);

      const tx = 540;
      [
        { y: 215, w: 60, h: 66 },
        { y: 252, w: 84, h: 74 },
        { y: 292, w: 110, h: 80 }
      ].forEach((t) => {
        ctx.fillStyle = "#15803d";
        ctx.beginPath();
        ctx.moveTo(tx, t.y - t.h * 0.5);
        ctx.lineTo(tx - t.w, t.y + t.h * 0.5);
        ctx.lineTo(tx + t.w, t.y + t.h * 0.5);
        ctx.closePath();
        ctx.fill();
      });

      ctx.fillStyle = "#fde047";
      ctx.beginPath();
      ctx.arc(tx, 180, 12, 0, Math.PI * 2);
      ctx.fill();

      ctx.fillStyle = "#fef08a";
      ctx.font = "bold 23px 'Segoe UI', sans-serif";
      ctx.textAlign = "center";
      ctx.fillText("🎄 Giáng Sinh Ấm Áp Tặng nacutii ✨", 400, 412);

      return c;
    }

    function openSheet({ tag, title, body, sign, imageUrl, theme, note, showBoomBtn = false }) {
      state.modalOpen = true;
      document.getElementById("sheet-tag").textContent = tag;
      document.getElementById("sheet-title").textContent = title;
      document.getElementById("sheet-body").textContent = body;
      document.getElementById("sheet-sign").textContent = sign;
      document.getElementById("sheet-note").textContent = note || "";
      document.getElementById("sheet-boom").style.display = showBoomBtn ? "inline-flex" : "none";

      const media = document.getElementById("sheet-media");
      media.innerHTML = "";
      if (imageUrl && imageUrl.trim() !== "") {
        const img = document.createElement("img");
        img.src = imageUrl;
        img.alt = title;
        img.onerror = () => {
          media.innerHTML = "";
          media.appendChild(buildLetterIllustration(theme));
        };
        media.appendChild(img);
      } else {
        media.appendChild(buildLetterIllustration(theme));
      }

      document.getElementById("letter-dialog").classList.add("open");
    }

    function closeSheet() {
      state.modalOpen = false;
      document.getElementById("letter-dialog").classList.remove("open");
      checkAllCollected();
    }

    document.getElementById("sheet-close").addEventListener("click", closeSheet);
    document.getElementById("sheet-done").addEventListener("click", closeSheet);
    document.getElementById("sheet-boom").addEventListener("click", triggerCelebrationBurst);

    /* =========================================================================
       THẾ GIỚI 3D ĐỒNG CỎ RỘNG LỚN (THREE.JS)
       ========================================================================= */
    let worldReady = false;
    let scene, camera, renderer;
    let playerRoot, playerRig;
    let santaRig, santaTrail = [], flyingGifts = [];
    let bursts = [];
    let snowSys, fireflySys;
    let giftItems = [];
    let penguinItems = [];
    let memoryCards = [];
    let chimneyPoints = [];
    let grassMesh;
    let treeTopStar, treeBulbs = [];
    let clock = new THREE.Clock();

    let yaw = 0;
    let pitch = 0.38;
    let dist = 12;
    let dragging = false;
    let px = 0;
    let py = 0;

    function safePart(label, fn) {
      try {
        fn();
      } catch (e) {
        console.warn(`[${label}] bỏ qua một phần do lỗi:`, e);
      }
    }

    function initWorld3D() {
      if (typeof THREE === "undefined") {
        showFallbackError(
          "Chưa tải được Three.js",
          "Hãy kiểm tra kết nối mạng (trang tải Three.js qua CDN) rồi mở lại file HTML trên trình duyệt sau khi lưu trong VS Code."
        );
        return;
      }

      try {
        const host = document.getElementById("world-3d");
        scene = new THREE.Scene();
        scene.background = new THREE.Color(0x0f2448);
        scene.fog = new THREE.FogExp2(0x132c56, 0.008);

        camera = new THREE.PerspectiveCamera(56, window.innerWidth / window.innerHeight, 0.1, 260);

        renderer = new THREE.WebGLRenderer({ antialias: true, powerPreference: "high-performance" });
        renderer.setSize(window.innerWidth, window.innerHeight);
        renderer.setPixelRatio(Math.min(window.devicePixelRatio || 1, 2));
        renderer.shadowMap.enabled = true;
        renderer.shadowMap.type = THREE.PCFSoftShadowMap;
        host.innerHTML = "";
        host.appendChild(renderer.domElement);

        const hemi = new THREE.HemisphereLight(0xbae6fd, 0x15803d, 1.15);
        scene.add(hemi);

        const moon = new THREE.DirectionalLight(0xf8fafc, 1.2);
        moon.position.set(24, 36, 20);
        moon.castShadow = true;
        moon.shadow.mapSize.width = 1024;
        moon.shadow.mapSize.height = 1024;
        scene.add(moon);

        const warmLamp = new THREE.PointLight(0xfbbf24, 3.2, 34, 1.15);
        warmLamp.position.set(0, 5.2, -1.5);
        scene.add(warmLamp);

        worldReady = true;
        refreshCounter();

        safePart("meadow", createExpansiveMeadow);
        safePart("garden-house", createGardenAndMainHouse);
        safePart("village", createVillageHouses);
        safePart("tree", createDecoratedTree);
        safePart("memories", createFloatingMemories);
        safePart("gifts", createGiftBoxes);
        safePart("penguins", createPenguinFlock);
        safePart("player", createMainCharacter);
        safePart("santa", createSantaSleigh);
        safePart("particles", createSkyParticles);
        safePart("events", hookEvents);

        renderFrame();
      } catch (err) {
        worldReady = false;
        showFallbackError(
          "Không thể khởi tạo cảnh 3D",
          (err && err.message) ? `Chi tiết lỗi: ${err.message}` : "Trình duyệt gặp lỗi khi khởi tạo WebGL."
        );
      }
    }

    function createExpansiveMeadow() {
      const tex = createMeadowTexture();
      const ground = new THREE.Mesh(
        new THREE.CircleGeometry(130, 72),
        new THREE.MeshStandardMaterial({ map: tex, roughness: 0.85, metalness: 0.03 })
      );
      ground.rotation.x = -Math.PI / 2;
      ground.receiveShadow = true;
      scene.add(ground);

      const yard = new THREE.Mesh(
        new THREE.CircleGeometry(12.2, 48),
        new THREE.MeshStandardMaterial({ color: 0x267a49, roughness: 0.82 })
      );
      yard.rotation.x = -Math.PI / 2;
      yard.position.set(0, 0.015, 1.2);
      yard.receiveShadow = true;
      scene.add(yard);

      const trailCurve = new THREE.CatmullRomCurve3([
        new THREE.Vector3(0, 0.03, 34),
        new THREE.Vector3(-2.8, 0.03, 23),
        new THREE.Vector3(1.8, 0.03, 15),
        new THREE.Vector3(0, 0.03, 6.2)
      ]);
      const trailGeo = new THREE.TubeGeometry(trailCurve, 56, 1.5, 8, false);
      trailGeo.scale(1, 0.035, 1);
      const trail = new THREE.Mesh(
        trailGeo,
        new THREE.MeshStandardMaterial({ color: 0xb0895e, roughness: 0.9 })
      );
      trail.receiveShadow = true;
      scene.add(trail);

      const bladeGeo = new THREE.ConeGeometry(0.09, 0.75, 4);
      bladeGeo.translate(0, 0.375, 0);
      const bladeMat = new THREE.MeshStandardMaterial({ color: 0x4ade80, roughness: 0.75 });
      const count = 3400;
      grassMesh = new THREE.InstancedMesh(bladeGeo, bladeMat, count);
      const dummy = new THREE.Object3D();

      for (let i = 0; i < count; i++) {
        const ang = Math.random() * Math.PI * 2;
        const rad = 11.5 + Math.random() * 68;
        const gx = Math.cos(ang) * rad;
        const gz = Math.sin(ang) * rad;

        const onTrail = Math.abs(gx - Math.sin(gz * 0.22) * 2.4) < 2.1 && gz > 5 && gz < 36;
        if (onTrail) {
          dummy.scale.set(0, 0, 0);
        } else {
          const s = 0.7 + Math.random() * 1.25;
          dummy.position.set(gx, 0, gz);
          dummy.rotation.y = Math.random() * Math.PI;
          dummy.scale.set(s, s, s);
        }
        dummy.updateMatrix();
        grassMesh.setMatrixAt(i, dummy.matrix);
      }
      grassMesh.instanceMatrix.needsUpdate = true;
      scene.add(grassMesh);
    }

    function buildHouseRig({ w = 8.2, h = 4.4, d = 5.8, wallHex = "#fffbeb", roofHex = 0x991b1b, chimney = true }) {
      const rig = new THREE.Group();

      const wallTex = createHouseWallTexture(wallHex);
      const body = new THREE.Mesh(
        new THREE.BoxGeometry(w, h, d),
        new THREE.MeshStandardMaterial({ map: wallTex, roughness: 0.78 })
      );
      body.position.set(0, h / 2, 0);
      body.castShadow = true;
      body.receiveShadow = true;
      rig.add(body);

      const roofH = 2.8;
      const roof = new THREE.Mesh(
        new THREE.ConeGeometry(Math.max(w, d) * 0.78, roofH, 4),
        new THREE.MeshStandardMaterial({ color: roofHex, roughness: 0.72 })
      );
      roof.position.set(0, h + roofH / 2 - 0.15, 0);
      roof.rotation.y = Math.PI / 4;
      roof.castShadow = true;
      rig.add(roof);

      const snowCap = new THREE.Mesh(
        new THREE.ConeGeometry(Math.max(w, d) * 0.8, roofH * 0.62, 4),
        new THREE.MeshStandardMaterial({ color: 0xf8fafc, roughness: 0.5 })
      );
      snowCap.position.set(0, h + roofH * 0.68, 0);
      snowCap.rotation.y = Math.PI / 4;
      rig.add(snowCap);

      const door = new THREE.Mesh(
        new THREE.BoxGeometry(1.2, 2.15, 0.22),
        new THREE.MeshStandardMaterial({ color: 0x78350f, roughness: 0.68 })
      );
      door.position.set(0, 1.08, d / 2 + 0.06);
      rig.add(door);

      const winMat = new THREE.MeshStandardMaterial({
        color: 0xfde68a,
        emissive: 0xf59e0b,
        emissiveIntensity: 1.55,
        roughness: 0.2
      });
      [-w * 0.27, w * 0.27].forEach((wx) => {
        const win = new THREE.Mesh(new THREE.BoxGeometry(1.3, 1.25, 0.2), winMat);
        win.position.set(wx, 2.35, d / 2 + 0.06);
        rig.add(win);
      });

      if (chimney) {
        const chim = new THREE.Mesh(
          new THREE.BoxGeometry(1.15, 2.2, 1.15),
          new THREE.MeshStandardMaterial({ color: 0x7f1d1d, roughness: 0.82 })
        );
        chim.position.set(w * 0.25, h + roofH * 0.75, -d * 0.1);
        chim.castShadow = true;
        rig.add(chim);

        chimneyPoints.push(new THREE.Vector3(w * 0.25, h + roofH * 0.75 + 1.1, -d * 0.1));
      }

      return rig;
    }

    function buildFenceSegment(length, axis = "z", woodMat, postGeo, tipGeo) {
      const seg = new THREE.Group();
      const railGeo = new THREE.BoxGeometry(axis === "x" ? length : 0.12, 0.13, axis === "z" ? length : 0.12);

      const railTop = new THREE.Mesh(railGeo, woodMat);
      railTop.position.set(0, 0.88, 0);
      railTop.castShadow = true;

      const railBot = new THREE.Mesh(railGeo, woodMat);
      railBot.position.set(0, 0.44, 0);
      railBot.castShadow = true;

      seg.add(railTop, railBot);

      const steps = Math.max(1, Math.round(length / 1.45));
      for (let i = 0; i <= steps; i++) {
        const offset = -length / 2 + (length / steps) * i;
        const px = axis === "x" ? offset : 0;
        const pz = axis === "z" ? offset : 0;

        const post = new THREE.Mesh(postGeo, woodMat);
        post.position.set(px, 0.56, pz);
        post.castShadow = true;

        const tip = new THREE.Mesh(tipGeo, woodMat);
        tip.position.set(px, 1.24, pz);
        tip.castShadow = true;

        seg.add(post, tip);
      }
      return seg;
    }

    function createGardenAndMainHouse() {
      const mainHouse = buildHouseRig({
        w: 8.4,
        h: 4.5,
        d: 5.8,
        wallHex: "#fffbeb",
        roofHex: 0x991b1b,
        chimney: true
      });
      mainHouse.position.set(-2.6, 0, -4.4);
      mainHouse.rotation.y = 0.12;
      scene.add(mainHouse);

      const woodMat = new THREE.MeshStandardMaterial({ color: 0xb45309, roughness: 0.75 });
      const postGeo = new THREE.BoxGeometry(0.18, 1.12, 0.18);
      const tipGeo = new THREE.ConeGeometry(0.15, 0.26, 4);
      tipGeo.rotation.y = Math.PI / 4;

      const halfW = 9.8;
      const zFront = 11.4;
      const zBack = -8.6;
      const spanZ = zFront - zBack;

      const leftFence = buildFenceSegment(spanZ, "z", woodMat, postGeo, tipGeo);
      leftFence.position.set(-halfW, 0, (zFront + zBack) / 2);

      const rightFence = buildFenceSegment(spanZ, "z", woodMat, postGeo, tipGeo);
      rightFence.position.set(halfW, 0, (zFront + zBack) / 2);

      const backFence = buildFenceSegment(halfW * 2, "x", woodMat, postGeo, tipGeo);
      backFence.position.set(0, 0, zBack);

      const gateHalfLen = halfW - 2.3;
      const frontLeft = buildFenceSegment(gateHalfLen, "x", woodMat, postGeo, tipGeo);
      frontLeft.position.set(-2.3 - gateHalfLen / 2, 0, zFront);

      const frontRight = buildFenceSegment(gateHalfLen, "x", woodMat, postGeo, tipGeo);
      frontRight.position.set(2.3 + gateHalfLen / 2, 0, zFront);

      scene.add(leftFence, rightFence, backFence, frontLeft, frontRight);
    }

    function createVillageHouses() {
      const spots = [
        { x: -21, z: -18, ry: 0.45, sc: 0.95, roof: 0x1d4ed8 },
        { x: 20, z: -17, ry: -0.4, sc: 0.96, roof: 0x0f766e },
        { x: -26, z: 9, ry: 1.1, sc: 0.9, roof: 0x7e22ce },
        { x: 25, z: 8, ry: -1.0, sc: 0.92, roof: 0xb45309 },
        { x: 0, z: -30, ry: 0, sc: 1.08, roof: 0x991b1b }
      ];

      spots.forEach((s) => {
        const h = buildHouseRig({
          w: 6.6,
          h: 3.8,
          d: 4.9,
          wallHex: "#fef9c3",
          roofHex: s.roof,
          chimney: true
        });
        h.position.set(s.x, 0, s.z);
        h.rotation.y = s.ry;
        h.scale.setScalar(s.sc);
        scene.add(h);
      });
    }

    function createDecoratedTree() {
      const tree = new THREE.Group();
      tree.position.set(3.5, 0, -1.5);

      const trunk = new THREE.Mesh(
        new THREE.CylinderGeometry(0.45, 0.62, 1.55, 14),
        new THREE.MeshStandardMaterial({ color: 0x5c3419, roughness: 0.88 })
      );
      trunk.position.set(0, 0.78, 0);
      trunk.castShadow = true;
      tree.add(trunk);

      const leafMat = new THREE.MeshStandardMaterial({ color: 0x16803c, roughness: 0.68 });
      [
        { y: 2.35, r: 2.85, h: 2.45 },
        { y: 3.65, r: 2.25, h: 2.15 },
        { y: 4.8, r: 1.7, h: 1.9 },
        { y: 5.75, r: 1.12, h: 1.55 }
      ].forEach((tier) => {
        const cone = new THREE.Mesh(new THREE.ConeGeometry(tier.r, tier.h, 20), leafMat);
        cone.position.set(0, tier.y, 0);
        cone.castShadow = true;
        cone.receiveShadow = true;
        tree.add(cone);
      });

      const colors = [0xef4444, 0xfbbf24, 0x38bdf8, 0xf472b6, 0x4ade80];
      treeBulbs = [];
      for (let i = 0; i < 46; i++) {
        const t = i / 46;
        const y = 1.65 + t * 4.6;
        const rad = (1 - t * 0.78) * 2.52;
        const ang = i * 2.39996;
        const col = colors[i % colors.length];
        const bulb = new THREE.Mesh(
          new THREE.SphereGeometry(0.14, 10, 10),
          new THREE.MeshStandardMaterial({
            color: col,
            emissive: col,
            emissiveIntensity: 1.35,
            roughness: 0.2
          })
        );
        bulb.position.set(Math.cos(ang) * rad, y, Math.sin(ang) * rad);
        tree.add(bulb);
        treeBulbs.push({ mesh: bulb, phase: i * 0.5 });
      }

      treeTopStar = new THREE.Mesh(
        new THREE.OctahedronGeometry(0.58, 0),
        new THREE.MeshStandardMaterial({
          color: 0xfde047,
          emissive: 0xf59e0b,
          emissiveIntensity: 1.9
        })
      );
      treeTopStar.position.set(0, 6.9, 0);
      tree.add(treeTopStar);

      scene.add(tree);
    }

    function createFloatingMemories() {
      memoryCards = [];
      CONFIG.memories.forEach((m, idx) => {
        const tex = createMemoryCardTexture(m.caption, m.accent);
        const card = new THREE.Mesh(
          new THREE.BoxGeometry(1.45, 1.72, 0.08),
          new THREE.MeshStandardMaterial({
            map: tex,
            emissive: 0x1e293b,
            emissiveIntensity: 0.25,
            roughness: 0.45
          })
        );
        card.position.set(m.x, m.y, m.z);
        card.rotation.y = (idx - 1) * 0.18;
        scene.add(card);
        memoryCards.push({ mesh: card, baseY: m.y, phase: idx * 1.3 });
      });
    }

    function createGiftBoxes() {
      giftItems = [];
      CONFIG.gifts.forEach((g) => {
        const grp = new THREE.Group();
        grp.position.set(g.pos.x, 0, g.pos.z);

        const body = new THREE.Mesh(
          new THREE.BoxGeometry(0.96, 0.86, 0.96),
          new THREE.MeshStandardMaterial({ color: g.color, roughness: 0.45 })
        );
        body.position.set(0, 0.43, 0);
        body.castShadow = true;

        const lid = new THREE.Mesh(
          new THREE.BoxGeometry(1.05, 0.2, 1.05),
          new THREE.MeshStandardMaterial({ color: g.color, roughness: 0.4 })
        );
        lid.position.set(0, 0.92, 0);

        const ribMat = new THREE.MeshStandardMaterial({
          color: g.ribbon,
          emissive: g.ribbon,
          emissiveIntensity: 0.25
        });
        const ribA = new THREE.Mesh(new THREE.BoxGeometry(1.07, 0.98, 0.18), ribMat);
        ribA.position.set(0, 0.48, 0);
        const ribB = new THREE.Mesh(new THREE.BoxGeometry(0.18, 0.98, 1.07), ribMat);
        ribB.position.set(0, 0.48, 0);

        const tag = createPillLabelTexture("🎁 Quà", "rgba(15, 23, 42, 0.86)", "#fde68a");
        tag.position.set(0, 1.56, 0);

        grp.add(body, lid, ribA, ribB, tag);
        scene.add(grp);
        giftItems.push({ config: g, grp });
      });
    }

    function createPenguinFlock() {
      penguinItems = [];
      const darkMat = new THREE.MeshStandardMaterial({ color: 0x1e293b, roughness: 0.5 });
      const whiteMat = new THREE.MeshStandardMaterial({ color: 0xf8fafc, roughness: 0.65 });
      const beakMat = new THREE.MeshStandardMaterial({ color: 0xf97316, roughness: 0.4 });

      CONFIG.penguins.forEach((p, idx) => {
        const root = new THREE.Group();
        root.position.set(p.home.x, 0, p.home.z);

        const rig = new THREE.Group();
        root.add(rig);

        const body = createCapsuleMesh(0.46, 0.72, darkMat, 14);
        body.position.set(0, 0.78, 0);
        rig.add(body);

        const belly = new THREE.Mesh(new THREE.SphereGeometry(0.37, 14, 14), whiteMat);
        belly.scale.set(0.9, 1.15, 0.55);
        belly.position.set(0, 0.76, 0.26);
        rig.add(belly);

        const head = new THREE.Mesh(new THREE.SphereGeometry(0.36, 14, 14), darkMat);
        head.position.set(0, 1.48, 0.04);
        head.castShadow = true;
        rig.add(head);

        const beak = new THREE.Mesh(new THREE.ConeGeometry(0.09, 0.24, 8), beakMat);
        beak.rotation.x = Math.PI / 2;
        beak.position.set(0, 1.45, 0.44);
        rig.add(beak);

        const scarf = new THREE.Mesh(
          new THREE.TorusGeometry(0.35, 0.08, 8, 16),
          new THREE.MeshStandardMaterial({ color: p.scarfColor, roughness: 0.7 })
        );
        scarf.rotation.x = Math.PI / 2;
        scarf.position.set(0, 1.18, 0);
        rig.add(scarf);

        const hat = new THREE.Mesh(
          new THREE.ConeGeometry(0.34, 0.42, 12),
          new THREE.MeshStandardMaterial({ color: p.hatColor, roughness: 0.7 })
        );
        hat.position.set(0, 1.92, 0.02);
        rig.add(hat);

        const wingGeo = new THREE.BoxGeometry(0.12, 0.56, 0.24);
        const lWing = new THREE.Mesh(wingGeo, darkMat);
        lWing.position.set(-0.5, 0.85, 0.05);
        lWing.rotation.z = 0.28;

        const rWing = new THREE.Mesh(wingGeo, darkMat);
        rWing.position.set(0.5, 0.85, 0.05);
        rWing.rotation.z = -0.28;
        rig.add(lWing, rWing);

        const mailLabel = createPillLabelTexture("✉️ Thư", "rgba(15, 23, 42, 0.86)", "#bae6fd", "rgba(56, 189, 248, 0.78)");
        mailLabel.position.set(0, 2.38, 0);
        root.add(mailLabel);

        scene.add(root);
        penguinItems.push({ config: p, root, rig, lWing, rWing, ang: idx * 1.4 });
      });
    }

    function createMainCharacter() {
      playerRoot = new THREE.Group();
      playerRoot.position.set(0, 0, 18);

      playerRig = new THREE.Group();
      playerRoot.add(playerRig);

      const coat = new THREE.MeshStandardMaterial({ color: 0xf43f5e, roughness: 0.5 });
      const skin = new THREE.MeshStandardMaterial({ color: 0xfde2c4, roughness: 0.6 });
      const hair = new THREE.MeshStandardMaterial({ color: 0x451a03, roughness: 0.75 });

      const torso = createCapsuleMesh(0.34, 0.65, coat, 14);
      torso.position.set(0, 0.78, 0);
      playerRig.add(torso);

      const head = new THREE.Mesh(new THREE.SphereGeometry(0.32, 16, 16), skin);
      head.position.set(0, 1.46, 0);
      head.castShadow = true;
      playerRig.add(head);

      const hairCap = new THREE.Mesh(new THREE.SphereGeometry(0.345, 16, 16), hair);
      hairCap.position.set(0, 1.52, -0.04);
      playerRig.add(hairCap);

      const ring = new THREE.Mesh(
        new THREE.RingGeometry(0.55, 0.72, 24),
        new THREE.MeshStandardMaterial({
          color: 0xfbbf24,
          emissive: 0xf59e0b,
          emissiveIntensity: 0.7
        })
      );
      ring.rotation.x = -Math.PI / 2;
      ring.position.set(0, 0.04, 0);
      playerRoot.add(ring);

      const namePill = createPillLabelTexture(
        `✨ ${CONFIG.characterName}`,
        "rgba(190, 24, 93, 0.9)",
        "#ffffff",
        "rgba(253, 224, 71, 0.85)"
      );
      namePill.position.set(0, 2.15, 0);
      playerRoot.add(namePill);

      scene.add(playerRoot);
    }

    let santaOrbit = 0;

    function createSantaSleigh() {
      santaRig = new THREE.Group();
      santaRig.position.set(-28, 14, -15);

      const redMat = new THREE.MeshStandardMaterial({ color: 0xef4444, roughness: 0.42 });
      const goldMat = new THREE.MeshStandardMaterial({
        color: 0xfbbf24,
        emissive: 0xf59e0b,
        emissiveIntensity: 0.65,
        roughness: 0.3
      });
      const trimMat = new THREE.MeshStandardMaterial({ color: 0xf8fafc, roughness: 0.65 });
      const skinMat = new THREE.MeshStandardMaterial({ color: 0xfde2c4, roughness: 0.6 });

      const sleighGrp = new THREE.Group();
      sleighGrp.position.set(-1.5, 0, 0);

      const tub = new THREE.Mesh(new THREE.BoxGeometry(2.3, 0.72, 1.25), redMat);
      tub.position.set(0, 0.25, 0);
      const backRest = new THREE.Mesh(new THREE.BoxGeometry(0.32, 0.78, 1.25), redMat);
      backRest.position.set(-1.0, 0.62, 0);
      const goldTrim = new THREE.Mesh(new THREE.BoxGeometry(2.36, 0.1, 1.3), goldMat);
      goldTrim.position.set(0, 0.62, 0);

      const runnerGeo = new THREE.BoxGeometry(2.8, 0.09, 0.1);
      const leftRunner = new THREE.Mesh(runnerGeo, goldMat);
      leftRunner.position.set(0.1, -0.34, 0.52);
      const rightRunner = new THREE.Mesh(runnerGeo, goldMat);
      rightRunner.position.set(0.1, -0.34, -0.52);

      sleighGrp.add(tub, backRest, goldTrim, leftRunner, rightRunner);
      santaRig.add(sleighGrp);

      const santaGrp = new THREE.Group();
      santaGrp.position.set(-1.45, 0.72, 0);

      const coat = createCapsuleMesh(0.34, 0.52, redMat, 12);
      const sHead = new THREE.Mesh(new THREE.SphereGeometry(0.25, 12, 12), skinMat);
      sHead.position.set(0, 0.52, 0);
      const beard = new THREE.Mesh(new THREE.ConeGeometry(0.21, 0.34, 10), trimMat);
      beard.rotation.x = Math.PI;
      beard.position.set(0.12, 0.36, 0);
      const sHat = new THREE.Mesh(new THREE.ConeGeometry(0.26, 0.44, 12), redMat);
      sHat.position.set(-0.04, 0.88, 0);
      sHat.rotation.z = 0.25;
      const pom = new THREE.Mesh(new THREE.SphereGeometry(0.08, 8, 8), trimMat);
      pom.position.set(0.08, 1.06, 0);

      const sack = new THREE.Mesh(
        new THREE.SphereGeometry(0.42, 12, 12),
        new THREE.MeshStandardMaterial({ color: 0x22c55e, roughness: 0.75 })
      );
      sack.scale.set(1.15, 0.95, 0.95);
      sack.position.set(-0.78, 0.14, 0);

      santaGrp.add(coat, sHead, beard, sHat, pom, sack);
      santaRig.add(santaGrp);

      const deerMat = new THREE.MeshStandardMaterial({ color: 0x92400e, roughness: 0.68 });
      const antlerMat = new THREE.MeshStandardMaterial({ color: 0xfef3c7, roughness: 0.5 });
      const noseMat = new THREE.MeshStandardMaterial({
        color: 0xff2a2a,
        emissive: 0xff0000,
        emissiveIntensity: 1.8
      });

      [1.35, 3.25].forEach((dx, idx) => {
        const dz = idx === 0 ? 0.36 : -0.36;
        const deer = new THREE.Group();
        deer.position.set(dx, 0.08, dz);

        const dBody = createCapsuleMesh(0.24, 0.72, deerMat, 10);
        dBody.rotation.z = Math.PI / 2;
        deer.add(dBody);

        const dHead = new THREE.Mesh(new THREE.SphereGeometry(0.2, 10, 10), deerMat);
        dHead.position.set(0.48, 0.24, 0);
        deer.add(dHead);

        [-0.08, 0.08].forEach((az) => {
          const horn = new THREE.Mesh(new THREE.CylinderGeometry(0.025, 0.035, 0.34, 6), antlerMat);
          horn.position.set(0.45, 0.48, az);
          horn.rotation.z = -0.25;
          deer.add(horn);
        });

        const legGeo = new THREE.CylinderGeometry(0.05, 0.04, 0.42, 6);
        [-0.24, 0.24].forEach((lx) => {
          const leg = new THREE.Mesh(legGeo, deerMat);
          leg.position.set(lx, -0.26, 0);
          deer.add(leg);
        });

        if (idx === 1) {
          const nose = new THREE.Mesh(new THREE.SphereGeometry(0.08, 8, 8), noseMat);
          nose.position.set(0.68, 0.22, 0);
          deer.add(nose);
        }

        santaRig.add(deer);
      });

      const rein = new THREE.Mesh(new THREE.BoxGeometry(3.8, 0.03, 0.03), goldMat);
      rein.position.set(1.25, 0.34, 0);
      santaRig.add(rein);

      const sparkGeo = new THREE.OctahedronGeometry(0.16, 0);
      santaTrail = [];
      for (let i = 0; i < 6; i++) {
        const sp = new THREE.Mesh(sparkGeo, goldMat);
        sp.position.set(-3.2 - i * 0.65, Math.sin(i) * 0.22, 0);
        sp.scale.setScalar(1 - i * 0.12);
        santaRig.add(sp);
        santaTrail.push({ mesh: sp, idx: i });
      }

      scene.add(santaRig);
    }

    function dropChimneyGift() {
      if (!chimneyPoints.length || !santaRig || !scene) return;
      const target = chimneyPoints[Math.floor(Math.random() * chimneyPoints.length)].clone();
      const start = santaRig.position.clone();
      const box = new THREE.Mesh(
        new THREE.BoxGeometry(0.55, 0.55, 0.55),
        new THREE.MeshStandardMaterial({
          color: 0xfbbf24,
          emissive: 0xf59e0b,
          emissiveIntensity: 0.55
        })
      );
      box.position.copy(start);
      scene.add(box);
      flyingGifts.push({ mesh: box, start, target, progress: 0 });
    }

    function launchBurst(origin, hex) {
      if (!scene) return;
      const count = 48;
      const pos = new Float32Array(count * 3);
      const vel = [];

      for (let i = 0; i < count; i++) {
        pos[i * 3] = origin.x;
        pos[i * 3 + 1] = origin.y;
        pos[i * 3 + 2] = origin.z;

        const theta = Math.random() * Math.PI * 2;
        const phi = Math.acos(2 * Math.random() - 1);
        const spd = 3.2 + Math.random() * 5.2;
        vel.push(
          new THREE.Vector3(
            Math.sin(phi) * Math.cos(theta) * spd,
            Math.cos(phi) * spd,
            Math.sin(phi) * Math.sin(theta) * spd
          )
        );
      }

      const geo = new THREE.BufferGeometry();
      geo.setAttribute("position", new THREE.BufferAttribute(pos, 3));
      const mat = new THREE.PointsMaterial({ color: hex, size: 0.36, transparent: true, opacity: 1 });
      const pts = new THREE.Points(geo, mat);
      scene.add(pts);
      bursts.push({ pts, vel, age: 0, maxAge: 1.55 });
    }

    function createSkyParticles() {
      const snowCount = 950;
      const sPos = new Float32Array(snowCount * 3);
      for (let i = 0; i < snowCount; i++) {
        sPos[i * 3] = (Math.random() - 0.5) * 90;
        sPos[i * 3 + 1] = Math.random() * 34;
        sPos[i * 3 + 2] = (Math.random() - 0.5) * 90;
      }
      const sGeo = new THREE.BufferGeometry();
      sGeo.setAttribute("position", new THREE.BufferAttribute(sPos, 3));
      snowSys = new THREE.Points(
        sGeo,
        new THREE.PointsMaterial({ color: 0xffffff, size: 0.22, transparent: true, opacity: 0.85 })
      );
      scene.add(snowSys);

      const ffCount = 160;
      const fPos = new Float32Array(ffCount * 3);
      for (let i = 0; i < ffCount; i++) {
        fPos[i * 3] = (Math.random() - 0.5) * 64;
        fPos[i * 3 + 1] = 0.4 + Math.random() * 2.3;
        fPos[i * 3 + 2] = (Math.random() - 0.5) * 64;
      }
      const fGeo = new THREE.BufferGeometry();
      fGeo.setAttribute("position", new THREE.BufferAttribute(fPos, 3));
      fireflySys = new THREE.Points(
        fGeo,
        new THREE.PointsMaterial({ color: 0xfde047, size: 0.26, transparent: true, opacity: 0.92 })
      );
      scene.add(fireflySys);
    }

    function runInteraction() {
      if (!state.activeTarget || state.modalOpen) return;
      const item = state.activeTarget;

      if (item.kind === "gift") {
        const cfg = item.data.config;
        const first = !state.openedGifts.has(cfg.id);
        state.openedGifts.add(cfg.id);
        refreshCounter();
        openSheet({
          tag: cfg.tag,
          title: cfg.title,
          body: cfg.message,
          sign: cfg.sign,
          imageUrl: cfg.imageUrl,
          theme: cfg.theme,
          note: first ? `Đã mở quà cho ${CONFIG.characterName}!` : "Hộp quà này đã mở rồi."
        });
        launchBurst(new THREE.Vector3(cfg.pos.x, 9, cfg.pos.z - 6), cfg.color);
      } else if (item.kind === "penguin") {
        const cfg = item.data.config;
        const first = !state.readPenguins.has(cfg.id);
        state.readPenguins.add(cfg.id);
        refreshCounter();
        openSheet({
          tag: `THƯ CỦA ${cfg.name.toUpperCase()}`,
          title: cfg.letterTitle,
          body: cfg.letterBody,
          sign: `Ký tên: ${cfg.name}`,
          imageUrl: "",
          theme: "cottage_glow",
          note: first ? `Đã đọc thư của ${cfg.name}!` : `Đã đọc thư từ ${cfg.name}.`
        });
      }
    }

    function hookEvents() {
      const pressedKeys = new Set();
      window.addEventListener("keydown", (e) => {
        if (!state.unlocked || state.modalOpen) return;
        const k = e.key.toLowerCase();
        pressedKeys.add(k);
        if (k === "e" || k === " ") runInteraction();
      });
      window.addEventListener("keyup", (e) => pressedKeys.delete(e.key.toLowerCase()));

      const dpad = { up: false, down: false, left: false, right: false };
      document.querySelectorAll(".t-btn").forEach((btn) => {
        const dir = btn.dataset.dir;
        const on = () => {
          dpad[dir] = true;
          btn.classList.add("pressed");
        };
        const off = () => {
          dpad[dir] = false;
          btn.classList.remove("pressed");
        };
        btn.addEventListener("pointerdown", on);
        btn.addEventListener("pointerup", off);
        btn.addEventListener("pointerleave", off);
        btn.addEventListener("pointercancel", off);
      });

      window.__getMoveVec = () => {
        let f = 0;
        let r = 0;
        if (pressedKeys.has("w") || pressedKeys.has("arrowup") || dpad.up) f += 1;
        if (pressedKeys.has("s") || pressedKeys.has("arrowdown") || dpad.down) f -= 1;
        if (pressedKeys.has("d") || pressedKeys.has("arrowright") || dpad.right) r += 1;
        if (pressedKeys.has("a") || pressedKeys.has("arrowleft") || dpad.left) r -= 1;
        return { f, r };
      };

      const dom = renderer.domElement;
      dom.addEventListener("pointerdown", (e) => {
        dragging = true;
        px = e.clientX;
        py = e.clientY;
      });
      window.addEventListener("pointerup", () => {
        dragging = false;
      });
      window.addEventListener("pointermove", (e) => {
        if (!dragging || state.modalOpen) return;
        yaw -= (e.clientX - px) * 0.0065;
        pitch = Math.max(0.16, Math.min(1.05, pitch + (e.clientY - py) * 0.005));
        px = e.clientX;
        py = e.clientY;
      });

      dom.addEventListener(
        "wheel",
        (e) => {
          dist = Math.max(6.5, Math.min(22, dist + e.deltaY * 0.008));
        },
        { passive: true }
      );

      document.getElementById("action-prompt").addEventListener("click", runInteraction);

      const mBtn = document.getElementById("btn-music");
      mBtn.addEventListener("click", () => {
        const next = !music.enabled;
        music.setEnabled(next);
        mBtn.textContent = next ? "🎵 Nhạc: Bật" : "🔇 Nhạc: Tắt";
        mBtn.classList.toggle("active", next);
      });

      document.getElementById("btn-fireworks").addEventListener("click", triggerCelebrationBurst);

      document.getElementById("btn-santa").addEventListener("click", dropChimneyGift);

      document.getElementById("btn-cam").addEventListener("click", () => {
        yaw = 0;
        pitch = 0.38;
        dist = 12;
      });

      window.addEventListener("resize", () => {
        if (!camera || !renderer) return;
        camera.aspect = window.innerWidth / window.innerHeight;
        camera.updateProjectionMatrix();
        renderer.setSize(window.innerWidth, window.innerHeight);
      });
    }

    let giftDropTimer = 2.6;
    let fwAutoTimer = 3.2;

    function renderFrame() {
      requestAnimationFrame(renderFrame);
      if (!state.unlocked || !worldReady || !renderer || !scene || !camera) return;

      const dt = Math.min(clock.getDelta(), 0.05);
      const elapsed = clock.getElapsedTime();

      if (playerRoot && playerRig) {
        if (!state.modalOpen && window.__getMoveVec) {
          const { f, r } = window.__getMoveVec();
          if (f !== 0 || r !== 0) {
            const fwd = new THREE.Vector3(-Math.sin(yaw), 0, -Math.cos(yaw));
            const right = new THREE.Vector3(Math.cos(yaw), 0, -Math.sin(yaw));
            const dir = new THREE.Vector3().addScaledVector(fwd, f).addScaledVector(right, r).normalize();

            const spd = 7.4;
            playerRoot.position.x = THREE.MathUtils.clamp(playerRoot.position.x + dir.x * spd * dt, -42, 42);
            playerRoot.position.z = THREE.MathUtils.clamp(playerRoot.position.z + dir.z * spd * dt, 0.8, 42);
            playerRoot.rotation.y = Math.atan2(dir.x, dir.z);
            playerRig.position.y = Math.abs(Math.sin(elapsed * 11)) * 0.12;
          } else {
            playerRig.position.y = 0;
          }
        }

        const ox = Math.sin(yaw) * Math.cos(pitch) * dist;
        const oy = Math.sin(pitch) * dist;
        const oz = Math.cos(yaw) * Math.cos(pitch) * dist;

        camera.position.lerp(
          new THREE.Vector3(playerRoot.position.x + ox, playerRoot.position.y + oy + 1.2, playerRoot.position.z + oz),
          0.12
        );
        camera.lookAt(playerRoot.position.x, 1.45, playerRoot.position.z - 1.2);
      }

      if (treeTopStar) treeTopStar.rotation.y += dt * 1.4;
      treeBulbs.forEach((b) => {
        if (b && b.mesh && b.mesh.material) {
          b.mesh.material.emissiveIntensity = 0.8 + 0.65 * Math.sin(elapsed * 3.5 + b.phase);
        }
      });

      memoryCards.forEach((mc) => {
        if (mc && mc.mesh) {
          mc.mesh.position.y = mc.baseY + Math.sin(elapsed * 2.1 + mc.phase) * 0.12;
        }
      });

      penguinItems.forEach((p) => {
        if (!p || !p.root || !p.rig) return;
        p.ang += dt * p.config.speed;
        const px = p.config.home.x + Math.cos(p.ang) * p.config.radius;
        const pz = p.config.home.z + Math.sin(p.ang) * p.config.radius;
        p.root.position.x = px;
        p.root.position.z = pz;

        const nAng = p.ang + 0.1;
        const nx = p.config.home.x + Math.cos(nAng) * p.config.radius;
        const nz = p.config.home.z + Math.sin(nAng) * p.config.radius;
        p.root.rotation.y = Math.atan2(nx - px, nz - pz);

        p.rig.rotation.z = Math.sin(elapsed * 8 + p.ang) * 0.08;
        if (p.lWing) p.lWing.rotation.z = 0.28 + Math.sin(elapsed * 9) * 0.22;
        if (p.rWing) p.rWing.rotation.z = -0.28 - Math.sin(elapsed * 9) * 0.22;
      });

      if (santaRig) {
        santaOrbit += dt * 0.22;
        santaRig.position.x = Math.sin(santaOrbit) * 30;
        santaRig.position.y = 14 + Math.sin(santaOrbit * 2) * 1.3;
        santaRig.position.z = -16 + Math.cos(santaOrbit) * 8;
        santaRig.rotation.y = Math.cos(santaOrbit) > 0 ? 0 : Math.PI;
        santaTrail.forEach((st) => {
          if (st && st.mesh) {
            st.mesh.position.y = Math.sin(elapsed * 7 + st.idx) * 0.25;
            st.mesh.rotation.y += dt * 3;
          }
        });
      }

      giftDropTimer -= dt;
      if (giftDropTimer <= 0) {
        dropChimneyGift();
        giftDropTimer = 4.6;
      }

      for (let i = flyingGifts.length - 1; i >= 0; i--) {
        const fg = flyingGifts[i];
        fg.progress += dt * 0.65;
        const u = Math.min(fg.progress, 1);
        fg.mesh.position.lerpVectors(fg.start, fg.target, u);
        fg.mesh.position.y += Math.sin(u * Math.PI) * 3.2;
        fg.mesh.rotation.x += dt * 4;
        fg.mesh.rotation.y += dt * 3;
        if (u >= 1) {
          scene.remove(fg.mesh);
          flyingGifts.splice(i, 1);
        }
      }

      fwAutoTimer -= dt;
      if (fwAutoTimer <= 0) {
        const pal = [0xfbbf24, 0x38bdf8, 0xf43f5e, 0x4ade80];
        launchBurst(
          new THREE.Vector3((Math.random() - 0.5) * 34, 13.5 + Math.random() * 5, -17 - Math.random() * 11),
          pal[Math.floor(Math.random() * pal.length)]
        );
        fwAutoTimer = 3.8;
      }

      for (let i = bursts.length - 1; i >= 0; i--) {
        const b = bursts[i];
        b.age += dt;
        const posAttr = b.pts.geometry.getAttribute("position");
        for (let k = 0; k < b.vel.length; k++) {
          b.vel[k].y -= 2.4 * dt;
          posAttr.array[k * 3] += b.vel[k].x * dt;
          posAttr.array[k * 3 + 1] += b.vel[k].y * dt;
          posAttr.array[k * 3 + 2] += b.vel[k].z * dt;
        }
        posAttr.needsUpdate = true;
        b.pts.material.opacity = Math.max(0, 1 - b.age / b.maxAge);
        if (b.age >= b.maxAge) {
          scene.remove(b.pts);
          b.pts.geometry.dispose();
          b.pts.material.dispose();
          bursts.splice(i, 1);
        }
      }

      if (snowSys) {
        const sp = snowSys.geometry.getAttribute("position");
        for (let i = 0; i < sp.count; i++) {
          sp.array[i * 3 + 1] -= 2.6 * dt;
          sp.array[i * 3] += Math.sin(elapsed + i) * 0.4 * dt;
          if (sp.array[i * 3 + 1] < 0) sp.array[i * 3 + 1] = 32;
        }
        sp.needsUpdate = true;
      }

      if (fireflySys) {
        const fp = fireflySys.geometry.getAttribute("position");
        for (let i = 0; i < fp.count; i++) {
          fp.array[i * 3 + 1] += Math.sin(elapsed * 2.2 + i * 0.7) * 0.35 * dt;
        }
        fp.needsUpdate = true;
      }

      let near = null;
      let minD = 2.7;

      if (playerRoot) {
        giftItems.forEach((gi) => {
          const d = playerRoot.position.distanceTo(gi.grp.position);
          if (d < minD) {
            minD = d;
            near = { kind: "gift", data: gi };
          }
        });

        penguinItems.forEach((pi) => {
          const d = playerRoot.position.distanceTo(pi.root.position);
          if (d < minD) {
            minD = d;
            near = { kind: "penguin", data: pi };
          }
        });
      }

      state.activeTarget = near;
      const prompt = document.getElementById("action-prompt");
      if (near && !state.modalOpen) {
        prompt.classList.add("show");
        if (near.kind === "gift") {
          document.getElementById("prompt-emoji").textContent = "🎁";
          document.getElementById("prompt-text").textContent = `Chạm để mở: ${near.data.config.title}`;
        } else {
          document.getElementById("prompt-emoji").textContent = "✉️";
          document.getElementById("prompt-text").textContent = `Chạm để đọc thư của ${near.data.config.name}`;
        }
      } else {
        prompt.classList.remove("show");
      }

      renderer.render(scene, camera);
    }
  </script>
</body>
</html>
