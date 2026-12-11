<!DOCTYPE html>
<html lang="zh-Hant">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>彭怡瑄的個人介紹 | 國立中興大學</title>
    <style>
        /* 全域設定與配色（採用清新森林綠呼應興大校園感） */
        :root {
            --primary-color: #15803d;
            --primary-light: #dcfce7;
            --bg-color: #f8fafc;
            --card-bg: #ffffff;
            --text-main: #1e293b;
            --text-muted: #64748b;
        }

        body {
            font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, "Helvetica Neue", "Microsoft JhengHei", Arial, sans-serif;
            background-color: var(--bg-color);
            color: var(--text-main);
            line-height: 1.6;
            margin: 0;
            padding: 40px 20px;
            display: flex;
            justify-content: center;
        }

        /* 卡片容器設計 */
        .container {
            max-width: 680px;
            width: 100%;
            background: var(--card-bg);
            padding: 40px;
            border-radius: 16px;
            box-shadow: 0 4px 20px rgba(0, 0, 0, 0.05);
        }

        /* 個人頭像與標題區 */
        .header {
            text-align: center;
            margin-bottom: 32px;
        }

        .avatar {
            width: 120px;
            height: 120px;
            border-radius: 50%;
            object-fit: cover;
            border: 4px solid var(--primary-color);
            margin-bottom: 16px;
            background-color: #e2e8f0;
        }

        h1 {
            margin: 0 0 8px 0;
            font-size: 28px;
        }

        .tagline {
            color: var(--text-muted);
            font-size: 16px;
            margin: 0;
        }

        /* 區塊標題 */
        h2 {
            font-size: 18px;
            border-bottom: 2px solid #e2e8f0;
            padding-bottom: 8px;
            margin-top: 32px;
            margin-bottom: 16px;
            color: var(--primary-color);
        }

        /* 技能與興趣標籤 */
        .skills {
            display: flex;
            flex-wrap: wrap;
            gap: 10px;
            padding: 0;
            list-style: none;
        }

        .skills li {
            background: var(--primary-light);
            color: var(--primary-color);
            padding: 6px 14px;
            border-radius: 20px;
            font-size: 14px;
            font-weight: 500;
        }

        /* 經歷列表 */
        .experience-item {
            margin-bottom: 16px;
        }

        .experience-title {
            font-weight: bold;
            margin: 0;
        }

        .experience-date {
            font-size: 13px;
            color: var(--text-muted);
        }

        /* 聯絡按鈕區 */
        .contact-links {
            display: flex;
            flex-wrap: wrap;
            gap: 12px;
            margin-top: 24px;
        }

        .btn {
            display: inline-block;
            padding: 10px 20px;
            background-color: var(--primary-color);
            color: white;
            text-decoration: none;
            border-radius: 8px;
            font-size: 14px;
            transition: opacity 0.2s;
        }

        .btn:hover {
            opacity: 0.9;
        }

        .btn-outline {
            background-color: transparent;
            color: var(--primary-color);
            border: 1px solid var(--primary-color);
        }
    </style>
</head>
<body>

    <div class="container">
        <!-- 個人基本資料 -->
        <header class="header">
            <img src="https://placeholder.com" alt="彭怡瑄的大頭照" class="avatar">
            <h1>彭怡瑄</h1>
            <p class="tagline">國立中興大學 大三學生 / 持續探索與學習中</p>
        </header>

        <!-- 關於我 -->
        <section>
            <h2>關於我</h2>
            <p>嗨！我是彭怡瑄，目前就讀於國立中興大學三年級。喜歡在課堂與課外活動中嘗試不同領域的挑戰，正在累積實作經驗與專業能力，歡迎與我交流學習或專案合作！</p>
        </section>

        <!-- 專長與興趣 -->
        <section>
            <h2>專長與興趣</h2>
            <ul class="skills">
                <li>團隊溝通與簡報</li>
                <li>資料分析與整理</li>
                <li>專案企劃</li>
                <li>網頁基礎設計</li>
                <li>自主學習</li>
            </ul>
        </section>

        <!-- 校園經歷與專案 -->
        <section>
            <h2>學經歷與社團活動</h2>
            <div class="experience-item">
                <p class="experience-title">國立中興大學 — 大學部三年級</p>
                <span class="experience-date">2024 - 至今</span>
                <p>修習系上核心專業課程，並參與分組專題研究與校園活動籌備。</p>
            </div>
            <div class="experience-item">
                <p class="experience-title">系學會 / 社團幹部（可替換為你的實際經歷）</p>
                <span class="experience-date">2025 - 2026</span>
                <p>協助規劃活動流程、跨組溝通協調與宣傳文案撰寫。</p>
            </div>
        </section>

        <!-- 聯絡方式 -->
        <section>
            <h2>聯絡我</h2>
            <div class="contact-links">
                <a href="mailto:your.email@example.com" class="btn">寄送 Email</a>
                <a href="https://instagram.com" target="_blank" class="btn btn-outline">Instagram</a>
                <a href="https://github.com" target="_blank" class="btn btn-outline">GitHub / 作品集</a>
            </div>
        </section>
    </div>

</body>
</html>
