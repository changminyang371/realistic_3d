<!-- ... existing code ... -->
  <!-- =====================================================================
       第一屏：HERO SECTION（移除大型主標題，聚焦模型工坊實景、藍圖動態與點擊火花反饋）
  ====================================================================== -->
  <section id="hero" class="relative min-h-screen flex items-center justify-center pt-20 overflow-hidden">
    <!-- 第一屏主視覺背景底圖（支援 AI 自動生成與一鍵替換） -->
    <div class="absolute inset-0 pointer-events-none">
      <img data-custom-slot="hero-bg" src="" alt="匠心模魂模型工坊主視覺背景" class="w-full h-full object-cover opacity-45 transition-opacity duration-700" />
      <div class="absolute inset-0 bg-gradient-to-b from-[#08090c]/80 via-[#08090c]/55 to-[#08090c]"></div>
      <div class="absolute top-1/4 left-1/4 w-96 h-96 bg-amber-500/10 rounded-full blur-[120px]"></div>
      <div class="absolute bottom-1/4 right-1/4 w-96 h-96 bg-sky-500/10 rounded-full blur-[120px]"></div>
      <div class="w-full h-1 bg-gradient-to-r from-transparent via-sky-400/25 to-transparent scanline-bar"></div>
    </div>

    <!-- 中央主視覺內容（已刪除大型主標題，保留品牌定位膠囊、精簡標語與互動引導） -->
    <div id="hero-content" class="relative z-10 max-w-4xl mx-auto px-4 sm:px-6 text-center">
      <!-- 頂部狀態標籤 -->
      <div class="hero-stagger inline-flex items-center gap-2.5 px-4 py-1.5 rounded-full bg-slate-900/90 border border-amber-500/35 text-amber-400 text-xs font-mono mb-6 shadow-lg">
        <span class="w-2 h-2 rounded-full bg-amber-400 animate-ping"></span>
        <span>BANDAI ・ TAMIYA ・ FIGURES ・ DETAIL PARTS // 點擊畫面任意處觸發雷射校準</span>
      </div>

      <!-- AI 圖像生成即時狀態指示膠囊 -->
      <div id="ai-render-badge" class="hero-stagger mb-6 flex items-center justify-center gap-2 text-xs font-mono text-sky-400">
        <span class="w-2 h-2 rounded-full bg-sky-400 animate-pulse"></span>
        <span id="ai-render-status">AI 模型攝影棚引擎連線中：正在為萬代、田宮、公仔與門市實景生成專屬寫真...</span>
      </div>

      <!-- 精簡副標題 -->
      <p class="hero-stagger max-w-2xl mx-auto text-slate-200 text-base sm:text-xl font-normal leading-relaxed mb-10 drop-shadow">
        嚴選萬代鋼普拉（Gunpla）、田宮比例軍武超跑與四驅車、日系精品公仔與一番賞、金屬蝕刻片與螢光水貼。<br class="hidden sm:block" />
        每週準時開團預購、實體門市滿牆現貨與專業噴漆工作台一站齊全。
      </p>

      <!-- 行動呼籲按鈕群 -->
      <div class="hero-stagger flex flex-col sm:flex-row items-center justify-center gap-4">
        <a href="#single-take-showcase" class="w-full sm:w-auto px-8 py-4 rounded-xl bg-amber-500 hover:bg-amber-400 text-black font-bold text-base tracking-wide shadow-[0_0_30px_rgba(245,158,11,0.4)] transition-all flex items-center justify-center gap-2 group">
          <span>向下體驗一鏡到底巡禮</span>
          <svg class="w-5 h-5 group-hover:translate-y-1 transition-transform" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M19 14l-7 7m0 0l-7-7m7 7V3"></path></svg>
        </a>
        <a href="#group-builds" class="w-full sm:w-auto px-8 py-4 rounded-xl bg-slate-900/90 hover:bg-slate-800 text-white border border-slate-700 hover:border-sky-400/50 font-medium text-base transition-all flex items-center justify-center gap-2">
          <span class="w-2 h-2 rounded-full bg-sky-400"></span>
          <span>查看四大開團清單</span>
        </a>
      </div>

      <!-- 底部四大核心分類指標 -->
      <div class="hero-stagger grid grid-cols-2 sm:grid-cols-4 gap-4 max-w-3xl mx-auto mt-14 pt-8 border-t border-white/10 font-mono">
        <div>
          <div class="text-xl sm:text-2xl font-bold text-white">BANDAI<span class="text-amber-400">+</span></div>
          <div class="text-xs text-slate-400 mt-1">鋼普拉 / PB魂商店</div>
        </div>
        <div>
          <div class="text-xl sm:text-2xl font-bold text-white">TAMIYA<span class="text-sky-400">+</span></div>
          <div class="text-xs text-slate-400 mt-1">軍模 / 超跑 / 四驅車</div>
        </div>
        <div>
          <div class="text-xl sm:text-2xl font-bold text-white">FIGURE<span class="text-amber-400">+</span></div>
          <div class="text-xs text-slate-400 mt-1">精品公仔 / 景品一番賞</div>
        </div>
        <div>
          <div class="text-xl sm:text-2xl font-bold text-white">DETAIL<span class="text-sky-400">+</span></div>
          <div class="text-xs text-slate-400 mt-1">改套補品 / 螢光水貼</div>
        </div>
      </div>
    </div>
  </section>

  <!-- =====================================================================
       一鏡到底沉浸式巡禮：四大核心開團主題動態推演（PINNED SCROLLYTELLING）
  ====================================================================== -->
  <section id="single-take-showcase" class="relative min-h-screen py-20 flex items-center overflow-hidden border-t border-white/5">
    <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 w-full">
      
      <!-- 區塊頂部標題 -->
      <div class="mb-10 md:mb-12 flex flex-col md:flex-row md:items-end justify-between gap-4">
        <div>
          <div class="font-mono text-xs text-sky-400 tracking-widest uppercase mb-2">// 01. SINGLE-TAKE COLLECTION SHOWCASE</div>
          <h2 class="font-display text-3xl sm:text-5xl font-bold text-white">四大王牌領域：一鏡到底沉浸巡禮</h2>
        </div>
        <p class="text-slate-400 text-sm max-w-md font-mono">
          [持續向下捲動，依序檢視萬代鋼普拉、田宮雙星、精品公仔與精細改套水貼四大核心陣容]
        </p>
      </div>

      <!-- 一鏡到底四幕視覺舞台 -->
      <div class="grid grid-cols-1 lg:grid-cols-12 gap-8 lg:gap-10 items-center">
        
        <!-- 左側：動態景深視覺框（四大核心領域專屬主題圖隨捲動無縫切換） -->
        <div class="lg:col-span-7 relative h-[380px] sm:h-[490px] rounded-2xl overflow-hidden industrial-panel hud-corners group">
          <!-- 視覺 1：萬代鋼普拉／PB魂商店 -->
          <div class="stage-visual-1 absolute inset-0 w-full h-full">
            <img data-custom-slot="group-1" src="" alt="萬代鋼普拉與精密機甲模型" class="w-full h-full object-cover object-center transition-transform duration-700" />
            <div class="absolute inset-0 bg-gradient-to-t from-[#08090c] via-black/20 to-black/30"></div>
            <div class="absolute bottom-5 left-5 right-5 flex items-center justify-between font-mono text-xs">
              <span class="px-3 py-1 rounded bg-black/85 text-amber-400 border border-amber-500/40">01 // 萬代鋼普拉／PB魂商店預購團</span>
              <span class="text-slate-200 bg-black/60 px-2.5 py-1 rounded">HG / RG / MG / PG / 30MS</span>
            </div>
          </div>

          <!-- 視覺 2：田宮軍模／超跑／四驅車工具 -->
          <div class="stage-visual-2 absolute inset-0 w-full h-full opacity-0 scale-110">
            <img data-custom-slot="group-2" src="" alt="田宮比例軍模、跑車與四驅車" class="w-full h-full object-cover object-center" />
            <div class="absolute inset-0 bg-gradient-to-t from-[#08090c] via-black/20 to-black/30"></div>
            <div class="absolute bottom-5 left-5 right-5 flex items-center justify-between font-mono text-xs">
              <span class="px-3 py-1 rounded bg-black/85 text-sky-400 border border-sky-500/40">02 // 田宮軍模／超跑／四驅車工具團</span>
              <span class="text-slate-200 bg-black/60 px-2.5 py-1 rounded">1/35 ARMOR ・ 1/24 CAR ・ MINI 4WD</span>
            </div>
          </div>

          <!-- 視覺 3：日系精品公仔／景品／一番賞 -->
          <div class="stage-visual-3 absolute inset-0 w-full h-full opacity-0 scale-110">
            <img data-custom-slot="group-3" src="" alt="日系精品 PVC 公仔、景品與一番賞" class="w-full h-full object-cover object-center" />
            <div class="absolute inset-0 bg-gradient-to-t from-[#08090c] via-black/20 to-black/30"></div>
            <div class="absolute bottom-5 left-5 right-5 flex items-center justify-between font-mono text-xs">
              <span class="px-3 py-1 rounded bg-black/85 text-amber-400 border border-amber-500/40">03 // 日系精品公仔／景品／一番賞團</span>
              <span class="text-slate-200 bg-black/60 px-2.5 py-1 rounded">SCALE FIGURE ・ NENDOROID ・ KUJI</span>
            </div>
          </div>

          <!-- 視覺 4：精細改套補品／水貼 -->
          <div class="stage-visual-4 absolute inset-0 w-full h-full opacity-0 scale-110">
            <img data-custom-slot="group-4" src="" alt="精細金屬蝕刻片、樹脂改套與螢光水貼" class="w-full h-full object-cover object-center" />
            <div class="absolute inset-0 bg-gradient-to-t from-[#08090c] via-black/20 to-black/30"></div>
            <div class="absolute bottom-5 left-5 right-5 flex items-center justify-between font-mono text-xs">
              <span class="px-3 py-1 rounded bg-black/85 text-sky-400 border border-sky-500/40">04 // 精細改套補品／水貼</span>
              <span class="text-slate-200 bg-black/60 px-2.5 py-1 rounded">ETCHED PARTS ・ RESIN ・ WATER DECALS</span>
            </div>
          </div>
        </div>
