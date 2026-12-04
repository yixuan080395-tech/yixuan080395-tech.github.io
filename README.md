<!DOCTYPE html>
<html lang="zh-Hant">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>王大明的個人介紹</title>
    <style>
        /* 全域設定與配色 */
        :root {
            --primary-color: #2563eb;
            --bg-color: #f8fafc;
            --card-bg: #ffffff;
            --text-main: #1e293b;
            --text-muted: #64748b;
        }

        body {
            font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, "Helvetica Neue", Arial, sans-serif;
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

        /* 技能標籤 */
        .skills {
            display: flex;
            flex-wrap: wrap;
            gap: 10px;
            padding: 0;
            list-style: none;
        }

        .skills li {
            background: #eff6ff;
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
            <img src="https://placeholder.com" alt="個人大頭照" class="avatar">
            <h1>王大明 (David Wang)</h1>
            <p class="tagline">前端工程師 / UI 設計愛好者 / 咖啡成癮者</p>
        </header>

        <!-- 關於我 -->
        <section>
            <h2>關於我</h2>
            <p>你好！我是一位熱愛網頁開發與介面設計的工程師。喜歡將複雜的問題拆解為簡潔直覺的使用者體驗，目前專注於現代前端技術與響應式網頁設計。</p>
        </section>

        <!-- 專業技能 -->
        <section>
            <h2>專業技能</h2>
            <ul class="skills">
                <li>HTML5 & CSS3</li>
                <li>JavaScript</li>
                <li>響應式網頁設計 (RWD)</li>
                <li>UI/UX 介面規劃</li>
                <li>Git 版本控制</li>
            </ul>
        </section>

        <!-- 學經歷 -->
        <section>
            <h2>經歷與專案</h2>
            <div class="experience-item">
                <p class="experience-title">前端工程師 — 某某科技公司</p>
                <span class="experience-date">2024 - 至今</span>
                <p>負責公司官方網站改版與內部管理系統介面開發，提升整體載入速度與行動裝置瀏覽體驗。</p>
            </div>
        </section>

        <!-- 聯絡方式 -->
        <section>
            <h2>聯絡我</h2>
            <div class="contact-links">
                <a href="mailto:example@email.com" class="btn">寄送 Email</a>
                <a href="https://github.com" target="_blank" class="btn btn-outline">GitHub</a>
                <a href="https://linkedin.com" target="_blank" class="btn btn-outline">LinkedIn</a>
            </div>
        </section>
    </div>

</body>
</html>

