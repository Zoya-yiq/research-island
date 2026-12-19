# 個人簡歷 v7｜研究島

奶油手帳拼貼風（無綠色）的引導式簡報網站，單一 `index.html`（約 1.6 MB），照片、人物與小島圖皆內嵌，可離線開啟。未建／推 GitHub，未登入任何服務，無外部追蹤器、CDN 或 API key。

## 結構（依核准腳本）
0. 封面「歡迎來到我的研究島」：剪貼字標題、拍立得扇形卡、榮譽款人物視線跟隨滑鼠（上＝仰視、下＝俯視、左右＝側面）、「開始登島」一次點擊自動導覽約 3 分鐘（暫停／上一區／下一區／結束、鍵盤 ←／→／空白／Esc）。
1. 島嶼地圖總覽：手繪小島、11 站地標與虛線路線、捲入時緩慢推近。
2. 碼頭 30 秒速覽：拍立得數據卡。
3. 研究島主路線：11 站，捲動 scrub 驅動虛線繪製與人物行走，拍立得故事卡含困難／行動／結果；機台故障站灰階低谷，金牌站星星爆發，競賽比讚款登場。
4. 工廠區產學實作：操作機械手臂款人物。
5. 頒獎台獲獎 12 卡：分類篩選、翻卡、星星爆發；頒獎正裝捧獎盒人物。
6. 燈塔區表達與回饋：展會簡報麥克風人物。
7. 結尾：下一站台科大智動所，往智慧製造發展；「這座島，還在長大」。已移除「給委員的話」。

全站右下角拿筆電小子晴陪跑：往下滑向右跑、往上滑轉身向左、停下正面看你，點她換便利貼對話。

## 人物素材
使用 Zoya 上傳的兩張 360° 人物表，切出 12 個視角（榮譽款 5 視角、筆電款正／左／右、手臂款、獎盒款、麥克風款、比讚款），去背羽化後內嵌。

## 技能應用（Emil + GSAP，皆原生離線實作，無 CDN）
- Emil emil-design-eng：自訂 ease-out cubic-bezier(.23,1,.32,1)、按鈕 :active scale(.97)、70ms stagger、只動 transform/opacity、reduced-motion 降級。
- GSAP core：transform 別名思維（translate/rotate/scale）。
- GSAP ScrollTrigger：scrub 原理，路線繪製與站點進度綁定捲動（rAF 節流）。
- GSAP timeline：導覽章節序列 12/18/18/60/18/22/16/16 秒，合計約 3 分鐘，可暫停／跳章。
- prefers-reduced-motion：停用自動動畫與陪跑彈跳；無 JS 時內容可見。

## 隱私
noindex/nofollow/noarchive/nosnippet/noimageindex；頁尾指定版權原文；無青年百億／BCIT／加拿大內容；手機單欄與列印／存 PDF。

## v7.1 平滑 360 跟隨修復
- 封面榮譽款：15 個方向幀（5 欄×3 列，上/中/下視線），連續向量＋阻尼 rAF＋雙線性混合最近 4 幀，滑鼠/觸控拖曳皆可，閒置緩慢回正。
- 陪跑筆電款：6 幀跑步循環，幀相位依捲動距離推進、方向翻轉、同步彈跳，停下回正面。
- 套用 Emil（阻尼跟隨、transform/opacity）與 GSAP（scrub 原理）已檢查安全的文字版 skill，無外部程式碼/CDN。

## v8 研究島封面（2026-12-15）
粉橘水彩＋方格筆記本、剪貼字、貼紙卡；左探險人物 3x3 平滑視線、右 3D 等距小島（視差傾斜/漂浮/hover 發光/點擊 zoom 轉場）、島上 4 迷你人物行走/操作/討論循環；進入後獎牌導覽員 15 幀平滑視線＋滑鼠跟隨講解。元件容器 data-component: explorer/island/island-minis/medal-guide，可替換去背圖。技能：Emil（ease-out/按壓回饋/stagger/reduced-motion）、GSAP core/timeline/scrolltrigger 原生實作、Canvas 構圖；皆文字版安全 skill，無外部程式碼。

## v9 正式版（2026-12-15，Zoya 核准檢查過的外部程式）
- v8 備份：index-v8-backup.html
- 真 3D：Three.js r187（npm three@0.187.0，MIT，mrdoob/three.js）本地 vendor/three.module.min.js + three.core.js（jsDelivr Terser 壓縮官方 build 檔），執行時無 CDN。
  - three.module.min.js sha256 49bfc58c4097915b4fcf08ed1ee245c0da687f02d35908f38266dbd3d5324ac2
  - three.core.js sha256 60880f0fd017e6ad08a80c2f0f7015c336ba0a5b6dbdde733b9272ca89eb95e2
