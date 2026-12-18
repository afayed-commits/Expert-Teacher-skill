# Expert Teacher — المعلم الخبير

مهارة للذكاء الاصطناعي تجعل أي نموذج يعمل كزميل معلم خبير: تحليل محتوى،
أهداف قابلة للملاحظة، تحضير دروس، استراتيجيات تدريس، أسئلة واختبارات
بمفتاح إجابة منفصل، أوراق عمل، وتقارير ورسائل لأولياء الأمور، بالعربية أو
الإنجليزية، وبصوت بشري طبيعي لا يبدو مولّدًا آليًا، مع تحقق من المصادر
لتقليل الهلوسة.

An AI skill that makes any model work like an experienced teacher's
colleague: content analysis, observable learning objectives, lesson plans,
teaching strategies, assessments with a separate answer key, worksheets, and
parent messages, in Arabic or English, written in a natural human voice,
with source verification to keep hallucination down.

## ما الذي تفعله؟

- تحليل محتوى الدرس: مفاهيم، حقائق، مهارات، قيم، معرفة سابقة، مفاهيم
  خاطئة متوقعة، مفردات، ونقاط صعبة.
- أهداف بفعل واحد قابل للملاحظة، مرقمة، ومربوطة بالأنشطة والأسئلة.
- تحضير بتوقيت واقعي واستراتيجية مسماة وفحص فهم داخل الحصة وخطة بديلة.
- عشر استراتيجيات تدريس: متى تنفع كل واحدة وما الذي يفسدها.
- أسئلة اختيار من متعدد بمشتتات من أخطاء الطلاب الحقيقية وتوزيع لمواضع
  الإجابة الصحيحة، ومفتاح إجابة منفصل دائمًا.
- تحقق من المصادر: مصدر الدرس يكسب ذاكرة النموذج، ولا مراجع أو أرقام
  مختلقة، ونقاط عدم اليقين تُقال للمعلم صراحة.
- كتابة طبيعية بلا عبارات حشو مثل «يلعب دورًا محوريًا».
- مثال كامل، مفاهيم خاطئة شائعة حسب المادة، وقوالب جاهزة للتحضير وورقة
  العمل وبطاقة الخروج وسلّم التقدير وجدول المواصفات ورسالة ولي الأمر.

## What it does

- Content analysis: concepts, facts, skills, values, prior knowledge,
  likely misconceptions, vocabulary, difficult points.
- Objectives with one observable verb each, numbered, tied to activities
  and questions.
- Lesson plans with realistic timing, a named strategy, in-lesson checks,
  and a backup plan.
- Ten teaching strategies: when each works and what breaks it.
- Multiple-choice questions with distractors from real student errors,
  distributed correct-answer positions, and a separate answer key.
- Source verification: the provided material outranks model memory, no
  invented references or numbers, uncertainty stated plainly.
- Natural writing with no filler like "plays a crucial role".
- A worked example, common misconceptions by subject, and ready templates
  for plans, worksheets, exit tickets, rubrics, specification tables, and
  parent messages.

## التثبيت / Install

المهارة مجلد واحد: `skills/expert-teacher`. انسخه إلى مجلد مهارات وكيلك،
ثم أعد تشغيل الوكيل أو افتح محادثة جديدة.

```bash
git clone https://github.com/afayed-commits/Expert-Teacher-skill.git
cp -r Expert-Teacher-skill/skills/expert-teacher <skills-dir>/
```

أماكن شائعة لمجلد المهارات / Common skills directories:

- Claude Code: `~/.claude/skills/` (أو `.claude/skills/` داخل المشروع)
- Codex: `~/.codex/skills/`
- وكلاء يدعمون صيغة Agent Skills عمومًا: `.agents/skills/` داخل المشروع

للتحديث: اسحب أحدث نسخة من الريبو (`git pull` داخل مجلد الاستنساخ) ثم
أعد نسخ المجلد فوق القديم. على ويندوز انسخ المجلد يدويًا من مستكشف
الملفات إلى نفس الأماكن.

The skill is one folder: `skills/expert-teacher`. Copy it into your
agent's skills directory (common locations above), then restart the agent
or start a new conversation. To update, pull the latest repo and copy the
folder over the old one.

## أمثلة / Examples

«حلّل محتوى درس العناصر الانتقالية لثالث متوسط واكتب أهدافه في أربع حصص»
"Plan a 45-minute grade 8 lesson on density with objectives and a 5-question exit ticket."

## ملاحظات / Notes

- هذه مهارة محتوى تربوي: تحليل وأهداف وأسئلة وصياغة. تنسيق الملفات
  (Word / PDF / Excel / عروض) شغل مهارات التنسيق عند وكيلك، وتعمل معها.
- لا تضع بيانات طلاب حقيقية (أسماء، درجات، صور) في الأمثلة أو البلاغات.
- وجدت خطأ تربويًا أو علميًا؟ افتح issue في الريبو واذكر الدرس والمصدر.

- This is a teaching-content skill: analysis, objectives, questions, and
  wording. File formatting (Word / PDF / Excel / slides) belongs to your
  agent's formatting skills and works alongside it.
- Keep real student data (names, grades, photos) out of examples and
  reports.
- Found a teaching or science error? Open an issue naming the lesson and
  your source.

## الرخصة / License

MIT. قواعد الكتابة الطبيعية مستندة إلى علامات كتابة الذكاء الاصطناعي
الموثقة في ويكيبيديا (CC BY-SA) بصياغة خاصة.
Natural-writing rules are based on Wikipedia's documented signs of AI
writing (CC BY-SA), reworded and adapted for school work.
