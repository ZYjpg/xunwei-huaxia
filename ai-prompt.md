# 寻味华夏 · 舌尖上的千年传承 —— AI 提示词

> 本文档是本次 Web 前端期末考核作业使用的 **AI 提示词（Prompt）** 汇总，配合 `ai.txt` 一起提交。
> 「一、完整复现提示词」可整段复制给具备代码生成能力的 AI 工具，用来生成/复现本站点的源码与素材方案；「二、图片生成提示词」「三、音频与视频生成说明」是实际制作中使用的分项提示词与参数。

---

## 一、完整复现提示词（可直接复制使用）

```text
你是一名资深前端工程师兼视觉设计师。请使用原生 HTML5 + CSS3 + JavaScript（不使用任何第三方框架、库或外部 CDN），独立完成一个 Web 前端期末考核静态网站作品「寻味华夏 · 舌尖上的千年传承」。

【一、主题与作者信息】
1. 主题：弘扬中国传统文化，子标题自拟为「寻味华夏 · 舌尖上的千年传承」，聚焦中华传统美食文化；全站中文（简体），<html lang="zh-CN">，UTF-8 编码无乱码。
2. 作者信息（写入 about 页与全站页脚）：制作人 钟易，学号 243817311831，班级 计算机科学与技术18班，学校 成都文理学院，指导老师 朱老师。
3. 站点风格：中国传统配色——中国红（#9e2a2b / #c0392b）、鎏金（#c9a227）、墨色（#2b2b2b）、宣纸米白（#f7f1e3）；标题用中文衬线字体（STSong / SimSun / Noto Serif SC 回退），可加祥云、回纹、金色细线、圆角与柔和阴影等装饰细节；气质典雅、有文化味。

【二、站点目录与文件命名（全部英文文件名，相对路径引用）】
- index.html（首页）、cuisines.html（八大菜系）、festivals.html（节令食俗）、culture.html（烹饪文化）、about.html（关于我们）
- css/style.css（全站唯一样式表）
- images/：10 张原创中国风美食图片（hero-banquet.png、sichuan.png、cantonese.png、dumplings.png、zongzi.png、mooncake.png、tangyuan.png、tanghulu.png、shandong.png、tea-ceremony.png）
- audio/guofeng-bgm.wav（古风背景音乐）
- video/demo.mp4（演示视频）
- ai.txt（AI 提示词记录）、ai-prompt.md（本提示词）、README.md、speech-script.txt、video-guide.md

【三、全站公共部分】
1. 顶部固定导航栏：站名「寻味华夏」+ 5 个页面链接（首页、八大菜系、节令食俗、烹饪文化、关于我们），当前页高亮；屏幕宽度 ≤768px 时显示汉堡按钮，点击展开/收起移动端菜单（JS 实现）。
2. 页脚（每页一致）：版权声明「© 2026 寻味华夏 · Web前端期末作业」；制作者信息（制作人 钟易、学号 243817311831、班级 计算机科学与技术18班、学校 成都文理学院、指导老师 朱老师）；快速导航；联系方式栏（学校、班级、学号）。
3. 回到顶部按钮：滚动后出现，点击平滑回顶。

【四、五个页面的内容与结构】
1. index.html 首页：全屏 Hero 横幅（背景图 + 主标题 + 副标题 + 按钮，「民以食为天」引语）；「经典名馔」图文卡片区（川菜·麻辣鲜香、粤菜·清鲜精致、鲁菜·咸鲜端庄、饺子·团圆之味，配图 + 文字，hover 浮起动效）；「四时有序 · 食随时令」时间轴（饺子与年糕、粽子、月饼、汤圆）；「影像与声音」区嵌入 video/demo.mp4 与 audio/guofeng-bgm.wav；「寻味留言」表单。
2. cuisines.html 八大菜系：介绍语 + 八大菜系对比表格（thead/tbody，含菜系、代表菜、特点等列，表头中国红底、斑马纹、hover 行高亮）；「代表风味赏析」卡片（川菜·巴蜀之魂、粤菜·岭南山海、鲁菜·孔府遗韵、京味小吃·市井烟火，配图）；「中国饮食的四大特征」列表；页底「作品视频演示」区。
3. festivals.html 节令食俗：一年四季的味觉记忆时间轴（饺子·更岁交子、汤圆·团团圆圆、粽子·追思先贤、月饼·花好月圆、糖葫芦·酸甜记忆，配图）；「新春饺子四步做」有序列表；「食物里的文化密码」（① 团圆 ② 祈福 ③ 记忆）；页底「作品视频演示」区。
4. culture.html 烹饪文化：茶食同源·茶文化图文混排（使用 float 浮动排版）；「烹饪技法」卡片（炒·急火快攻、炖·慢火出真味、蒸·原形原味、刀工·化平凡为神奇，配图）；「饮食中的东方哲学」；页底「作品视频演示」区。
5. about.html 关于我们：设计初心；「制作者简介」单人卡片（头像字「钟」、姓名 钟易、学号、学校班级）；「技术实现」三栏卡（结构·HTML5、样式·CSS3、交互·JavaScript）；「作品视频演示」；「联系我们」表单（姓名、邮箱、主题/留言类型、留言内容、提交按钮）；页脚同上。

【五、必须覆盖的技术考核点】
1. CSS 选择器：标签、类、ID、后代、群组、属性、伪类（:hover / :focus / :nth-child / :first-child 等）、伪元素（::before / ::after 装饰）。
2. 盒子模型：margin / padding / border / box-sizing；圆角、阴影。
3. 布局：Flex 弹性布局（导航、卡片网格、页脚多列、表单）；float 浮动实现图文混排（至少 culture 页茶文化处体现）；不允许用任何框架栅格。
4. 背景与边框：背景图 cover、多重背景或渐变、border / border-radius / box-shadow。
5. 交互与动画：hover 过渡（transition）、@keyframes 动画；响应式媒体查询（≤768px 移动端单列、菜单折叠）。
6. HTML：语义化标签（header/nav/main/section/article/footer）；图片 img 带 alt；表格 table；有序列表 ol、无序列表 ul、自定义列表 dl 至少用到；表单控件 input / textarea / select / button 与 label、required 属性；音频 audio controls、视频 video controls 带 poster 与 preload="metadata"。
7. JavaScript（原生，内联或独立均可）：移动端导航开关、滚动后导航阴影/回顶按钮显隐、点击返回顶部平滑滚动、表单校验（非空、邮箱格式、留言长度提示，校验失败显示红色提示且阻止提交，通过显示提交成功提示，不真实发送）。

【六、素材要求】
1. 图片：10 张原创 AI 生成中国风美食图，存入 images/，文件名与内容见上（横幅为丰盛传统宴席，其余为川菜、粤式点心、饺子、粽子、月饼、汤圆、糖葫芦、鲁菜、茶艺茶点）；页面中均以相对路径引用。
2. 音频：用程序合成一段约 24 秒古风纯音乐（以中国传统五声音阶 宫商角徵羽 C D E G A 为基础，正弦波 + 二次泛音 + 柔和包络），保存为 audio/guofeng-bgm.wav，网页中 <audio controls loop> 引用。
3. 视频：video/demo.mp4（时长 ≤3 分钟、文件 ≤10MB），嵌入首页「影像与声音」以及 cuisines / festivals / culture / about 四个页面的「作品视频演示」区（<video controls poster preload="metadata">）。

【七、代码与交付规范】
1. 代码缩进统一 4 空格，类名语义化（如 hero、section-title、card、data-table、site-footer），关键区块写中文注释；
2. 相对路径引用资源；无空链接、无失效引用、无乱码、无未完成占位符；所有页内锚点（href="#xxx"）都要有对应 id；
3. 交付完整可运行站点目录：本地双击 index.html 即可查看，也可直接部署到 GitHub Pages；
4. 同时输出：README.md（作者信息、项目简介、页面表、技术栈、演示视频、本地运行、在线预览链接）、ai.txt（全部 AI 提示词记录）、ai-prompt.md（本提示词）。

请直接输出可运行的完整源码文件，不要只给片段或伪代码。
```

