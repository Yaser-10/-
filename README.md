<!DOCTYPE html>
<html lang="ar" dir="rtl">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>منصة الأفكار الإبداعية - Case 10</title>
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.4.0/css/all.min.css">
    <style>
        * {
            box-sizing: border-box;
            margin: 0;
            padding: 0;
        }
        
        body {
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
            line-height: 1.6;
            background: linear-gradient(135deg, #f5f7fa 0%, #e4efe9 100%);
            color: #333;
            padding: 20px;
            min-height: 100vh;
        }
        
        .container {
            max-width: 1200px;
            margin: 0 auto;
            background: rgba(255, 255, 255, 0.95);
            padding: 30px;
            border-radius: 15px;
            box-shadow: 0 10px 30px rgba(0, 0, 0, 0.1);
        }
        
        header {
            text-align: center;
            margin-bottom: 40px;
            padding-bottom: 20px;
            border-bottom: 2px solid #eee;
        }
        
        h1 {
            color: #2c3e50;
            margin-bottom: 15px;
            font-size: 2.8rem;
        }
        
        .subtitle {
            color: #7f8c8d;
            font-size: 1.2rem;
            max-width: 800px;
            margin: 0 auto 25px;
        }
        
        .main-content {
            display: flex;
            flex-wrap: wrap;
            gap: 30px;
            margin: 30px 0;
        }
        
        .idea-generator {
            flex: 1;
            min-width: 300px;
            background: #f8f9fa;
            padding: 25px;
            border-radius: 10px;
            border-right: 4px solid #3498db;
        }
        
        .form-group {
            margin-bottom: 20px;
        }
        
        label {
            display: block;
            margin-bottom: 8px;
            font-weight: bold;
            color: #2c3e50;
        }
        
        select, textarea, input {
            width: 100%;
            padding: 12px;
            border: 1px solid #ddd;
            border-radius: 5px;
            font-family: inherit;
            font-size: 1rem;
        }
        
        button {
            background: #3498db;
            color: white;
            border: none;
            padding: 12px 25px;
            border-radius: 5px;
            cursor: pointer;
            font-size: 1.1rem;
            display: block;
            width: 100%;
            transition: background 0.3s;
        }
        
        button:hover {
            background: #2980b9;
        }
        
        .result {
            flex: 1;
            min-width: 300px;
            background: #e8f4fc;
            padding: 25px;
            border-radius: 10px;
        }
        
        .result h3 {
            color: #2c3e50;
            margin-bottom: 20px;
            text-align: center;
        }
        
        .idea-output {
            background: white;
            padding: 20px;
            border-radius: 8px;
            margin-bottom: 20px;
            box-shadow: 0 3px 10px rgba(0, 0, 0, 0.1);
        }
        
        .steps {
            background: white;
            padding: 20px;
            border-radius: 8px;
            box-shadow: 0 3px 10px rgba(0, 0, 0, 0.1);
        }
        
        .steps ol {
            padding-right: 20px;
        }
        
        .steps li {
            margin-bottom: 10px;
        }
        
        .features {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
            gap: 20px;
            margin: 40px 0;
        }
        
        .feature {
            background: #f8f9fa;
            padding: 20px;
            border-radius: 10px;
            text-align: center;
            transition: transform 0.3s;
        }
        
        .feature:hover {
            transform: translateY(-5px);
        }
        
        .feature-icon {
            font-size: 2.5rem;
            color: #3498db;
            margin-bottom: 15px;
        }
        
        .feature-title {
            font-weight: bold;
            margin-bottom: 10px;
            color: #2c3e50;
        }
        
        footer {
            text-align: center;
            margin-top: 40px;
            color: #7f8c8d;
            font-size: 0.9rem;
        }
        
        @media (max-width: 768px) {
            .main-content {
                flex-direction: column;
            }
            
            h1 {
                font-size: 2.2rem;
            }
        }
    </style>
</head>
<body>
    <div class="container">
        <header>
            <h1>منصة توليد الأفكار الإبداعية</h1>
            <p class="subtitle">Case 10 - أداة متقدمة لتوليد الأفكار المبتكرة وتطوير المشاريع</p>
        </header>
        
        <div class="main-content">
            <div class="idea-generator">
                <h2>مولد الأفكار</h2>
                <div class="form-group">
                    <label for="category">اختر المجال:</label>
                    <select id="category">
                        <option value="technology">تكنولوجيا</option>
                        <option value="education">تعليم</option>
                        <option value="health">صحة</option>
                        <option value="environment">بيئة</option>
                        <option value="entertainment">ترفيه</option>
                        <option value="other">مجالات أخرى</option>
                    </select>
                </div>
                
                <div class="form-group">
                    <label for="problem">صِف المشكلة أو الحاجة:</label>
                    <textarea id="problem" rows="3" placeholder="ما هي المشكلة التي تريد حلها؟"></textarea>
                </div>
                
                <div class="form-group">
                    <label for="resources">الموارد المتاحة:</label>
                    <input type="text" id="resources" placeholder="المهارات، الوقت، الميزانية...">
                </div>
                
                <button onclick="generateIdea()">
                    <i class="fas fa-lightbulb"></i> توليد فكرة
                </button>
            </div>
            
            <div class="result">
                <h3>النتيجة</h3>
                <div class="idea-output">
                    <p id="ideaText">ستظهر الفكرة المولدة هنا بعد الضغط على زر "توليد فكرة"</p>
                </div>
                
                <div class="steps">
                    <h3>خطوات التنفيذ المقترحة:</h3>
                    <ol id="stepsList">
                        <li>اختر مجالًا واصف المشكلة واضغط على توليد فكرة</li>
                        <li>ستحصل على خطة تنفيذية كاملة هنا</li>
                    </ol>
                </div>
            </div>
        </div>
        
        <div class="features">
            <div class="feature">
                <div class="feature-icon">
                    <i class="fas fa-brain"></i>
                </div>
                <div class="feature-title">توليد أفكار مخصصة</div>
                <p>احصل على أفكار مبتكرة تناسب مجالك واحتياجاتك</p>
            </div>
            
            <div class="feature">
                <div class="feature-icon">
                    <i class="fas fa-list-check"></i>
                </div>
                <div class="feature-title">خطط تنفيذية</div>
                <p>خطوات عملية لتحويل الأفكار إلى واقع ملموس</p>
            </div>
            
            <div class="feature">
                <div class="feature-icon">
                    <i class="fas fa-rocket"></i>
                </div>
                <div class="feature-title">سهولة النشر</div>
                <p>نشر مباشر على GitHub Pages بضغطة زر</p>
            </div>
            
            <div class="feature">
                <div class="feature-icon">
                    <i class="fas fa-mobile-alt"></i>
                </div>
                <div class="feature-title">تصميم متجاوب</div>
                <p>يعمل على جميع الأجهزة والشاشات</p>
            </div>
        </div>
        
        <footer>
            <p>Case 10 - منصة توليد الأفكار الإبداعية | تم التطوير باستخدام HTML, CSS, JavaScript</p>
            <p>جاهزة للنشر على GitHub Pages أو أي منصة استضافة أخرى</p>
        </footer>
    </div>

    <script>
        function generateIdea() {
            const category = document.getElementById('category').value;
            const problem = document.getElementById('problem').value;
            const resources = document.getElementById('resources').value;
            
            if (!problem) {
                alert('يرجى وصف المشكلة أو الحاجة أولاً');
                return;
            }
            
            // أفكار عشوائية لكل فئة
            const ideas = {
                technology: [
                    `تطبيق ذكي يستخدم الذكاء الاصطناعي لحل مشكلة ${problem} من خلال ${resources}`,
                    `منصة رقمية توفر حلولاً مبتكرة لـ ${problem} باستخدام ${resources}`,
                    `نظام آلي متكامل يعالج ${problem} بالاعتماد على ${resources}`
                ],
                education: [
                    `برنامج تعليمي تفاععي يركز على ${problem} باستخدام ${resources}`,
                    `منصة تعلم إلكتروني تقدم محتوى مخصص لـ ${problem} عبر ${resources}`,
                    `ورش عمل تدريبية متخصصة في ${problem} بالاستفادة من ${resources}`
                ],
                health: [
                    `حل صحي مبتكر يعالج ${problem} من خلال ${resources}`,
                    `تطبيق للرعاية الصحية يركز على ${problem} باستخدام ${resources}`,
                    `مبادرة مجتمعية لتحسين ${problem} صحياً عبر ${resources}`
                ],
                environment: [
                    `مشروع بيئي مستدام يعالج ${problem} باستخدام ${resources}`,
                    `حل مبتكر لإعادة التدوير والحد من ${problem} عبر ${resources}`,
                    `مبادرة خضراء لمواجهة ${problem} بالاعتماد على ${resources}`
                ],
                entertainment: [
                    `منصة ترفيهية تفاعلية تركز على ${problem} باستخدام ${resources}`,
                    `محتوى ترفيهي مبتكر يعالج ${problem} من خلال ${resources}`,
                    `نشاط ترفيهي تفاععي حول ${problem} بالاستفادة من ${resources}`
                ],
                other: [
                    `مشروع مبتكر يعالج ${problem} في مجالك باستخدام ${resources}`,
                    `فكرة جديدة تجمع بين ${problem} و${resources}`,
                    `مبادرة تركز على ${problem} بالاستفادة من ${resources}`
                ]
            };
            
            // خطوات تنفيذية
            const steps = [
                "حدد الجمهور المستهدف واحتياجاتهم بدقة",
                "أجرِ بحثاً عن الحلول الحالية ونقاط ضعفها",
                "طور النموذج الأولي لفكرتك (Prototype)",
                "اختبر الفكرة مع مستخدمين محتملين واحصل على反馈",
                "حسّن الفكرة بناء على الملاحظات",
                "اطلق النسخة الأولى من مشروعك (MVP)",
                "اجمع البيانات وحلّل النتائج للتطوير المستمر"
            ];
            
            // اختيار فكرة عشوائية من القائمة
            const categoryIdeas = ideas[category] || ideas.other;
            const randomIdea = categoryIdeas[Math.floor(Math.random() * categoryIdeas.length)];
            
            // عرض الفكرة والخطوات
            document.getElementById('ideaText').textContent = randomIdea;
            
            const stepsList = document.getElementById('stepsList');
            stepsList.innerHTML = '';
            steps.forEach(step => {
                const li = document.createElement('li');
                li.textContent = step;
                stepsList.appendChild(li);
            });
        }
    </script>
</body>
</html>
