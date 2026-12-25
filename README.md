<!DOCTYPE html>
<html lang="ar" dir="rtl">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <meta name="description" content="سياسة الخصوصية لتطبيق مَدار للإدارة المالية الشخصية المحلية — Privacy Policy for Madar Offline Personal Finance App">
  <meta name="theme-color" content="#32184F">
  <title>سياسة الخصوصية — مَدار | Privacy Policy — Madar</title>
  <script>
    (function () {
      var root = document.documentElement;
      root.classList.add('js-enabled');

      var lang = 'ar';
      var hash = (window.location.hash || '').toLowerCase();
      if (hash === '#en' || hash.indexOf('#en-') === 0) {
        lang = 'en';
      } else if (hash === '#ar' || hash.indexOf('#ar-') === 0) {
        lang = 'ar';
      } else {
        try {
          var savedLang = window.localStorage.getItem('madar_policy_lang');
          if (savedLang === 'en' || savedLang === 'ar') lang = savedLang;
        } catch (e) {}
      }
      root.dataset.lang = lang;
      root.lang = lang;
      root.dir = lang === 'ar' ? 'rtl' : 'ltr';

      var theme = 'light';
      try {
        var savedTheme = window.localStorage.getItem('madar_policy_theme');
        if (savedTheme === 'dark' || savedTheme === 'light') {
          theme = savedTheme;
        } else if (window.matchMedia && window.matchMedia('(prefers-color-scheme: dark)').matches) {
          theme = 'dark';
        }
      } catch (e) {}
      root.dataset.theme = theme;
    })();
  </script>
  <style>
    :root {
      --bg: #F8F5ED;
      --surface: #FFFFFF;
      --surface-alt: #F1ECE1;
      --header-bg: rgba(248, 245, 237, 0.88);
      --primary: #32184F;
      --primary-mid: #4B2774;
      --primary-soft: rgba(50, 24, 79, 0.06);
      --gold: #D8AE53;
      --gold-text: #866114;
      --gold-soft: rgba(216, 174, 83, 0.14);
      --text: #1E132B;
      --text-muted: #5A4E69;
      --border: rgba(50, 24, 79, 0.12);
      --shadow: 0 12px 32px rgba(50, 24, 79, 0.07);
      --radius-lg: 20px;
      --radius-md: 14px;
      --radius-sm: 10px;
    }

    html[data-theme="dark"] {
      --bg: #140C1F;
      --surface: #1F1430;
      --surface-alt: #281A3D;
      --header-bg: rgba(20, 12, 31, 0.88);
      --primary: #D8AE53;
      --primary-mid: #4A2570;
      --primary-soft: rgba(216, 174, 83, 0.09);
      --gold: #D8AE53;
      --gold-text: #ECCB7F;
      --gold-soft: rgba(216, 174, 83, 0.14);
      --text: #F6F2EA;
      --text-muted: #C6BBD5;
      --border: rgba(216, 174, 83, 0.22);
      --shadow: 0 14px 36px rgba(0, 0, 0, 0.38);
    }

    * {
      box-sizing: border-box;
    }

    html {
      scroll-behavior: smooth;
    }

    body {
      margin: 0;
      background-color: var(--bg);
      color: var(--text);
      font-family: "IBM Plex Sans Arabic", "SF Pro Arabic", "Segoe UI", "Noto Sans Arabic", system-ui, -apple-system, Tahoma, Arial, sans-serif;
      line-height: 1.75;
      -webkit-font-smoothing: antialiased;
      transition: background-color 0.25s ease, color 0.25s ease;
    }

    a {
      color: var(--gold-text);
      text-decoration: underline;
      text-underline-offset: 3px;
    }

    a:hover {
      opacity: 0.85;
    }

    code {
      font-family: ui-monospace, SFMono-Regular, Menlo, Monaco, Consolas, "Liberation Mono", monospace;
      font-size: 0.86em;
      direction: ltr;
      unicode-bidi: isolate;
      background: var(--primary-soft);
      color: var(--text);
      padding: 0.12em 0.45em;
      border-radius: 6px;
      border: 1px solid var(--border);
      word-break: break-word;
    }

    .container {
      width: min(1080px, calc(100% - 2rem));
      margin-inline: auto;
    }

    /* Sticky Top Navigation */
    .topbar {
      position: sticky;
      top: 0;
      z-index: 50;
      background: var(--header-bg);
      backdrop-filter: blur(14px);
      -webkit-backdrop-filter: blur(14px);
      border-bottom: 1px solid var(--border);
    }

    .topbar-inner {
      display: flex;
      align-items: center;
      justify-content: space-between;
      gap: 0.75rem;
      padding-block: 0.75rem;
      flex-wrap: wrap;
    }

    .brand {
      display: flex;
      align-items: center;
      gap: 0.7rem;
      text-decoration: none;
      color: var(--text);
      font-weight: 700;
      font-size: 1.05rem;
    }

    .brand svg {
      width: 38px;
      height: 38px;
      flex-shrink: 0;
      display: block;
    }

    .brand-meta {
      display: flex;
      flex-direction: column;
      line-height: 1.25;
    }

    .brand-sub {
      font-size: 0.75rem;
      font-weight: 500;
      color: var(--text-muted);
    }

    .controls {
      display: flex;
      align-items: center;
      gap: 0.5rem;
    }

    .lang-switch {
      display: inline-flex;
      background: var(--surface-alt);
      border: 1px solid var(--border);
      border-radius: 999px;
      padding: 3px;
    }

    html:not(.js-enabled) .controls {
      display: none;
    }

    .lang-btn {
      border: 0;
      background: transparent;
      color: var(--text-muted);
      font-family: inherit;
      font-size: 0.85rem;
      font-weight: 600;
      padding: 0.35rem 0.85rem;
      border-radius: 999px;
      cursor: pointer;
      transition: all 0.2s ease;
    }

    .lang-btn[aria-pressed="true"] {
      background: #32184F;
      color: #F8F5ED;
      box-shadow: 0 2px 8px rgba(50, 24, 79, 0.25);
    }

    html[data-theme="dark"] .lang-btn[aria-pressed="true"] {
      background: var(--gold);
      color: #1A0F28;
    }

    .icon-btn {
      display: inline-flex;
      align-items: center;
      justify-content: center;
      gap: 0.35rem;
      border: 1px solid var(--border);
      background: var(--surface);
      color: var(--text);
      font-family: inherit;
      font-size: 0.85rem;
      font-weight: 600;
      height: 36px;
      padding-inline: 0.75rem;
      border-radius: 999px;
      cursor: pointer;
      transition: border-color 0.2s ease, transform 0.15s ease;
    }

    .icon-btn:hover {
      border-color: var(--gold);
    }

    /* Language visibility */
    html.js-enabled[data-lang="ar"] #policy-en {
      display: none;
    }

    html.js-enabled[data-lang="en"] #policy-ar {
      display: none;
    }

    html:not(.js-enabled) #policy-en {
      margin-top: 3rem;
      padding-top: 2rem;
      border-top: 2px dashed var(--border);
    }

    /* Main Policy Wrapper */
    main {
      padding-block: 1.75rem 3.5rem;
    }

    /* Hero Banner */
    .hero {
      position: relative;
      overflow: hidden;
      background: linear-gradient(135deg, #32184F 0%, #4A2570 65%, #3A1D5C 100%);
      color: #F8F5ED;
      border-radius: var(--radius-lg);
      padding: clamp(1.5rem, 3.5vw, 2.5rem);
      box-shadow: var(--shadow);
      border: 1px solid rgba(216, 174, 83, 0.35);
      margin-bottom: 1.5rem;
    }

    .hero::after {
      content: "";
      position: absolute;
      inset-inline-end: -60px;
      top: -60px;
      width: 240px;
      height: 240px;
      border-radius: 50%;
      background: radial-gradient(circle, rgba(216, 174, 83, 0.22) 0%, rgba(216, 174, 83, 0) 70%);
      pointer-events: none;
    }

    .hero-badge {
      display: inline-flex;
      align-items: center;
      gap: 0.45rem;
      padding: 0.3rem 0.8rem;
      border-radius: 999px;
      font-size: 0.8rem;
      font-weight: 600;
      color: #F4D891;
      background: rgba(216, 174, 83, 0.14);
      border: 1px solid rgba(216, 174, 83, 0.35);
      margin-bottom: 0.9rem;
    }

    .hero h1 {
      margin: 0 0 0.55rem;
      font-size: clamp(1.55rem, 3vw, 2.25rem);
      line-height: 1.3;
      font-weight: 800;
      letter-spacing: -0.01em;
    }

    .hero-lead {
      margin: 0 0 1.25rem;
      color: rgba(248, 245, 237, 0.88);
      max-width: 68ch;
      font-size: 0.98rem;
    }

    .meta-row {
      display: flex;
      flex-wrap: wrap;
      gap: 0.65rem 1.25rem;
      padding-top: 1rem;
      border-top: 1px solid rgba(216, 174, 83, 0.24);
      font-size: 0.88rem;
      color: rgba(248, 245, 237, 0.9);
    }

    .meta-item strong {
      color: #EBC874;
      font-weight: 600;
    }

    /* Quick Highlights Grid */
    .highlights {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(210px, 1fr));
      gap: 0.9rem;
      margin-bottom: 1.75rem;
    }

    .highlight-card {
      background: var(--surface);
      border: 1px solid var(--border);
      border-radius: var(--radius-md);
      padding: 1rem 1.1rem;
      box-shadow: 0 4px 16px rgba(50, 24, 79, 0.04);
    }

    .highlight-card .hl-label {
      display: flex;
      align-items: center;
      gap: 0.45rem;
      font-size: 0.9rem;
      font-weight: 700;
      color: var(--primary);
      margin-bottom: 0.3rem;
    }

    .highlight-card p {
      margin: 0;
      font-size: 0.84rem;
      color: var(--text-muted);
      line-height: 1.55;
    }

    /* Two-column Content Layout */
    .content-grid {
      display: grid;
      grid-template-columns: 1fr;
      gap: 1.5rem;
      align-items: start;
    }

    @media (min-width: 900px) {
      .content-grid {
        grid-template-columns: 260px minmax(0, 1fr);
      }
    }

    .toc {
      background: var(--surface);
      border: 1px solid var(--border);
      border-radius: var(--radius-md);
      padding: 1.1rem;
      box-shadow: 0 4px 18px rgba(50, 24, 79, 0.04);
    }

    @media (min-width: 900px) {
      .toc {
        position: sticky;
        top: 84px;
      }
    }

    .toc-title {
      margin: 0 0 0.7rem;
      font-size: 0.86rem;
      font-weight: 700;
      color: var(--gold-text);
      text-transform: uppercase;
      letter-spacing: 0.03em;
    }

    .toc ol {
      margin: 0;
      padding: 0;
      list-style: none;
      display: flex;
      flex-direction: column;
      gap: 0.25rem;
    }

    .toc a {
      display: block;
      text-decoration: none;
      color: var(--text-muted);
      font-size: 0.84rem;
      line-height: 1.4;
      padding: 0.32rem 0.55rem;
      border-radius: 8px;
      transition: background-color 0.15s ease, color 0.15s ease;
    }

    .toc a:hover {
      background: var(--primary-soft);
      color: var(--text);
    }

    /* Policy Cards */
    .sections {
      display: flex;
      flex-direction: column;
      gap: 1rem;
    }

    .section-card {
      background: var(--surface);
      border: 1px solid var(--border);
      border-radius: var(--radius-md);
      padding: clamp(1.15rem, 2.5vw, 1.6rem);
      box-shadow: 0 4px 16px rgba(50, 24, 79, 0.04);
      scroll-margin-top: 88px;
    }

    .section-card.billing-card {
      border-inline-start: 4px solid var(--gold);
      background: linear-gradient(180deg, var(--gold-soft) 0%, var(--surface) 44%);
    }

    .section-header {
      display: flex;
      align-items: center;
      flex-wrap: wrap;
      gap: 0.65rem;
      margin-bottom: 0.75rem;
    }

    .section-num {
      display: inline-flex;
      align-items: center;
      justify-content: center;
      width: 28px;
      height: 28px;
      border-radius: 8px;
      background: #32184F;
      color: #F4D891;
      font-size: 0.82rem;
      font-weight: 700;
      flex-shrink: 0;
    }

    html[data-theme="dark"] .section-num {
      background: rgba(216, 174, 83, 0.18);
      color: #F4D891;
      border: 1px solid rgba(216, 174, 83, 0.35);
    }

    .section-card h2 {
      margin: 0;
      font-size: 1.1rem;
      font-weight: 700;
      color: var(--text);
      line-height: 1.35;
    }

    .pill-tag {
      font-size: 0.72rem;
      font-weight: 700;
      color: var(--gold-text);
      background: var(--gold-soft);
      border: 1px solid rgba(216, 174, 83, 0.45);
      padding: 0.18rem 0.6rem;
      border-radius: 999px;
      direction: ltr;
      unicode-bidi: isolate;
    }

    .section-card p {
      margin: 0 0 0.75rem;
      color: var(--text);
      font-size: 0.94rem;
    }

    .section-card p:last-child {
      margin-bottom: 0;
    }

    .section-card ul {
      margin: 0.4rem 0 0;
      padding-inline-start: 1.3rem;
      display: flex;
      flex-direction: column;
      gap: 0.5rem;
    }

    .section-card li {
      font-size: 0.93rem;
      color: var(--text);
    }

    .section-card li strong {
      color: var(--primary);
    }

    .note-box {
      margin-top: 0.85rem;
      padding: 0.85rem 1rem;
      border-radius: var(--radius-sm);
      background: var(--surface-alt);
      border: 1px solid var(--border);
      font-size: 0.88rem;
      color: var(--text-muted);
    }

    /* Footer */
    footer {
      border-top: 1px solid var(--border);
      padding-block: 1.5rem 2.25rem;
      color: var(--text-muted);
      font-size: 0.85rem;
    }

    .footer-inner {
      display: flex;
      align-items: center;
      justify-content: space-between;
      flex-wrap: wrap;
      gap: 0.75rem;
    }

    .back-top {
      display: inline-flex;
      align-items: center;
      gap: 0.35rem;
      text-decoration: none;
      color: var(--text);
      font-weight: 600;
      padding: 0.35rem 0.75rem;
      border: 1px solid var(--border);
      border-radius: 999px;
      background: var(--surface);
    }

    .back-top:hover {
      border-color: var(--gold);
    }

    @media print {
      .topbar, .toc, .back-top {
        display: none !important;
      }
      body {
        background: #FFFFFF;
        color: #111111;
      }
      .hero {
        background: #32184F !important;
        -webkit-print-color-adjust: exact;
        print-color-adjust: exact;
        box-shadow: none;
      }
      .section-card, .highlight-card {
        box-shadow: none;
        break-inside: avoid;
      }
      .content-grid {
        grid-template-columns: 1fr;
      }
    }
  </style>