---

## 二、图片生成提示词（共 10 张，均为 AI 原创生成）

生成参数统一为 `1536x1024, quality=medium`，均带 `no text, no watermark`。

| 文件名 | 用途 | Prompt |
|--------|------|--------|
| `hero-banquet.png` | 首页横幅 / 标志 | A grand Chinese traditional food banquet table viewed from a low angle, abundant classic dishes like Peking duck, dumplings, braised fish, dim sum, noodles, tea set, warm golden lantern light, ornate Chinese wooden architecture background, red and gold festive color palette, cinematic food photography, highly detailed, appetizing, no text, no watermark |
| `sichuan.png` | 川菜（麻辣鲜香） | Authentic Sichuan cuisine hot pot and mapo tofu, rich red chili oil, floating chili peppers and Sichuan peppercorns, steaming hot, rustic Chinese ceramic bowls on dark wooden table, dramatic warm lighting, professional food photography, highly detailed, no text, no watermark |
| `cantonese.png` | 粤菜点心 | Elegant Cantonese dim sum bamboo steamers with shrimp dumplings, bbq pork buns and egg tarts, delicate white porcelain teacup beside, soft natural window light, refined Chinese restaurant setting, clean composition, professional food photography, no text, no watermark |
| `dumplings.png` | 饺子（更岁交子） | Traditional Chinese dumplings jiaozi on a wooden board with flour dust, some steaming in a bamboo steamer, red festive paper lanterns blurred background, warm daylight, authentic homemade atmosphere, close-up food photography, highly detailed, no text, no watermark |
| `zongzi.png` | 粽子（端午） | Traditional Chinese rice dumplings zongzi wrapped in green bamboo leaves tied with colorful threads, on a rustic wooden board, dragon boat festival festive atmosphere, warm natural light, close-up food photography, highly detailed, no text, no watermark |
| `mooncake.png` | 月饼（中秋） | Traditional Chinese mooncakes with intricate floral and character patterns arranged on a blue-white porcelain plate, a cup of osmanthus tea, mid-autumn festival, warm golden moonlight ambiance, elegant composition, professional food photography, no text, no watermark |
| `tangyuan.png` | 汤圆（元宵） | Sweet glutinous rice balls tangyuan floating in a bowl of warm syrup with osmanthus flowers, red Chinese lanterns softly blurred behind, lantern festival cozy atmosphere, warm lighting, appetizing close-up food photography, no text, no watermark |
| `tanghulu.png` | 糖葫芦（京味小吃） | Chinese candied haws tanghulu skewers with glossy translucent red sugar coating, traditional Beijing street food, winter festive atmosphere, close-up with soft bokeh background, vibrant colors, professional food photography, no text, no watermark |
| `shandong.png` | 鲁菜（孔府遗韵） | Authentic Shandong cuisine braised sea cucumber and sweet and sour carp, elegant plating on blue and white porcelain, refined Chinese banquet table, soft warm daylight, professional food photography, highly detailed, no text, no watermark |
| `tea-ceremony.png` | 茶艺茶点（茶食同源） | Chinese tea ceremony with purple clay teapot and small tea cups beside traditional pastry snacks, bamboo tea mat, serene Zen atmosphere, soft natural light, warm earthy tones, elegant still life photography, no text, no watermark |

