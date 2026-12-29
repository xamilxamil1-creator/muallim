<!DOCTYPE html>
<html lang="ug" dir="rtl">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>معلّم | Muallim</title>
  <style>
    :root {
      --bg: #f4f7fb;
      --card: #ffffff;
      --primary: #0f766e;
      --primary-dark: #115e59;
      --accent: #d97706;
      --text: #0f172a;
      --muted: #475569;
      --border: #e2e8f0;
      --shadow: 0 10px 30px rgba(15, 23, 42, 0.08);
    }

    * { box-sizing: border-box; margin: 0; padding: 0; }

    body { font-family: "Segoe UI", Tahoma, Arial, sans-serif; background: var(--bg); color: var(--text); line-height: 1.65; padding: 20px 14px 48px; }

    .container { max-width: 920px; margin: 0 auto; }

    header { background: linear-gradient(135deg, var(--primary), var(--primary-dark)); color: #fff; border-radius: 20px; padding: 28px 24px; box-shadow: var(--shadow); margin-bottom: 20px; }

    .top-bar { display: flex; flex-wrap: wrap; justify-content: space-between; align-items: center; gap: 12px; margin-bottom: 14px; }

    .brand { font-size: 1.8rem; font-weight: 800; letter-spacing: 0.5px; }

    .lang-switcher { display: flex; gap: 8px; flex-wrap: wrap; }

    .lang-btn { border: 1px solid rgba(255, 255, 255, 0.45); background: rgba(255, 255, 255, 0.14); color: #fff; padding: 7px 14px; border-radius: 999px; cursor: pointer; font-size: 0.92rem; font-weight: 600; transition: all 0.2s ease; }
    .lang-btn:hover { background: rgba(255, 255, 255, 0.26); }
    .lang-btn.active { background: #fff; color: var(--primary-dark); border-color: #fff; }

    .hero-title { font-size: 1.35rem; font-weight: 700; margin-bottom: 6px; }
    .hero-subtitle { opacity: 0.94; font-size: 1rem; }

    .grid { display: grid; grid-template-columns: repeat(auto-fit, minmax(250px, 1fr)); gap: 16px; margin-bottom: 20px; }

    .card { background: var(--card); border: 1px solid var(--border); border-radius: 18px; padding: 20px; box-shadow: var(--shadow); }
    .card h2 { font-size: 1.15rem; color: var(--primary-dark); margin-bottom: 8px; }
    .card p { color: var(--muted); font-size: 0.96rem; }

    .badge { display: inline-block; margin-top: 12px; background: #fef3c7; color: #92400e; font-size: 0.82rem; font-weight: 700; padding: 4px 10px; border-radius: 999px; }

    .status-box { background: #ecfdf5; border: 1px solid #a7f3d0; color: #065f46; border-radius: 16px; padding: 16px 20px; font-size: 0.95rem; margin-bottom: 20px; }

    .speak-btn { background: var(--primary); color: white; border: none; border-radius: 50%; width: 40px; height: 40px; cursor: pointer; font-size: 1.2rem; display: inline-flex; align-items: center; justify-content: center; margin-left: 10px; transition: background 0.2s; vertical-align: middle; }
    .speak-btn:hover { background: var(--primary-dark); }

    /* دەرس كۆزنىكى (Popup) ئۇسلۇبى */
    .modal { display: none; position: fixed; z-index: 1000; left: 0; top: 0; width: 100%; height: 100%; overflow: auto; background-color: rgba(0,0,0,0.5); backdrop-filter: blur(4px); }
    .modal-content { background-color: var(--card); margin: 15% auto; padding: 24px; border: 1px solid var(--border); width: 90%; max-width: 600px; border-radius: 20px; box-shadow: var(--shadow); animation: slideDown 0.3s ease-out; }
    @keyframes slideDown { from {transform: translateY(-50px); opacity: 0;} to {transform: translateY(0); opacity: 1;} }
    .close-modal { color: var(--muted); float: left; font-size: 28px; font-weight: bold; cursor: pointer; margin-top: -10px; }
    .close-modal:hover, .close-modal:focus { color: var(--text); text-decoration: none; cursor: pointer; }
    .phrase-item { background: var(--bg); border-radius: 12px; padding: 16px; margin-bottom: 12px; border-right: 4px solid var(--accent); }

    /* دەرس تىزىملىكىدىكى ھالەت بەلگىلىرى */
    .lesson-card { display: flex; align-items: center; gap: 10px; background: #f8fafc; border-radius: 10px; padding: 10px; margin-bottom: 8px; border: 1px solid var(--border); transition: all 0.3s; }
    .lesson-card.completed { border-right: 4px solid var(--primary); background: #f0fdf4; }
    .status-icon { width: 36px; height: 36px; border-radius: 50%; display: flex; align-items: center; justify-content: center; font-weight: bold; transition: all 0.3s; }
    .lesson-card:not(.completed) .status-icon { background: var(--accent); color: white; }
    .lesson-card.completed .status-icon { background: var(--primary); color: white; }
  </style>
</head>
<body>
  <div class="container">
    <header>
      <div class="top-bar">
        <div class="brand">معلّم | Muallim</div>
        <div class="lang-switcher" aria-label="Language selector">
          <button class="lang-btn active" onclick="setLang('ug')" id="btn-ug">ئۇيغۇرچە</button>
          <button class="lang-btn" onclick="setLang('ar')" id="btn-ar">العربية</button>
          <button class="lang-btn" onclick="setLang('en')" id="btn-en">English</button>
        </div>
      </div>
      <div class="hero-title" id="hero-title">ئۇيغۇرلار ئۈچۈن ئەرەبچە ۋە ئىنگلىزچە ئۆگىنىش سۇپىسى</div>
      <div class="hero-subtitle" id="hero-subtitle">سۆزلۈك يادلاش، تەلەپپۇز مەشىقى ۋە دەرسلەر بىر يەردە — باسقۇچمۇباسقۇچ تەرەققىي قىلدۇرۇلماقتا.</div>
    </header>

    <div class="status-box" id="status-box">
      6-قەدەم، 2-قىسىم: ئۆگىنىش نەتىجىسىنى ساقلاش قوشۇلدى. دەرسنى تاماملاپ بېقىڭ.
    </div>

    <div class="grid">
      <div class="card">
        <h2 id="c1-title">سۆزلۈك ئۆگىنىش</h2>
        <div style="background: var(--bg); border-radius: 12px; padding: 16px; margin-top: 10px;">
          <div style="display: flex; align-items: center; justify-content: space-between; margin-bottom: 12px;">
            <span style="font-size: 1.1rem; font-weight: 600; color: var(--text);" id="word-ug">ئالما</span>
            <button class="speak-btn" onclick="playWord('apple')" aria-label="تەلەپپۇزنى ئاڭلاش">🔊</button>
          </div>
          <div style="font-size: 0.95rem; color: var(--muted); border-top: 1px solid var(--border); padding-top: 8px;">
            <p><strong id="lang-ar-label">ئەرەبچە:</strong> <span id="word-ar">تُفَّاحَة</span></p>
            <p><strong id="lang-en-label">ئىنگلىزچە:</strong> <span id="word-en">Apple</span></p>
          </div>
        </div>
        <span class="badge" id="c1-badge">داۋاملىق قوشۇلىدۇ...</span>
      </div>

      <div class="card">
        <h2 id="c2-title">دەرسلەر ۋە مەشىقلەر</h2>
        <div style="margin-top: 12px;">
          <!-- يېڭىلانغان دەرس كارتىسى (نەتىجە ھالىتى بىلەن) -->
          <div id="greetings-card" class="lesson-card">
            <div class="status-icon">1</div>
            <div>
              <div style="font-weight: 600; color: var(--text);" id="lesson1-title">باشلانغۇچ سالاملىشىش</div>
              <div style="font-size: 0.9rem; color: var(--muted);" id="lesson1-desc">«ياخشىمۇسىز» قاتارلىق سۆزلەرنى ئۆگىنىش.</div>
            </div>
            <button onclick="openLesson('greetings')" style="margin-right: auto; background: var(--primary); color: white; padding: 6px 12px; border-radius: 20px; border: none; cursor: pointer; font-size: 0.85rem;" id="lesson1-btn">باشلاش</button>
          </div>
        </div>
        <span class="badge" id="c2-badge">داۋاملىق قوشۇلىدۇ...</span>
      </div>
    </div>
  </div>

  <!-- دەرس كۆرسىتىش كۆزنىكى (Popup Modal) -->
  <div id="lessonModal" class="modal">
    <div class="modal-content">
      <span class="close-modal" onclick="closeLesson()">&times;</span>
      <h2 id="modal-title" style="color: var(--primary-dark); margin-bottom: 20px; text-align: center;">دەرس مەزمۇنى</h2>
      <div id="modal-body">
        <!-- بۇ يەرگە JavaScript ئارقىلىق مەزمۇن قوشۇلىدۇ -->
      </div>
      <!-- دەرسنى تاماملاش كۇنۇپكىسى -->
      <div style="margin-top: 24px; text-align: center; border-top: 1px solid var(--border); padding-top: 16px;">
        <button onclick="markLessonCompleted('greetings')" id="complete-btn" style="background: var(--accent); color: white; padding: 10px 20px; border-radius: 20px; border: none; cursor: pointer; font-size: 1rem; font-weight: 600; transition: background 0.3s;">دەرسنى تاماملىدىم ✔️</button>
      </div>
    </div>
  </div>

  <script>
    // تىل تاللاش تېكىستلىرى
    const uiText = {
      ug: { dir: "rtl", lang: "ug", title: "معلّم | Muallim", heroTitle: "ئۇيغۇرلار ئۈچۈن ئەرەبچە ۋە ئىنگلىزچە ئۆگىنىش سۇپىسى", heroSubtitle: "سۆزلۈك يادلاش، تەلەپپۇز مەشىقى ۋە دەرسلەر بىر يەردە — باسقۇچمۇباسقۇچ تەرەققىي قىلدۇرۇلماقتا.", c1Title: "سۆزلۈك ئۆگىنىش", langArLabel: "ئەرەبچە:", langEnLabel: "ئىنگلىزچە:", c1Badge: "داۋاملىق قوشۇلىدۇ...", c2Title: "دەرسلەر ۋە مەشىقلەر", c2Badge: "داۋاملىق قوشۇلىدۇ...", lesson1Title: "باشلانغۇچ سالاملىشىش", lesson1Desc: "«ياخشىمۇسىز» قاتارلىق سۆزلەرنى ئۆگىنىش.", lesson1Btn: "باشلاش", completeBtn: "دەرسنى تاماملىدىم ✔️", status: "6-قەدەم، 2-قىسىم: ئۆگىنىش نەتىجىسىنى ساقلاش قوشۇلدى. دەرسنى تاماملاپ بېقىڭ." },
      ar: { dir: "rtl", lang: "ar", title: "معلّم | Muallim", heroTitle: "منصة تعليم العربية والإنجليزية للناطقين بالأويغورية", heroSubtitle: "حفظ المفردات وتدريب النطق والدروس في مكان واحد — قيد التطوير خطوة بخطوة.", c1Title: "تعلّم المفردات", langArLabel: "اللغة العربية:", langEnLabel: "اللغة الإنجليزية:", c1Badge: "يُضاف المزيد...", c2Title: "الدروس والتمارين", c2Badge: "الخطوات القادمة", lesson1Title: "التحيات الأساسية", lesson1Desc: "تعلّم كلمات مثل \"مرحباً\".", lesson1Btn: "ابدأ", completeBtn: "لقد أتممت الدرس ✔️", status: "اكتملت الخطوة 6، الجزء 2: تم حفظ تقدم التعلّم." },
      en: { dir: "ltr", lang: "en", title: "Muallim | معلّم", heroTitle: "Arabic & English Learning Platform for Uyghur Speakers", heroSubtitle: "Vocabulary memorization, pronunciation practice, and lessons in one place — built step by step.", c1Title: "Vocabulary Learning", langArLabel: "Arabic:", langEnLabel: "English:", c1Badge: "More to come...", c2Title: "Lessons & Practice", c2Badge: "Upcoming Steps", lesson1Title: "Basic Greetings", lesson1Desc: "Learn words like \"Hello\".", lesson1Btn: "Start", completeBtn: "I completed the lesson ✔️", status: "Step 6, Part 2 complete: Learning progress saving added." }
    };

    // تەلەپپۇز ئاۋازىنى قوزغىتىش (سۆزلۈك ئۈچۈن)
    function playWord(word) {
      let textToSpeak = ""; let lang = "";
      if (word === 'apple') { textToSpeak = "Apple"; lang = "en-US"; }
      if (textToSpeak !== "") { speechSynthesis.cancel(); const utterance = new SpeechSynthesisUtterance(textToSpeak); utterance.lang = lang; speechSynthesis.speak(utterance); }
    }

    // --- 6-قەدەم، 2-قىسىم ئۈچۈن يېڭى فۇنكسىيەلەر ---

    // دەرس مەزمۇنلىرى
    const lessonData = {
      greetings: {
        ug: "باشلانغۇچ سالاملىشىش", ar: "التحيات الأساسية", en: "Basic Greetings",
        phrases: [
          { ug: "ياخشىمۇسىز", ar: "مرحبا", en: "Hello" },
          { ug: "ۋەئەلەيكۇم ئەسسالام", ar: "وعليكم السلام", en: "Wa Alaykum As-salam" },
          { ug: "ئەسسالامۇئەلەيكۇم", ar: "السلام عليكم", en: "As-salam Alaykum" },
          { ug: "خەيرى-خوش", ar: "وداعاً", en: "Goodbye" }
        ]
      }
    };

    // تەلەپپۇز فۇنكسىيەسى (دەرس ئىچىدىكى سۆزلەرگە)
    function playText(text) {
      if (!text) return; speechSynthesis.cancel();
      let lang = 'ar-SA'; // ئاساسلىق ئەرەبچە سۆزلەرگە
      if (/^[a-zA-Z\s]+$/.test(text)) { lang = 'en-US'; } // ئەگەر ئىنگلىزچە بولسا
      const utterance = new SpeechSynthesisUtterance(text); utterance.lang = lang; speechSynthesis.speak(utterance);
    }

    // دەرس كۆزنىكىنى ئېچىش
    function openLesson(lessonId) {
      const modal = document.getElementById("lessonModal"); const modalTitle = document.getElementById("modal-title"); const modalBody = document.getElementById("modal-body");
      const data = lessonData[lessonId]; const currentLang = document.documentElement.lang;
      if (!data) return;
      modalTitle.textContent = data[currentLang];
      let phrasesHTML = "";
      data.phrases.forEach(p => {
        let mainText = p[currentLang]; let foreignText = "";
        if (currentLang === 'ug') { foreignText = `ئەرەبچە: ${p.ar} | ئىنگلىزچە: ${p.en}`; }
        else if (currentLang === 'ar') { foreignText = `ئۇيغۇرچە: ${p.ug} | ئىنگلىزچە: ${p.en}`; }
        else if (currentLang === 'en') { foreignText = `ئۇيغۇرچە: ${p.ug} | ئەرەبچە: ${p.ar}`; }
        phrasesHTML += `
          <div class="phrase-item">
            <div style="display: flex; justify-content: space-between; align-items: center;">
              <span style="font-size: 1.1rem; font-weight: 600; color: var(--text);">${mainText}</span>
              <button class="speak-btn" onclick="playText('${mainText.replace(/'/g, "\\'")}')" aria-label="تەلەپپۇزنى ئاڭلاش">🔊</button>
            </div>
            <p style="font-size: 0.95rem; color: var(--muted); margin-top: 4px;">${foreignText}</p>
          </div>
        `;
      });
      modalBody.innerHTML = phrasesHTML;
      
      // ئەگەر دەرس تاماملانغان بولسا، كۇنۇپكىنىڭ رەڭگىنى ئۆزگەرتىش
      const btn = document.getElementById("complete-btn");
      if (isLessonCompleted(lessonId)) {
        btn.textContent = uiText[currentLang].completeBtn;
        btn.style.background = '#065f46'; // توق يېشىل
        btn.disabled = true;
      } else {
        btn.textContent = uiText[currentLang].completeBtn.replace('✔️', ''); // ئىچكى بەلگىنى ئېلىۋېتىش
        btn.style.background = ''; // ئەسلى رەڭ
        btn.disabled = false;
      }
      
      modal.style.display = "block";
    }

    // دەرس كۆزنىكىنى يېپىش
    function closeLesson() { const modal = document.getElementById("lessonModal"); modal.style.display = "none"; speechSynthesis.cancel(); }

    // كۆزنەك سىرتىنى باسقاندا يېپىش
    window.onclick = function(event) { const modal = document.getElementById("lessonModal"); if (event.target == modal) { closeLesson(); } }

    // --- يېڭى قوشۇلغان LocalStorage فۇنكسىيەلىرى ---

    // دەرسنىڭ تاماملانغانلىقىنى تېلېفونغا ساقلاش
    function markLessonCompleted(lessonId) {
      localStorage.setItem(`muallim_lesson_${lessonId}`, 'completed');
      updateLessonCardUI(lessonId);
      closeLesson(); // كۆزنەكنى ئاپتوماتىك يېپىش
    }

    // دەرسنىڭ تاماملىنىش ھالىتىنى تەكشۈرۈش
    function isLessonCompleted(lessonId) {
      return localStorage.getItem(`muallim_lesson_${lessonId}`) === 'completed';
    }

    // دەرس كارتىسىنىڭ كۆرۈنمە يۈزىنى يېڭىلاش (يېشىللاشتۇرۇش)
    function updateLessonCardUI(lessonId) {
      const card = document.getElementById(`${lessonId}-card`);
      if (card && isLessonCompleted(lessonId)) {
        card.classList.add('completed');
      }
    }
    
    // بەت ئېچىلغاندا دەرس ھالەتلىرىنى ئەسلىگە كەلتۈرۈش
    function initializeLessonStates() {
      Object.keys(lessonData).forEach(lessonId => {
        updateLessonCardUI(lessonId);
      });
    }

    // تىل ئالماشتۇرۇش فۇنكسىيەسى (نەتىجە كۇنۇپكىسىنىمۇ ئۆز ئىچىگە ئالىدۇ)
    function setLang(code) {
      const t = uiText[code]; if (!t) return;
      document.documentElement.lang = t.lang; document.documentElement.dir = t.dir; document.title = t.title;
      document.getElementById("hero-title").textContent = t.heroTitle; document.getElementById("hero-subtitle").textContent = t.heroSubtitle;
      document.getElementById("status-box").textContent = t.status; document.getElementById("c1-title").textContent = t.c1Title;
      document.getElementById("lang-ar-label").textContent = t.langArLabel; document.getElementById("lang-en-label").textContent = t.langEnLabel;
      document.getElementById("c1-badge").textContent = t.c1Badge; document.getElementById("c2-title").textContent = t.c2Title;
      document.getElementById("c2-badge").textContent = t.c2Badge; document.getElementById("lesson1-title").textContent = t.lesson1Title;
      document.getElementById("lesson1-desc").textContent = t.lesson1Desc; document.getElementById("lesson1-btn").textContent = t.lesson1Btn;
      
      // تىلغا ئاساسەن تاماملاش كۇنۇپكىسىنىڭ تېكىستىنى يېڭىلاش
      const completeBtn = document.getElementById("complete-btn");
      if (completeBtn.disabled) {
          completeBtn.textContent = t.completeBtn; // e.g., "تاماملاندى ✔️"
      } else {
          completeBtn.textContent = t.completeBtn.replace('✔️', ''); // e.g., "دەرسنى تاماملىدىم"
      }

      document.getElementById("btn-ug").classList.toggle("active", code === "ug");
      document.getElementById("btn-ar").classList.toggle("active", code === "ar");
      document.getElementById("btn-en").classList.toggle("active", code === "en");
    }

    // بەت قاچىلىنىپ بولغاندا دەرس ھالەتلىرىنى قوزغىتىش
    window.onload = function() {
        initializeLessonStates();
        setLang('ug'); // باشتا ئۇيغۇرچە تىلنى قوزغىتىش
    };
  </script>
</body>
</html>



<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 512 512" width="512" height="512">
<!-- كۆك بايراق تەگلىك -->
<rect width="512" height="512" rx="80" fill="#0f766e"/>

<!-- ئاي ۋە يۇلتۇز -->
<g transform="translate(380, 80)">
<circle cx="0" cy="0" r="40" fill="#ffffff" opacity="0.9"/>
<circle cx="12" cy="-8" r="32" fill="#0f766e"/>
<polygon points="0,-52 8,-32 28,-32 12,-18 18,2 0,-10 -18,2 -12,-18 -28,-32 -8,-32" fill="#ffffff" opacity="0.9"/>
</g>

<!-- مەسچىت -->
<g transform="translate(256, 200)">
<!-- مەسچىت گۇمبەزى -->
<path d="M-60,40 Q-60,-40 0,-70 Q60,-40 60,40 Z" fill="#ffffff" opacity="0.95"/>
<!-- مىنارە -->
<rect x="-80" y="-20" width="16" height="60" fill="#ffffff" opacity="0.9"/>
<rect x="64" y="-20" width="16" height="60" fill="#ffffff" opacity="0.9"/>
<!-- ئىشىك -->
<path d="M-15,40 Q-15,10 0,10 Q15,10 15,40 Z" fill="#0f766e"/>
<!-- ئاي بەلگىسى -->
<circle cx="0" cy="-75" r="8" fill="#fbbf24"/>
</g>

<!-- كىتاب -->
<g transform="translate(160, 340)">
<path d="M-50,0 Q-50,-20 0,-25 Q50,-20 50,0 L50,30 Q50,10 0,5 Q-50,10 -50,30 Z" fill="#ffffff" opacity="0.95"/>
<line x1="0" y1="-25" x2="0" y2="5" stroke="#0f766e" stroke-width="3"/>
</g>

<!-- مىكروفون -->
<g transform="translate(352, 340)">
<rect x="-8" y="-30" width="16" height="40" rx="8" fill="#ffffff" opacity="0.95"/>
<path d="M-20,-10 Q-20,20 0,20 Q20,20 20,-10" fill="none" stroke="#ffffff" stroke-width="6" opacity="0.95"/>
<line x1="0" y1="20" x2="0" y2="35" stroke="#ffffff" stroke-width="4" opacity="0.95"/>
<line x1="-12" y1="35" x2="12" y2="35" stroke="#ffffff" stroke-width="4" opacity="0.95"/>
</g>

<!-- «Muallim» سۆزى -->
<text x="256" y="430" font-family="Arial, sans-serif" font-size="36" font-weight="bold" fill="#ffffff" text-anchor="middle">Muallim</text>

<!-- «Arabic & English Learning for Uyghurs» سۆزى -->
<text x="256" y="465" font-family="Arial, sans-serif" font-size="14" fill="#ffffff" text-anchor="middle" opacity="0.9">Arabic & English Learning for Uyghurs</text>
</svg>

