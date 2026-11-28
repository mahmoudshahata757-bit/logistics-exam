<!DOCTYPE html>
<html lang="ar" dir="rtl">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>محاكي امتحان إدارة اللوجستيات وسلاسل الإمداد</title>
  <style>
    * { box-sizing: border-box; font-family: Tahoma, Arial, sans-serif; }
    body { margin: 0; background: #090d16; color: #f1f5f9; padding: 16px; line-height: 1.75; }
    .container { max-width: 820px; margin: 0 auto; background: #111827; border: 1px solid #1f2937; border-radius: 16px; padding: 22px; box-shadow: 0 12px 30px rgba(0,0,0,0.45); }
    .header { border-bottom: 1px solid #1f2937; padding-bottom: 14px; margin-bottom: 18px; }
    .badge { display: inline-block; background: #0f2942; color: #38bdf8; border: 1px solid #1d4ed8; padding: 3px 10px; border-radius: 999px; font-size: 12px; margin-bottom: 8px; }
    h1 { margin: 0 0 6px; font-size: 21px; color: #f8fafc; }
    .sub { color: #94a3b8; font-size: 13px; }
    .q-card { background: #0b101b; border: 1px solid #1e293b; border-radius: 12px; padding: 16px; margin-bottom: 14px; }
    .q-num { color: #38bdf8; font-weight: bold; font-size: 13px; margin-bottom: 4px; }
    .q-text { font-weight: bold; font-size: 15px; margin-bottom: 12px; color: #f8fafc; }
    .opt { display: flex; align-items: flex-start; gap: 10px; padding: 10px 12px; margin: 7px 0; background: #111827; border: 1px solid #243044; border-radius: 10px; cursor: pointer; transition: 0.15s; }
    .opt:hover { border-color: #38bdf8; }
    .opt input { margin-top: 4px; accent-color: #10b981; }
    .opt.correct-opt { border-color: #10b981; background: #052e16; }
    .opt.wrong-opt { border-color: #ef4444; background: #3b0d11; }
    .explain { margin-top: 10px; padding: 10px 12px; border-radius: 8px; background: #131c2e; border-right: 3px solid #38bdf8; font-size: 13px; color: #cbd5e1; display: none; }
    .actions { display: flex; flex-wrap: wrap; gap: 10px; margin-top: 18px; }
    button { border: none; border-radius: 10px; padding: 12px 20px; font-weight: bold; font-size: 14px; cursor: pointer; }
    .btn-submit { background: #10b981; color: #052e16; flex: 1; min-width: 180px; }
    .btn-reset { background: #1e293b; color: #e2e8f0; border: 1px solid #334155; }
    .score-box { display: none; margin-top: 18px; padding: 16px; border-radius: 12px; background: #062e22; border: 1px solid #10b981; color: #ecfdf5; }
    .score-title { font-size: 18px; font-weight: bold; margin-bottom: 4px; }
  </style>
</head>
<body>
  <div class="container">
    <div class="header">
      <div class="badge">إصدار المحاكي: <span id="ver"></span></div>
      <h1>محاكي امتحان إدارة اللوجستيات وسلاسل الإمداد</h1>
      <div class="sub">اختبار تفاعلي مع تصحيح فوري وشرح مبسط لكل نقطة بعد التسليم</div>
    </div>

    <form id="quizForm"></form>

    <div class="actions">
      <button type="button" class="btn-submit" onclick="gradeQuiz()">تسليم الامتحان وعرض النتيجة</button>
      <button type="button" class="btn-reset" onclick="resetQuiz()">إعادة الاختبار</button>
    </div>

    <div id="scoreBox" class="score-box"></div>
  </div>

  <script>
    const APP_BUILD_VERSION = "2026.11.28.2";
    document.getElementById("ver").textContent = APP_BUILD_VERSION;

    const questions = [
      {
        q: "تواجه شركة صناعية ارتفاعاً مستمراً في تكاليف الاحتفاظ بالمخزون وتأخراً متكرراً في تسليم الطلبات للعملاء النهائيين. أي إجراء يجمع بين مفهوم اللوجستيات وسلسلة الإمداد لمعالجة هذه المشكلة بفاعلية؟",
        options: [
          "توسيع نطاق التنسيق مع الموردين والموزعين ومراجعة تدفق المواد والمعلومات.",
          "التركيز على النقل الداخلي فقط وتجاهل مواعيد الموردين والعملاء.",
          "زيادة المخزون العشوائي في جميع الفروع دون تخطيط للطلب."
        ],
        ans: 0,
        why: "سلسلة الإمداد تربط حلقات التوريد والتوزيع والمعلومات من المنشأ حتى العميل النهائي، وتنسيق التدفق يخفض التكلفة ويحسن سرعة التسليم."
      },
      {
        q: "قررت منشأة خدمية إعادة جدولة توفير المستلزمات والملفات في نقاط تقديم الخدمة لتقليل انتظار العملاء. أي منفعة لوجستية ترتبط مباشرة بإتاحة الخدمة في توقيت الحاجة؟",
        options: [
          "المنفعة المكانية.",
          "المنفعة الزمانية.",
          "المنفعة التحويلية."
        ],
        ans: 1,
        why: "المنفعة الزمانية تعني إتاحة السلعة أو الخدمة في الوقت المناسب للحاجة، بينما المكانية ترتبط بالموقع الجغرافي."
      },
      {
        q: "أثناء فحص شحنة مواد أولية، ظهرت خلافات حول مطابقة الجودة وتكلفة التشغيل رغم صلاحيتها للعمل. ما المبدأ الذي يوجّه تحديد المواصفات المناسبة في هذه الحالة؟",
        options: [
          "تفويض إدارة المشتريات وحدها بفرض المواصفات دون الرجوع للجهات الفنية.",
          "اختيار أعلى مواصفة فنية ممكنة بغض النظر عن التكلفة.",
          "تحقيق ملاءمة الغرض التشغيلي بكفاءة اقتصادية دون مبالغة أو تقصير."
        ],
        ans: 2,
        why: "المواصفة المناسبة هي التي تخدم الغرض التشغيلي بكفاءة وتكلفة متوازنة بمشاركة الجهات الفنية والطالبة والمشتريات."
      },
      {
        q: "تتكرر أوامر الشراء الصغيرة في شركة صناعية فتفقد خصومات الكمية وتتعرض خطوط الإنتاج للتوقف المؤقت. أي وصف يعبّر بدقة عن أثر هذا السلوك؟",
        options: [
          "تقتير في الشراء يعرض التشغيل للتوقف ويفقد وفرات الكمية.",
          "إسراف في الشراء يجمد السيولة ويرفع تكلفة التأمين والتقادم.",
          "شراء مقدم يقلل المخاطر دون أي أثر على تكرار الأوامر."
        ],
        ans: 0,
        why: "الشراء بأقل من الاحتياج الفعلي (التقتير) يرفع تكرار الأوامر ويفقد خصومات الكمية ويعرض الإنتاج للتوقف."
      },
      {
        q: "يعرض مورد خامات سعراً أقل من المنافسين، لكن الخامات تؤثر مباشرة في جودة المنتج النهائي وقد ترفع مرتجعات العملاء. ما القرار الذي يتوافق مع مفهوم السعر المناسب؟",
        options: [
          "قبول أقل سعر فوراً لأن خفض السعر هدف مطلق في الشراء.",
          "اختيار السعر الأعلى إذا كان يحمي الجودة ويمنع تكاليف أكبر.",
          "إلغاء معيار الجودة والتركيز على خصم الفاتورة فقط."
        ],
        ans: 1,
        why: "السعر المناسب يوازن بين التكلفة الكلية والجودة والخدمة، وقد يكون السعر الأعلى أنسب إذا منع مرتجعات أو أعطالاً أكبر."
      },
      {
        q: "تتجه أسعار إحدى المواد الخام نحو الهبوط في السوق، بينما تعاني المنظمة من ضغط في السيولة النقدية. ما التصرف الأكثر اتساقاً مع تحديد الوقت المناسب للشراء؟",
        options: [
          "الإسراع بالشراء بكميات كبيرة للمضاربة على الأسعار.",
          "تأجيل الشراء ومواءمة التوقيت مع الحاجة والقدرة والفرصة.",
          "تجاهل السيولة النقدية وتخزين كمية تكفي لسنوات."
        ],
        ans: 1,
        why: "توقيت الشراء المناسب يعتمد على تلاقي الحاجة الفعلية والقدرة المالية (السيولة) وفرصة السوق."
      },
      {
        q: "تعتمد شركة على مورد وحيد لصنف استراتيجي للحصول على خصومات كبيرة، لكنها تخشى توقف الإمداد عند تعرض المورد لأزمة. أي سياسة وتقييم يصف هذا الوضع بدقة؟",
        options: [
          "المصدر الواحد ويحقق خصومات كبيرة لكنه يرفع خطر توقف الإمداد.",
          "تعدد المصادر ويمنع أي تأخير في التوريد دون أي تكلفة إضافية.",
          "المصادر الدولية وتتميز دائماً بانخفاض تكلفة النقل والسرعة."
        ],
        ans: 0,
        why: "الاعتماد على مورد واحد يمنح وفرات وخصومات أو تقنية موحدة، لكنه يزيد حساسية المنظمة لتعثر هذا المورد."
      },
      {
        q: "في سلسلة إجراءات الأداء اللوجستي، تم إعداد الموازنة التخطيطية للاحتياجات وتحديد الجدول الزمني للتوريدات. ما المرحلة التي تلي ذلك لتنفيذ التدفق الوارد وتخزينه؟",
        options: [
          "اللوجستيات العكسية وإدارة المرتجعات.",
          "توفير مدخلات الإنتاج وتخزينها.",
          "التوزيع الصادر للعملاء النهائيين."
        ],
        ans: 1,
        why: "بعد التخطيط والجدولة الزمنية للتوريدات تأتي مرحلة توفير المدخلات وتخزينها تمهيداً للتشغيل."
      },
      {
        q: "أثناء جلسة تفاوض مع مورد حول توريد شحنة، يتمسك كل طرف بموقفه الجامد مما يؤدي إلى تصادم. ما القاعدة الأساسية للتفاوض الفعال لتجاوز هذا المأزق؟",
        options: [
          "التركيز على المصالح المشتركة وتحقيق منفعة متبادلة بدل التصلب في المواقف.",
          "تجنب مناقشة شروط التوريد والالتزام والضمانات.",
          "الاعتماد على المساومة الحادة لكسر الطرف الآخر بأي ثمن."
        ],
        ans: 0,
        why: "التفاوض الفعال يبحث عن المصالح المشتركة وحلول (Win-Win) بدلاً من التمسك الجامد بالمواقف المتصادمة."
      },
      {
        q: "خلال جولة تفاوض، يقسم فريق التفاوض أدواره بين عضو متشدد يهدد بالانسحاب وعضو معتدل يهدئ الأجواء لدفع الطرف الآخر لتقديم تنازلات. ما الاستراتيجية المطبقة هنا؟",
        options: [
          "استراتيجية الصمت المؤقت.",
          "استراتيجية الصقور والحمام.",
          "استراتيجية المزاد العلني."
        ],
        ans: 1,
        why: "توزيع الأدوار بين طرف متشدد (صقر) وطرف مرن ومهدئ (حمام) يُعرف باستراتيجية الصقور والحمام."
      }
    ];

    const form = document.getElementById("quizForm");

    function renderQuiz() {
      form.innerHTML = "";
      document.getElementById("scoreBox").style.display = "none";

      questions.forEach((item, idx) => {
        const card = document.createElement("div");
        card.className = "q-card";
        card.id = `card-${idx}`;

        const optsHtml = item.options.map((opt, oIdx) => `
          <label class="opt" id="opt-${idx}-${oIdx}">
            <input type="radio" name="q${idx}" value="${oIdx}" />
            <span>${opt}</span>
          </label>
        `).join("");

        card.innerHTML = `
          <div class="q-num">السؤال ${idx + 1} من ${questions.length}</div>
          <div class="q-text">${item.q}</div>
          ${optsHtml}
          <div class="explain" id="exp-${idx}"><strong>التوضيح:</strong> ${item.why}</div>
        `;
        form.appendChild(card);
      });
    }

    function gradeQuiz() {
      let score = 0;

      questions.forEach((item, idx) => {
        const chosen = document.querySelector(`input[name="q${idx}"]:checked`);
        const chosenVal = chosen ? Number(chosen.value) : -1;

        item.options.forEach((_, oIdx) => {
          const el = document.getElementById(`opt-${idx}-${oIdx}`);
          el.classList.remove("correct-opt", "wrong-opt");
          if (oIdx === item.ans) el.classList.add("correct-opt");
          if (chosenVal === oIdx && oIdx !== item.ans) el.classList.add("wrong-opt");
        });

        if (chosenVal === item.ans) score++;
        document.getElementById(`exp-${idx}`).style.display = "block";
      });

      const box = document.getElementById("scoreBox");
      const pct = Math.round((score / questions.length) * 100);
      box.style.display = "block";
      box.innerHTML = `
        <div class="score-title">النتيجة: ${score} من ${questions.length} (${pct}%)</div>
        <div>تم تظليل الإجابة الصحيحة باللون الأخضر وإضافة شرح لكل سؤال بالأسفل.</div>
      `;
      box.scrollIntoView({ behavior: "smooth", block: "nearest" });
    }

    function resetQuiz() {
      renderQuiz();
      window.scrollTo({ top: 0, behavior: "smooth" });
    }

    renderQuiz();
  </script>
</body>
</html>
