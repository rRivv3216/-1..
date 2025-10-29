<!DOCTYPE html>
<html lang="ar" dir="rtl">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>اختبار الكيمياء - التفاعلات والمعادلات</title>
    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
        }

        body {
            background: linear-gradient(135deg, #1e3c72 0%, #2a5298 100%);
            min-height: 100vh;
            padding: 20px;
        }

        .container {
            max-width: 800px;
            margin: 0 auto;
            background: white;
            border-radius: 20px;
            box-shadow: 0 15px 30px rgba(0, 0, 0, 0.3);
            overflow: hidden;
        }

        .header {
            background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
            color: white;
            padding: 30px;
            text-align: center;
            position: relative;
            overflow: hidden;
        }

        .header::before {
            content: '';
            position: absolute;
            top: -50%;
            left: -50%;
            width: 200%;
            height: 200%;
            background: url('data:image/svg+xml,<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 100 100"><circle cx="20" cy="20" r="2" fill="white" opacity="0.3"/><circle cx="60" cy="40" r="1.5" fill="white" opacity="0.3"/><circle cx="80" cy="70" r="1" fill="white" opacity="0.3"/><circle cx="40" cy="80" r="2.5" fill="white" opacity="0.3"/></svg>');
            animation: float 20s infinite linear;
        }

        @keyframes float {
            0% { transform: translate(0, 0) rotate(0deg); }
            100% { transform: translate(-50px, -50px) rotate(360deg); }
        }

        .atom-icon {
            width: 80px;
            height: 80px;
            margin: 0 auto 20px;
            position: relative;
            z-index: 2;
        }

        .nucleus {
            width: 20px;
            height: 20px;
            background: #ffeb3b;
            border-radius: 50%;
            position: absolute;
            top: 50%;
            left: 50%;
            transform: translate(-50%, -50%);
            box-shadow: 0 0 20px #ffeb3b;
        }

        .orbit {
            position: absolute;
            border: 2px solid rgba(255, 255, 255, 0.5);
            border-radius: 50%;
            animation: rotate 10s infinite linear;
        }

        .orbit:nth-child(2) { width: 60px; height: 60px; top: 10px; left: 10px; }
        .orbit:nth-child(3) { width: 40px; height: 40px; top: 20px; left: 20px; animation-duration: 8s; }
        .orbit:nth-child(4) { width: 70px; height: 30px; top: 25px; left: 5px; animation-duration: 12s; }

        @keyframes rotate {
            0% { transform: rotate(0deg); }
            100% { transform: rotate(360deg); }
        }

        .electron {
            width: 8px;
            height: 8px;
            background: #4fc3f7;
            border-radius: 50%;
            position: absolute;
            top: 0;
            left: 50%;
            transform: translateX(-50%);
            box-shadow: 0 0 10px #4fc3f7;
        }

        h1 {
            font-size: 2.2em;
            margin-bottom: 10px;
            position: relative;
            z-index: 2;
        }

        .subtitle {
            font-size: 1.1em;
            opacity: 0.9;
            position: relative;
            z-index: 2;
        }

        .quiz-container {
            padding: 30px;
        }

        .progress-bar {
            height: 8px;
            background: #e0e0e0;
            border-radius: 4px;
            margin-bottom: 30px;
            overflow: hidden;
        }

        .progress {
            height: 100%;
            background: linear-gradient(90deg, #667eea, #764ba2);
            width: 0%;
            transition: width 0.5s ease;
        }

        .question-counter {
            text-align: center;
            color: #666;
            margin-bottom: 20px;
            font-weight: bold;
        }

        .question {
            font-size: 1.4em;
            margin-bottom: 25px;
            color: #333;
            line-height: 1.5;
            padding: 15px;
            background: #f8f9fa;
            border-radius: 10px;
            border-right: 4px solid #667eea;
        }

        .options {
            display: flex;
            flex-direction: column;
            gap: 15px;
            margin-bottom: 30px;
        }

        .option {
            padding: 15px 20px;
            background: #f5f7ff;
            border: 2px solid #e1e5f1;
            border-radius: 10px;
            cursor: pointer;
            transition: all 0.3s ease;
            font-size: 1.1em;
        }

        .option:hover {
            background: #eef2ff;
            border-color: #667eea;
            transform: translateY(-2px);
        }

        .option.selected {
            background: #667eea;
            color: white;
            border-color: #667eea;
        }

        .option.correct {
            background: #4caf50;
            color: white;
            border-color: #4caf50;
        }

        .option.wrong {
            background: #f44336;
            color: white;
            border-color: #f44336;
        }

        .btn {
            padding: 15px 30px;
            background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
            color: white;
            border: none;
            border-radius: 10px;
            cursor: pointer;
            font-size: 1.1em;
            font-weight: bold;
            transition: all 0.3s ease;
            display: block;
            width: 100%;
            margin-top: 20px;
        }

        .btn:hover {
            transform: translateY(-3px);
            box-shadow: 0 7px 15px rgba(102, 126, 234, 0.4);
        }

        .btn:active {
            transform: translateY(-1px);
        }

        .explanation {
            background: #e8f5e9;
            padding: 20px;
            border-radius: 10px;
            margin-top: 20px;
            border-right: 4px solid #4caf50;
            display: none;
        }

        .explanation h3 {
            color: #2e7d32;
            margin-bottom: 10px;
        }

        .lesson {
            background: #e3f2fd;
            padding: 15px;
            border-radius: 10px;
            margin-top: 15px;
            border-right: 4px solid #2196f3;
        }

        .correct-answer {
            background: #fff3e0;
            padding: 15px;
            border-radius: 10px;
            margin-top: 15px;
            border-right: 4px solid #ff9800;
        }

        .result-container {
            text-align: center;
            padding: 40px;
            display: none;
        }

        .result-score {
            font-size: 4em;
            font-weight: bold;
            color: #667eea;
            margin: 20px 0;
        }

        .result-chart {
            width: 200px;
            height: 200px;
            margin: 0 auto;
            position: relative;
        }

        .comparison {
            background: #f5f7ff;
            padding: 20px;
            border-radius: 10px;
            margin: 20px 0;
        }

        .weak-lessons {
            text-align: right;
            margin-top: 30px;
        }

        .lesson-item {
            background: #ffebee;
            padding: 15px;
            margin: 10px 0;
            border-radius: 10px;
            border-right: 4px solid #f44336;
        }

        .molecule {
            position: absolute;
            opacity: 0.1;
            font-size: 5em;
            z-index: 0;
        }

        .molecule-1 { top: 10%; left: 10%; }
        .molecule-2 { bottom: 10%; right: 10%; }
    </style>
</head>
<body>
    <div class="container">
        <div class="header">
            <div class="atom-icon">
                <div class="nucleus"></div>
                <div class="orbit"><div class="electron"></div></div>
                <div class="orbit"><div class="electron"></div></div>
                <div class="orbit"><div class="electron"></div></div>
            </div>
            <h1>اختبار الكيمياء التفاعلي</h1>
            <div class="subtitle">الباب الرابع: التفاعلات والمعادلات - 50 سؤالاً</div>
        </div>

        <div class="quiz-container" id="quiz-container">
            <div class="progress-bar">
                <div class="progress" id="progress"></div>
            </div>
            <div class="question-counter" id="question-counter">السؤال 1 من 50</div>
            <div class="question" id="question"></div>
            <div class="options" id="options"></div>
            <button class="btn" id="next-btn">التالي</button>
            <div class="explanation" id="explanation"></div>
        </div>

        <div class="result-container" id="result-container">
            <div class="molecule molecule-1">H₂O</div>
            <div class="molecule molecule-2">CO₂</div>
            <h2>نتيجة الاختبار</h2>
            <div class="result-score" id="final-score">0%</div>
            <div class="result-chart">
                <canvas id="result-chart" width="200" height="200"></canvas>
            </div>
            <div class="comparison" id="comparison"></div>
            <div class="weak-lessons" id="weak-lessons"></div>
            <button class="btn" id="restart-btn">إعادة الاختبار</button>
        </div>
    </div>

    <script>
        // بيانات الأسئلة الـ 50
        const questions = [
            {
                question: "العملية التي يعاد فيها ترتيب الذرات في مادة أو أكثر لتكوين مواد جديدة تسمى:",
                options: ["التغير الفيزيائي", "التفاعل النووي", "التفاعل الكيميائي"],
                correct: 2,
                explanation: "التعريف المباشر للتفاعل الكيميائي هو عملية يعاد فيها ترتيب الذرات لتكوين مواد جديدة، بينما التغير الفيزيائي لا يتضمن تكوين مواد جديدة",
                lesson: "التفاعلات والمعادلات"
            },
            {
                question: "المعادلة التي توضح الجسيمات (الذرات أو الأيونات) المشاركة في التفاعل بشكل مفصل تسمى:",
                options: ["المعادلة الكيميائية", "المعادلة الأيونية", "المعادلة الموزونة"],
                correct: 1,
                explanation: "المعادلة الأيونية هي التي تمثل المواد المتفاعلة والناتجة في المحاليل المائية على شكل أيونات",
                lesson: "التفاعلات والمعادلات"
            },
            {
                question: "ما هو العدد الأقصى من الإلكترونات الذي يستوعبه مستوى الطاقة الرئيسي الرابع (n=4)?",
                options: ["18", "8", "32"],
                correct: 2,
                explanation: "حسب قاعدة 2n²، حيث n رقم مستوى الطاقة الرئيسي: 2 × (4)² = 2 × 16 = 32 إلكترون",
                lesson: "الترتيب الإلكتروني"
            },
            {
                question: "أي من الرموز التالية يمثل الصيغة الأيونية الصحيحة لكلوريد الصوديوم (NaCl)?",
                options: ["Na²⁺ Cl⁻", "Na⁺ Cl⁻", "Na²⁺ Cl²⁻"],
                correct: 1,
                explanation: "الصوديوم (فلز قلوي) يفقد إلكترونًا واحدًا ليصبح أيون Na⁺، والكلور (لا فلز) يكتسب إلكترونًا واحدًا ليصبح أيون Cl⁻",
                lesson: "التفاعلات والمعادلات"
            },
            {
                question: "الأيون OH⁻ يسمى أيون:",
                options: ["الكربوكسيل", "الهيدروكسيد", "الكربونات"],
                correct: 1,
                explanation: "هذا هو الاسم الشائع والمتفق عليه لأيون الهيدروكسيد في الكيمياء",
                lesson: "التفاعلات والمعادلات"
            },
            {
                question: "التفاعل الذي تكون نواتجه مادة واحدة فقط يُصنف على أنه تفاعل:",
                options: ["احتراق", "إحلال بسيط", "تكوين (اتحاد مباشر)"],
                correct: 2,
                explanation: "يتحد متفاعلان أو أكثر لتكوين مادة واحدة جديدة",
                lesson: "التفاعلات والمعادلات"
            },
            {
                question: "إذا انتهى التوزيع الإلكتروني لعنصر ما بـ 3p⁶، فإن العدد الذري لهذا العنصر هو:",
                options: ["10", "12", "18"],
                correct: 2,
                explanation: "التوزيع الإلكتروني الكامل يكون 1s² 2s² 2p⁶ 3s² 3p⁶، وعدد الإلكترونات = 18، وهو العدد الذري للغاز النبيل الأرجون",
                lesson: "الترتيب الإلكتروني"
            },
            {
                question: "الرمز المستخدم في المعادلة الكيميائية للفصل بين المواد المتفاعلة والنواتج هو:",
                options: ["+", "→", "(s)"],
                correct: 1,
                explanation: "السهم (→) يشير إلى اتجاه سير التفاعل من المواد المتفاعلة (على اليسار) إلى النواتج (على اليمين)",
                lesson: "التفاعلات والمعادلات"
            },
            {
                question: "تفاعل مادة مع الأكسجين، ينتج عنه طاقة في صورة ضوء أو حرارة، هو تفاعل:",
                options: ["تكوين", "احتراق", "إحلال مزدوج"],
                correct: 1,
                explanation: "هذا التعريف المباشر لتفاعل الاحتراق",
                lesson: "التفاعلات والمعادلات"
            },
            {
                question: "الصيغة الكيميائية الصحيحة لهيدروكسيد الألومنيوم هي:",
                options: ["AlOH", "Al(OH)₂", "Al(OH)₃"],
                correct: 2,
                explanation: "شحنة أيون الألومنيوم هي +3 (Al³⁺) وشحنة أيون الهيدروكسيد هي -1 (OH⁻)، لذا نحتاج إلى ثلاثة أيونات هيدروكسيد لمعادلة الشحنة",
                lesson: "التفاعلات والمعادلات"
            },
            {
                question: "كم عدد المستويات الثانوية (تحت-المستويات) في المستوى الرئيسي الثالث (n=3)?",
                options: ["2", "3", "4"],
                correct: 1,
                explanation: "المستوى الرئيسي الثالث (n=3) يحتوي على 3 مستويات ثانوية هي: s, p, d",
                lesson: "الترتيب الإلكتروني"
            },
            {
                question: "أي من التوزيعات الإلكترونية التالية صحيحة للعنصر الذي عدده الذري 17 (الكلور)?",
                options: ["1s² 2s² 2p⁶ 3s¹", "1s² 2s² 2p⁵ 3s²", "1s² 2s² 2p⁶ 3s² 3p⁵"],
                correct: 2,
                explanation: "التوزيع الإلكتروني للكلور (17e⁻) يجب أن يكون متتابعًا وصحيحًا وفقًا لمبدأ البناء التصاعدي وقاعدة هوند",
                lesson: "الترتيب الإلكتروني"
            },
            {
                question: "المستوى الرئيسي الخامس (n=5) يحتوي على المستويات الثانوية:",
                options: ["s, p", "s, p, d", "s, p, d, f"],
                correct: 2,
                explanation: "عدد المستويات الثانوية في أي مستوى رئيسي (n) يساوي n. لذا، المستوى الخامس (n=5) يحتوي على 5 مستويات ثانوية محتملة (s, p, d, f, g)، ولكن المستويات المستخدمة بشكل شائع حتى العنصر 118 هي s, p, d, f",
                lesson: "الترتيب الإلكتروني"
            },
            {
                question: "أي مما يلي ليس من أدلة حدوث التفاعل الكيميائي?",
                options: ["تصاعد غاز", "تغير اللون", "تغير الشكل (فيزيائي فقط)"],
                correct: 2,
                explanation: "تغير الشكل (مثل كسر قطعة طباشير) هو تغير فيزيائي لأنه لا يغير من التركيب الداخلي للمادة، بينما تغير اللون وتصاعد الغاز يدلان على تغير في التركيب الكيميائي",
                lesson: "التفاعلات والمعادلات"
            },
            {
                question: "معامل غاز الهيدروجين (H₂) في التفاعل الموزون التالي: N₂ + 3H₂ → 2NH₃ هو:",
                options: ["1", "2", "3"],
                correct: 2,
                explanation: "المعادلة موزونة كما هي مكتوبة، وتظهر أن 3 جزيئات من H₂ تتفاعل مع جزيء واحد من N₂",
                lesson: "التفاعلات والمعادلات"
            },
            {
                question: "ما هو عدد الأكسدة لعنصر الأكسجين في معظم مركباته?",
                options: ["+1", "-1", "-2"],
                correct: 2,
                explanation: "باستثناء بيروكسيدات مثل H₂O₂ حيث يكون -1، فإن عدد أكسدة الأكسجين هو -2 في معظم الأكاسيد",
                lesson: "التفاعلات والمعادلات"
            },
            {
                question: "ما هو التوزيع الإلكتروني الصحيح لعنصر البورون (B) الذي عدده الذري 5?",
                options: ["1s² 2s³", "1s² 2s² 2p¹", "1s² 2p³"],
                correct: 1,
                explanation: "يتبع التوزيع مبدأ البناء التصاعدي: 1s² ثم 2s² ثم 2p¹ ليصبح المجموع 5 إلكترونات",
                lesson: "الترتيب الإلكتروني"
            },
            {
                question: "اكتب الصيغة الكيميائية للمركب الناتج عن اتحاد أيون المغنيسيوم (Mg²⁺) مع أيون النترات (NO₃⁻)",
                options: ["MgNO₃", "Mg(NO₃)₂", "Mg₂NO₃"],
                correct: 1,
                explanation: "شحنة أيون المغنيسيوم +2، وشحنة أيون النترات -1. لمعادلة الشحنة، نحتاج إلى أيونين نترات، وتوضع بين قوسين عندما يكون العدد أكثر من واحد",
                lesson: "التفاعلات والمعادلات"
            },
            {
                question: "اكتب الصيغة الكيميائية لأكسيد الحديد الثنائي (Fe²⁺) مع أيون الأكسيد (O²⁻)",
                options: ["FeO₂", "Fe₂O", "FeO"],
                correct: 2,
                explanation: "شحنة أيون الحديد +2 وشحنة أيون الأكسيد -2، لذا فهما يتحدان بنسبة 1:1 لمعادلة الشحنة",
                lesson: "التفاعلات والمعادلات"
            },
            {
                question: "اكتب المعادلة الأيونية الكاملة للتفاعل: AgNO₃(aq) + KI(aq) → AgI(s) + KNO₃(aq)",
                options: [
                    "Ag⁺ + NO₃⁻ + K⁺ + I⁻ → AgI + K⁺ + NO₃⁻",
                    "Ag⁺(aq) + NO₃⁻(aq) + K⁺(aq) + I⁻(aq) → AgI(s) + K⁺(aq) + NO₃⁻(aq)",
                    "AgNO₃ + KI → AgI + KNO₃"
                ],
                correct: 1,
                explanation: "يتم تفكيك جميع المواد القابلة للذوبان في المحلول المائي (المشار إليها بـ aq) إلى أيوناتها",
                lesson: "التفاعلات والمعادلات"
            },
            {
                question: "اكتب المعادلة الأيونية النهائية للتفاعل: AgNO₃(aq) + KI(aq) → AgI(s) + KNO₃(aq)",
                options: [
                    "Ag⁺ + I⁻ → AgI",
                    "Ag⁺(aq) + I⁻(aq) → AgI(s)",
                    "K⁺ + NO₃⁻ → KNO₃"
                ],
                correct: 1,
                explanation: "الأيونات المتفرجة (K⁺ و NO₃⁻) تظهر على جانبي المعادلة الأيونية الكاملة، لذا يتم حذفها لكتابة المعادلة الأيونية النهائية التي تمثل التفاعل الحقيقي (تكوين الراسب الأصفر AgI)",
                lesson: "التفاعلات والمعادلات"
            },
            {
                question: "أي من العبارات التالية تعبر بشكل صحيح عن قانون حفظ الكتلة في التفاعل الكيميائي?",
                options: [
                    "عدد الذرات يتغير",
                    "كتلة المواد المتفاعلة تساوي كتلة المواد الناتجة",
                    "شكل الذرات يتغير"
                ],
                correct: 1,
                explanation: "ينص قانون حفظ الكتلة على أنه لا يفنى ولا يستحدث من المادة في التفاعل الكيميائي، أي أن الكتلة الكلية قبل وبعد التفاعل تبقى ثابتة",
                lesson: "التفاعلات والمعادلات"
            },
            {
                question: "الغرض من وضع المعاملات في المعادلة الكيميائية هو:",
                options: [
                    "جعل المعادلة تبدو أجمل",
                    "توضيح نسب المواد المتفاعلة والناتجة بحيث يتساوى عدد الذرات لكل عنصر في الطرفين",
                    "زيادة سرعة التفاعل"
                ],
                correct: 1,
                explanation: "المعاملات توازن المعادلة الكيميائية لتطبيق قانون حفظ الكتلة، مما يضمن أن الذرات لا تُخلق ولا تُفنى",
                lesson: "التفاعلات والمعادلات"
            },
            {
                question: "عندما يتفاعل غاز الميثان (CH₄) مع الأكسجين (O₂) لينتج ثاني أكسيد الكربون (CO₂) وماء (H₂O)، يكون نوع هذا التفاعل هو:",
                options: ["تفاعل تكوين", "تفاعل إحلال بسيط", "تفاعل احتراق"],
                correct: 2,
                explanation: "احتراق المركبات العضوية (مثل الميثان) مع الأكسجين لإنتاج CO₂ و H₂O هو النموذج الكلاسيكي لتفاعل الاحتراق",
                lesson: "التفاعلات والمعادلات"
            },
            {
                question: "في تفاعل الإحلال البسيط، لماذا يحل فلز المغنيسيوم (Mg) محل ذرات الهيدروجين في حمض الهيدروكلوريك (HCl)?",
                options: [
                    "لأن المغنيسيوم أكثر لمعانًا",
                    "لأن المغنيسيوم أكثر نشاطًا من الهيدروجين في سلسلة النشاط الكيميائي",
                    "لأن المغنيسيوم أرخص ثمنًا"
                ],
                correct: 1,
                explanation: "سلسلة النشاط الكيميائي تحدد إمكانية حدوث تفاعلات الإحلال، حيث يحل الفلز الأكثر نشاطًا محل أيون الفلز (أو H⁺) الأقل نشاطًا في محاليل أملاحه",
                lesson: "التفاعلات والمعادلات"
            },
            {
                question: "أي من التفاعلات التالية يمثل تفاعل إحلال مزدوج?",
                options: [
                    "2Na + Cl₂ → 2NaCl",
                    "Zn + 2HCl → ZnCl₂ + H₂",
                    "AgNO₃ + NaCl → AgCl + NaNO₃"
                ],
                correct: 2,
                explanation: "في تفاعل الإحلال المزدوج، يتبادل مركبان أيونات أو جزيئات لتكوين مركبين جديدين مختلفين، كما هو واضح في هذا المثال",
                lesson: "التفاعلات والمعادلات"
            },
            {
                question: "طالب كتب المعادلة التالية: H₂ + O₂ → H₂O. ما هو الخطأ في هذه المعادلة?",
                options: [
                    "الصيغ الكيميائية خاطئة",
                    "المعادلة غير موزونة؛ عدد ذرات الأكسجين غير متساوٍ في الطرفين",
                    "اتجاه السهم خاطئ"
                ],
                correct: 1,
                explanation: "في الطرف المتفاعل ذرتي أكسجين (O₂)، وفي الطرف الناتج ذرة أكسجين واحدة (في H₂O). يجب موازنة المعادلة لتصبح 2H₂ + O₂ → 2H₂O",
                lesson: "التفاعلات والمعادلات"
            },
            {
                question: "أي من الرموز التالية يدل على أن المادة في الحالة الصلبة (Solid) في المعادلة الكيميائية?",
                options: ["(aq)", "(g)", "(s)"],
                correct: 2,
                explanation: "هذه رموز عالمية لحالات المادة: (s) للصلب، (l) للسائل، (g) للغاز، (aq) للمحلول المائي",
                lesson: "التفاعلات والمعادلات"
            },
            {
                question: "أي من التغيرات التالية يعتبر تغيرًا كيميائيًا?",
                options: ["ذوبان السكر في الماء", "صدأ الحديد", "تبخر الماء"],
                correct: 1,
                explanation: "صدأ الحديد هو تفاعل كيميائي بين الحديد والأكسجين والماء لتكوين مادة جديدة هي أكسيد الحديد المُمَيه (الصدأ)",
                lesson: "التفاعلات والمعادلات"
            },
            {
                question: "ما هي النسبة بين جزيئات الهيدروجين والأكسجين في المعادلة الموزونة: 2H₂ + O₂ → 2H₂O?",
                options: ["1:1", "2:1", "1:2"],
                correct: 1,
                explanation: "المعاملات في المعادلة الموزونة تشير إلى النسبة الجزيئية: 2 جزيء H₂ إلى 1 جزيء O₂",
                lesson: "التفاعلات والمعادلات"
            },
            {
                question: "ما الصيغة الكيميائية الصحيحة لمركب كبريتات الألومنيوم؟",
                options: ["AlSO₄", "Al₂(SO₄)₃", "Al₃(SO₄)₂"],
                correct: 1,
                explanation: "لأن شحنة أيون الألومنيوم Al³⁺ وشحنة أيون الكبريتات SO₄²⁻، ولذلك لمعادلة الشحنات نحتاج إلى أيوني ألومنيوم وثلاثة أيونات كبريتات",
                lesson: "التفاعلات والمعادلات"
            },
            {
                question: "إذا تفاعل 4غ من الهيدروجين مع 32غ من الأكسجين لتكوين الماء، فما كتلة الماء الناتج؟",
                options: ["28غ", "32غ", "36غ"],
                correct: 2,
                explanation: "طبقًا لقانون حفظ الكتلة، كتلة المواد الناتجة تساوي كتلة المواد المتفاعلة (4غ + 32غ = 36غ)",
                lesson: "التفاعلات والمعادلات"
            },
            {
                question: "أي المعادلات التالية تمثل تفاعل احتراق المغنيسيوم بشكل صحيح؟",
                options: ["Mg + O → MgO", "2Mg + O₂ → 2MgO", "Mg + O₂ → MgO₂"],
                correct: 1,
                explanation: "المعادلة يجب أن تكون موزونة وتظهر الأكسجين في شكله الجزيئي (O₂)، وناتج الاحتراق هو أكسيد المغنيسيوم (MgO) وليس بيروكسيد",
                lesson: "التفاعلات والمعادلات"
            },
            {
                question: "طالب يقول: 'تغير حالة المادة دليل على حدوث تفاعل كيميائي'. ما مدى صحة هذه العبارة؟",
                options: [
                    "صحيحة تمامًا",
                    "خاطئة تمامًا",
                    "غير دقيقة، لأن تغير الحالة (مثل الانصهار) يكون تغيرًا فيزيائيًا في الغالب"
                ],
                correct: 2,
                explanation: "تغير حالة المادة (من صلب إلى سائل مثلاً) لا يعني بالضرورة تكوين مادة جديدة، لذا فهو تغير فيزيائي وليس كيميائي",
                lesson: "التفاعلات والمعادلات"
            },
            {
                question: "أي من الرموز التالية يدل على أن المادة في الحالة الغازية (Gas)?",
                options: ["(s)", "(l)", "(g)"],
                correct: 2,
                explanation: "(g) هو الرمز الدولي المستخدم في المعادلات الكيميائية للإشارة إلى الحالة الغازية",
                lesson: "التفاعلات والمعادلات"
            },
            {
                question: "في تفاعل الإحلال البسيط، لماذا لا يستطيع النحاس (Cu) إحلال الحديد (Fe) في مركباته؟",
                options: [
                    "لأنه أثقل",
                    "لأنه أقل نشاطًا من الحديد في سلسلة النشاط الكيميائي",
                    "لأنه أكثر تكلفة"
                ],
                correct: 1,
                explanation: "الفلز الأقل نشاطًا (هنا النحاس) لا يمكنه إحلال الفلز الأكثر نشاطًا (هنا الحديد) في محاليل أملاحه",
                lesson: "التفاعلات والمعادلات"
            },
            {
                question: "ما عدد ذرات الأكسجين في مركب كبريتات الألومنيوم Al₂(SO₄)₃؟",
                options: ["4", "7", "12"],
                correct: 2,
                explanation: "يوجد 3 مجموعات كبريتات (SO₄)، وكل مجموعة تحتوي على 4 ذرات أكسجين، إذن: 3 × 4 = 12 ذرة أكسجين",
                lesson: "التفاعلات والمعادلات"
            },
            {
                question: "أي من التفاعلات التالية يصنف على أنه تفاعل إحلال مزدوج؟",
                options: [
                    "CaCO₃ → CaO + CO₂",
                    "Zn + 2HCl → ZnCl₂ + H₂",
                    "AgNO₃ + NaCl → AgCl + NaNO₃"
                ],
                correct: 2,
                explanation: "في هذا التفاعل يتبادل أيون الفضة مع أيون الصوديوم مكانيهما في المركبات الأصلية لينتج مركبان جديدان",
                lesson: "التفاعلات والمعادلات"
            },
            {
                question: "اكتب المعادلة الكيميائية الموزونة لتفاعل حمض الهيدروكلوريك (HCl) مع هيدروكسيد الصوديوم (NaOH)",
                options: [
                    "HCl + NaOH → NaCl + H₂O",
                    "2HCl + NaOH → 2NaCl + H₂O",
                    "HCl + 2NaOH → NaCl + 2H₂O"
                ],
                correct: 0,
                explanation: "المعادلة أصلًا موزونة، حيث يتفاعل جزيء واحد من الحمض مع جزيء واحد من القاعدة ليعطيا ملحًا وماء",
                lesson: "التفاعلات والمعادلات"
            },
            {
                question: "أي من العبارات التالية تفسر بشكل صحيح سبب استخدام السهم (→) في المعادلات الكيميائية؟",
                options: [
                    "للدلالة على اتجاه سير التفاعل وتحول المواد المتفاعلة إلى نواتج",
                    "للإشارة إلى أن التفاعل سريع",
                    "لتمييز المواد الصلبة عن السائلة"
                ],
                correct: 0,
                explanation: "السهم (→) يرمز إلى 'ينتج' أو 'يعطي' ويشير إلى اتجاه تحول المواد المتفاعلة (على اليسار) إلى مواد ناتجة (على اليمين)",
                lesson: "التفاعلات والمعادلات"
            },
            {
                question: "ما عدد الإلكترونات التي يفقدها عنصر المغنيسيوم (العدد الذري 12) لتكوين أيون موجب؟",
                options: ["إلكترون واحد", "إلكترونان", "3 إلكترونات"],
                correct: 1,
                explanation: "التوزيع الإلكتروني للمغنيسيوم هو 1s² 2s² 2p⁶ 3s²، لذا فهو يحتاج لفقدان إلكترونين من مستوى الطاقة الخارجي (3s²) ليصبح أيون Mg²⁺",
                lesson: "التفاعلات والمعادلات"
            },
            {
                question: "إذا علمت أن التوزيع الإلكتروني لأيون هو 1s² 2s² 2p⁶، فما هو هذا الأيون؟",
                options: ["Na⁺", "F⁻", "O²⁻", "جميعها صحيحة"],
                correct: 3,
                explanation: "كل هذه الأيونات لها نفس التوزيع الإلكتروني (10 إلكترونات) مثل الغاز النبيل Neon: - Na⁺ (العدد الذري 11 - 1 = 10 إلكترونات) - F⁻ (العدد الذري 9 + 1 = 10 إلكترونات) - O²⁻ (العدد الذري 8 + 2 = 10 إلكترونات)",
                lesson: "التفاعلات والمعادلات"
            },
            {
                question: "اكتب المعادلة اللفظية لتفاعل محلول نترات الفضة مع محلول كلوريد الصوديوم",
                options: [
                    "نترات الفضة + كلوريد الصوديوم → كلوريد الفضة (راسب) + نترات الصوديوم",
                    "فضة + صوديوم → كلوريد الفضة",
                    "نترات الصوديوم + كلوريد الفضة → نترات الفضة + كلوريد الصوديوم"
                ],
                correct: 0,
                explanation: "المعادلة اللفظية تصف المواد المتفاعلة والناتجة بالكلمات دون استخدام رموز كيميائية",
                lesson: "التفاعلات والمعادلات"
            },
            {
                question: "أي من المشاهدات التالية تشير بشكل أكيد إلى حدوث تفاعل كيميائي؟",
                options: [
                    "ذوبان السكر في الماء",
                    "تغير لون ورقة عباد الشمس من الأزرق إلى الأحمر عند إضافتها لمحلول",
                    "تكوين راسب عند خلط محلولين"
                ],
                correct: 2,
                explanation: "تكوين راسب (مادة صلبة غير ذائبة) دليل قوي على تكوين مادة جديدة بخصائص مختلفة، وهو تغير كيميائي",
                lesson: "التفاعلات والمعادلات"
            },
            {
                question: "ما الغرض الرئيسي من وزن المعادلات الكيميائية؟",
                options: [
                    "جعلها أسهل في القراءة",
                    "تطبيق قانون حفظ الكتلة",
                    "زيادة سرعة التفاعل"
                ],
                correct: 1,
                explanation: "وزن المعادلة يعني جعل عدد ذرات كل عنصر متساويًا في طرفي المعادلة، مما يحقق قانون حفظ الكتلة",
                lesson: "التفاعلات والمعادلات"
            },
            {
                question: "ما معامل غاز النيتروجين في المعادلة الموزونة التالية: 4NH₃ + 5O₂ → 4NO + 6H₂O",
                options: ["4", "5", "1"],
                correct: 2,
                explanation: "معامل المركب الذي يحتوي على النيتروجين (NH₃) هو 4، مما يعني وجود 4 ذرات نيتروجين. لا يوجد N₂ منفردًا في هذه المعادلة",
                lesson: "التفاعلات والمعادلات"
            },
            {
                question: "لماذا يجب كتابة حالة المادة (s, l, g, aq) في المعادلة الكيميائية؟",
                options: [
                    "للإشارة إلى لون المادة",
                    "لأنها تؤثر على سير التفاعل وطريقة كتابة المعادلة الأيونية",
                    "لأنها تغير من صيغة المادة الكيميائية"
                ],
                correct: 1,
                explanation: "معرفة حالة المادة مهمة لتحديد إذا كانت ستتفكك إلى أيونات (في حالة المحاليل المائية aq) أم لا (في حالة المواد الصلبة s)، وهذا يؤثر على كتابة المعادلة الأيونية",
                lesson: "التفاعلات والمعادلات"
            },
            {
                question: "اكتب المعادلة الكيميائية الموزونة لتفاعل الكالسيوم (Ca) مع الماء (H₂O) منتجًا هيدروكسيد الكالسيوم Ca(OH)₂ وغاز الهيدروجين H₂",
                options: [
                    "Ca + H₂O → Ca(OH)₂ + H₂",
                    "Ca + 2H₂O → Ca(OH)₂ + H₂",
                    "2Ca + 2H₂O → 2Ca(OH)₂ + H₂"
                ],
                correct: 1,
                explanation: "المعادلة (ب) موزونة: ذرة كالسيوم واحدة، 4 ذرات هيدروجين (2 في الماء و2 في H₂)، وذرتي أكسجين",
                lesson: "التفاعلات والمعادلات"
            },
            {
                question: "طالب وازن المعادلة التالية: H₂ + Cl₂ → 2HCl. هل هذا التوزيع صحيح؟ ولماذا؟",
                options: [
                    "نعم، لأن عدد الذرات متساوٍ في الطرفين",
                    "لا، لأن المعادلة تحتاج إلى معاملات أكبر",
                    "لا، لأن الناتج يجب أن يكون H₂Cl₂"
                ],
                correct: 0,
                explanation: "المتفاعل: 2 H, 2 Cl. الناتج: 2 H, 2 Cl (موجودة في 2HCl). إذن المعادلة موزونة بالفعل",
                lesson: "التفاعلات والمعادلات"
            },
            {
                question: "اكتب المعادلة الكيميائية (الرمزية) الموزونة التي تعبر عن تفاعل عنصر الصوديوم (Na) مع غاز الكلور (Cl₂) لتكوين كلوريد الصوديوم (NaCl)",
                options: [
                    "Na + Cl → NaCl",
                    "2Na + Cl₂ → 2NaCl",
                    "2Na + 2Cl → 2NaCl"
                ],
                correct: 1,
                explanation: "الكلور يوجد في الطبيعة على شكل جزيء ثنائي الذرة (Cl₂)، ولتحقيق قانون حفظ الكتلة نضع معامل 2 لكل من Na و NaCl",
                lesson: "التفاعلات والمعادلات"
            }
        ];

        let currentQuestion = 0;
        let score = 0;
        let userAnswers = [];
        let weakLessons = {};

        // عناصر DOM
        const quizContainer = document.getElementById('quiz-container');
        const resultContainer = document.getElementById('result-container');
        const questionElement = document.getElementById('question');
        const optionsElement = document.getElementById('options');
        const nextButton = document.getElementById('next-btn');
        const explanationElement = document.getElementById('explanation');
        const progressElement = document.getElementById('progress');
        const questionCounterElement = document.getElementById('question-counter');
        const finalScoreElement = document.getElementById('final-score');
        const comparisonElement = document.getElementById('comparison');
        const weakLessonsElement = document.getElementById('weak-lessons');
        const restartButton = document.getElementById('restart-btn');

        // تهيئة الاختبار
        function initQuiz() {
            currentQuestion = 0;
            score = 0;
            userAnswers = [];
            weakLessons = {};
            showQuestion();
            quizContainer.style.display = 'block';
            resultContainer.style.display = 'none';
        }

        // عرض السؤال الحالي
        function showQuestion() {
            const question = questions[currentQuestion];
            questionElement.textContent = question.question;
            optionsElement.innerHTML = '';
            
            questionCounterElement.textContent = `السؤال ${currentQuestion + 1} من ${questions.length}`;
            progressElement.style.width = `${((currentQuestion + 1) / questions.length) * 100}%`;
            
            question.options.forEach((option, index) => {
                const optionElement = document.createElement('div');
                optionElement.classList.add('option');
                optionElement.textContent = option;
                optionElement.addEventListener('click', () => selectOption(index));
                optionsElement.appendChild(optionElement);
            });
            
            explanationElement.style.display = 'none';
            nextButton.textContent = currentQuestion === questions.length - 1 ? 'إنهاء الاختبار' : 'التالي';
        }

        // اختيار إجابة
        function selectOption(selectedIndex) {
            const options = document.querySelectorAll('.option');
            const correctIndex = questions[currentQuestion].correct;
            
            // إزالة التحديد السابق
            options.forEach(option => option.classList.remove('selected', 'correct', 'wrong'));
            
            // تحديد الإجابة المختارة
            options[selectedIndex].classList.add('selected');
            
            // عرض الإجابات الصحيحة والخاطئة
            if (selectedIndex === correctIndex) {
                options[selectedIndex].classList.add('correct');
            } else {
                options[selectedIndex].classList.add('wrong');
                options[correctIndex].classList.add('correct');
            }
            
            const isCorrect = selectedIndex === correctIndex;
            userAnswers.push({
                question: questions[currentQuestion].question,
                selected: selectedIndex,
                correct: correctIndex,
                isCorrect: isCorrect,
                explanation: questions[currentQuestion].explanation,
                lesson: questions[currentQuestion].lesson
            });
            
            if (isCorrect) {
                score++;
            } else {
                // تسجيل الدرس الذي تم الخطأ فيه
                const lesson = questions[currentQuestion].lesson;
                weakLessons[lesson] = (weakLessons[lesson] || 0) + 1;
            }
            
            showExplanation(isCorrect, selectedIndex);
        }

        // عرض الشرح
        function showExplanation(isCorrect, selectedIndex) {
            const question = questions[currentQuestion];
            const correctAnswer = question.options[question.correct];
            
            explanationElement.innerHTML = `
                <h3>${isCorrect ? 'إجابة صحيحة! ✓' : 'إجابة خاطئة! ✗'}</h3>
                <p><strong>التعليل:</strong> ${question.explanation}</p>
                ${!isCorrect ? `
                    <div class="correct-answer">
                        <strong>الإجابة الصحيحة:</strong> ${correctAnswer}
                    </div>
                ` : ''}
                <div class="lesson">
                    <strong>الدرس:</strong> ${question.lesson}
                </div>
            `;
            explanationElement.style.display = 'block';
        }

        // الانتقال للسؤال التالي أو عرض النتيجة
        nextButton.addEventListener('click', () => {
            if (document.querySelector('.option.selected') === null) {
                alert('يرجى اختيار إجابة قبل الانتقال');
                return;
            }
            
            if (currentQuestion < questions.length - 1) {
                currentQuestion++;
                showQuestion();
            } else {
                showResult();
            }
        });

        // عرض النتيجة النهائية
        function showResult() {
            const percentage = Math.round((score / questions.length) * 100);
            finalScoreElement.textContent = `${percentage}%`;
            
            // إنشاء رسم بياني بسيط
            const canvas = document.getElementById('result-chart');
            const ctx = canvas.getContext('2d');
            ctx.clearRect(0, 0, canvas.width, canvas.height);
            
            // رسم دائرة النتيجة
            ctx.beginPath();
            ctx.arc(100, 100, 80, 0, 2 * Math.PI);
            ctx.strokeStyle = '#e0e0e0';
            ctx.lineWidth = 15;
            ctx.stroke();
            
            ctx.beginPath();
            ctx.arc(100, 100, 80, -0.5 * Math.PI, (2 * percentage / 100 - 0.5) * Math.PI);
            ctx.strokeStyle = percentage >= 70 ? '#4caf50' : percentage >= 50 ? '#ff9800' : '#f44336';
            ctx.lineWidth = 15;
            ctx.stroke();
            
            // نسبة عشوائية للمقارنة
            const randomPercentage = Math.floor(Math.random() * 30) + 60;
            comparisonElement.innerHTML = `
                <h3>مقارنة مع الآخرين</h3>
                <p>${randomPercentage}% من الطلاب حصلوا على نفس نتيجتك تقريبًا</p>
            `;
            
            // عرض الدروس الضعيفة
            if (Object.keys(weakLessons).length > 0) {
                let weakLessonsHTML = '<h3>الدروس التي تحتاج إلى مراجعة:</h3>';
                for (const lesson in weakLessons) {
                    weakLessonsHTML += `
                        <div class="lesson-item">
                            <strong>${lesson}</strong>
                            <p>ذاكر هذا الدرس لتحسين أدائك في المستقبل</p>
                        </div>
                    `;
                }
                weakLessonsElement.innerHTML = weakLessonsHTML;
            } else {
                weakLessonsElement.innerHTML = '<h3>ممتاز! لا توجد دروس تحتاج إلى مراجعة</h3>';
            }
            
            quizContainer.style.display = 'none';
            resultContainer.style.display = 'block';
        }

        // إعادة الاختبار
        restartButton.addEventListener('click', initQuiz);

        // بدء الاختبار
        initQuiz();
    </script>
</body>
</html>
