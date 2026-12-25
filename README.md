pay_anim.html
<!doctype html>
<html lang="ru">
<head>
  <meta charset="utf-8" />
  <meta name="viewport" content="width=device-width,initial-scale=1" />
  <title>NFC Pay Anim</title>
  <style>
    * { box-sizing: border-box; font-family: system-ui, -apple-system, sans-serif; }
    body {
      margin: 0; min-height: 100dvh; background: #0f1115; color: #fff;
      display: grid; place-items: center; padding: 24px;
    }
    .card { width: 100%; max-width: 420px; text-align: center; }
    .muted { color: #8a93a6; font-size: 14px; margin: 8px 0 24px; }
    button {
      width: 100%; padding: 14px 16px; border: 0; border-radius: 12px;
      font-size: 16px; font-weight: 600; cursor: pointer; margin-top: 10px;
    }
    .primary { background: #2563eb; color: #fff; }
    .secondary { background: #1f2430; color: #cbd5e1; }
    .overlay {
      position: fixed; inset: 0; background: #10b981;
      display: none; flex-direction: column; align-items: center; justify-content: center;
      opacity: 0; transition: opacity .25s ease;
    }
    .overlay.show { display: flex; opacity: 1; }
    .check {
      width: 110px; height: 110px; border-radius: 50%; background: #fff; color: #10b981;
      display: grid; place-items: center; font-size: 64px; font-weight: 700;
      transform: scale(.2); transition: transform .4s cubic-bezier(.34,1.56,.64,1);
    }
    .overlay.show .check { transform: scale(1); }
    .title { font-size: 28px; font-weight: 700; margin-top: 24px; }
    .sub { font-size: 20px; color: #e6fff5; margin-top: 8px; }
  </style>
</head>
<body>
  <div class="card">
    <h2 id="status">Готово к проверке</h2>
    <div id="info" class="muted">Привязано: AF:B6:FC:85</div>
    <button class="primary" id="btnScan">Сканировать NFC (Web NFC)</button>
    <button class="secondary" id="btnTest">Тест анимации оплаты</button>
    <button class="secondary" id="btnBind">Привязать ID вручную</button>
  </div>

  <div class="overlay" id="overlay">
    <div class="check">✓</div>
    <div class="title">Оплата завершена</div>
    <div class="sub" id="sub">Метка: AF:B6:FC:85</div>
  </div>

  <script>
    const KEY = 'nfc_uids_v1';
    const loadTags = () => new Set(JSON.parse(localStorage.getItem(KEY) || '["AF:B6:FC:85"]'));
    const saveTags = (set) => localStorage.setItem(KEY, JSON.stringify([...set]));

    const statusEl = document.getElementById('status');
    const infoEl = document.getElementById('info');
    const overlay = document.getElementById('overlay');
    const subEl = document.getElementById('sub');

    function renderInfo() {
      infoEl.textContent = 'Привязано: ' + [...loadTags()].join(', ');
    }
    renderInfo();

    function vibrate() {
      if (navigator.vibrate) navigator.vibrate(90);
    }

    function playBeep() {
      try {
        const ctx = new (window.AudioContext || window.webkitAudioContext)();
        const osc = ctx.createOscillator();
        const gain = ctx.createGain();
        osc.type = 'sine';
        osc.frequency.value = 880;
        gain.gain.value = 0.08;
        osc.connect(gain); gain.connect(ctx.destination);
        osc.start();
        setTimeout(() => { osc.stop(); ctx.close(); }, 160);
      } catch (_) {}
    }

    function showSuccess(label) {
      subEl.textContent = 'Метка: ' + label;
      overlay.classList.add('show');
      vibrate();
      playBeep();
      setTimeout(() => {
        overlay.classList.remove('show');
      }, 2200);
    }

    document.getElementById('btnTest').onclick = () => showSuccess('AF:B6:FC:85');

    document.getElementById('btnBind').onclick = () => {
      const uid = prompt('Введи UID метки (например, AF:B6:FC:85):');
      if (!uid) return;
      const tags = loadTags();
      tags.add(uid.trim().toUpperCase());
      saveTags(tags);
      renderInfo();
      statusEl.textContent = 'Метка добавлена';
    };

    document.getElementById('btnScan').onclick = async () => {
      if (!('NDEFReader' in window)) {
        statusEl.textContent = 'Web NFC не поддерживается — нужен APK';
        return;
      }
      try {
        const reader = new NDEFReader();
        await reader.scan();
        statusEl.textContent = 'Поднесите метку...';
        reader.onreading = (event) => {
          const serial = (event.serialNumber || '').toUpperCase();
          const tags = loadTags();
          if (serial && tags.has(serial)) {
            showSuccess(serial);
          } else {
            statusEl.textContent = 'Метка: ' + (serial || 'без UID');
          }
        };
      } catch (e) {
        statusEl.textContent = 'Ошибка NFC: ' + e.message;
      }
    };
  </script>
</body>
</html>