<!-- ... existing code ... -->
      <!-- 四大開團卡片網格 -->
      <div class="grid grid-cols-1 md:grid-cols-2 gap-8">
        
        <!-- 開團 1：萬代鋼普拉／PB魂商店預購團 -->
        <div class="tilt-card group rounded-2xl industrial-panel overflow-hidden flex flex-col justify-between reveal-card">
          <div class="card-glare"></div>
          <div>
            <div class="relative h-64 overflow-hidden">
              <img data-custom-slot="group-1" src="" alt="01. 萬代鋼普拉／PB魂商店預購團" class="w-full h-full object-cover group-hover:scale-105 transition-transform duration-500" />
              <div class="absolute inset-0 bg-gradient-to-t from-[#161b26] via-transparent to-black/40"></div>
              <div class="absolute top-4 left-4 px-3 py-1 rounded-full bg-amber-500 text-black font-mono text-xs font-bold">
                每週三 20:00 開團
              </div>
              <div class="absolute top-4 right-4 px-3 py-1 rounded-full bg-black/75 backdrop-blur-md text-amber-300 border border-amber-500/30 font-mono text-xs">
                BANDAI // 萬代專區
              </div>
            </div>
            <div class="p-6 sm:p-8">
              <h3 class="text-2xl font-bold text-white mb-3 group-hover:text-amber-400 transition-colors">
                01. 萬代鋼普拉／PB魂商店預購團
              </h3>
              <p class="text-slate-300 text-sm leading-relaxed mb-5">
                涵蓋最新 RG / MG / MGEX / PG 鋼彈新品、30MM / 30MS 機娘系列、FRS 人物組裝模型，以及日本 Premium Bandai 魂商店限定套件代購與到貨配額保留。
              </p>
              <div class="flex flex-wrap gap-2 mb-6 font-mono text-xs">
                <span class="px-2.5 py-1 rounded bg-slate-800 text-slate-300">#MG/RG/PG鋼普拉</span>
                <span class="px-2.5 py-1 rounded bg-slate-800 text-slate-300">#PB限定品</span>
                <span class="px-2.5 py-1 rounded bg-slate-800 text-slate-300">#30MS機娘</span>
              </div>
            </div>
          </div>
          <div class="px-6 sm:px-8 pb-6 sm:pb-8 pt-4 border-t border-white/5 flex items-center justify-between">
            <div>
              <span class="text-xs text-slate-400 block">日本官方定價換算優惠</span>
              <span class="font-mono text-lg font-bold text-amber-400">0.23 – 0.25 匯率 <span class="text-xs text-slate-400 font-normal">免訂金卡位</span></span>
            </div>
            <button onclick="openBookingModal('01. 萬代鋼普拉／PB魂商店預購團')" class="px-5 py-2.5 rounded-xl bg-amber-500/15 hover:bg-amber-500 text-amber-400 hover:text-black border border-amber-500/40 font-bold text-sm transition-all">
              登記跟團 →
            </button>
          </div>
        </div>

        <!-- 開團 2：田宮軍模／超跑／四驅車工具團 -->
        <div class="tilt-card group rounded-2xl industrial-panel overflow-hidden flex flex-col justify-between reveal-card">
          <div class="card-glare"></div>
          <div>
            <div class="relative h-64 overflow-hidden">
              <img data-custom-slot="group-2" src="" alt="02. 田宮軍模／超跑／四驅車工具團" class="w-full h-full object-cover group-hover:scale-105 transition-transform duration-500" />
              <div class="absolute inset-0 bg-gradient-to-t from-[#161b26] via-transparent to-black/40"></div>
              <div class="absolute top-4 left-4 px-3 py-1 rounded-full bg-sky-500 text-black font-mono text-xs font-bold">
                每週五 20:00 開團
              </div>
              <div class="absolute top-4 right-4 px-3 py-1 rounded-full bg-black/75 backdrop-blur-md text-sky-300 border border-sky-500/30 font-mono text-xs">
                TAMIYA // 田宮雙星
              </div>
            </div>
            <div class="p-6 sm:p-8">
              <h3 class="text-2xl font-bold text-white mb-3 group-hover:text-sky-400 transition-colors">
                02. 田宮軍模／超跑／四驅車工具團
              </h3>
              <p class="text-slate-300 text-sm leading-relaxed mb-5">
                專攻田宮 1/35 二戰及現代戰車、1/24 民用超跑與 F1 賽車、迷你四驅車限定車殼與馬達改裝件，同步開放田宮水性漆、琺瑯墨線液、綠蓋模型膠與金牌斜口鉗團購。
              </p>
              <div class="flex flex-wrap gap-2 mb-6 font-mono text-xs">
                <span class="px-2.5 py-1 rounded bg-slate-800 text-slate-300">#1/35軍模</span>
                <span class="px-2.5 py-1 rounded bg-slate-800 text-slate-300">#1/24超跑</span>
                <span class="px-2.5 py-1 rounded bg-slate-800 text-slate-300">#迷你四驅車與漆料</span>
              </div>
            </div>
          </div>
          <div class="px-6 sm:px-8 pb-6 sm:pb-8 pt-4 border-t border-white/5 flex items-center justify-between">
            <div>
              <span class="text-xs text-slate-400 block">耗材漆料滿額享團購價</span>
              <span class="font-mono text-lg font-bold text-sky-400">全系列 78 折起 <span class="text-xs text-slate-400 font-normal">/ 門市自取免運</span></span>
            </div>
            <button onclick="openBookingModal('02. 田宮軍模／超跑／四驅車工具團')" class="px-5 py-2.5 rounded-xl bg-sky-500/15 hover:bg-sky-500 text-sky-400 hover:text-black border border-sky-500/40 font-bold text-sm transition-all">
              登記跟團 →
            </button>
          </div>
        </div>

        <!-- 開團 3：日系精品公仔／景品／一番賞團 -->
        <div class="tilt-card group rounded-2xl industrial-panel overflow-hidden flex flex-col justify-between reveal-card">
          <div class="card-glare"></div>
          <div>
            <div class="relative h-64 overflow-hidden">
              <img data-custom-slot="group-3" src="" alt="03. 日系精品公仔／景品／一番賞團" class="w-full h-full object-cover group-hover:scale-105 transition-transform duration-500" />
              <div class="absolute inset-0 bg-gradient-to-t from-[#161b26] via-transparent to-black/40"></div>
              <div class="absolute top-4 left-4 px-3 py-1 rounded-full bg-amber-500 text-black font-mono text-xs font-bold">
                每週六 15:00 開團
              </div>
              <div class="absolute top-4 right-4 px-3 py-1 rounded-full bg-black/75 backdrop-blur-md text-amber-300 border border-amber-500/30 font-mono text-xs">
                FIGURES // 精品公仔
              </div>
            </div>
            <div class="p-6 sm:p-8">
              <h3 class="text-2xl font-bold text-white mb-3 group-hover:text-amber-400 transition-colors">
                03. 日系精品公仔／景品／一番賞團
              </h3>
              <p class="text-slate-300 text-sm leading-relaxed mb-5">
                嚴選日版代理正版 PVC 比例完成品（Alter、GSC、壽屋、Megahouse）、黏土人、SHF/Figma 可動系列、萬代眼鏡廠景品整套預購，以及週末門市同步開抽的熱門動漫一番賞配率團。
              </p>
              <div class="flex flex-wrap gap-2 mb-6 font-mono text-xs">
                <span class="px-2.5 py-1 rounded bg-slate-800 text-slate-300">#日版PVC比例公仔</span>
                <span class="px-2.5 py-1 rounded bg-slate-800 text-slate-300">#黏土人/SHF/Figma</span>
                <span class="px-2.5 py-1 rounded bg-slate-800 text-slate-300">#景品與一番賞配率團</span>
              </div>
            </div>
          </div>
          <div class="px-6 sm:px-8 pb-6 sm:pb-8 pt-4 border-t border-white/5 flex items-center justify-between">
            <div>
              <span class="text-xs text-slate-400 block">八角刺人完美盒況保證</span>
              <span class="font-mono text-lg font-bold text-amber-400">NT$ 380 起 <span class="text-xs text-slate-400 font-normal">/ 景品單隻預購</span></span>
            </div>
            <button onclick="openBookingModal('03. 日系精品公仔／景品／一番賞團')" class="px-5 py-2.5 rounded-xl bg-amber-500/15 hover:bg-amber-500 text-amber-400 hover:text-black border border-amber-500/40 font-bold text-sm transition-all">
              登記跟團 →
            </button>
          </div>
        </div>

        <!-- 開團 4：精細改套補品／水貼 -->
        <div class="tilt-card group rounded-2xl industrial-panel overflow-hidden flex flex-col justify-between reveal-card">
          <div class="card-glare"></div>
          <div>
            <div class="relative h-64 overflow-hidden">
              <img data-custom-slot="group-4" src="" alt="04. 精細改套補品／水貼" class="w-full h-full object-cover group-hover:scale-105 transition-transform duration-500" />
              <div class="absolute inset-0 bg-gradient-to-t from-[#161b26] via-transparent to-black/40"></div>
              <div class="absolute top-4 left-4 px-3 py-1 rounded-full bg-sky-500 text-black font-mono text-xs font-bold">
                每週日 19:00 開團
              </div>
              <div class="absolute top-4 right-4 px-3 py-1 rounded-full bg-black/75 backdrop-blur-md text-sky-300 border border-sky-500/30 font-mono text-xs">
                DETAIL UP // 改套水貼
              </div>
            </div>
            <div class="p-6 sm:p-8">
              <h3 class="text-2xl font-bold text-white mb-3 group-hover:text-sky-400 transition-colors">
                04. 精細改套補品／水貼
              </h3>
              <p class="text-slate-300 text-sm leading-relaxed mb-5">
                讓你的萬代機甲與田宮戰車細節全面進化！集結金屬噴口改件與精密蝕刻片、樹脂改造套件、高精準螢光水貼，以及專業鎢鋼刻線刀、打磨海綿與噴筆塗裝耗材團購。
              </p>
              <div class="flex flex-wrap gap-2 mb-6 font-mono text-xs">
                <span class="px-2.5 py-1 rounded bg-slate-800 text-slate-300">#金屬蝕刻片</span>
                <span class="px-2.5 py-1 rounded bg-slate-800 text-slate-300">#樹脂改套/螢光水貼</span>
                <span class="px-2.5 py-1 rounded bg-slate-800 text-slate-300">#刻線刀與塗裝耗材</span>
              </div>
            </div>
          </div>
          <div class="px-6 sm:px-8 pb-6 sm:pb-8 pt-4 border-t border-white/5 flex items-center justify-between">
            <div>
              <span class="text-xs text-slate-400 block">百款機型水貼與蝕刻片齊備</span>
              <span class="font-mono text-lg font-bold text-sky-400">NT$ 90 起 <span class="text-xs text-slate-400 font-normal">/ 水貼補品團購</span></span>
            </div>
            <button onclick="openBookingModal('04. 精細改套補品／水貼')" class="px-5 py-2.5 rounded-xl bg-sky-500/15 hover:bg-sky-500 text-sky-400 hover:text-black border border-sky-500/40 font-bold text-sm transition-all">
              登記跟團 →
            </button>
          </div>
        </div>

      </div>
    </div>
  </section>

  <!-- =====================================================================
       第三幕：門市實景與沉浸式手作空間（STOREFRONT & WORKBENCH SHOWCASE）
  ====================================================================== -->
  <section id="store-gallery" class="relative py-24 sm:py-28 border-t border-white/5 bg-[#090b10]">
    <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
      <!-- 區塊標題 -->
      <div class="flex flex-col md:flex-row md:items-end justify-between mb-14 gap-4 reveal-section">
        <div>
          <div class="font-mono text-xs text-sky-400 tracking-widest uppercase mb-2">// 03. STOREFRONT & IMMERSIVE WORKBENCH</div>
          <h2 class="font-display text-3xl sm:text-5xl font-bold text-white">門市實景與沉浸式手作空間</h2>
        </div>
        <p class="text-slate-400 text-sm max-w-md">
          從滿牆萬代、田宮盒裝庫存，到恆溫照明精品公仔展示櫃與專業抽風噴漆工作台，打造模型玩家最嚮往的實體基地。
        </p>
      </div>

      <!-- 三大門市實景畫廊（1 大主景 + 2 特色空間） -->
      <div class="grid grid-cols-1 lg:grid-cols-12 gap-6 sm:gap-8">
        <!-- 實景 1（主視覺大圖）：門市模型貨架牆與現貨陳列區 -->
        <div class="lg:col-span-7 relative h-[340px] sm:h-[440px] rounded-2xl overflow-hidden industrial-panel hud-corners group reveal-card">
          <img data-custom-slot="store-wall" src="" alt="門市模型貨架牆與萬代田宮現貨陳列區" class="w-full h-full object-cover group-hover:scale-105 transition-transform duration-700" />
          <div class="absolute inset-0 bg-gradient-to-t from-[#08090c] via-[#08090c]/20 to-transparent"></div>
          <div class="absolute top-4 left-4 px-3 py-1 rounded-full bg-black/75 backdrop-blur-md text-amber-400 border border-amber-500/40 font-mono text-xs">
            ZONE A // 滿牆現貨與工具耗材區
          </div>
          <div class="absolute bottom-6 left-6 right-6">
            <h3 class="text-xl sm:text-2xl font-bold text-white mb-1.5">萬代鋼普拉・田宮軍模與全系列漆料牆</h3>
            <p class="text-slate-300 text-xs sm:text-sm leading-relaxed">
              百坪挑高陳列空間，完整分類 HG/RG/MG 機甲、田宮比例軍武超跑與全色系水性/硝基漆料，現場現貨隨挑隨買。
            </p>
          </div>
        </div>

        <!-- 右側雙實景卡片（5 columns） -->
        <div class="lg:col-span-5 flex flex-col gap-6 sm:gap-8">
          <!-- 實景 2：精品公仔與鎮店完成品展示櫃 -->
          <div class="relative h-[205px] rounded-2xl overflow-hidden industrial-panel border border-white/10 group reveal-card">
            <img data-custom-slot="store-cabinet" src="" alt="精品公仔與鎮店作例玻璃展示櫃" class="w-full h-full object-cover group-hover:scale-105 transition-transform duration-700" />
            <div class="absolute inset-0 bg-gradient-to-t from-[#08090c] via-black/35 to-transparent"></div>
            <div class="absolute top-3 left-4 px-2.5 py-0.5 rounded bg-black/75 text-sky-400 border border-sky-500/30 font-mono text-[11px]">
              ZONE B // 精品公仔與作例展示櫃
            </div>
            <div class="absolute bottom-4 left-4 right-4">
              <h4 class="text-base sm:text-lg font-bold text-white">無塵高透光公仔展示牆</h4>
              <p class="text-slate-300 text-xs mt-0.5">日版 PVC 完成品、一番賞大賞與店長塗裝作例近距離鑑賞。</p>
            </div>
          </div>

          <!-- 實景 3：專業抽風噴漆室與組裝工作台 -->
          <div class="relative h-[205px] rounded-2xl overflow-hidden industrial-panel border border-white/10 group reveal-card">
            <img data-custom-slot="store-workbench" src="" alt="專業抽風噴漆室與精密組裝工作台" class="w-full h-full object-cover group-hover:scale-105 transition-transform duration-700" />
            <div class="absolute inset-0 bg-gradient-to-t from-[#08090c] via-black/35 to-transparent"></div>
            <div class="absolute top-3 left-4 px-2.5 py-0.5 rounded bg-black/75 text-amber-400 border border-amber-500/30 font-mono text-[11px]">
              ZONE C // 專業抽風噴漆與交流工作台
            </div>
            <div class="absolute bottom-4 left-4 right-4">
              <h4 class="text-base sm:text-lg font-bold text-white">水簾式抽風噴漆室 ＆ 軌道四驅車試車區</h4>
              <p class="text-slate-300 text-xs mt-0.5">配備高演色護眼燈具、靜音空壓機與標準三軌四驅車測試跑道。</p>
            </div>
          </div>
        </div>
      </div>
    </div>
  </section>
