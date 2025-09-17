<!DOCTYPE html>
<html lang="ar" dir="rtl">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>منصة توليد الأفكار الإبداعية</title>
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
            max-width: 900px;
            margin: 0 auto;
            background: rgba(255, 255, 255, 0.95);
            padding: 30px;
            border-radius: 15px;
            box-shadow: 0 10px 30px rgba(0, 0, 0, 0.1);
        }
        
        header {
            text-align: center;
            margin-bottom: 30px;
            padding-bottom: 20px;
            border-bottom: 2px solid #eee;
        }
        
        h1 {
            color: #2c3e50;
            margin-bottom: 10px;
            font-size: 2.5rem;
        }
        
        .description {
            color: #7f8c8d;
            font-size: 1.1rem;
            max-width: 700px;
            margin: 0 auto;
        }
        
        .platforms {
            display: flex;
            flex-wrap: wrap;
            gap: 20px;
            margin: 30px 0;
            justify-content: center;
        }
        
        .platform-card {
            background: white;
            border-radius: 10px;
            padding: 20px;
            width: 200px;
            text-align: center;
            box-shadow: 0 5px 15px rgba(0, 0, 0, 0.05);
            transition: transform 0.3s, box-shadow 0.3s;
        }
        
        .platform-card:hover {
            transform: translateY(-5px);
            box-shadow: 0 10px 20px rgba(0, 0, 0, 0.1);
        }
        
        .platform-icon {
            font-size: 2.5rem;
            margin-bottom: 15px;
            color: #3498db;
        }
        
        .platform-name {
            font-weight: bold;
            margin-bottom: 10px;
            color: #2c3e50;
        }
        
        .platform-desc {
            font-size: 0.9rem;
            color: #7f8c8d;
            margin-bottom: 15px;
        }
        
        .platform-link {
            display: inline-block;
            background: #3498db;
            color: white;
            padding: 8px 15px;
            border-radius: 5px;
            text-decoration: none;
            font-size: 0.9rem;
            transition: background 0.3s;
        }
        
        .platform-link:hover {
            background: #2980b9;
        }
        
        .steps {
            background: #f8f9fa;
            padding: 25px;
            border-radius: 10px;
            margin: 30px 0;
            border-right: 4px solid #3498db;
        }
        
        .steps h2 {
            color: #2c3e50;
            margin-bottom: 20px;
            text-align: center;
        }
        
        .step {
            display: flex;
            margin-bottom: 20px;
            align-items: flex-start;
        }
        
        .step-number {
            background: #3498db;
            color: white;
            width: 35px;
            height: 35px;
            border-radius: 50%;
            display: flex;
            align-items: center;
            justify-content: center;
            margin-left: 15px;
            flex-shrink: 0;
        }
        
        .step-content {
            flex: 1;
        }
        
        .step-title {
            font-weight: bold;
            margin-bottom: 5px;
            color: #2c3e50;
        }
        
        footer {
            text-align: center;
            margin-top: 30px;
            color: #7f8c8d;
            font-size: 0.9rem;
        }
        
        @media (max-width: 768px) {
            .platforms {
                flex-direction: column;
                align-items: center;
            }
            
            .platform-card {
                width: 100%;
                max-width: 300px;
            }
        }
    </style>
</head>
<body>
    <div class="container">
        <header>
            <h1>نشر موقعك على المنصات المختلفة</h1>
            <p class="description">اختر المنصة المناسبة لنشر موقع توليد الأفكار الإبداعية الذي صممته</p>
        </header>
        
        <div class="platforms">
            <div class="platform-card">
                <div class="platform-icon">
                    <i class="fab fa-github"></i>
                </div>
                <div class="platform-name">GitHub Pages</div>
                <div class="platform-desc">مثالي للمشاريع مفتوحة المصدر، سهل التكامل مع مستودعات GitHub</div>
                <a href="https://pages.github.com/" target="_blank" class="platform-link">اذهب للمنصة</a>
            </div>
            
            <div class="platform-card">
                <div class="platform-icon">
                    <i class="fas fa-cloud-upload-alt"></i>
                </div>
                <div class="platform-name">Netlify</div>
                <div class="platform-desc">نشر سهل بالسحب والإفلات، أداء ممتاز، نطاق مجاني</div>
                <a href="https://www.netlify.com/" target="_blank" class="platform-link">اذهب للمنصة</a>
            </div>
            
            <div class="platform-card">
                <div class="platform-icon">
                    <i class="fas fa-bolt"></i>
                </div>
                <div class="platform-name">Vercel</div>
                <div class="platform-desc">مصمم لمطوري الويب، نشر سريع، مثالي للتطبيقات الأحادية</div>
                <a href="https://vercel.com/" target="_blank" class="platform-link">اذهب للمنصة</a>
            </div>
        </div>
        
        <div class="steps">
            <h2>كيف تنشر موقعك خطوة بخطوة</h2>
            
            <div class="step">
                <div class="step-number">1</div>
                <div class="step-content">
                    <div class="step-title">اختر المنصة المناسبة</div>
                    <div class="step-desc">اختر إحدى المنصات المذكورة أعلاه حسب احتياجاتك</div>
                </div>
            </div>
            
            <div class="step">
                <div class="step-number">2</div>
                <div class="step-content">
                    <div class="step-title">أنشئ حسابًا</div>
                    <div class="step-desc">سجل في المنصة باستخدام بريدك الإلكتروني أو حساب GitHub</div>
                </div>
            </div>
            
            <div class="step">
                <div class="step-number">3</div>
                <div class="step-content">
                    <div class="step-title">احفظ كود الموقع</div>
                    <div class="step-desc">احفظ الكود في ملف HTML على جهازك باسم index.html</div>
                </div>
            </div>
            
            <div class="step">
                <div class="step-number">4</div>
                <div class="step-content">
                    <div class="step-title">انشر الموقع</div>
                    <div class="step-desc">اتبع إرشادات النشر الخاصة بالمنصة التي اخترتها</div>
                </div>
            </div>
            
            <div class="step">
                <div class="step-number">5</div>
                <div class="step-content">
                    <div class="step-title">شارك رابط موقعك</div>
                    <div class="step-desc">احصل على الرابط وشاركه مع الآخرين</div>
                </div>
            </div>
        </div>
        
        <footer>
            <p>تم تصميم هذه الصفحة لمساعدتك على نشر موقع توليد الأفكار الإبداعية بسهولة</p>
            <p>يمكنك حفظ هذا الكود في ملف HTML وتنفيذه مباشرة في أي متصفح</p>
        </footer>
    </div>

    <script>
        // يمكنك إضافة أي وظائف تفاعلية هنا إذا لزم الأمر
    </script>
</body>
</html>
