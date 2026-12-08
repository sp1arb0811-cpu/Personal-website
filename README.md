<!DOCTYPE html>
<html lang="zh-Hant">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>AMUY | 個人作品集 Portfolio</title>
  <style>
    /* 全域變數與色彩設定：黑、灰、銀極簡冷色調 */
    :root {
      --bg-primary: #0d0d0f;
      --bg-secondary: #16161a;
      --bg-card: #1c1c21;
      --text-main: #f0f0f3;
      --text-muted: #94949e;
      --accent-silver: #c8ccd4;
      --border-color: #2b2b33;
      --transition: all 0.3s ease;
    }

    * {
      margin: 0;
      padding: 0;
      box-sizing: border-box;
    }

    html {
      scroll-behavior: smooth;
      font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, "Noto Sans TC", sans-serif;
      background-color: var(--bg-primary);
      color: var(--text-main);
      line-height: 1.6;
    }

    /* 導覽列 */
    header {
      position: fixed;
      top: 0;
      width: 100%;
      background: rgba(13, 13, 15, 0.85);
      backdrop-filter: blur(10px);
      border-bottom: 1px solid var(--border-color);
      z-index: 1000;
    }

    .nav-container {
      max-width: 1080px;
      margin: 0 auto;
      padding: 1rem 1.5rem;
      display: flex;
      justify-content: space-between;
      align-items: center;
    }

    .logo {
      font-size: 1.25rem;
      font-weight: 700;
      letter-spacing: 2px;
      color: var(--accent-silver);
      text-decoration: none;
    }

    .nav-links {
      display: flex;
      gap: 1.5rem;
      list-style: none;
    }

    .nav-links a {
      color: var(--text-muted);
      text-decoration: none;
      font-size: 0.9rem;
      transition: var(--transition);
    }

    .nav-links a:hover {
      color: var(--text-main);
    }

    /* 主要容器 */
    main {
      max-width: 1080px;
      margin: 0 auto;
      padding: 6rem 1.5rem 3rem;
    }

    section {
      margin-bottom: 5rem;
    }

    .section-title {
      font-size: 1.5rem;
      letter-spacing: 1px;
      margin-bottom: 2rem;
      padding-bottom: 0.5rem;
      border-bottom: 1px solid var(--border-color);
      color: var(--accent-silver);
    }

    /* 個人簡介 Hero 區塊 */
    .hero {
      display: flex;
      flex-direction: column;
      align-items: center;
      text-align: center;
      padding: 3rem 0;
      gap: 1.5rem;
    }

    .avatar {
      width: 130px;
      height: 130px;
      border-radius: 50%;
      object-fit: cover;
      border: 2px solid var(--accent-silver);
      box-shadow: 0 0 25px rgba(200, 204, 212, 0.12);
    }

    .hero h1 {
      font-size: 2rem;
      font-weight: 700;
      letter-spacing: 1px;
    }

    .hero .subtitle {
      color: var(--accent-silver);
      font-size: 1rem;
    }

    .hero .bio {
      max-width: 600px;
      color: var(--text-muted);
      font-size: 0.95rem;
    }

    /* 作品集網格 */
    .filter-buttons {
      display: flex;
      gap: 0.75rem;
      margin-bottom: 1.5rem;
      flex-wrap: wrap;
    }

    .filter-btn {
      background: var(--bg-secondary);
      color: var(--text-muted);
      border: 1px solid var(--border-color);
      padding: 0.4rem 1rem;
      border-radius: 20px;
      cursor: pointer;
      font-size: 0.85rem;
      transition: var(--transition);
    }

    .filter-btn.active,
    .filter-btn:hover {
      background: var(--accent-silver);
      color: var(--bg-primary);
      border-color: var(--accent-silver);
      font-weight: 600;
    }

    .projects-grid {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(300px, 1fr));
      gap: 1.5rem;
    }

    .project-card {
      background: var(--bg-card);
      border: 1px solid var(--border-color);
      border-radius: 8px;
      padding: 1.5rem;
      display: flex;
      flex-direction: column;
      justify-content: space-between;
      transition: var(--transition);
    }

    .project-card:hover {
      transform: translateY(-4px);
      border-color: var(--accent-silver);
    }

    .project-tag {
      font-size: 0.75rem;
      color: var(--accent-silver);
      background: rgba(200, 204, 212, 0.1);
      padding: 0.2rem 0.6rem;
      border-radius: 4px;
      display: inline-block;
      margin-bottom: 0.75rem;
    }

    .project-card h3 {
      font-size: 1.2rem;
      margin-bottom: 0.5rem;
    }

    .project-card p {
      color: var(--text-muted);
      font-size: 0.9rem;
      margin-bottom: 1.25rem;
    }

    .project-link {
      color: var(--accent-silver);
      text-decoration: none;
      font-size: 0.85rem;
      font-weight: 500;
      display: inline-flex;
      align-items: center;
      gap: 0.3rem;
    }

    .project-link:hover {
      text-decoration: underline;
    }

    /* 經歷與技能雙欄排版 */
    .two-col {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(280px, 1fr));
      gap: 2rem;
    }

    .timeline-item {
      border-left: 2px solid var(--border-color);
      padding-left: 1.25rem;
      margin-bottom: 1.5rem;
      position: relative;
    }

    .timeline-item::before {
      content: "";
      position: absolute;
      left: -5px;
      top: 6px;
      width: 8px;
      height: 8px;
      border-radius: 50%;
      background: var(--accent-silver);
    }

    .timeline-item h4 {
      font-size: 1rem;
      color: var(--text-main);
    }

    .timeline-item span {
      font-size: 0.85rem;
      color: var(--text-muted);
    }

    .skill-tags {
      display: flex;
      flex-wrap: wrap;
      gap: 0.6rem;
    }

    .skill-tag {
      background: var(--bg-secondary);
      border: 1px solid var(--border-color);
      padding: 0.4rem 0.85rem;
      border-radius: 6px;
      font-size: 0.85rem;
      color: var(--text-main);
    }

    /* 頁尾 */
    footer {
      text-align: center;
      padding: 2rem 1.5rem;
      border-top: 1px solid var(--border-color);
      color: var(--text-muted);
      font-size: 0.85rem;
    }

    /* 手機版微調 */
    @media (max-width: 600px) {
      .nav-links {
        gap: 1rem;
      }
      .hero h1 {
        font-size: 1.6rem;
      }
    }
  </style>
