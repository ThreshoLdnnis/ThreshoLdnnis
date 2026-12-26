### Research I Lead & Mentor

I’m the **team lead and research mentor** for the five projects below. I set the research questions and evaluation criteria, assign work, review code and experiments, and integrate the team’s results. For the A-share project, I also run review sessions and ask contributors to reproduce and explain their own pipelines.

| Team project | Research design | Results or stage |
| :--- | :--- | :--- |
| **[Credit Risk & Explainable ML](https://github.com/ThreshoLdnnis/credit-risk-scoring-team)** | Compare logistic regression, a WOE/IV scorecard and LightGBM using 150,000 labeled records. Fit preprocessing on the training split and use SHAP for global and individual prediction explanations. | Reproducible pipeline and Streamlit dashboard. LightGBM reached **0.8718 ROC AUC** and **0.5780 KS** on the internal holdout. |
| **[A-share Multi-factor Research](https://github.com/ThreshoLdnnis/QuantitativeTeamProject1)** | Build momentum, volatility and relative-volume factors from **50,927 price rows across 30 stocks**. Test signals with IC and quintiles, then simulate month-end rebalancing at the next open with trading costs. | Reference implementation and runnable lessons. In the fixed 2023–2025 teaching sample, the strategy returned **27.01%** cumulatively versus **19.73%** for its same-universe benchmark. Excess return turned negative in 2025. |
| **[Financial Research Assistant](https://github.com/ThreshoLdnnis/LLM-ResearchAssistant)** | Combine BM25 and vector retrieval over filings and broker research. Trace financial metrics and cross-year calculations back to PDF pages, periods and units. | Local workbench with page-level evidence, document filters and exports. The public evaluation covers six A-share companies and reports when evidence is insufficient for a calculation. |
| **Regime-aware Factor Allocation** | Use trend, volatility and trailing factor behavior to adjust weights with information available at the time. Compare against static allocations in rolling out-of-sample tests. | Team research in progress. The evaluation covers turnover, costs, drawdowns and sensitivity to regime definitions. |
| **ML Stock Selection & Explainable Alpha** | Compare Ridge and LightGBM rankings on point-in-time fundamentals, momentum, quality and risk features. Use Rank IC, quintile returns, SHAP and ablations. | Team research in progress. The evaluation tests whether any incremental signal survives trading costs and changes in market conditions. |

<p>
  <img src="assets/credit-risk-auc.svg" width="520" alt="Credit risk ROC AUC on the same 22,508-record internal holdout: logistic regression 0.8235, WOE/IV scorecard 0.8555, LightGBM 0.8718.">
</p>

<details>
<summary><strong>Other research I’ve initiated</strong></summary>

- **Robot action-regret calibration in world-model planning.** In 2D PushT, I compared genuine search rounds with shuffled rounds and unordered candidates under matched initial states, candidates and query budgets. The neural ensemble improved planning performance, while genuine search history showed little gain over shuffled rounds in the paired simulation runs.
- **Financial text and time-series representation.** I aligned 135 FOMC statements and 135 sets of meeting minutes with Treasury yields by their release dates. The initial market experiments found no stable forecasting gain from text. In a simulation with a specified causal mechanism, forecast error fell while individual treatment-effect error rose.
- **Factor decay and universe drift.** I designed a study to distinguish changes in stock-universe composition, feature distributions and predictive relationships when Rank IC deteriorates. Empirical validation is pending.
- **Trading research and ledger simulation.** I initiated a historical study on MU, SOXX and VTI with corporate actions, cash and positions tracked through next-session simulated execution. Five-day confirmation lowered turnover, while return improvements varied across the tests.

</details>

### Products & Engineering

| Project | My role | What shipped or was tested |
| :--- | :--- | :--- |
| **[翎语 Lingo](https://github.com/ThreshoLdnnis/LingoResources)** | Founder, independent designer & developer | Launched a bilingual student resource platform for events, internships, courses and community posts. Built course reading, editorial tools and role-based access with Next.js and Supabase. |
| **[PACT](https://github.com/ThreshoLdnnis/pact-v2)** | Four-person team lead, agent workflow design & integration | Delivered a banking-agent sandbox with task DAGs, clarification, replanning and approval. The simulated ledger supports atomic, idempotent entries and restart recovery. The MVP baseline includes 158 automated tests and 20 HTTP scenarios. |
| **[MathSoul](https://github.com/ThreshoLdnnis/math-team-system)** | Product initiator, workflow design & delivery | Delivered a modeling-team web app and a WeChat mini-program build. Students can discover teammates through card packs, apply to teams and select mentors. The mini-program build passed isolated workflow checks and awaits device testing before release. |
| **[Lingyv / Personal Agent](https://github.com/ThreshoLdnnis/Qsinghua-TencentSmaker)** | Product direction, interaction iteration & code delivery | Shifted the experience toward ongoing companion conversations. Delivered a static demo and code for account-scoped conversations, story cards and consent-based memory. Production backend and live model integration are pending. |
| **Dearbit / 鱼鱼** | Product initiator, interaction design & hardware integration | Built a companion prototype and tested a physical print path from an ESP32 button through a Windows bridge to a Bluetooth thermal printer. Direct printing from the product’s iPhone app remains a development goal. |
| **[CookIdea](https://github.com/ThreshoLdnnis/Cook-Idea)** | Product initiator & prototype builder | Built a draggable 3D brainstorming workspace where skills, goals and constraints become ingredients. The prototype generates ideas with local rules and templates. |

<details>
<summary><strong>More products, industry concepts and interactive work</strong></summary>

- **Campus and event tools.** [Chances](https://github.com/ThreshoLdnnis/Chances) is my student opportunities directory with filters, bookmarks and randomized card packs. For **TAP**, I independently designed and published a bilingual workshop site with digital-card previews and simulated NFC interactions. I also organized a seven-city event dataset with **114 distinct events** after deduplication.
- **WEALTHATHON COPILOT.** Defined requirements and drove delivery of a local competition workbench with position and cash reconciliation, stress tests, trade previews, decision logs and import/restore.
- **[ReForm / Speedwell in the Ruins](https://github.com/ThreshoLdnnis/Speedwell-in-the-Ruins).** Led product and team coordination for a reuse workbench with material passports, inventory matching, 3D assembly views and export. The workbench uses demonstration inventory.
- **Industry concepts.** Led product and technical planning for **COOCLE**, a textile-reuse service concept informed by field visits, and captained the four-person **MetaCruise** team on an AR windshield and smart-cabin concept. Contributed to **AI Supply Mesh**, a hotel distribution prototype and business proposal.
- **Physical products and early agent designs.** Managed the six-person **3D ReFab** team’s textile recycling and additive manufacturing study, co-initiated **Fastyle NailBot** and interviewed users, and scoped workflows for **MathModel AI** and a group-interview simulator.
- **Interactive web work.** [LifeMap](https://github.com/ThreshoLdnnis/WebDesign3-LifeMap) organizes trips across 41 locations. [MovingSpider](https://github.com/ThreshoLdnnis/MovingSpider) experiments with photo-rigged animation and interactive exhibits. [Plinth / Shared Interiors](https://github.com/ThreshoLdnnis/WebDesign11-Books) presents a searchable archive of interior-design books.

</details>

### Interaction Design Portfolio

A collection of my interactive websites, product prototypes, and visual experiments, bringing together all **26 projects** in my [Interaction Design list](https://github.com/stars/ThreshoLdnnis/lists/%E4%BA%A4%E4%BA%92%E8%AE%BE%E8%AE%A1).

| Repository | Introduction |
| :--- | :--- |
| **[White-Collar-Workers](https://github.com/ThreshoLdnnis/White-Collar-Workers)** | A cinematic portfolio that moves from an office desk into a laptop screen. It combines HTML, SVG, WebGL, and video to turn navigation into a continuous camera transition.<br />（一个从办公桌切入笔记本屏幕的电影感作品集。结合 HTML、SVG、WebGL 与视频，让页面导航成为连续的镜头转场。） |
| **[Milkshake-Workshop](https://github.com/ThreshoLdnnis/Milkshake-Workshop)** | An interactive milkshake workshop with three flavors and seven preparation steps. Layered ingredient animations and 21 video clips let visitors follow the making process one action at a time.<br />（一个包含三种口味、七个制作步骤的互动奶昔工坊。通过分层加料动画和 21 段视频，让访客逐步参与制作过程。） |
| **[XmasNote](https://github.com/ThreshoLdnnis/XmasNote)** | A living Christmas scrapbook with eight December spreads and nine motion photographs. A small Three.js tabby adds a playful companion to the browsing experience.<br />（一本会动的圣诞剪贴簿，包含八组十二月主题跨页与九张动态照片。一只用 Three.js 制作的小虎斑猫，为浏览过程增添陪伴感与趣味。） |
| **[Chances](https://github.com/ThreshoLdnnis/Chances)** | A student opportunities directory for discovering events, internships, jobs, and team projects. Filters, bookmarks, and randomized card packs support both focused searching and exploratory browsing.<br />（面向学生的机会发现平台，汇集活动、实习、工作与团队项目。通过筛选、收藏和随机卡包，同时支持目标明确的查找与开放式探索。） |
| **[Eyes-Of-Abyss](https://github.com/ThreshoLdnnis/Eyes-Of-Abyss)** | An experimental art interface that opens with ASCII eyes and fluid typography. Its Baroque poster gallery explores how text, imagery, and motion can build a theatrical visual identity.<br />（一个以 ASCII 眼睛与流体字效开场的实验性艺术界面。巴洛克海报画廊探索文字、图像与动效如何共同塑造戏剧化的视觉风格。） |
| **[Dreamhole](https://github.com/ThreshoLdnnis/Dreamhole)** | A walkable 3D gallery inspired by dreamcore school memories. Visitors explore the work spatially, turning a collection of images into an immersive environment.<br />（一个以梦核校园记忆为灵感、可自由漫游的 3D 画廊。访客通过空间探索浏览作品，让图像集合转化为沉浸式环境。） |
| **[WebDesign12-Street](https://github.com/ThreshoLdnnis/WebDesign12-Street)** | A scrolling journey through an old Shanghai streetscape. Shikumen curtain reveals and Chinese neon signs that illuminate with scrolling connect page movement to the unfolding scene.<br />（一段通过滚动展开的老上海街景之旅。石库门帷幕揭示与随滚动亮起的中文霓虹，将页面移动与场景叙事连接起来。） |
| **[WebDesign14-Heytea](https://github.com/ThreshoLdnnis/WebDesign14-Heytea)** | A HEYTEA product-presentation study built around four full-screen drink scenes. Layered motion and carousel transitions give each product a distinct visual moment.<br />（一项围绕四个全屏饮品场景展开的喜茶产品展示设计练习。通过分层动效与轮播转场，为每款饮品呈现独特的视觉片刻。） |
| **[WebDesign13-MilkTea](https://github.com/ThreshoLdnnis/WebDesign13-MilkTea)** | A single-file WebGL landing page that turns milk tea into a playful interaction. Visitors can punch a seal, move through liquid scroll transitions, and explore interactive boba toppings.<br />（一个将奶茶变成趣味互动的单文件 WebGL 落地页。访客可以击打封膜、体验液体般的滚动转场，并探索可交互的珍珠配料。） |
| **[MovingSpider](https://github.com/ThreshoLdnnis/MovingSpider)** | An interactive curiosity cabinet with a photo-rigged jumping spider, living silk, and 18 collectible objects. Three texture themes give the same collection different visual atmospheres.<br />（一个包含用照片素材制作绑定动画的跳蛛、动态蛛丝与 18 件可收集物品的互动珍奇柜。三种材质主题，让同一组藏品呈现不同的视觉氛围。） |
| **[WebDesign11-Books](https://github.com/ThreshoLdnnis/WebDesign11-Books)** | Plinth / Shared Interiors presents architectural books as an interactive atlas. A drifting 3D book ribbon, shelf browsing, and cinematic reading transitions connect discovery with focused reading.<br />（Plinth / Shared Interiors 将建筑类书籍呈现为互动图谱。漂浮的 3D 书带、书架浏览与电影感阅读转场，连接自由发现与专注阅读。） |
| **[WebDesign8-Rider](https://github.com/ThreshoLdnnis/WebDesign8-Rider)** | A character-led hero experiment with a canvas brush-reveal interaction. Pointer gestures uncover the layered rider composition and make the visitor part of its visual presentation.<br />（一个以骑手角色为核心、带有 Canvas 笔刷揭示效果的首屏设计实验。通过指针涂抹逐步显露分层画面，让访客参与视觉呈现。） |
| **[Music-of-Love](https://github.com/ThreshoLdnnis/Music-of-Love)** | A personal music interface organized around tactile 3D discs and paper-like reading pages. Local audio-player controls connect the visual collection with user-provided playback.<br />（一个围绕具有触感的 3D 光盘与纸张式阅读页面构建的个人音乐界面。本地播放器控件将视觉收藏与用户提供的音频播放连接起来。） |
| **[WebDesign10-PhotoBall](https://github.com/ThreshoLdnnis/WebDesign10-PhotoBall)** | Orbit transforms a photo collection into an interactive 3D image sphere. Its spatial layout offers an alternative to a conventional flat image grid.<br />（Orbit 将照片集合转化为可交互的 3D 图像球体。通过空间布局，为传统平面图片网格提供另一种浏览方式。） |
| **[WebDesign9-PageToCode](https://github.com/ThreshoLdnnis/WebDesign9-PageToCode)** | A Distill-inspired interface recreation study built with HTML, CSS, and JavaScript. Particle scanning and a dark code-editor transition visualize the movement from a webpage to code.<br />（一项受 Distill 启发、使用 HTML、CSS 与 JavaScript 实现的界面复刻练习。粒子扫描与深色代码编辑器转场，将从网页到代码的过程视觉化。） |
| **[ReadingCorner](https://github.com/ThreshoLdnnis/ReadingCorner)** | A personal 3D reading corner containing 51 books. Categories, list editing, and import/export tools make the collection both a visual space and a locally managed library.<br />（一个收录 51 本书的个人 3D 读书角。分类、书单编辑及导入导出工具，让藏书既是视觉空间，也是可在本地管理的个人书库。） |
| **[WebDesign6-RoninX](https://github.com/ThreshoLdnnis/WebDesign6-RoninX)** | Cyber Ronin / Neural Edges places a character hero in a purple starfield. Bilingual controls and a cursor-driven spotlight reveal combine cinematic atmosphere with direct interaction.<br />（Cyber Ronin / Neural Edges 将角色主视觉置于紫色星空之中。双语控件与跟随指针的聚光灯揭示效果，将电影感氛围与直接交互结合起来。） |
| **[WebDesign7-ZFY01](https://github.com/ThreshoLdnnis/WebDesign7-ZFY01)** | A responsive robot hero page centered on the ZFY 01 character. Spotlight reveals and large-scale typography establish a clear visual focus across screen sizes.<br />（一个以 ZFY 01 机器人角色为中心的响应式首屏页面。通过聚光灯揭示与大尺度字体，在不同屏幕尺寸下建立清晰的视觉焦点。） |
| **[WebDesign5-PersonalWeb](https://github.com/ThreshoLdnnis/WebDesign5-PersonalWeb)** | My Mofarigano personal portfolio connects product design, research, and creative development. Editorial motion shapes how visitors move through the work and its supporting stories.<br />（我的 Mofarigano 个人作品集，连接产品设计、研究与创意开发。通过围绕内容编排的动效，引导访客浏览作品及其背后的故事。） |
| **[WebDesign3-LifeMap](https://github.com/ThreshoLdnnis/WebDesign3-LifeMap)** | A pair of interactive map experiences: Halden Stories for climate storytelling and a personal travel map spanning 41 locations. Both use geography as an entry point for exploring stories.<br />（两款交互地图体验：用于气候叙事的 Halden Stories，以及覆盖 41 个地点的个人旅行地图。两者都以地理位置作为探索故事的入口。） |
| **[WebDesign4-Homepage](https://github.com/ThreshoLdnnis/WebDesign4-Homepage)** | A single-file Timofey profile with a responsive Bento layout. Coordinated microinteractions bring movement to a compact presentation of personal information and work.<br />（一个采用响应式 Bento 布局的 Timofey 单文件个人主页。通过协调一致的微交互，为紧凑的个人信息与作品展示增添动态体验。） |
| **[WebDesign2-MeowStar](https://github.com/ThreshoLdnnis/WebDesign2-MeowStar)** | Daydream / MeowStar turns a cat profile into a digital identity card. 3D rotation and click-to-enlarge viewing add playful ways to explore its details.<br />（Daydream / MeowStar 将猫咪个人介绍转化为数字身份卡。通过 3D 旋转与点击放大，以更有趣的方式探索卡片细节。） |
| **[Taptap-NFC-ID-Card](https://github.com/ThreshoLdnnis/Taptap-NFC-ID-Card)** | A promotional website for the TAP digital business-card workshop. Card previews, simulated NFC interactions, and a drawing-and-guessing game make the event experience interactive.<br />（TAP 数字名片工作坊的活动宣传网站。通过卡片预览、模拟 NFC 交互与“你画我猜”游戏，让活动体验更具互动性。） |
| **[WebDesign1-Artist](https://github.com/ThreshoLdnnis/WebDesign1-Artist)** · Private | An artist-themed personal website included in this collection. The repository is private and requires access permission.<br />（本作品集中收录的艺术家主题个人网站。仓库为私有，需要相应权限才能访问。） |
| **[Cook-Idea](https://github.com/ThreshoLdnnis/Cook-Idea)** | CookIdea turns brainstorming into a cooking-inspired 3D workspace. Users drag skills, goals, and constraints together as ingredients; the current prototype generates ideas through local rules and templates.<br />（CookIdea 将头脑风暴转化为烹饪主题的 3D 工作空间。用户把技能、目标与约束作为“食材”拖拽组合；当前原型通过本地规则与模板生成创意。） |
| **[design-library](https://github.com/ThreshoLdnnis/design-library)** | A beginner-friendly UI design collection with prompts, previews, and DIY customization guides. It connects visual examples with practical instructions for adapting an interface.<br />（一个面向初学者的 UI 设计资源集，包含提示词、预览与 DIY 定制指南。将视觉示例与实际操作说明结合，帮助使用者改造和调整界面。） |

### Tools & Practice

| Workflow | Tools and methods | How I use them |
| :--- | :--- | :--- |
| **Data & reproducibility** | Python, SQL, pandas, NumPy, DuckDB, Jupyter | Record data versions and timestamps, check joins and duplicates, and publish notebooks or rerun instructions. |
| **Modeling & backtesting** | scikit-learn, LightGBM, SHAP, Matplotlib, Streamlit | Fit transformations within the training split, compare baselines, and check out-of-sample behavior, costs and failure cases. |
| **Document AI & agents** | BM25, vector retrieval, PDF parsing, FastAPI, Pydantic, SQLite | Link outputs to source pages and separate candidate plans, authorization, execution and receipt checks. |
| **Web, data access & hardware** | TypeScript, React, Next.js, Tailwind CSS, Three.js, PostgreSQL, Supabase, ESP32 | Build bilingual interfaces, role-based content flows, 3D prototypes and device experiments. |
| **Team delivery** | GitHub Issues, pull requests, GitHub Actions, Docker, automated tests | Define interfaces and acceptance criteria, review work, and verify builds, handoffs and recovery paths. |

**Learning in public.** [Quant-for-babies](https://github.com/ThreshoLdnnis/Quant-for-babies) turns market data, backtesting and portfolio risk into runnable lessons and interactive demos. In the [GRID summer-camp notebook](https://github.com/ThreshoLdnnis/Qsinghua-Grid), I cleaned and binned photon events to produce a gamma-ray burst light curve and count spectrum. The [ASCII Profile Lab](https://github.com/ThreshoLdnnis/ascii-profile-lab) documents the terminal-style profile card above and includes an offline demo.
