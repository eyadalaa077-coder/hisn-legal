# hisn-legal
<!DOCTYPE html>
<html lang="ar" dir="rtl">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Hisn Bot — Terms of Service & Privacy Policy | شروط الخدمة وسياسة الخصوصية</title>
  <style>
    :root {
      --bg: #0c1018;
      --surface: #131a26;
      --surface-2: #192232;
      --text: #eef2f7;
      --muted: #9aa7bc;
      --accent: #3b82f6;
      --accent-2: #10b981;
      --border: rgba(255, 255, 255, 0.09);
      --radius: 14px;
    }

    * {
      box-sizing: border-box;
      margin: 0;
      padding: 0;
    }

    body {
      font-family: system-ui, -apple-system, "Segoe UI", Roboto, "Noto Sans Arabic", Tahoma, sans-serif;
      background: radial-gradient(circle at top, #172338 0%, var(--bg) 55%);
      color: var(--text);
      line-height: 1.75;
      min-height: 100vh;
      padding: 28px 16px 64px;
    }

    .container {
      max-width: 900px;
      margin: 0 auto;
    }

    header {
      background: var(--surface);
      border: 1px solid var(--border);
      border-radius: var(--radius);
      padding: 28px 24px;
      margin-bottom: 20px;
    }

    .badge {
      display: inline-block;
      font-size: 0.8rem;
      font-weight: 600;
      color: var(--accent-2);
      background: rgba(16, 185, 129, 0.12);
      border: 1px solid rgba(16, 185, 129, 0.25);
      padding: 4px 12px;
      border-radius: 999px;
      margin-bottom: 12px;
    }

    h1 {
      font-size: 1.75rem;
      font-weight: 700;
      margin-bottom: 8px;
    }

    .subtitle {
      color: var(--muted);
      font-size: 0.98rem;
    }

    .meta {
      margin-top: 14px;
      padding-top: 14px;
      border-top: 1px solid var(--border);
      display: flex;
      flex-wrap: wrap;
      gap: 16px;
      font-size: 0.88rem;
      color: var(--muted);
    }

    .toolbar {
      display: flex;
      flex-wrap: wrap;
      gap: 10px;
      margin-bottom: 20px;
    }

    .tab-btn {
      flex: 1 1 200px;
      background: var(--surface);
      color: var(--text);
      border: 1px solid var(--border);
      border-radius: 12px;
      padding: 13px 18px;
      font-size: 1rem;
      font-weight: 600;
      cursor: pointer;
      transition: all 0.18s ease;
      text-align: center;
    }

    .tab-btn:hover {
      border-color: rgba(59, 130, 246, 0.55);
      background: var(--surface-2);
    }

    .tab-btn.active {
      background: var(--accent);
      border-color: var(--accent);
      color: #ffffff;
    }

    .doc-card {
      display: none;
      background: var(--surface);
      border: 1px solid var(--border);
      border-radius: var(--radius);
      padding: 28px 24px;
    }

    .doc-card.active {
      display: block;
    }

    h2 {
      font-size: 1.4rem;
      margin-bottom: 14px;
      padding-bottom: 10px;
      border-bottom: 1px solid var(--border);
    }

    h3 {
      font-size: 1.08rem;
      color: #93c5fd;
      margin: 22px 0 8px;
    }

    p {
      color: var(--text);
      margin-bottom: 10px;
    }

    ul {
      padding-right: 22px;
      padding-left: 22px;
      margin-bottom: 12px;
    }

    li {
      margin-bottom: 7px;
      color: #dce4f0;
    }

    .data-table {
      width: 100%;
      border-collapse: collapse;
      margin: 14px 0 18px;
      font-size: 0.94rem;
    }

    .data-table th,
    .data-table td {
      border: 1px solid var(--border);
      padding: 11px 13px;
      text-align: start;
      vertical-align: top;
    }

    .data-table th {
      background: var(--surface-2);
      color: #ffffff;
      font-weight: 600;
    }

    .data-table td {
      color: #d6dfed;
    }

    .note {
      background: rgba(59, 130, 246, 0.1);
      border: 1px solid rgba(59, 130, 246, 0.28);
      border-radius: 10px;
      padding: 14px 16px;
      margin-top: 16px;
      color: #dbeafe;
      font-size: 0.94rem;
    }

    footer {
      text-align: center;
      color: var(--muted);
      font-size: 0.86rem;
      margin-top: 26px;
    }

    .en-block {
      margin-top: 26px;
      padding-top: 22px;
      border-top: 1px dashed rgba(255, 255, 255, 0.18);
      direction: ltr;
      text-align: left;
    }

    .en-block ul {
      padding-left: 22px;
      padding-right: 0;
    }
  </style>
</head>
<body>
  <div class="container">
    <header>
      <span class="badge">Public Legal Documentation • No Login Required</span>
      <h1>Hisn Bot — شروط الخدمة وسياسة الخصوصية</h1>
      <p class="subtitle">
        الوثائق الرسمية الخاصة ببوت <strong>Hisn</strong> لحماية السيرفرات، التحقق، العملة الافتراضية، والمتجر على Discord.
      </p>
      <div class="meta">
        <span><strong>Bot:</strong> Hisn (v18)</span>
        <span><strong>Developer:</strong> EyadAlaa</span>
        <span><strong>Last Updated:</strong> December 4, 2026</span>
      </div>
    </header>

    <div class="toolbar" role="tablist" aria-label="Legal Sections">
      <button id="btn-tos" class="tab-btn active" onclick="showSection('tos')">
        شروط الخدمة (Terms of Service)
      </button>
      <button id="btn-privacy" class="tab-btn" onclick="showSection('privacy')">
        سياسة الخصوصية (Privacy Policy)
      </button>
    </div>

    <!-- TERMS OF SERVICE -->
    <section id="tos" class="doc-card active" aria-labelledby="btn-tos">
      <h2>شروط الخدمة — Terms of Service</h2>
      <p>
        باستخدامك أو إضافة بوت <strong>Hisn</strong> إلى خادمك (Server) على Discord، فإنك توافق على الالتزام بشروط الخدمة التالية:
      </p>

      <h3>1. الاستخدام المسموح والالتزام بقوانين Discord</h3>
      <ul>
        <li>يجب استخدام البوت بما يتوافق مع شروط خدمة Discord وإرشادات المجتمع (Community Guidelines).</li>
        <li>يُمنع استخدام البوت في أي أنشطة مخالفة، أو محاولات اختراق أو تعطيل الخدمات، أو إرسال رسائل مزعجة (Spam) أو روابط احتيالية.</li>
        <li>يتحمل مالك السيرفر والمديرون المسؤولية الكاملة عن الأوامر الإدارية والوقائية التي يتم تفعيلها داخل سيرفرهم (مثل الحظر، الطرد، القفل، أو أوامر الطوارئ).</li>
      </ul>

      <h3>2. ميزات الحماية والمتجر والعملة الافتراضية</h3>
      <ul>
        <li>تُعد الأرصدة، وعناصر المتجر، وسجلات الشحن والعمليات داخل البوت ميزات افتراضية مخصصة لأغراض إدارة وتفاعل السيرفر ولا تمثل أموالاً حقيقية أو أصولاً مالية خارج نطاق السيرفر.</li>
        <li>يجب ضبط رتب البوت وصلاحياته بشكل صحيح داخل السيرفر لكي تعمل أنظمة الحماية، التحقق بالكابتشا، وتسليم الرتب بسلاسة.</li>
      </ul>

      <h3>3. التوفر والتعديلات</h3>
      <ul>
        <li>يتم تقديم البوت «كما هو» (As Is) وقد يتعرض لصيانة دورية أو تحديثات أو انقطاعات مؤقتة ناتجة عن الاستضافة أو واجهة Discord البرمجية.</li>
        <li>يحق لمطور البوت تحديث الميزات أو تعديل هذه الشروط عند الحاجة، ويُعد استمرار استخدام البوت بعد التحديث موافقة عليها.</li>
      </ul>

      <div class="en-block">
        <h2>Terms of Service (English Summary)</h2>
        <p>
          By inviting or using <strong>Hisn</strong> on Discord, you agree to comply with Discord's Terms of Service and Community Guidelines and not to abuse the bot or its moderation/anti-phishing/verification tools. Virtual balances, shop items, and server logs are provided strictly for server community functionality and are offered on an "as is" basis without guarantee of uninterrupted availability.
        </p>
      </div>
    </section>

    <!-- PRIVACY POLICY -->
    <section id="privacy" class="doc-card" aria-labelledby="btn-privacy">
      <h2>سياسة الخصوصية — Privacy Policy</h2>
      <p>
        تحترم سياسة الخصوصية هذه خصوصية المستخدمين والخوادم عند استخدام بوت <strong>Hisn</strong>، وتوضح بدقة البيانات التي يتم حفظها ومعالجتها لتشغيل ميزات البوت:
      </p>

      <table class="data-table">
        <thead>
          <tr>
            <th>نوع البيانات</th>
            <th>أمثلة على ما يتم حفظه</th>
            <th>الغرض من الاستخدام</th>
          </tr>
        </thead>
        <tbody>
          <tr>
            <td><strong>معرفات السيرفرات والرومات والرتب</strong></td>
            <td>معرف السيرفر (Guild ID)، معرفات الرومات (مثل الترحيب، اللوجات، التحقق، المتجر، الشحن)، ومعرفات الرتب (مثل رتبة التحقق أو رتب المتجر).</td>
            <td>توجيه الرسائل والتنبيهات واللوحات التفاعلية إلى الروم الصحيح وتطبيق صلاحيات الحماية والتحقق.</td>
          </tr>
          <tr>
            <td><strong>الأرصدة وسجلات المتجر والشحن</strong></td>
            <td>أرصدة الأعضاء داخل السيرفر، منتجات المتجر والكميات، ومعرّفات التحويلات/الطلبات المعالجة (مثل عمليات الشحن عبر ProBot وسجلات التعديل الإداري للرصيد).</td>
            <td>حفظ أرصدة الأعضاء ومنع تكرار معالجة نفس التحويل أو فقدان البيانات عند إعادة التشغيل.</td>
          </tr>
          <tr>
            <td><strong>إعدادات الحماية واللغة والأنظمة</strong></td>
            <td>لغة السيرفر (العربية/الإنجليزية)، حالة أنظمة الحماية والروابط المسموحة/المحظورة، وإعدادات التحقق والترحيب والأذكار.</td>
            <td>تشغيل القواعد المخصصة لكل سيرفر وفقاً لاختيارات إدارته.</td>
          </tr>
        </tbody>
      </table>

      <h3>ما الذي لا يهدف البوت إلى تخزينه كقاعدة بيانات عامة؟</h3>
      <ul>
        <li>لا يطلب البوت كلمات مرور أو بيانات تسجيل دخول خاصة بحسابات Discord.</li>
        <li>تُعالج الأحداث اللحظية (مثل فحص الروابط أو تحديثات الأعضاء) لتنفيذ قواعد الحماية واللوجات المفعّلة في السيرفر.</li>
      </ul>

      <h3>مشاركة البيانات والاحتفاظ بها وحذفها</h3>
      <ul>
        <li>لا يتم بيع البيانات المحفوظة لأطراف ثالثة لأغراض إعلانية.</li>
        <li>تُحفظ إعدادات السيرفر والبيانات المرتبطة به طالما كان البوت مفعّلاً أو محفوظاً في ملف الإعدادات، ويمكن لإدارة السيرفر طلب حذف بيانات سيرفرها أو إزالة البوت من السيرفر.</li>
      </ul>

      <div class="note">
        <strong>ملاحظة حول الاستضافة:</strong> تعتمد استمرارية حفظ الإعدادات والأرصدة على بيئة الاستضافة التي يشغّل فيها مالك السيرفر أو المطور نسخة البوت وملف الإعدادات الخاص بها.
      </div>

      <div class="en-block">
        <h2>Privacy Policy (English Summary)</h2>
        <p>
          <strong>Hisn</strong> stores configuration and operational data required for its features, including server/channel/role IDs, per-guild language and security/verification/welcome/azkar settings, virtual balances, shop items, and processed top-up/adjustment records so state persists across restarts. Data is used solely to operate requested bot features and is not sold to third parties. Server administrators may request removal of their server's stored data or remove the bot at any time.
        </p>
      </div>
    </section>

    <footer>
      Hisn Discord Bot • Terms of Service &amp; Privacy Policy
    </footer>
  </div>

  <script>
    function showSection(sectionId) {
      const tosEl = document.getElementById("tos");
      const privEl = document.getElementById("privacy");
      const btnTos = document.getElementById("btn-tos");
      const btnPriv = document.getElementById("btn-privacy");

      if (sectionId === "privacy") {
        tosEl.classList.remove("active");
        privEl.classList.add("active");
        btnTos.classList.remove("active");
        btnPriv.classList.add("active");
        history.replaceState(null, "", "#privacy");
      } else {
        privEl.classList.remove("active");
        tosEl.classList.add("active");
        btnPriv.classList.remove("active");
        btnTos.classList.add("active");
        history.replaceState(null, "", "#tos");
      }
    }

    if (window.location.hash === "#privacy") {
      showSection("privacy");
    }
  </script>
</body>
</html>
