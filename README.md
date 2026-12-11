<!DOCTYPE html>
<html lang="zh-TW">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no" />
  <title>📚 自助借還書小站</title>
  <script src="https://cdn.jsdelivr.net/npm/html5-qrcode@2.3.8/html5-qrcode.min.js" defer></script>
  <style>
    :root {
      --pink: #ff7eb3;
      --pink-light: #fff0f6;
      --blue: #56ccf2;
      --green: #4cd964;
      --orange: #ff9f43;
      --text: #333;
    }
    * { box-sizing: border-box; font-family: "Noto Sans TC", "Microsoft JhengHei", sans-serif; }
    body {
      margin: 0; padding: 16px; min-height: 100vh;
      background: linear-gradient(135deg, #fff0f6 0%, #e6f7ff 100%);
      color: var(--text); display: flex; flex-direction: column; align-items: center;
    }
    .card {
      background: #fff; border-radius: 24px; padding: 24px; width: 100%; max-width: 720px;
      box-shadow: 0 10px 28px rgba(255, 126, 179, 0.18); text-align: center;
    }
    h1 { margin: 0 0 8px; color: #ff5c9d; font-size: 2rem; }
    .subtitle { color: #666; font-size: 1.1rem; margin-bottom: 20px; }
    .pulse-box {
      margin: 24px auto; padding: 36px 20px; border: 4px dashed var(--pink);
      border-radius: 24px; background: var(--pink-light);
      animation: pulse 2s infinite;
    }
    @keyframes pulse {
      0%, 100% { transform: scale(1); }
      50% { transform: scale(1.02); }
    }
    .big-icon { font-size: 4.5rem; display: block; margin-bottom: 12px; }
    .btn {
      border: none; border-radius: 50px; padding: 12px 24px; font-size: 1.05rem;
      font-weight: bold; cursor: pointer; transition: 0.2s; margin: 6px;
    }
    .btn-big {
      padding: 16px 32px; font-size: 1.25rem; width: 100%; max-width: 360px; margin: 10px auto; display: block;
    }
    .btn-pink { background: var(--pink); color: #fff; }
    .btn-blue { background: var(--blue); color: #fff; }
    .btn-green { background: var(--green); color: #fff; }
    .btn-gray { background: #eee; color: #555; }
    .btn:active { transform: scale(0.96); }
    .hidden { display: none !important; }

    .student-header {
      display: flex; justify-content: space-between; align-items: center; flex-wrap: wrap;
      background: var(--pink-light); padding: 14px 20px; border-radius: 18px; margin-bottom: 16px;
    }
    .student-name { font-size: 1.6rem; font-weight: bold; color: #ff4d94; }
    .points-badge {
      background: #ffeaa7; color: #d35400; padding: 6px 14px;
      border-radius: 20px; font-weight: bold; font-size: 1.1rem;
    }
    .book-list {
      text-align: left; margin-bottom: 18px; background: #fff9fc;
      border: 2px solid #ffd6e7; padding: 16px; border-radius: 18px;
    }
    .book-list-header {
      display: flex; justify-content: space-between; align-items: center; margin-bottom: 10px;
    }
    .book-list h3 { margin: 0; font-size: 1.15rem; color: #d63384; }
    .count-badge {
      background: #ff5c9d; color: #fff; padding: 4px 12px; border-radius: 20px;
      font-size: 1rem; font-weight: bold;
    }
    .book-item {
      display: flex; justify-content: space-between; padding: 10px 8px;
      border-bottom: 1px solid #f5dce6; font-size: 1.1rem; font-weight: 500;
    }
    .book-item:last-child { border-bottom: none; }

    #reader {
      width: 100%; max-width: 440px; margin: 12px auto; border-radius: 18px; overflow: hidden;
      border: 4px solid var(--blue); background: #000;
    }
    .toast {
      margin: 14px 0; padding: 16px; border-radius: 16px; font-size: 1.15rem; font-weight: bold;
    }
    .toast.borrow { background: #e3f9e5; color: #1f7a38; border: 2px solid var(--green); }
    .toast.return { background: #fff4e5; color: #b85c00; border: 2px solid var(--orange); }
    .toast.error { background: #ffe5e5; color: #c0392b; border: 2px solid #ff7675; }

    .timer-bar { font-size: 0.95rem; color: #ff5c9d; font-weight: bold; margin-top: 14px; }
    .manual-row { margin-top: 14px; display: flex; justify-content: center; gap: 8px; }
    .manual-row input {
      padding: 10px 14px; border-radius: 20px; border: 2px solid #ddd; font-size: 1rem; width: 220px;
    }
    #sysStatus { margin-top: 14px; font-size: 0.85rem; color: #888; }
  </style>
</head>
<body>

  <!-- 待機畫面：等待嗶卡 -->
  <div id="standbyScreen" class="card">
    <h1>📚 閱讀小站・自助借還書</h1>
    <div class="subtitle">拿起你的小卡片，在讀卡機「嗶」一下吧！</div>

    <div class="pulse-box">
      <span class="big-icon">💳✨</span>
      <div style="font-size: 1.5rem; font-weight: bold; color: #ff4d94;">請感應學生 IC 卡</div>
      <div style="color: #888; margin-top: 8px;">（借書、還書都可以直接刷卡喔）</div>
    </div>

    <div id="standbyMsg" class="toast error hidden"></div>

    <div class="manual-row">
      <input id="manualCardInput" type="text" placeholder="或手動輸入卡號測試" />
      <button id="loginBtn" class="btn btn-pink" type="button">進入</button>
    </div>
    <div id="sysStatus">🔴 程式未啟動（請確認使用 Chrome 開啟 Netlify 網址）</div>
  </div>

  <!-- 學生借閱狀態與掃描畫面 -->
  <div id="scanScreen" class="card hidden">
    <div class="student-header">
      <div>
        <div class="student-name" id="displayStudentName">嗨！同學</div>
        <div style="color:#666; font-size:0.95rem;" id="displayClass">班級</div>
      </div>
      <div class="points-badge">⭐ 閱讀點數：<span id="displayPoints">0</span></div>
    </div>

    <!-- 最上方直接顯示未歸還書單 -->
    <div class="book-list">
      <div class="book-list-header">
        <h3>📖 目前還沒還的書：</h3>
        <span class="count-badge" id="borrowedCount">共 0 本</span>
      </div>
      <div id="borrowedList">目前沒有未歸還的書喔！</div>
    </div>

    <div id="scanMsg" class="toast hidden"></div>

    <!-- 步驟 1：尚未開啟鏡頭時的大按鈕 -->
    <div id="beforeScanArea">
      <button class="btn btn-blue btn-big" type="button" onclick="openCameraArea()">📷 開始掃描（借書 / 還書）</button>
      <button class="btn btn-gray" type="button" onclick="logout()">✅ 看完了（回主畫面）</button>
    </div>

    <!-- 步驟 2：點按鈕後才顯示鏡頭 -->
    <div id="cameraArea" class="hidden">
      <div style="font-size: 1.15rem; font-weight: bold; color: #2d9cdb; margin-bottom: 6px;">
        📷 請把書背面的「ISBN 條碼」對準鏡頭
      </div>

      <div id="reader"></div>

      <div>
        <button class="btn btn-blue" type="button" onclick="switchCamera()">🔄 切換前/後鏡頭</button>
        <button class="btn btn-pink" type="button" onclick="logout()">✅ 完成借還（回主畫面）</button>
      </div>

      <div class="manual-row">
        <input id="manualIsbnInput" type="text" placeholder="條碼刷不到？手動輸入ISBN" />
        <button class="btn btn-gray" type="button" onclick="manualBookScan()">送出</button>
      </div>
    </div>

    <div class="timer-bar">⏱️ <span id="countdown">30</span> 秒後自動回到主畫面</div>
  </div>

  <script>
    const API_URL = "https://script.google.com/macros/s/AKfycbxQwQaESGjYloh4mJUL1Pe0p9N4fPDybnzmC0WHSrTDMAMIScqVyNOTtdElPilHPsBy_w/exec";

    let currentStudent = null;
    let html5QrCode = null;
    let facingMode = "environment";
    let isProcessingScan = false;
    let countdownTimer = null;
    let secondsLeft = 30;

    document.getElementById("sysStatus").textContent = "🟢 系統已就緒，可隨時刷卡";
    document.getElementById("loginBtn").addEventListener("click", manualLogin);

    window.onerror = function(msg) {
      const el = document.getElementById("standbyMsg");
      if (el) {
        el.className = "toast error";
        el.textContent = "⚠️ 程式錯誤：" + msg;
        el.classList.remove("hidden");
      }
    };

    async function callApi(params) {
      const query = new URLSearchParams(params).toString();
      const res = await fetch(`${API_URL}?${query}`);
      return await res.json();
    }

    function playSound(type) {
      try {
        const AudioCtx = window.AudioContext || window.webkitAudioContext;
        if (!AudioCtx) return;
        const ctx = new AudioCtx();
        const osc = ctx.createOscillator();
        const gain = ctx.createGain();
        osc.connect(gain); gain.connect(ctx.destination);
        const now = ctx.currentTime;

        if (type === 'card') {
          osc.frequency.setValueAtTime(880, now);
          osc.frequency.setValueAtTime(1174, now + 0.1);
          gain.gain.setValueAtTime(0.2, now);
          gain.gain.exponentialRampToValueAtTime(0.01, now + 0.25);
          osc.start(now); osc.stop(now + 0.25);
        } else if (type === 'success') {
          osc.frequency.setValueAtTime(523, now);
          osc.frequency.setValueAtTime(659, now + 0.08);
          osc.frequency.setValueAtTime(784, now + 0.16);
          gain.gain.setValueAtTime(0.2, now);
          gain.gain.exponentialRampToValueAtTime(0.01, now + 0.35);
          osc.start(now); osc.stop(now + 0.35);
        } else {
          osc.type = 'triangle';
          osc.frequency.setValueAtTime(220, now);
          gain.gain.setValueAtTime(0.2, now);
          gain.gain.exponentialRampToValueAtTime(0.01, now + 0.25);
          osc.start(now); osc.stop(now + 0.25);
        }
      } catch (e) {}
    }

    document.getElementById("manualCardInput").addEventListener("keydown", (e) => {
      if (e.key === "Enter") {
        e.preventDefault();
        manualLogin();
      }
    });

    let cardBuffer = "";
    let lastKeyTime = 0;
    window.addEventListener("keydown", (e) => {
      if (document.activeElement && document.activeElement.tagName === "INPUT") return;
      const now = Date.now();
      if (now - lastKeyTime > 150) cardBuffer = "";
      lastKeyTime = now;

      if (e.key === "Enter") {
        if (cardBuffer.length >= 4) {
          const scannedId = cardBuffer;
          cardBuffer = "";
          handleCardLogin(scannedId);
        }
      } else if (e.key.length === 1) {
        cardBuffer += e.key;
      }
    });

    function manualLogin() {
      const input = document.getElementById("manualCardInput");
      const val = input.value.trim();
      if (!val) {
        const standbyMsg = document.getElementById("standbyMsg");
        standbyMsg.className = "toast error";
        standbyMsg.textContent = "⚠️ 請先刷卡或輸入卡號喔！";
        standbyMsg.classList.remove("hidden");
        return;
      }
      input.value = "";
      handleCardLogin(val);
    }

    async function handleCardLogin(cardId) {
      const standbyMsg = document.getElementById("standbyMsg");
      standbyMsg.className = "toast borrow";
      standbyMsg.textContent = "🔍 讀取卡片中 (" + cardId + ")，請稍候...";
      standbyMsg.classList.remove("hidden");
      playSound('card');

      try {
        const data = await callApi({ action: "getStudent", cardId: cardId });
        if (data.status === "ok") {
          standbyMsg.classList.add("hidden");
          currentStudent = data.student;
          openStudentStatusScreen(data.student, data.borrowed);
        } else {
          playSound('error');
          standbyMsg.className = "toast error";
          standbyMsg.textContent = "⚠️ " + (data.message || "查無此卡");
        }
      } catch (err) {
        playSound('error');
        standbyMsg.className = "toast error";
        standbyMsg.textContent = "⚠️ 連線失敗：" + err.message;
      }
    }

    // 刷卡後先顯示「未歸還書單」，不自動開鏡頭
    function openStudentStatusScreen(student, borrowed) {
      document.getElementById("standbyScreen").classList.add("hidden");
      document.getElementById("scanScreen").classList.remove("hidden");
      document.getElementById("scanMsg").classList.add("hidden");
      document.getElementById("beforeScanArea").classList.remove("hidden");
      document.getElementById("cameraArea").classList.add("hidden");

      document.getElementById("displayStudentName").textContent = "👋 嗨！" + student.name;
      document.getElementById("displayClass").textContent = student.className || "";
      document.getElementById("displayPoints").textContent = student.points;
      renderBorrowedList(borrowed);
      resetTimer(30); // 給 30 秒慢慢看書單
    }

    // 按下「開始掃描」才開啟鏡頭
    function openCameraArea() {
      document.getElementById("beforeScanArea").classList.add("hidden");
      document.getElementById("cameraArea").classList.remove("hidden");
      resetTimer(30);
      startCamera();
    }

    function renderBorrowedList(list) {
      const el = document.getElementById("borrowedList");
      const countEl = document.getElementById("borrowedCount");
      const count = list ? list.length : 0;
      countEl.textContent = `共 ${count} 本`;

      if (count === 0) {
        el.innerHTML = "<div style='color:#888; padding:8px 0;'>🎉 太棒了！目前沒有未歸還的書，快去挑一本吧！</div>";
        return;
      }
      el.innerHTML = list.map(b =>
        `<div class="book-item"><span>📘 ${b.title}</span><span style="color:#888; font-size:0.95rem;">${b.date} 借</span></div>`
      ).join("");
    }

    async function startCamera() {
      if (typeof Html5Qrcode === "undefined") {
        showScanMsg("error", "📷 掃碼套件載入中，請稍候 2 秒再按切換鏡頭！");
        return;
      }
      if (html5QrCode) {
        try { await html5QrCode.stop(); } catch (e) {}
      }
      html5QrCode = new Html5Qrcode("reader");
      const config = {
        fps: 10,
        qrbox: { width: 280, height: 140 },
        formatsToSupport: [
          Html5QrcodeSupportedFormats.EAN_13,
          Html5QrcodeSupportedFormats.EAN_8,
          Html5QrcodeSupportedFormats.CODE_128,
          Html5QrcodeSupportedFormats.QR_CODE
        ]
      };
      html5QrCode.start(
        { facingMode: facingMode },
        config,
        (decodedText) => onBarcodeDetected(decodedText),
        () => {}
      ).catch(err => {
        showScanMsg("error", "📷 無法開啟鏡頭，請確認已允許瀏覽器使用相機權限！");
      });
    }

    function switchCamera() {
      facingMode = facingMode === "environment" ? "user" : "environment";
      resetTimer(30);
      startCamera();
    }

    async function onBarcodeDetected(isbn) {
      if (isProcessingScan || !currentStudent) return;
      isProcessingScan = true;
      clearInterval(countdownTimer);
      showScanMsg("borrow", "⏳ 處理中：" + isbn + " ...");

      try {
        const data = await callApi({ action: "scanBook", cardId: currentStudent.cardId, isbn: isbn });
        if (data.status === "ok") {
          playSound('success');
          document.getElementById("displayPoints").textContent = data.points;
          const prefix = data.mode === "return" ? "🎉 還書成功！" : "✅ 借書成功！";
          showScanMsg(data.mode, `${prefix}《${data.title}》— ${data.note}`);

          await refreshBorrowed();
          resetTimer(15); // 掃完書後停留 15 秒確認
        } else {
          playSound('error');
          showScanMsg("error", "⚠️ " + data.message);
          resetTimer(15);
        }
      } catch (err) {
        playSound('error');
        showScanMsg("error", "⚠️ 寫入失敗：" + err.message);
        resetTimer(15);
      }

      setTimeout(() => { isProcessingScan = false; }, 3000);
    }

    async function refreshBorrowed() {
      if (!currentStudent) return;
      try {
        const data = await callApi({ action: "getStudent", cardId: currentStudent.cardId });
        if (data.status === "ok") renderBorrowedList(data.borrowed);
      } catch (e) {}
    }

    function manualBookScan() {
      const val = document.getElementById("manualIsbnInput").value.trim();
      if (val) {
        document.getElementById("manualIsbnInput").value = "";
        onBarcodeDetected(val);
      }
    }

    function showScanMsg(type, text) {
      const el = document.getElementById("scanMsg");
      el.className = "toast " + type;
      el.textContent = text;
      el.classList.remove("hidden");
    }

    function resetTimer(seconds = 30) {
      clearInterval(countdownTimer);
      secondsLeft = seconds;
      document.getElementById("countdown").textContent = secondsLeft;
      countdownTimer = setInterval(() => {
        secondsLeft--;
        document.getElementById("countdown").textContent = secondsLeft;
        if (secondsLeft <= 0) logout();
      }, 1000);
    }

    async function logout() {
      clearInterval(countdownTimer);
      currentStudent = null;
      if (html5QrCode) {
        try { await html5QrCode.stop(); } catch (e) {}
      }
      document.getElementById("scanScreen").classList.add("hidden");
      document.getElementById("standbyScreen").classList.remove("hidden");
    }
  </script>
</body>
</html>
