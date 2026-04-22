<!DOCTYPE html>
<html lang="pt-BR">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Pesquisa de Satisfação — Linha de Crédito</title>
  <link href="https://fonts.googleapis.com/css2?family=Plus+Jakarta+Sans:wght@400;500;600;700&display=swap" rel="stylesheet" />
  <style>
    *, *::before, *::after { box-sizing: border-box; margin: 0; padding: 0; }

    body {
      font-family: 'Plus Jakarta Sans', sans-serif;
      background: #fef6ee;
      min-height: 100vh;
      display: flex;
      align-items: center;
      justify-content: center;
      padding: 24px 16px;
    }

    .card {
      background: #fff;
      border-radius: 24px;
      width: 100%;
      max-width: 520px;
      overflow: hidden;
      box-shadow: 0 4px 40px rgba(255,107,0,0.10), 0 1px 4px rgba(0,0,0,0.04);
    }

    .header {
      background: linear-gradient(135deg, #FF6B00 0%, #FF9340 100%);
      padding: 28px 32px 26px;
      position: relative;
      overflow: hidden;
    }
    .header::before {
      content: '';
      position: absolute;
      right: -40px; top: -40px;
      width: 180px; height: 180px;
      border-radius: 50%;
      background: rgba(255,255,255,0.07);
    }
    .header::after {
      content: '';
      position: absolute;
      right: 50px; top: 60px;
      width: 90px; height: 90px;
      border-radius: 50%;
      background: rgba(255,255,255,0.05);
    }

    .bank-badge { display: flex; align-items: center; gap: 10px; margin-bottom: 18px; }
    .bank-icon {
      width: 38px; height: 38px;
      background: rgba(255,255,255,0.2);
      border-radius: 11px;
      display: flex; align-items: center; justify-content: center;
      font-size: 20px;
    }
    .bank-name {
      color: rgba(255,255,255,0.92);
      font-size: 12px; font-weight: 700;
      letter-spacing: 0.08em; text-transform: uppercase;
    }

    .header h1 {
      color: #fff; font-size: 22px; font-weight: 700;
      line-height: 1.3; margin-bottom: 5px;
      position: relative; z-index: 1;
    }
    .header p { color: rgba(255,255,255,0.78); font-size: 13px; position: relative; z-index: 1; }

    .progress-track {
      margin-top: 20px; background: rgba(255,255,255,0.2);
      border-radius: 99px; height: 4px; position: relative; z-index: 1;
    }
    .progress-fill {
      background: #fff; height: 100%; border-radius: 99px;
      transition: width 0.5s cubic-bezier(.4,0,.2,1); width: 25%;
    }

    .body { padding: 28px 32px 32px; }

    .dots { display: flex; gap: 7px; align-items: center; margin-bottom: 26px; }
    .dot { height: 8px; width: 8px; border-radius: 99px; background: #ffd9b8; transition: all 0.35s ease; }
    .dot.active { width: 22px; background: #FF6B00; }
    .dot.done   { background: #FF6B00; opacity: 0.35; }

    .step { display: none; }
    .step.active { display: block; animation: fadeUp 0.3s ease; }
    @keyframes fadeUp {
      from { opacity: 0; transform: translateY(10px); }
      to   { opacity: 1; transform: translateY(0); }
    }

    .step-title { font-size: 17px; font-weight: 700; color: #2d1200; margin-bottom: 5px; }
    .step-sub   { font-size: 13px; color: #b06e3a; margin-bottom: 22px; line-height: 1.55; }

    label.lbl   { display: block; font-size: 13px; font-weight: 600; color: #7a3e10; margin-bottom: 7px; }
    span.hint   { display: block; font-size: 11.5px; color: #c9997a; margin-bottom: 9px; }

    input[type="text"], textarea {
      width: 100%; border: 1.5px solid #ffd4a8; border-radius: 13px;
      padding: 12px 16px; font-size: 15px; font-family: inherit;
      background: #fffaf6; color: #2d1200; outline: none;
      transition: border-color 0.2s, box-shadow 0.2s, background 0.2s;
    }
    input[type="text"]:focus, textarea:focus {
      border-color: #FF6B00; background: #fff;
      box-shadow: 0 0 0 3px rgba(255,107,0,0.11);
    }
    input[type="text"]::placeholder, textarea::placeholder { color: #c9997a; }
    textarea { min-height: 110px; resize: none; line-height: 1.6; }

    .nps-grid { display: flex; gap: 8px; flex-wrap: wrap; margin-bottom: 10px; }
    .nps-btn {
      width: 46px; height: 46px; border-radius: 12px;
      border: 1.5px solid #ffd4a8; background: #fffaf6;
      color: #b06e3a; font-size: 15px; font-weight: 600;
      cursor: pointer; font-family: inherit; transition: all 0.18s ease;
    }
    .nps-btn:hover { border-color: #FF6B00; background: #fff2e6; color: #FF6B00; transform: translateY(-2px); }
    .nps-btn.selected { background: #FF6B00; border-color: #FF6B00; color: #fff; transform: translateY(-2px); }
    .nps-legend { display: flex; justify-content: space-between; font-size: 11px; color: #c9997a; }

    .radio-group { display: flex; flex-direction: column; gap: 10px; }
    .radio-card {
      display: flex; align-items: center; gap: 14px;
      border: 1.5px solid #ffd4a8; border-radius: 14px;
      padding: 14px 16px; cursor: pointer; background: #fff;
      transition: all 0.18s ease; user-select: none;
    }
    .radio-card:hover { border-color: #FF6B00; background: #fff7f0; transform: translateX(3px); }
    .radio-card.selected { border-color: #FF6B00; background: linear-gradient(90deg, #fff7f0, #fff3e8); }
    .radio-indicator {
      width: 20px; height: 20px; border-radius: 50%;
      border: 2px solid #ffd4a8; flex-shrink: 0;
      display: flex; align-items: center; justify-content: center; transition: all 0.18s;
    }
    .radio-card.selected .radio-indicator { border-color: #FF6B00; background: #FF6B00; }
    .radio-dot { width: 8px; height: 8px; border-radius: 50%; background: #fff; opacity: 0; transition: opacity 0.15s; }
    .radio-card.selected .radio-dot { opacity: 1; }
    .radio-emoji { font-size: 18px; }
    .radio-text { font-size: 14px; font-weight: 500; color: #5a2d00; line-height: 1.4; }

    .nav-row { display: flex; gap: 12px; margin-top: 28px; }
    .btn-back {
      border: 1.5px solid #ffd4a8; background: transparent;
      color: #b06e3a; border-radius: 13px; padding: 12px 22px;
      font-size: 14px; font-weight: 600; cursor: pointer;
      font-family: inherit; transition: all 0.18s;
    }
    .btn-back:hover { background: #fff3e8; }

    .btn-next {
      flex: 1; background: linear-gradient(135deg, #FF6B00, #FF9340);
      color: #fff; border: none; border-radius: 13px;
      padding: 13px 22px; font-size: 15px; font-weight: 700;
      cursor: pointer; font-family: inherit; transition: all 0.2s;
    }
    .btn-next:hover { opacity: 0.9; transform: translateY(-1px); }
    .btn-next:active { transform: scale(0.98); }
    .btn-next:disabled { opacity: 0.38; cursor: not-allowed; transform: none; }
    .btn-next.loading { opacity: 0.7; cursor: wait; }

    .error-msg {
      display: none; margin-top: 12px;
      background: #fff3f0; border: 1px solid #ffc5b5;
      border-radius: 10px; padding: 10px 14px;
      font-size: 13px; color: #c0390b;
    }

    .success-wrap { display: none; text-align: center; padding: 12px 0 8px; }
    .success-icon {
      width: 74px; height: 74px; border-radius: 50%;
      background: linear-gradient(135deg, #FF6B00, #FF9340);
      display: flex; align-items: center; justify-content: center;
      margin: 0 auto 18px; font-size: 34px;
    }
    .success-title { font-size: 20px; font-weight: 700; color: #2d1200; margin-bottom: 8px; }
    .success-sub   { font-size: 14px; color: #b06e3a; line-height: 1.65; }

    @media (max-width: 480px) {
      .body, .header { padding-left: 20px; padding-right: 20px; }
      .nps-btn { width: 40px; height: 40px; font-size: 14px; }
    }
  </style>
</head>
<body>

<div class="card">

  <div class="header">
    <div class="bank-badge">
      <div class="bank-icon">🏦</div>
      <span class="bank-name">Banco Crédito</span>
    </div>
    <h1>Pesquisa de satisfação</h1>
    <p>Sua opinião sobre a linha de crédito nos ajuda a melhorar</p>
    <div class="progress-track">
      <div class="progress-fill" id="progressBar"></div>
    </div>
  </div>

  <div class="body">

    <div class="dots">
      <div class="dot active" id="dot0"></div>
      <div class="dot" id="dot1"></div>
      <div class="dot" id="dot2"></div>
      <div class="dot" id="dot3"></div>
    </div>

    <!-- STEP 0 -->
    <div class="step active" id="step0">
      <p class="step-title">Olá! Vamos começar 👋</p>
      <p class="step-sub">Como podemos te chamar? Fique à vontade.</p>
      <label class="lbl" for="inputNome">Seu nome</label>
      <input type="text" id="inputNome" placeholder="Ex: Maria Silva" autocomplete="given-name" />
      <div class="nav-row">
        <button class="btn-next" onclick="goTo(1)">Continuar →</button>
      </div>
    </div>

    <!-- STEP 1 -->
    <div class="step" id="step1">
      <p class="step-title">Sua satisfação geral</p>
      <p class="step-sub">De 0 a 10, o quanto você ficou satisfeito com a linha de crédito?</p>
      <label class="lbl">Selecione uma nota</label>
      <div class="nps-grid">
        <button class="nps-btn" onclick="selectNPS(this,0)">0</button>
        <button class="nps-btn" onclick="selectNPS(this,1)">1</button>
        <button class="nps-btn" onclick="selectNPS(this,2)">2</button>
        <button class="nps-btn" onclick="selectNPS(this,3)">3</button>
        <button class="nps-btn" onclick="selectNPS(this,4)">4</button>
        <button class="nps-btn" onclick="selectNPS(this,5)">5</button>
        <button class="nps-btn" onclick="selectNPS(this,6)">6</button>
        <button class="nps-btn" onclick="selectNPS(this,7)">7</button>
        <button class="nps-btn" onclick="selectNPS(this,8)">8</button>
        <button class="nps-btn" onclick="selectNPS(this,9)">9</button>
        <button class="nps-btn" onclick="selectNPS(this,10)">10</button>
      </div>
      <div class="nps-legend">
        <span>😞 Muito insatisfeito</span>
        <span>Muito satisfeito 😊</span>
      </div>
      <div class="nav-row">
        <button class="btn-back" onclick="goTo(0)">← Voltar</button>
        <button class="btn-next" id="btnNps" onclick="goTo(2)" disabled>Continuar →</button>
      </div>
    </div>

    <!-- STEP 2 -->
    <div class="step" id="step2">
      <p class="step-title">Conte-nos mais 💬</p>
      <p class="step-sub">Como foi sua experiência ao usar o aplicativo?</p>
      <label class="lbl" for="inputExp">Sua experiência</label>
      <span class="hint">Fique à vontade — não existe resposta certa ou errada</span>
      <textarea id="inputExp" placeholder="Ex: Achei o processo de solicitação bem simples e rápido..."></textarea>
      <div class="nav-row">
        <button class="btn-back" onclick="goTo(1)">← Voltar</button>
        <button class="btn-next" onclick="goTo(3)">Continuar →</button>
      </div>
    </div>

    <!-- STEP 3 -->
    <div class="step" id="step3">
      <p class="step-title">Você indicaria para alguém? 🤝</p>
      <p class="step-sub">Sua resposta honesta nos ajuda a entender onde podemos melhorar.</p>
      <div class="radio-group">
        <div class="radio-card" onclick="selectRadio(this,'Sim, com certeza')">
          <div class="radio-indicator"><div class="radio-dot"></div></div>
          <span class="radio-emoji">😊</span>
          <span class="radio-text">Sim, com certeza!</span>
        </div>
        <div class="radio-card" onclick="selectRadio(this,'Sim, mas com resalvas')">
          <div class="radio-indicator"><div class="radio-dot"></div></div>
          <span class="radio-emoji">🙂</span>
          <span class="radio-text">Sim, mas com ressalvas</span>
        </div>
        <div class="radio-card" onclick="selectRadio(this,'Indicaria depois de implementar mudanças')">
          <div class="radio-indicator"><div class="radio-dot"></div></div>
          <span class="radio-emoji">🤔</span>
          <span class="radio-text">Indicaria depois de algumas melhorias</span>
        </div>
        <div class="radio-card" onclick="selectRadio(this,'Não, não indicaria')">
          <div class="radio-indicator"><div class="radio-dot"></div></div>
          <span class="radio-emoji">😔</span>
          <span class="radio-text">Não, não indicaria</span>
        </div>
      </div>
      <div class="error-msg" id="errorMsg">
        Ocorreu um erro ao enviar. Tente novamente em instantes.
      </div>
      <div class="nav-row">
        <button class="btn-back" onclick="goTo(2)">← Voltar</button>
        <button class="btn-next" id="btnSubmit" onclick="submitForm()" disabled>Enviar pesquisa ✓</button>
      </div>
    </div>

    <!-- SUCCESS -->
    <div class="success-wrap" id="successPanel">
      <div class="success-icon">✓</div>
      <p class="success-title">Obrigado, <span id="nomeDisplay">amigo</span>!</p>
      <p class="success-sub">
        Sua avaliação foi registrada com sucesso.<br>
        Ela é muito importante para continuarmos<br>
        melhorando nossa linha de crédito para você. 🧡
      </p>
    </div>

  </div>
</div>

<script>
  // ── Estado global ─────────────────────────────────────────────
  var currentStep = 0;
  var npsVal      = null;
  var radioVal    = null;

  // URL de envio do Google Forms (formResponse = submissão silenciosa)
  var FORM_URL = 'https://docs.google.com/forms/d/e/1FAIpQLSeZ7rvuM5hBkZS2cfgP7ZA0t6plMiB1abSeRujvsLugpHlfng/formResponse';

  // Mapeamento dos campos (entry IDs do Google Forms)
  var ENTRY = {
    nome        : 'entry.898513581',
    nps         : 'entry.756492827',
    experiencia : 'entry.99457219',
    indicacao   : 'entry.1612355510'
  };

  var progressWidths = ['25%', '50%', '75%', '100%'];

  // ── Navegação entre etapas ────────────────────────────────────
  function goTo(step) {
    document.getElementById('step' + currentStep).classList.remove('active');
    var oldDot = document.getElementById('dot' + currentStep);
    oldDot.classList.remove('active');
    oldDot.classList.add('done');

    currentStep = step;
    document.getElementById('step' + step).classList.add('active');
    var newDot = document.getElementById('dot' + step);
    newDot.classList.remove('done');
    newDot.classList.add('active');

    document.getElementById('progressBar').style.width = progressWidths[step];
    window.scrollTo({ top: 0, behavior: 'smooth' });
  }

  // ── Seleção do NPS ────────────────────────────────────────────
  function selectNPS(el, val) {
    npsVal = val;
    document.querySelectorAll('.nps-btn').forEach(function(b) { b.classList.remove('selected'); });
    el.classList.add('selected');
    document.getElementById('btnNps').disabled = false;
  }

  // ── Seleção de radio ──────────────────────────────────────────
  function selectRadio(el, val) {
    radioVal = val;
    document.querySelectorAll('.radio-card').forEach(function(c) { c.classList.remove('selected'); });
    el.classList.add('selected');
    document.getElementById('btnSubmit').disabled = false;
  }

  // ── Envio para o Google Forms ─────────────────────────────────
  function submitForm() {
    var btn = document.getElementById('btnSubmit');
    btn.disabled = true;
    btn.textContent = 'Enviando…';
    btn.classList.add('loading');
    document.getElementById('errorMsg').style.display = 'none';

    var nome        = document.getElementById('inputNome').value.trim();
    var experiencia = document.getElementById('inputExp').value.trim();

    var body = new URLSearchParams();
    body.append(ENTRY.nome,        nome);
    body.append(ENTRY.nps,         String(npsVal));
    body.append(ENTRY.experiencia, experiencia);
    body.append(ENTRY.indicacao,   radioVal);

    // no-cors: não há resposta legível, mas o Forms recebe os dados
    fetch(FORM_URL, {
      method  : 'POST',
      mode    : 'no-cors',
      headers : { 'Content-Type': 'application/x-www-form-urlencoded' },
      body    : body.toString()
    })
    .then(function() {
      showSuccess(nome);
    })
    .catch(function(err) {
      console.warn('Fetch error:', err);
      // Fallback: tenta via Image beacon (sem bloqueio de CORS)
      var img = new Image();
      img.src = FORM_URL + '?' + body.toString();
      img.onload = img.onerror = function() { showSuccess(nome); };
    });
  }

  // ── Tela de sucesso ───────────────────────────────────────────
  function showSuccess(nome) {
    document.querySelector('.dots').style.display = 'none';
    document.getElementById('step3').classList.remove('active');
    document.getElementById('progressBar').style.width = '100%';
    document.querySelectorAll('.dot').forEach(function(d) {
      d.classList.remove('active');
      d.classList.add('done');
    });
    var firstName = (nome && nome.split(' ')[0]) || 'amigo';
    document.getElementById('nomeDisplay').textContent = firstName;
    document.getElementById('successPanel').style.display = 'block';
  }
</script>

</body>
</html>
 
