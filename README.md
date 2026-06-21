[index.html](https://github.com/user-attachments/files/29181072/index.html)
# wedding<!DOCTYPE html>
<html lang="zh-TW" class="scroll-smooth">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>HENG & JHEN 婚禮邀請函</title>
  
  <!-- 引入 Google Fonts: Cormorant Garamond & Noto Serif TC -->
  <link rel="preconnect" href="https://fonts.googleapis.com">
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
  <link href="https://fonts.googleapis.com/css2?family=Cormorant+Garamond:ital,wght=0,300;0,400;0,500;0,600;1,400&family=Noto+Serif+TC:wght=300;400;500;700&display=swap" rel="stylesheet">
  
  <!-- Tailwind CSS CDN -->
  <script src="https://cdn.tailwindcss.com"></script>
  
  <!-- FontAwesome 圖標 -->
  <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.4.0/css/all.min.css">

  <script>
    tailwind.config = {
      theme: {
        extend: {
          colors: {
            morandi: {
              gold: '#d4a373',
              sage: '#8da399',
              cream: '#fefae0',
              dark: '#4a4e69',
              light: '#faf9f6',
            }
          },
          fontFamily: {
            serif: ['Noto Serif TC', 'serif'],
            display: ['Cormorant Garamond', 'serif'],
          }
        }
      }
    }
  </script>

  <style>
    body {
      font-family: 'Noto Serif TC', 'Cormorant Garamond', serif;
      background-color: #faf9f6;
      color: #333333;
    }
    
    .font-eng {
      font-family: 'Cormorant Garamond', serif;
    }

    /* 毛玻璃導航列 */
    .glassmorphism {
      background: rgba(250, 249, 246, 0.75);
      backdrop-filter: blur(12px);
      -webkit-backdrop-filter: blur(12px);
      border-bottom: 1px solid rgba(212, 163, 115, 0.15);
    }

    /* 手機防止斷行 */
    .no-wrap {
      white-space: nowrap !important;
      word-break: keep-all !important;
      display: inline-block;
    }

    /* 手風琴折疊動畫 */
    .accordion-content {
      max-height: 0;
      overflow: hidden;
      transition: max-height 0.4s ease-out, padding 0.4s ease-out;
    }
    .accordion-content.active {
      max-height: 600px;
    }

    /* 卡片微光閃爍 */
    .shimmer-card {
      position: relative;
      overflow: hidden;
    }
    .shimmer-card::after {
      content: '';
      position: absolute;
      top: -50%;
      left: -50%;
      width: 200%;
      height: 200%;
      background: linear-gradient(
        45deg,
        rgba(255, 255, 255, 0) 45%,
        rgba(255, 255, 255, 0.4) 50%,
        rgba(255, 255, 255, 0) 55%
      );
      transform: rotate(45deg);
      animation: shimmer 6s infinite;
      transition: all 0.5s;
    }
    @keyframes shimmer {
      0% { transform: translate(-30%, -30%) rotate(45deg); }
      100% { transform: translate(30%, 30%) rotate(45deg); }
    }
  </style>
</head>
<body class="overflow-x-hidden">

  <!-- 櫻花特效畫布 -->
  <canvas id="sakura-canvas" class="fixed inset-0 pointer-events-none z-40 w-full h-full"></canvas>

  <nav class="fixed top-0 left-0 w-full z-50 glassmorphism transition-all duration-300">
    <div class="max-w-6xl mx-auto px-6 py-4 flex justify-between items-center">
      <a href="#" class="font-eng text-2xl lg:text-3xl font-light tracking-widest text-morandi-gold">
        H & J
      </a>
      <div class="hidden md:flex space-x-8 text-sm tracking-widest text-gray-600 font-medium">
        <a href="#details" class="hover:text-morandi-gold transition-colors duration-300">婚禮詳情</a>
        <a href="#rsvp" class="hover:text-morandi-gold transition-colors duration-300">出席回函</a>
      </div>
      <button id="mobile-menu-btn" class="md:hidden text-morandi-gold focus:outline-none" aria-label="Toggle Menu">
        <i class="fa-solid fa-bars text-xl"></i>
      </button>
    </div>
    <div id="mobile-menu" class="hidden md:hidden bg-[#faf9f6] border-t border-gray-100 px-6 py-4 space-y-4 text-center tracking-widest text-sm text-gray-600">
      <a href="#details" class="block py-2 hover:text-morandi-gold transition-colors duration-300">婚禮詳情</a>
      <a href="#rsvp" class="block py-2 hover:text-morandi-gold transition-colors duration-300">出席回函</a>
    </div>
  </nav>

  <header class="relative min-h-screen w-full pt-28 pb-20 px-4 flex flex-col items-center justify-center bg-gradient-to-b from-[#faf9f6] via-[#f5f4f0] to-[#faf9f6] overflow-hidden">
    <div class="absolute top-20 left-1/2 -translate-x-1/2 w-[90%] max-w-5xl h-[80vh] bg-white/40 rounded-[50px] blur-2xl pointer-events-none"></div>
    <div class="absolute -top-10 -left-10 w-72 h-72 bg-morandi-gold/5 rounded-full blur-3xl pointer-events-none"></div>
    <div class="absolute -bottom-10 -right-10 w-96 h-96 bg-morandi-sage/5 rounded-full blur-3xl pointer-events-none"></div>

    <div class="relative z-10 text-center px-4 flex flex-col items-center max-w-3xl mb-6">
      <span class="font-eng text-xs md:text-sm tracking-[0.3em] font-medium uppercase text-morandi-sage block mb-2">Save the Date</span>
      <h1 class="font-eng text-4xl md:text-6xl lg:text-7xl font-extralight tracking-widest text-morandi-dark mb-4 drop-shadow-sm">
        HENG <span class="text-morandi-gold">&amp;</span> JHEN
      </h1>
      <div class="h-[1px] w-20 bg-morandi-gold/30 my-3"></div>
      
      <div class="text-sm md:text-base font-light tracking-[0.15em] leading-relaxed mb-6 text-gray-600 text-center">
        致最親愛的您 ⸜♡⸝<br>
        在人生的每個階段，<br>
        都有你／妳的出現與陪伴，<br><br>
        陪我們走過不同時期的酸甜苦辣，<br>
        也見證了彼此一路走來的成長與蛻變。<br><br>
        在這特別的一天，<br>
        誠摯邀請您與我們一同分享這份喜悅，<br>
        共同見證幸福的重要時刻。<br><br>
        因為有你們，<br>
        這一天才更加完整而珍貴。
      </div>
      <p class="font-eng text-base md:text-lg tracking-widest font-light text-morandi-gold">
        2026 . 10 . 11 午宴
      </p>
    </div>

    <!-- 婚紗照直接顯示 -->
    <div class="relative z-10 max-w-sm md:max-w-md w-full px-6 mb-10 transition-transform duration-700 hover:scale-[1.01]">
      <img src="https://i.postimg.cc/Twnqbt9t/biao-dan-zhu-shi-jue.jpg" 
           alt="HENG &amp; JHEN" 
           referrerpolicy="no-referrer"
           class="w-full h-auto rounded-3xl shadow-[0_15px_40px_rgba(74,78,105,0.15)] object-cover" 
           id="cover-img">
    </div>
    
    <a href="#details" class="relative z-10 animate-bounce text-morandi-gold hover:text-morandi-gold/80 transition-colors duration-300">
      <i class="fa-solid fa-chevron-down text-xl"></i>
    </a>
  </header>

  <!-- 倒數計時區 -->
  <section class="relative -mt-10 z-20 max-w-4xl mx-auto px-4 mb-24">
    <div class="bg-white/80 backdrop-blur-md rounded-3xl p-6 md:p-10 shadow-xl border border-white/50 text-center">
      <h3 class="text-xs md:text-sm tracking-[0.2em] text-morandi-gold font-medium mb-6 md:mb-8">
        WEDDING COUNTDOWN <span class="mx-2">|</span> 婚禮倒數計時
      </h3>
      
      <div class="grid grid-cols-4 gap-2 md:gap-6 max-w-2xl mx-auto">
        <!-- 天 -->
        <div class="shimmer-card bg-white rounded-2xl md:rounded-3xl shadow-[0_8px_30px_rgb(0,0,0,0.04)] border border-gray-100 p-3 md:p-6 transition-all duration-300 hover:shadow-lg hover:-translate-y-1">
          <div class="w-full flex flex-col md:flex-row items-center justify-center md:space-x-3 lg:space-x-4">
            <span id="days" class="font-eng text-2xl md:text-4xl lg:text-5xl font-light text-morandi-gold">00</span>
            <div class="hidden md:block h-8 w-[1px] bg-gray-200"></div>
            <span class="text-[9px] md:text-xs tracking-widest text-gray-400 uppercase mt-1 md:mt-0">天 DAYS</span>
          </div>
        </div>
        <!-- 時 -->
        <div class="shimmer-card bg-white rounded-2xl md:rounded-3xl shadow-[0_8px_30px_rgb(0,0,0,0.04)] border border-gray-100 p-3 md:p-6 transition-all duration-300 hover:shadow-lg hover:-translate-y-1">
          <div class="w-full flex flex-col md:flex-row items-center justify-center md:space-x-3 lg:space-x-4">
            <span id="hours" class="font-eng text-2xl md:text-4xl lg:text-5xl font-light text-morandi-gold">00</span>
            <div class="hidden md:block h-8 w-[1px] bg-gray-200"></div>
            <span class="text-[9px] md:text-xs tracking-widest text-gray-400 uppercase mt-1 md:mt-0">時 HRS</span>
          </div>
        </div>
        <!-- 分 -->
        <div class="shimmer-card bg-white rounded-2xl md:rounded-3xl shadow-[0_8px_30px_rgb(0,0,0,0.04)] border border-gray-100 p-3 md:p-6 transition-all duration-300 hover:shadow-lg hover:-translate-y-1">
          <div class="w-full flex flex-col md:flex-row items-center justify-center md:space-x-3 lg:space-x-4">
            <span id="minutes" class="font-eng text-2xl md:text-4xl lg:text-5xl font-light text-morandi-gold">00</span>
            <div class="hidden md:block h-8 w-[1px] bg-gray-200"></div>
            <span class="text-[9px] md:text-xs tracking-widest text-gray-400 uppercase mt-1 md:mt-0">分 MINS</span>
          </div>
        </div>
        <!-- 秒 -->
        <div class="shimmer-card bg-white rounded-2xl md:rounded-3xl shadow-[0_8px_30px_rgb(0,0,0,0.04)] border border-gray-100 p-3 md:p-6 transition-all duration-300 hover:shadow-lg hover:-translate-y-1">
          <div class="w-full flex flex-col md:flex-row items-center justify-center md:space-x-3 lg:space-x-4">
            <span id="seconds" class="font-eng text-2xl md:text-4xl lg:text-5xl font-light text-morandi-gold">00</span>
            <div class="hidden md:block h-8 w-[1px] bg-gray-200"></div>
            <span class="text-[9px] md:text-xs tracking-widest text-gray-400 uppercase mt-1 md:mt-0">秒 SECS</span>
          </div>
        </div>
      </div>
    </div>
  </section>

  <!-- 婚禮詳情 -->
  <section id="details" class="py-20 bg-gradient-to-b from-[#faf9f6] via-[#f4f3f0] to-[#faf9f6] px-6">
    <div class="max-w-4xl mx-auto">
      <div class="text-center mb-16">
        <span class="font-eng text-xs tracking-[0.3em] text-morandi-sage uppercase block">Wedding Details</span>
        <h2 class="text-3xl font-light tracking-widest text-morandi-gold mt-1">婚禮詳情</h2>
        <div class="h-[1px] w-12 bg-morandi-gold/40 mx-auto mt-3"></div>
      </div>

      <div class="space-y-8 max-w-xl mx-auto">
        
        <!-- Card 1: 時間地點 -->
        <div class="bg-white rounded-3xl p-6 md:p-8 shadow-[0_10px_40px_rgba(0,0,0,0.03)] border border-gray-100 transition-transform duration-300 hover:-translate-y-1">
          <div class="flex items-start space-x-4">
            <div class="bg-morandi-gold/10 text-morandi-gold rounded-full p-3 flex-shrink-0">
              <i class="fa-regular fa-calendar-check text-xl w-6 h-6 flex items-center justify-center"></i>
            </div>
            <div>
              <h4 class="text-lg font-medium tracking-wider text-gray-800 mb-3">婚宴時間與地點</h4>
              <div class="space-y-2 text-gray-600 font-light tracking-widest text-sm md:text-base">
                <p class="flex items-center flex-wrap">
                  <span class="font-semibold text-morandi-gold mr-2">日期：</span>
                  <span class="no-wrap">115 年 10 月 11 日</span>
                </p>
                <p class="flex items-center flex-wrap">
                  <span class="font-semibold text-morandi-gold mr-2">時間：</span>
                  <span class="no-wrap">11:30 入場</span><span class="mx-1">｜</span><span class="no-wrap">12:00 準時開席</span>
                </p>
                <p class="flex items-start flex-wrap">
                  <span class="font-semibold text-morandi-gold mr-2 flex-shrink-0">地點：</span>
                  <span class="no-wrap font-medium text-gray-800">華平里活動中心</span>
                </p>
                <p class="flex items-start text-xs text-gray-400 mt-1 pl-1">
                  <span class="no-wrap">台南市安平區華平路33號</span>
                </p>
              </div>
            </div>
          </div>
        </div>

        <!-- Card 2: 交通指引 -->
        <div class="bg-white rounded-3xl shadow-[0_10px_40px_rgba(0,0,0,0.03)] border border-gray-100 overflow-hidden">
          <button id="accordion-trigger" class="w-full text-left p-6 md:p-8 flex justify-between items-center focus:outline-none" aria-expanded="false">
            <div class="flex items-center space-x-4">
              <div class="bg-morandi-sage/10 text-morandi-sage rounded-full p-3 flex-shrink-0">
                <i class="fa-solid fa-map-location-dot text-xl w-6 h-6 flex items-center justify-center"></i>
              </div>
              <div>
                <h4 class="text-lg font-medium tracking-wider text-gray-800">交通指引 (點擊展開)</h4>
                <p class="text-xs text-gray-400 tracking-wider mt-0.5">如何抵達華平里活動中心</p>
              </div>
            </div>
            <i id="accordion-icon" class="fa-solid fa-chevron-down text-gray-400 transition-transform duration-300"></i>
          </button>

          <div id="accordion-content" class="accordion-content border-t border-gray-50 bg-gray-50/50">
            <div class="p-6 md:p-8 space-y-6 text-sm text-gray-600 font-light tracking-widest leading-relaxed">
              <div>
                <h5 class="font-semibold text-morandi-gold mb-1"><i class="fa-solid fa-car mr-2"></i>自行開車：</h5>
                <p>導航至<span class="no-wrap font-medium text-gray-800">「華平里活動中心」</span>（台南市安平區華平路33號），活動中心對面的機車考照練習場跟路邊停車格可以停放各位的愛車</p>
              </div>
              <div>
                <h5 class="font-semibold text-morandi-gold mb-1"><i class="fa-solid fa-train mr-2"></i>搭乘大眾運輸：</h5>
                <p class="mb-2">搭乘高鐵至<span class="no-wrap font-medium text-gray-800">「高鐵台南站」</span>，轉乘<span class="no-wrap font-medium text-gray-800">高鐵快捷公車H31</span>至<span class="no-wrap font-medium text-gray-800">「台南市政府站」</span>，下車後搭乘計程車約 5 分鐘即可抵達。</p>
                <p>若搭乘台鐵至<span class="no-wrap font-medium text-gray-800">「台南火車站」</span>，可轉乘公車 <span class="no-wrap font-medium text-gray-800">14路</span> 或 <span class="no-wrap font-medium text-gray-800">19路</span> 至<span class="no-wrap font-medium text-gray-800">「華平路口站」</span>下車，步行約 3 分鐘即可到達。</p>
              </div>
              <div class="pt-4 border-t border-gray-100 flex justify-center">
                <a href="https://maps.google.com/?q=華平里活動中心" target="_blank" class="inline-flex items-center space-x-2 text-xs font-medium text-white bg-morandi-gold px-5 py-2.5 rounded-full hover:bg-morandi-gold/90 transition-colors duration-300 shadow-sm">
                  <i class="fa-solid fa-location-arrow"></i>
                  <span>開啟 Google 地圖導航</span>
                </a>
              </div>
            </div>
          </div>
        </div>

      </div>
    </div>
  </section>

  <!-- 出席回函 -->
  <section id="rsvp" class="py-24 px-6 bg-[#faf9f6]">
    <div class="max-w-3xl mx-auto">
      <div class="text-center mb-16">
        <span class="font-eng text-xs tracking-[0.3em] text-morandi-sage uppercase block">Join Our Day</span>
        <h2 class="text-3xl font-light tracking-widest text-morandi-gold mt-1">出席回函</h2>
        <div class="h-[1px] w-12 bg-morandi-gold/40 mx-auto mt-3"></div>
        <p class="text-sm text-gray-400 mt-4 tracking-widest font-light">為了安排座位，請於 7 月 31 日前協助填寫回函，謝謝您。</p>
      </div>

      <!-- 隱藏式 Iframe：用於無跳轉背景提交 Google 表單 -->
      <iframe name="hidden_iframe" id="hidden_iframe" style="display:none;"></iframe>

      <!-- 表單提交主體：【100% 成功串接】 -->
      <form action="https://docs.google.com/forms/d/e/1FAIpQLSdqeF9u5p17iP5WGsa2oKJpHFR3_fw4ZZdi2oy_5cAGk3uwAQ/formResponse" method="POST" target="hidden_iframe" id="wedding-form" class="space-y-8">
        
        <!-- 【成功綁定】：出席狀態與您的真實 Google 表單 ID entry.1909984679 串聯 -->
        <input type="hidden" id="google-attendance-input" name="entry.1909984679" value="">

        <!-- 姓名 NAME -->
        <div class="space-y-2">
          <label class="block text-xs md:text-sm font-medium tracking-widest text-gray-500 uppercase">
            姓名 NAME <span class="text-red-400">*</span>
          </label>
          <input type="text" name="entry.1147180524" required class="w-full bg-gray-50/50 border border-gray-200 rounded-xl px-4 py-3.5 focus:outline-none focus:border-morandi-gold focus:bg-white transition-all duration-300 font-light text-gray-700 placeholder-gray-300" placeholder="">
        </div>

        <!-- 聯絡電話 PHONE -->
        <div class="space-y-2">
          <label class="block text-xs md:text-sm font-medium tracking-widest text-gray-500 uppercase">
            聯絡電話 PHONE <span class="text-red-400">*</span>
          </label>
          <input type="tel" name="entry.1953151019" required class="w-full bg-gray-50/50 border border-gray-200 rounded-xl px-4 py-3.5 focus:outline-none focus:border-morandi-gold focus:bg-white transition-all duration-300 font-light text-gray-700 placeholder-gray-300" placeholder="請輸入您的聯絡電話">
        </div>

        <!-- 聯絡信箱 EMAIL -->
        <div class="space-y-2">
          <label class="block text-xs md:text-sm font-medium tracking-widest text-gray-500 uppercase">
            聯絡信箱 EMAIL <span class="text-red-400">*</span>
          </label>
          <input type="email" name="entry.2051142329" required class="w-full bg-gray-50/50 border border-gray-200 rounded-xl px-4 py-3.5 focus:outline-none focus:border-morandi-gold focus:bg-white transition-all duration-300 font-light text-gray-700 placeholder-gray-300" placeholder="">
          <!-- 綠色環境保護備註 -->
          <p class="text-xs text-morandi-sage font-medium mt-1.5 tracking-wider leading-relaxed">
            ( 本場婚禮沒有紙本喜帖，謝謝您與我們一同守護地球 )
          </p>
        </div>

        <!-- 您的身分 RELATIONSHIP -->
        <div class="space-y-2">
          <label class="block text-xs md:text-sm font-medium tracking-widest text-gray-500 uppercase">
            您的身分 RELATIONSHIP <span class="text-red-400">*</span>
          </label>
          <select name="entry.191014786" required class="w-full bg-gray-50/50 border border-gray-200 rounded-xl px-4 py-3.5 focus:outline-none focus:border-morandi-gold focus:bg-white transition-all duration-300 font-light text-gray-700">
            <option value="男方家人親戚">男方家人親戚</option>
            <option value="女方家人親戚">女方家人親戚</option>
            <option value="男方朋友同學">男方朋友同學</option>
            <option value="女方朋友同學">女方朋友同學</option>
            <option value="男方同事">男方同事</option>
            <option value="女方同事">女方同事</option>
          </select>
        </div>

        <!-- 是否出席 ATTENDANCE -->
        <div class="space-y-2">
          <label class="block text-xs md:text-sm font-medium tracking-widest text-gray-500 uppercase mb-3">
            是否出席 ATTENDANCE <span class="text-red-400">*</span>
          </label>
          <div class="grid grid-cols-2 gap-4">
            <label class="relative flex items-center justify-center p-4 border border-gray-200 rounded-xl cursor-pointer hover:bg-gray-50/30 transition-all duration-300 [&:has(input:checked)]:border-morandi-gold [&:has(input:checked)]:bg-morandi-gold/5">
              <input type="radio" name="attendance_status" value="yes" required class="absolute opacity-0" onclick="toggleAttendance(true)">
              <span class="text-sm tracking-wider text-gray-600 font-light">能去，準時赴約</span>
            </label>
            <label class="relative flex items-center justify-center p-4 border border-gray-200 rounded-xl cursor-pointer hover:bg-gray-50/30 transition-all duration-300 [&:has(input:checked)]:border-morandi-gold [&:has(input:checked)]:bg-morandi-gold/5">
              <input type="radio" name="attendance_status" value="no" required class="absolute opacity-0" onclick="toggleAttendance(false)">
              <span class="text-sm tracking-wider text-gray-600 font-light">無法出席，祝福你們</span>
            </label>
          </div>
        </div>

        <!-- 參加人數 GUESTS -->
        <div id="attendance-count-wrapper" class="space-y-2 transition-all duration-300">
          <label class="block text-xs md:text-sm font-medium tracking-widest text-gray-500 uppercase">
            參加午宴人數(包含自己) GUESTS <span class="text-red-400">*</span>
          </label>
          <input type="text" name="entry.973140454" id="guest-count" oninput="handleGuestCountChange(this.value)" required class="w-full bg-gray-50/50 border border-gray-200 rounded-xl px-4 py-3.5 focus:outline-none focus:border-morandi-gold focus:bg-white transition-all duration-300 font-light text-gray-700 placeholder-gray-300" placeholder="請輸入人數（例如：2大2小）">
        </div>

        <!-- 智能動態顯示欄位（僅保留兒童椅） -->
        <div id="conditional-fields" class="space-y-8 hidden opacity-0 transition-all duration-500 origin-top">
          
          <!-- 是否需要兒童椅 CHILD CHAIRS -->
          <div class="space-y-2">
            <label class="block text-xs md:text-sm font-medium tracking-widest text-gray-500 uppercase">
              是否需要兒童椅 CHILD CHAIRS
            </label>
            <select name="entry.821790432" class="w-full bg-gray-50/50 border border-gray-200 rounded-xl px-4 py-3.5 focus:outline-none focus:border-morandi-gold focus:bg-white transition-all duration-300 font-light text-gray-700">
              <option value="不需要">不需要</option>
              <option value="需要1張">需要 1 張</option>
              <option value="需要2張">需要 2 張</option>
              <option value="需要3張以上">需要 3 張以上</option>
            </select>
          </div>

        </div>

        <!-- 給新人的悄悄話 & 備註 MESSAGE -->
        <div class="space-y-2">
          <label class="block text-xs md:text-sm font-medium tracking-widest text-gray-500 uppercase">
            給新人的悄悄話 & 備註 MESSAGE
          </label>
          <textarea name="entry.968517224" rows="4" class="w-full bg-gray-50/50 border border-gray-200 rounded-xl px-4 py-3.5 focus:outline-none focus:border-morandi-gold focus:bg-white transition-all duration-300 font-light text-gray-700 placeholder-gray-300" placeholder=""></textarea>
        </div>

        <!-- 送出按鈕 -->
        <div class="pt-4">
          <button type="submit" class="w-full bg-morandi-gold text-white font-medium tracking-widest py-4 px-8 rounded-xl shadow-lg shadow-morandi-gold/20 hover:bg-morandi-gold/90 focus:outline-none transition-all duration-300 hover:-translate-y-0.5">
            送出回函 SEND RESPONSE
          </button>
        </div>

      </form>
    </div>
  </section>

  <!-- 頁尾 -->
  <footer class="bg-[#f4f3f0] py-12 border-t border-gray-200/50 text-center px-6">
    <div class="max-w-4xl mx-auto space-y-4">
      <h3 class="font-eng text-2xl font-light tracking-widest text-morandi-gold">HENG &amp; JHEN</h3>
      <p class="text-sm text-gray-500 font-light tracking-widest">
        因為有你們，這一天才完整。
      </p>
      <div class="h-[1px] w-12 bg-gray-300 mx-auto my-4"></div>
      <p class="text-[11px] text-gray-400 font-light tracking-widest uppercase">
        © 2026 HENG &amp; JHEN WEDDING. ALL RIGHTS RESERVED.
      </p>
    </div>
  </footer>

  <!-- 成功提示視窗 -->
  <div id="success-modal" class="fixed inset-0 z-50 flex items-center justify-center p-4 bg-black/60 opacity-0 pointer-events-none transition-opacity duration-300">
    <div class="bg-white rounded-3xl p-8 md:p-10 max-w-sm w-full text-center shadow-2xl transform scale-95 transition-transform duration-300" id="success-modal-card">
      <div class="w-16 h-16 bg-emerald-50 rounded-full flex items-center justify-center mx-auto mb-6">
        <i class="fa-solid fa-check text-2xl text-emerald-500"></i>
      </div>
      <h3 class="text-xl font-medium tracking-wider text-gray-800 mb-2">回函送出成功！</h3>
      <p class="text-gray-500 font-light text-sm tracking-widest leading-relaxed mb-6">
        我們已收到您的出席資訊，<br>非常期待當天與您見面！
      </p>
      <button onclick="closeSuccessModal()" class="w-full py-3 bg-morandi-gold text-white font-medium tracking-widest rounded-xl hover:bg-morandi-gold/90 transition-colors duration-300">
        關閉視窗
      </button>
    </div>
  </div>

  <script>
    var submitted = false;

    // 動態監聽 Iframe 的載入
    document.getElementById('hidden_iframe').addEventListener('load', function() {
      if (submitted) {
        showSuccessModal();
      }
    });

    document.getElementById('wedding-form').addEventListener('submit', function() {
      submitted = true;
    });

    // 行動版選單開合
    const mobileMenuBtn = document.getElementById('mobile-menu-btn');
    const mobileMenu = document.getElementById('mobile-menu');

    mobileMenuBtn.addEventListener('click', () => {
      mobileMenu.classList.toggle('hidden');
    });

    document.querySelectorAll('#mobile-menu a').forEach(link => {
      link.addEventListener('click', () => {
        mobileMenu.classList.add('hidden');
      });
    });

    // 倒數計時器
    function updateCountdown() {
      const weddingDate = new Date('October 11, 2026 11:30:00').getTime();
      const now = new Date().getTime();
      const distance = weddingDate - now;

      if (distance < 0) {
        document.getElementById('days').innerText = "00";
        document.getElementById('hours').innerText = "00";
        document.getElementById('minutes').innerText = "00";
        document.getElementById('seconds').innerText = "00";
        return;
      }

      const days = Math.floor(distance / (1000 * 60 * 60 * 24));
      const hours = Math.floor((distance % (1000 * 60 * 60 * 24)) / (1000 * 60 * 60));
      const minutes = Math.floor((distance % (1000 * 60 * 60)) / (1000 * 60));
      const seconds = Math.floor((distance % (1000 * 60)) / 1000);

      document.getElementById('days').innerText = String(days).padStart(2, '0');
      document.getElementById('hours').innerText = String(hours).padStart(2, '0');
      document.getElementById('minutes').innerText = String(minutes).padStart(2, '0');
      document.getElementById('seconds').innerText = String(seconds).padStart(2, '0');
    }

    setInterval(updateCountdown, 1000);
    updateCountdown();

    // 交通手風琴摺疊面板
    const accordionTrigger = document.getElementById('accordion-trigger');
    const accordionContent = document.getElementById('accordion-content');
    const accordionIcon = document.getElementById('accordion-icon');

    accordionTrigger.addEventListener('click', () => {
      const isExpanded = accordionTrigger.getAttribute('aria-expanded') === 'true';
      accordionTrigger.setAttribute('aria-expanded', !isExpanded);
      
      if (!isExpanded) {
        accordionContent.classList.add('active');
        accordionIcon.classList.add('rotate-180');
      } else {
        accordionContent.classList.remove('active');
        accordionIcon.classList.remove('rotate-180');
      }
    });

    // 智能動態顯示
    const conditionalFields = document.getElementById('conditional-fields');
    const guestCountSelect = document.getElementById('guest-count');
    const googleAttendanceInput = document.getElementById('google-attendance-input');

    function toggleAttendance(willAttend) {
      if (willAttend) {
        googleAttendanceInput.value = "能去，準時赴約";
        document.getElementById('attendance-count-wrapper').style.display = 'block';
        if (guestCountSelect.value === "0") {
          guestCountSelect.value = "";
        }
        showConditionalFields();
      } else {
        googleAttendanceInput.value = "無法出席，祝福你們";
        guestCountSelect.value = "0";
        document.getElementById('attendance-count-wrapper').style.display = 'none';
        hideConditionalFields();
      }
    }

    function handleGuestCountChange(value) {
      const cleanValue = value.trim();
      const isAttending = document.querySelector('input[name="attendance_status"][value="yes"]').checked;
      
      if (isAttending && cleanValue !== "0" && !cleanValue.includes("無") && !cleanValue.includes("不")) {
        showConditionalFields();
      } else {
        hideConditionalFields();
      }
    }

    function showConditionalFields() {
      conditionalFields.classList.remove('hidden');
      setTimeout(() => {
        conditionalFields.classList.add('opacity-100');
        conditionalFields.classList.remove('opacity-0');
      }, 50);
    }

    function hideConditionalFields() {
      conditionalFields.classList.add('opacity-0');
      conditionalFields.classList.remove('opacity-100');
      setTimeout(() => {
        conditionalFields.classList.add('hidden');
      }, 500);
    }

    // Modal 控制
    function showSuccessModal() {
      const modal = document.getElementById('success-modal');
      const card = document.getElementById('success-modal-card');
      modal.classList.remove('pointer-events-none', 'opacity-0');
      card.classList.remove('scale-95');
      card.classList.add('scale-100');
      document.getElementById('wedding-form').reset();
      hideConditionalFields();
    }

    function closeSuccessModal() {
      const modal = document.getElementById('success-modal');
      const card = document.getElementById('success-modal-card');
      modal.classList.add('opacity-0', 'pointer-events-none');
      card.classList.remove('scale-100');
      card.classList.add('scale-95');
      submitted = false;
    }

    // 櫻花飄落特效引擎 (HTML5 Canvas)
    window.addEventListener('DOMContentLoaded', () => {
      const canvas = document.getElementById('sakura-canvas');
      const ctx = canvas.getContext('2d');
      let petals = [];
      const maxPetals = 20;

      function resizeCanvas() {
        canvas.width = window.innerWidth;
        canvas.height = window.innerHeight;
      }
      window.addEventListener('resize', resizeCanvas);
      resizeCanvas();

      class Petal {
        constructor() {
          this.reset();
          this.y = Math.random() * canvas.height;
        }

        reset() {
          this.x = Math.random() * canvas.width;
          this.y = -20;
          this.size = Math.random() * 5 + 4;
          this.speedY = Math.random() * 0.4 + 0.3;
          this.speedX = Math.random() * 0.4 - 0.2;
          this.density = Math.random() * 50;
          this.rotation = Math.random() * 360;
          this.rotationSpeed = Math.random() * 0.6 - 0.3;
          
          const colorPalette = [
            'rgba(244, 197, 203, 0.65)',
            'rgba(247, 219, 223, 0.55)',
            'rgba(255, 235, 238, 0.45)',
            'rgba(212, 163, 115, 0.25)'
          ];
          this.color = colorPalette[Math.floor(Math.random() * colorPalette.length)];
        }

        draw() {
          ctx.save();
          ctx.translate(this.x, this.y);
          ctx.rotate(this.rotation * Math.PI / 180);
          ctx.fillStyle = this.color;

          ctx.beginPath();
          ctx.moveTo(0, 0);
          ctx.bezierCurveTo(-this.size, -this.size / 2, -this.size, -this.size * 1.6, 0, -this.size * 2);
          ctx.bezierCurveTo(this.size, -this.size * 1.6, this.size, -this.size / 2, 0, 0);
          ctx.closePath();
          ctx.fill();

          ctx.beginPath();
          ctx.strokeStyle = 'rgba(255, 255, 255, 0.15)';
          ctx.lineWidth = 0.5;
          ctx.moveTo(0, 0);
          ctx.lineTo(0, -this.size * 1.5);
          ctx.stroke();

          ctx.restore();
        }

        update() {
          this.y += this.speedY;
          this.x += this.speedX + Math.sin(this.density + this.y / 40) * 0.4;
          this.rotation += this.rotationSpeed;

          if (this.y > canvas.height + 20 || this.x < -20 || this.x > canvas.width + 20) {
            this.reset();
          }
        }
      }

      for (let i = 0; i < maxPetals; i++) {
        petals.push(new Petal());
      }

      function animate() {
        ctx.clearRect(0, 0, canvas.width, canvas.height);
        petals.forEach(petal => {
          petal.update();
          petal.draw();
        });
        requestAnimationFrame(animate);
      }

      animate();
    });
  </script>

</body>
</html>