- 動畫：GSAP 3.15.1 + ScrollTrigger（GreenSock/Webflow，Standard no-charge license，免費含商用；非 MIT，不得做成與 Webflow 競爭的 no-code 動畫工具）本地 vendor/。
  - gsap.min.js sha256 3d1bea374ab1b703cc5c4105358eec63c4465efdc573931dc116e34a0a190c1b
  - ScrollTrigger.min.js sha256 b5bb360661f478f0ff6ffa11500d8ce5e2b6aaf6f7288237cdca3aac9548035a
- 無追蹤器、無登入、無上傳、無 API key、無個資；no-WebGL 時顯示靜態小島圖備援。
- 技能：Emil emil-design-eng、GSAP core/timeline/scrolltrigger/performance、Canvas 構圖（皆已檢查文字版 pinned）。

- 2026-12-15 v9.1: removed ISLAND MAP overview section per Zoya; tour now 7 sections, island click enters dock.

## v9.4 照片與影片牆（2026-12-16）
- 新增 PART 04「照片與影片」相簿區（工廠區後、頒獎台前）：14 張真實照片拍立得牆（膠帶/傾斜/hover 扶正/點擊 lightbox 放大、Esc 關閉、焦點還原）＋ 6 支真實影片卡（poster、controls、playsinline、preload=none、同時只播一支）。照片與影片引用 Zoya 自己公開 portfolio 的 img/video URL（皆已驗證 200；mp4 為二進位無法 snapshot 推送），說明文字取自 portfolio 原文。
- 封面新增 Photos・照片影片貼紙入口；自動導覽改 8 區（相簿區 30 秒），PART 編號順延。
- 實際讀取並套用的已安裝 skill：emil_design_skills wrapper + emil-design-eng（ease-out cubic-bezier(.23,1,.32,1)、:active scale(.97)、hover 媒體查詢閘門、只動 transform/opacity、reduced-motion、lightbox 從 scale(.95) 進入）；gsap_animation_skills wrapper + gsap-core + gsap-scrolltrigger + gsap-performance（ScrollTrigger.batch 一次性 stagger 0.07s 進場、transform/opacity、load 後 refresh、reduced-motion 不設隱藏）；canvas_design wrapper + upstream（奶油手帳拼貼構圖、照片為主角、文字極簡、無綠色）。皆文字版 pinned skill，無新外部程式/CDN/追蹤器。

## v10 全面重新設計（2026-12-16，Zoya：全部搬過來、整體重設計、很怪而且很卡）
- 內容全遷移自 Zoya 公開 portfolio：83 張真實照片/獎狀（5 分類照片牆：產線與工廠 27、獎狀證照 17、競賽與發表 14、主持與服務 13、iENA 12）、6 支影片、11 站成長歷程、研究、產學、12 項獲獎/證照、表達回饋、速覽數據。仍排除青年百億/BCIT/加拿大/給委員，結尾台科大智動所/智慧製造。照片影片引用 portfolio 公開 URL（95 個資產 URL 全驗證 200），說明取自 portfolio 原文。
- 結構：封面（剪貼字＋真實照片拼貼＋Q 人物滑鼠跟隨）→ 速覽 → 成長歷程 → 研究 → 產學與影片 → 獲獎 → 照片牆（分類篩選＋lightbox）→ 表達回饋 → 結尾；sticky 章節導覽。
- 效能（卡頓主因與修法）：移除 Three.js 真 3D 與 GSAP vendor 載入（three 814KB＋gsap/scrolltrigger 118KB＋island3d 107KB 不再載入）、57 張 data-URI 內嵌圖（2.1MB HTML）改為 portfolio URL＋loading=lazy/decoding=async＋aspect-ratio 預留空間防 CLS，index.html 2,169,555 → 122,382 bytes；5 個 rAF 迴圈合併為 1 個（閒置/隱藏自動停）；星星軌跡限封面、90ms 節流、上限 12 顆；影片 preload=none＋poster、同時只播一支、切背景暫停；content-visibility:auto 跳過離屏章節渲染；動畫只用 transform/opacity；reduced-motion 與手機單欄降級。
- 實際讀取並套用的 skill：emil_design_skills wrapper＋emil-design-eng＋animation-performance＋fix-layout-shift＋performance-cheatsheet（transform/opacity、ease-out、:active scale(.97)、hover 閘門、aspect-ratio 防 CLS、reduced-motion）；gsap_animation_skills wrapper＋gsap-core＋gsap-scrolltrigger＋gsap-performance（stagger 節奏與 transform 原則以原生 IntersectionObserver 實作以減載入，batch 進場概念）；canvas_design wrapper＋upstream（奶油手帳拼貼、照片為主角、文字極簡、無綠色）。
- 限制：headless Chromium 截圖仍被 Hatch WebGL domain policy 擋下，未做像素級視覺 QA；照片依賴 portfolio 站資產（同帳號公開站）。

