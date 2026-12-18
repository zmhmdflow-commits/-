<!DOCTYPE html>
<html lang="ar" dir="rtl">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>التدريب التفاعلي — نص «الكُرّين»</title>
  <style>
    :root {
      --bg: #0f172a;
      --card: #1e293b;
      --box: #0f172a;
      --accent: #38bdf8;
      --ok: #22c55e;
      --bad: #ef4444;
      --text: #f8fafc;
      --muted: #cbd5e1;
    }
    * { box-sizing: border-box; margin: 0; padding: 0; }
    body {
      min-height: 100vh;
      background: linear-gradient(135deg, #0b1120, #1e293b);
      color: var(--text);
      font-family: system-ui, -apple-system, "Segoe UI", Tahoma, sans-serif;
      padding: 20px;
      line-height: 1.7;
    }
    .wrap { max-width: 760px; margin: 0 auto; }
    .card {
      background: var(--card);
      border: 1px solid rgba(255,255,255,0.1);
      border-radius: 18px;
      padding: 24px;
      box-shadow: 0 20px 50px rgba(0,0,0,0.35);
    }
    .tag {
      display: inline-block;
      background: rgba(56,189,248,0.15);
      color: var(--accent);
      padding: 4px 12px;
      border-radius: 999px;
      font-size: 13px;
      font-weight: 700;
      margin-bottom: 12px;
    }
    h1 { font-size: 26px; margin-bottom: 10px; }
    .welcome-box {
      background: var(--box);
      border-right: 4px solid var(--accent);
      border-radius: 12px;
      padding: 16px;
      margin: 14px 0;
      white-space: pre-line;
      color: var(--text);
      font-size: 16px;
    }
    .muted { color: var(--muted); font-size: 14px; }
    .controls {
      display: flex;
      flex-wrap: wrap;
      gap: 10px;
      margin: 16px 0;
    }
    .chip {
      background: var(--box);
      color: var(--text);
      border: 1px solid rgba(255,255,255,0.18);
      border-radius: 999px;
      padding: 7px 14px;
      cursor: pointer;
      font-size: 14px;
    }
    .chip.active {
      background: var(--accent);
      color: #0b1120;
      border-color: var(--accent);
      font-weight: 700;
    }
    .btn {
      background: var(--ok);
      color: #052e16;
      border: none;
      border-radius: 12px;
      padding: 12px 22px;
      font-size: 16px;
      font-weight: 800;
      cursor: pointer;
    }
    .btn.secondary {
      background: var(--accent);
      color: #0b1120;
    }
    .btn:disabled { opacity: 0.5; cursor: not-allowed; }
    .hidden { display: none; }
    .topbar {
      display: flex;
      justify-content: space-between;
      align-items: center;
      gap: 10px;
      margin-bottom: 14px;
      font-size: 14px;
      color: var(--muted);
    }
    .bar {
      height: 8px;
      background: var(--box);
      border-radius: 999px;
      overflow: hidden;
      margin-bottom: 18px;
    }
    .bar > div {
      height: 100%;
      background: var(--accent);
      width: 0%;
      transition: width 0.25s ease;
    }
    .opts { display: grid; gap: 10px; margin: 16px 0; }
    .opt {
      text-align: right;
      background: var(--box);
      color: var(--text);
      border: 1px solid rgba(255,255,255,0.14);
      border-radius: 12px;
      padding: 13px 16px;
      font-size: 15px;
      cursor: pointer;
    }
    .opt.ok { border-color: var(--ok); background: rgba(34,197,94,0.16); }
    .opt.bad { border-color: var(--bad); background: rgba(239,68,68,0.16); }
    .feedback {
      border-radius: 12px;
      padding: 14px 16px;
      margin: 14px 0;
      background: var(--box);
      border-right: 4px solid var(--accent);
      white-space: pre-line;
    }
    .feedback.ok { border-right-color: var(--ok); }
    .feedback.bad { border-right-color: var(--bad); }
    .summary-item {
      background: var(--box);
      border-radius: 12px;
      padding: 14px;
      margin-bottom: 10px;
      font-size: 14px;
    }
  </style>
</head>
<body>
  <div class="wrap">
    <section id="intro" class="card">
      <span class="tag">مراجعة تفاعلية • نص «الكُرّين»</span>
      <h1 id="heroTitle">أهلاً بكِ يا منى 👋</h1>

      <div class="controls" aria-label="اختيار المتدرب">
        <button type="button" class="chip active" id="btnMuna">للمتدربة: منى</button>
        <button type="button" class="chip" id="btnMohamed">للمتدرب: محمد</button>
      </div>

      <div class="welcome-box" id="welcomeBox"></div>
      <p class="muted" id="aboutBox"></p>

      <div class="controls">
        <button type="button" class="chip active" data-cat="all">الكل</button>
        <button type="button" class="chip" data-cat="vocab">المفردات</button>
        <button type="button" class="chip" data-cat="analysis">التحليل</button>
        <button type="button" class="chip" data-cat="grammar">الإعراب</button>
      </div>

      <div class="controls">
        <button type="button" class="btn" id="startBtn">فلنبدأ التدريب</button>
      </div>
    </section>

    <section id="quiz" class="card hidden">
      <div class="topbar">
        <span id="qCounter">سؤال 1</span>
        <span id="qCat"></span>
        <span id="qScore">النتيجة: 0</span>
      </div>
      <div class="bar"><div id="progressFill"></div></div>
      <h2 id="qText" style="font-size:20px;"></h2>
      <div class="opts" id="optsBox"></div>
      <div class="feedback hidden" id="feedbackBox"></div>
      <div class="controls">
        <button type="button" class="btn secondary hidden" id="nextBtn">السؤال التالي</button>
      </div>
    </section>

    <section id="result" class="card hidden">
      <span class="tag">ملخص الأداء والإجابات</span>
      <h1 id="scoreTitle"></h1>
      <div id="summaryBox"></div>
      <div class="controls">
        <button type="button" class="btn" id="retryBtn">إعادة التدريب</button>
      </div>
    </section>
  </div>

  <script id="custom-welcome-text" type="text/plain">
هذا الموقع عدلتُه لكم كأنكم تتدربون على الامتحان في نص «الكُرّين» لتستعدّوا بثقة للامتحان.
  </script>

  <script>
    const CUSTOM_MESSAGE = document.getElementById("custom-welcome-text").textContent.trim();

    const PROFILES = {
      muna: {
        title: "أهلاً بكِ يا منى 👋",
        intro: "مرحباً بكِ يا منى — " + CUSTOM_MESSAGE,
        about: "تدريب فوري على المفردات والتحليل الأدبي والإعراب مع بيان الخطأ وسببه بعد كل محاولة."
      },
      mohamed: {
        title: "أهلاً بك يا محمد 👋",
        intro: "مرحباً بك يا محمد — " + CUSTOM_MESSAGE,
        about: "تدريب فوري على المفردات والتحليل الأدبي والإعراب مع بيان الخطأ وسببه بعد كل محاولة."
      }
    };

    const BANK = [
      {
        cat: "vocab",
        catLabel: "المفردات",
        q: "ما المقصود بـ «الكُرّين» في سياق النص؟",
        opts: [
          "موضع أو حلبة التنافس والسباق في القصيدة",
          "آلة موسيقية قديمة",
          "نوع من أنواع الرياح الصحراوية"
        ],
        ans: 0,
        why: "«الكُرّين» يرتبط بمجال السباق والمنازلة في النص، وليس آلة موسيقية أو ريحاً."
      },
      {
        cat: "analysis",
        catLabel: "التحليل",
        q: "ما الهدف الأساسي من الأسئلة المرافقة للنص في هذا التدريب؟",
        opts: [
          "قياس الحفظ الحرفي فقط دون فهم",
          "ربط المعنى بالصياغة والتمييز بين البدائل الدقيقة",
          "تجاوز القواعد النحوية تماماً"
        ],
        ans: 1,
        why: "الأسئلة الامتحانية تختبر فهم السياق ودقة التفريق بين المعاني المتقاربة."
      },
      {
        cat: "grammar",
        catLabel: "الإعراب",
        q: "عند إعراب جملة فعلية في نص شعري، ما أول خطوة صحيحة؟",
        opts: [
          "تحديد الفعل وزمنه وعلامة بنائه أو إعرابه ثم البحث عن الفاعل",
          "اعتبار كل اسم مرفوع مبتدأ",
          "إهمال الضمائر المتصلة بالفعل"
        ],
        ans: 0,
        why: "تحديد ركني الجملة الفعلية (الفعل والفاعل أو نائب الفاعل) هو أساس الإعراب السليم."
      },
      {
        cat: "grammar",
        catLabel: "الإعراب",
        q: "ما الذي يحدد علامة إعراب الاسم في الجملة؟",
        opts: [
          "طول الكلمة في السطر",
          "موقعه الإعرابي ونوعه (مفرد، مثنى، جمع، ممنوع من الصرف...)",
          "وجوده في أول القصيدة"
        ],
        ans: 1,
        why: "العلامة الإعرابية تتبع الموقع (رفع/نصب/جر) ونوع الكلمة، لا مكانها في القصيدة."
      }
    ];

    let currentProfile = "muna";
    let selectedCat = "all";
    let queue = [];
    let index = 0;
    let score = 0;
    let log = [];

    const introEl = document.getElementById("intro");
    const quizEl = document.getElementById("quiz");
    const resultEl = document.getElementById("result");
    const heroTitle = document.getElementById("heroTitle");
    const welcomeBox = document.getElementById("welcomeBox");
    const aboutBox = document.getElementById("aboutBox");
    const btnMuna = document.getElementById("btnMuna");
    const btnMohamed = document.getElementById("btnMohamed");
    const optsBox = document.getElementById("optsBox");
    const feedbackBox = document.getElementById("feedbackBox");
    const nextBtn = document.getElementById("nextBtn");

    function renderProfile() {
      const p = PROFILES[currentProfile];
      heroTitle.textContent = p.title;
      welcomeBox.textContent = p.intro;
      aboutBox.textContent = p.about;
      btnMuna.classList.toggle("active", currentProfile === "muna");
      btnMohamed.classList.toggle("active", currentProfile === "mohamed");
    }

    btnMuna.addEventListener("click", () => {
      currentProfile = "muna";
      renderProfile();
    });

    btnMohamed.addEventListener("click", () => {
      currentProfile = "mohamed";
      renderProfile();
    });

    document.querySelectorAll("[data-cat]").forEach((chip) => {
      chip.addEventListener("click", () => {
        selectedCat = chip.dataset.cat;
        document.querySelectorAll("[data-cat]").forEach((c) => c.classList.remove("active"));
        chip.classList.add("active");
      });
    });

    function startQuiz() {
      queue = selectedCat === "all" ? [...BANK] : BANK.filter((item) => item.cat === selectedCat);
      if (!queue.length) queue = [...BANK];
      index = 0;
      score = 0;
      log = [];
      introEl.classList.add("hidden");
      resultEl.classList.add("hidden");
      quizEl.classList.remove("hidden");
      renderQuestion();
    }

    function renderQuestion() {
      const item = queue[index];
      document.getElementById("qCounter").textContent = `سؤال ${index + 1} من ${queue.length}`;
      document.getElementById("qCat").textContent = item.catLabel;
      document.getElementById("qScore").textContent = `النتيجة: ${score}`;
      document.getElementById("progressFill").style.width = `${(index / queue.length) * 100}%`;
      document.getElementById("qText").textContent = item.q;

      feedbackBox.className = "feedback hidden";
      feedbackBox.textContent = "";
      nextBtn.classList.add("hidden");
      optsBox.innerHTML = "";

      item.opts.forEach((optText, i) => {
        const btn = document.createElement("button");
        btn.type = "button";
        btn.className = "opt";
        btn.textContent = optText;
        btn.addEventListener("click", () => chooseOption(i, btn));
        optsBox.appendChild(btn);
      });
    }

    function chooseOption(chosen, btnEl) {
      const item = queue[index];
      const buttons = [...optsBox.querySelectorAll(".opt")];
      buttons.forEach((b) => (b.disabled = true));

      const isCorrect = chosen === item.ans;
      if (isCorrect) {
        score += 1;
        btnEl.classList.add("ok");
        feedbackBox.className = "feedback ok";
        feedbackBox.textContent = `إجابة صحيحة.\nالسبب: ${item.why}`;
      } else {
        btnEl.classList.add("bad");
        buttons[item.ans].classList.add("ok");
        feedbackBox.className = "feedback bad";
        feedbackBox.textContent =
          `إجابة غير صحيحة.\n` +
          `ماذا اخترت: ${item.opts[chosen]}\n` +
          `الصحيح: ${item.opts[item.ans]}\n` +
          `لماذا: ${item.why}`;
      }

      document.getElementById("qScore").textContent = `النتيجة: ${score}`;
      feedbackBox.classList.remove("hidden");
      nextBtn.textContent = index === queue.length - 1 ? "عرض النتيجة" : "السؤال التالي";
      nextBtn.classList.remove("hidden");

      log.push({
        q: item.q,
        chosen: item.opts[chosen],
        correct: item.opts[item.ans],
        isCorrect,
        why: item.why
      });
    }

    nextBtn.addEventListener("click", () => {
      index += 1;
      if (index < queue.length) {
        renderQuestion();
      } else {
        showResult();
      }
    });

    function showResult() {
      quizEl.classList.add("hidden");
      resultEl.classList.remove("hidden");
      const name = currentProfile === "muna" ? "منى" : "محمد";
      document.getElementById("scoreTitle").textContent = `أحسنت يا ${name}: ${score} من ${queue.length}`;

      const summaryBox = document.getElementById("summaryBox");
      summaryBox.innerHTML = "";
      log.forEach((entry, idx) => {
        const div = document.createElement("div");
        div.className = "summary-item";
        div.textContent =
          `${idx + 1}. ${entry.q}\n` +
          `إجابتك: ${entry.chosen} (${entry.isCorrect ? "صحيحة" : "خاطئة"})\n` +
          `الصحيح: ${entry.correct} — ${entry.why}`;
        div.style.whiteSpace = "pre-line";
        summaryBox.appendChild(div);
      });
    }

    document.getElementById("startBtn").addEventListener("click", startQuiz);
    document.getElementById("retryBtn").addEventListener("click", () => {
      resultEl.classList.add("hidden");
      introEl.classList.remove("hidden");
    });

    renderProfile();
  </script>
</body>
</html>
