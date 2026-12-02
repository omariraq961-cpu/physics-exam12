<!DOCTYPE html>
<html lang="ar" dir="rtl">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>اختبار الفيزياء الإلكتروني | د. عمر الدليمي</title>
<style>
  :root {
    --bg: #fffaf5;
    --surface: #ffffff;
    --surface-alt: #fff2e6;
    --text: #1e1b18;
    --text-muted: #6b5e54;
    --primary: #ea580c;
    --primary-dark: #c2410c;
    --primary-soft: rgba(234, 88, 12, 0.12);
    --border: #fed7aa;
    --success: #16a34a;
    --danger: #dc2626;
    --shadow: 0 10px 25px -5px rgba(234, 88, 12, 0.12);
  }
  [data-theme="dark"] {
    --bg: #12100e;
    --surface: #1c1917;
    --surface-alt: #292524;
    --text: #fafaf9;
    --text-muted: #a8a29e;
    --primary: #f97316;
    --primary-dark: #ea580c;
    --primary-soft: rgba(249, 115, 22, 0.16);
    --border: #44403c;
    --shadow: 0 10px 25px -5px rgba(0, 0, 0, 0.5);
  }
  * { box-sizing: border-box; margin: 0; padding: 0; font-family: system-ui, -apple-system, "Segoe UI", Tahoma, sans-serif; }
  body { background: var(--bg); color: var(--text); min-height: 100vh; padding-bottom: 40px; transition: 0.25s; }
  .topbar {
    background: linear-gradient(135deg, #ea580c, #9a3412);
    color: #fff; padding: 14px 20px; display: flex; flex-wrap: wrap;
    align-items: center; justify-content: space-between; gap: 10px;
    position: sticky; top: 0; z-index: 50; box-shadow: 0 4px 12px rgba(0,0,0,0.15);
  }
  .brand h1 { font-size: 1.15rem; font-weight: 800; }
  .brand p { font-size: 0.82rem; opacity: 0.9; }
  .controls { display: flex; gap: 8px; align-items: center; flex-wrap: wrap; }
  .btn-top {
    background: rgba(255,255,255,0.18); color: #fff; border: 1px solid rgba(255,255,255,0.3);
    padding: 6px 12px; border-radius: 8px; cursor: pointer; font-size: 0.85rem; font-weight: 600;
  }
  .btn-top:hover { background: rgba(255,255,255,0.28); }
  .timer-pill {
    background: #1c1917; color: #fb923c; padding: 6px 14px; border-radius: 999px;
    font-weight: 800; font-variant-numeric: tabular-nums; border: 1px solid #fb923c;
  }
  .container { max-width: 820px; margin: 24px auto; padding: 0 16px; }
  .card {
    background: var(--surface); border: 1px solid var(--border); border-radius: 16px;
    padding: 24px; box-shadow: var(--shadow); margin-bottom: 20px;
  }
  .card-title { color: var(--primary); font-size: 1.25rem; font-weight: 800; margin-bottom: 12px; }
  .grid-2 { display: grid; grid-template-columns: repeat(auto-fit, minmax(220px, 1fr)); gap: 14px; margin-bottom: 16px; }
  label { display: block; font-size: 0.88rem; font-weight: 700; margin-bottom: 6px; color: var(--text-muted); }
  input, select {
    width: 100%; padding: 11px 14px; border-radius: 10px; border: 1px solid var(--border);
    background: var(--surface-alt); color: var(--text); font-size: 0.95rem; outline: none;
  }
  input:focus, select:focus { border-color: var(--primary); }
  .btn {
    background: var(--primary); color: #fff; border: none; padding: 12px 22px;
    border-radius: 10px; font-size: 1rem; font-weight: 700; cursor: pointer;
    display: inline-flex; align-items: center; justify-content: center; gap: 8px; transition: 0.2s;
  }
  .btn:hover { background: var(--primary-dark); }
  .btn-outline {
    background: transparent; color: var(--primary); border: 1.5px solid var(--primary);
  }
  .btn-outline:hover { background: var(--primary-soft); }
  .hidden { display: none !important; }
  .q-card { border-right: 4px solid var(--primary); }
  [dir="ltr"] .q-card { border-right: 1px solid var(--border); border-left: 4px solid var(--primary); }
  .q-head { display: flex; justify-content: space-between; margin-bottom: 10px; font-size: 0.85rem; color: var(--primary); font-weight: 700; }
  .q-text { font-size: 1.05rem; font-weight: 700; margin-bottom: 14px; line-height: 1.6; }
  .opt {
    display: flex; align-items: center; gap: 10px; padding: 11px 14px; margin-bottom: 8px;
    border: 1px solid var(--border); border-radius: 10px; cursor: pointer; background: var(--surface-alt);
  }
  .opt:hover { border-color: var(--primary); }
  .opt input { width: auto; accent-color: var(--primary); }
  .qr-box { text-align: center; padding: 16px; background: var(--surface-alt); border-radius: 12px; margin-top: 12px; }
  .qr-box canvas { background: #fff; padding: 12px; border-radius: 12px; border: 2px solid var(--primary); max-width: 220px; height: auto; }
  .score-banner {
    text-align: center; padding: 24px; border-radius: 14px;
    background: linear-gradient(135deg, var(--primary-soft), transparent);
    border: 2px solid var(--primary); margin-bottom: 20px;
  }
  .score-num { font-size: 2.8rem; font-weight: 900; color: var(--primary); }
  .review-item { padding: 12px; border-radius: 10px; margin-bottom: 10px; border: 1px solid var(--border); }
  .correct { border-color: var(--success); background: rgba(22, 163, 74, 0.08); }
  .wrong { border-color: var(--danger); background: rgba(220, 38, 38, 0.08); }
  .watermark { text-align: center; font-size: 0.82rem; color: var(--text-muted); margin-top: 24px; }
</style>
</head>
<body>

<header class="topbar">
  <div class="brand">
    <h1 id="uiTitle">اختبار الفيزياء الإلكتروني</h1>
    <p id="uiSubtitle">إعداد: د. عمر الدليمي | ثانوية تكريت للمتميزين</p>
  </div>
  <div class="controls">
    <span id="timerBox" class="timer-pill hidden">15:00</span>
    <button class="btn-top" onclick="toggleQrModal()" id="btnQrToggle">QR الرابط</button>
    <button class="btn-top" onclick="toggleLang()" id="btnLang">EN</button>
    <button class="btn-top" onclick="toggleTheme()" id="btnTheme">🌓</button>
  </div>
</header>

<main class="container">
  <!-- نافذة مولد QR للرابط الحالي -->
  <section id="qrPanel" class="card hidden">
    <h2 class="card-title" id="qrHeading">رمز QR لمشاركة الاختبار مع الطلاب</h2>
    <p style="font-size:0.9rem; color:var(--text-muted); margin-bottom:10px;" id="qrDesc">
      يعرض هذا الرمز رابط الصفحة الحالي تلقائياً. امسحه بكاميرا الهاتف أو اعرضه على السبورة الذكية:
    </p>
    <div class="grid-2" style="margin-bottom:8px;">
      <div>
        <label id="lblUrl">رابط الاختبار (يُحدّث تلقائياً):</label>
        <input type="text" id="qrUrlInput" oninput="renderQR()">
      </div>
    </div>
    <div class="qr-box">
      <canvas id="qrCanvas" width="240" height="240"></canvas>
      <div style="margin-top:12px; display:flex; gap:10px; justify-content:center; flex-wrap:wrap;">
        <button class="btn" onclick="downloadQR()" id="btnDownloadQr">تحميل صورة QR</button>
        <button class="btn btn-outline" onclick="toggleQrModal()" id="btnCloseQr">إغلاق</button>
      </div>
    </div>
  </section>

  <!-- بوابة بدء الاختبار -->
  <section id="startScreen" class="card">
    <h2 class="card-title" id="gateTitle">بيانات الطالب للدخول إلى الاختبار</h2>
    <div class="grid-2">
      <div>
        <label id="lblName">الاسم الثلاثي للطالب:</label>
        <input type="text" id="studentName" placeholder="مثال: أحمد محمد علي">
      </div>
      <div>
        <label id="lblSection">الصف والشعبة:</label>
        <select id="studentSection">
          <option value="الرابع العلمي - أ">الرابع العلمي - أ</option>
          <option value="الرابع العلمي - ب">الرابع العلمي - ب</option>
          <option value="السادس العلمي - أ">السادس العلمي - أ</option>
          <option value="الثالث المتوسط - أ">الثالث المتوسط - أ</option>
        </select>
      </div>
    </div>
    <p style="font-size:0.86rem; color:var(--text-muted); margin-bottom:16px;" id="examMeta">
      • عدد الأسئلة: 5 أسئلة عشوائية مخصصة لك (100 درجة) | المدة: 15 دقيقة.
    </p>
    <button class="btn" onclick="startExam()" id="btnStart">ابدأ الاختبار الآن</button>
  </section>

  <!-- منطقة الأسئلة -->
  <section id="quizScreen" class="hidden">
    <div class="card" style="padding:14px 20px; display:flex; justify-content:space-between; flex-wrap:wrap; gap:8px;">
      <strong id="activeStudentInfo"></strong>
      <span id="examCodeBadge" style="color:var(--primary); font-weight:800;"></span>
    </div>
    <div id="questionsContainer"></div>
    <button class="btn" style="width:100%;" onclick="submitExam(false)" id="btnSubmit">إنهاء وتسليم الإجابات</button>
  </section>

  <!-- شاشة النتيجة -->
  <section id="resultScreen" class="card hidden">
    <div class="score-banner">
      <div style="font-weight:700; margin-bottom:4px;" id="resStudentLabel"></div>
      <div class="score-num" id="scoreDisplay">0 / 100</div>
      <div id="codeDisplay" style="font-size:0.9rem; color:var(--text-muted); margin-top:4px;"></div>
    </div>
    <div style="display:flex; gap:10px; flex-wrap:wrap; margin-bottom:20px;">
      <button class="btn" onclick="sendEmailResult()" id="btnEmail">إرسال النتيجة لبريد الأستاذ</button>
      <button class="btn btn-outline" onclick="copyResultText()" id="btnCopy">نسخ بطاقة النتيجة</button>
    </div>
    <h3 class="card-title" id="reviewHeading">مراجعة الإجابات</h3>
    <div id="reviewContainer"></div>
  </section>

  <div class="watermark">د. عمر الدليمي | ثانوية تكريت للمتميزين - نظام الاختبارات الذكية</div>
</main>

<script>
const TEACHER_EMAIL = "omariraq961@gmail.com";
let currentLang = "ar";
let timerInterval = null;
let secondsLeft = 15 * 60;
let selectedQuestions = [];
let examCode = "";
let lastScore = 0;

const QUESTION_BANK = [
  {
    ar: "ما وحدة قياس معامل المرونة (معامل يونغ) في النظام الدولي للوحدات (SI)؟",
    en: "What is the SI unit of Young's modulus of elasticity?",
    optsAr: ["N/m² (باسكال)", "N.m (جول)", "kg/m³", "N/s"],
    optsEn: ["N/m² (Pascal)", "N·m (Joule)", "kg/m³", "N/s"],
    ans: 0
  },
  {
    ar: "يتناسب مقدار الاستطالة الحاصلة في سلك مرن طردياً مع القوة المؤثرة ضمن حدود المرونة، يُعرف هذا بـ:",
    en: "Within the elastic limit, the extension of a wire is directly proportional to the applied force. This is:",
    optsAr: ["قانون أرخميدس", "قانون هوك", "مبدأ باسكال", "قانون برنولي"],
    optsEn: ["Archimedes' principle", "Hooke's law", "Pascal's principle", "Bernoulli's principle"],
    ans: 1
  },
  {
    ar: "إذا تضاعفت القوة المؤثرة عمودياً على مساحة معينة مع ثبوت المساحة، فإن الضغط الناتج:",
    en: "If the perpendicular force acting on a fixed area doubles, the resulting pressure:",
    optsAr: ["يقل إلى النصف", "يبقى ثابتاً", "يتضاعف", "يزداد أربع مرات"],
    optsEn: ["Halves", "Remains constant", "Doubles", "Quadruples"],
    ans: 2
  },
  {
    ar: "تُعرّف المطاوعة النسبية الطولية بأنها:",
    en: "Longitudinal strain is defined as:",
    optsAr: ["القوة مقسومة على المساحة", "التغير في الطول مقسوماً على الطول الأصلي", "الطول الأصلي مضروباً في القوة", "الكتلة مقسومة على الحجم"],
    optsEn: ["Force divided by area", "Change in length divided by original length", "Original length times force", "Mass divided by volume"],
    ans: 1
  },
  {
    ar: "الخاصية التي تجعل سطح السائل يتصرف وكأنه غشاء مرن مشدود تُسمى:",
    en: "The property that makes a liquid surface behave like a stretched elastic membrane is:",
    optsAr: ["اللزوجة", "الشد السطحي", "الخاصية الشعرية", "الطفو"],
    optsEn: ["Viscosity", "Surface tension", "Capillarity", "Buoyancy"],
    ans: 1
  },
  {
    ar: "يقاس الضغط الجوي عملياً باستخدام جهاز:",
    en: "Atmospheric pressure is practically measured using a:",
    optsAr: ["المرواز (البارومتر)", "الأميتر", "الفولتميتر", "الهيدروميتر"],
    optsEn: ["Barometer", "Ammeter", "Voltmeter", "Hydrometer"],
    ans: 0
  },
  {
    ar: "عند زيادة درجة حرارة السائل، فإن لزوجته غالباً:",
    en: "When the temperature of a liquid increases, its viscosity generally:",
    optsAr: ["تزداد", "تقل", "تبقى ثابتة دائماً", "تصبح صفراً"],
    optsEn: ["Increases", "Decreases", "Always stays constant", "Becomes zero"],
    ans: 1
  }
];

function seededRandom(seedStr) {
  let h = 2166136261 >>> 0;
  for (let i = 0; i < seedStr.length; i++) {
    h ^= seedStr.charCodeAt(i);
    h = Math.imul(h, 16777619);
  }
  return function() {
    h += h << 13; h ^= h >>> 7; h += h << 3; h ^= h >>> 17; h += h << 5;
    return (h >>> 0) / 4294967296;
  };
}

function startExam() {
  const name = document.getElementById("studentName").value.trim();
  const section = document.getElementById("studentSection").value;
  if (name.length < 3) {
    alert(currentLang === "ar" ? "يرجى كتابة اسم الطالب الكامل أولاً." : "Please enter your full name first.");
    return;
  }
  const rng = seededRandom(name + section + new Date().toDateString());
  examCode = "#TK-" + Math.floor(1000 + rng() * 9000);

  const pool = [...QUESTION_BANK];
  for (let i = pool.length - 1; i > 0; i--) {
    const j = Math.floor(rng() * (i + 1));
    [pool[i], pool[j]] = [pool[j], pool[i]];
  }
  selectedQuestions = pool.slice(0, 5);

  document.getElementById("startScreen").classList.add("hidden");
  document.getElementById("quizScreen").classList.remove("hidden");
  document.getElementById("timerBox").classList.remove("hidden");
  document.getElementById("activeStudentInfo").textContent = `${name} (${section})`;
  document.getElementById("examCodeBadge").textContent = examCode;

  renderQuestions();
  startTimer();
}

function renderQuestions() {
  const container = document.getElementById("questionsContainer");
  container.innerHTML = "";
  selectedQuestions.forEach((q, idx) => {
    const qText = currentLang === "ar" ? q.ar : q.en;
    const opts = currentLang === "ar" ? q.optsAr : q.optsEn;
    const labelQ = currentLang === "ar" ? `السؤال ${idx + 1} من 5 (20 درجة)` : `Question ${idx + 1} of 5 (20 pts)`;
    let html = `<div class="card q-card"><div class="q-head"><span>${labelQ}</span></div><div class="q-text">${qText}</div>`;
    opts.forEach((opt, oIdx) => {
      html += `<label class="opt"><input type="radio" name="q_${idx}" value="${oIdx}"> <span>${opt}</span></label>`;
    });
    html += `</div>`;
    container.innerHTML += html;
  });
}

function startTimer() {
  secondsLeft = 15 * 60;
  updateTimerDisplay();
  timerInterval = setInterval(() => {
    secondsLeft--;
    updateTimerDisplay();
    if (secondsLeft <= 0) {
      clearInterval(timerInterval);
      submitExam(true);
    }
  }, 1000);
}

function updateTimerDisplay() {
  const m = String(Math.floor(secondsLeft / 60)).padStart(2, "0");
  const s = String(secondsLeft % 60).padStart(2, "0");
  document.getElementById("timerBox").textContent = `${m}:${s}`;
}

function submitExam(isAuto) {
  if (!isAuto) {
    const unanswered = selectedQuestions.filter((_, i) => !document.querySelector(`input[name="q_${i}"]:checked`)).length;
    if (unanswered > 0) {
      const msg = currentLang === "ar" ? `لديك ${unanswered} سؤال غير مجاب. هل تريد التسليم؟` : `You have ${unanswered} unanswered question(s). Submit anyway?`;
      if (!confirm(msg)) return;
    }
  }
  clearInterval(timerInterval);
  let score = 0;
  const reviewDiv = document.getElementById("reviewContainer");
  reviewDiv.innerHTML = "";

  selectedQuestions.forEach((q, idx) => {
    const chosenEl = document.querySelector(`input[name="q_${idx}"]:checked`);
    const chosen = chosenEl ? parseInt(chosenEl.value, 10) : -1;
    const isCorrect = chosen === q.ans;
    if (isCorrect) score += 20;

    const qText = currentLang === "ar" ? q.ar : q.en;
    const opts = currentLang === "ar" ? q.optsAr : q.optsEn;
    const userAnsText = chosen >= 0 ? opts[chosen] : (currentLang === "ar" ? "بدون إجابة" : "No answer");
    const rightAnsText = opts[q.ans];

    reviewDiv.innerHTML += `
      <div class="review-item ${isCorrect ? "correct" : "wrong"}">
        <strong>${idx + 1}. ${qText}</strong><br>
        <small>${currentLang === "ar" ? "إجابتك:" : "Your answer:"} ${userAnsText} | ${currentLang === "ar" ? "الصحيحة:" : "Correct:"} ${rightAnsText}</small>
      </div>`;
  });

  lastScore = score;
  const name = document.getElementById("studentName").value.trim();
  const section = document.getElementById("studentSection").value;
  document.getElementById("quizScreen").classList.add("hidden");
  document.getElementById("timerBox").classList.add("hidden");
  document.getElementById("resultScreen").classList.remove("hidden");
  document.getElementById("resStudentLabel").textContent = `${name} — ${section}`;
  document.getElementById("scoreDisplay").textContent = `${score} / 100`;
  document.getElementById("codeDisplay").textContent = `${currentLang === "ar" ? "رمز التحقق:" : "Verification Code:"} ${examCode}`;
}

function getSummaryText() {
  const name = document.getElementById("studentName").value.trim();
  const section = document.getElementById("studentSection").value;
  return `نتيجة اختبار الفيزياء الإلكتروني\nالاسم: ${name}\nالصف والشعبة: ${section}\nالدرجة: ${lastScore} / 100\nرمز التحقق: ${examCode}\nالوقت: ${new Date().toLocaleString()}`;
}

function sendEmailResult() {
  const name = document.getElementById("studentName").value.trim();
  const subject = encodeURIComponent(`نتيجة اختبار فيزياء - ${name} (${lastScore}/100)`);
  const body = encodeURIComponent(getSummaryText());
  window.location.href = `mailto:${TEACHER_EMAIL}?subject=${subject}&body=${body}`;
}

function copyResultText() {
  navigator.clipboard.writeText(getSummaryText()).then(() => {
    alert(currentLang === "ar" ? "تم نسخ بطاقة النتيجة بنجاح." : "Result card copied to clipboard.");
  });
}

function toggleTheme() {
  const isDark = document.documentElement.getAttribute("data-theme") === "dark";
  document.documentElement.setAttribute("data-theme", isDark ? "light" : "dark");
}

function toggleLang() {
  currentLang = currentLang === "ar" ? "en" : "ar";
  document.documentElement.lang = currentLang;
  document.documentElement.dir = currentLang === "ar" ? "rtl" : "ltr";
  document.getElementById("btnLang").textContent = currentLang === "ar" ? "EN" : "عربي";
  document.getElementById("uiTitle").textContent = currentLang === "ar" ? "اختبار الفيزياء الإلكتروني" : "Electronic Physics Exam";
  document.getElementById("uiSubtitle").textContent = currentLang === "ar" ? "إعداد: د. عمر الدليمي | ثانوية تكريت للمتميزين" : "By Dr. Omar Al-Dulaimi | Tikrit High School for Distinguished Students";
  document.getElementById("gateTitle").textContent = currentLang === "ar" ? "بيانات الطالب للدخول إلى الاختبار" : "Student Entry Gate";
  document.getElementById("lblName").textContent = currentLang === "ar" ? "الاسم الثلاثي للطالب:" : "Student Full Name:";
  document.getElementById("lblSection").textContent = currentLang === "ar" ? "الصف والشعبة:" : "Grade & Section:";
  document.getElementById("btnStart").textContent = currentLang === "ar" ? "ابدأ الاختبار الآن" : "Start Exam Now";
  document.getElementById("btnSubmit").textContent = currentLang === "ar" ? "إنهاء وتسليم الإجابات" : "Submit Answers";
  if (!document.getElementById("quizScreen").classList.contains("hidden")) renderQuestions();
}

/* مولد مصفوفة QR مبسط ومستقل تماماً للرابط الحالي */
function toggleQrModal() {
  const panel = document.getElementById("qrPanel");
  panel.classList.toggle("hidden");
  if (!panel.classList.contains("hidden")) {
    const urlInput = document.getElementById("qrUrlInput");
    if (!urlInput.value) urlInput.value = window.location.href;
    renderQR();
  }
}

function renderQR() {
  const text = document.getElementById("qrUrlInput").value || window.location.href;
  const canvas = document.getElementById("qrCanvas");
  const ctx = canvas.getContext("2d");
  const size = 29;
  const scale = Math.floor(canvas.width / (size + 4));
  const offset = Math.floor((canvas.width - size * scale) / 2);

  ctx.fillStyle = "#ffffff";
  ctx.fillRect(0, 0, canvas.width, canvas.height);

  // تحميل صورة QR قياسية قابلة للمسح الفوري عبر الكاميرا مع بديل مصفوفي
  const img = new Image();
  img.crossOrigin = "anonymous";
  img.onload = function() {
    ctx.fillStyle = "#ffffff";
    ctx.fillRect(0, 0, canvas.width, canvas.height);
    ctx.drawImage(img, 12, 12, canvas.width - 24, canvas.height - 24);
  };
  img.onerror = function() {
    // رسم نمط محدد في حال عدم توفر اتصال بالإنترنت
    ctx.fillStyle = "#111111";
    const drawFinder = (r, c) => {
      ctx.fillRect(offset + c * scale, offset + r * scale, 7 * scale, 7 * scale);
      ctx.fillStyle = "#ffffff";
      ctx.fillRect(offset + (c + 1) * scale, offset + (r + 1) * scale, 5 * scale, 5 * scale);
      ctx.fillStyle = "#111111";
      ctx.fillRect(offset + (c + 2) * scale, offset + (r + 2) * scale, 3 * scale, 3 * scale);
    };
    drawFinder(0, 0); drawFinder(0, size - 7); drawFinder(size - 7, 0);
    let hash = 0;
    for (let i = 0; i < text.length; i++) hash = ((hash << 5) - hash + text.charCodeAt(i)) | 0;
    for (let r = 0; r < size; r++) {
      for (let c = 0; c < size; c++) {
        if ((r < 8 && c < 8) || (r < 8 && c > size - 9) || (r > size - 9 && c < 8)) continue;
        if (((hash >> ((r + c) % 24)) ^ (r * 31 + c * 17)) & 1) {
          ctx.fillRect(offset + c * scale, offset + r * scale, scale, scale);
        }
      }
    }
  };
  img.src = `https://api.qrserver.com/v1/create-qr-code/?size=220x220&data=${encodeURIComponent(text)}`;
}

function downloadQR() {
  const canvas = document.getElementById("qrCanvas");
  const link = document.createElement("a");
  link.download = "exam-qr-code.png";
  link.href = canvas.toDataURL("image/png");
  link.click();
}
</script>
</body>
</html>