</head>
<body id="top">

  <header class="topbar">
    <div class="container topbar-inner">
      <a href="#top" class="brand" aria-label="Madar Privacy Policy">
        <svg viewBox="0 0 40 40" fill="none" xmlns="http://www.w3.org/2000/svg" aria-hidden="true">
          <rect width="40" height="40" rx="11" fill="#32184F"/>
          <rect x="2" y="2" width="36" height="36" rx="9.5" stroke="#D8AE53" stroke-opacity="0.45" stroke-width="1.2"/>
          <circle cx="20" cy="20" r="12.5" stroke="#D8AE53" stroke-width="1.8" stroke-dasharray="56 24" stroke-linecap="round"/>
          <rect x="12" y="15" width="16" height="10.5" rx="2.6" fill="#F8F5ED"/>
          <rect x="12" y="17.8" width="16" height="2.4" fill="#D8AE53"/>
          <circle cx="24" cy="22.6" r="1.2" fill="#32184F"/>
        </svg>
        <div class="brand-meta">
          <span>مَدار · Madar</span>
          <span class="brand-sub">سياسة الخصوصية / Privacy Policy</span>
        </div>
      </a>

      <div class="controls">
        <div class="lang-switch" role="group" aria-label="Language switcher">
          <button type="button" class="lang-btn" data-set-lang="ar" aria-pressed="true">العربية</button>
          <button type="button" class="lang-btn" data-set-lang="en" aria-pressed="false">English</button>
        </div>
        <button type="button" class="icon-btn" id="themeToggle" aria-label="Toggle dark mode">
          <span id="themeIcon" aria-hidden="true">🌙</span>
        </button>
      </div>
    </div>
  </header>

  <main class="container">

    <!-- ==================== ARABIC POLICY ==================== -->
    <article id="policy-ar" lang="ar" dir="rtl">
      <section class="hero">
        <div class="hero-badge">خصوصية محلية بالكامل · Offline-First</div>
        <h1>سياسة الخصوصية — تطبيق مَدار (Madar)</h1>
        <p class="hero-lead">توضح هذه الصفحة كيف يتعامل تطبيق مَدار للإدارة المالية الشخصية مع بياناتك على نظام أندرويد، بما في ذلك التخزين المحلي الكامل وعمليات الشراء الاختيارية داخل التطبيق عبر Google Play Billing.</p>
        <div class="meta-row">
          <div class="meta-item"><strong>تاريخ السريان وآخر تحديث:</strong> 25 ديسمبر 2026</div>
          <div class="meta-item"><strong>المطوّر:</strong> علي كليبي (Ali Kulaibi) — المملكة العربية السعودية</div>
          <div class="meta-item"><strong>المنصة:</strong> Android (Google Play)</div>
        </div>
      </section>

      <section class="highlights" aria-label="ملخص سريع للخصوصية">
        <div class="highlight-card">
          <div class="hl-label">🔒 بياناتك على جهازك فقط</div>
          <p>تُحفظ المعاملات والحسابات محلياً عبر قاعدة <code>Drift</code> دون خوادم سحابية أو إنشاء حساب.</p>
        </div>
        <div class="highlight-card">
          <div class="hl-label">💳 دفع آمن عبر Google Play</div>
          <p>لا يطّلع التطبيق ولا يحتفظ بأي أرقام بطاقات بنكية؛ تتم المدفوعات حصرياً عبر Google Play Billing.</p>
        </div>
        <div class="highlight-card">
          <div class="hl-label">🚫 دون إعلانات أو تتبّع</div>
          <p>خالٍ من حزم الإعلانات، وأدوات التحليلات السحابية، وتقارير الأعطال التي ترسل بيانات للخارج.</p>
        </div>
        <div class="highlight-card">
          <div class="hl-label">✋ تحكم كامل في المسح</div>
          <p>يمكنك حذف أي سجل داخل التطبيق أو مسح بيانات التخزين أو إلغاء التثبيت في أي وقت.</p>
        </div>
      </section>

      <div class="content-grid">
        <nav class="toc" aria-label="محتويات السياسة">
          <p class="toc-title">محتويات السياسة</p>
          <ol>
            <li><a href="#ar-s1">1. مقدمة</a></li>
            <li><a href="#ar-s2">2. المبدأ الأساسي: الخصوصية المحلية</a></li>
            <li><a href="#ar-s3">3. البيانات وكيفية تخزينها</a></li>
            <li><a href="#ar-s4">4. عمليات الشراء (Google Play Billing)</a></li>
            <li><a href="#ar-s5">5. الصلاحيات التي لا يطلبها التطبيق</a></li>
            <li><a href="#ar-s6">6. كيفية استخدام البيانات</a></li>
            <li><a href="#ar-s7">7. مشاركة البيانات والأطراف الثالثة</a></li>
            <li><a href="#ar-s8">8. الاحتفاظ بالبيانات وحذفها</a></li>
            <li><a href="#ar-s9">9. الأمان وحماية المعلومات</a></li>
            <li><a href="#ar-s10">10. خصوصية الأطفال</a></li>
            <li><a href="#ar-s11">11. إخلاء المسؤولية عن البنوك</a></li>
            <li><a href="#ar-s12">12. التعديلات والتواصل</a></li>
          </ol>
        </nav>

        <div class="sections">
          <section class="section-card" id="ar-s1">
            <div class="section-header">
              <span class="section-num">1</span>
              <h2>مقدمة</h2>
            </div>
            <p>توضح سياسة الخصوصية هذه كيفية تعامل تطبيق <strong>مَدار (Madar)</strong> للإدارة المالية الشخصية مع معلوماتك عند استخدام التطبيق على نظام أندرويد. صُمّم التطبيق ليعمل محلياً بالكامل دون اتصال بالإنترنت (Offline-First)، بحيث تبقى بياناتك المالية تحت سيطرتك الكاملة على جهازك الشخصي.</p>
          </section>

          <section class="section-card" id="ar-s2">
            <div class="section-header">
              <span class="section-num">2</span>
              <h2>المبدأ الأساسي: الخصوصية المحلية الكاملة</h2>
            </div>
            <p>لا يتطلب تطبيق <strong>مَدار</strong> إنشاء حساب أو تسجيل دخول، ولا يمتلك خوادم سحابية لجمع بياناتك المالية أو مزامنتها أو تخزينها. لا يقوم التطبيق بإرسال معاملاتك المالية أو أرصدتك أو نصوص رسائلك أو كشوف حساباتك إلى المطوّر أو إلى أي جهة خارجية.</p>
          </section>

          <section class="section-card" id="ar-s3">
            <div class="section-header">
              <span class="section-num">3</span>
              <h2>البيانات التي يعالجها التطبيق وكيفية تخزينها</h2>
            </div>
            <p>يعالج التطبيق البيانات التي تُدخلها أو تختارها بنفسك فقط، وتُحفظ محلياً داخل مساحة التطبيق الخاصة على جهازك:</p>
            <ul>
              <li><strong>السجلات المالية وتعدد العملات:</strong> تفاصيل المعاملات، التصنيفات، الميزانيات، الحسابات، والأرصدة (بما يشمل عملات متعددة مثل الريال السعودي <code>SAR</code> والدولار الأمريكي <code>USD</code>) تُخزّن محلياً على جهازك باستخدام قاعدة بيانات <code>Drift (SQLite)</code>.</li>
              <li><strong>تفضيلات التطبيق وملفات الاستيراد:</strong> تُحفظ إعدادات الواجهة وملفات مطابقة أعمدة الكشوف المستوردة محلياً باستخدام آلية تفضيلات الجهاز <code>SharedPreferences</code>.</li>
              <li><strong>استيراد كشوف الحساب (<code>.csv</code> و<code>.xlsx</code>):</strong> عند اختيار ملف كشف حساب عبر منتقي الملفات الرسمي للنظام، يقرأ التطبيق محتوى الملف محلياً على جهازك فقط لتحويله إلى معاملات منظّمة، ولا يرفع الملف الأصلي أو يحتفظ بنسخة منه خارج الجهاز.</li>
              <li><strong>لصق الرسائل والمشاركة عبر أندرويد:</strong> عند لصق نص رسالة مالية يدوياً أو إرسال نص إلى التطبيق عبر قائمة المشاركة في أندرويد (Android Share)، يُحلّل النص محلياً داخل الجهاز لاستخراج بيانات العملية المالية فقط.</li>
              <li><strong>الكشف التلقائي من الحافظة (Clipboard):</strong> في حال تفعيل ميزة الكشف التلقائي من الحافظة عند فتح التطبيق، يقرأ التطبيق محتوى الحافظة مؤقتاً ومحلياً على الجهاز للتحقق مما إذا كان يطابق نمط رسالة بنكية أو مالية قابلة للتحليل؛ ولا يُخزّن أو يُرسل التطبيق أي محتوى آخر في الحافظة لا يتعلق بالميزة.</li>
            </ul>
          </section>

          <section class="section-card billing-card" id="ar-s4">
            <div class="section-header">
              <span class="section-num">4</span>
              <h2>عمليات الشراء داخل التطبيق عبر Google Play Billing</h2>
              <span class="pill-tag">Google Play Billing</span>
            </div>
            <p>يتيح تطبيق <strong>مَدار</strong> ميزات مدفوعة اختيارية (مثل باقة <strong>مَدار Pro</strong> لفتح عدة حسابات والتقارير المتقدمة عبر شراء غير استهلاكي لمرة واحدة مثل <code>madar_pro_lifetime</code>، أو أي خيارات ترقية أخرى قد تُعرض مستقبلاً داخل المتجر).</p>
            <ul>
              <li><strong>معالجة الدفع حصرياً عبر Google Play:</strong> تتم جميع عمليات الدفع والفوترة مباشرةً عبر نظام <strong>Google Play Billing</strong> التابع لشركة Google، وتخضع لسياسة خصوصية Google وشروط متجر Google Play. يمكنك مراجعة <a href="https://policies.google.com/privacy" target="_blank" rel="noopener noreferrer">سياسة خصوصية Google</a> لمزيد من التفاصيل.</li>
              <li><strong>عدم الوصول إلى بيانات البطاقات:</strong> لا يجمع تطبيق مَدار ولا المطوّر ولا يعالجان أو يخزّنان أرقام بطاقتك الائتمانية أو البنكية، أو رمز التحقق (CVV)، أو عنوان الفوترة، أو بيانات حسابك البنكي.</li>
              <li><strong>التحقق من الصلاحية والاستعادة:</strong> يستخدم التطبيق مكتبة الفوترة الرسمية <code>in_app_purchase</code> للتحقق من حالة الشراء أو استعادة المشتريات المرتبطة بحسابك في Google Play (عند استخدام خيار <strong>استعادة المشتريات</strong>)، ولا يستخدم حالياً منصات وساطة خارجية لإدارة الاشتراكات أو تحليلات الدفع.</li>
              <li><strong>الحفظ المحلي لحالة التفعيل:</strong> تُحفظ حالة تفعيل نسخة <strong>Pro</strong> محلياً على جهازك حتى تواصل استخدام الميزات المشتراة دون إنترنت؛ وعند توفر اتصال بالإنترنت قد يعيد التطبيق التحقق من حالة الملكية مباشرةً مع متجر Google Play.</li>
              <li><strong>الإيصالات والاسترداد:</strong> تُدار الفواتير، وطلبات استرداد الأموال، والنزاعات المالية مباشرةً عبر متجر Google Play وفق سياسات الاسترداد المعتمدة لدى Google.</li>
            </ul>
          </section>

          <section class="section-card" id="ar-s5">
            <div class="section-header">
              <span class="section-num">5</span>
              <h2>الصلاحيات التي لا يطلبها التطبيق</h2>
            </div>
            <p>حرصاً على تقليل الصلاحيات للحد الأدنى اللازم، لا يطلب الإصدار الحالي من تطبيق <strong>مَدار</strong>:</p>
            <ul>
              <li>صلاحية قراءة أو اعتراض صندوق الرسائل القصيرة مباشرةً (<code>READ_SMS</code> أو <code>RECEIVE_SMS</code>).</li>
              <li>صلاحية الوصول الشامل لجميع ملفات الجهاز (<code>MANAGE_EXTERNAL_STORAGE</code>).</li>
              <li>صلاحيات الموقع الجغرافي، أو جهات الاتصال، أو الكاميرا، أو الميكروفون.</li>
              <li>أي حزم إعلانات، أو معرّفات تتبع، أو أدوات تحليلات سحابية أو تقارير أعطال خارجية ترسل بيانات عنك.</li>
            </ul>
            <div class="note-box">
              ملاحظة تقنية: قد يشتمل الإصدار المدعوم بـ Google Play Billing على صلاحية الفوترة القياسية <code>com.android.vending.BILLING</code>، وهي مخصّصة حصرياً للتواصل مع متجر Google Play لإتمام عمليات الشراء الاختيارية واستعادتها.
            </div>
          </section>

          <section class="section-card" id="ar-s6">
            <div class="section-header">
              <span class="section-num">6</span>
              <h2>كيفية استخدام البيانات</h2>
            </div>
            <p>تُستخدم البيانات المحفوظة على جهازك حصرياً لتشغيل وظائف التطبيق المحلية، مثل تحليل الرسائل المالية، وتصفية الرسائل غير المالية، ومنع تكرار العمليات المستوردة، وعرض التقارير والميزانيات ومتابعة النفقات بالعملات التي تختارها.</p>
          </section>

          <section class="section-card" id="ar-s7">
            <div class="section-header">
              <span class="section-num">7</span>
              <h2>مشاركة البيانات والأطراف الثالثة</h2>
            </div>
            <p>لا يبيع تطبيق <strong>مَدار</strong> بياناتك، ولا يؤجرها، ولا يشاركها مع أي طرف ثالث. يُرجى ملاحظة أن عملية تنزيل التطبيق وتحديثاته وعمليات الشراء الاختيارية داخل التطبيق عبر متجر Google Play تخضع لسياسة خصوصية Google.</p>
            <p>كما أن أي نسخ احتياطي على مستوى نظام التشغيل (مثل النسخ الاحتياطي التلقائي لحساب Google إن كان مفعّلاً في إعدادات جهازك) أو أي ملفات تختار أنت تصديرها ومشاركتها خارج التطبيق تخضع لإعدادات جهازك وسياسات التطبيقات أو الخدمات التي تشاركها معها.</p>
          </section>

          <section class="section-card" id="ar-s8">
            <div class="section-header">
              <span class="section-num">8</span>
              <h2>الاحتفاظ بالبيانات وحذفها وتحكم المستخدم</h2>
            </div>
            <p>تبقى بياناتك مخزّنة محلياً على جهازك للمدة التي تختارها فقط. يمكنك في أي وقت تعديل السجلات أو حذفها من داخل التطبيق، أو مسح جميع بيانات التطبيق من إعدادات أندرويد (مسح بيانات التخزين)، أو إزالة تثبيت التطبيق لحذف قاعدته المحلية بالكامل. ونظراً لعدم وجود خوادم أو حسابات سحابية، لا يحتفظ المطوّر بأي نسخ من بياناتك ولا يتطلب حذفها تقديم طلب خارجي.</p>
          </section>

          <section class="section-card" id="ar-s9">
            <div class="section-header">
              <span class="section-num">9</span>
              <h2>الأمان وحماية المعلومات</h2>
            </div>
            <p>يعتمد تطبيق <strong>مَدار</strong> على بيئة التخزين المعزولة الخاصة بنظام أندرويد لحماية البيانات المحلية. ويُنصح بتفعيل قفل الشاشة أو المصادقة الحيوية على جهازك وحفظ أي ملفات كشوف حساب أو نسخ مصدّرة في مكان آمن. وبما أن المطوّر لا يصل إلى بياناتك، فلا يمكنه استرجاعها في حال حذف التطبيق أو فقدان الجهاز دون وجود نسخة احتياطية أنشأتها مسبقاً.</p>
          </section>

          <section class="section-card" id="ar-s10">
            <div class="section-header">
              <span class="section-num">10</span>
              <h2>خصوصية الأطفال</h2>
            </div>
            <p>هذا التطبيق أداة شخصية لإدارة الميزانية والمصاريف وليس موجّهاً للأطفال دون سن 13 عاماً، ولا يجمع التطبيق عمداً أي بيانات شخصية من الأطفال.</p>
          </section>

          <section class="section-card" id="ar-s11">
            <div class="section-header">
              <span class="section-num">11</span>
              <h2>إخلاء المسؤولية عن البنوك والجهات المالية</h2>
            </div>
            <p>تطبيق <strong>مَدار</strong> أداة مستقلة لتتبع النفقات الشخصية، وليس تابعاً أو معتمداً أو مرتبطاً تقنياً بأي بنك سعودي أو دولي أو بالبنك المركزي السعودي (ساما). كما لا يقدّم التطبيق خدمات مصرفية مرخّصة، أو قروضاً، أو استشارات استثمارية، ولا يتصل بحساباتك البنكية مباشرةً.</p>
          </section>

          <section class="section-card" id="ar-s12">
            <div class="section-header">
              <span class="section-num">12</span>
              <h2>التعديلات على هذه السياسة والتواصل</h2>
            </div>
            <p>قد نحدّث سياسة الخصوصية هذه عند إضافة ميزات جديدة أو تغييرات تنظيمية (مثل إضافة المزامنة السحابية أو قراءة البطاقات عبر NFC أو التحليلات أو مزوّدي دفع/فوترة إضافيين مستقبلاً)، وفي هذه الحالة سيتم نشر النسخة المحدّثة هنا وتحديث تاريخ السريان وإقرار أمان البيانات في متجر Google Play قبل تفعيل أي ميزة جديدة تنقل أو تعالج بيانات إضافية.</p>
            <div class="note-box">
              لأي استفسار حول سياسة الخصوصية أو التطبيق، يمكنك التواصل مع المطوّر <strong>علي كليبي (Ali Kulaibi)</strong> عبر البريد الإلكتروني للدعم المدرج في صفحة تطبيق <strong>مَدار</strong> على متجر Google Play.
            </div>
          </section>
        </div>
      </div>
    </article>

    <!-- ==================== ENGLISH POLICY ==================== -->
    <article id="policy-en" lang="en" dir="ltr">
      <section class="hero">
        <div class="hero-badge">Offline-First Privacy · Local Storage</div>
        <h1>Privacy Policy — Madar App (مَدار)</h1>
        <p class="hero-lead">This page explains how Madar, an offline-first personal finance app for Android, handles your data on your device, including optional in-app purchases processed through Google Play Billing.</p>
        <div class="meta-row">
          <div class="meta-item"><strong>Effective Date &amp; Last Updated:</strong> December 25, 2026</div>
          <div class="meta-item"><strong>Developer:</strong> Ali Kulaibi — Saudi Arabia</div>
          <div class="meta-item"><strong>Platform:</strong> Android (Google Play)</div>
        </div>
      </section>

      <section class="highlights" aria-label="Privacy quick summary">
        <div class="highlight-card">
          <div class="hl-label">🔒 On-Device Storage Only</div>
          <p>Transactions and accounts stay locally in <code>Drift</code> with no remote servers or sign-in required.</p>
        </div>
        <div class="highlight-card">
          <div class="hl-label">💳 Google Play Billing</div>
          <p>Madar never sees or stores payment card details; purchases are handled exclusively by Google Play.</p>
        </div>
        <div class="highlight-card">
          <div class="hl-label">🚫 Zero Ads or Trackers</div>
          <p>No third-party ad SDKs, tracking IDs, cloud analytics, or remote crash-reporting tools.</p>
        </div>
        <div class="highlight-card">
          <div class="hl-label">✋ Full Deletion Control</div>
          <p>Edit or delete records in-app, clear Android storage, or uninstall anytime to remove local data.</p>
        </div>
      </section>

      <div class="content-grid">
        <nav class="toc" aria-label="Table of contents">
          <p class="toc-title">Contents</p>
          <ol>
            <li><a href="#en-s1">1. Introduction</a></li>
            <li><a href="#en-s2">2. Core Principle: Offline-First</a></li>
            <li><a href="#en-s3">3. Data Processed &amp; Storage</a></li>
            <li><a href="#en-s4">4. In-App Purchases (Play Billing)</a></li>
            <li><a href="#en-s5">5. Permissions We Do Not Request</a></li>
            <li><a href="#en-s6">6. How Your Data Is Used</a></li>
            <li><a href="#en-s7">7. Data Sharing &amp; Third Parties</a></li>
            <li><a href="#en-s8">8. Retention &amp; Deletion</a></li>
            <li><a href="#en-s9">9. Security</a></li>
            <li><a href="#en-s10">10. Children's Privacy</a></li>
            <li><a href="#en-s11">11. Financial Disclaimer</a></li>
            <li><a href="#en-s12">12. Changes &amp; Contact</a></li>
          </ol>
        </nav>

        <div class="sections">
          <section class="section-card" id="en-s1">
            <div class="section-header">
              <span class="section-num">1</span>
              <h2>Introduction</h2>
            </div>
            <p>This Privacy Policy explains how <strong>Madar (مَدار)</strong>, a personal finance management application, handles your information when you use the Android app. Madar is designed with an offline-first architecture so that your financial data stays on your device and under your direct control.</p>
          </section>

          <section class="section-card" id="en-s2">
            <div class="section-header">
              <span class="section-num">2</span>
              <h2>Core Principle: Offline-First Privacy</h2>
            </div>
            <p>Madar does not require account creation or sign-in, and it does not operate remote servers to collect, sync, or store your financial data. The app does not transmit your financial transactions, balances, pasted messages, or imported bank statements to the developer or any third party.</p>
          </section>

          <section class="section-card" id="en-s3">
            <div class="section-header">
              <span class="section-num">3</span>
              <h2>Data Processed and Local Storage</h2>
            </div>
            <p>Madar processes only the data that you enter, paste, share, or select yourself, storing it locally inside the app's private storage on your device:</p>
            <ul>
              <li><strong>Financial Records and Multi-Currency Data:</strong> Transaction entries, categories, budgets, accounts, and balances (including multi-currency records such as <code>SAR</code> and <code>USD</code>) are stored locally on your device using a <code>Drift (SQLite)</code> database.</li>
              <li><strong>App Preferences and Import Profiles:</strong> Interface settings and column-mapping profiles for bank statement imports are saved locally using device preferences (<code>SharedPreferences</code>).</li>
              <li><strong>Bank Statement Imports (<code>.csv</code> and <code>.xlsx</code>):</strong> When you select a statement file using the Android system file picker, the app parses the file locally on your device solely to import structured transactions. The original file is not uploaded or transmitted off your device.</li>
              <li><strong>SMS Paste and Android Share:</strong> When you manually paste a financial message or share text into Madar via the Android Share menu, the text is parsed locally on your device solely to extract transaction details.</li>
              <li><strong>Clipboard Auto-Detection:</strong> If clipboard detection is enabled when opening the app, Madar checks clipboard text locally and transiently only to detect patterns matching financial or bank notifications. Unrelated clipboard content is neither stored nor transmitted.</li>
            </ul>
          </section>

          <section class="section-card billing-card" id="en-s4">
            <div class="section-header">
              <span class="section-num">4</span>
              <h2>In-App Purchases via Google Play Billing</h2>
              <span class="pill-tag">Google Play Billing</span>
            </div>
            <p>Madar offers optional paid features (such as <strong>Madar Pro</strong> to unlock multiple accounts and advanced reports via a one-time non-consumable purchase, e.g., <code>madar_pro_lifetime</code>, or any future upgrade options made available on Google Play).</p>
            <ul>
              <li><strong>Payment Processing Exclusively by Google Play:</strong> All payment transactions and billing are processed directly through <strong>Google Play Billing</strong> (Google LLC) and are governed by Google's Privacy Policy and Google Play Terms of Service. Please review <a href="https://policies.google.com/privacy" target="_blank" rel="noopener noreferrer">Google's Privacy Policy</a> for details.</li>
              <li><strong>No Access to Payment Card Data:</strong> Neither Madar nor its developer collects, views, processes, or stores your credit or debit card numbers, CVV, billing address, or bank login credentials.</li>
              <li><strong>Entitlement Verification &amp; Restore:</strong> The app uses the official <code>in_app_purchase</code> billing library to check purchase status and support <strong>Restore Purchases</strong> linked to your Google Play account. This release does not integrate third-party subscription intermediaries or payment analytics SDKs.</li>
              <li><strong>Offline Entitlement Caching:</strong> Once verified, your <strong>Pro</strong> unlock state is cached locally on your device so paid features remain available offline. When an internet connection is available, Madar may re-verify ownership directly with Google Play.</li>
              <li><strong>Receipts &amp; Refunds:</strong> Billing receipts, refund requests, and payment disputes are handled directly through Google Play in accordance with Google Play refund policies.</li>
            </ul>
          </section>

          <section class="section-card" id="en-s5">
            <div class="section-header">
              <span class="section-num">5</span>
              <h2>Permissions We Do Not Request</h2>
            </div>
            <p>To follow data-minimization principles, the current release of Madar does not request:</p>
            <ul>
              <li>Direct SMS inbox permissions (<code>READ_SMS</code> or <code>RECEIVE_SMS</code>).</li>
              <li>Broad all-files storage access (<code>MANAGE_EXTERNAL_STORAGE</code>).</li>
              <li>Location, contacts, camera, or microphone permissions.</li>
              <li>Third-party advertising SDKs, tracking identifiers, cloud analytics, or remote crash-reporting tools that transmit data off your device.</li>
            </ul>
            <div class="note-box">
              Technical note: Billing-enabled builds may declare the standard <code>com.android.vending.BILLING</code> permission, which is used solely to communicate with Google Play for optional in-app purchases and entitlement restoration.
            </div>
          </section>

          <section class="section-card" id="en-s6">
            <div class="section-header">
              <span class="section-num">6</span>
              <h2>How Your Data Is Used</h2>
            </div>
            <p>Your locally stored data is used solely to deliver the app's on-device features, including parsing financial messages, filtering non-transaction notifications, preventing duplicate entries, and displaying reports, budgets, and spending summaries in your chosen currencies.</p>
          </section>

          <section class="section-card" id="en-s7">
            <div class="section-header">
              <span class="section-num">7</span>
              <h2>Data Sharing and Third Parties</h2>
            </div>
            <p>Madar does not sell, rent, or share your data with third parties. Please note that downloading, updating, and making optional in-app purchases through Google Play are governed by Google's own privacy policies.</p>
            <p>In addition, any operating-system-level backups (such as Android Auto Backup, if enabled in your device settings) or any files you choose to export and share outside the app are governed by your device settings and the policies of the services you choose to use.</p>
          </section>

          <section class="section-card" id="en-s8">
            <div class="section-header">
              <span class="section-num">8</span>
              <h2>Data Retention, Deletion, and User Control</h2>
            </div>
            <p>Your data remains stored locally on your device for as long as you choose to keep it. You may edit or delete entries inside the app, clear all app data through Android system settings (Clear Storage), or uninstall the app to remove the local database entirely. Because no developer-operated servers or accounts exist, there is no remote copy stored by the developer to delete.</p>
          </section>

          <section class="section-card" id="en-s9">
            <div class="section-header">
              <span class="section-num">9</span>
              <h2>Security</h2>
            </div>
            <p>Madar relies on Android's app storage sandboxing to keep local data isolated from other apps. We recommend enabling a screen lock or biometric protection on your device and handling any exported backups or statement files securely. Because the developer has no access to your data, lost records cannot be recovered by the developer after uninstallation or device loss unless you maintain your own backup.</p>
          </section>

          <section class="section-card" id="en-s10">
            <div class="section-header">
              <span class="section-num">10</span>
              <h2>Children's Privacy</h2>
            </div>
            <p>Madar is a personal budgeting and expense-tracking tool not intended for children under the age of 13, and it does not knowingly collect personal information from children.</p>
          </section>

          <section class="section-card" id="en-s11">
            <div class="section-header">
              <span class="section-num">11</span>
              <h2>Financial Institution Disclaimer</h2>
            </div>
            <p>Madar is an independent personal finance tool and is not affiliated with, endorsed by, or connected to any Saudi or international bank or the Saudi Central Bank (SAMA). The app does not provide licensed banking services, loans, or investment advice, and it does not connect directly to your bank accounts.</p>
          </section>

          <section class="section-card" id="en-s12">
            <div class="section-header">
              <span class="section-num">12</span>
              <h2>Changes to This Policy and Contact</h2>
            </div>
            <p>This Privacy Policy may be updated when new features or regulatory updates are introduced (for example, if cloud sync, NFC card reading, analytics, or additional billing providers are added in a future release). Any updated version will be posted here with a revised effective date, and the app's Google Play Data safety declaration will be updated before activating features that process or transmit additional data.</p>
            <div class="note-box">
              If you have questions about this Privacy Policy or the app, please contact the developer, <strong>Ali Kulaibi</strong>, using the support email address listed on the <strong>Madar</strong> app page on Google Play.
            </div>
          </section>
        </div>
      </div>
    </article>

  </main>

  <footer>
    <div class="container footer-inner">
      <div>© 2026 مَدار (Madar) — علي كليبي (Ali Kulaibi)</div>
      <a href="#top" class="back-top" id="backTop">↑ العودة للأعلى</a>
    </div>
  </footer>

  <script>
    (function () {
      var root = document.documentElement;
      var langButtons = document.querySelectorAll('[data-set-lang]');
      var themeToggle = document.getElementById('themeToggle');
      var themeIcon = document.getElementById('themeIcon');
      var backTop = document.getElementById('backTop');

      function applyLang(lang, updateHash) {
        root.dataset.lang = lang;
        root.lang = lang;
        root.dir = lang === 'ar' ? 'rtl' : 'ltr';
        document.title = lang === 'ar'
          ? 'سياسة الخصوصية — مَدار'
          : 'Privacy Policy — Madar';

        for (var i = 0; i < langButtons.length; i++) {
          var btn = langButtons[i];
          btn.setAttribute('aria-pressed', btn.getAttribute('data-set-lang') === lang ? 'true' : 'false');
        }

        if (backTop) {
          backTop.textContent = lang === 'ar' ? '↑ العودة للأعلى' : '↑ Back to top';
        }

        try {
          window.localStorage.setItem('madar_policy_lang', lang);
        } catch (e) {}

        if (updateHash && window.history && window.history.replaceState) {
          window.history.replaceState(null, '', '#' + lang);
        }
      }

      function applyTheme(theme) {
        root.dataset.theme = theme;
        if (themeIcon) {
          themeIcon.textContent = theme === 'dark' ? '☀️' : '🌙';
        }
        if (themeToggle) {
          themeToggle.setAttribute('aria-label', theme === 'dark' ? 'Switch to light mode' : 'Switch to dark mode');
        }
        try {
          window.localStorage.setItem('madar_policy_theme', theme);
        } catch (e) {}
      }

      for (var i = 0; i < langButtons.length; i++) {
        langButtons[i].addEventListener('click', function () {
          applyLang(this.getAttribute('data-set-lang'), true);
        });
      }

      if (themeToggle) {
        themeToggle.addEventListener('click', function () {
          var nextTheme = root.dataset.theme === 'dark' ? 'light' : 'dark';
          applyTheme(nextTheme);
        });
      }

      applyLang(root.dataset.lang || 'ar', false);
      applyTheme(root.dataset.theme || 'light');
    })();
  </script>
</body>
</html>
