# Information-systems-
Everything we've studied so far can be tested in practical exams. 
<html lang="ar" dir="rtl">
<head>
<meta charset="UTF-8" />
<meta name="viewport" content="width=device-width, initial-scale=1.0" />
<title>منصة اختبارات وتعاريف INF-112 | الجامعة الوطنية</title>
<style>
  :root {
    --navy: #132238;
    --navy-light: #1e3352;
    --teal: #0f766e;
    --teal-soft: #e6f4f1;
    --blue: #2563eb;
    --amber: #f59e0b;
    --amber-soft: #fef3c7;
    --bg: #f3f6fa;
    --card: #ffffff;
    --text: #1e293b;
    --muted: #64748b;
    --border: #e2e8f0;
    --green: #16a34a;
    --green-soft: #dcfce7;
    --red: #dc2626;
    --red-soft: #fee2e2;
    --radius: 14px;
    --shadow: 0 6px 20px rgba(19, 34, 56, 0.07);
  }

  * { box-sizing: border-box; margin: 0; padding: 0; }

  body {
    font-family: "Cairo", "Tajawal", "Segoe UI", Tahoma, Arial, sans-serif;
    background: var(--bg);
    color: var(--text);
    line-height: 1.65;
    min-height: 100vh;
  }

  .ltr {
    direction: ltr;
    text-align: left;
    font-family: "Inter", "Segoe UI", Arial, sans-serif;
  }

  /* Header & Navbar */
  header {
    background: linear-gradient(135deg, var(--navy) 0%, #18344c 100%);
    color: #fff;
    padding: 16px 24px;
    position: sticky;
    top: 0;
    z-index: 100;
    box-shadow: 0 4px 16px rgba(0, 0, 0, 0.14);
  }

  .nav-container {
    max-width: 1180px;
    margin: 0 auto;
    display: flex;
    flex-wrap: wrap;
    align-items: center;
    justify-content: space-between;
    gap: 14px;
  }

  .brand {
    display: flex;
    align-items: center;
    gap: 12px;
  }

  .brand-badge {
    width: 44px;
    height: 44px;
    border-radius: 12px;
    background: var(--amber);
    color: var(--navy);
    display: grid;
    place-items: center;
    font-weight: 800;
    font-size: 16px;
    flex-shrink: 0;
  }

  .brand h1 { font-size: 18px; font-weight: 700; line-height: 1.3; }
  .brand p { font-size: 12.5px; color: #cbd5e1; }

  nav.main-tabs {
    display: flex;
    gap: 10px;
    background: rgba(255, 255, 255, 0.1);
    padding: 5px;
    border-radius: 12px;
  }

  .tab-btn {
    border: none;
    background: transparent;
    color: #e2e8f0;
    padding: 9px 22px;
    border-radius: 9px;
    font-family: inherit;
    font-size: 15px;
    font-weight: 700;
    cursor: pointer;
    transition: all 0.2s ease;
    display: flex;
    align-items: center;
    gap: 8px;
  }

  .tab-btn:hover { background: rgba(255, 255, 255, 0.12); color: #fff; }
  .tab-btn.active { background: var(--amber); color: var(--navy); }

  /* Main Container */
  main {
    max-width: 1180px;
    margin: 26px auto;
    padding: 0 18px 60px;
  }

  .hero-banner {
    background: var(--card);
    border-radius: var(--radius);
    padding: 22px 26px;
    margin-bottom: 24px;
    box-shadow: var(--shadow);
    border-right: 6px solid var(--teal);
    display: flex;
    flex-wrap: wrap;
    align-items: center;
    justify-content: space-between;
    gap: 16px;
  }

  .hero-banner h2 { font-size: 20px; color: var(--navy); margin-bottom: 4px; }
  .hero-banner p { color: var(--muted); font-size: 14px; }

  .stats-row {
    display: flex;
    gap: 12px;
    flex-wrap: wrap;
  }

  .stat-pill {
    background: var(--teal-soft);
    color: var(--teal);
    padding: 8px 14px;
    border-radius: 10px;
    font-size: 13px;
    font-weight: 700;
  }

  /* Exam Grid */
  .exams-grid {
    display: grid;
    grid-template-columns: repeat(auto-fill, minmax(310px, 1fr));
    gap: 18px;
  }

  .exam-card {
    background: var(--card);
    border-radius: var(--radius);
    padding: 20px;
    box-shadow: var(--shadow);
    border: 1px solid var(--border);
    display: flex;
    flex-direction: column;
    justify-content: space-between;
    transition: transform 0.2s, box-shadow 0.2s;
  }

  .exam-card:hover {
    transform: translateY(-3px);
    box-shadow: 0 10px 26px rgba(19, 34, 56, 0.11);
  }

  .exam-card-top {
    display: flex;
    justify-content: space-between;
    align-items: flex-start;
    gap: 10px;
    margin-bottom: 10px;
  }

  .exam-num {
    background: var(--navy);
    color: #fff;
    font-size: 12.5px;
    font-weight: 700;
    padding: 4px 11px;
    border-radius: 999px;
  }

  .exam-badge {
    font-size: 12px;
    font-weight: 700;
    padding: 4px 10px;
    border-radius: 999px;
    background: var(--amber-soft);
    color: #92400e;
  }

  .exam-badge.done {
    background: var(--green-soft);
    color: var(--green);
  }

  .exam-card h3 {
    font-size: 17px;
    color: var(--navy);
    margin-bottom: 6px;
  }

  .exam-card .sub {
    font-size: 13px;
    color: var(--muted);
    margin-bottom: 14px;
  }

  .exam-meta {
    display: flex;
    gap: 12px;
    font-size: 12.5px;
    color: var(--muted);
    border-top: 1px solid var(--border);
    padding-top: 12px;
    margin-bottom: 14px;
  }

  /* Buttons */
  .btn {
    border: none;
    border-radius: 10px;
    padding: 10px 18px;
    font-family: inherit;
    font-size: 14px;
    font-weight: 700;
    cursor: pointer;
    transition: all 0.2s;
    display: inline-flex;
    align-items: center;
    justify-content: center;
    gap: 8px;
  }

  .btn-primary { background: var(--teal); color: #fff; }
  .btn-primary:hover { background: #0d625b; }

  .btn-navy { background: var(--navy); color: #fff; }
  .btn-navy:hover { background: var(--navy-light); }

  .btn-amber { background: var(--amber); color: var(--navy); }
  .btn-amber:hover { background: #d97706; color: #fff; }

  .btn-outline {
    background: #fff;
    color: var(--navy);
    border: 1.5px solid var(--border);
  }
  .btn-outline:hover { background: #f8fafc; border-color: var(--navy); }

  /* Exam Workspace */
  .exam-toolbar {
    background: var(--card);
    border-radius: var(--radius);
    padding: 14px 20px;
    box-shadow: var(--shadow);
    margin-bottom: 20px;
    display: flex;
    flex-wrap: wrap;
    align-items: center;
    justify-content: space-between;
    gap: 12px;
    position: sticky;
    top: 82px;
    z-index: 90;
    border: 1px solid var(--border);
  }

  .toolbar-info {
    display: flex;
    align-items: center;
    gap: 14px;
    flex-wrap: wrap;
  }

  .timer-box {
    background: var(--navy);
    color: var(--amber);
    padding: 6px 14px;
    border-radius: 9px;
    font-weight: 800;
    font-size: 15px;
    direction: ltr;
  }

  .progress-pill {
    background: var(--teal-soft);
    color: var(--teal);
    padding: 6px 12px;
    border-radius: 9px;
    font-size: 13px;
    font-weight: 700;
  }

  .paper-sheet {
    background: var(--card);
    border-radius: var(--radius);
    padding: 30px;
    box-shadow: var(--shadow);
    border: 1px solid var(--border);
  }

  .paper-header {
    border-bottom: 2px solid var(--navy);
    padding-bottom: 18px;
    margin-bottom: 24px;
  }

  .paper-header h2 { font-size: 22px; color: var(--navy); margin-bottom: 4px; }
  .paper-header p { font-size: 13.5px; color: var(--muted); }

  .student-inputs {
    display: grid;
    grid-template-columns: repeat(auto-fit, minmax(200px, 1fr));
    gap: 12px;
    margin-top: 14px;
    background: #f8fafc;
    padding: 14px;
    border-radius: 10px;
    border: 1px solid var(--border);
  }

  .student-inputs label {
    display: block;
    font-size: 12px;
    font-weight: 700;
    color: var(--muted);
    margin-bottom: 4px;
  }

  .student-inputs input {
    width: 100%;
    padding: 8px 10px;
    border: 1px solid #cbd5e1;
    border-radius: 8px;
    font-family: inherit;
    font-size: 14px;
  }

  .instructions-box {
    background: #f8fafc;
    border-left: 4px solid var(--amber);
    padding: 14px 18px;
    border-radius: 8px;
    margin-bottom: 24px;
    font-size: 13.5px;
  }

  .instructions-box ul { padding-left: 18px; margin-top: 6px; }

  .section-title {
    background: var(--navy);
    color: #fff;
    padding: 10px 16px;
    border-radius: 10px;
    margin: 26px 0 16px;
    display: flex;
    justify-content: space-between;
    align-items: center;
    font-size: 16px;
    font-weight: 700;
  }

  .section-title span.marks {
    background: var(--amber);
    color: var(--navy);
    padding: 2px 10px;
    border-radius: 999px;
    font-size: 13px;
  }

  .q-block {
    border: 1px solid var(--border);
    border-radius: 12px;
    padding: 16px 18px;
    margin-bottom: 14px;
    background: #fff;
    transition: border-color 0.2s;
  }

  .q-block.q-correct { border-color: var(--green); background: #f0fdf4; }
  .q-block.q-wrong { border-color: var(--red); background: #fef2f2; }
  .q-block.q-partial { border-color: var(--amber); background: #fffbeb; }

  .q-text {
    font-weight: 700;
    font-size: 15px;
    color: var(--navy);
    margin-bottom: 12px;
  }

  .options-list {
    display: grid;
    grid-template-columns: repeat(auto-fit, minmax(240px, 1fr));
    gap: 8px;
  }

  .option-label {
    display: flex;
    align-items: center;
    gap: 10px;
    padding: 9px 12px;
    border: 1.5px solid var(--border);
    border-radius: 9px;
    cursor: pointer;
    font-size: 14px;
    background: #fff;
    transition: all 0.15s;
  }

  .option-label:hover { border-color: var(--teal); background: var(--teal-soft); }
  .option-label input { accent-color: var(--teal); width: 16px; height: 16px; cursor: pointer; }

  .tf-table {
    width: 100%;
    border-collapse: collapse;
    margin-bottom: 10px;
  }

  .tf-table th, .tf-table td {
    border: 1px solid var(--border);
    padding: 10px 12px;
    font-size: 14px;
  }

  .tf-table th { background: #f1f5f9; color: var(--navy); text-align: left; }

  .tf-row.q-correct td { background: #f0fdf4; }
  .tf-row.q-wrong td { background: #fef2f2; }

  .tf-choices {
    display: flex;
    gap: 12px;
    align-items: center;
  }

  .tf-choices label {
    display: flex;
    align-items: center;
    gap: 5px;
    cursor: pointer;
    font-weight: 600;
  }

  textarea.written-input {
    width: 100%;
    min-height: 76px;
    padding: 10px 12px;
    border: 1.5px solid #cbd5e1;
    border-radius: 9px;
    font-family: inherit;
    font-size: 14px;
    resize: vertical;
  }

  textarea.written-input:focus {
    outline: none;
    border-color: var(--teal);
  }

  .case-box {
    background: #f0f9ff;
    border: 1.5px solid #bae6fd;
    border-radius: 12px;
    padding: 18px;
    margin-bottom: 16px;
    font-size: 14.5px;
    color: #0c4a6e;
  }

  .feedback-box {
    margin-top: 10px;
    padding: 10px 14px;
    border-radius: 9px;
    font-size: 13.5px;
    display: none;
    border-right: 4px solid var(--teal);
    background: #f8fafc;
  }

  .feedback-box.show { display: block; }
  .feedback-box.fb-ok { background: var(--green-soft); border-right-color: var(--green); color: #14532d; }
  .feedback-box.fb-err { background: var(--red-soft); border-right-color: var(--red); color: #7f1d1d; }
  .feedback-box.fb-info { background: #fffbeb; border-right-color: var(--amber); color: #78350f; }

  .self-grade-bar {
    margin-top: 8px;
    display: flex;
    align-items: center;
    gap: 8px;
    flex-wrap: wrap;
    font-size: 12.5px;
  }

  .sg-btn {
    border: 1px solid #cbd5e1;
    background: #fff;
    padding: 3px 10px;
    border-radius: 6px;
    cursor: pointer;
    font-family: inherit;
    font-weight: 700;
    font-size: 12px;
  }
  .sg-btn.active { background: var(--navy); color: #fff; border-color: var(--navy); }

  .submit-footer {
    margin-top: 28px;
    padding-top: 20px;
    border-top: 2px dashed var(--border);
    display: flex;
    flex-wrap: wrap;
    gap: 12px;
    justify-content: center;
  }

  /* Result Card */
  .result-panel {
    display: none;
    background: linear-gradient(135deg, var(--navy) 0%, #163a4f 100%);
    color: #fff;
    border-radius: var(--radius);
    padding: 26px;
    margin-top: 24px;
    box-shadow: 0 12px 30px rgba(19, 34, 56, 0.2);
  }

  .result-panel.show { display: block; }

  .result-top {
    display: flex;
    flex-wrap: wrap;
    align-items: center;
    justify-content: space-between;
    gap: 20px;
    margin-bottom: 20px;
  }

  .score-circle {
    width: 120px;
    height: 120px;
    border-radius: 50%;
    background: rgba(255, 255, 255, 0.1);
    border: 6px solid var(--amber);
    display: flex;
    flex-direction: column;
    align-items: center;
    justify-content: center;
    flex-shrink: 0;
  }

  .score-circle .pct { font-size: 28px; font-weight: 800; color: var(--amber); line-height: 1.1; }
  .score-circle .raw { font-size: 13px; color: #e2e8f0; }

  .breakdown-grid {
    display: grid;
    grid-template-columns: repeat(auto-fit, minmax(170px, 1fr));
    gap: 12px;
    margin-bottom: 18px;
  }

  .bd-item {
    background: rgba(255, 255, 255, 0.1);
    padding: 12px 14px;
    border-radius: 10px;
  }

  .bd-item .lbl { font-size: 12.5px; color: #cbd5e1; }
  .bd-item .val { font-size: 18px; font-weight: 800; color: #fff; }

  .mistakes-summary {
    background: rgba(255, 255, 255, 0.08);
    border-radius: 10px;
    padding: 14px 16px;
    margin-bottom: 18px;
    font-size: 14px;
  }

  /* Definitions View */
  .defs-controls {
    background: var(--card);
    padding: 16px 20px;
    border-radius: var(--radius);
    box-shadow: var(--shadow);
    margin-bottom: 20px;
    display: flex;
    flex-wrap: wrap;
    gap: 12px;
    align-items: center;
  }

  .search-input {
    flex: 1;
    min-width: 240px;
    padding: 10px 14px;
    border: 1.5px solid var(--border);
    border-radius: 10px;
    font-family: inherit;
    font-size: 14px;
  }

  .filter-select {
    padding: 10px 14px;
    border: 1.5px solid var(--border);
    border-radius: 10px;
    font-family: inherit;
    font-size: 14px;
    background: #fff;
  }

  .lecture-group {
    background: var(--card);
    border-radius: var(--radius);
    padding: 20px 22px;
    margin-bottom: 18px;
    box-shadow: var(--shadow);
    border: 1px solid var(--border);
  }

  .lecture-group-header {
    display: flex;
    justify-content: space-between;
    align-items: center;
    flex-wrap: wrap;
    gap: 8px;
    border-bottom: 2px solid var(--teal-soft);
    padding-bottom: 10px;
    margin-bottom: 14px;
  }

  .lecture-group-header h3 { color: var(--navy); font-size: 18px; }
  .cl-tag {
    background: var(--teal);
    color: #fff;
    padding: 3px 11px;
    border-radius: 999px;
    font-size: 12.5px;
    font-weight: 700;
  }

  .defs-grid {
    display: grid;
    grid-template-columns: repeat(auto-fill, minmax(300px, 1fr));
    gap: 12px;
  }

  .def-card {
    background: #f8fafc;
    border: 1px solid var(--border);
    border-right: 4px solid var(--amber);
    border-radius: 10px;
    padding: 13px 15px;
  }

  .def-term {
    font-weight: 800;
    color: var(--navy);
    font-size: 15px;
    margin-bottom: 4px;
    display: flex;
    justify-content: space-between;
    gap: 8px;
  }

  .def-ar-title { color: var(--teal); font-size: 13px; font-weight: 700; }
  .def-en { font-size: 13.5px; color: #334155; margin-bottom: 6px; }
  .def-ar { font-size: 13px; color: var(--muted); border-top: 1px dashed #cbd5e1; padding-top: 5px; }

  .hidden { display: none !important; }

  /* Print Styles */
  @media print {
    body { background: #fff; color: #000; }
    header, .exam-toolbar, .submit-footer, .no-print, .self-grade-bar { display: none !important; }
    main { max-width: 100%; margin: 0; padding: 0; }
    .paper-sheet, .result-panel { box-shadow: none; border: none; padding: 0; }
    .result-panel {
      background: #f8fafc !important;
      color: #000 !important;
      border: 2px solid #000 !important;
      padding: 16px !important;
      margin-bottom: 20px;
      page-break-after: always;
    }
    .result-panel .pct, .result-panel .val { color: #000 !important; }
    .result-panel .lbl, .result-panel .raw { color: #333 !important; }
    .bd-item { border: 1px solid #999; background: #fff !important; }
    .q-block, .tf-row, .case-box { break-inside: avoid; }
    body.print-exam-only .result-panel,
    body.print-exam-only .feedback-box { display: none !important; }
    body.print-exam-only .q-block { background: #fff !important; border-color: #ccc !important; }
  }

  @media (max-width: 640px) {
    .paper-sheet { padding: 18px 14px; }
    .exam-toolbar { position: static; }
  }
</style>
</head>
<body>

<header>
  <div class="nav-container">
    <div class="brand">
      <div class="brand-badge">INF</div>
      <div>
        <h1>منصة مبادئ نظم المعلومات (INF-112)</h1>
        <p>الجامعة الوطنية · كلية علوم الحاسوب وتقنية المعلومات · الدفعة الثامنة</p>
      </div>
    </div>
    <nav class="main-tabs">
      <button class="tab-btn active" id="tab-exams" onclick="switchTab('exams')">📝 اختبارات (10)</button>
      <button class="tab-btn" id="tab-defs" onclick="switchTab('defs')">📖 تعاريف (11 محاضرة)</button>
    </nav>
  </div>
</header>

<main>
  <!-- VIEW 1: EXAMS LIST -->
  <section id="view-exams-list">
    <div class="hero-banner">
      <div>
        <h2>بنك الاختبارات التجريبية الشاملة (INF-112)</h2>
        <p>10 اختبارات مصممة بنفس نظام الامتحان التكويني الأول (40 درجة · 50 دقيقة): اختيار من متعدد، صح/خطأ، أسئلة قصيرة، ودراسة حالة.</p>
      </div>
      <div class="stats-row">
        <div class="stat-pill" id="completed-count">المنجز: 0 / 10</div>
        <div class="stat-pill" id="avg-score-pill">متوسط النسبة: 0%</div>
      </div>
    </div>
    <div class="exams-grid" id="exams-grid"></div>
  </section>

  <!-- VIEW 2: EXAM WORKSPACE -->
  <section id="view-exam-workspace" class="hidden">
    <div class="exam-toolbar no-print">
      <div class="toolbar-info">
        <button class="btn btn-outline" onclick="backToList()">← العودة للاختبارات</button>
        <div class="timer-box" id="exam-timer">50:00</div>
        <div class="progress-pill" id="exam-progress">0 / 27 سؤال</div>
      </div>
      <div style="display:flex; gap:8px; flex-wrap:wrap;">
        <button class="btn btn-outline" onclick="printPDF('exam')">🖨️ طباعة الامتحان PDF</button>
        <button class="btn btn-amber" onclick="gradeExam()">✅ عرض النتيجة والتصحيح</button>
      </div>
    </div>

    <div class="result-panel" id="result-panel">
      <div class="result-top">
        <div>
          <h2 id="res-title" style="font-size:22px; margin-bottom:6px;">نتيجة الاختبار</h2>
          <p id="res-subtitle" style="color:#cbd5e1; font-size:14px;"></p>
          <p id="res-grade-badge" style="margin-top:8px; font-weight:800; font-size:16px; color:var(--amber);"></p>
        </div>
        <div class="score-circle">
          <div class="pct" id="res-pct">0%</div>
          <div class="raw" id="res-raw">0 / 40</div>
        </div>
      </div>

      <div class="breakdown-grid">
        <div class="bd-item"><div class="lbl">Section A (اختيار من متعدد)</div><div class="val" id="bd-a">0 / 16</div></div>
        <div class="bd-item"><div class="lbl">Section B (صح أم خطأ)</div><div class="val" id="bd-b">0 / 6</div></div>
        <div class="bd-item"><div class="lbl">Section C (إجابة قصيرة)</div><div class="val" id="bd-c">0 / 10</div></div>
        <div class="bd-item"><div class="lbl">Section D (دراسة الحالة)</div><div class="val" id="bd-d">0 / 8</div></div>
      </div>

      <div class="mistakes-summary" id="mistakes-summary"></div>

      <div class="no-print" style="display:flex; gap:10px; flex-wrap:wrap;">
        <button class="btn btn-amber" onclick="printPDF('result')">🖨️ طباعة النتيجة والتصحيح PDF</button>
        <button class="btn btn-outline" onclick="resetCurrentExam()">🔄 إعادة المحاولة</button>
        <button class="btn btn-primary" onclick="backToList()">📋 قائمة الاختبارات</button>
      </div>
    </div>

    <div class="paper-sheet" id="exam-paper"></div>
  </section>

  <!-- VIEW 3: DEFINITIONS -->
  <section id="view-defs" class="hidden">
    <div class="hero-banner">
      <div>
        <h2>ملخص التعاريف والمفاهيم الأساسية (CL 1 – CL 12)</h2>
        <p>شرح وجيز ومكثف لأهم التعاريف والمصطلحات من جميع المحاضرات باللغتين الإنجليزية والعربية للمراجعة السريعة قبل الامتحان.</p>
      </div>
      <div class="no-print">
        <button class="btn btn-navy" onclick="window.print()">🖨️ طباعة الملخص PDF</button>
      </div>
    </div>

    <div class="defs-controls no-print">
      <input type="text" id="def-search" class="search-input" placeholder="ابحث عن مصطلح أو تعريف (مثال: ERP, Data quality, Porter, KPI, Batch)..." oninput="renderDefinitions()" />
      <select id="def-filter" class="filter-select" onchange="renderDefinitions()">
        <option value="all">جميع المحاضرات</option>
      </select>
    </div>

    <div id="defs-container"></div>
  </section>
</main>

<script>
// ===================== DEFINITIONS DATA (11 Lectures Coverage) =====================
const DEFINITIONS_DATA = [
  {
    id: "CL1-2",
    badge: "CL 1 & CL 2",
    title: "المفاهيم الأساسية لنظم المعلومات (Basic Concepts of IS)",
    items: [
      { en: "Data", arTitle: "البيانات", enDef: "Raw facts without context (e.g., numbers like 85, 62, 71, 90).", arDef: "حقائق خام غير معالجة وبدون سياق؛ لا تعطي معنى مفيداً بمفردها." },
      { en: "Information", arTitle: "المعلومات", enDef: "Data that has been processed and given context and meaning (e.g., class average is 77).", arDef: "بيانات تمت معالجتها وإضافة سياق لها فأصبحت ذات معنى وفائدة." },
      { en: "Knowledge", arTitle: "المعرفة", enDef: "Understanding gained from information and experience that guides action and decisions.", arDef: "الفهم المكتسب من المعلومات والخبرة والذي يوجه السلوك واتخاذ القرار." },
      { en: "Qualities of Good Information", arTitle: "صفات المعلومات الجيدة", enDef: "Accurate (error-free), Timely (available when needed), Relevant (useful for the decision), Complete (nothing essential missing), Understandable (clear), Accessible (easy to reach for authorised users).", arDef: "الدقة، التوقيت المناسب، الملاءمة للقرار، الاكتمال، الوضوح، وسهولة الوصول للمصرح لهم." },
      { en: "System", arTitle: "النظام", enDef: "A set of connected parts working together towards a goal (Input, Process, Output, Feedback).", arDef: "مجموعة أجزاء مترابطة تعمل معاً لتحقيق هدف؛ يتكون من: مدخلات، معالجة، مخرجات، وتغذية راجعة." },
      { en: "Information System (IS)", arTitle: "نظام المعلومات", enDef: "A set of connected components (people, technology, and procedures) that collects, processes, stores, and shares information to support decisions and operations.", arDef: "نظام يجمع بين التقنية والأفراد والإجراءات لجمع البيانات ومعالجتها وتخزينها وتوزيعها لدعم العمليات والقرارات." },
      { en: "IT vs. IS", arTitle: "الفرق بين IT و IS", enDef: "IT is the tools (hardware, software, networks); IS = IT + people + procedures serving organisational goals.", arDef: "تقنية المعلومات (IT) هي الأدوات التقنية فقط، أما نظام المعلومات (IS) فيشملها مع البشر والعمليات." }
    ]
  },
  {
    id: "CL3",
    badge: "CL 3",
    title: "مكونات نظم المعلومات (Components of IS)",
    items: [
      { en: "Six Components of IS", arTitle: "المكونات الستة لنظام المعلومات", enDef: "Hardware, Software, Data, Networks, People, and Processes.", arDef: "الأجهزة، البرمجيات، البيانات، الشبكات، الأفراد، والعمليات." },
      { en: "Hardware", arTitle: "الأجهزة", enDef: "Physical equipment used for Input, Processing (CPU/RAM), Storage (HDD/SSD/Cloud), and Output.", arDef: "المعدات المادية للنظام (إدخال، معالجة، تخزين، وإخراج)." },
      { en: "System Software", arTitle: "برمجيات النظام", enDef: "Software that manages hardware and runs in the background (e.g., Operating Systems like Windows, Android).", arDef: "برمجيات تدير عمل الأجهزة في الخلفية مثل أنظمة التشغيل." },
      { en: "Application Software", arTitle: "البرمجيات التطبيقية", enDef: "Programs used directly by people to perform tasks (e.g., accounting program, web browser, student portal).", arDef: "برامج يتفاعل معها المستخدم مباشرة لأداء مهام محددة." },
      { en: "Structured vs. Unstructured Data", arTitle: "البيانات المهيكلة وغير المهيكلة", enDef: "Structured data is organised in tables (student records, sales); unstructured includes emails, photos, audio, and video.", arDef: "المهيكلة تُحفظ في جداول منظمة، وغير المهيكلة كالصور والفيديو والمستندات." },
      { en: "Networks", arTitle: "الشبكات", enDef: "Links connecting devices to share data/resources, communicate, and access systems remotely.", arDef: "روابط الاتصال التي تصل الأجهزة لتبادل البيانات والوصول للنظام عن بُعد." }
    ]
  },
  {
    id: "CL4",
    badge: "CL 4",
    title: "الأفراد والتقنية والعمليات (People, Technology & Processes)",
    items: [
      { en: "Three Pillars of IS", arTitle: "الركائز الثلاث لنظام المعلومات", enDef: "People (users, IT staff, managers), Technology (hardware, software, data, networks), and Processes (steps & rules).", arDef: "الأفراد، التقنية، والعمليات؛ يجب أن تتكامل معاً لنجاح النظام." },
      { en: "Roles of People in IS", arTitle: "أدوار الأفراد", enDef: "End users (daily operators), IT professionals (analysts, developers, admins), Managers (plan, decide, control), External users (customers, suppliers).", arDef: "المستخدمون النهائيون، مختصو تقنية المعلومات، المدراء، والمستخدمون الخارجيون." },
      { en: "Business Process", arTitle: "العملية التجارية", enDef: "A series of steps that turns inputs into a result of value; it has a clear start and end, involves people/rules, uses data/tech, and can be measured.", arDef: "سلسلة خطوات لها بداية ونهاية واضحة تحول المدخلات إلى نتيجة ذات قيمة." }
    ]
  },
  {
    id: "CL5",
    badge: "CL 5",
    title: "مستويات المنظمة وأنواع النظم (Types of Information Systems)",
    items: [
      { en: "Three Organisational Levels", arTitle: "المستويات الإدارية الثلاثة", enDef: "Operational level (daily tasks/clerks), Management level (middle managers monitoring performance), Strategic level (senior executives setting long-term goals).", arDef: "المستوى التشغيلي (مهام يومية)، الإداري الوسطي (متابعة ورقابة)، والاستراتيجي (أهداف بعيدة المدى)." },
      { en: "Transaction Processing System (TPS)", arTitle: "نظام معالجة المعاملات", enDef: "Records and processes day-to-day routine transactions (sales, payments, registrations) fast and accurately; feeds data to other systems.", arDef: "يسجل المعاملات اليومية المتكررة بدقة وسرعة ويغذي بقية النظم بالبيانات." },
      { en: "Real-Time vs. Batch Processing", arTitle: "المعالجة الفورية مقابل الدفعية", enDef: "Real-time records each transaction at the moment it happens (POS till); Batch collects transactions and processes them together at fixed times (monthly payroll).", arDef: "الفورية تعالج العملية لحظة وقوعها، والدفعية تجمع العمليات وتعالجها معاً لاحقاً." },
      { en: "Management Information System (MIS)", arTitle: "نظام المعلومات الإدارية", enDef: "Summarises TPS data into regular periodic reports to help middle managers monitor and control operations.", arDef: "يلخص بيانات المعاملات في تقارير دورية لمساعدة الإدارة الوسطى في المتابعة والرقابة." }
    ]
  },
  {
    id: "CL6",
    badge: "CL 6",
    title: "نظم دعم القرار ودعم الإدارة العليا (DSS & ESS)",
    items: [
      { en: "Decision Support System (DSS)", arTitle: "نظام دعم القرار", enDef: "An interactive system using data and analytical models to help managers test options ('what-if' analysis) for non-routine problems; supports rather than replaces the manager.", arDef: "نظام تفاعلي يساعد المدير في تحليل الخيارات واختبار سيناريوهات (ماذا لو) للمشاكل غير الروتينية." },
      { en: "Three Parts of a DSS", arTitle: "الأجزاء الثلاثة لـ DSS", enDef: "Database (internal & external data), Model base (forecasts, calculations, what-if models), User interface (screens, tables, charts).", arDef: "قاعدة البيانات، قاعدة النماذج (التوقعات والحسابات)، وواجهة المستخدم." },
      { en: "What-If Analysis", arTitle: "تحليل ماذا لو", enDef: "Testing how changing an input (e.g., raising prices by 10%) affects outcomes like sales and profit.", arDef: "اختبار أثر تغيير مدخل معين على النتائج المتوقعة قبل اتخاذ القرار." },
      { en: "Executive Support System (ESS)", arTitle: "نظام دعم الإدارة العليا", enDef: "Gives senior executives a high-level view via dashboards, trends, and KPIs using internal & external data, with drill-down capability.", arDef: "يوفر لكبار التنفيذيين لوحات مؤشرات عامة واتجاهات استراتيجية مع إمكانية التعمق في التفاصيل." }
    ]
  },
  {
    id: "CL7",
    badge: "CL 7",
    title: "تخطيط موارد المؤسسة وإدارة العملاء (ERP & CRM)",
    items: [
      { en: "Problem of Separate Systems", arTitle: "مشكلة الأنظمة المنفصلة", enDef: "Causes duplicate data (entered multiple times), conflicting data (sales stock ≠ stores stock), and slow decisions (manual report merging).", arDef: "تؤدي إلى تكرار البيانات وتضاربها وبطء التقارير بسبب الدمج اليدوي." },
      { en: "Enterprise Resource Planning (ERP)", arTitle: "تخطيط موارد المؤسسة", enDef: "An integrated system connecting main functions (Finance, HR, Inventory, Sales, Purchasing, Operations) via ONE shared database for real-time data.", arDef: "نظام متكامل يربط إدارات المنظمة بقاعدة بيانات واحدة مشتركة للقضاء على التكرار والتضارب." },
      { en: "Customer Relationship Management (CRM)", arTitle: "إدارة علاقات العملاء", enDef: "Stores every contact with a customer (calls, orders, complaints) in one profile to improve service, marketing, and loyalty.", arDef: "يحفظ كل تفاعلات العميل في ملف واحد لتحسين الخدمة والولاء والتسويق." },
      { en: "ERP & CRM Challenges", arTitle: "تحديات التطبيق", enDef: "High cost, staff training needs, resistance to change, and long implementation time.", arDef: "التكلفة العالية، الحاجة لتدريب الموظفين، مقاومة التغيير، وطول مدة التنفيذ." }
    ]
  },
  {
    id: "CL8",
    badge: "CL 8",
    title: "دعم نظم المعلومات للعمليات التجارية (IS & Business Processes)",
    items: [
      { en: "Core Business Processes", arTitle: "العمليات التجارية الأساسية", enDef: "Sales & marketing, Purchasing, Operations, Finance, Human resources, and Customer service.", arDef: "المبيعات والتسويق، المشتريات، التشغيل، المالية، الموارد البشرية، وخدمة العملاء." },
      { en: "How IS Improves a Process", arTitle: "كيف يحسّن النظام العملية", enDef: "Increases Speed (minutes vs days), Accuracy (automatic checks), lowers Cost (less paper/manual work), and improves Control (real-time status tracking).", arDef: "زيادة السرعة والدقة، تقليل التكلفة والجهد اليدوي، وتعزيز الرقابة وتتبع الطلبات." },
      { en: "Automation", arTitle: "الأتمتة", enDef: "Software performs repeated steps automatically without manual intervention.", arDef: "قيام البرمجيات بتنفيذ الخطوات المتكررة آلياً." },
      { en: "Integration", arTitle: "التكامل", enDef: "Connecting systems so they share data automatically instead of retyping it.", arDef: "ربط الأنظمة لتبادل البيانات مباشرة دون إعادة إدخالها." },
      { en: "Process Redesign", arTitle: "إعادة تصميم العملية", enDef: "Rethinking and changing old process steps when they no longer fit modern needs.", arDef: "إعادة التفكير في خطوات العمل وتغييرها جذرياً عند عدم ملاءمتها." }
    ]
  },
  {
    id: "CL9",
    badge: "CL 9",
    title: "الإدارة واتخاذ القرارات (Management & Decision-Making)",
    items: [
      { en: "Four Functions of Management", arTitle: "وظائف الإدارة الأربع", enDef: "Planning (setting goals), Organising (arranging resources), Leading (motivating staff), and Controlling (comparing actual results with plans & correcting deviations).", arDef: "التخطيط، التنظيم، القيادة، والرقابة (مقارنة النتائج الفعلية بالخطة وتصحيح الانحرافات)." },
      { en: "Business Intelligence (BI)", arTitle: "ذكاء الأعمال", enDef: "Tools and processes that analyse organisational data and present insights through interactive dashboards and reports.", arDef: "أدوات لتحليل بيانات المنظمة وعرضها في لوحات وتقارير لدعم القرارات." },
      { en: "Structured vs. Unstructured Decisions", arTitle: "القرارات المهيكلة وغير المهيكلة", enDef: "Structured decisions are routine with clear rules (e.g., reorder stock); Unstructured are novel, complex, and have no fixed rule (e.g., opening a new branch).", arDef: "المهيكلة روتينية ولها قواعد ثابتة، وغير المهيكلة معقدة وجديدة تحتاج لحكم وتقدير بشري." },
      { en: "Choice Stage Tools", arTitle: "أدوات مرحلة الاختيار", enDef: "Analytical tools like What-if analysis used to compare alternatives before selecting the best option.", arDef: "أدوات مثل تحليل (ماذا لو) لمقارنة البدائل في مرحلة الاختيار." }
    ]
  },
  {
    id: "CL10",
    badge: "CL 10",
    title: "الاستخدام الاستراتيجي والميزة التنافسية (Strategic Use of IS)",
    items: [
      { en: "Competitive Advantage", arTitle: "الميزة التنافسية", enDef: "Something valued by customers and hard for rivals to copy that lets an organisation outperform competitors (lower cost, better quality, faster service).", arDef: "قدرة المنظمة على التفوق على المنافسين بقيمة يقدرها العميل ويصعب تقليدها." },
      { en: "Porter's Five Forces", arTitle: "قوى بورتر الخمس", enDef: "Threat of new entrants, Bargaining power of buyers, Bargaining power of suppliers, Threat of substitutes, and Rivalry among competitors.", arDef: "تهديد الداخلين الجدد، قوة المشترين، قوة الموردين، تهديد البدائل، وشدة المنافسة." },
      { en: "Three Generic Strategies", arTitle: "الاستراتيجيات التنافسية الثلاث", enDef: "Cost leadership (lowest price via tight cost control), Differentiation (unique valued product/service), Focus (serving a narrow market niche very well).", arDef: "قيادة التكلفة (أقل سعر)، التمايز (خدمة فريدة)، والتركيز (خدمة شريحة سوقية محددة)." },
      { en: "Value Chain", arTitle: "سلسلة القيمة", enDef: "Breaks an organisation into Primary activities (Inbound logistics, Operations, Outbound logistics, Marketing/sales, Service) and Support activities where IS adds value.", arDef: "تقسيم المنظمة لأنشطة رئيسية وداعمة لتحديد أين يضيف نظام المعلومات قيمة." },
      { en: "Switching Costs & Copyability", arTitle: "تكاليف التحول وسهولة التقليد", enDef: "Switching costs keep customers because leaving is inconvenient; buying off-the-shelf software is easy to copy, while unique data, skilled staff, and processes are hard to copy.", arDef: "تكاليف التحول تُبقي العميل؛ وشراء برمجيات جاهزة سهل التقليد عكس البيانات والمهارات والعمليات." }
    ]
  },
  {
    id: "CL11",
    badge: "CL 11",
    title: "تفاصيل نظم المعلومات الإدارية (MIS Reports & Success)",
    items: [
      { en: "Scheduled Report", arTitle: "التقرير الدوري المجدول", enDef: "Produced regularly at fixed intervals (daily, weekly, monthly).", arDef: "تقرير يصدر بشكل منتظم في أوقات محددة." },
      { en: "Exception Report", arTitle: "تقرير الاستثناءات", enDef: "Shows only results outside the expected range or exceeding limits (supports Management by Exception).", arDef: "يعرض فقط النتائج الخارجة عن الحد المتوقع لتركيز انتباه المدير على المشكلات." },
      { en: "On-Demand Report", arTitle: "التقرير عند الطلب", enDef: "Generated immediately whenever a manager asks for specific information.", arDef: "يُنشأ فورا عندما يطلبه المدير لحاجة طارئة." },
      { en: "Drill-Down Report", arTitle: "تقرير التعمق التفصيلي", enDef: "Allows managers to click a summary figure to open the detailed data behind it.", arDef: "يتيح فتح التفاصيل الدقيقة الكامنة خلف أي رقم إجمالي." },
      { en: "MIS Requirements & Limits", arTitle: "متطلبات نجاح وحدود MIS", enDef: "Needs real management needs, clean source data, right timing without overload, training, and regular review. Limits: mostly structured internal data; cannot replace human judgement.", arDef: "يتطلب بيانات دقيقة وتدريب ومراجعة، ولا يحل محل حكم المدير البشري." }
    ]
  },
  {
    id: "CL12",
    badge: "CL 12",
    title: "تقنية المعلومات وجودة البيانات والأداء (IT, Data & Performance)",
    items: [
      { en: "The Performance Chain", arTitle: "سلسلة الأداء", enDef: "IT investment (systems & training) → Better processes → Better decisions → Better organisational results.", arDef: "الاستثمار التقني ← عمليات أفضل ← قرارات أفضل ← نتائج تنظيمية أفضل (لا تتحقق تلقائياً)." },
      { en: "Data as an Organisational Asset", arTitle: "البيانات كأصل للمنظمة", enDef: "Like money or equipment, data costs money to collect/store, must be protected and kept accurate, and creates value when used properly.", arDef: "ثروة مؤسسية ذات تكلفة وقيمة تجب حمايتها والحفاظ على دقتها واستثمارها." },
      { en: "Six Dimensions of Data Quality", arTitle: "الأبعاد الستة لجودة البيانات", enDef: "Accuracy (correct), Completeness (nothing missing), Consistency (same everywhere), Timeliness (up to date), Validity (follows format/rules), Uniqueness (no duplicates).", arDef: "الدقة، الاكتمال، الاتساق، الحداثة، الصلاحية، والتفرد (منع التكرار)." },
      { en: "Garbage In, Garbage Out (GIGO)", arTitle: "مدخلات سيئة = مخرجات سيئة", enDef: "Even the best system produces wrong reports and flawed decisions if fed poor-quality data.", arDef: "أفضل نظام لن ينتج تقارير صحيحة إذا كانت البيانات المدخلة خاطئة." },
      { en: "Key Performance Indicator (KPI)", arTitle: "مؤشر الأداء الرئيسي", enDef: "A clear, measurable value linked to an important goal, reviewed regularly (e.g., error rate, availability).", arDef: "قيمة قابلة للقياس مرتبطة بهدف استراتيجي لتقييم الأداء." },
      { en: "Return on Investment (ROI)", arTitle: "العائد على الاستثمار", enDef: "ROI = (Benefit − Cost) ÷ Cost × 100%. Measures financial value gained compared to system cost.", arDef: "نسبة مئوية تقيس صافي المنفعة مقارنة بتكلفة النظام والتدريب." },
      { en: "Why IT Benefits Fail to Appear", arTitle: "لماذا لا تأتي فوائد التقنية تلقائياً", enDef: "Poor alignment with goals, poor data quality, and weak staff training / change management.", arDef: "بسبب ضعف المواءمة مع الأهداف، رداءة البيانات، أو ضعف التدريب وإدارة التغيير." }
    ]
  }
];

// ===================== 10 FULL EXAMS DATA (Exact PDF Structure: 16 MCQ + 6 TF + 5 Short + 4 Case = 40 marks) =====================
const EXAMS_DATA = [
  // -------------------- EXAM 1: Exact Formative Assessment PDF --------------------
  {
    id: 1,
    title: "Exam 1: Official Formative Assessment",
    arTitle: "الامتحان 1: النموذج التكويني الرسمي (ملف الـ PDF)",
    coverage: "CL 1 to CL 12",
    mcq: [
      { q: "1. The class average mark of 77, calculated from four students' exam marks, is best described as:", o: ["Data", "Feedback", "Information", "Knowledge"], a: 2, e: "Data with context and calculation (average = 77) becomes meaningful Information." },
      { q: "2. Exam results are published after the exam board has already met. Which quality of information is missing?", o: ["Timeliness", "Accuracy", "Completeness", "Accessibility"], a: 0, e: "Timeliness means information is available when the decision must be made." },
      { q: "3. Which of the following is system software?", o: ["An accounting program", "A web browser", "An operating system", "A student portal"], a: 2, e: "Operating systems manage hardware and run in the background; the others are application software." },
      { q: "4. The steps 'log in, enter the amount, confirm the PIN, receive a receipt' in a mobile money transfer belong to which pillar of an information system?", o: ["Technology", "Data", "People", "Process"], a: 3, e: "A sequence of steps and rules to complete a task belongs to the Process pillar." },
      { q: "5. Which system records every sale at a shop's till at the moment it happens?", o: ["MIS", "TPS", "DSS", "ESS"], a: 1, e: "Transaction Processing System (TPS) records day-to-day operational transactions as they occur." },
      { q: "6. Monthly payroll, where all salaries are calculated together at the end of the month, is an example of:", o: ["Real-time processing", "Drill-down", "What-if analysis", "Batch processing"], a: 3, e: "Grouping transactions and processing them together at a scheduled time is Batch processing." },
      { q: "7. Which part of a decision support system performs forecasting and what-if calculations?", o: ["The model base", "The database", "The user interface", "The network"], a: 0, e: "The model base contains mathematical/analytical models for forecasts and what-if scenarios." },
      { q: "8. Which system gives a university rector a dashboard of key indicators with drill-down to the details?", o: ["TPS", "ESS", "ERP", "CRM"], a: 1, e: "Executive Support System (ESS) provides senior executives with high-level dashboards and drill-down." },
      { q: "9. What mainly allows an ERP system to avoid duplicate and conflicting data?", o: ["Many separate databases", "Faster processors", "One shared database", "Mobile access"], a: 2, e: "ERP connects all departments using one shared database so everyone sees the same data." },
      { q: "10. A system that keeps one profile of every contact with a customer (calls, orders and complaints) is a:", o: ["CRM", "ERP", "DSS", "TPS"], a: 0, e: "Customer Relationship Management (CRM) stores all customer interactions in one profile." },
      { q: "11. Connecting the sales system to the stores system so that the same data is not typed twice is called:", o: ["Automation", "Integration", "Redesign", "Backup"], a: 1, e: "Integration allows different systems to share data instead of retyping it." },
      { q: "12. Which management function compares actual results with the plan and corrects deviations?", o: ["Planning", "Organising", "Leading", "Controlling"], a: 3, e: "Controlling monitors actual performance against plans and takes corrective action." },
      { q: "13. In the Choice stage of decision-making, which tool is most useful for comparing options?", o: ["What-if analysis", "A payroll system", "Email", "A transaction log"], a: 0, e: "What-if analysis compares outcomes of different alternatives before choosing." },
      { q: "14. A restaurant offers the lowest prices by tightly controlling costs with an inventory system. Which generic strategy is this?", o: ["Differentiation", "Focus", "Cost leadership", "Diversification"], a: 2, e: "Offering the lowest prices through tight cost control is Cost leadership." },
      { q: "15. A report that lists only the expenses exceeding the budget by more than 10% is a(n):", o: ["Scheduled report", "Exception report", "On-demand report", "Drill-down report"], a: 1, e: "Exception reports highlight only items outside expected thresholds." },
      { q: "16. The same student appears twice in a database with two different student numbers. Which data quality dimension is violated?", o: ["Timeliness", "Validity", "Completeness", "Uniqueness"], a: 3, e: "Uniqueness requires that there are no duplicate records for the same entity." }
    ],
    tf: [
      { q: "1. An information system consists only of computers and software.", a: false, e: "False — An IS also includes data, networks, people, and processes." },
      { q: "2. A business process has a start and an end and produces a result of value.", a: true, e: "True — A business process transforms inputs into a valuable result with a clear start and end." },
      { q: "3. A management information system makes decisions in place of managers.", a: false, e: "False — MIS produces summary reports to support managers; humans make the decisions." },
      { q: "4. A decision support system is mainly designed for routine, structured decisions.", a: false, e: "False — DSS is designed for non-routine, semi-structured/unstructured problems." },
      { q: "5. An advantage that depends only on software that any rival can buy is easy to copy.", a: true, e: "True — Software alone is easy to copy; lasting advantage relies on data, skilled staff, and processes." },
      { q: "6. Buying new technology automatically improves organisational performance.", a: false, e: "False — Performance improves only when aligned with goals, clean data, processes, and training." }
    ],
    short: [
      { q: "1. Give two examples of information systems you use in daily life. For each one, state what you give it (input) and what it gives you back (output).", k: ["input", "output", "atm", "portal", "bank", "app", "registration", "shop", "id"], m: "Example 1: University Registration System — Input: Student ID and chosen courses; Output: Confirmed timetable and fee statement. Example 2: Mobile Banking / ATM — Input: PIN, recipient account, amount; Output: Receipt and updated balance." },
      { q: "2. List the six components of an information system.", k: ["hardware", "software", "data", "network", "people", "process"], m: "1. Hardware, 2. Software, 3. Data, 4. Networks, 5. People, 6. Processes." },
      { q: "3. State two differences between a transaction processing system (TPS) and a management information system (MIS).", k: ["operational", "middle", "detail", "summar", "receipt", "report", "daily", "monitor"], m: "1. TPS records detailed day-to-day transactions as they happen, whereas MIS summarises those details into periodic reports. 2. TPS is used by operational staff (output: receipts/confirmations), whereas MIS is used by middle managers for monitoring and control (output: summary/exception reports)." },
      { q: "4. Explain how an information system can improve a business process. Give two benefits and one example.", k: ["speed", "accura", "cost", "control", "error", "fast", "registration", "order", "paper"], m: "Benefits: (1) Higher speed — tasks finish in minutes instead of days; (2) Greater accuracy — automatic checks catch errors early (also lower cost & better control). Example: Online course registration checks prerequisites automatically and saves in the database in minutes instead of queuing for paper forms." },
      { q: "5. Explain why poor data quality is dangerous for decision-making. Give one example.", k: ["garbage", "wrong", "report", "decision", "stock", "duplicate", "price", "outdated", "error"], m: "Because data feeds every report, dashboard, and analysis (Garbage In, Garbage Out), errors spread and mislead managers into wrong decisions. Example: An incorrect stock count causes customer orders to be cancelled, or an outdated price list causes invoice disputes." }
    ],
    caseText: "Nile Medical Supplies distributes medical equipment to clinics. The company keeps customer details in the Sales department, stock figures in the Stores department and invoices in the Finance department, each in a separate spreadsheet. Managers complain that the stock figures in Sales and Stores do not match, that monthly reports arrive late because the data has to be combined by hand, and that the sales team cannot see what a customer ordered or complained about before. The owner also wants to open a new branch and is not sure where.",
    caseParts: [
      { q: "(a) Identify two problems caused by the separate systems.", k: ["conflicting", "duplicate", "late", "slow", "match", "hand", "manual", "complain"], m: "1. Conflicting data: stock figures in Sales and Stores do not match. 2. Slow decisions / late reports: monthly reports arrive late because spreadsheets must be combined manually (also duplicate data across departments)." },
      { q: "(b) Which type of system would solve the problem of duplicate and conflicting data? Explain how.", k: ["erp", "enterprise resource planning", "shared database", "one database", "real-time"], m: "An Enterprise Resource Planning (ERP) system. It connects Sales, Stores, and Finance using one shared database so everyone updates and sees the same data in real time without retyping." },
      { q: "(c) Which type of system would let the sales team see each customer's previous orders and complaints? State one benefit.", k: ["crm", "customer relationship", "profile", "loyalty", "service", "support"], m: "A Customer Relationship Management (CRM) system. Benefit: It keeps one complete profile for each customer, enabling faster, better customer service and higher customer loyalty." },
      { q: "(d) Is the decision about where to open the new branch structured or unstructured? Give a reason, and name one information system or tool that would support it.", k: ["unstructured", "routine", "rule", "dss", "ess", "bi", "decision support", "what-if"], m: "Unstructured decision — because it is a non-routine, strategic choice with no fixed formula or rule, requiring external market data and judgement. Supporting system: A Decision Support System (DSS) for comparing locations/what-if scenarios, or an ESS / BI dashboard." }
    ]
  },

  // -------------------- EXAM 2: CL 2 & CL 3 --------------------
  {
    id: 2,
    title: "Exam 2: Basic Concepts & IS Components",
    arTitle: "الامتحان 2: المفاهيم الأساسية ومكونا