---

## 三、背景音乐与演示视频的 AI 生成说明

### 1. 背景音乐（音频生成 prompt）

> 生成一段 24 秒的中国风纯音乐背景：以中国传统五声音阶「宫、商、角、徵、羽」（C、D、E、G、A）构成旋律，每个音符用正弦波叠加二次泛音，配合正弦形包络模拟古琴、古筝式的拨弦强弱起伏，节奏舒缓、古雅宁静；采样率 22050Hz、单声道、WAV 格式，保存为 `audio/guofeng-bgm.wav`。

实际实现：用 Python 按上述规则合成 48 个音符循环旋律，写入 WAV 文件，页面中以 `<audio controls loop>` 嵌入并默认静音（点击可播放）。

### 2. 讲解视频（AI 配音 + 自动录屏）

- **讲解稿**：见 `speech-script.txt`（约 700 字，分 7 段并标注对应画面时间点）。
- **AI 配音**：调用微软 Edge TTS 中文男声 `zh-CN-YunxiNeural`（自然语速），按 7 段逐字稿合成配音（`video/narration/seg1~seg7.mp3`），并利用词边界时间戳生成 45 条 SRT 字幕（`video/narration/narration.srt`）。
- **画面录制**：用 Playwright 驱动 Edge 浏览器以 1280×720 真实访问本地站点，按照逐字稿时间点自动滚动、点击导航、悬停卡片/表格行、填写表单触发校验、播放背景音乐与返回顶部，并逐帧截图。
- **合成**：把配音、背景音乐（约 10% 音量）与字幕叠加到画面上，用 ffmpeg 以 H.264（CRF 29、preset slow）+ AAC 64kbps 编码，最终得到 `video/demo.mp4`。

**成片规格**：时长 2 分 17.6 秒、1280×720、24fps、约 8.1MB，满足「3 分钟以内、10MB 以内」的要求，已嵌入全站 5 个页面。

---

## 四、实际使用的 AI 工具一览

| 环节 | AI 工具 / 方式 | 产出 |
|------|----------------|------|
| 文案与页面结构 | 对话式大模型生成与修订 | 5 个页面的标题、介绍、卡片文案与页脚 |
| 图片素材 | AI 文生图（提示词见上表） | `images/` 下 10 张原创中国风美食图 |
| 代码生成 | AI 辅助编写原生 HTML/CSS/JS | 全部页面、`css/style.css`、交互脚本 |
| 背景音乐 | Python 程序合成（五声音阶） | `audio/guofeng-bgm.wav` |
| 讲解视频 | Edge TTS 配音 + 逐帧录屏 + ffmpeg 合成 | `video/demo.mp4` 及配音、字幕素材 |
| 提示词归档 | — | 本文件 `ai-prompt.md`、`ai.txt` |
