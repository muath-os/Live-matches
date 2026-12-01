<!DOCTYPE html>
<html lang="ar" dir="rtl">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>مباريات مباشرة ⚽</title>
    <style>
        body {
            font-family: Tahoma, Arial, sans-serif;
            background-color: #0f172a;
            color: #ffffff;
            margin: 0;
            padding: 20px;
            text-align: center;
        }
        header {
            background-color: #1e293b;
            padding: 20px;
            border-radius: 12px;
            margin-bottom: 25px;
            border-bottom: 3px solid #22c55e;
        }
        h1 { margin: 0; color: #22c55e; font-size: 24px; }
        .match-card {
            background-color: #1e293b;
            border-radius: 12px;
            padding: 15px;
            margin: 15px auto;
            max-width: 500px;
            box-shadow: 0 4px 6px rgba(0,0,0,0.3);
        }
        .teams {
            display: flex;
            justify-content: space-between;
            align-items: center;
            font-size: 18px;
            font-weight: bold;
            margin-bottom: 12px;
        }
        .status {
            background-color: #ef4444;
            color: white;
            padding: 4px 10px;
            border-radius: 20px;
            font-size: 12px;
        }
        .watch-btn {
            display: inline-block;
            background-color: #22c55e;
            color: #000;
            text-decoration: none;
            padding: 10px 25px;
            border-radius: 8px;
            font-weight: bold;
            margin-top: 10px;
        }
    </style>
</head>
<body>

    <header>
        <h1>⚽ مباريات مباشرة</h1>
        <p>متابعة أهم مباريات اليوم لحظة بلحظة</p>
    </header>

    <div class="match-card">
        <div class="teams">
            <span>ريال مدريد</span>
            <span class="status">مباشر الآن</span>
            <span>برشلونة</span>
        </div>
        <p>دوري أبطال أوروبا - الساعة 10:00 مساءً</p>
        <a href="#" class="watch-btn">مشاهدة البث</a>
    </div>

    <div class="match-card">
        <div class="teams">
            <span>ليفربول</span>
            <span class="status" style="background-color: #3b82f6;">قريباً</span>
            <span>مانشستر سيتي</span>
        </div>
        <p>الدوري الإنجليزي - الساعة 08:30 مساءً</p>
        <a href="#" class="watch-btn">تفاصيل المباراة</a>
    </div>

</body>
</html>