<!-- ... existing code ... -->
        <!-- 右側：門市地址、交通與店面外觀實景（5 columns） -->
        <div class="lg:col-span-5 flex flex-col justify-between gap-6 reveal-card">
          <!-- 門市外觀招牌實景圖（支援 AI 自動生成與自訂替換） -->
          <div class="relative h-52 rounded-2xl overflow-hidden industrial-panel border border-white/10">
            <img data-custom-slot="studio-space" src="" alt="匠心模魂實體門市外觀實景" class="w-full h-full object-cover" />
            <div class="absolute inset-0 bg-gradient-to-t from-[#08090c] via-black/30 to-transparent"></div>
<!-- ... existing code ... -->
    // -----------------------------------------------------------------------
    // 2. GSAP + ScrollTrigger 一鏡到底 + 主題專屬圖像系統（高精細藍圖預設 + Gemini AI 實拍寫真）
    // -----------------------------------------------------------------------
    
    // 建立零延遲高精細技術藍圖 SVG Data URI（作為 AI 圖像生成前的即時主題專屬畫面）
    function createBlueprintFallbackSVG(code, title, subtitle, accentHex) {
      const svg = `<svg xmlns="http://www.w3.org/2000/svg" width="1200" height="750" viewBox="0 0 1200 750">
        <defs>
          <pattern id="grid" width="40" height="40" patternUnits="userSpaceOnUse">
            <path d="M 40 0 L 0 0 0 40" fill="none" stroke="${accentHex}" stroke-opacity="0.12" stroke-width="1"/>
          </pattern>
          <radialGradient id="glow" cx="50%" cy="50%" r="55%">
            <stop offset="0%" stop-color="${accentHex}" stop-opacity="0.22"/>
            <stop offset="100%" stop-color="#08090c" stop-opacity="0.98"/>
          </radialGradient>
        </defs>
        <rect width="1200" height="750" fill="#08090c"/>
        <rect width="1200" height="750" fill="url(#grid)"/>
        <rect width="1200" height="750" fill="url(#glow)"/>
        <rect x="40" y="40" width="1120" height="670" rx="16" fill="none" stroke="${accentHex}" stroke-opacity="0.35" stroke-width="2" stroke-dasharray="12 6"/>
        <circle cx="600" cy="340" r="160" fill="none" stroke="${accentHex}" stroke-opacity="0.25" stroke-width="1.5"/>
        <circle cx="600" cy="340" r="220" fill="none" stroke="#ffffff" stroke-opacity="0.08" stroke-width="1" stroke-dasharray="4 8"/>
        <line x1="340" y1="340" x2="860" y2="340" stroke="${accentHex}" stroke-opacity="0.2" stroke-width="1"/>
        <line x1="600" y1="100" x2="600" y2="580" stroke="${accentHex}" stroke-opacity="0.2" stroke-width="1"/>
        <text x="600" y="300" text-anchor="middle" fill="${accentHex}" font-family="monospace" font-size="22" letter-spacing="6">${code}</text>
        <text x="600" y="355" text-anchor="middle" fill="#ffffff" font-family="sans-serif" font-weight="bold" font-size="38" letter-spacing="2">${title}</text>
        <text x="600" y="405" text-anchor="middle" fill="#94a3b8" font-family="monospace" font-size="18">${subtitle}</text>
      </svg>`;
      return `data:image/svg+xml;charset=utf-8,${encodeURIComponent(svg)}`;
    }

    // 八大主題專屬視覺定義（涵蓋第一屏背景、四大開團主題、四大門市實景）
    const TOPIC_VISUAL_CONFIGS = [
      {
        slot: 'hero-bg',
        aspectRatio: '16:9',
        fallback: createBlueprintFallbackSVG('CRAFT MODEL LAB // STUDIO', '匠心模魂・頂級模型與公仔工坊', 'BANDAI GUNPLA ・ TAMIYA SCALE ・ ANIME FIGURES', '#f59e0b'),
        prompt: 'Wide angle dark moody studio photography of a high-end Japanese hobby and model shop interior workbench, illuminated glass display cabinets filled with detailed Bandai MG Gunpla mecha robots, Tamiya 1/35 scale military tanks, and Japanese anime PVC scale figures, green cutting mat with precision nippers and airbrush in foreground, cinematic amber and cool cyan rim lighting, photorealistic, 8k resolution'
      },
      {
        slot: 'group-1',
        aspectRatio: '16:9',
        fallback: createBlueprintFallbackSVG('01 // BANDAI GUNPLA & P-BANDAI', '萬代鋼普拉／PB魂商店預購團', 'RG / MG / PG MECHA PLASTIC MODEL KIT', '#f59e0b'),
        prompt: 'Close-up studio product photography of an assembled and panel-lined Bandai Master Grade Gundam-style white, blue, red, and yellow V-fin sci-fi mecha plastic model kit standing dynamically on a dark green hobby cutting mat, intricate mechanical inner frame details, plastic model runner sprues and precision nippers softly blurred in background, dramatic studio lighting, photorealistic'
      },
      {
        slot: 'group-2',
        aspectRatio: '16:9',
        fallback: createBlueprintFallbackSVG('02 // TAMIYA SCALE & MINI 4WD', '田宮軍模／超跑／四驅車工具團', '1/35 ARMOR ・ 1/24 SUPERCAR ・ MINI 4WD', '#38bdf8'),
        prompt: 'Studio product photography on a hobbyist green cutting mat featuring a finely painted Tamiya 1/35 scale WWII tank model, a sleek 1/24 scale sports supercar plastic model, and a customized Japanese Mini 4WD racing car with wide rollers, arranged neatly next to small glass model paint jars, panel line accent bottle, and precision modeling tweezers, crisp studio lighting, photorealistic'
      },
      {
        slot: 'group-3',
        aspectRatio: '16:9',
        fallback: createBlueprintFallbackSVG('03 // ANIME FIGURES & KUJI', '日系精品公仔／景品／一番賞團', '1/7 SCALE PVC FIGURE ・ NENDOROID', '#f59e0b'),
        prompt: 'Studio macro photography of a high-end Japanese 1/7 scale anime PVC collectible figure with dynamic flowing hair and finely sculpted futuristic fantasy costume standing on a display base inside a modern LED-lit acrylic glass showcase cabinet, warm amber and cool blue accent lighting, sharp focus on intricate paint shading, photorealistic'
      },
      {
        slot: 'group-4',
        aspectRatio: '16:9',
        fallback: createBlueprintFallbackSVG('04 // DETAIL-UP PARTS & DECALS', '精細改套補品／水貼', 'BRASS PHOTO-ETCHED PARTS ・ WATER DECALS', '#38bdf8'),
        prompt: 'Macro flat-lay photography on a dark gridded hobby cutting mat showing precision brass photo-etched detail-up metal frets, metal thruster vernier upgrade parts, a sheet of high-detail mecha water-slide decals, a tungsten panel line scriber chisel, and fine-tip stainless steel tweezers, crisp technical studio lighting, photorealistic'
      },
      {
        slot: 'store-wall',
        aspectRatio: '16:9',
        fallback: createBlueprintFallbackSVG('ZONE A // STORE INVENTORY WALL', '滿牆現貨與工具耗材區', 'BANDAI GUNPLA & TAMIYA MODEL BOXES WALL', '#f59e0b'),
        prompt: 'Interior wide shot of a modern Japanese hobby store aisle with floor-to-ceiling sleek black shelves neatly stacked with colorful Bandai Gunpla mecha model kit boxes, Tamiya scale military and car model boxes, and an organized rack of hundreds of model paint bottles, warm architectural LED strip lighting, photorealistic'
      },
      {
        slot: 'store-cabinet',
        aspectRatio: '16:9',
        fallback: createBlueprintFallbackSVG('ZONE B // DISPLAY CABINETS', '無塵高透光公仔與作例展示櫃', 'ILLUMINATED GLASS SHOWCASE', '#38bdf8'),
        prompt: 'Modern dark-industrial hobby shop gallery featuring museum-grade frameless glass display cabinets illuminated with LED spotlights, showcasing custom-painted mecha models, scale military dioramas, and Japanese anime PVC figures, moody luxury gallery atmosphere, photorealistic'
      },
      {
        slot: 'store-workbench',
        aspectRatio: '16:9',
        fallback: createBlueprintFallbackSVG('ZONE C // AIRBRUSH & MINI 4WD', '水簾式抽風噴漆室 ＆ 軌道試車區', 'PRO SPRAY BOOTH & WORKSTATION', '#f59e0b'),
        prompt: 'Clean high-tech model maker studio workstation featuring a stainless steel airbrush spray booth with LED task lighting, dual-action airbrush pens on a stand, organized paint racks, and a sleek 3-lane Mini 4WD racing track in the background, photorealistic'
      },
      {
        slot: 'studio-space',
        aspectRatio: '16:9',
        fallback: createBlueprintFallbackSVG('FLAGSHIP STOREFRONT', '匠心模魂・實體門市外觀', 'KAOHSIUNG FLAGSHIP HOBBY LAB', '#38bdf8'),
        prompt: 'Exterior architectural night photography of a stylish modern Japanese hobby and model shop storefront in Taiwan, dark matte steel facade with warm amber and cyan LED signage, large clear glass window displaying illuminated giant mecha models and anime figures inside, photorealistic'
      }
    ];

    // 追蹤使用者是否手動上傳過自訂圖片（若已手動上傳，則不被 AI 覆蓋）
    const userOverriddenSlots = new Set();

    // 呼叫 Gemini 3.1 Flash Image API 生成貼合主題的寫真級商品與門市圖片（含指數退避重試）
    async function generateTopicImageWithGemini(promptText, aspectRatio = '16:9', retries = 3) {
      const apiKey = "";
      const apiUrl = `https://generativelanguage.googleapis.com/v1beta/models/gemini-3.1-flash-image:generateContent?key=${apiKey}`;
      const payload = {
        contents: [{
          role: 'user',
          parts: [{ text: promptText }]
        }],
        generationConfig: {
          responseModalities: ['IMAGE'],
          imageConfig: { aspectRatio: aspectRatio }
        }
      };

      for (let attempt = 0; attempt < retries; attempt++) {
        try {
          const response = await fetch(apiUrl, {
            method: 'POST',
            headers: { 'Content-Type': 'application/json' },
            body: JSON.stringify(payload)
          });
          if (!response.ok) {
            throw new Error(`HTTP ${response.status}`);
          }
          const result = await response.json();
          const part = result?.candidates?.[0]?.content?.parts?.find(p => p.inlineData);
          if (part && part.inlineData?.data) {
            return `data:${part.inlineData.mimeType || 'image/png'};base64,${part.inlineData.data}`;
          }
        } catch (err) {
          if (attempt < retries - 1) {
            await new Promise(res => setTimeout(res, Math.pow(2, attempt) * 1000));
          }
        }
      }
      return null;
    }

    // 初始化所有主題圖片：先秒載主題藍圖插畫，再背景自動呼叫 Gemini 生成真實寫真
    async function initSubjectAccurateVisuals() {
      // 1. 立即套用主題專屬高精細技術藍圖（確保零延遲且主題 100% 吻合）
      TOPIC_VISUAL_CONFIGS.forEach((cfg) => {
        if (!userOverriddenSlots.has(cfg.slot)) {
          document.querySelectorAll(`img[data-custom-slot="${cfg.slot}"]`).forEach((img) => {
            img.src = cfg.fallback;
          });
        }
      });

      // 2. 依序背景生成 AI 高擬真主題商品與門市實景圖
      const statusEl = document.getElementById('ai-render-status');
      const badgeEl = document.getElementById('ai-render-badge');
      let completedCount = 0;

      for (const cfg of TOPIC_VISUAL_CONFIGS) {
        if (userOverriddenSlots.has(cfg.slot)) {
          completedCount++;
          continue;
        }
        if (statusEl) {
          statusEl.textContent = `AI 模型攝影棚渲染中 (${completedCount + 1}/${TOPIC_VISUAL_CONFIGS.length})：正在生成專屬實拍視覺...`;
        }
        const generatedUrl = await generateTopicImageWithGemini(cfg.prompt, cfg.aspectRatio);
        if (generatedUrl && !userOverriddenSlots.has(cfg.slot)) {
          document.querySelectorAll(`img[data-custom-slot="${cfg.slot}"]`).forEach((img) => {
            img.src = generatedUrl;
          });
        }
        completedCount++;
      }

      if (statusEl && badgeEl) {
        statusEl.textContent = 'AI 主題寫真渲染完成 // 萬代・田宮・公仔・改套水貼・門市實景已就緒';
        setTimeout(() => {
          badgeEl.style.opacity = '0.65';
        }, 4000);
      }
    }

    window.addEventListener('load', () => {
      animateCanvas();
      initSubjectAccurateVisuals();
