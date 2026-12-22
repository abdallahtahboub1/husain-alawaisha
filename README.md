<!DOCTYPE html>
<html lang="ar" dir="rtl">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>طرح سؤال ومشاهدة الأجوبة</title>
  <style>
    * { box-sizing: border-box; font-family: 'Segoe UI', Tahoma, sans-serif; }
    body {
      background: #f3f4f6;
      margin: 0;
      padding: 20px;
      color: #1f2937;
    }
    .container {
      max-width: 700px;
      margin: 0 auto;
      background: #fff;
      padding: 24px;
      border-radius: 14px;
      box-shadow: 0 4px 15px rgba(0,0,0,0.06);
    }
    h1 { margin-top: 0; font-size: 22px; color: #111827; }
    textarea {
      width: 100%;
      min-height: 90px;
      padding: 12px;
      border: 1px solid #d1d5db;
      border-radius: 10px;
      font-size: 15px;
      resize: vertical;
      margin-bottom: 12px;
    }
    button {
      background: #2563eb;
      color: #fff;
      border: none;
      padding: 10px 20px;
      border-radius: 8px;
      font-size: 15px;
      cursor: pointer;
    }
    button:hover { background: #1d4ed8; }
    .notice {
      display: none;
      margin-top: 12px;
      padding: 10px 14px;
      background: #eff6ff;
      color: #1d4ed8;
      border-radius: 8px;
      font-size: 14px;
    }
    .list { margin-top: 20px; display: flex; flex-direction: column; gap: 14px; }
    .card {
      border: 1px solid #e5e7eb;
      border-radius: 10px;
      padding: 14px;
      background: #fafafa;
    }
    .q-text { font-weight: bold; margin-bottom: 8px; color: #111827; }
    .a-box {
      background: #ecfdf5;
      border-right: 4px solid #10b981;
      padding: 10px;
      border-radius: 6px;
      color: #065f46;
    }
    .empty { color: #6b7280; text-align: center; padding: 20px; }
  </style>
</head>
<body>
  <div class="container">
    <h1>❓ اطرح سؤالك</h1>
    <textarea id="questionInput" placeholder="اكتب سؤالك هنا..."></textarea>
    <button onclick="sendQuestion()">إرسال السؤال</button>
    <div id="notice" class="notice">تم إرسال سؤالك بنجاح! سيظهر هنا فور الإجابة عليه.</div>

    <h2 style="margin-top: 30px; font-size: 18px;">📋 الأسئلة المُجاب عنها</h2>
    <div id="qaList" class="list"></div>
  </div>

  <script>
    const STORAGE_KEY = 'site_qa_data';

    function getData() {
      return JSON.parse(localStorage.getItem(STORAGE_KEY) || '[]');
    }

    function sendQuestion() {
      const input = document.getElementById('questionInput');
      const notice = document.getElementById('notice');
      const text = input.value.trim();
      if (!text) return alert('الرجاء كتابة السؤال أولاً');

      const data = getData();
      data.unshift({
        id: Date.now(),
        question: text,
        answer: '',
        createdAt: new Date().toLocaleString('ar-JO')
      });

      localStorage.setItem(STORAGE_KEY, JSON.stringify(data));
      input.value = '';

      notice.style.display = 'block';
      setTimeout(() => { notice.style.display = 'none'; }, 3500);

      render();
    }

    function render() {
      const list = document.getElementById('qaList');
      // فلترة البيانات لعرض الأسئلة التي تحتوي على جواب فقط
      const answeredData = getData().filter(item => item.answer && item.answer.trim() !== '');

      if (answeredData.length === 0) {
        list.innerHTML = '<div class="empty">لا توجد أسئلة مُجاب عنها حالياً.</div>';
        return;
      }

      list.innerHTML = answeredData.map(item => `
        <div class="card">
          <div class="q-text">السؤال: ${escapeHtml(item.question)}</div>
          <div class="a-box"><strong>الجواب:</strong> ${escapeHtml(item.answer)}</div>
        </div>
      `).join('');
    }

    function escapeHtml(str) {
      return str.replace(/[&<>"']/g, m => ({
        '&': '&amp;', '<': '&lt;', '>': '&gt;', '"': '&quot;', "'": '&#39;'
      }[m]));
    }

    // تحديث تلقائي عند إضافة جواب من صفحة answer.html
    window.addEventListener('storage', render);
    render();
  </script>
</body>
</html>