</head>
<body>

  <!-- 導覽列 -->
  <header>
    <div class="nav-container">
      <a href="#" class="logo">AMUY</a>
      <ul class="nav-links">
        <li><a href="#about">關於我</a></li>
        <li><a href="#projects">作品集</a></li>
        <li><a href="#experience">經歷與技能</a></li>
      </ul>
    </div>
  </header>

  <main>
    <!-- 個人簡介區塊 -->
    <section id="about" class="hero">
      <!-- 大頭貼圖片連結（已幫你填入常用圖床連結，可隨時替換） -->
      <img src="https://ibb.co/kgLMSYcj" alt="林筱婕 AMUY 大頭貼" class="avatar" onerror="this.src='https://via.placeholder.com/150/1c1c21/c8ccd4?text=AMUY'" />
      <div>
        <h1>林筱婕 AMUY</h1>
        <p class="subtitle">國立臺北科技大學 文化事業發展系</p>
      </div>
      <p class="bio">
        熱愛觀察日常細節與在地文化脈絡，擅長透過視覺設計、插畫敘事與展覽策劃，將文化底蘊轉化為具情感共鳴的創意作品。
      </p>
    </section>

    <!-- 作品集區塊 -->
    <section id="projects">
      <h2 class="section-title">精選作品 PROJECTS</h2>
      
      <!-- 分類篩選按鈕 -->
      <div class="filter-buttons">
        <button class="filter-btn active" data-filter="all">全部作品</button>
        <button class="filter-btn" data-filter="design">視覺與插畫</button>
        <button class="filter-btn" data-filter="planning">文化策展與桌遊</button>
        <button class="filter-btn" data-filter="web">網頁與互動</button>
      </div>

      <div class="projects-grid">
        <!-- 作品 1 -->
        <article class="project-card" data-category="planning">
          <div>
            <span class="project-tag">文化策展與桌遊</span>
            <h3>《命運之路》古文明主題桌遊</h3>
            <p>融合古文明歷史元素，負責卡牌插畫繪製、整體版面視覺設計、實體包裝製作與展覽動線規劃。</p>
          </div>
          <a href="#" class="project-link" target="_blank">查看簡報 / 作品細節 →</a>
        </article>

        <!-- 作品 2 -->
        <article class="project-card" data-category="planning">
          <div>
            <span class="project-tag">文化策展與桌遊</span>
            <h3>臺灣宮廟文化主題桌遊</h3>
            <p>實地走訪地方廟宇田野調查，將紅龜粿、祭祀供品等傳統元素轉化為卡牌視覺與遊戲機制。</p>
          </div>
          <a href="#" class="project-link" target="_blank">查看簡報 / 作品細節 →</a>
        </article>

        <!-- 作品 3 -->
        <article class="project-card" data-category="web">
          <div>
            <span class="project-tag">網頁與互動</span>
            <h3>《深夜屋台》互動設計企劃</h3>
            <p>結合日本妖怪文化與屋台氛圍的互動敘事設計，透過視覺與情境引導營造沉浸式體驗。</p>
          </div>
          <a href="#" class="project-link" target="_blank">查看簡報 / 作品細節 →</a>
        </article>

        <!-- 作品 4 -->
        <article class="project-card" data-category="design">
          <div>
            <span class="project-tag">視覺與插畫</span>
            <h3>龜山區公所專題視覺設計</h3>
            <p>針對地方特色與活動主題進行視覺統籌與平面版面設計，傳遞清晰且具親和力的公部門形象。</p>
          </div>
          <a href="#" class="project-link" target="_blank">查看簡報 / 作品細節 →</a>
        </article>

        <!-- 作品 5 -->
        <article class="project-card" data-category="design">
          <div>
            <span class="project-tag">視覺與插畫</span>
            <h3>SDGs 永續發展系列插畫</h3>
            <p>以環境變遷為核心，描繪從污染走向永續共生的視覺轉化歷程，喚起觀者對生態議題的關注。</p>
          </div>
          <a href="#" class="project-link" target="_blank">查看簡報 / 作品細節 →</a>
        </article>

        <!-- 作品 6 -->
        <article class="project-card" data-category="web">
          <div>
            <span class="project-tag">網頁與互動</span>
            <h3>個人音樂推薦網站</h3>
            <p>結合音樂策展與前端網頁切版技術（HTML / CSS / JS），打造兼具聽覺氛圍與極簡美學的分享空間。</p>
          </div>
          <a href="#" class="project-link" target="_blank">前往網站 →</a>
        </article>
      </div>
    </section>

    <!-- 經歷與技能區塊 -->
    <section id="experience">
      <h2 class="section-title">經歷與技能 EXPERIENCE & SKILLS</h2>
      <div class="two-col">
        <div>
          <h3 style="margin-bottom: 1rem; font-size: 1.1rem; color: var(--accent-silver);">學經歷與獲獎</h3>
          <div class="timeline-item">
            <h4>國立臺北科技大學 文化事業發展系</h4>
            <span>在學中（曾就讀互動設計系）</span>
          </div>
          <div class="timeline-item">
            <h4>攝影展比賽 第二名</h4>
            <span>影像創作與日常觀察獲獎肯定</span>
          </div>
          <div class="timeline-item">
            <h4>拓凱新世紀青少年高峰論壇 / 「創遊微翻轉遊戲式學習」嘉年華</h4>
            <span>論壇參與及遊戲化學習專案展出</span>
          </div>
          <div class="timeline-item">
            <h4>台北國際書展現場支援 & 餐飲業外場服務</h4>
            <span>大型展會現場執行與第一線顧客應對經驗</span>
          </div>
        </div>

        <div>
          <h3 style="margin-bottom: 1rem; font-size: 1.1rem; color: var(--accent-silver);">專業技能與證照</h3>
          <div class="skill-tags">
            <span class="skill-tag">Adobe Illustrator</span>
            <span class="skill-tag">Adobe Photoshop</span>
            <span class="skill-tag">Adobe InDesign</span>
            <span class="skill-tag">平面與海報設計</span>
            <span class="skill-tag">插畫與角色設計</span>
            <span class="skill-tag">文化策展與田野調查</span>
            <span class="skill-tag">Canva 簡報視覺設計</span>
            <span class="skill-tag">HTML / CSS / JavaScript</span>
            <span class="skill-tag">族語認證初中級</span>
          </div>
        </div>
      </div>
    </section>
  </main>

  <footer>
    <p>© 2026 AMUY (林筱婕). All Rights Reserved.</p>
  </footer>

  <!-- 作品分類篩選互動腳本 -->
  <script>
    const filterButtons = document.querySelectorAll('.filter-btn');
    const projectCards = document.querySelectorAll('.project-card');

    filterButtons.forEach(button => {
      button.addEventListener('click', () => {
        // 切換按鈕 active 樣式
        filterButtons.forEach(btn => btn.classList.remove('active'));
        button.classList.add('active');

        const filterValue = button.getAttribute('data-filter');

        projectCards.forEach(card => {
          if (filterValue === 'all' || card.getAttribute('data-category') === filterValue) {
            card.style.display = 'flex';
          } else {
            card.style.display = 'none';
          }
        });
      });
    });
  </script>
</body>
</html>