## v11 秘密森林（2026-12-16，Zoya 選「照影片用苔蘚綠森林」）
- 風格語言取自抖音作者 oiòi「walk with Zilin」秘密森林（全螢幕苔蘚場景、小徑粉紅小門、物件導覽、手寫弧排字、慢柔動效）；主視覺為原創生成插畫（182KB webp 內嵌），未複製作者圖文/IP。此站綠色為 Zoya 明確選擇，取代先前不用綠色規則（僅此站）。
- 保留 v10 全部內容：84 張照片/獎狀（補入 114-2 全班第一獎狀，學號遮罩版）、6 支影片、11 站、研究、產學、12 獲獎、照片牆、表達回饋、台科大結尾；無青年百億/BCIT/加拿大/給委員。
- 效能：index 476KB；圖片懶載入、影片 preload=none、content-visibility、transform/opacity 動畫、單一 parallax rAF（離屏/隱藏暫停）、reduced-motion 降級。
- Skill 實際讀取套用：emil_design_skills（wrapper、emil-design-eng、animation-performance、fix-layout-shift）、gsap_animation_skills（wrapper、gsap-core、gsap-scrolltrigger、gsap-performance；以原生實作減載入）、canvas_design（wrapper、upstream 構圖）。

## v11.1 hero fix (2026-12-16)
- Root cause: objects used <nav>, inheriting global nav top:0 + dark background, stretched over hero.
- Bright full-bleed forest, no top pill nav in hero (appears after hero), scattered SVG object entrances (no emoji/ovals), dialogue only on click, badges removed from hero.
- Skills read/applied: emil emil-design-eng + animation-performance; gsap core + performance (native); canvas composition.

## v11.2 cutout figures around sections (2026-12-16, Zoya: 這些人物可以放在四周)
- 7 transparent cutout figures (me-booth, st-explain, st-farm, st-mc, st-medal, st-travel, st-wood) removed from photo-wall cards; placed as decorations around hero/section edges (9 placements, st-wood/st-medal reused small), full figure object-fit:contain, soft drop-shadow, gentle sway, pointer-events:none, hidden on mobile except cover/voice/ending small.
- Photo wall now 76 real photos/certificates (產線與工廠27、主持與服務6、獎狀證照17、競賽與發表14、iENA12); no raw-filename captions anywhere (cutout captions from portfolio originals: iENA展位比讚/技專成果展解說/農場空心菜/畢業典禮司儀/TIE銅牌/羅騰堡比耶/木椅).
- Skills read/applied: emil emil-design-eng + animation-performance + fix-layout-shift; gsap core + performance (native transform-only); canvas composition.
- v11.3: removed iENA ceremony stage photo (iena-ceremony.jpg, caption iENA 2026：頒獎典禮台上) entirely per Zoya; iENA wall category 12->11, wall total 75.

## v11.4 獲獎卡配獎狀 + 移除 TOEIC (2026-12-19)
- 獲獎紀錄每張卡配對應獎狀縮圖（object-fit:contain 不裁字、lazy、點開 lightbox 放大）：iENA 金牌、INNOPA、專利核准審定、TIE 銅牌、TSPE 金獎、技專入圍、奮發向上、校代表甄選第一名、連續四學期第一（113-1/113-2/114-1/114-2 四張小圖）、數位學伴、專業證照（CNC 乙級/TAIROA/AI 應用規劃師三張小圖；模具丙級無證照照片，未放圖）。配對依據 portfolio 原始圖說，未猜配。
- 依 Zoya 指示全站移除 TOEIC：速覽卡改「專長」、獲獎 TOEIC 卡移除、照片牆 TOEIC 成績單移除；grep TOEIC/多益 = 0。照片牆 74 張（獎狀證照 16）。
- Skills read/applied: emil emil-design-eng + animation-performance + fix-layout-shift (aspect-ratio 預留防 CLS、transform-only hover); gsap core + performance (native); canvas composition.
